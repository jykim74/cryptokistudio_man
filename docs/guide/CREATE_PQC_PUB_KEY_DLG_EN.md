---
title: "Create a Post-Quantum Public Key in PKCS #11"
description: "Store an ML-DSA, ML-KEM or SLH-DSA public key on a PKCS #11 token in CryptokiStudio. Choose the parameter set and enter or load the key value."
---

# Create a Post-Quantum (PQC) Public Key Object

Post-quantum cryptography (PQC) algorithms are designed to stay safe against attacks by quantum computers. Use this dialog to store a PQC public key on the token with the PKCS #11 function `C_CreateObject`.

![CryptokiStudio Create PQC Public Key dialog with the ML-DSA algorithm selected](../images/create_pqc_pub_key_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Objects > Creating a PQC public key**.

If no slot is selected, the message **No slot selected** appears.

## Choose the algorithm

Use the **Algorithm** list at the top right of the dialog. The **Parameter Set** list on the second tab changes with it.

| Algorithm | Standard | Used for | Parameter sets |
|---|---|---|---|
| **ML-DSA** | FIPS 204 | Signatures | ML-DSA-44, ML-DSA-65, ML-DSA-87 |
| **ML-KEM** | FIPS 203 | Key exchange | ML-KEM-512, ML-KEM-768, ML-KEM-1024 |
| **SLH-DSA** | FIPS 205 | Signatures | SHA2 or SHAKE, 128, 192, or 256, `f` (fast) or `s` (small signature) |

## General tab

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Label** | A name that helps you find the key. |
| **Subject** | Optional owner name. Choose **Text** to type a name such as `CN=Test,C=kr`, or **DER** to enter the encoded value in hex. |
| **ID** | The `CKA_ID` value in hex. Use the same ID for the public key, private key, and certificate that belong together. |
| **Use SKI** | Ticked by default. Calculates the ID from the key values you enter on the next tab, so you do not have to type one. |

## Public Key tab

There are three ways to fill in the key value.

| Method | What to do |
|---|---|
| **Create a new test key** | Choose a **Parameter Set** and click **Generate Key**. The key is made by CryptokiStudio, not by the token, and only its public part is used here. |
| **Read a key file** | Click **Find Key** and choose an unencrypted ML-DSA, ML-KEM, or SLH-DSA **private** key file. CryptokiStudio takes the public key from it and sets the algorithm and parameter set. |
| **Type the values** | Enter the hex values yourself. The small box beside each value shows its length in bytes. |

### Key values

| Field | PKCS #11 attribute | What to enter |
|---|---|---|
| **Parameter Set** | `CKA_PARAMETER_SET` | The security level of the key. It must match the key value. |
| **Key Value** | `CKA_VALUE` | The raw public key in hex. |

### Attributes

Each attribute has a check box and, except for the dates, a `true`/`false` list. Tick the box to send the attribute to the token with the value shown in the list. If you leave the box empty, CryptokiStudio does not send the attribute and the token uses its own default.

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

!!! tip "Keep the key after the session closes"
    Tick **Token** and set it to `true`. If you do not, most tokens create a temporary session object that is deleted when you close the session.

## Example: an ML-DSA key for checking signatures

1. Set **Algorithm** to **ML-DSA**.
2. On **General**, type a label and leave **Use SKI** ticked.
3. On **Public Key**, choose `ML-DSA-65` and click **Generate Key**, or paste your own key value.
4. Tick **Token** and **Verify**, both set to `true`.
5. Click **OK**. The message **PQC public key creation successful** appears with the new object handle.

## If it does not work

| Message or error | What to check |
|---|---|
| **This is not a supported PQC algorithm.** | The file holds another kind of key. |
| `CKR_MECHANISM_INVALID` or `CKR_ATTRIBUTE_VALUE_INVALID` | The token may not support this algorithm. Post-quantum keys were added in PKCS #11 version 3.2, so older libraries reject them. |
| `CKR_USER_NOT_LOGGED_IN` | Log in as **User**. |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |
| `CKR_TEMPLATE_INCOMPLETE` | A required key value is empty. |

## Related pages

- [Create PQC Private Key](CREATE_PQC_PRI_KEY_DLG_EN.md): store the matching private key
- [Verify](VERIFY_DLG_EN.md): check ML-DSA and SLH-DSA signatures
- [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md): generate both keys on the token
