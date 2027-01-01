<!-- v3.8.5 public API reference, derived from the protobuf contract. -->

# policy.proto — WAF policies, rule overrides, custom rules, IP lists, rate limits, CRS

Schema: `tiyi.v1` · `policy.proto` · [English guide](../../en/api.md) · [中文指南](../../zh/api.md) · [Full RPC index](../rpc-index.md)

## Services

### PolicyService

| RPC | Kind | Required permission |
|---|---|---|
| [`ListPolicies`](#policyservicelistpolicies) | unary | (`policy:read`) |
| [`GetPolicy`](#policyservicegetpolicy) | unary | (`policy:read`) |
| [`CreatePolicy`](#policyservicecreatepolicy) | unary | (`policy:write`) |
| [`CreatePolicyFromTemplate`](#policyservicecreatepolicyfromtemplate) | unary | (`policy:write`) |
| [`UpdatePolicy`](#policyserviceupdatepolicy) | unary | (`policy:write`) |
| [`UpdatePolicyLayer`](#policyserviceupdatepolicylayer) | unary | (`policy:write`) |
| [`DeletePolicy`](#policyservicedeletepolicy) | unary | (`policy:delete`) |
| [`SetEngineState`](#policyservicesetenginestate) | unary | (`policy:write`) |
| [`SetActiveCrsRuleset`](#policyservicesetactivecrsruleset) | unary | (`policy:crs:write`) |
| [`PreviewSecLang`](#policyservicepreviewseclang) | unary | (`policy:preview`) |
| [`PreviewCrsImpact`](#policyservicepreviewcrsimpact) | unary | (`policy:preview`) |
| [`TestPolicy`](#policyservicetestpolicy) | unary | (`policy:test`) |
| [`ListPolicyTemplates`](#policyservicelistpolicytemplates) | unary | (`policy:read`) |
| [`ListPolicyVersions`](#policyservicelistpolicyversions) | unary | (`policy:read`) |
| [`GetPolicyDelivery`](#policyservicegetpolicydelivery) | unary | (`policy:read`) |
| [`RetryPolicyDelivery`](#policyserviceretrypolicydelivery) | unary | `policy:read` and `policy:write` and `agent:read` and `agent:write` |
| [`GetPolicyVersion`](#policyservicegetpolicyversion) | unary | (`policy:read`) |
| [`PreviewPolicyRollback`](#policyservicepreviewpolicyrollback) | unary | (`policy:read`) |
| [`RollbackPolicy`](#policyservicerollbackpolicy) | unary | (`policy:write`) |
| [`DiffPolicyVersions`](#policyservicediffpolicyversions) | unary | (`policy:read`) |

## RPCs

### PolicyService.ListPolicies

- **Procedure** `POST /tiyi.v1.PolicyService/ListPolicies`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listpoliciesrequest"></a>`tiyi.v1.ListPoliciesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |
| `query` | `query` | `string` | singular | — |
| `templates_only` | `templatesOnly` | `bool` | singular | — |

**Response** — <a id="listpoliciesresponse"></a>`tiyi.v1.ListPoliciesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`Policy`](#policy) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### PolicyService.GetPolicy

- **Procedure** `POST /tiyi.v1.PolicyService/GetPolicy`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getpolicyrequest"></a>`tiyi.v1.GetPolicyRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `description_request_id` | `descriptionRequestId` | `string` | singular | — |

**Response** — <a id="getpolicyresponse"></a>`tiyi.v1.GetPolicyResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `description_receipt` | `descriptionReceipt` | [`PolicyDescriptionReceipt`](#policydescriptionreceipt) | singular | — |

### PolicyService.CreatePolicy

- **Procedure** `POST /tiyi.v1.PolicyService/CreatePolicy`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="createpolicyrequest"></a>`tiyi.v1.CreatePolicyRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |

**Response** — <a id="createpolicyresponse"></a>`tiyi.v1.CreatePolicyResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The mutation is committed. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### PolicyService.CreatePolicyFromTemplate

- **Procedure** `POST /tiyi.v1.PolicyService/CreatePolicyFromTemplate`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="createpolicyfromtemplaterequest"></a>`tiyi.v1.CreatePolicyFromTemplateRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `template_id` | `templateId` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |

**Response** — <a id="createpolicyfromtemplateresponse"></a>`tiyi.v1.CreatePolicyFromTemplateResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The mutation is committed. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### PolicyService.UpdatePolicy

- **Procedure** `POST /tiyi.v1.PolicyService/UpdatePolicy`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="updatepolicyrequest"></a>`tiyi.v1.UpdatePolicyRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `update_mask` | `updateMask` | `google.protobuf.FieldMask` | singular | Inspection saves accept crs_core or individual crs_core fields, http_policy, and arg_limits. The selected fields are compiled and persisted atomically as one version using a positive expected revision. An absent optional field named in the mask resets to inheritance. Metadata/plugins cannot be mixed into an inspection save; unselected fields are preserved. _comma-joined field paths, e.g. `"name,status"`._ |
| `description_request_id` | `descriptionRequestId` | `string` | singular | A request UUID defers publication after a description-only save commits. |

**Response** — <a id="updatepolicyresponse"></a>`tiyi.v1.UpdatePolicyResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `description_receipt` | `descriptionReceipt` | [`PolicyDescriptionReceipt`](#policydescriptionreceipt) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | Resources were saved. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### PolicyService.UpdatePolicyLayer

- **Procedure** `POST /tiyi.v1.PolicyService/UpdatePolicyLayer`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="updatepolicylayerrequest"></a>`tiyi.v1.UpdatePolicyLayerRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `layer` | `layer` | [`PolicyLayerKind`](#policylayerkind) | singular | — |
| `config` | `config` | `google.protobuf.Struct` | singular | _free-form JSON object._ |

**Response** — <a id="updatepolicylayerresponse"></a>`tiyi.v1.UpdatePolicyLayerResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The mutation is committed. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### PolicyService.DeletePolicy

- **Procedure** `POST /tiyi.v1.PolicyService/DeletePolicy`
- **Kind** unary
- **Auth** (`policy:delete`)

**Request** — <a id="deletepolicyrequest"></a>`tiyi.v1.DeletePolicyRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="deletepolicyresponse"></a>`tiyi.v1.DeletePolicyResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The mutation is committed. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### PolicyService.SetEngineState

- **Procedure** `POST /tiyi.v1.PolicyService/SetEngineState`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="setenginestaterequest"></a>`tiyi.v1.SetEngineStateRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `engine_state` | `engineState` | [`EngineState`](common.md#enginestate) | singular | — |

**Response** — <a id="setenginestateresponse"></a>`tiyi.v1.SetEngineStateResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The mutation is committed. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### PolicyService.SetActiveCrsRuleset

- **Procedure** `POST /tiyi.v1.PolicyService/SetActiveCrsRuleset`
- **Kind** unary
- **Auth** (`policy:crs:write`)

**Request** — <a id="setactivecrsrulesetrequest"></a>`tiyi.v1.SetActiveCrsRulesetRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `crs_ruleset_id` | `crsRulesetId` | `string` | singular | — |

**Response** — <a id="setactivecrsrulesetresponse"></a>`tiyi.v1.SetActiveCrsRulesetResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The mutation is committed. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### PolicyService.PreviewSecLang

- **Procedure** `POST /tiyi.v1.PolicyService/PreviewSecLang`
- **Kind** unary
- **Auth** (`policy:preview`)

**Request** — <a id="previewseclangrequest"></a>`tiyi.v1.PreviewSecLangRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `candidate` | `candidate` | [`Policy`](#policy) | singular | — |
| `site_id` | `siteId` | `string` | singular | Optional site id: when set, the compiler layers the site's site_policy_override (if any) on top of the policy before rendering the SecLang bundle. Used by the "preview effective policy for this site" UI. See WAF_POLICY_DESIGN.md § 3.2. |

**Response** — <a id="previewseclangresponse"></a>`tiyi.v1.PreviewSecLangResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `seclang` | `seclang` | `string` | singular | — |
| `warnings` | `warnings` | `string` | repeated | — |

### PolicyService.PreviewCrsImpact

- **Procedure** `POST /tiyi.v1.PolicyService/PreviewCrsImpact`
- **Kind** unary
- **Auth** (`policy:preview`)

**Request** — <a id="previewcrsimpactrequest"></a>`tiyi.v1.PreviewCrsImpactRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `crs_ruleset_id` | `crsRulesetId` | `string` | singular | — |

**Response** — <a id="previewcrsimpactresponse"></a>`tiyi.v1.PreviewCrsImpactResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `enabled_rule_count` | `enabledRuleCount` | `int32` | singular | — |
| `disabled_rule_count` | `disabledRuleCount` | `int32` | singular | — |
| `warnings` | `warnings` | `string` | repeated | — |
| `added_rule_ids` | `addedRuleIds` | `int32` | repeated | Rule ids present in the candidate ruleset but not in the currently bound one. Sorted ascending. |
| `removed_rule_ids` | `removedRuleIds` | `int32` | repeated | Rule ids present in the currently bound ruleset but not in the candidate. Sorted ascending. |
| `orphaned_overrides` | `orphanedOverrides` | [`PreviewCrsImpactOrphanedOverride`](#previewcrsimpactorphanedoverride) | repeated | Overrides whose CRS rule id no longer exists in the candidate ruleset. Sorted by crs_rule_id. |
| `changed_rules` | `changedRules` | [`PreviewCrsChangedRule`](#previewcrschangedrule) | repeated | — |
| `review_token` | `reviewToken` | `string` | singular | — |
| `compilation_succeeded` | `compilationSucceeded` | `bool` | singular | False means counts are unavailable, not zero enabled/disabled rules. |

### PolicyService.TestPolicy

- **Procedure** `POST /tiyi.v1.PolicyService/TestPolicy`
- **Kind** unary
- **Auth** (`policy:test`)

**Request** — <a id="testpolicyrequest"></a>`tiyi.v1.TestPolicyRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `method` | `method` | `string` | singular | — |
| `url` | `url` | `string` | singular | — |
| `headers` | `headers` | map&lt;`string`, `string`&gt; | map | — |
| `body` | `body` | `bytes` | singular | _base64-encoded JSON string._ |
| `protocol` | `protocol` | `string` | singular | — |
| `site_id` | `siteId` | `string` | singular | Optional site overlay. Must reference this policy and have WAF enabled. |
| `client_ip` | `clientIp` | `string` | singular | Explicit simulation inputs; no trusted-proxy resolution is performed. |
| `peer_ip` | `peerIp` | `string` | singular | — |
| `response` | `response` | [`TestPolicyResponseSample`](#testpolicyresponsesample) | singular | — |

**Response** — <a id="testpolicyresponse"></a>`tiyi.v1.TestPolicyResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `response_evaluation` | `responseEvaluation` | `string` | singular | not_provided, not_reached, headers_inspected, or body_inspected. |
| `response_body_inspection` | `responseBodyInspection` | [`ResponseBodyInspection`](#responsebodyinspection) | singular | — |
| `request_inspection` | `requestInspection` | [`RequestInspection`](#requestinspection) | singular | — |
| `blocked` | `blocked` | `bool` | singular | — |
| `status` | `status` | `int32` | singular | — |
| `matched_rule_ids` | `matchedRuleIds` | `string` | repeated | — |
| `transaction` | `transaction` | `google.protobuf.Struct` | singular | _free-form JSON object._ |
| `matched_rules` | `matchedRules` | [`TestPolicyMatchedRule`](#testpolicymatchedrule) | repeated | Detailed per-rule breakdown including score contributions. Sorted by phase, then rule_id ascending for stable output. |
| `total_inbound_score` | `totalInboundScore` | `int32` | singular | Actual CRS blocking_inbound_anomaly_score from this transaction. Zero if evaluation did not reach the CRS blocking-score aggregation. |
| `rule_traces` | `ruleTraces` | [`RuleEvaluationTrace`](#ruleevaluationtrace) | repeated | Actual generated-edge evidence. No input values or physical helper IDs. |

### PolicyService.ListPolicyTemplates

- **Procedure** `POST /tiyi.v1.PolicyService/ListPolicyTemplates`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listpolicytemplatesrequest"></a>`tiyi.v1.ListPolicyTemplatesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |

**Response** — <a id="listpolicytemplatesresponse"></a>`tiyi.v1.ListPolicyTemplatesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`Policy`](#policy) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### PolicyService.ListPolicyVersions

- **Procedure** `POST /tiyi.v1.PolicyService/ListPolicyVersions`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listpolicyversionsrequest"></a>`tiyi.v1.ListPolicyVersionsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |
| `summary_only` | `summaryOnly` | `bool` | singular | Return changes and authors without snapshots. Up to 50 items per page. |
| `history_filter` | `historyFilter` | [`PolicyHistoryFilter`](#policyhistoryfilter) | singular | Requires summary_only. Search reads newest first using a revision cursor. |

**Response** — <a id="listpolicyversionsresponse"></a>`tiyi.v1.ListPolicyVersionsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`PolicyVersion`](#policyversion) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |
| `current_revision` | `currentRevision` | `int64` | singular | Saved revision at the time of the summary read, independent of delivery. _JSON string (64-bit ints are quoted)._ |
| `history_page` | `historyPage` | [`PolicyHistoryPage`](#policyhistorypage) | singular | Present for a filtered read. Page.total counts all versions of the policy. |

### PolicyService.GetPolicyDelivery

- **Procedure** `POST /tiyi.v1.PolicyService/GetPolicyDelivery`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getpolicydeliveryrequest"></a>`tiyi.v1.GetPolicyDeliveryRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |

**Response** — <a id="getpolicydeliveryresponse"></a>`tiyi.v1.GetPolicyDeliveryResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `status` | `status` | `string` | singular | unused, unassigned, queued, publishing, failed, unverified or confirmed. |
| `targets` | `targets` | [`PolicyDeliveryTarget`](#policydeliverytarget) | repeated | — |
| `retry_token` | `retryToken` | `string` | singular | Present only for a retryable controller publication failure. |
| `sites_visible` | `sitesVisible` | `bool` | singular | — |
| `active_sites` | `activeSites` | `int32` | singular | — |
| `unassigned_sites` | `unassignedSites` | `int32` | singular | — |

### PolicyService.RetryPolicyDelivery

- **Procedure** `POST /tiyi.v1.PolicyService/RetryPolicyDelivery`
- **Kind** unary
- **Auth** `policy:read` and `policy:write` and `agent:read` and `agent:write`

**Request** — <a id="retrypolicydeliveryrequest"></a>`tiyi.v1.RetryPolicyDeliveryRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `retry_token` | `retryToken` | `string` | singular | Use one token from GetPolicyDelivery. A stale attempt returns ABORTED. |

**Response** — <a id="retrypolicydeliveryresponse"></a>`tiyi.v1.RetryPolicyDeliveryResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `republication` | `republication` | `bool` | singular | True when retrying the entire failed configuration publication. |

### PolicyService.GetPolicyVersion

- **Procedure** `POST /tiyi.v1.PolicyService/GetPolicyVersion`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getpolicyversionrequest"></a>`tiyi.v1.GetPolicyVersionRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="getpolicyversionresponse"></a>`tiyi.v1.GetPolicyVersionResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `version` | `version` | [`PolicyVersion`](#policyversion) | singular | — |

### PolicyService.PreviewPolicyRollback

- **Procedure** `POST /tiyi.v1.PolicyService/PreviewPolicyRollback`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="previewpolicyrollbackrequest"></a>`tiyi.v1.PreviewPolicyRollbackRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `version_id` | `versionId` | `string` | singular | — |
| `selection` | `selection` | [`PolicyRollbackSelection`](#policyrollbackselection) | singular | — |
| `change_offset` | `changeOffset` | `uint32` | singular | Skip this many changes per section to browse more choices. Nonzero offsets are read-only, cannot include a selection and issue no token. |
| `undo` | `undo` | `bool` | singular | Interpret version_id as the save to reverse, even if it is current. Preserve unrelated edits and later changes to the same items. |
| `recover_fields` | `recoverFields` | `bool` | singular | With undo, browse settings in protected rules or preview selected fields. Browsing never issues a confirmation token. |
| `rule_id` | `ruleId` | `string` | singular | Browse one rule in a save, even in large batches. Requires undo. No token is issued. Preview the returned selection keys separately. |
| `rule_kind` | `ruleKind` | `string` | singular | — |
| `comparison_version_id` | `comparisonVersionId` | `string` | singular | With a selection from a structured comparison, this is the current right-hand version. version_id names the earlier source. |

**Response** — <a id="previewpolicyrollbackresponse"></a>`tiyi.v1.PreviewPolicyRollbackResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `version_id` | `versionId` | `string` | singular | — |
| `current_revision` | `currentRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `target_revision` | `targetRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `current_name` | `currentName` | `string` | singular | — |
| `sections` | `sections` | [`PolicyRollbackSection`](#policyrollbacksection) | repeated | — |
| `sites_visible` | `sitesVisible` | `bool` | singular | — |
| `active_sites` | `activeSites` | `int32` | singular | — |
| `inactive_sites` | `inactiveSites` | `int32` | singular | — |
| `active_site_names` | `activeSiteNames` | `string` | repeated | — |
| `reminders_kept` | `remindersKept` | `int32` | singular | — |
| `reminders_reset` | `remindersReset` | `int32` | singular | — |
| `crs_version` | `crsVersion` | `string` | singular | — |
| `shared_ip_lists` | `sharedIpLists` | `int32` | singular | — |
| `exclusion_plugins` | `exclusionPlugins` | `int32` | singular | — |
| `blocked_reason` | `blockedReason` | `string` | singular | Nonempty when restore is blocked, including when nothing would change. |
| `preview_token` | `previewToken` | `string` | singular | — |
| `selected_changes` | `selectedChanges` | `uint32` | singular | Positive only for a preview restricted to individual changes. |
| `change_offset` | `changeOffset` | `uint32` | singular | — |
| `undo_revision` | `undoRevision` | `int64` | singular | In undo mode version_id names this save and target_revision is its immediate predecessor. Only reversible changes appear in sections. _JSON string (64-bit ints are quoted)._ |
| `already_undone` | `alreadyUndone` | `uint32` | singular | Items from the save already back at their preceding values. |
| `later_changes` | `laterChanges` | [`PolicyRollbackSection`](#policyrollbacksection) | repeated | Later edits kept intact, with up to three examples per section. |
| `recover_fields` | `recoverFields` | `bool` | singular | In this mode each change in sections represents one selectable field. |
| `recoverable_fields` | `recoverableFields` | `uint32` | singular | Total number of offered fields across all protected rules. |
| `comparison_version_id` | `comparisonVersionId` | `string` | singular | — |

### PolicyService.RollbackPolicy

- **Procedure** `POST /tiyi.v1.PolicyService/RollbackPolicy`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="rollbackpolicyrequest"></a>`tiyi.v1.RollbackPolicyRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `version_id` | `versionId` | `string` | singular | — |
| `expected_preview_token` | `expectedPreviewToken` | `string` | singular | Required. Re-preview after any conflict. |
| `selection` | `selection` | [`PolicyRollbackSelection`](#policyrollbackselection) | singular | Repeat the same selection as the confirmed preview. |
| `undo` | `undo` | `bool` | singular | Must match the preview. In undo mode version_id is the save to reverse. |
| `recover_fields` | `recoverFields` | `bool` | singular | Requires undo and the exact explicit selection from the recovery preview. |
| `comparison_version_id` | `comparisonVersionId` | `string` | singular | Repeat the current saved version from the comparison preview. |

**Response** — <a id="rollbackpolicyresponse"></a>`tiyi.v1.RollbackPolicyResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy` | `policy` | [`Policy`](#policy) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The new revision is committed even if applying it failed. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### PolicyService.DiffPolicyVersions

- **Procedure** `POST /tiyi.v1.PolicyService/DiffPolicyVersions`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="diffpolicyversionsrequest"></a>`tiyi.v1.DiffPolicyVersionsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `left_version_id` | `leftVersionId` | `string` | singular | — |
| `right_version_id` | `rightVersionId` | `string` | singular | — |
| `comparison` | `comparison` | [`PolicyComparisonOptions`](#policycomparisonoptions) | singular | Request a structured comparison instead of full snapshots. |

**Response** — <a id="diffpolicyversionsresponse"></a>`tiyi.v1.DiffPolicyVersionsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `diff` | `diff` | [`JsonPatch`](common.md#jsonpatch) | singular | — |
| `comparison` | `comparison` | [`PolicyComparison`](#policycomparison) | singular | — |

## Messages

### ArgLimits

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `max_num_args` | `maxNumArgs` | `int32` | optional (explicit) | — |
| `arg_name_length` | `argNameLength` | `int32` | optional (explicit) | — |
| `arg_length` | `argLength` | `int32` | optional (explicit) | — |
| `total_arg_length` | `totalArgLength` | `int32` | optional (explicit) | — |
| `max_file_size` | `maxFileSize` | `int64` | optional (explicit) | _JSON string (64-bit ints are quoted)._ |
| `combined_file_sizes` | `combinedFileSizes` | `int64` | optional (explicit) | _JSON string (64-bit ints are quoted)._ |
| `argument_limit_action` | `argumentLimitAction` | [`ArgumentLimitAction`](#argumentlimitaction) | singular | Ordinary argument count/name/value/total excess: BLOCK returns 413; OBSERVE logs without blocking or contributing anomaly score. Unspecified selects BLOCK; the built-in Light template selects OBSERVE. Native multipart field and file limits always reject independently of this action. |

### BodyProcessorOverride

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `content_type_prefix` | `contentTypePrefix` | `string` | singular | Historical field name: the value is an exact media type. Matching accepts optional parameters after ';' but never adjacent subtype text. |
| `processor` | `processor` | [`BodyProcessor`](#bodyprocessor) | singular | — |

### CrsCoreSettings

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `blocking_paranoia_level` | `blockingParanoiaLevel` | `int32` | singular | — |
| `detection_paranoia_level` | `detectionParanoiaLevel` | `int32` | singular | — |
| `critical_anomaly_score` | `criticalAnomalyScore` | `int32` | singular | — |
| `error_anomaly_score` | `errorAnomalyScore` | `int32` | singular | — |
| `warning_anomaly_score` | `warningAnomalyScore` | `int32` | singular | — |
| `notice_anomaly_score` | `noticeAnomalyScore` | `int32` | singular | — |
| `inbound_anomaly_score_threshold` | `inboundAnomalyScoreThreshold` | `int32` | singular | — |
| `outbound_anomaly_score_threshold` | `outboundAnomalyScoreThreshold` | `int32` | singular | — |
| `reporting_level` | `reportingLevel` | `int32` | optional (explicit) | Presence is required because 0 is a valid value ("reporting disabled"), while an omitted field inherits the CRS default of 4. |
| `early_blocking` | `earlyBlocking` | `bool` | singular | — |
| `enforce_bodyproc_urlencoded` | `enforceBodyprocUrlencoded` | `bool` | singular | — |
| `crs_validate_utf8_encoding` | `crsValidateUtf8Encoding` | `bool` | singular | — |
| `crs_skip_response_analysis` | `crsSkipResponseAnalysis` | `bool` | optional (explicit) | — |
| `enable_default_collections` | `enableDefaultCollections` | `bool` | optional (explicit) | Tri-state: unset = inherit the CRS default (off), explicit true/false = force tx.enable_default_collections=1\|0. Presence tracking (proto3 optional) is required so an explicit "off" survives protojson's EmitUnpopulated=false round-trip. |
| `sampling_percentage` | `samplingPercentage` | `int32` | optional (explicit) | Presence is required because 0% is a valid emergency bypass value, while an omitted field inherits the CRS default of 100%. |
| `response_body_access` | `responseBodyAccess` | `bool` | optional (explicit) | — |
| `response_body_limit` | `responseBodyLimit` | `int64` | optional (explicit) | _JSON string (64-bit ints are quoted)._ |
| `response_body_mime_types` | `responseBodyMimeTypes` | `string` | repeated | — |
| `request_body_limit` | `requestBodyLimit` | `int64` | optional (explicit) | Ordinary body inspection budget: 1..4194304 bytes (default 64 KiB). Multipart uploads use independent limits. request_body_limit_action controls excess. _JSON string (64-bit ints are quoted)._ |
| `request_body_limit_enabled` | `requestBodyLimitEnabled` | `bool` | optional (explicit) | — |
| `crs_xml_attribute_inspection` | `crsXmlAttributeInspection` | `bool` | optional (explicit) | Enables CRS XML attribute inspection and avoids CRS 901181's expensive per-request dynamic target removals when enabled. |
| `request_body_limit_action` | `requestBodyLimitAction` | [`RequestBodyLimitAction`](#requestbodylimitaction) | singular | BLOCK rejects excess with 413. OBSERVE records excess, inspects at most the configured prefix and forwards the full body unless another rule blocks. Unspecified selects BLOCK; the built-in Light template selects OBSERVE. |

### HttpPolicy

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `allowed_methods` | `allowedMethods` | `string` | repeated | — |
| `allowed_request_content_types` | `allowedRequestContentTypes` | `string` | repeated | — |
| `allowed_request_content_charsets` | `allowedRequestContentCharsets` | `string` | repeated | — |
| `allowed_http_versions` | `allowedHttpVersions` | `string` | repeated | Canonical values: HTTP/1.0, HTTP/1.1, HTTP/2, HTTP/3. |
| `restricted_extensions` | `restrictedExtensions` | `string` | repeated | — |
| `restricted_headers_basic` | `restrictedHeadersBasic` | `string` | repeated | — |
| `restricted_headers_extended` | `restrictedHeadersExtended` | `string` | repeated | — |
| `body_processor_overrides` | `bodyProcessorOverrides` | [`BodyProcessorOverride`](#bodyprocessoroverride) | repeated | — |
| `allow_method_override_parameter` | `allowMethodOverrideParameter` | `bool` | singular | — |
| `disallowed_content_type_action` | `disallowedContentTypeAction` | [`HttpPolicyViolationAction`](#httppolicyviolationaction) | singular | Controls CRS 920420 when a syntactically valid Content-Type is outside allowed_request_content_types. Unspecified preserves the blocking CRS default so existing policies do not change during upgrades. |
| `request_body_parse_failure_action` | `requestBodyParseFailureAction` | [`HttpPolicyViolationAction`](#httppolicyviolationaction) | singular | Controls the generated REQBODY_ERROR guard after a selected JSON/XML parser rejects the body. Multipart strict validation and resource limits remain hard failures regardless of this compatibility setting. |

### Policy

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `tenant_id` | `tenantId` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `crs_ruleset_id` | `crsRulesetId` | `string` | singular | — |
| `engine_state` | `engineState` | [`EngineState`](common.md#enginestate) | singular | — |
| `blocking_mode` | `blockingMode` | [`BlockingMode`](common.md#blockingmode) | singular | — |
| `is_template` | `isTemplate` | `bool` | singular | — |
| `is_default` | `isDefault` | `bool` | singular | — |
| `builtin` | `builtin` | `bool` | singular | — |
| `status` | `status` | `string` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `bundle_sha256` | `bundleSha256` | `string` | singular | — |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `crs_core` | `crsCore` | [`CrsCoreSettings`](#crscoresettings) | singular | — |
| `http_policy` | `httpPolicy` | [`HttpPolicy`](#httppolicy) | singular | — |
| `arg_limits` | `argLimits` | [`ArgLimits`](#arglimits) | singular | — |
| `plugins` | `plugins` | [`PolicyPlugin`](#policyplugin) | repeated | — |

### PolicyComparison

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `left` | `left` | [`PolicyComparisonSide`](#policycomparisonside) | singular | — |
| `right` | `right` | [`PolicyComparisonSide`](#policycomparisonside) | singular | — |
| `total_changes` | `totalChanges` | `uint32` | singular | Counts are for the complete comparison before filtering. |
| `weakened` | `weakened` | `uint32` | singular | — |
| `strengthened` | `strengthened` | `uint32` | singular | — |
| `review` | `review` | `uint32` | singular | — |
| `neutral` | `neutral` | `uint32` | singular | — |
| `matched_changes` | `matchedChanges` | `uint32` | singular | — |
| `offset` | `offset` | `uint32` | singular | — |
| `sections` | `sections` | [`PolicyRollbackSection`](#policyrollbacksection) | repeated | — |
| `can_restore` | `canRestore` | `bool` | singular | Only an earlier version of this policy compared with its current saved and live state can provide keys for a selective restore. |

### PolicyComparisonOptions

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `query` | `query` | `string` | singular | — |
| `kind` | `kind` | `string` | singular | — |
| `impact` | `impact` | `string` | singular | weakened, strengthened, review or neutral. |
| `offset` | `offset` | `uint32` | singular | Skip this many matches across all sections. Up to 20 changes per page. |

### PolicyComparisonSide

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `version_id` | `versionId` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `current_revision` | `currentRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |

### PolicyDeliveryTarget

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `local` | `local` | `bool` | singular | — |
| `name` | `name` | `string` | singular | Remote names require agent:read. |
| `status` | `status` | `string` | singular | waiting, awaiting_grant, confirmed, failed, blocked or unverified. |
| `confirmed_at` | `confirmedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `retry_token` | `retryToken` | `string` | singular | Present only for a retryable remote failure on this exact attempt. |

### PolicyDescriptionReceipt

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `request_id` | `requestId` | `string` | singular | — |
| `policy_revision` | `policyRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `status` | `status` | `string` | singular | — |
| `targets_total` | `targetsTotal` | `int32` | singular | — |
| `targets_applied` | `targetsApplied` | `int32` | singular | — |
| `local_applied` | `localApplied` | `bool` | singular | — |

### PolicyHistoryActor

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |

### PolicyHistoryFilter

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `query` | `query` | `string` | singular | Case-insensitive substring of the old or new label, path or rule number. |
| `kind` | `kind` | `string` | singular | — |
| `field` | `field` | `string` | singular | — |
| `rule_id` | `ruleId` | `string` | singular | Stable row ID, paired with a rule kind. |
| `actor_id` | `actorId` | `string` | singular | — |
| `local_admin` | `localAdmin` | `bool` | singular | — |
| `time_range` | `timeRange` | [`TimeRange`](common.md#timerange) | singular | — |
| `before_revision` | `beforeRevision` | `int64` | singular | Exclusive upper bound from the preceding search response. _JSON string (64-bit ints are quoted)._ |
| `version_id` | `versionId` | `string` | singular | Restrict to one save to page through all its matching changes. |
| `change_offset` | `changeOffset` | `uint32` | singular | — |

### PolicyHistoryPage

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `next_before_revision` | `nextBeforeRevision` | `int64` | singular | Omitted at the end. Continue even when the current batch has no matches. _JSON string (64-bit ints are quoted)._ |
| `scanned` | `scanned` | `uint32` | singular | — |
| `gaps` | `gaps` | `uint32` | singular | — |
| `actors` | `actors` | [`PolicyHistoryActor`](#policyhistoryactor) | repeated | Named operators for the policy. Use local_admin for socket saves. |

### PolicyPlugin

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `plugin_id` | `pluginId` | `string` | singular | — |
| `enabled` | `enabled` | `bool` | singular | — |
| `config` | `config` | `google.protobuf.Struct` | singular | _free-form JSON object._ |

### PolicyRecoveryField

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `field` | `field` | `string` | singular | — |
| `original` | `original` | `string` | singular | — |
| `saved` | `saved` | `string` | singular | — |
| `current` | `current` | `string` | singular | — |
| `recoverable` | `recoverable` | `bool` | singular | The field changed in the chosen save and can be selected for recovery. |

### PolicyRollbackChange

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `label` | `label` | `string` | singular | — |
| `operation` | `operation` | `string` | singular | — |
| `before` | `before` | `string` | singular | — |
| `after` | `after` | `string` | singular | — |
| `fields` | `fields` | `string` | repeated | — |
| `selection_key` | `selectionKey` | `string` | singular | Opaque key for a reviewed restore. Absent in ordinary history. |
| `details` | `details` | [`PolicyRollbackFieldChange`](#policyrollbackfieldchange) | repeated | Safe field comparisons, including multi-field changes. No runtime keys. |
| `site_scoped` | `siteScoped` | `bool` | singular | Site names in labels require site:read. Scope is always available. |
| `comparison` | `comparison` | [`PolicyRecoveryField`](#policyrecoveryfield) | repeated | Values from the predecessor, chosen save and current policy. |
| `rule_id` | `ruleId` | `string` | singular | Stable identity for rule history and undo. Never a selection key. |
| `impact` | `impact` | `string` | singular | Direction of the change in a structured comparison. |

### PolicyRollbackFieldChange

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `field` | `field` | `string` | singular | — |
| `before` | `before` | `string` | singular | — |
| `after` | `after` | `string` | singular | — |

### PolicyRollbackSection

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `kind` | `kind` | `string` | singular | — |
| `added` | `added` | `int32` | singular | — |
| `modified` | `modified` | `int32` | singular | — |
| `removed` | `removed` | `int32` | singular | — |
| `changes` | `changes` | [`PolicyRollbackChange`](#policyrollbackchange) | repeated | Bounded examples. Totals always cover the whole section. |

### PolicyRollbackSelection

Omit selection to restore the entire version. An explicit selection requires 1 to 100 distinct keys from the same live comparison.

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `keys` | `keys` | `string` | repeated | — |

### PolicyVersion

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `policy_id` | `policyId` | `string` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `bundle_sha256` | `bundleSha256` | `string` | singular | — |
| `snapshot` | `snapshot` | `google.protobuf.Struct` | singular | _free-form JSON object._ |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `created_by` | `createdBy` | `string` | singular | — |
| `summary` | `summary` | [`PolicyVersionSummary`](#policyversionsummary) | singular | Present instead of snapshot for summary-only history requests. |

### PolicyVersionSummary

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `state` | `state` | `string` | singular | initial, baseline, compared, missing_previous or incomplete. A baseline preserves live rules from before version tracking. |
| `previous_revision` | `previousRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `actor_name` | `actorName` | `string` | singular | — |
| `local_admin` | `localAdmin` | `bool` | singular | — |
| `restored_from_revision` | `restoredFromRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `engine_state` | `engineState` | `string` | singular | — |
| `crs_version` | `crsVersion` | `string` | singular | — |
| `sections` | `sections` | [`PolicyRollbackSection`](#policyrollbacksection) | repeated | From the preceding revision to this one. Counts are complete and each section includes at most three examples. |
| `restored_changes` | `restoredChanges` | `uint32` | singular | Positive only when the operator restored individual changes. |
| `undone_revision` | `undoneRevision` | `int64` | singular | The save reversed by Undo. restored_from_revision names its predecessor. _JSON string (64-bit ints are quoted)._ |
| `total_changes` | `totalChanges` | `uint32` | singular | In search results, sections count matches. This counts the entire save. |

### PreviewCrsChangedRule

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule_id` | `ruleId` | `int32` | singular | — |
| `changes` | `changes` | [`PreviewCrsRuleChange`](#previewcrsrulechange) | repeated | — |

### PreviewCrsImpactOrphanedOverride

PreviewCrsImpactOrphanedOverride describes a policy override that references a CRS rule id which does not exist in the candidate ruleset. These are the entries the operator must address (remove, remap, or convert to a custom rule) before promoting the ruleset.

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `override_id` | `overrideId` | `string` | singular | The override's own id in policy storage (rule_override.id). |
| `crs_rule_id` | `crsRuleId` | `int32` | singular | The CRS rule id the override targets. |
| `summary` | `summary` | `string` | singular | Short human-readable description, e.g. "disable rule 942100". |

### PreviewCrsRuleChange

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `field` | `field` | `string` | singular | phase \| targets \| condition \| transforms \| score \| action \| severity \| paranoia \| order \| source |
| `before` | `before` | `string` | singular | — |
| `after` | `after` | `string` | singular | — |

### RequestInspection

Value-free outcome of the saved site's native request-control simulation.

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `scope` | `scope` | `string` | singular | site \| policy_only |
| `waf_reached` | `wafReached` | `bool` | singular | — |
| `downstream_reached` | `downstreamReached` | `bool` | singular | — |
| `body_processor` | `bodyProcessor` | `string` | singular | — |
| `body_outcome` | `bodyOutcome` | `string` | singular | — |
| `body_complete` | `bodyComplete` | `bool` | singular | — |
| `schema_state` | `schemaState` | `string` | singular | — |
| `schema_reason` | `schemaReason` | `string` | singular | — |
| `decisions` | `decisions` | [`TestProtectionDecision`](#testprotectiondecision) | repeated | — |
| `context_sha256` | `contextSha256` | `string` | singular | — |
| `site_name` | `siteName` | `string` | singular | — |
| `native_ip_reached` | `nativeIpReached` | `bool` | singular | — |

### ResponseBodyInspection

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `state` | `state` | `string` | singular | inspected, incomplete, or not_inspected. Independent of rule matches. |
| `reason` | `reason` | `string` | singular | Complete-input qualification or the reason the body was unavailable. |
| `buffered_bytes` | `bufferedBytes` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |

### RuleConditionEvaluation

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `path` | `path` | `string` | singular | — |
| `state` | `state` | `string` | singular | matched, not_matched, short_circuited, not_observed, or incomplete. |
| `target` | `target` | `string` | singular | — |
| `operator` | `operator` | `string` | singular | — |
| `kind` | `kind` | `string` | singular | — |
| `selector` | `selector` | `string` | singular | Configured literal selector, never a value extracted from traffic. |
| `operand` | `operand` | `string` | singular | Configured predicate operand, never an observed request value. |
| `negated` | `negated` | `bool` | singular | — |

### RuleEvaluationTrace

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule_id` | `ruleId` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `coverage` | `coverage` | `string` | singular | observed, logical_only, incomplete, or not_observed. |
| `matched` | `matched` | `bool` | singular | — |
| `reason` | `reason` | `string` | singular | — |
| `nodes` | `nodes` | [`RuleConditionEvaluation`](#ruleconditionevaluation) | repeated | — |

### TestPolicyMatchedRule

TestPolicyMatchedRule breaks down one rule that matched during a policy test. Closes WAF_POLICY_DESIGN § 7.14 / deep-review item #12 — operators can now see WHICH rules contributed to a block, their score contribution, and their tags (so they know whether the match was CRS critical/error/warning).

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule_id` | `ruleId` | `int32` | singular | The SecLang rule id. |
| `phase` | `phase` | `int32` | singular | CRS phase the rule ran in (1..5). |
| `message` | `message` | `string` | singular | Macro-expanded message (first MatchData message, or the rule's own message line). |
| `severity` | `severity` | `string` | singular | CRS severity ("CRITICAL", "ERROR", "WARNING", "NOTICE", …). |
| `tags` | `tags` | `string` | repeated | Rule tags, if any (e.g. "attack-sqli", "language-sql"). |
| `severity_score` | `severityScore` | `int32` | singular | Severity-based reference value, not the rule's measured contribution. The authoritative aggregate is TestPolicyResponse.total_inbound_score. |
| `disruptive` | `disruptive` | `bool` | singular | Whether this rule produced the transaction's final interruption. |
| `file` | `file` | `string` | singular | Source file + line for debugging. |
| `line` | `line` | `int32` | singular | — |

### TestPolicyResponseSample

Explicit response fixture. No upstream request is made.

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `status` | `status` | `int32` | singular | Final status: 200..599. Zero is invalid; upgrades are not simulated. |
| `headers` | `headers` | map&lt;`string`, `string`&gt; | map | — |
| `body` | `body` | `bytes` | optional (explicit) | Presence distinguishes an omitted body from an explicitly empty entity. _base64-encoded JSON string._ |
| `body_truncated` | `bodyTruncated` | `bool` | singular | Mark a captured prefix as incomplete; it cannot qualify Boolean NOT. |

### TestProtectionDecision

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `source` | `source` | `string` | singular | — |
| `action` | `action` | `string` | singular | — |
| `reason` | `reason` | `string` | singular | — |
| `status` | `status` | `int32` | singular | — |
| `terminal` | `terminal` | `bool` | singular | — |

## Enums

### ArgumentLimitAction

| Value | Number | Description |
|---|---|---|
| `ARGUMENT_LIMIT_ACTION_UNSPECIFIED` | 0 | — |
| `ARGUMENT_LIMIT_ACTION_BLOCK` | 1 | — |
| `ARGUMENT_LIMIT_ACTION_OBSERVE` | 2 | — |

### BodyProcessor

| Value | Number | Description |
|---|---|---|
| `BODY_PROCESSOR_UNSPECIFIED` | 0 | — |
| `BODY_PROCESSOR_JSON` | 1 | — |
| `BODY_PROCESSOR_XML` | 2 | — |
| `BODY_PROCESSOR_URLENCODED` | 3 | — |
| `BODY_PROCESSOR_RAW` | 4 | — |

### HttpPolicyViolationAction

| Value | Number | Description |
|---|---|---|
| `HTTP_POLICY_VIOLATION_ACTION_UNSPECIFIED` | 0 | — |
| `HTTP_POLICY_VIOLATION_ACTION_BLOCK` | 1 | — |
| `HTTP_POLICY_VIOLATION_ACTION_OBSERVE` | 2 | — |

### PolicyLayerKind

| Value | Number | Description |
|---|---|---|
| `POLICY_LAYER_KIND_UNSPECIFIED` | 0 | — |
| `POLICY_LAYER_KIND_CRS_CORE` | 1 | — |
| `POLICY_LAYER_KIND_HTTP_POLICY` | 2 | — |
| `POLICY_LAYER_KIND_ARG_LIMITS` | 3 | — |
| `POLICY_LAYER_KIND_IP_LIST_BINDINGS` | 5 | — |
| `POLICY_LAYER_KIND_PLUGINS` | 6 | — |

### RequestBodyLimitAction

| Value | Number | Description |
|---|---|---|
| `REQUEST_BODY_LIMIT_ACTION_UNSPECIFIED` | 0 | — |
| `REQUEST_BODY_LIMIT_ACTION_BLOCK` | 1 | — |
| `REQUEST_BODY_LIMIT_ACTION_OBSERVE` | 2 | — |
