\# Secure Boot Black Screen After Certificate Mismatch



\*\*Type:\*\* Troubleshooting ticket (real issue on my own PC)

\*\*Tools:\*\* MSI BIOS, PowerShell, System Information, Microsoft Secure Boot Recovery

\*\*Environment:\*\* Windows 11 desktop, UEFI



\## Overview



My desktop went to a black screen every time I enabled Secure Boot, and it only started again after I turned Secure Boot back off. I traced the problem to a certificate mismatch. The Windows boot manager was signed with Microsoft's 2023 certificate, but my BIOS only trusted the 2011 certificates. I added the missing certificate with Microsoft's recovery tool and confirmed that Secure Boot works.



\## Lab Environment



| Component | Details |

|---|---|

| PC | MSI Trident X 9SD |

| CPU / GPU | Intel i7-9700K / NVIDIA RTX 2070 |

| BIOS | EB926IMS v9.10 |

| OS | Windows 11 |

| Boot mode | UEFI |



\## 1. Confirming the Problem



I opened System Information with `msinfo32` and confirmed that BIOS Mode was UEFI and Secure Boot State was Off. UEFI mode is required for Secure Boot, so this ruled out a Legacy Windows install.



\## 2. Checking Encryption First



Before changing any firmware settings, I checked BitLocker, because Secure Boot changes can trigger a recovery key prompt on an encrypted drive.



```powershell

manage-bde -status C:

```



The drive was fully decrypted, so there was no lockout risk.



\## 3. Ruling Out BIOS Settings



I checked the boot settings in the BIOS. Boot mode was already set to UEFI, and no USB drive was plugged in.



!\[MSI BIOS boot page showing boot mode set to UEFI and a USB device first in the boot order](screenshots/bios-boot-mode.jpg)



A USB device was listed first in the boot order, so I moved the Windows drive to the top. This did not affect the problem, but it is the correct order for this PC.



I then checked the Secure Boot keys. They were all present and listed as factory keys, so nothing had been deleted.



!\[MSI BIOS Key Management page showing factory Secure Boot keys](screenshots/bios-key-management.jpg)



\## 4. Finding the Cause



I checked whether the BIOS trusted the 2023 Windows certificate.



```powershell

\[System.Text.Encoding]::ASCII.GetString((Get-SecureBootUEFI db).bytes) -match 'Windows UEFI CA 2023'

```



This returned `False`. I then mounted the EFI partition and checked which certificate had signed the Windows boot manager.



```powershell

mountvol S: /S

\[System.Security.Cryptography.X509Certificates.X509Certificate]::CreateFromSignedFile('S:\\EFI\\Microsoft\\Boot\\bootmgfw.efi').Issuer

mountvol S: /D

```



The issuer was `Windows UEFI CA 2023`. Secure Boot only runs boot files signed by a certificate the BIOS trusts, so it was blocking Windows from starting.



\## 5. Applying the Fix



I formatted a USB drive as FAT32 and copied `SecureBootRecovery.efi` from `C:\\Windows\\Boot\\EFI` to `EFI\\BOOT` on the drive. I renamed the copy to `bootx64.efi`, which is the default file name UEFI looks for on removable drives.



!\[USB drive showing bootx64.efi inside the EFI BOOT folder](screenshots/usb-recovery-file.png)



I booted from the USB drive through Windows Advanced Startup with Secure Boot still off. The tool added the 2023 certificate and restarted the PC.



!\[Microsoft Secure Boot Recovery reporting the certificate database was successfully updated](screenshots/secure-boot-recovery-success.jpg)



\## 6. Verifying the Fix



Back in Windows, I ran the certificate check again.



```powershell

\[System.Text.Encoding]::ASCII.GetString((Get-SecureBootUEFI db).bytes) -match 'Windows UEFI CA 2023'

```



!\[PowerShell returning True for the Windows UEFI CA 2023 certificate check](screenshots/certificate-check-true.png)



It returned `True`. I enabled Secure Boot in the BIOS, and Windows started normally. System Information showed Secure Boot State as On.



!\[System Information showing Secure Boot State On](screenshots/secure-boot-on.png)



\## Key Takeaways



\- Secure Boot checks the signature on the boot file against certificates stored in the BIOS. If they do not match, the PC does not start Windows.

\- A black screen does not always mean a hardware problem.

\- Checking encryption before changing firmware settings avoids a recovery key lockout.

\- Restoring factory keys would not have helped, because the factory set did not include the 2023 certificate. Resetting them now would bring the problem back.

\- I checked the fix in two ways: the certificate was present, and Secure Boot stayed on after a restart.



\## Skills Demonstrated



Troubleshooting · Windows 11 · UEFI/BIOS · Secure Boot · PowerShell · Certificates · Documentation



\## Disclaimer



I performed this work on my own computer. Changing firmware settings can prevent a PC from starting, so back up important data and check for encryption first.

