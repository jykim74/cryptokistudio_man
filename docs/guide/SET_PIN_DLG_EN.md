---
title: "How to Change a PKCS #11 Token PIN"
description: "Change the User or Security Officer PIN of a PKCS #11 token with C_SetPIN in CryptokiStudio. Step-by-step guide with fixes for common PIN errors."
---

# Change a Token PIN

Use this dialog to change a PIN when you know the current one. It calls the PKCS #11 function `C_SetPIN`.

![CryptokiStudio Set PIN dialog with the Old PIN, New PIN, and PIN Confirm fields](../images/set_pin_dlg.png)

## Which PIN is changed?

PKCS #11 decides this from your login state.

| Login state | PIN that changes |
|---|---|
| Logged in as **User** | The user PIN |
| Logged in as **SO** | The SO PIN |
| Not logged in | The user PIN |

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A read/write session is open on the slot (**CKF_RW_SESSION**). See [Open Session](OPEN_SESSION_DLG_EN.md).
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > Set PIN**, or press `Ctrl+Shift+S`.

If no slot is selected, the message **No slot selected** appears.

## Fields

| Item | What to enter |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Old PIN** | The PIN you use now. |
| **New PIN** | The PIN you want to use from now on. |
| **PIN Confirm** | The new PIN again. |

## Steps

1. Check **Slot Info** to make sure this is the right token.
2. Type the **Old PIN**.
3. Type the **New PIN** and repeat it in **PIN Confirm**.
4. Click **OK**. The message **SetPIN execution successful** appears.

!!! warning
    A wrong **Old PIN** counts as a failed attempt. Several wrong attempts can lock the PIN.

## If it does not work

| Message or error | What to check |
|---|---|
| **Please enter the current PIN** | **Old PIN** is empty. |
| **PINs do not match** | **New PIN** and **PIN Confirm** are different. |
| `CKR_PIN_INCORRECT` | The old PIN is wrong. |
| `CKR_PIN_LOCKED` | Too many wrong attempts. The SO can set a new user PIN with [Init PIN](INIT_PIN_DLG_EN.md). |
| `CKR_PIN_LEN_RANGE` | The new PIN is too short or too long. Select **Token** in the tree to see the allowed length. |
| `CKR_SESSION_READ_ONLY` | Open a read/write session. |

## Related pages

- [Init PIN](INIT_PIN_DLG_EN.md): reset a forgotten user PIN as SO
- [Login](LOGIN_DLG_EN.md): log in with the new PIN
