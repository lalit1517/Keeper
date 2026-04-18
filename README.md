# Keeper

## 📌 Overview

A decentralized note-taking application built on the Internet Computer Protocol (ICP) with React frontend and Motoko backend. Users can create, view, and manage notes through a clean interface while leveraging blockchain technology for data persistence.

## ✨ Features

- **Note Management**: Create and delete notes with title and content
- **Material UI**: Clean interface using Material-UI components
- **Decentralized Storage**: Notes persist on the Internet Computer blockchain
- **Local Development**: Full-stack development environment with hot reloading

## 🧱 Tech Stack

- **Frontend**: React 16.8 with Material-UI 4.6
- **Backend**: Motoko canister on Internet Computer
- **Build Tools**: Webpack 5 with TypeScript support
- **Development**: DFX 0.12.1 for canister management

## 📂 Project Structure

```
src/
├── keeper/                # Motoko canister
│   └── main.mo            # Backend logic
├── keeper_assets/         # Frontend assets
│   ├── assets/            # Static files
│   └── src/               # React components
│       ├── components/    # UI components
│       │   ├── App.jsx    # Root component
│       │   ├── CreateArea.jsx # Note form
│       │   └── Note.jsx   # Note display
├── declarations/          # Auto-generated interfaces
```

## 📸 Screenshots / Demo

Live demo available at:  
https://xanx2-lyaaa-aaaal-qckia-cai.raw.icp0.io/

## ⚙️ Installation

```bash
npm install
```

## 🚀 Usage

### Development Mode

```bash
npm start
```

### Production Build

```bash
npm run build
```

### Local Deployment

1. Start the Internet Computer replica:
```bash
dfx start --background
```

2. Deploy canisters:
```bash
dfx deploy
```

3. Access the application at:
```
http://localhost:8000?canisterId={asset_canister_id}
```

## 🔮 Future Improvements

- Implement note editing functionality
- Add rich text formatting options
- Enable note categorization with tags
- Improve error handling and user feedback