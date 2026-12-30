# AIDYB04 1.0.0 | 72 examples

Open File > Examples > AidyExamples. Use Verify before Upload. Disconnect loads first. Uploading replaces the current application. Use the main DC supply for input and relay tests. Flash-writing sketches can replace previously saved settings.

| Sketch | Try it |
|---|---|
| AIDYB04_AI_Template | Start here for AI edits. IN1 requests a 2 s Y1 pulse. Hold OK to stop. |
| Counter | Expect 3001 followed by a running counter. Use this for a basic upload check. |
| E01_Hello | Expect A04 on the display. Replace the short string to try another label. |
| E02_Blink | Watch the system LED change every 500 ms. Edit the tick interval for a different rate. |
| E03_Seconds | The four digits count elapsed seconds. The display wraps every 10000 seconds. |
| E04_Read_Inputs | Close IN1 and IN3 to input GND. Their bit weights add up to 5. |
| E05_Read_Keys | Press each key separately. SET, UP, DOWN and OK have weights 1, 2, 4 and 8. |
| E06_Diagnostics | Read the first stored error. Hold SET after startup to view reset flags in hex. |
| E07_Manual_Relay | Tap UP to energize Y1 and DOWN to release it. OK overrides both. |
| E08_Toggle | Tap UP twice to turn Y2 on and back off. Hold OK to force outputs off. |
| E09_Output_Mask | Tap UP for mask 5 (Y1 and Y3). Try mask 10 for Y2 and Y4. |
| E10_All_Outputs | Tap UP to energize all four relays together. Hold OK to turn them off. |
| E11_Maximum_On | Tap UP. The 3000 ms maximum on-time limits Y1 even without a second press. |
| E12_Minimum_Off | Tap UP for a 500 ms Y1 pulse. Observe the minimum 2000 ms off interval. |
| E13_Input_Edges | Close and release IN1. The display changes on each debounced edge. |
| E14_Input_Duration | Hold IN2 active. The value is time in tenths of a second, modulo 10000. |
| E15_Input_Count | Pulse IN1 and tap OK to clear the count. Only the last four digits are shown. |
| E16_Input_Filter | Compare the 100 ms filter on IN1 with the 5 ms filter on IN2. |
| E17_Interrupt_Count | View IN1 or hold UP for IN2. Raw interrupts bypass debounce. Switch bounce can add counts. |
| E18_Count_Target | Each fifth IN1 edge requests a 1 s pulse on Y1. Adjust the threshold and pulse length separately. |
| E19_Pulse | Trigger IN1 to start a 2 s Y1 pulse. The remaining time is shown in tenths of a second. |
| E20_Delayed_On | Trigger IN1 and wait 3 s for Y1 to turn on. Hold OK to cancel or release. |
| E21_Delayed_Off | Tap UP to turn on Y1, then trigger IN1 to schedule release after 3 s. |
| E22_Delayed_Pulse | Trigger IN1. After a 1 s delay, Y1 turns on for 2 s. |
| E23_Restart_Timer | Trigger IN1 twice less than 5 s apart. The second edge restarts the full interval. |
| E24_Extend_Timer | Each IN1 edge adds another 2 s to the Y1 pulse. Compare with E23. |
| E25_Finite_Cycle | Tap UP for ten cycles of 1 s on and 2 s off. Hold OK to stop. |
| E26_Infinite_Cycle | Tap UP for continuous cycling, 2 s on and 1 s off. Hold OK to stop. |
| E27_Off_First | Tap UP to run three cycles beginning with the off phase. The final true selects off-first. |
| E28_Minute_Cycle | Tap UP for three cycles of 1 min on and 2 min off. Use SECOND for a shorter test. |
| E29_Pause_Cycle | Tap UP to start, DOWN to pause, SET to resume and OK to cancel the cycle. |
| E30_Parallel_Cycles | Tap UP to start two different cycles together. Each channel runs five rounds. |
| E31_Pair | Trigger IN1 then IN2 to switch the interlocked pair. Y3 and Y4 remain independent. |
| E32_Two_Pairs | Switch between Y1 and Y2 or Y3 and Y4. Each pair has a 500 ms changeover delay. |
| E33_Triple | Mask 7 groups Y1 through Y3. Trigger IN4 to see the independent channel. |
| E34_Four_Way | Mask 15 allows one active relay at a time. Trigger different inputs in turn. |
| E35_Custom_Group | Mask 13 groups Y1, Y3 and Y4. Y2 is outside the group. Allow 1 s for switching. |
| E36_Short_Click | Tap and release UP or DOWN to display its short label. |
| E37_Long_Press | Hold SET after startup. The display changes to 1 at the long press and 3 at the extended press. |
| E38_Repeat_Key | Hold UP or DOWN for repeated steps. The counter saturates at zero on decrement. |
| E39_Double_Click | Tap OK once or twice. Single clicks are delayed while the second click is pending. |
| E40_Key_Combo | Press UP and DOWN together during operation. The display should read PASS. |
| E41_Decimal | Display a negative fixed-precision value. The sign takes one of the four digits. |
| E42_Clock | Elapsed time is shown in minutes and seconds. The example wraps after 100 minutes. |
| E43_Marquee | Scroll a message at 300 ms per step. Seven-segment letters are approximations. |
| E44_Brightness | Tap UP to step through brightness levels 1 through 8. |
| E45_Blink_Sleep | Digit 2 blinks. After 8 s of inactivity, press any key to wake the display. |
| E46_Manual_Save | Tap UP to edit the count, then OK to save it. Automatic saving is disabled. |
| E47_Auto_Save | Tap UP. The LED indicates unsaved changes. Wait at least 5 s before removing power. |
| E48_Float_Save | Each UP click adds 0.5 to a floating-point value. Allow time for automatic saving. |
| E49_Restore_Default | Tap UP to set 123. Hold SET to clear this application’s settings and show the fallback 42. |
| E50_Menu_Parameter | Hold SET for 2 s and edit t001. Save with OK and exit by holding SET. |
| E51_Menu_Fixed_Point | The menu displays a scaled integer with two decimal places. Raw 125 represents 1.25. |
| E52_Menu_Options | Edit the run switch and channel selector. The home display shows the switch value. |
| E53_Menu_Read_Only | Trigger IN1 and view Cnt in the menu. Only t002 is editable. |
| E54_Sequence | Tap UP to run Y1, Y2 and then Y3 plus Y4 for two rounds. The display shows the step. |
| E55_Sequence_Wait | Tap UP, trigger IN1 for Y1, then press DOWN for Y2. OK cancels the sequence. |
| E56_Watchdog | The 2 s watchdog is serviced by Board.update(). Keep the loop responsive. |
| E57_Remember_State | UP toggles Y1. DOWN saves the output state. SET restores it and may energize Y1. |
| E58_AI_Basic | Trigger IN1 for a 2 s pulse. Use this pattern as a starting point for AI edits. |
| E59_AI_Multi | Each input triggers its own relay for 1, 2, 3 or 4 seconds. OK stops all channels. |
| E60_AI_Menu | Hold SET to edit t001 in seconds. Outside the menu, IN1 pulses Y1 for that duration. |
| Factory10 | Legacy ten-mode demo. Use MultiRelay16 to restore F01. |
| Inputs | Each digit adds 1 for an active input and 2 for a pressed key. |
| KeyCounter | UP or IN1 adds one. DOWN or IN2 subtracts one. OK adds ten. Hold SET to clear. |
| MultiRelay16 | Factory F01. All four relays follow their inputs by default. |
| OutputCheck | Hold UP and DOWN for 1.5 s to test Y1 through Y4 in order. OK aborts. |
| Panel | After 3003, each digit combines a filtered input (1) with its key (2). |
| ProductionCheck | UP and DOWN select storage, inputs, count, timer or brightness. OK on page 0 writes to Flash. |
| Pulse | Release each input before triggering a two-second pulse. Hold OK to cancel. |
| RelayTest | Hold SET after startup for input following. Release SET or press OK to turn all outputs off. |
| TimedOutputs | After release, each input can request a two-second output pulse. OK inhibits all outputs. |