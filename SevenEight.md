# SevenEight

**Bundle ID:** com.MLF.SevenEight  
**Platform:** iOS, iPadOS, tvOS  
**Language:** Swift, SwiftUI  
**Started:** October 18, 2025

## Project Overview

SevenEight is a nightstand clock application featuring a programmatic seven-segment LED display and 7-day weather forecast. The app is designed for bedside and desk use across iPhone, iPad, and Apple TV.

## Core Features

### Seven-Segment Display

- **Programmatic rendering** - No font files, drawn using SwiftUI shapes
- Zero third-party dependencies or licensing issues
- Each digit composed of 7 individual segments (a-g)
- Supports all digits 0-9
- Customizable color, segment width, and gap spacing

### Display Layout

- **Upper 2/3:** Large seven-segment clock showing HH:MM
- **Lower 1/3:** Weather forecast placeholder (to be implemented)
- **PM Indicator:** Dot displayed in bottom-right when in 12-hour mode

### Planned Features (Not Yet Implemented)

- Real-time clock updates
- WeatherKit integration for 7-day forecast
- Settings panel:
  - Color selection (Blue, White, Yellow, Red)
  - Temperature units (°F / °C)
  - Time format (12hr / 24hr)
- Device-specific layouts (iPhone bedside vs iPad desk modes)

## Technical Architecture

### Current Files

1. **SevenEightApp.swift** - Main app entry point
1. **ContentView.swift** - Primary view showing clock and weather layout
1. **SevenSegmentDigit.swift** - Programmatic digit rendering component
1. **SevenSegmentClockView.swift** - Four-digit clock display with colon

### Key Components

#### SevenSegmentDigit

- Individual digit display (0-9)
- Uses `HorizontalSegment` and `VerticalSegment` shapes
- Segment mapping dictionary defines which segments light up per digit
- Configurable appearance (color, width, gap)

#### SevenSegmentClockView

- Combines four `SevenSegmentDigit` views
- Adds colon separator between hours and minutes
- Optional PM dot indicator
- Accepts time string in “HH:MM” format

## Design Philosophy

### Keep It Simple

- No unnecessary features or flourishes
- Focus on core functionality first
- Avoid “zombie files” from over-engineering

### Visual Design

- Black background for all layouts
- Seven-segment LED aesthetic (classic digital clock look)
- Clean, minimal interface
- Color-customizable segments

### Multi-Platform Support

- **iPhone:** Bedside nightstand clock (portrait/landscape)
- **iPad:** Desk clock with additional information
- **Apple TV:** Large display for across-the-room visibility

## Development Status

### ✅ Completed

- Project setup and Git repository initialized
- Programmatic seven-segment display rendering
- Basic four-digit clock layout with colon
- Multi-platform support structure (iOS/iPadOS/tvOS)

### 🚧 In Progress

- Real-time clock functionality
- Actual time display (currently shows “88:88” placeholder)

### 📋 Planned

- WeatherKit integration
- Current weather display
- 7-day forecast
- Settings interface
- Color scheme selection
- Temperature and time format toggles
- Device-specific optimizations
- PM indicator functionality

## Git History

**Latest Commit:** 2025 OCT 18 Add programmatic seven-segment display (MLF) 1202

**Previous Commits:**

- 2025 OCT 18 Initial SevenEight project setup (MLF) 0851
- Initial Commit

## Key Decisions

### Why Programmatic Seven-Segment Display?

- **No licensing issues** - No third-party font files
- **Full control** - Customize every aspect of appearance
- **Scalability** - Perfect rendering at any size
- **Learning opportunity** - Similar approach to tally matrix in previous projects

### Why Multi-Platform?

- Leverage SwiftUI’s cross-platform capabilities
- Single codebase supports iPhone, iPad, and Apple TV
- Different use cases: bedside (iPhone), desk (iPad), living room (TV)

## Build Information

**Xcode Version:** 26.0.1  
**Swift Version:** 6.2  
**Deployment Targets:**

- iOS 17.6+
- iPadOS 17.6+
- tvOS 15.6+

## Future Considerations

- Add blinking colon animation
- Add “always-on” display mode for OLED devices
- Add alarm functionality (future versions)
- Add multiple time zone support
- Add custom location for weather
- Add background themes or images

-----

**Status:** Active Development  
**Last Updated:** October 18, 2025