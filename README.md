# Sonos Controller Widget for Übersicht

A full-featured Sonos multi-room audio controller widget for [Übersicht](http://tracesof.net/uebersicht/).

## Features

- **Multi-room control** - View and control all Sonos zones/rooms
- **Playback controls** - Play, pause, next, previous track
- **Volume control** - Visual slider with mute toggle
- **Speaker grouping** - Add/remove speakers from groups with one click
- **Quick Actions** - "Add All Speakers" and "Ungroup All" buttons
- **Browse favorites** - Play your Sonos favorites directly
- **Browse playlists** - Access Sonos playlists
- **Music search** - Search Spotify, Apple Music, Amazon Music, and other configured services
- **Album art display** - Shows current track artwork
- **Now playing info** - Track title, artist, and playback state
- **Collapsible mode** - Minimize to a compact view when not in use
- **Draggable position** - Move the widget anywhere on screen (position persists)

## Prerequisites

This widget requires [node-sonos-http-api](https://github.com/jishi/node-sonos-http-api) running locally.

### Installing node-sonos-http-api

```bash
# Clone the repository
git clone https://github.com/jishi/node-sonos-http-api.git
cd node-sonos-http-api

# Install dependencies
npm install

# Start the server
npm start
```

The server runs on `http://localhost:5005` by default.

**Tip:** To run the server automatically at startup, you can create a LaunchAgent or use a process manager like pm2.

## Installation

1. Install [Übersicht](http://tracesof.net/uebersicht/) if you haven't already

2. Install and start node-sonos-http-api (see Prerequisites above)

3. Download and unzip `sonos-control.widget.zip`

4. Copy `sonos-control.jsx` to your widgets folder:
   ```
   ~/Library/Application Support/Übersicht/widgets/
   ```

5. The widget will auto-discover your Sonos speakers

## Configuration

The default configuration works out of the box if node-sonos-http-api is running on localhost:5005.

To change the API URL, edit the top of `sonos-control.jsx`:

```javascript
// ============ CONFIGURATION ============
const SONOS_API_URL = "http://localhost:5005";
// =======================================
```

## Usage

### Basic Controls

- **Play/Pause** - Click the green play button (toggles between play/pause)
- **Next/Previous** - Skip tracks with the arrow buttons
- **Volume** - Click +/- buttons or click anywhere on the volume bar
- **Mute** - Click the speaker icon to toggle mute

### Speaker Grouping

1. Click the 👥 icon or the "+N" badge on any zone
2. In the group manager, you can:
   - **Add speakers** - Click "Add to Group" on available speakers
   - **Remove speakers** - Click "Remove" on grouped speakers
   - **Add all** - Click "Add All Speakers" to play everywhere
   - **Ungroup all** - Click "Ungroup All" to separate all speakers

### Music Browser

1. Click the 🎵 button in the header
2. Select which room to play to (dropdown at top)
3. Choose a tab:
   - **Favorites** - Your Sonos favorites
   - **Playlists** - Your Sonos playlists
   - **Search** - Search connected music services

### Compact Mode

- Click ▲ to collapse the widget to a minimal view
- Click ▼ to expand back to full view

### Moving the Widget

- Drag the ⋮⋮ handle at the top to reposition
- Position is saved and persists between refreshes

## Troubleshooting

**Widget shows "Sonos Offline"**
- Ensure node-sonos-http-api is running (`npm start` in the repo folder)
- Check that the API is accessible at http://localhost:5005/zones

**"No speakers found"**
- Verify your Sonos speakers are powered on and on the same network
- Restart node-sonos-http-api
- Check your firewall settings

**Search not working**
- Search requires music services configured in node-sonos-http-api
- See [node-sonos-http-api documentation](https://github.com/jishi/node-sonos-http-api#extracting-spotify-credentials) for Spotify setup

**Album art not loading**
- Some radio stations don't provide album art
- Check your network connection

## Requirements

- macOS with Übersicht installed
- [node-sonos-http-api](https://github.com/jishi/node-sonos-http-api) running on localhost:5005
- Sonos speakers on the same network as your Mac

## License

MIT
