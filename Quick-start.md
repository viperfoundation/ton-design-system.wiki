# Use CLI

Don't Trust, Verify

## Copy Patterns

1. Init CLI

```sh
npx @designervoid/ton-design-system@5.0.2 cli --github
```

```sh
npx @designervoid/ton-design-system@5.0.2 cli --github
Repository cloned successfully.
What do you want to copy?
> project
  component
```

2. Choose pattern

```
Select the project to copy:
  README.md
  patterns-react
> patterns-vanjs
  raw-framework
```

3. Enter new project name (instead of `patterns-vanjs`)

```sh
Enter your project name: copied-patterns-vanjs
```

4. Enter `copied-patterns-vanjs`

```sh
cd copied-patterns-vanjs
```

(next steps valid if you are using Tailwind V3)  

5. Install `@designervoid/ton-design-system`

```sh
pnpm add @designervoid/ton-design-system@5.0.2
```

6. Edit `tailwind.config.js`

```js
const { tdsTheme } = require("../../package/index");
```

Change to 

```js
const { tdsTheme } = require("@designervoid/ton-design-system");
```

## Copy Components

```sh
npx @designervoid/ton-design-system@5.0.2 cli --github
```

## Init Tailwind (currently supporting Tailwind V3, will be updated to Tailwind V4)

```sh
npx @designervoid/ton-design-system@5.0.2 cli --tailwind
```

## Init TDS (currently supporting Tailwind V3, will be updated to Tailwind V4)

```sh
npx @designervoid/ton-design-system@5.0.2 cli --tondesignsystem
```