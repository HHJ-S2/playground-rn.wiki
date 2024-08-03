# Prettier

## Install

```bash
$ yarn add --dev prettier
```

```jsx
// prettierrc.js

module.exports = {
  bracketSpacing: true,
  bracketSameLine: false,
  singleQuote: true,
  trailingComma: 'all',
  arrowParens: 'avoid',
  printWidth: 120,
}
```

```jsx
// pacage.json

{
  "scripts": {
    "format": "prettier --write '{**/*,*}.{js,ts,jsx,tsx}'"
  }
}
```