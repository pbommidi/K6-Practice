# Quota Groups Management E2E Tests
 
End-to-end tests for the [Quota Groups Management component](../quota-groups-management/README.md).
 
The tests trigger the component's pipelines in the PROD tenant, the same way an operator would, and validate the results from the pipeline logs. Quota requests always run with `whatIf = true`, so no quota is moved.
 
- User story: 3441190
- Test plan: AZURE-Platform Governance > Quota Groups Management
- Schedule: weekly, Mondays 05:00 UTC, from `main`
 
## Owners
 
| Role | Name |
|---|---|
| E2E test suite author | Prem Bommidi |
| Component owner | Luis Martín-Caro |
 
## Structure
 
```
quota-groups-management-e2e-test/
├── environments/swissre_com/prod/vars.yml     environment variables
├── pipelines/pipeline.yml                     test pipeline
├── scripts/QuotaGroups.EndToEnd.Tests.ps1     Pester tests
└── README.md
```
 
## How it works
 
1. **Get the trigger token** - The first job reads `ccoePipelinesTriggerToken` from Key Vault and passes it to the test job.
2. **Run Pester** - The second job runs `QuotaGroups.EndToEnd.Tests.ps1` with the values from `vars.yml`.
3. **Trigger the component pipelines** - Each test starts a component pipeline on `main` with tenant `PROD`, using the shared helpers in [E2E Test Shared](../e2e-test-shared/README.md).
4. **Validate the logs** - Each test checks that the PROD stage ran, then reads the log of the PROD task and validates the result.
 
## Variables
 
| Variable | Description |
|---|---|
| `privatePoolName` | Agent pool for both jobs |
| `azureSubscriptionConnection` | Service connection used to read the Key Vault |
| `KVName` | Key Vault that holds the trigger token |
| `subscriptionConnection` | Service connection used to run the tests |
| `subscriptionId` | Test subscription (CCOEPLAT NONPROD CONNECTED 1). Must be a quota group member with `Microsoft.Quota` and `Microsoft.Compute` registered |
| `quotaLocations` | Regions to test, comma-separated without spaces (`westeurope,northeurope`) |
| `quotaSku` | Quota family name used by the tests (for example `StandardDDv4Family`) |
| `getSubscriptionPipelineId` | Definition ID of the Get subscription quota pipeline |
| `retrieveSkuPipelineId` | Definition ID of the Retrieve SKUs pipeline |
| `requestQuotaPipelineId` | Definition ID of the Request quota pipeline |
 
## Test Scenarios
 
The test script validates these scenarios:
 
1. **E2E-01 Get subscription quota** - Returns the quota limit for a known SKU in both regions.
2. **E2E-02 Unknown SKU** - Fails with "is not valid resource name" and shows no quota, in both regions.
3. **E2E-03 Retrieve SKUs** - Lists the available SKUs for the test subscription and region, in both regions.
4. **E2E-04 Request quota with WhatIf (10)** - Plans the request correctly, and the recipient's real quota is unchanged afterwards, in both regions.
5. **E2E-05 Request quota with WhatIf (100)** - Spreads the quota fairly across donors, and no donor goes below its usage.
6. **E2E-06 Request quota with WhatIf (25)** - Rounds the amount up to 30 when only donors give.
7. **E2E-07 Donors have no compute** - Every planned donor has no compute in North or West Europe.
8. **E2E-08 Recipient is never a donor** - The recipient never appears in the donor plan.
9. **E2E-09 Zero amount** - A request for 0 fails and plans no transfer.
10. **E2E-10 No hidden errors** - No `##[error]` lines in successful runs. Covered by the error checks in E2E-01, 03, 04, 05 and 06.
 
E2E-05, E2E-07 and E2E-08 share one Request quota run. E2E-05 to E2E-09 run in the first region only.
 
A full run takes about 90-100 minutes, because each Request quota run takes about 13 minutes.
 
## Expected Side Effects
 
- Each component pipeline run registers a change in CMDB.
- E2E-02 and E2E-09 make the component pipelines fail on purpose; those runs show red in their history.
- Runs appear under the owner of the trigger token.
- Request quota runs plan transfers from real donor subscriptions, but nothing moves because `whatIf` is always `true`. Do not remove `"whatIf" = $true` from `Invoke-RequestQuota`.
 
## Known Issues
 
- **Donor usage shown as 0:** The donor plan can show usage 0 for donors that do use quota. WhatIf runs can't detect this. A fix is planned in the component.
- **No amount validation:** The Request quota script doesn't reject 0 or negative amounts at the start; the run fails later with "No quota could be allocated from donors". E2E-09 only tests 0 until validation is added.
- **WhatIf summary wording:** In WhatIf mode the last log line still says "Transferred". E2E-04 reads the real quota afterwards to confirm nothing changed.
- **Quota group pool not used:** Every run warns "Get Group Usages API is supported for enforced groups only", so all quota comes from donors.
 
## Troubleshooting
 
- **Pipeline trigger failed:** Verify the pipeline IDs in `vars.yml`, the Azure DevOps access token, and the `ccoePipelinesTriggerToken` secret.
- **PROD stage skipped:** Confirm the tests send tenant `PROD` and branch `main`, and check the stage condition in the component pipeline.
- **Stage, job or task not found:** A name changed in the component pipeline YAML. Update the names in the helper functions in `BeforeAll`.
- **Component run failed:** The problem lines from the component log are printed just before the failure.
- **Errors in a successful run:** The component run logged `##[error]` but still succeeded. Check the component log.
- **No quota entries returned:** Confirm `Microsoft.Compute` is registered on the test subscription.
- **Timeout:** The component run waited too long for an agent. Check the agent queue before investigating the code.
 
## Related Docs
 
- [Quota Groups Management Component](../quota-groups-management/README.md)
- [E2E Test Shared](../e2e-test-shared/README.md)
- [Azure quota groups](https://learn.microsoft.com/en-us/azure/quotas/quota-groups)
- [Azure DevOps Pipelines REST API: Run pipeline](https://learn.microsoft.com/en-us/rest/api/azure/devops/pipelines/runs/run-pipeline)
- [Pester](https://pester.dev)
 
