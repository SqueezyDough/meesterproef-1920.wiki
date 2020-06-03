## Monday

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


Second optimization
Read subscription and check in full name