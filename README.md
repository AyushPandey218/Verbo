<p align="center">
  <img src="docs/assets/banner.png" alt="Verbo — real-time chat rooms, random one-to-one matches, reactions and voice messages" width="100%">
</p>

<p align="center">
  <a href="https://verbo-ochre.vercel.app/"><img alt="Live app" src="https://img.shields.io/badge/live-verbo--ochre.vercel.app-c084fc?style=for-the-badge&labelColor=0e0a17"></a>
  <img alt="React + TypeScript" src="https://img.shields.io/badge/React_18-TypeScript-8fd3ff?style=for-the-badge&logo=react&logoColor=white&labelColor=0e0a17">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Realtime_DB-ffc861?style=for-the-badge&logo=firebase&logoColor=white&labelColor=0e0a17">
  <img alt="Socket.io" src="https://img.shields.io/badge/Socket.io-optional_server-7ee0b0?style=for-the-badge&logo=socketdotio&logoColor=white&labelColor=0e0a17">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-ffc861?style=for-the-badge&labelColor=0e0a17">
</p>

<p align="center">
  <b>Real-time messaging, simplified.</b><br>
  Jump into a chat room, meet someone new, or start a private room — on desktop or phone.
</p>

<p align="center">
  <a href="https://verbo-ochre.vercel.app/"><b>▶ Open Verbo</b></a>
  &nbsp;·&nbsp;
  <a href="#-how-messages-travel">How it works</a>
  &nbsp;·&nbsp;
  <a href="#-develop">Run it locally</a>
</p>

<table>
  <tr>
    <td width="58%" valign="middle">
      <a href="https://verbo-ochre.vercel.app/"><img src="docs/assets/preview.webp" alt="Two people chatting in Verbo's General room, one on desktop and one on a phone" width="100%"></a>
    </td>
    <td width="42%" valign="middle">
      <h2>Say hi.<br>Instantly.</h2>
      <p>💬 Public, private and random chats<br>🎙️ Voice messages, polls and GIFs<br>👤 Google sign-in or a guest name</p>
    </td>
  </tr>
</table>

---

## ✨ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>💬 Rooms for every mood</h3>
      Join the public General Chat, create your own room, or enter a private room with its code. See who's online in each one.
    </td>
    <td width="50%" valign="top">
      <h3>🎲 Random match</h3>
      Get paired one-to-one with another random user who's looking for a chat too.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🎙️ More than text</h3>
      Record voice messages, run polls, send stickers and search GIFs, or sketch together on a shared whiteboard.
    </td>
    <td valign="top">
      <h3>😊 Reactions & insights</h3>
      React to any message. Each message also gets a small mood and type tag, such as <i>Greeting</i> or <i>Question</i>, worked out in your browser.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>👤 Sign in your way</h3>
      Use your Google account, or just pick a display name and join as a guest.
    </td>
    <td valign="top">
      <h3>📱 Works on any screen</h3>
      The same chat on desktop and phone, with a clean interface built from shadcn/ui and Tailwind CSS.
    </td>
  </tr>
</table>

## 🖥️ Screens

<p align="center">
  <img src="docs/assets/screen-sign-in.webp" width="49%" alt="Sign in with Google or continue as a guest">
  <img src="docs/assets/screen-rooms.webp" width="49%" alt="Available chat rooms: General Chat and Random Match">
</p>
<p align="center">
  <img src="docs/assets/screen-chat.webp" width="62%" alt="General chat on desktop with mood and type tags">
  <img src="docs/assets/phone-chat.webp" width="24%" alt="The same conversation on a phone">
</p>
<p align="center"><sub>Sign in · Rooms · Chat on desktop · Chat on a phone</sub></p>

## 🔄 How messages travel

| Part | What it does |
|---|---|
| **Firebase Realtime Database** | Carries every message, room member list and random match, so everyone in a room sees new messages straight away. |
| **Socket.io server (optional)** | `server/server.js` adds a live connection for rooms and random matching. The app ships with a built-in fallback (`USE_MOCK_SOCKET_FALLBACK` in `src/utils/config.ts`), so it works without one. |
| **Your browser** | Works out each message's mood and type tag, and remembers your last room. |

## 🚀 Try it

1. Open **[verbo-ochre.vercel.app](https://verbo-ochre.vercel.app/)**.
2. Sign in with Google, or type a display name and choose **Join as Guest**.
3. Join **General Chat**, try **Random Match**, or create a room and share its name.

## 🛠️ Built with

| Part | Tool |
|---|---|
| App | React 18 + TypeScript, Vite 6, React Router |
| Interface | Tailwind CSS 3, shadcn/ui (Radix UI), Lucide icons |
| Real-time | Firebase Realtime Database; Socket.io client and an Express + Socket.io server |
| Sign-in | Google Identity Services, or a guest name |
| Extras | GIF search via Giphy, voice recording in the browser |
| Hosting | Vercel |

## 👩‍💻 Develop

Needs Node.js 18+.

```bash
git clone https://github.com/AyushPandey218/Verbo.git
cd Verbo
npm install
npm run dev          # http://localhost:8080
```

<details>
<summary><b>Firebase setup</b></summary>

Verbo needs a Firebase project with a **Realtime Database** for chat to work.

1. In the [Firebase console](https://console.firebase.google.com/), create a project and add a **Realtime Database** (test mode is fine for development).
2. Add a web app and copy its config.
3. Either put the values in `defaultFirebaseConfig` in `src/utils/config.ts`, or set them as environment variables:

```env
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
VITE_FIREBASE_DATABASE_URL=...   # required
```
</details>

<details>
<summary><b>Running the Socket.io server (optional)</b></summary>

```bash
npm install express socket.io cors
node server/server.js            # listens on port 3000 (set PORT to change)
```

Then start the app with `VITE_SOCKET_SERVER_URL=http://localhost:3000` and set `USE_MOCK_SOCKET_FALLBACK = false` in `src/utils/config.ts`.
</details>

<details>
<summary><b>Deploying to Vercel</b></summary>

Import the repository at [vercel.com/new](https://vercel.com/new) with the Vite preset (build `npm run build`, output `dist`), add the Firebase variables above under **Settings → Environment Variables**, and deploy.
</details>

## 📄 Licence

MIT.

<p align="center"><sub>Verbo · REAL-TIME CHAT, SIMPLIFIED · built by <a href="https://github.com/AyushPandey218">Ayush Pandey</a></sub></p>
