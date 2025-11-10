# Changelog

## [1.1.0] - 2024-11-10

### 🎨 Major New Features

#### Canvas Rendering for Word Highlighting
- **Perfect CSS-style backgrounds** for word-by-word highlighting
- Real solid filled shapes (not border tricks!)
- Automatic switching between ASS and Canvas rendering
- 100% match between preview and final video
- Supports all 4 highlight shapes (rounded, square, highlight, underline)

#### RTL (Right-to-Left) Support
- Full RTL text direction support in Canvas rendering
- Proper word order for Kurdish/Arabic text
- Correct highlighting sequence (right-to-left)
- Works seamlessly with word-by-word effects

#### Word Spacing Control
- New slider control: 50% - 200% spacing
- Real-time preview of spacing changes
- Works with all rendering methods (Canvas, ASS, Preview)
- Supports both LTR and RTL languages
- Persistent user preference

### 🐛 Bug Fixes

#### Canvas Rendering Fixes
- **Fixed:** Export button stays disabled after first Canvas export
- **Fixed:** Temp directory not created before frame generation
- **Fixed:** VP9 codec compatibility issues
- **Fixed:** Frame write validation and verification
- **Fixed:** Missing button re-enable after successful export

#### Encoding Improvements
- Changed from VP9 to PNG codec (more reliable)
- Added directory creation before frame writing
- Added frame verification step
- Better error handling and validation
- Improved logging for debugging

#### Text Direction
- **Fixed:** Text displaying left-to-right instead of right-to-left
- **Fixed:** Word highlighting sequence in RTL languages
- **Fixed:** Visual vs logical word order mapping

### ✨ Improvements

#### User Interface
- New word spacing slider in settings
- Kurdish labels for all controls
- Better progress indicators during Canvas rendering
- Clearer console output for debugging

#### Performance
- Optimized Canvas frame generation
- Better memory management
- Faster PNG encoding vs VP9
- Improved cleanup process

#### Code Quality
- Better separation of Canvas vs ASS rendering
- Improved error handling throughout
- More comprehensive logging
- Better code documentation

### 📚 Documentation

Added comprehensive documentation:
- `CANVAS_RENDERING_GUIDE.md` - Canvas rendering technical details
- `CANVAS_RTL_FIX.md` - RTL text direction implementation
- `CANVAS_ENCODING_FIX.md` - Encoding error fixes
- `CANVAS_BUTTON_RESET_FIX.md` - Button state management
- `WORD_SPACING_FEATURE.md` - Word spacing control
- `WORD_SPACING_COMPLETE.md` - Complete implementation details
- `REAL_FILLED_SHAPES.md` - ASS drawing mode explanation
- `BACKGROUND_SHAPES_COMPARISON.md` - Rendering method comparison

### 🔧 Technical Changes

#### Files Modified
- `ffmpeg-burn-subtitles.js` - Canvas rendering, word spacing, ASS improvements
- `standalone.html` - Preview word spacing, UI controls
- `preload.js` - Added createDirectory API
- `main.js` - Added directory creation IPC handler

#### New APIs
- `window.electronAPI.createDirectory()` - Create directories via Electron

#### Rendering Methods
1. **Canvas Rendering** (word highlighting ON):
   - Renders each frame with perfect CSS backgrounds
   - Uses PNG codec for reliability
   - Creates transparent overlay video
   - Composites with original video

2. **ASS Rendering** (word highlighting ON/OFF):
   - Uses `\fsp` tag for word spacing
   - ASS drawing mode for background shapes
   - Fast encoding, small file sizes
   - Works with all subtitle effects

### 🎯 What's New for Users

1. **Perfect Word Highlighting**
   - Solid colored backgrounds (not outlines!)
   - Choose from 4 shapes: rounded, square, highlight, underline
   - Exact match between preview and final video

2. **RTL Language Support**
   - Kurdish and Arabic text flows right-to-left
   - Words highlight in correct order
   - Professional appearance

3. **Word Spacing Control**
   - Adjust spacing from 50% to 200%
   - See changes in real-time preview
   - Works with all export methods
   - Saves your preference

4. **Automatic Method Selection**
   - Word highlighting ON → Canvas rendering (perfect)
   - Word highlighting OFF → ASS rendering (fast)
   - No manual configuration needed

5. **Multiple Exports**
   - Can export multiple videos without refreshing
   - Button re-enables automatically
   - Reliable every time

### 💡 Upgrade Notes

- Word spacing defaults to 100% (normal)
- Canvas rendering takes longer but produces perfect results
- ASS rendering remains fast for regular subtitles
- All preferences are saved automatically

### 🙏 Credits

Special thanks to [PupCaps](https://github.com/hosuaby/PupCaps) for inspiration on Canvas rendering approach.

---

## [1.0.4] - Previous Release

Previous version with basic word highlighting using ASS only.

