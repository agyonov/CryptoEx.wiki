## Context

The EU has adopted the [ETSI](https://www.etsi.org/) standards, which are also used by the [EU Digital Signature Infrastructure](https://ec.europa.eu/digital-building-blocks/wikis/display/DIGITAL/Digital+Homepage) (DSI). In regard to the XML Signatures these standards step upon and evolve the [W3C XML Signature](https://www.w3.org/TR/xmldsig-core/) standard. 

The current library does implement a class - **ETSISignedXml** that allows you to sign and verify XML documents according to the ETSI standards.

The class is **ready to use for basic and most common scenarios**. And in the current Wiki topic it is shown how to use it and some of the implementations inside it are explained. 

However, it is not a **complete implementation** of the, whole ETSI standards with all of it's particularities!

BUT, it is a good starting point for your own implementation, if you need some more specific or edge case. You can extend the class and override the methods that you need to change. Or you can write your own logic and use the class as a reference / example.
## ETSISignedXml class
The class has 4 (four) public methods that are used to sign and verify XML documents. The methods are:

```csharp
 /// <summary>
/// Digitally sign the xml document as enveloped
/// </summary>
/// <param name="payload">The payload - original XML file</param>
/// <param name="cert">The certificate. ONLY Public part is used! The PrivateKey is proided in constructor!</param>
/// <returns>The Xml Signature element</returns>
public virtual XmlElement Sign(XmlDocument payload, X509Certificate2 cert);

/// <summary>
/// Digitally sign the attachement as XML signature.
///     If no payload is provided, the signature is detached.
///     if payload is provided, the signature is datached and provided XML is enveloped.
/// </summary>
/// <param name="attachement">The external, attached content - file, picture, etc...</param>
/// <param name="cert">The certificate. ONLY Public part is used! The PrivateKey is proided in constructor!</param>
/// <param name="payload">OPTIONAL payload - XML file</param>
/// <returns>The Xml Signature element</returns>
public virtual XmlElement SignDetached(Stream attachement, X509Certificate2 cert, XmlDocument? payload = null);


/// <summary>
/// Verify the signature of an enveloped XML document
/// </summary>
/// <param name="payload">The XML signature document</param>
/// <param name="cInfo">returns the context info about the signature</param>
/// <returns>True signature is valid. False - no it is invalid</returns>
public virtual bool Verify(XmlDocument payload, out ETSIContextInfo cInfo);

/// <summary>
/// Verify the signature of an detached XML document
/// </summary>
/// <param name="payload">The XML signature document</param>
/// <param name="cert">returns the signing certificate</param>
/// <returns>True signature is valid. False - no it is invalid</returns>
public virtual bool VerifyDetached(Stream attachement, XmlDocument payload, out ETSIContextInfo cInfo);
```
In the test project you can find examples how to use the methods. The examples are in the **CryptoEx.Tests.TestETSIXml** file.

For example here is how to sign and verify an enveloped XML document with additional reference data, for external detached content (file):
```csharp
public void Test_XML_RSA_Detached_And_Eveloped()
{
    // Try get certificate
    X509Certificate2? cert = GetCertificate(CertType.RSA);
    if (cert == null) {
        Assert.Fail("NO RSA certificate available");
    }

    // Get RSA private key
    RSA? rsaKey = cert.GetRSAPrivateKey();
    if (rsaKey != null) {
        // Get payload 
        using (MemoryStream ms = new(Encoding.UTF8.GetBytes(testFile.Trim())))
        using (MemoryStream msCheck = new(Encoding.UTF8.GetBytes(testFile.Trim()))) {
            // Get XML payload 
            var doc = new XmlDocument();
            doc.LoadXml(message.Trim());

            // Create signer 
            ETSISignedXml signer = new ETSISignedXml(rsaKey, HashAlgorithmName.SHA512);

            // Sign payload
            XmlElement signature = signer.SignDetached(ms, cert, doc);

            // Prepare enveloped data
            doc.DocumentElement!.AppendChild(doc.ImportNode(signature, true));

            // Verify signature
            Assert.True(signer.VerifyDetached(msCheck, doc, out ETSIContextInfo cInfo)
                    && (cInfo.IsSigningTimeInValidityPeriod.HasValue && cInfo.IsSigningTimeInValidityPeriod.Value)
                    && (cInfo.IsSigningCertDigestValid.HasValue && cInfo.IsSigningCertDigestValid.Value));
        }
    } else {
        Assert.Fail("NO RSA certificate available");
    }
}
```
Basically you:

1. Get the signing key and/or certificate (from somewhere)
2. Open a stream for the external, detached content
3. Create a source XML document, with embedded content
4. Create an instance of the **ETSISignedXml** class, with the signing key and hash algorithm you wish
5. Sign the source XML document with the detached content
6. Append the signature to the source XML document
7. OPTIONAL: Verify the signature. The method returns true / false, based only on cryptographic verification of the digest and the digital signature. 
   
   BUT, the method also returns a **ETSIContextInfo** object, that contains additional information about the signature and the signing certificate. You can use it to further check if the signing certificate is valid, if the signing time is in the validity period, etc...
   
In the test class **TestETSIXml** there are several test methods that show how to use the class for different scenarios - Only embedded content, only detached content, ECDSA. You can use them as a reference.

**NB.** Again, it is important to note the library methods produce and verify ETSI compliant XML signatures. They, I believe, fullfil the basic and most common usage cases. If you need something more specific - use these as a reference and write your own implementation or extend the class and override the methods you need to change.

Tested & verified with [DSS Demonstration WebApp](https://ec.europa.eu/digital-building-blocks/DSS/webapp-demo/home). 

## Some implementation details

In the implementation of the **ETSISignedXml** class there are several things that are worth mentioning:

1. Usage of **Reference** class to add external content to the file. And especially **it's usage on verification of the signature**.
2. Usage of **Reference** class to add additional reference data to the signature. Please refer to topic in this wiki [XML signing of additional and external reference data](https://github.com/agyonov/CryptoEx/wiki/XML-signing-of-additional-&-external-reference-data). 
3. Usage of ECDSA keys. Please refer to topic in this wiki [ECDSA XML Signatures in .NET](https://github.com/agyonov/CryptoEx/wiki/ECDSA-XML-Signatures-in-.NET).

### Reference class to add external content to the file

