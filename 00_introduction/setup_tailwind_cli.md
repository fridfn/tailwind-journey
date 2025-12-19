# Setup Tailwind dengan CLI

## Prerequisites
- Node.js installed
- npm/yarn

## Step 1: Install
```bash
npm install -D tailwindcss
npx tailwindcss init
```

## Step 2: Configure
Edit `tailwind.config.js`:
```javascript
module.exports = {
  content: ["./src/**/*.{html,js}"],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

## Step 3: Add Directives
Create `src/input.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Step 4: Build
```bash
npx tailwindcss -i ./src/input.css -o ./dist/output.css --watch
```
