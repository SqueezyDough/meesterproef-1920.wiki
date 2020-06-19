## Table of contents
- [Introduction](#Introduction)
    - [External documentation](#External-documentation)
    - [Problem definition](#Problem-definition)
    - [Proposed solution](#Proposed-solution)
- [Team](#Team)
- [Concept](#Concept)
    - [Screens](#Screens)
- [Design](#Design)
    - [Colour scheme](#Colour-scheme)
    - [Typography](#Typography)
    - [Buttons](#Buttons)
    - [Logo](#Logo)
- [Application](#Application)
    - [Technologies used](#Technologies-used)
    - [Optical character recognition](#Optical-character-recognition)
    - [Data](#Data)
    - [Data Life Cycle](#Data-Life-Cycle)
    - [Flow charts](#Flow-charts)
    - [Service worker](#Service-worker)
    - [Additional features](#Additional-features)
    - [Privacy](#Privacy)
    - [Accessibility](#Accessibility)
- [Nice to haves](#Nice-to-haves)
- [Recommendations](#Recommendations)
    - [OCR](#OCR)
    - [Buckets](#Buckets)
    - [Result views](#Result-views)
- [Conclusion](#Conclusion)
    - [Reliability](#Reliability)
    - [Context](#Context)
    - [Performance](#Performance)
    - [Client feedback](#Client-feedback)


## Introduction
### External documentation
- [Debriefing](https://github.com/SqueezyDough/meesterproef-1920/wiki/Debriefing)
- [User scenario](https://github.com/SqueezyDough/meesterproef-1920/wiki/User-scenario)
- [Plan of requirements](https://github.com/damian1997/meesterproef-1920/wiki/Plan-of-requirements)

### Problem definition
#### History
[De voorhoede](https://www.voorhoede.nl/nl/) has built an application for a client that can scan barcodes to get information about a medicine. From testing, this solution wasn't fully reliable. It can give false positives to the user. Because Consumer Medicine Information (CMI) leaflets contain sensitive information about medicine usage, CMIs should be accurate at all times. 

#### The assignment
Our client is looking for a better solution for their medicine scanner. They want to see if an application that uses Machine Learning (ML) or Deep Learning (DL) and Optical Character Recognition (OCR) gives more reliable results. 

They have asked us to research the OCR technology and built a new web app that implements it, so both solutions can be compared. The web app can stay conceptual, meaning the web app must be functional so both solutions can be compared. Making it work for just 3-4 medicines is sufficient to answer this question. A large data set is not required.

### Proposed solution
Our proposed solution can retrieve CMIs by scanning either the medicine name or registration number from the box. It uses a new data structure and ML to optimize performance and reliability.

------

## Team
This project was build by 2 students during the web development minor 19-20 at the University of applied sciences.

* [Leroy van Biljouw](https://github.com/SqueezyDough)
* [Damian Veltkamp](https://github.com/damian1997)

------

## Concept
Medscan gives people the ability to retrieve crucial information about their medicine either by scanning the box or by manual searching for the medicine name or registration number.
Medscan uses OCR (optical character recognition) in order to read text from an image, we then identify the usable words from the image which we can use to get a matching medicine
from our dataset.

#

### Screens

__Home screen__

Based on the requirements we knew we had to have at least 2 kinds of inputs in order to be able to say that everyone can use the application to find their medicine.
The main way of searching for your medicine would be scanning the medicine box either for the registration number or the name of the medicine, but not everyone has a
camera on their device so we decided to also implement a manual search that uses a text box. On the home page we tell the user the different ways of retrieving their
medicine information and that previously viewed medicines can be seen even when you are offline.

<details>
<summary>Home screen zero state</summary>

![home](https://user-images.githubusercontent.com/33430653/84889533-4dcd3380-b099-11ea-8554-952c835b9302.gif)
</details>

When a user has disabled their javascript we notify the user that he is not able to use the scanner because this is all written with clientside javascript, we give the user a link
to the information he needs in order to turn on his javascript or the ability to perform the manual search.

<details>
<summary>Home screen javascript disabled</summary>

![no-js](https://user-images.githubusercontent.com/33430653/84891388-14e28e00-b09c-11ea-9f37-65a6b83851d3.gif)

</details>

After retrieving the information about a medicine the medicine will be stored in local storage of the user so the user can easily look back at its search history and even look up
these medicine when there is no Internet connection, this is really useful when the user is traveling and has no connection but still needs the information.

<details>
<summary>Home with search history</summary>

![home-searchhistory](https://user-images.githubusercontent.com/33430653/84892649-3d6b8780-b09e-11ea-90be-f5194403ac5e.gif)
</details>

#

__Scanner page__

On the scanner page we give the user some information about getting the best result from the scanner, we tel them 4 ways to improve the result.
* Make sure the name or registration number is clearly visible in the preview window
* Make sure there is good lighting
* Make sure there is as little useless text on the screen as possible
* Try to move as little as possible

<details>
<summary>Scanner page zero state</summary>

![scanner-empty](https://user-images.githubusercontent.com/19706066/84655112-a3c29f80-af10-11ea-96dc-3f8eb15ded9b.png)
</details>

When a user makes sure all 4 of these criteria are met he/she will get the best result and will get to see what the OCR has scanned that matched with a medicine in our dataset.
There are 3 possibilities:
1 The OCR scanned only the name of the medicine
2 The OCR scanned the name of the medicine and some additional words that may improve the search
3 The OCR detected a registration number prefix so it detects the registration number and searches in the dataset

The text highlighted in green is the main word or registration number that matched with a medicine from our set, the word highlighted with grey is a additional word that further improved the result but
is not the main key word.

<details>
<summary>Scanner page scanned text</summary>

__Name detection__

![name-detection-v2](https://user-images.githubusercontent.com/33430653/84899813-78bf8380-b0a9-11ea-8685-aa90c101d5a3.gif)

__Registration number detection__

![code-detection-v2](https://user-images.githubusercontent.com/33430653/84899793-72310c00-b0a9-11ea-9fe6-d604680a2885.gif)

__Additional words__

![scanner-additionalwords](https://user-images.githubusercontent.com/19706066/84655109-a3c29f80-af10-11ea-8bbc-0896f0319999.png)

__Results__

![scanner-rvg](https://user-images.githubusercontent.com/19706066/84655115-a45b3600-af10-11ea-8ff5-29189510e5ba.png)
</details>

#

__Overview page__

On the overview page the user can manually search for their medicine by either filling in the registration number or the name of the medicine.

<details>
<summary>Overview page filtered medicines</summary>

![overview-filtered](https://user-images.githubusercontent.com/19706066/84655264-f439fd00-af10-11ea-9184-d6d714da4f40.png)
</details>

When the user has found their medicine they can click to view more information and they will see the active ingredient of the medicine and a PDF file to the CMI (consumer medicine information) leaflet of the medicine.

<details>
<summary>Overview page detail overlay</summary>

![overview-overlay](https://user-images.githubusercontent.com/19706066/84655268-f734ed80-af10-11ea-87b8-c2d43e0d43b4.png)
</details>

------

## Design
### Colour scheme
Our colour scheme should provide enough options to differentiate in hierarchy while still providing enough contrast when they are combined for people who have a form of colour blindness.


__Primary colour - #1D1EFF__ 

![Rectangle 104](https://user-images.githubusercontent.com/33430653/84658104-a70c5a00-af15-11ea-8e6d-73cb37a5fb91.png)

Used for primary headings and when elements get `hover` or `focus`.

__Secondary colour - #0EE8B7__

![Rectangle 105](https://user-images.githubusercontent.com/33430653/84659028-120a6080-af17-11ea-8830-95d9ff87fa24.png)

Used for secondary buttons and as an accent colour to the primary colour.

__Tertiary colour - #EEEEEE__

![Rectangle 106](https://user-images.githubusercontent.com/33430653/84658122-aecbfe80-af15-11ea-9e84-d97d544dd116.png)

Used for tertiary buttons and as a background colour for lower hierarchy elements

__Attention colour - #FF3F36__

![Rectangle 107](https://user-images.githubusercontent.com/33430653/84658126-b1c6ef00-af15-11ea-9966-88f930f47a20.png)

Used for error messages and buttons that require more attention before an action in initiated by the user, like a delete action.

------

### Typography
We wanted a clinic font that would be easy to read and wouldn't be associated with different art styles or (sub)cultures.

<details>
<summary>See font styles</summary>

#

![fonts](https://user-images.githubusercontent.com/33430653/84663122-03bf4300-af1d-11ea-9f00-49e776a7f3be.png)

#

__Headers - Avenir Next Md, 36px__
Headers are blue to improve visual hierarchy.

__Subheaders - Avenir Next Md, 24px__
Subheaders are a bit smaller and black, but stand out from the body text

__Body text - Avenir Next Regular, 19px__
Body text is often 16px, but we want to make it slightly bigger to make it better readable for people who are visually impaired. 

</details>

#

### Buttons
In our button design we distinguish them between buttons that are relevant to scanning/searching medicines and buttons that perform an action on a found medicine.

#

#### Scanning/searching button design

__Primary button__

![btn p](https://user-images.githubusercontent.com/33430653/84663090-fa35db00-af1c-11ea-9c29-90dd78324fa1.png)

Our primary button design has bigger bounding boxes and uses the primary and secondary colours from our colour scheme.

__Secondary button__

![btn-s](https://user-images.githubusercontent.com/33430653/84663089-fa35db00-af1c-11ea-9a21-124e4ab9dcfe.png)

Our secondary button design has smaller bounding boxes and uses a dimmed colour scheme

__Hover/focus state__

![btn-t](https://user-images.githubusercontent.com/33430653/84663086-f99d4480-af1c-11ea-88a7-43b0f35fb150.png)

Our hover/focus design has an animation that changes the bounding box to indicate a focus on the text.

#

#### Default button design

![default-buttons](https://user-images.githubusercontent.com/33430653/84663071-f43ffa00-af1c-11ea-8588-af92a598d115.png)

Our default buttons fit a more traditional form factor to indicate basic usage like requesting more information about a medicine.

#

### Logo
For the logo we tried to implement a scanning like effect and make it look like a capturing device, we did this by putting bounding box corners
around the name of our application that indicates that its being captured by a camera. To mimic a scanning effect we started playing around with
putting a white bar over the words to make it look like a scanning bar. We had to make sure the text was still readable so we tried some variations with different positions of the white bar.
In our first iteration we put the bar over the middle part of the E, this made it look like Mcdscan. We decided that it was best to put the bar a bit lower so the user is able to see all the characters clearly.

<details>
<summary>Final logo and favicon</summary>

![logo](https://user-images.githubusercontent.com/19706066/84660048-97424500-af18-11ea-9ad1-6978a470e2ad.png)
</details>

For our favicon we had limited space so we decided to only display the letter M with the scanning white bar, we did this because the logo otherwise wouldn't be readable or be stretched.

<details>
<summary>Favicon</summary>

![favicon](https://user-images.githubusercontent.com/19706066/84660054-98737200-af18-11ea-8238-1ab79d50087d.png)
</details>

------

## Application
### Technologies used
__Algoliasearch__

Used for search functionality, implemented inside the overview page and scanner page when scanning registration number.
##
__Express__

Used as our node backend server.
##
__Express-handlebars__

Used as our serverside rendering template engine.
##
__Handlebars__

Used to compile html templates to send as response value.
##
__Mongodb__

Used as our database where we store medicines and compile medicines into clusters.
##
__Mongoose__

Used to do object modeling for our mongo database.
##
__String similarity__

Used to check for similarities in strings to get a best match.
##
__Mustache__

Used as a client side template engine that renders medicine history cards even when the user has no Internet connection.
##
__Gulp__

Used as a compiler for SASS, JS and HTML.
##

__Service worker__

Used to cache important files like the homepage, offline page, CSS, fonts and some script files.
##

__OCR worker__

Used for optical character recognition.

------

### Optical character recognition
De Voorhoede wanted to see if Optical Character recognition is a better alternative than their bar code scanner. Their bar code scanner can give false positives when you scan a medicine. 

#

__Recursion__

Our OCR scanner keeps reading the image it got from the camera. We use `userMedia` API to read data from the video. We do this recursively. It keeps scanning until it receives results from the server.

<details>
<summary>See scanner</summary>

```
if (navigator.mediaDevices.getUserMedia) {
  const window_path_split = window_path.split('/')

  switch(window_path_split[1]) {
    case 'scan-medicine':
      const tesseract_worker = Tesseract.createWorker({
      })

      navigator.mediaDevices.getUserMedia({
        audio: false,
        video: {
          width: { ideal: 480},
          height: { ideal: 175},
          facingMode: 'environment'
        }
      })
        .then((stream) => {
          video.srcObject = stream
          recognizeRVG(tesseract_worker)
        })
        .catch((err) => {
          console.log('Error: ', err)
        })
      break;
  }
}
```
</details>

#

__Client-side vs server-side__

We first had OCR working on the server but this led to several problems. The images the camera captured had to be sent as a base64 string to the server. This is already a lot of data to send over the connection. It then had to temporarily store the base64 string as an image on the server, so OCR could read it. This could lead to privacy concerns and affected performance. Again our scanner uses recursion so it keeps doing this until it has found a result. This would take a heavy load on the server when more users are doing this, which could ultimately crash the server.

We decided to do the most heavy work on the client. Scanning the image, validating the OCR output and sending it to the server all happens on the client. This could slow down the scanning process when the users uses a device with weak hardware, but it would still work.

#

__Validation__

The OCR output is simply not always accurate. We've added some thresholds to filter out strings that surely are gibberish. Names and numbers need to be at a certain length before it passes through to the next step. The OCR certainty also needs to be high, so we don't send data to the server that has zero chance to get a match. 

__Testing__

From our testing the scanner is pretty reliable, especially scanning by registration number is very reliable. The problem with the registration number is that it might take longer to scan. Scanning the name still can give false positives, but from our testing we've seen it once or twice and after some extra fine-tuning it didn't happen ever since. 

It does have some troubles when scanning fonts that are harder to recognize. It can either not find anything at all or finds medicines from the right cluster, but the top result is not the right one immediately. We think some proper training can ultimately fix this issue completely.

------

### Data
The API we've got from De Voorhoede was very basic and didn't provide lots of options to search for medicines. We thought if we were to create our own data structure we would be able to add more functionality like searching for medicines that are similar to each other or create a collection where we would have the most popular medicines. 

#### MongoDB
We've set up a relational database using MongoDB and Mongoose that enables us to create a richer data structure than was possible with a simple JSON file stored on the server. We've added 2 extra collections beside medicines to optimize the lookup speed and improve reliability.

<details>
<summary>See Entity relationship diagram</summary>

![](https://user-images.githubusercontent.com/33430653/84755393-e8f2da00-afc1-11ea-9d3c-8971211958a6.png)
</details>

#### Medicines
Medicines contain information about a specific medicine. We've added a property `confirmations` where we can keep track of how many times a medicine is searched for.

#### Clusters
We've noticed that lots of medicines are practically the same, and only differ in brand or milligrams. These medicines are scattered throughout the database. If I wanted to get a list of all Paracetamol I have to search through the entire data set. We thought this could be improved if we would group them into __clusters__.

#### What are clusters?
Clusters are a collection of medicines that each have a cluster identifier. For example, Someone is looking for C1000 Paracetamol, 500 mg. Paracetamol here is the cluster identifier and contains all medicines with the name Paracetamol.

#

##### How clusters are created
###### Creation
Clusters are created from a list of all medicines. We've noticed that in 90% of cases the first word in the full name of a medicine, like `Paracetamol. 500mg`, is actually the name of the medicine. From this first word we create a unique list of cluster names. From this unique names list we first create empty clusters and fill the identifier property.

#

###### Cluster rules
There are exceptions to this rule however. Some medicine names have the brand as the first word, for example `C1000 Paracetamol, 500mg` would create a cluster C1000. This is not what we want, so we added an extra check to get the preferred identifier when we detect `Paracetamol` in the name. To do this we created a JSON file that keeps track of brand names. 

<details>
<summary>Lets give an example</summary>

In our medicine name we have `C1000 Paracetamol, 500 mg`. We search through the cluster rules JSON file if we see a subscription that's also in the name of the medicine. In this case the name has Paracetamol in it, so it will match the subscription of Paracetamol. We can now take the preferred identifier instead of `C1000 paracetamol`

```
{
    "preferredIdentifier": "Paracetamol",
    "subscriptions": [
      "Paracetamol"
    ]
}
```

Lets add a new subscription to the example above to make this more clear. In our subscription list we also add `Paracetamal`. Notice the __o__ changed to an __a__.
```
{
    "preferredIdentifier": "Paracetamol",
    "subscriptions": [
      "Paracetamol",
      "Paracetamal"
    ]
}
```
I we would run this again, if we would see Paracetamal in the full name we can identify it as paracetamol by using the preferred identifier. All brand names are filtered out, using this method.

Here is the full function, so you can see how it works in code. we don't want to add lots of code in our Design rationale, but we thought it would explain this subject better.
```
  const CLUSTER_RULES = JSON.parse(fs.readFileSync('./cluster-rules.json'))

    // take first word
    let identifier = fullname.split(' ')[0]

    CLUSTER_RULES.forEach(rule => {
      rule.subscriptions.forEach(subscription => {
        // look if fullname includes the subscription and overwrite identifier
        if (fullname.includes(subscription)) {
          console.log(`Found rule: ${fullname} -> ${rule.preferredIdentifier} from subscription ${subscription}`)
          identifier = rule.preferredIdentifier  
        }
      })
    })

    return identifier.toLowerCase()
  },
```
</details>

#

###### Population
All clusters have already been created an populated with the corresponding medicines. This is a very heavy process for the server to handle, because it will try to match more than 18,000 medicines into over 4,000 clusters. This was done so the server doesn't need to do extra work on runtime.

#

##### Similar clusters
We know from testing with the OCR that its output can not be 100% relied upon. Even when it tells you it is 100% certain, it still can see an i as an l. Simply said, __when someone tells you he/she is 100% certain about something, it doesn't mean it is therefore true__. It is a perception of reality and therefore inherently subjective. That also applies to our OCR worker and that's also why all our output to the user is __suggestive__ and not definite.

To mitigate this problem, we've added a similarClusters property to each cluster. When creating the clusters, we look if a cluster name also looks like another cluster name. If they are 60% comparable, they add relations to each other. This creates a network of clusters that have similar names.

This gives us a powerful tool when searching for a cluster name. When we find the `Paracetamol` cluster in our database we can do a second check if it has any other cluster that could also be the result that the user is looking for.

Simply said, we cannot be certain that the best result is in fact the result that the user is looking for, so we choose to show other matching options as well. Because this is saved in the property `similarClusters`, we can do so quickly without having to find similar clusters on runtime. Again comparing cluster names takes a heavy load on the server, especially on Heroku, so we did all the work beforehand. Just to give you an insight, that took about 10 minutes to populate clusters and find similar clusters, and we had to find a fix for saving the relations, because the database couldn't handle so many sequential writes.

#

##### Further optimization
Grouping medicines into clusters gave us a big improvement in terms of the data structure. We've reduces the amount of items to search through from 18,400 to 4,200 clusters, and this can be optimized even more. 

Currently we use the cluster rules file to filter brand names. This is handwork and therefore not optimal. It would be better to link this with an external API that we can search through to get the cluster identifier. 

#

#### Buckets
Buckets is a conceptual model we've explored to optimize the search time even more. Buckets are a collection of clusters. Each bucket has a tier number. The tier number decides which bucket will be searched in first. Bucket tier 1 will be looked at first. When no matching cluster is found, it will search in the second bucket tier, etc. 

Every bucket has a fixed amount of records it can hold. By design, the first bucket is the smallest and every bucket after grow in size exponentially. That means that the first bucket will also be the fastest to search through.

Clusters are ranked by the total confirmations it has for each medicine it contains. Once a day these clusters will be re-ranked, changing lesser searched clusters to a lower bucket tier and higher searched clusters to a higher tier.

##### Offline enhancement
The first bucket tier provides a clear and small data set of most searched items. This is perfect to save on the users device, so it can still search medicines while he/she is offline or improve the lookup speed even more.

#

#### Local storage
We use local storage to keep track of the users history. 

<details>
<summary>How it works</summary>

Each medicine card has an attribute `data-id="{{id}}` that stores the id from the medicine when the card is rendered.

When the user views a medicine from either the scanner page or the manual search overview page, we get the id from the rendered card and fetch the medicine data from the API.

When we receive the data the medicine will be added to the local storage. We save the entire object, so all the data from the medicine is present in local storage. This way, we don't have to do another fetch when we show the medicine history which means we can render the cards offline as well.

</details>

__privacy__

This data is only stored on the users local machine. We do not send any of this data to the server.

------

### Data Life Cycle

<details>
<summary>See diagram</summary>

![](https://user-images.githubusercontent.com/33430653/84509290-c57b1700-acc3-11ea-8bc8-447721836c55.png)
</details>

#### Client functions

| Name | Trigger | Function |
| ------------- |-------------| -----|
| nameDetectionHandler | When the user scans a medicine by name | Validates name, send it to the server and outputs the result |
| registrationNumberHandler | When the user scans a medicine by registration number | Validates registration number, send it to the server and outputs the result |
| appendTesseractOutput | When it receives a response from the server | Display the result that has been scanned by tesseract |
| appendMedicineCards | When it receives a response from the server | Append medicine cards
| appendLoadingState | When the OCR output is validated | Appends the loading state
| removeLoadingState | When it receives a response from the server | Removes the loading state

#### Server functions
| Name | Trigger | Function |
| ------------- |-------------| -----|
| databaseSearch | When the server receives a medicine name from the client | Return the best match it finds in the database
| tesseractSearch | When the server receives a registration number from the client | finds the best match using Algolia search
| overviewSearch | When the user searched on the overview page | extract search value from the string it receives from the client and finds the best match using Algolia search
| additionalWordsFilter | When additional words are found | Improve best match by trying to find matching additional words

------

### Flow charts
In these flow charts we will show the procces of recognising either a name or a registration number and returning a medicine when scanning a medicine box.
The round cornered squares in the flow chart are refrences to the flow chart for that specific module.

<details>
<summary>Flow start</summary>

##
![flowchart-starting-point](https://user-images.githubusercontent.com/19706066/84509505-168b0b00-acc4-11ea-845d-e329c5fa652c.jpg)
</details>

<details>
<summary>Recognise medicine name flow</summary>

##
![recognise-medicin-name](https://user-images.githubusercontent.com/19706066/84509479-0d01a300-acc4-11ea-867a-c1793f124f07.jpg)

![find-matching-clusers](https://user-images.githubusercontent.com/19706066/84509492-1428b100-acc4-11ea-86d2-410d7b439ed6.jpg)
</details>

<details>
<summary>Recognise registration number flow</summary>

##
![recognize-registration-nmbr](https://user-images.githubusercontent.com/19706066/84509482-0f63fd00-acc4-11ea-9c58-63412d3bb25f.jpg)
</details>

------

### Service worker
This app is perfect to still be able to fetch information about your medicines in environments where you can't rely on (fast) internet. With our service worker users can still view their search history and we've got further ideas to allow for offline searching. Our service worker enables this while also drastically improve the load times of our web app.

##

__Core cache__

We always cache the index page, css file and the offline page. From there we cache every other page the user visits.

##

__Cached file types__

We are caching html files, css and fonts because these files won't change quickly and improve performance by a lot. We are also caching javascript files to still be able to keep the enhancements when the user is offline.

##

__Caching strategy__

We use a cache first strategy. When the page loads, it just shows the camera or a search form. This is static content, which wouldn't need to change that often. When they search/scan a medicine we inject the response we got from the server into the page. Because we don't have to request the page from the server when the page loads, serving it from the cache significantly speeds up load time.

##

__Offline support__

Users can still access their history when they don't have an internet connection. We've used a client side template engine to render the data dynamically from the users local storage. The user can also still interact with the medicines from their history, like clicking on it to see the details or removing an item form the history list. We have done this by caching all necessary script files and saving the medicine information in local storage itself, so we can show it without having to fetch it again from the API (for which internet would be required). 

We've hidden the medicine details on the homepage itself, so the user doesn't need to go to another page. Internet might be required if that other page was not cached yet, giving the user a dead link when offline, so storing it on the homepage (which is always in the cache when the site loads) fixed this problem.

If we had more time we could also save the items from the first bucket tier to allow for offline searching for the most popular items.

##

__Installation__

We've included a manifest file to make our __PWA__ installable on the users device and is fully functional including the offline features.

------

### Additional features

__Manual search__

To make our app usable for everyone we implemented a manual search option for people who don't have a camera on their device. The manual search is done
with a textbox where the user can type in the registration number or the name of the medicine. This search functionality makes use of Algolia which is a
lightning fast searching service that offers a full suite of API's that handles all the searching logic for our manual search.

##
__Manifest__

For our project we added a manifest.json file in which we declare meta data about our application, we did this so that people will see our logo when they
decide to download our application to their homescreen.

##
__Search history__

Medicines that the user has searched for are stored in local storage, so the user doesn't need to scan the same medicine over and over again to find information about the same medicine. This was a wish the client had.

##
__No js mode__

When a user disables their javascript we notify them that they can't use some features of our application, we give them the information they need in order to re-enable their javascript or an alternative method to still get the information they want without having to enable their javascript.

##
__Gzip compression__

On our server we have enabled Gzip compression to reduce the size of the response body the server sends, this increases the performance of our website.

##
__Minification__

To enhance the performance of our application we made sure to minify all our CSS, Javascript and HTML. This reduces our bundle size thus making the time to load less.

##

### Privacy
Our application does not save any user data on the server, nor does it save data about the user in our database. The only thing that gets saved is previously viewed medicine’s, these are stored in
the user’s local storage of their client, this is therefore not readable by anyone else and is secure.

------

### Accessibility
One of the goals of this project was to make the application accessible for everyone, during the building of this application we tested the accessibility multiple times to make sure
everyone would be able to use the app to scan or manual search their medicine.

__Keyboard navigation__

For the people who want to navigate our application with their keyboard we made sure to write semantically correct HTML so they can navigate using tabs to get to the content they want.

__Screen reader__

During the development we did our best to write as semantically correct HTML as possible, we did this to enhance the experience of users that use a screen reader.
We tested this with the apple voice over assistant and were able to use the application without any troubles.

__Colors__

We made sure to use highly contrasting color's so it everyone would be able to read the content, even if a user has a form of color blindness.

We tested on the following types of color blindness:
* Protanopia
* Protanomaly
* Deuteranopia
* Deuteranomaly
* Tritanopia
* Tritanomaly
* Achromatopsia
* Achromatomaly
* Low-Contrast

The only important changes we had to make was changing the styling of our buttons, we used a green color for our text inside our primary button but this was really hard to see for people with the
protanomaly color blindness. So we changed it to be our primary blue color to have a higher contrast.

------

## Nice to haves
Our client said our web app could stay conceptual and it was just a resource for them to compare both solutions. That said there still were a couple of ideas we wanted to add if we had more than just 5 weeks.

* Mobile support for camera stream API
* Improve user feedback
* Webpack so we can make es6 modules
* CMI PDF scraper
* Add some extra polishing to the UI
* Search through most popular medicines when offline using the 1st bucket tier
* Upload image if camera is not available
* Update algolia using db hooks
* User consent when saving medicines on local machines
* Custom popup when trying to access the camera

------

## Recommendations
### OCR
De Voorhoede asked us to explore the possibility of implementing a OCR to improve their application that they are building for a client.
Our conclusion is that the OCR can be a good solution but is not always giving you the result that you want.

__Registration number detection__

We think that OCR is perfect for scanning the registration number of a medicine because these registration numbers are always printed with a sans serif good readable font. The OCR can detect the registration
number with a high certainty.

__Name detection__

Detecting a name is a lot more difficult because these are not always printed with a good readable font and is not always highly contrasting with its background. The name detection
is a good alternative for when the registration number of a medicine has been scratched and thus is unreadable but name detection shouldn't be advertised as the main way of getting the medicine information.

__OCR conclusion__

In the most optimal scenario we think it should be possible to scan any side of the box and getting the correct information, this includes scanning the box by name, registration number and barcode.
Scanning the registration number is by far the most reliable because of the standard font it is printed in and therefore should be advertised as the main way of scanning to retrieve information about a medicine.

We conclude that the OCR technology is a good solution and can enhance De Voorhoede's project.

#

### Buckets
In our spare time we had the choice of implementing, either the offline feature, or the bucketing system. We ultimately decided that the bucketing system wouldn't check anymore boxes in terms
of code complexity and we thought it was better to focus on UI improvements. The cluster system already gave us a significant improvement in terms of performance than we originally thought. This means that the implementation of the bucketing system
wouldn't increase the performance that much anymore. However when the dataset grows in size the bucketing system should be a good improvement to optimize performance.

#

### Result views
In the designing phase we designed for 2 scenarios. The first scenario is when the model is not yet completely trained, the second scenario is when the model is trained properly and can return precise information.

__Untrained model__

We recommend to use the view that displays all the information for the first scenario, we think this is the best option because we are not completely sure that the highest ranked medicine is in fact the medicine that
has been scanned by the user. Because we are not sure about the output of the model we think showing all the other options to the user directly will make the user more aware of the fact that there is a possibility that the highest ranked medicine
is not the one he/she is looking for.

<details>
<summary>View display all information</summary>

![list-1](https://user-images.githubusercontent.com/33430653/84772896-e43b1f80-afdb-11ea-961a-bdda78cc82d5.png)

</details>

#

__Well trained model__

In the second scenario we can say with more certainty that the highest ranked medicine is in fact the medicine that has been scanned so there is less importance of showing other results which
can distract the user. The user can still make the choice to view other results by clicking on a button when the model's output is not correct.

<details>
<summary>View progressive disclosure</summary>

![list-2](https://user-images.githubusercontent.com/33430653/84772902-e7361000-afdb-11ea-9b15-995fb472cc96.png)

</details>

------

## Conclusion
Our client wanted to find out if a web app that could retrieve CMIs using OCR would be more reliable. This question can't be answered by us, because we lack the prototype that it should be compared with, but can make observations about the reliability and performance of our own OCR implementation.

### Reliability
The most important finding is that OCR is not 100% reliable. It scans literally every character or word it will find with different levels of certainty. It will even find text that in images that does not contain text. A lot of logic needs to added to improve reliability. We've tried to improve reliability by creating a rich data structure where it is easy to suggest different medicines that are similar or match the user input and define requirements for when we will try to find a matching cluster. This gave us very reliable results in the end. 

### Context
Other factors also play a role in terms of reliability. Text with low contrast, non-standard fonts, poor lighting, movement, bad camera quality, low frame rate and damaged packaging all play a role to how reliable the OCR output will be. Not everything can be solved with extra logic, since the environment and packaging plays an important role as well. Detecting poor conditions and adding feedback to the user about his environment is therefore very important. We give the user feedback when we can't find a string that matches our requirements to search in the data set.

### Performance
Implementing OCR and machine learning take a heavy load on both the server and the client. That's why we execute all the logic about binding and populating clusters beforehand. The client handles the OCR output, so the server won't have to handle OCR from hundreds of users. The bucketing system can be added when the data set increases is size to improve performance further. 

### Client feedback
We presented our work last Friday (12th of June) to the entire Voorhoede team. Summing up there response and the feedback we've got from Frank the last couple of weeks we think they are satisfied and we have made a valuable application that can be used the compare both solutions (barcode scanner and OCR scanner).






