# Process flow for Creating a submission via the Catalog API

In this document we will walk though the process of creating a submission to the catalog API. We will explore this process using both Javascript and the WebAPI and using C# and the SDK clients.

### Gathering Information
To make a submission to the Catalog, its necessary to have a minimum of 2 items.

1. A Package Deployer Package containing the solutions, data and deployment code
1. A Submission Document describing the Publisher, Catalog Item, and Package as well as any support documentation, images and contacts.

### Process for submitting to a Catalog

The process to submit to the catalog can be visualized as:
![Process Flow for submitting to catalog](CreatingSubmissionHighLevel.svg)

### Creating the Package Deployer Package for you solution. 
The package deployer package can be created in two ways. 

- Creating a package using development tools, such as the PAC CLI, including the solution and any custom deployment steps you want to support. You can find more information on this process [here](https://learn.microsoft.com/power-platform/alm/package-deployer-tool?tabs=cli)
- Using the **Package Store Table** in Dataverse to Create a Package from an Existing Unmanaged Solution in that environment.
 
We will creating packages using the Package Store Table in this document. Should you use the PAC CLI to create packages, skip down to _**this**_ section to continue.

### Creating a package via the Package Store Table in Dataverse.
To create a package via the package store table in an environment,  the environment must have the unmanaged solution you want to use to create the package for submission in it.

> [!NOTE]
> You do not need to be in the catalog manager environment to create a package, this can be done from any Dataverse environment.

To create a package, you must have permissions to export the solution, and create and update records in the Package Store Table.  At the time of this writing, it requires System Admin or System Customizer privileges.

> [!IMPORTANT]
> Using the Package Store Table to create a package requires that the solution be unmanaged and on the same environment as the Package Store Table your are using to create the package.

##### Setup
For the purposes of this explanation, we will be creating a package based on a solution called `mySolution`. This solution is an `unmanaged` solution in the environment we will use to create the package, Once we have created the package we will get a SAS link for the package to use as part of the submission document to the catalog server.

We will use a hypothetical environment called ContosoDev with the instance url of `https://contosodev.crm.dynamics.com` it will be represented by `[Organization URI]`

##### Operation

1. **Create the initial record in the Package Submission Store table in Dataverse.**

**Request:**

```http

POST [Organization URI]/api/data/v9.2/mspcat_packagestores
Content-Type: application/json; charset=utf-8
OData-MaxVersion: 4.0
OData-Version: 4.0
Accept: application/json

{
    "mspcat_name": "mySolution",
    "mspcat_solutionuniquename": "flowonly",
    "mspcat_intendeddeploymenttype" : 526430000,
    "mspcat_operation" : 958090001
}
```

**Response:**

```http

HTTP/1.1 204 No Content
OData-Version: 4.0
OData-EntityId: [Organization URI]/api/data/v9.2/mspcat_packagestores(1f9ed1ad-d388-ee11-8179-002248081fe6)

```

This process creates a record in the Package Submission Store table, it sets he operation type to the localized version of `Create Package` which is id `958090001` and it sets the intended deployment type to the localzied version of `Standard` which is id `526430000`

2. **Update the State if the record in the Package Submission Store to Submitted**

**Request:**

```http

PATCH [Organization URI]/api/data/v9.2/mspcat_packagestores(1f9ed1ad-d388-ee11-8179-002248081fe6)
Content-Type: application/json; charset=utf-8
OData-MaxVersion: 4.0
OData-Version: 4.0
Accept: application/json

{
"statuscode": 958090004
}
```

**Response:**

```http

HTTP/1.1 204 No Content
OData-Version: 4.0
OData-EntityId: [Organization URI]/api/data/v9.2/mspcat_packagestores(1f9ed1ad-d388-ee11-8179-002248081fe6)

```

This command updates the previsouly created Package Store Table Record from `Draft` (the default state) to `Submitted`.  This causes the system to begin working on this record.

3. **Poll for process to complete**

**Request:**

```http

GET [Organization URI]/api/data/v9.2/mspcat_packagestores(1f9ed1ad-d388-ee11-8179-002248081fe6)?$select=mspcat_packagefile_name,statuscode,mspcat_processingmessage
Content-Type: application/json; charset=utf-8
OData-MaxVersion: 4.0
OData-Version: 4.0
Accept: application/json
Prefer: odata.include-annotations=OData.Community.Display.V1.FormattedValue

```

**Response:**

```http

HTTP/1.1 200 OK
OData-Version: 4.0

{
    "@odata.context": "https://deploymenttarget02.crm.dynamics.com/api/data/v9.2/$metadata#mspcat_packagestores(mspcat_packagefile_name,statuscode,mspcat_processingmessage)/$entity",
    "@odata.etag": "W/\"68788594\"",
    "mspcat_packagefile_name": "mySolution_1_0_0_2.zip",
    "statuscode@OData.Community.Display.V1.FormattedValue": "Completed",
    "statuscode": 958090001,
    "mspcat_processingmessage": "Completed package generation. Time elapsed: 00:00:44.9799702",
    "mspcat_packagestoreid": "1f9ed1ad-d388-ee11-8179-002248081fe6"
}
```

This command queries the Package Store Table Record and returns the Status code along with the decoded localized name for it.
4. **Check Result of Operation**
    - We will continue to poll until a `Complete` ID: `958090001` or a `Failed` ID: `958090002` is returned.  During the interim `mspcat_processingmessage` field will be populated with the running status of the operation.

5. **Use the GetFileSasUrl to get the SAS link for the package to use in the submission document.**

**Request:**

```http

GET [Organization URI]/api/data/v9.2/GetFileSasUrl(Target=@Target,FileAttributeName=@FileAttributeName)?@Target={ "@odata.type": "Microsoft.Dynamics.CRM.mspcat_packagestore", mspcat_packagestoreid : "1f9ed1ad-d388-ee11-8179-002248081fe6" }&@FileAttributeName='mspcat_packagefile'
Content-Type: application/json; charset=utf-8
OData-MaxVersion: 4.0
OData-Version: 4.0
Accept: application/json

```

**Response:**

```http

HTTP/1.1 200 OK
OData-Version: 4.0

{
    "@odata.context": "[Organization URI]/api/data/v9.1/$metadata#Microsoft.Dynamics.CRM.GetFileSasUrlResponse",
    "Result": {
        "FileName": "mySolution_1_0_0_2.zip",
        "FileSizeInBytes": 50649,
        "MimeType": "application/zip",
        "SasUrl": "<SASLINK>"
    }
}
```

This will return a time boxed SAS link for the package in stored in the Package Store Table in Dataverse.

> [!TIP]
> The Package Store Table has a related entity called `Catalog Submission Files(mspcat_catalogsubmissionfiles)`.  This entity can be used to store related images, files and documents that you can create SAS links for submitting to the Catalog as part of the submission flow. To use it, you would create records related to the Package Store Table Entry you just created, and upload files to the Catalog Submission Files table.

### Creating A Submission to Send to Catalog.
Creating the submission to the catalog is where you pull the content together from the Package SAS links, Image SAS links, Publisher and Catalog Item info into a request that will be sent to Catalog's Submission API.

In this section, you will assemble the submission document and make the API call to the Catalog Service to Submit the approval request.

##### Setup
To make a submission you need to collect a set of information that will be used to describe the publisher, catalog item and how that item will be described and installed by the Catalog.

> [!Note]
> A sample submission document can be found [**here**](Sample-Submission-Document#Sample-Submission-Document.md)
>
>Details of what are the possible properties of the submission document can be found [**here**](Structure-Documentation#Structure-Documentation.md).
>

> [!Important]
> `publisherDetails.publisherId` should be considered the UNIQUE identifier for this publisher
> `catalogItemDefinition.id` is the UNIQUE identityer for this catalog item. It must be used anytime an update or revision to this Catalog Item is Submitted.
>
> `publisherDetails.publisherId`.`catalogItemDefinition.id` UNIQUELY identifies this Catalog Item with its publisher. A Catalog Item and its solution unique name can only be owned by ONE catalog item by publisher.

For our example,  we will create a submission document that looks like this:
```json
{
  "modelVersion": "1.0.0.0",
  "sourcePortal": 526430005,
  "submissionId": "41a08599-3d02-4e25-84c5-f82909730918",
  "operation": "CreateOrUpdate",
  "publisherDetails": {
    "publisherId": "john_doe",
    "publisherDisplayName": "John Doe"
  },
  "catalogItemDefinition": {
    "id": "mySolution",
    "displayName": "My Solution",
     "packageFile": {
      "name": "mySolution_1_0_0_2.zip",
      "fileSasLink": "[SASLINK/FILELINK to download package]"
    }
    "offer": {
      "type": "Application",
      "supportsapplicationtypes": [
        "modelApps"
      ],
      "deploymentType": "Normal",
      "engineeringName": {
        "lastName": "Unknown",
        "email": "unknown@test.com",
        "phoneNumber": ""
      },
      "supportName": {
        "lastName": "Unknown",
        "email": "unknown@test.com",
        "phoneNumber": ""
      }
    }
  }
}
```

This submission document describes the application we are submitting and where to find the package asset.  as we didn't create any images or screenshots, they are not references in the this document.

With this document will now create our submission to the catalog. For the purposes of our example the catalog exists in the environment `http://contosocatalog.crm.dynamics.com`.

##### Operation

1. **Get the Catalog Information for the catalog we are going to submit too.**

**Request:**

```http

GET [Catalog Organization URI]/api/data/v9.2/mspcat_GetPowerCatalogInformation()
Content-Type: application/json; charset=utf-8
OData-MaxVersion: 4.0
OData-Version: 4.0
Accept: application/json

```

**Response:**

```http

HTTP/1.1 200 OK
OData-Version: 4.0

{
    "@odata.context": "[Catalog Organization URI]/api/data/v9.1/$metadata#Microsoft.Dynamics.CRM.mspcat_GetPowerCatalogInformationResponse",
    "ImageLink": null,
    "SolutionVersion": "1.1.15.105",
    "CanSubmit": true,
    "CanRead": true,
    "CatalogName": "Company",
    "CatalogDescription": "Catalog for Power Platform applications created by your company."
}
```

This will return information about the current catalog, including what the permissions the current user has and the name and description for the catalog. This request is intended to be very fast and provide the minimal permissions and descriptive data for the catalog.

> [!IMPORTANT]
> To submit to a catalog, the current user must have CanRead = True.

2. **Get Submission details from the catalog.**

**Request:**

```http

GET [Catalog Organization URI]/api/data/v9.2/mspcat_GetPowerCatalogDetails()
Content-Type: application/json; charset=utf-8
OData-MaxVersion: 4.0
OData-Version: 4.0
Accept: application/json

```

**Response:**

```http

HTTP/1.1 200 OK
OData-Version: 4.0

{
    "@odata.context": "[Catalog Organization URI]/api/data/v9.1/$metadata#Microsoft.Dynamics.CRM.mspcat_GetPowerCatalogDetailsResponse",
    "CatalogDetails": "{\"catalogId\":\"f7a77563-dded-ed11-a809-0022483d78f5\",\"isSuccess\":true,\"sourceOptions\":[{\"id\":526430000,\"userLocalziedLabel\":\"Other\"},{\"id\":526430001,\"userLocalziedLabel\":\"Power Automate Maker Portal\"},{\"id\":526430002,\"userLocalziedLabel\":\"Power Platform Maker Portal\"},{\"id\":526430003,\"userLocalziedLabel\":\"Power Virtual Agents Maker Portal\"},{\"id\":526430004,\"userLocalziedLabel\":\"Power Platform Admin API\"},{\"id\":526430005,\"userLocalziedLabel\":\"PAC CLI\"},{\"id\":526430006,\"userLocalziedLabel\":\"PAC Build Task\"},{\"id\":526430007,\"userLocalziedLabel\":\"Pipelines in Power Platform\"}],\"categoryOptions\":[{\"id\":526430000,\"userLocalziedLabel\":\"Customer Service\"},{\"id\":526430001,\"userLocalziedLabel\":\"Project Management\"},{\"id\":526430002,\"userLocalziedLabel\":\"Calendar Management & Scheduling\"},{\"id\":526430003,\"userLocalziedLabel\":\"Email Management\"},{\"id\":526430004,\"userLocalziedLabel\":\"Files & Documentation\"},{\"id\":526430005,\"userLocalziedLabel\":\"Notification & Reminders\"},{\"id\":526430006,\"userLocalziedLabel\":\"Analytics\"},{\"id\":526430007,\"userLocalziedLabel\":\"Collaboration\"},{\"id\":526430008,\"userLocalziedLabel\":\"Commerce\"},{\"id\":526430009,\"userLocalziedLabel\":\"Finance\"},{\"id\":526430010,\"userLocalziedLabel\":\"Compliance & Legal\"},{\"id\":526430011,\"userLocalziedLabel\":\"Sales\"},{\"id\":526430012,\"userLocalziedLabel\":\"IT Tools\"},{\"id\":526430013,\"userLocalziedLabel\":\"Marketing\"},{\"id\":526430014,\"userLocalziedLabel\":\"Operations & Supply Chain\"},{\"id\":526430015,\"userLocalziedLabel\":\"Internet of Things\"},{\"id\":526430016,\"userLocalziedLabel\":\"AI Machine Learning\"},{\"id\":526430017,\"userLocalziedLabel\":\"Geolocation\"},{\"id\":526430018,\"userLocalziedLabel\":\"Human Resources\"}],\"publisherLocalizedDisplayName\":\"Catalog Publisher\",\"catalogItemLocalizedDisplayName\":\"Catalog Item\"}"
}
```

This request returns the details for the catalog, providing the catalog specific ID's for `SourceOptions`, `BusinessCatagories`, and the localized terms for `publisher` and `catalog item`

Decoded, this result looks like this:
```json
{
    "catalogId": "f7a77563-dded-ed11-a809-0022483d78f5",
    "isSuccess": true,
    "sourceOptions": [
        {
            "id": 526430000,
            "userLocalziedLabel": "Other"
        },
        {
            "id": 526430001,
            "userLocalziedLabel": "Power Automate Maker Portal"
        },
        {
            "id": 526430002,
            "userLocalziedLabel": "Power Platform Maker Portal"
        },
        {
            "id": 526430003,
            "userLocalziedLabel": "Power Virtual Agents Maker Portal"
        },
        {
            "id": 526430004,
            "userLocalziedLabel": "Power Platform Admin API"
        },
        {
            "id": 526430005,
            "userLocalziedLabel": "PAC CLI"
        },
        {
            "id": 526430006,
            "userLocalziedLabel": "PAC Build Task"
        },
        {
            "id": 526430007,
            "userLocalziedLabel": "Pipelines in Power Platform"
        }
    ],
    "categoryOptions": [
        {
            "id": 526430000,
            "userLocalziedLabel": "Customer Service"
        },
        {
            "id": 526430001,
            "userLocalziedLabel": "Project Management"
        },
        {
            "id": 526430002,
            "userLocalziedLabel": "Calendar Management & Scheduling"
        },
        {
            "id": 526430003,
            "userLocalziedLabel": "Email Management"
        },
        {
            "id": 526430004,
            "userLocalziedLabel": "Files & Documentation"
        },
        {
            "id": 526430005,
            "userLocalziedLabel": "Notification & Reminders"
        },
        {
            "id": 526430006,
            "userLocalziedLabel": "Analytics"
        },
        {
            "id": 526430007,
            "userLocalziedLabel": "Collaboration"
        },
        {
            "id": 526430008,
            "userLocalziedLabel": "Commerce"
        },
        {
            "id": 526430009,
            "userLocalziedLabel": "Finance"
        },
        {
            "id": 526430010,
            "userLocalziedLabel": "Compliance & Legal"
        },
        {
            "id": 526430011,
            "userLocalziedLabel": "Sales"
        },
        {
            "id": 526430012,
            "userLocalziedLabel": "IT Tools"
        },
        {
            "id": 526430013,
            "userLocalziedLabel": "Marketing"
        },
        {
            "id": 526430014,
            "userLocalziedLabel": "Operations & Supply Chain"
        },
        {
            "id": 526430015,
            "userLocalziedLabel": "Internet of Things"
        },
        {
            "id": 526430016,
            "userLocalziedLabel": "AI Machine Learning"
        },
        {
            "id": 526430017,
            "userLocalziedLabel": "Geolocation"
        },
        {
            "id": 526430018,
            "userLocalziedLabel": "Human Resources"
        }
    ],
    "publisherLocalizedDisplayName": "Catalog Publisher",
    "catalogItemLocalizedDisplayName": "Catalog Item"
}
```

This information is used to populate the submission document and set the labels for what a Catalog Item and a Publisher should be called for this catalog.

3. **Update the submission document with a value from `SourceOptions` if you want to select a different source option.**

4. **Base64 Encode the submission document**

First we need to base64 encode our submission document. Doing this makes sure that our request will not get mangled as it passes though various API's

The base64 encoded version of the document above is:

```js
ew0KICAibW9kZWxWZXJzaW9uIjogIjEuMC4wLjAiLA0KICAic291cmNlUG9ydGFsIjogNTI2NDMwMDA1LA0KICAic3VibWlzc2lvbklkIjogIjQxYTA4NTk5LTNkMDItNGUyNS04NGM1LWY4MjkwOTczMDkxOCIsDQogICJvcGVyYXRpb24iOiAiQ3JlYXRlT3JVcGRhdGUiLA0KICAicHVibGlzaGVyRGV0YWlscyI6IHsNCiAgICAicHVibGlzaGVySWQiOiAiam9obl9kb2UiLA0KICAgICJwdWJsaXNoZXJEaXNwbGF5TmFtZSI6ICJKb2huIERvZSINCiAgfSwNCiAgImNhdGFsb2dJdGVtRGVmaW5pdGlvbiI6IHsNCiAgICAiaWQiOiAibXlTb2x1dGlvbiIsDQogICAgImRpc3BsYXlOYW1lIjogIk15IFNvbHV0aW9uIiwNCiAgICAgInBhY2thZ2VGaWxlIjogew0KICAgICAgIm5hbWUiOiAibXlTb2x1dGlvbl8xXzBfMF8yLnppcCIsDQogICAgICAiZmlsZVNhc0xpbmsiOiAiW1NBU0xJTksvRklMRUxJTksgdG8gZG93bmxvYWQgcGFja2FnZV0iDQogICAgfQ0KICAgICJvZmZlciI6IHsNCiAgICAgICJ0eXBlIjogIkFwcGxpY2F0aW9uIiwNCiAgICAgICJzdXBwb3J0c2FwcGxpY2F0aW9udHlwZXMiOiBbDQogICAgICAgICJtb2RlbEFwcHMiDQogICAgICBdLA0KICAgICAgImRlcGxveW1lbnRUeXBlIjogIk5vcm1hbCIsDQogICAgICAiZW5naW5lZXJpbmdOYW1lIjogew0KICAgICAgICAibGFzdE5hbWUiOiAiVW5rbm93biIsDQogICAgICAgICJlbWFpbCI6ICJ1bmtub3duQHRlc3QuY29tIiwNCiAgICAgICAgInBob25lTnVtYmVyIjogIiINCiAgICAgIH0sDQogICAgICAic3VwcG9ydE5hbWUiOiB7DQogICAgICAgICJsYXN0TmFtZSI6ICJVbmtub3duIiwNCiAgICAgICAgImVtYWlsIjogInVua25vd25AdGVzdC5jb20iLA0KICAgICAgICAicGhvbmVOdW1iZXIiOiAiIg0KICAgICAgfQ0KICAgIH0NCiAgfQ0KfQ==
```

5. **Send Submission Request To Catalog**

**Request:**

> [!WARNING]
> This post contains a non-working encoded approval request, it is missing the SASLink for the package. It will not successfully submit.

```http

POST [Catalog Organization URI]/api/data/v9.2/mspcat_SubmitCatalogApprovalRequest
Content-Type: application/json; charset=utf-8
OData-MaxVersion: 4.0
OData-Version: 4.0
Accept: application/json

{
   "EncodedApprovalRequest" : "ew0KICAibW9kZWxWZXJzaW9uIjogIjEuMC4wLjAiLA0KICAic291cmNlUG9ydGFsIjogNTI2NDMwMDA1LA0KICAic3VibWlzc2lvbklkIjogIjQxYTA4NTk5LTNkMDItNGUyNS04NGM1LWY4MjkwOTczMDkxOCIsDQogICJvcGVyYXRpb24iOiAiQ3JlYXRlT3JVcGRhdGUiLA0KICAicHVibGlzaGVyRGV0YWlscyI6IHsNCiAgICAicHVibGlzaGVySWQiOiAiam9obl9kb2UiLA0KICAgICJwdWJsaXNoZXJEaXNwbGF5TmFtZSI6ICJKb2huIERvZSINCiAgfSwNCiAgImNhdGFsb2dJdGVtRGVmaW5pdGlvbiI6IHsNCiAgICAiaWQiOiAibXlTb2x1dGlvbiIsDQogICAgImRpc3BsYXlOYW1lIjogIk15IFNvbHV0aW9uIiwNCiAgICAgInBhY2thZ2VGaWxlIjogew0KICAgICAgIm5hbWUiOiAibXlTb2x1dGlvbl8xXzBfMF8yLnppcCIsDQogICAgICAiZmlsZVNhc0xpbmsiOiAiW1NBU0xJTksvRklMRUxJTksgdG8gZG93bmxvYWQgcGFja2FnZV0iDQogICAgfQ0KICAgICJvZmZlciI6IHsNCiAgICAgICJ0eXBlIjogIkFwcGxpY2F0aW9uIiwNCiAgICAgICJzdXBwb3J0c2FwcGxpY2F0aW9udHlwZXMiOiBbDQogICAgICAgICJtb2RlbEFwcHMiDQogICAgICBdLA0KICAgICAgImRlcGxveW1lbnRUeXBlIjogIk5vcm1hbCIsDQogICAgICAiZW5naW5lZXJpbmdOYW1lIjogew0KICAgICAgICAibGFzdE5hbWUiOiAiVW5rbm93biIsDQogICAgICAgICJlbWFpbCI6ICJ1bmtub3duQHRlc3QuY29tIiwNCiAgICAgICAgInBob25lTnVtYmVyIjogIiINCiAgICAgIH0sDQogICAgICAic3VwcG9ydE5hbWUiOiB7DQogICAgICAgICJsYXN0TmFtZSI6ICJVbmtub3duIiwNCiAgICAgICAgImVtYWlsIjogInVua25vd25AdGVzdC5jb20iLA0KICAgICAgICAicGhvbmVOdW1iZXIiOiAiIg0KICAgICAgfQ0KICAgIH0NCiAgfQ0KfQ=="
}

```

**Response:**

```http

HTTP/1.1 200 OK
OData-Version: 4.0

{
    "@odata.context": "[Catalog Organization URI]/api/data/v9.1/$metadata#Microsoft.Dynamics.CRM.mspcat_SubmitCatalogApprovalRequestResponse",
    "AsyncOperationId": "1be470b5-9813-41cc-8936-c21111546e42",
    "CertificationRequestId": "239df49f-7f8d-ee11-8179-002248b1f6ee"
}
```

This will return the approval request ID to track your approval.

6. **Poll for status of certification request**

**Request:**

```http

GET [Catalog Organization URI]/api/data/v9.2/mspcat_certificationrequests(cf0edca9-8d7f-ee11-8179-002248af89ad)?$select=statuscode
Content-Type: application/json; charset=utf-8
OData-MaxVersion: 4.0
OData-Version: 4.0
Prefer: odata.include-annotations=OData.Community.Display.V1.FormattedValue
Accept: application/json

```

**Response:**

```http

HTTP/1.1 200 OK
OData-Version: 4.0

{
    "@odata.context": "https://cancat3.crm3.dynamics.com/api/data/v9.1/$metadata#mspcat_certificationrequests(statuscode)/$entity",
    "@odata.etag": "W/\"7796305\"",
    "statuscode@OData.Community.Display.V1.FormattedValue": "Submitted",
    "statuscode": 1,
    "mspcat_certificationrequestid": "cf0edca9-8d7f-ee11-8179-002248af89ad"
}
```

This will provide the current status of the approval request. There are a number of possible states.  You can find the full list [**here**](Approval-StatusCodes#Approval-StatusCodes.md).

In our case, we are looking for either a "Complete", "FailedPreValidation", ,"Abandon" or "Rejected".

Success is considered "Complete".

#### Operation completed.

At this point you have created and completed a submission to the Catalog system.  You should now see it when you list published items from the catalog.
