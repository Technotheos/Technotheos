<h1 align="center">Amine Harban · Technotheos</h1>

<p align="center"><i>I want to understand technology at a deep level, engineer robust systems, and turn creative ideas into a digital reality.</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-DEA584?style=flat-square&logo=rust&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Security-Bug_Hunting-red?style=flat-square" />
  <img src="https://img.shields.io/badge/Deep_Learning-8A2BE2?style=flat-square" />
</p>

---

## What I work on

- **Backend engineering & system design**: building [InfiniteWorld](https://github.com/Technotheos/InfiniteWorld), a real-time multiplayer platform written in Go, React and PostgreSQL.
- **Web application security**: bug hunting, with vulnerabilities found in open web apps. I apply the same mindset to my own backend: SSRF-safe fetching, revocable sessions, audit logging and a fail-closed upload pipeline.
- **Low-level security**: eBPF, Linux kernel and networking internals, memory corruption, logic bugs, and race conditions. Exploring how memory-safe languages like Rust can eliminate these bug classes.
- **Quantitative market analysis**: pattern research on gold, Bitcoin, and Nasdaq using a 1,000-day sample, combined with trading concepts.
- **Deep learning & blockchain**: working knowledge, applied in InfiniteWorld's labs (a neural network written from scratch, and blockchain-bridge exploit replays).

---

## Featured project: InfiniteWorld

A browser-based platform of multiplayer rooms, a collaborative music studio, and hands-on security and AI labs.

- **Server-authoritative game rooms.** Players send intentions and the Go server referees, times and scores them. New room types are JSON map files, validated at startup. Includes social deduction, betting and 3D hunt games, with peer-to-peer WebRTC voice and video.
- **Starship Studio.** A shared step sequencer and piano roll, synchronized across clients by a server-driven beat clock, with an on-device WAV exporter that measures loudness (LUFS).
- **Labs.** A Deep AI Lab where a neural network (backprop, Adam) trains live in the browser with no ML libraries, a seven-case digital forensics Trace Lab, and a Chain Security Lab that replays the Wormhole and Aurora bridge incidents and asks you to patch the bug.
- **Security by design.** JWT sessions with in-band re-auth, role-based admin with audit log, strict WebSocket decoding, rate limiting, and uploads that pass magic-byte checks, ClamAV, ffprobe and a sandboxed ffmpeg re-encode.

**Stack:** Go (net/http, gorilla/websocket, pgx), PostgreSQL, React 18, TypeScript, Vite, Tailwind, three.js.

---

## About me

I started building websites at 16 and have been moving down the stack ever since: web development, Python, security, and now systems-level work. What keeps me going is wanting to know how things work underneath, not just how to use them.

Security began as curiosity and became bug hunting. Markets pulled me in the same way: I look for repeating patterns across assets and test them against trading concepts. Along the way I picked up deep learning and blockchain.

**Beyond code:** Arabic, French, and English (fluent), Russian (good), Korean (two certificates, above basic). I'm studying English at university and business management at a center.

---

> **Right now:** taking InfiniteWorld to production, and going deeper on system design and low-level security.
