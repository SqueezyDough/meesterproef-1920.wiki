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

# Thursday
- Update sw: cache scripts, fonts, images and manifest
- Fix form no-js message on mobile

# Friday
- Meeting with client
- Store medicines in Local storage
- Began with history notification. doesn't show the data yet
- Presentation to De Voorhoede

# Sunday
- Finished offline history list