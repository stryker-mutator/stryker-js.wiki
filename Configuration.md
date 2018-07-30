This page contains configuration examples for different Stryker configurations

## Angular CLI

### stryker.conf.js

```js
module.exports = function (config) {
  config.set({
    mutate: [
      'src/**/*.ts',
      '!src/**/*.spec.ts',
      '!src/test.ts',
      '!src/environments/*.ts'
    ],
    testRunner: 'karma',
    mutator: 'typescript',
    karma: {
      configFile: 'src/karma.conf.js',
      project: 'angular-cli',
      config: {
        browsers: ['ChromeHeadless']
      }
    },
    reporter: ['html', 'progress', 'clear-text'],
    coverageAnalysis: 'off',
    maxConcurrentTestRunners: 4
  });
};
```

### package.json

```json
{
  "devDependencies": {
    "stryker": "*",
    "stryker-api": "*",
    "stryker-typescript": "*",
    "stryker-karma-runner": "*",
    "@angular/cli": ">6.1.0-rc.0"
  }
}
```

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

