---
title: "Create an ECDSA Public Key in PKCS #11"
description: "Store an elliptic curve public key on an HSM or PKCS #11 token in CryptokiStudio. Set EC Params and EC Points by hand or from a key file."
---

# Create an ECDSA Public Key Object

Use this dialog when you already have an elliptic curve (EC) public key and want to store it on the token, usually to verify ECDSA signatures. It calls the PKCS #11 function `C_CreateObject`.

![CryptokiStudio dialog for creating an ECDSA public key object](../images/create_ec_pub_key_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Objects > Create ECDSA Public Key**, or press `Ctrl+Alt+F`.

If no slot is selected, the message **No slot selected** appears.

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
| **Create a new test key** | Choose a **Named Curve** (default `prime256v1`) and click **Generate Key**. The key is made by CryptokiStudio, not by the token, and only its public part is used here. |
| **Read a key file** | Click **Find Key** and choose an ECDSA public or private key file. Only the public values are filled in. |
| **Type the values** | Enter the hex values yourself. The small box beside each value shows its length in bytes. |

### Key values

| Field | PKCS #11 attribute | What to enter |
|---|---|---|
| **EC Params** | `CKA_EC_PARAMS` | The curve, as an encoded object identifier in hex. For example, `06082A8648CE3D030107` is `prime256v1` (NIST P-256). |
| **EC Points** | `CKA_EC_POINT` | The public point in hex: `04`, then the X value, then the Y value. |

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

## Example: a key for checking ECDSA signatures

1. On **General**, type a label and leave **Use SKI** ticked.
2. On **Public Key**, click **Find Key** and select your public key file.
3. Tick **Token** and **Verify**, both set to `true`.
4. Click **OK**. The message **EC public key creation successful** appears with the new object handle.

!!! note "Format of EC Points"
    The PKCS #11 standard describes `CKA_EC_POINT` as a DER-encoded octet string. CryptokiStudio fills in the plain point that starts with `04`. If your token rejects it, put the DER header in front. For a P-256 key, that is `0441` followed by the point.

## EdDSA keys

For Ed25519 and Ed448 keys, choose **Objects > Creating an EdDSA public key** instead. It opens the same dialog with **ED25519** and **ED448** in the **Named Curve** list.

## If it does not work

| Message or error | What to check |
|---|---|
| **failed to get key value** | The file is not an ECDSA key, or it is encrypted. |
| `CKR_CURVE_NOT_SUPPORTED` or `CKR_DOMAIN_PARAMS_INVALID` | The token does not support this curve. |
| `CKR_USER_NOT_LOGGED_IN` | Log in as **User**. |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |
| `CKR_ATTRIBUTE_VALUE_INVALID` | A key value is missing or wrong, or the token does not accept one of the ticked attributes. |
| `CKR_TEMPLATE_INCOMPLETE` | A required key value is empty. |

## Related pages

- [Create ECDSA Private Key](CREATE_EC_PRI_KEY_DLG_EN.md): store the matching private key
- [Verify](VERIFY_DLG_EN.md): check ECDSA signatures
- [Generate Key Pair](GEN_KEYPAIR_DLG_EN.md): generate both keys on the token
