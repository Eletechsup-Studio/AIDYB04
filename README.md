# eletechsup AIDYB04 | 4-channel programmable relay controller

Use the **16 built-in modes** with the onboard buttons, or upload a custom Arduino sketch through USB-C. The board has four switch inputs, four changeover relays and a four-digit display.

**Board package 1.0.0** · Boot V0.3l (lowercase L) · 32 KiB application space · Windows 11 · USB HID

| I want to… | Start here |
| --- | --- |
| Use the board without programming | [MultiRelay16 manual (PDF)](AIDYB04_MultiRelay16_User_Manual_EN.pdf) |
| Program the board | [Install using Boards Manager](#install-on-windows) or [download the Windows package](https://github.com/Eletechsup-Studio/AIDYB04/releases/download/v1.0.0/AIDYB04_Arduino_1.0.0_Precompiled.zip) |
| Find an example | [72 example sketches](Examples_EN.md) |
| Write a sketch with AI | [AI quick start](AI_QuickStart.md) · [API reference](AIDYB04_API_REFERENCE.md) · [Prompt](AIDYB04_AI_PROMPT.txt) |
| Restore the 16 modes or reset settings | [Recovery and troubleshooting](RECOVERY.md) |

## First test without programming

Disconnect power and leave all relay contacts unloaded. Connect a normally open button between IN1 and input GND. Leave all inputs open and apply 12 V DC to VIN (+) and power GND (−). The board accepts 8–25 V DC. USB alone is insufficient for normal input and relay operation.

With the factory defaults, relay 1 follows the button. An active input at power-up can energize its relay immediately. For a timed pulse, choose P06. Choose P07 if each press should restart the timer. P15 and P16 use all four outputs and are selected on CH01.

## Install on Windows

Install Arduino IDE 2 and Python 3 with the Windows py launcher. In Command Prompt, run:

```bat
py -3 -m pip install hidapi
py -3 -c "import hid; print('HID OK')"
```

Choose **one** installation method.

### Boards Manager (recommended)

1. In **File → Preferences → Additional Boards Manager URLs**, add this line:

   ```text
   https://raw.githubusercontent.com/Eletechsup-Studio/AIDYB04/main/package_eletechsup_aidyb04_index.json
   ```

2. Open **Boards Manager**, search for **Eletechsup AIDYB04** and install **1.0.0**. The IDE downloads the board archive automatically.

### Manual installation

Download [AIDYB04_Arduino_1.0.0_Precompiled.zip](https://github.com/Eletechsup-Studio/AIDYB04/releases/download/v1.0.0/AIDYB04_Arduino_1.0.0_Precompiled.zip) and extract it completely. If ARM GCC is missing, install Arduino SAMD Boards from Boards Manager first. Check the sketchbook location in Preferences, close the IDE and run **INSTALL.bat** with that location. Restart the IDE. This installs the board definition on your PC.

## Upload a sketch

1. Select **Eletechsup AIDYB04 (USB V1.0.0)** and **Tools → USB transfer → Fast 32-bit (Recommended)**. No COM port is required.
2. Open **File → Examples → AidyExamples → E01_Hello**. Click **Verify** to compile without changing the board.
3. **Upload replaces the current application.** Save your source and note your settings. Disconnect loads, main power, USB and any debugger. Click **Upload**.
4. At **Waiting**, hold **SET** while connecting a USB data cable. Release SET at **USb**. Watch **P000 → P100** and wait for **PASS** on the board before unplugging.
5. Leave all power disconnected for five seconds. Reconnect without pressing any buttons. E01_Hello displays **A04** and leaves all relays off.

To return to factory operation, follow [Restore MultiRelay16](RECOVERY.md). The Factory10 example is a different application.

## Release files

[Version 1.0.0](https://github.com/Eletechsup-Studio/AIDYB04/releases/tag/v1.0.0) includes two ZIP files. GitHub's automatic source archives contain repository documentation and the package index.

| File | Purpose |
| --- | --- |
| AIDYB04-1.0.0.zip | Boards Manager installation |
| AIDYB04_Arduino_1.0.0_Precompiled.zip | Windows manual installation and F01 recovery |

The runtime is a precompiled ARM static library. Keep the library, headers and linker script from the same version together. All 72 example sketches, including MultiRelay16, are editable.
