---
title: "PKCS #11 Tool for HSMs and Smart Cards"
description: "CryptokiStudio is a graphical PKCS #11 tool to manage HSM keys and certificates, sign and encrypt data, and test tokens on Windows, macOS and Linux."
---

# CryptokiStudio Manual

CryptokiStudio is a desktop program for working with HSMs, smart cards, and software tokens through PKCS #11, also called Cryptoki. You can see what is on a token, manage keys and certificates, and run cryptographic operations without writing code.

![CryptokiStudio main window showing the slots of a SoftHSM token and its PKCS #11 mechanisms](images/mainwindow.png)

## What you can do

| Task | Start here |
|---|---|
| Look at slots, tokens, mechanisms, and objects | [Main Window](guide/MAINWINDOW_EN.md) |
| Generate RSA, EC, DSA, DH, and post-quantum key pairs | [Generate Key Pair](guide/GEN_KEYPAIR_DLG_EN.md) |
| Generate AES and other secret keys | [Generate Key](guide/GEN_KEY_DLG_EN.md) |
| Sign data and check signatures | [Signature](guide/SIGN_DLG_EN.md), [Verify](guide/VERIFY_DLG_EN.md) |
| Encrypt and decrypt text or files | [Encrypt](guide/ENCRYPT_DLG_EN.md), [Decrypt](guide/DECRYPT_DLG_EN.md) |
| Import certificates and keys | [Import Certificate](guide/IMPORT_CERT_DLG_EN.md), [Import PFX](guide/IMPORT_PFX_DLG_EN.md), [Import Private Key](guide/IMPORT_PRI_KEY_DLG_EN.md) |
| Request a certificate for a key on the token | [Make CSR](guide/MAKE_CSR_DLG_EN.md) |
| Back up or move a key in encrypted form | [Wrap Key](guide/WRAP_KEY_DLG_EN.md), [Unwrap Key](guide/UNWRAP_KEY_DLG_EN.md) |
| Prepare a token and manage its PINs | [Initialize Token](guide/INIT_TOKEN_DLG_EN.md), [Init PIN](guide/INIT_PIN_DLG_EN.md), [Set PIN](guide/SET_PIN_DLG_EN.md) |
| Test algorithms with CAVP and ACVP files | [CAVP](guide/CAVP_DLG_EN.md) |

## What you need

- A computer with Windows, macOS, or Linux.
- The PKCS #11 library of your HSM, smart card, or token. The vendor provides this file.
- The user PIN, if you want to work with private keys.

No hardware? You can learn and test with a software token such as [SoftHSM](https://www.opendnssec.org/softhsm/). The pictures in this manual use SoftHSM.

## Get started in five steps

1. Choose **File > Open...** and select your PKCS #11 library.
2. Choose **Module > Initialize**. The slots appear in the tree on the left.
3. Select a slot and [open a session](guide/OPEN_SESSION_DLG_EN.md).
4. [Log in](guide/LOGIN_DLG_EN.md) with your user PIN.
5. Click **Objects** in the tree to see your keys and certificates, or open the [HSM Manager](guide/HSM_MAN_DLG_EN.md).

!!! tip "Using a new token?"
    A new token must be prepared first. [Initialize the token](guide/INIT_TOKEN_DLG_EN.md), then log in as Security Officer and [set the user PIN](guide/INIT_PIN_DLG_EN.md).

## PKCS #11 words you will see

| Word | Meaning |
|---|---|
| **Library** (module) | The file from the vendor that lets programs talk to the device. |
| **Slot** | A place where a token can be, such as a card reader. |
| **Token** | The device, or the part of it, that stores keys. |
| **Session** | The connection between the program and a token. |
| **Object** | Something stored on the token: a certificate, key, or data. |
| **Attribute** | A property of an object, such as its label or whether it can sign. |
| **Mechanism** | An algorithm and how it is used, such as `CKM_AES_CBC_PAD`. |

To find the name of an error number or mechanism code, use [Type Name](guide/TYPE_NAME_DLG_EN.md).

## Lite and Pro

CryptokiStudio runs as **Lite** without a license. You can browse tokens, log in, and generate keys. A license turns it into **Pro**, which adds signing, encryption, imports, key wrapping, and more. See the [full comparison](guide/LCN_INFO_DLG_EN.md#what-needs-a-license).

What works also depends on your token. CryptokiStudio can use only the functions that the token and its library support.

## Get help

- [Report a bug or issue](https://github.com/jykim74/CryptokiStudio/issues/new)
- [Ask a question](https://github.com/jykim74/CryptokiStudio/discussions)
