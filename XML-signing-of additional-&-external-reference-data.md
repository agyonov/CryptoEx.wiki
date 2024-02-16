As per [XML Signature Syntax and Processing Version 1.1](https://www.w3.org/TR/xmldsig-core/), when signing XML you may sign:

1. The whole XML document
2. Some part of the XML document
3. Or even an element that is not part of the original (source) XML document, but part of the *Signed XML* document. For example a XML element inside the `Object` tag in the *Signed XML* document (inside the `Signature` element). Like the `QualifyingProperties` element in the [XML Advanced Electronic Signatures (XAdES)](https://www.w3.org/TR/XAdES/) standard.

These are specified by using one or more **Reference** elements in the **SignedInfo** element of the XML Signature.

The **Reference** element has an attribute called **URI**. This attribute specifies the **ID** of the data (another XML Element by itself) to be signed. The URI can be empty, in which case the signature is over the complete XML document. The URI can also be a URI-Reference, in which case the signature is over the resource (the other XML element) identified by the URI-Reference.

## The issue with .NET's System.Security.Cryptography.Xml

The .NET standard library (System.Security.Cryptography.Xml) has a corresponding class called **Reference**. This class has a property called **Uri**. This property is of type **string**, so the **Uri** property can be empty or a URI-Reference. However, the .NET standard library's documentation does not have any proper information and examples that describe how to achieve the later 2 (two) options. It has examples for the first option - how to sign the whole original XML document, but not for the later 2 (two) options.

## The solution

The solution is to extend the **System.Security.Cryptography.Xml** and to implement program logic on your own. The logic has to receive an **Id** value (the value of the **Uri** property of the *Reference* class) and to return a XML element that corresponds to that *Id* value. This XML element is then used to calculate the digest value of the *Reference* element.

**NB** The returned XML element may be or may be not part of the original XML document - it may be part of the *Signed XML* document.

In the current library there is class **SignedXmlExt** (extended version of the **System.Security.Cryptography.Xml.SignedXml** class) that has a method overload  **GetIdElement**. 

```csharp

    /// <summary>
    /// A defenition of delegate to use for extended ID lookup
    /// </summary>
    /// <param name="idValue">The Id to look for</param>
    /// <returns>The found XmlElement. NULL if no such element is found</returns>
    public delegate XmlElement? GetIdElementDelegate(string idValue);

    // The optional delegate to use for extended ID lookup
    protected readonly GetIdElementDelegate? _seekIdDelegate;

....

    /// <summary>
    /// Override GetIdElement to find the element with the specified ID attribute value in the XML document
    /// or in the additional data objects (Qualifiyng properties)
    /// </summary>
    /// <param name="document">The document being signed with SignedXML</param>
    /// <param name="idValue">The id value being searched/param>
    /// <returns>The XML element with given searchId value if found</returns>
 public override XmlElement? GetIdElement(XmlDocument document, string idValue)
    {
        if (string.IsNullOrEmpty(idValue))
            return null;

        var xmlElement = base.GetIdElement(document, idValue);
        if (xmlElement != null) {
            return xmlElement;
        }

        if (_seekIdDelegate != null) {
            return _seekIdDelegate(idValue);
        }

        // General
        return null;
    }
```

This method receives  **Id** value, which corresponds to the **Uri** value of the *Reference* and returns an XML element. Besides that, the class *SignedXmlExt* has a public delegate **GetIdElementDelegate** that does the actual work and is the **extension point** that must be used by you to accomplish your tasks.

> The base .NET library is able to find *<Object>* elements that have an attribute **Id**, which in turn is referenced by the attribute **URI** of a `<Reference>` element. BUT the base .NET library in UNABLE to find child XML elements of any given `<Object>` element if such child element has an `Id` attribute, referenced by the `URI` attribute of some `Reference` object / element. That is a gap in some cases, for example in regards to the ETSI / XAdES specification!
>
> You may look at the code of the **ETSISignedXml** class, method `SignEnveloping` in the current library, to see how it is achieved when referencing the source XML placed as a content of a `<Object>` element.

## Example usage

As and example - usage of the above scheme can be found in the current library when signing XMLs according to the European union's **XML Advanced Electronic Signatures - XAdES** standard. Specification of the standard can be found at [XML Advanced Electronic Signatures (XAdES)](https://www.w3.org/TR/XAdES/)

 Namely the class **ETSISignedXml**. It uses the **SignedXmlExt** class to sign the XML document. 
 
 It also provides the method / delegate, when creating instance of the **SignedXmlExt** class. Here is the code:

 ```csharp
.....

    // Create a SignedXml object & provide GetIdElement method
    SignedXmlExt signedXml = new SignedXmlExt(payload, GetIdElement);

.....

     /// <summary>
    /// Provide GetIdElementDelegate to find the element with the specified ID attribute value
    /// in the additional data objects (Qualifiyng properties)
    /// </summary>
    /// <param name="idValue">The id value being searched/param>
    /// <returns>The XML element with given searchId value if found</returns>
    protected XmlElement? GetIdElement(string idValue)
    {
        // Check
        if (_qualifyingPropetries == null) {
            return null;
        }

        // Get the first node of the qualifying properties
        var xNode = _qualifyingPropetries[0];
        if (xNode == null || xNode.ChildNodes.Count < 1) {
            return null;
        }

        // Maybe we have found it
        xNode = xNode.ChildNodes[0];
        if (xNode == null || xNode is not XmlElement) {
            return null;
        } else {
            // Confirm that we have found it
            XElement? xEl = ((XmlElement)xNode).ToXElement();
            if (xEl != null) {
                // Check it
                if (xEl.Attributes().Where(atr => atr.Name == "Id" && atr.Value == idValue).Any()) {
                    return (XmlElement)xNode;
                }
            }
        }

        // General
        return null;
    }
 ```

The whole thing is that, according to the specification, you have an **external** (to the source XML) element - *<xades:QualifyingProperties>* that must hold some additional data (XML properties), which properties, must also be signed! The element *<xades:QualifyingProperties>* must be placed into an **Object** element, which is part of the **Signature** element. 

These are collected in a XML element called *<xades:SignedProperties>* that has an attribute **Id="id-xades-signed-properties"** that must be referenced in the second `<Reference>` element, with attribute **URI="#id-xades-signed-properties"**.

The first `<Reference>` element has attribute **URI=""** and references the original, source XML content.

In the provided example the **GetIdElement** method is used to find the element with attribute **Id="id-xades-signed-properties"** in the *<xades:QualifyingProperties>* element and to return it to the base *System.Security.Cryptography.Xml* library, for further calculations / signing.

**NB**. Please, have a look at the code of the whole class **ETSISignedXml** to see how the whole thing is implemented. And also have a look at the **SignedXmlExt** class to see how it is used and how you can also utilize it :).

Here is the resulting signed XML document:
```XML
<Tests xmlns="http://www.adatum.com">
    <Test TestId="0001" TestType="CMD">
        <Name>Convert number to string</Name>
        <CommandLine>Examp1.EXE</CommandLine>
        <Input>1</Input>
        <Output>One</Output>
    </Test>
    <Test TestId="0002" TestType="CMD">
        <Name>Find succeeding characters</Name>
        <CommandLine>Examp2.EXE</CommandLine>
        <Input>abc</Input>
        <Output>def</Output>
    </Test>
    <Signature Id="id-sig-etsi-signed-xml"
        xmlns="http://www.w3.org/2000/09/xmldsig#">
        <SignedInfo>
            <CanonicalizationMethod Algorithm="http://www.w3.org/TR/2001/REC-xml-c14n-20010315" />
            <SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha512" />
            <Reference Id="id-ref-sig-etsi-signed-signature" URI="">
                <Transforms>
                    <Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature" />
                </Transforms>
                <DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha512" />
                <DigestValue>r+VwZeD4hDsNVe5a3hNjGKfofZ2FL6Akpu9PinPv3ha11NIP3luIPPFu4H8DnASs3FV2avU/iL7qLHbiO5DrUw==</DigestValue>
            </Reference>
            <Reference URI="#id-xades-signed-properties" Type="http://uri.etsi.org/01903#SignedProperties">
                <Transforms>
                    <Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
                </Transforms>
                <DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha512" />
                <DigestValue>8WEQnG8C1nGrwOMKssVzijIiku0+I+xmMdherVlJ+eB/EmjEZFF2kOJPMBlsIdKi8cfv0zKjUNjIBUqH5P49yA==</DigestValue>
            </Reference>
        </SignedInfo>
        <SignatureValue>ZJ4PCenIip...</SignatureValue>
        <KeyInfo>
            <X509Data>
                <X509Certificate>MIIG6TCC...</X509Certificate>
            </X509Data>
        </KeyInfo>
        <Object>
            <xades:QualifyingProperties xmlns:xades="http://uri.etsi.org/01903/v1.3.2#" Target="#id-sig-etsi-signed-xml">
                <xades:SignedProperties Id="id-xades-signed-properties">
                    <xades:SignedSignatureProperties>
                        <xades:SigningTime>2023-04-09T16:10:59Z</xades:SigningTime>
                        <xades:SigningCertificateV2>
                            <xades:Cert>
                                <xades:CertDigest>
                                    <DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha512" />
                                    <DigestValue>ka4SZ5PIb9ZRvjj5sfmAaDQNeIEER679eotTC9xIJ14i/gVtGKOc3cUfPTBuGjJ+2DVQSVz8UsSlNLYZIFCL/A==</DigestValue>
                                </xades:CertDigest>
                            </xades:Cert>
                        </xades:SigningCertificateV2>
                    </xades:SignedSignatureProperties>
                    <xades:SignedDataObjectProperties>
                        <xades:DataObjectFormat ObjectReference="#id-ref-sig-etsi-signed-signature">
                            <xades:MimeType>text/xml</xades:MimeType>
                        </xades:DataObjectFormat>
                    </xades:SignedDataObjectProperties>
                </xades:SignedProperties>
            </xades:QualifyingProperties>
        </Object>
    </Signature>
</Tests>
```

## Ending

The point is to provide you with a working example of how to sign XML documents with **Reference** elements (and corresponding C# objects) that reference parts of the original document or even an external (to the original XML document) content.

Just use the provided by the library **SignedXmlExt** class and extend it with your own implementation of the **GetIdElementDelegate** delegate.

As, for XAdES, there are additional more specific topics in the current Wiki.
