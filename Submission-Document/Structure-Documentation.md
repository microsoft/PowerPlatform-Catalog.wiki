# Submission Document possible values

### Root Properties
|Key  |Description  |Type |Required |
|---------|---------|---------|---------|
|modelVersion|Version number of the submission document. Default is 1.0.0.0|String|No|
|sourcePortal|Identifies the source of this request. Defaults too `526430005` which is the PAC CLI.  Full list of portals can be retried by asking the catalog for the current allowed list.|Int|No|
|submissionId|Guid to identify the submission. This is a foreign key to allow for linking the request to other systems|Guid|No|
|operation|Type of operation that is expected to be used, this is for future expansion and is not currently respected. Valid values are <ul><li>CreateOrUpdate</li><li>Create</li><li>Update</li><li>Disabled</li></ul> Default is **CreateOrUpdate**|String|Yes|
|businessJustification|Description as to why this submission is occurring, will be seen by the approver and is stored with the Catalog Item submission|String|No|


### Publisher

|Key  |Description  |Type |Required |
|---------|---------|---------|---------|
|publisherId     |The Publisher ID is the unique ID for this publisher. You will use this ID to identify this publisher any time you are creating or updating a catalog item for this publisher. Catalog Items can only be associated to one publisher at a time. The publisher ID can be a GUID or string. Once set though it must be maintained.         |String |Yes|
|publisherDisplayName     |This is the display name that will be shown to consumers who come to the catalog galleries.         |String |Yes - for create only|
|publisherUpnList     |This is a list of UPN information that describes people that can submit new or update Catalog Items as this publisher. This list will always include the submitting user the first time the Publisher is created.          |Catalog UPN Operation Array|No|
|publisherAADGroupOIDS     |This is a a list of Encarta Groups who's members will be allowed to access this publisher         |Catalog Group Operations Array|No|

### Catalog UPN Operation

|Key  |Description  |Type |Required |
|---------|---------|---------|---------|
|action|Action to take with this UPN,  Valid values are `Add` and `Remove`|String|Yes|
|upn|UPN of user|String|Yes|
|userOid|Object Identifier for User|Guid|Yes|

### Catalog Group Operation

|Key  |Description  |Type |Required |
|---------|---------|---------|---------|
|action|Action to take with this UPN,  Valid values are `Add` and `Remove`|String|Yes|
|groupName|Name of Group|String|Yes|
|groupOid|Object Identifier for Group|Guid|Yes|
|groupType|Type of Group being addressed.  Valid Values are `Security` and `Modern`|String|Yes|

### Catalog Item Definition

|Key  |Description  |Type |Required  |
|---------|---------|---------|---------|
|id     |This is the Catalog Item unique Id. You will use this Id to identify the catalog item when updating or installing it.         |String|Yes         |
|displayName     |This is the display name that will be shown to consumers who come to the catalog galleries.         |String|Yes - for create only         |
|description     |This is the description for the catalog item that will be show to users who come the catalog galleries         |String |No         |
|offerDetails     |This describes the details of the catalog submission         |Catalog Item Offer Details |Yes         |
|packageFile     |This describes the location information required to pick up the catalog package file as part of the submission         |Catalog File Asset |Yes         |

### Catalog Item Offer Details

|Key  |Description  |Type  |Required  |
|---------|---------|---------|---------|
|businessCategories     | List if OptionSet Id's respected by the target catalog, used to identify the business catagories that should be associated with this catalog item       |Array of int's         |No         |
|itemType     |Type of Catalog Item, Can be either "Application" or "Component_Collection"         |String         |Yes         |
|supportsApplicationTypes     |This a list of the supported application types. At the time of this writing, the list of allowed applications is <ul><li>CanvasApps</li><li>ModelApps</li><li>PowerPortals</li><li>PowerAutomate</li></ul>         |Array of strings         |No         |
|deploymentType     |This indicates the type of deployment that should be used to deploy this catalog item. Two deployment types are currently supported <ul><li>**Normal** - This respects the type of solution(s) in the catalog item</li><li>**Template** - This will deploy the catalog item as a template, only unmanaged solutions are allowed in the catalog item.</li></ul>         |String         |Yes         |
|searchKeywords     |List of strings used to help describe this catalog item         |Array of strings         |No         |
|small48x48Image     |Image of Catalog item used in the gallery view|Catalog File Asset|No         |
|large216x216Image     |Image of Catalog item used in the Catalog Item Detail view|Catalog File Asset|No         |
|useCaseDocument|Use case description and explanation to approvers|Catalog File Asset|No         |
|videos|List of Video/Gif Files that will be Linked on the Catalog Item details view|Array of Catalog File Asset|No         |
|documents|List of Document Files that will be Linked on the Catalog Item details view|Array of Catalog File Asset|No         |
|screenshots|List of Screenshot Files that will be displayed on the Catalog Item details view|Array of Catalog File Asset|No         |
|helpLink|Url for documentation for this Catalog Item|Uri|No|
|privacyPolicyLink|Url for privacy document for this Catalog Item|Uri|No|
|legalTermsLink|Url for TOC document for this Catalog Item|Uri|No|
|legalTerms|Markdown/Html/Text version fo TOC document|String|No|
|sourceCodeRepositoryLink|Uri for where the source code for this Catalog Item is stored|Uri|No|
|engineeringName|Contact information for engineer or group that developed this catalog item|Person Contact Information|Yes|
|supportName|Contact information for support or group that supports this catalog item|Person Contact Information|Yes|

### Catalog File Asset

|Key  |Description  |Type  |Required  |
|---------|---------|---------|---------|
|name|File name to use to describe the file|String|Yes|
|filesaslink|SAS Link to download the file|Uri|Yes|

### Person Contact Information

|Key  |Description  |Type  |Required  |
|---------|---------|---------|---------|
|firstName|First name of contact|String|No|
|lastName|Last name of contact|String|Yes|
|email|Email address of contact|String|Yes|
|phoneNumber|Phone number of contact|string|No|