## Sprint goal
> This sprint was all about implementing the cluster model from last week.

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

- create wireframes
- Change homepage UI

