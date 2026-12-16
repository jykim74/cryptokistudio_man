---
title: "Decrypt Data with AES or RSA in PKCS #11"
description: "Decrypt text or files with an AES, DES3 or RSA key in your HSM or PKCS #11 token. CryptokiStudio guide to IV, GCM tag, CCM and OAEP settings."
---

# Decrypt Data or a File

This dialog turns encrypted data back into readable data with a key on the token. All settings must be the same as the ones used for encryption.

![CryptokiStudio Decrypt dialog using an AES key with CKM_AES_CBC_PAD and showing the result in hex](../images/decrypt_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- The token holds a key with **Decrypt** (`CKA_DECRYPT`) set to `true`.
- You know the mechanism and parameters used for encryption.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Cryptography > Decrypt**, or press `Shift+D`.

If no slot is selected, the message **No slot selected** appears.

To start with a key already selected, right-click it in the table and choose **Decrypt**.

## Settings

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Key Type** | **SECRET** for AES and DES3, **PRIVATE** for RSA. |
| **Mechanism** | The algorithm that was used for encryption. |
| **Param (IV)** | The same IV that was used for encryption, in hex. |
| **Label** / **Object** | The name and handle of the selected key. Read-only. |
| **Select** | Opens [HSM Manager](HSM_MAN_DLG_EN.md) so that you can choose a key. Only keys that allow this use are listed. |
| **View** | Shows the attributes of the selected key. |
| **Input** | The encrypted data, always in hex. |
| **Decrypt** (list) | How to show the result: **Hex**, **String**, or **Base64**. Choose it before you decrypt. |
| **C** | Clears the box it belongs to. |

### Mechanisms

| Key Type | Mechanisms | Param |
|---|---|---|
| **SECRET** | `CKM_AES_ECB`, `CKM_DES3_ECB` | None |
| **SECRET** | `CKM_AES_CBC`, `CKM_AES_CBC_PAD`, `CKM_AES_OFB`, `CKM_AES_CFB128` | 16-byte IV |
| **SECRET** | `CKM_DES3_CBC`, `CKM_DES3_CBC_PAD` | 8-byte IV |
| **SECRET** | `CKM_AES_CTR` | The full counter parameter structure in hex, as your library expects it |
| **SECRET** | `CKM_AES_GCM` | IV, usually 12 bytes |
| **SECRET** | `CKM_AES_CCM` | Nonce, 7 to 13 bytes |
| **PRIVATE** | `CKM_RSA_PKCS` | None |
| **PRIVATE** | `CKM_RSA_PKCS_OAEP` | See the OAEP settings below |

### GCM and CCM settings

For `CKM_AES_GCM` and `CKM_AES_CCM`, the **Authenticated Encryption** group becomes active. These modes also detect changes to the data.

| Item | What it means |
|---|---|
| **Tag Length** | The length of the authentication tag in bytes. `16` is the usual value. |
| **AAD** | Additional data that is protected but not encrypted. Optional. Choose **Hex**, **String**, or **Base64**. |
| **Source Length** | CCM only. The length of the plain text, without the tag, in bytes. |

For GCM and CCM, put the tag at the end of the encrypted data. [Encrypt](ENCRYPT_DLG_EN.md) writes it there.

### RSA-OAEP settings

For `CKM_RSA_PKCS_OAEP`, these boxes replace **Param (IV)**.

| Item | What to choose |
|---|---|
| **hashAlg** | The hash algorithm, for example `CKM_SHA256`. |
| **MGF1** | The mask function. Normally the same hash, for example `CKG_MGF1_SHA256`. |
| **Source** | Optional label data in hex (`CKZ_DATA_SPECIFIED`). Usually empty. |

## Decrypt typed data

1. Choose the same **Key Type** family and **Mechanism** that were used for encryption.
2. Enter the same IV and other settings.
3. Click **Select** and choose the key.
4. Paste the encrypted data in hex into **Input**.
5. Choose the result format beside **Decrypt**. Use **Hex** if the data is not text.
6. Click **Decrypt**.

## Two ways to run the operation

**In one step.** Click **Decrypt**. Use this for most work. With **Init automatically** ticked, CryptokiStudio runs **Init** for you.

**In several steps.** Use this to send the data in parts or to test each PKCS #11 call.

| Button | PKCS #11 function | What it does |
|---|---|---|
| **Init** | `C_DecryptInit` | Starts the operation with the selected settings. |
| **Update** | `C_DecryptUpdate` | Sends the text in the input box. Click it again for each part. |
| **Final** | `C_DecryptFinal` | Finishes and adds the last part of the decrypted data. |
| **Reset** | | Ends an unfinished operation and clears the status boxes. |

The **Init**, **Update**, and **Final** boxes show the progress. **Init** and **Final** show `OK`, and **Update** shows how many parts were sent. If a step fails, the box shows the error number instead. The result of the last step is also shown at the bottom left.

With GCM and CCM, do not trust the data until the last step succeeds, because only then is the tag checked.

## Work with a file

1. Open the **Input File** tab and click **Find**, or drag a file into the dialog.
2. Check the destination path. CryptokiStudio suggests a file with `_dec.bin` at the end of the name, in the same folder. If the file exists, you are asked before it is replaced.
3. Click **Decrypt**.

The progress bar and **Read File Size** show how much is done. **Run in Thread** is ticked by default and keeps the window usable while a large file is processed. The file is read in parts. You can change the part size in [Settings](SETTINGS_DLG_EN.md).

The **Input File** tab needs a license.

The output name ends in `.bin`. Rename the file to its original type if you need to.

## If it does not work

| Message or error | What to check |
|---|---|
| `CKR_ENCRYPTED_DATA_INVALID` | Wrong key, IV, AAD, or tag, or the encrypted data was changed. |
| `CKR_ENCRYPTED_DATA_LEN_RANGE` | Part of the encrypted data is missing. |
| `CKR_MECHANISM_PARAM_INVALID` | The IV, tag length, or OAEP setting is missing or has the wrong length. |
| `CKR_KEY_FUNCTION_NOT_PERMITTED` | The key does not allow decryption. |
| The result is unreadable | Choose **Hex** to see the bytes. If the first block is wrong but the rest is right, the IV is wrong. |
| The result has `31`, `32`, and similar pairs instead of your hex input | The data was encrypted as text. See the known issue in [Encrypt](ENCRYPT_DLG_EN.md). |

## Related pages

- [Encrypt](ENCRYPT_DLG_EN.md): encrypt data
- [Unwrap Key](UNWRAP_KEY_DLG_EN.md): decrypt a key and store it on the token
- [HSM Manager](HSM_MAN_DLG_EN.md): find a key
