# `npx expo install <pkg> -- -D` saves to dependencies with npm

A blank app from `npx create-expo-app@latest --template blank` (SDK 58, npm). Nothing else changed.

```sh
npm install
npx expo install typescript -- -D
```

Expected: `typescript` in `devDependencies`.
Actual: `typescript` in `dependencies`. The CLI prints `> npm install -D` without the package name.

The same happens with `-- --save-dev`. `npx expo install --dev typescript` works.
