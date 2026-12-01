# Integration API 422 responses

Endpoints in `TrustMark Retrofit Integration` return **HTTP 422** when they catch `InvalidOperationException`. The response body is:

```json
{ "message": "<exception message>" }
```

The message is `InvalidOperationException.Message`. Each endpoint section lists the strings that action can return, including exceptions thrown by services and repositories on its call path. Values filled in at runtime are shown as `{name}`.

Some actions return a validation payload instead of `{ message }` when a request DTO fails validation:

```json
{
  "status": "ValidationFailed",
  "reasons": [
    { "field": "<field>", "reason": "Is required" }
  ]
}
```

`ProjectComplete` and `ProjectAmend` prefix a message that contains `There is an error in XML document` with `rdSAPFileContent supplied content: `.

## GET /Data/Assessment

`AssessmentController.GetAssessmentAsync`

### AssessmentController.GetAssessmentAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Request.AssessmentReference is required`
- `Request.Postcode is required`

## POST /Data/AssessmentSubmit

`AssessmentController.AssessmentSubmitAsync`

Validation failure returns `ValidationFailResponse` (`status` = `ValidationFailed`) instead of `{ message }`.

### CreateAssessmentDtoValidator

- `input`: Is required
- `RdSAPFileContent`: Is required
- `OwnerTMLN`: Is required
- `AssessorTMLN`: Is required

### AssessmentController.AssessmentSubmitAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `SupportingDocumentAttachments must contain a '{AssessmentReport}'`
- `Defect '{DefectType}' has too many EvidenceImageUrls`
- `Defect '{DefectType}' has an invalid EvidenceImageUrl`
- `Defect '{DefectType}' {evidence} doesn't exist or is zero bytes`

### RetrofitAssessmentService.CompleteAssessmentAsync

- `Existing Assessment could not be found`
- `Assessment {RetrofitReference} has already been completed`
- `PropertyAddress has not been match yet for '{RetrofitReference}'`
- `The postcode matched with ({Postcode}) is different to that listed on the RdSAP file ({AddressPostcode})`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitAssesmentRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### SupportingDocumentService.ValidateDocuments

- `Required documents are missing ({Count} {validateAtStage}): {string.Join(", ", missing)}`

### SupportingDocumentService.CreateAsync

- `A project or assessment does not exist with id ='{retrofitProjectId}'.`
- `A supporting document already exists with '{DocumentId}'.`
- `A lodgement does not exist with id ='{LodgementId}'.`

### SupportingDocumentRepository.CreateAsync

- `The key is not unique`

### SupportingDocumentService.ValidateSupportingDocument

- `Document type must be '{MonitoringAndEvaluationOutcomes}' or '{Other}'`
- `Document file size must be less than {MaxFileSize}MB`

### RetrofitAssessmentService.CreateAsync

- `A risk assement already exists with '{RetrofitReference}'.`
- `Something doesn't look right. The UPRN provided in the RdSAP file is {UPRN} which is for address '{assessment.PropertyAddress.GetAddressSingleLine()}'. This is different to the property address provided in the RdSAP file '{rdSapAddress}'. The RdSAP Postcode is '{AddressPostcode}'. Please check this is exactly correct and does not have additional white space characters.`
- `The postcode matched ({Postcode}) is different to that listed on the RdSAP file ({AddressPostcode})`
- `Floor area must be greater than zero`

### RetrofitAssesmentRepository.CreateAsync

- `The key is not unique`

### RetrofitAssessmentService.CheckValidAssessmentTrade

- `OwnerTMLN '{OwnerTMLN}' could not be validated as an active TMLN.`
- `TMLN '{OwnerTMLN}' does not hold the required Retrofit Assessment/Coordinator trade`
- `Your Scheme Provider has determined that Retrofit Assessments are to be completed through their system. {OwnerTMLN} {AssessorSchemeId}`

### RetrofitAssessmentService.CheckPASVersionIsValid

- `PAS Version not valid '{PASVersion}'. Available PAS Versions are {string.Join(", ", pasVersions.Select(x => $"'{x.Version}'"))}`

### PASVersionsConfigurations.PAS2035_2019

- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please create the retrofit assessment under the PAS 2035:2023 standard. Inspection Date: {AssessmentDate}`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025. The assessment for this this project was lodged after the 30th March 2025, please create the retrofit assessment and project under the PAS 2035:2023 standard.`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please lodge measures using the PAS 2035:2023 standard.`

### SupportingDocumentService.MapFileInfoForSupportingDocuments

- `Cannot have more than 700 supporting documents ({Count} have been attempted).`
- `SupportingDocument {UploadSource} has an invalid DocumentType option of '{DocumentType}'`
- `SupportingDocument has an empty FileUploadToken for '{DocumentType}'.`
- `SupportingDocument '{UploadSource}' is an empty file of 0 bytes`
- `SupportingDocument '{UploadSource}' with filename '{Filename}' could not be found`

### OwnershipService.AssignOwnership

- `RetrofitAccountIdentity is not present on this user`
- `Owner TMLN has not been supplied`
- `TMLN '{ownerTMLN}' does not have an account - they need have an account and grant you third party access`
- `You do not have permission to lodge on behalf of {ownerTMLN}`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAssessmentService.Initialise

- `Problems ensuring a valid RdSAP: {message}`
- `RRN is not valid {RRN}`
- `Inspection date is missing`
- `Inspection date must not be older than 30th June 2019 ({report.ReportHeader.InspectionDate.ToString("dd/MM/yyyy")})`
- `Inspection date must not be in the future ({report.ReportHeader.InspectionDate.ToString("dd/MM/yyyy")})`

### RetrofitAssessmentService.Map

- `Missing main heating info from property-summary main-heating`
- `Missing or invalid value for property-summary total-floor-area`
- `SAPVersion {sapVersion} is not valid`
- `SAP-Data is missing from the input RdSAP file`
- `SAP-Property-Details is missing from the input RdSAP file`
- `SAP-Energy-Source is missing from the input RdSAP file`
- `SAP-Heating is missing from the input RdSAP file`
- `Main-Heating-Details is missing from the input RdSAP file`
- `Energy-Assessment is missing from the input RdSAP file`
- `Property-Summary is missing from the input RdSAP file`

## PUT /Data/AssessmentUpgradePublic

`AssessmentController.AssessmentUpgradePublicAsync`

### AssessmentController.AssessmentUpgradePublicAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Request.AssessmentReference is required`
- `Request.Postcode is required`

### RetrofitAssessmentService.UpgradeAssessmentToPublicAsync

- `Existing Assessment could not be found`
- `PropertyAddress has not been match yet for '{RetrofitReference}'`
- `The postcode matched with ({Postcode}) is different to that listed on the RdSAP file ({AddressPostcode})`
- `Assessment {RetrofitReference} has already been made public`
- `RetrofitReference is missing for assessment '{RetrofitAssessmentId}'`
- `RetrofitMatrixType could not be found '{ECO4}'`
- `There is no credit remaining in account {TMLN} {AccountHolderName}, please topup this account to continue`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitAssesmentRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### WalletService.CheckCreditAvailable

- `RetrofitAccountId not supplied`

### RetrofitAccountService.GetServiceCost

- `Could not find the {feeCategory} service charge for {chargeableService} under {Type}`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

## POST /Data/CertificationBodyAudit

`CertificationBodyAuditController.GetByIdAsync`

### CertificationBodyAuditController.GetByIdAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `RetrofitProjectId is required`
- `CertificationBodyAuditId is required`

### CertificationBodyAuditService.GetByIdAsync

- `RetrofitProject '{retrofitProjectId}' could not be found`
- `CertificationBodyAudit '{certificationBodyAuditId}' could not be found`

## PUT /Data/CertificationBodyAuditAmend

`CertificationBodyAuditController.UpdateAsync`

Validation failure returns `ValidationFailResponse` (`status` = `ValidationFailed`) instead of `{ message }`.

### UpdateCertificationBodyAuditDtoValidator

- `input`: Is required
- `RetrofitProjectId`: Is required
- `CertificationBodyAuditId`: Is required
- `Status`: Is required

### CertificationBodyAuditController.UpdateAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `EvidenceUpload is missing a FileUploadToken`
- `EvidenceUpload is missing a Filename`
- `EvidenceUpload file '{FileUploadToken}' with filename '{Filename}' could not be found or is empty`

### CertificationBodyAuditService.UpdateAsync

- `Existing Certification Body Audit could not be found`
- `Existing retrofit project {RetrofitProjectId} could not be found`
- `RetrofitProjectId is incorrect`
- `Updated measure with UMR '{UMR}' does not match with any existing measure`

### CertificationBodyAuditRepository.UpdateAsync

- `CertificationBodyAuditId provided does not match the CertificationBodyAudit`
- `Cannot update an item that doesn't exist`

### CertificationBodyAuditService.ValidateCBAudit

- `CertificationBodyAudit must not be null`
- `Date of inspection is required`
- `Inspection date must be within one year`
- `An audit appointment status is required`
- `Business registration date cannot be set to a future date`
- `Date registered business notified must be on or after the inspection date`
- `Remediation signed off date cannot be set to a future date`
- `Remediation signed off date must be on or after the inspection date`
- `Remediation signed off date must be on or after register business notified date`
- `Register business notified date must be set before setting remediation signed off date`
- `Measure first time outcome is required when audit status is Complete`
- `Open CAT1 must have a value when Total CAT1 is set`
- `Open CAT1 cannot exceed Total CAT1`
- `Number of major open must have a value when number of major total is set`
- `Number of major open cannot exceed number of major total`
- `Number of minor open (may affect) must have a value when number of minor total (may affect) is set`
- `Number of minor open (may affect) cannot exceed number of minor total (may affect)`
- `Number of minor open (no affect) must have a value when number of minor total (no affect) is set`
- `Number of minor open (no affect) cannot exceed number of minor total (no affect)`
- `Measure's fields CAT1 Total and CAT1 Open must be null when measure first time outcome is: {MeasureFirstTimeOutcome}`
- `Measure's fields CAT1 and Major (will affect system performance) Total and Open must be null when measure first time outcome is: {MeasureFirstTimeOutcome}`
- `Measure's fields CAT1, Major (will affect system performance) and Minor (may affect system performance over time) Total and Open must be null when measure first time outcome is: {MeasureFirstTimeOutcome}`
- `Measure's fields CAT1, Major (will affect system performance), Minor (may affect system performance over time) and Minor (will not materially affect system performance) Total and Open, Date Remediation fully signed off, Have CAT1s been made safe? and Remediation Status must be null when measure first time outcome is: {MeasureFirstTimeOutcome}`
- `CAT1 THEN Have CAT1's been made safe Must = 'N/A' when measure first time outcome is not CAT1`
- `Have CAT1's been made safe Must = 'Yes' or 'No' when measure first time outcome is CAT1`
- `All Measure's fields must be null when audit status is not 'Complete'`

### CertificationBodyAuditService.HasMeasureChanged

- `CertificationBodyAudit measure must not be null`

## POST /Data/CertificationBodyAuditDelete

`CertificationBodyAuditController.DeleteAsync`

### CertificationBodyAuditController.DeleteAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `RetrofitProjectId is required`
- `CertificationBodyAuditId is required`

### CertificationBodyAuditService.MarkDeletedAsync

- `Cannot find bespoke audit state with project Id {retrofitProjectId} {certificationBodyAuditId}`

### CertificationBodyAuditRepository.UpdateAsync

- `CertificationBodyAuditId provided does not match the CertificationBodyAudit`
- `Cannot update an item that doesn't exist`

### CertificationBodyAuditService.GetByIdAsync

- `RetrofitProject '{retrofitProjectId}' could not be found`
- `CertificationBodyAudit '{certificationBodyAuditId}' could not be found`

## POST /Data/CertificationBodyAuditSubmit

`CertificationBodyAuditController.CreateAsync`

Validation failure returns `ValidationFailResponse` (`status` = `ValidationFailed`) instead of `{ message }`.

### CreateCertificationBodyAuditDtoValidator

- `input`: Is required
- `RetrofitProjectId`: Is required
- `CertificationBodyAuditType`: Is required

### CertificationBodyAuditController.CreateAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`

### CertificationBodyAuditService.CreateAsync

- `Could not found project with retrofitProjectId: {retrofitProjectId}`

### CertificationBodyAuditRepository.CreateAsync

- `RetrofitProjectId is required`
- `The key is not unique`

### LodgementService.GetByRetrofitProjectIdAsync

- `A retrofit project does not exist with projectId '{retrofitProjectId}'`

## POST /Data/CertificationBodyAudits

`CertificationBodyAuditController.GetByProjectIdAsync`

### CertificationBodyAuditController.GetByProjectIdAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `RetrofitProjectId is required`

### CertificationBodyAuditService.GetByProjectIdAsync

- `RetrofitProject '{retrofitProjectId}' could not be found`

## POST /Data/FileUploadToken

`FileUploadTokenController.CreateFileUploadTokenAsync`

### FileUploadTokenController.CreateFileUploadTokenAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Request.Filename is required`
- `Request.Filename must contain a file extension`

## POST /Data/GetBalance

`BalanceController.GetBalanceAsync`

### BalanceController.GetBalanceAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Request.OwnerTMLN is required`
- `TMLN '{OwnerTMLN}' does not have an account - they need have an account and grant you third party access`
- `You do not have permission to access the account for {OwnerTMLN}`

### OwnershipService.HasThirdPartyAccess

- `Owner TMLN has not been supplied`
- `RetrofitAccountId has not been supplied`
- `TMLN '{ownerTMLN}' does not have an account - they need have an account and grant you third party access`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

## POST /Data/GetFunderReference

`FunderReferenceController.GetFunderReferenceAsync`

### FunderReferenceController.GetFunderReferenceAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Request.Postcode is required`
- `Request.Reference is required`
- `The postcode is incorrect for the funder reference '{funderReferences.First().Reference}'`

### FunderReferenceController.GetDtoResponse

- `Funder reference not found`
- `Funder not found`
- `Funder is no longer active`
- `Funder is is no longer accepting lodgements`
- `Funder reference is no longer useable`

## POST /Data/GuaranteePolicyCheck

`GuaranteePolicyCheckController.PostAsync`

### GuaranteePolicyCheckController.PostAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Request.PolicyReference is required`

### FinancialProtectionApiService.LookupGuaranteePolicyReferenceAsync

- `FinancialProtectionApiUrl is not configured`
- `FinancialProtectionApiKey is not configured`
- `FinancialProtection API returned {(int)res.StatusCode}: {responseBody}`

## PUT /Data/LodgementAmend

`LodgementController.AmendMeasureAsync`

### LodgementController.AmendMeasureAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Project not found with ProjectReference '{ProjectReference}'`
- `No measures have been suppplied to amend.`
- `You must provide either a UMR, MeasureId or ImprovementOptionEvaluationMeasureId in order to amend a measure`
- `HandoverDate has a time value and should just be a date`
- `InstalledDate has a time value and should just be a date`

### LodgementService.AmendMeasuresAsync

- `Existing lodgement could not be found`
- `A retrofit project does not exist with projectId '{RetrofitProjectId}'`
- `Measure with ImprovementOptionEvaluationMeasureId {ImprovementOptionEvaluationMeasureId} could not be found on lodgement {LodgementId}`
- `You have no credit remaining, please topup your account to continue`
- `Measure {MeasureId} could not be found on lodgement {LodgementId}`
- `Requested measure WorkTypeCode {WorkTypeCode} could not be found`
- `The selected measure type {MeasureType} is a different TrustMark Trade Code, must be {TrustMarkTradeCode}`
- `Cannot find business related to TMLN {WorkCarriedOutByTMLN}`
- `{UMR} Handover date must be after or on the Install date`
- `No changes have been supplied`

### EnergySupplierService.GetQueueUrl

- `Could not retrieve the URL for the queue '{queueName}' as it does not exist or you do not have access to it.`

### RetrofitProjectService.ResendProjectCompletionCertificateAsync

- `Project {projectReference} could not be found`
- `Project {projectReference} is not Complete`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

### LodgementRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### LodgementService.UpdateCompletedAsync

- `Existing lodgement could not be found`
- `Existing lodgement must be complete to perform this update`

### RemediationRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### LodgementService.ValidateInnovationMeasures

- `Innovation measure can only exist on ECO or GBIS lodgements`
- `Innovation measure product '{InnovationMeasureProduct}' could not be found for EcoName {Eco4Name}`
- `Innovation measure product must be selected for measure {WorkTypeCode}`
- `There are no options for Innovation measure product for measure {WorkTypeCode} {Eco4Name}`
- `Innovation measure number must be a value from {string.Join(",", numbersAllowed.ToArray())} for ECO measure {Eco4Name}`
- `Innovation measure product must be a value from {string.Join(",", productsAllowed.ToArray())} for ECO measure {Eco4Name}`

### LodgementService.ValidateAmendMeasureSchemeAndInstaller

- `Measure type work code '{WorkTypeCode}' not found`
- `Measure {WorkTypeCode} WorkCarriedOutByTMLN {WorkCarriedOutByTMLN} is invalid`
- `Measure {WorkTypeCode} WorkCarriedOutByTMLN {WorkCarriedOutByTMLN} is not registered for trade {TrustmarkTradeCode} on {measure.InstalledDate.Value.ToString("dd MMM yyyy")}`
- `Measure {WorkTypeCode} WorkCarriedOutBySchemeId {WorkCarriedOutBySchemeId} is invalid. Available {string.Join(", ", tradesAtDate.Select(x => x.SchemeId).ToArray().Distinct())}`

### AppDataService.GetPathwayRestrictedDWCodes

- `Cannot find PathwayRestrictedDWCodes '{pathway}' in matrix '{SelectionName}'`

### WalletService.CheckCreditAvailable

- `RetrofitAccountId not supplied`

### RetrofitAccountService.GetServiceCost

- `Could not find the {feeCategory} service charge for {chargeableService} under {Type}`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/LodgementCertificate

`LodgementCertificateController.GetAsync`

### LodgementCertificateController.GetAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Request.ProjectReference is required`
- `Request.LodgementId is required`
- `Project not found with ProjectReference {ProjectReference}.`
- `Lodgement not found with LodgementId {LodgementId}.`
- `You do not have permission to view lodgement certificate for project {LodgementId}`
- `Lodgement is not complete for {LodgementId}`

### RetrofitFileService.GetCertificate

- `The certificate is not generated yet, please try again later`

### LodgementService.GetByIdAsync

- `A retrofit project does not exist with projectId ='{retrofitProjectId}'.`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/LodgementSubmit

`LodgementController.LodgementSubmitAsync`

### LodgementController.LodgementSubmitAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Request.ProjectReference is required`
- `Request.OwnerTMLN is required`
- `Project not found with ProjectReference '{ProjectReference}'`
- `A MediumTermImprovementPlan could not be found for Project '{ProjectReference}'`
- `ImprovementOptionEvaluationMeasureReference '{ImprovementOptionEvaluationMeasureReference}' cannot be found on the MediumTermImprovementPlan.MeasuresEvaluated`
- `OwnerTMLN {OwnerTMLN} cannot submit lodgements against Project '{ProjectReference}'`
- `Could not create lodgement for projectId={RetrofitProjectId}.`
- `Could not complete lodgement for LodgementId ={LodgementId}.`

### LodgementService.CompleteLodgementAsync

- `Existing lodgement could not be found`
- `A retrofit project does not exist with projectId '{RetrofitProjectId}'`
- `The retrofit project '{ProjectReference}' does not have an owner TMLN {OwnerTMLN}`
- `The TMLN '{OwnerTMLN}' does not exist`
- `The TMLN '{OwnerTMLN}' is inactive, updates are not allowed`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### FunderReferenceRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### LodgementRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### SupportingDocumentService.ValidateDocuments

- `Required documents are missing ({Count} {validateAtStage}): {string.Join(", ", missing)}`

### SupportingDocumentService.GetPathwayRequiredDocuments

- `Existing retrofit project could not be found`
- `Project Risk Assessment could not be found`
- `Pathway {pathwayName} could not be found`

### SupportingDocumentService.CreateAsync

- `A project or assessment does not exist with id ='{retrofitProjectId}'.`
- `A supporting document already exists with '{DocumentId}'.`
- `A lodgement does not exist with id ='{LodgementId}'.`

### SupportingDocumentRepository.CreateAsync

- `The key is not unique`

### SupportingDocumentService.ValidateSupportingDocument

- `Document type must be '{MonitoringAndEvaluationOutcomes}' or '{Other}'`
- `Document file size must be less than {MaxFileSize}MB`

### LodgementService.CreateAsync

- `A retrofit project does not exist with projectId '{retrofitProjectId}'`
- `Project '{ProjectReference}' must be in state InProgress but is {Status}`
- `A medium term improvement plan does not exist with projectId ='{retrofitProjectId}'.`
- `RetrofitMatrix '{Type}' must be created after {CanCreateStart} and before {CanCreateEnd}`
- `Scheme {RetrofitCoordinatorSchemeId} is not allowed to create Lodgements for {SelectionName}`
- `The TMLN '{OwnerTMLN}' is inactive, updates are not allowed`
- `A lodgement already exists with '{LodgementId}'.`

### LodgementRepository.CreateAsync

- `The key is not unique`

### LodgementService.ValidateLodgementFunderReference

- `LodgementType '{LodgementType}' is not valid`
- `{SelectionName} does not allow Funder References and '{FunderReference}' was supplied on the lodgement.`
- `{SelectionName} requires a Funder Reference.`
- `Funder '{FunderId}' is not valid`
- `Funder '{OrganisationName}' is not available to lodge`
- `Funder Reference '{FunderReference}' is not valid for {OrganisationName}`
- `Funder Reference '{FunderReference}' is not available to be used.`
- `Funder Reference '{Reference}' postcode provided of '{FunderReferencePostcode}' does not match the postcode expected.`

### LodgementService.CheckPASVersionIsValid

- `PAS Version not valid '{PASVersion}'. Available PAS Versions are {string.Join(", ", pasVersions.Select(x => $"'{x.Version}'"))}`

### PASVersionsConfigurations.PAS2035_2019

- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please create the retrofit assessment under the PAS 2035:2023 standard. Inspection Date: {AssessmentDate}`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025. The assessment for this this project was lodged after the 30th March 2025, please create the retrofit assessment and project under the PAS 2035:2023 standard.`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please lodge measures using the PAS 2035:2023 standard.`

### LodgementService.ValidateMeasures

- `MeasureId is not set`
- `MeasureUMR is not set`
- `PercentageMeasureInstalled must be 'Yes' or 'No'`
- `MeasureCost is required for {SelectionName} lodgement measures`
- `MeasureCost is required for {SelectionName} lodgement measures when a funder reference is present`
- `CustomerContribution cannot be a negative value for {SelectionName} lodgement measure`
- `CustomerContribution is not allowed for {SelectionName} lodgement measures`
- `A handover date after the 31st October 2021 is no longer accepted for PAS 2030:2017 lodgements.`

### HighRiskQuestionService.ValidateMeasureQuestions

- `{matrixType} measure questions issues!{NewLine}{string.Join(Environment.NewLine, invalidQuestionDetails)}`

### AppDataService.GetPathwayRestrictedDWCodes

- `Cannot find PathwayRestrictedDWCodes '{pathway}' in matrix '{SelectionName}'`

### LodgementService.ValidateMeasuresStandaloneStyle

- `Measure Type with DW-Code '{WorkTypeCode}' could not be found`
- `Measure TrustmarkTradeCode '{TrustmarkTradeCode}' with DW-Code '{WorkTypeCode}' is restricted for this lodgement type`

### LodgementService.ValidateMeasure

- `Your Scheme Provider has determined that {SelectionName} lodgements are to be completed through their system. {TMLN}`

### LodgementService.ValidateMeasureProductInfo

- `Measure {WorkTypeCode} should have a Product Manufacturer`
- `Measure {WorkTypeCode} should have a Product Model`

### LodgementService.ValidateMeasureWHD

- `WHDReplaceWhatMeasure is required for lodgement type {LodgementType} from WHDReplaceWhatMeasureValues taxonomy`
- `WHDWorkConducted is required for lodgement type {LodgementType} from WHDWorkConductedValues taxonomy`

### LodgementService.ValidateMeasureSubcontractor

- `Measure {WorkTypeCode} IsSubcontractorInstall is not set`
- `Measure {WorkTypeCode} is a subcontractor install and requires a Subcontractor Business Name`

### LodgementService.ValidateMeasureSchemeAndInstaller

- `Measure {WorkTypeCode} WorkCarriedOutByTMLN {WorkCarriedOutByTMLN} is invalid`
- `Measure {WorkTypeCode} WorkCarriedOutByTMLN {WorkCarriedOutByTMLN} is not registered for trade {TrustmarkTradeCode} on {measure.InstalledDate.Value.ToString("dd MMM yyyy")}`
- `Measure {WorkTypeCode} WorkCarriedOutBySchemeId {WorkCarriedOutBySchemeId} is invalid. Available {string.Join(", ", tradesAtDate.Select(x => x.SchemeId).ToArray().Distinct())}`
- `Measure {WorkTypeCode} needs an Operative Certification Reference`

### LodgementService.ValidateInnovationMeasures

- `Innovation measure can only exist on ECO or GBIS lodgements`
- `Innovation measure product '{InnovationMeasureProduct}' could not be found for EcoName {Eco4Name}`
- `Innovation measure product must be selected for measure {WorkTypeCode}`
- `There are no options for Innovation measure product for measure {WorkTypeCode} {Eco4Name}`
- `Innovation measure number must be a value from {string.Join(",", numbersAllowed.ToArray())} for ECO measure {Eco4Name}`
- `Innovation measure product must be a value from {string.Join(",", productsAllowed.ToArray())} for ECO measure {Eco4Name}`

### LodgementService.ValidateMeasureGuarantee

- `Measure {WorkTypeCode} requires GuaranteeName`
- `Handover date is required to validate GuaranteeStartDate`
- `Measure {WorkTypeCode} GuaranteeName must be a value from {string.Join(",", values)}`
- `Measure {WorkTypeCode} GuaranteeName of {GuaranteeName} could not be found`
- `Measure {WorkTypeCode} GuaranteeStartDate is required`
- `Measure {WorkTypeCode} GuaranteeStartDate must be at or after {baseDate.ToString("dd/MM/yyyy")}`
- `Measure {WorkTypeCode} GuaranteeStartDate must be at or after {measure.InstalledDate.Value.ToString("dd/MM/yyyy")}`
- `Measure {WorkTypeCode} GuaranteePolicyReference is required`
- `Measure {WorkTypeCode} GuaranteeName {GuaranteeName} is not valid for scheme {WorkCarriedOutBySchemeId}`
- `Measure {WorkTypeCode} GuaranteeIssuedBy exceeds the maximum length of 100`
- `Measure {WorkTypeCode} GuaranteePolicyReference exceeds the maximum length of 50`
- `Measure {WorkTypeCode} has guarantee {ProductID} which is not valid for {SelectionName} lodgement measures`

### LodgementService.ValidateMeasureFlexiOrb

- `Measure {WorkTypeCode} requires Flexi-Orb Certificate Reference`

### LodgementService.ValidateMeasureMCS

- `Failed to validate MCS certificate '{measure.MCSCertificate?.CertificateNumber}' Reason certificate technology is '{Technology}' and measure technology is '{MCSTechnology}' ({WorkTypeCode})`
- `Failed to validate MCS certificate '{measure.MCSCertificate?.CertificateNumber}' Reason {Message}`
- `Failed to validate MCS certificate '{measure.MCSCertificate?.CertificateNumber}' has a postcode of '{result.Postcode?.ToUpper()}' which is different to the lodgement value of '{postcode?.ToUpper()}'`

### LodgementService.ValidateMeasureDates

- `Lodgement type {Type} phase {Phase} with handover date {measure.HandoverDate.Value.ToString("dd/MMM/yyyy HH:mm")} is not within the permitted handover date range. Must be after {localAuthorityProjectPhase.HandoverDateStart.ToString("dd/MMM/yyyy HH:mm")} and before {localAuthorityProjectPhase.HandoverDateEnd.ToString("dd/MMM/yyyy HH:mm")}`
- `Lodgement type {Type} with handover date {measure.HandoverDate.Value.ToString("dd/MMM/yyyy HH:mm")} must be completed after {matrix.HandoverDateStart.ToString("dd/MMM/yyyy HH:mm")} and before {matrix.HandoverDateEnd.ToString("dd/MMM/yyyy HH:mm")}`
- `Handover date must be after or on the Install date`

### LodgementService.ValidateMeasureType

- `Measure {WorkTypeCode} should have MeasureType '{Name}'`
- `Measure {WorkTypeCode} should have MeasureCategory '{Category}'`
- `Measure {WorkTypeCode} should have PasAnnex '{PasAnnex}'`
- `Measure {WorkTypeCode} should have Standard '{Standard}'`
- `Measure {WorkTypeCode} should have FinancialProtectionCategory '{FinancialProtectionCategory}'`

### LodgementService.ValidateMeasuresProjectStyle

- `DW-Code '{WorkTypeCode}' is not valid for ECO4`

### LodgementService.ValidateMeasureTypeAgainstIOE

- `Measure type work code '{WorkTypeCode}' not found`
- `Measure {WorkTypeCode} should have MeasureType '{MeasureType}' as the plan {string.Join(", ", dw)}`

### LodgementService.GetLodgementMeasureTypeWithValidateAgainstPlanMeasures

- `ImprovementOptionEvaluationMeasureId '{ImprovementOptionEvaluationMeasureId}' is not valid against the plan for project {RetrofitProjectReference}`
- `Measure Type with DW-Code '{WorkTypeCode}' could not be found`
- `Measure Type with DW-Code '{WorkTypeCode}' no longer exists`
- `ImprovementOptionEvaluationMeasureId '{ImprovementOptionEvaluationMeasureId}' is not valid against the plan for project {RetrofitProjectReference}. Expected trade code {TrustMarkTradeCode} (IOE {planMeasureWorkCode}) and supplied {TrustMarkTradeCode} ({Code}) on the lodgement`

### LodgementService.GetPlanMeasures

- `Can no longer find a current Medium Term Improvement Plan for RetrofitProjectId {retrofitProjectId}.`

### SupportingDocumentService.MapFileInfoForSupportingDocuments

- `Cannot have more than 700 supporting documents ({Count} have been attempted).`
- `SupportingDocument {UploadSource} has an invalid DocumentType option of '{DocumentType}'`
- `SupportingDocument has an empty FileUploadToken for '{DocumentType}'.`
- `SupportingDocument '{UploadSource}' is an empty file of 0 bytes`
- `SupportingDocument '{UploadSource}' with filename '{Filename}' could not be found`

### OwnershipService.AssignOwnership

- `RetrofitAccountIdentity is not present on this user`
- `Owner TMLN has not been supplied`
- `TMLN '{ownerTMLN}' does not have an account - they need have an account and grant you third party access`
- `You do not have permission to lodge on behalf of {ownerTMLN}`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/MCS

`MCSCertificateController.GetAsync`

### MCSCertificateController.GetAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Request.CertificateNumber is required`
- `MCS Certificate not found for certificate number {CertificateNumber}.`

## POST /Data/ProjectAmend

`ProjectController.ProjectAmendAsync`

If the exception message contains `There is an error in XML document`, the returned message is `rdSAPFileContent supplied content: ` followed by the original message.

### ProjectController.ProjectAmendAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Project not found with ProjectReference {ProjectReference}.`
- `You do not have permission to amend project {ProjectReference}`

### RetrofitProjectService.AmendAsync

- `Existing retrofit project could not be found {retrofitProjectId}`
- `You cannot amend a project that is not complete`
- `You cannot amend this project type`
- `You cannot amend a project that has been processed by Ofgem`
- `You have no credit remaining, please topup your account to continue`

### EnergySupplierService.GetQueueUrl

- `Could not retrieve the URL for the queue '{queueName}' as it does not exist or you do not have access to it.`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

### LodgementRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### WalletService.CheckCreditAvailable

- `RetrofitAccountId not supplied`

### RetrofitAccountService.GetServiceCost

- `Could not find the {feeCategory} service charge for {chargeableService} under {Type}`

### RetrofitProjectService.PostRdSAPProcessAsync

- `Problems ensuring a valid RdSAP: {message}`
- `Inspection date is {report.ReportHeader.InspectionDate.ToString("dd/MM/yyyy")} and must not be in the future nor before the last measure's installed date {lastMeasureInstallDate.Value.ToString("dd/MM/yyyy")}`
- `Existing project UPRN {startUprn} must be the same as file UPRN {reportUprn}`
- `Existing project SAP Version '{SAPVersion}' must be the same as file SAP Version '{SAPVersion}'`
- `SAME_PRE_AND_POST_SAP_SCORE`
- `LOWER_PRE_AND_POST_SAP_SCORE`
- `ADDRESS_LINE_1_DIFFERENT`
- `Existing project postcode {Postcode} must be the same as file postcode {report.ReportHeader?.Property?.Address?.Postcode}`

### SupportingDocumentRepository.CreateAsync

- `The key is not unique`

### RetrofitProjectService.CheckUPRNIndex

- `{{result}"); if (result != UPRNCheckOk) { throw new InvalidOperationException(...}`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/ProjectCertificate

`ProjectCertificateController.GetAsync`

### ProjectCertificateController.GetAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Request.ProjectReference is required`
- `Project not found with ProjectReference {ProjectReference}.`
- `You do not have permission to view certificate for project {ProjectReference}`
- `Project is not complete for {ProjectReference}`

### RetrofitFileService.GetCertificate

- `The certificate is not generated yet, please try again later`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/ProjectComplete

`ProjectController.ProjectCompleteAsync`

If the exception message contains `There is an error in XML document`, the returned message is `rdSAPFileContent supplied content: ` followed by the original message.

### ProjectController.ProjectCompleteAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Project not found with ProjectReference {ProjectReference}.`
- `You do not have permission to complete project {ProjectReference}`

### RetrofitProjectService.CompleteAsync

- `Existing retrofit project could not be found {retrofitProjectId}`
- `You have no credit remaining, please topup your account to continue`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

### LodgementRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### WalletService.CheckCreditAvailable

- `RetrofitAccountId not supplied`

### RetrofitAccountService.GetServiceCost

- `Could not find the {feeCategory} service charge for {chargeableService} under {Type}`

### RetrofitProjectService.PostRdSAPProcessAsync

- `Problems ensuring a valid RdSAP: {message}`
- `Inspection date is {report.ReportHeader.InspectionDate.ToString("dd/MM/yyyy")} and must not be in the future nor before the last measure's installed date {lastMeasureInstallDate.Value.ToString("dd/MM/yyyy")}`
- `Existing project UPRN {startUprn} must be the same as file UPRN {reportUprn}`
- `Existing project SAP Version '{SAPVersion}' must be the same as file SAP Version '{SAPVersion}'`
- `SAME_PRE_AND_POST_SAP_SCORE`
- `LOWER_PRE_AND_POST_SAP_SCORE`
- `ADDRESS_LINE_1_DIFFERENT`
- `Existing project postcode {Postcode} must be the same as file postcode {report.ReportHeader?.Property?.Address?.Postcode}`

### SupportingDocumentRepository.CreateAsync

- `The key is not unique`

### RetrofitProjectService.CanCompleteProject

- `Project owner has not been set`
- `Existing project status not InProgress`
- `No lodgements have been completed against this project`
- `Project type {Type} must be completed after {CanCompleteStart} and before {CanCompleteEnd}`
- `RetrofitMatrix '{ProjectType}' must have LocalAuthorityProjectPhase and LocalAuthorityProjectKey`
- `RetrofitMatrix '{ProjectType}' does not have a valid LocalAuthorityProjectPhase '{LocalAuthorityProjectPhase}'`
- `RetrofitMatrix '{ProjectType}' does not have a valid LocalAuthorityProjectKey '{LocalAuthorityProjectKey}'`
- `PropertyInformation.FloorAreaM2 must be greater than zero`
- `The TMLN '{OwnerTMLN}' is inactive, updates are not allowed`

### RetrofitProjectService.CheckUPRNIndex

- `{{result}"); if (result != UPRNCheckOk) { throw new InvalidOperationException(...}`

### SupportingDocumentService.ValidateDocuments

- `Required documents are missing ({Count} {validateAtStage}): {string.Join(", ", missing)}`

### SupportingDocumentService.GetPathwayRequiredDocuments

- `Existing retrofit project could not be found`
- `Project Risk Assessment could not be found`
- `Pathway {pathwayName} could not be found`

### HighRiskQuestionService.ValidateQuestions

- `{matrixType} HighRiskQuestions issues!{NewLine}{string.Join(Environment.NewLine, missingQuestionDetails)}`

### OwnershipService.HasThirdPartyAccess

- `Owner TMLN has not been supplied`
- `RetrofitAccountId has not been supplied`
- `TMLN '{ownerTMLN}' does not have an account - they need have an account and grant you third party access`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/ProjectStart

`ProjectController.ProjectStartAsync`

### ProjectController.ProjectStartAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Request.AssessmentReference is required`
- `Request.OwnerTMLN is required`
- `Assesment not found with AssessmentReference {AssessmentReference}.`
- `Assessment.Address is invalid on '{RetrofitReference}'`
- `Assessment.Address.Country '{Country}' is invalid`
- `Request.FundingOrganisationName is required`
- `Request.FundingComment is required`
- `Defect '{DefectType}' reference '{YourReference}' has an invalid DefectType of '{DefectType}'`
- `Defect '{DefectType}' reference '{YourReference}' is missing a YourReference value`
- `Defect yourReference '{YourReference}' is a duplicate`
- `Defect '{YourReference}' has an invalid ResolutionBeforeRetrofit option of '{ResolutionBeforeRetrofit}' should be 'Must' or 'Can'`
- `Defect '{DefectType}' has an invalid Location option of '{location}'`
- `Defect '{DefectType}' has an invalid Severity of '{Severity}'`
- `ProjectType of '{ProjectType}' is invalid`
- `ProjectType of '{ProjectType}' requires {PAS2035_2023}`
- `SchemeId is required`
- `Project.Tenure is required`
- `Tenure.OwnerName is required`
- `Tenure.OwnerContactNumber is required`
- `Tenure.OwnerEmail is required`
- `Tenure.PremisesTenure is an invalid option`
- `Project.PropertyInformation is required`
- `PropertyInformation.PropertyType '{PropertyType}' is an invalid option`
- `PropertyInformation.PropertyDetachment '{PropertyDetachment}' is an invalid option`
- `PropertyInformation.PropertyAge.Band '{PropertyAge}' is an invalid option for Country '{Country}'`
- `PropertyInformation.PropertyConstruction is required`
- `PropertyInformation.PropertyConstruction '{construction}' is an invalid option`
- `PropertyInformation.PropertyBedrooms '{PropertyBedrooms}' is an invalid option`
- `You must provide an ImprovementOptionEvaluation that is marked as IsMediumTermPlanBase`
- `You must provide at least one MeasuresEvaluated on the ImprovementOptionEvaluation`
- `The ImprovementOptionEvaluation.MeasuresEvaluated.YourReference must be provided`
- `The ImprovementOptionEvaluation.MeasuresEvaluated.YourReference must be unique against the ImprovementOptionEvaluation`
- `You must provide at least one ImprovementOptionEvaluation.MeasuresEvaluated.IsEligible on ImprovementOptionEvaluation '{Reference}'`
- `You must provide a MediumTermImprovementPlan`
- `MediumTermImprovementPlan must have at least one Stages`
- `The MediumTermImprovementPlan.Sequence must be unique against the MediumTermImprovementPlan`
- `MediumTermImprovementPlan.Stage sequence {Sequence} must have at least one ImprovementOptionEvaluationMeasures referenced`
- `MediumTermImprovementPlan ImprovementOptionEvaluationMeasures '{string.Join(", ", stage.SelectedMeasures.Select(x => x.YourReference))}' could not be matched from ImprovementOptionEvaluation '{string.Join(", ", mappedImprovementOptionEvaluation.MeasuresEvaluated.Select(...}'`
- `You must provide a RiskAssessment`
- `RiskAssessment.DeclaredProjectRisk '{DeclaredProjectRisk}' has an invalid option`
- `RiskAssessment.HighestRiskCombination '{HighestRiskCombination}' has an invalid option`
- `RiskAssessment is not valid for {PASVersion}`
- `RetrofitDesign must have at least one ImprovementOptionEvaluationMeasureReferences referenced`
- `RetrofitDesign ImprovementOptionEvaluationMeasureReferences '{string.Join(", ", design.ImprovementOptionEvaluationMeasures.Select(x => x.Yo...}' could not be matched from ImprovementOptionEvaluation '{string.Join(", ", mappedImprovementOptionEvaluation.MeasuresEvaluated.Select(...}'`
- `RetrofitDesign.DefectResolutions a defect with projectDefectYourReference '{YourReference}' or assessmentDefectId '{DefectId}' could not be found on the project or assessment`
- `The Retrofit Designs must include resolutions for the following Assessment Must Defects: {msg}.`
- `Defect '{DefectType}' has too many EvidenceImageUrls`
- `Defect '{DefectType}' has an invalid EvidenceImageUrl`
- `Defect '{DefectType}' {evidence} doesn't exist or is zero bytes`
- `SupportingDocument {UploadSource} has an invalid DocumentType option of '{DocumentType}'`
- `Could not start project for RetrofitProjectId={RetrofitProjectId}.`

### RetrofitProjectService.StartAsync

- `Existing Project could not be found`
- `The TMLN '{OwnerTMLN}' is inactive, updates are not allowed`
- `PropertyInformation.FloorAreaM2 must be greater than zero`

### RetrofitDesignService.UpdateAsync

- `Existing retrofit design could not be found`
- `A improvementOptionEvaluationExsits does not exist with projectId ='{RetrofitProjectId}' ImprovementOptionEvaluationId ='{ImprovementOptionEvaluationId}'.`
- `Retrofit project could not be found`
- `ImprovementOptionEvaluationMeasureId {ImprovementOptionEvaluationMeasureId} could not be fouund on the current ImprovementOptionEvaluationMeasure`

### RetrofitDesignRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### SupportingDocumentService.ValidateDocuments

- `Required documents are missing ({Count} {validateAtStage}): {string.Join(", ", missing)}`

### SupportingDocumentService.GetPathwayRequiredDocuments

- `Existing retrofit project could not be found`
- `Project Risk Assessment could not be found`
- `Pathway {pathwayName} could not be found`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

### RetrofitProjectNoteService.CreateAsync

- `A project does not exist with projectId ='{retrofitProjectId}'.`
- `A project note already exists with '{RetrofitProjectNoteId}'.`

### RetrofitProjectNoteRepository.CreateAsync

- `The key is not unique`

### RetrofitDesignService.CreateAsync

- `A improvementOptionEvaluationExsits does not exist with projectId ='{retrofitProjectId}' improvementOptionEvaluationId ='{improvementOptionEvaluationId}'.`
- `A retrofit design already exists with '{RetrofitDesignId}'.`

### RetrofitDesignRepository.CreateAsync

- `The key is not unique`

### RiskAssessmentRepository.CreateAsync

- `The key is not unique`

### RiskAssessmentService.CalculateRiskAssessmentValuesFromPlan

- `CalculateRiskAssessmentValues empty RetrofitProjectId`
- `Cannot find project '{RetrofitProjectId}' to calculate risk assessment`

### MediumTermImprovementPlanService.CreateAsync

- `A retrofit project does not exist with projectId '{retrofitProjectId}'`
- `A improvementOptionEvaluationExsits does not exist with projectId ='{retrofitProjectId}' improvementOptionEvaluationId ='{improvementOptionEvaluationId}'.`
- `A medium term improvement plan already exists with '{MediumTermImprovementPlanId}'.`

### ImprovementOptionEvaluationRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### MediumTermImprovementPlanRepository.CreateAsync

- `The key is not unique`

### ImprovementOptionEvaluationService.CreateAsync

- `A project does not exist with '{retrofitProjectId}'.`
- `ImprovementOptionEvaluation already exists with '{ImprovementOptionEvaluationId}'.`
- `$Duplicate ImprovementOptionEvaluationMeasureId provided {ImprovementOptionEvaluationMeasureId}`
- `Project Intented Outcomes are not yet defined`
- `Improve Management of Moisture is not a valid option for PAS2035:2019`
- `Improve Resilience to Climate Change is not a valid option for PAS2035:2019`

### ImprovementOptionEvaluationRepository.CreateAsync

- `The key is not unique`

### ImprovementOptionEvaluationService.ValidateIOE

- `AnnualFuelCostSaving is required`
- `MeasureInstallationCost cannot be negative`
- `PotentialEnergyRating must be between -20-120`
- `RepaymentYears cannot be negative`
- `ImprovementOptionEvaluation.MeasuresEvaluated '{YourReference}' has an invalid MeasureType.Code of '{WorkTypeCode}' under {PASVersion}`
- `ImprovementOptionEvaluation.MeasuresEvaluated '{YourReference}' has an invalid MeasureEligibilityStatus of '{MeasureEligibilityStatus}'`
- `ImprovementOptionEvaluation.MeasuresEvaluated '{YourReference}' has an invalid ProductInstalledUnitOfMeasure of '{ProductInstalledUnitOfMeasure}'`
- `ProductInstalledValue is required`
- `ProductInstalledValue must be greater than zero`
- `ProductInstalledUnitOfMeasure is required`
- `SAPSavings must be between -10-100`
- `Intended Outcomes 'Improve Management of Moisture' is required to be supplied for PAS2035:2023`
- `Intended Outcomes 'Improve Resilience To Climate Change' is required to be supplied for PAS2035:2023`

### AppDataService.GetPathwayRestrictedDWCodes

- `Matrix type '{Type}' does not match retrofit project type '{ProjectType}'`
- `Cannot find PathwayRestrictedDWCodes '{pathway}' in matrix '{SelectionName}'`

### SupportingDocumentService.CreateAsync

- `A project or assessment does not exist with id ='{retrofitProjectId}'.`
- `A supporting document already exists with '{DocumentId}'.`
- `A lodgement does not exist with id ='{LodgementId}'.`

### SupportingDocumentRepository.CreateAsync

- `The key is not unique`

### SupportingDocumentService.ValidateSupportingDocument

- `Document type must be '{MonitoringAndEvaluationOutcomes}' or '{Other}'`
- `Document file size must be less than {MaxFileSize}MB`

### RetrofitProjectService.CreateAsync

- `Existing Assessment could not be found with RetrofitAssessmentId '{RetrofitAssessmentId}'.`
- `A project already exists with '{ProjectReference}'.`
- `Existing Assessment '{RetrofitReference}' is a private assessment.`
- `Your project reference is required`
- `TMLN {OwnerTMLN} already has an exising Project with YourProjectReference '{YourProjectReference}' {searchResult.First().RetrofitProjectId}`
- `OwnerTMLN '{OwnerTMLN}' could not be validated as an active TMLN.`
- `TMLN '{OwnerTMLN}' does not hold the required Retrofit Coordinator trade`
- `RetrofitMatrix '{ProjectType}' could not be found`
- `Scheme is required to be declared for hte Retrofit Coordinator`
- `Your Scheme Provider has determined that {SelectionName} lodgements are to be completed through their system. {TMLN}`
- `TMLN '{OwnerTMLN}' does not hold the required Retrofit Coordinator trade for scheme {SchemeName}`
- `RetrofitMatrix '{ProjectType}' is not LodgementOfWorkStyle.Project`
- `RetrofitMatrix '{Type}' must be created after {CanCreateStart} and before {CanCreateEnd}`
- `RetrofitMatrix '{ProjectType}' must have LocalAuthorityProjectPhase and LocalAuthorityProjectKey`
- `RetrofitMatrix '{ProjectType}' does not have a valid LocalAuthorityProjectPhase '{LocalAuthorityProjectPhase}'`
- `RetrofitMatrix '{ProjectType}' does not have a valid LocalAuthorityProjectKey '{LocalAuthorityProjectKey}'`
- `The SchemeId provided '{RetrofitCoordinatorSchemeId}' is not a valid option.`
- `OwnerTMLN '{OwnerTMLN}' could not be validated as active on scheme {SchemeName}.`
- `PropertyInformation.FloorAreaM2 must be greater than zero`
- `Remediation Review(s) already exists for UPRN {uprn} {string.Join(", ", isUnpaidRemediationReview.Select(x => x.ProjectReference))}.`

### RetrofitProjectRepository.CreateAsync

- `The key is not unique`

### RetrofitProjectService.CheckUPRNIndex

- `{{result}"); if (result != UPRNCheckOk) { throw new InvalidOperationException(...}`

### RetrofitProjectService.CheckPASVersionIsValid

- `PAS Version not valid '{PASVersion}'. Available PAS Versions are {string.Join(", ", pasVersions.Select(x => $"'{x.Version}'"))}`

### PASVersionsConfigurations.PAS2035_2019

- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please create the retrofit assessment under the PAS 2035:2023 standard. Inspection Date: {AssessmentDate}`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025. The assessment for this this project was lodged after the 30th March 2025, please create the retrofit assessment and project under the PAS 2035:2023 standard.`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please lodge measures using the PAS 2035:2023 standard.`

### SupportingDocumentService.MapFileInfoForSupportingDocuments

- `Cannot have more than 700 supporting documents ({Count} have been attempted).`
- `SupportingDocument {UploadSource} has an invalid DocumentType option of '{DocumentType}'`
- `SupportingDocument has an empty FileUploadToken for '{DocumentType}'.`
- `SupportingDocument '{UploadSource}' is an empty file of 0 bytes`
- `SupportingDocument '{UploadSource}' with filename '{Filename}' could not be found`

### RetrofitProjectService.ValidateDesign

- `RetrofitDesign DesignerName must be provided if isRegisteredWithTrustmark is false`
- `RetrofitDesign DesignerTMLN must be provided if isRegisteredWithTrustmark is true`
- `RetrofitDesign DesignerTMLN {DesignerTMLN} could not be validated, check the TMLN is correct`
- `RetrofitDesign.DesignerQualification '{DesignerCompetence}' has an invalid option`
- `RetrofitDesign.ThermalBridgeTreatment should have an value as ThermalBridgeRiskPresent is true`
- `RetrofitDesign.ThermalBridgeTreatment '{ThermalBridgeTreatment}' has an invalid option`
- `RetrofitDesign.VentilationTreatmentType should have an value as Assessment.ExistingVentilationProvided is not 'Yes - Adequate'`
- `RetrofitDesign.VentilationTreatmentType '{VentilationTreatmentType}' has an invalid option`
- `RetrofitDesign.VentilationTreatmentStrategy should have an value as VentilationTreatmentType is not 'Proportional Intervention'`
- `RetrofitDesign.VentilationTreatmentStrategy '{VentilationTreatmentStrategy}' has an invalid option`
- `RetrofitDesign.VentilationStrategyNotes should have an value as Assessment.ExistingVentilationProvided is not 'Yes - Adequate'`

### RetrofitAssesmentRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### OwnershipService.AssignOwnership

- `RetrofitAccountIdentity is not present on this user`
- `Owner TMLN has not been supplied`
- `TMLN '{ownerTMLN}' does not have an account - they need have an account and grant you third party access`
- `You do not have permission to lodge on behalf of {ownerTMLN}`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

## POST /Data/ProjectUPRNStatus

`ProjectController.ProjectControllerUPRNStatusAsync`

### ProjectController.ProjectControllerUPRNStatusAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Request.UPRN is required`
- `Request.OwnerTMLN is required`
- `Retrofit Account not found with RetrofitAccountId {RetrofitAccountId}.`
- `TMLN must be '{TMLN}'`
- `TMLN '{TMLN}' is incorect, please check the TMLN and try again.`
- `SoftwareProvider '{AccountHolderName}' does not have permission to access to TMLN '{OwnerTMLN}', please contact the owner of the TMLN to request access.`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

## PUT /Data/ProjectUpdatePropertyInformation

`ProjectController.ProjectUpdatePropertyInformationAsync`

### ProjectController.ProjectUpdatePropertyInformationAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Project not found with ProjectReference {ProjectReference}.`
- `You do not have permission to update project {ProjectReference}`

### RetrofitProjectService.UpdatePropertyInformationAsync

- `Existing Project could not be found`

### RetrofitProjectService.ResendProjectCompletionCertificateAsync

- `Project {projectReference} could not be found`
- `Project {projectReference} is not Complete`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

### LodgementRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitProjectNoteService.CreateAsync

- `A project does not exist with projectId ='{retrofitProjectId}'.`
- `A project note already exists with '{RetrofitProjectNoteId}'.`

### RetrofitProjectNoteRepository.CreateAsync

- `The key is not unique`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## PUT /Data/ProjectUpdateTenure

`ProjectController.ProjectUpdateTenureAsync`

### ProjectController.ProjectUpdateTenureAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Project not found with ProjectReference {ProjectReference}.`
- `You do not have permission to update project {ProjectReference}`

### RetrofitProjectService.UpdateTenureAsync

- `Existing Project could not be found`

### RetrofitProjectService.ResendProjectCompletionCertificateAsync

- `Project {projectReference} could not be found`
- `Project {projectReference} is not Complete`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

### LodgementRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitProjectNoteService.CreateAsync

- `A project does not exist with projectId ='{retrofitProjectId}'.`
- `A project note already exists with '{RetrofitProjectNoteId}'.`

### RetrofitProjectNoteRepository.CreateAsync

- `The key is not unique`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/ProjectVoid

`ProjectController.ProjectVoidAsync`

### ProjectController.ProjectVoidAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Project not found with ProjectReference {ProjectReference}.`
- `You do not have permission to void project {ProjectReference}`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### LodgementRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### BespokeAuditRepository.UpdateAsync

- `BespokeAuditId provided does not match the BespokeAuditState`
- `Cannot update an item that doesn't exist`

### RemediationRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitProjectService.ValidateProjectToVoid

- `Existing project could not be found`
- `You do not have permission to Void a complete project.`
- `Project not In Progress or Draft`
- `Project can only be voided by the user that owns the account.`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/StandaloneLodgementSubmit

`StandaloneLodgementController.StandaloneLodgementSubmitAsync`

### StandaloneLodgementController.StandaloneLodgementSubmitAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `You must provide a Request object`
- `Request.YourProjectReference is required`
- `Request.OwnerTMLN is required`
- `RetrofitMatrix {Type} LodgementOfWorkStyle is not Standalone`
- `Could not create lodgement for projectId={RetrofitProjectId}.`
- `Could not complete lodgement for LodgementId ={LodgementId}.`

### LodgementService.CompleteLodgementAsync

- `Existing lodgement could not be found`
- `A retrofit project does not exist with projectId '{RetrofitProjectId}'`
- `The retrofit project '{ProjectReference}' does not have an owner TMLN {OwnerTMLN}`
- `The TMLN '{OwnerTMLN}' does not exist`
- `The TMLN '{OwnerTMLN}' is inactive, updates are not allowed`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitProjectRepository.UpdateAsync

- `Cannot update an item that doesn't exist`
- `Cannot move project from {Status} to {Status}`

### FunderReferenceRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### LodgementRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### SupportingDocumentService.ValidateDocuments

- `Required documents are missing ({Count} {validateAtStage}): {string.Join(", ", missing)}`

### SupportingDocumentService.GetPathwayRequiredDocuments

- `Existing retrofit project could not be found`
- `Project Risk Assessment could not be found`
- `Pathway {pathwayName} could not be found`

### RetrofitProjectService.StandaloneUpdateAsync

- `Existing RetrofitProject could not be found`
- `This standalone lodgement is complete and cannot be changed.`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

### RetrofitProjectService.StandalonePostRdSAPProcessAsync

- `Inspection date is {report.ReportHeader.InspectionDate.ToString("dd/MM/yyyy")} and must not be in the future nor before the last measure's installed date {lastMeasureInstallDate.Value.ToString("dd/MM/yyyy")}`
- `Existing project SAP Version '{SAPVersion}' must be the same as file SAP Version '{SAPVersion}'`
- `SAME_PRE_AND_POST_SAP_SCORE`
- `LOWER_PRE_AND_POST_SAP_SCORE`
- `ADDRESS_LINE_1_DIFFERENT`
- `Existing project postcode {Postcode} must be the same as file postcode {report.ReportHeader?.Property?.Address?.Postcode}`

### SupportingDocumentRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### SupportingDocumentRepository.CreateAsync

- `The key is not unique`

### RetrofitProjectService.StandalonePreRdSAPProcessAsync

- `Existing project postcode {Postcode} must be the same as file postcode {report.ReportHeader?.Property?.Address?.Postcode}`

### SupportingDocumentService.CreateAsync

- `A project or assessment does not exist with id ='{retrofitProjectId}'.`
- `A supporting document already exists with '{DocumentId}'.`
- `A lodgement does not exist with id ='{LodgementId}'.`

### SupportingDocumentService.ValidateSupportingDocument

- `Document type must be '{MonitoringAndEvaluationOutcomes}' or '{Other}'`
- `Document file size must be less than {MaxFileSize}MB`

### LodgementService.CreateAsync

- `A retrofit project does not exist with projectId '{retrofitProjectId}'`
- `Project '{ProjectReference}' must be in state InProgress but is {Status}`
- `A medium term improvement plan does not exist with projectId ='{retrofitProjectId}'.`
- `RetrofitMatrix '{Type}' must be created after {CanCreateStart} and before {CanCreateEnd}`
- `Scheme {RetrofitCoordinatorSchemeId} is not allowed to create Lodgements for {SelectionName}`
- `The TMLN '{OwnerTMLN}' is inactive, updates are not allowed`
- `A lodgement already exists with '{LodgementId}'.`

### LodgementRepository.CreateAsync

- `The key is not unique`

### LodgementService.ValidateLodgementFunderReference

- `LodgementType '{LodgementType}' is not valid`
- `{SelectionName} does not allow Funder References and '{FunderReference}' was supplied on the lodgement.`
- `{SelectionName} requires a Funder Reference.`
- `Funder '{FunderId}' is not valid`
- `Funder '{OrganisationName}' is not available to lodge`
- `Funder Reference '{FunderReference}' is not valid for {OrganisationName}`
- `Funder Reference '{FunderReference}' is not available to be used.`
- `Funder Reference '{Reference}' postcode provided of '{FunderReferencePostcode}' does not match the postcode expected.`

### LodgementService.CheckPASVersionIsValid

- `PAS Version not valid '{PASVersion}'. Available PAS Versions are {string.Join(", ", pasVersions.Select(x => $"'{x.Version}'"))}`

### PASVersionsConfigurations.PAS2035_2019

- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please create the retrofit assessment under the PAS 2035:2023 standard. Inspection Date: {AssessmentDate}`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025. The assessment for this this project was lodged after the 30th March 2025, please create the retrofit assessment and project under the PAS 2035:2023 standard.`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please lodge measures using the PAS 2035:2023 standard.`

### LodgementService.ValidateMeasures

- `MeasureId is not set`
- `MeasureUMR is not set`
- `PercentageMeasureInstalled must be 'Yes' or 'No'`
- `MeasureCost is required for {SelectionName} lodgement measures`
- `MeasureCost is required for {SelectionName} lodgement measures when a funder reference is present`
- `CustomerContribution cannot be a negative value for {SelectionName} lodgement measure`
- `CustomerContribution is not allowed for {SelectionName} lodgement measures`
- `A handover date after the 31st October 2021 is no longer accepted for PAS 2030:2017 lodgements.`

### HighRiskQuestionService.ValidateMeasureQuestions

- `{matrixType} measure questions issues!{NewLine}{string.Join(Environment.NewLine, invalidQuestionDetails)}`

### AppDataService.GetPathwayRestrictedDWCodes

- `Cannot find PathwayRestrictedDWCodes '{pathway}' in matrix '{SelectionName}'`

### LodgementService.ValidateMeasuresStandaloneStyle

- `Measure Type with DW-Code '{WorkTypeCode}' could not be found`
- `Measure TrustmarkTradeCode '{TrustmarkTradeCode}' with DW-Code '{WorkTypeCode}' is restricted for this lodgement type`

### LodgementService.ValidateMeasure

- `Your Scheme Provider has determined that {SelectionName} lodgements are to be completed through their system. {TMLN}`

### LodgementService.ValidateMeasureProductInfo

- `Measure {WorkTypeCode} should have a Product Manufacturer`
- `Measure {WorkTypeCode} should have a Product Model`

### LodgementService.ValidateMeasureWHD

- `WHDReplaceWhatMeasure is required for lodgement type {LodgementType} from WHDReplaceWhatMeasureValues taxonomy`
- `WHDWorkConducted is required for lodgement type {LodgementType} from WHDWorkConductedValues taxonomy`

### LodgementService.ValidateMeasureSubcontractor

- `Measure {WorkTypeCode} IsSubcontractorInstall is not set`
- `Measure {WorkTypeCode} is a subcontractor install and requires a Subcontractor Business Name`

### LodgementService.ValidateMeasureSchemeAndInstaller

- `Measure {WorkTypeCode} WorkCarriedOutByTMLN {WorkCarriedOutByTMLN} is invalid`
- `Measure {WorkTypeCode} WorkCarriedOutByTMLN {WorkCarriedOutByTMLN} is not registered for trade {TrustmarkTradeCode} on {measure.InstalledDate.Value.ToString("dd MMM yyyy")}`
- `Measure {WorkTypeCode} WorkCarriedOutBySchemeId {WorkCarriedOutBySchemeId} is invalid. Available {string.Join(", ", tradesAtDate.Select(x => x.SchemeId).ToArray().Distinct())}`
- `Measure {WorkTypeCode} needs an Operative Certification Reference`

### LodgementService.ValidateInnovationMeasures

- `Innovation measure can only exist on ECO or GBIS lodgements`
- `Innovation measure product '{InnovationMeasureProduct}' could not be found for EcoName {Eco4Name}`
- `Innovation measure product must be selected for measure {WorkTypeCode}`
- `There are no options for Innovation measure product for measure {WorkTypeCode} {Eco4Name}`
- `Innovation measure number must be a value from {string.Join(",", numbersAllowed.ToArray())} for ECO measure {Eco4Name}`
- `Innovation measure product must be a value from {string.Join(",", productsAllowed.ToArray())} for ECO measure {Eco4Name}`

### LodgementService.ValidateMeasureGuarantee

- `Measure {WorkTypeCode} requires GuaranteeName`
- `Handover date is required to validate GuaranteeStartDate`
- `Measure {WorkTypeCode} GuaranteeName must be a value from {string.Join(",", values)}`
- `Measure {WorkTypeCode} GuaranteeName of {GuaranteeName} could not be found`
- `Measure {WorkTypeCode} GuaranteeStartDate is required`
- `Measure {WorkTypeCode} GuaranteeStartDate must be at or after {baseDate.ToString("dd/MM/yyyy")}`
- `Measure {WorkTypeCode} GuaranteeStartDate must be at or after {measure.InstalledDate.Value.ToString("dd/MM/yyyy")}`
- `Measure {WorkTypeCode} GuaranteePolicyReference is required`
- `Measure {WorkTypeCode} GuaranteeName {GuaranteeName} is not valid for scheme {WorkCarriedOutBySchemeId}`
- `Measure {WorkTypeCode} GuaranteeIssuedBy exceeds the maximum length of 100`
- `Measure {WorkTypeCode} GuaranteePolicyReference exceeds the maximum length of 50`
- `Measure {WorkTypeCode} has guarantee {ProductID} which is not valid for {SelectionName} lodgement measures`

### LodgementService.ValidateMeasureFlexiOrb

- `Measure {WorkTypeCode} requires Flexi-Orb Certificate Reference`

### LodgementService.ValidateMeasureMCS

- `Failed to validate MCS certificate '{measure.MCSCertificate?.CertificateNumber}' Reason certificate technology is '{Technology}' and measure technology is '{MCSTechnology}' ({WorkTypeCode})`
- `Failed to validate MCS certificate '{measure.MCSCertificate?.CertificateNumber}' Reason {Message}`
- `Failed to validate MCS certificate '{measure.MCSCertificate?.CertificateNumber}' has a postcode of '{result.Postcode?.ToUpper()}' which is different to the lodgement value of '{postcode?.ToUpper()}'`

### LodgementService.ValidateMeasureDates

- `Lodgement type {Type} phase {Phase} with handover date {measure.HandoverDate.Value.ToString("dd/MMM/yyyy HH:mm")} is not within the permitted handover date range. Must be after {localAuthorityProjectPhase.HandoverDateStart.ToString("dd/MMM/yyyy HH:mm")} and before {localAuthorityProjectPhase.HandoverDateEnd.ToString("dd/MMM/yyyy HH:mm")}`
- `Lodgement type {Type} with handover date {measure.HandoverDate.Value.ToString("dd/MMM/yyyy HH:mm")} must be completed after {matrix.HandoverDateStart.ToString("dd/MMM/yyyy HH:mm")} and before {matrix.HandoverDateEnd.ToString("dd/MMM/yyyy HH:mm")}`
- `Handover date must be after or on the Install date`

### LodgementService.ValidateMeasureType

- `Measure {WorkTypeCode} should have MeasureType '{Name}'`
- `Measure {WorkTypeCode} should have MeasureCategory '{Category}'`
- `Measure {WorkTypeCode} should have PasAnnex '{PasAnnex}'`
- `Measure {WorkTypeCode} should have Standard '{Standard}'`
- `Measure {WorkTypeCode} should have FinancialProtectionCategory '{FinancialProtectionCategory}'`

### LodgementService.ValidateMeasuresProjectStyle

- `DW-Code '{WorkTypeCode}' is not valid for ECO4`

### LodgementService.ValidateMeasureTypeAgainstIOE

- `Measure type work code '{WorkTypeCode}' not found`
- `Measure {WorkTypeCode} should have MeasureType '{MeasureType}' as the plan {string.Join(", ", dw)}`

### LodgementService.GetLodgementMeasureTypeWithValidateAgainstPlanMeasures

- `ImprovementOptionEvaluationMeasureId '{ImprovementOptionEvaluationMeasureId}' is not valid against the plan for project {RetrofitProjectReference}`
- `Measure Type with DW-Code '{WorkTypeCode}' could not be found`
- `Measure Type with DW-Code '{WorkTypeCode}' no longer exists`
- `ImprovementOptionEvaluationMeasureId '{ImprovementOptionEvaluationMeasureId}' is not valid against the plan for project {RetrofitProjectReference}. Expected trade code {TrustMarkTradeCode} (IOE {planMeasureWorkCode}) and supplied {TrustMarkTradeCode} ({Code}) on the lodgement`

### LodgementService.GetPlanMeasures

- `Can no longer find a current Medium Term Improvement Plan for RetrofitProjectId {retrofitProjectId}.`

### RetrofitProjectService.StandaloneCreateAndStartAsync

- `A project already exists with '{ProjectReference}'.`
- `YourProjectReference is required`
- `TMLN {OwnerTMLN} already has an exising Project with YourProjectReference '{YourProjectReference}' {searchResult.First().RetrofitProjectId}`
- `OwnerTMLN '{OwnerTMLN}' could not be validated as an active TMLN.`
- `RetrofitMatrix '{ProjectType}' could not be found`
- `RetrofitMatrix '{ProjectType}' is not LodgementOfWorkStyle.Standalone`
- `Project type {Type} must be completed after {CanCompleteStart} and before {CanCompleteEnd}`
- `RetrofitMatrix '{ProjectType}' must have LocalAuthorityProjectPhase and LocalAuthorityProjectKey`
- `RetrofitMatrix '{ProjectType}' does not have a valid LocalAuthorityProjectPhase '{LocalAuthorityProjectPhase}'`
- `RetrofitMatrix '{ProjectType}' does not have a valid LocalAuthorityProjectKey '{LocalAuthorityProjectKey}'`
- `The SchemeId provided '{RetrofitCoordinatorSchemeId}' is not a valid option.`
- `OwnerTMLN '{OwnerTMLN}' could not be validated as active on scheme {SchemeName}.`

### RiskAssessmentRepository.CreateAsync

- `The key is not unique`

### RetrofitProjectRepository.CreateAsync

- `The key is not unique`

### RetrofitAccountService.GetServiceCost

- `Could not find the {feeCategory} service charge for {chargeableService} under {Type}`

### SupportingDocumentService.MapFileInfoForSupportingDocuments

- `Cannot have more than 700 supporting documents ({Count} have been attempted).`
- `SupportingDocument {UploadSource} has an invalid DocumentType option of '{DocumentType}'`
- `SupportingDocument has an empty FileUploadToken for '{DocumentType}'.`
- `SupportingDocument '{UploadSource}' is an empty file of 0 bytes`
- `SupportingDocument '{UploadSource}' with filename '{Filename}' could not be found`

### OwnershipService.AssignOwnership

- `RetrofitAccountIdentity is not present on this user`
- `Owner TMLN has not been supplied`
- `TMLN '{ownerTMLN}' does not have an account - they need have an account and grant you third party access`
- `You do not have permission to lodge on behalf of {ownerTMLN}`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

## POST /Data/SupportingDocument/Lodgement

`SupportingDocumentController.CreateLodgementSupportingDocumentAsync`

### SupportingDocumentController.CreateLodgementSupportingDocumentAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Project not found with ProjectReference {ProjectReference}.`
- `You do not have permission to upload a file for project {ProjectReference}`
- `Lodgement not found with LodgementId {LodgementId}.`
- `SupportingDocument {UploadSource} could not find measureId '{MeasureId}'`
- `SupportingDocument {UploadSource} has an invalid DocumentType option of '{DocumentType}'`
- `SupportingDocument '{UploadSource}' is an empty file of 0 bytes`
- `SupportingDocument '{UploadSource}' with filename '{Filename}' could not be found`

### SupportingDocumentService.CreateAsync

- `A project or assessment does not exist with id ='{retrofitProjectId}'.`
- `A supporting document already exists with '{DocumentId}'.`
- `A lodgement does not exist with id ='{LodgementId}'.`

### SupportingDocumentRepository.CreateAsync

- `The key is not unique`

### SupportingDocumentService.ValidateSupportingDocument

- `Document type must be '{MonitoringAndEvaluationOutcomes}' or '{Other}'`
- `Document file size must be less than {MaxFileSize}MB`

### LodgementService.GetByIdAsync

- `A retrofit project does not exist with projectId ='{retrofitProjectId}'.`

### OwnershipService.HasThirdPartyAccess

- `Owner TMLN has not been supplied`
- `RetrofitAccountId has not been supplied`
- `TMLN '{ownerTMLN}' does not have an account - they need have an account and grant you third party access`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## POST /Data/SupportingDocument/Project

`SupportingDocumentController.CreateProjectSupportingDocumentAsync`

### SupportingDocumentController.CreateProjectSupportingDocumentAsync

- `Version must be '2022-04-01'`
- `TrustMarkId provided in the identity body section does not pair with the api key provided in the http header.`
- `Project not found with ProjectReference {ProjectReference}.`
- `You do not have permission to upload a file for project {ProjectReference}`

### SupportingDocumentService.CreateAsync

- `A project or assessment does not exist with id ='{retrofitProjectId}'.`
- `A supporting document already exists with '{DocumentId}'.`
- `A lodgement does not exist with id ='{LodgementId}'.`

### SupportingDocumentRepository.CreateAsync

- `The key is not unique`

### SupportingDocumentService.ValidateSupportingDocument

- `Document type must be '{MonitoringAndEvaluationOutcomes}' or '{Other}'`
- `Document file size must be less than {MaxFileSize}MB`

### SupportingDocumentService.MapFileInfoForSupportingDocuments

- `Cannot have more than 700 supporting documents ({Count} have been attempted).`
- `SupportingDocument {UploadSource} has an invalid DocumentType option of '{DocumentType}'`
- `SupportingDocument has an empty FileUploadToken for '{DocumentType}'.`
- `SupportingDocument '{UploadSource}' is an empty file of 0 bytes`
- `SupportingDocument '{UploadSource}' with filename '{Filename}' could not be found`

### OwnershipService.HasThirdPartyAccess

- `Owner TMLN has not been supplied`
- `RetrofitAccountId has not been supplied`
- `TMLN '{ownerTMLN}' does not have an account - they need have an account and grant you third party access`

### TransactionRepository.CreateAsync

- `Transaction Id is required`
- `The key is not unique`

### RetrofitAccountRepository.GetByTMLNAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitAccountRepository.UpdateAsync

- `Cannot update an item that doesn't exist`

### RetrofitAccountRepository.GetByTMLNUsingAttributeAsync

- `Multiple RetrofitAccount {tmln}`

### RetrofitProjectService.GetByReferenceAsync

- `Empty project reference supplied`

## GET /Taxonomies/CombustionVentilationAcceptableTypes

`TaxonomiesController.GetCombustionVentilationAcceptableTypes`

_No InvalidOperationException messages found on the call path._

## POST /Taxonomies/CombustionVentilationAcceptableTypesByPASVersion

`TaxonomiesController.GetCombustionVentilationAcceptableTypesByMatrixType`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/DeclaredProjectRiskTypes

`TaxonomiesController.GetDeclaredProjectRiskTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/DefectLocationTypes

`TaxonomiesController.GetDefectLocationTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/DefectSeverityTypes

`TaxonomiesController.GetDefectSeverityTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/DefectTypes

`TaxonomiesController.GetDefectTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/DesignerQualificationTypes

`TaxonomiesController.GetDesignerQualificationTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/DocumentTypes

`TaxonomiesController.GetDocumentTypes`

_No InvalidOperationException messages found on the call path._

## POST /Taxonomies/DocumentsByMatrixType

`TaxonomiesController.GetDocumentsByMatrixTypeAsync`

### TaxonomiesController.GetDocumentsByMatrixTypeAsync

- `Standalone lodgements types do not follow PAS - pasVersion is not required.`

### SupportingDocumentService.GetPathwayRequiredDocuments

- `Existing retrofit project could not be found`
- `Project Risk Assessment could not be found`
- `Pathway {pathwayName} could not be found`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

## GET /Taxonomies/ExistingVentilationProvidedTypes

`TaxonomiesController.GetExistingVentilationProvidedTypes`

_No InvalidOperationException messages found on the call path._

## POST /Taxonomies/ExistingVentilationProvidedTypesByPASVersion

`TaxonomiesController.GetExistingVentilationProvidedTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/ExposureZoneTypes

`TaxonomiesController.GetExposureZoneTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/GuaranteeTypes

`TaxonomiesController.GetGuaranteeTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/HighestRiskCombinationsTypes

`TaxonomiesController.GetHighestRiskCombinationsTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/InnovationMeasureTypes

`TaxonomiesController.GetInnovationMeasures`

_No InvalidOperationException messages found on the call path._

## POST /Taxonomies/LocalAuthorityProjectsByMatrixType

`TaxonomiesController.GetLocalAuthorityProjectsByMatrixTypeAsync`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

## GET /Taxonomies/LocalAuthorityProjectsHUG

`TaxonomiesController.GetLocalAuthorityProjectsHUG`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

## GET /Taxonomies/LocalAuthorityProjectsLADS

`TaxonomiesController.GetLocalAuthorityProjectsLADS`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

## GET /Taxonomies/LocalAuthorityProjectsSHDF

`TaxonomiesController.GetLocalAuthorityProjectsSHDF`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

## GET /Taxonomies/MeasureEligibilityStatusTypes

`TaxonomiesController.GetMeasureEligibilityStatusTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/MeasureTypes

`TaxonomiesController.GetMeasureTypes`

_No InvalidOperationException messages found on the call path._

## POST /Taxonomies/MeasureTypesByMatrixType

`TaxonomiesController.GetMeasureTypesByMatrixTypeAsync`

### AppDataService.GetPathwayRestrictedDWCodes

- `Matrix type '{Type}' does not match retrofit project type '{ProjectType}'`
- `Cannot find PathwayRestrictedDWCodes '{pathway}' in matrix '{SelectionName}'`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

## GET /Taxonomies/MeasureTypesECO4

`TaxonomiesController.GetMeasureTypesECO4`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/MeasureTypesHUG

`TaxonomiesController.GetMeasureTypesHUG`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/MeasureTypesLADS

`TaxonomiesController.GetMeasureTypesLADS`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/MeasureTypesLicencePlus

`TaxonomiesController.GetMeasureTypesLicencePlus`

### AppDataService.GetRetrofitMatrix

- `Cannot find matrix type {matrixType}`

## GET /Taxonomies/MeasureTypesSHDF

`TaxonomiesController.GetMeasureTypesSHDF`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/MeasureTypesWHD

`TaxonomiesController.GetMeasureTypesWHD`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/PASVersions

`TaxonomiesController.GetPASVersions`

### PASVersionsConfigurations.PAS2035_2019

- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please create the retrofit assessment under the PAS 2035:2023 standard. Inspection Date: {AssessmentDate}`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025. The assessment for this this project was lodged after the 30th March 2025, please create the retrofit assessment and project under the PAS 2035:2023 standard.`
- `The PAS 2035:2019 standard was withdrawn on the 30th March 2025, please lodge measures using the PAS 2035:2023 standard.`

## GET /Taxonomies/ProductInstalledMeasuredByTypes

`TaxonomiesController.GetProductInstalledMeasuredByTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/ProjectQuestions

`TaxonomiesController.GetProjectQuestions`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/ProjectTypes

`TaxonomiesController.GetProjectTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/PropertyAgeTypes

`TaxonomiesController.GetPropertyAgeTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/PropertyConstructionTypes

`TaxonomiesController.GetPropertyConstructionTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/PropertyDetachmentTypes

`TaxonomiesController.GetPropertyDetachmentTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/PropertyTypes

`TaxonomiesController.GetPropertyTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/SchemeOptions

`TaxonomiesController.GetSchemeOptionsAsync`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/StandaloneLodgementTypes

`TaxonomiesController.GetStandaloneLodgementTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/StatutoryLimitationTypes

`TaxonomiesController.GetStatutoryLimitationTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/TenureTypes

`TaxonomiesController.GetTenureTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/ThermalBridgeTreatmentTypes

`TaxonomiesController.GetThermalBridgeTreatmentTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/VentilationTreatmentStrategyTypes

`TaxonomiesController.GetVentilationTreatmentStrategyTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/VentilationTreatmentTypes

`TaxonomiesController.GetVentilationTreatmentTypes`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/VentilationTypeOptions

`TaxonomiesController.GetVentilationTypeOptions`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/VentilationTypes

`TaxonomiesController.GetVentilationTypes`

_No InvalidOperationException messages found on the call path._

## POST /Taxonomies/VentilationTypesByPASVersion

`TaxonomiesController.GetVentilationTypesByPASVersion`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/WHDQuestions

`TaxonomiesController.GetWHDQuestions`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/WHDReplaceWhatMeasureValues

`TaxonomiesController.GetWHDReplaceWhatMeasureValues`

_No InvalidOperationException messages found on the call path._

## GET /Taxonomies/WHDWorkConductedValues

`TaxonomiesController.GetWHDWorkConductedValues`

_No InvalidOperationException messages found on the call path._
