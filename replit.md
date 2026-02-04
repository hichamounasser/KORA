# Kora (كورة) - Football Scores App

## Overview

Kora is a mobile-first football scores application built for Arabic-speaking fans. The app provides real-time match tracking, tournament schedules, news, transfers, and competition browsing with full RTL (right-to-left) support. Built using Expo/React Native for cross-platform mobile development with an Express.js backend, the application follows a dark theme design inspired by stadium atmospheres.

## Recent Changes (February 4, 2026)

- **API Migration**: Switched from AllSportsAPI to API-Football (RapidAPI) for better coverage of major leagues
- **Major Redesign**: Complete overhaul with 6-tab navigation structure
- **New Tabs**: Added News (أخبار), Transfers (انتقالات), My Teams (فرقي), and More (المزيد)
- **Competition Grouping**: Matches now grouped by competition with colored headers featuring left borders, quick links, and match counts
- **Enhanced Match Cards**: Larger cards with time capsules, prominent colored status badges (red=live with pulse, green=finished, gray=not started)
- **Swipe Gestures**: Swipe left on match cards to toggle favorites
- **Match Details Redesign**: Hero section with 5 animated tabs (Overview, Statistics, Head-to-Head, Absences, Top Scorers)
- **Countdown Timer**: Real-time countdown for upcoming matches with animation
- **Statistics Tab**: Progress bars for visual comparison between teams
- **News Screen**: Category filtering (All, European, Arabic, English, Spanish) with colored tags
- **Transfers Screen**: Colored transfer fees, multiple filtering options, player avatars
- **My Teams Screen**: Enhanced empty state with suggestions and "Add Team" button
- **Competitions Screen**: List view with star favorites and section headers

## User Preferences

Preferred communication style: Simple, everyday language.
Primary language: Arabic (RTL)
Theme preference: Dark mode

## System Architecture

### Frontend Architecture
- **Framework**: Expo SDK 54 with React Native 0.81, targeting iOS and Android
- **Navigation**: React Navigation v7 with a hybrid structure:
  - Root stack navigator for app-level screens (modals, detail views, search)
  - Bottom tab navigator with 6 main tabs (Matches, My Teams, Tournaments, Transfers, News, More)
  - Nested stack navigators within each tab for screen hierarchy
- **State Management**: 
  - AppContext for global settings (language, theme, notifications, favorites, lite mode)
  - TanStack React Query for server state and data fetching
  - AsyncStorage for persisting user preferences
- **Styling**: StyleSheet-based theming with a centralized theme system in `client/constants/theme.ts`
- **Animations**: React Native Reanimated for smooth UI interactions
- **Gestures**: react-native-gesture-handler for swipe interactions
- **RTL Support**: Native RTL layout using I18nManager with Arabic as the primary language

### Backend Architecture
- **Framework**: Express.js v5 running on Node.js
- **API Pattern**: RESTful endpoints prefixed with `/api`
- **Development**: Uses tsx for TypeScript execution during development
- **Production**: Bundled with esbuild to `server_dist/` directory

### Data Storage
- **Current**: Mock data in `client/data/mockData.ts` for development
- **User Preferences**: AsyncStorage with key `@kora_settings`
- **ORM**: Drizzle ORM with PostgreSQL dialect (ready for production)
- **Schema Location**: `shared/schema.ts` contains database table definitions

### Code Organization
- `client/` - React Native/Expo frontend code
  - `components/` - Reusable UI components (MatchCard, CompetitionCard, CompetitionHeader, etc.)
  - `screens/` - Screen-level components (TodayScreen, MatchDetailScreen, NewsScreen, TransfersScreen, etc.)
  - `navigation/` - Navigation configuration (MainTabNavigator, RootStackNavigator, 6 stack navigators)
  - `contexts/` - React contexts (AppContext for global state)
  - `hooks/` - Custom React hooks (useTheme, useScreenOptions)
  - `constants/` - Theme and design tokens
  - `data/` - Mock data for development (matches, competitions, news, transfers, players)
  - `types/` - TypeScript type definitions (Match, Competition, NewsItem, Transfer, Player, etc.)
- `server/` - Express backend code
- `shared/` - Code shared between client and server (schemas, types)
- `scripts/` - Build and deployment scripts
- `assets/images/` - App icons, splash screens, empty states, placeholders

### Key Design Patterns
- **Path Aliases**: `@/` maps to `client/`, `@shared/` maps to `shared/`
- **Theming**: Color system with dark mode, sports-focused green accent color (#00D665)
- **Typography**: Cairo Arabic font family for all text
- **Component Pattern**: Themed wrapper components (ThemedText, ThemedView) for consistent styling
- **Translations**: Centralized translation system in AppContext supporting Arabic and English
- **Status Colors**: Live (red #FF3B30), Finished (green #34C759), Not Started (gray)
- **Category Colors**: Urgent news (red), Transfer news (blue #007AFF), League news (green)

## App Features

### مباريات (Matches) Tab
- Shows today's matches grouped by competition with CompetitionHeader
- Competition headers with colored left border (#00D665), quick links (matches, standings, scorers)
- Day selector (yesterday, today, tomorrow) with animated navigation
- Match cards display team logos, names, scores, time capsules, and status badges
- Swipe left on match card to toggle favorites
- Pull-to-refresh functionality
- Tap match to view full details

### تفاصيل المباراة (Match Details)
- Hero section with team logos, names, and scores
- 5 animated tabs with horizontal scroll:
  - **نظرة عامة (Overview)**: Countdown timer for upcoming matches, date/time/venue info
  - **الإحصائيات (Statistics)**: Progress bars comparing team stats visually
  - **المواجهات (Head-to-Head)**: Historical match results between teams
  - **الغيابات (Absences)**: Injured/suspended players with status indicators
  - **الهدافين (Top Scorers)**: Player photos with rank badges and goal counts
- Share button and favorite star button
- Competition and round information

### أخبار (News) Tab
- Category filtering: All, European, Arabic, English, Spanish
- Featured news cards with large images
- Colored tags: Urgent (red), Transfer (blue), League (green)
- News detail view with full article

### انتقالات (Transfers) Tab
- Filter buttons: Latest, Amount, Oldest
- Transfer cards with player avatars
- Colored transfer fees in green (#22C55E) with € symbol
- From/To team indicators with logos

### فرقي (My Teams) Tab
- Empty state with heart icon and encouraging message
- "Add Team" button for adding favorites
- Suggested popular teams in grid layout
- Shows matches for favorite teams when added

### بطولات (Tournaments) Tab
- List view of all competitions
- Star button for each competition to toggle favorites
- Section headers for Favorites and Important Competitions
- Tap to view competition matches with filter options

### المزيد (More/Settings) Tab
- User profile section
- Notification toggle
- Appearance settings (dark mode)
- Language toggle (Arabic/English)
- Timezone settings
- Lite mode toggle for data saving
- About and privacy information

## External Dependencies

### Third-Party Services
- **Fonts**: Google Fonts (Cairo family) via `@expo-google-fonts/cairo`
- **Icons**: Expo Vector Icons with Feather icon set

### Development Environment
- **Replit Integration**: Uses Replit environment variables for CORS and deployment
- **Metro Bundler Proxy**: Configured for Replit's domain proxying

### Key npm Packages
- `expo-haptics` - Haptic feedback for touch interactions
- `expo-blur` - Blur effects for iOS-style headers
- `expo-image` - Optimized image loading
- `@react-native-async-storage/async-storage` - Persisting user preferences
- `react-native-gesture-handler` - Swipe gestures on match cards
- `react-native-reanimated` - Tab animations and countdown timer
- `react-native-keyboard-controller` - Keyboard-aware scroll views
- `react-native-safe-area-context` - Safe area handling for notched devices
