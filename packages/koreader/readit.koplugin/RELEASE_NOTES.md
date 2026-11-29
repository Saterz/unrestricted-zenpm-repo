# 0.0.2 · 2026-01-12

# Changelog

#### Localization

- **English Translation**: All plugin text and UI elements are now in English

#### Highlights Sync

- **Manual Highlight Sync**: Added "Send to Read It" option in the text selection context menu
  - Send individual highlights to the Read It API
  - Visual feedback of sync status
  - Highlights are sent with complete metadata (book, page, chapter, date)

- **Auto Sync Highlights**: New configuration option for automatic synchronization
  - Checkbox in the plugin configuration menu
  - When enabled, highlights are automatically sent when created
  - When disabled, the manual button is used instead
  - Configuration persists between sessions

#### Highlight Data Structure

Highlights sent to the API include:

- `book_hash`: Partial MD5 of the book for identification
- `device_code`: User/device code
- `highlight_text`: Selected text
- `chapter`: Current chapter (if available)
- `page`: Page number
- `created_at`: Timestamp in ISO 8601 format

### 📝 Usage

1. **Configure Auto Sync**:
   - Open "Read It" menu
   - Toggle "Auto sync highlights"
   - Close and reopen the book to apply changes

<img width="549" height="235" alt="Captura de pantalla 2026-01-12 111535" src="https://github.com/user-attachments/assets/2f2ad77c-b4df-48e1-8a45-1ec96dfd4cdf" />


2. **Manual Usage** (when auto-sync is disabled):
   - Select text in the book
   - Choose "Send to Read It" from the context menu
   - Wait for sync confirmation

<img width="493" height="256" alt="Captura de pantalla 2026-01-12 111826" src="https://github.com/user-attachments/assets/6db9bc30-0ff0-4861-bc7c-67ef5b2b29a6" />


### 🐛 Known Issues

- Book restart required after changing auto-sync configuration

# v.0.0.1 · 2025-12-24

# Read It KOReader Plugin - Release Notes

## Version 1.0.0 - Initial Release

**Release Date**: December 23, 2025

I am excited to announce the first official release of the Read It KOReader Plugin! This plugin seamlessly integrates with the [Read-It web application](https://read-it-blush.vercel.app/) to help you track your reading habits, manage your book library, and analyze your reading progress across multiple devices.

---

## 🎉 What's New

### Core Features

- **Automatic Synchronization**: Your reading statistics are automatically synced when you save settings or close documents
- **Reading Session Tracking**: Detailed recording of reading sessions including page numbers, duration, and timestamps
- **Multi-device Support**: Use a unique user code to sync reading data across multiple e-readers
- **Book Metadata Sync**: Complete synchronization of book information including title, authors, total pages, and reading progress
- **Manual Sync Option**: Trigger synchronization manually at any time through the plugin menu
- **Google Books Integration**: Link your local books with Google Books entries for enhanced metadata
- **Device-Specific Tracking**: Option to use device-specific identifiers as a fallback when no user code is configured

### User Interface

- **Intuitive Menu Interface**: Access all plugin features through the KOReader Tools menu
- **User Code Configuration**: Easy-to-use dialog for setting up your user code from the Read-It app
- **Book Selection Dialog**: Browse and select books from your cloud library to link with local files
- **Status Messages**: Clear feedback messages for all operations

### Technical Highlights

- **Efficient API Communication**: RESTful API integration with the Read-It backend
- **Robust Error Handling**: Comprehensive error detection and user feedback
- **Debug Mode**: Development mode for testing with local API endpoints
- **Lightweight Design**: Minimal performance impact on reading experience

---

## 📚 Data Synchronization

The plugin synchronizes the following data with the Read-It web application:

### Book Information
- Title
- Author(s)
- Total page count
- MD5 hash for unique identification

### Reading Statistics
- Total reading time
- Total pages read
- Last opened timestamp
- Current reading progress

### Reading Sessions
- Page number when session started
- Session start time
- Session duration
- Total pages at session time

---

## 🚀 Getting Started

### Installation

1. Download the latest release
2. Copy the `readit.koplugin` folder to your KOReader's plugins directory
3. Restart KOReader
4. Access the plugin from **Tools → Read It**

### Initial Configuration

1. Open any book in KOReader
2. Navigate to **Tools → Read It**
3. Select **"Configure user code"**
4. Enter the code generated from the [Read-It web app](https://read-it-blush.vercel.app/)
5. Click **"Save"**

### First Sync

1. Open a book you want to track
2. Go to **Tools → Read It → Select book**
3. Choose the corresponding book from your cloud library
4. Start reading - your progress will sync automatically!

---

## 🔧 Requirements

- **KOReader**: Version 2021.04 or later (recommended)
- **Internet Connection**: Required for synchronization
- **Read-It Account**: Free account at [read-it-blush.vercel.app](https://read-it-blush.vercel.app/)

---

## 📖 Menu Options

Access these features from **Tools → Read It**:

- **Device/User ID**: View your current identifier (read-only)
- **Configure user code**: Set up or change your user code
- **Select book**: Link the current book with a Google Books entry
- **Sync statistics now**: Manually trigger synchronization

---

## 🐛 Known Issues

None reported for this initial release. Please report any issues on our [GitHub Issues page](https://github.com/AgustinGalante19/readit.koplugin/issues).

---

## 🤝 Contributing

We welcome contributions! Please feel free to submit pull requests or open issues on our GitHub repository.

---

## 📝 License

This plugin is open source. Please refer to the LICENSE file for details.

---

## 🔗 Links

- **Web Application**: [https://read-it-blush.vercel.app/](https://read-it-blush.vercel.app/)
- **GitHub Repository**: [https://github.com/AgustinGalante19/readit.koplugin](https://github.com/AgustinGalante19/readit.koplugin)
- **KOReader**: [https://koreader.rocks/](https://koreader.rocks/)

---

## 💬 Support

If you encounter any issues or have questions:

1. Check the [README.md](README.md) for detailed documentation
2. Open an issue on GitHub
3. Visit the Read-It web application for additional help

---

## 🙏 Acknowledgments

Special thanks to:
- The KOReader team for their excellent e-reader platform
- The Read-It web application developers
- All early testers and contributors

---

**Enjoy tracking your reading journey with Read It!** 📚✨
