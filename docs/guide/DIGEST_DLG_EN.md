---
title: "Calculate a SHA-256 Hash with PKCS #11"
description: "Calculate SHA-1, SHA-2, SHA-3 and MD5 hashes of text or files with a PKCS #11 token in CryptokiStudio, in one step or with Init, Update and Final."
---

# Calculate a Message Digest (Hash)

A digest, or hash, is a short fixed-length value calculated from data. If the data changes, the digest changes too. This dialog lets the token calculate a digest of text you type or of a file.

![CryptokiStudio Digest dialog showing a SHA-256 hash of 8 bytes of hex input](../images/digest_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).

You do not need a key, and most tokens do not ask you to log in.

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Cryptography > Digest**.

If no slot is selected, the message **No slot selected** appears.

You can also right-click **Token** in the tree and choose **Digest**. That entry needs a license.

## Settings

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Mechanism** | The hash algorithm. The box beside it shows the mechanism code. |
| **Param** | Optional parameter in hex. The standard hash algorithms do not need one. |
| **Input Type** | How to read the text you type: **Hex**, **String**, or **Base64**. |
| **C** | Clears the box it belongs to. |
| **Digest** | The result in hex. The small box shows its length in bytes. |

| Mechanism | Digest length |
|---|---|
| `CKM_SHA256`, `CKM_SHA3_256` | 32 bytes |
| `CKM_SHA384`, `CKM_SHA3_384` | 48 bytes |
| `CKM_SHA512`, `CKM_SHA3_512` | 64 bytes |
| `CKM_SHA224`, `CKM_SHA3_224` | 28 bytes |
| `CKM_SHA_1` | 20 bytes (old, not for new signatures) |
| `CKM_MD5` | 16 bytes (old, not secure) |

## Calculate a digest of typed data

1. Choose a **Mechanism**, for example `CKM_SHA256`.
2. On **Input Data**, choose the **Input Type** and type or paste your data.
3. Click **Digest**.

!!! tip "Hex or String?"
    The text `1122` is 2 bytes as **Hex** but 4 bytes as **String**, so the digests are different. Check the small length box if a result is not what you expect.

## Two ways to run the operation

**In one step.** Click **Digest**. Use this for most work. With **Init automatically** ticked, CryptokiStudio runs **Init** for you.

**In several steps.** Use this to send the data in parts or to test each PKCS #11 call.

| Button | PKCS #11 function | What it does |
|---|---|---|
| **Init** | `C_DigestInit` | Starts the operation with the selected settings. |
| **Update** | `C_DigestUpdate` | Sends the text in the input box. Click it again for each part. |
| **Final** | `C_DigestFinal` | Finishes and shows the digest. |
| **Reset** | | Ends an unfinished operation and clears the status boxes. |

The **Init**, **Update**, and **Final** boxes show the progress. **Init** and **Final** show `OK`, and **Update** shows how many parts were sent. If a step fails, the box shows the error number instead. The result of the last step is also shown at the bottom left.

## Include a secret key in the digest

Use **DigestKey** to add the value of a secret key to the data being hashed, without reading the key out of the token.

1. Click **Select** beside **Secret Key** and choose a key.
2. Click **Init**.
3. Click **DigestKey**. You can also click **Update** before or after it to add other data.
4. Click **Final**.

## Work with a file

1. Open the **Input File** tab and click **Find**, or drag a file into the dialog.
2. Click **Digest**.

The progress bar and **Read File Size** show how much is done. **RunThread** is ticked by default and keeps the window usable while a large file is processed. The file is read in parts. You can change the part size in [Settings](SETTINGS_DLG_EN.md).

The **Input File** tab needs a license.

## If it does not work

| Message or error | What to check |
|---|---|
| **Enter an input value** | The input box is empty. |
| **Init execution is required** | Tick **Init automatically** or click **Init** first. |
| `CKR_MECHANISM_INVALID` | The token does not support this hash. SHA-3 is missing on many tokens. |
| `CKR_OPERATION_ACTIVE` | A digest is already running. Click **Reset**. |
| `CKR_KEY_INDIGESTIBLE` | The token does not allow this key to be hashed. |

## Related pages

- [Signature](SIGN_DLG_EN.md): sign data
- [CAVP](CAVP_DLG_EN.md): test hash algorithms with official test files
- [Settings](SETTINGS_DLG_EN.md): list only the mechanisms your token supports
