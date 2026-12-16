---
title: "Sign Data with an HSM Private Key (PKCS #11)"
description: "Create RSA, RSA-PSS, ECDSA, EdDSA, ML-DSA and HMAC signatures with a key in your HSM or PKCS #11 token. Sign text or files in CryptokiStudio."
---

# Sign Data or a File

A digital signature proves who created the data and that nobody changed it. This dialog signs data with a key on the token. The key stays in the token, and only the signature comes back. With a secret key, the result is a message authentication code (MAC).

![CryptokiStudio Signature dialog showing a CKM_SHA256_RSA_PKCS signature made with an RSA private key](../images/sign_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- The token holds a key with **Sign** (`CKA_SIGN`) set to `true`.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Cryptography > Signature**, or press `Shift+S`.

If no slot is selected, the message **No slot selected** appears.

To start with a key already selected, right-click it in the table and choose **Sign**.

## Settings

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Key Type** | **PRIVATE** for a digital signature, **SECRET** for a MAC. |
| **Mechanism** | The signature algorithm. The box beside it shows the mechanism code. |
| **Param** | Mechanism parameter in hex. Most mechanisms do not need one. |
| **Label** / **Object** | The name and handle of the selected key. Read-only. |
| **Select** | Opens [HSM Manager](HSM_MAN_DLG_EN.md) so that you can choose a key. Only keys that allow this use are listed. |
| **View** | Shows the attributes of the selected key. |
| **Input** | How to read the text you type: **Hex**, **String**, or **Base64**. |
| **C** | Clears the box it belongs to. |
| **Signature** | The result in hex. The small box shows its length in bytes. |

### Mechanisms

| Key Type | Mechanism family | Examples |
|---|---|---|
| **PRIVATE** | RSA PKCS #1 v1.5 | `CKM_RSA_PKCS`, `CKM_SHA256_RSA_PKCS` |
| **PRIVATE** | RSA-PSS | `CKM_SHA256_RSA_PKCS_PSS` |
| **PRIVATE** | ECDSA | `CKM_ECDSA`, `CKM_ECDSA_SHA256` |
| **PRIVATE** | DSA | `CKM_DSA`, `CKM_DSA_SHA256` |
| **PRIVATE** | EdDSA | `CKM_EDDSA` |
| **PRIVATE** | Post-quantum | `CKM_ML_DSA`, `CKM_SLH_DSA` |
| **SECRET** | HMAC | `CKM_SHA256_HMAC`, `CKM_SHA3_256_HMAC` |
| **SECRET** | AES MAC | `CKM_AES_CMAC`, `CKM_AES_GMAC`, `CKM_AES_MAC` |

The key must match the mechanism. For example, use an RSA key with `CKM_SHA256_RSA_PKCS`.

!!! tip "Mechanisms with and without a hash"
    `CKM_SHA256_RSA_PKCS` and `CKM_ECDSA_SHA256` hash the data for you, so enter the original data. `CKM_ECDSA` and `CKM_DSA` sign the input as it is, so enter a hash. `CKM_RSA_PKCS` also signs the input as it is. For a standard RSA signature, enter the encoded DigestInfo value, not only the hash.

### RSA-PSS settings

When you choose an RSA-PSS mechanism, these boxes replace **Param**.

| Item | What to choose |
|---|---|
| **HashAlg** | The hash algorithm. Use the one in the mechanism name, for example `CKM_SHA256`. |
| **mgf** | The mask function. Normally the same hash, for example `CKG_MGF1_SHA256`. |
| **Length** | The salt length in bytes. Normally the hash length, for example `32` for SHA-256. |

## Sign typed data

1. Choose the **Key Type** and **Mechanism**.
2. Click **Select** and choose a key. If you skip this, the key list opens when you click **Sign**.
3. On **Input Data**, choose the input format and type or paste your data.
4. Click **Sign**.
5. Copy the hex value from **Signature**. To check it, use [Verify](VERIFY_DLG_EN.md) with the same data and the matching public key.

## Two ways to run the operation

**In one step.** Click **Sign**. Use this for most work. With **Init automatically** ticked, CryptokiStudio runs **Init** for you.

**In several steps.** Use this to send the data in parts or to test each PKCS #11 call.

| Button | PKCS #11 function | What it does |
|---|---|---|
| **Init** | `C_SignInit` | Starts the operation with the selected settings. |
| **Update** | `C_SignUpdate` | Sends the text in the input box. Click it again for each part. |
| **Final** | `C_SignFinal` | Finishes and shows the signature. |
| **Reset** | | Ends an unfinished operation and clears the status boxes. |

The **Init**, **Update**, and **Final** boxes show the progress. **Init** and **Final** show `OK`, and **Update** shows how many parts were sent. If a step fails, the box shows the error number instead. The result of the last step is also shown at the bottom left.

Mechanisms without a hash, such as `CKM_ECDSA`, usually work only in one step.

## Sign with recovery

Some RSA mechanisms let the verifier get the signed data back from the signature. Select a key, click **SignRecoverInit**, and then **SignRecover**. The key needs **SignRecover** (`CKA_SIGN_RECOVER`) set to `true`.

## Work with a file

1. Open the **Input File** tab and click **Find**, or drag a file into the dialog.
2. Click **Sign**.

The progress bar and **Read File Size** show how much is done. **RunThread** is ticked by default and keeps the window usable while a large file is processed. The file is read in parts. You can change the part size in [Settings](SETTINGS_DLG_EN.md). The signature appears in the **Signature** box.

The **Input File** tab needs a license.

## If it does not work

| Message or error | What to check |
|---|---|
| **Select your key** | No key is selected. |
| **Cannot be run in Init or Update state** | Click **Reset** before you choose another key. |
| The key list is empty | Log in, or check that the key has **Sign** set to `true`. See [HSM Manager](HSM_MAN_DLG_EN.md) for other reasons. |
| `CKR_KEY_TYPE_INCONSISTENT` | The key does not match the mechanism. |
| `CKR_KEY_FUNCTION_NOT_PERMITTED` | The key does not allow signing. |
| `CKR_DATA_LEN_RANGE` | The input is too long for this mechanism. Choose one that includes a hash. |
| `CKR_OPERATION_ACTIVE` | An operation is already running. Click **Reset**. |

## Related pages

- [Verify](VERIFY_DLG_EN.md): check the signature
- [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md): create a signing key
- [Make CSR](MAKE_CSR_DLG_EN.md): sign a certificate request
- [Digest](DIGEST_DLG_EN.md): calculate only a hash
