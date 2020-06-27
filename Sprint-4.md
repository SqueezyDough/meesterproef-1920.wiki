## Sprint goal
> Squash bugs, tweak design, add fallbacks and improve feedback

## Monday
### Refactor homepage
I've spent the entire day to finish what I started last Friday, refactor the homepage using the design I've made. The images will be replaced with real mockups later.

![homepage](https://user-images.githubusercontent.com/33430653/84029857-5df75b80-a993-11ea-947e-e66f3edcc450.gif)

---

## Tuesday
### The empty clusters bug
Most clusters were populated with the correct medicines, but a strange issue occurred after the 200th cluster or so. All these clusters were empty. It was important this issue was fixed because Damian had some medicines he was testing with that returned empty clusters. I hoped to finish this in just a few hours. Damian was also waiting for me to fix this because he had some other stuff planned with the data. He did some other stuff in the meantime.

Debugging this was painfully slow and hard to point down where the issue occurred. I had to keep dropping the collections and create them again with different possible fixes, but nothing helped. Dropping the entire collection and creating them again for 18.400 medicines took about 5-10 minutes each time, so you get why this process was very slow. When debugging, nothing seemed to be wrong with how the clusters were created or how the medicines where matched to a cluster. After a whole day I did refactor some code in the meantime, but nothing materialized in a fix for this bug, although I did exclude possible problems. I had to try again the next day.

#

### Interview with INFO
I also had an interview with INFO for a possible internship. This took about 1,5 hours in total.

---

## Wednesday
### Fixing the damn bug
In the morning I got up early to work on the empty clusters bug. After countless forums I've visited I finally saw a promising post.

#

<details>
<summary>The fix - explanation</summary>

This post gave me the answer I was looking for.

![fix](https://user-images.githubusercontent.com/33430653/85926823-4d574880-b8a2-11ea-988e-2792efcc933e.png)
> Source: https://stackoverflow.com/questions/33049707/push-items-into-mongo-array-via-mongoose

#### Why this fixed my issue
Previously I saved the medicines this way to create a relational data structure:
```
cluster.medicines.push(medicine_id)
```

As the post says this is the recommended way. However a problems occurs when you do a lot of concurrent writes like I do. Something gets messed up with the versioning, which ultimately leaves the cluster blank. Changing the code to a `$push` with the dollar sign fixed the versioning error.
```
SCHEMA.update(
   { _id: cluster_id }, 
   { $push: { medicines: medicine_id } },
)
```

</details>

#

### Code review
> Question: Ask feedback about my Data life cycle diagram

I've gotten positive feedback on my DLC. The color coded labels that represent reused data structures is smart and clear. The DLC is already complex enough as it is, so add the function descriptions below the DLC for reference.

#

### Adding a notification when JS is disabled
Our scanner is entirely dependent of having JavaScript (JS). There is no alternative to this. To read a camera stream and read it with OCR you need JS. Damian and I have made sure there always is a fallback for when JS is disabled in the form of Manual searching using a simple search input where no JS is required, but the fact remain half of our app will not work without JS.

The user can't be expected to know this, so I made a notification that appears when JS is disabled. The action buttons also change. You first see a button that links to a instruction page about how you can enable JS again. The other button links to our page where you can search without the use of JS.

![nojs](https://user-images.githubusercontent.com/33430653/84891388-14e28e00-b09c-11ea-9f37-65a6b83851d3.gif)

<details>
<summary>No JS - snippet</summary>

```
<noscript>
  <style type="text/css">
      .cta, .cta-bottom-header {display:none;}
  </style>
  <div class="no-script-msg">
    <div class="page-inner">
      <h2>
        Uw Javascript staat uit!
      </h2>

      <p>
        Als u gebruik wilt maken van de medicijn scanner heeft u javascript nodig. U kunt natuurlijk ook altijd handmatig uw medicijn zoeken.
      </p>

      <ul class="no-script-msg__options">
        <li>
          <a class="btn -link" href="https://support.microsoft.com/nl-nl/office/javascript-inschakelen-7bb9ee74-6a9e-4dd1-babf-b0a1bb136361#:~:text=Klik%20op%20het%20pictogram%20Gereedschap,sites%20JavaScript%20uitvoeren%20(aanbevolen)." target="_blank">
            <span>Hoe zet ik javascript aan?</span>
          </a>
        </li>
        <li>
          <a class="btn -link" href="/overview"><span>Handmatig zoeken</span></a>
        </li>
      </ul>   
    </div>    
  </div>
</noscript>
```
</details>

#

### Refactored cards component
The card component could also be refreshed to better fit the new design. The card component was used for displaying medicines on both the Overview page and the scanner page, so I had to make sure it would work well on both pages.

<details>
<summary>Card redesign - explanation</summary>

#### Cards
Cards now look a bit more clean displaying only the name and registration number

<img width="1440" alt="Screenshot 2020-06-12 at 09 24 26" src="https://user-images.githubusercontent.com/33430653/85929091-4fc19e80-b8b2-11ea-80ae-329b24a4e6e6.png">

#

#### Card details
<img width="1440" alt="Screenshot 2020-06-12 at 09 24 29" src="https://user-images.githubusercontent.com/33430653/85929089-4e907180-b8b2-11ea-9ebd-433eed308daf.png">

When clicking on the button, you can see an overlay that shows everything you need to know. This works with only CSS and HTML, but whats bad about it is that you can still scroll when the overlay is active. 

#

#### Enhancing no scroll
To fix this I wrote an enhancement using JS that fixes the body so you can't scroll anymore.

```
// fix scroll when modal is open
details_checkboxes.forEach(chk => {
  chk.addEventListener('click', () => {
    if (chk.checked) {
      document.body.style.position = 'fixed'
    } else {
      document.body.style.position = ''
    }  
  })
})
```
</details>

---

## Thursday
### Design review
> Question: Asked feedback on my new design

The homepage appeared to be very clear, but Vasilis had some feedback on the scanner page. I use percentages top communicate how sure we are about the 
results, but according to Vasilis this is more something interesting to know for a developer, not for the user, and I have to say I agree with him on this. Its much better to change the text to be more suggestive when you are not certain about the given OCR output.

He also said something about the results list where the best matched medicines are shown. He said that it was better to just show the best match and ask if it is correct or not. If it's not correct, the user can click a button to view the other medicines that match but with a lower percentage. In can use this button click as feedback to update the algoritm.

The last feedback he had for me was about the brand names. There's no difference between C1000 Paracetamol and Albert Heijn Paracetamol, but the UI suggests that there is. I told him that this was true in this case, but I don't know enough about medicines to know if this is also true for other medicines with different brands. It might be, so I left it in.

#

### Discussing my feedback with Damian
Damian agreed with most of the feedback from Vasilis, but did not agree about only showing the best result. He said some people might not notice that there are more medicines that match with the output and this could result in false positives. Although the web app didn't do anything wrong, the user could still pick the wrong result, because other results were hidden. A fair point, but I was unsure if it wouldn't be clear that there were more results when you click on the button. The button is quite large and there are almost no distracting elements on the page.

At this point we were at an impasse. I preferred hiding the other results so we can use that button as a trigger to train our algorithm. Damian wanted to show all the results out of fear someone would assume the shown result is the only right result.

##### Creating two designs
We created 2 different designs, so we could better evaluate both options.

<details>
<summary>Show the best result (My preference)</summary>

![short](https://user-images.githubusercontent.com/33430653/84772902-e7361000-afdb-11ea-9b15-995fb472cc96.png)
</details>

<details>
<summary>Show all results (Damians preference)</summary>

![long](https://user-images.githubusercontent.com/33430653/84772896-e43b1f80-afdb-11ea-961a-bdda78cc82d5.png)
</details>

#### Meeting up with our client
I thought this might be something the client has a better view of, so we met with him that same day. Frank thought it was hard for him which design was better. He had a small preference for showing only the best result, because it wouldn't show other results which most likely wouldn't be relevant, but added that it would be better to test this with the target audience.

#### Meeting with Vasilis again
##### Two use cases
Because the idea came from Vasilis originally we met up with him together sop Damian could express his concerns, and it was here where I finally understood my own design. This sounds weird, but Vasilis mentioned that both design have a different use case. I haven't thought about that in this way. 

##### Well trained model
Showing only one result makes sense when the model is well trained and you can be 99% sure that that is the right medicine. It still provides an escape for the 1% by clicking on the button and show the other results, but this is often not necessary. 

##### Untrained model
Showing the full list makes sense when the model is not trained well enough to make guesses that are almost certain. This is the state where our app is in at the moment, so choosing this design is right for now.

#

### Improving the service worker
I've added the service worker to the project weeks ago and it only provided very basic functionality, like caching the HTML pages to improve load time. My service worker from RTW did much more and I wanted to add that functionality to this project as well. The new service worker can also cache scripts, images and fonts. Caching script files opened up the possibility to add some nice offline features like rendering medicines from your local storage.

<details>
<summary>Open dynamic caches - snippet</summary>

```
self.addEventListener('fetch', e => {
  const file_type = e.request.destination
  const IGNORE = [
    'https://unpkg.com/tesseract.js@v2.1.0/dist/tesseract.min.js',
    'https://cdn.jsdelivr.net/npm/algoliasearch@4/dist/algoliasearch.umd.ejs',
    'https://unpkg.com/tesseract.js@v2.1.0/dist/worker.min.js',
    'https://unpkg.com/tesseract.js-core@v2.2.0/tesseract-core.wasm.js'
  ] 

  // ignore these files
  if (IGNORE.includes(e.request.url)) return false

  // cache only strategy
  if (isCoreGetRequest(e.request))  {
    // open from cache
    e.respondWith(
      caches.open(CORE_CACHE_NAME)
      .then(cache => cache.match(e.request.url))
    )
    // generic fallback
  } else if (isHtmlGetRequest(e.request) || (isFileGetRequest(e.request, file_type) && isCachedfile_type(file_type))) {
    e.respondWith(
      caches.open(`${file_type}-cache`)
      .then(cache => cache.match(e.request.url))
      .then(res => res ? res : fetchAndCache(e.request, `${file_type}-cache`)
        .catch(e => {
          return caches.open(CORE_CACHE_NAME)
            .then(cache => cache.match('/offline'))
        })
      )
    )
  }
})

function fetchAndCache(request, cacheName) {
  return fetch(request)
    .then(response => {
      if (!response.ok) {
        throw new TypeError('Bad response status');
      }

      const clone = response.clone()
      caches.open(cacheName).then((cache) => cache.put(request.url, clone))
      return response
    })
}
```
</details>

---

## Friday
### History or buckets
I'm planning to do some extra work over the weekend and I need to decide what last feature I want to build. Next week will be mostly dedicated to writing the Design rationale, squash some bugs and do some last optimizations. In my mind the bucket system and improving the offline experience both are valuable options. One is all about optimization and machine learning, and is also already thought out, the other improves the experience over all, especially when offline.

I decided the bucket system wouldn't check any more boxes. Its functionality is already documented and implementing it would bring questionable performance improvements, unless the data set increases. The cluster solution simply outperformed my original expectations, so trying to improve it even more wouldn't tick anymore boxes on the rubric. The rubric is something that has my concern at the moment. Not because I think I haven't done enough, but I want to bring some extra enhancements to the UX, something that was lacking a bit at the moment.

#

### The offline history list - Always accessible
So I choose to build a history list that also works offline. For me this fits the user scenario very well. It's not only important that the web app is reliable, but also accessible. Making it accessible in environments where you can't rely on (fast) internet is an important feature for me. This would mean the web app also works well when you are abroad. This scenario is a very realistic scenario to use our web app anyway, because you might carry medicines with you where you want to find the leaflet for quickly.

#

### Last client demo with feedback
Today was also the last day we received feedback from the client, so I pitched the new idea to add a history list which is also available offline. he liked that idea a lot. Making the scanned medicines available to the user was a bonus assignment from Frank, but also making it available offline was a perfect enhancement.

#

### How to design for dynamic offline data
When you are offline I need to think of what that really means for designing offline functionality. I came up with the following list:

#### What I can't do
- I can't reach the server at all.
- I can't render pages using SSR
- I can't assume you can go to a different route, because that page might not be cached.
- I can't reach any JS files delivered by CDN
- The service worker can only cache static pages so rendering the data via SSR and then saving it to the cache would mean it can't be updated again.

#### What I can do:
- Cache necessary JS files
- Cache the homepage immediately as part of the CORE cache, this means you can always go to the homepage
- Use client side rendering to render the cards that way, instead of SSR. I do also need to cache the client side template engine to make this work offline
- Use local storage as my data source to render the cards from

#

### Local storage
After knowing what I can and can't do when offline I began writing the scripts to add searched items to your local storage. I choose to finish it somewhere in the next 2 days.

#

### Presentation to De Voorhoede
De voorhoede always has an event on Fridays where they show off what projects they are working on to other colleagues. We were invited by Frank and Declan to show our own medicine scanner to De Voorhoede team. This was quite valuable to them, because this whole case was all about trying to find a better solution to their previous medicine scanner that worked via bar codes, and gave false positives.

At first, I didn't realize how many people were present in the meeting. The UI only shows 10 people, but after a while I figured the amount of people that were watching was much larger, because you can expand the UI so it shows everyone. The entire screen filled up with people, including a stream that was turned on in the office itself where more people were watching the stream.

Here you can see a screenshot from the event. Damian an I presented our cluster algorithm using Damians flow chart.
<img width="1440" alt="Screenshot 2020-06-12 at 17 07 01" src="https://user-images.githubusercontent.com/33430653/85931126-535d2180-b8c2-11ea-9be8-03e3b5a7ebe5.png">

#

#### Response from De Voorhoede
Anne said our presentation was very clear and he was impressed with how detailed our solution was. It had some very clever optimizations that improved the performance and reliability. He did have a question about the recursive nature of our OCR scanner. He wondered if this would be running for maybe 10 minutes the app could crash because we kept saving the base64 string in a new variable. We explained we didn't. De base64 string is quite large and so we always overwrite the last value, until it has found a result.

---

## Sunday
I committed to have the offline functionality working this weekend, so I could focus on the documentation next week.

### How it works
#### Location
I can't use another route for the history list, because that page might not be in the cache yet. Putting it on the homepage makes the most sense then, because that page is always cached. The medicines are therefore rendered on the notification element, but will remain hidden until the user has clicked the button to show the history list. 

#

#### Rendering
I use a client side template engine (I also used in WAFS) to render the cards, called tiny-mustache. I cache the library to make it available offline. Just like express-handlebars I use for SSR, this libaray is also based on mustache, so both templates looks similar and I don't need to modify the cards template too much.

#

#### Data
I render the cards using data from local storage. Keep in mind that the homepage is always cached without history list and I am using JS to populate the list using the data from local storage.

#

#### Why it works offline
Because the JS files are cached, I can dynamically insert data into the list from local storage on the homepage (which is also always cached). No internet is required to fetch other files or data.

#

<details>
<summary>Local storage - snippet</summary>

```
const storage_controller = {
  add: (collection, medicine) => {
    storage_controller.get(collection) 
      ? storage_controller.update(collection, medicine) 
      : storage_controller.set(collection, medicine)
  },
  get: (collection) => localStorage.getItem(collection),
  set: (collection, medicine) => localStorage.setItem(collection, JSON.stringify(medicine)),
  update: (collection, medicine) => {  
    const storage_items = [].concat(JSON.parse(storage_controller.get(collection)))

    if (!storage_items.find(m => m.id === medicine.id)) {
      storage_items.push(medicine)
      storage_controller.set(collection, storage_items)
    }
  },
  clear: collection => localStorage.removeItem(collection)
}

const fetcher = id => {
  return fetch(`https://hva-cmd-meesterproef-ai.now.sh/medicines/${id}`)
    .then(res => res.json())
}

const medicine_cards = document.querySelectorAll('.card')

// save medicine to local storage on button click
medicine_cards.forEach(card => {
  const id = card.getAttribute('data-id')
  const chk = card.querySelector('.card__details-checkbox')
  const del = card.querySelector('.card__actions__delete button')

  chk.addEventListener('click', async () => {
    if (chk.checked) {
      const medicine = await fetcher(id)
      const collection = 'searched'

      storage_controller.add(collection, medicine)
    }
  })

  if (del) {
    del.addEventListener('click', () => {
      const collection = 'searched'
      const storage_items = [].concat(JSON.parse(storage_controller.get(collection)))
      const notification_element = document.getElementById('history-notification')  
      const item_counter = notification_element.querySelector('#history-count')
  
      if (storage_items) {
        const new_list = storage_items.filter(medicine => medicine.id != id)
        storage_controller.clear(collection)
  
        new_list.forEach(medicine => {
          storage_controller.add(collection, medicine)
        })  
        
        card.parentElement.remove()
        item_counter.textContent = new_list.length

        if (new_list.length === 0) {
          notification_element.classList.add('is-hidden')
        }
      }
    })
  }
})
```
</details>

#

<details>
<summary>History list - snippet</summary>

```
const details_checkboxes = document.querySelectorAll('.card__details-checkbox')
const get_storage = collection => localStorage.getItem(collection)
const notification_container = document.getElementById('notification-container')
const cta_headers = document.querySelectorAll('.cta')
const cta_bottom_header = document.querySelector('.cta-bottom-header')
const online = window.navigator.onLine

// template for rendering history component
const template = `
{{#History}}
<li>
  <article class="card -history" data-id="{{id}}">
    <header class="card__header">
      <h2>{{name}}</h2>
      <small>{{registrationNumber}}</small>
    </header>

    <ul class="card__actions">
      <li class="card__actions__delete"><button class="btn-quartiary">Verwijderen</button></li>
      <li class="card__actions__details">
        <label for="{{id}}_select_med" class="card__details-toggle">Info</label>
        <input id="{{id}}_select_med" class="card__details-checkbox" type="checkbox">

        <div class="card__details">
          <header class="card__details__header">
            <h2>{{name}}</h2>
            <small>{{registrationNumber}}</small>
          </header>

          <div class="card__details__info">
            <h2>Actieve Ingredient(en)</h2>
            {{^activeIngredient}}
              <span>{{activeIngredient}}</span>
              {{else}}
              <span>Geen actieve ingrediënten gevonden</span>
            {{/activeIngredient}}

            <h2>Gevonden bijsluiters</h2>
            <ul class="leaflet-list">
              <li>
                <a href="#">
                  <i class="icon-next"></i>
                  Bijsluiter (PDF)
                </a>
                <small>Gevonden op <a href="https://www.apotheekkennisbank.nl/geneesmiddelen/bijsluiters/zoeken">apotheekkennisbank.nl</a></small>
              </li>
            </ul>

            <label for="{{id}}_select_med" class="card__details-toggle -active">
              Sluit venster
            </label>
          </div>
        </div>
        <div class="filter"></div>
      </li>
    </ul> 
  </article>
</li>
{{/History}}
`

checkNetworkStatus()

if (localStorage) {
  const notification_element = document.getElementById('history-notification')

  if (get_storage('searched') && notification_element) {
    const storage_items = [].concat(JSON.parse(get_storage('searched')))
    const item_count = storage_items.length;
    const history_toggle = document.getElementById('show-history')
    
    notify_user(item_count, notification_element)
    populate_history_list(storage_items)

    history_toggle.addEventListener('click', () => {
      const notification_container = document.getElementById('history-notification')
      const history_container = document.querySelector('.notification__history-container')
      notification_container.classList.toggle('-expanded')
      history_container.classList.toggle('is-hidden')

      history_container.classList.contains('is-hidden') 
        ? history_toggle.textContent = 'Toon zoekgeschiedenis'
        : history_toggle.textContent = 'Verberg zoekgeschiedenis'  
    })
  }
}

function notify_user (item_count, notification_element) {  
  const item_counter = notification_element.querySelector('#history-count')

  notification_element.classList.remove('is-hidden')
  item_counter.textContent = item_count
}

function populate_history_list(storage_items) {
  const render_data =  { History: storage_items }

  renderHistoryItems(template, render_data)
}

function renderHistoryItems(template, data) {
  const output = mustache(template, data)

  const insertContainer = document.querySelector('.notification__history-container')
  insertContainer.insertAdjacentHTML('beforeend', output)
}

// check network an display notification when offline
function checkNetworkStatus() { 
  if (online) {
    displayOnline()
  } else {
    displayOffline()
  }
}

function displayOnline() {
  if (cta_headers) cta_headers.forEach(header => header.classList.remove('is-hidden'))
  if (cta_bottom_header) cta_bottom_header.classList.remove('is-hidden')
  if (notification_container) {
    notification_container.classList.add('is-hidden') 
  }
}

function displayOffline() { 
  if (cta_headers) cta_headers.forEach(header => header.classList.add('is-hidden'))
  if (cta_bottom_header) cta_bottom_header.classList.add('is-hidden')
  if (notification_container) {
    const message_element = notification_container.querySelector('span')
    if (message_element) message_element.textContent = 'U bent offline, maar wees gerust u kunt nog wel uw zoekgeschienis bekijken.'

    notification_container.classList.remove('is-hidden') 
  }  
}

window.addEventListener('online', () => {
  displayOnline()
})

window.addEventListener('offline', () => {
  displayOffline()
})
```
</details>

#

### The result
![](https://user-images.githubusercontent.com/33430653/84892649-3d6b8780-b09e-11ea-90be-f5194403ac5e.gif)

---

## Conclusion
This week I needed to squash a critical bug. It took much more time then I expected, but I learned something new about MongoDB. I've never tried to make a relational database using mongoDB before and after this week I finally know how to do that. The bug was the last little piece I needed to understand in full.

After that everything I did was about improving the UI as much as I could. I like the new little features and I am especially proud of the offline history list. Something I have never done before, and it was fun to find a solution to make it work dynamically offline.

Next week there is room for some small improvements, but in terms of main functionalities this is what I have done for this project. I didn't add complexity just for the sake of complexity, although it might sometimes feel that way. I think each feature is a different piece of the puzzle. They all add up in creating an app that can challenge Voorhoede's previous solution.