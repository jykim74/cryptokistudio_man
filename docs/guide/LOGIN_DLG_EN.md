---
title: "How to Log In to a PKCS #11 Token"
description: "Log in to an HSM or smart card token with C_Login in CryptokiStudio. Choose User or Security Officer, enter the PIN, and solve common login errors."
---

# Log In to a PKCS #11 Token

Many tokens hide private keys and other private objects until you log in. This dialog sends your PIN to the token with the PKCS #11 function `C_Login`.

![CryptokiStudio Login dialog with the User role selected and a masked PIN](../images/login_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- You know the PIN for the role you want to use.

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Module > Login**, or press `Shift+L`.

If no slot is selected, the message **No slot selected** appears.

## Fields

| Item | What it means |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **PIN** (list) | The role to log in as: **User** (selected by default) or **SO**, the Security Officer. |
| **PIN** (text box) | The PIN for that role. The characters are hidden as you type. |

### Which role do I need?

| Role | Use it to |
|---|---|
| **User** | See private objects, generate keys, sign, decrypt, and do everyday work. |
| **SO** | Set the user PIN with [Init PIN](INIT_PIN_DLG_EN.md) and do other administration tasks. The SO normally cannot see the user's private objects. |

## Steps

1. Choose **User** or **SO**.
2. Type the PIN.
3. Click **Login**, or press `Enter`.

When it works, the message **Login succeeded** appears and **Slot Info** shows `Login:Y`. If it fails, the PIN box is cleared so that you can try again.

!!! warning "Wrong PINs can lock the token"
    Most tokens count wrong attempts and lock the PIN after a few. If you are not sure about the PIN, stop and check it first.

## If it does not work

| Message or error | What to check |
|---|---|
| **Open a session first** | Open a session on this slot. |
| **Enter a PIN** | The PIN box is empty. |
| `CKR_PIN_INCORRECT` | The PIN is wrong, or you chose the wrong role. |
| `CKR_PIN_LOCKED` | Too many wrong attempts. The SO may need to set a new user PIN. |
| `CKR_USER_ALREADY_LOGGED_IN` | You are already logged in. |
| `CKR_USER_ANOTHER_ALREADY_LOGGED_IN` | Another role is logged in. Log out first. |
| `CKR_USER_PIN_NOT_INITIALIZED` | The user PIN has not been set. See [Init PIN](INIT_PIN_DLG_EN.md). |
| `CKR_SESSION_READ_ONLY_EXISTS` | The SO cannot log in while a read-only session is open. Close it and open a read/write session. |

## Related pages

- [Logout](LOGOUT_DLG_EN.md): end the login
- [Set PIN](SET_PIN_DLG_EN.md): change your PIN
- [Init PIN](INIT_PIN_DLG_EN.md): set the first user PIN as SO
