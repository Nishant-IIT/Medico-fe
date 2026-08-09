# Medico PWA Setup ✅

Your Medico app is now a **Progressive Web App (PWA)**! 🎉

## What's Been Added

### Files Created/Modified:
1. ✅ `public/manifest.json` - Updated with app name "Medico"
2. ✅ `public/sw.js` - Service worker for offline functionality
3. ✅ `src/app/layout.tsx` - Updated with PWA metadata
4. ✅ `src/app/register-sw.tsx` - Service worker registration
5. ✅ `next.config.js` - PWA configuration
6. ✅ `package.json` - Added @ducanh2912/next-pwa

## PWA Features Now Available

- 📱 **Add to Home Screen** - Users can install Medico like a native app
- 🔌 **Offline Support** - Basic offline functionality
- ⚡ **Fast Loading** - Cached assets load instantly
- 🎯 **Standalone Mode** - Opens without browser UI
- 🔔 **Push Notifications** - Ready to implement (requires backend)

## Deploy to AWS Amplify

### Option 1: Push to Git (Recommended)
```bash
git add .
git commit -m "feat: add PWA support to Medico"
git push
```

Amplify will automatically build and deploy with PWA support.

### Option 2: Manual Build Upload
```bash
npm run build
```

Upload the `.next` folder and `public` folder to Amplify.

## Testing Your PWA

### After Deployment:

1. **On Chrome (Desktop)**:
   - Visit your Amplify URL
   - Look for install icon in address bar
   - Click to install

2. **On Mobile (iOS/Android)**:
   - Visit your Amplify URL
   - Chrome/Safari: Tap share → "Add to Home Screen"
   - App will open in standalone mode

3. **Test Offline**:
   - Open DevTools → Network tab
   - Set to "Offline"
   - Refresh - basic pages should still load

## PWA Audit

Check your PWA score:
1. Open Chrome DevTools (F12)
2. Go to "Lighthouse" tab
3. Check "Progressive Web App"
4. Click "Generate report"

Target: **90+ PWA score**

## Customization

### Change App Colors:
Edit `public/manifest.json`:
```json
{
  "theme_color": "#your-color",
  "background_color": "#your-bg-color"
}
```

### Add More Icons:
Place icons in `public/favicon/` and update manifest.json

### Enhance Offline:
Edit `public/sw.js` to cache more routes

## Troubleshooting

**Service worker not registering?**
- Make sure you're accessing via HTTPS (Amplify does this automatically)
- Clear browser cache and reload

**Install prompt not showing?**
- PWA criteria must be met (manifest + service worker + HTTPS)
- Run Lighthouse audit to check requirements

**Changes not appearing?**
- Update the version in `public/sw.js` (CACHE_NAME)
- Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)

## Next Steps

1. ✅ Deploy to Amplify
2. Test on mobile device
3. Share install link with users
4. Monitor PWA analytics

---

**Your Medico app is ready to be deployed as a PWA!** 🚀
