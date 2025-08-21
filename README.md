# Awwwards - Gaming Metaverse Landing Page

A stunning, award-worthy landing page for a gaming metaverse platform built with Next.js, React, and GSAP animations. This project showcases cutting-edge web development techniques with smooth animations, interactive elements, and a modern design aesthetic.

## 🎮 Project Overview

This is a landing page for "Zentry" - a gaming metaverse platform that unites players from countless games and platforms. The site features an immersive experience with video backgrounds, smooth animations, and interactive elements that demonstrate the future of gaming and social interaction.

## ✨ Features

### 🎯 Core Components

- **Hero Section**: Dynamic video backgrounds with interactive video switching
- **About Section**: Animated text reveals and clip-path animations
- **Features Section**: Bento grid layout with tilt effects and video content
- **Story Section**: Interactive 3D image transformations
- **Navigation**: Floating navbar with audio controls and smooth transitions

### 🎨 Interactive Elements

- **Video Transitions**: Smooth video switching with GSAP animations
- **3D Tilt Effects**: Mouse-responsive tilt animations on feature cards
- **Scroll Animations**: Scroll-triggered animations using GSAP ScrollTrigger
- **Audio Integration**: Background music with visual audio indicators
- **Responsive Design**: Mobile-first approach with adaptive layouts

### 🚀 Performance Features

- **Turbopack**: Fast development builds with Next.js 15
- **Optimized Assets**: WebP images and MP4 videos for optimal performance
- **Smooth Animations**: 60fps animations using GSAP
- **Lazy Loading**: Efficient resource loading and management

## 🛠️ Technology Stack

### Frontend Framework

- **Next.js 15.1.6** - React framework with App Router
- **React 19** - Latest React with concurrent features
- **TypeScript 5** - Type-safe development

### Animation & Effects

- **GSAP 3.12.7** - Professional-grade animations
- **GSAP React** - React integration for GSAP
- **ScrollTrigger** - Scroll-based animations

### Styling & Design

- **Tailwind CSS 3.4.1** - Utility-first CSS framework
- **Custom Fonts** - Multiple custom font families
- **CSS Animations** - Custom keyframe animations

### Development Tools

- **ESLint** - Code quality and consistency
- **PostCSS** - CSS processing
- **Turbopack** - Fast bundling and development

## 📁 Project Structure

```
awwwards/
├── src/
│   ├── app/
│   │   ├── globals.css          # Global styles and custom CSS
│   │   ├── layout.tsx           # Root layout component
│   │   └── page.tsx             # Main page component
│   └── components/
│       ├── Hero.tsx             # Hero section with video backgrounds
│       ├── About.tsx            # About section with animations
│       ├── Features.tsx         # Features grid with tilt effects
│       ├── Story.tsx            # Story section with 3D effects
│       ├── Navbar.tsx           # Navigation with audio controls
│       ├── Button.tsx           # Reusable button component
│       ├── AnimatedTitle.tsx    # Animated text component
│       └── RoundedCorners.tsx   # SVG filter component
├── public/
│   ├── audio/                   # Background music files
│   ├── fonts/                   # Custom font files
│   ├── img/                     # Image assets
│   └── videos/                  # Video backgrounds
├── tailwind.config.ts           # Tailwind configuration
└── package.json                 # Dependencies and scripts
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn package manager

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd awwwards
   ```

2. **Install dependencies**

   ```bash
   npm install
   # or
   yarn install
   ```

3. **Run the development server**

   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint for code quality

## 🎨 Design System

### Color Palette

- **Primary Blues**: `#DFDFF0`, `#F0F2FA`, `#4FB7DD`
- **Accent Colors**: `#5724FF` (Violet), `#EDFF66` (Yellow)
- **Neutrals**: `#010101` (Black), `#FFFFFF` (White)

### Typography

- **Zentry**: Custom gaming font for headings
- **General Sans**: Modern sans-serif for body text
- **Circular Web**: Clean, readable font for UI elements
- **Robert**: Medium and regular weights for emphasis

### Animation Principles

- **Smooth Transitions**: 300-500ms duration with easing
- **Scroll Integration**: Animations triggered by scroll position
- **Interactive Feedback**: Hover states and mouse interactions
- **Performance First**: 60fps animations with optimized rendering

## 📱 Responsive Design

The landing page is fully responsive with:

- **Mobile-first approach** starting from 320px viewport
- **Adaptive layouts** using CSS Grid and Flexbox
- **Touch-friendly interactions** for mobile devices
- **Optimized video playback** across all devices

## 🔧 Customization

### Adding New Sections

1. Create a new component in `src/components/`
2. Import and add to `src/app/page.tsx`
3. Add corresponding styles to `globals.css`

### Modifying Animations

1. Update GSAP animations in component files
2. Adjust ScrollTrigger parameters for timing
3. Modify CSS keyframes for custom animations

### Styling Changes

1. Update Tailwind classes in components
2. Modify custom CSS utilities in `globals.css`
3. Adjust color scheme in `tailwind.config.ts`

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

### Deploy Options

- **Vercel**: Optimized for Next.js applications
- **Netlify**: Static site generation support
- **AWS Amplify**: Full-stack deployment
- **Docker**: Containerized deployment

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **GSAP** for powerful animation capabilities
- **Tailwind CSS** for utility-first styling
- **Next.js** for the React framework
- **Custom Fonts** for unique typography
- **Video Assets** for immersive content

## 📞 Support

For questions or support, please open an issue in the repository or contact the development team.

---

**Built with ❤️ using Next.js, React, and GSAP**
