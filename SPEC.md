# Terra Vita USA - Website Specification

## 1. Project Overview

**Project Name:** Terra Vita USA Website Redesign  
**Type:** Premium Food Brand Corporate Website  
**Core Functionality:** Showcase premium cooking oils and specialty pantry ingredients with elegant product presentation and wholesale capabilities  
**Target Users:** High-end grocery consumers, restaurant owners, food service distributors, specialty food retailers

---

## 2. UI/UX Specification

### Layout Structure

**Global Elements:**
- Fixed navigation bar (transparent on hero, solid on scroll)
- Logo (left-aligned)
- Navigation links (right-aligned)
- Mobile hamburger menu

**Page Sections:**
1. Hero Section (100vh)
2. Category Showcase
3. Featured Products
4. Brand Story
5. Wholesale/Restaurant Section
6. Quality & Sourcing
7. Footer

### Responsive Breakpoints
- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

### Visual Design

**Color Palette:**
- Primary: `#1a3d2e` (Deep Forest Green)
- Secondary: `#b87333` (Copper)
- Accent Gold: `#c9a962` (Antique Gold)
- Background Primary: `#faf9f7` (Warm Ivory)
- Background Secondary: `#ffffff` (Pure White)
- Text Primary: `#1a1a1a` (Near Black)
- Text Secondary: `#4a4a4a` (Dark Gray)
- Border/Divider: `#e8e4df` (Warm Gray)

**Typography:**
- Headings: "Playfair Display" (serif, elegant)
- Body: "Cormorant Garamond" (refined serif) 
- Accent/Labels: "Montserrat" (clean sans-serif)
- Hero Title: 72px desktop / 42px mobile
- Section Titles: 48px desktop / 32px mobile
- Subheadings: 24px
- Body: 18px
- Small/Labels: 14px

**Spacing System:**
- Section padding: 120px vertical (desktop), 60px (mobile)
- Container max-width: 1400px
- Grid gap: 40px
- Component padding: 24px - 40px

**Visual Effects:**
- Subtle box shadows on product cards
- Hover transitions: 0.4s ease
- Image hover: slight scale (1.05)
- Smooth scroll behavior
- Parallax effect on hero
- Fade-in animations on scroll

### Components

**Navigation:**
- Logo: Custom text logo with copper accent
- Links: Home, About, Products, Wholesale, Contact
- Hover state: copper underline animation

**Hero Section:**
- Full viewport height
- Background: Dark green with subtle texture overlay
- Large headline with tagline
- Two CTA buttons (primary copper, secondary outline)
- Decorative botanical illustration element

**Product Cards:**
- White background with subtle shadow
- Product image (large, centered)
- Category label (small, uppercase)
- Product name (serif heading)
- Brief description
- Price range or "View Details" link
- Hover: lift effect with enhanced shadow

**Category Cards:**
- Large image with overlay
- Category name centered
- Hover: slight zoom, overlay darkens

**Buttons:**
- Primary: Copper background, white text, slight shadow
- Secondary: Transparent with copper border
- Hover: Darken/shift colors

**Footer:**
- Dark green background
- Three columns: Navigation, Contact, Newsletter
- Social links
- Copyright

---

## 3. Functionality Specification

### Core Features

**Navigation:**
- Smooth scroll to sections
- Active state highlighting
- Mobile menu toggle
- Scroll-based background change

**Product Display:**
- Category filter/tabs
- Product modal or expand on click
- Image gallery for individual products

**Wholesale Section:**
- Contact form for inquiries
- Restaurant/distributor information
- Downloadable catalog link (placeholder)

**Contact Page:**
- Contact form (name, email, company, message)
- Company information
- Location details

### User Interactions
- Smooth scroll navigation
- Product card hover effects
- Form validation (basic)
- Mobile menu toggle
- Scroll-triggered animations

### Products Data

**Category 1: Cooking Oils (5 products)**
1. Extra Virgin Olive Oil - 500ml, 1L
2. Avocado Oil - 375ml, 750ml
3. Truffle Oil - 100ml, 250ml
4. Grapeseed Oil - 1L, 3L
5. Sesame Oil - 250ml, 500ml

**Category 2: Premium Sugars (5 products)**
1. Organic Coconut Sugar - 500g, 1kg
2. Raw Cane Sugar - 1kg, 2kg
3. Maple Syrup Grade A - 250ml, 500ml
4. Vanilla Bean Sugar - 200g, 400g
5. Demerara Sugar - 1kg, 2.5kg

**Category 3: Grains & Staples (5 products)**
1. Arborio Rice - 1kg, 5kg
2. Quinoa Premium - 500g, 1kg
3. Aged Balsamic Vinegar - 250ml, 500ml
4. Wild Rice Blend - 500g, 1kg
5. Mediterranean Sea Salt - 250g, 500g

**Category 4: Fresh Produce (5 products)**
1. Organic Avocados (Case) - 24ct, 48ct
2. Heritage Tomatoes (Case) - 10lb
3. Fresh Truffles - 50g, 100g
4. Microgreens (Box) - 4oz, 8oz
5. Fresh Herbs Bundle - Seasonal

**Category 5: Foodservice / Bulk (5 products)**
1. Bulk Olive Oil - 3L, 5L, 10L
2. Restaurant Size Vinegar - 5L
3. Industrial Sugar Bags - 25kg
4. Chef's Selection Bundle - 10 unit case
5. Specialty Oil Sampler - 12 bottles

---

## 4. Acceptance Criteria

### Visual Checkpoints
- [ ] Hero section displays with deep green background and copper accents
- [ ] Navigation is fixed and changes on scroll
- [ ] Product cards have proper shadows and hover effects
- [ ] Typography uses Playfair Display for headings
- [ ] Color scheme matches specified palette
- [ ] Responsive layout works on all breakpoints
- [ ] Animations are smooth and performant

### Functional Checkpoints
- [ ] All navigation links work correctly
- [ ] Mobile menu toggles properly
- [ ] Product category filtering works
- [ ] Contact form displays correctly
- [ ] Smooth scroll behavior works
- [ ] Page loads without errors

### Content Checkpoints
- [ ] All 5 product categories displayed
- [ ] 5 products per category (25 total)
- [ ] Brand story section present
- [ ] Wholesale section with inquiry form
- [ ] About page content present
- [ ] Contact page with form
