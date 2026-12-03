<img width="2485" height="231" alt="LTO6 Tape Drive" src="https://github.com/user-attachments/assets/482db900-2f5d-4055-ae2f-65be8c75e78f" />

<img width="2485" height="231" alt="LTO7 Tape Drive" src="https://github.com/user-attachments/assets/62314fc4-70a9-4ce9-8e29-14e0eddfcaff" />

R4 adds visible revision **R4** and build date **2026-12-02** to the application
line in boot, `ver` and configuration reports. Compact fields show **`R04.261202`** on all three OEMs: `R04` is project
revision 4 and `261202` is the build date in YYMMDD form.

# IBM-ULT3582-TL---DELL-POWERVAULT-132T---ADIC-SCALAR-24 : LTO4–8 R4 M8
Modified Firmware for IBM ULT3582-TL - DELL POWERVAULT 132T - ADIC SCALAR 24 to accept LTO4 LTO5 LTO6 LTO7 & LTO8 tape drives from IBM, the firmware also supports Type M formats in the Inventory and Barcode Logic. ensure the dip switches are set identically to the original drive as well as the Blue J8 LDI connector being reconnected to the drive.

FC ID Jumper (Black loop) needs to be plugged into Connector J39 (left most plug on rear of drive) for all drives above LTO4, this is taken from original LTO1 or LTO2 drive, dip switch settings on drive must be: 1,3,7 ON 2,4,5,6,8 OFF

R3 permits `M8` barcodes only on an exactly identified TD8, for already
initialized M8 tapes. It does not initialize blank M8-labelled tapes at this point.
Moving a tape directly into the drive and initializing from inside ITDT is possible however.
*planning to add type m initialization in the drive maint. menu in the future.*

## Install the library firmware

1. Extract the ZIP and open PowerShell in the directory.
2. Stop backup jobs, unload the drives and allow the library to become idle.
3. Connect the **library controller RS-232 port** to the Windows host. This is
   separate from the RMU serial port beside Ethernet.
4. Close any terminal program using that COM port. The commands below use
   **COM1**; replace `-C1` with your port number, such as `-C3` for COM3.
5. Run the command for your library below. The downloader uses 19200 baud.
   Wait for **`main passed`** and the automatic restart. Keep power applied
   until programming and restart finish.

### IBM 3582-L23 — 314B.GY001

```powershell
.\tools\dls24.exe -C1 -F .\firmware\library\ibm\3582-LTO-314B-LTO4-8-R4-M8-EXPERIMENTAL.lif
```

### Dell PowerVault 132T LTO — 314D.GY001

```powershell
.\dls24.exe -C1 -F .\firmware\library\dell\PV132T-LTO-314D-LTO4-8-R4-M8-EXPERIMENTAL.lif
```

### ADIC / Quantum Scalar 24 LTO — 314A.GY001

```powershell
.\tools\dls24.exe -C1 -F .\firmware\library\adic\SC24-LTO-314A-LTO4-8-R4-M8-EXPERIMENTAL.lif
```

## Update the IBM RMU

**The included RMU firmware is for the IBM 3582 only. Do not install it on a
Dell or ADIC RMU.** The RMU update is separate from the library update.

### Through the RMU website

1. Log in to the IBM RMU and close open virtual-console windows.
2. Open **Firmware → RMU Firmware** and upload:

   ```text
   firmware/rmu/ibm/IBM-RMU-210C-ConsoleFix4c-EXPERIMENTAL.lif
   ```

3. Wait for programming and the RMU restart to finish.
4. Reload the website with cached content bypassed. Open the diagnostic console
   and confirm **ConsoleFix4c: Ready**. The base RMU revision remains
   **210C.00002**.

### Through the RMU RS-232 port

Use the **RMU serial port beside Ethernet**, a straight-through serial cable,
and **38400 baud, 8N1, no flow control**. Interrupt boot when prompted.

For the boot monitor offering `X`, `V`, `Z` and `@`:

1. Select **X** and send the following IMG using **XMODEM, 128-byte packets**:

   ```text
   firmware/rmu/ibm/IBM-RMU-210C-ConsoleFix4c-EXPERIMENTAL.img
   ```

2. Select **V** to verify the received image. Continue only if verification succeeds.
3. Select **Z** to program flash and wait for completion.
4. Select **@** to restart the RMU.

Use the **LIF for the website** and the **IMG for RMU serial loading**.
Do not send either RMU file through `dls24.exe`.

## Tested drives and firmware

Testing was performed in the **IBM 3582-L23** with IBM **full-height Fibre Channel** drives.

| Drive model | Part numbers (PN) | Drive firmware | Test result |
|---|---|---|---|
| IBM ULT3580-TD4 — LTO4 | 95P4516 / 95P5192 | C7QH | Initialization, host load/unload, backup and restore successful |
| IBM ULT3580-TD5 — LTO5 | 46X1362 / 46X2550 | H976 | Initialization, host load/unload, backup and restore successful |
| IBM ULT3580-TD6 — LTO6 | 35P1970 / 39U3420 | H4T0 | Initialization, host load/unload, backup and restore successful |
| IBM ULT3580-TD6 — LTO6 | 35P1970 / 39U3420 | KAJ8 | Initialization, host load/unload, backup and restore successful |
| IBM ULT3580-TD7 — LTO7 | 38L7172 / 38L7444 | S2T4 | Dump identity verified; R3 startup, load/unload and backup/restore pending |
| IBM ULT3580-TD8 — LTO8 | 00VJ550 / 02XV407 | S2T4 | Dump identity verified; R3 startup, load/unload and backup/restore pending |
