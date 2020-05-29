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
After the first meeting Damian and I discussed what the client was expecting from us. More on that in the [debrief](https://github.com/SqueezyDough/meesterproef-1920/wiki/Debriefing). 

#### Tensorflow
[Tensorflow](https://www.tensorflow.org/) was interesting to us because it is a package that can recognize images and train the model to make this better. Damian and I did lots of research into this, but ultimately thought it was to difficult to implement. Tensorflow works with tensors and neural networks. Both concepts we knew little about. Besides, we could only find examples that use a pre-trained model while we wanted to train our own model. Although really interesting because of the possibilities, Tensorflow was something we had to slide.

##### Meeting with the others
We had a short meeting while we struggled with Tensorflow to see if they had seen this package or how they would do the recognition part. We found out they all looked into Text recognition using Tesseract. We discovered this package was a good fit for the project. Obviously the client recommended this as well, but we just wanted to look for other options. We decided that it should be Tesseract and try to come up with something the either trains Tesseract or create our own algorithm for ML.

### Debrief
After we decided how we wanted to meet the clients demands, we made a [debrief](https://github.com/SqueezyDough/meesterproef-1920/wiki/Debriefing) so we could present this the next day.

### Setting up the basics and discuss conventions
We've discussed how we would name variables and what app structure to use. We've then set up a basic boilerplate for the project and set up the Github repo with a full project board, branches and issues. 

------

## Tuesday
> **Daily task(s)** - Discuss client feedback, create user scenario and work further on boilerplate

### Client feedback
The client reviewed the debrief today. He sent this feedback via Slack:

> Ziet er goed uit Leroy! Grondige debriefing en al lekker ver uitgewerkt met een planning en dergelijke. Lekker bezig! Ik zag dat jullie dit hebben opgenomen als user requirement:
The webapp must be usable for everyone, even if the user does not or cannot use the camera or webcam. A manual option to enter registration numbers is required.
Misschien dat dit een beetje overkwam als harde eis gisteren, maar dit is meer een nice to have

Looking at this feedbcak we can be very happy. I later said to him that we work in a team of 2, so the manual option is definitely achievable.

### User scenario
I first created a user [User scenario](https://github.com/SqueezyDough/meesterproef-1920/wiki/User-scenario). This created a better understanding of our user. Our client said that this app should be for everyone. That might be true but the app does a user scenario that is not applicable for everyone. The app will most likely be used by someone who is using new medicine(s) and quickly wants to look up the leaflet. Someone who is using the medicines for years, probably knows how to take them.

### Further work on the boilerplate
I added a folder structure for the SASS files and added some basic pages and files we will most likely use for SASS. To compile it I've set up a gulp file which can compile sass and refreshes the browser when a change happens on a sass or html file. The compiled CSS is also minified.

```
gulp.task("compile-sass", function() {
  return gulp.src("./dev-assets/sass/**/*.scss")
  .pipe(plugins.sass())
  .on("error", plugins.sass.logError)
  .pipe(plugins.cleanCss())
  .pipe(gulp.dest("static/dist"))
  .pipe(browserSync.reload({
    stream: true
  }));
});
```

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
Today is our first test with OCR. We discovered that OCR has lots of documentation to consume, but creating a script that reads just images doesn't take a lot of code. 

```
return tesseract.recognize(image_path, config)
    .then(text => {	   
        console.log("Result:", text)	        
        return text
    })	    
})
```

Using this line of code Tesseract reads an image from a file on the server. This was very simple to do. I did need something that writes an image to the server and deletes it when it is done. The code below is (almost) the final code that made it to the first demo.

```
exports.snapshot = async function(req, res) {
  const file_directory = './temp'
  const file_id = uid()
  const base64_data = req.body.file.replace(/^data:image\/jpeg;base64,/, '')

  writeSnapshot(base64_data, file_id, file_directory )
  const recognised_text = await tesseract.recogniseText(`${file_directory}/${file_id}.jpg`)
  removeSnapshot(file_id, file_directory)

  console.log(recognised_text)

  res.send('Snapshot scanned')
}
```

This code snippet defines a directory and creates a unique id string. It then removes the metadat from the base64 string so it can be saved as an image. When that is done we can read the image and we delete the file afterwards. I've then logged the result from the OCR scanner.

------

## Friday
> **Daily task(s)** - Save the output from the API on the server and deploy on Heroku

### Add service worker
We first planned to save the API data on the server temporarily so the API wouldn't receive to many requests. However, at that time Damian was working on the back-end, so it wouldn't be good to work in the same file for saving the API data, because this would generate a merge conflict. Therefore we decided to move the service worker to this week, since that would've replaced this feature anyway. So a bit soon, but here we go!

#### Using the old service worker
We've already made a service worker during the PWA course, and that one was already good. However it actually had some features we didn't need to use, like saving fonts and images (and recognizing these file types). Basically I stripped this service worker to its core features and everything was set.

<details>
<summary>View core features </summary>

##### Detecting core and html files
```
self.addEventListener('fetch', e => {
    // cache only strategy
    if (isCoreGetRequest(e.request))  {
        // open from cache
        e.respondWith(
            caches.open(CORE_CACHE_NAME)
                .then(cache => cache.match(e.request.url))
        )
    // generic fallback
    } else if (isHtmlGetRequest(e.request)) {
        e.respondWith(
            caches.open('html-cache')
                .then(cache => cache.match(e.request.url))
                .then(res => res ? res : fetchAndCache(e.request, 'html-cache')
                .catch(e => {
                    return caches.open(CORE_CACHE_NAME)
                        .then(cache => cache.match('/offline'))
                })
            )
        )
    }
})
```

##### Fetch and cache the files
```
self.addEventListener('fetch', e => {
    // cache only strategy
    if (isCoreGetRequest(e.request))  {
        // open from cache
        e.respondWith(
            caches.open(CORE_CACHE_NAME)
                .then(cache => cache.match(e.request.url))
        )
    // generic fallback
    } else if (isHtmlGetRequest(e.request)) {
        e.respondWith(
            caches.open('html-cache')
                .then(cache => cache.match(e.request.url))
                .then(res => res ? res : fetchAndCache(e.request, 'html-cache')
                .catch(e => {
                    return caches.open(CORE_CACHE_NAME)
                        .then(cache => cache.match('/offline'))
                })
            )
        )
    }
})
```

That's all I had to do really.

</details>

## Deploy on Heroku
My other task was to deploy on Heroku. This was actually a bit more challenging than usual, because Tesseract OCR needs to be installed on the server as well as a separate build package. It took some time for me to figure this out. After hours of research and trial and error using different methods (like using deprecated stuff that Heroku already had integrated) I finally figured out. I apparently didn't need to have an Aptfile or a buildpack file, nor create new environment variables or add stuff via the Heroku console. I just had to add [this link](https://github.com/cofacts/heroku-buildpack-tesseract) to the build packs and make sure it would use the nodejs build pack last. All the other stuff I tried was already deprecated by Heroku :(

------

## Sunday
> **Daily task(s)** - Prepping for the first demo.

I've spent a bit of extra time to create a demo that better showed the output and did (and tried) some refactors here and there.

# Image here

I first made it so that the OCR output not only was logged in the console, but also appeared on the page, so we could show a nicer demo

### Researching reading from a Buffer directly
Currently we create snapshots with the camera on the client and send the base64 string to ther server. The server then creates a new image from it and temporarily stores it on the server in a `.temp folder`. This image will be deleted immediately it is being processed by OCR on the server. This wasn't a perfect solution, because we first have to send the entire base64 string to the server and then write and delete images on the server, before the OCR output gets back to the client with the read text.

I've came across a post on this [stack overflow](https://stackoverflow.com/questions/58225076/how-to-use-ocr-in-node-js-with-buffer-image) page that indicated that you could also read the text from a Buffer, which is created from the base64 string. This made the write/deleting the image on the server unnecessary.

#### Trial and error
I've really tried everything that people said how to do it and more, but just couldn't get this to work. Stripping the metadata from the base64 string (both with split or a regex) and putting in the base64 string directly all didn't fix it. After some hours I had to give up. The demo was still better with the added output on the page, but I couldn't get this done properly.

## Prototype for the first demo
These are the images from our first prototype we showed to the client.

### Home page
<img width="1440" alt="Screenshot 2020-05-29 at 10 47 53" src="https://user-images.githubusercontent.com/33430653/83313152-3e369980-a215-11ea-87a9-30e60881a499.png">

The homepage just shows a link to the overview page and the scanner. We liked the dotted background because it reminded us to the Braille dots that's always on medicine packages.

------

### Scanner
<img width="1440" alt="Screenshot 2020-05-24 at 22 17 17" src="https://user-images.githubusercontent.com/33430653/83313144-3676f500-a215-11ea-8206-38128c198d96.png">


Here you can see the OCR in all its glory. I've scanned the Paracetemol box and the image is read with OCR and send back to the client.

------
## Conclusion
I am very happy with what we achieved this week. The client liked our debrief and what we were planning. We've set up a repo and created a boilerplate. We also had our first feature working. The app can already scan a RVG number! Everything is set up for next week. 

### Missed task
We didn't look for a matching RVG code from the API. The app can recognise the RVG number but we don't do anything with it yet. That is something for next week.

## Sources
[MDN - user media](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
