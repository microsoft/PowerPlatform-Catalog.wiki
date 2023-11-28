# Sample Catalog Submission Documents

## Minimal Submission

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