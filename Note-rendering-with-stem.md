

## Quarter Note Rendering: Global vs Local

### Part 1: Global calculation (measure/beat positioning)

This phase determines where the note sits in the score.

#### 1.1 Horizontal positioning (X coordinate) — measure and beat

Location: `src/calcalignmentxposfunctor.cpp`

Process:
1. Each note gets an `Alignment` object representing its time position.
2. The functor visits each alignment in temporal order:
   ```cpp
   // Calculate horizontal space based on duration
   intervalXRel = Alignment::HorizontalSpaceForDuration(
       intervalTime,           // Time difference from previous note
       m_longestActualDur,      // Longest duration in measure
       spacingLinear,           // Linear spacing factor
       spacingNonLinear         // Non-linear spacing factor
   );
   ```
3. The X position accumulates:
   ```cpp
   alignment->SetXRel(m_previousXRel + intervalXRel * DEFINITION_FACTOR * justificationRatio);
   ```
4. The note's final X is:
   ```cpp
   noteX = measure->GetDrawingX() + alignment->GetXRel() + note->GetDrawingXRel()
   ```
   - `measure->GetDrawingX()` = measure's left edge
   - `alignment->GetXRel()` = position within measure (based on beat/time)
   - `note->GetDrawingXRel()` = fine adjustment (e.g., chord spacing)

Result: The note's X is determined by its measure and beat position.

#### 1.2 Vertical positioning (Y coordinate) — pitch

Location: `src/calcalignmentpitchposfunctor.cpp`

Process:
1. Calculate staff location (loc) from pitch:
   ```cpp
   int loc = PitchInterface::CalcLoc(note, layer, layerElement);
   // loc is in half-staff-spaces (0 = middle line, 2 = line above, -2 = line below)
   ```
2. Convert loc to Y offset:
   ```cpp
   int yRel = staff->CalcPitchPosYRel(doc, loc);
   note->SetDrawingYRel(yRel);
   ```
3. Final Y position:
   ```cpp
   noteY = staff->GetDrawingY() + note->GetDrawingYRel()
   ```
   - `staff->GetDrawingY()` = staff's top line position
   - `note->GetDrawingYRel()` = offset based on pitch (loc)

Result: The note's Y is determined by its pitch.

---

### Part 2: Local rendering (notehead and stem attachment)

Given the note's position, this phase draws the notehead and attaches the stem.

#### 2.1 Notehead rendering

Location: `src/view_element.cpp:1408-1506`

```cpp
void View::DrawNote(...) {
    // Get the calculated global position
    int noteY = element->GetDrawingY();  // From global calculation
    int noteX = element->GetDrawingX();  // From global calculation
    
    // Get the notehead glyph
    char32_t fontNo = note->GetNoteheadGlyph(drawingDur);  // SMUFL_E0A4_noteheadBlack
    
    // Draw the notehead at the calculated position
    this->DrawSmuflCode(dc, noteX, noteY, fontNo, staffSize, cueSize, true);
}
```

The notehead is drawn at `(noteX, noteY)`.

#### 2.2 Stem attachment — seamless connection

Location: `src/calcstemfunctor.cpp:340-406` (calculation) and `src/view_element.cpp:1605-1654` (rendering)

The stem attaches to the notehead using SMuFL anchor points.

Step 1: Calculate stem attachment point (`src/note.cpp:481-544`)

For stem up:
```cpp
Point Note::GetStemUpSE(const Doc *doc, int staffSize, bool isCueSize) {
    // Default: right edge of notehead, slight Y offset
    Point p(defaultXShift, defaultYShift);
    
    // Get the notehead glyph
    char32_t code = this->GetNoteheadGlyph(this->GetDrawingDur());
    const Glyph *glyph = resources->GetGlyph(code);
    
    // Use SMuFL anchor point if available (seamless attachment!)
    if (glyph->HasAnchor(SMUFL_stemUpSE)) {
        const Point *anchor = glyph->GetAnchor(SMUFL_stemUpSE);
        p = doc->ConvertFontPoint(glyph, *anchor, staffSize, isCueSize);
    }
    
    return p;  // Returns offset from notehead center
}
```

For stem down:
```cpp
Point Note::GetStemDownNW(...) {
    // Similar, but uses SMUFL_stemDownNW anchor
}
```

The anchor point (`SMUFL_stemUpSE` or `SMUFL_stemDownNW`) is defined in the glyph metadata (from `Bravura.xml`), providing the exact attachment point on the notehead.

Step 2: Calculate stem position and length (`src/calcstemfunctor.cpp:378-406`)

```cpp
// Get the attachment point relative to notehead
Point p = m_interface->GetStemUpSE(m_doc, staffSize, drawingCueSize);

// Set stem's relative position to notehead
stem->SetDrawingXRel(p.x);  // X offset from note center
stem->SetDrawingYRel(p.y);   // Y offset from note center

// Calculate stem length
int baseStem = -(m_interface->CalcStemLenInThirdUnits(m_staff, stemDir) * thirdUnit);
int stemShortening = p.y;  // Adjust for notehead attachment point
stem->SetDrawingStemLen(baseStem + stemShortening);
```

Step 3: Render the stem (`src/view_element.cpp:1639-1641`)

```cpp
void View::DrawStem(...) {
    // Stem's absolute position = note position + stem's relative position
    int stemX = stem->GetDrawingX();  // = noteX + stem->GetDrawingXRel()
    int stemY = stem->GetDrawingY();  // = noteY + stem->GetDrawingYRel()
    
    // Draw vertical line from stem start to stem end
    this->DrawVerticalLine(dc, 
        stemY,  // Start Y (at notehead attachment point)
        stemY - (stem->GetDrawingStemLen() + stem->GetDrawingStemAdjust()),  // End Y
        stemX,  // X position (at notehead edge)
        stemWidth
    );
}
```

---

### Summary: The complete flow

```
GLOBAL CALCULATION PHASE:
┌─────────────────────────────────────────────────┐
│ 1. CalcAlignmentXPosFunctor                     │
│    → Determines noteX based on measure/beat     │
│    → noteX = measureX + alignmentXRel + noteXRel │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│ 2. CalcAlignmentPitchPosFunctor                 │
│    → Determines noteY based on pitch            │
│    → noteY = staffY + pitchYRel                  │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│ 3. CalcStemFunctor                              │
│    → Calculates stem direction (up/down)         │
│    → Gets stem attachment point from glyph      │
│    → stemXRel = GetStemUpSE().x                 │
│    → stemYRel = GetStemUpSE().y                  │
│    → stemLen = baseLength + stemShortening       │
└─────────────────────────────────────────────────┘

LOCAL RENDERING PHASE:
┌─────────────────────────────────────────────────┐
│ 4. View::DrawNote()                            │
│    → Draws notehead at (noteX, noteY)         │
│    → Uses SMUFL_E0A4_noteheadBlack glyph      │
└─────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────┐
│ 5. View::DrawStem()                             │
│    → stemX = noteX + stemXRel                   │
│    → stemY = noteY + stemYRel                   │
│    → Draws vertical line from stemY to        │
│       stemY - stemLen                           │
│    → Seamlessly attached via anchor point!      │
└─────────────────────────────────────────────────┘
```

Key points:
- Global: X from measure/beat, Y from pitch.
- Local: Notehead at `(noteX, noteY)`. Stem attaches via SMuFL anchor points (`SMUFL_stemUpSE`/`SMUFL_stemDownNW`), ensuring alignment with the notehead edge. The anchor coordinates come from the glyph metadata, not hardcoded values.






## SVG Path Content XML Files for Quarter Note Rendering

For a quarter note, 2 source XML files are used:

### 1. Font metadata file (bounding boxes and anchor points)

Location: `data/Bravura.xml`

Purpose: Contains metadata for all glyphs in the font, including:
- Bounding boxes (x, y, width, height)
- Anchor points (for stem attachment)
- Horizontal advance

For E0A4 (noteheadBlack), the entry is:
```xml
<g c="E0A4" x="0.0" y="-125.0" w="295.0" h="250.0" h-a-x="295" n="noteheadBlack">
  <a n="cutOutNW" x="0.21" y="0.3" />
  <a n="cutOutSE" x="0.94" y="-0.3" />
  <a n="splitStemDownNE" x="0.97" y="-0.25" />
  <a n="splitStemDownNW" x="0.12" y="-0.42" />
  <a n="splitStemUpSE" x="1.09" y="0.39" />
  <a n="splitStemUpSW" x="0.31" y="0.36" />
  <a n="stemDownNW" x="0.0" y="-0.17" />      ← Stem attachment point (down)
  <a n="stemUpSE" x="1.18" y="0.17" />        ← Stem attachment point (up)
</g>
```

Key data:
- Bounding box: `x="0.0" y="-125.0" w="295.0" h="250.0"`
- Anchor points: `stemDownNW` and `stemUpSE` (used for stem attachment)

### 2. Glyph SVG path file (actual shape)

Location: `data/Bravura/E0A4.xml`

Purpose: Contains the SVG path data that defines the notehead shape.

Content:
```xml
<g id="E0A4">
  <path transform="scale(1,-1)" 
        d="M97 -125c-54 0 -97 31 -97 83c0 86 88 167 198 167c57 0 97 -32 97 -83c0 -85 -109 -167 -198 -167z" />
</g>
```

This is the SVG path that draws the filled black notehead.

### 3. Stem: not from an SVG file

The stem is not loaded from an SVG file. It is drawn programmatically as a vertical line using `DrawVerticalLine()` in `src/view_graph.cpp:27-38`.

---

## Summary

For rendering a quarter note, 2 XML source files are used:

1. `data/Bravura.xml` (line 154-162)
   - Font metadata
   - Bounding box and anchor points for E0A4
   - Loaded during font initialization (`Resources::LoadFont()`)

2. `data/Bravura/E0A4.xml`
   - SVG path content for the notehead
   - Loaded on demand when rendering (`Glyph::GetXML()`)

The stem is drawn as a line, not from an SVG file.

Note: If using a different font (e.g., Leipzig, Petaluma), the files would be:
- `data/Leipzig.xml` and `data/Leipzig/E0A4.xml`
- `data/Petaluma.xml` and `data/Petaluma/E0A4.xml`

The structure is the same; only the font name changes.