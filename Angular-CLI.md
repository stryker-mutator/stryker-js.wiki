## stryker.conf.js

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

## Package.json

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