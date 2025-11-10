# Kurdish Caption Transcriber v1.1.0 🎉

## Major Update: Perfect Word Highlighting & Word Spacing Control!

This release brings **major improvements** to word-by-word highlighting with perfect solid background shapes, full RTL support, and customizable word spacing!

---

## 🎨 What's New

### 1. **Canvas Rendering - Perfect Background Shapes** ✨

Your word highlighting now looks **professional** with real solid colored backgrounds!

**Before:**
- Thick outlines that didn't look right ❌
- Border tricks that appeared hollow

**Now:**
- **Solid filled rectangles** ✅
- **Perfect CSS-style backgrounds** ✅
- **Exact match** between preview and render ✅

**How it works:**
- Enable word highlighting → Automatic Canvas rendering
- Creates perfect solid shapes frame-by-frame
- 100% match to what you see in preview

### 2. **RTL (Right-to-Left) Support** 🔄

Kurdish and Arabic text now displays **correctly**!

**Features:**
- Text flows right-to-left ✅
- Words highlight in correct order ✅
- First word appears on the right ✅
- Professional appearance for RTL languages ✅

**Example:**
```
Before: وشە یەک وشە دوو وشە سێ  (left-to-right ❌)
Now:    سێ وشە  دوو وشە  یەک وشە  (right-to-left ✅)
```

### 3. **Word Spacing Control** 🎚️

New slider to control space between words!

**Location:** Settings ⚙️ → Word Highlighting → "بۆشایی نێوان وشەکان"

**Range:** 50% - 200%
- **50%** = Tight spacing (words closer)
- **100%** = Normal spacing (default)
- **200%** = Wide spacing (words further apart)

**Benefits:**
- Adjust for any language or font
- Real-time preview
- Works with all rendering methods
- Saves your preference

**Use cases:**
- Kurdish text too cramped? → Increase to 150%
- Long English text overflows? → Decrease to 70%
- Perfect control for your design!

---

## 🐛 Bug Fixes

### Export Button Issues
- ✅ **Fixed:** Button stays disabled after first export
- ✅ **Fixed:** Can now export multiple videos without refreshing
- ✅ **Fixed:** Button re-enables automatically after each export

### Rendering Errors
- ✅ **Fixed:** "FFmpeg exited with code 4294967294" error
- ✅ **Fixed:** Temp directory not created before frame generation
- ✅ **Fixed:** Frame write validation and verification
- ✅ **Fixed:** VP9 codec compatibility issues

### Text Direction
- ✅ **Fixed:** RTL text displaying left-to-right
- ✅ **Fixed:** Word highlighting order in Kurdish/Arabic
- ✅ **Fixed:** Visual vs logical word order mapping

---

## ⚡ Improvements

### Automatic Rendering Selection
- **Word highlighting ON** → Canvas rendering (perfect quality)
- **Word highlighting OFF** → ASS rendering (fast speed)
- No manual configuration needed!

### Better Error Handling
- More informative error messages
- Better progress indicators
- Comprehensive logging for debugging
- Graceful failure recovery

### Performance
- Optimized frame generation
- Better memory management
- Faster PNG encoding
- Improved cleanup process

---

## 📖 How to Use New Features

### Perfect Word Highlighting

1. **Enable word highlighting** in Settings ⚙️
2. **Choose your style:**
   - Shape: Rounded, Square, Highlight, or Underline
   - Colors: Background and text colors
   - Opacity: 0-100%
   - Scale: 100-150%
3. **Click "🔥 Burn Subtitles"**
4. **Automatic Canvas rendering** creates perfect shapes!
5. **Result:** Professional solid colored backgrounds ✨

### Word Spacing Control

1. **Open Settings** ⚙️
2. **Find** "بۆشایی نێوان وشەکان" slider
3. **Adjust** from 50% to 200%
4. **See changes** immediately in preview
5. **Export** - spacing applies automatically!

### RTL Languages

1. **Type Kurdish or Arabic text** naturally
2. **Enable word highlighting** (optional)
3. **Preview** - text flows right-to-left automatically
4. **Export** - direction preserved perfectly!

---

## 🎯 Rendering Methods Explained

### Canvas Rendering (Word Highlighting ON)
**When:** Word highlighting is enabled
**Speed:** Slower (2-5 minutes for 60 seconds)
**Quality:** ⭐⭐⭐⭐⭐ Perfect solid shapes
**Use for:** Word-by-word highlighting with backgrounds

### ASS Rendering (Word Highlighting OFF)
**When:** Word highlighting is disabled
**Speed:** Very fast (15-30 seconds for 60 seconds)
**Quality:** ⭐⭐⭐⭐⭐ Professional subtitles
**Use for:** Regular subtitles without word effects

**Both methods:**
- ✅ Support word spacing control
- ✅ Support RTL languages
- ✅ Support all animations
- ✅ Save automatically

---

## 📊 What Changed Under the Hood

### Files Modified
- `ffmpeg-burn-subtitles.js` - Canvas rendering, word spacing
- `standalone.html` - Preview improvements, UI controls
- `preload.js` - New directory creation API
- `main.js` - Directory creation handler
- `package.json` - Version bump to 1.1.0

### New Features Count
- 🎨 **3 major features** added
- 🐛 **8+ bugs** fixed
- ✨ **5+ improvements**
- 📚 **8 documentation** files

---

## 💾 Installation

### Windows
1. Download `Kurdish-Caption-Transcriber-Setup-1.1.0.exe`
2. Run the installer
3. Follow the setup wizard
4. Launch the application

### macOS
1. Download `Kurdish-Caption-Transcriber-1.1.0.dmg`
2. Open the DMG file
3. Drag app to Applications folder
4. Launch the application

---

## 🔄 Upgrading from 1.0.x

### Automatic Updates
- If you have auto-updates enabled, you'll be notified
- Click "Update" to download and install

### Manual Update
1. Download the new version
2. Install over the old version
3. Your preferences are preserved
4. All features work immediately

### What's Preserved
- ✅ All your subtitle files
- ✅ Your preferences and settings
- ✅ Custom fonts
- ✅ Recent files history

---

## ⚠️ Known Limitations

### Canvas Rendering
- Slower than ASS rendering (intentional for quality)
- Requires disk space for temp frames
- Processing time: ~1 minute per 30 seconds of video

**Worth it?** ✅ **YES!** For perfect solid background shapes!

### Word Spacing
- Preview updates in real-time
- Canvas rendering matches perfectly
- ASS rendering uses approximation (close enough!)

---

## 🙏 Credits

Special thanks to:
- [PupCaps](https://github.com/hosuaby/PupCaps) for Canvas rendering inspiration
- All users who reported issues and provided feedback
- The Electron and FFmpeg communities

---

## 📚 Documentation

Full documentation available in the `trplugin` folder:
- `CHANGELOG.md` - Complete change history
- `CANVAS_RENDERING_GUIDE.md` - Technical details
- `WORD_SPACING_FEATURE.md` - Word spacing guide
- And many more...

---

## 🐛 Report Issues

Found a bug? Have a suggestion?
- GitHub Issues: [Report here](https://github.com/mohammedkh96/trplugin-releases/issues)
- Include: Version number, OS, steps to reproduce

---

## 🎉 Enjoy!

Thank you for using Kurdish Caption Transcriber!

This release brings **professional-quality** word highlighting with perfect solid backgrounds, full RTL support, and customizable word spacing. We hope you love it! ❤️

**Happy captioning!** 🎬✨

---

**Version:** 1.1.0  
**Release Date:** November 10, 2024  
**Author:** Eng. Mohammed O. Ahmed

