# Pi Digit Generator

A high-performance, real-time π (pi) digit generator built with vanilla JavaScript. Watch as digits of pi are calculated and displayed in real-time with configurable speeds up to thousands of digits per second.

![Pi Generator Demo](screenshot.png)

## Features

### Core Functionality
- **Arbitrary Precision Computation**: Uses Machin's formula with BigInt for unlimited digit generation
- **Real-time Display**: Streaming digit output with line numbers and syntax highlighting
- **High Performance**: Optimized rendering with batched updates (100ms refresh rate)
- **Memory Efficient**: Automatically computes more digits as needed in 1000-digit batches

### User Interface
- **Adaptive Layout**: Automatically adjusts to window size and device
- **Responsive Design**: Mobile-friendly with touch support
- **Clean Metrics**: Real-time performance monitoring (speed, memory, CPU, runtime)
- **Collapsible Help**: Keyboard shortcuts guide (press `?` to toggle)

### Performance Metrics
- **Expected Speed**: Theoretical speed based on your setting
- **Actual Speed**: Real measured performance (digits/second)
- **Memory Usage**: JavaScript heap usage (Chrome/Edge only)
- **CPU Usage**: Estimated CPU load based on computation time
- **Runtime**: Total elapsed time since generation started
- **Digit Count**: Total digits generated

### Speed Control
- **Ultra-fast speeds**: From 0.1ms (10,000 d/s) to 100ms (10 d/s) per digit
- **Smart batching**: Bypasses browser 4ms timer limit by generating multiple digits per interval
- **Adaptive rendering**: Display updates every 100ms regardless of generation speed

## How to Use

### Getting Started
1. Open `pi_generator.html` in any modern web browser
2. Click **▶ Start** or press `Space` to begin generation
3. Adjust speed using the slider or keyboard shortcuts
4. Watch the digits appear in real-time!

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Start/Pause generation |
| `R` | Reset to initial state |
| `T` | Run verification test (200 digits) |
| `?` | Toggle help section |
| `↑` | Speed up (cycle through presets) |
| `↓` | Slow down (cycle through presets) |

### Speed Presets

| Key | Speed | Expected d/s |
|-----|-------|--------------|
| `1` | 0.1ms | 10,000 |
| `2` | 0.5ms | 2,000 |
| `3` | 1ms | 1,000 |
| `4` | 2ms | 500 |
| `5` | 5ms | 200 |
| `6` | 10ms | 100 |
| `7` | 20ms | 50 |
| `8` | 50ms | 20 |
| `9` | 100ms | 10 |

## Technical Details

### Pi Computation Algorithm

The application uses **Machin's formula** for computing pi:

```
π = 16·arctan(1/5) - 4·arctan(1/239)
```

This formula is implemented using:
- **BigInt arithmetic** for arbitrary precision
- **Taylor series expansion** for arctan calculations
- **Incremental computation** - generates more digits on demand

### Architecture

```
┌─────────────────────────────────────────────────┐
│              User Interface                      │
│  (Controls, Display, Metrics, Help)              │
└──────────────┬──────────────────────────────────┘
               │
┌──────────────┴──────────────────────────────────┐
│         Generation Engine                        │
│  ┌──────────────┐  ┌──────────────┐             │
│  │ Digit Gen    │  │ Display      │             │
│  │ (4ms loop)   │  │ Update       │             │
│  │              │  │ (100ms loop) │             │
│  └──────────────┘  └──────────────┘             │
└──────────────┬──────────────────────────────────┘
               │
┌──────────────┴──────────────────────────────────┐
│         Pi Generator Core                        │
│  (Machin's Formula + BigInt)                     │
└─────────────────────────────────────────────────┘
```

### Performance Optimizations

1. **Batched Display Updates**: DOM updates occur every 100ms instead of per digit
2. **Multi-digit Generation**: For speeds below 4ms, generates multiple digits per interval
3. **Incremental Computation**: Only computes additional digits when needed
4. **Efficient Formatting**: Reuses formatPiDisplay function with line wrapping
5. **Adaptive Layout**: Calculates characters per line based on actual window width

### Browser Compatibility

- **Chrome/Edge**: Full support including memory metrics
- **Firefox**: Full support (memory metrics not available)
- **Safari**: Full support (memory metrics not available)
- **Mobile**: Responsive design adapts to smaller screens

## Code Structure

```
pi_generator.html
├── Styles (lines 7-233)
│   ├── Layout & responsive design
│   ├── Control panel styling
│   └── Metrics & help section
│
├── HTML Structure (lines 235-343)
│   ├── Pi display area with line numbers
│   ├── Control panel (buttons & speed slider)
│   ├── Metrics grid (6 metric cards)
│   ├── Test results section
│   └── Collapsible help section
│
└── JavaScript (lines 345-977)
    ├── PiGenerator class (Machin's formula)
    ├── Display formatting & updates
    ├── Performance metrics tracking
    ├── Keyboard event handlers
    └── Window resize handlers
```

## Implementation Highlights

### Pi Generator Class
Located at `pi_generator.html:345-436`

```javascript
class PiGenerator {
    constructor()
    reset()
    arctan(x, numDigits)      // Taylor series for arctan
    computePi(numDigits)       // Machin's formula
    nextDigit()                // Stream next digit
    getDigits()                // Get all computed digits
}
```

### Display Formatting
Located at `pi_generator.html:515-551`

- Adaptive line width based on window size
- Line numbers showing digit position
- Latest digit highlighting with animation
- Full reformat every 100ms for consistency

### Speed Optimization
Located at `pi_generator.html:615-647`

```javascript
// Generate multiple digits per call when speed < 4ms
const digitsPerCall = currentSpeed < 4
    ? Math.ceil(4 / currentSpeed)
    : 1;
```

## Testing

The built-in verification test compares the first 200 generated digits against known pi digits. Run it by:
- Clicking **✓ Test** button
- Pressing `T` key

Expected output: ✓ TEST PASSED: All 200 digits match!

## Performance Notes

### Speed Limitations

1. **Browser Timer**: Minimum 4ms interval enforced by browsers
   - Solution: Generate multiple digits per interval

2. **BigInt Computation**: Slows down as digit count increases
   - First 1000 digits: very fast
   - 10,000+ digits: noticeably slower
   - 100,000+ digits: significant slowdown

3. **Memory**: Limited by browser JavaScript heap
   - Chrome/Edge: ~1-2GB typical limit
   - Firefox: Similar limits
   - Mobile: More constrained

### Recommended Settings

- **For smooth experience**: 1-10ms (100-1000 d/s)
- **For maximum speed**: 0.1-0.5ms (2000-10000 d/s theoretical)
- **For visualization**: 20-100ms (10-50 d/s)

## Known Limitations

1. **Memory Growth**: Pi string grows indefinitely until browser limit
2. **Computation Slowdown**: BigInt operations slow with larger numbers
3. **Memory Metrics**: Only available in Chromium-based browsers
4. **CPU Usage**: Estimate only, not precise measurement

## Future Enhancements

Potential improvements:
- [ ] Export digits to file
- [ ] Search for patterns in generated digits
- [ ] Different pi calculation algorithms (Chudnovsky, BBP)
- [ ] Multi-threaded computation with Web Workers
- [ ] Digit statistics and analysis
- [ ] Custom digit highlighting
- [ ] Save/restore sessions

## License

This is a demonstration project created with Claude Code. Feel free to use and modify as needed.

## Credits

- **Algorithm**: Machin's Formula (discovered 1706)
- **Implementation**: JavaScript with BigInt (ES2020)
- **UI Design**: Modern responsive web design
- **Built with**: Claude Code

---

**Last Updated**: 2025-01-11
**Version**: 1.0.0
