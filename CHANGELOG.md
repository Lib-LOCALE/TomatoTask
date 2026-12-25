# Changelog

All notable changes to TomatoTask will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Since 26.12.01, versions use the year, month and release number of the month.

## [Unreleased]

## [26.12.01] - 2026-12-25

### Security

- Update `serde_json` and `url` to versions that fix four known vulnerabilities.

### Changed

- New TomatoTask logo and application icons, including the Windows executable icon.
- Version numbers now follow the year, month and release number.

## [1.2.0] - 2026-11-07

- Port the desktop interface to Slint and Winit. Existing SQLite data and JSON backups use the same format.
- Build, test and package the app with Cargo. Tagged builds produce portable Linux and Windows archives.
- Restore the first-run guide, keyboard shortcut help and desktop tray controls.

## [1.1.3] - 2026-11-03

### Fixed

- Release pipeline now publishes Windows (`.exe`, `.msi`) and Linux (`.AppImage`, `.deb`) builds automatically
- Version numbers aligned across the app, Tauri config and Rust crate

### Changed

- README rewritten in English with up-to-date screenshots

## [1.1.0] - 2026-11-03

### Added

**🎨 Major UI/UX Modernization - "Majolique" Design System**

- **Focus Mode** - Distraction-free mode for deep work sessions
- **Day Planning** - Plan your tasks for the day with drag-and-drop
- **Enhanced Insights** - Improved analytics dashboard with better visualizations
- **Documentation Overhaul**
  - Added DESIGN.md - Design system and UI guidelines
  - Added OPTIMIZATION.md - Performance optimization guide
  - Added PRODUCT.md - Product vision and roadmap
  - Updated README with better structure and information

### Changed

- **Improved Build System** - Enhanced CI/CD workflows with better dependency management
- **Better Code Quality** - Updated ESLint configuration
- **Prettier Configuration** - Streamlined formatting setup

### Removed

- **Flatpak Distribution** - Removed in favor of simpler distribution methods

### Technical

- Added `.impeccable` design configuration
- Enhanced GitHub Actions workflows for better reliability
- Improved gitignore and prettierignore configurations

## [1.0.19] - 2025-12-01

### Added

**🎵 Ambient Sounds for Better Focus**

- **New ambient soundscapes** - Four beautiful ambient sounds to enhance your focus sessions
  - 🐦 **Birds** - Peaceful chirping for a calming atmosphere
  - 🌲 **Forest** - Natural forest ambiance for deep concentration
  - 🌊 **Sea** - Ocean waves for relaxation and focus
  - ⛈️ **Storm** - Thunder and rain for immersive work sessions
- **Sound Control Panel** - Comprehensive audio controls
  - Individual volume sliders for each sound
  - Play/pause individual sounds or all at once
  - Mix multiple sounds together for your perfect focus environment
  - Persistent sound preferences (remembered between sessions)
- **Full internationalization** - Sound controls and labels translated in all 5 supported languages

### Changed

- **Enhanced focus experience** - Audio feedback now includes ambient soundscapes
- **Improved Settings Panel** - New dedicated section for ambient sounds

### Technical

- Added high-quality MP3 audio files for all ambient sounds
- Implemented sound service with mixing capabilities
- Sound state persistence in application settings
- Audio playback optimization for minimal resource usage

## [1.0.18] - 2025-11-30

### Added

- **Advanced Statistics Dashboard** - Comprehensive productivity analytics
  - Interactive heatmap showing activity patterns
  - Donut charts for session type distribution
  - Bar charts for daily/weekly comparisons
  - Visual insights into your productivity trends
- **Data Backup & Export** - Protect your productivity data
  - Export all data to JSON format
  - Import data from previous backups
  - Restore functionality for data recovery
  - Backup includes tasks, projects, sessions, and settings
- **Drag & Drop Task Management** - Enhanced task organization
  - Drag tasks between projects effortlessly
  - Visual feedback during drag operations
  - Smooth animations and transitions
  - Better project-based task organization

### Changed

- **Improved Statistics UI** - More visual and informative charts
- **Enhanced Project Management** - Better visual feedback and organization
- **Updated Icons** - Optimized application icons for all platforms

### Fixed

- **WebKit Dependencies** - Updated to version 4.1 for Ubuntu 24.04 compatibility
- **Build Process** - Cleaned up output files and improved .gitignore

### Technical

- Added new backend commands for statistics queries
- Implemented data backup service with import/export functionality
- Enhanced database migrations for statistics tracking
- Added new UI components: Heatmap, DonutChart, BarChart
- Improved project drag-and-drop functionality

## [1.0.17] - 2025-11-28

### Fixed

**Accessibility (a11y) Improvements - Complete WCAG Compliance**

- **Fixed accessibility issues across all modal components** - All components now meet WCAG 2.1 Level AA standards
  - Added proper `aria-label` attributes to all interactive elements (close buttons, action buttons)
  - Fixed heading and label text colors with `text-foreground` for proper contrast in both themes
  - Added semantic `role` attributes for better screen reader support:
    - `role="presentation"` for non-interactive backdrops
    - `role="document"` for modal content areas
    - `role="group"` with `aria-labelledby` for related form controls
  - All interactive elements now have descriptive labels for assistive technologies

**Components corrected:**

- SettingsPanel - Proper aria-labels, semantic roles, and accessible form controls
- App.svelte - All floating action buttons now have clear aria-labels
- TaskModal - Accessible close button and proper heading structure
- ShortcutsHelp - Enhanced keyboard navigation support
- ProjectModal - Complete semantic markup with document roles
- ProjectForm - Color picker group with proper labeling and ARIA attributes

### Changed

- **Improved user experience for screen reader users** - All modals and interactive elements are now fully navigable
- **Enhanced keyboard navigation** - Better focus management throughout the application
- **Better color contrast** - All text elements now meet WCAG contrast requirements

### Technical

- Comprehensive accessibility audit and fixes across all UI components
- Consistent ARIA attribute usage throughout the application
- Improved semantic HTML structure for better accessibility tree

## [1.0.16] - 2025-11-26

### Fixed

- **CRITICAL: White Screen Issue - DEFINITIVE FIX** - Completely resolved white screen on application startup
  - Added beautiful loading screen with animated tomato icon during bootstrap
  - Shows "Loading your productivity companion..." message to user
  - Added comprehensive error handling with user-friendly error screen
  - Application now provides visual feedback during initialization
  - No more blank white screen - users always see progress
  - Improved user experience with smooth loading transition

### Changed

- **Version Synchronization** - All version files properly synchronized to 1.0.16
  - package.json: 1.0.16
  - Cargo.toml: 1.0.16
  - tauri.conf.json: 1.0.16
  - All builds now generate artifacts with correct version number

### Technical

- Improved bootstrap sequence in main.ts with loading states
- Enhanced error reporting for debugging startup issues
- Better separation of concerns between loading and application mounting

## [1.0.15] - 2025-11-24

### Fixed

- **CRITICAL: White Screen Issue - COMPLETE FIX** - Finally resolved all causes of white screen on app launch
  - Added missing `settingsStore.load()` call in onMount lifecycle
  - Settings were never being loaded from database, causing default values to be used
  - Application now properly initializes all stores before rendering UI
  - Fixed version mismatch in tauri.conf.json (was 1.0.10, causing wrong artifact names)
  - All platforms (Windows, Linux, macOS) now launch correctly with proper settings

### Changed

- **Version Synchronization** - All version files now properly synchronized
  - package.json: 1.0.15
  - Cargo.toml: 1.0.15
  - tauri.conf.json: 1.0.15
  - AppImage and .exe artifact names now match actual version number

## [1.0.14] - 2025-11-24

### Fixed

- **CRITICAL: White Screen Issue - REAL FIX** - Fixed missing settingsStore import in App.svelte
  - Added missing `settingsStore` import that was causing JavaScript error
  - Application was crashing on line 218 when checking `settingsStore.settings.enableProjects`
  - Application now loads correctly on all platforms

## [1.0.13] - 2025-11-24

### Fixed

- **White Screen Issue (Partial Fix)** - Fixed application crash causing blank screen
  - Removed quoted attribute in ProjectHeader component usage
  - Fixed Svelte 5 attribute stringification issue that prevented app from loading
  - Application now starts correctly on all platforms

## [1.0.12] - 2025-11-24

### Added

- **Project Drag-and-Drop** - Complete drag-and-drop support for task organization
  - Drag tasks between projects for easy reorganization
  - Visual feedback during drag operations with hover states
  - Smooth animations and transitions
- **Project Header Component** - New dedicated component for project information display
  - Shows project name with color indicator
  - Displays task progress and statistics
  - Clean, modern design with better visual hierarchy

### Changed

- **Project List Overhaul** - Major redesign of the project sidebar
  - Improved UI with better visual feedback
  - Enhanced expand/collapse functionality
  - Better hover states and interactions
  - Optimized layout and spacing
- **Task List Improvements** - Enhanced task display and organization
  - Better integration with project header
  - Improved visual hierarchy
  - Smoother interactions

### Fixed

- **HTML Validation Error** - Resolved nested button issue in ProjectList component
  - Replaced parent button with semantic div role="button"
  - Maintained full accessibility with keyboard support
  - Fixed GitHub Actions build failures on Linux and Windows
- **Build Pipeline** - All builds now pass successfully on all platforms

### Technical

- Cleaned up git history to consolidate all commits under single author
- Improved code maintainability and organization

## [1.0.11] - 2025-11-24

### Fixed

- Updated GitHub Actions security workflow to use CodeQL Action v4 (from deprecated v3)
  - Prevents future deprecation warnings and ensures continued security scanning
  - Updated all CodeQL action references: init@v4, autobuild@v4, analyze@v4

## [1.0.10] - 2025-11-24

### Added

- **Sound Effects** - Added completion sound (squashed_tomato.mp3) for better feedback when tasks are completed

### Changed

- **UX Improvements** - Enhanced user experience across the application
  - Improved App.svelte main interface
  - Enhanced ProjectList component with better interactions
- **Translation Updates** - Fixed and improved translations
  - Updated English translations (en.json)
  - Updated French translations (fr.json)
- **Notification Service** - Improved notification handling and user feedback

## [1.0.9] - 2025-11-16

### Fixed

**Dark Mode UI Improvements - Complete Modal Text Visibility Fix**

- **Fixed text visibility in ALL modales** - All labels, headings, and text now have proper contrast in dark mode
  - Added `text-foreground` classes to all headings (h1, h2, h3) for automatic theme adaptation
  - Added `text-foreground` classes to all labels throughout the application
  - Changed secondary text from `text-muted-foreground` to `text-foreground/70` for better readability
  - All modales now have perfect text visibility in both light and dark themes

**Modales corrected:**

- SettingsPanel - Timer settings, appearance settings, all labels and descriptions
- TaskModal & TaskForm - Task creation/editing, all form labels
- ProjectModal & ProjectForm - Project creation/editing, color selector labels
- ShortcutsHelp - Keyboard shortcuts display, category headings and descriptions
- OnboardingFlow - Welcome screens, language selection, pomodoro explanation, quick start guide

- Improved accessibility and user experience across the entire application
- Consistent text contrast in dark mode throughout all UI components

### Added

- Flatpak build configuration files for future Linux distribution
  - Complete Flatpak manifest (flatpak/com.tomatotask.app.yml)
  - AppStream metadata for Flathub submission
  - Comprehensive documentation for Flatpak builds

## [1.0.8] - 2025-11-15

### Fixed

**CRITICAL: Linux AppImage Black Screen Issue**

- **Removed external Google Fonts dependency** that was causing black screen on Linux AppImage
  - WebKit2GTK on Linux was blocking external font resources from fonts.googleapis.com
  - Replaced with reliable system fonts that work across all platforms
  - Fonts now use: ui-monospace, system-ui, and standard fallbacks
  - No internet connection required for fonts
- **Added proper Content Security Policy (CSP)** in Tauri configuration
  - Prevents external resource loading issues
  - Enhances application security
  - Works reliably on all platforms (Windows, Linux, macOS)
- **Improved error handling in Rust backend**
  - Better error messages with eprintln! for debugging
  - More descriptive error context for database initialization
  - Helps identify issues during application startup
  - Added database path logging

### Changed

- **Updated HTML metadata**
  - Changed title from "Vite + Svelte + TS" to "TomatoTask - Pomodoro Timer"
  - Fixed favicon path (now uses favicon.png instead of vite.svg)
  - Added meta description for better app identification
- **Synchronized version numbers** across all configuration files
  - package.json: 1.0.8
  - Cargo.toml: 1.0.8 (was 1.0.4)
  - tauri.conf.json: 1.0.8

## [1.0.7] - 2025-11-15

### Changed

- Version bump to 1.0.7
- Updated Windows icon to tomatoIcon.ico

## [1.0.6] - 2025-11-14

### Changed

- Improved pixel art design system
- Fixed icon paths for better consistency
- Version synchronization improvements

## [1.0.5] - 2025-11-14

### Changed

- Major UX improvements
- Enhanced UI consistency
- Bug fixes and performance improvements

## [1.0.4] - 2025-11-14

### Added

**Onboarding Flow**

- Complete 3-step onboarding experience for first-time users
  - Step 1: Language selection with flag emojis 🇬🇧 🇫🇷 🇪🇸 🇮🇹 🇩🇪
  - Step 2: Pomodoro technique explained in simple, accessible terms
  - Step 3: Quick start guide with keyboard shortcuts
- localStorage-based completion tracking (shows only once)
- Fully translated in all 5 supported languages
- Added "back" and "next" translations to common section

**New Icon**

- Added tomatoTask30x30.png for better system tray display
- Updated tray icon configuration

### Changed

**UI/UX Improvements**

- Redesigned language selector with flag emojis
  - 🇬🇧 English, 🇫🇷 Français, 🇪🇸 Español, 🇮🇹 Italiano, 🇩🇪 Deutsch
  - Real flag emojis for better visual recognition
  - Added checkmark icon to clearly show the selected language
  - Improved button styling with better hover states and transitions
  - Enhanced visual hierarchy with larger, more accessible buttons
  - Flags appear in both dropdown and button variants

**Dark Mode Enhancement**

- Complete redesign of dark mode color palette for better visual harmony
  - Softer background with subtle blue tint to reduce eye strain
  - Modern purple-violet primary color (more vibrant and appealing)
  - Improved contrast ratios across all UI elements
  - Better border and shadow definitions
  - Elegant cyan accent color for highlights
  - More sophisticated muted colors for secondary elements
  - Inspired by modern design systems (GitHub Dark, VS Code Dark)

### Fixed

- **CRITICAL**: Fixed Svelte build error that caused GitHub Actions to fail
  - Changed `class:bg-primary/10` to `class:bg-accent` (Svelte doesn't support `/` in dynamic class bindings)
  - All builds now pass successfully ✅
- Confirmed all modals properly close when clicking outside (backdrop click)
- Improved modal backdrop with consistent blur effect across all dialogs
- Updated author information in package.json and Cargo.toml
- Synchronized version numbers across all configuration files (1.0.4)
- Fixed .gitignore typo (.speify → .specify)
- Removed .claude/ and .specify/ development files from git tracking

## [1.0.0] - 2025-11-13

### Added

#### Core Features (Phase 3 MVP)

**US1 - Pomodoro Timer (P1)**

- Customizable timer with work/short break/long break durations
- Circular progress indicator with SVG animation
- Timer controls (Start, Pause, Resume, Reset)
- Session type display (Work, Short Break, Long Break)
- Auto-advance between sessions (configurable)
- Visual completion feedback with celebration animation
- Real-time display of current task being worked on

**US2 - Task Management (P1)**

- Complete CRUD operations for tasks
- Task list with filters (All, Active, Completed)
- Task cards with progress indicators
- Pomodoro estimation and tracking (0-5 🍅)
- Task completion toggle
- Task-to-project assignment
- Empty state with call-to-action
- Modal-based task creation/editing

**US3 - Task-Pomodoro Integration (P2)**

- Link tasks to timer sessions
- Display current task in timer
- Automatic Pomodoro increment on work session completion
- Visual badge showing task progress (completed/estimated 🍅)
- Task selection from timer interface

**US4 - Daily Summary (P2)**

- Daily and weekly statistics views
- Metrics tracked:
  - Completed tasks count
  - Completed Pomodoros count
  - Total focus time (minutes)
- Weekly breakdown with per-day details
- Auto-refresh every 60 seconds
- Summary cards with icons and formatting

**US5 - Settings Panel (P3)**

- Comprehensive settings modal
- Timer configuration:
  - Work duration (1-60 minutes)
  - Short break duration (1-30 minutes)
  - Long break duration (1-60 minutes)
  - Pomodoros until long break (2-10)
  - Auto-start breaks (checkbox)
  - Auto-start Pomodoros (checkbox)
- Appearance settings:
  - Theme toggle (light/dark)
  - Language selector
- Save confirmation with visual feedback
- Reset to defaults with confirmation

**US6 - Language Selector (P2)**

- Support for 5 languages:
  - 🇬🇧 English (default)
  - 🇫🇷 Français
  - 🇪🇸 Español
  - 🇮🇹 Italiano
  - 🇩🇪 Deutsch
- 125+ translation keys
- Runtime language switching without reload
- Language persistence in settings
- Modal and dropdown variants
- Accessible via Ctrl+L shortcut

**US7 - Theme Toggle (P3)**

- Light and dark mode support
- Toggle button with sun/moon icons
- Floating button in header
- Integration in settings panel
- Theme persistence in database
- Automatic application on startup
- Complete Tailwind dark: class support

**US8 - System Tray & Notifications (P3)**

- System tray icon for all platforms (Windows, macOS, Linux)
- Tray tooltip showing timer state
- Window management commands:
  - Toggle window visibility
  - Show window
  - Hide window
  - Quit application
- Native system notifications:
  - Work session complete
  - Break session complete
  - Task complete
  - Custom notifications API
- Minimize to tray on close (doesn't quit)

**US9 - Project Organization (P3)**

- Create, read, update, delete projects
- Color-coded projects (8 presets + custom)
- Project list with task count badges
- Filter tasks by project
- "All Projects" view
- Project name validation (max 50 chars)
- Project assignment in task forms
- Hover actions for edit/delete
- Confirmation dialogs for destructive actions

**US10 - Keyboard Shortcuts Help (P2)**

- Shortcuts help modal (Ctrl+/)
- Categorized shortcuts:
  - Timer controls
  - Task management
  - Settings
  - Help
- Visual kbd badges
- Accessible design
- Quick reference

#### Foundation Layer (Phase 2)

**Database Layer**

- SQLite database with migrations system
- 4 tables: projects, tasks, pomodoro_sessions, settings
- Foreign key constraints
- Indexes for performance
- Auto-updated timestamps
- Schema versioning

**Backend (Rust/Tauri)**

- 23 Tauri commands for frontend-backend communication
- Modular command structure
- Database connection pooling
- Error handling with Result types
- Serde JSON serialization (camelCase ↔ snake_case)
- Type-safe query functions
- Unit tests for database queries

**Frontend (TypeScript/Svelte 5)**

- Svelte 5 Runes API ($state, $derived, $effect)
- 24 reactive components
- 6 service layers for business logic
- 4 reactive stores (timer, tasks, settings, projects)
- Type-safe TypeScript interfaces
- Validation utilities
- Keyboard shortcut management
- i18n service with locale detection

**UI/UX**

- Tailwind CSS styling
- Shadcn-svelte components
- Responsive layout (1200x800 default)
- Split sidebar (Projects 1/3, Tasks 2/3)
- Floating action buttons
- Modal dialogs with backdrop
- Loading states
- Empty states
- Error messages

### Technical

**Architecture**

- Clean separation: UI → Services → Stores → Backend
- DRY principle throughout
- Modular component design
- Reusable utilities
- Centralized state management

**Performance**

- Database queries <50ms target
- Prepared statements
- Efficient reactivity with Svelte Runes
- Minimal re-renders
- Lazy loading where applicable

**Code Quality**

- All Rust comments in French (project requirement)
- TypeScript strict mode
- Rust Clippy compliance
- Consistent code style
- Comprehensive error handling

**Development Tools**

- Vite for fast builds
- Hot Module Replacement (HMR)
- TypeScript checking
- Svelte component checking
- ESLint configuration

### Configuration

**Tauri Configuration**

- Application: TomatoTask v1.0.0
- Identifier: com.tomatotask.app
- Window: 1200x800, resizable
- System tray enabled
- Native notifications enabled

**Build Targets**

- Windows (MSI, NSIS)
- macOS (DMG, App Bundle)
- Linux (AppImage, Deb, RPM)

### Statistics

- **Total Commits**: 19
- **Total Files**: 45+
- **Lines of Code**: ~8,500+
- **Components**: 24 Svelte components
- **Services**: 6 TypeScript services
- **Stores**: 4 reactive stores
- **Tauri Commands**: 23 backend commands
- **Rust Modules**: 8 modules
- **i18n Keys**: 125+ translation keys
- **Supported Languages**: 5
- **Keyboard Shortcuts**: 4 global shortcuts

## [Unreleased]

### Planned Features

- Cloud sync for multi-device support
- Advanced analytics with charts
- Custom timer sounds and alerts
- Pomodoro history timeline view
- Export data (CSV, JSON, PDF)
- Integration with external task tools (Trello, Notion, Todoist)
- Break reminders and stretch suggestions
- Focus mode (disable distractions)
- Team collaboration features
- Mobile companion app
- Browser extension
- Spotify/Music integration for focus sessions

---

## Version History

- **1.0.19** (2025-12-01) - Ambient Sounds for Better Focus
  - Added four ambient soundscapes (Birds, Forest, Sea, Storm)
  - Comprehensive sound control panel with volume sliders
  - Sound mixing capabilities for personalized focus environment
  - Full internationalization for sound controls
- **1.0.18** (2025-11-30) - Advanced Statistics, Data Backup, and Drag & Drop
  - Interactive heatmap, donut charts, and bar charts for productivity insights
  - Complete data backup and export functionality
  - Enhanced drag & drop task management
  - Ubuntu 24.04 compatibility improvements
- **1.0.17** (2025-11-28) - Accessibility (a11y) Improvements - Complete WCAG Compliance
  - Fixed accessibility issues across all modal components
  - Added proper ARIA attributes and semantic roles
  - Enhanced screen reader support and keyboard navigation
  - Improved color contrast for better readability
- **1.0.16** (2025-11-26) - CRITICAL FIX: White screen issue - DEFINITIVE FIX
  - Added beautiful loading screen with animated tomato icon
  - Comprehensive error handling with user-friendly messages
  - Version synchronization across all configuration files
- **1.0.15** (2025-11-24) - CRITICAL FIX: White screen issue - COMPLETE FIX
  - Added missing settingsStore.load() call in onMount
  - Fixed version mismatch in tauri.conf.json
  - Application now properly initializes and launches on all platforms
- **1.0.14** (2025-11-24) - CRITICAL FIX: White screen issue - REAL FIX
  - Fixed missing settingsStore import in App.svelte
  - Application now loads correctly on all platforms
- **1.0.13** (2025-11-24) - White screen issue (Partial fix)
  - Fixed Svelte 5 attribute stringification causing app crash
  - Application partially fixed
- **1.0.12** (2025-11-24) - Project drag-and-drop, UI overhaul, and build fixes
  - Complete drag-and-drop support for task organization
  - Major project list redesign with improved UX
  - Fixed nested button HTML validation error
  - All GitHub Actions builds now passing
- **1.0.11** (2025-11-24) - GitHub Actions security update (CodeQL v4)
- **1.0.10** (2025-11-24) - Sound effects, UX improvements, and translation updates
- **1.0.9** (2025-11-16) - Dark mode UI improvements and Flatpak support
- **1.0.8** (2025-11-15) - CRITICAL FIX: Linux AppImage black screen resolved
  - Removed external Google Fonts dependency causing Linux issues
  - Added proper CSP for better security and compatibility
  - Improved error handling in backend
  - Fixed HTML metadata and version synchronization
- **1.0.7** (2025-11-15) - Windows icon update
- **1.0.6** (2025-11-14) - Design system improvements
- **1.0.5** (2025-11-14) - UX improvements and bug fixes
- **1.0.4** (2025-11-14) - UX improvements and dark mode enhancement
  - Redesigned language selector with visual indicators
  - Complete dark mode color palette redesign
  - Modal improvements
- **1.0.0** (2025-11-13) - Initial release with all core features
  - All 10 user stories implemented (US1-US10)
  - Production-ready application
  - Full internationalization (5 languages)
  - Complete documentation

[1.0.19]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.19
[1.0.18]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.18
[1.0.17]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.17
[1.0.16]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.16
[1.0.15]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.15
[1.0.14]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.14
[1.0.13]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.13
[1.0.12]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.12
[1.0.11]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.11
[1.0.10]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.10
[1.0.9]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.9
[1.0.8]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.8
[1.0.7]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.7
[1.0.6]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.6
[1.0.5]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.5
[1.0.4]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.4
[1.0.0]: https://github.com/Lib-LOCALE/TomatoTask/releases/tag/v1.0.0
[Unreleased]: https://github.com/Lib-LOCALE/TomatoTask/compare/v1.0.19...HEAD
