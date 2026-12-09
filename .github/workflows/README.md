# quota-groups-management-e2e-test

End-to-end (E2E) tests for the [quota-groups-management](../quota-groups-management) component.

The tests run the component's real pipelines in the PROD tenant, the same way an operator would, and check the results in the pipeline logs. Quota requests always run with **WhatIf**, so **no quota is ever moved**.

- User story: 3441190
- Test plan: AZURE-Platform Governance > Quota Groups Management
- Schedule: weekly, Mondays 05:00 UTC, from `main`

## What the suite tests

| ID | ADO test case | Component pipeline | What it checks |
|---|---|---|---|
| E2E-01 | 3442099 | Get subscription quota | Returns the quota limit for a known SKU (both regions) |
| E2E-02 | 3442100 | Get subscription quota | An unknown SKU fails with "is not valid resource name" and shows no quota (both regions) |
| E2E-03 | 3442101 | Retrieve SKUs | Lists the available SKUs for the test subscription and region (both regions) |
| E2E-04 | 3442102 | Request quota (WhatIf) | A request for 10 is planned correctly, and the recipient's real quota is unchanged afterwards (both regions) |
| E2E-05 | 3442103 | Request quota (WhatIf) | A request for 100 is spread fairly across donors, and no donor goes below its usage |
| E2E-06 | 3442104 | Request quota (WhatIf) | A request for 25 is rounded up to 30 when only donors give |
| E2E-07 | 3442105 | Request quota (WhatIf) | Every planned donor has no compute in North or West Europe |
| E2E-08 | 3442106 | Request quota (WhatIf) | The recipient is never chosen as a donor |
| E2E-09 | 3442107 | Request quota (WhatIf) | A request for 0 fails and plans no transfer (see known issues) |
| E2E-10 | 3442108 | All | No `##[error]` in a successful run. No separate test: covered by the error check in E2E-01, 03, 04, 05 and 06 |

E2E-05, E2E-07 and E2E-08 share one Request quota run, to save time. E2E-05 to E2E-09 run in the first region only (`westeurope`); E2E-04 covers both regions.

**Out of scope:** the Create quota group and Remove quota group pipelines (one-time activities), and real quota transfers (planned later as E2E-14 and E2E-15, once a test-only donor option exists). Adding and removing subscriptions are covered by manual test cases in the test plan.

## How it works

```
pipelines/pipeline.yml
 ├─ Job 1: reads the shared trigger token (ccoePipelinesTriggerToken) from Key Vault
 └─ Job 2: runs Pester with the values from vars.yml
      └─ scripts/QuotaGroups.EndToEnd.Tests.ps1
           ├─ triggers a component pipeline through the Azure DevOps REST API (PipelineUtils.ps1)
           ├─ waits for it, then reads the log of its PROD task
           └─ checks the log
```

Each test first checks that the pipeline started, that its PROD stage ran (not skipped), and that the PROD job and task exist. It then checks the results for that test case. Every failure message says where to look.

The component pipelines' PROD stage only runs when the run is manual, the tenant is `PROD` and the branch is `main`, so the tests always send those values.

## Folder structure

```
quota-groups-management-e2e-test/
├── environments/swissre_com/prod/vars.yml     settings for the PROD tenant
├── pipelines/pipeline.yml                     the test pipeline
├── scripts/QuotaGroups.EndToEnd.Tests.ps1     the Pester tests
└── README.md
```

## Settings (`vars.yml`)

| Variable | What it is |
|---|---|
| `privatePoolName` | Agent pool for both jobs |
| `azureSubscriptionConnection` | Service connection that can read the Key Vault |
| `KVName` | Key Vault holding the trigger token |
| `subscriptionConnection` | Service connection used to run Pester |
| `subscriptionId` | Test subscription (CCOEPLAT NONPROD CONNECTED 1). Must be a member of the quota group, with Microsoft.Quota and Microsoft.Compute registered |
| `quotaLocations` | Regions to test, comma-separated, no spaces (`westeurope,northeurope`) |
| `quotaSku` | Quota family name used by the tests (for example `StandardDDv4Family`). Must be a quota family name, not a VM size |
| `getSubscriptionPipelineId` | Definition ID of Get subscription quota |
| `retrieveSkuPipelineId` | Definition ID of Retrieve SKUs |
| `requestQuotaPipelineId` | Definition ID of Request quota |

## Running the tests

### In Azure DevOps
- **Scheduled:** every Monday 05:00 UTC, from `main`.
- **Manually:** Run pipeline, then pick your branch. The component pipelines still run from `main`; only the test code comes from your branch.
- **Run time:** about 90–100 minutes. A Request quota run takes about 13 minutes, and the suite makes about 6 of them. Longer when the agent queue is busy. The job timeout is 180 minutes.

### Locally (PowerShell 7 and Pester 5)
Create a Personal Access Token in Azure DevOps with **Build: Read & execute**, then from the repo root:

```powershell
Import-Module Pester -MinimumVersion 5.5

$env:PAT_TOKEN = Read-Host "PAT" -MaskInput
$env:SYSTEM_ACCESSTOKEN = $env:PAT_TOKEN

$container = New-PesterContainer -Path ./components/quota-groups-management-e2e-test/scripts/QuotaGroups.EndToEnd.Tests.ps1 -Data @{
    Tenant                    = "PROD"
    SubscriptionId            = "<test subscription ID>"
    Locations                 = @("westeurope")
    Sku                       = "StandardDDv4Family"
    GetSubscriptionPipelineId = "<ID>"
    RetrieveSkuPipelineId     = "<ID>"
    RequestQuotaPipelineId    = "<ID>"
}

$config = New-PesterConfiguration
$config.Run.Container = $container
$config.Output.Verbosity = "Detailed"
$config.Filter.FullName = "*E2E-01*"   # optional: run only some tests
Invoke-Pester -Configuration $config
```

Never save the token in a file.

## Side effects of a run (expected)

- **Every component pipeline run registers a change in CMDB**, through the auditor task in the component pipelines. A full run creates about 13.
- **E2E-02 and E2E-09 make the component pipeline fail on purpose.** Their runs show red in the component pipelines' history; this is expected.
- **Runs are triggered with the shared trigger token,** so they appear under the token owner's name. If `RunPipeline` starts failing, check whether the token has expired, and ask the maintainers to renew it.
- **The Request quota runs plan to take quota from real donor subscriptions,** including PROD ones. Nothing moves, because the tests always send `whatIf = true`. Don't remove that line from `Invoke-RequestQuota`.

## Known issues

| Issue | Effect on the tests | Status |
|---|---|---|
| The donor plan can show usage 0 for donors that do use quota. In a real run, those transfers fail with BadRequest while the run stays green | Not visible in WhatIf runs. E2E-05's "no donor below usage" check reads the plan, so it can't catch it yet | Known by the component owner; fix planned |
| The Request quota script doesn't validate the amount. 0 or negative values aren't rejected at the start; the run scans all donors (about 13 minutes) and fails with "No quota could be allocated from donors" | E2E-09 passes, but not because of a clear rejection. Only 0 is tested for now | Raised with the component owner. When validation is added, update E2E-09 to check the message and add -10 |
| In WhatIf mode, the last log line still says "Transferred" | None. E2E-04 reads the real quota afterwards to prove nothing changed | Raised with the component owner |
| Every run warns "Get Group Usages API is supported for enforced groups only", so the quota group pool is never used | All quota comes from donors. The tests handle both cases (pool used or not) | Raised with the component owner |
| The Get subscription quota "ALL" option prints no SKU rows | Not tested | Raised with the component owner |

## When a test fails

| Failure message mentions | Likely cause |
|---|---|
| "should start (check the pipeline ID and the trigger token)" | Wrong pipeline ID in `vars.yml`, or the trigger token expired |
| "should run (check tenant = PROD and branch = main)" | The PROD stage was skipped. Check the stage condition in the component pipeline |
| "was it renamed in the pipeline YAML?" | A stage, job or task name changed in the component pipeline. Update the names in the helper functions |
| "should have succeeded" | The component pipeline failed. The problem lines from its log are printed above the failure |
| "no errors, even when the run is green" | The component run had `##[error]` lines but still succeeded |
| "is Microsoft.Compute registered?" | The test subscription has no compute quota. Check its resource providers |
| A timeout | The component run waited too long for an agent. Check the agent queue before suspecting the code |
