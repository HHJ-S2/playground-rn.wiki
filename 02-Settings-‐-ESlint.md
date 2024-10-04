# ESlint

```shell
$ yarn add --dev eslint
```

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

```shell
$ yarn add --dev eslint-plugin-prettier eslint-config-prettier babel-plugin-module-resolver eslint-import-resolver-babel-module
```

<br/>

**.eslintrc.js 파일 수정**
```js
module.exports = {
  env: {
    browser: true,
    es2021: true,
    node: true,
  },
  extends: [
    'plugin:react/recommended',
    'plugin:@typescript-eslint/recommended',
    'plugin:@typescript-eslint/recommended-requiring-type-checking',
    'airbnb',
    'airbnb-typescript',
    'airbnb/hooks',
    'plugin:prettier/recommended',
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: './tsconfig.json',
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 12,
    sourceType: 'module',
  },
  plugins: ['react', '@typescript-eslint', 'prettier'],
  ignorePatterns: ['__tests__/**', 'jest.config.js', 'babel.config.js', 'metro.config.js', 'prettierrc.js'],
  rules: {
    'prettier/prettier': ['error', { endOfLine: 'auto' }],
    'max-len': ['warn', { code: 120 }],
    '@typescript-eslint/no-use-before-define': ['error', { functions: true, classes: true, variables: false }],
    'react/require-default-props': 'off',
    'react/jsx-curly-brace-presence': 'off',
    '@typescript-eslint/no-throw-literal': 'off',
    'react/prop-types': 'off',
    'react/jsx-props-no-spreading': 'off',
    '@typescript-eslint/no-misused-promises': 'off',
    'import/prefer-default-export': 'off',
    'no-shadow': 'off',
    'import/order': [
      'error',
      {
        pathGroups: [
          { pattern: 'react*', group: 'builtin', position: 'before' },
          { pattern: '@src/**', group: 'external', position: 'after' },
        ],
        pathGroupsExcludedImportTypes: ['builtin'],
        alphabetize: { order: 'asc' },
      },
    ],
  },
  settings: {
    react: {
      version: 'detect',
    },
    'import/resolver': {
      'babel-module': {},
    },
  },
};
```

<br/>

**tsconfig.json 파일 수정**

```json
{
  "extends": "@tsconfig/react-native/tsconfig.json",
  "compilerOptions": {
    "baseUrl": "./"
  },
  "paths": {
    "@src/*": ["src/*"]
  },
  "include": ["__tests__", "src", ".eslintrc.js", "index.js"],
  "exclude": ["node_modules", "jest.config.js"]
}
```

<br/>

**babel.config.js 파일 수정**

```js
module.exports = {
  presets: ['module:metro-react-native-babel-preset'],
  plugins: [
    [
      'module-resolver',
      {
        root: ['.'],
        alias: { '@src': './src' },
      },
    ],
  ],
};
```

<br/>

**package.json yarn 커맨드 추가**

```json
{
  "scripts": {
    "lint": "eslint --fix '{**/*,*}.{js,ts,jsx,tsx}'"
  }
}
```