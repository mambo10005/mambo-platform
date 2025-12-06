# Mambo Platform

Mambo Platform is a centralized Nx monorepo for managing multiple Angular projects related to **personal health management**, **knowledge management**, **risk management**, and more. The platform uses Angular 20, Nx v22, and Tailwind CSS v4 for frontend development. Shared libraries are used to promote reusability and maintainability across apps.

---

## Table of Contents

- [Folder Structure](#folder-structure)  
- [Tech Stack](#tech-stack)  
- [Getting Started](#getting-started)  
- [Available Apps & Libraries](#available-apps--libraries)  
- [Running the Platform](#running-the-platform)  
- [Adding New Apps/Libraries](#adding-new-appslibraries)  
- [Environment Variables](#environment-variables)  
- [Contributing](#contributing)  

---

## Folder Structure

```

mambo-platform/
├── apps/
│   ├── mambo-platform-shell/      # Root shell app (Angular)
│   ├── mambo-health/              # Health management app
│   └── mambo-knowledge/           # Knowledge management app
├── libs/
│   └── shared/                    # Shared libraries
│       ├── shared-ui/             # Reusable Angular UI components
│       ├── shared-api/            # API helper functions / services
│       ├── shared-auth/           # Authentication utilities
│       ├── shared-models/         # TypeScript interfaces and types
│       └── shared-utils/          # Utility functions
├── node_modules/
├── package.json
├── pnpm-workspace.yaml
├── nx.json
└── tsconfig.base.json

````

---

## Tech Stack

- **Frontend:** Angular 20, Tailwind CSS v4, Angular Material (optional)  
- **Monorepo & Build:** Nx v22, pnpm 10  
- **Testing:** Jest (unit tests), Playwright (E2E)  
- **Backend:** Supabase (DB + Auth + Storage)  
- **Version Control:** GitHub  

---

## Getting Started

### Prerequisites

- Node.js v24.x  
- pnpm v10.x  
- Git

### Install Dependencies

```bash
pnpm install
````

### Serve Apps

```bash
# Serve Health app
pnpm nx serve mambo-health

# Serve Knowledge app
pnpm nx serve mambo-knowledge

# Serve Root Shell app
pnpm nx serve mambo-platform-shell
```

### Build Apps

```bash
pnpm nx build mambo-health
pnpm nx build mambo-knowledge
pnpm nx build mambo-platform-shell
```

---

## Available Apps & Libraries

### Apps

| App Name               | Description                       |
| ---------------------- | --------------------------------- |
| `mambo-platform-shell` | Main shell app for navigation     |
| `mambo-health`         | Personal health management app    |
| `mambo-knowledge`      | Personal knowledge management app |

### Libraries

| Library Name    | Description                      |
| --------------- | -------------------------------- |
| `shared-ui`     | Angular UI components            |
| `shared-api`    | API helper functions             |
| `shared-auth`   | Authentication utilities         |
| `shared-models` | TypeScript interfaces and models |
| `shared-utils`  | Generic utility functions        |

---

## Adding New Apps / Libraries

### Angular App

```bash
pnpm nx g @nx/angular:app my-new-app --routing --style=scss
```

### Angular Library

```bash
pnpm nx g @nx/angular:library --name=my-lib --directory=shared --style=scss
```

### JS / TS Library

```bash
pnpm nx g @nx/js:library --name=my-lib --directory=shared --bundler=tsc --linter=eslint --unit-test-runner=jest
```

---

## Environment Variables

Create a `.env` file in the root (do **not commit** this file):

```
SUPABASE_URL=https://xyz.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

Add the same values as GitHub Actions secrets for CI/CD.

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add new feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## References

* [Nx Documentation](https://nx.dev)
* [Angular Update Guide](https://update.angular.io)
* [Tailwind CSS Documentation](https://tailwindcss.com/docs)
* [Supabase Documentation](https://supabase.com/docs)
