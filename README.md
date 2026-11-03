# Next Firebase Authentication

An unfinished authentication UI exercise built with Next.js, React and TypeScript.

## About The Project

The application provides placeholder pages for sign in, sign up, forgotten password, account and administration under `src/app/`. There is no Firebase dependency, working sign-in form, authentication backend, or protected account/admin route in the current source.

## Built With

- Next.js 15 / React 18
- TypeScript

## Getting Started

### Prerequisites

- Node.js 26 LTS

### Installation

- Install the dependencies with `npm ci`.
- Start the development server with `npm run dev` and open [http://localhost:3000](http://localhost:3000).
- Build for production with `npm run build`, then serve with `npm start`.

## License

No license file is present in this repository.

## Contact

Dylan J. Gerrits - [GitHub](https://github.com/Dyrits)

## Dependency verification

The November 3, 2026 refresh uses Next.js and eslint-config-next 15.5.29, retaining React 18. The PostCSS override resolves the old exact transitive version to a patched 8.5 release. Fresh `npm ci`, `npm run build`, `npm run lint`, and browser checks of all six placeholder routes passed on Node.js 26. The existing duplicated landing navigation and placeholder page contents are unchanged.

Local npm audit changed from 15 package findings (1 critical, 11 high, 3 moderate; 76 distinct advisory IDs) to 18 moderate package findings (1 distinct minimatch advisory ID). Critical/high findings were removed and no advisory IDs were added, but this is not a clean audit. Package counts can rise when one advisory propagates through more dependency paths. No Firebase flow, real account, or deployed environment was tested; no deployment was performed.
