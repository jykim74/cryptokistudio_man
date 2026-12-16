---
title: "How to Generate an AES Key in an HSM"
description: "Generate AES, DES3 and generic secret keys inside an HSM or PKCS #11 token with C_GenerateKey in CryptokiStudio, and choose the right key attributes."
---

# Generate a Secret Key on a PKCS #11 Token

This dialog creates a secret (symmetric) key inside the token with the PKCS #11 function `C_GenerateKey`. Use secret keys for AES encryption, for message authentication (MAC), and for wrapping other keys.

![CryptokiStudio Generate Key dialog with CKM_AES_KEY_GEN selected and a key size of 16 bytes](../images/gen_key_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Objects > Generate Key**, or press `Ctrl+Alt+B`.

If no slot is selected, the message **No slot selected** appears.

## General tab

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Mechanism** | The type of key to create. The box beside it shows the mechanism code. |
| **Key size** | The key length in **bytes**, not bits. The default is `16`. |
| **Parameter** | Optional mechanism parameter as hex, text, or Base64. The mechanisms below do not need one, so leave it empty. |

| Mechanism | Creates | Key size to enter |
|---|---|---|
| `CKM_AES_KEY_GEN` | AES key | `16` for AES-128, `24` for AES-192, `32` for AES-256 |
| `CKM_GENERIC_SECRET_KEY_GEN` | Generic secret, for example for HMAC | The number of bytes you need |
| `CKM_DES_KEY_GEN` | DES key | `0`, because DES has a fixed size |
| `CKM_DES3_KEY_GEN` | Triple DES key | `0`, because DES3 has a fixed size |

With `0` or an empty box, CryptokiStudio does not send a key size. Many tokens reject a size for DES and DES3 keys. Use DES and DES3 only with old systems.

## Secret Key tab

| Item | What it means |
|---|---|
| **Label** | A name that helps you find the key. |
| **ID** | The `CKA_ID` value in hex. |
| **Use Random** | Ticked by default. Gives the key a random 20-byte ID. Clear it to type your own. |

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
| **Wrap** | `CKA_WRAP` | Allows the key to wrap (encrypt) other keys. |
| **Unwrap** | `CKA_UNWRAP` | Allows the key to unwrap (decrypt) other keys. |
| **Derive** | `CKA_DERIVE` | Allows other keys to be derived from this key. |
| **Trusted** | `CKA_TRUSTED` | Marks the object as trusted. Many tokens accept this only from the Security Officer. |
| **Modifiable** | `CKA_MODIFIABLE` | `true` allows attributes to be changed later. |
| **Copyable** | `CKA_COPYABLE` | `true` allows the object to be copied. |
| **Destroyable** | `CKA_DESTROYABLE` | `true` allows the object to be deleted. |
| **StartDate** | `CKA_START_DATE` | First day the object is valid. Tick the box, then pick a date. |
| **EndDate** | `CKA_END_DATE` | Last day the object is valid. Tick the box, then pick a date. |

!!! tip "Keep the key after the session closes"
    Tick **Token** and set it to `true`. If you do not, most tokens create a temporary session object that is deleted when you close the session.

## Example: an AES-256 encryption key

1. Choose `CKM_AES_KEY_GEN` and set **Key size** to `32`.
2. Open **Secret Key** and type a label such as `AES Key`.
3. Tick **Token**, **Private**, **Sensitive**, **Encrypt**, and **Decrypt**, all set to `true`.
4. Click **OK**. The message **GenerateKey execution successful** appears and the secret key list opens.

## If it does not work

| Error | What to check |
|---|---|
| `CKR_KEY_SIZE_RANGE` or `CKR_ATTRIBUTE_VALUE_INVALID` | Enter the size in bytes. AES-256 is `32`, not `256`. |
| `CKR_TEMPLATE_INCONSISTENT` | The attributes do not fit together, or the key has a fixed size. Try `0` as the key size for DES and DES3. |
| `CKR_MECHANISM_INVALID` | The token does not support this mechanism. |
| `CKR_USER_NOT_LOGGED_IN` | Log in as **User**. |

## Related pages

- [Encrypt](ENCRYPT_DLG_EN.md): encrypt with the new key
- [Wrap Key](WRAP_KEY_DLG_EN.md): export the key in encrypted form
- [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md): generate a public and private key
