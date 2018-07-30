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
    "stryker-typescript": "*",\
  }
}
```