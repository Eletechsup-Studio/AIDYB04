# AIDYB04 V1.0.0 · 开发接口 / Developer reference

在草图中包含 `#include <AIDYB04.h>`。setup 调用 Board.begin()。loop 首行调用 Board.update()。禁止用阻塞等待维持定时动作。系统使用轮询，动作和计时误差受主循环及 Flash 操作影响。所有时间为毫秒，除非单独注明。通道号为 1 到 4。数字引脚宏 X1、Y1 等只用于低层 API，不能传给通道 API。一个输出只使用一套控制接口。

Include `AIDYB04.h`, call Board.begin() in setup and Board.update() once per loop. Keep the loop nonblocking. All times are milliseconds unless specified. Pass channel numbers 1..4 to the high-level API, not digital pin constants. Do not mix direct GPIO, legacy outputs and the scheduler on the same relay. Commands are cooperative. Feedback is logical, not contact sensing. Disconnect loads for testing. Software interlocks, software stop and watchdogs are not safety circuits.

## 系统 / System

- Board.version(), uptime(), resetReason(), error(), clearError(). uptime 按 32 位毫秒回绕；resetReason 是 RCC_CSR 高字节原始标志，可能累计。Uptime wraps at 2^32 ms. Raw reset flags may accumulate.
- 仅保留首个错误 / First sticky error: 1 duration overflow or invalid unit, 2 maximum on time, 3 sequence conflict, 4 storage failure, 5 slow loop, 6 watchdog sync. 另行检查各操作的布尔返回值 / Also check operation return values.
- Board.led(bool), Board.off(), Board.show(unsigned), Board.input(n), Board.key(n), Board.relay(n,bool) 与 V0.3i 一致。旧程序可继续使用 Arduino.h、AidyControl.h。Board.off() 不取消高级任务，使用 Relay.allOff()。Legacy functions do not maintain scheduler state.
- Timer t; t.start(ms), t.expired() 到期返回一次 / true once, t.running(), t.cancel(). AidyPeriodic t; t.start(ms), t.tick(), t.stop(). 超过多个周期合并一次 / missed ticks coalesce. Counter c; c.add(amount=1), subtract(amount=1), reset(initial=0), value(). Saturating 32-bit counter.
- duration(value, MS/SECOND/MINUTE/HOUR/DAY) 超过 4294967295 毫秒返回 0，勿将 0 当成有效时间 / returns zero on overflow. Maximum 49 whole days. Poll well before wrap.
- Watchdog.monitor(ms) 监测相邻更新间隔，0 关闭。仅在循环恢复后记录错误 / records slow loop on recovery only. Watchdog.begin(ms) 启用硬件独立看门狗，100～32000 ms 标称值，Board.update() 喂狗，启动后复位前不可停用。Optional independent watchdog, nominal LSI timing, bench verification required. Do not feed manually from an interrupt.

## 输入与按键 / Inputs and keys

- Input.active(n), triggered(n), released(n), activeTime(n), idleTime(n), mask(), count(n), resetCount(n). 默认 20 ms 去抖，启动已经有效时只显示状态，先稳定释放再触发。Boot-active levels are visible, edges require prior release. Input.bootTrigger(n,true) before first update opts into a boot edge.
- Input.debounce(n,ms), invert(n,bool) 在 setup 配置，低电平为默认有效值。Configure before the first scan. Input.interrupt(n,true) 在设置极性之后调用，清零并启用原始边沿 EXTI 计数，不做消抖；false 返回原轮询计数。Interrupt mode affects count only, bypasses debounce and startup arming. Pulse rate not characterized. Flash operations can lose pulses. Use main power.
- Key.pressed(n) 当前按住 / held; triggered(n) 新按下 / down edge; released(n), click(n), longPress(n), extraLong(n), repeat(n), combo(a,b), mask(), lock(bool). SET=1, UP=2, DOWN=3, OK=4. Key.doubleEnable(true) 后使用 doubleClick(n)，单击等待 300 ms / delays single clicks. Repeats and long presses may coexist.
- 可在 setup 指定 Key.hold=1000, Key.extra=3000, Key.first=500, Key.slow=150, Key.fast=50。Menu.begin sets hold to 2000 for all keys. Use triggered plus repeat for numeric edits.

## 继电器 / Relays

- Relay.on(n), off(n), toggle(n), state(n), allOff(), allOn(), mask(), writeMask(0..15), busy(n), cancel(n), remaining(n). 位 0 对应 Y1。off 和 cancel 关闭并取消任务。writeMask 以整个掩码替换，拒绝互锁冲突，未选通道任务会被取消。Bit 0 is Y1. A successful command may be waiting for dead time. Off cancels a job. AllOn may be rejected.
- Relay.pulse(n,ms,rule=IGNORE), delayOn(n,ms), delayOff(n,ms), delayPulse(n,delay,ms), cycle(n,onMs,offMs,count=0,offFirst=false). 时间必须大于 0。delayOff 仅在常开输出已激活且无任务时接受。cycle 次数为 0 无限执行，有限循环在最后一次释放时结束。Delays must be positive. DelayOff requires an active idle channel. Zero cycles means forever. A finite cycle ends at the last falling edge.
- IGNORE 忽略；RESTART 重启脉冲；EXTEND 延长脉冲；TOGGLE 再次触发则取消。RESTART and EXTEND apply to existing pulse jobs. pause(n) 释放输出并记录剩余时间，resume(n) 恢复，重新遵守间隔。Pause releases the output.
- Relay.interlock(a,b,gap=100), Relay.group(mask,gap=100). 在 setup 中设置互不重叠的组。后请求通道关闭同组其它通道并取消其任务，等待切换间隔后才吸合。Groups cannot overlap. A new request cancels peers, then observes dead time. Relay.maxOnTime(n,ms), minOffTime(n,ms), 0 disables. Limits are polled; always use independent hardware protection where required.
- Sequence.add(n,ms), addMask(mask,ms), waitInput(n), waitKey(n), clear(), start(times=1), pause(), resume(), stop(), step(), remaining(). 最多 32 步，0 次无限。掩码 0 表示全关等待。等待输入/键时关闭输出，检测新触发。独占全部输出，要求启动前空闲；手动关闭任一路会停止整个序列。Exclusive ownership of all channels. Wait steps release all outputs. A manual off aborts the whole sequence. Cycle jobs use Relay.cycle, no separate Cycle object.

## 显示 / Display

- Display.number(value,width=0) 整数 -999..9999，宽度 4 补零。fixed(scaled,digits) 使用缩放整数，decimal(float,digits) 四舍五入，最多 3 位小数，超范围显示 Err。Example: fixed(125,2) displays 1.25.
- Display.time(seconds) 00.00～99.59 分秒 / mm.ss; hex(value), text("PASS"), raw(a,b,c,d), scroll("HELLO",350). 仅支持近似七段字形，滚动最多32字符 / approximate glyphs, 32-character scroll. Start scrolling once.
- Display.blink(ms), blinkDigit(1..4,ms=500), blink(0) 停止闪烁。brightness(1..8), off(), on(), sleepAfter(ms), wake(). 0 禁用自动熄屏；自行在按键时调用 wake()。Brightness range requires hardware confirmation. Call wake() on activity.

## 存储 / Memory

Memory.begin(nonzeroID) 每个程序只用一个标识，读取最近有效记录。若最近记录的标识不符，使用默认值。并非多个应用独立分区。位置 1～56 共享，整数和浮点占同样一个位置。Memory.read(slot,fallback=0), write(slot,value), readFloat(slot,fallback=0), writeFloat(slot,float), save(), reset(), dirty(), status(), ready(). reset 写入空记录，重新上电后菜单按默认值初始化，不是安全擦除。

Only the newest valid snapshot is considered. Use a distinct application ID for incompatible layouts. Each of the 56 slots stores one 32-bit word or float. No type tags. reset commits empty defaults. Menu values reload on restart. An older snapshot may be recovered after corruption.

Memory.autoSave(ms=5000) 默认启用，设为 0 改为手动。变化停止后且继电器、通道任务及序列全部空闲才自动保存。save() 立即写入，避免运行中调用。rememberOutputs(slot) 仅暂存当前掩码，需显式 save()；restoreOutputs(slot) 由程序主动调用才恢复，默认关闭。Flash 每次保存最多更换两个 128 字节页，不能逐脉冲保存。掉电只能恢复最后完整记录，断电瞬间未保存修改可能丢失。

Autosave waits for quiet time AND idle outputs. Manual save is synchronous. Do not save every pulse. Only explicitly restore outputs after checking that startup is appropriate. Flash writes may stall execution and affect timing. status 0 means no reported error; 4..10 indicate controller prerequisites, unlock, write, verify, erase or snapshot validation errors. Parameter address range 0x08007600..0x08007DFF is reserved exclusively for this build. Full-chip erase or flashing an old padded boot image may destroy it.

## 菜单 / Menu

先 Memory.begin(id)，注册字段，最后 Menu.begin(firstSlot=1)。add(label,min,max,default,decimalPlaces=0), toggle(label,bool), choice(label,staticOptions,count,defaultIndex=0), channel(label,default=1), readOnly(label,&persistentInt32). 返回 1～32 的字段号，失败返回 0。Menu.value(index) 使用字段编号，枚举选项值从 0 开始。固定小数存缩放整数，时间参数通过 duration 转换。字段顺序对应连续位置，包括只读字段的保留位置，勿与其它参数重叠。选项字符串及只读变量必须在程序运行期间一直有效。

Register up to 32 fields before Menu.begin. Use persistent option tables and read-only variables. Each field reserves one sequential slot, including read-only fields. Values use scaled integers. begin without Memory uses RAM only. Menu.active(), timeout(ms=15000), stopOutputs(bool). Default continues current tasks; true stops managed outputs on entry. Application code should skip manual input actions while the menu is active. The display overlay owns the screen. Hardware stop inputs should be read independently of menu keys.

长按 SET 2 秒进入，UP/DOWN 选字段，短按 SET 编辑，UP/DOWN 增减，SET 切换十进制位，OK 确认并返回字段列表。空闲时立即保存，忙时依赖自动保存。长按 SET 或 15 秒无动作退出并丢弃未确认编辑。Hold SET 2 s to open or exit. UP/DOWN select or adjust. SET edits and changes digit. OK confirms. Timeout discards unconfirmed edits. Saving can be deferred while busy.

Hardware reference for display brightness / 显示亮度参考（实板型号和效果需复核）：[AiP650E §4.2](https://www.icbase.com/File/PDF/ZWX/ZWX00412601.pdf#page=9).
