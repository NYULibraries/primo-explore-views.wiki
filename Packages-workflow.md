In order to establish a good workflow for building NPM packages for primo explore, we recommend building the following workflow for building testable and publicly published packages.

# Initial setup

## Initialize package.json
run `npm init` in your terminal and follow the prompts for initial setup. This generates the initial npm package

1. Specify a distribution directory that your source code will be transpiled to (e.g. "./dist/index.js").

  #### package.json
  ```json
  {
    "name": "primo-explore-my-module",
    "version": "1.0.0",
    "description": "A cool module for primo NUI",
    "main": "./dist/index.js",
    "scripts": {
      "test": "echo \"Error: no test specified\" && exit 1"
    },
    "author": "University Library",
    "license": "MIT"
  }
  ```

## Create the basic file structure.

```
.
├── .gitignore
├── README.md
├── dist
├── package.json
└── src
    ├── index.js
    └─── myModule.module.js
```

#### index.js
```js
require('./js/myModule.module.js');
module.exports = 'myModule';
```
#### myModule.module.js
```js
angular.module('myModule', [])
```

#### .gitignore
```
node_modules/
dist/
```

## Build script (with babel)

In order to transpile your code, with babel, to your distribution folder, you must add the necessary build scripts:

1. Install babel dependencies.

  ```bash
  yarn add babel-core babel-cli babel-preset-es2015 --dev
  ```

2. Add build scripts to package.json

  #### package.json
  ```json
  {
    "scripts": {
      "build": "yarn babel src --out-dir dist --ignore *.spec.js"
    }
  }

  ```

3. Add a .babelrc configuration file to the root of your project. This is the configuration file used to configure babel.

  #### .babelrc
  ```json
  {
    "presets": ["es2015"],
    "plugins": []
  }
  ```

# Karma Unit Tests

## Basic testing

Add a spec/test directory inside of `src/`. Add appropriate spec.js files to this directory. Create karma.conf.js file.

```
.
├── README.md
├── dist
├── karma.conf.js
├── package.json
└── src
    ├── index.js
    ├── myModule.module.js
    └── spec
        └── myModule.controller.spec.js
```

Install requirements for testing with PhantomJS.

```bash
yarn add karma jasmine-core --dev

yarn add karma-phantomjs-launcher karma-spec-reporter --dev

yarn add angular angular-mocks --dev
```

And add test scripts to package.json

```json
{
  "scripts": {
    "test": "karma start --single-run"
  }
}
```
#### karma.conf.js
```js
module.exports = function(config) {
  config.set({
    frameworks: ['jasmine'],
    reporters: ['spec'],
    browsers: ['PhantomJS'],
    basePath: 'src/',
    files: [
      '../node_modules/angular/angular.js',
      '../node_modules/angular-mocks/angular-mocks.js',
      'js/**/*.js',
      'spec/**/*.js',
    ]
  });
};

```

## Testing with babel

```bash
yarn add karma-babel-preprocessor --dev
```

Note: [ES6 Babel polyfills](https://github.com/babel/karma-babel-preprocessor#polyfill) can be used to ensure PhantomJS compatibility.

```bash
yarn add @babel/polyfill --dev
```

#### karma.conf.js
```js
module.exports = function(config) {
  config.set({
    frameworks: ['jasmine'],
    reporters: ['spec'],
    browsers: ['PhantomJS'],
    basePath: 'src/',
    files: [
      '../node_modules/angular/angular.js',
      '../node_modules/angular-mocks/angular-mocks.js',
      // ** required if using polyfills
      '../node_modules/@babel/polyfill/dist/polyfill.js',
      'js/**/*.js',
      'spec/**/*.js',
    ],
    preprocessors: {
      'js/**/*.js': ['babel'],
      'spec/**/*.spec.js': ['babel'],
    },
  });
};

```

## JSON fixtures

More info: [karma-json-fixtures-preprocessor](https://www.npmjs.com/package/karma-json-fixtures-preprocessor)

```bash
yarn add karma-json-fixtures-preprocessor --dev
```

```js
// karma.conf.js
module.exports = function(config) {
  config.set({
    //...
    files: [
      'spec/fixtures/**/*.json', // NOTE: make sure to place BEFORE tests.
      //..
    ],
    preprocessors: {
      //..
      'spec/fixtures/**/*.json': ['json_fixtures'],
    },
    jsonFixturesPreprocessor: {
      stripPrefix: "spec/fixtures/" // if placing JSON files in this directory, makes it easier to grab from __fixtures__ object.
    },
  });
};

//myModule.module.spec.js
const myFixture = __fixtures__["myFixture"];

//...
it('should match fixture', () => {
  expect(myValue).toEqual(myFixture);
})
```

## Webpack, Istanbul, and Coveralls

[karma-webpack](https://github.com/webpack-contrib/karma-webpack) allows for the modularization of your module's code, while still working with your tests.
##### Example


```js
angular.module('myModule', [])
  //...
  .controller(['myService', '$http', function(myService, $http) {
    // long function here
  }])
```
becomes...
```js
// myModule.module.js
import myController from './controllers/myController.js';

angular.module('myModule', [])
  //...
  .controller(['myService', '$http', myController])

// controllers/myController.js
export default function(myService, $http) {
  //...
}
```

To have this play nicely with coverage reports and coveralls, including sourcemaps for debugging, be sure to follow the following configuration very carefully:

```bash
# karma requirements
yarn add karma-coveralls karma-coverage karma-webpack karma-sourcemap-loader --dev

# webpack & istanbul requirements
yarn add babel-loader webpack babel-plugin-istanbul --dev
```

#### karma.conf.js
```js
module.exports = function(config) {
  config.set({
    frameworks: ['jasmine'],
    reporters: ['spec', 'coverage', 'coveralls'],
    browsers: ['PhantomJS'],
    basePath: 'src/',
    files: [
      'spec/fixtures/**/*.json',
      '../node_modules/angular/angular.js',
      '../node_modules/angular-mocks/angular-mocks.js',
      '../node_modules/@babel/polyfill/dist/polyfill.js',
      'js/**/*.js',
      'spec/**/*.js',
    ],
    preprocessors: {
      // NOTE: do NOT add coverage to preprocessors.
      // If not using webpack, then you must add coverage back to the preprocessors list.
      'js/**/*.js': ['webpack', 'sourcemap'],
      'spec/**/*.spec.js': ['babel', 'sourcemap'],
      'spec/fixtures/**/*.json': ['json_fixtures'],
    },
    jsonFixturesPreprocessor: {
      stripPrefix: "spec/fixtures/"
    },
    // necessary setting for coveralls
    coverageReporter: {
      type: 'lcov',
      dir: 'coverage/'
    },
    webpack: {
      mode: 'development',
      module: {
        rules: [
          {
            loader: 'babel-loader'
          }
        ]
      },
      devtool: 'inline-source-map'
    }
  });
};
```

#### .babelrc
```json
{
  "presets": ["es2015"],
  "plugins": ["istanbul"],
  "sourceMaps": "both"
}
```

# Travis-CI
#### .travis.yml
```yml
language: node_js
node_js:
  - "node"
  - "6.9.2"
cache: yarn

matrix:
  fast_finish: true
  include:
    - node_js: "node"
    - node_js: "6.9.2"
  allow_failures: # Necessary for webpack compatibility. Webpack 4.5 requires node version >= 6.11.
    - node_js: "6.9.2"

```

# Publishing

#### .npmignore
```
src/
.eslintrc
.babelrc
.travis.yml
karma.conf.js
```

Note: a 'prepare' if using a transpilation-based workflow, a `prepare` script is required so NPM knows to build before publishing
#### package.json (example with CSS compiling)
```json
{
  "scripts": {
    "copy-css": "cp -r src/css/ dist/css/",
    "babelify": "yarn babel src --out-dir dist --ignore *.spec.js,coverage",
    "build": "yarn babelify; yarn copy-css",
    "build:watch": "yarn build --watch",
    "prepare": "BABEL_ENV=production yarn build"
  },
}
```
Using the 'env' key in `.babelrc` avoids coveralls/istanbul babel transpilation from affecting the published module, since this is unnecessary.

#### .babelrc
```json
{
  "presets": [
    "es2015"
  ],
  "plugins": [
    "my-production-or-dev-plugin"
  ],
  "env": {
    "development": {
      "plugins": [
        "my-dev-plugin",
        "istanbul"
      ],
    }
  },
  "sourceMaps": "both"
}

```

To [publish](https://docs.npmjs.com/cli/publish):

```bash
npm publish
```

To [upgrade version](https://docs.npmjs.com/cli/version) (with git commit):
```bash
npm version patch
```
