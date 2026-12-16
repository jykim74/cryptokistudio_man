---
title: "Import a PFX or P12 File into an HSM"
description: "Import a PFX (PKCS #12) file into an HSM or PKCS #11 token with CryptokiStudio. Store the certificate, private key and public key in one step."
---

# Import a PFX (PKCS #12) File

A PFX file, also called a PKCS #12 or `.p12` file, holds a certificate and its private key, protected by a password. This dialog reads the file and creates three objects on the token: the certificate, the private key, and the public key.

![CryptokiStudio Import PFX dialog with the PFX path, the masked password, and tabs for certificate and key attributes](../images/import_pfx_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- You know the password of the PFX file.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Import > Import PFX**, or press `Ctrl+Shift+X`.

If no slot is selected, the message **No slot selected** appears.

## General tab

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **PFX Path** | The PFX file. Click **Find**, or drag the file into the dialog. |
| **Password** | The password of the file. It cannot be empty. |

RSA, ECDSA, DSA, EdDSA, ML-DSA, ML-KEM, and SLH-DSA keys are supported, if the token supports them too.

## Certificate, Private Key, and Public Key tabs

Each tab sets the name and attributes of one object.

| Item | What it means |
|---|---|
| **Label** | A name for the object. **Same Label** copies this label to the other two. |
| **ID** / **Use SKI** | Ticked by default on all tabs. Calculates the ID from the public key, so all three objects get the same ID. Leave it ticked. |
| **PubKeyInfo** / **Use SPKI** | Certificate and private key only. Stores the public key information with the object. |
| **Use certificate subject DN** | Ticked by default. Takes the subject name from the certificate. Clear it to type your own **Subject**. |

### Attributes

Each attribute has a check box and, except for the dates, a `true`/`false` list. Tick the box to send the attribute to the token with the value shown in the list. If you leave the box empty, CryptokiStudio does not send the attribute and the token uses its own default.

**Certificate**

| Check box | PKCS #11 attribute | What it does |
|---|---|---|
| **Token** | `CKA_TOKEN` | `true` stores the object on the token permanently. Otherwise it is a session object and disappears when the session closes. |
| **Private** | `CKA_PRIVATE` | `true` hides the object until a user logs in. |
| **Trusted** | `CKA_TRUSTED` | Marks the object as trusted. Many tokens accept this only from the Security Officer. |
| **Modifiable** | `CKA_MODIFIABLE` | `true` allows attributes to be changed later. |
| **Copyable** | `CKA_COPYABLE` | `true` allows the object to be copied. |
| **Destroyable** | `CKA_DESTROYABLE` | `true` allows the object to be deleted. |
| **StartDate** | `CKA_START_DATE` | First day the object is valid. Tick the box, then pick a date. |
| **EndDate** | `CKA_END_DATE` | Last day the object is valid. Tick the box, then pick a date. |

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

!!! tip "Keep the objects after the session closes"
    Tick **Token** and set it to `true`. If you do not, most tokens create a temporary session object that is deleted when you close the session.

    Do this on **all three** tabs: Certificate, Private Key, and Public Key.

## Example: import a signing certificate

1. On **General**, select the PFX file and type its password.
2. On **Certificate**, type a label, click **Same Label**, and tick **Token** = `true`.
3. On **Private Key**, tick **Token**, **Private**, **Sensitive**, and **Sign**, all set to `true`.
4. On **Public Key**, tick **Token** and **Verify**, both set to `true`.
5. Click **OK**. The message **PFX import successful** appears and the private key list opens.

!!! note "Other certificates in the file"
    Only the main certificate is imported. If the PFX file also holds CA certificates, save them as files and use [Import Certificate](IMPORT_CERT_DLG_EN.md).

!!! warning "Protect the PFX file"
    Importing does not delete the file. Anyone with the file and its password has your private key, so store it safely or delete it.

## If it does not work

| Message or error | What to check |
|---|---|
| **Enter a password** | The password box is empty. |
| **failed to decode PFX** | The password is wrong, or the file is not a PFX file. |
| `CKR_USER_NOT_LOGGED_IN` | Log in as **User**. |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |
| Only some objects were created | The objects are created in order: certificate, private key, public key. If one fails, the earlier ones stay on the token. Delete them in [HSM Manager](HSM_MAN_DLG_EN.md) before you try again. |

## Related pages

- [Import Certificate](IMPORT_CERT_DLG_EN.md): import only a certificate
- [Import Private Key](IMPORT_PRI_KEY_DLG_EN.md): import only a private key
- [Signature](SIGN_DLG_EN.md): sign with the imported key
