---
title: "Wrap a Key with AES or RSA in PKCS #11"
description: "Export a secret or private key from an HSM in encrypted form with C_WrapKey in CryptokiStudio. Uses AES Key Wrap, RSA PKCS #1 or RSA-OAEP."
---

# Wrap (Export) a Key

Wrapping means encrypting one key with another key. Use it to make a backup of a key or to move it to another token without showing its value. This dialog calls the PKCS #11 function `C_WrapKey`.

![CryptokiStudio Wrap Key dialog using an AES key with CKM_AES_KEY_WRAP to wrap a secret key](../images/wrap_key_dlg.png)

## Two keys are involved

| Key | Role | What it needs |
|---|---|---|
| **Wrapping Key (Encryption Key)** | Encrypts the other key | **Wrap** (`CKA_WRAP`) = `true` |
| **Key to Wrap (Target Key to Be Encrypted)** | The key you want to export | **Extractable** (`CKA_EXTRACTABLE`) = `true` |

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- Both keys are on the token.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > Wrap Key**, or press `Ctrl+Shift+W`.

If no slot is selected, the message **No slot selected** appears.

## Fields

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Type** (wrapping key) | **Secret** for an AES key, **RSA** for an RSA public key. |
| **Mechanism** | How to wrap the key. The box beside it shows the mechanism code. |
| **Param** | Mechanism parameter in hex. Usually empty. |
| **Type** (key to wrap) | **Secret** or **Private**. |
| **Select** / **View** | Chooses a key or shows its attributes. |
| **Output** | The wrapped key in hex. The small box shows its length in bytes. |

| Mechanism | Wrapping key | Notes |
|---|---|---|
| `CKM_AES_KEY_WRAP` | AES | The length of the wrapped key value must be a multiple of 8 bytes. |
| `CKM_AES_KEY_WRAP_PAD` | AES | Works with any length. Use it for private keys. |
| `CKM_RSA_PKCS` | RSA | For short secret keys. |
| `CKM_RSA_PKCS_OAEP` | RSA | Safer than `CKM_RSA_PKCS`. **Param** must hold the OAEP parameter structure in the form your library expects. |

Changing a **Type** clears the key selected for it.

## Steps

1. Set the wrapping key **Type**, click **Select**, and choose the wrapping key.
2. Choose the **Mechanism**.
3. Set the type of the key to wrap, click **Select**, and choose it.
4. Click **WrapKey**. The wrapped key appears in **Output**.
5. Click **Save File** to save it, or copy the hex value.

**Clear Output** empties the result box.

!!! tip "The key to wrap is not in the list"
    The key list shows only keys with **Wrap** set to `true`, also when you choose the key to wrap. Set **Usage** to **Any** in that window to see all keys.

Write down the mechanism, the wrapping key, and the type of the wrapped key. You need them to [unwrap](UNWRAP_KEY_DLG_EN.md) it later.

## If it does not work

| Error | What to check |
|---|---|
| `CKR_KEY_UNEXTRACTABLE` | The key has **Extractable** set to `false`. It cannot be wrapped. |
| `CKR_KEY_NOT_WRAPPABLE` | The token does not allow this key to be wrapped. |
| `CKR_WRAPPING_KEY_TYPE_INCONSISTENT` | The wrapping key does not match the mechanism. |
| `CKR_KEY_FUNCTION_NOT_PERMITTED` | The wrapping key does not have **Wrap** set to `true`. |
| `CKR_KEY_SIZE_RANGE` | The key length does not fit. Try `CKM_AES_KEY_WRAP_PAD`. |

## Related pages

- [Unwrap Key](UNWRAP_KEY_DLG_EN.md): put a wrapped key back on a token
- [Generate Key](GEN_KEY_DLG_EN.md): create a wrapping key
- [HSM Manager](HSM_MAN_DLG_EN.md): find a key
