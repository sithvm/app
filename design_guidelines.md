# Speed Testing Platform - Design Guidelines

## Design Approach
**System Selected:** Material Design with gaming-inspired performance aesthetics
**Rationale:** Clean, distraction-free interface that prioritizes real-time feedback and data visualization. Gaming influences add excitement to competitive testing without overwhelming the functional focus.

## Core Design Elements

### Typography
- **Primary Font:** Inter (Google Fonts) - clean, modern, excellent readability at all sizes
- **Monospace Font:** JetBrains Mono for displaying scores, timers, and WPM metrics
- **Hierarchy:**
  - Test titles: text-3xl font-bold
  - Live metrics (WPM, reaction time): text-5xl font-mono font-bold
  - Instructions: text-lg font-normal
  - Results/stats: text-2xl font-semibold
  - Secondary info: text-sm text-gray-600

### Layout System
**Spacing Units:** Consistent use of 4, 6, 8, 12, and 16 (p-4, gap-6, mb-8, py-12, px-16)
- Tab navigation bar: py-4 with gap-2 between tabs
- Test containers: p-8 for desktop, p-6 for mobile
- Card spacing: gap-6 for grid layouts
- Section margins: mb-12 between major sections

### Component Library

**Navigation Tabs:**
- Horizontal tab bar with 5 sections (Typing, Reaction, Mouse, Memory, Sequence)
- Active tab: Bold text with bottom border indicator
- Inactive tabs: Regular weight with hover state
- Icons from Heroicons alongside tab labels

**Test Interfaces:**

1. **Typing Test:**
   - Large text display area (max-w-4xl, centered)
   - Character-by-character highlighting as user types
   - Real-time WPM counter (top-right, large and prominent)
   - Accuracy percentage display
   - Mistake highlighting in different treatment
   - Countdown timer (60s, 120s options)

2. **Reaction Test:**
   - Full-width colored trigger area (min-h-96)
   - Centered "Click when ready" then visual stimulus
   - Millisecond display after each attempt (text-6xl font-mono)
   - "Best of 5" attempt counter
   - Average reaction time card

3. **Mouse Accuracy Test:**
   - Grid of random-position targets (circles/squares)
   - Click counter and accuracy percentage
   - Moving target challenge mode
   - Timer: 30-second rounds
   - Miss/hit ratio visualization

4. **Memory Pattern Test:**
   - Grid of tiles (4x4 or 5x5)
   - Sequential highlighting that user must recreate
   - Level progression indicator
   - Score based on longest successful sequence

5. **Number Sequence Test:**
   - Rapid display of number sequences
   - Input field for user answer
   - Difficulty levels (3-digit to 7-digit)
   - Speed + accuracy scoring

**Results Dashboard:**
- Card-based layout (grid-cols-2 lg:grid-cols-3)
- Each test gets a results card showing:
  - Test name and icon
  - Primary metric (large, prominent)
  - Personal best badge
  - "Retry" button
- Comparison chart showing performance across all tests

**Common Elements:**
- Start/Restart buttons: Large, prominent (px-8 py-4)
- Live counters: Always visible, non-distracting position
- Progress indicators for timed tests
- Success/failure visual feedback (subtle animations)
- Test instructions: Collapsible panel above each test

### Animations
**Minimal, purposeful only:**
- Tab switching: Smooth content fade (200ms)
- Metric updates: Number count-up effect
- Success states: Subtle scale or glow
- Target appearance in mouse test: Quick fade-in
- NO distracting background animations or unnecessary motion

### Layout Structure
- **Header:** Site title + current test indicator (py-6, border-bottom)
- **Tab Navigation:** Sticky top position below header
- **Main Content:** Single test view at a time, centered (max-w-6xl mx-auto)
- **Results Section:** Appears below active test after completion

### Interaction Patterns
- Keyboard-first for typing test (no mouse distractions)
- Click-based for reaction and mouse tests
- Clear visual states: idle → active → complete
- Immediate feedback on all user actions
- Results automatically display after test completion

### Responsive Behavior
- Desktop: Side-by-side metrics and test area where appropriate
- Tablet/Mobile: Stack vertically, maintain large touch targets
- Tab navigation: Scrollable horizontal on mobile
- Font sizes: Scale down appropriately (text-4xl → text-3xl on mobile)

### Icons
**Library:** Heroicons (outline style)
- Keyboard icon for Typing test
- Lightning bolt for Reaction test
- Cursor click for Mouse test
- Brain/puzzle for Memory test
- Hash/numbers for Sequence test

## Images
No hero images required. This is a functional web application focused on testing tools, not marketing content. All visual interest comes from the interactive test interfaces and real-time metrics displays.