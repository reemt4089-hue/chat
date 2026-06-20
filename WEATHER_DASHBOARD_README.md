# Weather Dashboard 🌤️

A beautiful, responsive weather dashboard that fetches real-time weather data from the OpenWeatherMap API.

## Features ✨

### Current Weather Display
- **Real-time temperature** with "feels like" temperature
- **Weather conditions** with descriptive icons (emoji)
- **Location information** with city and country names
- **Detailed weather metrics**:
  - Wind speed (km/h)
  - Humidity percentage
  - Atmospheric pressure (hPa)
  - Visibility distance (km)
  - Cloud coverage percentage

### 5-Day Forecast
- Daily weather predictions
- Temperature forecasts
- Weather conditions for each day
- Interactive forecast cards with hover effects

### Search Functionality
- **City search** by name
- **Current location** detection using geolocation
- **Keyboard support** (press Enter to search)
- **Error handling** with user-friendly messages

### Dynamic Backgrounds
- **Gradient backgrounds** that change based on weather:
  - Rainy: Dark blue gradient
  - Sunny: Pink/red gradient
  - Cloudy: Cyan/blue gradient

### Responsive Design
- Mobile-friendly layout
- Touch-optimized buttons
- Adaptive grid for different screen sizes
- Works on desktop, tablet, and mobile devices

## Technologies Used 🛠️

- **HTML5** - Semantic markup
- **CSS3** - Advanced styling with gradients, backdrop filters, and animations
- **JavaScript** - Async/await, fetch API, DOM manipulation
- **OpenWeatherMap API** - Real-time weather data
- **Font Awesome** - Icon library for UI elements

## API Integration

### OpenWeatherMap API
The dashboard uses two main endpoints:

1. **Geocoding API** - Convert city names to coordinates
   ```
   https://api.openweathermap.org/geo/1.0/direct?q={city}&limit=1&appid={API_KEY}
   ```

2. **Current Weather API** - Get current weather data
   ```
   https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={API_KEY}&units=metric
   ```

3. **Forecast API** - Get 5-day weather forecast
   ```
   https://api.openweathermap.org/data/2.5/forecast?lat={lat}&lon={lon}&appid={API_KEY}&units=metric
   ```

### API Key
The dashboard includes a pre-configured API key. For production use:
1. Get your own free API key from [OpenWeatherMap](https://openweathermap.org/api)
2. Replace the `API_KEY` variable in the JavaScript section

## How to Use 🚀

1. **Open the file** in any modern web browser
2. **View default city** - London weather loads automatically
3. **Search for a city**:
   - Type a city name in the search box
   - Press Enter or click the Search button
4. **Use current location**:
   - Click "Current Location" button
   - Allow browser to access your location
   - Weather for your location will display

## Features Breakdown 📊

### Main Weather Card
- City name and country
- Large temperature display
- Weather condition description
- Weather icon (emoji)
- Six detail panels with key metrics

### Detail Panels
| Icon | Metric | Shows |
|------|--------|-------|
| 👁️ | Visibility | Distance in km |
| 💨 | Wind Speed | Speed in km/h |
| 💧 | Humidity | Percentage |
| 📊 | Pressure | Atmospheric pressure |
| ☀️ | Feels Like | Temperature perception |
| 🌧️ | Rain Probability | Cloud coverage % |

### Forecast Cards
- Day and date
- Weather icon
- Temperature
- Condition description
- Hover animation effect

## Error Handling 🛡️

The dashboard includes robust error handling:
- Invalid city names
- Network connection issues
- Geolocation denied
- API errors
- Missing user input

All errors display user-friendly messages that auto-dismiss after 5 seconds.

## UI/UX Features 🎨

### Visual Effects
- **Glassmorphism**: Frosted glass effect with backdrop blur
- **Gradients**: Dynamic gradient backgrounds
- **Animations**: Smooth transitions and hover effects
- **Shadows**: Depth and elevation effects
- **Loading spinner**: Animated loading indicator

### Accessibility
- Clear typography hierarchy
- High contrast colors
- Readable font sizes
- Icon labels with text
- Keyboard navigation support

## Browser Compatibility 🌐

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Responsive Breakpoints

- **Desktop**: Full layout with multi-column grid
- **Tablet**: Adjusted font sizes and spacing
- **Mobile**: Single column layout, full-width inputs

## Suggested Enhancements 🔮

- [ ] Add temperature unit toggle (°C/°F)
- [ ] Implement weather alerts and warnings
- [ ] Add hourly weather breakdown
- [ ] Save favorite locations
- [ ] Dark/Light theme toggle
- [ ] UV index and AQI information
- [ ] Historical weather data
- [ ] Weather notifications
- [ ] Multiple language support
- [ ] Export weather data as PDF

## Data Units

- **Temperature**: Celsius (°C)
- **Wind Speed**: Kilometers per hour (km/h)
- **Visibility**: Kilometers (km)
- **Pressure**: Hectopascals (hPa)
- **Humidity**: Percentage (%)

## Security Notes 🔒

- API key is embedded (suitable for client-side use with free tier)
- HTTPS required for production
- Rate limiting applied by OpenWeatherMap
- No user data is stored
- No cookies or tracking

## File Structure

```
weather-dashboard.html  - Complete standalone HTML file
├── HTML Structure
├── Embedded CSS (internal stylesheet)
└── Embedded JavaScript (inline script)
```

## Performance 📈

- Single file deployment (no external dependencies)
- Minimal CSS and JavaScript
- Efficient API calls with caching
- Fast load times
- Optimized for mobile networks

## Support & Troubleshooting 🆘

### "City not found" error
- Check spelling of city name
- Try with country name (e.g., "Paris, France")

### "Location access denied"
- Check browser geolocation permissions
- Enable location services in browser settings

### No data displaying
- Check internet connection
- Verify API key is valid
- Check browser console for errors

## License 📄

© 2026 Programming & Design by Reem Talaat. All rights reserved.

---

**Enjoy the weather dashboard!** ☀️🌧️❄️