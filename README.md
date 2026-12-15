# tmpl-javascript-pnpm-angular

KubeRocketCI template for a single-page web app built with Angular 21 (standalone components) and TypeScript, served by nginx.

## Stack

| Component       | Version                                            |
| --------------- | -------------------------------------------------- |
| Node.js (build) | 24 LTS                                             |
| Angular         | 21                                                 |
| TypeScript      | 5.9                                                |
| Builder         | `@angular/build` (esbuild)                         |
| Package manager | pnpm 11                                            |
| Tests           | Vitest with the Analog plugin, V8 coverage         |
| Lint            | angular-eslint, Prettier                           |
| Runtime image   | `nginxinc/nginx-unprivileged:1.31-alpine3.23-slim` |

## Scripts

```bash
pnpm install --frozen-lockfile                  # install dependencies
pnpm start               # dev server on http://localhost:4200
pnpm run build           # production build to dist/my-app/browser/
pnpm run type-check      # tsc for app and specs
pnpm run lint            # ESLint
pnpm run format:check    # Prettier
pnpm test                # run the tests once
pnpm run test:coverage   # tests with coverage
```

## Docker

The Dockerfile copies the built `dist/my-app/browser/`, so build first. nginx listens on port 8080.

```bash
pnpm install --frozen-lockfile && pnpm run build
docker build -t tmpl-javascript-pnpm-angular .
docker run --rm -p 8080:8080 tmpl-javascript-pnpm-angular
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
