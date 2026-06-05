# SPEC.md - HANA Beauty Shop

## 1. Project Overview

- **Project Name**: HANA Beauty Shop
- **Type**: Single-page e-commerce website
- **Core Functionality**: Makeup online shop showcasing brands (Rare Beauty, Fenty, Sol de Janeiro) and personalized gift bags
- **Target Users**: Albanian-speaking women interested in beauty products

## 2. UI/UX Specification

### Layout Structure

**Header**
- Fixed navigation bar
- Logo on left, nav links center, cart icon right
- Transparent background that becomes solid on scroll

**Hero Section**
- Full viewport height
- Large animated title "HANA" with subtitle
- Call-to-action button

**Brands Section**
- Section title in Albanian
- 3 brand cards in horizontal layout
- Each card: brand logo/name, tagline, "Shiko Produktet" button

**Products Section**
- Product grid (3 columns desktop, 2 tablet, 1 mobile)
- Product cards with image placeholder, name, brand, price

**Gift Bags Section**
- Special section for personalized gift bags
- 3 gift bag options with customization info

**Contact/Footer**
- Contact info in Albanian
- Social media links

### Responsive Breakpoints
- Desktop: > 1024px
- Tablet: 768px - 1024px
- Mobile: < 768px

### Visual Design

**Color Palette**
- Primary: #FF69B4 (Hot Pink)
- Secondary: #FFB6C1 (Light Pink)
- Accent: #FFD700 (Gold)
- Background: #FFF5F8 (Soft Pink White)
- Text: #2D2D2D (Dark Gray)
- White: #FFFFFF

**Typography**
- Title Font: 'Playfair Display', serif - for main "HANA" title
- Heading Font: 'Poppins', sans-serif - for section titles
- Body Font: 'Poppins', sans-serif - for body text
- Title Size: 120px (desktop), 72px (tablet), 48px (mobile)
- Section Title: 42px
- Body: 16px

**Visual Effects**
- Title: Gradient text (pink to gold), text-shadow, animation
- Cards: Box-shadow, hover scale transform
- Buttons: Gradient background, hover glow effect
- Smooth scroll behavior
- Fade-in animations on scroll

### Components

**Navigation**
- Links: Home (Home), Markat (Brands), Produktet (Products), Çantat e Dhuratave (Gift Bags), Kontakti (Contact)
- Mobile: Hamburger menu

**Brand Cards**
- Gradient background
- Brand name
- Tagline
- CTA button

**Product Cards**
- Image placeholder (colored gradient box)
- Product name
- Brand label
- Price in ALL (Albanian Lek)
- Add to cart button

**Gift Bag Cards**
- Special styling with ribbon/decoration
- Bag name
- Description
- Price
- Customization option indicator

**Buttons**
- Primary: Pink gradient with white text
- Hover: Glow effect, slight scale

## 3. Functionality Specification

### Core Features
- Smooth scroll navigation
- Mobile responsive menu
- Product display with prices in ALL
- Brand showcase
- Gift bag customization section
- Cart icon (visual only for demo)

### User Interactions
- Click nav links → smooth scroll to section
- Hover cards → scale effect
- Click CTA buttons → visual feedback
- Mobile menu toggle

### Data (Static)
- Brands: Rare Beauty, Fenty Beauty, Sol de Janeiro
- Products: 6 makeup items across brands
- Gift Bags: 3 personalized options

### Language: Albanian
All text content in Albanian language.

## 4. Acceptance Criteria

- [ ] Title "HANA" is big (120px), bold, colorful (gradient), girly aesthetic
- [ ] All text in Albanian
- [ ] Hero section fills viewport with animated title
- [ ] 3 brand cards displayed (Rare Beauty, Fenty, Sol de Janeiro)
- [ ] 6+ product cards with prices in ALL
- [ ] 3 gift bag options shown
- [ ] Smooth scroll navigation works
- [ ] Mobile responsive (menu works on mobile)
- [ ] Pink/gold/girly color scheme throughout
- [ ] Animations on title and hover effects present
