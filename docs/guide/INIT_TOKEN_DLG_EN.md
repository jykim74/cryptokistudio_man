---
title: "How to Initialize a PKCS #11 Token"
description: "Initialize a PKCS #11 token with C_InitToken in CryptokiStudio. Set the token label and SO PIN, and learn what is erased before you begin."
---

# Initialize a PKCS #11 Token

Use this dialog to prepare a new token or to reset one you no longer need. It sets the token label and the Security Officer (SO) PIN with the PKCS #11 function `C_InitToken`.

![CryptokiStudio Initialize Token dialog with the token label, PIN, and PIN Confirm fields](../images/init_token_dlg.png)

!!! danger "This erases the token"
    Initializing a token deletes the keys, certificates, and data on it that can be deleted. You cannot undo this. CryptokiStudio does not ask you to confirm after you click **OK**, so check the slot first.

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- No session is open on the token. Close them with [Close All Sessions](CLOSE_SESSION_DLG_EN.md).
- For a token that was initialized before, you know its current SO PIN.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > Initialize Token**, or press `Ctrl+Shift+I`.

If no slot is selected, the message **No slot selected** appears.

You can also right-click **Token** in the tree and choose **InitializeToken**.

## Fields

| Item | What to enter |
|---|---|
| **Slot Info** | The slot you are working with, its session number, and whether you are logged in (`Login:Y` or `Login:N`). Read-only. |
| **Token Label** | A name for the token. PKCS #11 allows up to 32 bytes. |
| **PIN** | The SO PIN. For a new token this becomes the SO PIN. For a token that is already initialized, enter the current SO PIN. |
| **PIN Confirm** | The same PIN again. |

## Steps

1. Read **Slot Info** carefully and make sure it is the token you want to erase.
2. Type a **Token Label**.
3. Type the SO PIN in **PIN** and **PIN Confirm**.
4. Click **OK**. The dialog closes when the token accepts the request.

## Next steps

A freshly initialized token has no user PIN. To make it ready for daily use:

1. [Open a read/write session](OPEN_SESSION_DLG_EN.md).
2. [Log in](LOGIN_DLG_EN.md) as **SO**.
3. Set the user PIN with [Init PIN](INIT_PIN_DLG_EN.md).
4. [Log out](LOGOUT_DLG_EN.md), then log in as **User**.

Some libraries move an initialized token to a new slot ID. If the tree does not show your token, choose **Module > Finalize** and then **Module > Initialize**.

## If it does not work

| Message or error | What to check |
|---|---|
| **Please enter a label** | The token label is empty. |
| **PINs do not match** | Type the same PIN in both boxes. |
| `CKR_SESSION_EXISTS` | A session is still open. Close all sessions. |
| `CKR_PIN_INCORRECT` | The token is already initialized and the SO PIN is wrong. |
| `CKR_PIN_LEN_RANGE` | The PIN is too short or too long for this token. |

This dialog shows errors as decimal numbers. Use [Type Name](TYPE_NAME_DLG_EN.md) to find the name.

## Related pages

- [Init PIN](INIT_PIN_DLG_EN.md): set the user PIN next
- [Set PIN](SET_PIN_DLG_EN.md): change a PIN later
- [Type Name](TYPE_NAME_DLG_EN.md): turn an error number into a name
