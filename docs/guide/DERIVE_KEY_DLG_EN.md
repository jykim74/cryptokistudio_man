---
title: "Derive a Key with ECDH in PKCS #11"
description: "Derive a secret key from an existing key with C_DeriveKey in CryptokiStudio. Covers ECDH, Diffie-Hellman, hash and AES-based key derivation."
---

# Derive a Key

Key derivation creates a new key from a key you already have. The best-known example is ECDH: two people each combine their own private key with the other's public key, and both get the same secret. This dialog calls the PKCS #11 function `C_DeriveKey`.

![CryptokiStudio Derive Key dialog with CKM_ECDH1_DERIVE selected and fields for the KDF, public data, and shared data](../images/derive_key_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- The token holds a source key with **Derive** (`CKA_DERIVE`) set to `true`.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > Derive Key**, or press `Ctrl+Shift+D`.

If no slot is selected, the message **No slot selected** appears.

## General tab

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Label** / **Object** | The source key. Click **Select** to choose it and **View** to see its attributes. |
| **Method** | The derivation mechanism. The box beside it shows the mechanism code. |
| **Parameter Information** | The values the method needs. The names of the boxes change with the method. All values are in hex. |

### Methods and parameters

| Method | Source key | What to enter |
|---|---|---|
| `CKM_ECDH1_DERIVE` | EC private key | **EC_KDF_T**, **Public Data**, and **Shared Data**. See below. |
| `CKM_DH_PKCS_DERIVE` | DH private key | **Parameter**: the public value of the other person. |
| `CKM_AES_ECB_ENCRYPT_DATA`, `CKM_DES_ECB_ENCRYPT_DATA`, `CKM_DES3_ECB_ENCRYPT_DATA` | Secret key | **Parameter**: the data to encrypt. Use full blocks. |
| `CKM_AES_CBC_ENCRYPT_DATA` | AES key | **IV**: 16 bytes. **Data Param**: the data to encrypt. |
| `CKM_DES_CBC_ENCRYPT_DATA`, `CKM_DES3_CBC_ENCRYPT_DATA` | DES or DES3 key | **IV**: 8 bytes. **Data Param**: the data to encrypt. |
| `CKM_CONCATENATE_BASE_AND_DATA`, `CKM_CONCATENATE_DATA_AND_BASE` | Secret key | The data to join to the key. See the note below. |
| `CKM_CONCATENATE_BASE_AND_KEY` | Secret key | **Parameter**: the handle of the second key, in the binary form your library expects. |
| `CKM_SHA1_KEY_DERIVATION`, `CKM_SHA224_KEY_DERIVATION`, `CKM_SHA256_KEY_DERIVATION`, `CKM_SHA384_KEY_DERIVATION`, `CKM_SHA512_KEY_DERIVATION` | Secret key | Nothing. Leave **Parameter** empty. |

!!! note "CONCATENATE methods"
    For `CKM_CONCATENATE_BASE_AND_DATA` and `CKM_CONCATENATE_DATA_AND_BASE`, type the data in the first box, even though it is labeled **IV**. The **Data Param** box is not used.

### ECDH parameters

| Item | What to enter |
|---|---|
| **EC_KDF_T** | The key derivation function. `CKD_NULL` uses the ECDH result directly. The `CKD_SHA..._KDF` choices hash it first. |
| **Public Data** | The other person's public point in hex: `04`, then X, then Y. Some tokens want the DER form, which starts with `0441` for P-256. |
| **Shared Data** | Optional extra data for the hash. Leave it empty with `CKD_NULL`. |

Both sides must use the same curve and the same function.

## Key tab

Describe the key that will be created.

| Item | What it means |
|---|---|
| **Class** | `CKO_SECRET_KEY` for almost all cases. |
| **Type** | For example `CKK_AES` or `CKK_GENERIC_SECRET`. |
| **Key Size** | The length of the new key in **bytes**, for example `32` for AES-256. If it is empty or `0`, the size is not sent. |
| **Label** | A name that helps you find the key. |
| **ID** / **Use Random** | **Use Random** is ticked by default and gives the key a random 20-byte ID. |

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

!!! tip "Keep the key after the session closes"
    Tick **Token** and set it to `true`. If you do not, most tokens create a temporary session object that is deleted when you close the session.

## Example: an AES key from ECDH

1. On **General**, choose `CKM_ECDH1_DERIVE`.
2. Click **Select** and choose your EC private key.
3. Set **EC_KDF_T** to `CKD_NULL` and paste the other public point into **Public Data**.
4. On **Key**, choose `CKO_SECRET_KEY`, `CKK_AES`, and **Key Size** `32`.
5. Tick **Encrypt** and **Decrypt**, both set to `true`.
6. Click **OK**. The message **DeriveKey execution successful** appears with the new object handle.

To test it, let the other side derive a key in the same way. Data encrypted with one key must decrypt with the other.

## If it does not work

| Message or error | What to check |
|---|---|
| **Select a key** | No source key is selected. |
| `CKR_MECHANISM_PARAM_INVALID` | A parameter is missing or has the wrong format. Try the other form of **Public Data**. |
| `CKR_KEY_TYPE_INCONSISTENT` | The source key does not match the method. |
| `CKR_KEY_FUNCTION_NOT_PERMITTED` | The source key does not have **Derive** set to `true`. |
| `CKR_TEMPLATE_INCOMPLETE` or `CKR_KEY_SIZE_RANGE` | Set **Key Size** to a length the token can derive. |

## Related pages

- [Create ECDSA Private Key](CREATE_EC_PRI_KEY_DLG_EN.md): store an EC private key
- [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md): generate an EC or DH key pair
- [Encrypt](ENCRYPT_DLG_EN.md): use the derived key
