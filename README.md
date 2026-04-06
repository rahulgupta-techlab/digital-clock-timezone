# Digital Clock - Multiple Timezones ⏰

A beautiful, responsive web application that displays the current time across multiple time zones simultaneously. Built with HTML, CSS, and vanilla JavaScript.

## 🌍 Features

- **Real-time Updates**: Clocks update every second with current time
- **Multiple Timezones**: Display clocks for different timezones side by side
- **Add/Remove Timezones**: Dynamically add or remove timezone clocks
- **UTC Offset Display**: Shows the UTC offset for each timezone
- **Full Date & Day**: Displays complete date and day of the week
- **12/24 Hour Format**: Shows AM/PM indicator
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Beautiful UI**: Gradient backgrounds and smooth animations
- **Default Timezones**: Comes with 6 pre-configured timezones globally
- **Easy Timezone Entry**: Add any valid IANA timezone identifier

## 🚀 Quick Start

1. Clone the repository:
```bash
git clone https://github.com/rahulgupta-techlab/digital-clock-timezone.git
cd digital-clock-timezone
```

2. Open `index.html` in your browser

That's it! No dependencies or installation needed.

## 💻 Usage

### View Default Timezones
The app loads with 6 default timezones:
- America/New_York (New York)
- Europe/London (London)
- Asia/Tokyo (Tokyo)
- Australia/Sydney (Sydney)
- Asia/Dubai (Dubai)
- Europe/Berlin (Berlin)

### Add a New Timezone
1. Type a valid IANA timezone identifier in the input field (e.g., `Asia/Kolkata`, `America/Los_Angeles`)
2. Click "Add Timezone" or press Enter
3. A new clock card will appear

### Remove a Timezone
Click the "Remove" button on any clock card to remove it

### Reset to Defaults
Click the "Reset" button to go back to the default 6 timezones

## 🕐 Valid Timezone Examples

```
America/New_York
America/Chicago
America/Denver
America/Los_Angeles
Europe/London
Europe/Paris
Europe/Berlin
Europe/Moscow
Asia/Tokyo
Asia/Hong_Kong
Asia/Shanghai
Asia/Dubai
Asia/Kolkata
Australia/Sydney
Australia/Melbourne
Africa/Cairo
Africa/Lagos
America/Toronto
America/Mexico_City
America/Buenos_Aires
```

## 📱 Responsive Features

- **Desktop**: Grid layout with 3-4 clocks per row
- **Tablet**: 2 clocks per row
- **Mobile**: 1 clock per row, full width

## 🎨 Customization

### Change Default Timezones
Edit the `DEFAULT_TIMEZONES` array in `script.js`:

```javascript
const DEFAULT_TIMEZONES = [
    'Asia/Kolkata',
    'America/New_York',
    'Europe/London'
];
```

### Modify Colors
Edit the gradient colors in `style.css`:

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Adjust Max Timezones
Change the limit in `script.js`:

```javascript
if (timezones.length >= 12) {  // Change 12 to desired limit
    alert('Maximum timezones allowed');
}
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Flexbox, CSS Grid, gradients, and animations
- **JavaScript (Vanilla)**: No frameworks or dependencies
- **IANA Timezone Database**: Built-in browser support

## 📋 IANA Timezone List

The app supports all IANA timezone identifiers. Common format: `Continent/City`

For a complete list, visit: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

## 🎯 Features in Detail

### Real-time Updates
- Clocks update every 1000ms (1 second)
- Smooth, continuous time display
- No page refresh needed

### UTC Offset Display
- Shows exact UTC offset (e.g., UTC +5.5)
- Helpful for understanding timezone differences

### Date & Day Information
- Full date in format: "Jan 15, 2026"
- Day of the week: "Monday"
- Perfect for scheduling across timezones

### Error Handling
- Validates timezone input
- Prevents duplicate timezones
- Shows helpful error messages
- Enforces maximum timezone limit

## 🚫 Limitations

- Maximum 12 clocks can be displayed simultaneously (for performance)
- Requires valid IANA timezone identifier
- Browser must support `toLocaleString()` with timeZone parameter

## 🌐 Browser Support

Works on all modern browsers:
- Chrome 24+
- Firefox 25+
- Safari 10+
- Edge 15+
- Mobile browsers (iOS Safari, Chrome Mobile, etc.)

## 📚 Learning Resources

- [IANA Timezone Database](https://www.iana.org/time-zones)
- [MDN: toLocaleString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString)
- [CSS Grid Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout)

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Rahul Gupta**
- Data Scientist | ML Engineer | Full Stack Developer
- Email: rahulg1397rg@gmail.com
- GitHub: [@rahulgupta-techlab](https://github.com/rahulgupta-techlab)
- LinkedIn: [rahul-gupta](https://linkedin.com/in/rahul-gupta-49508b144/)

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Fork the repository
- Create a feature branch
- Submit a pull request

## ⭐ Show Your Support

If you find this useful, please give it a star! ⭐

---

Made with ❤️ by Rahul Gupta