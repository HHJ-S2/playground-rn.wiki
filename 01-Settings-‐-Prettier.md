# Prettier

```bash
$ yarn add --dev prettier
```

<br/>

prettierrc.js 파일 수정
```js
module.exports = {
  bracketSpacing: true,
  bracketSameLine: false,
  singleQuote: true,
  trailingComma: 'all',
  arrowParens: 'avoid',
  printWidth: 120,
}
```

<br/>

pacage.json 파일 수정
```js
{
  "scripts": {
    "format": "prettier --write '{**/*,*}.{js,ts,jsx,tsx}'"
  }
}
```
