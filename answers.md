
## Short answer

No explicit datastore-lock check was found outside sysrepod in the main CLI/MF/DBF path.

- **No `sr_lock_datastore()` / `sr_lock_module()` / unlock calls found** in `src`, `model`, or `doc`.
- **MF does not proactively check lock state** before accepting/processsing changes.
- MF only reacts when its own Sysrepo write-back commit returns `SR_ERR_LOCKED`, then retries forever.

## CLI write path

For the YANG CLI `edit-config` flow in `clientHandler.cpp`, the CLI commit sends a NETCONF edit to **running**:

- CLI commit function: `cmd_edit_config_commit`
- Target datastore is running: `clientHandler.cpp:2998`
- Sends `nc_rpc_edit(...)`: `clientHandler.cpp:3005`
- Sends/receives via NETCONF: `clientHandler.cpp:3014`

So **that path should be blocked by sysrepod/sysrepo lock enforcement**, because it goes through NETCONF/sysrepo.

## MF/sysrepo path

MF starts a sysrepo session on running:

- `sr_session_start(..., SR_DS_RUNNING, ...)`: `sysrepo_wrapper.cpp:571`

MF subscribes to module changes:

- `sr_module_change_subscribe(...)`: `sysrepo_wrapper.cpp:637`

On verify events, MF converts sysrepo changes and pushes them to DBF:

- callback entry: `ProcessModuleChgCb`
- ignores non-verify except apply/abort handling: `sysrepo_wrapper.cpp:1465`
- reads sysrepo changes: `sysrepo_wrapper.cpp:1509`
- runs datastore validation hook: `sysrepo_wrapper.cpp:1536`
- calls DBF CRUD processing: `sysrepo_wrapper.cpp:1651`

No lock check is visible in this callback path.

## Direct DBF/MF-originated write-back to sysrepo

MF writes DBF-originated changes back to sysrepo using `sr_set_item()` / `sr_delete_item()`:

- write function: `WriteMoToSysrepo`
- `sr_delete_item`: `sysrepo_wrapper.cpp:2510`
- `sr_set_item`: `sysrepo_wrapper.cpp:2633`
- commits if requested: `sysrepo_wrapper.cpp:2680`

The only lock-related handling found is in `CommitToSysrepo()`:

- calls `sr_commit(...)`: `sysrepo_wrapper.cpp:2356`
- checks `SR_ERR_LOCKED`: `sysrepo_wrapper.cpp:2359`
- logs/retries after `sleep(1)`: `sysrepo_wrapper.cpp:2364`

So if a true **cliserver → MF → DBF direct write** bypasses NETCONF/sysrepo, the write is **not blocked upfront** by sysrepo lock state. It may later stall/retry when MF mirrors the DBF change back to sysrepo and `sr_commit()` returns `SR_ERR_LOCKED`.

## Other hits

The only explicit “locked by another session” messages found were in third-party FRR:

- `vty.c`
- `vty.c`

That is not MF/DBF lock enforcement.

`Search lock state terms` completed

Read Terminal
Completed with input: {
  "shellId": "177",
  "delay": 0
}

**No additional lock-state hits found.**

The completed search for:

- `sr_check`
- `sr_get_lock`
- `sr_lock`
- `lock_datastore`
- `lock_module`
- `SR_ERR_LOCKED`
- `locked by`

under `src` returned no extra matches beyond the MF `sr_commit()` retry path already noted.

Conclusion remains:

- **MF does not call `sr_lock_datastore()` / `sr_lock_module()`.**
- **MF does not proactively check datastore/module lock state.**
- **NETCONF-mediated CLI edits are blocked by sysrepo/sysrepod lock enforcement.**
- **Direct DBF/MF writes are not blocked upfront by the NETCONF datastore lock; MF only sees lock contention later when committing mirrored writes back to sysrepo.**



## 1. Registered sysrepo callbacks

In `sysrepo_wrapper.cpp`, `SysrepoWrapper::SubscribeModuleChgCb()` registers:

- **Module-change callback**: `sr_module_change_subscribe(..., SysrepoWrapper::ModuleChgCb, ...)`
- **RPC callback**: `sr_rpc_subscribe(..., SysrepoWrapper::RpcCb, ...)`

In `sysrepo_wrapper.cpp`, `SysrepoWrapper::SubscribeStateGetCb()` registers:

- **Oper/state data get callback**: `sr_dp_get_items_subscribe(..., SysrepoWrapper::StateGetCb, ...)`

The static trampolines are:

- `ModuleChgCb`
- `RpcCb`
- `StateGetCb`

---

## 2. Module-change callback flow

The module-change implementation is `ProcessModuleChgCb`.

It only processes `SR_EV_VERIFY`; non-verify events mainly commit/apply pending work and return `SR_ERR_OK`.

For each matching top node:

1. Gets an iterator from sysrepo:

   `sr_get_changes_iter(session, top_node.c_str(), &amp;it)`

2. Reads each change:

   `sr_get_change_next(session, it, &amp;op, &amp;old_val, &amp;new_val)`

3. Chooses `new_val` for create/modify/move, otherwise `old_val`:

   `val = new_val`, `val = old_val`

4. Converts sysrepo op to MF DB op:

   `auto db_op = ConvertSrOpType(op)`

5. Appends into an `OpMoPayloads` container:

   `AppendSysrepoValToOpPayloads(op_payloads, val, db_op)`

6. Runs optional datastore validation using sysrepo session:

   `yang_datastore_val(op_payloads, sysrepo_sess_ctx_)`

7. Performs model mapping:

   `mapping_egn_-&gt;DoModelMapping(op_payloads, mapped_op_payloads)`

8. Converts mapped `OpMoPayloads` to MF `MoBase` payload list:

   `ConvertOpPayloadsToMoList(mapped_op_payloads, mo_payload_list)`

9. Passes to next processing layer:

   `ProcessMoCrudChgCb(mo_payload_list, err_msg, false)`

---

## 3. Exact MF payload type / fields

The raw wrapper-level structure is `OpMoPayloads`, defined in `comm_def.h`:

```cpp
struct MoAttrData {

    MoAttrData() : is_leaflist_(false){}
    
    bool     bool_;
    string   string_;
    double   double_;
    uint8_t  uint8_;
    int8_t   int8_;
    uint16_t uint16_;
    int16_t  int16_;
    uint32_t uint32_;
    int32_t  int32_;
    uint64_t uint64_;
    int64_t  int64_;

    bool is_leaflist_;
    vector<MoAttrData> leaflist_;
};
```

Verbatim typedefs from `comm_def.h`:

```cpp
// mo attribute and mo payload
typedef std::tuple<string, MO_DATA_TYPE, MoAttrData> MoAttrValue;
typedef std::list<MoAttrValue> MoAttrValues;
typedef std::tuple<string, MoAttrValues> MoPayload;
typedef std::list<MoPayload> MoPayloads;

typedef std::tuple<DBOpType, std::shared_ptr<MoPayload> > OpMoPayload;
typedef std::list<std::shared_ptr<OpMoPayload> > OpMoPayloads;

typedef map<string, std::shared_ptr<OpMoPayload> > ModelMappingCtxt;
```

Operation enum from `comm_def.h`:

```cpp
enum DBOpType {
    DBOpCreate = 0,
    DBOpUpdate,
    DBOpGet,
    DBOpDelete,
    DBOpChgMoKey = 1000, // for db migration
    DBOpChgMoAttrName,   // for db migration
    DBOpInvalid,
};
```

Type enum starts at `comm_def.h`.

### Shape

`OpMoPayloads` is:

```text
list<shared_ptr<tuple<
  DBOpType,
  shared_ptr<tuple<
    string xpath,
    list<tuple<string attr_name, MO_DATA_TYPE attr_type, MoAttrData attr_value>>
  >>
>>>
```

### XPaths

- The MO key/xpath is stored as `std::get<0>(*MoPayload)`.
- It is populated directly from sysrepo `sr_val_t::xpath` in `AppendSysrepoValToOpPayloads`.
- For attributes, parent xpath comes from `MoUtility::GetParentKey(xpath)`.
- The code expects sysrepo-style absolute YANG xpaths; list keys are embedded as predicates in the xpath string, not carried as a separate key map.

### Values

Values are **not kept as raw `sr_val_t` past wrapper payload construction**. They are copied into MF typed fields:

- Sysrepo type comes from `val-&gt;type`.
- MF attr type is `MO_DATA_TYPE`.
- MF value is `MoAttrData`.
- Conversion is done by `ConvertSysrepoMoAttrData` and `CopySysrepoAttrData`.

---

## 4. RPC and oper-data callback behavior

### RPC

RPC callback implementation: `ProcessRpcCb`

Input from sysrepo:

```cpp
const char *xpath,
const sr_val_t *input,
const size_t input_cnt,
sr_val_t **output,
size_t *output_cnt
```

Flow:

1. Builds `OpMoPayloads payloads`.
2. For each input `sr_val_t`, appends with `DBOpCreate`:

   `AppendSysrepoValToOpPayloads(payloads, &amp;val, DBOpCreate)`

3. If RPC has no inputs, creates a `MoPayload` whose xpath is RPC xpath:

   `get&lt;0&gt;(*payload) = xpath`

4. Model maps:

   `mapping_egn_-&gt;DoModelMapping(payloads, mapped_payloads)`

5. Converts to `list<tuple<DBOpType, shared_ptr<MoBase>>>`:

   `ConvertOpPayloadsToMoList(mapped_payloads, mapped_mo_payload_list)`

6. Calls MF RPC processing:

   `NbiRpcCb(mapped_mo_payload_list, output_mo_payloads, ret, err_msg)`

7. Converts MF output MOs back to sysrepo values:

   `ConvertMoPayloadToSysrepoVals(output_mo_payloads, mo_attrs, true, false)`

8. Allocates and returns `sr_val_t *output` / `output_cnt`:

   `sr_new_values`, `*output = v; *output_cnt = x`

### Oper-data / state get

Oper callback implementation: `ProcessStateGetCb`

It returns sysrepo-owned output through:

```cpp
sr_val_t **values,
size_t *values_cnt
```

Flow:

1. If not ready: returns `nullptr` / `0` with `SR_ERR_OK` at `sysrepo_wrapper.cpp:3779`.
2. Normalizes identityref predicates in xpath via `RemoveIdentityrefNamespaceFromXPath`.
3. Gives plugin hook first chance:

   `get_state_func(xpath, mo_attrs, sysrepo_sess_ctx_)`

   The hook type is sysrepo-based in `state_get.h`:

   ```cpp
   typedef int (*GetOperStateFunc)(const string& xpath, vector<sr_val_t*>& mo_attrs, sr_session_ctx_t* sr_sess);
   ```

4. If hook returns values, it copies them to `*values` / `*values_cnt` at `sysrepo_wrapper.cpp:3811`.
5. Otherwise builds `OpMoPayloads` with `DBOpGet` at `sysrepo_wrapper.cpp:3834`.
6. Model maps and dispatches query via DBF `StartQuery`.
7. Converts returned `MoBase` payloads to sysrepo `sr_val_t` with `ConvertMoPayloadToSysrepoVals`.
8. Returns `*values = v; *values_cnt = x` at `sysrepo_wrapper.cpp:4054`.

---

## 5. Is MF sysrepo-free past wrapper?

No. It is **not fully sysrepo-free past the wrapper**.

Examples:

- `state_get.h` includes sysrepo headers and defines `GetOperStateFunc` with `sr_val_t*` and `sr_session_ctx_t*` at `state_get.h:84`.
- `yang_datastore_validation.h` includes sysrepo headers and defines `ValidateYangDataStoreChange` with `sr_session_ctx_t*` at `yang_datastore_validation.h:20`.
- Plugin implementations under `plugin/csm` and `plugin/polaris` use `sr_val_t`, `sr_session_ctx_t`, and sysrepo APIs directly.
- `notif_processor.cpp` includes `sysrepo_wrapper.h`, which itself includes sysrepo headers.

So the DBF/MO payload type itself is sysrepo-neutral, but MF plugin extension points and some consumers still expose sysrepo types.

---

## 6. Direct libyang use?

No direct libyang use was found in `sysrepo_wrapper.cpp` / `sysrepo_wrapper.h`.

The wrapper uses sysrepo APIs and sysrepo xpath helpers, e.g.:

- `sr_xpath_node_name(val-&gt;xpath)`
- `sr_val_t`, `sr_type_t`, `sr_data_t`

Schema lookup/key interpretation is done through MF model metadata, not libyang directly:

- `external_model_parser_-&gt;GetMoDescr`
- `external_model_parser_-&gt;GetMoAttrDescr`
- `MoUtility::GetWildcardKey`
- `MoUtility::ParseKey`

So key order/schema information appears to come from generated/model parser descriptors and xpath parsing, not `ly_ctx` / `lys_node`.













## NETCONF `edit-config` to `running`: validation path

### 1. NETCONF / Netopeer2 front door

- NETCONF `<edit-config>` callback is registered in `main.c`.
- The actual handler is `op_editconfig`.
- It parses `<config>` with libyang edit/strict options in `op_editconfig.c`:
  - `LYD_OPT_EDIT | LYD_OPT_STRICT`
  - This is XML/YANG syntax/schema parse validation before sysrepo edit calls.
- It then applies item edits through sysrepo:
  - set item: `op_editconfig.c`
  - strict set: `op_editconfig.c`
  - strict delete: `op_editconfig.c`
- It commits running candidate edits via `np2srv_sr_commit`, which calls `sr_commit()` in `operations.c`.

### 2. sysrepo 0.7.8 validation on commit

Validation is **on** for the normal NETCONF commit path.

Evidence:

- `sr_commit()` sends a `COMMIT` operation to sysrepod in `client_library.c` and `client_library.c`.
- Session flags do not include a “disable validation” flag. The exposed session flags are:
  - `SR_SESS_DEFAULT = 0` in `sysrepo.h`
  - `SR_SESS_CONFIG_ONLY = 1` in `sysrepo.h`
- `SR_SESS_CONFIG_ONLY` is about config-only processing, not disabling validation.
- sysrepo/libyang validates module data with:
  - `lyd_validate_modules(... LYD_OPT_STRICT | LYD_OPT_WHENAUTODEL | LYD_OPT_CONFIG)` in `data_manager.c`
  - same path for temp context / dependent modules in `data_manager.c`
  - fallback module validation in `data_manager.c`

This covers libyang YANG constraints such as:

- base type/range/pattern/enums
- `must`
- `when`
- `leafref`
- `mandatory`
- `min-elements`
- `max-elements`

Additional evidence for dependencies:

- leafref dependency handling appears in `data_manager.c` and `data_manager.c`.
- mandatory helper path appears in `data_manager.c` and `data_manager.c`.

### 3. MF sysrepo wrapper after module change callback

MF subscribes per module:

- `sr_module_change_subscribe(... SysrepoWrapper::ModuleChgCb ...)` in `sysrepo_wrapper.cpp`.

Main event handling:

- `ProcessModuleChgCb`
- Non-verify events:
  - `SR_EV_APPLY` commits queued DB changes / notifies / autoconf in `sysrepo_wrapper.cpp`
  - `SR_EV_APPLY` branch starts in `sysrepo_wrapper.cpp`
- Verify events:
  - reads changes via `sysrepo_wrapper.cpp` and `sysrepo_wrapper.cpp`
  - converts sysrepo changes to MF payloads in `sysrepo_wrapper.cpp`
  - platform YANG datastore validation hook runs in `sysrepo_wrapper.cpp`
  - on failure, `sr_set_error()` + `SR_ERR_VALIDATION_FAILED` in `sysrepo_wrapper.cpp`
  - edit permission validation in `sysrepo_wrapper.cpp`
  - mapping engine runs in `sysrepo_wrapper.cpp`
  - mapped payload then enters DBF/MF CRUD validation in `sysrepo_wrapper.cpp`

Specific MF checks inside `ProcessMoCrudChgCb`:

- rejects while system initializing: `sysrepo_wrapper.cpp`
- rejects during upgrade: `sysrepo_wrapper.cpp`
- SNMP-specific validation: `sysrepo_wrapper.cpp`
- per-MO validation callbacks through DBF pub/sub:
  - detect registered validation callbacks: `sysrepo_wrapper.cpp`
  - start validation: `sysrepo_wrapper.cpp`
  - timeout rejection: `sysrepo_wrapper.cpp`
  - app validation failure rejection: `sysrepo_wrapper.cpp`
- transaction validation callbacks:
  - count callbacks: `sysrepo_wrapper.cpp`
  - start transaction validation: `sysrepo_wrapper.cpp`
  - timeout rejection: `sysrepo_wrapper.cpp`
  - failure rejection: `sysrepo_wrapper.cpp`

Platform/profile validation examples:

- hook type in `yang_datastore_validation.h`
- Polaris hook registered in `yang_datastore_validation.cpp`
- Polaris `PosYangDataStoreChange` in `yang_datastore_validation.cpp`
- Example rejections:
  - cannot modify `service-type`: `yang_datastore_validation.cpp`
  - cannot modify `operational-mode-id`: `yang_datastore_validation.cpp`

### 4. DBF on write

DBF validation APIs:

- validation callback typedef: `dbf.h`
- transaction validation callback typedef: `dbf.h`
- `StartValidation`: `dbf.h`
- `StartTransValidation`: `dbf.h`
- `RegisterValidationCb`: `dbf.h`
- `RegisterTransValidationCb`: `dbf.h`

Example DBF manager validations:

- DB manager registers validation callbacks in `db_mgr.cpp` through `db_mgr.cpp`.
- Backup task config validation callback is registered in `db_mgr.cpp`.
- It rejects bad YANG datetime in `db_mgr.cpp`.

DB write/commit phase after validation:

- DB commit during MF processing in `sysrepo_wrapper.cpp` and `sysrepo_wrapper.cpp`.
- For CLI CRUD/MF CRUD auto-apply, MF also writes back to sysrepo:
  - batch `WriteMoToSysrepo`: `sysrepo_wrapper.cpp`
  - batch `CommitToSysrepo`: `sysrepo_wrapper.cpp`
  - `CommitToSysrepo()` calls `sr_commit()`: `sysrepo_wrapper.cpp` and `sysrepo_wrapper.cpp`
  - `WriteMoToSysrepo()` maps internal MO to external sysrepo item writes in `sysrepo_wrapper.cpp`, `sysrepo_wrapper.cpp`, `sysrepo_wrapper.cpp`, and `sysrepo_wrapper.cpp`.

### 5. Rejection propagation back to NETCONF client

Sysrepo-side failure storage:

- `sr_commit()` stores commit errors on the session in `client_library.c` through `client_library.c`.
- MF explicitly sets plugin validation errors with `sr_set_error()` in `sysrepo_wrapper.cpp` and `sysrepo_wrapper.cpp`.
- `sr_set_error()` validates notification session and records error in `client_library.c`.

Netopeer2 converts sysrepo errors to NETCONF RPC errors:

- gets sysrepo errors with `sr_get_last_errors()` in `operations.c`
- maps `SR_ERR_VALIDATION_FAILED` in `operations.c`
- `when` condition errors become `unknown-element` in `operations.c`
- other validation failures become `operation-failed` with message/path in `operations.c`
- NETCONF error reply is created/augmented in `operations.c`

### 6. CLI direct path

There are two CLI write styles.

#### A. CLI generic YANG path

This path still sends NETCONF edit-config to running:

- CLI command built into XML candidate in `clientHandler.cpp`
- stores pending command/XML state in `clientHandler.cpp`
- commit creates NETCONF edit-config RPC in `clientHandler.cpp`
- sends edit-config to running in `clientHandler.cpp` and `clientHandler.cpp`

So generic CLI YANG commands mostly get the same sysrepo/libyang/MF path as external NETCONF.

CLI adds DBF permission checks before sending:

- `CheckUserPermissionYangCRUD` in `clientHandler.cpp`
- pending command permission check before commit in `clientHandler.cpp`

#### B. CLI direct CRUD / shortcut path

Shortcut handlers call `CliCrudMo(...)` directly, for example `cli_shortcut_cmd_hdlr.cpp` and many other shortcut locations.

MF receives NBI CRUD and calls `ProcessMoCrudChgCb(..., auto_apply=true, crud=true)` in `sysrepo_wrapper.cpp`, then returns response through `SendResp` in `sysrepo_wrapper.cpp`.

**Skipped compared with NETCONF edit-config into sysrepo first:**

- NETCONF server parse/import path in `op_editconfig.c`
- sysrepo pre-commit YANG datastore validation before MF callback
- direct `SR_EV_VERIFY` origin from sysrepod; instead MF invokes its CRUD path directly
- any rejection mapping through NETCONF `<rpc-error>`; CLI gets DBF/MF response/error text instead

**Still enforced on CLI direct CRUD:**

- MF system-ready/upgrade checks
- MF platform/plugin checks if they are in `ProcessMoCrudChgCb` path, but not sysrepo-origin-specific `yang_datastore_val` unless direct CRUD explicitly invokes equivalent logic
- DBF validation callbacks
- transaction validation callbacks
- DBF/MO application constraints
- later write-back to sysrepo may run sysrepo/libyang validation when MF commits sysrepo, but that is after DBF/MF path has already accepted enough to attempt write-back.

## Summary table

| check | layer | NETCONF enforced | CLI enforced |
|---|---|---:|---:|
| XML/edit-config parse and edit op syntax | Netopeer2/libyang, `op_editconfig.c` | Yes | Generic YANG CLI: Yes; direct CRUD: No |
| YANG type/range/pattern/enum | sysrepo/libyang, `data_manager.c` | Yes | Generic YANG CLI: Yes; direct CRUD: only on later sysrepo write-back |
| `must` | sysrepo/libyang, `data_manager.c` | Yes | Generic YANG CLI: Yes; direct CRUD: only on later sysrepo write-back |
| `when` | sysrepo/libyang, `data_manager.c` | Yes | Generic YANG CLI: Yes; direct CRUD: only on later sysrepo write-back |
| `leafref` | sysrepo/libyang dependency handling, `data_manager.c` | Yes | Generic YANG CLI: Yes; direct CRUD: only on later sysrepo write-back |
| `mandatory` | sysrepo/libyang, `data_manager.c` | Yes | Generic YANG CLI: Yes; direct CRUD: only on later sysrepo write-back |
| `min-elements` / `max-elements` | sysrepo/libyang strict config validation, `data_manager.c` | Yes | Generic YANG CLI: Yes; direct CRUD: only on later sysrepo write-back |
| MF platform datastore checks | MF `yang_datastore_val`, `sysrepo_wrapper.cpp` | Yes | Generic YANG CLI: Yes; direct CRUD: likely skipped unless duplicated elsewhere |
| MF mapping engine transformation | MF, `sysrepo_wrapper.cpp` | Yes | Yes via CRUD path |
| MF system initializing / upgrade guard | MF, `sysrepo_wrapper.cpp` | Yes | Yes |
| MF per-MO validation callbacks | MF/DBF pub-sub, `sysrepo_wrapper.cpp` | Yes | Yes |
| MF transaction validation callbacks | MF/DBF pub-sub, `sysrepo_wrapper.cpp` | Yes | Yes |
| DBF registered validation callbacks | DBF API, `dbf.h` | Yes through MF | Yes through MF/CRUD |
| DBF/MO write constraints and commit behavior | DBF/MO, `sysrepo_wrapper.cpp` | Yes | Yes |
| NETCONF `<rpc-error>` mapping | Netopeer2, `operations.c` | Yes | No for direct CRUD; CLI prints command error/DBF response |







## Short answer

MF **does not see NETCONF `operation="replace"`, `merge`, `delete`, or `remove` directly**. It sees the **sysrepo change diff** as `SR_OP_CREATED`, `SR_OP_MODIFIED`, `SR_OP_MOVED`, or `SR_OP_DELETED`, then maps those to DBF `DBOpCreate`, `DBOpUpdate`, or `DBOpDelete`.

So for NETCONF `replace`, MF does **not** compute replace semantics itself. Sysrepo/libnetconf applies NETCONF semantics and exposes a diff; MF processes the resulting per-node changes.

## NETCONF/sysrepo → MF op derivation

- MF change callback is `ProcessModuleChgCb`.
- It only processes validation/verify events at `sysrepo_wrapper.cpp:1465`.
- It asks sysrepo for the change iterator at `sysrepo_wrapper.cpp:1509`.
- It iterates sysrepo diffs with `sr_get_change_next()` at `sysrepo_wrapper.cpp:1516`.
- It selects `new_val` for created/modified/moved and `old_val` for deleted at `sysrepo_wrapper.cpp:1518`.
- It derives the DB op via `ConvertSrOpType`:
  - `SR_OP_CREATED` → `DBOpCreate` at `sysrepo_wrapper.cpp:1892`
  - `SR_OP_MODIFIED` / `SR_OP_MOVED` → `DBOpUpdate` at `sysrepo_wrapper.cpp:1893`
  - `SR_OP_DELETED` → `DBOpDelete` at `sysrepo_wrapper.cpp:1894`

## Payload handling after op derivation

- Sysrepo values are accumulated into op payloads in `AppendSysrepoValToOpPayloads`.
- If a leaf is reported as `DBOpCreate` but its parent MO already exists in DB, MF converts it to `DBOpUpdate` at `sysrepo_wrapper.cpp:834`.
- Payloads are model-mapped at `sysrepo_wrapper.cpp:1563`.
- Mapped payloads become DBF MO payloads in `ConvertOpPayloadsToMoList`.
- Final CRUD processing is called at `sysrepo_wrapper.cpp:1651` into `ProcessMoCrudChgCb`.

## Behavior by NETCONF operation

| NETCONF operation | What MF sees |
|---|---|
| `merge` | sysrepo diff: created/modified nodes → `DBOpCreate` / `DBOpUpdate` |
| `replace` | sysrepo diff against datastore: created/modified/deleted nodes → `DBOpCreate` / `DBOpUpdate` / `DBOpDelete`; MF does **not** see `replace` |
| `delete` | sysrepo deleted nodes → `DBOpDelete`; existence semantics handled before MF |
| `remove` | same as resulting sysrepo diff; MF only sees `SR_OP_DELETED` if something actually changed |

## DBF NBI CRUD RPC support

The DBF/MF NBI CRUD RPC does **not** have a first-class `replace` op or subtree-delete op.

Evidence:

- RPC is registered as a validation callback at `sysrepo_wrapper.cpp:505`.
- YANG RPC is just `req-id`, `req-type`, and string `req-mo-payloads`; no explicit replace/subtree-delete field in `kgos-hmo.yang:150`.
- Generated RPC class exposes only those fields in `dbf_kgos_hmo.h:24752`.
- NBI CRUD parser reads each payload’s op as an integer and casts it to `DBOpType` at `sysrepo_wrapper.cpp:4392` and `sysrepo_wrapper.cpp:4413`.
- `DBOpType` only has create/update/get/delete plus migration/internal values in `comm_def.h:37`.
- Public DBF CRUD API takes `vector<tuple<DBOpType, MoBase>>`, not replace/subtree semantics, in `dbf.h:57`.

## DBF delete scope

DBF `DBOpDelete` deletes the supplied MO key, not an automatic subtree:

- Persistent DB delete is a direct `Delete(..., key)` at `db_mgr.cpp:2140`.
- Sync/persistent handling also uses direct key delete at `db_mgr.cpp:3922`.

So subtree delete must be represented as multiple concrete `DBOpDelete` payloads, usually coming from sysrepo’s diff or caller-expanded NBI CRUD payloads.


- MF derives ops from sysrepo diff in `SysrepoWrapper::ProcessModuleChgCb` using `sr_get_change_next()`.
- Mapping is in `SysrepoWrapper::ConvertSrOpType`:
  - `SR_OP_CREATED` → `DBOpCreate`
  - `SR_OP_MODIFIED` / `SR_OP_MOVED` → `DBOpUpdate`
  - `SR_OP_DELETED` → `DBOpDelete`
- DBF ops are only create/update/get/delete in `comm_def.h`.
- NBI CRUD RPC payload is a string field, with no replace/subtree-delete explicit operation, in `kgos-hmo.yang`.
- NBI CRUD parses integer ops and casts to `DBOpType` in `ProcessNbiCrudRpc`.

Conclusion: **sysrepo provides the diff; MF sees create/update/delete only, not NETCONF replace/merge/delete/remove. DBF NBI CRUD does not natively support replace or subtree delete.**

`Search DBF NBI CRUD references` completed

The relevant product-code answer remains:

- **NETCONF `replace` / `merge` / `delete` / `remove`:** MF does **not** receive those edit-config operation names.
- **MF input:** sysrepo diff entries from `sr_get_change_next()` in `sysrepo_wrapper.cpp`.
- **MF derives DB op here:** `ConvertSrOpType`.
- **Mapping:** `SR_OP_CREATED → DBOpCreate`, `SR_OP_MODIFIED/SR_OP_MOVED → DBOpUpdate`, `SR_OP_DELETED → DBOpDelete`.
- **DBF NBI CRUD:** only uses `DBOpType`; no explicit replace/subtree-delete support in `comm_def.h` or `kgos-hmo.yang`.

`Find MF directories` completed

MF source location confirmed:

- Main source: `src/mf`
- Built/generated build target copy: `build_target/cu/src/mf`
- Docs: `doc/mf`

The conclusions given above are based on `src/mf` and `src/dbf`.


Short answer: **sysrepo’s change iterator can return delete changes for descendants, not only one root delete**. In MF, those `SR_OP_DELETED` changes are consumed one-by-one and mapped directly to `DBOpDelete`; I did **not** find MF code that recursively expands one subtree-root delete into per-child `DbOpDelete`s.

Evidence:

- Sysrepo test deletes `/example-module:container` and expects **5** `SR_OP_DELETED` changes: list keys, leaf, list entry, then container root:
  - `cl_notifications_test.c`
  - `cl_notifications_test.c`
  - `cl_notifications_test.c`
  - `cl_notifications_test.c`
  - `cl_notifications_test.c`

- Same behavior for wildcard/parent delete: count **5**, all `SR_OP_DELETED`, with descendant xpaths plus root:
  - `cl_notifications_test.c`
  - `cl_notifications_test.c`
  - `cl_notifications_test.c`

- MF’s sysrepo callback simply iterates `sr_get_change_next`, picks `old_val` for deletes, converts op, and appends that single returned value:
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`

- `SR_OP_DELETED` maps directly to `DBOpDelete`:
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`

- `AppendSysrepoValToOpPayloads()` groups each returned xpath into an MO payload; it has special handling for leaf-list deletes, but no subtree-recursive expansion:
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`

- After mapping, MF converts mapped payloads to MO list one-for-one; no descendant delete expansion there either:
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`
  - `sysrepo_wrapper.cpp`

Caveat: **what you get depends on what sysrepo considers changed items for that delete**. The bundled sysrepo tests show subtree deletes are already expanded by sysrepo into multiple `SR_OP_DELETED` items for existing descendant nodes. MF appears to consume that expanded changeset; it does not add a separate recursive per-MO expansion layer.