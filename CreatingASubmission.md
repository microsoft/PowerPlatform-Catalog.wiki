# Process flow for Creating a submission via the Catalog API

In this document we will walk though the process of creating a submission to the catalog API. We will explore this process using both Javascript and the WebAPI and using C# and the SDK clients.

### Gathering Information
To make a submission to the Catalog, its necessary to have a minimum of 2 items.

1. A Package Deployer Package containing the solutions, data and deployment code
1. A Submission Document describing the Publisher, Catalog Item, and Package as well as any support documentation, images and contacts.

### Process for submitting to a Catalog

The process to submit to the catalog can be visualized as:
:::image type="content" source="CreatingSubmissionHighLevel.svg" alt-text="Process Flow for submitting to catalog":::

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
    "mspcat_packagefile_name": "FlowOnly_1_0_0_2.zip",
    "statuscode@OData.Community.Display.V1.FormattedValue": "Completed",
    "statuscode": 958090001,
    "mspcat_processingmessage": "Completed package generation. Time elapsed: 00:00:44.9799702",
    "mspcat_packagestoreid": "1f9ed1ad-d388-ee11-8179-002248081fe6"
}
```

This command queries the Package Store Table Record and returns the Status code along with the decoded localized name for it.
4. **Check Result of Operation**
    - We will continue to poll until a `Complete` ID: `958090001` or a `Failed` ID: `958090002` is returned.  During the interim `mspcat_processingmessage` field will be populated with the running status of the operation.

5. **Get SAS link for package when complete.**
