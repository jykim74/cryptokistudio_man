---
title: "Encrypt Data with AES or RSA in PKCS #11"
description: "Encrypt text or files with an AES, DES3 or RSA key in your HSM or PKCS #11 token. CryptokiStudio guide to CBC, GCM, CCM and RSA-OAEP settings."
---

# Encrypt Data or a File

Encryption makes data unreadable for anyone without the right key. This dialog encrypts text or a file with a key that stays in the token.

![CryptokiStudio Encrypt dialog using an AES key with CKM_AES_CBC_PAD and a 16-byte IV](../images/encrypt_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- The token holds a key with **Encrypt** (`CKA_ENCRYPT`) set to `true`.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Cryptography > Encrypt**, or press `Shift+E`.

If no slot is selected, the message **No slot selected** appears.

To start with a key already selected, right-click it in the table and choose **Encrypt**.

## Settings

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Key Type** | **SECRET** for AES and DES3, **PUBLIC** for RSA. |
| **Mechanism** | The encryption algorithm. The box beside it shows the mechanism code. |
| **Param (IV)** | The initialization vector in hex. The small box shows its length in bytes. |
| **Label** / **Object** | The name and handle of the selected key. Read-only. |
| **Select** | Opens [HSM Manager](HSM_MAN_DLG_EN.md) so that you can choose a key. Only keys that allow this use are listed. |
| **View** | Shows the attributes of the selected key. |
| **Input** | How to read the text you type: **Hex**, **String**, or **Base64**. |
| **C** | Clears the box it belongs to. |
| **Encrypt** (box) | The encrypted data in hex. |

### Mechanisms

| Key Type | Mechanisms | Param |
|---|---|---|
| **SECRET** | `CKM_AES_ECB`, `CKM_DES3_ECB` | None |
| **SECRET** | `CKM_AES_CBC`, `CKM_AES_CBC_PAD`, `CKM_AES_OFB`, `CKM_AES_CFB128` | 16-byte IV |
| **SECRET** | `CKM_DES3_CBC`, `CKM_DES3_CBC_PAD` | 8-byte IV |
| **SECRET** | `CKM_AES_CTR` | The full counter parameter structure in hex, as your library expects it |
| **SECRET** | `CKM_AES_GCM` | IV, usually 12 bytes |
| **SECRET** | `CKM_AES_CCM` | Nonce, 7 to 13 bytes |
| **PUBLIC** | `CKM_RSA_PKCS` | None |
| **PUBLIC** | `CKM_RSA_PKCS_OAEP` | See the OAEP settings below |

Mechanisms ending in `_PAD` accept data of any length. Plain ECB and CBC need data in full blocks: 16 bytes for AES, 8 bytes for DES3. RSA is only for short data, such as a key.

!!! warning "Use a new IV each time"
    Never use the same IV twice with the same key, above all with GCM, CCM, and CTR. You can get random bytes from [Random](RAND_DLG_EN.md). Avoid ECB for real data because it shows patterns.

### GCM and CCM settings

For `CKM_AES_GCM` and `CKM_AES_CCM`, the **Authenticated Encryption** group becomes active. These modes also detect changes to the data.

| Item | What it means |
|---|---|
| **ReqTag Len** | The length of the authentication tag in bytes. `16` is the usual value. |
| **AAD** | Additional data that is protected but not encrypted. Optional. Choose **Hex**, **String**, or **Base64**. |
| **Source Length** | CCM only. The length of the data to encrypt in bytes. |

### RSA-OAEP settings

For `CKM_RSA_PKCS_OAEP`, these boxes replace **Param (IV)**.

| Item | What to choose |
|---|---|
| **hashAlg** | The hash algorithm, for example `CKM_SHA256`. |
| **MGF1** | The mask function. Normally the same hash, for example `CKG_MGF1_SHA256`. |
| **Source** | Optional label data in hex (`CKZ_DATA_SPECIFIED`). Usually empty. |

## Encrypt typed data

1. Choose the **Key Type** and **Mechanism**, for example `CKM_AES_CBC_PAD`.
2. Enter the IV in **Param (IV)**.
3. Click **Select** and choose a key.
4. On **Input Data**, choose the input format and enter your data.
5. Click **Encrypt** and copy the hex result.

Keep the mechanism, IV, AAD, and tag length. You need the same values to decrypt.

!!! warning "Known issue in version 1.0.0: Hex and String are swapped"
    On the **Input Data** tab of this dialog, **Hex** encrypts the characters you typed as plain text, and **String** reads them as hex. **Base64** works as expected, and so does the **Input File** tab. If the exact bytes matter, use **Base64** or encrypt a file.

## Two ways to run the operation

**In one step.** Click **Encrypt**. Use this for most work. With **Init automatically** ticked, CryptokiStudio runs **Init** for you.

**In several steps.** Use this to send the data in parts or to test each PKCS #11 call.

| Button | PKCS #11 function | What it does |
|---|---|---|
| **Init** | `C_EncryptInit` | Starts the operation with the selected settings. |
| **Update** | `C_EncryptUpdate` | Sends the text in the input box. Click it again for each part. |
| **Final** | `C_EncryptFinal` | Finishes and adds the last part of the encrypted data. |
| **Reset** | | Ends an unfinished operation and clears the status boxes. |

The **Init**, **Update**, and **Final** boxes show the progress. **Init** and **Final** show `OK`, and **Update** shows how many parts were sent. If a step fails, the box shows the error number instead. The result of the last step is also shown at the bottom left.

Each part appears on its own line in the result box.

## Work with a file

1. Open the **Input File** tab and click **Find**, or drag a file into the dialog.
2. Check the destination path. CryptokiStudio suggests a file with `_enc.bin` at the end of the name, in the same folder. If the file exists, you are asked before it is replaced.
3. Click **Encrypt**.

The progress bar and **Read File Size** show how much is done. **RunThread** is ticked by default and keeps the window usable while a large file is processed. The file is read in parts. You can change the part size in [Settings](SETTINGS_DLG_EN.md).

The **Input File** tab needs a license.

## If it does not work

| Message or error | What to check |
|---|---|
| **Select your key** | No key is selected. |
| The key list is empty | Log in, or check that the key has **Encrypt** set to `true`. See [HSM Manager](HSM_MAN_DLG_EN.md) for other reasons. |
| `CKR_MECHANISM_PARAM_INVALID` | The IV, tag length, or OAEP setting is missing or has the wrong length. |
| `CKR_DATA_LEN_RANGE` | The data is not a full number of blocks, or it is too long for RSA. Try a `_PAD` mechanism. |
| `CKR_KEY_TYPE_INCONSISTENT` | The key does not match the mechanism. |
| `CKR_KEY_FUNCTION_NOT_PERMITTED` | The key does not allow encryption. |
| `CKR_OPERATION_ACTIVE` | An operation is already running. Click **Reset**. |

## Related pages

- [Decrypt](DECRYPT_DLG_EN.md): turn the result back into plain data
- [Generate Key](GEN_KEY_DLG_EN.md): create an AES key
- [Random](RAND_DLG_EN.md): create an IV
- [Wrap Key](WRAP_KEY_DLG_EN.md): encrypt a key instead of data
