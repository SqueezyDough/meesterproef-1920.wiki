> ### For this sprint I want to express some BIG THANKS to my rubber duck @Damian for listening and sometimes squeak some criticism while I unleashed my terrible machine learning algorithms on him.

------

Maandag
- Client demo
- Fix service worker. html cache sloeg geen pagina's op.
- API controller
- Overview page

#### What was good
The client was very surprised with how much we had done in just one week. He liked that the scanner scans an image real-time (every 2 seconds).

#### What could be better
He said the feedback could be better. There currently is no loading state and you just see what the scanner has scanned. Nothing is matched with the API yet, so it doesn't give any real results. He also added it would be nice if you could actually see what text is being recognized real-time, like showing a border around the text.

He also said it isn't clear what the user should do here. There are no instructions or intro on the homepage. Both fair points. We explained that's definitely something we will be adding. For the first week we focused on getting the OCR to work.

Dinsdag
- Clean up code
- Add database with mongodb and mongoose

Wednesday
- Code review
- Discuss new data model with buckets and clusters
- Create ERD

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


