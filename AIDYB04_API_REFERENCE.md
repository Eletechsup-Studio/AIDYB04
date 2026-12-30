# AIDYB04 1.0.0 | Arduino API reference

Include `#include <AIDYB04.h>`. Start setup() with Board.begin() and Relay.allOff(). Call Board.update() first in every loop(). Use nonblocking logic. Loop delays and Flash writes affect timing. Times are in milliseconds unless noted.

Use channel numbers 1 through 4. Reserve X1, Y1 and similar pin constants for low-level calls. Use one control interface per output. Relay state represents a command and cannot confirm contact continuity. Test with loads disconnected. Use independent hardware protection where required.

## Board and timing

- Board.version(), Board.uptime(), Board.resetReason(), Board.error(), Board.clearError(). Uptime wraps after 2^32 ms. Raw reset flags may accumulate.
- The first error remains until cleared. Codes are 1 invalid unit or overflow, 2 maximum on-time, 3 sequence conflict, 4 storage failure, 5 slow loop and 6 watchdog synchronization. Check each method's return value too.
- Board.led(bool) controls the status LED. Legacy methods Board.off(), Board.show(unsigned), Board.input(n), Board.key(n) and Board.relay(n,bool) do not maintain scheduler state. Use Relay.allOff() to cancel managed jobs.
- Timer t supports t.start(ms), t.expired() (true once), t.running() and t.cancel(). AidyPeriodic p supports p.start(ms), p.tick() and p.stop(). Missed ticks coalesce.
- Counter c supports c.add(amount=1), c.subtract(amount=1), c.reset(initial=0) and c.value(). The 32-bit count saturates.
- duration(value,unit) accepts MS, SECOND, MINUTE, HOUR or DAY. Overflow beyond 4,294,967,295 ms returns zero. Check the result. Maximum whole-day interval is 49 days.
- Watchdog.monitor(ms) reports long update gaps when execution resumes. Zero disables monitoring. Watchdog.begin(ms) starts the independent hardware watchdog for a nominal 100–32000 ms. Board.update() feeds it. Verify timing on the board. Once enabled it runs until reset. Do not feed it from an interrupt.

## Inputs and keys

- Input.active(n) reads the current active level. Input.triggered(n) and Input.released(n) report edges. Also available are Input.activeTime(n), Input.idleTime(n), Input.mask(), Input.count(n) and Input.resetCount(n).
- Inputs default to active low with 20 ms debounce. An input active at startup must first be released to generate a new trigger. To opt into a startup edge, call Input.bootTrigger(n,true) before the first update.
- Configure Input.debounce(n,ms) and Input.invert(n,bool) before scanning. After setting polarity, Input.interrupt(n,true) clears and enables raw EXTI edge counting. It bypasses debounce and startup arming for counts only. Passing false returns to polling counts. Flash operations may lose pulses. Maximum pulse rate has not been characterized. Use main power.
- SET=1, UP=2, DOWN=3, OK=4. Key.pressed(n) reports a held key. Key.triggered(n) reports a new press. Other methods include Key.released(n), Key.click(n), Key.longPress(n), Key.extraLong(n), Key.repeat(n), Key.combo(a,b), Key.mask() and Key.lock(bool).
- Key.doubleEnable(true) enables Key.doubleClick(n) and delays single clicks by 300 ms. Repeats and long presses can coincide. Timing examples for setup() include Key.hold=1000, Key.extra=3000, Key.first=500, Key.slow=150 and Key.fast=50. Menu.begin() sets hold to 2000 for all keys.

## Relays and sequences

- Relay.on(n), Relay.off(n), Relay.toggle(n), Relay.state(n), Relay.allOff(), Relay.allOn(), Relay.mask(), Relay.writeMask(mask), Relay.busy(n), Relay.cancel(n), Relay.remaining(n). Masks range from 0 to 15 with bit 0 assigned to Y1. A successful request may be waiting for dead time. Both off and cancel release the output and cancel its job. Writing a mask replaces the entire selection and cancels unselected jobs. Interlock conflicts can reject a mask or allOn().
- Relay.pulse(n,ms,rule=IGNORE), Relay.delayOn(n,ms), Relay.delayOff(n,ms), Relay.delayPulse(n,delay,ms), Relay.cycle(n,onMs,offMs,count=0,offFirst=false). Use positive timings. delayOff requires an energized channel with no job. Zero cycles means continuous operation. A finite cycle ends at the final falling edge.
- IGNORE skips retriggers. RESTART restarts a pulse, EXTEND extends it and TOGGLE cancels on retrigger. Relay.pause(n) releases the output and retains remaining time. Relay.resume(n) observes switching delays.
- Configure disjoint groups in setup() with Relay.interlock(a,b,gap=100) or Relay.group(mask,gap=100). A new request cancels other group members before waiting out the gap. Relay.maxOnTime(n,ms) and Relay.minOffTime(n,ms) are polled limits. Zero disables each limit.
- Sequence.add(n,ms), Sequence.addMask(mask,ms), Sequence.waitInput(n), Sequence.waitKey(n), Sequence.clear(), Sequence.start(times=1), Sequence.pause(), Sequence.resume(), Sequence.stop(), Sequence.step(), Sequence.remaining(). Up to 32 steps. Zero repetitions means continuous operation. A zero mask waits with outputs off. Input and key waits release outputs and require a new event. The sequence needs all outputs idle and takes exclusive control. Manually turning off any channel aborts the sequence.

## Display

- Display.number(value,width=0) accepts -999 to 9999. Width 4 pads with zeros. Display.fixed(125,2) shows 1.25. Display.decimal(value,digits) rounds a float. Use up to three decimal places. Out-of-range values show Err.
- Display.time(seconds) shows minutes and seconds up to 99.59. Display.hex(value), Display.text("PASS"), Display.raw(a,b,c,d) and Display.scroll("HELLO",350) support other formats. Seven-segment letters are approximate. Start scrolling once, with up to 32 characters.
- Display.blink(ms), Display.blinkDigit(1..4,ms=500), Display.blink(0) to stop blinking, Display.brightness(1..8), Display.off(), Display.on(), Display.sleepAfter(ms) and Display.wake(). Zero disables automatic sleep. Call wake() on activity. Verify brightness levels on your hardware.

## Memory

Call Memory.begin(nonzeroID) once. Choose a distinct ID for each incompatible layout. Only the newest valid snapshot is considered. A different ID selects defaults. Applications share 56 slots numbered 1–56, each holding a 32-bit integer or float without a type tag.

- Memory.read(slot,fallback=0), Memory.write(slot,value), Memory.readFloat(slot,fallback=0), Memory.writeFloat(slot,value), Memory.save(), Memory.reset(), Memory.dirty(), Memory.status(), Memory.ready(). Reset commits empty defaults. Restart to reload menu defaults. Older data may remain recoverable.
- Memory.autoSave(ms=5000) waits for quiet time and idle outputs, jobs and sequences. Zero disables automatic saving. Memory.save() writes synchronously. Memory.rememberOutputs(slot) stages a mask for explicit saving. Call Memory.restoreOutputs(slot) only after verifying startup conditions.
- A save may replace two 128-byte pages. Avoid writing per pulse. Power loss can discard unsaved changes. Status 0 means no reported error. Codes 4–10 indicate controller, unlock, write, verification, erase or snapshot errors. This build reserves 0x08007600–0x08007DFF. Full-chip programming can erase these settings.

## Menu

For persistent settings, call Memory.begin(id) before registering fields. Without it the menu uses RAM. Register up to 32 fields before Menu.begin(firstSlot=1).

- Menu.add(label,min,max,defaultValue,decimalPlaces=0), Menu.toggle(label,bool), Menu.choice(label,staticOptions,count,defaultIndex=0), Menu.channel(label,defaultValue=1), Menu.readOnly(label,&persistentInt32). Keep option tables and read-only variables alive. A field ID is 1–32, or zero on failure. Menu.value(index) reads by field ID. Choice values start at zero. Decimal fields store scaled integers. Each field reserves one consecutive slot, including read-only fields.
- Menu.active(), Menu.timeout(ms=15000), Menu.stopOutputs(bool). Existing jobs continue by default. Passing true stops managed outputs on entry. Let the menu own the display and keys while active. Monitor stop inputs separately.
- Hold SET for 2 seconds to enter or exit. UP and DOWN select a field or adjust its value. SET starts editing or selects a digit. OK confirms and returns to the list. Saving can be deferred while busy. Exiting or timing out discards unconfirmed changes.
