# Prettier

## 설치

```bash
$ yarn add --dev prettier
```

## 설정

#### prettierrc.js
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

#### pacage.json
```js
{
  "scripts": {
    "format": "prettier --write '{**/*,*}.{js,ts,jsx,tsx}'"
  }
}
```

<br/>

# ESlint

## 설치

```shell
$ yarn add --dev eslint

$ ./node_modules/.bin/eslint --init
```
<img width="762" alt="스크린샷 2024-07-28 오후 9 11 39" src="https://github.com/user-attachments/assets/11add115-4083-47dd-9473-bf1d89ed7baf">

init 커맨드 입력 후 객관식 프롬프트가 나오면 위와 같이 선택한다.

## Airbnb

```bash
# Check peerDependencies
$ npm info "eslint-config-airbnb@latest" peerDependencies
$ npm info "eslint-config-airbnb-typescript@latest" peerDependencies

# Install all dependencies
npx install-peerdeps --dev eslint-config-airbnb
npx install-peerdeps --dev eslint-config-airbnb-typescript

# It seems as if you are using Yarn. Would you like to use Yarn for the installation? (y/n)
# 위 질문에서 yarn 을 사용하고 있다면 y를 입력
```

```bash
$ yarn add --dev eslint-plugin-prettier eslint-config-prettier babel-plugin-module-resolver eslint-import-resolver-babel-module
```

#### .eslintrc.js

