# SafeCircle

No Python, Node.js, server, or installation is needed. Open `index.html` in a modern mobile browser.

The app has four local-only areas: **Home** for SOS, **Journey** for check-ins and route notes, **Activity** for saved feedback and contacts, and **Settings** for emergency-service details and privacy information.

Contacts and a short SOS history are stored only in that browser via local storage. On activation, SafeCircle requests GPS and microphone permissions, begins location watching and recording, then opens the phone SMS composer. The message begins **“Help me. I need assistance now.”** and includes a map link when location is available.

Enable **Three-tap SOS** in the app to activate SOS by tapping its on-screen SOS button three times within 1.2 seconds.

You must tap Send: browsers cannot send SMS in the background. A browser also cannot receive physical power-button presses; use your phone’s built-in Emergency SOS settings for a power-button shortcut. Connecting that system shortcut to SafeCircle requires a supported native Android/iOS integration.

Silent message delivery is intentionally not simulated: it needs a native mobile app with approved permissions and a verified messaging provider.
