## Context

The EU has adopted the [ETSI](https://www.etsi.org/) standards, which are also used by the [EU Digital Signature Infrastructure](https://ec.europa.eu/digital-building-blocks/wikis/display/DIGITAL/Digital+Homepage) (DSI). In regard to the XML Signatures these standards step upon and evolve the [W3C XML Signature](https://www.w3.org/TR/xmldsig-core/) standard. 

The current library does implement a class - **ETSISignedXml** that allows you to sign and verify XML documents according to the ETSI standards.

The class is **ready for use for basic and most common scenarios**. And in the current Wiki topic it is shown how to use it and some of the implementations inside it are explained. 

However, it is not a **complete implementation** of the whole ETSI standard with all of it's particularities!

BUT, it is a good starting point for your own implementation, if you need some more specific or edge case. You can extend the class and override the methods that you need to change. Or you can write your own logic and use the class as a reference / example.

## ETSISignedXml class
The class has few public methods that are used to sign and verify XML documents. The methods are:

```csharp
 /// <summary>
/// Digitally sign the xml document as enveloped
/// </summary>
/// <param name="payload">The payload - original XML file</param>
/// <param name="cert">The certificate. ONLY Public part is used! The PrivateKey is proided in constructor!</param>
/// <returns>The Xml Signature element</returns>
public XmlElement Sign(XmlDocument payload, X509Certificate2 cert);

 /// <summary>
/// Digitally sign the xml document as enveloping
/// </summary>
/// <param name="payload">The payload - original XML file</param>
/// <param name="cert">The certificate. ONLY Public part is used! The PrivateKey is proided in constructor!</param>
/// <returns>The Xml Signature element</returns>
public XmlElement SignEnveloping(XmlDocument payload, X509Certificate2 cert);

/// <summary>
/// Digitally sign the attachement as XML signature.
///     If no payload is provided, the signature is detached.
///     if payload is provided, the signature is datached and provided XML is enveloped.
/// </summary>
/// <param name="attachement">The external, attached content - file, picture, etc...</param>
/// <param name="cert">The certificate. ONLY Public part is used! The PrivateKey is proided in constructor!</param>
/// <param name="payload">OPTIONAL payload - XML file</param>
/// <returns>The Xml Signature element</returns>
public XmlElement SignDetached(Stream attachement, X509Certificate2 cert, XmlDocument? payload = null);

/// <summary>
/// Verify the signature of an enveloped XML document
/// </summary>
/// <param name="payload">The XML signature document</param>
/// <param name="cInfo">returns the context info about the signature</param>
/// <returns>True signature is valid. False - no it is invalid</returns>
public bool Verify(XmlDocument payload, out ETSIContextInfo cInfo);

/// <summary>
/// Verify the signature of an detached XML document
/// </summary>
/// <param name="payload">The XML signature document</param>
/// <param name="cert">returns the signing certificate</param>
/// <returns>True signature is valid. False - no it is invalid</returns>
public bool VerifyDetached(Stream attachement, XmlDocument payload, out ETSIContextInfo cInfo);

/// <summary>
/// Add timestamping. Mainly to produce the XADES BASELINE-T signature
/// </summary>
/// <param name="funcAsync">Async function that calls Timestamping server, with input data and returns 
/// response from the server
/// </param>
/// <param name="signedDoc">The signed document</param>
public async Task AddTimestampAsync(Func<byte[], CancellationToken, Task<byte[]>> funcAsync, XmlDocument signedDoc, CancellationToken ct = default);

/// <summary>
/// Add some additional data objects for validation. Mainly to produce the XADES BASELINE-LT signature
/// </summary>
/// <param name="additionalCerts">Additional certificates, not included up until now</param>
/// <param name="ocspVals">Revocation status values, for all certificates (signer and chain, timestamp and chain). Raw RFC 6960 responses</param>
/// <param name="signedDoc">The signed document</param>
public void AddValidatingMaterial(XmlDocument signedDoc, X509Certificate2[] additionalCerts, List<byte[]>? ocspVals = null);
```
In the test project you can find examples how to use the methods. The examples are in the **CryptoEx.Tests.TestETSIXml** file.

For example here is how to sign and verify an enveloped XML document with additional reference data, for an external detached content (file):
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

**NB.** Again, it is important to note that the library methods produce and verify ETSI compliant XML signatures. They, I believe, fullfil the basic and most common usage cases. If you need something more specific - use these as a reference and write your own implementation or extend the class and override the methods you need to change.

Tested & verified with [DSS Demonstration WebApp](https://ec.europa.eu/digital-building-blocks/DSS/webapp-demo/home). 

## Some implementation details

In the implementation of the **ETSISignedXml** class there are several things that are worth mentioning:

1. Usage of **Reference** class to add external content (detached file) to the signature. And especially **it's usage on verification of the signature**.
2. Usage of **Reference** class to add additional reference data to the signature. Please refer to topic in this wiki [XML signing of additional and external reference data](https://github.com/agyonov/CryptoEx/wiki/XML-signing-of-additional-&-external-reference-data). 
3. Usage of ECDSA keys. Please refer to topic in this wiki [ECDSA XML Signatures in .NET](https://github.com/agyonov/CryptoEx/wiki/ECDSA-XML-Signatures-in-.NET).

### Reference class to add external content (detached file) to the signature
One more point, where documentation is not very clear is the usage of the **Reference** class to add external content, external file to the signature. There also are no examples, especially for the verification of the signature.

These features are implemented in the **ETSISignedXml** class and here in short is described how they are implemented, for clearance and reference for your potential own implementation.

#### For signing it is rather simple:

```csharp
// Create a reference to be able to sign hash of the attachement.
Reference reference = new(attachement);
reference.Id = IdReferenceSignature;
signedXml.AddReference(reference);
```
Just create a new **Reference** object, with usage of the constructor that accepts the external content as `Stream` and add it to the **SignedXml** object.

Have a look for full code on the **SignDetached** method in the **ETSISignedXml** class.

#### For verification it is a bit more complicated. Some pseudo code:

```csharp
// Create a SignedXml object 
SignedXmlExt signedXml = new SignedXmlExt(payload);

// Load the signature node
XmlNodeList nodeList = payload.GetElementsByTagName("Signature");
XmlElement? sigantureNode = nodeList[0] as XmlElement;
if (sigantureNode == null) {
    return false;
}

// Load the signature
signedXml.LoadXml(sigantureNode);

// cycle
for (int loop = 0; loop < signedXml.SignedInfo.References.Count; loop++) {
    // Get the reference
    Reference? r = signedXml.SignedInfo.References[loop] as Reference;

    // Find the reference for the attachement
    if (r != null && (r.Uri == null || r.TransformChain.Count < 1)) {
        // Remove the reference
        signedXml.SignedInfo.References.Remove(r);

        // Check hash
        if (!CheckDigest(attachement, r)) {
            return false;
        }
    }
}

// Verify the signature
 return signedXml.CheckSignature(rsa);
```

So, you:

1. Create a **SignedXml** object, with the XML payload as per standard documentation
2. Get the signature node from the XML payload
3. Load the signature into the **SignedXml** object
4. Cycle through the references in the signature
    1. If the reference is for the attachement - remove it from the signature!
        
       It is **weird**, but if you do not remove the reference, the verification, with the standard library will fail! That is because the standard library does not have method to provide it with the source, external detached file, when verifying the signature. So it tries to verify the digest of the attachement, but as it has only the digest and not the file itself - it fails, it can not calculate a hash of an unknown file.
    2. Check the digest of the attachement on your own! You must have / know the source file for the attachement.
5. Verify the rest of the signature with the standard library

   Again it is weird BUT - standard library DOES check the signature with the digest of the attachement, even if you remove the reference for it. It took me some hard time browsing through the source code of the standard library to find out this **Feature** :). 
   
   The thing is that when you call *signedXml.LoadXml(sigantureNode)* it parses XML signature and stores internally all the digest values from all the references! And when you call *signedXml.CheckSignature(rsa)* it verifies the signature with the digest values it has stored internally. So even if you remove the reference for the attachement, the digest value, from this reference, is still in there (in the **SignedXml**) and the signature is verified with it.

   Also, the standard library, does try to verify whether the digest value is correct for each Reference in the Signature. But as it is mentioned in p.4 you have to check the digest value of the external file *Reference* on your own, to be successful, because there is no way to provide the source file for this *Reference* to the standard library.
   
   **Luckily the standard library does not check the digest value for the attachement / Reference, if you remove it from the **SignedXml** object, but still it is able to check the signature, because it has previously read and stored the calculated digest. So you can remove the holding reference object, check the digest value on your own and then verify the signature with the standard library.**

   *I wish to know the name of a person or team that have decided and implemented the standard library in this ingenious way :))))))*

More or less that is it. Have a look for full code on the **VerifyDetached** method in the **ETSISignedXml** class.