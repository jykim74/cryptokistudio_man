---
title: "How to Set the First User PIN (C_InitPIN)"
description: "Set or reset the user PIN of a PKCS #11 token as Security Officer with C_InitPIN in CryptokiStudio. Includes the required login steps and error fixes."
---

# Set the User PIN as Security Officer

The Security Officer (SO) uses this dialog to give a token its first user PIN, or to set a new one when the user has forgotten the old one. It calls the PKCS #11 function `C_InitPIN`.

![CryptokiStudio Init PIN dialog with the PIN and Confirm PIN fields](../images/init_pin_dlg.png)

## Init PIN or Set PIN?

| Dialog | Who uses it | Needs the old PIN? |
|---|---|---|
| **Init PIN** (this page) | The SO, to set the user PIN | No |
| [Set PIN](SET_PIN_DLG_EN.md) | The person who owns the PIN | Yes |

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **SO**. See [Login](LOGIN_DLG_EN.md).
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > Init PIN**, or press `Ctrl+Shift+N`.

If no slot is selected, the message **No slot selected** appears.

## Fields

| Item | What to enter |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **PIN** | The new user PIN. The characters are hidden. |
| **Confirm PIN** | The same PIN again. |

## Steps

1. Check that **Slot Info** shows `Login:Y` and that you logged in as **SO**.
2. Type the new user PIN in both boxes.
3. Click **OK**. The message **InitPIN execution successful** appears.
4. [Log out](LOGOUT_DLG_EN.md), then log in as **User** with the new PIN to test it.

## If it does not work

| Message or error | What to check |
|---|---|
| **Enter a PIN** or **Confirm the PIN** | One of the boxes is empty. |
| **PINs do not match** | Type the same PIN in both boxes. |
| `CKR_USER_NOT_LOGGED_IN` | You are not logged in as **SO**. |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |
| `CKR_PIN_LEN_RANGE` | The PIN is too short or too long. Select **Token** in the tree to see the allowed length. |
| `CKR_PIN_INVALID` | The PIN has characters the token does not accept. |

This dialog shows errors as decimal numbers. Use [Type Name](TYPE_NAME_DLG_EN.md) to find the name.

## Related pages

- [Initialize Token](INIT_TOKEN_DLG_EN.md): prepare a new token
- [Login](LOGIN_DLG_EN.md): log in as SO or User
- [Set PIN](SET_PIN_DLG_EN.md): change a PIN you know
