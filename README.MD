# 🎤 Live Demo — JSX (React) vs Templates (Vue)
# Complete Guide — From Zero to Demo

---

## 0. PREREQUISITES — Install Node.js

```bash
# Check if Node is already installed
node -v
npm -v

# If not installed → go to https://nodejs.org and download LTS
# OR via terminal (Linux/Mac):
curl -fsSL https://fnm.vercel.app/install | bash   # installs fnm (Node manager)
fnm install 20                                       # installs Node 20 LTS
fnm use 20

# Windows (PowerShell):
winget install Schniz.fnm
fnm install 20

# Verify after installation
node -v   # should show v20.x.x
npm -v    # should show 10.x.x
```

---

## 1. INSTALL VITE — What it is & how to get it

> 💡 Vite is a build tool + dev server. You don't install it globally —
> it is pulled automatically when you create a project with `npm create vite`.

```bash
# ✅ No global install needed — just run this to create a project:
npm create vite@latest

# Check Vite version inside a project
npx vite --version

# If you WANT it globally (optional):
npm install -g vite
vite --version

# Start dev server (inside a Vite project)
npx vite          # or: npm run dev

# Build for production
npx vite build    # or: npm run build

# Preview the production build locally
npx vite preview  # or: npm run preview
```

### What Vite gives you
```
- ⚡ Instant dev server start (no bundling on startup)
- 🔥 Hot Module Replacement (HMR) — changes appear instantly in browser
- 📦 Optimized production build via Rollup
- 🧩 Works with React, Vue, Svelte, Vanilla JS, TypeScript out of the box
```

### Vite project templates available
```bash
npm create vite@latest my-app -- --template react        # React + JSX
npm create vite@latest my-app -- --template react-ts     # React + TypeScript
npm create vite@latest my-app -- --template vue          # Vue 3
npm create vite@latest my-app -- --template vue-ts       # Vue 3 + TypeScript
npm create vite@latest my-app -- --template vanilla      # Plain JavaScript
npm create vite@latest my-app -- --template vanilla-ts   # Plain TypeScript
npm create vite@latest my-app -- --template svelte       # Svelte
```

---

## 2. CREATE A REACT PROJECT (JSX) — From scratch

```bash
# Option A — Vite (recommended, fast) ✅
npm create vite@latest demo-jsx -- --template react
cd demo-jsx
npm install
npm run dev
# → opens http://localhost:5173

# Option B — Create React App (classic, slower)
npx create-react-app demo-jsx-cra
cd demo-jsx-cra
npm start
# → opens http://localhost:3000

# Option C — React without any tool (vanilla, to understand internals)
mkdir demo-jsx-vanilla && cd demo-jsx-vanilla
npm init -y
npm install react react-dom
npm install --save-dev @babel/core @babel/preset-react @babel/cli
```

### React project structure (Vite)
```
demo-jsx/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx       ← entry point
    └── App.jsx        ← main component  ← we work here
```

---

## 3. CREATE A VUE PROJECT — From scratch

```bash
# Option A — Vite (recommended) ✅
npm create vite@latest demo-vue -- --template vue
cd demo-vue
npm install
npm run dev
# → opens http://localhost:5174

# Option B — Vue CLI (official)
npm install -g @vue/cli
vue create demo-vue-cli
cd demo-vue-cli
npm run serve

# Option C — Vue without any tool (CDN, to show simplicity)
# Create an index.html file and paste this in:
cat > index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
  <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
</head>
<body>
  <div id="app">{{ message }}</div>
  <script>
    Vue.createApp({ data() { return { message: "Hello Vue!" } } }).mount("#app")
  </script>
</body>
</html>
EOF
open index.html   # or double-click the file
```

### Vue project structure (Vite)
```
demo-vue/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.js        ← entry point
    └── App.vue        ← main component  ← we work here
```

---

## 4. USEFUL PACKAGES to install (optional)

```bash
# For React
npm install react-router-dom     # routing
npm install axios                # HTTP requests
npm install zustand              # lightweight state management

# For Vue
npm install vue-router@4         # official routing
npm install pinia                # official state management
npm install axios                # HTTP requests

# See what is installed
cat package.json
ls node_modules | wc -l          # count packages
```

---

## 5. JSX — Condition + Loop (live demo)

**Edit `demo-jsx/src/App.jsx`** — clear everything and paste:

```jsx
import { useState } from "react"

const fruits = ["🍎 Apple", "🍌 Banana", "🍇 Grape"]

export default function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false)

  return (
    <div>
      <h1>JSX Demo</h1>

      {/* ✅ Condition — JavaScript ternary */}
      {isLoggedIn ? <p>Welcome!</p> : <p>Please log in.</p>}
      <button onClick={() => setIsLoggedIn(!isLoggedIn)}>Toggle</button>

      {/* ✅ Loop — native JavaScript .map() */}
      <ul>
        {fruits.map((fruit, i) => (
          <li key={i}>{fruit}</li>
        ))}
      </ul>
    </div>
  )
}
```

> 💡 JSX = pure JavaScript. Logic AND markup live together.
> Compiled by **Babel** → `React.createElement(...)` under the hood.

---

## 6. Vue — Condition + Loop (live demo)

**Edit `demo-vue/src/App.vue`** — clear everything and paste:

```vue
<template>
  <div>
    <h1>Vue Template Demo</h1>

    <!-- ✅ Condition — v-if / v-else directive -->
    <p v-if="isLoggedIn">Welcome!</p>
    <p v-else>Please log in.</p>
    <button @click="isLoggedIn = !isLoggedIn">Toggle</button>

    <!-- ✅ Loop — v-for directive -->
    <ul>
      <li v-for="(fruit, i) in fruits" :key="i">{{ fruit }}</li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from "vue"

const isLoggedIn = ref(false)
const fruits = ["🍎 Apple", "🍌 Banana", "🍇 Grape"]
</script>
```

> 💡 Vue = HTML enhanced with **directives** (v-if, v-for, @click).
> Structure and logic remain **visually separated**.

---

## 7. BABEL — See compiled JSX (wow effect live ✨)

```bash
# Without installing anything
npx babel --presets @babel/preset-react -e '<h1 className="title">Hello</h1>'

# Output Babel generates:
# React.createElement("h1", { className: "title" }, "Hello")

# See the final compiled build
cd demo-jsx && npm run build
ls dist/assets/       # minified JS files ready for production
cat dist/assets/*.js | head -5
```

---

## 8. Useful debugging commands

```bash
# Check versions
node -v && npm -v
npx vite --version

# List available scripts
cat package.json | grep '"scripts"' -A 10

# Clean reinstall if something breaks
rm -rf node_modules package-lock.json
npm install

# See installed dependencies
npm list --depth=0
```

---

## 9. Quick comparison table

| | JSX (React) | Vue Templates |
|---|---|---|
| **Syntax** | JavaScript + XML | HTML + directives |
| **Condition** | `{condition ? A : B}` | `v-if / v-else` |
| **Loop** | `.map()` | `v-for` |
| **Event** | `onClick={fn}` | `@click="fn"` |
| **Compiler** | Babel | Vue Compiler |
| **Learning curve** | Steeper | More accessible |
| **Expressiveness** | ⭐⭐⭐ | ⭐⭐ |
| **HTML readability** | ⭐⭐ | ⭐⭐⭐ |
| **Popularity (2024)** | #1 | #3 |
| **Bundle size** | ~42kb | ~22kb |

---

## 10. Recommended order for the live demo

```
1. node -v                            → show Node is ready
2. npm create vite@latest demo-jsx    → create React live (30s)
3. cd demo-jsx && npm install         → install dependencies
4. npm run dev                        → launch, show in browser
5. edit App.jsx                       → condition + loop
6. npx babel ... (Babel trick)        → show the compilation
7. cd ../demo-vue                     → switch to Vue
8. same demo with v-if / v-for        → compare side by side
9. comparison table                   → wrap up
```
