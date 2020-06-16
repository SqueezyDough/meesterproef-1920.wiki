## Entity Relationship Diagram (ERD)
We've set up a relational database using MongoDB and Mongoose that enables us to create a richer data structure than was possible with a simple JSON file stored on the server. We've added 2 extra collections beside medicines to optimize the lookup speed and improve reliability.

![](https://user-images.githubusercontent.com/33430653/84755393-e8f2da00-afc1-11ea-9d3c-8971211958a6.png)

### Medicines
Medicines contain information about a specific medicine. We've added a property `confirmations` where we can keep track of how many times a medicine is searched for.

### Clusters
We've noticed that lots of medicines are practically the same, and only differ in brand or milligrams. These medicines are scattered throughout the database. If I wanted to get a list of all Paracetamol I have to search through the entire data set. We thought this could be improved if we would group them into __clusters__.

#### What are clusters?
Clusters are a collection of medicines that each have a cluster identifier. For example, Someone is looking for C1000 Paracetamol, 500 mg. Paracetamol here is the cluster identifier and contains all medicines with the name Paracetamol.

#

#### How clusters are created
##### Creation
Clusters are created from a list of all medicines. We've noticed that in 90% of cases the first word in the full name of a medicine, like `Paracetamol. 500mg`, is actually the name of the medicine. From this first word we create a unique list of cluster names. From this unique names list we first create empty clusters and fill the identifier property.

#

##### Cluster rules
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

##### Population
All clusters have already been created an populated with the corresponding medicines. This is a very heavy process for the server to handle, because it will try to match more than 18,000 medicines into over 4,000 clusters. This was done so the server doesn't need to do extra work on runtime.

#

#### Similar clusters
We know from testing with the OCR that its output can not be 100% relied upon. Even when it tells you it is 100% certain, it still can see an i as an l. Simply said, __when someone tells you he/she is 100% certain about something, it doesn't mean it is therefore true__. It is a perception of reality and therefore inherently subjective. That also applies to our OCR worker and that's also why all our output to the user is __suggestive__ and not definite.

To mitigate this problem, we've added a similarClusters property to each cluster. When creating the clusters, we look if a cluster name also looks like another cluster name. If they are 60% comparable, they add relations to each other. This creates a network of clusters that have similar names.

This gives us a powerful tool when searching for a cluster name. When we find the `Paracetamol` cluster in our database we can do a second check if it has any other cluster that could also be the result that the user is looking for.

Simply said, we cannot be certain that the best result is in fact the result that the user is looking for, so we choose to show other matching options as well. Because this is saved in the property `similarClusters`, we can do so quickly without having to find similar clusters on runtime. Again comparing cluster names takes a heavy load on the server, especially on Heroku, so we did all the work beforehand. Just to give you an insight, that took about 10 minutes to populate clusters and find similar clusters, and we had to find a fix for saving the relations, because the database couldn't handle so many sequential writes.

#

#### Further optimization
Grouping medicines into clusters gave us a big improvement in terms of the data structure. We've reduces the amount of items to search through from 18,400 to 4,200 clusters, and this can be optimized even more. 

Currently we use the cluster rules file to filter brand names. This is handwork and therefore not optimal. It would be better to link this with an external API that we can search through to get the cluster identifier. 

#

### Buckets
Buckets is a conceptual model we've explored to optimize the search time even more. Buckets are a collection of clusters. Each bucket has a tier number. The tier number decides which bucket will be searched in first. Bucket tier 1 will be looked at first. When no matching cluster is found, it will search in the second bucket tier, etc. 

Every bucket has a fixed amount of records it can hold. By design, the first bucket is the smallest and every bucket after grow in size exponentially. That means that the first bucket will also be the fastest to search through.

Clusters are ranked by the total confirmations it has for each medicine it contains. Once a day these clusters will be re-ranked, changing lesser searched clusters to a lower bucket tier and higher searched clusters to a higher tier.

#### Offline enhancement
The first bucket tier provides a clear and small data set of most searched items. This is perfect to save on the users device, so it can still search medicines while he/she is offline or improve the lookup speed even more.


