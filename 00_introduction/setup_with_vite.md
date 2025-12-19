# Setup Tailwind dengan Vite

## Step 1: Create Vite Project
```bash
npm create vite@latest my-project
cd my-project
npm install
```

## Step 2: Install Tailwind
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

## Step 3: Configure
Update `tailwind.config.js`:
```javascript
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

## Step 4: Add CSS
Update `src/style.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Step 5: Run
```bash
npm run dev
```
