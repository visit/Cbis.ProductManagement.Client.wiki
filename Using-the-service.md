# Using the service
When you are supplying your login credentials, you are implicitly acting from an organization. All suppliers you create from there will be placed "under" your organization and a subscription will be created to your own organization. When you add a product you, that product will be created in the supplier organization that you associated with it. The subscription will make sure that your organization receives all updates that you communicate through the API. The supplier will be seen in the Cbis management application user interface.  

## Transactions
All methods in the API are considered transaction boundaries. All the information in a method request will either be committed to disk or failed. No partial saves.

