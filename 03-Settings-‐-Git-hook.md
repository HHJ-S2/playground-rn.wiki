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
  "prepare": "husky install",
  "format": "prettier --cache --write ."
}
```

format 을 추가하면 이미 검사한 lint, prettier 는 캐싱처리된다.

<br/>

**.husky/pre-commit 파일 수정**

```shell
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

yarn lint-staged
```

