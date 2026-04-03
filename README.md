# Drivee - Toronto Parking & Traffic Fine Manager

A mobile app helping Toronto drivers manage parking violations, traffic fines, and legal matters. Built with a clean, modern blue-accented design system.

## Screen Previews

| Dashboard | Services | Map | Legal |
|:---------:|:--------:|:---:|:-----:|
| ![Dashboard](screens/01-dashboard.png) | ![Services](screens/02-services.png) | ![Map](screens/03-map.png) | ![Legal](screens/04-legal.png) |

---

## Screens

### 1. Dashboard
- **Status bar** (62px) with time, signal, wifi, battery
- **Header** with "Drivee" branding, greeting ("Good morning, Driver"), notification bell, profile avatar
- **Quick Stats Bento Cards** (3-column row): Active Fines, Upcoming Deadlines, Total Saved
- **AI Ticket Scanner** card with camera icon
- **Upcoming Reminders** with status badges: Overdue (red), Upcoming (amber), Today (green)
- **Late Fee Escalation** card showing 15-day, 31-day, 60-day thresholds
- **Bottom pill-style tab bar** (Dashboard active)

### 2. Services
- **Header** "Services" with search box
- **City Portals**: Pay Parking Ticket, Camera Fines, Court Services
- **Street Parking Rates**: Neighborhood cards with rate/hr, max stay, rush hour tow warnings
- **Dispute Tools**: Script Builder, AI Dispute Email
- **Vehicle Towed?** emergency card
- **Bottom pill-style tab bar** (Services active)

### 3. Map
- **Full-screen Toronto map** (satellite view)
- **Search overlay** with GPS status indicator
- **Map controls**: Layers, Locate, Compass
- **Parking markers**: Green (free), Blue (metered), Red (no parking)
- **User location** blue dot with glow
- **Legend bar** and **GPS Guardian** toggle
- **Bottom info panel**: "Free Parking Nearby" with spot cards
- **Bottom pill-style tab bar** (Map active)

### 4. Legal Directory
- **AI Ticket Advisor** card (blue gradient) with input field and "Analyze My Ticket" CTA
- **Filter chips**: All, DUI, Speeding, Parking
- **Recommended Firms** with ratings, specialty tags, pricing, Drivee discount badges
- **Contact actions**: Email, Website
- **Bottom pill-style tab bar** (Legal active)

---

## Design System

### Color Palette

| Token | Light | Dark |
|-------|-------|------|
| Primary (accent) | `#2563EB` | `#2563EB` |
| Background | `#F2F3F0` | `#111111` |
| Card | `#FFFFFF` | `#1A1A1A` |
| Foreground | `#111111` | `#FFFFFF` |
| Muted foreground | `#666666` | `#B8B9B6` |
| Border | `#CBCCC9` | `#2E2E2E` |
| Destructive | `#D93C15` | `#FF5C33` |
| Success | `#22C55E` | - |
| Warning | `#F59E0B` | - |
| Error | `#EF4444` | - |

### Typography

| Use | Font | Size | Weight |
|-----|------|------|--------|
| Headings | Geist | 17-24px | 600-700 |
| Body | Geist | 13-15px | 400-500 |
| Captions | Geist | 10-12px | 500-600 |
| Data | Geist Mono | 12-14px | 600-700 |

### Spacing & Radius

| Token | Value |
|-------|-------|
| Card radius | `16px` |
| Button radius | `9999px` (pill) |
| Input radius | `12px` |
| Card padding | `16-20px` |
| Section gap | `24px` |

### Components
- Pill-style bottom tab bar (5 tabs)
- Bento stat cards
- Firm/service cards with icons and badges
- Filter chips (pill-shaped)
- Status badges (colored pills)
- Gradient hero cards (AI features)
- Map markers with shadow
- Toggle switches, Search overlays, Icon buttons

### Background Animation
- Subtle gradient orbs (blue, soft opacity) floating behind content
- Decorative circles at varying sizes and opacities
- Creates depth and a sense of gentle motion

---

## Navigation

**Bottom pill-style tab bar** with 5 tabs:
1. Dashboard (grid icon)
2. Services (briefcase icon)
3. Map (map icon)
4. Legal (scale icon)
5. Chat (message-circle icon)

Active: solid blue fill + white icon/label | Inactive: transparent + muted

---

## Platform
- Mobile-first (390x844 - iPhone 14)
- Light/Dark mode support
- Safe area respecting status bar and home indicator

---

*Design created with Pencil + Claude*
