# Architecture

Overview of how Hiro UST Generator works internally.

## System Overview

```
User Input (Lyrics)
    ↓
[Phonemization]
Extract sounds from text
    ↓
[Melody Generation]
Create melodic contour
    ↓
[Parameter Calculation]
Note length, pitch, effects
    ↓
[UST/USTX Generation]
Create file for UTAU
    ↓
Output File (UST/USTX)
```

---

## Core Processing Steps

### Step 1: Phonemization

Convert Japanese text to individual phonemes (sounds):

**Input**: "きゃっきゃ"  
**Output**: ["kya", "っ", "kya"]

Supports:
- Hiragana: あいうえお
- Katakana: アイウエオ
- Romaji: a i u e o

### Step 2: Mora Analysis

Break phonemes into mora (syllable units):

**Input**: ["kya", "っ", "kya"]  
**Moras**: [きゃ, っ, きゃ]

Identifies:
- Vowel vs consonant
- Voiced vs unvoiced
- Long vowels
- Small tsu (gemination)

### Step 3: Melody Generation

Create pitch for each note based on:

- **Scale**: Which notes are allowed (Major, Minor, etc.)
- **Voice**: Key range (Soprano, Alto, Tenor, Bass)
- **Accent**: Japanese pitch pattern
- **Motif Memory**: Consistency with previous notes

**Result**: Note numbers (60, 62, 64, etc. in MIDI)

### Step 4: Duration Calculation

Determine how long each note lasts:

- **Vowels**: Longer (typically 240-300 ticks)
- **Consonants**: Shorter (typically 120-180 ticks)
- **Small tsu**: Very short (60 ticks)
- **Variation**: Controlled by settings

### Step 5: Effect Parameters

Calculate fine-tuning:

- **Pre-Utterance**: Lead-in time
- **Voice Overlap**: Transition smoothness
- **Intensity**: Volume level
- **Pitch Bends**: Smooth pitch changes
- **Envelope**: Sound characteristics

### Step 6: File Generation

Create UST or USTX file format:

```
[#SETTING]
ProjectName=Hiro_Main
Tempo=120.0

[#0]
Length=240
Lyric=きゃ
NoteNum=72
```

---

## Key Components

### Phonemizer
Converts text → phonemes

**Supports**: 
- Japanese phonetic system
- Hiragana/Katakana/Romaji

### MelodyBrain
Generates intelligent melodies

**Features**:
- Scale-based pitch selection
- Motif memory for coherence
- Accent pattern application
- Voice range enforcement

### NoteGenerator
Calculates note parameters

**Calculates**:
- Duration based on phoneme type
- Pitch variations
- Effect parameters
- Pitch bends

### USTWriter / USTXWriter
Creates file output

**Formats**:
- UST (standard UTAU format)
- USTX (OpenUtau extended format)

---

## Configuration Hierarchy

```
Global Settings
├── Tempo (BPM)
├── Voice (Key Range)
└── Scale (Allowed Notes)
    │
    ├─ Melody Generation
    │  ├── Lyrical Mode
    │  ├── Motif Memory
    │  ├── Accent Pattern
    │  └── Contour Bias
    │
    ├─ Note Parameters
    │  ├── Base Length
    │  ├── Length Variation
    │  ├── Stretch Probability
    │  └── Intensity Base
    │
    └─ Voice Parameters
       ├── Pre-Utterance
       ├── Voice Overlap
       ├── Envelope Preset
       └── Pitch Range
```

---

## Data Flow Diagram

```
┌─────────────────────────────────────┐
│  User Input                         │
│  - Lyrics                           │
│  - Voice Settings                   │
│  - Melody Parameters                │
└────────────┬────────────────────────┘
             │
             ↓
┌─────────────────────────────────────┐
│  Phonemization Module               │
│  - Text → Phonemes                  │
│  - Mora Analysis                    │
│  - Character Normalization          │
└────────────┬────────────────────────┘
             │
             ↓
┌─────────────────────────────────────┐
│  Melody Generation                  │
│  - Scale Selection                  │
│  - Voice Range Application          │
│  - Pitch Accent Application         │
│  - Motif Memory Management          │
└────────────┬────────────────────────┘
             │
             ↓
┌─────────────────────────────────────┐
│  Note Calculation                   │
│  - Duration (per phoneme type)      │
│  - Pitch Bends                      │
│  - Effect Parameters                │
│  - Intensity Calculation            │
└────────────┬────────────────────────┘
             │
             ↓
┌─────────────────────────────────────┐
│  UST/USTX Generation                │
│  - Format Selection                 │
│  - File Writing                     │
│  - Parameter Serialization          │
└────────────┬────────────────────────┘
             │
             ↓
┌─────────────────────────────────────┐
│  Output File (UST or USTX)          │
│  - Importable to UTAU/OpenUtau      │
│  - Editable in synthesizer          │
└─────────────────────────────────────┘
```

---

## Voice Ranges

Each voice has a different key range and characteristics:

```
Soprano (High)
Range: D5-D7 (MIDI 62-98)
├─ Bright, light voice
├─ Used for: Female vocalists, choir sopranos
└─ Root Key: 84

Alto (High-Medium)
Range: A3-A5 (MIDI 45-81)
├─ Warm, rich voice
├─ Used for: Female vocalists, contraltos
└─ Root Key: 72

Tenor (Low-Medium)
Range: C3-C5 (MIDI 36-72)
├─ Clear, resonant voice
├─ Used for: Male vocalists, tenors
└─ Root Key: 60

Bass (Low)
Range: E2-E4 (MIDI 28-52)
├─ Deep, powerful voice
├─ Used for: Male vocalists, bass singers
└─ Root Key: 48
```

---

## Scale System

Musical scales constrain which notes can be used:

```
Major (1-2-3-5-6-8-12)
C: C D E G A B C'
├─ Bright, happy feeling
└─ Most common scale

Minor (1-2-3-5-6-8-10)
C: C D Eb G A Bb C'
├─ Dark, sad feeling
└─ Often used for dramatic moments

Pentatonic (1-2-3-5-6)
C: C D E G A C'
├─ Simple, folk-like
└─ Good for Japanese-style music
```

---

## Accent Pattern System

Japanese pitch accent patterns control how words sound:

```
Atamadaka (頭高) - First mora high
│
├─ Word: "トウキョウ"
│  ├─ Mora 1 (to): HIGH
│  ├─ Mora 2 (u): low
│  └─ Mora 3 (kyo): low
│
└─ Effect: Creates "falling" melody at word start

Nakadaka (中高) - Middle moras high
│
├─ Word: "サクラ"
│  ├─ Mora 1 (sa): low
│  ├─ Mora 2 (ku): HIGH
│  └─ Mora 3 (ra): low
│
└─ Effect: Creates "bump" in middle of word
```

---

## Parameter Reference

### Time Values (in ticks, where 480 = quarter note at 120 BPM)

| Duration | Ticks | Example |
|----------|-------|---------|
| Whole note | 1920 | Held syllable |
| Half note | 960 | Long syllable |
| Quarter note | 480 | Typical syllable |
| Eighth note | 240 | Short syllable (default) |
| Sixteenth note | 120 | Consonant or brief sound |

### MIDI Note Numbers

```
C3  = 36  (Deep bass)
C4  = 60  (Middle C)
C5  = 84  (High soprano)
C6  = 108 (Very high)

Each semitone = +1 MIDI number
```

### Intensity Scale

```
0-50:    Very quiet (whisper)
50-80:   Normal volume
80-100:  Loud
100-120: Very loud
120-200: Maximum (rarely used)
```

---

## Performance Characteristics

### Processing Speed

For a typical song with 100 notes:

| Operation | Time |
|-----------|------|
| Phonemization | 50ms |
| Melody generation | 500ms |
| Parameter calculation | 100ms |
| File writing | 50ms |
| **Total** | **~700ms (0.7s)** |

### Memory Usage

- Application: ~50 MB
- Per 1000 notes: ~5 MB
- Total typical: ~100 MB

---

## Next Steps

- **[User Guide](User-Guide)** - How to use the application
- **[Usage Examples](Usage-Examples)** - Code examples and patterns
- **[FAQ](FAQ)** - Common questions answered

---

<div align="center">

**Hiro UST Generator v0.2.0**  
Windows Only | Best with OpenUtau | [Quick Start](Quick-Start) • [User Guide](User-Guide) • [Home](Home)

</div>


