---
title: "HSM Manager: View and Manage HSM Keys"
description: "List, view, export and delete certificates, public keys, private keys and secret keys on an HSM or PKCS #11 token with the CryptokiStudio HSM Manager."
---

# HSM Manager: Manage Keys and Certificates

The HSM Manager shows the certificates and keys on a token in one window. You can look at them, export or delete them, and start a signature or encryption with the selected key. Other dialogs use the same window when you click **Select** to choose a key.

![CryptokiStudio HSM Manager window with the Certificate, Public Key, Private Key, and Secret Key tabs](../images/hsm_man_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the window

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Cryptography > HSM Manager**.

If no slot is selected, the message **No slot selected** appears.

The window has **[MODALESS]** in its title. This means you can leave it open and keep working in the main window.

## Tabs and buttons

| Tab | Columns | Buttons |
|---|---|---|
| **Certificate** | Label, Object, Subject DN | **Object View**, **View**, **Delete**, **Export**, **Delete certificate and key pair** |
| **Public Key** | Name, Algorithm, Object, ID | **Object View**, **View**, **Delete**, **Export**, **Verify**, **Encrypt** |
| **Private Key** | Name, Algorithm, Object, ID | **Object View**, **View**, **Delete**, **Export**, **Sign**, **Decrypt** |
| **Secret Key** | Name, Algorithm, Object, ID | **Object View**, **View**, **Delete**, **Sign**, **Verify**, **Encrypt**, **Decrypt** |

| Button | What it does |
|---|---|
| **View** | Shows the certificate or key values. You can also double-click a row. |
| **Object View** | Shows all PKCS #11 attributes of the object. |
| **Export** | Saves the certificate or key to a file. A private key can be exported only if the token lets its value be read. |
| **Delete** | Deletes the object after you confirm. |
| **Delete certificate and key pair** | Deletes the certificate and the public and private key with the same ID. |

Right-click a row to see the main commands for it.

!!! danger "Deleting cannot be undone"
    A deleted private or secret key is gone. Data encrypted with it cannot be decrypted again unless you have a backup.

## Filters

| Filter | What it does |
|---|---|
| **Usage** | Shows only keys that allow a certain use: **Sign**, **Verify**, **Encrypt**, **Decrypt**, **Wrap**, **Unwrap**, or **Derive**. **Any** shows all keys. Not used on the **Certificate** tab. |
| Key type list | On the key tabs, shows only one type, such as `CKK_RSA` or `CKK_AES`. For ML-DSA, ML-KEM, and SLH-DSA keys, choose **Any**. |
| **Check Key Pair** | On the **Certificate** tab, shows only certificates whose private and public keys are also on the token. |

## Choose a key for another dialog

When another dialog opens this window, the title is **Select Key**, only the matching tab is active, and the usage filter is already set. Select a row and click **OK**, or double-click the row.

## My key is not in the list

| Reason | What to do |
|---|---|
| You are not logged in | Private objects are hidden until you [log in](LOGIN_DLG_EN.md). |
| The key does not allow this use | Set **Usage** to **Any** to check. If the key appears, its usage attribute is missing. |
| The list is full | Only a limited number of objects is read, 10 by default. Raise **Max objects to find** in [Settings](SETTINGS_DLG_EN.md). |
| The object has no ID | Objects without a `CKA_ID` are not shown here. Find them in the main window and add an ID with **Edit Attribute**. |
| The session was closed | Session objects are deleted when the session closes. |

## Related pages

- [Signature](SIGN_DLG_EN.md): sign with a selected key
- [Encrypt](ENCRYPT_DLG_EN.md): encrypt with a selected key
- [Settings](SETTINGS_DLG_EN.md): show more than 10 objects
- [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md): create new keys
