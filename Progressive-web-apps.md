## using sas and building with Gulp

When we started to work on our own codebase we agreed that we would be using sass, sass requires you to build your css into a minified style as it is written in a different manner than CSS and needs to be compiled as such.

We also built in Gzip compression which compresses files with a single rule in our server file: `.use(compression())`

We each had our own css files corresponding to the pages we worked on, these files would be compressed and checked for changes in our gulpfile.js script

```javascript
gulp.task('sass', () => {
    return gulp.src('./src/sass/styles.scss')
        .pipe(sass().on('error', sass.logError))
        .pipe(cleanCSS())
        .pipe(gulp.dest('./public/dist'))
        .pipe(browserSync.reload({
            stream: true
        }));
});

gulp.task('watch', () => {
    browserSync.init({
        proxy: `localhost:${port}`
    });
    // Watchers
    gulp.watch('./src/sass/**/*.scss', gulp.series('sass'));
    gulp.watch('./views/**/*.hbs', browserSync.reload);
});
```