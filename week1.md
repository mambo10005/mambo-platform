# **Week 1 Manual — Mambo Platform Setup**

## **Goal**

Set up a clean Nx v22 monorepo with **Angular 20**, **Tailwind v4**, proper folder structure (`apps/`, `libs/`), and ready-to-use shared libraries.

---

## **1. Prepare Tools**

```powershell
# verify Node.js
node -v   # should be v24.x

# install pnpm globally
npm i -g pnpm
pnpm -v   # should be 10.24.0
```

---

## **2. Create Nx Workspace with Angular 20**

```powershell
pnpm create nx-workspace@latest mambo-platform --preset=angular-monorepo --nxCloud=skip --appName=mambo-platform-shell --packageManager=pnpm
```

**CLI selections:**

√ Which bundler would you like to use? · esbuild

√ Default stylesheet format · css

√ Do you want to enable Server-Side Rendering (SSR) and Static Site Generation (SSG/Prerendering)? · No

√ Which unit test runner would you like to use? · jest

√ Test runner to use for end to end (E2E) tests · playwright

**Ensure Angular v20 packages are installed during workspace creation** (if CLI asks, select 20). 

```powershell
npx ng version
```

Otherwise, after creation, run:

```powershell
pnpm add @angular/core@20 @angular/common@20 @angular/forms@20 `
  @angular/platform-browser@20 @angular/platform-browser-dynamic@20 `
  @angular/router@20 @angular/animations@20 `
  @angular/compiler-cli@20 @angular/cli@20 --save-exact
```

---

## **3. Standard Folder Structure**

```
mambo-platform/
│
├─ apps/
│   ├─ mambo-platform-shell/
│   ├─ mambo-health/
│   ├─ mambo-health-e2e/
│   ├─ mambo-knowledge/
│   └─ mambo-knowledge-e2e/
│
├─ libs/
│   └─ shared/
│       ├─ shared-ui/
│       ├─ shared-models/
│       ├─ shared-api/
│       ├─ shared-auth/
│       └─ shared-utils/
│
├─ node_modules/
├─ nx.json
├─ package.json
└─ pnpm-workspace.yaml
```

> ⚠ **Important:** Place all apps under `apps/` and shared libraries under `libs/shared/`.

---

## **4. Generate Angular Apps**

```powershell
# Health app
pnpm nx g @nx/angular:app --name=mambo-health --routing --style=scss --directory=apps/mambo-health

# Knowledge app
pnpm nx g @nx/angular:app --name=mambo-knowledge --routing --style=scss --directory=apps/mambo-knowledge
```

---

## **5. Generate Shared Libraries**

All shared libs go under `libs/shared/`:

```powershell
# Angular UI library
pnpm nx g @nx/angular:library --name=shared-ui --directory=libss/shared/shared-ui --style=scss

# JS/TS libraries (models, API, auth, utils)
pnpm nx g @nx/js:library --name=shared-models --directory=libss/shared/shared-models --style=scss
pnpm nx g @nx/js:library --name=shared-api --directory=libss/shared/shared-api --style=scss
pnpm nx g @nx/js:library --name=shared-auth --directory=libss/shared/shared-auth --style=scss
pnpm nx g @nx/js:library --name=shared-utils --directory=libss/shared/shared-utils --style=scss
```

---

## **6. Add Tailwind v4**

1. Install Tailwind dependencies:

```powershell
pnpm add -D tailwindcss@4 postcss autoprefixer
```

2. Create your Tailwind CSS entry file:

Create:
```powershell
apps/mambo-health/src/styles.css
```
Add
```css
@import "tailwindcss";
```

3. Ensure Angular uses this global CSS:

Open:
```
apps/mambo-health/project.json
```
Make sure:
```json
"styles": ["src/styles.css"]
```

4. Enable Tailwind/PostCSS in Nx:

Nx automatically picks up postcss.config.cjs if it exists.
Ceate it:
```
apps/mambo-health/postcss.config.cjs
```
```js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```
(Yes, Tailwind v4 still works with PostCSS if explicitly enabled.)

## **7. Optional: Angular Material**

```powershell
pnpm add @angular/material@20 @angular/cdk@20 @angular/animations@20
```

---

## **8. Serve Apps**

```powershell
pnpm nx serve mambo-platform-shell
pnpm nx serve mambo-health
pnpm nx serve mambo-knowledge
```

---

## **9. Supabase Setup (Optional Backendless)**

1. Create free Supabase account/project.
2. Add tables: `users`, `profiles`, `health_records`, `notes`, `orgs`.
3. Enable Auth (email).
4. Create Storage bucket (for uploads).
5. Add env vars in `.env` (do not commit):

```
SUPABASE_URL=https://xyz.supabase.co
SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...
```

---

## **10. GitHub Repository Setup**

Initialize Git:
```powershell
git init
git branch main -m
git add .
git commit -m "Week 1: Mambo Platform Setup - initial Nx monorepo"
```
Create GitHub repo “mambo-platform” and push
```powershell
gh repo create mambo10005/mambo-platform --public --source=. --push
```
---

✅ **Workspace is now ready**:

* Nx v22 monorepo
* Angular 20 apps
* Tailwind v4 styling
* Proper `apps/` + `libs/` structure
* Shared libraries generated

---

