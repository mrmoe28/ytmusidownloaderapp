# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the **YouTube Music Downloader Pro Desktop Apps** repository containing:
1. **Tauri Desktop App** (`tauri-app/tauri-project/`) - Cross-platform desktop application using Rust backend
2. **Electron Desktop App** (`electron-app/`) - Alternative Electron-based desktop application using Node.js

**Note**: This repository was separated from the main landing page repository to allow independent development and deployment of desktop applications.

## Development Commands

### Tauri App (`tauri-app/tauri-project/`)
```bash
# Development
cd tauri-app/tauri-project
npm run dev              # Start frontend dev server
npm run tauri dev        # Start Tauri development mode

# Build
npm run build            # Build frontend
npm run tauri build      # Build desktop app bundles

# Dependencies
npm install              # Install frontend dependencies
cargo install tauri-cli  # Install Tauri CLI (if not installed)
```

### Electron App (`electron-app/`)
```bash
# Development
cd electron-app
npm run dev              # Start development with hot reload
npm run dev:renderer     # Start renderer dev server only
npm start               # Start Electron in production mode

# Build & Distribution
npm run build           # Build renderer and create distribution
npm run build:renderer  # Build renderer only
npm run dist           # Create distributable packages
npm run pack           # Pack without creating installer
```

## Architecture Overview

### Tauri App Architecture
- **Frontend**: React 18 + TypeScript + Vite + Tailwind CSS
- **Backend**: Rust with Tauri v2 framework
- **Plugins**: File system, dialog, HTTP, opener, deep-link
- **Build**: Uses Vite for frontend, Cargo for backend
- **Security**: CSP disabled, scoped plugin permissions
- **Protocol**: Registers `ytmusicdownloader://` for web integration

### Electron App Architecture
- **Main Process**: `src/main.js` - Window management, app lifecycle
- **Preload**: `src/preload.js` - Secure context bridge
- **Renderer**: React + TypeScript + Vite in `renderer/` directory
- **Build**: electron-builder for packaging
- **Storage**: electron-store for app settings
- **Protocol**: Handles `ytmusicdownloader://` protocol and `.ytdl` files

## Landing Page Integration

### Protocol Communication
Both apps register the `ytmusicdownloader://` protocol to receive launch commands from the web landing page:

```
ytmusicdownloader://launch?user=USER_TOKEN&action=download&url=VIDEO_URL
```

### Authentication Flow
1. User authenticates on landing page (Clerk OAuth)
2. Landing page detects installed app via protocol ping
3. User clicks download → launches app with authentication token
4. App validates token against landing page API
5. App maintains authenticated session for downloads

### File Association
Apps also register as handlers for `.ytdl` files for alternative integration method.

## Environment Configuration

### Tauri App
- Frontend dev server: `http://localhost:1420`
- Protocol: `ytmusicdownloader://`
- No special environment variables required
- Rust dependencies managed by Cargo

### Electron App
- Renderer dev server: `http://localhost:3000`
- Main process watches for renderer server
- Uses concurrently for parallel development
- Protocol: `ytmusicdownloader://`

## Development Workflow

### Working with Desktop Apps
1. Both apps have similar React frontends - changes in one can often be adapted to the other
2. Main functionality is in `App.tsx` for both projects
3. Use appropriate dev commands based on which app you're working on
4. Test cross-platform compatibility for Tauri, focus on Node.js compatibility for Electron
5. Test protocol integration with landing page during development

### Cross-App Development
- UI components and styling patterns can be shared between apps
- Business logic for YouTube downloading is implemented differently in each app
- Protocol handling should be consistent between both implementations

## Build and Deployment

### Distribution Strategy
- **Tauri**: Creates native bundles for macOS (.app, .dmg), Windows (.exe, .msi), Linux (.deb, .appimage)
- **Electron**: Uses electron-builder for similar cross-platform distribution
- **Releases**: Use GitHub Releases for distribution
- **Auto-updates**: Consider implementing auto-update functionality

### Build Outputs
All distribution files are placed in the `builds/` directory for easy access and release preparation.

## Testing Strategy

### Desktop Apps
- No test frameworks currently configured
- Manual testing required for download functionality
- Cross-platform testing needed for distributions
- **Protocol testing**: Test integration with landing page
- **Authentication testing**: Verify token validation and session management

## Common Issues and Solutions

### Desktop Development
- Ensure native dependencies are installed (Rust for Tauri, Node.js for Electron)
- Port conflicts: Tauri uses 1420, Electron renderer uses 3000
- Permission issues: Check Tauri plugin configurations
- **Protocol registration**: Ensure proper protocol handling on all platforms

### Integration Issues
- **Protocol conflicts**: Only one app can handle the protocol at a time
- **Token validation**: Ensure landing page API is accessible from desktop apps
- **Cross-platform protocol**: Different OS behavior for protocol handling

## Related Repositories

- **Landing Page**: [YouTube-Music-Downloader-Pro-Installer](../YouTube-Music-Downloader-Pro-Installer) - Next.js landing page with authentication
- **Integration**: Both repositories work together to provide seamless user experience from web to desktop