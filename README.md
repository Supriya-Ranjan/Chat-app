# Chat-app

A real-time chat application built with **Express** and **Socket.IO**. Open it in multiple tabs or browsers, pick a handle, and chat instantly over WebSockets, with live "is typing" feedback.

Live link:- https://chat-app-r45e.onrender.com

## Features

- Real-time messaging over WebSockets (Socket.IO)
- Custom display handle per user
- Live typing indicator, broadcast to everyone except the typer
- Your messages and others' messages are styled differently (`mine` / `theirs`)
- Empty messages are ignored
- Zero-build frontend: plain HTML, CSS and vanilla JS served statically by Express

## Tech Stack

| Layer    | Tools                                  |
| -------- | -------------------------------------- |
| Server   | Node.js (ES modules), Express 5, Socket.IO 4 |
| Client   | HTML, CSS, vanilla JavaScript, Socket.IO client (CDN) |
| Dev tool | nodemon                                |

## Project Structure

```
Chat-app/
├── public/
│   ├── index.html    # Chat UI
│   ├── chat.js       # Client-side socket logic and DOM updates
│   └── style.css     # Styling
├── index.js          # Express + Socket.IO server
├── package.json
└── package-lock.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm

### Installation

```bash
git clone https://github.com/Supriya-Ranjan/Chat-app.git
cd Chat-app
npm install
```

### Run the app

```bash
# Production
npm start

# Development (auto-restart on file changes)
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000) in two or more browser tabs and start chatting.

## How It Works

The server (`index.js`) creates an Express app that serves the `public/` folder and attaches a Socket.IO server to the same HTTP server.

### Socket events

| Event    | Direction        | Payload                  | Description |
| -------- | ---------------- | ------------------------ | ----------- |
| `chat`   | client → server  | `{ message, handle }`    | Sent when the form is submitted. |
| `chat`   | server → all     | `{ message, handle, senderId }` | Server relays the message to every connected client, adding the sender's socket id. The client compares `senderId` with its own `socket.id` to style the message as `mine` or `theirs`. |
| `typing` | client → server  | `handle`                 | Sent on keypress in the message box. |
| `typing` | server → others  | `handle`                 | Broadcast to everyone except the sender so they can show "X is typing...". |

## Scripts

| Script        | Command            | Purpose |
| ------------- | ------------------ | ------- |
| `npm start`   | `node index.js`    | Start the server |
| `npm run dev` | `nodemon index.js` | Start with auto-reload |

## Roadmap

- [ ] Rooms / private messaging
- [ ] Message persistence (database)
- [ ] User join/leave notifications
- [ ] Debounced typing indicator
- [ ] Deployment (Render / Railway / Fly.io)

## Author

**Supriya Ranjan** — [GitHub](https://github.com/Supriya-Ranjan)

## License

ISC
