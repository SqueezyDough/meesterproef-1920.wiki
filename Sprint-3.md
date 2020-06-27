## Sprint goal
> This sprint was all about implementing the cluster model from last week and giving the design a refresh.

## Monday
I had my first day off.

---

## Tuesday
### Creating unique clusters
Lots off medicines only differ in milligrams or amount of tablets. there is little difference in Paracetamol 20 tablets and Paracetamol 40 tablets. That's why I group them together into clusters. When searching for Paracetamol, other Paracetamol can be quickly compared when they are grouped together to try to find the right one.

#

#### Looking at the first word
When looking at the data I saw that lots of medicines can be grouped together by only looking at the first word in the name. I decides that this was the primary way to group medicines together and look for edge-cases later.

#

__First results__

![bind-on-include-word-in-fullname](https://user-images.githubusercontent.com/33430653/85924341-06f9ed80-b892-11ea-9ce5-f495039c1571.png)

#

#### Writing cluster rules
Sometimes a medicine also has a brand name, but is also practically the same if compared with the same medicine from other brands, like C1000 Paracetamol or Albert Heijn Paracetamol. Looking at the first word would get us very weird cluster names. Albert Heijn Paracetamol became Albert for example. I've come up with the idea to add different rules a cluster should follow when it is created.

<details>
<summary>Cluster rules - code explanation</summary>

This code snippet takes the first word in a name and looks if there is a rule form that. If so, change the first word to the preferred identifier.
```
 rules: async name => {
    const CLUSTER_RULES = JSON.parse(fs.readFileSync('./cluster-rules.json'))

    let identifier = name.split(' ')[0]

    CLUSTER_RULES.forEach(rule => {
      if (rule.subscriptions.includes(identifier)) {
        identifier = rule.preferredIdentifier
      }
    })
}
```

#

__Rules json file__

The ruls json file contains keywords in the form of subscriptions. When the fisrt word match on that it takes the preferred identifier.
```
[
  {
    "preferredIdentifier": "A. Vogel",
    "subscriptions": [
      "A.",
      "A.Vogel"
    ]
  }
]
```

Ive later improved the code by just looking at the keyword in the fullname. It doesn't matter anymore whether it is the first word or the last. The code now takes the first word by default and if it finds the keyword it takes the preferred identifier.
```
rule.subscriptions.forEach(subscription => {
   if (identifier.includes(subscription)) {
       console.log(`Found rule: ${identifier} -> ${rule.preferredIdentifier} from subscription ${subscription}`)
       identifier = rule.preferredIdentifier  
   }
})
```
</details>

#

### Cluster optimization results
When adding clusters and applying cluster rules I went from __18.000+__ unique medicines to __4.200__ clusters. This makes it much easier to search through.

![take-first-word-or-sub](https://user-images.githubusercontent.com/33430653/85924318-de71f380-b891-11ea-8da7-c659a17ae3ea.png)

---

## Wednesday
### Code review
> Question: How can you add certainty when showing results to the user?

Last week I had the idea to create relations to clusters that have similar names. This added feature basically adds __a network of clusters that have name similarities__. This is important, because many medicine names are very similar and can easily be mistaken by just looking at the OCR output.

I've discussed how I can add certainty to a cluster when searching for it. We've talked about this idea from last Friday. Originally I wanted to do this for all clusters, but Laurens said it would be enough to do it for only the ones that look similar.

I asked if it was better to bind the clusters when the first user searches fot the cluster or do all of it before the app goes live. Laurens said it would make sense to do this before the app goes life so the user doesn't have to wait on that. Binding clusters is a really intensive task for the server so I think that is a good idea.

Laurens also said it was good to have a list of clusters that do not scan very well, so you can improve on it later.

#

### Bind similar clusters
After talking to Laurens I tried to bind the clusters that were similar.
When we match with a cluster that has relations to other clusters we know that these medicines names are looking very similar and we can show the user that there are multiple options that could match with the scanned medicine.

### String similarity
I've used the NPM package [String similarity](https://www.npmjs.com/package/string-similarity) to compare cluster names. The function takes a name and an array as its arguments. It will try to look for similarities in the array using the provided string and returns it as a percentage.

<details>
<summary>Binding clusters - snippet</summary>

This function looks at a cluster name. Every other cluster that matches above 59% will be added to the similarClusters property of that cluster and then the cluster will be updated in the database.

```
async function bindSimilarClusters(names) {
  const clusters = await clusters_controller.all()
  const cluster_names = [...names]

  clusters.forEach(cluster => {
    const clusters_exclude_self = cluster_names.filter(name => name !== cluster.identifier)
    const matches = string_similarity.findBestMatch(cluster.identifier, clusters_exclude_self)

    matches.ratings.forEach(async rating => {
      if(rating.rating >= .60) {      
        const matched_cluster = await clusters_controller.findByIdentifier(rating.target)

        clusters_controller.bind(cluster._id, matched_cluster._id)
        clusters_controller.populate(cluster._id)
      
        return rating
      }
    })
  }) 
}
```

#

__Updating the cluster__

```
bind: (source_id, target_id) => {
    try {
      console.log(`binding ${source_id} => ${target_id}`)
      
      SCHEMA.findOne({ _id: source_id }, (err, cluster) => {
        cluster.similarClusters.push(target_id);
        cluster.save();
      })
    } catch(err) {
      console.log(err)
    }   
  },
```

#

__Populating the cluster__

```
 populate: id => {
      SCHEMA.findOne({ _id: id })
      .populate('Cluster')
      .then((result) => {
        console.log(result)
      })
      .catch((error) => {
        console.log(error)
    })
  },

```
</details>

#

<details>
<summary>Entire clusters controller - snippet</summary>

```
import fs from 'fs'
import string_similarity from 'string-similarity'
import * as mongoose from 'mongoose'
import * as model from '../../models/cluster.model'
import * as data from '../data.controller'

const SCHEMA = mongoose.model('Cluster', model.cluster_schema)

export const clusters_controller = {
  all: () => {
    return SCHEMA.find({}).lean()
      .then(clusters => clusters)
  },

  create: identifier => {
    return new SCHEMA({
      identifier: identifier,
      certaintyIndex: 0,
    })
  },

  save: cluster => {
    cluster.save(err => {
      err ? console.log(err) : console.log(`saved: ${cluster.identifier}`)
    })
  },

  findByIdentifier: name => {
    return SCHEMA.findOne({ identifier: name }).lean()
      .then(cluster => cluster)  
  },

  bind: (source_id, target_id) => {
    try {
      console.log(`binding ${source_id} => ${target_id}`)
      
      SCHEMA.findOne({ _id: source_id }, (err, cluster) => {
        cluster.similarClusters.push(target_id);
        cluster.save();
      })
    } catch(err) {
      console.log(err)
    }   
  },

  populate: id => {
      SCHEMA.findOne({ _id: id })
      .populate('Cluster')
      .then((result) => {
        console.log(result)
      })
      .catch((error) => {
        console.log(error)
    })
  },

  rules: async fullname => {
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

    return identifier
  },

  reset: async medicines => {
    await data.dropCollection('clusters')
  
    let unique_medicine_names = new Set()
  
    await medicines.forEach(async medicine => {
      const preferredIdentifier = await clusters_controller.rules(medicine.title)
  
      unique_medicine_names.add(preferredIdentifier)   
    })
  
    unique_medicine_names.forEach(uniqueName => {
      const cluster = clusters_controller.create(uniqueName)
      clusters_controller.save(cluster)
    })

    bindSimilarClusters(unique_medicine_names)
  }
}

async function bindSimilarClusters(names) {
  const clusters = await clusters_controller.all()
  const cluster_names = [...names]

  clusters.forEach(cluster => {
    const clusters_exclude_self = cluster_names.filter(name => name !== cluster.identifier)
    const matches = string_similarity.findBestMatch(cluster.identifier, clusters_exclude_self)

    matches.ratings.forEach(async rating => {
      if(rating.rating >= .60) {      
        const matched_cluster = await clusters_controller.findByIdentifier(rating.target)

        clusters_controller.bind(cluster._id, matched_cluster._id)
        clusters_controller.populate(cluster._id)
      
        return rating
      }
    })
  }) 
}
```
</details>

---

## Thursday
### Design review
> Question: Ideas for feedback when scanning

Many things could go wrong when scanning. The user environment also plays a big role when scanning a medicine because you are using the camera, so I asked if there were good examples out there for giving feedback and error handling.

I got the suggestion to look at QR scanners, because these also scan codes. I don't think it is the best example however, because the technology is far more accurate and reliable. Scanning QR codes is really fast nowadays, even when the image is blurry, but it was still worth to look at.

Because the environment plays such a huge role, I could add tips the user can see when the scanning takes longer than expected.
Vasilis also said I could use the the data from a medicine that is not scanning well to update the algoritm. This was something I already was thinking about.

#

### Populate clusters
the last step I had to do with thee clusters is to populate them with medicines. I already had unique clusters that were most;y based on the first name of a medicine, but the most crucial part is to actually populate them, so we can search medicines using the cluster model.

<details>
<summary>Populate clusters - snippet</summary>

This was the first iteration of this function and it wasn't optimal. The idea of this function is that it tries to find a cluster that best matches the medicine name. It had its problems both when populating as with saving it to the database, but it worked for most cases.

```
async function addMedicinesToClusters(cluster_names, medicines) {
  medicines.forEach(async medicine => {
    const preferredIdentifier = await clusters_controller.rules(medicine.title) 
    const compared_names = string_similarity.findBestMatch(preferredIdentifier, cluster_names)
    const best_matched_cluster_name = cluster_names[compared_names.bestMatchIndex]
    const matched_cluster = await clusters_controller.findByIdentifier(best_matched_cluster_name)

    clusters_controller.addMedicine(matched_cluster._id, medicine._id)
  })
}
```
</details>

#

### Data life cycle diagram (DLC)
I created a DLC so we could better explain our solutions to the client and it provided important information for the readme.

![DLC](https://user-images.githubusercontent.com/33430653/84509290-c57b1700-acc3-11ea-8bc8-447721836c55.png)

I sat down with Damian to map all the important functions in detail.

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
---

## Friday
Our approach for our assignment has had a mainly technical focus. After I've finished the back-end for the most part (although not entirely without bugs) and Damian finished most of the OCR worker on the client, it was time to update the UI to better translate all the stuff we had made. I created some new designs to improve the experience for the user.

<details>
<summary>Old homepage- image</summary>

The old design had almost no imformation on it and didn't inform the user about the usage of the medicine scanner. This was also mentioned by the client. I've made some improvements to better inform our users.

![old](https://user-images.githubusercontent.com/33430653/83313152-3e369980-a215-11ea-87a9-30e60881a499.png)

</details>

#

<details>
<summary>New homepage- image</summary>

![](https://user-images.githubusercontent.com/33430653/85925316-ef256800-b897-11ea-9af9-3fa047902b26.png)

__CTA__

For the new design I refactored the dotted background so it only covered the Call to action part of the website. This section is supposed to stand out and so it also has custom buttons that look like you are scanning something.

__History__

Our client had a wish to make the web app remember the scanned items, so the user can later view them again easily. I made a notification on the top of the page, so the user sees the history immediately.

__Usage__

The rest of the page is dedicated to explain the usage of the scanner. There are 2 ways to search for information; Scanning or manual searching. I've used some dummy images here as a placeholder. Next week, or the week after that I want to make real screenshots form the actual prototype.

__Bottom CTA__

In a course Commercial design I learned to repeat the CTA on the bottom of the page to clearly communicate happy-flow continuation.

</details>

#

<details>
<summary>Scanner results - image</summary>

![perc](https://user-images.githubusercontent.com/33430653/85925643-0e24f980-b89a-11ea-98bc-8b63813c4114.png)

__Header__

You see that I use the same styling for the CTAs from the homepage here as the header to create a more coherent design.

__Results__

I've also updated what you would see when you have scanned an item. On the top you would see what the OCR scanner has scanned. I wanted the app to always be suggestive instead of definitive, because we can't fully rely on the OCR scanner. This would mean I would always ask if the top shown medicine is the correct one and show other options that are also close to the top result. I've included percentages so the user would know how well it has matches with the OCR output.

</details>

### Refactoring homepage
The last thing I've done is to start refactoring some code on the base CSS files to implement the design refresh.

---

## Conclusion
### Clusters
This week was mostly dedicated to the cluster model. If I pulled this off we had little to worry about for the last full week. The cluster model was a great success. I went from 18.400 medicines to 4.200 clusters in the end. I didn't expect such an improvement and it questioned the gains a bucket model could provide. I haven't really set my mind on that. It's not the most difficult thing to build, but I could also do other things that would be more meaningful for the user experience. There is definitely some extra time to do either one.

#

### DLC
#### Complexity
The DLC was tricky. When I created a DLC for RTW I could just copy and paste the events, because both the client and the server functions were just in a single file. This app is much more complex and it was hard to deal with that complexity. Data like clusters and medicines can be used on both the client, server and database, so I just defined it once in the DLC and show that the server is also using buckets for example.

#### Functions
I've limited the amount of functions in the DLC itself and chose to display them seperately. In the DLC you only see the main `wrapper` functions so you know when a medicine is searched and via which technology.

#

### Design refresh
I'm also very satisfied with the design refresh. The feedback I've got from both the teachers and the client are now thought out in the design. All I have to do is to write the code.
