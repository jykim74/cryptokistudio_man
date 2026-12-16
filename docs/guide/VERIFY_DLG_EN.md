---
title: "Verify a Digital Signature with PKCS #11"
description: "Verify RSA, RSA-PSS, ECDSA, EdDSA, ML-DSA and HMAC signatures with a PKCS #11 token in CryptokiStudio, and find out why a signature is incorrect."
---

# Verify a Signature

Use this dialog to check whether a signature matches the data and the key. Use the public key for a digital signature, or the same secret key for a MAC.

![CryptokiStudio Verify dialog checking a CKM_SHA256_RSA_PKCS signature with an RSA public key](../images/verify_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- The token holds a key with **Verify** (`CKA_VERIFY`) set to `true`.
- You have the original data and the signature in hex.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Cryptography > Verify**, or press `Shift+V`.

If no slot is selected, the message **No slot selected** appears.

To start with a key already selected, right-click it in the table and choose **Verify**.

## Settings

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Key Type** | **PUBLIC** for a digital signature, **SECRET** for a MAC. |
| **Mechanism** | The algorithm used to create the signature. |
| **Param** | Mechanism parameter in hex. Use the same value as for signing. |
| **Label** / **Object** | The name and handle of the selected key. Read-only. |
| **Select** | Opens [HSM Manager](HSM_MAN_DLG_EN.md) so that you can choose a key. Only keys that allow this use are listed. |
| **View** | Shows the attributes of the selected key. |
| **Input** | How to read the data: **Hex**, **String**, or **Base64**. |
| **C** | Clears the box it belongs to. |
| **Signature** | The signature to check, in hex. |

### Mechanisms

| Key Type | Mechanism family | Examples |
|---|---|---|
| **PUBLIC** | RSA PKCS #1 v1.5 | `CKM_RSA_PKCS`, `CKM_SHA256_RSA_PKCS` |
| **PUBLIC** | RSA-PSS | `CKM_SHA256_RSA_PKCS_PSS` |
| **PUBLIC** | ECDSA | `CKM_ECDSA`, `CKM_ECDSA_SHA256` |
| **PUBLIC** | DSA | `CKM_DSA`, `CKM_DSA_SHA256` |
| **PUBLIC** | EdDSA | `CKM_EDDSA` |
| **PUBLIC** | Post-quantum | `CKM_ML_DSA`, `CKM_SLH_DSA` |
| **SECRET** | HMAC | `CKM_SHA256_HMAC`, `CKM_SHA3_256_HMAC` |
| **SECRET** | AES MAC | `CKM_AES_CMAC`, `CKM_AES_GMAC`, `CKM_AES_MAC` |

### RSA-PSS settings

When you choose an RSA-PSS mechanism, these boxes replace **Param**.

| Item | What to choose |
|---|---|
| **hashAlg** | The hash algorithm. Use the one in the mechanism name, for example `CKM_SHA256`. |
| **MGF1** | The mask function. Normally the same hash, for example `CKG_MGF1_SHA256`. |
| **Length** | The salt length in bytes. Normally the hash length, for example `32` for SHA-256. |

All three values must be the same as when the signature was created.

## Check a signature

1. Choose the same **Mechanism** that was used for signing.
2. Click **Select** and choose the matching public key.
3. On **Input Data**, choose the input format and enter the original data.
4. Paste the signature in hex into **Signature**.
5. Click **Verify**.

CryptokiStudio shows **Signature value is correct** or **Signature value is incorrect** with an error name.

## Two ways to run the operation

**In one step.** Click **Verify**. Use this for most work. With **Init automatically** ticked, CryptokiStudio runs **Init** for you.

**In several steps.** Use this to send the data in parts or to test each PKCS #11 call.

| Button | PKCS #11 function | What it does |
|---|---|---|
| **Init** | `C_VerifyInit` | Starts the operation with the selected settings. |
| **Update** | `C_VerifyUpdate` | Sends the text in the input box. Click it again for each part. |
| **Final** | `C_VerifyFinal` | Checks the signature in the **Signature** box. |
| **Reset** | | Ends an unfinished operation and clears the status boxes. |

The **Init**, **Update**, and **Final** boxes show the progress. **Init** and **Final** show `OK`, and **Update** shows how many parts were sent. If a step fails, the box shows the error number instead. The result of the last step is also shown at the bottom left.

## Verify with recovery

For signatures made with **SignRecover**, select a key and paste the signature. Then click **VerifyRecoverInit** and **VerifyRecover**. If the signature is correct, the recovered data appears in the input box in hex. The key needs **VerifyRecover** (`CKA_VERIFY_RECOVER`) set to `true`.

## Work with a file

1. Open the **Input File** tab and click **Find**, or drag a file into the dialog.
2. Click **Verify**.

The progress bar and **Read File Size** show how much is done. **RunThread** is ticked by default and keeps the window usable while a large file is processed. The file is read in parts. You can change the part size in [Settings](SETTINGS_DLG_EN.md). Paste the signature into **Signature** before you start.

The **Input File** tab needs a license.

## Why is my signature incorrect?

`CKR_SIGNATURE_INVALID` means that the data, key, signature, and settings do not fit together. Check these points in order:

1. **Input format.** `1122` as **Hex** is not the same data as `1122` as **String**.
2. **Key.** The public key must belong to the private key that signed the data.
3. **Mechanism.** It must be the same one, including the hash.
4. **RSA-PSS settings.** The hash, MGF, and salt length must be the same.
5. **Extra characters.** A line break at the end of the original data changes the result.

## Other problems

| Message or error | What to check |
|---|---|
| `CKR_SIGNATURE_LEN_RANGE` | The signature has the wrong length. Part of it may be missing, or an ECDSA signature may be in DER format. PKCS #11 expects the plain *r* and *s* values. |
| `CKR_KEY_TYPE_INCONSISTENT` | The key does not match the mechanism. |
| `CKR_KEY_FUNCTION_NOT_PERMITTED` | The key does not allow verifying. |
| **Init execution is required** | Tick **Init Automatically** or click **Init** first. |

## Related pages

- [Signature](SIGN_DLG_EN.md): create a signature
- [Import Certificate](IMPORT_CERT_DLG_EN.md): store a certificate on the token
- [Create RSA Public Key](CREATE_RSA_PUB_KEY_DLG_EN.md): store a public key to verify with
