## Sprint goal
> This sprint was all about implementing the cluster/bucket model from last week.

## Tuesday
### Creating unique clusters
Lots off medicines only differ in milligrams or amount of tablets. there is little difference in Paracetamol 20 tablets and Paracetamol 40 tablets. That's why I group them together into clusters. When searching for Paracetamol, other Paracetamol can be quickly compared when they are grouped together to try to find the right one.

#### Looking at the first word
When looking at the data I saw that lots of medicines can be grouped together by only looking at the first word in the name. I decides that this was the primary way to group medicines together and look for edge-cases later.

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

### Cluster optimization results
When adding clusters and applying cluster rules I went from __18.000+__ unique medicines to __4.200__ clusters. This makes it much easier to search through.

```

## Wednesday
- Match similar clusters
- Add reset to cluster functions

Second optimization
- Read subscription and check in full name


# Thursday
- Populate clusters with medicines
- Create DLC

- Friday
- create wireframew
- Change homepage UI

