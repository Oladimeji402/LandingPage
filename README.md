# AeroVista — Book Your Journey

A premium, modern air travel booking landing page built with HTML, CSS, and vanilla JavaScript. AeroVista showcases a sleek, glassmorphism-inspired design with smooth animations and an intuitive user interface.

##  Features

- **Modern Design**: Glassmorphism UI with gradient overlays and smooth animations
- **Responsive Layout**: Fully responsive design optimized for all device sizes
- **Booking Widget**: Interactive flight booking search form with multiple trip options
- **Destination Gallery**: Curated grid of trending flight destinations with pricing
- **Feature Showcase**: Six key features with Font Awesome icons highlighting AeroVista's benefits
- **Theme Toggle**: Dark and light mode switcher with persistent storage
- **Smooth Animations**: Cloud drift effects, horizon pulses, and button hover animations
- **Premium Typography**: Uses Playfair Display and DM Sans fonts for elegant typography
- **Interactive Navigation**: Fixed navbar with smooth scrolling and CTA buttons

##  Sections

1. **Navigation Bar** - Fixed header with logo, links, theme toggle, and sign-in button
2. **Hero Section** - Eye-catching introduction with animated plane silhouette and booking stats
3. **Booking Widget** - Flight search form with round trip, one-way, and multi-city options
4. **Destinations Section** - Grid showcase of popular flight destinations with images and prices
5. **Features Section** - Six feature cards highlighting premium services with icons
6. **Offers Banner** - Limited-time promotion banner
7. **Footer** - Navigation links organized by category with copyright information

##  Design Highlights

- **Color Palette**:
  - Navy Blue (`#0B1F3A`) - Primary dark background
  - Sky Blue (`#1E6FBF`) - Accent color
  - Gold (`#C9973A`) - Premium highlights
  - Mist (`#A8C4E0`) - Secondary text

- **Effects**:
  - Animated cloud layer with parallax drift
  - Glowing horizon at bottom of hero
  - Glassmorphism backgrounds with blur effects
  - Smooth transitions and hover states

##  Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools or dependencies required

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Oladimeji402/LandingPage.git
   cd LandingPage
   ```

2. Open `index.html` in your browser:
   - Double-click the file, or
   - Use a local server: `python -m http.server 8000`

## File Structure

```
LandingPage/
├── index.html      # Main HTML file
├── style.css       # Styling and animations
└── README.md       # Project documentation
```

##  Key Features Explained

### Theme Toggle
Switch between dark and light modes using the sun/moon icon in the navbar. Your preference is saved to local storage.

### Booking Widget
Search for flights with options for:
- Round Trip (most common)
- One Way
- Multi-City

### Destination Cards
Interactive destination cards showing:
- Beautiful destination imagery
- City name and airport code
- Starting prices

### Feature Cards
Six premium features with Font Awesome icons:
- Modern Fleet ()
- Flexible Booking ()
- Global Network ()
- Instant Upgrades ()
- Vista Rewards ()
- Seamless App ()

##  Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Advanced styling with animations and gradients
- **JavaScript (Vanilla)** - Tab switching and theme toggle
- **Font Awesome Icons** - Professional icon library
- **Google Fonts** - Playfair Display and DM Sans typography
- **Unsplash API** - High-quality destination images

## Animations

- Cloud layer drift effect
- Horizon glow pulse
- Button hover transforms
- Smooth scroll behavior
- Page load theme restoration

##  Theme Persistence

The app uses localStorage to save user's theme preference:
- Automatically restores the selected theme on page reload
- Stores 'light' or 'dark' mode preference

##  CDN Links Used

- **Font Awesome Icons**: `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css`
- **Google Fonts**: `https://fonts.googleapis.com/css2?family=Playfair+Display&family=DM+Sans&display=swap`
- **Unsplash Images**: High-quality destination photography

##  Responsive Design

The landing page is fully responsive with breakpoints for:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (below 768px)

##  Customization

### Colors
Edit the CSS variables in `style.css`:
```css
:root {
  --navy: #0B1F3A;
  --sky: #1E6FBF;
  --gold: #C9973A;
  /* ...etc */
}
```

### Fonts
Modify the font imports in `index.html` to use different typography.

### Images
Update the Unsplash image URLs in the destination cards to feature different photos.

##  License

This project is created by Bello Sulaimon. All rights reserved © 2026.

## Contributing

Feel free to fork this repository and submit pull requests with improvements.

## Contact

For questions or feedback, please reach out to the project owner.
email: bellosulaimon117@gmail.com

---

