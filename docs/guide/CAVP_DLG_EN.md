---
title: "Run CAVP and ACVP Tests on an HSM"
description: "Test the algorithms of an HSM or PKCS #11 library with CAVP request files, ACVP JSON files and Monte Carlo tests in CryptokiStudio."
---

# Run CAVP and ACVP Algorithm Tests

The Cryptographic Algorithm Validation Program (CAVP) checks whether an algorithm is implemented correctly. A test lab sends request files, and the product under test calculates the answers. This dialog runs those tests on your token and writes the response files.

![CryptokiStudio CAVP dialog on the Monte Carlo Test tab with the AES and hash test fields](../images/cavp_dlg.png)

## Before you start

- A PKCS #11 library is loaded and initialized. See [Main Window](MAINWINDOW_EN.md).
- A session is open on the slot. See [Open Session](OPEN_SESSION_DLG_EN.md).
- You are logged in as **User** if the token requires it. See [Login](LOGIN_DLG_EN.md).
- The token allows keys with known values to be created, because most tests need this.
- CryptokiStudio has a valid license. Without one, this command is disabled. See [License Information](LCN_INFO_DLG_EN.md).

!!! warning "Use a test token"
    The tests create keys on the token. Do not run them on a token with real keys.

## Open the dialog

1. In the tree on the left of the main window, select the slot or any item below it.
2. Choose **Tools > CAVP**.

If no slot is selected, the message **No slot selected** appears.

## Set the result folder first

Click **Find** beside **Response Path** and choose a folder. All result files are written there, and the folder is remembered for next time.

## Monte Carlo Test tab

Use this tab for a single Monte Carlo test (MCT), where the same operation is repeated many times. All values are in hex.

### Symmetric

| Item | What it means |
|---|---|
| **Algorithm** | AES |
| **Mode** | ECB, CBC, CTR, CFB, or OFB |
| **Direction** | **Encrypt** or **Decrypt** |
| **Key** | The start key |
| **IV** | The start IV. Not used for ECB. |
| **PT** | The start plain text, for **Encrypt** |
| **CT** | The start encrypted text, for **Decrypt** |
| **Count** | The number of the current round |
| **Last Key**, **Last IV**, **Last PT**, **Last CT** | The final values |

### Hash

| Item | What it means |
|---|---|
| **Algorithm** | SHA-1, SHA2-224, SHA2-256, SHA2-384, or SHA2-512 |
| **mctVersion** | **Standard** or **Alternate**, as given in your test file |
| **Seed** | The start value |
| **First MD**, **Last MD** | The first and last digest |

Enter the start values and click **Run**. **Clear** empties the boxes.

## CAVP tab

Use this tab for text request files.

1. Find the row for your algorithm and set its options.
2. Click **Find** and select the request file.
3. Click **Run**. A message shows the path of the response file. It has the same name as the request file and ends in `.rsp`.

| Row | Options |
|---|---|
| **Symmetric** | Mode (ECB, CBC, CTR, CFB, OFB) and type: **KAT** (known answer), **MCT** (Monte Carlo), **MMT** (multi-block) |
| **AE** | Mode (GCM, CCM) and type: **AE** (encrypt) or **AD** (decrypt) |
| **Hash** | Algorithm and type: **Short**, **Long**, or **Monte** |
| **MAC** | Hash algorithm for HMAC |
| **ECC** | **ECDSA** with KPG, PKV, SGT, or SVT, or **ECDH** with KAKAT, PKV, or KPG. Also the curve (**Param**) and the hash. |
| **RSA** | **RSAES** with DET, ENT, or KGT, or **RSAPSS** with KPG, SGT, or SVT. Also the public exponent **E** and the hash. |

| Short name | Meaning |
|---|---|
| **KPG**, **KGT** | Generate key pairs |
| **PKV** | Check public keys |
| **SGT** | Generate signatures |
| **SVT** | Verify signatures |
| **KAKAT** | Key agreement, known answer test |
| **ENT** / **DET** | Encrypt / decrypt |

The hash list is active only for **SGT** and **SVT**. For the RSA type **DET**, also select the private key file in **DET RSA PrivateKey Path**.

If you run a test again, new results are added to the end of the existing `.rsp` file. Move or rename the old file first.

## ACVP tab

ACVP is the newer, automated version of CAVP. It uses JSON files.

### ACVP Request Response

| Item | What it means |
|---|---|
| **Request JSON** | The ACVP request file |
| **SetTgId** | Runs only the test group with this number |
| **SetTcId** | Runs only the test case with this number |
| **SkipLDT** | Skips some test groups. In version 1.0.0, these are the groups with the test type `MCT`. |
| **Run** | Runs the tests |

The result is saved in the folder `acvp_rsp` inside your response path. The file name has the date and time, for example `request_2026_12_16_101500.json`.

| Supported | Algorithms |
|---|---|
| Hash | SHA-1, SHA2-224, SHA2-256, SHA2-384, SHA2-512 |
| Block cipher | AES with ECB, CBC, CFB128, OFB, CTR, CCM, GCM, KW, and KWP |
| MAC | HMAC with SHA-1 and SHA-2, AES-GMAC, CMAC-AES |
| Signature | RSA, ECDSA |
| Key derivation | KAS-ECC, kdf-components, PBKDF |

Your token must support the algorithm too. Other algorithms show the message **Invalid Algorithm**.

### ACVP Hash LDT

A large data test (LDT) hashes a very long message by repeating a short one.

1. Choose the **Hash**.
2. Enter the total length in bits in **Full Length Bits**, as a decimal number.
3. Enter the repeated part in **Content**, in hex.
4. Click **Run**. The progress bar shows how much is done, and the digest appears in **MD**.

Several gigabytes of data can take a long time.

## If it does not work

| Message | What to check |
|---|---|
| **Select a request file** | No request file is selected. |
| No response file appears | Set **Response Path** to a folder where you can write files. |
| **SYM execution failed** or a similar message | The token does not support the algorithm or does not allow keys with known values. Check the **Log** tab. |
| **Enter a tgId value** / **Enter a tcId value** | Type a number, or clear the check box. |

## Related pages

- [Digest](DIGEST_DLG_EN.md): calculate a single hash
- [Encrypt](ENCRYPT_DLG_EN.md): test one encryption
- [Settings](SETTINGS_DLG_EN.md): use only the mechanisms your token supports
