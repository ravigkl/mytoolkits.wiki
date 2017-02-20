# Requirements for the Front End Testing of Angularjs

## Unit Testing - aka Functional Testing
* Karma - npm install -g karma karma-cli
* Jasmine - npm install -g jasmine-core
* Create Test Folder and each file name should end with .spec.js
* test/spec/*.spec.js
* Initialize the karma.conf.js file for the execution from command line
* karma init test\config\karma.conf.js

## E2E Testing aka Integration Testing
* Protractor - npm install -g protractor
* Selenium binaries install - webdriver-manager update
* Install http-server - npm install -g http-server
* Run Selenium server - webdriver-manager start
* Run http-server - http-server -p 8000
* Run Protractor - protractor test\config\protractor.conf.js  -- create a protractor.conf.js file
## Sample - protractor.conf.js file
var path = require('path');

exports.config = {
  
  // The address of a running selenium server.
  seleniumAddress: 'http://localhost:4444/wd/hub',

  // Spec patterns are relative to the configuration file location passed
  // to proractor (in this example conf.js).
  // They may include glob patterns.
  specs: [
    '../e2e/**/*.e2e.js'
  ],

  baseUrl: 'http://127.0.0.1:8000',

  // Options to be passed to Jasmine-node.
  jasmineNodeOpts: {
    showColors: true, // Use colors in the command line report.
  }
}

***

## Sample karma.conf.js file
// Karma configuration
// Generated on Mon Nov 03 2014 21:56:06 GMT+0100 (CET)

module.exports = function(config) {
  config.set({

    // base path that will be used to resolve all patterns (eg. files, exclude)
    basePath: '../..',


    // frameworks to use
    // available frameworks: https://npmjs.org/browse/keyword/karma-adapter
    frameworks: ['jasmine'],


    // list of files / patterns to load in the browser
    files: [
      'bower_components/angular/angular.js',
      'bower_components/angular-mocks/angular-mocks.js',
      'bower_components/d3/d3.js',
      'src/**/*.js',
      'test/spec/**/*.spec.js'
    ],


    // list of files to exclude
    exclude: [
    ],


    // preprocess matching files before serving them to the browser
    // available preprocessors: https://npmjs.org/browse/keyword/karma-preprocessor
    preprocessors: {
    },


    // test results reporter to use
    // possible values: 'dots', 'progress'
    // available reporters: https://npmjs.org/browse/keyword/karma-reporter
    reporters: ['progress'],


    // web server port
    port: 9876,


    // enable / disable colors in the output (reporters and logs)
    colors: true,


    // level of logging
    // possible values: config.LOG_DISABLE || config.LOG_ERROR || config.LOG_WARN || config.LOG_INFO || config.LOG_DEBUG
    logLevel: config.LOG_INFO,


    // enable / disable watching file and executing tests whenever any file changes
    autoWatch: true,


    // start these browsers
    // available browser launchers: https://npmjs.org/browse/keyword/karma-launcher
    browsers: ['Chrome'],


    // Continuous Integration mode
    // if true, Karma captures browsers, runs the tests and exits
    singleRun: false
  });
};

***


