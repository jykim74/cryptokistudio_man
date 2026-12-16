---
title: "CryptokiStudio Main Window and Menus"
description: "Learn the CryptokiStudio main window: load a PKCS #11 library, browse HSM slots, tokens, mechanisms and keys, and find every menu command and shortcut."
---

# CryptokiStudio Main Window

CryptokiStudio is a desktop tool for working with PKCS #11 (Cryptoki) libraries. The main window is where you load the library of your HSM, smart card, or software token, look at what is inside, and start every other task.

![CryptokiStudio main window showing the slot tree, the PKCS #11 mechanism table, and the Information and Log panel](../images/mainwindow.png)

## Parts of the window

| Area | What it shows |
|---|---|
| **Tree (left)** | The loaded library, its slots, and the items under each slot: **Token**, **Mechanism**, **Session**, and **Objects**. Under **Objects** you find **Certificate**, **PublicKey**, **PrivateKey**, **SecretKey**, and **Data**. |
| **Table (right)** | Details of the item you selected in the tree. In the picture, **Mechanism** is selected, so the table lists each mechanism with its ID, smallest and largest key size, and flags. |
| **Information and Log (bottom)** | The **Information** tab shows details of the selected table row. The **Log** tab shows messages from the program. The **Log** tab needs a license. |
| **Menus and toolbars (top)** | All commands. The toolbars hold buttons for the commands you use most. |

The title bar shows the edition (**Pro** with a valid license, **Lite** without one) and the path of the loaded library.

## Load a PKCS #11 library

1. Choose **File > Open...** and select the library file from your HSM or token vendor. You can also drag the file into the window. On Windows this is a `.dll` file, such as `softhsm2-x64.dll` in the picture.
2. Choose **Module > Initialize**, or press `Shift+I`. CryptokiStudio calls `C_Initialize`, reads the slots, and adds them to the tree.
3. Click a slot, then click **Token** or **Mechanism** to see what the token supports.
4. Open a session before you work with keys or data. See [Open Session](OPEN_SESSION_DLG_EN.md).
5. Log in if you need private objects. See [Login](LOGIN_DLG_EN.md).

Only one library can be loaded at a time. To use another one, choose **File > Unload** first.

!!! note
    The library must match the program. A 64-bit build of CryptokiStudio needs a 64-bit PKCS #11 library.

## Menus

On macOS, use `Command` where this guide says `Ctrl`.

### File

| Command | Shortcut | What it does |
|---|---|---|
| **New** | `Ctrl+N` | Opens another CryptokiStudio window. |
| **Open...** | `Ctrl+O` | Loads a PKCS #11 library. |
| **Unload** | | Finalizes and unloads the current library after you confirm. |
| **Show log tab** | `F2` | Shows the Information and Log panel. |
| **Recent Files** | | Lists up to 10 libraries you opened before. |
| **Quit** | | Closes the program. |

### View

This menu appears only with a valid license. Use it to choose which buttons the toolbars show. Hiding a button does not remove the command from its menu.

### Module

| Command | Shortcut | What it does |
|---|---|---|
| **Initialize** | `Shift+I` | Calls `C_Initialize` and lists the slots. |
| **Finalize** | `Shift+F` | Calls `C_Finalize`. |
| [Open Session](OPEN_SESSION_DLG_EN.md) | `Shift+O` | Opens a session on the selected slot. |
| [Close Session](CLOSE_SESSION_DLG_EN.md) | `Shift+C` | Closes the session of the selected slot. |
| [Close All Sessions](CLOSE_SESSION_DLG_EN.md) | `Shift+Q` | Closes all sessions of the selected slot. |
| [Login](LOGIN_DLG_EN.md) | `Shift+L` | Logs in as a user or Security Officer. |
| [Logout](LOGOUT_DLG_EN.md) | `Shift+T` | Logs out. |

### Objects

| Command | Shortcut | What it does |
|---|---|---|
| [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md) | `Ctrl+Alt+A` | Generates a public and private key on the token. |
| [Generate Key](GEN_KEY_DLG_EN.md) | `Ctrl+Alt+B` | Generates a secret key on the token. |
| **Create Data** | `Ctrl+Alt+C` | Creates a data object. |
| [Create RSA Public Key](CREATE_RSA_PUB_KEY_DLG_EN.md) | `Ctrl+Alt+D` | Stores an RSA public key. |
| [Create RSA Private Key](CREATE_RSA_PRI_KEY_DLG_EN.md) | `Ctrl+Alt+E` | Stores an RSA private key. |
| [Create ECDSA Public Key](CREATE_EC_PUB_KEY_DLG_EN.md) | `Ctrl+Alt+F` | Stores an elliptic curve public key. |
| [Create ECDSA Private Key](CREATE_EC_PRI_KEY_DLG_EN.md) | `Ctrl+Alt+G` | Stores an elliptic curve private key. |
| **Creating an EdDSA public key / private key** | `Ctrl+Alt+P` / `Ctrl+Alt+Q` | Stores an Ed25519 or Ed448 key. |
| [Creating a DSA public key](CREATE_DSA_PUB_KEY_DLG_EN.md) | | Stores a DSA public key. |
| [Creating a DSA private key](CREATE_DSA_PRI_KEY_DLG_EN.md) | | Stores a DSA private key. |
| [Creating a PQC public key](CREATE_PQC_PUB_KEY_DLG_EN.md) | | Stores a post-quantum public key. |
| [Creating a PQC private key](CREATE_PQC_PRI_KEY_DLG_EN.md) | | Stores a post-quantum private key. |
| **Create Key** | `Ctrl+Alt+J` | Stores a secret key from a known value. |
| **Destroy Object** | `Ctrl+Alt+K` | Deletes an object from the token. |
| **Edit Object** | `Ctrl+Alt+L` | Reads or changes one attribute of an object. |
| **Edit Attribute List** | `Ctrl+Alt+M` | Works with several attributes of an object at once. |
| **Copy Object** | `Ctrl+Alt+N` | Copies an object. |
| **Find Objects** | `Ctrl+Alt+O` | Searches for objects by attribute. |

### Cryptography

| Command | Shortcut | What it does |
|---|---|---|
| [Random](RAND_DLG_EN.md) | `Shift+R` | Generates random bytes. |
| [Digest](DIGEST_DLG_EN.md) | | Calculates a hash. |
| [Signature](SIGN_DLG_EN.md) | `Shift+S` | Signs data or a file. |
| [Verify](VERIFY_DLG_EN.md) | `Shift+V` | Checks a signature. |
| [Encrypt](ENCRYPT_DLG_EN.md) | `Shift+E` | Encrypts data or a file. |
| [Decrypt](DECRYPT_DLG_EN.md) | `Shift+D` | Decrypts data or a file. |
| [HSM Manager](HSM_MAN_DLG_EN.md) | | Lists and manages certificates and keys. |

### Import

| Command | Shortcut | What it does |
|---|---|---|
| [Import Certificate](IMPORT_CERT_DLG_EN.md) | | Stores an X.509 certificate on the token. |
| [Import PFX](IMPORT_PFX_DLG_EN.md) | `Ctrl+Shift+X` | Stores the certificate and keys of a PFX (PKCS #12) file. |
| [Import Private Key](IMPORT_PRI_KEY_DLG_EN.md) | `Ctrl+Shift+P` | Stores a private key from a file. |

### Tools

| Command | Shortcut | What it does |
|---|---|---|
| [Initialize Token](INIT_TOKEN_DLG_EN.md) | `Ctrl+Shift+I` | Erases a token and sets its label and SO PIN. |
| [Operation State](OPER_STATE_DLG_EN.md) | `Ctrl+Shift+O` | Saves or restores the state of a running operation. |
| [Set PIN](SET_PIN_DLG_EN.md) | `Ctrl+Shift+S` | Changes a PIN. |
| [Init PIN](INIT_PIN_DLG_EN.md) | `Ctrl+Shift+N` | Sets the first user PIN. |
| [Wrap Key](WRAP_KEY_DLG_EN.md) | `Ctrl+Shift+W` | Exports a key in encrypted form. |
| [Unwrap Key](UNWRAP_KEY_DLG_EN.md) | `Ctrl+Shift+U` | Imports a wrapped key. |
| [Derive Key](DERIVE_KEY_DLG_EN.md) | `Ctrl+Shift+D` | Derives a new key from an existing one. |
| [Type Name](TYPE_NAME_DLG_EN.md) | `Ctrl+Shift+T` | Looks up the name of a PKCS #11 code. |
| [Make CSR](MAKE_CSR_DLG_EN.md) | `Ctrl+Shift+R` | Creates a certificate signing request. |
| [CAVP](CAVP_DLG_EN.md) | | Runs CAVP and ACVP algorithm tests. |

### Help

| Command | Shortcut | What it does |
|---|---|---|
| **Clear Log** | `F9` | Empties the **Log** tab. Needs a license. |
| **Log** | `F10` | Pauses or resumes logging. Needs a license. |
| [Settings](SETTINGS_DLG_EN.md) | | Changes program settings. |
| [License Information](LCN_INFO_DLG_EN.md) | | Shows, requests, or updates your license. |
| **Manual** | | Opens this manual in your browser. |
| **Report a Bug or Issue**, **Q and A** | | Opens the project pages on GitHub. |
| **About CryptokiStudio** | `F1` | Shows the version. |

## Right-click menus

- **In the tree**, right-click an item to see commands for that type. For example, right-click a slot for session and login commands, or **PrivateKey** for **Sign**, **Decrypt**, and **MakeCSR**.
- **In the table**, right-click an object to see **View Object**, **Edit Attribute**, **Edit Attribute List**, **Delete Object**, and **Copy Object**. Certificates and keys add their own commands, such as **Export Certificate**, **Verify**, or **Sign**.

## What works without a license

Without a valid license you can still load a library, browse slots and objects, open and close sessions, log in, and generate keys. Commands that create keys from known values, edit, delete, sign, verify, encrypt, decrypt, import, wrap, or manage PINs are disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Related pages

- [Open Session](OPEN_SESSION_DLG_EN.md): the next step after you load a library
- [HSM Manager](HSM_MAN_DLG_EN.md): see all keys and certificates in one window
- [Settings](SETTINGS_DLG_EN.md): change the font, language, and log level
