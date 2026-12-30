# AIDYB04 recovery and troubleshooting

**Uploaded a different sketch?** Restore MultiRelay16 below. **Still running F01 and only need the defaults?** Skip to [Reset settings](#reset-settings).

## Restore MultiRelay16

Save your sketch and record any settings first. Disconnect loads, external inputs, the debugger and all power. Connect only one board during upload.

- **Arduino IDE:** Open **File → Examples → AidyExamples → MultiRelay16**. Verify, then click Upload. Do not use Factory10.
- **Windows without Arduino IDE:** [Download the precompiled Windows ZIP](https://github.com/Eletechsup-Studio/AIDYB04/releases/download/v1.0.0/AIDYB04_Arduino_1.0.0_Precompiled.zip). Extract the entire archive. Run **RESTORE_F01.bat** beside **MultiRelay16.bin** and the **hardware** folder. Python 3 with the py launcher is required. The script may download hidapi. INSTALL.bat only installs the board definition.

When the uploader is waiting, hold SET and connect USB. Release SET at **USb**. Wait for **PASS**. Disconnect all power for five seconds, then apply main DC power without pressing any buttons. Look for **F01**. Existing settings may remain. Check them before reconnecting loads.

## Reset settings

1. With F01 running, disconnect loads, release all inputs and wake the display.
2. From the overview or **StoP**, hold **SET + OK** for about five seconds. Release both at **rSt**.
3. Press **OK** within ten seconds to confirm. To cancel, press SET or let the prompt expire.
4. After **donE**, the board remains at **StoP**. With all inputs open, hold UP for two seconds to resume at **0000**. Each relay now follows its input.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Waiting | Use a USB data cable. Remove all power first, then hold SET while plugging in USB. |
| No COM port | The uploader uses USB HID. Select the board and transfer mode instead. |
| US08 | The final check failed. Re-enter download mode and repeat the full upload. |
| No input response | Use the main DC supply. Check input GND and the running application. |
| Display goes dark | F01 sleeps after 60 seconds without a keypress. Press once to wake it. |
| Duplicate board entries | Check for simultaneous manual and Boards Manager installations. |

Upload logs are saved under `%LOCALAPPDATA%\AIDYB04`. When reporting a problem, include the board package version, the display code and the last uploader message. Remove personal paths before sharing logs publicly.

[Back to the setup guide](README.md)
