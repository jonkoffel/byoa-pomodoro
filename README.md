# Pomodoro Timer

A simple, elegant Pomodoro timer application that lives in your browser. Set an intention, customize your colors, and stay focused.

## Features

- **25-Minute Pomodoro Timer** - Standard 25-minute focus sessions with start, pause, and reset controls
- **Intention Setting** - Set a goal before each session and keep it visible as you work
- **Customizable Background** - Choose your own colors with support for solid colors or gradients
- **Browser Notifications** - Get notified when your Pomodoro session completes
- **No Installation Required** - Single HTML file that works in any modern browser

## How to Use

1. **Open the app** - Simply open `index.html` in your web browser
2. **Set your intention** (optional) - Type what you want to accomplish in the text box
3. **Customize colors** (optional) - Use the color picker in the top-right corner to change the background
4. **Start the timer** - Click "Start" or press Enter in the intention field
5. **Take a break** - When the timer reaches zero, you'll get a notification

## Color Customization

- **Color 1** - Primary color (always visible)
- **Use Gradient** - Toggle to switch between solid color and gradient modes
- **Color 2** - Second color for gradient (only visible when gradient mode is enabled)

Changes to colors are applied instantly and can be adjusted at any time, even while the timer is running.

## Technical Details

- Pure HTML, CSS, and JavaScript - no dependencies or build process required
- Single-file application - everything in one `index.html` file
- Responsive design - works on desktop and mobile devices
- Uses browser Notification API for completion alerts
