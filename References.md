## References

### Sub system
Each consumer of this API will be given a unique sub system name. Contact the Citybreak team to get a unique name for you. This name will be part of the references you are using.

### Reference ids
The references are used to exchange identifiers between our systems. When you create a supplier or product, you will simply use the subsystem name and the unique name of the product in your system. This will enable you to use your local system name to uniquely refer to a product in the Cbis. That id is used when creating and modifying products.

There are two types of references, Product references and Organization references. The two are using two separated namespaces. So that they can't be ambiguous. The ReferenceName `acme:1` could uniquely refer to a product in a product context and an organization in an organization context (assuming both has been created by you).

### Cbis reference names
The Cbis subsystem name is `cbis`. You will be notified of the Cbis reference name when a product is created so you could save a reference on your side if required.

