# Home

Welcome to the Hiro UST Generator v0.2.0 Wiki! 🎵

Hiro UST Generator automatically creates UST/USTX files from Japanese lyrics for UTAU voice synthesis.

## Quick Navigation

### 🚀 Getting Started
- **[Installation](Installation)** - Set up the application
- **[Quick Start](Quick-Start)** - 5-minute overview
- **[User Guide](User-Guide)** - Complete usage guide

### 📚 Learn More
- **[Architecture](Architecture)** - How the system works
- **[Usage Examples](Usage-Examples)** - Code examples and patterns
- **[FAQ](FAQ)** - Frequently asked questions

### 🔧 Advanced
- **[Phase 2 Modules](Phase-2-Modules)** - Module API reference (for developers)
- **[Phase 3 Checklist](Phase-3-Checklist)** - Development roadmap

---

## What is Hiro UST Generator?

Hiro UST Generator automatically creates singing voice synthesis files from Japanese text. It intelligently:

- 🎵 Generates natural-sounding melodies
- 📝 Converts Japanese text to phonemes
- 🎤 Adapts to different voice types
- 🎭 Applies pitch accent patterns
- 🎚️ Fine-tunes all parameters

Perfect for:
- Creating backing vocals
- Generating demo songs
- Voice synthesis experiments
- UTAU projects

---

## Key Features

✅ **Easy to Use**  
Just enter Japanese lyrics and click Generate!

✅ **Smart Melody Generation**  
Uses scales, voice ranges, and accent patterns for natural results

✅ **Voice Support**  
Soprano, Alto, Tenor, Bass with appropriate pitch ranges

✅ **Flexible Output**  
Generates both UST (standard) and USTX (advanced) formats

✅ **Customizable**  
Fine-tune every parameter for precise control

---

## How It Works

```
Japanese Lyrics → Phonemization → Melody Generation → Note Parameters → UST/USTX File
```

The system analyzes your Japanese text, generates an intelligent melody based on the scale and voice you choose, calculates all the note parameters, and exports a file ready for UTAU.

---

## Quick Example

```
Input Lyrics:
[Verse]
きょう こんにちは

Settings:
- Voice: Alto
- Scale: Major Pentatonic
- Accent: Atamadaka

Output:
- Melody with natural pitch contours
- Proper timing for each syllable
- Voice-appropriate parameters
- Ready-to-use UST file
```

---

## Getting Started in 3 Steps

### 1. Install
```bash
pip install -r requirements.txt
python scripts/hiro_ust_dev.py
```
See [Installation](Installation) for details.

### 2. Enter Lyrics
Type your Japanese lyrics in the lyrics area with optional section markers.

### 3. Generate & Save
Click "🎵 Gen" and then "💾 Save" to create your UST file.

---

## Next Steps

**First time here?**  
→ Start with [Quick Start](Quick-Start) (5 minutes)

**Want to learn how to use it?**  
→ Read [User Guide](User-Guide) (15 minutes)

**Have questions?**  
→ Check [FAQ](FAQ)

**Ready to create?**  
→ See [Usage Examples](Usage-Examples)

---

## Version Information

| Property | Value |
|----------|-------|
| **Current Version** | v0.2.0 |
| **Python** | 3.8+ |
| **Platforms** | Windows, macOS, Linux |
| **License** | [Your License] |

---

**Last Updated**: March 2, 2026  
**Status**: Stable & Production Ready ✅



