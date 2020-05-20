## Week 1
### Monday
#### Kickoff
- meeting with the client
- research Tenserflow
- meeting with others from case
- setup Github repo
- debrief
- Discuss code conventions
- gave feedback to boilerplate

### Tuesday
- created user scenario
- added gulp and sass template
- restructured routing
- discussed feedback from the client (regarding the debrief)

### Wednesday
> **Task of the day** - Create a basic scanner component that, for now, only accesses to camera or webcam.

#### Compiling JS using gulpfile.js
I've added additional functionality to the gulp file. It usually would only compile sass, but it can also compile and watch js files now. This needed some extra research, because compiling and minifying js is more complicated than css.

#### Clean up gulp file
I first cleaned up the gulp file a bit using the `gulp-load-plugins` nom package. This package contains all gulp packages that are present in the `package.json` file. This means I no longer had to import all packages separately. I could just import this package instead. 

```
import gulpLoadPlugins from 'gulp-load-plugins'
const plugins = gulpLoadPlugins()
```

I can just use `plugins.cleanCss()` to minify the CSS file without importing the gulp package separately.

#### Add a JS compiler

I wrote a new task that compiles the JS. This contains several steps. I first have to concatenate all js files in the dev-assets folder and save it as main.js. That file will then be transpiled using babel to es5. with uglify the js file gets minified and lastly it is saved in a dist folder in the static directory.
```
gulp.task('compile-js', function(done) {
	gulp.src('dev-assets/js/**/*.js')
		.pipe(plugins.plumber())
		.pipe(plugins.concat('main.js'))
		.pipe(plugins.babel({
			presets: ['@babel/env']
		}))
	   	.pipe(plugins.uglify())
		.pipe(gulp.dest('static/dist'))
		   
	done()
})
```

Now that I have a JS compiler I can actually write JS for my scanner component. 

#### Implement a camera stream
<img width="1440" alt="Screenshot 2020-05-20 at 13 34 42" src="https://user-images.githubusercontent.com/33430653/82441913-fee2ad00-9a9e-11ea-8d64-46368375ec80.png">
