# NovaChat

NovaChat is a private, modern real-time communication app for text chat and voice calls. It uses a simple host-and-join system so one person hosts a room and others join by entering the room password.

## What NovaChat includes

- Private host-and-join rooms
- Instant text messaging
- Real-time user presence updates
- Voice calls powered by WebRTC
- A clean, responsive dark interface
- Basic moderation controls for the host

## How the host and join system works

1. A user clicks Host Chat.
2. The host enters a display name, a room name, and a password.
3. The host starts the room and receives the room details.
4. Another user clicks Join Chat and enters the room password.
5. If the password matches, the user joins the room.

## Important note about WebRTC and networking

Pure HTML, CSS, and JavaScript cannot discover another computer automatically using only a password. NovaChat uses a small Node.js signaling server with Socket.IO so clients can exchange WebRTC connection information safely.

## Installation

Install Node.js 18 or newer, then run:

```bash
npm install
```

## Start the signaling server

```bash
npm start
```

The server listens on port 3000 by default.

## Open NovaChat

Open the browser at:

```text
http://localhost:3000/
```

## Test with two computers

- Run the server on one computer.
- Open the app on that computer and create a room.
- Open the app on a second computer and join using the password.
- Test text chat, voice, and host controls.

## Test voice calls

- Allow microphone access when prompted.
- Start a voice call from the room.
- Join from another device.
- Verify that audio is transmitted and that mute and deafen controls work.

## Deploy the frontend

The frontend is a static site served by the Node.js server in this project. For production deployment, host the contents of the client folder on a static host such as Vercel, Netlify, or a CDN and point it to the same Socket.IO signaling server.

## Deploy the signaling server

Deploy the Node.js server to a host such as Render, Railway, Fly.io, or a VPS. Make sure the environment exposes port 3000 or uses the PORT environment variable.

## WebRTC and HTTPS requirements

WebRTC audio generally requires a secure context. For local testing, localhost is accepted. For production deployments, use HTTPS.

## Common connection problems

- Microphone permission denied: allow microphone access in the browser.
- Wrong password: confirm the password entered by the joining user.
- Voice not connecting: make sure the signaling server is reachable and both browsers support WebRTC.
- Room ended: the host closed the room and everyone is disconnected.
