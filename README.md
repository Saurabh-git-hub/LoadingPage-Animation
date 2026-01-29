# Loading Animation 🎨

A beautiful and interactive loading page animation with smooth transitions and multilingual welcome messages. This project demonstrates advanced CSS animations and GSAP (GreenSock Animation Platform) integration for creating a modern, engaging user experience.

## Demo 🎬
![Project Demo](/LoadingPage-Animation-gif.gif)

- [Live-Link](https://saurabh-git-hub.github.io/LoadingPage-Animation/) 

Experience a stunning loading animation that transitions smoothly into your landing page with animated text and curved transitions.


## Features ✨

- **Smooth Loading Animation**: Elegant fade and slide animations for the loading screen
- **Multilingual Welcome Messages**: Display welcome greetings in 10+ different languages
- **Animated Transitions**: CSS animations combined with GSAP for fluid, professional transitions
- **Curved Shape Animations**: Dynamic SVG-style curve elements that animate away
- **Blur & Fade Effects**: Modern blur transitions revealing content beneath
- **Responsive Design**: Fully responsive and works seamlessly on all devices
- **Lightweight & Fast**: Optimized for performance with efficient animations


## Technologies Used 🛠️

- **HTML5** - Semantic markup and structure
- **CSS3** - Modern styling, animations, and transitions
- **JavaScript (Vanilla)** - Event handling and DOM manipulation
- **GSAP (GreenSock Animation Platform)** - Advanced animation library (loaded from CDN)
- **Google Fonts (Raleway, Syne, Instrument Serif)** - Custom typography

## Installation 📦

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/Saurabh-git-hub/LoadingPage-Animation
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - No build process or dependencies required (GSAP is loaded from CDN)

## Usage 💡

1. Open `index.html` in your web browser
2. Watch the animated loading screen with multilingual welcome texts
3. Observe the smooth transition as the loading animation completes
4. See the landing page content fade in with blur effect
5. Customize with your own content and styling

## How It Works 🔧

### Key Components

1. **HTML Structure**
   - Loading screen container with animated text elements
   - Curved shape for dynamic bottom transition
   - Main content section that appears after loading

2. **CSS Styling**
   - Fixed positioning for full-screen loading overlay
   - Circular border-radius for curved shape element
   - Opacity and blur filters for smooth transitions
   - Flexbox layout for centered content

3. **JavaScript Animation Logic**
   - GSAP timeline for sequential animations
   - Automatic text rotation through multiple languages
   - Coordinated animations: text fade → slide → curve animation → content reveal
   - Precise timing control for smooth transitions

### Animation Sequence

```javascript
// Sequential animation timeline
const timeline = gsap.timeline({ defaults: { ease: "power2.inOut" } });

// 1. Fade and display welcome texts
timeline.to(welcomeText, { opacity: 1, duration: 0.6 });

// 2. Hold each language for 0.12s, rotate to next
timeline.set(text, { opacity: 0 }, `+=${holdTime}`);

// 3. Fade out text and slide up
timeline.to(".text", { y: -50, opacity: 0, duration: 0.4 });

// 4. Animate loading screen away
timeline.to(".loading", { y: "-100%", duration: 0.8 });

// 5. Reveal main content with blur transition
timeline.to(".content h1", { opacity: 1, filter: "blur(0px)" });
```

## Customization 🎯

### Change Welcome Languages

Edit the `.welcome-text` elements in `index.html`:

```html
<div class="welcome-text">
    <div class="dot"></div>
    <h2>Your Language Here</h2>
</div>
```

### Adjust Animation Timing

Modify the timeline settings in the script section:

```javascript
// Change text display duration (in seconds)
const holdTime = 0.12;

// Change animation ease
ease: "power2.inOut"

// Change loading screen duration
duration: 0.8
```

### Customize Styling

- **Background Color**: Change `background: #1C1D20;` in the loading style
- **Text Color**: Modify `color: white;` in `.welcome-text h2`
- **Text Size**: Adjust `.welcome-text h2 { font-size: 2.5rem; }`
- **Dot Size**: Change `.welcome-text .dot { width: 12px; height: 12px; }`
- **Fonts**: Replace Raleway, Syne, or Instrument Serif with any Google Font

### Landing Page Content

Replace the content in the `.content` section:

```html
<div class="content">
    <h1>Your Content <em>Here</em><br>Customize this heading.</h1>
</div>
```

## Browser Support 🌐

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance Considerations ⚡

- GSAP animations are GPU-accelerated for smooth performance
- CSS transforms and opacity changes for optimal performance
- Minimal DOM manipulation
- CDN-loaded GSAP library for faster loading
- Optimized animation duration prevents lag


## File Structure 📁

```
Loading-Animation/
├── index.html          # Main HTML file with all code
├── README.md          # Project documentation
└── Assets/            # (Optional) Folder for custom images
```

## License 📄

This project is open source and available under the MIT License. See the LICENSE file for more information.

## Credits 

- **Animation Library**: [GSAP (GreenSock Animation Platform)](https://greensock.com/gsap/)
- **Fonts**: [Google Fonts](https://fonts.google.com/)
  - [Raleway](https://fonts.google.com/specimen/Raleway)
  - [Syne](https://fonts.google.com/specimen/Syne)
  - [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif)

## Contact 📧

**Saurabh Chauhan**

- Portfolio: [Saurabh-Portfolio](https://saurabh-s-w-e.vercel.app/)
- GitHub: [@Saurabh-git-hub](https://github.com/Saurabh-git-hub)
- LinkedIn: [Saurabh-LinkedIn](https://www.linkedin.com/in/saurabhchauhan2000/)

---

<div align="center">

**Made with ❤️ by Saurabh Chauhan**

⭐ If you found this helpful, please consider giving it a star!

</div>
