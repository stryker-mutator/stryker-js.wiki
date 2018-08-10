This page contains configuration examples for different Stryker configurations

## Angular CLI
This documentation has been moved to the stryker-handbook: https://github.com/stryker-mutator/stryker-handbook

## React

### stryker.conf.js

```js
module.exports = function (config) {
    config.set({
    testRunner: 'jest',
    mutator: 'javascript',
    reporter: ['html', 'progress', 'clear-text'],
    coverageAnalysis: 'off',
    mutate: ['src/**/*.js', '!src/**/*@(.test|.spec|Spec).js'],
    maxConcurrentTestRunners: 4,
    jest: {
      project: 'react'
    }
  });
}
```

### package.json

```json
{
  "devDependencies": {
    "stryker": "*",
    "stryker-api": "*",
    "stryker-jest-runner": "*",
    "stryker-html-reporter": "*",
    "jest": ">23.0.0"
  }
}
```

