# Husky

**husky**
```shell
$ npx husky-init && yarn
```

**lint-staged**
```shell
$ yarn add --dev lint-staged
```

linter가 스테이징 상태의 파일에만 적용될 수 있도록 한다.

<br/>

**package.json 파일 수정**

```json
"scripts": {
  "lint": "eslint --fix '{**/*,*}.{js,ts,jsx,tsx}'",
  "format": "prettier --write '{**/*,*}.{js,ts,jsx,tsx}'",
  "prepare": "husky install"
},
"lint-staged": {
  "{**/*,*}.{js,ts,jsx,tsx}": [
    "yarn format",
    "yarn lint"
  ]
},
```

<br/>

**.husky/pre-commit 파일 수정**

```shell
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

yarn lint-staged
```

