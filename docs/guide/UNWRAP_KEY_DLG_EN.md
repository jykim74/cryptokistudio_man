---
title: "Unwrap a Key into an HSM with PKCS #11"
description: "Decrypt a wrapped key and store it on an HSM or PKCS #11 token with C_UnwrapKey in CryptokiStudio. Set the key class, type and attributes."
---

# Unwrap (Import) a Key

Unwrapping decrypts a wrapped key and stores it on the token in one step. The key value is never shown. This dialog calls the PKCS #11 function `C_UnwrapKey` and is the opposite of [Wrap Key](WRAP_KEY_DLG_EN.md).

![CryptokiStudio Unwrap Key dialog with a 24-byte wrapped key and an AES unwrapping key selected](../images/unwrap_key_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- You have the wrapped key as a file or in hex.
- The token holds the unwrapping key with **Unwrap** (`CKA_UNWRAP`) set to `true`.
- You know the wrapping mechanism and the type of the wrapped key.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > Unwrap Key**, or press `Ctrl+Shift+U`.

If no slot is selected, the message **No slot selected** appears.

## General tab

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Wrapped Key Value** | The wrapped key in hex. The small box shows its length in bytes. |
| **Read File** | Reads the wrapped key from a file, such as one saved with [Wrap Key](WRAP_KEY_DLG_EN.md). |
| **Clear Input** | Empties the box. |
| **Label** / **Object** | The unwrapping key. Click **Select** to choose it and **View** to see its attributes. |
| **Type** | **Secret** for an AES key, **RSA** for an RSA private key. Changing it clears the selected key. |
| **Mechanism** | The same mechanism that was used to wrap the key. |
| **Param** | The same parameter that was used to wrap the key, in hex. Usually empty. |

### Which key do I need?

| Wrapped with | Unwrap with |
|---|---|
| An AES key | The same AES key |
| An RSA public key | The matching RSA private key |

## Key tab

Describe the key that will be created. The token cannot find this out by itself.

| Item | What it means |
|---|---|
| **Class** | `CKO_SECRET_KEY` or `CKO_PRIVATE_KEY`. |
| **Type** | For a secret key: `CKK_AES`, `CKK_GENERIC_SECRET`, `CKK_DES`, or `CKK_DES3`. For a private key: `CKK_RSA`, `CKK_ECDSA`, `CKK_DSA`, or `CKK_EC_EDWARDS`. |
| **Label** | A name that helps you find the key. |
| **ID** / **Use Random** | **Use Random** is ticked by default and gives the key a random 20-byte ID. Clear it to type your own hex value. For a private key, use the ID of its certificate. |

### Attributes

Each attribute has a check box and, except for the dates, a `true`/`false` list. Tick the box to send the attribute to the token with the value shown in the list. If you leave the box empty, CryptokiStudio does not send the attribute and the token uses its own default.

| Check box | PKCS #11 attribute | What it does |
|---|---|---|
| **Token** | `CKA_TOKEN` | `true` stores the object on the token permanently. Otherwise it is a session object and disappears when the session closes. |
| **Private** | `CKA_PRIVATE` | `true` hides the object until a user logs in. |
| **Sensitive** | `CKA_SENSITIVE` | `true` stops the key value from being read in plain text. |
| **Extractable** | `CKA_EXTRACTABLE` | `true` allows the key to leave the token, for example by wrapping. |
| **Encrypt** | `CKA_ENCRYPT` | Allows the key to encrypt data. |
| **Decrypt** | `CKA_DECRYPT` | Allows the key to decrypt data. |
| **Sign** | `CKA_SIGN` | Allows the key to sign data. |
| **Verify** | `CKA_VERIFY` | Allows the key to verify signatures. |
| **SignRecover** | `CKA_SIGN_RECOVER` | Allows signatures from which the data can be recovered. |
| **VerifyRecover** | `CKA_VERIFY_RECOVER` | Allows the key to verify a signature and recover the data from it. |
| **Wrap** | `CKA_WRAP` | Allows the key to wrap (encrypt) other keys. |
| **Unwrap** | `CKA_UNWRAP` | Allows the key to unwrap (decrypt) other keys. |
| **Derive** | `CKA_DERIVE` | Allows other keys to be derived from this key. |
| **Trusted** | `CKA_TRUSTED` | Marks the object as trusted. Many tokens accept this only from the Security Officer. |
| **Modifiable** | `CKA_MODIFIABLE` | `true` allows attributes to be changed later. |
| **Copyable** | `CKA_COPYABLE` | `true` allows the object to be copied. |
| **Destroyable** | `CKA_DESTROYABLE` | `true` allows the object to be deleted. |
| **StartDate** | `CKA_START_DATE` | First day the object is valid. Tick the box, then pick a date. |
| **EndDate** | `CKA_END_DATE` | Last day the object is valid. Tick the box, then pick a date. |

Choose only attributes that fit the class. For example, a private key can have **Sign** and **Decrypt**, but not **Encrypt** or **Verify**.

!!! tip "Keep the key after the session closes"
    Tick **Token** and set it to `true`. If you do not, most tokens create a temporary session object that is deleted when you close the session.

## Steps

1. On **General**, paste the wrapped key or click **Read File**.
2. Choose the unwrapping key **Type** and **Mechanism**, then click **Select** and choose the key.
3. On **Key**, set **Class**, **Type**, and **Label**.
4. Tick the attributes you need.
5. Click **OK**. The message **UnwrapKey execution successful** appears with the new object handle.

## If it does not work

| Message or error | What to check |
|---|---|
| **Enter the wrapped key value** | The box is empty. |
| **Select an unwrapping key** | No key is selected. |
| `CKR_WRAPPED_KEY_INVALID` | Wrong unwrapping key or mechanism, or the wrapped key is damaged. |
| `CKR_WRAPPED_KEY_LEN_RANGE` | Part of the wrapped key is missing. |
| `CKR_UNWRAPPING_KEY_TYPE_INCONSISTENT` | The unwrapping key does not match the mechanism. |
| `CKR_TEMPLATE_INCONSISTENT` | **Class**, **Type**, and the attributes do not fit together. |
| `CKR_KEY_FUNCTION_NOT_PERMITTED` | The unwrapping key does not have **Unwrap** set to `true`. |

## Related pages

- [Wrap Key](WRAP_KEY_DLG_EN.md): export a key in encrypted form
- [Import Private Key](IMPORT_PRI_KEY_DLG_EN.md): import a private key from a normal key file
- [HSM Manager](HSM_MAN_DLG_EN.md): see the new key
