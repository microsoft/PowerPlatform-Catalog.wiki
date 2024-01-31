# Auto Approval Features
Auto approval allows you to configure the catalog with various levels of automatic approval behaviors. 
The approval system is grouped into two general categories.
1.	Catalog wide auto approval.
2.	Catalog item auto approval.

This configuration is done in the Catalog Manager application and you require at least Catalog Approver privileges to be able to execute these commands. 

### Catalog Wide Auto Approval 
Catalog wide auto approval allows you to configure the catalog to automatically approve all submissions to it, regardless of source, with no human approval.  

> [!WARNING]
> Enabling this feature will automatically approve all submissions and make them immediately available to the published applications list.  This will make those applications immediately available to install to any consumer who has access to this catalog.  When enabled, all other auto approval and manual approval behaviors are ignored.

To enable this feature, you would go to catalog settings, and set Auto Approval to “on”.
See this walk though for specific steps.

:::image type="content" source="EnableAutoApproval.gif" alt-text="Walk though on enabling auto approval for a Catalog Manager":::

### Catalog Item Auto Approval
Catalog item auto approval enabled you to configure a given publisher to allow auto approval for catalog items and a catalog item’s subsequent revisions to be auto approved, after the initial request is processed.  

The reasoning here is that the auto approval process would be applied only after the catalog item was initially validated, and 'trusted'. Thus, trusting the publisher and trusting the catalog item submitted.

This also allow a catalog administrator to deny auto approval to all catalog items at a publisher level, or, selectively block auto approval of a specific catalog item due to some issue or a need to block revisions to it.
Catalog item auto approval is configured as a 2-stage lock and is only effective on the second publish / update of a catalog item.
Both the Publisher and the Catalog item are required to enable auto approval for the process to work.

For Catalog Item Auto Approval to work, the following conditions need to be in place:

1.	Publisher needs to have Auto Approve enabled.
2.	The Catalog Item needs to have Auto Approve enabled.

To enable this feature for a given publisher and a catalog item it owns.

:::image type="content" source="EnablePublisherAutoApproval.gif" alt-text="Walk though on enabling auto approval for a Catalog Publisher and Catalog Item":::

Once this is done, subsequent updates to the Catalog Item: SAP Procurement template, in the Publisher: Microsoft Power Platform will be automatically approved by the Catalog Manager. 

However, if a new Catalog Item for Publisher: Microsoft Power Platform is submitted, it will not be automatically approved.
