# UI Updates - Atlassian-Grade Design

## Overview
Transformed the Legal AI website with a modern, Atlassian-grade UI design featuring glassmorphism, gradient accents, and polished animations.

## Design System

### Color Palette
- **Primary**: Brand blue (`#0c9cf0`) - Modern, professional
- **Secondary**: Violet/purple (`#8b5cf6`) - For gradients and accents
- **Background**: Dark theme with subtle transparency
- **Gradients**: Blue-to-violet gradients for premium feel

### Key UI Components

#### 1. Glass Cards (`glass-card`)
```css
backdrop-blur-xl
bg-white/[0.02]
border border-white/[0.06]
rounded-2xl
shadow-2xl
```

#### 2. Glass Effect (`glass`)
```css
backdrop-blur-2xl
bg-white/[0.03]
border border-white/[0.08]
```

#### 3. Gradient Button (`btn-gradient`)
```css
background: linear-gradient(135deg, #0c9cf0 0%, #8b5cf6 100%)
rounded-xl
glow effect on hover
```

#### 4. Gradient Text (`text-gradient`)
```css
background-image: linear-gradient(135deg, #0c9cf0 0%, #8b5cf6 50%, #a855f7 100%)
```

#### 5. Glow Effects
- `glow-brand` - Large glow for featured elements
- `glow-brand-sm` - Subtle glow for icons
- `glow-border` - Animated gradient border

## Files Modified

### Core Styles
| File | Changes |
|------|---------|
| `tailwind.config.ts` | Added brand & violet color scales, new animations, 4xl border radius |
| `app/globals.css` | New gradient utilities, glass effects, glow effects, hover-lift |

### Marketing Components
| File | Changes |
|------|---------|
| `components/marketing/hero-section.tsx` | Glass card demo, gradient text, glow effects |
| `components/marketing/features-section.tsx` | Bento grid, glass cards, color-coded icons |
| `components/marketing/header.tsx` | Glass header, gradient logo, rounded buttons |
| `components/marketing/how-it-works-section.tsx` | Glass stats cards, gradient numbers |
| `components/marketing/cta-section.tsx` | Glass card with glow, gradient button |
| `components/marketing/footer.tsx` | Glass social icons, hover effects |

### App Components
| File | Changes |
|------|---------|
| `components/app/sidebar.tsx` | Glass sidebar, gradient nav items, brand colors |
| `app/(app)/app/page.tsx` | Glass stat cards, glass document cards, badges |
| `app/(app)/app/search/page.tsx` | Glass search interface, modern tabs |
| `app/matters/[id]/pipeline/page.tsx` | Glass pipeline steps, progress cards |

### New Components
| File | Purpose |
|------|---------|
| `components/ui/tooltip.tsx` | shadcn/ui tooltip component |

## Key Features

### 1. Glassmorphism
- Backdrop blur effects throughout
- Semi-transparent backgrounds
- Subtle borders for depth

### 2. Gradient Accents
- Blue-to-violet gradient for primary actions
- Gradient text for headlines
- Gradient borders on featured cards

### 3. Animations
- Smooth transitions on hover
- Lift effects on cards
- Gradient animation on text
- Scroll-triggered fade-ins

### 4. Modern Card Design
- Rounded corners (2xl/3xl)
- Subtle shadows
- Hover lift effects
- Glow on featured elements

### 5. Improved Typography
- Better hierarchy with font weights
- Gradient text for emphasis
- Consistent spacing

## Visual Hierarchy

1. **Hero Section**: Large gradient headline, glass demo card with glow
2. **Features**: Bento grid with color-coded icons in glass cards
3. **How It Works**: Gradient numbered steps with connecting line
4. **CTA**: Centered glass card with prominent gradient button
5. **Dashboard**: Glass stat cards, glass document list, badges
6. **Sidebar**: Glass navigation with gradient active states

## Responsive Design
All components maintain their design quality across breakpoints:
- Mobile: Stacked layouts, touch-friendly buttons
- Tablet: 2-column grids
- Desktop: Full layouts with sidebars

## Accessibility
- Maintained color contrast ratios
- Focus-visible states for keyboard navigation
- Reduced motion support
- Semantic HTML structure

## Installation
The new design uses existing dependencies. No new packages required.

```bash
# Regenerate tailwind classes
npm run dev
```

## Preview
The new design features:
- 🎨 Modern gradient color scheme
- 💎 Glassmorphism cards throughout
- ✨ Subtle glow effects
- 🎯 Professional, Atlassian-grade polish
- 📱 Fully responsive
- 🌙 Dark mode optimized
