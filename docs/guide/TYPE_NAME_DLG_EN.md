---
title: "PKCS #11 Error Code and CKM Name Lookup"
description: "Look up PKCS #11 codes in CryptokiStudio. Convert a decimal or hex number to its CKR error, CKM mechanism, CKA attribute, CKK or CKO name."
---

# Look Up PKCS #11 Names and Error Codes

PKCS #11 uses numbers for errors, mechanisms, attributes, and other types. Log files often show only the number. This dialog tells you the name. It works offline, and you do not need to load a library.

![CryptokiStudio Type Name dialog showing that error code 10 is CKR_CANT_LOCK](../images/type_name_dlg.png)

## Open the dialog

Choose **Tools > Type Name**, or press `Ctrl+Shift+T`. You need a valid license. See [License Information](LCN_INFO_DLG_EN.md).

## Choose the type

The same number means different things for different types, so choose the type first.

| Type | Names start with | Example |
|---|---|---|
| **ErrorCode** | `CKR_` | `0xA0` is `CKR_PIN_INCORRECT` |
| **KeyType** | `CKK_` | `0x1F` is `CKK_AES` |
| **Object** | `CKO_` | `3` is `CKO_PRIVATE_KEY` |
| **Attribute** | `CKA_` | `0x102` is `CKA_ID` |
| **Mechanism** | `CKM_` | `0x40` is `CKM_SHA256_RSA_PKCS` |

## Look up a number

1. Choose the type.
2. Type the number. The result appears as you type.

| You type | Read as |
|---|---|
| `160` | Decimal |
| `0xA0` | Hex. The `0x` at the start is required. |

The result has three parts: **Decimal**, **Hex**, and **Name**. **Clear** empties everything.

## If no result appears

- Start hex numbers with `0x`. Without it, `A0` is not read as a number.
- Check that you chose the right type.
- The number may be unknown. Vendors can define their own codes, which usually start at `0x80000000`.
- Names cannot be typed in. The search box accepts only numbers.

## Common PKCS #11 errors

| Decimal | Hex | Name | Meaning |
|---|---|---|---|
| 7 | `0x7` | `CKR_ARGUMENTS_BAD` | A value sent to the library is wrong. |
| 19 | `0x13` | `CKR_ATTRIBUTE_VALUE_INVALID` | An attribute has a value the token does not accept. |
| 84 | `0x54` | `CKR_FUNCTION_NOT_SUPPORTED` | The library does not have this function. |
| 104 | `0x68` | `CKR_KEY_FUNCTION_NOT_PERMITTED` | The key does not allow this use. |
| 112 | `0x70` | `CKR_MECHANISM_INVALID` | The token does not support the mechanism. |
| 160 | `0xA0` | `CKR_PIN_INCORRECT` | The PIN is wrong. |
| 164 | `0xA4` | `CKR_PIN_LOCKED` | The PIN is locked. |
| 179 | `0xB3` | `CKR_SESSION_HANDLE_INVALID` | No session is open, or it was closed. |
| 181 | `0xB5` | `CKR_SESSION_READ_ONLY` | A read/write session is needed. |
| 257 | `0x101` | `CKR_USER_NOT_LOGGED_IN` | Log in first. |

## Related pages

- [Login](LOGIN_DLG_EN.md): fix login errors
- [Open Session](OPEN_SESSION_DLG_EN.md): fix session errors
- [Main Window](MAINWINDOW_EN.md): see the mechanisms of your token
