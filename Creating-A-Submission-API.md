# Process flow for Creating a submission via the Catalog API

In this document we will walk though the process of creating a submission to the catalog API. We will explore this process using both Javascript and the WebAPI and using C# and the SDK clients.

### Gathering Information
To make a submission to the Catalog, its necessary to have a minimum of 2 items.

1. A Package Deployer Package containing the solutions, data and deployment code
1. A Submission Document describing the Publisher, Catalog Item, and Package as well as any support documentation, images and contacts.

### Process for submitting to a Catalog

The process to submit to the catalog can be visualized as:
![Process Flow for submitting to catalog](CreatingSubmissionHighLevel.svg)

#### Creating the Package Deployer Package for you solution. 
The package deployer package can be created in two ways. 

- Creating a package using development tools, such as the PAC CLI, including the solution and any custom deployment steps you want to support. You can find more information on this process [here](https://learn.microsoft.com/power-platform/alm/package-deployer-tool?tabs=cli)
- Using the **Package Store Table** in Dataverse to Create a Package from an Existing Unmanaged Solution in that environment.
 
We will creating packages using the Package Store Table in this document. Should you use the PAC CLI to create packages, skip down to _**this**_ section to continue.

##### Creating a package via the Package Store Table in Dataverse.
To create a package via the package store table in an environment,  the environment must have the unmanaged solution you want to use to create the package for submission in it.

> [!NOTE]
> You do not need to be in the catalog manager environment to create a package, this can be done from any Dataverse environment.

To create a package, you must have permissions to export the solution, and create and update records in the Package Store Table.  At the time of this writing, it requires System Admin or System Customizer privileges.

> [!IMPORTANT]
> Using the Package Store Table to create a package requires that the solution be unmanaged and on the same environment as the Package Store Table your are using to create the package.

###### Setup
For the purposes of this explanation, we will be creating a package based on a solution called `mySolution`. This solution is an `unmanaged` solution in the environment we will use to create the package, Once we have created the package we will get a SAS link for the package to use as part of the submission document to the catalog server.

We will use a hypothetical environment called ContosoDev with the instance url of `https://contosodev.crm.dynamics.com` it will be represented by `[Organization URI]`

###### Operation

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

##### Creating A Submission to Send to Catalog.
Creating the submission to the catalog is where you pull the content together from the Package SAS links, Image SAS links, Publisher and Catalog Item info into a request that will be sent to Catalog's Submission API.

In this section, you will assemble the submission document and make the API call to the Catalog Service to Submit the approval request.

###### Setup
To make a submission you need to collect a set of information that will be used to describe the publisher, catalog item and how that item will be described and installed by the Catalog.

An example of a minimal submission document. In this case, this is a submission document created based on the "action button" PCF control from [PCF Gallery](https://pcf.gallery/action-button/) created by tanguy.

```json
{
  "modelVersion": "1.0.0.0",
  "sourcePortal": 526430005,
  "submissionId": "41a08599-3d02-4e25-84c5-f82909730918",
  "operation": "CreateOrUpdate",
  "businessJustification": "Imported from PCF Gallery",
  "publisherDetails": {
    "publisherId": "tanguy_touzard",
    "publisherDisplayName": "Tanguy Touzard"
  },
  "catalogItemDefinition": {
    "id": "action-button",
    "displayName": "Action Button",
    "description": "A control to display a button to perform an action.",
     "packageFile": {
      "name": "ExampleSolution_1_0_0_3_managed.zip",
      "fileSasLink": "[SASLINK/FILELINK to download package]"
    }
    "offer": {
      "type": "Component_Collection",
      "supportsapplicationtypes": [
        "modelApps"
      ],
      "deploymentType": "Normal",
      "screenshots": [
        {
          "name": "https://pcf.gallery/assets/images/action-button.png",
          "fileSasLink": "https://pcf.gallery/assets/images/action-button.png"
        }
      ],
      "helpLink": "https://pcf.gallery/action-button/",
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

This will create a new publisher in the catalog with the publisher ID `tanguy_touzard`, which will be used any time there is an update or additional catalog item for this publisher. It will create new Catalog Item with the Id `action-button` and the display name `Action Button`, as a `Component` type and indicate that this is some there to support Model Apps. It should also be deploying using the `Normal` deployment pattern and includes some screenshots, images, help info and contact info.

Details of what are the possible properties of the submission document can be found [here](Structure-Documentation#Structure-Documentation.md).
