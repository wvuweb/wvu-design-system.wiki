The process to get Browser Sync working with Gulp v4 follows the same steps as outlined in the [Gulp v3 Guide](https://github.com/wvuweb/wvu-design-system/wiki/How-to-add-Browser-Sync-to-Gulp-in-the-WVU-Design-System). The only difference is we've moved the file paths to an object called `files`.

To get this working, follow the instructions from the [Gulp v3 guide](https://github.com/wvuweb/wvu-design-system/wiki/How-to-add-Browser-Sync-to-Gulp-in-the-WVU-Design-System). In step 6, instead of referencing the file paths from the `move-js-files` task, make sure the javascript paths are identical in `files.jsDevDependenciesSrc`.

This file will compile your Sass and use Browser Sync to reload HTML, CSS (Sass), JS, and YAML. It also has a task to move some JS files from the `node_modules` folder to your `javascripts` folder after running `npm ci`/`npm install`.

## `gulpfile.js` for Gulp v4+

```js
'use strict';

// Initialize modules
// Importing specific gulp API functions lets us write
// them below as series() instead of gulp.series().
var { src, dest, watch, series } = require('gulp');
var sass = require('gulp-sass');
var rename = require('gulp-rename');
var browserSync = require('browser-sync').create();

// File paths
var files = {
  scssSrc: ['./scss/*.scss', '!./scss/_*.scss'],
  scssDest: './stylesheets',
  jsDevDependenciesBase: './node_modules',
  jsDevDependenciesSrc: [
    './node_modules/twitter-fetcher/js/twitterFetcher_min.js',
    './node_modules/fontfaceobserver/fontfaceobserver.js',
    './node_modules/magnific-popup/dist/jquery.magnific-popup.min.js',
    './node_modules/responsive-nav/client/dist/responsive-nav.js'
  ],
  jsDevDependenciesDest: './javascripts/vendor',
  htmlWatchPath: 'views/**/*.html',
  jsWatchPath: 'javascripts/**/*.js',
  scssWatchPath: './scss/**/*.scss',
  yamlWatchPath: '**/*.yml'
};

// This task moves JS files from our `node_modules` folder to the
// root `javascripts/vendor` folder.
// It runs automatically after `npm install/ci` or can be run via
// `npm run postinstall` OR `gulp moveJsFiles`.
function moveJsFiles () {
  return src(files.jsDevDependenciesSrc, { base: files.jsDevDependenciesBase })
    .pipe(rename(function (file) {
    // this removes the last parent directory of the relative file path
      if (file.dirname.split('/').length > 1) {
        file.dirname = file.dirname.split('/')[0];
      }
    }))
    .pipe(dest(files.jsDevDependenciesDest));
}

// Sass Task
// Compile our Sass from the root `./scss` directory
// and auto-inject new styles into the page via Browser Sync.
function sassTask () {
  return src(files.scssSrc)
    .pipe(sass({ outputStyle: 'compressed' }).on('error', sass.logError))
    .pipe(dest(files.scssDest))
    .pipe(browserSync.stream());
}

// Watch Task
// Watches our Sass for changes & live reloads everything
// via Browser Sync.
function watchTask () {
  browserSync.init({
    proxy: 'localhost:2000',
    open: false
  });
  watch(files.scssWatchPath, series(sassTask));
  watch(files.htmlWatchPath).on('change', browserSync.reload);
  watch(files.jsWatchPath).on('change', browserSync.reload);
  watch(files.yamlWatchPath).on('change', browserSync.reload);
}

// Exports:
exports.moveJsFiles = moveJsFiles;
exports.default = series(watchTask);
```