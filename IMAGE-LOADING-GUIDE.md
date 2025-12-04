# 🖼️ Image Loading Guide

## How It Works

Your website now **automatically fetches images from Unsplash** (a free stock photo service) when the page loads!

### ✅ What's Been Set Up

1. **Image Loader Script** (`js/image-loader.js`)
   - Automatically fetches images from Unsplash API
   - No API key required (free tier)
   - Handles loading states and errors gracefully

2. **Updated HTML Files**
   - All images now use `data-unsplash` attribute
   - Images load automatically when page opens
   - Smooth fade-in animation when images load

3. **Loading Animation**
   - Shimmer effect while images load
   - Fade-in transition when ready
   - Fallback placeholders if image fails

---

## 🎯 How Images Are Loaded

### For Regular Images
```html
<!-- Before -->
<img src="./assets/images/shaniwar-wada.jpg" alt="...">

<!-- After (automatic loading) -->
<img data-unsplash="shaniwar-wada.jpg" alt="...">
```

### For Hero Background Images
```html
<!-- Before -->
<div class="hero-slide" style="background-image: url('./assets/images/hero-shaniwar-wada.jpg');">

<!-- After (automatic loading) -->
<div class="hero-slide" data-unsplash="hero-shaniwar-wada.jpg">
```

---

## 📸 Image Sources

Images are fetched from **Unsplash Source API** using search terms:

- `shaniwar-wada.jpg` → Searches for "shaniwar wada, fort, pune"
- `sinhagad-fort.jpg` → Searches for "sinhagad fort, mountain, india"
- `lonavala.jpg` → Searches for "lonavala, hill station, maharashtra"
- And more...

**Note**: Images are randomly selected from Unsplash's collection based on search terms, so you'll see different images each time (or after cache clears).

---

## 🔧 Customization

### Change Image Search Terms

Edit `js/image-loader.js` to change what images are fetched:

```javascript
this.imageMap = {
    'shaniwar-wada.jpg': '800x600/?shaniwar+wada,fort,pune',
    // Change search terms here
    'your-image.jpg': '800x600/?your+search+terms',
};
```

### Add New Images

1. Add entry to `imageMap` in `image-loader.js`
2. Use `data-unsplash="your-image.jpg"` in HTML
3. Done! Image will load automatically

### Use Your Own Images

If you want to use local images instead:

1. Remove `data-unsplash` attribute
2. Use regular `src` attribute:
   ```html
   <img src="./assets/images/your-image.jpg" alt="...">
   ```

---

## 🌐 How It Works Technically

1. **Page Loads** → `image-loader.js` runs
2. **Finds Images** → Looks for `img[data-unsplash]` and `.hero-slide[data-unsplash]`
3. **Fetches URLs** → Gets Unsplash URL from `imageMap`
4. **Preloads** → Downloads image in background
5. **Displays** → Shows image with fade-in animation

---

## ⚡ Performance

- **Lazy Loading**: Images load as they come into view
- **Preloading**: Hero images load first (priority)
- **Caching**: Browser caches images for faster reload
- **Fallback**: Placeholder shown if image fails

---

## 🎨 Loading States

### While Loading
- Shimmer animation (subtle gradient)
- Maintains aspect ratio
- Doesn't break layout

### When Loaded
- Smooth fade-in (0.5s)
- Full quality image
- No layout shift

### If Failed
- Placeholder with image name
- Still maintains layout
- Console warning logged

---

## 🔍 Troubleshooting

### Images Not Showing?

1. **Check Console** (F12) for errors
2. **Check Internet** - Unsplash requires connection
3. **Check Browser** - Modern browser required
4. **Try Refresh** - Hard refresh (Ctrl+F5)

### Images Too Slow?

- Images load from Unsplash servers
- First load may be slower
- Subsequent loads are cached
- Consider using local images for production

### Want Different Images?

- Edit search terms in `image-loader.js`
- Or replace with local images
- Or use different image API

---

## 📝 Notes

### Free Tier Limits
- Unsplash Source API is free
- No rate limits for basic usage
- Images are randomly selected
- High quality, professional photos

### Production Recommendation
For production, consider:
1. Download images from Unsplash
2. Optimize them (compress, resize)
3. Host them locally or on CDN
4. Faster loading, more control

### Image Quality
- Unsplash provides high-quality images
- Automatically optimized by Unsplash
- Responsive sizes (800x600, 1920x1080, etc.)

---

## 🚀 Next Steps

1. **Test the Website** - Open `index.html` and see images load!
2. **Customize Search Terms** - Edit `image-loader.js` for better matches
3. **Add More Images** - Add entries to `imageMap`
4. **Production Ready** - Download and optimize images for final deployment

---

## 💡 Pro Tips

- **First Load**: May take 2-3 seconds (downloading from Unsplash)
- **Cached**: Subsequent loads are instant (browser cache)
- **Mobile**: Works great on mobile devices
- **Offline**: Won't work offline (needs internet for Unsplash)

---

**Enjoy your automatically loaded images! 🎉**

*Images are fetched from Unsplash - a free, high-quality stock photo service.*

