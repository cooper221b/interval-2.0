# Interval World Exchange Map

A beautiful, interactive one-page web application that displays all Interval World timeshare exchange locations on a world map.

## Features

- 🌍 **Interactive World Map**: Explore all available exchange locations worldwide
- 📍 **Hover Tooltips**: Hover over any location to see:
  - Resort/Hotel name
  - City and country
  - Distance to nearest international airport
- 🔍 **Real-time Search**: Filter locations by resort name, city, or country
- 📊 **Live Statistics**: See total resorts and currently visible locations
- 📱 **Responsive Design**: Works on desktop, tablet, and mobile devices

## Quick Start

1. Open `interval-world-map.html` in any modern web browser
2. Explore the map by:
   - Hovering over markers to see resort details
   - Clicking markers for persistent popups
   - Using the search box to filter locations
   - Zooming and panning the map

## Adding Your Own Data

The app currently includes sample resort data. To add real Interval World locations:

### Method 1: Manual Entry

Edit the `resorts` array in `interval-world-map.html` (around line 211):

```javascript
const resorts = [
    {
        name: "Your Resort Name",
        city: "City Name",
        country: "Country",
        lat: 12.3456,  // Latitude
        lng: -78.9012,  // Longitude
        airportDistance: "XX km from Airport Name"
    },
    // Add more resorts...
];
```

### Method 2: Using Browser DevTools with Interval World

1. Log into your Interval World account
2. Navigate to the Resort Directory
3. Open browser DevTools (F12)
4. Use the Network tab to inspect API calls for resort data
5. Extract location information and add to the resorts array

### Finding Coordinates

For each resort, you can find coordinates using:
- Google Maps: Right-click on location → Click coordinates to copy
- [LatLong.net](https://www.latlong.net/)
- Resort's official website (sometimes in contact info)

### Calculating Airport Distances

Use Google Maps to:
1. Search for the resort location
2. Get directions from nearest international airport
3. Note the distance

## Customization

### Changing Colors

Edit the CSS gradient in the header (line 23):
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Changing Map Style

Replace the tile layer URL (line 363) with alternatives:
- **CartoDB Light**: `https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png`
- **CartoDB Dark**: `https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}.png`
- **Terrain**: `https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png`

### Changing Marker Style

Modify the `.custom-marker` CSS class (line 112) to change marker appearance.

## Technologies Used

- **Leaflet.js**: Interactive map library
- **OpenStreetMap**: Free map tiles
- **Vanilla JavaScript**: No frameworks required
- **CSS3**: Modern styling with gradients and animations

## Browser Support

Works in all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## Privacy & Data

- All data stays in your browser (no server required)
- No external API calls except for map tiles
- No tracking or analytics

## Tips

1. **Zoom levels**: Double-click to zoom in, use scroll wheel, or pinch on mobile
2. **Search**: Type partial names (e.g., "Marriott" to find all Marriott properties)
3. **Offline use**: Download the HTML file and use it offline (requires internet for map tiles)

## License

Free to use and modify for personal use.

## Sources

Based on information from:
- [Interval International Resort Directory](https://www.intervalworld.com/web/cs?a=1500)
- [Interval International](https://www.intervalinternational.com/)
