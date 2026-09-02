# Multi-Timezone Digital Clock

A beautiful, responsive web application that displays the current time in multiple time zones simultaneously. Perfect for tracking time across different locations around the world.

## Features

✨ **Key Features:**
- **Real-time Updates**: Clock updates every second with the current time
- **Multiple Time Zones**: Add and manage clocks for different time zones
- **Preset Shortcuts**: Quick-add buttons for popular cities (New York, London, Paris, Tokyo, Dubai, Sydney, Singapore, Los Angeles)
- **Custom Time Zones**: Enter any valid IANA timezone identifier
- **Persistent Storage**: Your selected time zones are saved in browser localStorage
- **Responsive Design**: Works beautifully on desktop, tablet, and mobile devices
- **Remove Clocks**: Delete any timezone clock with a single click
- **Date Display**: Shows the current date along with the time
- **Beautiful UI**: Modern gradient design with smooth animations

## How to Use

1. **Open the Application**: Open `index.html` in your web browser
2. **Add a Time Zone**:
   - Click on any preset city button (New York, London, Tokyo, etc.)
   - OR type a timezone in the input field and click "Add Timezone"
3. **Custom Time Zones**: Use IANA timezone identifiers like:
   - `America/New_York`
   - `Europe/London`
   - `Asia/Tokyo`
   - `Australia/Sydney`
   - `America/Los_Angeles`
4. **Remove a Clock**: Click the × button on any clock card to remove it
5. **Your Selections**: All your selected time zones are automatically saved

## Valid Timezone Identifiers

The application uses IANA timezone identifiers. Here are some examples:

### North America
- `America/New_York`
- `America/Chicago`
- `America/Denver`
- `America/Los_Angeles`
- `America/Anchorage`
- `Pacific/Honolulu`
- `America/Toronto`
- `America/Mexico_City`

### Europe
- `Europe/London`
- `Europe/Paris`
- `Europe/Berlin`
- `Europe/Madrid`
- `Europe/Rome`
- `Europe/Amsterdam`
- `Europe/Moscow`
- `Europe/Istanbul`

### Asia
- `Asia/Tokyo`
- `Asia/Shanghai`
- `Asia/Hong_Kong`
- `Asia/Singapore`
- `Asia/Bangkok`
- `Asia/Dubai`
- `Asia/Kolkata`
- `Asia/Bangkok`
- `Asia/Seoul`

### Australia & Pacific
- `Australia/Sydney`
- `Australia/Melbourne`
- `Australia/Brisbane`
- `Pacific/Auckland`
- `Pacific/Fiji`

## Technical Details

### Files Included
- **index.html**: Main HTML structure
- **styles.css**: Beautiful styling and responsive design
- **script.js**: Clock logic and timezone management

### Technologies Used
- HTML5
- CSS3 (Flexbox, Grid, Gradients)
- Vanilla JavaScript (ES6+)
- Browser Local Storage API
- Intl API for timezone support

### Browser Compatibility
Works in all modern browsers that support:
- ES6 JavaScript
- CSS Grid and Flexbox
- Intl.DateTimeFormat API
- Local Storage

## Features Explained

### Clock Card
Each timezone displays:
- Timezone name
- Current time in HH:MM:SS format
- Current date with day of week
- Remove button (×)

### Preset Buttons
Quick-add buttons for 8 major cities across the globe

### Local Storage
Selected time zones are automatically saved to browser storage and restored when you revisit the page

### Error Handling
Invalid timezone identifiers show "Invalid TZ" and persist briefly to alert the user

## Customization

You can customize this application by:
1. **Change Default Timezones**: Edit the `loadFromStorage()` method in `script.js`
2. **Add More Presets**: Add more buttons in the `preset-buttons` div in `index.html`
3. **Modify Colors**: Edit the gradient colors in `styles.css`
4. **Change Update Frequency**: Modify the `1000` millisecond interval in `script.js`

## Tips

- Use the browser's developer tools (F12) to test different timezones
- The application automatically handles daylight saving time based on each timezone
- The clock updates in real-time and automatically handles timezone transitions
- All data is stored locally in your browser; no server communication is required

## License

This project is open source and available for personal and educational use.

---

Enjoy tracking time across the world! ⏰🌍
