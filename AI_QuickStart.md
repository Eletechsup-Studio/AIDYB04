# AIDYB04 · Write your first sketch with AI

1. Open File > Examples > AidyExamples > AIDYB04_AI_Template. Save a copy under a new name.
2. Attach [AIDYB04_API_REFERENCE.md](AIDYB04_API_REFERENCE.md) and the template to your AI chat. Paste [AIDYB04_AI_PROMPT.txt](AIDYB04_AI_PROMPT.txt) and add the request below.
3. Check channel assignments and power-up behavior, then click Verify in Arduino IDE. If compilation fails, send the first compiler error and your sketch to the AI. Never send device credentials.
4. Disconnect loads. Follow the [upload instructions](README.md#upload-a-sketch). Use the main DC supply to test external inputs and relay action.

## Example request

Start with all relays off. After IN1 has been released, each new activation should turn Y1 on for 2 seconds. Ignore additional pulses while Y1 is on. Keep Y2 through Y4 off. Give OK priority over IN1 and cancel a pulse immediately while OK is held. Require a fresh input edge after releasing OK. Use nonblocking timing.

## Bench checks

- With IN1 already closed at startup, Y1 stays off. Open IN1 and close it once. Y1 should release after 2 seconds even if IN1 stays closed.
- Release and trigger again while the pulse is running. Its end time must stay unchanged.
- Hold OK, trigger IN1, then release OK. No pulse should start until the input is released and triggered again.
- Start from E23 for restart timing, E54 for a sequence, or E60 for a menu. The template is a starting point. Verify stop priority in the resulting code before connecting anything.
