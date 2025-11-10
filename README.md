# AI Meal Tracker - Progressive Web App

A complete Progressive Web App (PWA) for tracking meals and nutrition using AI-powered food analysis.

## Features

✅ **AI-Powered Analysis**: Uses Claude API to identify foods and estimate nutrition
✅ **Camera Integration**: Take photos directly from your phone
✅ **Offline Support**: Works without internet (except for AI analysis)
✅ **Installable**: Adds to your home screen like a native app
✅ **Persistent Storage**: All your meals are saved locally
✅ **Daily & Weekly Views**: Track your nutrition over time
✅ **Responsive Design**: Optimized for mobile devices

## Installation Instructions

### Option 1: Deploy to a Web Server (Recommended)

1. **Upload all files to a web server** that supports HTTPS (required for PWAs)
   - Free options: Netlify, Vercel, GitHub Pages, Firebase Hosting
   
2. **For Netlify (Easiest)**:
   - Sign up at netlify.com
   - Drag and drop the `meal-tracker-pwa` folder
   - Get your URL (e.g., `https://your-app.netlify.app`)

3. **Install on your phone**:
   - Open the URL in Chrome/Safari on your phone
   - Look for "Add to Home Screen" or "Install" prompt
   - Tap it and confirm
   - App icon appears on your home screen!

### Option 2: Local Testing

1. **Start a local server**:
   ```bash
   cd meal-tracker-pwa
   python3 -m http.server 8000
   ```

2. **Access on your phone**:
   - Find your computer's IP address
   - On your phone's browser, go to: `http://YOUR_IP:8000`
   - Note: Some PWA features require HTTPS

### Option 3: GitHub Pages (Free HTTPS)

1. Create a GitHub repository
2. Upload all files
3. Go to Settings > Pages
4. Select main branch as source
5. Your app will be at: `https://yourusername.github.io/repository-name`

## Using the App

1. **Take a Photo**: Tap the upload area to take a photo of your meal
2. **AI Analysis**: The app identifies foods and calculates nutrition
3. **Review & Confirm**: Check the results and adjust meal category if needed
4. **Log It**: Confirm to save the meal to your tracker
5. **View Stats**: Switch between Daily and Weekly views to see your progress

## Files Included

- `index.html` - Main app file with all functionality
- `manifest.json` - PWA configuration
- `service-worker.js` - Offline support
- `icon-192.png` - App icon (192x192)
- `icon-512.png` - App icon (512x512)
- `README.md` - This file

## Requirements

- Modern web browser (Chrome, Safari, Edge, Firefox)
- HTTPS connection (for full PWA features)
- Camera/photo access permission

## Privacy

- All meal data is stored locally on your device
- Photos are converted to base64 and stored in browser storage
- Only the AI analysis sends data to Claude API
- No data is sent to any other servers

## Troubleshooting

**"Add to Home Screen" doesn't appear**:
- Make sure you're using HTTPS
- Try Chrome or Safari
- Some browsers require you to use the menu: ⋮ > "Install app"

**Camera doesn't work**:
- Grant camera permissions when prompted
- Use HTTPS (some browsers block camera on HTTP)

**Photos don't upload**:
- Check file size (keep under 5MB)
- Try refreshing the page
- Clear browser cache if issues persist

**AI analysis fails**:
- Check internet connection
- Make sure the image is clear and well-lit
- Try a different photo

## Support

For issues or questions, check:
- Browser console for error messages (F12)
- Ensure HTTPS is enabled
- Verify camera permissions

## Credits

Built with:
- React 18
- Tailwind CSS
- Claude API (Anthropic)
- PWA technologies
