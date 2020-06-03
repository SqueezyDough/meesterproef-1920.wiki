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


Second optimization
Read subscription and check in full name