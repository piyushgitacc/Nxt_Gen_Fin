# Piyush Kumar Manas - Portfolio Website

A complete, production-ready portfolio website built with React 18, TypeScript, Vite, Tailwind CSS, and Framer Motion. 

## Features
- **Responsive Design**: Mobile-first approach, fully responsive from 320px to 1920px.
- **Glassmorphism UI**: Premium dark mode design with vibrant accents.
- **Animations**: Powered by Framer Motion for scroll reveals, hover effects, and parallax.
- **Performance Optimized**: Lazy loaded images and code splitting out-of-the-box with Vite.

## Setup Instructions

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Add Profile Image**
   Ensure you place your professional portrait image at `src/assets/profile.jpg`. (A placeholder or remote fallback is currently configured).

3. **Run Development Server**
   ```bash
   npm run dev
   ```

4. **Build for Production**
   ```bash
   npm run build
   ```

## Deployment

### Vercel (Recommended)
1. Push your repository to GitHub.
2. Sign in to [Vercel](https://vercel.com/) and click **Add New Project**.
3. Import your GitHub repository.
4. Vercel will automatically detect that it's a Vite project. The default settings should work:
   - Framework Preset: `Vite`
   - Build Command: `npm run build`
   - Output Directory: `dist`
5. Click **Deploy**.

### GitHub Pages
To deploy to GitHub Pages, you can set up a GitHub Action workflow or use the `gh-pages` package. Since this is a Vite project, refer to the [Vite documentation on deploying to GitHub Pages](https://vitejs.dev/guide/static-deploy.html#github-pages).

## Environment Variables
This project currently does not require any `.env` variables unless you decide to integrate a specific backend for the contact form (like Formspree or EmailJS). If you do, prefix your variables with `VITE_` in a `.env` file.

## Technologies Used
- React 18
- TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- Lucide React
- React Hook Form

## Contact
Designed & Developed by [Piyush Kumar Manas](mailto:piyushmanas08@gmail.com).
