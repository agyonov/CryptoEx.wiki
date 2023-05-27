## Context

The EU has adopted the [ETSI](https://www.etsi.org/) standards, which are also used by the [EU Digital Signature Infrastructure](https://ec.europa.eu/digital-building-blocks/wikis/display/DIGITAL/Digital+Homepage) (DSI). In regard to the XML Signatures these standards step upon and evolve the [W3C XML Signature](https://www.w3.org/TR/xmldsig-core/) standard. 

The current library does implement a class - **ETSISignedXml** that allows you to sign and verify XML documents according to the ETSI standards.

The class is ready to use for basic and most common scenarios. And in the current Wiki topic it is shown how to use it and some of the implementations inside it are explained. 

However, it is not a complete implementation of the, whole ETSI standards with all of it's particularities!

BUT, it is a good starting point for your own implementation, if you need some more specific or edge case. You can extend the class and override the methods that you need to change. Or you can write your own logic and use the class as a reference / example.

## ETSISignedXml class



