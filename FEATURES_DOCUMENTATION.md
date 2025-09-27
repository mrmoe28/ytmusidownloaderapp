# YouTube Music Downloader Pro - Desktop Apps Features Documentation

## Project Overview

YouTube Music Downloader Pro Desktop Apps is a professional-grade desktop application suite designed for downloading and converting YouTube music videos to high-quality audio files. This repository contains:

1. **Tauri Desktop App** (`tauri-app/`) - Cross-platform native desktop application using Rust backend
2. **Electron Desktop App** (`electron-app/`) - Alternative desktop application with Node.js backend

**Note**: This repository was separated from the main landing page to allow independent development and deployment of desktop applications. The landing page handles authentication and subscription management.

---

## Core Features

### 1. YouTube Music Downloading

#### Video Information Extraction
- **URL Validation**: Automatic validation of YouTube URLs (youtube.com, youtu.be)
- **Metadata Extraction**: Retrieves comprehensive video information including:
  - Title and description
  - Duration and uploader information
  - Thumbnail images
  - Video quality options
- **Real-time Processing**: Instant video information retrieval using yt-dlp

#### Audio Quality Options
- **320kbps MP3**: High-quality audio with balanced file size
- **256kbps MP3**: Good quality with smaller file size
- **FLAC**: Lossless audio format for audiophiles
- **Metadata Preservation**: Embeds song titles, artist names, and album artwork

#### Download Management
- **Progress Tracking**: Real-time download progress with speed and ETA
- **Batch Downloads**: Support for multiple simultaneous downloads
- **Error Handling**: Comprehensive error reporting and retry mechanisms
- **File Organization**: Automatic file naming and organization

### 2. User Interface Features

#### Modern Design
- **Dark/Light Theme**: Toggle between dark and light modes
- **Responsive Layout**: Adapts to different screen sizes
- **Card-based Interface**: Clean, organized layout with intuitive navigation
- **Real-time Updates**: Live progress indicators and status updates

#### User Experience
- **Drag & Drop**: Support for URL input via drag and drop
- **Keyboard Shortcuts**: Enter key for quick URL processing
- **Visual Feedback**: Loading states, progress bars, and status icons
- **Error Messages**: Clear, actionable error messages

### 3. File Management

#### Output Configuration
- **Custom Output Folders**: User-selectable download destinations
- **Folder Browser**: Native file system dialog integration
- **Path Validation**: Automatic path validation and error handling
- **Default Locations**: Smart default folder selection

#### USB Drive Integration
- **Automatic Detection**: Cross-platform USB drive detection
- **Drive Information**: Display drive names, paths, and capacity
- **One-click Transfer**: Direct file copying to USB drives
- **Platform Support**: macOS, Windows, and Linux compatibility

### 4. Landing Page Integration

#### Protocol Communication
Both apps register the `ytmusicdownloader://` protocol to receive launch commands from the web landing page:

```
ytmusicdownloader://launch?user=USER_TOKEN&action=download&url=VIDEO_URL
```

#### Authentication Flow
1. User authenticates on landing page (separate repository)
2. Landing page detects installed app via protocol ping
3. User clicks download → launches app with authentication token
4. App validates token against landing page API
5. App maintains authenticated session for downloads

#### Subscription Management
- **Token Validation**: Secure authentication token verification
- **Usage Tracking**: Real-time download count monitoring
- **Subscription Status**: Pro vs Free tier feature access
- **API Integration**: Communication with landing page subscription service

---

## Technical Capabilities

### 1. Desktop Application Architecture

#### Tauri Implementation
- **Rust Backend**: High-performance, memory-safe backend
- **React Frontend**: Modern, responsive user interface
- **Native Performance**: Optimized for speed and efficiency
- **Small Bundle Size**: Minimal resource footprint
- **Security**: Sandboxed execution with controlled permissions
- **Protocol Handling**: Native `ytmusicdownloader://` protocol registration

#### Electron Implementation
- **Node.js Backend**: JavaScript-based main process
- **IPC Communication**: Secure inter-process communication
- **Context Isolation**: Enhanced security with context bridge
- **Cross-platform**: Windows, macOS, and Linux support
- **Protocol Handling**: System protocol registration and file association

### 2. API Integration

#### YouTube Processing
- **yt-dlp Integration**: Industry-standard YouTube downloader
- **Command-line Interface**: Direct system command execution
- **Progress Parsing**: Real-time output parsing and progress tracking
- **Error Handling**: Comprehensive error capture and reporting

#### Landing Page API
- **REST API Integration**: HTTP client for authentication verification
- **Bearer Token Authentication**: Secure API communication
- **Subscription Status**: Real-time subscription checking
- **Usage Tracking**: Download count synchronization

### 3. File System Operations

#### Cross-platform Support
- **macOS**: `/Volumes/` directory scanning for USB drives
- **Windows**: WMI queries for removable drive detection
- **Linux**: `/proc/mounts` and `lsblk` for device enumeration
- **Path Handling**: Platform-specific path normalization

#### File Operations
- **Streaming Copy**: Efficient file transfer using streams
- **Progress Monitoring**: Real-time copy progress tracking
- **Error Recovery**: Robust error handling and retry logic
- **Permission Handling**: Proper file system permission management

---

## Architecture Overview

### 1. Technology Stack

#### Frontend Technologies
- **React 18+**: Modern React with hooks and functional components
- **TypeScript**: Type-safe development with comprehensive interfaces
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Lucide React**: Consistent icon library across all components
- **Vite**: Fast build tool and development server

#### Backend Technologies
- **Rust (Tauri)**: High-performance system programming with Tauri v2
- **Node.js (Electron)**: JavaScript runtime for desktop apps
- **IPC Communication**: Secure inter-process communication
- **Protocol Registration**: Custom URL scheme handling

#### Build Tools
- **electron-builder**: Electron app packaging and distribution
- **Tauri CLI**: Tauri app building and bundling
- **Vite**: Frontend build tool and bundler
- **TypeScript Compiler**: Type checking and compilation

### 2. Project Structure

#### Tauri App (`tauri-app/`)
```
tauri-project/
├── src/ (React frontend)
│   ├── App.tsx
│   ├── components/
│   └── lib/
├── src-tauri/ (Rust backend)
│   ├── src/
│   │   ├── main.rs
│   │   └── lib.rs
│   ├── Cargo.toml
│   └── tauri.conf.json
└── package.json
```

#### Electron App (`electron-app/`)
```
electron-app/
├── src/
│   ├── main.js (Main process)
│   └── preload.js (Preload script)
├── renderer/ (React frontend)
│   ├── src/
│   │   ├── App.tsx
│   │   └── components/
│   └── package.json
└── package.json
```

### 3. Key Dependencies

#### Core Dependencies
- **yt-dlp**: YouTube video downloading and processing
- **uuid**: Unique identifier generation
- **electron-store**: Persistent data storage (Electron)
- **reqwest**: HTTP client for API communication (Tauri)
- **serde**: Serialization and deserialization (Tauri)

#### UI Dependencies
- **@radix-ui**: Accessible UI component primitives
- **class-variance-authority**: Component variant management
- **clsx**: Conditional class name utility
- **tailwind-merge**: Tailwind CSS class merging

---

## Development Workflow

### 1. Development Commands

#### Tauri App
```bash
cd tauri-app/tauri-project
npm run dev              # Start frontend dev server
npm run tauri dev        # Start Tauri development mode
npm run build            # Build frontend
npm run tauri build      # Build desktop app bundles
```

#### Electron App
```bash
cd electron-app
npm run dev              # Start development with hot reload
npm run dev:renderer     # Start renderer dev server only
npm run build           # Build renderer and create distribution
npm run dist           # Create distributable packages
```

### 2. Build and Distribution

#### Desktop App Distribution
- **Tauri**: Creates native bundles for macOS (.app, .dmg), Windows (.exe, .msi), Linux (.deb, .appimage)
- **Electron**: Uses electron-builder for cross-platform distribution
- **Code Signing**: Automatic code signing for macOS and Windows
- **GitHub Releases**: Automated release creation and asset upload

#### Protocol Registration
- **Custom Protocol**: `ytmusicdownloader://` registered during installation
- **File Association**: `.ytdl` files associated with the application
- **System Integration**: Proper desktop environment integration

---

## Integration with Landing Page

### 1. Authentication Flow
1. User signs up/logs in on landing page (separate repository)
2. Landing page provides download interface
3. When user clicks download, landing page:
   - Checks if desktop app is installed via protocol ping
   - If installed: launches app with authentication token
   - If not installed: prompts to download app

### 2. Protocol Communication
```javascript
// Landing page detection
function detectApp() {
    return new Promise((resolve) => {
        const iframe = document.createElement('iframe');
        iframe.style.display = 'none';
        iframe.src = 'ytmusicdownloader://ping';
        document.body.appendChild(iframe);

        setTimeout(() => {
            document.body.removeChild(iframe);
            resolve(true); // App detected
        }, 1000);
    });
}

// Launch app with parameters
function launchApp(userToken, videoUrl) {
    window.location.href = `ytmusicdownloader://launch?user=${userToken}&url=${videoUrl}`;
}
```

### 3. Token Validation
Both desktop apps validate authentication tokens by making API calls to the landing page backend to verify user subscription status and download permissions.

---

## Security and Privacy

### 1. Data Protection
- **No Data Collection**: No personal data stored or transmitted beyond authentication
- **Local Processing**: All downloads processed locally on user's machine
- **Secure Communication**: HTTPS for all API communications with landing page
- **Privacy First**: Minimal data exchange, maximum user privacy

### 2. Application Security
- **Sandboxed Execution**: Restricted system access (especially Tauri)
- **Context Isolation**: Secure IPC communication (Electron)
- **Input Validation**: Comprehensive input sanitization
- **Protocol Security**: Secure custom protocol handling

---

## Future Roadmap

### 1. Planned Features
- **Playlist Support**: Download entire YouTube playlists
- **Queue Management**: Advanced batch processing with priority
- **Auto-Updates**: Built-in update mechanism
- **Enhanced Metadata**: Advanced file tagging and organization

### 2. Technical Improvements
- **Performance Optimization**: Faster download processing
- **UI/UX Enhancements**: Improved user interface design
- **Better Integration**: Enhanced landing page communication
- **Cross-platform**: Improved Linux support and mobile apps

---

## Related Repositories

- **Landing Page**: YouTube-Music-Downloader-Pro-Installer - Next.js landing page with authentication and subscription management
- **Integration**: Both repositories work together to provide seamless user experience from web to desktop

## Conclusion

The YouTube Music Downloader Pro desktop applications provide a powerful, secure, and user-friendly solution for YouTube music downloading. The separation from the landing page allows for independent development while maintaining seamless integration through custom protocols and API communication.