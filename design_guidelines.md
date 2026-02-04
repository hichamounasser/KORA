# ⚽ Football Scores App - Design Guidelines

## 1. Brand Identity

**Purpose**: A fast, elegant football scores app for Arabic-speaking fans to track daily matches, tournament schedules, and live results across major competitions.

**Aesthetic Direction**: **Bold/Striking** with a sports-focused dark theme. Think stadium atmosphere - dramatic contrasts, action-ready energy, with sharp green accents that evoke the pitch. Clean information hierarchy that prioritizes match data at a glance.

**Memorable Element**: The app's strength is CLARITY under pressure - during live matches, scores update seamlessly with subtle animations, and the dark interface reduces eye strain during late-night games.

## 2. Navigation Architecture

**Root Navigation**: Tab Bar (4 tabs)
- **اليوم** (Today) - Daily matches feed
- **الموسم** (Season) - Upcoming season events calendar
- **البطولات** (Tournaments) - Tournament grid browser
- **الإعدادات** (Settings) - App preferences

**Navigation Flow**:
- Tab 1 (اليوم): Stack with match detail modal
- Tab 2 (الموسم): Single screen
- Tab 3 (البطولات): Stack → Tournament Details → Match Detail
- Tab 4 (الإعدادات): Single screen with local preferences

**RTL Support**: All layouts mirror for Arabic (text alignment, navigation direction, icon positions).

## 3. Screen-by-Screen Specifications

### Screen 1: اليوم (Today's Matches)
**Purpose**: Quick scan of today's matches with live score updates.

**Layout**:
- Header: Transparent, title centered "اليوم", no back button, right button (filter icon)
- Root view: ScrollView with top inset: headerHeight + 16, bottom inset: tabBarHeight + 16
- Content: Vertical list of match cards, grouped by time periods (مباشر/Upcoming/Finished)

**Components**:
- Match Card:
  - Team 1 logo + name (right side for RTL)
  - Score or time (center, large)
  - Team 2 logo + name (left side for RTL)
  - Competition badge + name (below, small)
  - Status pill (لم تبدأ/مباشر/انتهت) with color coding
  - Subtle shadow on dark background
- Empty state: If no matches, show "لا توجد مباريات اليوم" with empty-today.png illustration

**Interactions**: Tap card → Navigate to Match Detail screen (modal)

### Screen 2: الموسم (Season Calendar)
**Purpose**: Preview upcoming major football events with countdown timers.

**Layout**:
- Header: Transparent, title centered "الموسم الكروي"
- Root view: ScrollView with top inset: headerHeight + 16, bottom inset: tabBarHeight + 16
- Content: Vertical list of event cards

**Components**:
- Event Card:
  - Event name (large, bold)
  - Competition logo
  - Countdown: "يبدأ بعد X يوم"
  - Start date (small)
- Empty state: empty-season.png with "لا توجد أحداث قادمة"

### Screen 3: البطولات (Tournaments Grid)
**Purpose**: Browse all competitions visually.

**Layout**:
- Header: Transparent, title centered "البطولات"
- Root view: ScrollView with 2-column Grid, top inset: headerHeight + 16, bottom inset: tabBarHeight + 16

**Components**:
- Tournament Card:
  - Competition logo (large, centered)
  - Competition name (below logo)
  - Rounded corners, subtle highlight on press
- Empty state: empty-tournaments.png

**Interactions**: Tap card → Tournament Detail screen (push)

### Screen 4: Tournament Detail
**Purpose**: View all matches in a specific competition.

**Layout**:
- Header: Default with back button (left for RTL), title: [Tournament Name], right button: filter icon
- Root view: ScrollView with top inset: 16, bottom inset: tabBarHeight + 16
- Content: Match list (reuse Today's match cards), filterable by date/round

**Components**:
- Filter chips at top: "الكل" / "الجولة 1" / "الجولة 2" / date picker
- Match cards (same as Today screen)

### Screen 5: Match Detail (Modal)
**Purpose**: Detailed view of a single match.

**Layout**:
- Header: Default with close button (X), title: "تفاصيل المباراة"
- Root view: ScrollView with top inset: 16, bottom inset: 16
- Content: Centered match info card

**Components**:
- Team logos (large)
- Team names
- Score (very large, center)
- Match time/date
- Competition name + logo
- Status pill (color-coded)
- Optional: Match stats (possession, shots, cards) if available

### Screen 6: الإعدادات (Settings)
**Purpose**: Local app preferences.

**Layout**:
- Header: Transparent, title centered "الإعدادات"
- Root view: ScrollView with top inset: headerHeight + 16, bottom inset: tabBarHeight + 16

**Components**:
- User avatar (generated preset)
- Display name field
- Theme toggle (Dark/Light - default Dark)
- Notification preferences
- Time zone selector
- Language selector (العربية/English)
- About/Privacy links

## 4. Color Palette

**Primary**: `#00D665` (Vibrant pitch green - for live status, accents)  
**Background**: `#0A0E14` (Deep stadium black)  
**Surface**: `#1C2128` (Card backgrounds)  
**Surface Elevated**: `#262C36` (Selected cards, headers)  
**Border**: `#30363D` (Subtle dividers)  
**Text Primary**: `#E6EDF3` (High contrast white)  
**Text Secondary**: `#8B949E` (Muted gray for metadata)  
**Status Live**: `#FF4D4D` (Urgent red for live matches)  
**Status Upcoming**: `#58A6FF` (Calm blue)  
**Status Finished**: `#8B949E` (Neutral gray)  

## 5. Typography

**Primary Font**: Cairo (Google Font - excellent Arabic support, modern sports aesthetic)  
**Body Font**: Same (Cairo works for both display and body in Arabic)

**Type Scale**:
- Display: Cairo Bold 28sp (screen titles)
- Title: Cairo Bold 20sp (card headers)
- Body: Cairo Regular 16sp (match info)
- Caption: Cairo Regular 14sp (timestamps, competition names)
- Score: Cairo Bold 36sp (match scores)

## 6. Assets to Generate

**App Icon** (`icon.png`): Football inside a dark hexagon with green accent stroke  
**Splash Icon** (`splash-icon.png`): Simplified version of app icon  
**Empty Today** (`empty-today.png`): Minimalist illustration of empty stadium seats, dark tones with subtle green outline, WHERE USED: Today screen when no matches  
**Empty Season** (`empty-season.png`): Calendar icon with football, WHERE USED: Season screen when no events  
**Empty Tournaments** (`empty-tournaments.png`): Trophy silhouette in dark gradient, WHERE USED: Tournaments screen if data fails  
**Default Team Logo** (`team-placeholder.png`): Generic shield icon for missing team logos  
**Default Competition Logo** (`competition-placeholder.png`): Football icon for missing competition badges  
**User Avatar Preset** (`avatar-default.png`): Simple circular football icon for Settings screen  

**Visual Style for Assets**: Clean, vector-style illustrations with dark backgrounds and green accent lines. Avoid realistic or cluttered designs. Keep it minimal and symbolic.

---

**Final Notes**:
- All interactive elements must have press states (subtle opacity change or scale 0.98)
- Match cards with live status should pulse subtly every 2 seconds
- RTL support is CRITICAL - test all layouts mirrored
- Tab bar icons: Use Feather icons (home, calendar, grid, settings)
- Loading states: Use dark spinners with green accent color