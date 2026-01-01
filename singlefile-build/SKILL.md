---
name: singlefile-build
description: Configure React + Vite projects to build as single-file HTML for local double-click execution. Use when user wants to create standalone HTML files, build for local use without server, or mentions "single file", "double-click", "offline", or "portable" builds.
---

# Single File Build

Configure React + Vite projects to build as a single, self-contained HTML file that can be opened by double-clicking without requiring a web server.

## Quick start

Apply this configuration to any React + Vite project to generate a portable HTML file in the `dist` folder that runs locally without a server.

## Instructions

### Step 1: Install dependencies

Install `vite-plugin-singlefile` package:

```bash
npm install vite-plugin-singlefile --save-dev
```

### Step 2: Update vite.config.ts

Read the existing `vite.config.ts` file and make these changes:

1. Add the import:
```typescript
import { viteSingleFile } from "vite-plugin-singlefile";
```

2. Add `base: './'` to the configuration (ensures relative paths)

3. Add `viteSingleFile()` to the plugins array

Example configuration:
```typescript
export default defineConfig(({ mode }) => ({
  base: './',
  server: {
    host: "::",
    port: 8080,
  },
  plugins: [react(), mode === "development" && componentTagger(), viteSingleFile()].filter(Boolean),
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
}));
```

### Step 3: Switch to HashRouter

For local file execution, React Router must use `HashRouter` instead of `BrowserRouter`.

1. Search for `BrowserRouter` usage in the codebase:
```bash
grep -r "BrowserRouter" src/
```

2. In each file (typically `src/App.tsx`), update the import and usage:
```typescript
// Before
import { BrowserRouter } from 'react-router-dom';

// After
import { HashRouter } from 'react-router-dom';

// Also update the component tags
<HashRouter>
  {/* routes */}
</HashRouter>
```

### Step 4: Rebuild the project

Run the build command:

```bash
npm run build
```

The plugin will inline all CSS and JavaScript into `dist/index.html`.

### Step 5: Test locally

Double-click `dist/index.html` to open it in a browser. The app should work without a server.

## Why these changes are necessary

1. **vite-plugin-singlefile**: Inlines all assets (CSS, JS) into the HTML file
2. **HashRouter**: Uses URL hash for routing (e.g., `file:///path/index.html#/page`), which works with the `file://` protocol. `BrowserRouter` requires server-side routing.
3. **base: './'**: Ensures all resource paths are relative, preventing issues when opening from different locations.

## Example transformation

### Before (vite.config.ts)
```typescript
export default defineConfig(({ mode }) => ({
  server: {
    host: "::",
    port: 8080,
  },
  plugins: [react()].filter(Boolean),
}));
```

### After (vite.config.ts)
```typescript
import { viteSingleFile } from "vite-plugin-singlefile";

export default defineConfig(({ mode }) => ({
  base: './',
  server: {
    host: "::",
    port: 8080,
  },
  plugins: [react(), viteSingleFile()].filter(Boolean),
}));
```

### Before (App.tsx)
```typescript
import { BrowserRouter } from 'react-router-dom';

<BrowserRouter>
  <Routes>
    <Route path="/" element={<Index />} />
  </Routes>
</BrowserRouter>
```

### After (App.tsx)
```typescript
import { HashRouter } from 'react-router-dom';

<HashRouter>
  <Routes>
    <Route path="/" element={<Index />} />
  </Routes>
</HashRouter>
```

## Common issues

**Routes don't work when opening HTML file**
- Ensure you've replaced ALL instances of `BrowserRouter` with `HashRouter`
- Check that the import statement uses `HashRouter`

**Blank page or console errors**
- Verify `base: './'` is set in vite.config.ts
- Check that `viteSingleFile()` is in the plugins array
- Look for any absolute paths in your code

**Build succeeds but file is too large**
- This is normal - all dependencies are inlined
- Typical size: 400KB-2MB depending on dependencies

## Trade-offs

**Pros:**
- Single file can be emailed, shared, or run offline
- No server required
- Simple deployment (just copy one file)

**Cons:**
- URLs contain hash (`#/page` instead of `/page`)
- Larger initial file size (no code splitting)
- Not suitable for large production applications

## Requirements

- React + Vite project
- React Router (if using routing)
- Node.js and npm installed

## When to use this skill

Apply this configuration when:
- User wants to share a standalone HTML file
- Building demos or prototypes to run locally
- Creating portable versions of web applications
- Deploying to environments without proper server configuration
- User mentions "offline", "portable", "self-contained", or "single file"
