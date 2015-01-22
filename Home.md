Welcome to the Cbis.ProductManagement.Client wiki!

# Introduction
The library will help you communicate with the Cbis Product management API, also referred to as WriteAPI.

# Concepts
You will get a basic understanding of the CBIS from the Citybreak team. This wiki will only bring up the parts that directly refers to the API itself. 

## Using the service
When you are supplying your login credentials, you are implicitly acting from an organization. All suppliers you create from there will be placed "under" your organization and a subscription will be created to your own organization. When you add a product you, that product will be created in the supplier organization that you associated with it. The subscription will make sure that your organization receives all updates that you communicate through the API. The supplier will be seen in the Cbis management application user interface.  

## Transactions
All methods in the API are considered transaction boundaries. All the information in a method request will either be committed to disk or failed. No partial saves.

## Information data
See the [Information data](https://github.com/visit/Cbis.ProductManagement.Client/wiki/Information-data) section.

# Infrastructure
The service is only available over SSL. The user and password you retrieved from the Citybreak team should be used. The service itself is hosted behind a loadbalancer and you are not guaranteed to end up on the same physical machine. 
The server wsdl is currently flawed, in the sense that it is communicating http instead of https as protocol. You will need substitute all http references with the correct https if you are generating communication proxies from there. Using this library will simply let you ignore that part.

