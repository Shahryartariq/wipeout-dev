# Wipeout

Windows app that deletes folders Windows won't let you delete, and shows which program is holding them. Live: https://getwipeout.vercel.app

## Stack

Electron, plain JavaScript (no TypeScript, no bundler), a native helper built by `npm run build:helper`. The landing site is static HTML in `site/`.

Package manager: npm. Node.js: >=20 (see `package.json`).

## Commands

- `npm start`: start the app
- `npm run lint`: lint
- `npm test`: unit tests
- `npm run e2e`: browser tests (Playwright)

Other scripts are in `package.json`.

## Rules

- Never commit to `main`. Work on a branch and open a pull request.
- Before opening a pull request, run `npm run lint` and `npm test`. CI runs on every pull request.
- Write commit messages and pull request titles as one plain sentence that says what changed.
- Never commit secrets or `.env` files.
- This app deletes files for real. Tests must only touch temporary folders they create themselves. Never point a test or a manual run at a real project folder.
- Windows only. `npm run test:windows` and `npm run e2e` need Windows.
- `npm run release` publishes a release: do not run it unless asked. Use `npm run dist` for a local build.
- Add user-visible changes to `CHANGELOG.md`.
- When behaviour or setup changes, update `README.md` in the same pull request.
