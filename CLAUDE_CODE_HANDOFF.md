# Working Class Marketing - Web Templates Handoff
## For Claude Code Implementation

---

## Project Overview

**Client:** Working Class Marketing (WCM)
**Domain:** workingclassmarketing.app (Squarespace)
**Project Type:** Photography Portfolio Website
**Target Audience:** ASU students, Tempe locals, gym/fitness culture, sports enthusiasts

### Brand Positioning
Peter McKinnon cinematography × Apple minimalism × Supreme streetwear

---

## Brand Guidelines

### Color Palette

```css
/* Primary Colors */
--wcm-black: #050505;        /* Primary background */
--wcm-off-white: #f5f5f5;    /* Light sections */
--wcm-pure-white: #ffffff;   /* Cards, overlays */

/* Accent Colors */
--wcm-red: #ff1a1a;          /* Primary CTA, highlights */
--wcm-gold: #f5c16c;         /* Premium accents, badges */

/* Supporting Neutrals */
--wcm-gray-900: #1a1a1a;     /* Secondary backgrounds */
--wcm-gray-700: #4a4a4a;     /* Body text on light */
--wcm-gray-400: #9ca3af;     /* Muted text */
--wcm-gray-200: #e5e5e5;     /* Borders, dividers */
```

### Typography

```css
/* Headings */
font-family: 'Inter', 'SF Pro Display', -apple-system, sans-serif;
font-weight: 700-900;
letter-spacing: -0.02em;

/* Body */
font-family: 'Inter', 'SF Pro Text', -apple-system, sans-serif;
font-weight: 400-500;
line-height: 1.6;

/* Accent/Display */
font-family: 'Bebas Neue', 'Oswald', sans-serif; /* For bold statements */
```

### Design Principles

1. **High Contrast** - Dark backgrounds with punchy accents
2. **Bold Typography** - Headlines that command attention
3. **Cinematic Imagery** - Full-bleed photos, dramatic lighting
4. **Minimal UI** - Let the work speak for itself
5. **Micro-interactions** - Subtle animations that feel premium

---

## Template Requirements

### Page 1: Landing Page (Priority 1)

**Hero Section**
- Full-viewport video/image background
- Large bold headline: "CAPTURING MOMENTS THAT MOVE"
- Subheadline with brand positioning
- Primary CTA: "Book a Session" (red button)
- Secondary CTA: "View Portfolio" (ghost button)
- Scroll indicator animation

**Featured Work Grid**
- 3-column masonry on desktop
- 2-column on tablet
- Single column on mobile
- Hover effects: subtle zoom + overlay with project title
- Click opens lightbox or navigates to full gallery

**Services Overview**
- 3-4 service cards
- Icon + title + brief description
- Starting price or "From $X"
- CTA to booking page

**About Teaser**
- Split layout: Image left, text right
- Brief bio/story
- "Learn More" link to full about page

**Social Proof**
- Client testimonials carousel
- Brand logos if applicable
- Stats: "500+ sessions shot", "100+ happy clients"

**Contact CTA**
- Full-width dark section
- Bold headline: "LET'S CREATE SOMETHING"
- Email + phone + social links
- Quick booking form or Calendly embed

### Page 2: Portfolio Gallery

**Filter Navigation**
- Categories: Sports, Events, Portraits, Products, Behind the Scenes
- Animated filter transitions

**Gallery Grid**
- Infinite scroll or "Load More"
- Lightbox with navigation
- Image metadata: title, date, category
- Share functionality

### Page 3: Services & Pricing

**Service Packages**
- Visual cards for each package
- What's included lists
- Price or "Starting at" pricing
- Booking CTA per package

**Custom Quote Section**
- For projects outside standard packages
- Contact form specific to custom work

### Page 4: About Page

**Hero**
- Personal photo/video
- Name and title

**Story Section**
- Brand narrative
- Mission statement
- Values/approach

**Equipment/Capabilities**
- Camera gear showcase (optional)
- Technical capabilities
- Specializations

### Page 5: Contact/Booking

**Contact Form**
- Name, email, phone
- Service interest (dropdown)
- Date preferences
- Message/details
- Budget range (optional)

**Direct Contact Info**
- Phone number
- Email address
- Location (Tempe, AZ area)
- Social media links

**Booking Calendar**
- Calendly or similar embed
- Available time slots

---

## Technical Stack (Recommended)

### Frontend
```json
{
  "framework": "React 18+",
  "build": "Vite",
  "styling": "Tailwind CSS",
  "animations": "Framer Motion",
  "icons": "Lucide React"
}
```

### Project Structure
```
wcm-website/
├── src/
│   ├── components/
│   │   ├── ui/              # Reusable UI components
│   │   ├── layout/          # Header, Footer, Navigation
│   │   ├── sections/        # Page sections
│   │   └── features/        # Feature-specific components
│   ├── pages/               # Page components
│   ├── hooks/               # Custom React hooks
│   ├── lib/                 # Utilities
│   ├── styles/              # Global styles
│   └── assets/              # Images, fonts
├── public/
├── index.html
├── vite.config.js
├── tailwind.config.js
└── package.json
```

### Key Components to Build

```
Button          - Primary, secondary, ghost variants
Card            - Portfolio item, service card, testimonial
Navigation      - Responsive nav with mobile drawer
Hero            - Full-screen hero with video/image support
Gallery         - Masonry grid with lightbox
ContactForm     - Validated form with success states
Footer          - Multi-column with social links
Section         - Consistent section wrapper
```

---

## Responsive Breakpoints

```css
/* Mobile First */
sm: 640px   /* Large phones, small tablets */
md: 768px   /* Tablets */
lg: 1024px  /* Small laptops */
xl: 1280px  /* Desktops */
2xl: 1536px /* Large screens */
```

---

## Performance Targets

- **Lighthouse Score:** 90+ across all categories
- **First Contentful Paint:** < 1.5s
- **Largest Contentful Paint:** < 2.5s
- **Cumulative Layout Shift:** < 0.1
- **Image Optimization:** WebP with fallbacks, lazy loading
- **Bundle Size:** < 200KB initial JS

---

## Placeholder Content Strategy

### Images
- Use Unsplash for placeholder photography
- Search terms: "sports photography", "portrait dark", "gym athlete"
- Aspect ratios: 16:9 for heroes, 3:4 for portraits, 1:1 for grid

### Copy
- Headlines: Bold, action-oriented
- Body: Conversational but professional
- CTAs: Clear, benefit-driven

---

## Deployment Checklist

- [ ] SEO meta tags configured
- [ ] Open Graph images set
- [ ] Analytics integrated
- [ ] Contact form connected to email/CRM
- [ ] Images optimized and CDN'd
- [ ] SSL certificate active
- [ ] Mobile responsiveness verified
- [ ] Cross-browser testing complete
- [ ] 404 page styled
- [ ] Performance audit passed

---

## Integration Points

### External Services
- **Calendly** - Booking integration
- **Formspree/Netlify Forms** - Contact form handling
- **Google Analytics** - Traffic tracking
- **Instagram API** - Feed integration (optional)

### Future Mobile App Connection
- Shared design tokens
- Consistent branding
- Deep linking capability

---

## Quick Start Commands

```bash
# Create project
npm create vite@latest wcm-website -- --template react-ts

# Install dependencies
cd wcm-website
npm install tailwindcss postcss autoprefixer framer-motion lucide-react

# Initialize Tailwind
npx tailwindcss init -p

# Start development
npm run dev
```

---

## Priority Order

1. **Landing Page** - Hero + Featured Work + Services Overview + CTA
2. **Navigation** - Header + Mobile menu + Footer
3. **Portfolio Page** - Gallery grid + Filtering + Lightbox
4. **Contact Page** - Form + Calendar embed
5. **Services Page** - Packages + Pricing
6. **About Page** - Story + Bio
7. **Polish** - Animations + Transitions + Final optimization

---

## Success Criteria

The website should:
- Load fast and feel premium
- Showcase photography work beautifully
- Convert visitors to booking inquiries
- Work flawlessly on mobile
- Match the Pasted Perfect mobile app aesthetic
- Be easy to update with new content

---

*Ready for Claude Code implementation. Let's build something fire.* 🔥
