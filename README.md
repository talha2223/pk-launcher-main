# PK Launcher - Advanced Minecraft Launcher

[![GitHub stars](https://img.shields.io/github/stars/talha2223/pk-launcher-official.svg?style=social&label=Star)](https://github.com/talha2223/pk-launcher-official)
[![GitHub forks](https://img.shields.io/github/forks/talha2223/pk-launcher-official.svg?style=social&label=Fork)](https://github.com/talha2223/pk-launcher-official/fork)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Website](https://img.shields.io/badge/Website-Live-brightgreen.svg)](https://pk-launcher-og.web.app)

A next-generation Minecraft launcher built with Rust, featuring advanced mod management, cross-instance synchronization, and a modern web interface.

## Features

### Desktop Application
- **Instance Management**: Organize and manage multiple Minecraft instances with advanced filtering
- **Cross-Instance Sync**: Seamlessly sync saves, settings, and resource packs across instances
- **Smart Mod Management**: Automatic mod deduplication using hard links (saves up to 80% storage)
- **Secure Authentication**: Platform keyring integration for Microsoft, Mojang, and offline accounts
- **Custom Game Output**: Advanced console with syntax highlighting and filtering
- **Integrated Mod Browser**: Browse and install mods directly from Modrinth API
- **Performance Optimization**: Java optimization and memory management
- **Automatic Updates**: Keep Minecraft, mods, and launcher updated

### Web Interface
- **Modern Design**: Glassmorphism UI with animated particle background
- **Firebase Authentication**: Secure login with email, Google, and GitHub
- **Real-time Status**: Monitor launcher status and manage instances remotely
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Interactive Features**: Cursor-interactive animations and smooth transitions

## Project Structure

This project consists of three main repositories:

### [pk-launcher-official](https://github.com/talha2223/pk-launcher-official)
The main desktop application written in Rust.
- **Language**: Rust
- **Framework**: Custom UI framework based on Zed Editor's GPUI
- **Size**: ~54,847 files
- **Features**: Complete launcher functionality

### [pk-launcher-website](https://github.com/talha2223/pk-launcher-website)
The official website and web interface.
- **Technologies**: HTML5, CSS3, JavaScript, Firebase
- **Features**: Authentication, launcher integration, status monitoring
- **Live Site**: https://pk-launcher-og.web.app

### [pk-launcher-main](https://github.com/talha2223/pk-launcher-main) (Current)
Main project repository with documentation and links.

## Quick Start

### Desktop Application
```bash
# Clone the desktop application
git clone https://github.com/talha2223/pk-launcher-official.git
cd pk-launcher-official

# Build the application
cargo build --release

# Run the launcher
./target/release/pandora_launcher.exe  # Windows
./target/release/pandora_launcher      # Linux/macOS
```

### Website
```bash
# Clone the website
git clone https://github.com/talha2223/pk-launcher-website.git
cd pk-launcher-website

# Install dependencies
npm install

# Start development server
npm start

# Deploy to Firebase
firebase deploy
```

## System Requirements

### Desktop Application
- **Windows**: Windows 10+ 
- **macOS**: macOS 10.15+
- **Linux**: Ubuntu 18.04+
- **Java**: Java 17 or later (bundled with installer)
- **RAM**: 4GB minimum (8GB recommended)
- **Storage**: 2GB available space

### Website
- Modern web browser (Chrome 80+, Firefox 75+, Safari 13+, Edge 80+)
- Internet connection for Firebase services

## Download

### Latest Releases
- [Windows](https://github.com/talha2223/pk-launcher-official/releases) - ~50 MB
- [macOS](https://github.com/talha2223/pk-launcher-official/releases) - ~55 MB  
- [Linux](https://github.com/talha2223/pk-launcher-official/releases) - ~48 MB

### Web Interface
Visit [pk-launcher-og.web.app](https://pk-launcher-og.web.app) for the web interface.

## Architecture

### Desktop Application
```
crates/
  backend/          # Core launcher logic
  frontend/         # User interface
  auth/            # Authentication handling
  schema/          # Data structures
  bridge/          # Communication layer
```

### Web Interface
```
website/
  index.html       # Main page
  style.css        # Styling and animations
  app.js           # Main application logic
  web-animation.js # Particle effects
  firebase-config.js # Firebase configuration
  launcher-integration.js # Desktop integration
```

## API Integration

The desktop application exposes a REST API for web integration:

- `GET /api/status` - Check launcher status
- `GET /api/instances` - Get all instances
- `POST /api/instances/{id}/launch` - Launch instance
- `GET /api/settings` - Get launcher settings
- WebSocket: `ws://localhost:8080/ws` - Real-time updates

## Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

- **Documentation**: [Wiki](https://github.com/talha2223/pk-launcher-official/wiki)
- **Issues**: [GitHub Issues](https://github.com/talha2223/pk-launcher-official/issues)
- **Discussions**: [GitHub Discussions](https://github.com/talha2223/pk-launcher-official/discussions)
- **Email**: support@pk-launcher.com

## Acknowledgments

- [Zed Editor](https://github.com/zed-industries/zed) - UI framework inspiration
- [Modrinth](https://modrinth.com/) - Mod API integration
- [Firebase](https://firebase.google.com/) - Authentication and hosting
- The Rust community for excellent tools and libraries

## Roadmap

- [ ] Plugin system support
- [ ] CurseForge integration
- [ ] Multiplayer server management
- [ ] Resource pack manager
- [ ] Custom themes and skins
- [ ] Mobile companion app
- [ ] Cloud save synchronization

---

**PK Launcher** - Built with passion for the Minecraft community.
