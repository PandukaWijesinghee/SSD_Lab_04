# SSD Lab 4 --- Tomcat HTTPS and TLS Handshake Logging

**Module:** SE4030 -- Secure Software Development\
**Lab:** Lab 4\
**Platform:** Ubuntu 24.04 LTS / WSL\
**Java:** OpenJDK 21\
**Application Server:** Apache Tomcat 10\
**Purpose:** Configure HTTPS in Tomcat using a self-signed certificate
and capture TLS handshake messages.

------------------------------------------------------------------------

## 1. Lab Objectives

This lab covers the following tasks:

1.  Create a Java keystore containing a self-signed certificate.
2.  Configure Apache Tomcat to support HTTPS.
3.  Enable SSL/TLS handshake debugging.
4.  Save the Tomcat TLS log output.
5.  Extract TLS-related handshake messages into a separate text file.
6.  Understand the purpose of the main TLS handshake messages.
7.  Prepare the required evidence and submission files.

------------------------------------------------------------------------

## 2. Environment

The lab was completed using Ubuntu under WSL.

### Software

-   Ubuntu 24.04 LTS
-   OpenJDK 21
-   Apache Tomcat 10
-   OpenSSL/TLS support provided by Java/Tomcat
-   `keytool`
-   `curl`
-   `journalctl`
-   Visual Studio Code

> **Note:** The supplied lab command reference uses OpenJDK 17, while
> this environment successfully used OpenJDK 21. The required `keytool`
> functionality was available and the lab configuration worked
> successfully.

------------------------------------------------------------------------

## 3. Repository Setup

If APT package downloads return `403 Forbidden`, verify the Ubuntu
repository configuration.

The Ubuntu repository configuration used HTTPS:

``` text
URIs: https://archive.ubuntu.com/ubuntu/
URIs: https://security.ubuntu.com/ubuntu/
```

APT was refreshed using:

``` bash
apt clean
apt update
```

------------------------------------------------------------------------

# 4. Install Java

Install the Java Development Kit:

``` bash
apt install openjdk-17-jdk -y
```

Verify Java:

``` bash
java --version
```

Verify `keytool`:

``` bash
keytool -help
```

`keytool` is required to create and inspect the Java keystore and
certificate.

------------------------------------------------------------------------

# 5. Create the PKCS12 Keystore

A PKCS12 keystore was created using the following command:

``` bash
keytool -genkeypair \
 -alias tomcat \
 -keyalg RSA \
 -keysize 2048 \
 -sigalg SHA256withRSA \
 -validity 365 \
 -keystore tomcat.p12 \
 -storetype PKCS12 \
 -dname "CN=localhost, OU=SSD Lab, O=SLIIT, L=Malabe, ST=Western, C=LK" \
 -ext "SAN=dns:localhost,ip:127.0.0.1"
```

### Configuration

  Property              Value
  --------------------- ---------------
  Alias                 `tomcat`
  Key algorithm         RSA
  Key size              2048 bits
  Signature algorithm   SHA256withRSA
  Validity              365 days
  Keystore              `tomcat.p12`
  Keystore type         PKCS12
  Common Name           `localhost`
  DNS SAN               `localhost`
  IP SAN                `127.0.0.1`

A password was assigned to the keystore. The password should not be
committed to source control or included in public documentation.

------------------------------------------------------------------------

## 5.1 Verify the Keystore

Run:

``` bash
keytool -list -v -keystore tomcat.p12
```

The verification should show:

-   `Keystore type: PKCS12`
-   `Alias name: tomcat`
-   `Entry type: PrivateKeyEntry`
-   `CN=localhost`
-   Matching owner and issuer, indicating a self-signed certificate
-   RSA 2048-bit public key
-   SHA256withRSA signature
-   `localhost` as a DNS SAN
-   `127.0.0.1` as an IP SAN

------------------------------------------------------------------------

# 6. Install Apache Tomcat 10

Install Tomcat and the administration package:

``` bash
apt install tomcat10 tomcat10-admin -y
```

Enable and start the service:

``` bash
systemctl enable --now tomcat10
```

Check the service:

``` bash
systemctl status tomcat10
```

The expected state is:

``` text
Active: active (running)
```

------------------------------------------------------------------------

# 7. Verify Tomcat HTTP

Before configuring HTTPS, verify that Tomcat responds over the default
HTTP port:

``` bash
curl -I http://localhost:8080
```

A successful response should include:

``` text
HTTP/1.1 200
```

This confirms that the Tomcat installation is working before HTTPS
configuration.

------------------------------------------------------------------------

# 8. Place and Protect the Keystore

Create the SSL directory:

``` bash
mkdir -p /etc/tomcat10/ssl
```

Copy the keystore:

``` bash
cp tomcat.p12 /etc/tomcat10/ssl/tomcat.p12
```

Set ownership:

``` bash
chown root:tomcat /etc/tomcat10/ssl/tomcat.p12
```

Set permissions:

``` bash
chmod 640 /etc/tomcat10/ssl/tomcat.p12
```

Verify:

``` bash
ls -lh /etc/tomcat10/ssl/
```

The expected permission and ownership pattern is:

``` text
-rw-r----- 1 root tomcat ... tomcat.p12
```

This allows the Tomcat service account/group to read the keystore while
preventing access by other users.

------------------------------------------------------------------------

# 9. Back Up Tomcat Configuration

Create a backup of `server.xml`:

``` bash
cp /etc/tomcat10/server.xml /etc/tomcat10/server.xml.backup
```

Create a working copy:

``` bash
cp /etc/tomcat10/server.xml ./server.xml
```

Change ownership of the working copy:

``` bash
chown "$USER":"$USER" ./server.xml
```

Open the file:

``` bash
code server.xml
```

------------------------------------------------------------------------

# 10. Configure HTTPS in Tomcat

Inside:

``` xml
<Service name="Catalina">
```

add the HTTPS connector:

``` xml
<Connector
 port="8443"
 protocol="org.apache.coyote.http11.Http11NioProtocol"
 maxThreads="150"
 SSLEnabled="true"
 scheme="https"
 secure="true">
 <SSLHostConfig>
  <Certificate
   certificateKeystoreFile="/etc/tomcat10/ssl/tomcat.p12"
   certificateKeystorePassword="YOUR_KEYSTORE_PASSWORD"
   certificateKeystoreType="PKCS12"
   certificateKeyAlias="tomcat"
   type="RSA" />
 </SSLHostConfig>
</Connector>
```

Replace:

``` text
YOUR_KEYSTORE_PASSWORD
```

with the password assigned when the PKCS12 keystore was created.

### Security note

Do not publish the real keystore password in:

-   Git repositories
-   README files
-   screenshots
-   public reports
-   source code repositories

For documentation, use a placeholder such as `YOUR_KEYSTORE_PASSWORD`.

------------------------------------------------------------------------

## 10.1 Install the Edited Configuration

Copy the edited file back:

``` bash
cp ./server.xml /etc/tomcat10/server.xml
```

Restore suitable ownership:

``` bash
chown root:tomcat /etc/tomcat10/server.xml
```

Restart Tomcat:

``` bash
systemctl restart tomcat10
```

Check the service:

``` bash
systemctl status tomcat10
```

------------------------------------------------------------------------

# 11. Verify HTTPS

Check that Tomcat is listening on port 8443:

``` bash
ss -ltnp | grep 8443
```

The expected result contains a Java process listening on:

``` text
*:8443
```

Test HTTPS:

``` bash
curl -vk https://localhost:8443/
```

The `-k` option is used because the lab uses a self-signed certificate
that is not trusted by the default certificate trust store.

A successful TLS connection should show information such as:

``` text
TLSv1.3
```

and a negotiated cipher suite such as:

``` text
TLS_AES_256_GCM_SHA384
```

The handshake output can include:

``` text
Client hello
Server hello
Encrypted Extensions
Certificate
CERT verify
Finished
```

The server certificate should identify:

``` text
CN=localhost
```

and the HTTP response should return:

``` text
HTTP/1.1 200
```

------------------------------------------------------------------------

# 12. Enable TLS Handshake Debugging

Back up the Tomcat defaults file:

``` bash
cp /etc/default/tomcat10 /etc/default/tomcat10.backup
```

Create a working copy:

``` bash
cp /etc/default/tomcat10 ./tomcat10-default
```

Change ownership:

``` bash
chown "$USER":"$USER" ./tomcat10-default
```

Open the file:

``` bash
code tomcat10-default
```

Add the Java SSL/TLS debugging property to `JAVA_OPTS`:

``` text
-Djavax.net.debug=ssl,handshake
```

For example:

``` bash
JAVA_OPTS="-Djava.awt.headless=true -Djavax.net.debug=ssl,handshake"
```

If `JAVA_OPTS` already contains other options, retain them and add the
TLS debugging option inside the existing quotation marks.

------------------------------------------------------------------------

# 13. Restart Tomcat and Generate a TLS Handshake

Copy the modified defaults file back:

``` bash
cp ./tomcat10-default /etc/default/tomcat10
```

Restart Tomcat:

``` bash
systemctl restart tomcat10
```

Check the service:

``` bash
systemctl status tomcat10
```

Generate a new HTTPS connection:

``` bash
curl -vk https://localhost:8443/
```

This creates a new TLS handshake that can be recorded in the Tomcat
service logs.

If the connection is temporarily refused immediately after restarting
Tomcat, wait a few seconds and retry after the service has finished
starting.

------------------------------------------------------------------------

# 14. Save the TLS Handshake Log

Export recent Tomcat service messages:

``` bash
journalctl -u tomcat10 --since "10 minutes ago" --no-pager > tls-handshake-full.log
```

Verify the file:

``` bash
ls -lh tls-handshake-full.log
```

The complete log is retained as:

``` text
tls-handshake-full.log
```

------------------------------------------------------------------------

# 15. Extract TLS-Related Messages

Search for the main TLS messages:

``` bash
grep -Ei "ClientHello|ServerHello|Certificate|CertificateVerify|Finished|TLSv1\.[23]|cipher suite" tls-handshake-full.log
```

Create the separate snippet file required for the lab:

``` bash
grep -Ei "ClientHello|ServerHello|EncryptedExtensions|Certificate|CertificateVerify|Finished|handshake|TLSv1\.[23]|cipher suite" tls-handshake-full.log > tls-snippets.txt
```

View the extracted file:

``` bash
cat tls-snippets.txt
```

The extracted file should contain TLS-related information such as:

-   ClientHello
-   ServerHello
-   EncryptedExtensions
-   Certificate
-   CertificateVerify
-   Finished
-   TLS version
-   Cipher suite
-   Other handshake-related messages

------------------------------------------------------------------------

# 16. Disable TLS Debugging

After collecting the required evidence, remove:

``` text
-Djavax.net.debug=ssl,handshake
```

from `JAVA_OPTS`.

Copy the cleaned configuration back:

``` bash
cp ./tomcat10-default /etc/default/tomcat10
```

Restart Tomcat:

``` bash
systemctl restart tomcat10
```

Verify:

``` bash
systemctl status tomcat10
```

TLS debugging should remain disabled during normal operation because it
generates large and detailed log output.

------------------------------------------------------------------------

# 17. TLS Handshake Overview

The main TLS handshake messages observed during this lab have the
following purposes.

## ClientHello

The client begins the TLS handshake by sending a `ClientHello`. It
provides information about the TLS capabilities and cryptographic
options supported by the client.

## ServerHello

The server responds with `ServerHello` and selects the TLS version and
cryptographic parameters that will be used for the connection.

## Certificate

The server sends its certificate to the client. The certificate provides
the server's public key and information used to identify the server.

In this lab, the certificate is self-signed and identifies:

``` text
CN=localhost
```

## CertificateVerify

The server proves possession of the private key corresponding to the
public key contained in its certificate.

## Finished

The `Finished` message confirms completion of the relevant handshake
processing and allows both sides to verify that the handshake messages
have not been altered.

------------------------------------------------------------------------

# 18. Why a Self-Signed Certificate Produces a Browser Warning

The certificate used in this lab is self-signed. It is not issued by a
Certificate Authority that the browser normally trusts.

Therefore, when a browser accesses:

``` text
https://localhost:8443
```

the browser can detect that the certificate is not trusted by its normal
CA trust chain and displays a security warning.

For command-line testing in this lab, `curl -k` is used to continue
despite the expected self-signed certificate verification failure.

------------------------------------------------------------------------

# 19. Asymmetric and Symmetric Cryptography

TLS uses asymmetric cryptography during the handshake for purposes such
as authentication and establishing secure cryptographic parameters.

Asymmetric cryptography uses a public/private key pair but is
computationally more expensive.

Symmetric encryption uses a shared secret/session key and is much
faster. Therefore, after the handshake establishes the required session
keys, symmetric encryption is used for the actual application data
transfer.

In this lab, the HTTPS connection successfully negotiated TLS 1.3 and a
symmetric cipher suite such as:

``` text
TLS_AES_256_GCM_SHA384
```

------------------------------------------------------------------------

# 20. Purpose of TLS Debugging

The Java option:

``` text
-Djavax.net.debug=ssl,handshake
```

enables detailed SSL/TLS debugging in the Java runtime.

It is useful for:

-   Inspecting TLS handshake messages
-   Troubleshooting HTTPS configuration
-   Identifying TLS versions
-   Inspecting certificate processing
-   Inspecting cryptographic negotiation
-   Collecting evidence for this lab

It should not remain enabled unnecessarily in a production environment
because it can generate large amounts of detailed log information and
may expose security-related connection details.

------------------------------------------------------------------------

# 21. Lab Evidence / Screenshot Checklist

The completed lab should contain evidence for the following steps:

  Screenshot   Evidence
  ------------ -----------------------------------------------
  01           Java installation and `keytool`
  02           PKCS12 keystore and certificate details
  03           Tomcat service running
  04           HTTP port 8080 response
  05           Keystore location, ownership and permissions
  06           HTTPS connector in `server.xml`
  07           HTTPS port 8443 and successful TLS connection
  08           TLS debugging option in `JAVA_OPTS`
  09           HTTPS connection after enabling TLS debugging
  10           Full TLS log file creation
  11           Extracted TLS handshake snippets
  12           TLS debugging disabled and Tomcat running

------------------------------------------------------------------------

# 22. Important Files

The main files generated during the lab are:

``` text
tomcat.p12
server.xml
tomcat10-default
tls-handshake-full.log
tls-snippets.txt
```

### File descriptions

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `tomcat.p12`                        PKCS12 keystore containing the
                                      private key and self-signed
                                      certificate

  `server.xml`                        Tomcat configuration containing the
                                      HTTPS connector

  `tomcat10-default`                  Working copy of Tomcat JVM startup
                                      options

  `tls-handshake-full.log`            Full exported Tomcat service/TLS
                                      log

  `tls-snippets.txt`                  Extracted TLS-related messages
                                      required for submission
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 23. Suggested Submission Structure

The final submission ZIP should be named using the student's
registration number.

Example:

``` text
YOUR_REGISTRATION_NUMBER.zip
```

The required submission files are:

``` text
YOUR_REGISTRATION_NUMBER.zip
├── Lab4_Report.docx
└── tls-snippets.txt
```

The complete TLS log may be retained separately if required by the
lecturer:

``` text
tls-handshake-full.log
```

The lab sheet specifies that the ZIP should contain the report document
and the file containing the extracted log snippets.

------------------------------------------------------------------------

# 24. Discussion Questions

## Q1. What is a Java keystore, and why is it required to configure HTTPS in Tomcat?

A Java keystore is a file used by Java applications to store
cryptographic keys and certificates. In this lab, the PKCS12 keystore
contains Tomcat's private key and self-signed certificate. Tomcat
requires access to the keystore so it can use the certificate and
private key when establishing HTTPS connections.

## Q2. Why does the browser display a warning when Tomcat uses a self-signed certificate?

A self-signed certificate is signed by the same entity that created the
certificate rather than by a trusted Certificate Authority. Because the
browser cannot establish trust through a recognized CA, it displays a
security warning.

## Q3. What are the main purposes of the ClientHello, ServerHello, and certificate messages in the TLS handshake?

`ClientHello` starts the TLS handshake and provides information about
the TLS capabilities and cryptographic options supported by the client.

`ServerHello` allows the server to select the TLS version and
cryptographic parameters for the connection.

The `Certificate` message provides the server certificate to the client.
The client can use the certificate to obtain the server's public key and
verify the server's identity and certificate trust.

## Q4. Why is asymmetric cryptography used during the TLS handshake, while symmetric encryption is used for the actual data transfer?

Asymmetric cryptography uses a public/private key pair and is suitable
for authentication and establishing secure cryptographic parameters.
However, it is computationally expensive.

Symmetric encryption is much faster and more efficient for large amounts
of data. Therefore, after the TLS handshake establishes the required
session keys, symmetric encryption is used for the actual data transfer.

## Q5. What is the purpose of adding `-Djavax.net.debug=ssl.handshake` to catalina.sh, and why should this debugging option be disabled in a production environment?

The Java SSL/TLS debugging option enables detailed SSL/TLS handshake
logging. It allows handshake messages and TLS-related information to be
inspected for troubleshooting and lab analysis.

It should be disabled in production because TLS debugging generates
large amounts of detailed log information, which can increase resource
usage and potentially expose security-related connection information.
The debugging option should therefore only be enabled when required for
troubleshooting or analysis.

------------------------------------------------------------------------

# 25. Final Verification Checklist

Before submission:

-   [x] Java installed
-   [x] `keytool` available
-   [x] PKCS12 keystore created
-   [x] Self-signed certificate verified
-   [x] Tomcat 10 installed
-   [x] Tomcat service running
-   [x] HTTP port 8080 verified
-   [x] Keystore copied to Tomcat SSL directory
-   [x] Keystore permissions configured
-   [x] HTTPS connector configured
-   [x] HTTPS port 8443 verified
-   [x] TLS 1.3 HTTPS connection verified
-   [x] TLS handshake debugging enabled
-   [x] TLS handshake generated
-   [x] Full TLS log exported
-   [x] TLS messages extracted to `tls-snippets.txt`
-   [x] TLS debugging disabled after evidence collection
-   [x] Screenshots added to the report
-   [x] Discussion questions answered
-   [x] ZIP prepared using the registration number

------------------------------------------------------------------------

## References

The lab was completed according to the supplied Lab 4 sheet and command
reference.

-   Apache Tomcat SSL/TLS configuration documentation
-   Java `keytool` documentation and commands
-   Supplied SSD Lab 4 command reference
