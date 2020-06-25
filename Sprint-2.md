## Sprint goal
> This sprints main goals was to explore what I could do to improve the current data structure and make the scanner both more performant and more reliable.

## Monday
### Client demo
We started the day with the first client demo. The client couldn't believe how much we have progressed in just a week. Of course I also worked during our days off last week, so I thought it was just normal. As you can see from the image below, we could already read text from our scanner using Optical Character Recognition (OCR), but the app didn't show much information about the usage of the scanner. The client mentioned this in his review. He's a short summary:

#### What was good
The client was very surprised with how much we had done in just one week. He liked that the scanner scans an image real-time (every 2 seconds).

#### What could be better
He said the feedback could be better. There currently is no loading state and you just see what the scanner has scanned. Nothing is matched with the API yet, so it doesn't give any real results. He also added it would be nice if you could actually see what text is being recognized real-time, like showing a border around the text.

He also said it isn't clear what the user should do here. There are no instructions or intro on the homepage. Both fair points. We explained that's definitely something we will be adding. For the first week we focused on getting the OCR to work.

#### Our prototype from that day
![Demo](https://user-images.githubusercontent.com/33430653/83313144-3676f500-a215-11ea-8206-38128c198d96.png)

#

### Service worker
I first fixed a bug that was caused by the service worker. I've quickly added the service worker to the project last week and I didn't test it very well. I turned out that the HTML cache didn't cache anything.

#

### API controller
I've added an API controller that could fetch data from the API server side in a simple manner.

<details>
<summary>See API controller</summary>

```
const fetch = require('node-fetch')

const checkStatus = response => {
    if (response.ok) {
        return response;
    } else {
        const error = new Error(response.statusText);
        error.response = response;
        throw error;
    }
}

exports.FetchData = function(url, range,...params) {
  console.log('Fetching data...')

  if (params) {
    params.forEach(param => {
      url = url += param
    })
  }

  return fetch(url)
      .then(checkStatus)
      .then(data => data.text())
      .then(data => range ? limitResults(JSON.parse(data), range) : JSON.parse(data))
      .catch(err => console.log(err));
}
```
I've added an option so it can add different parameters to the url, like requesting a registration number or ID. 

</details>



The API from the Voorhoede was also really basic and there was no documentation available. When rendering the items on the overview page I noticed that this was reaally slow because it tried to render almost 20.000 medicines on one page. This is why I've added a limiter myself that would only return x amount of items it gets from the API.

```
function limitResults(data, range) {
  return data.reduce(function(accumulator, currentValue, currentIndex) {
    if (currentIndex >= range[0] && currentIndex <= range[1]) {
      accumulator.push(currentValue)
    }
    return accumulator
  }, [])
}
```

#

### Overview page
With the API controller I could now render the medicines on the overview page. The overview page only shows the medicines right now, but we want to make it so you can search medicines and perhaps add filter options.

![](https://user-images.githubusercontent.com/33430653/85792395-b5d3e780-b733-11ea-836c-1bb75e497a08.png)

---

## Tuesday
### Refactor code
I've spent the first part of this day to refactor some of the code I've made.

#

### Doing research
Our client wanted to see if the accuracy from the OCR output could be improved with machine learning. I knew that this was probably the biggest challenge. It was important to first look what other solution were out there before we could make a decision about our own solution.

#

#### OCR training
OCR allows to train your own model. This seemed like the most probable solution because we could train Tesseract to learn different fonts and medicine names from the medicine packaging. And that\s where our dreams ended, because after reading the Tesseract documentation closely, we found out that you can only train Tesseract models to learn it a new language. Something that had no meaning to us whatsoever. This meant that we needed to come up with our own algorithm to make the OCR output more reliable.

#

### Standup
We've had a meeting with our coach Laurens about our findings. We've discussed a few ideas that could help the OCR reliability. We said that we wanted to focus on the technical part (OCR % ML) of the assignment and that we already had a prototype that could read images with OCR. We were struggling with the ML part however, and he gave us a nice suggestion:

> Add a certainty number to the medicines. If you know the medicines is guessed right almost every time you don't have to look for similar medicines.

Laurens also said that OCR on the server would probably be a bad idea because the server won't be abler to handle it when the web app is used by multiple users. It would be better to handle the heavy tasks on the client, although that has some downsides as well. Users with weak hardware would get a slow scanner. But this is still better than having your server crash.

#

#### New insights
This conversation gave me a lot of new insights. I've discussed this with Damian and we came up with another improvement, the addition of so-called __clusters__. Clusters would group medicines that are practically the same, but only differ in milligrams or amount of tablets. We've decided to create a new database to add all of this new data.

### Creating a database
#### Models and relations
After my conversation I've started to write models for our database. The first model was just a simple medicines model. I wanted to do something that I've done in SQL but never with MongoDB, that's making a relational database. I needed to read some documentation and view some tutorials to understand how this works. What was tricky is that a lot of this works with the Mongoose library and lots of things happen under water.

<details>
<summary>See medicine model</summary>

```
import mongoose from 'mongoose'

const Schema = mongoose.Schema
mongoose.set("useCreateIndex", true)

const med_schema = new Schema({
  registrationNumber: {
    type: String,
    index: true,
    unique: [true, "This registration number already exists"],
    required: [true, "Field is required"]
  },
  title: {
    type: String,
    required: [true, "Field is required"]
  },
  info: {
    type: String,
  },
  activeIngredient: {
    type: String
  },
  confirmations: {
    type: Number
  },
  cluster: {
    type: mongoose.Schema.Types.ObjectId,
    ref:'Cluster'
  }
})

module.exports = mongoose.model('Medicine', med_schema)
```
</details>

Something I noticed when looking at the data from the API is that not every registration number is unique. Because we search with registration number directly it was important that is was unique however. This is why I added a constraint that made the registration number unique in the database when defining my model, so that the database couldn't save duplicate registration numbers. I think this is a nice solution because I didn't need to write any code for this.

---

## Wednesday
### Code review
__My question:__ How to you deal with almost 20.000 medicines?

The problem with our data and OCR is that the load on the server can be easily reached its maximum capacity, so I wanted to find out how we could do this in a efficient manner. Laurens and I discussed the following idea:

> Put the medicines in buckets. The most popular medicines are in a smaller bucket and will be searched through first. If you see a medicine that seems to match the OCR output you can first check the certainty number. If it is high enough, return the medicine. If it is too low, look for other medicines, perhaps in another bucket.

#### Discussion with Damian
After the code review I was hyped to build all of this and I discussed it with Damian. He wasn't very excited however. On his end he already had the searching part working with Algolia. Algolia is very well optimized, as the client said. Because of this searching by registration number was really fast. There was very little to gain using the bucket model. I've agreed with him on this point, but I saw a few problems that would occur if we would stick to Algolia:
- Its only week 2 and we've finished our main functionality of our app already. Right now it lacks code complexity that the bucket system would definitely accomplish.
- We can't add our own logic like ML to Algolia. If we wanted to improve the reliability we need to know what happens while it is searching, so we can improve the output. All of that is in the hands of Algolia right now.
- It's also really cool if we could make this work!

After that we've come to an agreement. Although Damian is still skeptical, mainly about the certainty part and if that would actually improve reliability, we agreed to stick with Algolia for the registration number part and create the bucket/cluster model for recognizing names. Recognizing names would be far more complex so it would make sense to add our won logic here.

### Entity relationship diagram (ERD)
After my discussion with Damian we knew that we wanted our bucket/cluster model checked by Laurens before we would fully commit on it, so I made an ERD to better explain our new data structure.

Thursday
- design review
- Refactor db code to new bucket system
- Update ERD
- Create cluster model
- Addcluster logic

Friday
- Meetup with client
- Finish cluster logic
- Write docs

### Friday night (22:30 PM) - Call Damian to pitch and review my new certainty algorithm

## Dealing with certainty
A known issue is that the OCR output isn't 100% reliable. This means we can never give assurances that the matched medicine(s) are also the correct ones. To tackle this problem as much as possible we want to add a degree of certainty to the entire cluster. When this number is too low, it will also look for other results in the same bucket or other buckets that also match with the input. When this number is high enough, we can be decently certain so that we don't have to look for other results and therefore save a bit of performance. The big issue is however how will we calculate this certainty number. I've thought of several solutions

### Certainty as a score (or percentage)
When the right medicine is 3rd in the results, we can either increase the score of the right medicine or lower the score of the medicines that currently have a higher score (or both) to get the right medicine higher in the list.

#### Issue
This might work well in some cases, but this will ultimately be a popularity contest as the more popular medicine simply will get higher and higher in the list.

### Binding matching clusters (best solution)
One time only, and when a medicine is searched for for the first time, it will look through all buckets an look for other matching clusters and saves it into the database. When searching again, cluster that match with more than 1 other clusters will quickly look them up. We can directly search for them by ID, because we save the IDs of all clusters with similar names in the cluster object.

## Issue
This will (significantly) increase the load time for the first user, but the users who come after it don't have to worry about it.

### Possible fix
Bind the entire network before the app goes live.

## Why this is the better solution
This solution is better, because it can give a precise number of matching clusters

It's easier to tweak the threshold. If there are no matching clusters, you can quickly show the result. Tweaking is easier when you don't have to look after percentages or scores.

It doesn't matter on how popular a medicine is. The function will give a definite answer to how reliable the OCR output will be, without having to continuously tweak a score or percentage.

Once the clusters are binded, no other operations will have to be run, increasing the overall performance for all users who search for the medicine afterwards. 

Because the clusters are all binded, the other clusters that have a similar name also save the ID's from the searched cluster. This will create a network of similar clusters, which ultimately means the operation will also improve performance when the other clusters are looked for.


