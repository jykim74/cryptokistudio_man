---
title: "Generate RSA, EC and PQC Key Pairs in an HSM"
description: "Generate RSA, ECDSA, EdDSA, DSA, DH, ML-DSA, ML-KEM and SLH-DSA key pairs inside an HSM or PKCS #11 token with C_GenerateKeyPair in CryptokiStudio."
---

# Generate a Key Pair on a PKCS #11 Token

This dialog asks the token to create a public key and a private key together with the PKCS #11 function `C_GenerateKeyPair`. The private key is created inside the token, which makes this safer than creating a key elsewhere and importing it.

![CryptokiStudio Generate Key Pair dialog with CKM_RSA_PKCS_KEY_PAIR_GEN selected and the DSA and DH parameter tabs](../images/gen_key_pair_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- The token supports the mechanism you want. Select **Mechanism** in the tree and look for **GenerateKeyPair** in the **Flags** column.

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Objects > Generate Key Pair**, or press `Ctrl+Alt+A`.

If no slot is selected, the message **No slot selected** appears.

## General tab

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Mechanism** | The type of key pair. The box beside it shows the mechanism code. |
| **Key Length**, **NamedCurve**, or **Parameter Set** | The size or strength of the key. The name and the choices change with the mechanism. |
| **DSA Parameter** / **DH Parameter** | Extra values needed only for DSA and DH. Disabled for other mechanisms. |

### Mechanisms and sizes

| Mechanism | Key type | Choices |
|---|---|---|
| `CKM_RSA_PKCS_KEY_PAIR_GEN` | RSA | 1024, 2048, 3072, 4096, 8192, 16384 bits |
| `CKM_ECDSA_KEY_PAIR_GEN` | Elliptic curve | Named curves such as `prime256v1`, `secp256k1`, `secp384r1`, `secp521r1` |
| `CKM_DSA_KEY_PAIR_GEN` | DSA | 1024, 2048, 3072 bits |
| `CKM_DH_PKCS_KEY_PAIR_GEN` | Diffie-Hellman | 1024, 2048, 3072, 4096 bits |
| `CKM_EC_EDWARDS_KEY_PAIR_GEN` | EdDSA | Ed25519, Ed448 |
| `CKM_ML_DSA_KEY_PAIR_GEN` | Post-quantum signature | ML-DSA-44, ML-DSA-65, ML-DSA-87 |
| `CKM_ML_KEM_KEY_PAIR_GEN` | Post-quantum key exchange | ML-KEM-512, ML-KEM-768, ML-KEM-1024 |
| `CKM_SLH_DSA_KEY_PAIR_GEN` | Post-quantum signature | SLH-DSA sets with SHA2 or SHAKE, 128, 192, or 256, `f` (fast) or `s` (small) |

For new RSA keys, use 2048 bits or more. The list may contain sizes your token does not support.

### DSA Parameter tab

Click **Gen Param** to fill in **Prime(P)**, **Subprime(Q)**, and **Generator(G)**, or paste your own hex values. **Clear** empties them.

### DH Parameter tab

| Item | What it does |
|---|---|
| **g** | The generator: `02` or `05`. |
| **p** | The prime number, in hex. |
| **Gen DH Param** | Creates a prime for the selected key length. Large sizes can take a long time. |
| **Import** / **Export** | Reads or saves the parameters as a file. |
| **Clear** | Empties the prime. |

## Private Key and Public Key tabs

Set the name and permissions of each key on its own tab.

| Item | What it means |
|---|---|
| **Label** | A name that helps you find the key. **Same Label** copies this label to the other key. The public key starts with the label `Public Label`. |
| **Subject** | Optional owner name. Choose **Text** to type a name such as `CN=Test,C=kr`, or **DER** to enter the encoded value in hex. |
| **ID** | The `CKA_ID` value in hex. It links the two keys and their certificate. |
| **Use SKI** | Ticked by default. Sets the ID from the public key after generation, so both keys get the same ID. Not available for DH. |
| **PubKeyInfo** / **Use SPKI** | Private key only. Stores the public key information with the private key. Tick **Use SPKI** to fill it automatically. |
| **Exponent** | Public key tab, RSA only. The public exponent in hex. The default `010001` equals 65537. |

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

    Do this on **both** the Private Key and the Public Key tab.

## Example: an RSA key pair for signing

1. On **General**, choose `CKM_RSA_PKCS_KEY_PAIR_GEN` and **Key Length** `2048`.
2. On **Private Key**, type a label and click **Same Label**.
3. Still on **Private Key**, tick **Token**, **Private**, **Sensitive**, and **Sign**, all set to `true`.
4. On **Public Key**, tick **Token** and **Verify**, both set to `true`.
5. Click **OK**. The message **GenerateKeyPair execution successful** appears and the private key list opens.

## If it does not work

| Message or error | What to check |
|---|---|
| `CKR_MECHANISM_INVALID` | The token does not support this mechanism. |
| `CKR_KEY_SIZE_RANGE` | The token does not support this key size. |
| `CKR_USER_NOT_LOGGED_IN` | Log in as **User**. |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |
| `CKR_TEMPLATE_INCONSISTENT` or `CKR_ATTRIBUTE_VALUE_INVALID` | The token does not accept one of the ticked attributes. Clear some and try again. |
| **failed to set SKI_SPKI** | The keys were created, but the token refused the ID change. Set the ID later, or clear **Use SKI** and type an ID yourself. |

## Related pages

- [Make CSR](MAKE_CSR_DLG_EN.md): request a certificate for the new key pair
- [Signature](SIGN_DLG_EN.md): sign with the private key
- [Generate Key](GEN_KEY_DLG_EN.md): generate a secret key instead
- [HSM Manager](HSM_MAN_DLG_EN.md): see the new keys
