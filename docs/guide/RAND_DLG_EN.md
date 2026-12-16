---
title: "Generate Random Numbers with an HSM"
description: "Generate random bytes with an HSM or PKCS #11 token in CryptokiStudio. Use C_GenerateRandom and C_SeedRandom and read the result in hex."
---

# Generate Random Data

HSMs and smart cards have their own random number generator. This dialog asks the token for random bytes with the PKCS #11 function `C_GenerateRandom`. You can use the result as test data, an initialization vector (IV), or a nonce.

![CryptokiStudio Random dialog with an 8-byte seed and 16 bytes of generated random data in hex](../images/rand_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Cryptography > Random**, or press `Shift+R`.

If no slot is selected, the message **No slot selected** appears.

## Get random bytes

1. Enter the number of bytes in **Random Length**. The default is `16`.
2. Click **Generate Random**.
3. Copy the hex value from the lower box. The small box beside **Random Length** shows how many bytes you received.

Click **Generate Random** again for a new value. **Clear Random** empties the result.

## Add a seed (optional)

A seed adds extra input to the token's random number generator with `C_SeedRandom`. You do not need this for normal use.

| Item | What it means |
|---|---|
| **Seed Type** | How to read your seed: **Hex**, **String**, or **Base64**. |
| **Seed box** | The seed value. The small box beside **Seed Type** shows its length in bytes. |
| **Set Seed** | Sends the seed to the token. |
| **Clear Seed** | Empties the seed box. |

Setting the same seed twice does not normally give the same random bytes, because the token mixes the seed with its own random data.

## If it does not work

| Message or error | What to check |
|---|---|
| **Please enter a length** | **Random Length** is empty. |
| `CKR_RANDOM_SEED_NOT_SUPPORTED` | The token does not accept seeds. You can still generate random bytes. |
| `CKR_RANDOM_NO_RNG` | The token has no random number generator. |
| `CKR_SESSION_HANDLE_INVALID` | Open a session first. |

## Related pages

- [Encrypt](ENCRYPT_DLG_EN.md): use random bytes as an IV
- [Generate Key](GEN_KEY_DLG_EN.md): generate a secret key on the token
- [Open Session](OPEN_SESSION_DLG_EN.md): open a session
