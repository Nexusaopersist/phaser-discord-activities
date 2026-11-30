# Phaser Discord Activities

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:5865F2,100:00C9FF&height=240&section=header&text=Phaser%20Discord%20Activities&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Build%20Multiplayer%20Games%20That%20Live%20Inside%20Discord&descAlignY=58&descSize=22)

<div align="center">

![Version](https://img.shields.io/badge/version-3.3.0-00C9FF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-99.1K-5865F2?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-discord%20%7C%20web-00E676?style=for-the-badge&logo=discord&logoColor=black)

</div>

---



## 🎮 The Future Of Social Gaming

Discord is no longer just a chat app. With the introduction of **Discord Activities**, you can now play multiplayer games directly inside a voice channel. No downloads. No installs. Just click and play with your friends.

**Phaser Discord Activities** is the ultimate open-source toolkit for building these experiences. It combines the power of **Phaser 3** (the most popular HTML5 game engine) with the **Discord Embedded App SDK**. This repository provides a complete, production-ready boilerplate for creating rich, multiplayer games that run natively inside Discord.

This is not a simple template. It includes a fully functional multiplayer game (a real-time tank battle), a server-side matchmaking system, and a complete guide to deploying your game to Discord. Whether you are an indie developer wanting to reach millions of Discord users, or a hobbyist wanting to build a fun game for your server, this is the perfect starting point.

---

# Phaser Discord Activities

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:5865F2,100:00C9FF&height=240&section=header&text=Phaser%20Discord%20Activities&fontSize=60&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Build%20Multiplayer%20Games%20That%20Live%20Inside%20Discord&descAlignY=58&descSize=22)

<div align="center">

![Version](https://img.shields.io/badge/version-3.3.0-00C9FF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-99.1K-5865F2?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-discord%20%7C%20web-00E676?style=for-the-badge&logo=discord&logoColor=black)

</div>

---

<img width="840" height="474" alt="discord-act-featured (1)" src="https://github.com/user-attachments/assets/d5abbc4b-c5be-447b-ba3b-498bb9110683" />

## 🎮 The Future Of Social Gaming

Discord is no longer just a chat app. With the introduction of **Discord Activities**, you can now play multiplayer games directly inside a voice channel. No downloads. No installs. Just click and play with your friends.

**Phaser Discord Activities** is the ultimate open-source toolkit for building these experiences. It combines the power of **Phaser 3** (the most popular HTML5 game engine) with the **Discord Embedded App SDK**. This repository provides a complete, production-ready boilerplate for creating rich, multiplayer games that run natively inside Discord.

This is not a simple template. It includes a fully functional multiplayer game (a real-time tank battle), a server-side matchmaking system, and a complete guide to deploying your game to Discord. Whether you are an indie developer wanting to reach millions of Discord users, or a hobbyist wanting to build a fun game for your server, this is the perfect starting point.

---

## 🏗️ The Three Layers Of The Toolkit

We have structured the toolkit to handle the complex parts of Discord integration.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Client** | The Phaser game that runs inside Discord | Phaser 3, TypeScript |
| **The Bridge** | The SDK that connects the game to Discord | Discord Embedded App SDK |
| **The Server** | Handles matchmaking and real-time state | Node.js, Socket.io, Redis |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Discord SDK Integration** | Authenticates users and handles voice channel state |
| **Real-Time Multiplayer** | Low-latency gameplay using Socket.io |
| **Discord UI Themes** | Matches the native Discord dark/light theme |
| **Scalable Server** | Handles thousands of concurrent players |
| **One-Click Deploy** | Deploy to Cloudflare or Vercel in minutes |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to build your Discord game?

[![Get Toolkit](https://img.shields.io/badge/🎮_GET_TOOLKIT-5865F2?style=for-the-badge&logoColor=white)](https://share.google/MfEp4dH8Rz8B7Uocj)

</div>

---

## ⚙️ Quick Setup

You will need Node.js 18+, a Discord Application, and Redis.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/phaser-discord-activities.git

# Step 2: Install dependencies
npm install

# Step 3: Configure your Discord application
cp .env.example .env
# Add your DISCORD_CLIENT_ID and DISCORD_CLIENT_SECRET

# Step 4: Start the development server
npm run dev
```

Once the server is running, you can test your game locally. To test it inside Discord, you will need to expose your local server using a tool like `ngrok` and configure the Activity URL in the Discord Developer Portal.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-00C9FF?style=for-the-badge&logoColor=black)](https://share.google/MfEp4dH8Rz8B7Uocj)

</div>

---

## 🧠 Under The Hood: The Embedded App SDK

How does a game run inside Discord? It uses an **iframe**.

When a user launches an Activity, Discord opens a hidden iframe that loads your game's URL. The iframe is sandboxed, meaning it cannot access the user's Discord client or personal data directly.

To communicate with Discord (e.g., to get the user's username or the voice channel they are in), the game uses the **Embedded App SDK**. The SDK uses `postMessage` to send commands to the parent Discord window. The Discord client receives these commands, validates them, and returns the requested data.

---

## 🛠️ Tech Stack

<div align="center">

![Phaser](https://img.shields.io/badge/Phaser-8A2BE2?style=flat-square&logo=phaser&logoColor=white)
![Discord](https://img.shields.io/badge/Discord_SDK-5865F2?style=flat-square&logo=discord&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that gaming should be social and accessible. If you have added a new game mode, improved the networking, or found a bug in the SDK integration, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-mode`).
3. **Commit** your changes (`git commit -m 'Add new mode'`).
4. **Push** to the branch (`git push origin feature/new-mode`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your games, ask for help with the SDK, and discuss the latest trends in social gaming.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@phaser-discord.dev.

---

<div align="center">

### ⭐ If this toolkit powers your game, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/phaser-discord-activities)

---

### 🚀 Start building today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/MfEp4dH8Rz8B7Uocj)

<sub>Crafted with precision and ❤️ by the Phaser Discord Activities community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:5865F2&height=120&section=footer)

</div>

## 🏗️ The Three Layers Of The Toolkit

We have structured the toolkit to handle the complex parts of Discord integration.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Client** | The Phaser game that runs inside Discord | Phaser 3, TypeScript |
| **The Bridge** | The SDK that connects the game to Discord | Discord Embedded App SDK |
| **The Server** | Handles matchmaking and real-time state | Node.js, Socket.io, Redis |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Discord SDK Integration** | Authenticates users and handles voice channel state |
| **Real-Time Multiplayer** | Low-latency gameplay using Socket.io |
| **Discord UI Themes** | Matches the native Discord dark/light theme |
| **Scalable Server** | Handles thousands of concurrent players |
| **One-Click Deploy** | Deploy to Cloudflare or Vercel in minutes |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to build your Discord game?

[![Get Toolkit](https://img.shields.io/badge/🎮_GET_TOOLKIT-5865F2?style=for-the-badge&logoColor=white)](https://share.google/MfEp4dH8Rz8B7Uocj)

</div>

---

## ⚙️ Quick Setup

You will need Node.js 18+, a Discord Application, and Redis.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/phaser-discord-activities.git

# Step 2: Install dependencies
npm install

# Step 3: Configure your Discord application
cp .env.example .env
# Add your DISCORD_CLIENT_ID and DISCORD_CLIENT_SECRET

# Step 4: Start the development server
npm run dev
```

Once the server is running, you can test your game locally. To test it inside Discord, you will need to expose your local server using a tool like `ngrok` and configure the Activity URL in the Discord Developer Portal.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-00C9FF?style=for-the-badge&logoColor=black)](https://share.google/MfEp4dH8Rz8B7Uocj)

</div>

---

## 🧠 Under The Hood: The Embedded App SDK

How does a game run inside Discord? It uses an **iframe**.

When a user launches an Activity, Discord opens a hidden iframe that loads your game's URL. The iframe is sandboxed, meaning it cannot access the user's Discord client or personal data directly.

To communicate with Discord (e.g., to get the user's username or the voice channel they are in), the game uses the **Embedded App SDK**. The SDK uses `postMessage` to send commands to the parent Discord window. The Discord client receives these commands, validates them, and returns the requested data.

---

## 🛠️ Tech Stack

<div align="center">

![Phaser](https://img.shields.io/badge/Phaser-8A2BE2?style=flat-square&logo=phaser&logoColor=white)
![Discord](https://img.shields.io/badge/Discord_SDK-5865F2?style=flat-square&logo=discord&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that gaming should be social and accessible. If you have added a new game mode, improved the networking, or found a bug in the SDK integration, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-mode`).
3. **Commit** your changes (`git commit -m 'Add new mode'`).
4. **Push** to the branch (`git push origin feature/new-mode`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your games, ask for help with the SDK, and discuss the latest trends in social gaming.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@phaser-discord.dev.

---

<div align="center">

### ⭐ If this toolkit powers your game, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/phaser-discord-activities)

---

### 🚀 Start building today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/MfEp4dH8Rz8B7Uocj)

<sub>Crafted with precision and ❤️ by the Phaser Discord Activities community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:5865F2&height=120&section=footer)

</div>