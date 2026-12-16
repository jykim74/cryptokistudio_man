---
title: "Import a Certificate into an HSM (PKCS #11)"
description: "Import an X.509 certificate file into an HSM, smart card or PKCS #11 token with CryptokiStudio, and link it to its private key with a matching ID."
---

# Import a Certificate

Use this dialog to store an X.509 certificate on the token. Most programs find a private key through its certificate, so the two must have the same ID.

![CryptokiStudio Import Certificate dialog with the certificate path, label, ID, and attribute check boxes](../images/import_cert_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You have a certificate file in PEM or DER format.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Import > Import certificate**.

If no slot is selected, the message **No slot selected** appears.

## Fields

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Certificate Path** | The certificate file. Click **Find**, or drag the file into the dialog. |
| **Label** | A name that helps you find the certificate. |
| **ID** | The `CKA_ID` value in hex. |
| **Use SKI** | Ticked by default. Calculates the ID from the public key in the certificate. |
| **PubKeyInfo** / **Use SPKI** | Optional public key information (`CKA_PUBLIC_KEY_INFO`). Tick **Use SPKI** to take it from the certificate. It works only while **Use SKI** is also ticked. |
| **Use certificate subject DN** | Ticked by default. Takes the subject name from the certificate. |
| **Subject** | Used only when the box above is not ticked. Choose **Text** to type a name, or **DER** to enter the encoded value in hex. |

### Attributes

Each attribute has a check box and, except for the dates, a `true`/`false` list. Tick the box to send the attribute to the token with the value shown in the list. If you leave the box empty, CryptokiStudio does not send the attribute and the token uses its own default.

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

!!! tip "Keep the certificate after the session closes"
    Tick **Token** and set it to `true`. If you do not, most tokens create a temporary session object that is deleted when you close the session.

## Steps

1. Click **Find** and select the certificate file.
2. Type a **Label**.
3. Leave **Use SKI** and **Use certificate subject DN** ticked.
4. Tick **Token** and set it to `true`.
5. Click **OK**. The message **CreateObject execution successful** appears and the certificate list opens.

## Link the certificate to its private key

If you created the key pair in CryptokiStudio with **Use SKI** ticked, the key and the certificate get the same ID automatically. If the key has another ID, clear **Use SKI** and type the ID of the private key.

To check the link, open [HSM Manager](HSM_MAN_DLG_EN.md) and tick **Check Key Pair** on the **Certificate** tab. Your certificate appears only if both keys with the same ID are on the token.

## If it does not work

| Message or error | What to check |
|---|---|
| **Select a certificate file.** | The path is empty. |
| **failed to read certificate** | The file is missing or is not a certificate. For `.pfx` and `.p12` files, use [Import PFX](IMPORT_PFX_DLG_EN.md). |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |
| `CKR_USER_NOT_LOGGED_IN` | Log in as **User**. |
| `CKR_ATTRIBUTE_VALUE_INVALID` or `CKR_ATTRIBUTE_READ_ONLY` | The token does not accept a ticked attribute. Try without **Trusted** first. |

## Related pages

- [Import PFX](IMPORT_PFX_DLG_EN.md): import a certificate together with its key
- [Make CSR](MAKE_CSR_DLG_EN.md): request a certificate for a key on the token
- [HSM Manager](HSM_MAN_DLG_EN.md): view and export certificates
