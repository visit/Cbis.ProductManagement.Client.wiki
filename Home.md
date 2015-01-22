Welcome to the Cbis.ProductManagement.Client wiki!

# Introduction
The library will help you communicate with the Cbis Product management API, also referred to as WriteAPI.

# Concepts
You will get a basic understanding of the CBIS from the Citybreak team. This wiki will only bring up the parts that directly refers to the API itself. 

## Using the service
When you are supplying your login credentials, you are implicitly acting from an organization. All suppliers you create from there will be placed "under" your organization and a subscription will be created to your own organization. When you add a product you, that product will be created in the supplier organization that you associated with it. The subscription will make sure that your organization receives all updates that you communicate through the API. The supplier will be seen in the Cbis management application user interface.  

## References

### Sub system
Each consumer of this API will be given a unique sub system name. Contact the Citybreak team to get a unique name for you. This name will be part of the references you are using.

### Reference ids
The references are used to exchange identifiers between our systems. When you create a supplier or product, you will simply use the subsystem name and the unique name of the product in your system. This will enable you to use your local system name to uniquely refer to a product in the Cbis. That id is used when creating and modifying products.

There are two types of references, Product references and Organization references. The two are using two separated namespaces. So that they can't be ambiguous. The ReferenceName `acme:1` could uniquely refer to a product in a product context and an organization in an organization context (assuming both has been created by you).

### Cbis reference names
The Cbis subsystem name is `cbis`. You will be notified of the Cbis reference name when a product is created so you could save a reference on your side if required.

## Transactions
All methods in the API are considered transaction boundaries. All the information in a method request will either be committed to disk or failed. No partial saves.

## Information data
See the [Information data](https://github.com/visit/Cbis.ProductManagement.Client/wiki/Information-data) section.

# Infrastructure
The service is only available over SSL. The user and password you retrieved from the Citybreak team should be used. The service itself is hosted behind a loadbalancer and you are not guaranteed to end up on the same physical machine. 
The server wsdl is currently flawed, in the sense that it is communicating http instead of https as protocol. You will need substitute all http references with the correct https if you are generating communication proxies from there. Using this library will simply let you ignore that part.

