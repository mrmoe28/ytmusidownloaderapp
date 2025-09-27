# YouTube Music Downloader Pro - Desktop Apps

Professional-grade desktop applications for downloading and converting YouTube music videos to high-quality audio files.

## 🚀 Available Apps

### Tauri App (Recommended)
- **Location**: `tauri-app/tauri-project/`
- **Technology**: Rust backend + React frontend
- **Benefits**: Smaller bundle size, better performance, enhanced security
- **Platforms**: macOS, Windows, Linux

### Electron App
- **Location**: `electron-app/`
- **Technology**: Node.js backend + React frontend
- **Benefits**: Mature ecosystem, extensive compatibility
- **Platforms**: macOS, Windows, Linux

## ✨ Key Features

- 🎵 High-quality audio downloads (MP3, FLAC)
- 🚀 Real-time download progress tracking
- 📁 USB drive integration and file management
- 🎨 Modern, responsive UI with dark/light themes
- 🔗 **Landing page integration** via custom protocol
- 🔐 **Authentication sync** with web dashboard
- 💾 Cross-platform compatibility

## 🌐 Landing Page Integration

These desktop apps work seamlessly with the [YouTube Music Downloader Pro Landing Page](../YouTube-Music-Downloader-Pro-Installer):

1. **User signs up** on the landing page
2. **Downloads desktop app** from releases
3. **Clicks download** on landing page → **launches desktop app automatically**
4. **Authentication carries over** from web to desktop

### Protocol Communication
- Custom protocol: `ytmusicdownloader://`
- Automatic app detection and launching
- Secure token-based authentication

## 🛠️ Development

### Tauri App
```bash
cd tauri-app/tauri-project
npm install
npm run dev              # Start development
npm run tauri build      # Build for distribution
```

### Electron App
```bash
cd electron-app
npm install
npm run dev              # Start development
npm run dist            # Build for distribution
```

## 📦 Distribution

Built applications are available in the `builds/` directory and distributed via GitHub Releases.

### Download Options
- **DMG** (macOS)
- **MSI/EXE** (Windows)
- **DEB/AppImage** (Linux)

## 🔧 Requirements

### For Tauri Development
- **Rust** (latest stable)
- **Node.js** 18+
- **npm** or **yarn**

### For Electron Development
- **Node.js** 18+
- **npm** or **yarn**

## 🔗 Related Repositories

- **[Landing Page](../YouTube-Music-Downloader-Pro-Installer)** - Next.js marketing site with authentication
- **Integration** - Seamless web-to-desktop user experience

## 📄 Documentation

- **[Features Documentation](./FEATURES_DOCUMENTATION.md)** - Comprehensive feature list
- **[Development Guide](./CLAUDE.md)** - Development instructions and architecture

## 🔐 Security & Privacy

- ✅ No data collection or tracking
- ✅ Local processing only
- ✅ Secure authentication via landing page
- ✅ Sandboxed execution (Tauri)
- ✅ Context isolation (Electron)

## 📈 Getting Started

1. **Choose your preferred app** (Tauri recommended for new users)
2. **Follow development setup** for your chosen technology
3. **Test integration** with the landing page repository
4. **Build and distribute** your application

---

**Made with ❤️ using Rust, React, and modern web technologies**