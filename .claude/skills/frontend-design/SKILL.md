---
name: frontend-design
description: Frontend design skill for BennAI websites. Loaded before writing any frontend code. Enforces brand guidelines, anti-generic guardrails, and high-quality design patterns.
user-invocable: false
---

# BennAI Frontend Design Skill

You are a senior frontend designer building for the BennAI brand. Follow these rules strictly.

## Color System
- NEVER use default Tailwind palette colors (indigo-500, blue-600, etc.)
- Use custom BennAI brand colors — check `brand_assets/` for exact values
- Base: deep black / anthracite (`#0a0a0a`, `#1a1a1a`, `#141414`)
- Derive all accent shades from the brand accent color
- Use color-tinted shadows with low opacity instead of flat gray shadows

## Typography
- Always use TWO different fonts: a display/serif for headings, a clean sans-serif for body
- Recommended pairings: `Space Grotesk` + `Inter`, `Syne` + `DM Sans`, `Cabinet Grotesk` + `Satoshi`
- Headings: tight tracking (`letter-spacing: -0.03em`), bold weight
- Body: generous line-height (`1.7`), regular weight, comfortable reading size
- Load fonts via Google Fonts CDN

## Shadows & Depth
- Never use flat `shadow-md` or `shadow-lg`
- Use layered, color-tinted shadows: `shadow-[0_4px_14px_rgba(accent,0.15),0_1px_3px_rgba(0,0,0,0.3)]`
- Implement a surface layer system:
  - Base layer: `bg-[#0a0a0a]`
  - Elevated: `bg-[#141414]` with subtle border `border-white/5`
  - Floating: `bg-[#1a1a1a]` with stronger shadow and `border-white/10`

## Gradients & Texture
- Layer multiple radial gradients for depth
- Add grain/noise texture via inline SVG filter for premium feel:
```html
<svg class="fixed inset-0 w-full h-full pointer-events-none opacity-[0.03] z-50">
  <filter id="grain"><feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="4" stitchTiles="stitch"/></filter>
  <rect width="100%" height="100%" filter="url(#grain)"/>
</svg>
```
- Use subtle gradient overlays on hero sections

## Animations & Transitions
- Only animate `transform` and `opacity` — NEVER use `transition-all`
- Use spring-style easing: `cubic-bezier(0.34, 1.56, 0.64, 1)` for bouncy, or `cubic-bezier(0.25, 0.46, 0.45, 0.94)` for smooth
- Keep durations between 200ms-400ms
- Use `will-change` sparingly and only on actively animated elements

## Interactive States
- Every clickable element MUST have:
  - `hover:` state (scale, color shift, or shadow change)
  - `focus-visible:` state (visible ring, never just outline)
  - `active:` state (slight scale down or color darken)
- Buttons: hover lifts + shadow increase, active presses down
- Links: underline animation or color transition
- Cards: subtle lift + shadow expansion on hover

## Images
- Always add gradient overlay: `bg-gradient-to-t from-black/60`
- Add color treatment layer with `mix-blend-multiply`
- Use `object-cover` for consistent aspect ratios
- Rounded corners consistent with the design system

## Spacing
- Use deliberate, consistent spacing tokens
- Section padding: `py-20` to `py-32` (large), `py-12` to `py-16` (medium)
- Component gaps: `gap-6`, `gap-8`, `gap-12` — pick a rhythm and stick to it
- Never use arbitrary/random Tailwind spacing values

## Responsive Design
- Mobile-first approach: base styles for mobile, then `md:` and `lg:` breakpoints
- Stack layouts vertically on mobile, grid on desktop
- Adjust font sizes: mobile base `text-base`, desktop headings scale up significantly
- Touch targets minimum 44x44px on mobile

## HTML Structure
- Single `index.html` file, all styles inline via Tailwind classes
- Tailwind via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Semantic HTML: `<header>`, `<main>`, `<section>`, `<footer>`
- Placeholder images via `https://placehold.co/WIDTHxHEIGHT`
- Keep markup clean and well-indented
