# AIDYB04 · Write your first sketch with AI

1. Open File > Examples > AidyExamples > AIDYB04_AI_Template. Save a copy under a new name.
2. Attach AIDYB04_API_REFERENCE.md and the template to your AI chat. Paste the English part of AIDYB04_AI_PROMPT.txt and add the request below.
3. Check channel assignments and power-up behavior, then click Verify in Arduino IDE. If compilation fails, send the first compiler error and your sketch to the AI. Never send device credentials.
4. Disconnect loads. Use the upload procedure in README_EN.txt. Use the main DC supply to test external inputs and relay action.

## Example request

Start with all relays off. After IN1 has been released, each new activation should turn Y1 on for 2 seconds. Ignore additional pulses while Y1 is on. Keep Y2 through Y4 off. Give OK priority over IN1 and cancel a pulse immediately while OK is held. Require a fresh input edge after releasing OK. Use nonblocking timing.

## Bench checks

- With IN1 already closed at startup, Y1 stays off. Open IN1 and close it once. Y1 should release after 2 seconds even if IN1 stays closed.
- Release and trigger again while the pulse is running. Its end time must stay unchanged.
- Hold OK, trigger IN1, then release OK. No pulse should start until the input is released and triggered again.
- Start from E23 for restart timing, E54 for a sequence, or E60 for a menu. The template is a starting point. Verify stop priority in the resulting code before connecting anything.

## 中文快速入门

打开示例 AIDYB04_AI_Template 并另存。将模板、AIDYB04_API_REFERENCE.md 和 AIDYB04_AI_PROMPT.txt 中文段发给 AI。说明上电状态、输入来源、动作时长、重复触发和停止优先级。先验证编译，再断开负载测试。

可复制的需求：上电全部释放，IN1 先释放后触发，Y1 吸合 2 秒。忙时不延长，Y2～Y4 保持关闭。按住 OK 时禁止启动并立即取消当前任务，松开 OK 后必须重新触发。使用非阻塞计时。

空载验证：上电前保持 IN1 有效，Y1 应保持关闭。释放后触发一次，1 秒时再触发，Y1 应在首次触发后 2 秒释放。按住 OK 再触发，松开 OK 不应补动作。需要重新计时、顺序控制或菜单时可分别参考 E23、E54、E60。
