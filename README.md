# Eletechsup AIDYB04

Arduino board package 1.0.0 for the AIDYB04 relay controller with the V0.3l bootloader. Application space is 32 KiB. The Windows uploader uses USB HID and Python 3 with the py launcher.

## Install on Windows

1. Install Python 3 with the launcher. In Command Prompt run `py -3 -m pip install hidapi`.
2. In Arduino IDE 2, add this URL under Preferences > Additional Boards Manager URLs.

   https://raw.githubusercontent.com/Eletechsup-Studio/AIDYB04/main/package_eletechsup_aidyb04_index.json

3. In Boards Manager search for **Eletechsup AIDYB04** and install 1.0.0. Select **Eletechsup AIDYB04 (USB V1.0.0)** and **Fast 32-bit (Recommended)**. Use one installation method at a time. For manual installation use the Windows package on the Releases page and follow README_EN.txt.
4. Open File > Examples > AidyExamples > E01_Hello and click Verify. This step does not alter the device.

## Upload or restore

Uploading replaces the installed sketch. Save your sketch and settings first. Disconnect loads, main power, USB and any debugger. Click Upload. At Waiting, hold SET while connecting USB. Release SET when the display reads USb. Wait for the board to show PASS before disconnecting. Power off completely for five seconds, then reconnect power without holding any keys. E01_Hello displays A04.

To restore F01, upload the MultiRelay16 example or run RESTORE_F01.bat from the Windows package. Previous settings may survive. Verify the configuration before connecting loads. By default each active input energizes the corresponding relay on startup.

## Resources

- [MultiRelay16 user manual](AIDYB04_MultiRelay16_User_Manual_EN.pdf)
- [72 examples](Examples_EN.md)
- [AI programming](AI_QuickStart.md)
- [API reference](AIDYB04_API_REFERENCE.md)
- [AI prompt](AIDYB04_AI_PROMPT.txt)

The runtime is distributed as a precompiled ARM static library. Keep the headers, linker script and library from the same version together. The 72 example sketches, including MultiRelay16, are editable.
