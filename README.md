# Leads Tracker - Chrome Extension

A lightweight Chrome extension for saving and managing URLs and leads. Perfect for keeping track of important links, research pages, or potential business leads while browsing.

![Interface Screenshot](interface.png)

## Features

- 💾 **Save Input**: Manually enter and save any URL or text
- 🔖 **Save Tab**: Quickly save the current tab's URL with one click
- 📋 **Persistent Storage**: All leads are saved in local storage and persist across browser sessions
- 🔗 **Clickable Links**: Saved URLs open in new tabs for easy access
- 🗑️ **Delete All**: Double-click to clear all saved leads

## Installation

### Development Mode

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd v2-Chrome-Browser
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Build the extension:
   ```bash
   npm run build
   ```

4. Load the extension in Chrome:
   - Open Chrome and navigate to `chrome://extensions/`
   - Enable "Developer mode" (toggle in top right)
   - Click "Load unpacked"
   - Select the project directory

### Local Development

To run the development server:
```bash
npm start
```

## Usage

1. Click the extension icon in your Chrome toolbar
2. **Save Input**: Type or paste a URL in the input field and click "SAVE INPUT"
3. **Save Tab**: Click "SAVE TAB" to save the currently active tab's URL
4. **View Leads**: All saved leads appear as clickable links below
5. **Delete All**: Double-click "DELETE ALL" to clear all saved leads

## Technologies Used

- **Manifest V3**: Latest Chrome extension manifest version
- **Vanilla JavaScript**: Pure JS, no frameworks
- **Local Storage**: Browser-based persistent storage
- **Vite**: Fast build tool and development server

## Permissions

This extension requires:
- `tabs`: To access and save the current tab's URL

## License

MIT
