---
title: "Import a Private Key into an HSM (PKCS #11)"
description: "Import an RSA, ECDSA, EdDSA, DSA or post-quantum private key file into an HSM or PKCS #11 token with CryptokiStudio, including encrypted key files."
---

# Import a Private Key

Use this dialog to store a private key from a file on the token. It can also create the matching public key. You do not need to know the type of the key, because CryptokiStudio detects it.

![CryptokiStudio Import Private Key dialog with Encrypted Private Key ticked, a file path, and a masked password](../images/import_pri_key_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- You have a private key file in PEM or DER format, and its password if it is encrypted.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Import > Import Private Key**, or press `Ctrl+Shift+P`.

If no slot is selected, the message **No slot selected** appears.

## General tab

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Also save the public key derived from the private key** | Creates the public key as well. Ticking it turns on the **Public Key** tab. |
| **Encrypted Private Key** | Tick this if the file is protected by a password. |
| **Path** | The key file. Click **Find**, or drag the file into the dialog. |
| **Password** | The password of an encrypted file. |

RSA, ECDSA, DSA, EdDSA, ML-DSA, ML-KEM, and SLH-DSA keys are supported, if the token supports them too.

## Private Key and Public Key tabs

| Item | What it means |
|---|---|
| **Label** | A name for the key. **Same Label** copies this label to the other key. |
| **Subject** | Optional owner name. Choose **Text** to type a name such as `CN=Test,C=kr`, or **DER** to enter the encoded value in hex. |
| **ID** / **Use SKI** | Ticked by default. Calculates the ID from the public key, so both keys get the same ID. |
| **PubKeyInfo** / **Use SPKI** | Private key only. Stores the public key information with the private key. |

### Attributes

Each attribute has a check box and, except for the dates, a `true`/`false` list. Tick the box to send the attribute to the token with the value shown in the list. If you leave the box empty, CryptokiStudio does not send the attribute and the token uses its own default.

**Private key**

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

**Public key**

| Check box | PKCS #11 attribute | What it does |
|---|---|---|
| **Token** | `CKA_TOKEN` | `true` stores the object on the token permanently. Otherwise it is a session object and disappears when the session closes. |
| **Private** | `CKA_PRIVATE` | `true` hides the object until a user logs in. |
| **Encrypt** | `CKA_ENCRYPT` | Allows the key to encrypt data. |
| **Verify** | `CKA_VERIFY` | Allows the key to verify signatures. |
| **VerifyRecover** | `CKA_VERIFY_RECOVER` | Allows the key to verify a signature and recover the data from it. |
| **Wrap** | `CKA_WRAP` | Allows the key to wrap (encrypt) other keys. |
| **Derive** | `CKA_DERIVE` | Allows other keys to be derived from this key. |
| **Trusted** | `CKA_TRUSTED` | Marks the object as trusted. Many tokens accept this only from the Security Officer. |
| **Modifiable** | `CKA_MODIFIABLE` | `true` allows attributes to be changed later. |
| **Copyable** | `CKA_COPYABLE` | `true` allows the object to be copied. |
| **Destroyable** | `CKA_DESTROYABLE` | `true` allows the object to be deleted. |
| **StartDate** | `CKA_START_DATE` | First day the object is valid. Tick the box, then pick a date. |
| **EndDate** | `CKA_END_DATE` | Last day the object is valid. Tick the box, then pick a date. |

!!! tip "Keep the keys after the session closes"
    Tick **Token** and set it to `true`. If you do not, most tokens create a temporary session object that is deleted when you close the session.

## Example: import an encrypted signing key

1. On **General**, tick **Encrypted Private Key** and **Also save the public key derived from the private key**.
2. Select the key file and type its password.
3. On **Private Key**, type a label and click **Same Label**. Tick **Token**, **Private**, **Sensitive**, and **Sign**, all set to `true`.
4. On **Public Key**, tick **Token** and **Verify**, both set to `true`.
5. Click **OK**. The message **Private key import successful** appears and the private key list opens.

!!! warning "Protect the key file"
    Importing does not delete the file. Store it safely or delete it. For the best protection, [generate the key pair on the token](GEN_KEYPAIR_DLG_EN.md) instead.

## If it does not work

| Message or error | What to check |
|---|---|
| **failed to read private key** | The file is missing or is not a key file. |
| **failed to decrypt private key** | The password is wrong, or the file is not encrypted. |
| **failed to get key information.** | The file is not a supported private key, or it is encrypted and **Encrypted Private Key** is not ticked. The same message also appears when the token rejects the key, so check the log. |
| `CKR_USER_NOT_LOGGED_IN` | Log in as **User**. |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |

## Related pages

- [Import PFX](IMPORT_PFX_DLG_EN.md): import a key together with its certificate
- [Import Certificate](IMPORT_CERT_DLG_EN.md): add the certificate for this key
- [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md): generate a key on the token
