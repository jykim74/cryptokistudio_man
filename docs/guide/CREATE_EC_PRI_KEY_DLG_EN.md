---
title: "Create an ECDSA Private Key in PKCS #11"
description: "Store an elliptic curve private key on an HSM or PKCS #11 token in CryptokiStudio. Set the curve and key value by hand, from a file, or as a test key."
---

# Create an ECDSA Private Key Object

Use this dialog to store a known elliptic curve (EC) private key on the token. You can use the key for ECDSA signatures or for ECDH key agreement. It calls the PKCS #11 function `C_CreateObject`.

![CryptokiStudio dialog for creating an ECDSA private key object](../images/create_ec_pri_key_dlg.png)

!!! warning "The key value is visible"
    The private key is shown in plain text in this dialog. For real keys, [generate the key pair on the token](GEN_KEYPAIR_DLG_EN.md) instead, so that the private key never leaves it. Use this dialog mainly for tests and known test keys.

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Objects > Create ECDSA Private Key**, or press `Ctrl+Alt+G`.

If no slot is selected, the message **No slot selected** appears.

## General tab

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Label** | A name that helps you find the key. |
| **Subject** | Optional owner name. Choose **Text** to type a name such as `CN=Test,C=kr`, or **DER** to enter the encoded value in hex. |
| **ID** | The `CKA_ID` value in hex. Use the same ID for the public key, private key, and certificate that belong together. |
| **Use SKI** | Ticked by default. Calculates the ID from the key values you enter on the next tab, so you do not have to type one. |
| **PubKeyInfo** | Optional. The public key information (`CKA_PUBLIC_KEY_INFO`) in hex. |
| **Use SPKI** | Calculates **PubKeyInfo** from the private key. It works only while **Use SKI** is also ticked. |

## Private Key tab

There are three ways to fill in the key value.

| Method | What to do |
|---|---|
| **Create a new test key** | Choose a **Named Curve** (default `prime256v1`) and click **Generate Key**. The key is made by CryptokiStudio, not by the token. |
| **Read a key file** | Click **Find Key** and choose an unencrypted ECDSA private key file. For an encrypted file, use [Import Private Key](IMPORT_PRI_KEY_DLG_EN.md). |
| **Type the values** | Enter the hex values yourself. The small box beside each value shows its length in bytes. |

### Key values

| Field | PKCS #11 attribute | What to enter |
|---|---|---|
| **EC Params** | `CKA_EC_PARAMS` | The curve, as an encoded object identifier in hex. For example, `06082A8648CE3D030107` is `prime256v1` (NIST P-256). |
| **Key value** | `CKA_VALUE` | The private number *d*, in hex. For P-256 it is 32 bytes long. |

### Attributes

Each attribute has a check box and, except for the dates, a `true`/`false` list. Tick the box to send the attribute to the token with the value shown in the list. If you leave the box empty, CryptokiStudio does not send the attribute and the token uses its own default.

| Check box | PKCS #11 attribute | What it does |
|---|---|---|
| **Token** | `CKA_TOKEN` | `true` stores the object on the token permanently. Otherwise it is a session object and disappears when the session closes. |
| **Private** | `CKA_PRIVATE` | `true` hides the object until a user logs in. |
| **Sensitive** | `CKA_SENSITIVE` | `true` stops the key value from being read in plain text. |
| **Extractable** | `CKA_EXTRACTABLE` | `true` allows the key to leave the token, for example by wrapping. |
| **Sign** | `CKA_SIGN` | Allows the key to sign data. |
| **SignRecover** | `CKA_SIGN_RECOVER` | Allows signatures from which the data can be recovered. |
| **Decrypt** | `CKA_DECRYPT` | Allows the key to decrypt data. |
| **Unwrap** | `CKA_UNWRAP` | Allows the key to unwrap (decrypt) other keys. |
| **Derive** | `CKA_DERIVE` | Allows other keys to be derived from this key. |
| **Modifiable** | `CKA_MODIFIABLE` | `true` allows attributes to be changed later. |
| **Copyable** | `CKA_COPYABLE` | `true` allows the object to be copied. |
| **Destroyable** | `CKA_DESTROYABLE` | `true` allows the object to be deleted. |
| **StartDate** | `CKA_START_DATE` | First day the object is valid. Tick the box, then pick a date. |
| **EndDate** | `CKA_END_DATE` | Last day the object is valid. Tick the box, then pick a date. |

!!! tip "Keep the key after the session closes"
    Tick **Token** and set it to `true`. If you do not, most tokens create a temporary session object that is deleted when you close the session.

## Example: store a test key for ECDSA signing

1. On **General**, type a label and leave **Use SKI** ticked.
2. On **Private Key**, choose `prime256v1` and click **Generate Key**.
3. Tick **Token**, **Private**, **Sensitive**, and **Sign**, all set to `true`. Tick **Derive** too if you want to use the key for ECDH.
4. Click **OK**. The message **EC private key creation successful** appears with the new object handle.

## EdDSA keys

For Ed25519 and Ed448 keys, choose **Objects > Creating an EdDSA private key** instead. It opens the same dialog with **ED25519** and **ED448** in the **Named Curve** list.

## If it does not work

| Message or error | What to check |
|---|---|
| **failed to get key value** | The file is not an ECDSA private key, or it is encrypted. |
| `CKR_CURVE_NOT_SUPPORTED` or `CKR_DOMAIN_PARAMS_INVALID` | The token does not support this curve. |
| `CKR_USER_NOT_LOGGED_IN` | Log in as **User**. |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |
| `CKR_ATTRIBUTE_VALUE_INVALID` | A key value is missing or wrong, or the token does not accept one of the ticked attributes. |
| `CKR_TEMPLATE_INCOMPLETE` | A required key value is empty. |

## Related pages

- [Import Private Key](IMPORT_PRI_KEY_DLG_EN.md): the easier way to store a key from a file
- [Create ECDSA Public Key](CREATE_EC_PUB_KEY_DLG_EN.md): store the matching public key
- [Signature](SIGN_DLG_EN.md): sign with this key
- [Derive Key](DERIVE_KEY_DLG_EN.md): use the key for ECDH
