# WSO2 Password Decryptor

A single-page, client-side tool that decrypts passwords encrypted with WSO2's
`ciphertool` (the values you see wrapped in `[secretAlias]` cipher text throughout
`carbon.xml`, `user-mgt.xml`, `secret-conf.properties`, etc.), using the private
key stored in a `wso2carbon.jks` (or similarly generated) keystore.

Everything runs **entirely in your browser**. The keystore file, passwords, and
ciphertext are never uploaded or sent to any server — there is no backend.

👉 **[Open the tool](https://vikumkbv.github.io/wso2-password-decryptor/)**
(enable GitHub Pages on this repo, or just open `index.html` locally)

## Why

WSO2 products (Identity Server, API Manager, EI, etc.) encrypt sensitive
passwords in configuration files using RSA public-key encryption, with the
private key held in a Java KeyStore — by default `<PRODUCT_HOME>/repository/resources/security/wso2carbon.jks`
(alias `wso2carbon`, keystore/key password `wso2carbon` unless changed).
This tool reverses that encryption so you can recover the plaintext when you
have legitimate access to the keystore, without needing to spin up the
product's own `ciphertool.sh` / a running server.

## Usage

1. Open `index.html` (locally, via GitHub Pages, or any static host).
2. Select your `.jks` keystore file.
3. Enter the keystore password, key password, and alias (all default to
   `wso2carbon`, the standard WSO2 defaults — change them if your deployment
   uses custom values).
4. Paste the base64-encoded encrypted password.
5. Click **Decrypt**.

The tool tries both padding schemes WSO2 has used over the years
(`RSA/ECB/PKCS1Padding` and `RSA/ECB/OAEPWithSHA1AndMGF1Padding`) automatically,
or you can force one via the padding dropdown.

## How it works

Browsers have no native JKS (Java KeyStore) support, so this implements the
format directly in JavaScript:

1. Parses the raw JKS binary structure (magic bytes, entries, alias lookup).
2. Decrypts the private key entry using Java's proprietary key-protection
   algorithm — a SHA-1-derived XOR keystream over the key password, with a
   trailing integrity digest.
3. Parses the resulting PKCS#8 DER structure to pull out the RSA modulus (`n`)
   and private exponent (`d`).
4. Performs raw RSA decryption via `BigInt` modular exponentiation, then
   removes PKCS#1 v1.5 or OAEP(SHA-1) padding to recover the plaintext.

All crypto primitives (SHA-1 hashing) use the browser's native `crypto.subtle`
(Web Crypto API); the RSA math uses native `BigInt`. No third-party crypto
libraries are used.

## Troubleshooting

- **"This doesn't look like a JKS file"** — some tooling (e.g. `keytool` on
  Java 9+) creates keystores in PKCS12 format even with a `.jks` extension.
  Convert it back to legacy JKS:
  ```
  keytool -importkeystore -srckeystore wso2carbon.jks -destkeystore wso2carbon.jks -deststoretype JKS
  ```
- **"Integrity check failed"** — the keystore password, key password, or
  alias doesn't match what's in the file.
- **Garbled output** — try switching the padding scheme manually; older WSO2
  versions default to PKCS1v1.5, some newer ones use OAEP with SHA-1.

## Security notes

- This is a client-side-only tool — open it from a file or a static host you
  trust, since the page's JavaScript has access to whatever keystore/password
  you feed it while the page is open.
- Never commit real keystore files, private keys, or passwords to this (or
  any) repository. `.jks`, `.p12`, `.pfx`, `.pem`, and `.key` files are
  gitignored here for that reason.

## License

MIT
