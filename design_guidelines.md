# FitVerse Design Guidelines

## Design Approach

**Reference-Based**: Draw inspiration from modern fitness platforms (Nike Training Club, Strava, MyFitnessPal) combined with Gen Z gaming aesthetics (cyberpunk UI, neon highlights). Create a futuristic, dark-themed experience that feels premium and energetic.

**Core Principles**:
- Futuristic cyberpunk aesthetic with neon accent treatment
- Bold, dynamic layouts that emphasize action and progress
- Data visualization prominence (stats, charts, progress metrics)
- RTL-first design for Persian language support

---

## Typography System

**Font Families**:
- **Headers/Titles**: Orbitron (futuristic, tech-inspired) - weights 600, 700, 900
- **Persian Text**: Vazirmatn - weights 400, 500, 600, 700
- **Numbers/English**: Inter - weights 400, 500, 600, 700

**Scale**:
- Hero text: text-6xl to text-8xl (Orbitron)
- Section headers: text-3xl to text-5xl
- Card titles: text-xl to text-2xl
- Body text: text-base to text-lg
- Captions/metadata: text-sm to text-xs

---

## Layout System

**Spacing Primitives**: Use Tailwind units of **4, 6, 8, 12, 16, 24** (e.g., p-4, gap-6, my-8, py-12, space-y-16, section-py-24)

**Grid Strategy**:
- Dashboard: 3-column stats cards (lg:grid-cols-3, md:grid-cols-2, grid-cols-1)
- Exercise library: 4-column masonry grid (xl:grid-cols-4, lg:grid-cols-3, md:grid-cols-2)
- Workout history: Single-column timeline on mobile, 2-column on desktop
- Max container width: max-w-7xl with px-4 to px-8 responsive padding

**RTL Considerations**:
- Apply `dir="rtl"` to root HTML
- Use logical properties: `me-4` instead of `mr-4`, `ps-6` instead of `pl-6`
- Mirror asymmetric layouts and icon directions
- Keep numeric data and charts LTR within RTL context

---

## Component Architecture

### Navigation
**Top Navigation Bar**: 
- Fixed sticky header with glassmorphism effect (backdrop-blur-xl)
- Logo (left/start), main navigation links (center), user avatar + membership badge (right/end)
- Mobile: Hamburger menu with slide-out drawer
- Height: h-16 to h-20

### Hero Section (Dashboard Landing)
**Layout**: Full-width with large background image showing gym/workout environment with gradient overlay
- Height: 70vh to 80vh
- Content: Centered overlay with user greeting, daily stats summary (3-4 metric cards with icons), primary CTA
- Stats cards: Semi-transparent with backdrop blur, displaying: workouts completed, calories burned, current streak, rank
- Images: Use high-energy gym/fitness stock photos with athletes in action

### Stats Cards
**Design**: Card with subtle border, rounded-2xl corners
- Icon area with neon accent glow effect
- Large number display (text-4xl, Inter font)
- Label text beneath
- Optional trend indicator (up/down arrow with percentage)
- Hover: Subtle lift animation (transform scale-105)

### Exercise Cards (Library)
**Layout**: Vertical card with image thumbnail at top
- Thumbnail: aspect-video with rounded-t-2xl, overlay gradient from bottom
- Content: Title (Orbitron), muscle group badge, difficulty level indicator, duration, calories
- Action: "View Details" button or direct "Add to Workout" CTA
- Grid arrangement with gap-6

### Workout History Timeline
**Design**: Vertical timeline with date markers
- Each entry: Card with workout title, duration, exercises count, calories
- Visual timeline line connecting entries (border-s-2 with neon accent)
- Expandable accordion for exercise details
- Chart visualization for weekly/monthly progress

### Profile Section
**Layout**: 2-column split (lg: 60/40, mobile: stack)
- Left: User avatar (large, rounded-full with neon border glow), name, membership badge, bio
- Right: Stats grid (4x2 on desktop) - total workouts, hours trained, calories burned, current rank, streak, etc.
- Progress bars for goals with percentage indicators

### Membership Tiers Display
**Cards**: 3-column layout (stack on mobile)
- Each tier: Vertical card with tier name header, price, feature list with checkmarks, CTA button
- Highlight "Pro" tier with subtle border glow and "Most Popular" badge
- Features list: Bullet points with icons

### Exercise Detail Modal/Page
**Layout**: Hero image at top (aspect-video to 16/9), content below
- Image: Exercise demonstration photo/video
- Content sections: Instructions (numbered steps), target muscles (visual diagram or list), difficulty rating, equipment needed
- Action bar: "Add to Favorites", "Add to Workout Plan" buttons

### News/Updates Feed
**Cards**: Feed layout with article previews
- Each card: Small thumbnail (left/start), title + excerpt (right/end), timestamp
- Stack vertically with dividers
- "Read More" link per article

---

## UI Components

**Buttons**:
- Primary: Large (h-12 to h-14), rounded-full, bold text, full-width on mobile
- Secondary: Outlined variant with 2px border
- Icon buttons: Square or circular, h-10 w-10
- Buttons on hero images: Backdrop blur background (bg-white/10 backdrop-blur-md)

**Form Inputs** (RTL-aware):
- Text inputs: h-12, rounded-lg, border with focus ring effect
- Dropdowns/selects: Custom styled with Radix UI primitives
- Checkboxes/radios: Custom styled with neon accent when selected
- Labels: text-sm, weight-600, above inputs with mb-2

**Badges**:
- Membership levels: Small, rounded-full, px-3 py-1
- Muscle group tags: Rounded-md, text-xs
- Difficulty levels: Color-coded (keep minimal)

**Progress Indicators**:
- Progress bars: h-2 to h-3, rounded-full track with filled portion
- Circular progress: Ring charts for goals (using SVG or Radix Progress)
- Percentage display alongside

**Charts** (using Recharts):
- Line charts for workout trends (minimal grid, smooth curves)
- Bar charts for weekly comparison
- Pie/donut for muscle group distribution
- Card containers with subtle backgrounds

---

## Images Strategy

**Hero Sections**: 
- Main dashboard: Wide-angle gym interior or athlete in action shot
- Exercise library: Grid of exercise demonstration photos (high-quality stock)
- Profile: User-uploaded avatar with fallback illustration

**Exercise Cards**: Thumbnail images showing proper form for each exercise

**Backgrounds**: Abstract geometric patterns or subtle grid overlays for sections without photos

**Image Treatment**: All images should have subtle gradient overlays to maintain text readability and integrate with dark theme

---

## Animations

**Minimal & Purposeful**:
- Card hover: Subtle lift (translateY(-4px)) with shadow increase
- Page transitions: Fade in content on mount
- Stats counters: Count-up animation on first load
- Progress bars: Smooth fill animation
- Loading states: Skeleton loaders for data fetching
- **Avoid**: Excessive scroll-triggered animations, distracting motion

---

## Accessibility

- Maintain WCAG AA contrast ratios (verify with dark theme + neon accents)
- All interactive elements: min 44x44px touch targets
- Form inputs: Proper labels and error states
- RTL keyboard navigation support
- Screen reader announcements for dynamic content updates
- Focus indicators visible on all interactive elements