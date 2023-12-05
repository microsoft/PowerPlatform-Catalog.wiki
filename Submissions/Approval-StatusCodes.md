# Certification Request (Approvals) Status code definitions

### Entity Name: mspcat_certificationrequest

|StatusCode  |Display Name  |Description  |
|---------|---------|---------|
|526430008|Draft|This is the initial state of any submission. Draft mode indicates that the submission has been accepted by not fully processed yet.|
|526430009|Processing|This indicates that the Catalog Service is working on this submission and it is not yet ready for action.|
|526430010|FailedPrevalidation|This means that the approval request was not accepted by the Catalog Service and failed to move to Submitted.|
|1|Submitted|This indicates that the submission request has been accepted by the Catalog Service and is now waiting on the approver to review and either approve or reject the submission|
|526430002|WaitingOnSubmitter|Status that is available if the approver is waiting for feedback from the submitter|
|526430001|InProgress|This is the status of a approval|
|2|Completed|Approval Request has been completed|
|526430000|Abandoned|Request was abandoned. This happens when an approval is superseded by a new revision while the certification request is open.|
|526430004|Rejected|Approval request was rejected by approver|
|526430005|MarketingContent|Future use.|
|526430006|DuplicateRequest|Future use.|
