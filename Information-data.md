# Information data
The atom the system is the information data that is associated to a product. An informationdata element contains an attribute id, language and a value. 

## AttributeId
The type of the value depends on the attribute. This is a pre defined map that Cbis uses. To help you work with all magic numbers that appears in the contract and help you get them of the correct type, the two classes `InformationDataFactory` and `BoolAttributesFactory` are there for you. 

All available attribute ids are not available in those communication classes. If you are missing on any of the attributes you need to notify the Citybreak team and we will update the API accordingly. 

## Language
Information data is associated in a language. That language indicator can be an invariant language. For instance, if a hotel serves breakfast it will be available on all languages, but a description could be available in English and Danish.

## Value
The value must be of the same type as Cbis expects it to be. The `InformationDataFactory` and `BoolAttributesFactory` will be there for you to make it easy. If you for any reason bypasses those and create information data on your own, you will be notified by an error in the call if the data does not conform to expected types.

## Culture
We're using culture to describe languages in the contract. From there, we will try to find an internal language reference used within Cbis. If you don't find your data in the expected language, please contact the Citybreak team for further assistance. For not previously used cultures, a configuration may be needed on the Cbis side.

