Wheelie & Ride Telemetry — offline PWA

Install/setup:
1. Host these files over HTTPS (or localhost). PWAs and sensor permissions generally require a secure context.
2. Open index.html once online (if hosting) so the service worker installs and caches app assets.
3. In Android Chrome, use ⋮ > Install app / Add to Home screen.
4. On first ride, accept motion and location permission prompts. GPS is optional; motion angle works separately.
5. Tap Calibrate Zero while the phone is mounted in its neutral riding position.
6. Start ride; stop and save to retain the ride locally.

Offline:
- Service worker caches the app shell.
- History/settings are stored in localStorage.
- Export JSON creates a local backup file.
- No external scripts, fonts, tiles, or CDN resources.

Notes:
- Device orientation angle uses the browser's beta value, which can vary by device/mount orientation. DeviceMotion acceleration is used as a fallback/additional estimate. Calibration offsets current angle.
- GPS distance uses Haversine between accepted GPS fixes; short GPS jumps are filtered.
- Ride tracking and wheelie detection are estimates, not safety equipment. Ride safely and do not interact while moving.
\nVersion 2 riding display: Automatically switches to a minimal full-screen speedometer view when GPS speed reaches 5 mph (or 5 km/h in metric). Shows large speed, wheelie angle, distance, ride timer, and stop button. Exits back to regular dashboard after speed stays below 3 mph/kmh equivalent for 3.5 seconds. Manual close button is also available.\n