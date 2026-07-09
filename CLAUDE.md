# Scriptable iOS Widgets Repository

## Overview

This repository contains a collection of custom widgets and scripts for the [Scriptable iOS app](https://scriptable.app/). Scriptable allows users to write JavaScript code that can create interactive widgets, perform automations, and access device APIs like calendar, weather, and location data.

**Repository**: https://github.com/wonkothesan3/scriptable

## Repository Structure

### Widget Files (Main Scripts)

All widget and script files are JavaScript files at the repository root:

- **DiscordWidget.js** - Discord-themed widget showing date, weather, and calendar events
- **WordClockWidget.js** - Widget displaying time as readable words (word clock)
- **MultiDayCalendarWidget.js** - Calendar widget showing events over multiple days
- **CalendarEventsWidget.js** - Displays all-day and upcoming events (next 6 hours)
- **DailyLogWidget.js** - Activity tracking widget with daily logs
- **DailyLogAggregator.js** - Enhanced version of DailyLogWidget with data grid display
- **TerminalWidget.js** - Terminal-styled widget showing calendar, weather, location, and device stats
- **GenerateTransparentBackground.js** - Utility script to generate transparent backgrounds
- **Cache.js** - Shared caching utility for storing/retrieving data

### Other Files

- **README.md** - User-facing documentation with widget descriptions and setup guides
- **images/** - Directory containing screenshot previews of widgets
- **.gitignore** - Git ignore configuration
- **.git/** - Git repository metadata

## Key Architecture Patterns

### File Header Convention

Every widget file starts with Scriptable metadata comments at the very top:

```javascript
// Variables used by Scriptable.
// These must be at the very top of the file. Do not edit.
// icon-color: deep-purple; icon-glyph: magic;
```

This metadata is **required** by Scriptable and must not be modified.

### Configuration Pattern

All widgets use a `WIDGET_CONFIGURATIONS` or similar constant object at the top of the file for customization:

```javascript
const WIDGET_CONFIGURATIONS = {
    width: 500,
    height: 500,
    bannerHeight: 100,
    fontSize: 25,
    bannerColor: new Color("#5865F2"),
    // ... other config options
};
```

**Important**: Configuration objects contain customizable values like API keys, colors, dimensions, calendar names, and feature toggles. Users should modify these to set up widgets.

### Common Configuration Variables

Across widgets, you'll find these typical configuration needs:

- **API Keys**: `weatherApiKey`, `WEATHER_API_KEY` - Required for OpenWeatherMap API
- **Calendar Names**: `calendarName`, `PERSONAL_CALENDAR_NAME`, `WORK_CALENDAR_NAME` - Must match iOS Calendar app
- **Dimensions**: `width`, `height`, `fontSize`, `bannerHeight`, `roundness`
- **Colors**: `bannerColor`, `backgroundColor`, `infoBackgroundColor` - Use Scriptable `Color` objects
- **Feature Toggles**: `useBackgroundImage`, `USE_BACKGROUND_IMAGE` - Enable/disable features

### Module Pattern

The Cache.js file exports as a module:

```javascript
class Cache {
  constructor(name) { ... }
  async read(key, expirationMinutes) { ... }
  write(key, value) { ... }
}

module.exports = Cache;
```

Widgets that need caching import it (requires manually adding Cache.js to Scriptable):

```javascript
// NOTE: This script uses the Cache script
// Make sure to add the Cache script in Scriptable as well!
const Cache = importModule('Cache');
```

### Date Handling

Widgets extend Date.prototype with utility methods:

```javascript
Date.prototype.addDays = function (days) {
  var date = new Date(this.valueOf());
  date.setDate(date.getDate() + days);
  return date;
};
```

## Technology Stack

- **Language**: JavaScript (ES6+)
- **Runtime**: Scriptable App (iOS)
- **APIs Used**:
  - Scriptable framework (UI drawing, file management, APIs)
  - OpenWeatherMap API (weather data)
  - iOS Calendar API (event data)
  - iOS FileManager API (file storage and caching)
  - iOS Location API (device location)

## Development Workflow

### Local Development Considerations

1. **No local testing**: Scriptable code must run on iOS device or simulator
2. **Manual copying**: Copy-paste JavaScript into Scriptable app for testing
3. **Widget parameters**: Some widgets require parameters passed when adding widget to home screen

### Important Notes for Widget Development

1. **iCloud Storage**: Data is stored in iOS iCloud using FileManager.iCloud()
   - File naming conventions: `YYYY_MM_DD` or `YYYY-MM-DD` for daily logs
   - JSON format for structured data

2. **Cache Expiration**: Cache.js supports expiration in minutes
   ```javascript
   const data = await cache.read('key', expirationMinutes);
   ```

3. **Widget Refresh**: Scriptable widgets refresh periodically; timing constraints apply

4. **Configuration TODO Markers**: Look for `// TODO` comments marking required configuration by users
   - API keys (especially `WEATHER_API_KEY`)
   - Calendar names
   - Location data
   - Custom categories/fields

### Common Dependencies Between Files

- **DailyLogWidget.js** → requires Cache.js
- **DailyLogAggregator.js** → requires Cache.js
- **TerminalWidget.js** → requires Cache.js
- Other widgets are mostly self-contained

## Coding Conventions

### Comments and Documentation

- Scriptable metadata at file top (must not be modified)
- `TODO` comments for required user configuration
- `NOTE` comments for important setup instructions
- Section markers like `/*=========== TITLE ===========*/` for organization
- Minimal inline comments; code should be self-documenting

### Naming Conventions

- **Constants**: `UPPER_SNAKE_CASE` (e.g., `WIDGET_CONFIGURATIONS`, `NUM_COLUMNS`, `TEXT_SIZE`)
- **Functions**: `camelCase` (e.g., `getWeather()`, `formatDate()`)
- **Classes**: `PascalCase` (e.g., `Cache`)
- **Variables**: `camelCase` (e.g., `widgetSize`, `eventList`)

### Color Handling

Colors use Scriptable's Color API:
```javascript
new Color("#5865F2")        // Hex color
Color.white()              // Named colors
new Color("red", 0.8)      // RGB with alpha
```

Consistent color naming in COLORS objects:
```javascript
const COLORS = {
  bg0: '#29323c',
  bg1: '#1c1c1c',
  personalCalendar: '#5BD2F0',
};
```

### Size and Dimension Patterns

Widgets typically define:
- `width`, `height` - overall widget dimensions
- `fontSize` - main text size
- `roundness` - corner radius for rectangles
- `xOffset`, `yOffset` - content positioning
- `bannerHeight`, `logoCircleDiameter` - component-specific dimensions

## Common Patterns in Widget Scripts

### 1. Configuration-First Pattern

All configuration at the top of file, before any execution code or classes.

### 2. Early Exit Pattern

Return early if required configuration is missing:
```javascript
if (WEATHER_API_KEY === 'TODO') {
  console.error('Please set WEATHER_API_KEY in configuration');
  return;
}
```

### 3. Async/Await Pattern

Widgets use async functions for I/O operations:
```javascript
async function fetchWeather() {
  const url = `...`;
  const request = new Request(url);
  return await request.loadJSON();
}
```

### 4. Error Handling

Graceful fallbacks for API failures:
```javascript
try {
  const data = await fetchData();
} catch (error) {
  console.log(`Error: ${error}`);
  // Use cached or default data
}
```

## Testing & Verification

1. **Manual Testing**: Copy script into Scriptable app and run on iOS device
2. **Widget Setup**: Add widget to home screen and verify appearance/functionality
3. **Parameter Passing**: Test with various widget parameter inputs if applicable
4. **Caching**: Verify iCloud sync and cache expiration behavior
5. **API Integration**: Test with actual API keys and network conditions

## File Modification Guidelines

### When Making Changes

1. **Preserve Metadata**: Never modify the Scriptable header comments
2. **Maintain Conventions**: Follow existing naming and structure patterns
3. **Configuration First**: Add new customizable values to config objects, not hardcoded
4. **Documentation**: Add TODO comments for values users must configure
5. **Dependencies**: Document required scripts (e.g., Cache.js requirements)

### Common Tasks

**Adding a new widget**:
1. Create new .js file following naming convention (e.g., `MyWidget.js`)
2. Add Scriptable metadata at top
3. Define WIDGET_CONFIGURATIONS object
4. Organize code with clear sections
5. Add documentation to README.md with screenshot

**Modifying existing widget**:
1. Update configuration values for customizability
2. Preserve existing parameter handling
3. Test cache behavior if applicable
4. Update README if UI/features change

**Adding new configuration option**:
1. Add to WIDGET_CONFIGURATIONS (or equivalent)
2. Document with inline comment explaining purpose
3. Update README.md setup section if user-facing

## Git Workflow

- **Main branch**: Production-ready code
- **Pull requests**: Community contributions reviewed before merging
- **Commit messages**: Clear descriptions of changes
- **Branch**: `claude/claude-md-docs-mi74v2` for development

## Common Gotchas & Important Notes

1. **Scriptable Metadata Required**: The first comment block must stay exactly as-is
2. **Calendar Name Matching**: Calendar names in config must exactly match iOS Calendar app
3. **API Keys**: Many widgets require external API keys (OpenWeatherMap)
4. **iCloud vs Local Storage**: Use `FileManager.iCloud()` for persistent storage
5. **Module Imports**: Scripts referencing Cache.js must have Cache.js added to Scriptable manually
6. **Widget Parameters**: Some widgets require putting a value in the "Widget Params" field (even if it's just "1")
7. **Refresh Rate Limitations**: Scriptable widget refreshes are limited; consider cache expiration times
8. **No npm/Dependencies**: All code must be self-contained or use Scriptable's built-in APIs

## Resources

- [Scriptable App Documentation](https://docs.scriptable.app/)
- [Scriptable Community Examples](https://github.com/topics/scriptable)
- [OpenWeatherMap API](https://openweathermap.org/api)
- [Original Inspiration - evandcoleman's Scriptable Scripts](https://github.com/evandcoleman/scriptable)

## Maintenance Notes

This repository is community-maintained with contributions from multiple developers. When contributing:

1. Test your widget thoroughly on iOS
2. Follow existing code conventions
3. Document required configuration clearly
4. Update README.md with screenshots if adding features
5. Ensure code is readable and commented where non-obvious

---

**Last Updated**: July 8, 2026
**Repository Branch**: claude/claude-md-docs-mi74v2
