## Tuesday

- Apply rules from json file

### First optimization:
Read first word and apply rules
From 14.400 to 4000

Snippet to create clusters on first name
```
if (rule.subscriptions.includes(identifier)) {
      console.log(`Found rule: ${identifier} -> ${rule.preferredIdentifier}`)
      identifier = rule.preferredIdentifier  
}
```

Improved to just look at the word in a string
```
rule.subscriptions.forEach(subscription => {
   if (identifier.includes(subscription)) {
       console.log(`Found rule: ${identifier} -> ${rule.preferredIdentifier} from subscription ${subscription}`)
       identifier = rule.preferredIdentifier  
   }
})
```

Take first word or sub
```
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

