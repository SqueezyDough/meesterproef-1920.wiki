# Sprint 1
## Sprint goal
> Create a basic OCR app that scans an image and tries to find the RVG code from the API. Use caching to save the API data to increase performance.

## Monday
### Kickoff
Today is the Kickoff of this course. The next 5 weeks Damian and I will create a new app for De voorhoede. We've been given this [case description](https://drive.google.com/file/d/1zm39lyWahC2_yAbnXlOGuLhrachnW9S4/view) (Dutch).

In short
> We'll create a medicine scanner which can recognise registration numbers / names from the packaging using Optical Character Recognition (OCR) and Machine Learning (ML).

### Meeting with the client
We've had a meeting with the client to introduce ourselfs and the case was presented to us. We've had the chance to ask the client some questions. This meeting gave us some valuable insights:

#### The app
They want this app for a client. They've already built a similar app, but that app scans the bar code which gives false-positives. They want to explore if a solution using the registration number and Machine learning works better. The app should work for everyone, even if no webcam is available. They also mentioned that the web app is purely conceptual. The app could work with just 3 medicines as long as the functionality works well.

#### Machine learning
The web app could use guess a medicine based on probability. It is up to us how we implement machine learning. We could try to train a model using photo's. Google Vision might be a good place to store photo's.

#### Leaflet
It is important the user has access to a leaflet. A link to the PDF file it sufficient however, but we could also try to read the file and present it using HTML and CSS.

#### API
I've asked some questions about the API itself. I noticed we did not receive any documentation from it. It turned out there was little to document on. The API accepts an ID or you can use `?registrationNumber=[key]` to look up a medicine by registration number.

### Research
- research Tenserflow
- meeting with others from case
- setup Github repo
- debrief
- Discuss code conventions
- gave feedback to boilerplate

------

## Tuesday
> **Daily task(s)** - ...

- created user scenario
- added gulp and sass template
- restructured routing
- discussed feedback from the client (regarding the debrief)

------

## Wednesday
> **Daily task(s)** - Create a basic scanner component that, for now, only accesses to camera or webcam.

To access the camera I needed a bit of JS to make it work. However the gulpfile currently only compiles CSS. If I want to use JS i first need to let the gulpfile also compile js files.

### Compiling JS using gulpfile.js
I've added additional functionality to the gulp file. It usually would only compile sass, but it can also compile and watch js files now. This needed some extra research, because compiling and minifying js is more complicated than css.

### Clean up gulp file
I first cleaned up the gulp file a bit using the `gulp-load-plugins` nom package. This package contains all gulp packages that are present in the `package.json` file. This means I no longer had to import all packages separately. I could just import this package instead. 

```
import gulpLoadPlugins from 'gulp-load-plugins'
const plugins = gulpLoadPlugins()
```

I can just use `plugins.cleanCss()` to minify the CSS file without importing the gulp package separately.

### Add a JS compiler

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

### Implement a camera stream
The scanner component needs a bit of JS to make it work. The stream API has good browser support, except for IE. This means it needs a fallback for when the browser doesn't support this functionality or the JS file won't load properly. 
![c72f1056baf8b5ea4d3b0a4c7d2e5065](https://user-images.githubusercontent.com/33430653/82445272-cc3bb300-9aa4-11ea-9262-3ee8ded739e6.png)

For now it is sufficient to check if the browser supports this feature, using an if statement:
```
if (navigator.mediaDevices.getUserMedia) {...}
```
We've planned to create an overview page where the user can search for a medicine manually, which we will implement later in this course.

Next in my component I will define which video constraints to use:
```
navigator.mediaDevices.getUserMedia({ 
        audio: false, 
        video: {
            width: { ideal: 1280 },
            height: { ideal: 720 }
        }
    })
```
The scanner won't need audio, so this can be set to false. For the video I've defined an ideal resolution. I think 720p is perfect for capturing text using Optical character recognition (OCR), but other resolutions are also supported.

Next we save the stream to the video's source object and catch error for when it goes wrong. Later in this course we'll implement better error handling, so the user gets notified when something goes wrong. 
```
.then((stream) => {
        video.srcObject = stream
    })
.catch((err) => {
        console.log('Error: ', err)
    })
```

The component is now done. I've captured a screenshot from the result below.

<img width="720" alt="Screenshot 2020-05-20 at 13 34 42" src="https://user-images.githubusercontent.com/33430653/82441913-fee2ad00-9a9e-11ea-8d64-46368375ec80.png">

------

## Thursday
> **Daily task(s)** - Send snaphots from the camera feed to the server and read the data with OCR.

### Read docs
Today is our first test with OCR. We discovered that OCR has lots of documentation to consume.

------

## Friday
> **Daily task(s)**
> - Add service worker
> - Deploy on Heroku

------

## Sunday
> **Daily task(s)** - Prepping for the first demo
I've spent a bit of extra time to create a demo that better showed the output and did some refactors here and there.

### Image here
I first made it so that the OCR output not only was logged in the console, but also appeared on the page, so we could show a nicer demo

### Researching reading from a Buffer directly
Currently we create snapshots with the camera on the client and send the base64 string to ther server. The server then creates a new image from it and temporarily stores it on the server in a `.temp folder`. This image will be deleted immediately it is being processed by OCR on the server. This wasn't a perfect solution, because we first have to send the entire base64 string to the server and then write and delete images on the server, before the OCR output gets back to the client with the read text.

I've came across a post on this [stack overflow](https://stackoverflow.com/questions/58225076/how-to-use-ocr-in-node-js-with-buffer-image) page that indicated that you could also read the text from a Buffer, which is created from the base54 string. This made the write/deleting the image on the server unnecessary.

#### Trial and error
I've really did and tried everything that people said how to do it an more, but just couldn't get thus to work. Stripping the metadata form the base64 string (both with split or a regex), putting in the base64 string directly all didn't fix it. After some hours I had to give up. The demo was still better with the added output on the page, but I couldn't get this done properly.

## Sources
[MDN - user media](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
