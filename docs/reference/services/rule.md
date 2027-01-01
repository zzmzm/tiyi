<!-- v3.8.5 public API reference, derived from the protobuf contract. -->

# rule.proto — Rule primitives shared by policy services

Schema: `tiyi.v1` · `rule.proto` · [English guide](../../en/api.md) · [中文指南](../../zh/api.md) · [Full RPC index](../rpc-index.md)

## Services

### RuleOverrideService

| RPC | Kind | Required permission |
|---|---|---|
| [`PreviewRuleOverrideBatch`](#ruleoverrideservicepreviewruleoverridebatch) | unary | (`policy:read`) |
| [`PreviewRuleOverride`](#ruleoverrideservicepreviewruleoverride) | unary | (`policy:read`) |
| [`ListRuleOverrides`](#ruleoverrideservicelistruleoverrides) | unary | (`policy:read`) |
| [`GetRuleOverride`](#ruleoverrideservicegetruleoverride) | unary | (`policy:read`) |
| [`GetRuleOverrideReview`](#ruleoverrideservicegetruleoverridereview) | unary | (`policy:read`) |
| [`ScheduleRuleOverrideReview`](#ruleoverrideservicescheduleruleoverridereview) | unary | (`policy:rule:override`) |
| [`UpsertRuleOverride`](#ruleoverrideserviceupsertruleoverride) | unary | (`policy:rule:override`) |
| [`DeleteRuleOverride`](#ruleoverrideservicedeleteruleoverride) | unary | (`policy:rule:override`) |
| [`BulkUpsertRuleOverrides`](#ruleoverrideservicebulkupsertruleoverrides) | unary | (`policy:rule:override`) |
| [`ListCrsRulesForPolicy`](#ruleoverrideservicelistcrsrulesforpolicy) | unary | (`policy:read`) |

### CustomRuleService

| RPC | Kind | Required permission |
|---|---|---|
| [`ListCustomRules`](#customruleservicelistcustomrules) | unary | (`policy:read`) |
| [`GetCustomRule`](#customruleservicegetcustomrule) | unary | (`policy:read`) |
| [`GetCustomRuleHistory`](#customruleservicegetcustomrulehistory) | unary | `policy:read` and `log:read` |
| [`CreateCustomRule`](#customruleservicecreatecustomrule) | unary | (`policy:custom:write`) |
| [`UpdateCustomRule`](#customruleserviceupdatecustomrule) | unary | (`policy:custom:write`) |
| [`DeleteCustomRule`](#customruleservicedeletecustomrule) | unary | (`policy:custom:write`) |
| [`ReorderCustomRules`](#customruleservicereordercustomrules) | unary | (`policy:custom:write`) |
| [`PreviewCustomRule`](#customruleservicepreviewcustomrule) | unary | (`policy:preview`) |
| [`AnalyzeCustomRuleExpression`](#customruleserviceanalyzecustomruleexpression) | unary | (`policy:read`) |
| [`TestCustomRuleCandidate`](#customruleservicetestcustomrulecandidate) | unary | `policy:read` and `policy:preview` |
| [`ListCustomRuleTemplates`](#customruleservicelistcustomruletemplates) | unary | (`policy:read`) |
| [`CreateFromTemplate`](#customruleservicecreatefromtemplate) | unary | (`policy:custom:write`) |

### IpListService

| RPC | Kind | Required permission |
|---|---|---|
| [`ListIpLists`](#iplistservicelistiplists) | unary | (`policy:read`) |
| [`GetIpList`](#iplistservicegetiplist) | unary | (`policy:read`) |
| [`ListIpListEntries`](#iplistservicelistiplistentries) | unary | (`policy:read`) |
| [`CreateIpList`](#iplistservicecreateiplist) | unary | (`policy:iplist:write`) |
| [`UpdateIpList`](#iplistserviceupdateiplist) | unary | (`policy:iplist:write`) |
| [`DeleteIpList`](#iplistservicedeleteiplist) | unary | (`policy:iplist:write`) |
| [`ReplaceIpListEntries`](#iplistservicereplaceiplistentries) | unary | (`policy:iplist:write`) |
| [`CloneIpList`](#iplistservicecloneiplist) | unary | (`policy:iplist:write`) |
| [`GetIpListEditImpact`](#iplistservicegetiplisteditimpact) | unary | (`policy:read`) |
| [`CreateIpListSubscription`](#iplistservicecreateiplistsubscription) | unary | (`policy:iplist:source:write`) |
| [`UpdateIpListSubscription`](#iplistserviceupdateiplistsubscription) | unary | (`policy:iplist:source:write`) |
| [`TestIpListSource`](#iplistservicetestiplistsource) | unary | (`policy:iplist:source:write`) |
| [`SyncIpListNow`](#iplistservicesynciplistnow) | unary | (`policy:iplist:sync`) |
| [`PauseIpListSync`](#iplistservicepauseiplistsync) | unary | (`policy:iplist:sync`) |
| [`ResumeIpListSync`](#iplistserviceresumeiplistsync) | unary | (`policy:iplist:sync`) |
| [`ListIpListSyncRuns`](#iplistservicelistiplistsyncruns) | unary | (`policy:read`) |
| [`AcceptHeldIpListUpdate`](#iplistserviceacceptheldiplistupdate) | unary | (`policy:iplist:sync`) |
| [`DiscardHeldIpListUpdate`](#iplistservicediscardheldiplistupdate) | unary | (`policy:iplist:sync`) |
| [`AddEntries`](#iplistserviceaddentries) | unary | (`policy:iplist:write`) |
| [`RemoveEntries`](#iplistserviceremoveentries) | unary | (`policy:iplist:write`) |
| [`ExportCsv`](#iplistserviceexportcsv) | unary | (`policy:read`) |
| [`LookupIp`](#iplistservicelookupip) | unary | (`policy:read`) |
| [`LookupIpScopes`](#iplistservicelookupipscopes) | unary | (`policy:read`) |
| [`ListIpListBindings`](#iplistservicelistiplistbindings) | unary | (`policy:read`) |
| [`UpsertIpListBinding`](#iplistserviceupsertiplistbinding) | unary | (`policy:iplist:write`) |
| [`DeleteIpListBinding`](#iplistservicedeleteiplistbinding) | unary | (`policy:iplist:write`) |
| [`ListGlobalIpListBindings`](#iplistservicelistglobaliplistbindings) | unary | (`policy:read`) |
| [`UpsertGlobalIpListBinding`](#iplistserviceupsertglobaliplistbinding) | unary | (`policy:iplist:write`) |
| [`DeleteGlobalIpListBinding`](#iplistservicedeleteglobaliplistbinding) | unary | (`policy:iplist:write`) |
| [`ListIpListReferences`](#iplistservicelistiplistreferences) | unary | (`policy:read`) |
| [`ApplyIpList`](#iplistserviceapplyiplist) | unary | (`policy:iplist:write`) |

### CountryAccessService

CountryAccessService owns jurisdiction-aware access decisions. Country codes are structured ISO values backed by the active Country MMDB; they are never encoded as synthetic IP-list entries.

| RPC | Kind | Required permission |
|---|---|---|
| [`ListCountryAccessRules`](#countryaccessservicelistcountryaccessrules) | unary | (`policy:read`) |
| [`GetCountryAccessRule`](#countryaccessservicegetcountryaccessrule) | unary | (`policy:read`) |
| [`GetCountryCatalog`](#countryaccessservicegetcountrycatalog) | unary | (`policy:read`) |
| [`UpsertCountryAccessRule`](#countryaccessserviceupsertcountryaccessrule) | unary | (`policy:country:write`) |
| [`DeleteCountryAccessRule`](#countryaccessservicedeletecountryaccessrule) | unary | (`policy:country:write`) |

### RateLimitService

| RPC | Kind | Required permission |
|---|---|---|
| [`ListRateLimitEndpoints`](#ratelimitservicelistratelimitendpoints) | unary | (`policy:read`) |
| [`SubmitRateLimitEdit`](#ratelimitservicesubmitratelimitedit) | unary | (`policy:write`) |
| [`GetRateLimitEdit`](#ratelimitservicegetratelimitedit) | unary | (`policy:read`) |
| [`UpsertRateLimitEndpoint`](#ratelimitserviceupsertratelimitendpoint) | unary | (`policy:write`) |
| [`DeleteRateLimitEndpoint`](#ratelimitservicedeleteratelimitendpoint) | unary | (`policy:write`) |

### CrsService

| RPC | Kind | Required permission |
|---|---|---|
| [`ListCrsRulesets`](#crsservicelistcrsrulesets) | unary | (`policy:read`) |
| [`GetCrsRuleset`](#crsservicegetcrsruleset) | unary | (`policy:read`) |
| [`ListCrsRules`](#crsservicelistcrsrules) | unary | (`policy:read`) |
| [`GetCrsRule`](#crsservicegetcrsrule) | unary | (`policy:read`) |
| [`ListCrsCategories`](#crsservicelistcrscategories) | unary | (`policy:read`) |
| [`ListCrsTags`](#crsservicelistcrstags) | unary | (`policy:read`) |
| [`ListCrsPlugins`](#crsservicelistcrsplugins) | unary | (`policy:read`) |
| [`GetCrsPluginConfigSchema`](#crsservicegetcrspluginconfigschema) | unary | (`policy:read`) |
| [`ListCrsExclusionPlugins`](#crsservicelistcrsexclusionplugins) | unary | (`policy:read`) |
| [`GetCrsExclusionPlugin`](#crsservicegetcrsexclusionplugin) | unary | (`policy:read`) |
| [`ImportCrsExclusionPlugin`](#crsserviceimportcrsexclusionplugin) | unary | (`system:update:write`) |
| [`ListUpstreamCrsExclusionPluginReleases`](#crsservicelistupstreamcrsexclusionpluginreleases) | unary | (`system:update:read`) |
| [`ListPolicyExclusionPlugins`](#crsservicelistpolicyexclusionplugins) | unary | (`policy:read`) |
| [`UpsertPolicyExclusionPlugin`](#crsserviceupsertpolicyexclusionplugin) | unary | (`policy:write`) |
| [`DeletePolicyExclusionPlugin`](#crsservicedeletepolicyexclusionplugin) | unary | (`policy:write`) |

## RPCs

### RuleOverrideService.PreviewRuleOverrideBatch

Review a bounded group using the same planner as the atomic write.

- **Procedure** `POST /tiyi.v1.RuleOverrideService/PreviewRuleOverrideBatch`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="previewruleoverridebatchrequest"></a>`tiyi.v1.PreviewRuleOverrideBatchRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `overrides` | `overrides` | [`RuleOverride`](#ruleoverride) | repeated | — |

**Response** — <a id="previewruleoverridebatchresponse"></a>`tiyi.v1.PreviewRuleOverrideBatchResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `plan` | `plan` | [`RuleOverrideBatchPlan`](#ruleoverridebatchplan) | singular | — |

### RuleOverrideService.PreviewRuleOverride

- **Procedure** `POST /tiyi.v1.RuleOverrideService/PreviewRuleOverride`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="previewruleoverriderequest"></a>`tiyi.v1.PreviewRuleOverrideRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `override` | `override` | [`RuleOverride`](#ruleoverride) | singular | — |

**Response** — <a id="previewruleoverrideresponse"></a>`tiyi.v1.PreviewRuleOverrideResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `plan` | `plan` | [`RuleOverrideChangePlan`](#ruleoverridechangeplan) | singular | — |

### RuleOverrideService.ListRuleOverrides

- **Procedure** `POST /tiyi.v1.RuleOverrideService/ListRuleOverrides`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listruleoverridesrequest"></a>`tiyi.v1.ListRuleOverridesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |

**Response** — <a id="listruleoverridesresponse"></a>`tiyi.v1.ListRuleOverridesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`RuleOverride`](#ruleoverride) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### RuleOverrideService.GetRuleOverride

- **Procedure** `POST /tiyi.v1.RuleOverrideService/GetRuleOverride`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getruleoverriderequest"></a>`tiyi.v1.GetRuleOverrideRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="getruleoverrideresponse"></a>`tiyi.v1.GetRuleOverrideResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `override` | `override` | [`RuleOverride`](#ruleoverride) | singular | — |

### RuleOverrideService.GetRuleOverrideReview

Inspect current scope, retained activity and the effect of removal.

- **Procedure** `POST /tiyi.v1.RuleOverrideService/GetRuleOverrideReview`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getruleoverridereviewrequest"></a>`tiyi.v1.GetRuleOverrideReviewRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="getruleoverridereviewresponse"></a>`tiyi.v1.GetRuleOverrideReviewResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `override` | `override` | [`RuleOverride`](#ruleoverride) | singular | — |
| `review_token` | `reviewToken` | `string` | singular | — |
| `remaining_in_group` | `remainingInGroup` | `uint32` | singular | Other rows in the same detector and owner group that will stay in effect. |
| `inherited` | `inherited` | [`RuleOverride`](#ruleoverride) | repeated | Policy rows restored by removing the last site row. First 20 shown. |
| `inherited_count` | `inheritedCount` | `uint32` | singular | — |
| `traffic` | `traffic` | [`RuleOverrideTraffic`](#ruleoverridetraffic) | singular | — |

### RuleOverrideService.ScheduleRuleOverrideReview

Keep this revision and schedule a reminder without publishing a policy.

- **Procedure** `POST /tiyi.v1.RuleOverrideService/ScheduleRuleOverrideReview`
- **Kind** unary
- **Auth** (`policy:rule:override`)

**Request** — <a id="scheduleruleoverridereviewrequest"></a>`tiyi.v1.ScheduleRuleOverrideReviewRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `expected_review_token` | `expectedReviewToken` | `string` | singular | — |
| `days` | `days` | `uint32` | singular | Seven, 30 or 90 days from the decision. |

**Response** — <a id="scheduleruleoverridereviewresponse"></a>`tiyi.v1.ScheduleRuleOverrideReviewResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `reviewed_at` | `reviewedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `review_by` | `reviewBy` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### RuleOverrideService.UpsertRuleOverride

- **Procedure** `POST /tiyi.v1.RuleOverrideService/UpsertRuleOverride`
- **Kind** unary
- **Auth** (`policy:rule:override`)

**Request** — <a id="upsertruleoverriderequest"></a>`tiyi.v1.UpsertRuleOverrideRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `override` | `override` | [`RuleOverride`](#ruleoverride) | singular | Empty ID adds intent: compatible field exclusions merge, duplicates are no-ops. A persisted ID explicitly edits/moves that exception. |
| `expected_plan_token` | `expectedPlanToken` | `string` | singular | Bind the write to a preview. A stale/different draft is rejected. |

**Response** — <a id="upsertruleoverrideresponse"></a>`tiyi.v1.UpsertRuleOverrideResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `override` | `override` | [`RuleOverride`](#ruleoverride) | singular | — |
| `plan` | `plan` | [`RuleOverrideChangePlan`](#ruleoverridechangeplan) | singular | — |

### RuleOverrideService.DeleteRuleOverride

- **Procedure** `POST /tiyi.v1.RuleOverrideService/DeleteRuleOverride`
- **Kind** unary
- **Auth** (`policy:rule:override`)

**Request** — <a id="deleteruleoverriderequest"></a>`tiyi.v1.DeleteRuleOverrideRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `expected_review_token` | `expectedReviewToken` | `string` | optional (explicit) | Reviewed cleanup must match the current exception, reminder and configuration. |

**Response** — <a id="deleteruleoverrideresponse"></a>`tiyi.v1.DeleteRuleOverrideResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |
| `application_error` | `applicationError` | `string` | singular | Reviewed removal committed but immediate application failed. |

### RuleOverrideService.BulkUpsertRuleOverrides

- **Procedure** `POST /tiyi.v1.RuleOverrideService/BulkUpsertRuleOverrides`
- **Kind** unary
- **Auth** (`policy:rule:override`)

**Request** — <a id="bulkupsertruleoverridesrequest"></a>`tiyi.v1.BulkUpsertRuleOverridesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `overrides` | `overrides` | [`RuleOverride`](#ruleoverride) | repeated | — |
| `expected_plan_token` | `expectedPlanToken` | `string` | singular | Required for reviewed batches and request-constrained exceptions. |

**Response** — <a id="bulkupsertruleoverridesresponse"></a>`tiyi.v1.BulkUpsertRuleOverridesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `overrides` | `overrides` | [`RuleOverride`](#ruleoverride) | repeated | — |
| `plan` | `plan` | [`RuleOverrideBatchPlan`](#ruleoverridebatchplan) | singular | — |
| `application_error` | `applicationError` | `string` | singular | Configuration committed, but immediate delivery failed. Saving and node application are separate outcomes; do not repeat the reviewed write. |

### RuleOverrideService.ListCrsRulesForPolicy

- **Procedure** `POST /tiyi.v1.RuleOverrideService/ListCrsRulesForPolicy`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcrsrulesforpolicyrequest"></a>`tiyi.v1.ListCrsRulesForPolicyRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |
| `query` | `query` | `string` | singular | — |
| `detectors_only` | `detectorsOnly` | `bool` | singular | — |

**Response** — <a id="listcrsrulesforpolicyresponse"></a>`tiyi.v1.ListCrsRulesForPolicyResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`CrsRule`](#crsrule) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### CustomRuleService.ListCustomRules

- **Procedure** `POST /tiyi.v1.CustomRuleService/ListCustomRules`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcustomrulesrequest"></a>`tiyi.v1.ListCustomRulesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |

**Response** — <a id="listcustomrulesresponse"></a>`tiyi.v1.ListCustomRulesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`CustomRule`](#customrule) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### CustomRuleService.GetCustomRule

- **Procedure** `POST /tiyi.v1.CustomRuleService/GetCustomRule`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getcustomrulerequest"></a>`tiyi.v1.GetCustomRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="getcustomruleresponse"></a>`tiyi.v1.GetCustomRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CustomRule`](#customrule) | singular | — |

### CustomRuleService.GetCustomRuleHistory

Bounded retained execution history; works independently of AI settings.

- **Procedure** `POST /tiyi.v1.CustomRuleService/GetCustomRuleHistory`
- **Kind** unary
- **Auth** `policy:read` and `log:read`

**Request** — <a id="getcustomrulehistoryrequest"></a>`tiyi.v1.GetCustomRuleHistoryRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `custom_rule_id` | `customRuleId` | `string` | singular | — |
| `lookback_seconds` | `lookbackSeconds` | `int64` | singular | Default one hour, at most seven days; newest 200 retained numeric-ID samples. _JSON string (64-bit ints are quoted)._ |
| `logical_rule_id` | `logicalRuleId` | `int64` | singular | Alternative to custom_rule_id, using retained identity (also after deletion). _JSON string (64-bit ints are quoted)._ |
| `site_id` | `siteId` | `string` | singular | — |
| `time_range` | `timeRange` | [`TimeRange`](common.md#timerange) | singular | Optional fixed historical window, at most seven days. Mutually exclusive with a nonzero lookback_seconds. Old retained events need not be recent. |

**Response** — <a id="getcustomrulehistoryresponse"></a>`tiyi.v1.GetCustomRuleHistoryResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `window_start` | `windowStart` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `window_end` | `windowEnd` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `sample_limit` | `sampleLimit` | `uint32` | singular | — |
| `samples_checked` | `samplesChecked` | `uint32` | singular | — |
| `details_available` | `detailsAvailable` | `uint32` | singular | — |
| `missing_details` | `missingDetails` | `uint32` | singular | — |
| `unversioned_events` | `unversionedEvents` | `uint32` | singular | — |
| `other_policy_events` | `otherPolicyEvents` | `uint32` | singular | — |
| `omitted_variant_events` | `omittedVariantEvents` | `uint32` | singular | — |
| `has_more_samples` | `hasMoreSamples` | `bool` | singular | — |
| `variants` | `variants` | [`CustomRuleHistoryVariant`](#customrulehistoryvariant) | repeated | — |
| `site_id` | `siteId` | `string` | singular | Query site scope. Current-rule queries infer a site-bound rule's current scope; historical-identity queries use the selected event's retained site. |
| `historical_identity` | `historicalIdentity` | `bool` | singular | — |

### CustomRuleService.CreateCustomRule

- **Procedure** `POST /tiyi.v1.CustomRuleService/CreateCustomRule`
- **Kind** unary
- **Auth** (`policy:custom:write`)

**Request** — <a id="createcustomrulerequest"></a>`tiyi.v1.CreateCustomRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CustomRule`](#customrule) | singular | — |

**Response** — <a id="createcustomruleresponse"></a>`tiyi.v1.CreateCustomRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CustomRule`](#customrule) | singular | — |

### CustomRuleService.UpdateCustomRule

- **Procedure** `POST /tiyi.v1.CustomRuleService/UpdateCustomRule`
- **Kind** unary
- **Auth** (`policy:custom:write`)

**Request** — <a id="updatecustomrulerequest"></a>`tiyi.v1.UpdateCustomRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CustomRule`](#customrule) | singular | — |
| `update_mask` | `updateMask` | `google.protobuf.FieldMask` | singular | _comma-joined field paths, e.g. `"name,status"`._ |

**Response** — <a id="updatecustomruleresponse"></a>`tiyi.v1.UpdateCustomRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CustomRule`](#customrule) | singular | — |

### CustomRuleService.DeleteCustomRule

- **Procedure** `POST /tiyi.v1.CustomRuleService/DeleteCustomRule`
- **Kind** unary
- **Auth** (`policy:custom:write`)

**Request** — <a id="deletecustomrulerequest"></a>`tiyi.v1.DeleteCustomRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="deletecustomruleresponse"></a>`tiyi.v1.DeleteCustomRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |

### CustomRuleService.ReorderCustomRules

- **Procedure** `POST /tiyi.v1.CustomRuleService/ReorderCustomRules`
- **Kind** unary
- **Auth** (`policy:custom:write`)

**Request** — <a id="reordercustomrulesrequest"></a>`tiyi.v1.ReorderCustomRulesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `rule_ids` | `ruleIds` | `string` | repeated | — |

**Response** — <a id="reordercustomrulesresponse"></a>`tiyi.v1.ReorderCustomRulesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rules` | `rules` | [`CustomRule`](#customrule) | repeated | — |

### CustomRuleService.PreviewCustomRule

- **Procedure** `POST /tiyi.v1.CustomRuleService/PreviewCustomRule`
- **Kind** unary
- **Auth** (`policy:preview`)

**Request** — <a id="previewcustomrulerequest"></a>`tiyi.v1.PreviewCustomRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CustomRule`](#customrule) | singular | — |

**Response** — <a id="previewcustomruleresponse"></a>`tiyi.v1.PreviewCustomRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `seclang` | `seclang` | `string` | singular | Historical synthetic policy context. Never use this as a raw-rule seed. |
| `warnings` | `warnings` | `string` | repeated | — |
| `rule_seclang` | `ruleSeclang` | `string` | singular | Only the candidate rule fragment, without policy-level directives. |
| `syntax_validated` | `syntaxValidated` | `bool` | singular | — |
| `resolved_phase` | `resolvedPhase` | `int32` | singular | — |
| `resolved_placement` | `resolvedPlacement` | `string` | singular | — |
| `diagnostics` | `diagnostics` | [`CustomRuleDiagnostic`](#customrulediagnostic) | repeated | — |

### CustomRuleService.AnalyzeCustomRuleExpression

Pure authoring analysis. No policy execution, persistence or Raw privilege.

- **Procedure** `POST /tiyi.v1.CustomRuleService/AnalyzeCustomRuleExpression`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="analyzecustomruleexpressionrequest"></a>`tiyi.v1.AnalyzeCustomRuleExpressionRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `visual_spec` | `visualSpec` | `google.protobuf.Struct` | singular | _free-form JSON object._ |
| `upgrade_legacy` | `upgradeLegacy` | `bool` | singular | Explicitly adapt a version-1 draft. Unsupported fields fail without loss. |

**Response** — <a id="analyzecustomruleexpressionresponse"></a>`tiyi.v1.AnalyzeCustomRuleExpressionResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `visual_spec` | `visualSpec` | `google.protobuf.Struct` | singular | Set only when the model passes the shared compiler. Authoring text is not persisted: the canonical version-2 tree is the source of execution truth. _free-form JSON object._ |
| `expression_text` | `expressionText` | `string` | singular | — |
| `valid` | `valid` | `bool` | singular | — |
| `diagnostics` | `diagnostics` | [`CustomRuleDiagnostic`](#customrulediagnostic) | repeated | — |
| `expression` | `expression` | `google.protobuf.Struct` | singular | Parsed tree may be available even when model validation fails. _free-form JSON object._ |
| `catalog` | `catalog` | `google.protobuf.Struct` | singular | Server-owned field/operator/transform hints and resource bounds. _free-form JSON object._ |
| `warnings` | `warnings` | `string` | repeated | — |

### CustomRuleService.TestCustomRuleCandidate

Execute an unsaved candidate and baseline against the same frozen inputs.

- **Procedure** `POST /tiyi.v1.CustomRuleService/TestCustomRuleCandidate`
- **Kind** unary
- **Auth** `policy:read` and `policy:preview`

**Request** — <a id="testcustomrulecandidaterequest"></a>`tiyi.v1.TestCustomRuleCandidateRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CustomRule`](#customrule) | singular | — |
| `sample` | `sample` | [`TestPolicyRequest`](policy.md#testpolicyrequest) | singular | — |

**Response** — <a id="testcustomrulecandidateresponse"></a>`tiyi.v1.TestCustomRuleCandidateResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `baseline` | `baseline` | [`TestPolicyResponse`](policy.md#testpolicyresponse) | singular | — |
| `candidate` | `candidate` | [`TestPolicyResponse`](policy.md#testpolicyresponse) | singular | — |
| `rule_matched` | `ruleMatched` | `bool` | singular | — |
| `evaluation_status` | `evaluationStatus` | `string` | singular | matched, not_matched, incomplete, not_observed, disabled, not_reached, missing_response, missing_response_body, or unsupported_response. |
| `policy_revision` | `policyRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `resolved_phase` | `resolvedPhase` | `int32` | singular | — |
| `resolved_placement` | `resolvedPlacement` | `string` | singular | — |
| `trace` | `trace` | [`RuleEvaluationTrace`](policy.md#ruleevaluationtrace) | singular | — |

### CustomRuleService.ListCustomRuleTemplates

- **Procedure** `POST /tiyi.v1.CustomRuleService/ListCustomRuleTemplates`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcustomruletemplatesrequest"></a>`tiyi.v1.ListCustomRuleTemplatesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |

**Response** — <a id="listcustomruletemplatesresponse"></a>`tiyi.v1.ListCustomRuleTemplatesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`CustomRuleTemplate`](#customruletemplate) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### CustomRuleService.CreateFromTemplate

- **Procedure** `POST /tiyi.v1.CustomRuleService/CreateFromTemplate`
- **Kind** unary
- **Auth** (`policy:custom:write`)

**Request** — <a id="createfromtemplaterequest"></a>`tiyi.v1.CreateFromTemplateRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `template_id` | `templateId` | `string` | singular | — |
| `parameters` | `parameters` | `google.protobuf.Struct` | singular | _free-form JSON object._ |
| `site_id` | `siteId` | `string` | singular | Optional site id. When empty the rule is policy-wide; when set the resulting custom_rule row is scoped to that site. Matches CustomRule.site_id semantics (WAF_POLICY_DESIGN § 3.2). |

**Response** — <a id="createfromtemplateresponse"></a>`tiyi.v1.CreateFromTemplateResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CustomRule`](#customrule) | singular | — |

### IpListService.ListIpLists

- **Procedure** `POST /tiyi.v1.IpListService/ListIpLists`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listiplistsrequest"></a>`tiyi.v1.ListIpListsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |
| `query` | `query` | `string` | singular | — |
| `management_mode` | `managementMode` | `string` | singular | — |
| `deployment_summary` | `deploymentSummary` | `bool` | singular | Keep status and counts in the directory and omit individual deploy targets. |

**Response** — <a id="listiplistsresponse"></a>`tiyi.v1.ListIpListsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`IpList`](#iplist) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### IpListService.GetIpList

- **Procedure** `POST /tiyi.v1.IpListService/GetIpList`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getiplistrequest"></a>`tiyi.v1.GetIpListRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `omit_entries` | `omitEntries` | `bool` | singular | Read deployment details and metadata without downloading the entries. |
| `edit_request_id` | `editRequestId` | `string` | singular | Read the submission receipt for this list and request UUID. |

**Response** — <a id="getiplistresponse"></a>`tiyi.v1.GetIpListResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |
| `edit_receipt` | `editReceipt` | [`IpListEditReceipt`](#iplisteditreceipt) | singular | — |

### IpListService.ListIpListEntries

- **Procedure** `POST /tiyi.v1.IpListService/ListIpListEntries`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listiplistentriesrequest"></a>`tiyi.v1.ListIpListEntriesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list_id` | `ipListId` | `string` | singular | — |
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |
| `address_family` | `addressFamily` | `string` | singular | all \| ipv4 \| ipv6. Empty keeps both address families. |
| `query` | `query` | `string` | singular | Optional case-insensitive CIDR substring search. |
| `etag` | `etag` | `string` | singular | Optional concurrency token returned by a prior page. When current content changes between pages the server rejects the stale token. |

**Response** — <a id="listiplistentriesresponse"></a>`tiyi.v1.ListIpListEntriesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`IpListEntry`](#iplistentry) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |
| `ipv4_count` | `ipv4Count` | `int32` | singular | — |
| `ipv6_count` | `ipv6Count` | `int32` | singular | — |
| `etag` | `etag` | `string` | singular | — |

### IpListService.CreateIpList

- **Procedure** `POST /tiyi.v1.IpListService/CreateIpList`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="createiplistrequest"></a>`tiyi.v1.CreateIpListRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |

**Response** — <a id="createiplistresponse"></a>`tiyi.v1.CreateIpListResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |

### IpListService.UpdateIpList

- **Procedure** `POST /tiyi.v1.IpListService/UpdateIpList`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="updateiplistrequest"></a>`tiyi.v1.UpdateIpListRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |
| `update_mask` | `updateMask` | `google.protobuf.FieldMask` | singular | _comma-joined field paths, e.g. `"name,status"`._ |

**Response** — <a id="updateiplistresponse"></a>`tiyi.v1.UpdateIpListResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |

### IpListService.DeleteIpList

- **Procedure** `POST /tiyi.v1.IpListService/DeleteIpList`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="deleteiplistrequest"></a>`tiyi.v1.DeleteIpListRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="deleteiplistresponse"></a>`tiyi.v1.DeleteIpListResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |

### IpListService.ReplaceIpListEntries

- **Procedure** `POST /tiyi.v1.IpListService/ReplaceIpListEntries`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="replaceiplistentriesrequest"></a>`tiyi.v1.ReplaceIpListEntriesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `entries` | `entries` | [`IpListEntry`](#iplistentry) | repeated | — |
| `etag` | `etag` | `string` | singular | — |
| `exclusive_global_kind` | `exclusiveGlobalKind` | `string` | singular | For withdrawal of a dedicated quick action: requires empty replacement content and at most one global access-control reference of this kind. Checked in the content transaction so concurrent new references abort. |
| `request_id` | `requestId` | `string` | singular | A client-generated UUID opts in to durable asynchronous processing. |
| `patch` | `patch` | [`IpListEntryPatch`](#iplistentrypatch) | singular | Apply these mutations to the version identified by etag. When omitted, entries is the entire replacement, including an intentionally empty list. |

**Response** — <a id="replaceiplistentriesresponse"></a>`tiyi.v1.ReplaceIpListEntriesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |
| `affected_consumers` | `affectedConsumers` | `int32` | singular | — |
| `rollout` | `rollout` | [`IpListRollout`](#iplistrollout) | singular | — |
| `edit_receipt` | `editReceipt` | [`IpListEditReceipt`](#iplisteditreceipt) | singular | — |

### IpListService.CloneIpList

- **Procedure** `POST /tiyi.v1.IpListService/CloneIpList`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="cloneiplistrequest"></a>`tiyi.v1.CloneIpListRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |

**Response** — <a id="cloneiplistresponse"></a>`tiyi.v1.CloneIpListResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |

### IpListService.GetIpListEditImpact

- **Procedure** `POST /tiyi.v1.IpListService/GetIpListEditImpact`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getiplisteditimpactrequest"></a>`tiyi.v1.GetIpListEditImpactRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="getiplisteditimpactresponse"></a>`tiyi.v1.GetIpListEditImpactResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `references` | `references` | [`IpListReference`](#iplistreference) | repeated | — |
| `affected_consumers` | `affectedConsumers` | `int32` | singular | — |

### IpListService.CreateIpListSubscription

- **Procedure** `POST /tiyi.v1.IpListService/CreateIpListSubscription`
- **Kind** unary
- **Auth** (`policy:iplist:source:write`)

**Request** — <a id="createiplistsubscriptionrequest"></a>`tiyi.v1.CreateIpListSubscriptionRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `source` | `source` | [`IpListSourceInput`](#iplistsourceinput) | singular | — |
| `sync_now` | `syncNow` | `bool` | singular | — |

**Response** — <a id="createiplistsubscriptionresponse"></a>`tiyi.v1.CreateIpListSubscriptionResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |
| `sync_run` | `syncRun` | [`IpListSyncRun`](#iplistsyncrun) | singular | — |

### IpListService.UpdateIpListSubscription

- **Procedure** `POST /tiyi.v1.IpListService/UpdateIpListSubscription`
- **Kind** unary
- **Auth** (`policy:iplist:source:write`)

**Request** — <a id="updateiplistsubscriptionrequest"></a>`tiyi.v1.UpdateIpListSubscriptionRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `source` | `source` | [`IpListSourceInput`](#iplistsourceinput) | singular | — |
| `sync_now` | `syncNow` | `bool` | singular | — |

**Response** — <a id="updateiplistsubscriptionresponse"></a>`tiyi.v1.UpdateIpListSubscriptionResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |
| `sync_run` | `syncRun` | [`IpListSyncRun`](#iplistsyncrun) | singular | — |

### IpListService.TestIpListSource

- **Procedure** `POST /tiyi.v1.IpListService/TestIpListSource`
- **Kind** unary
- **Auth** (`policy:iplist:source:write`)

**Request** — <a id="testiplistsourcerequest"></a>`tiyi.v1.TestIpListSourceRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list_id` | `ipListId` | `string` | singular | — |
| `source` | `source` | [`IpListSourceInput`](#iplistsourceinput) | singular | optional draft source; omitted tests saved config |

**Response** — <a id="testiplistsourceresponse"></a>`tiyi.v1.TestIpListSourceResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `http_status` | `httpStatus` | `int32` | singular | — |
| `entry_count` | `entryCount` | `int32` | singular | — |
| `ipv4_count` | `ipv4Count` | `int32` | singular | — |
| `ipv6_count` | `ipv6Count` | `int32` | singular | — |
| `digest` | `digest` | `string` | singular | — |
| `not_modified` | `notModified` | `bool` | singular | — |

### IpListService.SyncIpListNow

- **Procedure** `POST /tiyi.v1.IpListService/SyncIpListNow`
- **Kind** unary
- **Auth** (`policy:iplist:sync`)

**Request** — <a id="synciplistnowrequest"></a>`tiyi.v1.SyncIpListNowRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="synciplistnowresponse"></a>`tiyi.v1.SyncIpListNowResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `sync_run` | `syncRun` | [`IpListSyncRun`](#iplistsyncrun) | singular | — |

### IpListService.PauseIpListSync

- **Procedure** `POST /tiyi.v1.IpListService/PauseIpListSync`
- **Kind** unary
- **Auth** (`policy:iplist:sync`)

**Request** — <a id="pauseiplistsyncrequest"></a>`tiyi.v1.PauseIpListSyncRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="pauseiplistsyncresponse"></a>`tiyi.v1.PauseIpListSyncResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |

### IpListService.ResumeIpListSync

- **Procedure** `POST /tiyi.v1.IpListService/ResumeIpListSync`
- **Kind** unary
- **Auth** (`policy:iplist:sync`)

**Request** — <a id="resumeiplistsyncrequest"></a>`tiyi.v1.ResumeIpListSyncRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `sync_now` | `syncNow` | `bool` | singular | — |

**Response** — <a id="resumeiplistsyncresponse"></a>`tiyi.v1.ResumeIpListSyncResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |
| `sync_run` | `syncRun` | [`IpListSyncRun`](#iplistsyncrun) | singular | — |

### IpListService.ListIpListSyncRuns

- **Procedure** `POST /tiyi.v1.IpListService/ListIpListSyncRuns`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listiplistsyncrunsrequest"></a>`tiyi.v1.ListIpListSyncRunsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `limit` | `limit` | `int32` | singular | — |

**Response** — <a id="listiplistsyncrunsresponse"></a>`tiyi.v1.ListIpListSyncRunsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`IpListSyncRun`](#iplistsyncrun) | repeated | — |

### IpListService.AcceptHeldIpListUpdate

- **Procedure** `POST /tiyi.v1.IpListService/AcceptHeldIpListUpdate`
- **Kind** unary
- **Auth** (`policy:iplist:sync`)

**Request** — <a id="acceptheldiplistupdaterequest"></a>`tiyi.v1.AcceptHeldIpListUpdateRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="acceptheldiplistupdateresponse"></a>`tiyi.v1.AcceptHeldIpListUpdateResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `sync_run` | `syncRun` | [`IpListSyncRun`](#iplistsyncrun) | singular | — |

### IpListService.DiscardHeldIpListUpdate

- **Procedure** `POST /tiyi.v1.IpListService/DiscardHeldIpListUpdate`
- **Kind** unary
- **Auth** (`policy:iplist:sync`)

**Request** — <a id="discardheldiplistupdaterequest"></a>`tiyi.v1.DiscardHeldIpListUpdateRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="discardheldiplistupdateresponse"></a>`tiyi.v1.DiscardHeldIpListUpdateResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |

### IpListService.AddEntries

- **Procedure** `POST /tiyi.v1.IpListService/AddEntries`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="addentriesrequest"></a>`tiyi.v1.AddEntriesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list_id` | `ipListId` | `string` | singular | — |
| `entries` | `entries` | [`IpListEntry`](#iplistentry) | repeated | — |

**Response** — <a id="addentriesresponse"></a>`tiyi.v1.AddEntriesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |

### IpListService.RemoveEntries

- **Procedure** `POST /tiyi.v1.IpListService/RemoveEntries`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="removeentriesrequest"></a>`tiyi.v1.RemoveEntriesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list_id` | `ipListId` | `string` | singular | — |
| `values` | `values` | `string` | repeated | — |

**Response** — <a id="removeentriesresponse"></a>`tiyi.v1.RemoveEntriesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list` | `ipList` | [`IpList`](#iplist) | singular | — |

### IpListService.ExportCsv

- **Procedure** `POST /tiyi.v1.IpListService/ExportCsv`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="exportcsvrequest"></a>`tiyi.v1.ExportCsvRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list_id` | `ipListId` | `string` | singular | — |

**Response** — <a id="exportcsvresponse"></a>`tiyi.v1.ExportCsvResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `csv` | `csv` | `bytes` | singular | _base64-encoded JSON string._ |
| `filename` | `filename` | `string` | singular | — |

### IpListService.LookupIp

- **Procedure** `POST /tiyi.v1.IpListService/LookupIp`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="lookupiprequest"></a>`tiyi.v1.LookupIpRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list_id` | `ipListId` | `string` | singular | — |
| `ip` | `ip` | `string` | singular | — |

**Response** — <a id="lookupipresponse"></a>`tiyi.v1.LookupIpResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `matched` | `matched` | `bool` | singular | — |
| `entries` | `entries` | [`IpListEntry`](#iplistentry) | repeated | — |
| `decision` | `decision` | `string` | singular | — |

### IpListService.LookupIpScopes

- **Procedure** `POST /tiyi.v1.IpListService/LookupIpScopes`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="lookupipscopesrequest"></a>`tiyi.v1.LookupIpScopesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip` | `ip` | `string` | singular | One client IP, not a CIDR range. |
| `site_id` | `siteId` | `string` | singular | — |
| `peer_ip` | `peerIp` | `string` | singular | Required for a complete decision when applicable bindings use peer_ip. |
| `request_path` | `requestPath` | `string` | singular | URL path, default /. Percent escapes are decoded before path matching. |

**Response** — <a id="lookupipscopesresponse"></a>`tiyi.v1.LookupIpScopesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `hits` | `hits` | [`IpListScopeHit`](#iplistscopehit) | repeated | — |
| `decision` | `decision` | `string` | singular | IP-list bindings only; empty unless decision_status is evaluated. |
| `decision_status` | `decisionStatus` | `string` | singular | evaluated \| site_required \| peer_required |
| `decision_binding_id` | `decisionBindingId` | `string` | singular | — |

### IpListService.ListIpListBindings

Bindings — attach an IP list to a policy. See WAF_POLICY_DESIGN.md § 3.2 / § 4.1 for the path_prefix + site_id semantics.

- **Procedure** `POST /tiyi.v1.IpListService/ListIpListBindings`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listiplistbindingsrequest"></a>`tiyi.v1.ListIpListBindingsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `site_id` | `siteId` | `string` | singular | When set, filter to bindings for this site plus policy-wide bindings. |

**Response** — <a id="listiplistbindingsresponse"></a>`tiyi.v1.ListIpListBindingsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`IpListBindingRecord`](#iplistbindingrecord) | repeated | — |

### IpListService.UpsertIpListBinding

- **Procedure** `POST /tiyi.v1.IpListService/UpsertIpListBinding`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="upsertiplistbindingrequest"></a>`tiyi.v1.UpsertIpListBindingRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `binding` | `binding` | [`IpListBindingRecord`](#iplistbindingrecord) | singular | — |

**Response** — <a id="upsertiplistbindingresponse"></a>`tiyi.v1.UpsertIpListBindingResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `binding` | `binding` | [`IpListBindingRecord`](#iplistbindingrecord) | singular | — |

### IpListService.DeleteIpListBinding

- **Procedure** `POST /tiyi.v1.IpListService/DeleteIpListBinding`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="deleteiplistbindingrequest"></a>`tiyi.v1.DeleteIpListBindingRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="deleteiplistbindingresponse"></a>`tiyi.v1.DeleteIpListBindingResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |

### IpListService.ListGlobalIpListBindings

- **Procedure** `POST /tiyi.v1.IpListService/ListGlobalIpListBindings`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listglobaliplistbindingsrequest"></a>`tiyi.v1.ListGlobalIpListBindingsRequest`

_No fields — send `{}`._

**Response** — <a id="listglobaliplistbindingsresponse"></a>`tiyi.v1.ListGlobalIpListBindingsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`IpListBindingRecord`](#iplistbindingrecord) | repeated | — |

### IpListService.UpsertGlobalIpListBinding

- **Procedure** `POST /tiyi.v1.IpListService/UpsertGlobalIpListBinding`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="upsertglobaliplistbindingrequest"></a>`tiyi.v1.UpsertGlobalIpListBindingRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `binding` | `binding` | [`IpListBindingRecord`](#iplistbindingrecord) | singular | — |

**Response** — <a id="upsertglobaliplistbindingresponse"></a>`tiyi.v1.UpsertGlobalIpListBindingResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `binding` | `binding` | [`IpListBindingRecord`](#iplistbindingrecord) | singular | — |

### IpListService.DeleteGlobalIpListBinding

- **Procedure** `POST /tiyi.v1.IpListService/DeleteGlobalIpListBinding`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="deleteglobaliplistbindingrequest"></a>`tiyi.v1.DeleteGlobalIpListBindingRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="deleteglobaliplistbindingresponse"></a>`tiyi.v1.DeleteGlobalIpListBindingResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |

### IpListService.ListIpListReferences

- **Procedure** `POST /tiyi.v1.IpListService/ListIpListReferences`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listiplistreferencesrequest"></a>`tiyi.v1.ListIpListReferencesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list_id` | `ipListId` | `string` | singular | — |

**Response** — <a id="listiplistreferencesresponse"></a>`tiyi.v1.ListIpListReferencesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`IpListReference`](#iplistreference) | repeated | — |

### IpListService.ApplyIpList

- **Procedure** `POST /tiyi.v1.IpListService/ApplyIpList`
- **Kind** unary
- **Auth** (`policy:iplist:write`)

**Request** — <a id="applyiplistrequest"></a>`tiyi.v1.ApplyIpListRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ip_list_id` | `ipListId` | `string` | singular | — |
| `targets` | `targets` | [`IpListApplyTarget`](#iplistapplytarget) | repeated | — |
| `kind` | `kind` | `string` | singular | Required action: allow \| deny \| monitor. |
| `bypass_mode` | `bypassMode` | `string` | singular | — |
| `address_source` | `addressSource` | `string` | singular | client_ip \| peer_ip |
| `match_mode` | `matchMode` | `string` | singular | in_list \| not_in_list |
| `etag` | `etag` | `string` | singular | Optional optimistic guard for a previously saved operation receipt. |

**Response** — <a id="applyiplistresponse"></a>`tiyi.v1.ApplyIpListResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `references` | `references` | [`IpListReference`](#iplistreference) | repeated | — |
| `saved` | `saved` | `bool` | singular | Bindings and compiled policy hashes committed atomically. |
| `applied` | `applied` | `bool` | singular | Controller apply completed; individual remote nodes may still be pending. |
| `apply_error` | `applyError` | `string` | singular | — |

### CountryAccessService.ListCountryAccessRules

- **Procedure** `POST /tiyi.v1.CountryAccessService/ListCountryAccessRules`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcountryaccessrulesrequest"></a>`tiyi.v1.ListCountryAccessRulesRequest`

_No fields — send `{}`._

**Response** — <a id="listcountryaccessrulesresponse"></a>`tiyi.v1.ListCountryAccessRulesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`CountryAccessRule`](#countryaccessrule) | repeated | — |

### CountryAccessService.GetCountryAccessRule

- **Procedure** `POST /tiyi.v1.CountryAccessService/GetCountryAccessRule`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getcountryaccessrulerequest"></a>`tiyi.v1.GetCountryAccessRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="getcountryaccessruleresponse"></a>`tiyi.v1.GetCountryAccessRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CountryAccessRule`](#countryaccessrule) | singular | — |

### CountryAccessService.GetCountryCatalog

- **Procedure** `POST /tiyi.v1.CountryAccessService/GetCountryCatalog`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getcountrycatalogrequest"></a>`tiyi.v1.GetCountryCatalogRequest`

_No fields — send `{}`._

**Response** — <a id="getcountrycatalogresponse"></a>`tiyi.v1.GetCountryCatalogResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `catalog` | `catalog` | [`CountryCatalog`](#countrycatalog) | singular | — |

### CountryAccessService.UpsertCountryAccessRule

- **Procedure** `POST /tiyi.v1.CountryAccessService/UpsertCountryAccessRule`
- **Kind** unary
- **Auth** (`policy:country:write`)

**Request** — <a id="upsertcountryaccessrulerequest"></a>`tiyi.v1.UpsertCountryAccessRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CountryAccessRule`](#countryaccessrule) | singular | — |

**Response** — <a id="upsertcountryaccessruleresponse"></a>`tiyi.v1.UpsertCountryAccessRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CountryAccessRule`](#countryaccessrule) | singular | — |

### CountryAccessService.DeleteCountryAccessRule

- **Procedure** `POST /tiyi.v1.CountryAccessService/DeleteCountryAccessRule`
- **Kind** unary
- **Auth** (`policy:country:write`)

**Request** — <a id="deletecountryaccessrulerequest"></a>`tiyi.v1.DeleteCountryAccessRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="deletecountryaccessruleresponse"></a>`tiyi.v1.DeleteCountryAccessRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |

### RateLimitService.ListRateLimitEndpoints

- **Procedure** `POST /tiyi.v1.RateLimitService/ListRateLimitEndpoints`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listratelimitendpointsrequest"></a>`tiyi.v1.ListRateLimitEndpointsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `site_id` | `siteId` | `string` | singular | — |

**Response** — <a id="listratelimitendpointsresponse"></a>`tiyi.v1.ListRateLimitEndpointsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`RateLimitEndpointRecord`](#ratelimitendpointrecord) | repeated | — |
| `revision` | `revision` | `int64` | singular | Policy-wide results include an opaque concurrency token and latest edit. _JSON string (64-bit ints are quoted)._ |
| `receipt` | `receipt` | [`RateLimitEditReceipt`](#ratelimiteditreceipt) | singular | — |

### RateLimitService.SubmitRateLimitEdit

A revision-checked edit of one policy's own rules. Site overrides are excluded.

- **Procedure** `POST /tiyi.v1.RateLimitService/SubmitRateLimitEdit`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="submitratelimiteditrequest"></a>`tiyi.v1.SubmitRateLimitEditRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `expected_revision` | `expectedRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `request_id` | `requestId` | `string` | singular | Reuse for retries of this exact request after an ambiguous response. |
| `upserts` | `upserts` | [`RateLimitEndpointRecord`](#ratelimitendpointrecord) | repeated | — |
| `delete_ids` | `deleteIds` | `string` | repeated | — |
| `retry_request_id` | `retryRequestId` | `string` | singular | Part of oneof `recovery`. |
| `restore_request_id` | `restoreRequestId` | `string` | singular | Part of oneof `recovery`. |

**Response** — <a id="submitratelimiteditresponse"></a>`tiyi.v1.SubmitRateLimitEditResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`RateLimitEndpointRecord`](#ratelimitendpointrecord) | repeated | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `receipt` | `receipt` | [`RateLimitEditReceipt`](#ratelimiteditreceipt) | singular | — |
| `unchanged` | `unchanged` | `bool` | singular | — |

### RateLimitService.GetRateLimitEdit

- **Procedure** `POST /tiyi.v1.RateLimitService/GetRateLimitEdit`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getratelimiteditrequest"></a>`tiyi.v1.GetRateLimitEditRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |
| `request_id` | `requestId` | `string` | singular | — |

**Response** — <a id="getratelimiteditresponse"></a>`tiyi.v1.GetRateLimitEditResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `receipt` | `receipt` | [`RateLimitEditReceipt`](#ratelimiteditreceipt) | singular | — |

### RateLimitService.UpsertRateLimitEndpoint

- **Procedure** `POST /tiyi.v1.RateLimitService/UpsertRateLimitEndpoint`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="upsertratelimitendpointrequest"></a>`tiyi.v1.UpsertRateLimitEndpointRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `endpoint` | `endpoint` | [`RateLimitEndpointRecord`](#ratelimitendpointrecord) | singular | — |
| `retry_application_only` | `retryApplicationOnly` | `bool` | singular | With only endpoint.id, retry pending application of the saved state without writing a new rule or overwriting a concurrent edit. |

**Response** — <a id="upsertratelimitendpointresponse"></a>`tiyi.v1.UpsertRateLimitEndpointResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `endpoint` | `endpoint` | [`RateLimitEndpointRecord`](#ratelimitendpointrecord) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The mutation is committed. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### RateLimitService.DeleteRateLimitEndpoint

- **Procedure** `POST /tiyi.v1.RateLimitService/DeleteRateLimitEndpoint`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="deleteratelimitendpointrequest"></a>`tiyi.v1.DeleteRateLimitEndpointRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `retry_application_only` | `retryApplicationOnly` | `bool` | singular | Retry pending application only if the row is still absent. |

**Response** — <a id="deleteratelimitendpointresponse"></a>`tiyi.v1.DeleteRateLimitEndpointResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |
| `application_failed` | `applicationFailed` | `bool` | singular | The mutation is committed. These fields describe the local apply attempt. |
| `application_skipped` | `applicationSkipped` | `bool` | singular | — |
| `application_error` | `applicationError` | `string` | singular | — |

### CrsService.ListCrsRulesets

- **Procedure** `POST /tiyi.v1.CrsService/ListCrsRulesets`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcrsrulesetsrequest"></a>`tiyi.v1.ListCrsRulesetsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |

**Response** — <a id="listcrsrulesetsresponse"></a>`tiyi.v1.ListCrsRulesetsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`CrsRuleset`](#crsruleset) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### CrsService.GetCrsRuleset

- **Procedure** `POST /tiyi.v1.CrsService/GetCrsRuleset`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getcrsrulesetrequest"></a>`tiyi.v1.GetCrsRulesetRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="getcrsrulesetresponse"></a>`tiyi.v1.GetCrsRulesetResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ruleset` | `ruleset` | [`CrsRuleset`](#crsruleset) | singular | — |

### CrsService.ListCrsRules

- **Procedure** `POST /tiyi.v1.CrsService/ListCrsRules`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcrsrulesrequest"></a>`tiyi.v1.ListCrsRulesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ruleset_id` | `rulesetId` | `string` | singular | — |
| `page` | `page` | [`PageRequest`](common.md#pagerequest) | singular | — |
| `query` | `query` | `string` | singular | — |
| `tags` | `tags` | `string` | repeated | — |
| `category` | `category` | `string` | singular | — |
| `paranoia_level` | `paranoiaLevel` | `int32` | singular | — |
| `phase` | `phase` | `int32` | singular | — |
| `severity` | `severity` | `string` | singular | — |

**Response** — <a id="listcrsrulesresponse"></a>`tiyi.v1.ListCrsRulesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`CrsRule`](#crsrule) | repeated | — |
| `page` | `page` | [`PageResponse`](common.md#pageresponse) | singular | — |

### CrsService.GetCrsRule

- **Procedure** `POST /tiyi.v1.CrsService/GetCrsRule`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getcrsrulerequest"></a>`tiyi.v1.GetCrsRuleRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ruleset_id` | `rulesetId` | `string` | singular | — |
| `rule_id` | `ruleId` | `string` | singular | — |

**Response** — <a id="getcrsruleresponse"></a>`tiyi.v1.GetCrsRuleResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule` | `rule` | [`CrsRule`](#crsrule) | singular | — |

### CrsService.ListCrsCategories

- **Procedure** `POST /tiyi.v1.CrsService/ListCrsCategories`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcrscategoriesrequest"></a>`tiyi.v1.ListCrsCategoriesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ruleset_id` | `rulesetId` | `string` | singular | — |

**Response** — <a id="listcrscategoriesresponse"></a>`tiyi.v1.ListCrsCategoriesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `categories` | `categories` | [`CrsCategory`](#crscategory) | repeated | — |

### CrsService.ListCrsTags

- **Procedure** `POST /tiyi.v1.CrsService/ListCrsTags`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcrstagsrequest"></a>`tiyi.v1.ListCrsTagsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ruleset_id` | `rulesetId` | `string` | singular | — |

**Response** — <a id="listcrstagsresponse"></a>`tiyi.v1.ListCrsTagsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `tags` | `tags` | [`CrsTag`](#crstag) | repeated | — |

### CrsService.ListCrsPlugins

- **Procedure** `POST /tiyi.v1.CrsService/ListCrsPlugins`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcrspluginsrequest"></a>`tiyi.v1.ListCrsPluginsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `ruleset_id` | `rulesetId` | `string` | singular | — |

**Response** — <a id="listcrspluginsresponse"></a>`tiyi.v1.ListCrsPluginsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `plugins` | `plugins` | [`CrsPlugin`](#crsplugin) | repeated | — |

### CrsService.GetCrsPluginConfigSchema

- **Procedure** `POST /tiyi.v1.CrsService/GetCrsPluginConfigSchema`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getcrspluginconfigschemarequest"></a>`tiyi.v1.GetCrsPluginConfigSchemaRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `plugin_id` | `pluginId` | `string` | singular | — |

**Response** — <a id="getcrspluginconfigschemaresponse"></a>`tiyi.v1.GetCrsPluginConfigSchemaResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `schema` | `schema` | `google.protobuf.Struct` | singular | _free-form JSON object._ |

### CrsService.ListCrsExclusionPlugins

CRS rule-exclusion package catalog and bindings. See WAF_POLICY_DESIGN.md § 1.3 and CRS docs § 2-3 "Rule Exclusion Packages".

- **Procedure** `POST /tiyi.v1.CrsService/ListCrsExclusionPlugins`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listcrsexclusionpluginsrequest"></a>`tiyi.v1.ListCrsExclusionPluginsRequest`

_No fields — send `{}`._

**Response** — <a id="listcrsexclusionpluginsresponse"></a>`tiyi.v1.ListCrsExclusionPluginsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`CrsExclusionPlugin`](#crsexclusionplugin) | repeated | — |

### CrsService.GetCrsExclusionPlugin

- **Procedure** `POST /tiyi.v1.CrsService/GetCrsExclusionPlugin`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="getcrsexclusionpluginrequest"></a>`tiyi.v1.GetCrsExclusionPluginRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id_or_slug` | `idOrSlug` | `string` | singular | Accepts either id or slug. |

**Response** — <a id="getcrsexclusionpluginresponse"></a>`tiyi.v1.GetCrsExclusionPluginResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `plugin` | `plugin` | [`CrsExclusionPlugin`](#crsexclusionplugin) | singular | — |

### CrsService.ImportCrsExclusionPlugin

- **Procedure** `POST /tiyi.v1.CrsService/ImportCrsExclusionPlugin`
- **Kind** unary
- **Auth** (`system:update:write`)

**Request** — <a id="importcrsexclusionpluginrequest"></a>`tiyi.v1.ImportCrsExclusionPluginRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id_or_slug` | `idOrSlug` | `string` | singular | Plugin id or slug identifying which catalog row to populate. |
| `github_tag` | `githubTag` | `string` | singular | When set, fetch from github.com/coreruleset/&lt;slug&gt;-rule-exclusions-plugin at this release tag. Takes precedence over archive when both are set. |
| `archive` | `archive` | `bytes` | singular | Alternatively, the archive bytes (tar.gz or zip) for offline installs where the server has no outbound internet access. _base64-encoded JSON string._ |

**Response** — <a id="importcrsexclusionpluginresponse"></a>`tiyi.v1.ImportCrsExclusionPluginResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `plugin` | `plugin` | [`CrsExclusionPlugin`](#crsexclusionplugin) | singular | — |

### CrsService.ListUpstreamCrsExclusionPluginReleases

- **Procedure** `POST /tiyi.v1.CrsService/ListUpstreamCrsExclusionPluginReleases`
- **Kind** unary
- **Auth** (`system:update:read`)

**Request** — <a id="listupstreamcrsexclusionpluginreleasesrequest"></a>`tiyi.v1.ListUpstreamCrsExclusionPluginReleasesRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `slug` | `slug` | `string` | singular | — |
| `limit` | `limit` | `int32` | singular | — |
| `include_prerelease` | `includePrerelease` | `bool` | singular | — |

**Response** — <a id="listupstreamcrsexclusionpluginreleasesresponse"></a>`tiyi.v1.ListUpstreamCrsExclusionPluginReleasesResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `releases` | `releases` | [`UpstreamCrsExclusionPluginRelease`](#upstreamcrsexclusionpluginrelease) | repeated | — |

### CrsService.ListPolicyExclusionPlugins

- **Procedure** `POST /tiyi.v1.CrsService/ListPolicyExclusionPlugins`
- **Kind** unary
- **Auth** (`policy:read`)

**Request** — <a id="listpolicyexclusionpluginsrequest"></a>`tiyi.v1.ListPolicyExclusionPluginsRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_id` | `policyId` | `string` | singular | — |

**Response** — <a id="listpolicyexclusionpluginsresponse"></a>`tiyi.v1.ListPolicyExclusionPluginsResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `items` | `items` | [`PolicyCrsExclusionPlugin`](#policycrsexclusionplugin) | repeated | — |

### CrsService.UpsertPolicyExclusionPlugin

- **Procedure** `POST /tiyi.v1.CrsService/UpsertPolicyExclusionPlugin`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="upsertpolicyexclusionpluginrequest"></a>`tiyi.v1.UpsertPolicyExclusionPluginRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `binding` | `binding` | [`PolicyCrsExclusionPlugin`](#policycrsexclusionplugin) | singular | — |

**Response** — <a id="upsertpolicyexclusionpluginresponse"></a>`tiyi.v1.UpsertPolicyExclusionPluginResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `binding` | `binding` | [`PolicyCrsExclusionPlugin`](#policycrsexclusionplugin) | singular | — |

### CrsService.DeletePolicyExclusionPlugin

- **Procedure** `POST /tiyi.v1.CrsService/DeletePolicyExclusionPlugin`
- **Kind** unary
- **Auth** (`policy:write`)

**Request** — <a id="deletepolicyexclusionpluginrequest"></a>`tiyi.v1.DeletePolicyExclusionPluginRequest`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |

**Response** — <a id="deletepolicyexclusionpluginresponse"></a>`tiyi.v1.DeletePolicyExclusionPluginResponse`

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `result` | `result` | [`MutationResult`](common.md#mutationresult) | singular | — |

## Messages

### CountryAccessRule

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `country_codes` | `countryCodes` | `string` | repeated | canonical ISO 3166-1 alpha-2 |
| `kind` | `kind` | `string` | singular | allow \| deny \| monitor |
| `bypass_mode` | `bypassMode` | `string` | singular | all_waf \| ip_lists_only |
| `address_source` | `addressSource` | `string` | singular | client_ip \| peer_ip |
| `match_mode` | `matchMode` | `string` | singular | in_list \| not_in_list |
| `enabled` | `enabled` | `bool` | singular | — |
| `sort_order` | `sortOrder` | `int32` | singular | — |
| `etag` | `etag` | `string` | singular | required on update |
| `targets` | `targets` | [`CountryAccessTarget`](#countryaccesstarget) | repeated | — |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### CountryAccessTarget

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `scope` | `scope` | `string` | singular | global \| policy \| site |
| `policy_id` | `policyId` | `string` | singular | — |
| `policy_name` | `policyName` | `string` | singular | — |
| `site_id` | `siteId` | `string` | singular | — |
| `site_name` | `siteName` | `string` | singular | — |

### CountryCatalog

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `available` | `available` | `bool` | singular | — |
| `dataset_version` | `datasetVersion` | `string` | singular | — |
| `dataset_source` | `datasetSource` | `string` | singular | — |
| `dataset_sha256` | `datasetSha256` | `string` | singular | — |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `countries` | `countries` | [`CountryCatalogEntry`](#countrycatalogentry) | repeated | — |
| `activation_status` | `activationStatus` | `string` | singular | — |
| `last_activation_error` | `lastActivationError` | `string` | singular | — |
| `activated_at` | `activatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### CountryCatalogEntry

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `code` | `code` | `string` | singular | — |
| `prefix_count` | `prefixCount` | `int32` | singular | — |

### CrsCategory

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `code` | `code` | `string` | singular | — |
| `label` | `label` | `string` | singular | — |
| `rule_count` | `ruleCount` | `int32` | singular | — |

### CrsExclusionPlugin

CrsExclusionPlugin is a single curated rule-exclusion-package row in the tenant-wide catalog. Slugs identify upstream packages for common web applications (WordPress, Drupal, Nextcloud, …). The compiler uses each package's tx.&lt;slug&gt;-rule-exclusions-plugin_enabled gate for path scoping.

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `slug` | `slug` | `string` | singular | — |
| `display_name` | `displayName` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `homepage_url` | `homepageUrl` | `string` | singular | — |
| `repo_url` | `repoUrl` | `string` | singular | — |
| `tx_variable` | `txVariable` | `string` | singular | — |
| `installed` | `installed` | `bool` | singular | — |
| `source` | `source` | `string` | singular | "github:&lt;tag&gt;" or "uploaded" |
| `source_version` | `sourceVersion` | `string` | singular | — |
| `artifact_path` | `artifactPath` | `string` | singular | — |
| `curated` | `curated` | `bool` | singular | — |
| `imported_at` | `importedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### CrsPlugin

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `ruleset_id` | `rulesetId` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `config_schema` | `configSchema` | `google.protobuf.Struct` | singular | _free-form JSON object._ |
| `version` | `version` | `string` | singular | — |
| `files` | `files` | `string` | repeated | — |
| `curated` | `curated` | `bool` | singular | — |
| `has_before` | `hasBefore` | `bool` | singular | — |
| `has_after` | `hasAfter` | `bool` | singular | — |
| `has_config` | `hasConfig` | `bool` | singular | — |

### CrsRule

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `rule_id` | `ruleId` | `int32` | singular | — |
| `file` | `file` | `string` | singular | — |
| `category` | `category` | `string` | singular | — |
| `category_label` | `categoryLabel` | `string` | singular | — |
| `paranoia_level` | `paranoiaLevel` | `int32` | singular | — |
| `severity` | `severity` | `string` | singular | — |
| `default_action` | `defaultAction` | `string` | singular | — |
| `default_score` | `defaultScore` | `int32` | singular | — |
| `msg` | `msg` | `string` | singular | — |
| `tags` | `tags` | `string` | repeated | — |
| `phase` | `phase` | `int32` | singular | — |
| `is_initialization` | `isInitialization` | `bool` | singular | — |
| `is_evaluation` | `isEvaluation` | `bool` | singular | — |
| `rule_kind` | `ruleKind` | `string` | singular | — |
| `score_variable` | `scoreVariable` | `string` | singular | — |
| `raw_sha256` | `rawSha256` | `string` | singular | — |
| `score_expression` | `scoreExpression` | `string` | singular | — |
| `line` | `line` | `int32` | singular | — |
| `targets` | `targets` | `string` | repeated | — |
| `operator` | `operator` | `string` | singular | — |
| `transform_chain` | `transformChain` | `string` | singular | — |
| `ruleset_id` | `rulesetId` | `string` | singular | — |
| `raw` | `raw` | `string` | singular | Exact SecLang directive as imported, including original line continuations. Populated by GetCrsRule; list responses omit it to keep catalog pages small. |

### CrsRuleset

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `version` | `version` | `string` | singular | — |
| `source` | `source` | `string` | singular | vendor \| uploaded |
| `status` | `status` | [`ResourceStatus`](common.md#resourcestatus) | singular | — |
| `fingerprint` | `fingerprint` | `string` | singular | — |
| `rule_count` | `ruleCount` | `int32` | singular | — |
| `plugin_count` | `pluginCount` | `int32` | singular | — |
| `ingested_at` | `ingestedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `activated_at` | `activatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `crs_setup_version` | `crsSetupVersion` | `string` | singular | — |
| `rule_file_count` | `ruleFileCount` | `int32` | singular | — |

### CrsTag

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `tag` | `tag` | `string` | singular | — |
| `rule_count` | `ruleCount` | `int32` | singular | — |

### CustomRule

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `policy_id` | `policyId` | `string` | singular | — |
| `rule_id` | `ruleId` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `phase` | `phase` | `int32` | singular | — |
| `sort_order` | `sortOrder` | `int32` | singular | — |
| `enabled` | `enabled` | `bool` | optional (explicit) | Presence is required on the JSON wire so an explicit disabled state is distinct from an invalid write that omitted the operator's choice. |
| `seclang` | `seclang` | `string` | singular | — |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `site_id` | `siteId` | `string` | singular | Optional site id. When empty the rule is policy-wide; when set it only runs when the matching site is being compiled. WAF_POLICY_DESIGN § 3.2. |
| `placement` | `placement` | `string` | singular | "before_crs" \| "after_crs" \| "request_before_blocking" \| "response_before_blocking". |
| `visual_spec` | `visualSpec` | `google.protobuf.Struct` | singular | Optional visual-builder spec. When set the server compiles this into SecLang; when absent the `seclang` field is treated as raw. V1 uses conditions/condition_logic. V2 uses all/any/not/leaf expression nodes and currently qualifies complete request metadata only. For block actions, status is the SecLang interruption status. The WAF block response scenario controls the public HTTP status and body. See internal/waf/visualrule for the schema. _free-form JSON object._ |
| `authoring_warnings` | `authoringWarnings` | `string` | repeated | Output-only warnings about the saved executable and its authoring metadata. |

### CustomRuleDiagnostic

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `code` | `code` | `string` | singular | — |
| `stage` | `stage` | `string` | singular | — |
| `message` | `message` | `string` | singular | — |
| `path` | `path` | `string` | singular | — |
| `line` | `line` | `int32` | singular | — |
| `column` | `column` | `int32` | singular | — |

### CustomRuleHistoryNode

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `path` | `path` | `string` | singular | — |
| `kind` | `kind` | `string` | singular | — |
| `target` | `target` | `string` | singular | — |
| `operator` | `operator` | `string` | singular | — |
| `negated` | `negated` | `bool` | singular | — |
| `matched` | `matched` | `uint32` | singular | — |
| `not_matched` | `notMatched` | `uint32` | singular | — |
| `short_circuited` | `shortCircuited` | `uint32` | singular | — |
| `not_observed` | `notObserved` | `uint32` | singular | — |

### CustomRuleHistoryVariant

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `policy_revision` | `policyRevision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |
| `definition_sha256` | `definitionSha256` | `string` | singular | — |
| `events` | `events` | `uint32` | singular | — |
| `logical_only` | `logicalOnly` | `uint32` | singular | — |
| `partial_events` | `partialEvents` | `uint32` | singular | — |
| `omitted_node_observations` | `omittedNodeObservations` | `uint32` | singular | — |
| `nodes` | `nodes` | [`CustomRuleHistoryNode`](#customrulehistorynode) | repeated | — |

### CustomRuleTemplate

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `defaults` | `defaults` | `google.protobuf.Struct` | singular | _free-form JSON object._ |
| `category` | `category` | `string` | singular | Grouping key for the catalog card: access \| observability \| privacy \| … |
| `builtin` | `builtin` | `bool` | singular | True for builtin/seeded recipes; false for tenant-authored ones. |

### IpList

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `tenant_id` | `tenantId` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `description` | `description` | `string` | singular | — |
| `entries` | `entries` | [`IpListEntry`](#iplistentry) | repeated | — |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `deleted_at` | `deletedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `global_ref_count` | `globalRefCount` | `int32` | singular | — |
| `policy_ref_count` | `policyRefCount` | `int32` | singular | — |
| `site_ref_count` | `siteRefCount` | `int32` | singular | — |
| `management_mode` | `managementMode` | `string` | singular | manual \| subscription |
| `etag` | `etag` | `string` | singular | opaque concurrency token; required by UpdateIpList |
| `entry_count` | `entryCount` | `int32` | singular | — |
| `ipv4_count` | `ipv4Count` | `int32` | singular | — |
| `ipv6_count` | `ipv6Count` | `int32` | singular | — |
| `content_status` | `contentStatus` | `string` | singular | available \| empty |
| `deployment_status` | `deploymentStatus` | `string` | singular | not_in_use \| config_pending \| config_applying \| config_failed \| config_receipts_complete \| unverified |
| `source` | `source` | [`IpListSource`](#iplistsource) | singular | — |
| `sync_status` | `syncStatus` | [`IpListSyncStatus`](#iplistsyncstatus) | singular | — |
| `held_update` | `heldUpdate` | [`IpListHeldUpdate`](#iplistheldupdate) | singular | — |
| `reference_preview` | `referencePreview` | [`IpListReference`](#iplistreference) | repeated | First two effective references, ordered exactly like ListIpListReferences. The catalog uses this bounded preview to show action + scope without hydrating every relationship for every row. |
| `deployment` | `deployment` | [`IpListDeployment`](#iplistdeployment) | singular | Exact list identity and required node receipts; hydrated by List/Get. |

### IpListApplyTarget

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `scope` | `scope` | `string` | singular | "global" \| "policy" \| "site". |
| `policy_id` | `policyId` | `string` | singular | — |
| `site_id` | `siteId` | `string` | singular | — |

### IpListBindingRecord

IpListBindingRecord is the sole authored enforcement use of an IP list. The list owns addresses only; this record owns identity, membership and action semantics.

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `policy_id` | `policyId` | `string` | singular | — |
| `ip_list_id` | `ipListId` | `string` | singular | — |
| `ip_list_name` | `ipListName` | `string` | singular | Cached IP list name for display; set by the server on reads. |
| `kind` | `kind` | `string` | singular | "allow" \| "deny" \| "monitor". |
| `sort_order` | `sortOrder` | `int32` | singular | — |
| `path_prefix` | `pathPrefix` | `string` | singular | Scope the binding to requests whose URI begins with this prefix. Empty = applies to every request the policy sees. |
| `site_id` | `siteId` | `string` | singular | Optional site id. Empty = policy-wide binding; set = site-scoped extra that only runs when the matching site is compiled. |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `bypass_mode` | `bypassMode` | `string` | singular | "all_waf" (bypass the complete WAF) or "ip_lists_only". |
| `scope` | `scope` | `string` | singular | "global" \| "policy" \| "site"; set by the server on reads. |
| `address_source` | `addressSource` | `string` | singular | required: client_ip \| peer_ip |
| `match_mode` | `matchMode` | `string` | singular | required: in_list \| not_in_list |

### IpListDeployment

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `revision_id` | `revisionId` | `string` | singular | — |
| `content_digest` | `contentDigest` | `string` | singular | — |
| `site_ids` | `siteIds` | `string` | repeated | — |
| `targets` | `targets` | [`IpListDeploymentTarget`](#iplistdeploymenttarget) | repeated | — |
| `site_count` | `siteCount` | `int32` | singular | — |
| `target_count` | `targetCount` | `int32` | singular | — |

### IpListDeploymentTarget

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `kind` | `kind` | `string` | singular | — |
| `id` | `id` | `string` | singular | — |
| `status` | `status` | `string` | singular | — |
| `applied_at` | `appliedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `last_error` | `lastError` | `string` | singular | — |

### IpListEditReceipt

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `request_id` | `requestId` | `string` | singular | — |
| `status` | `status` | `string` | singular | — |
| `error_message` | `errorMessage` | `string` | singular | — |
| `revision_id` | `revisionId` | `string` | singular | — |
| `targets_total` | `targetsTotal` | `int32` | singular | — |
| `targets_applied` | `targetsApplied` | `int32` | singular | — |
| `local_applied` | `localApplied` | `bool` | singular | — |

### IpListEntry

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `value` | `value` | `string` | singular | — |
| `note` | `note` | `string` | singular | — |
| `expires_at` | `expiresAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### IpListEntryPatch

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `upserts` | `upserts` | [`IpListEntry`](#iplistentry) | repeated | — |
| `removals` | `removals` | `string` | repeated | — |

### IpListHeldUpdate

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `reason` | `reason` | `string` | singular | — |
| `entry_count` | `entryCount` | `int32` | singular | — |
| `ipv4_count` | `ipv4Count` | `int32` | singular | — |
| `ipv6_count` | `ipv6Count` | `int32` | singular | — |
| `added_count` | `addedCount` | `int32` | singular | — |
| `removed_count` | `removedCount` | `int32` | singular | — |
| `added_samples` | `addedSamples` | `string` | repeated | — |
| `removed_samples` | `removedSamples` | `string` | repeated | — |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `expires_at` | `expiresAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### IpListReference

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `scope` | `scope` | `string` | singular | — |
| `policy_id` | `policyId` | `string` | singular | — |
| `policy_name` | `policyName` | `string` | singular | — |
| `site_id` | `siteId` | `string` | singular | — |
| `site_name` | `siteName` | `string` | singular | — |
| `binding_id` | `bindingId` | `string` | singular | — |
| `kind` | `kind` | `string` | singular | — |
| `bypass_mode` | `bypassMode` | `string` | singular | — |
| `role` | `role` | `string` | singular | access_control \| trusted_proxy_peer \| rule_operand \| bot_trusted_client |
| `address_source` | `addressSource` | `string` | singular | — |
| `match_mode` | `matchMode` | `string` | singular | — |
| `custom_rule_id` | `customRuleId` | `string` | singular | — |
| `custom_rule_name` | `customRuleName` | `string` | singular | — |
| `trust_node_id` | `trustNodeId` | `string` | singular | — |
| `trust_node_name` | `trustNodeName` | `string` | singular | — |

### IpListRollout

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `status` | `status` | `string` | singular | — |
| `affected_consumers` | `affectedConsumers` | `int32` | singular | — |
| `updated_targets` | `updatedTargets` | `int32` | singular | — |
| `failed_targets` | `failedTargets` | `int32` | singular | — |

### IpListScopeHit

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `scope` | `scope` | `string` | singular | — |
| `ip_list_id` | `ipListId` | `string` | singular | — |
| `ip_list_name` | `ipListName` | `string` | singular | — |
| `policy_id` | `policyId` | `string` | singular | — |
| `policy_name` | `policyName` | `string` | singular | — |
| `site_id` | `siteId` | `string` | singular | — |
| `site_name` | `siteName` | `string` | singular | — |
| `kind` | `kind` | `string` | singular | — |
| `bypass_mode` | `bypassMode` | `string` | singular | — |
| `entries` | `entries` | [`IpListEntry`](#iplistentry) | repeated | — |
| `binding_id` | `bindingId` | `string` | singular | — |
| `address_source` | `addressSource` | `string` | singular | — |
| `match_mode` | `matchMode` | `string` | singular | — |
| `path_prefix` | `pathPrefix` | `string` | singular | — |

### IpListSource

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `url` | `url` | `string` | singular | query values are redacted on every read |
| `format` | `format` | `string` | singular | — |
| `json_paths` | `jsonPaths` | `string` | repeated | RFC 9535; every expression must select strings |
| `interval` | `interval` | `google.protobuf.Duration` | singular | _seconds string, e.g. `30s`._ |
| `paused` | `paused` | `bool` | singular | — |
| `min_entries` | `minEntries` | `int32` | singular | — |
| `max_entries` | `maxEntries` | `int32` | singular | — |
| `max_delete_ratio` | `maxDeleteRatio` | `double` | singular | — |
| `generation` | `generation` | `int64` | singular | internal CAS input; UI must not display it _JSON string (64-bit ints are quoted)._ |
| `headers` | `headers` | [`IpListSourceHeader`](#iplistsourceheader) | repeated | — |

### IpListSourceHeader

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `name` | `name` | `string` | singular | — |
| `configured` | `configured` | `bool` | singular | — |

### IpListSourceHeaderMutation

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `name` | `name` | `string` | singular | — |
| `keep_existing` | `keepExisting` | `bool` | singular | Part of oneof `operation`. |
| `replace_secret` | `replaceSecret` | `string` | singular | Part of oneof `operation`. |
| `delete` | `delete` | `bool` | singular | Part of oneof `operation`. |

### IpListSourceInput

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `url` | `url` | `string` | singular | — |
| `format` | `format` | `string` | singular | — |
| `json_paths` | `jsonPaths` | `string` | repeated | RFC 9535; 1-8 expressions for json_v1 |
| `interval` | `interval` | `google.protobuf.Duration` | singular | _seconds string, e.g. `30s`._ |
| `paused` | `paused` | `bool` | singular | — |
| `min_entries` | `minEntries` | `int32` | singular | — |
| `max_entries` | `maxEntries` | `int32` | singular | — |
| `max_delete_ratio` | `maxDeleteRatio` | `double` | singular | — |
| `headers` | `headers` | [`IpListSourceHeaderMutation`](#iplistsourceheadermutation) | repeated | — |

### IpListSyncRun

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `trigger` | `trigger` | `string` | singular | — |
| `status` | `status` | `string` | singular | — |
| `result_code` | `resultCode` | `string` | singular | — |
| `error` | `error` | `string` | singular | — |
| `http_status` | `httpStatus` | `int32` | singular | — |
| `entry_count` | `entryCount` | `int32` | singular | — |
| `ipv4_count` | `ipv4Count` | `int32` | singular | — |
| `ipv6_count` | `ipv6Count` | `int32` | singular | — |
| `added_count` | `addedCount` | `int32` | singular | — |
| `removed_count` | `removedCount` | `int32` | singular | — |
| `started_at` | `startedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `finished_at` | `finishedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### IpListSyncStatus

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `status` | `status` | `string` | singular | never_synced \| healthy \| syncing \| held \| failed \| paused |
| `result_code` | `resultCode` | `string` | singular | — |
| `last_error` | `lastError` | `string` | singular | — |
| `last_attempt_at` | `lastAttemptAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `last_success_at` | `lastSuccessAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `next_sync_at` | `nextSyncAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `consecutive_failures` | `consecutiveFailures` | `int32` | singular | — |

### PolicyCrsExclusionPlugin

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `policy_id` | `policyId` | `string` | singular | — |
| `plugin_id` | `pluginId` | `string` | singular | — |
| `plugin_slug` | `pluginSlug` | `string` | singular | — |
| `tx_variable` | `txVariable` | `string` | singular | — |
| `enabled` | `enabled` | `bool` | singular | — |
| `path_prefix` | `pathPrefix` | `string` | singular | Optional URI prefix. Empty = applies to every request the policy sees; non-empty = emits a phase-1 @beginsWith SecRule so the CRS exclusion variable only flips on for that path. |
| `sort_order` | `sortOrder` | `int32` | singular | — |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### RateLimitDeploymentTarget

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `name` | `name` | `string` | singular | — |
| `local` | `local` | `bool` | singular | — |
| `status` | `status` | `string` | singular | An Agent stays pending after applying this revision until it acknowledges the serving grant for the same bundle. |

### RateLimitEditReceipt

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `request_id` | `requestId` | `string` | singular | — |
| `status` | `status` | `string` | singular | queued, publishing, applied, failed, superseded or saved (no deployment targets). The applied status requires confirmation from every captured target. |
| `targets` | `targets` | [`RateLimitDeploymentTarget`](#ratelimitdeploymenttarget) | repeated | — |
| `can_restore` | `canRestore` | `bool` | singular | — |
| `can_retry` | `canRetry` | `bool` | singular | — |
| `revision` | `revision` | `int64` | singular | _JSON string (64-bit ints are quoted)._ |

### RateLimitEndpointRecord

RateLimitEndpointRecord is one canonical rolling-window rule. Policy-wide rows are reusable defaults; site rows override an inherited rule with the same path + HTTP-method signature.

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `policy_id` | `policyId` | `string` | singular | — |
| `site_id` | `siteId` | `string` | singular | Optional site id. Empty = policy-wide rule; set = site-scoped overlay that only runs when the matching site is compiled. There is no scalar rate-limit policy layer. |
| `path_pattern` | `pathPattern` | `string` | singular | — |
| `method_mode` | `methodMode` | `string` | singular | Explicit method contract: "any" ignores methods; "include" requires at least one canonical HTTP token in methods. Empty never means ANY. |
| `methods` | `methods` | `string` | repeated | — |
| `action` | `action` | `string` | singular | "block" affects only matching requests; "ban" rejects every request from the resolved IP in ban_scope; "challenge" runs the browser-check flow. |
| `sort_order` | `sortOrder` | `int32` | singular | — |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `enforcement_mode` | `enforcementMode` | `string` | singular | Observation is a rule mode, never an action. "observe" records the exact would-enforce decision without interrupting traffic; "enforce" applies it. |
| `verified_request_count` | `verifiedRequestCount` | `int32` | singular | Resolved browser-check values. For comfort/standard/strict the server derives and canonicalizes these from request_count/window_seconds. They are caller-controlled only when challenge_profile is custom. |
| `verified_window_seconds` | `verifiedWindowSeconds` | `int32` | singular | — |
| `challenge_ttl_seconds` | `challengeTtlSeconds` | `int32` | singular | — |
| `clearance_ttl_seconds` | `clearanceTtlSeconds` | `int32` | singular | — |
| `proof_difficulty` | `proofDifficulty` | `int32` | singular | — |
| `bind_network` | `bindNetwork` | `bool` | singular | — |
| `counting_key` | `countingKey` | `string` | singular | Per-client identity: "ip" \| "session" \| "header:&lt;name&gt;". |
| `request_count` | `requestCount` | `int32` | singular | Allow N requests in the T-second rolling window; request N+1 starts the fixed action episode. |
| `window_seconds` | `windowSeconds` | `int32` | singular | — |
| `mitigation_seconds` | `mitigationSeconds` | `int32` | singular | How long a newly-triggered block/ban/challenge episode remains active. Blocked requests do not extend this TTL. |
| `ban_scope` | `banScope` | `string` | singular | Required only for action=ban: "site" \| "global". Global means every site in this tenant, not every tenant on the node. |
| `challenge_profile` | `challengeProfile` | `string` | singular | Required only for action=challenge: "comfort" \| "standard" \| "strict" \| "custom". A preset is the sole operator intent; conflicting raw values are ignored and re-derived. |

### RuleOverride

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `id` | `id` | `string` | singular | — |
| `policy_id` | `policyId` | `string` | singular | — |
| `crs_rule_id` | `crsRuleId` | `string` | singular | — |
| `removed_targets` | `removedTargets` | `string` | repeated | — |
| `added_targets` | `addedTargets` | `string` | repeated | — |
| `tags` | `tags` | `string` | repeated | — |
| `rationale` | `rationale` | `string` | singular | — |
| `created_at` | `createdAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `updated_at` | `updatedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `site_id` | `siteId` | `string` | singular | Optional site id. When empty the override is policy-wide (applies to every site that attaches the policy); when set, it only runs when the matching site is being compiled. WAF_POLICY_DESIGN § 3.2. |
| `scope` | `scope` | `string` | singular | Optional canonical, segment-bounded path prefix. Empty means all paths in the selected site/policy; otherwise includes this path and children. Distinct scopes coexist. Methods/hosts are unrestricted when their lists are empty; path_exact opts into exact rather than path-tree matching. |
| `score_override` | `scoreOverride` | `int32` | optional (explicit) | Optional explicit score override (PR 3). proto3 `optional` gives presence tracking so the operator can set 0 to suppress the rule's anomaly contribution entirely (defect C5). When unset and `action_enum != SCORE_OVERRIDE`, the rule's default contribution stays untouched. |
| `action_enum` | `actionEnum` | [`RuleOverrideAction`](#ruleoverrideaction) | singular | Required canonical action verb. |
| `name` | `name` | `string` | singular | Display metadata; never used to infer executable scope. |
| `path_exact` | `pathExact` | `bool` | singular | False retains the historical segment-bounded path-and-children match. |
| `methods` | `methods` | `string` | repeated | Empty lists mean every method / every host in the selected owner. |
| `hosts` | `hosts` | `string` | repeated | — |
| `lifecycle` | `lifecycle` | [`RuleOverrideLifecycle`](#ruleoverridelifecycle) | singular | Read-only summary populated on inventory and review reads. |

### RuleOverrideBatchPlan

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `token` | `token` | `string` | singular | — |
| `changes` | `changes` | [`RuleOverrideChangePlan`](#ruleoverridechangeplan) | repeated | — |

### RuleOverrideChangePlan

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `token` | `token` | `string` | singular | — |
| `kind` | `kind` | [`RuleOverrideChangeKind`](#ruleoverridechangekind) | singular | — |
| `result` | `result` | [`RuleOverride`](#ruleoverride) | singular | — |
| `related` | `related` | [`RuleOverride`](#ruleoverride) | repeated | — |
| `added_targets` | `addedTargets` | `string` | repeated | — |
| `covered_targets` | `coveredTargets` | `string` | repeated | — |
| `conflict` | `conflict` | `string` | singular | — |
| `replaced_policy_overrides` | `replacedPolicyOverrides` | [`RuleOverride`](#ruleoverride) | repeated | — |
| `source_id` | `sourceId` | `string` | singular | Removed only when moving an existing exception into another scope row. |

### RuleOverrideLifecycle

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `review_by` | `reviewBy` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `reviewed_at` | `reviewedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `review_state` | `reviewState` | `string` | singular | due, soon (within seven days) or scheduled. Deadlines are advisory. |
| `broad_reason` | `broadReason` | `string` | singular | detector or unrestricted_fields when closer inspection is recommended. |
| `active_sites` | `activeSites` | `uint32` | optional (explicit) | Currently bound active sites after site-specific precedence. Requires site:read. |

### RuleOverrideTraffic

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `state` | `state` | `string` | singular | available, restricted, unbound, too_many_sites or unavailable. |
| `start` | `start` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `end` | `end` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `examined` | `examined` | `uint32` | singular | Latest 200 retained accesses, independent of detector outcomes. |
| `matching_scope` | `matchingScope` | `uint32` | singular | — |
| `incomplete` | `incomplete` | `uint32` | singular | — |
| `has_more` | `hasMore` | `bool` | singular | — |
| `last_matching_at` | `lastMatchingAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |

### UpstreamCrsExclusionPluginRelease

| Field | JSON key | Type | Cardinality | Description |
|---|---|---|---|---|
| `slug` | `slug` | `string` | singular | — |
| `tag` | `tag` | `string` | singular | — |
| `name` | `name` | `string` | singular | — |
| `published_at` | `publishedAt` | `google.protobuf.Timestamp` | singular | _RFC 3339 string, e.g. `2026-07-26T09:00:00Z`._ |
| `prerelease` | `prerelease` | `bool` | singular | — |
| `draft` | `draft` | `bool` | singular | — |
| `body` | `body` | `string` | singular | — |

## Enums

### RuleOverrideAction

RuleOverrideAction is the canonical operator-visible verb for a CRS override. UNSPECIFIED is invalid on writes; DEFAULT explicitly leaves the rule action unchanged for target or scope-only overrides.

| Value | Number | Description |
|---|---|---|
| `RULE_OVERRIDE_ACTION_UNSPECIFIED` | 0 | — |
| `RULE_OVERRIDE_ACTION_DEFAULT` | 1 | — |
| `RULE_OVERRIDE_ACTION_DISABLE` | 2 | — |
| `RULE_OVERRIDE_ACTION_LOG_ONLY` | 3 | — |
| `RULE_OVERRIDE_ACTION_SCORE_OVERRIDE` | 4 | — |

### RuleOverrideChangeKind

| Value | Number | Description |
|---|---|---|
| `RULE_OVERRIDE_CHANGE_KIND_UNSPECIFIED` | 0 | — |
| `RULE_OVERRIDE_CHANGE_KIND_CREATE` | 1 | — |
| `RULE_OVERRIDE_CHANGE_KIND_MERGE` | 2 | — |
| `RULE_OVERRIDE_CHANGE_KIND_UPDATE` | 3 | — |
| `RULE_OVERRIDE_CHANGE_KIND_MOVE_MERGE` | 4 | — |
| `RULE_OVERRIDE_CHANGE_KIND_COVERED` | 5 | — |
| `RULE_OVERRIDE_CHANGE_KIND_CONFLICT` | 6 | — |
