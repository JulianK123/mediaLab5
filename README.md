# Lab 5 – WebRTC Video Streaming (Option A)

Built on top of the provided serverless WebRTC chat skeleton.

## What was added
- `getUserMedia` camera capture in both Create and Join pages
- Off-screen `<canvas>` → `toDataURL("image/jpeg", 0.5)` every 100 ms
- Frame sent via existing `RTCDataChannel` (`dc.send(frame)`)
- Receiver detects `data:image` prefix and renders frame into `<img>`

## How to use
1. Open `index.html` (shows Create on left, Join on right)
2. **Create side:** click **Start Camera** (optional) → SDP is auto-generated in textarea 1
3. **Join side:** paste SDP from textarea 1 → click **CREATE** → copy textarea 3
4. **Create side:** paste textarea 3 → click **start**
5. Both sides can now chat and stream camera to each other

## Browser tested
| Browser | Version | Result |
|---------|---------|--------|
| Google Chrome | 121 | Works |
| Mozilla Firefox | 122 | Works |
