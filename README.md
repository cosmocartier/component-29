# Interactive Team Section - Next.js Component

A modern, interactive team showcase component built with Next.js and GSAP animations. This component displays team member profiles with smooth hover animations and text reveal effects.

## 🚀 Features

- **Interactive Team Grid**: 9 team member profile images with hover effects
- **Smooth Animations**: GSAP-powered animations with staggered text reveals
- **Responsive Design**: Mobile-optimized layout
- **Performance Optimized**: Uses Next.js Image optimization and GSAP performance features
- **Modern UI**: Dark theme with clean, professional design

## 🎯 Demo

The component showcases team members with the following interactions:
- Hover over profile images to see them scale up
- Team member names animate in with staggered letter effects
- Default "The Squad" text animates out on hover
- Smooth transitions and professional animations

## 🛠️ Tech Stack

- **Framework**: Next.js 15.3.1
- **React**: 19.0.0
- **Animation**: GSAP 3.13.0 + @gsap/react 2.1.2
- **Styling**: CSS with responsive design
- **Fonts**: Barlow Condensed (Google Fonts) + Geist (Next.js optimized)
- **Images**: Next.js Image component for optimization

## 📋 Prerequisites

Before running this application, make sure you have:

- **Node.js** (version 18.17 or higher)
- **npm** or **yarn** or **pnpm** or **bun**

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd component-29
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

### 3. Run the Development Server

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

### 4. Open Your Browser

Open [http://localhost:3000](http://localhost:3000) to view the application.

## 📁 Project Structure

```
component-29/
├── public/                 # Static assets
│   ├── img1.jpeg - img9.jpeg  # Team member profile images
│   └── *.svg              # SVG icons
├── src/
│   └── app/               # Next.js App Router
│       ├── page.js        # Main component (Interactive Team Section)
│       ├── layout.js      # Root layout with fonts and metadata
│       ├── globals.css    # Global styles and animations
│       └── favicon.ico    # App favicon
├── package.json           # Dependencies and scripts
├── next.config.mjs        # Next.js configuration
├── jsconfig.json          # JavaScript configuration
└── README.md              # This file
```

## 🎨 Component Features

### Interactive Team Grid
- 9 team member profile images arranged in a responsive grid
- Images scale from 70px to 140px on hover (desktop)
- Mobile-optimized with smaller image sizes (60px)

### Animation System
- **GSAP Integration**: Uses GSAP for smooth, performant animations
- **SplitText Plugin**: Creates staggered letter animations for text reveals
- **Hover Effects**: Image scaling and text animations on hover
- **Performance**: Uses `will-change` CSS properties for optimal performance

### Responsive Design
- **Desktop**: Full-screen layout with large text (15rem font size)
- **Mobile**: Stacked layout with smaller text (4rem font size)
- **Breakpoint**: 900px for responsive behavior

## 🚀 Deployment

### Vercel (Recommended)

1. **Install Vercel CLI**:
   ```bash
   npm install -g vercel
   ```

2. **Deploy**:
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository and deploy.

### Other Platforms

#### Netlify

1. **Build the project**:
   ```bash
   npm run build
   ```

2. **Deploy** using Netlify's dashboard or CLI:
   ```bash
   npm install -g netlify-cli
   netlify deploy
   ```

#### Railway

1. **Connect your GitHub repository** to Railway
2. **Set build command**: `npm run build`
3. **Set start command**: `npm start`
4. **Deploy automatically** on push to main branch

#### DigitalOcean App Platform

1. **Connect your repository** to DigitalOcean App Platform
2. **Set build command**: `npm run build`
3. **Set run command**: `npm start`
4. **Configure environment variables** if needed

### Manual Server Deployment

#### Prerequisites
- Node.js 18.17+ installed on server
- PM2 (for process management)
- Nginx (for reverse proxy)

#### Steps

1. **Clone and install**:
   ```bash
   git clone <repository-url>
   cd component-29
   npm install
   ```

2. **Build the application**:
   ```bash
   npm run build
   ```

3. **Install PM2**:
   ```bash
   npm install -g pm2
   ```

4. **Start the application**:
   ```bash
   pm2 start npm --name "team-section" -- start
   ```

5. **Save PM2 configuration**:
   ```bash
   pm2 save
   pm2 startup
   ```

6. **Configure Nginx** (example):
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

## 📦 Dependencies

### Production Dependencies
- `@gsap/react`: React integration for GSAP animations
- `gsap`: Professional animation library
- `next`: React framework for production
- `react`: React library
- `react-dom`: React DOM rendering

### Development Dependencies
- Built-in Next.js development tools
- ESLint configuration included

## 🔧 Configuration

### Next.js Configuration (`next.config.mjs`)
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Optimized for static generation
};

export default nextConfig;
```

### JavaScript Configuration (`jsconfig.json`)
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

## 🎯 Customization

### Adding Team Members
1. Add new profile images to the `public/` directory
2. Update the image array in `src/app/page.js`
3. Add corresponding names to the names array

### Styling Changes
- Modify `src/app/globals.css` for visual changes
- Update color scheme, fonts, or layout as needed

### Animation Adjustments
- Modify GSAP animations in `src/app/page.js`
- Adjust timing, easing, and effects in the `useGSAP` hook

## 🐛 Troubleshooting

### Common Issues

1. **GSAP SplitText not working**:
   - Ensure GSAP is properly registered: `gsap.registerPlugin(SplitText)`
   - Check that the plugin is available in your GSAP installation

2. **Images not loading**:
   - Verify images exist in the `public/` directory
   - Check image file names match the code references

3. **Animations not smooth**:
   - Ensure `will-change` CSS properties are set
   - Check browser compatibility

4. **Mobile responsiveness issues**:
   - Test on various screen sizes
   - Verify CSS media queries are working

### Performance Optimization

- Images are optimized using Next.js Image component
- GSAP animations use performance-optimized properties
- CSS uses `will-change` for better rendering performance

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the troubleshooting section above
- Review Next.js and GSAP documentation

---

**Built with ❤️ using Next.js and GSAP**
