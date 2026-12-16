---
title: "Create a CSR with an HSM Private Key"
description: "Create a certificate signing request (CSR) with a private key on an HSM or PKCS #11 token in CryptokiStudio, then export it as a PEM or DER file."
---

# Create a Certificate Signing Request (CSR)

To get a certificate, you send a certificate signing request (CSR) to a certificate authority (CA). The CSR holds your name and public key and is signed with your private key. With this dialog, the private key stays in the token the whole time.

![CryptokiStudio Make CSR dialog with the private and public key, the subject name fields, and the signature hash](../images/make_csr_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- A key pair is on the token. The private key has **Sign** set to `true`, and the public key has **Verify** set to `true`. See [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md).
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > Make CSR**, or press `Ctrl+Shift+R`.

If no slot is selected, the message **No slot selected** appears.

To start with a key already selected, right-click a private key in the table and choose **Make CSR**.

## Choose the keys

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Private Key** | The key that signs the request. The box beside it shows the object handle. |
| **Public Key** | The key that goes into the certificate. The list shows public keys of the same type as the private key. |
| **View** | Shows the attributes of the key. |

!!! warning "Choose the matching public key"
    CryptokiStudio selects the first public key of the same type. This may not be the partner of your private key. Check the label or ID. If the two do not match, you get the message **failed to verify CSR**.

## Enter the subject name

| Field | Meaning | Example |
|---|---|---|
| **CN** | Common name: a person, server, or device | `www.example.com` |
| **O** | Organization | `Example Inc` |
| **OU** | Organization unit | `IT` |
| **L** | Locality (city) | `Seoul` |
| **ST** | State or province | `Seoul` |
| **C** | Country, two letters | `KR` |
| **emailAddress** | Email address | `admin@example.com` |

Fill in only the fields your CA asks for. The full name appears in the read-only box near the bottom.

**To add more name parts**, choose or type a name in the list above the table, enter a value, and click **Add**. For example, you can add a second **OU**. To remove one, right-click it in the table and choose **Delete**.

## Other settings

| Item | What it means |
|---|---|
| **ChallengePassword** | Optional password stored in the request. Some CAs use it. It is not secret, because anyone with the CSR can read it. |
| **UnstructuredName** | Optional extra name. Rarely used. |
| **Signature Hash** | The hash algorithm for the signature. The default is **SHA256**. Avoid **MD5** and **SHA1**. |
| **Clear** | Empties the subject fields. |

## Steps

1. Choose the **Private Key** and the matching **Public Key**.
2. Enter at least the **CN**.
3. Keep **SHA256** unless your CA asks for something else.
4. Click **OK**. CryptokiStudio creates the CSR and checks its signature.
5. In the export window that opens, choose PEM or DER and save the file.
6. Send the file to your CA.

When you receive the certificate, add it to the token with [Import Certificate](IMPORT_CERT_DLG_EN.md).

!!! note
    This dialog does not add extensions such as Subject Alternative Names (SAN). Web browsers require a SAN, so ask your CA to add it.

## If it does not work

| Message | What to check |
|---|---|
| **Enter a DN** | All subject fields are empty. |
| **failed to verify CSR** | The public key does not belong to the private key. |
| **failed to get public key** | The public key cannot be read. Choose another one. |
| **failed to make CSR** | The token could not sign. Check that you are logged in and that the key and hash are supported. |
| The key list is empty | Log in, and check that the private key has **Sign** set to `true`. If you have many keys, raise **Max objects to find** in [Settings](SETTINGS_DLG_EN.md). |

## Related pages

- [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md): create the key pair first
- [Import Certificate](IMPORT_CERT_DLG_EN.md): store the certificate you receive
- [Signature](SIGN_DLG_EN.md): sign other data
