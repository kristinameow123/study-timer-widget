## About

Study Timer is a lightweight desktop application built to make study sessions easier to manage. It combines a simple timer experience with a playful, retro-inspired interface.

Built as a personal project using Tauri, TypeScript, and Rust.

## Tech Stack

| Technology | Purpose |
|---|---|
| Tauri 2 | Desktop application framework |
| TypeScript | Frontend logic |
| Vite | Development and build tooling |
| Rust | Backend functionality |

## Getting Started

### Prerequisites

- Node.js
- npm
- Rust and Cargo
- Tauri prerequisites for your operating system

### Installation

```bash
git clone YOUR_REPOSITORY_URL
cd study-timer-widget
npm install
```

### Run in Development

```bash
npm run tauri dev
```

### Build

```bash
npm run tauri build
```

The generated application bundles can be found in `src-tauri/target/release/bundle/`.

## Project Structure

```text
study-timer-widget/
├── src/
├── src-tauri/
├── public/
├── package.json
└── vite.config.ts
```
