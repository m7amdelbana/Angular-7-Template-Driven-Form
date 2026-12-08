# Angular Template-Driven Form

An "Add Course" form that shows Angular template-driven forms working with a REST API: sign in, load dropdown data, validate and submit.

![Angular](https://img.shields.io/badge/Angular-6.1-DD0031) ![TypeScript](https://img.shields.io/badge/TypeScript-2.9-3178C6) ![Bootstrap](https://img.shields.io/badge/Bootstrap-4-7952B3)

## What it covers

- Template-driven form with validation
- Three dropdowns (instructor, language, category) filled from the API
- `HttpClient` service with typed responses
- Sending an `x-auth-token` header on authenticated requests
- Keeping the token in `localStorage` through a small manager class

## Getting started

```bash
git clone https://github.com/m7amdelbana/Angular-7-Template-Driven-Form.git
cd Angular-7-Template-Driven-Form
npm ci --legacy-peer-deps
npm start
```

Open <http://localhost:4200>.

The project uses Angular CLI 6. On Node.js 17 or later, set this first:

```bash
export NODE_OPTIONS=--openssl-legacy-provider
```

## Connect your API

The sample does not include a backend.

1. Set `BASE_URL` in `src/api/data.service.ts` to your server.
2. Set `demoUser` in `src/environments/environment.ts` to a test account. Do not commit real credentials.

| Method | Path | Used for |
| --- | --- | --- |
| `POST` | `users/login` | Sign in (returns `x-auth-token`) |
| `GET` | `users/me` | Current account |
| `GET` | `instructors`, `languages`, `categories` | Dropdown data |
| `POST` | `courses/add` | Submit the form |

## Project structure

```text
src/api/             DataService with all API calls
src/app/add-course/  Form component
src/managers/        Token and user storage
src/models/          Request and response models
```

## Security note

The Angular 6 toolchain is no longer supported and has known vulnerabilities in its dependencies. Use this project to learn from, and start new apps on a current Angular version. `localStorage` is readable by any script on the page, so prefer `HttpOnly` cookies for real sessions.

> Written in 2019 as a learning sample. Some APIs and dependencies have newer versions today.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
