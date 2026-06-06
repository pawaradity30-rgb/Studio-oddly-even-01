# Studio Oddly Even

A world-class luxury architecture website built with Next.js 15, TypeScript, Tailwind CSS, Framer Motion, GSAP, and Lenis Smooth Scroll.

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS + Custom CSS
- **Animations**: Framer Motion + GSAP + ScrollTrigger
- **Smooth Scroll**: Lenis (`@studio-freight/lenis`)
- **Images**: Next.js Image (Unsplash)

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Build for Production

```bash
npm run build
npm start
```

## Project Structure

```
src/
├── app/
│   ├── globals.css          # Global styles, cursor, loader, buttons
│   ├── layout.tsx           # Root layout with SEO metadata & fonts
│   └── page.tsx             # Main page assembling all sections
├── components/
│   ├── sections/
│   │   ├── Hero.tsx         # Full-screen cinematic hero
│   │   ├── Ticker.tsx       # Marquee ticker bar
│   │   ├── Projects.tsx     # Alternating editorial project layout
│   │   ├── Philosophy.tsx   # Large type philosophy section
│   │   ├── Services.tsx     # 4-column service cards with hover
│   │   ├── Process.tsx      # Horizontal timeline with GSAP line
│   │   ├── About.tsx        # Split layout with awards
│   │   ├── Journal.tsx      # Editorial journal cards
│   │   ├── Stats.tsx        # Animated counters with GSAP
│   │   ├── Testimonials.tsx # Auto-cycling quote slider
│   │   ├── Contact.tsx      # Dark contact section
│   │   └── Footer.tsx       # Minimal footer
│   └── ui/
│       ├── Cursor.tsx        # Custom cursor with trailing ring
│       ├── Loader.tsx        # Cinematic loading screen
│       ├── Navbar.tsx        # Sticky transparent → frosted navbar
│       ├── MobileMenu.tsx    # Fullscreen mobile menu overlay
│       ├── SmoothScroll.tsx  # Lenis smooth scroll wrapper
│       └── RevealBlock.tsx   # Framer Motion scroll reveal wrapper
└── lib/
    └── useScrollReveal.ts    # Intersection Observer hook
```

## Color Palette

| Token      | Value     |
|------------|-----------|
| Background | `#F5F1EB` |
| Text       | `#111111` |
| Secondary  | `#8B8A84` |
| Accent     | `#D8D1C7` |

## Typography

- **Headings**: Cormorant Garamond (300, 400, 500 — regular & italic)
- **Body**: Inter (300, 400, 500)

## Customisation

- Replace Unsplash image URLs in each section component with your own project photography
- Update contact details in `Contact.tsx`
- Add/remove projects in `Projects.tsx`
- Swap journal posts in `Journal.tsx`
- Update testimonials in `Testimonials.tsx`
