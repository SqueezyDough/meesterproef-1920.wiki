## Sprint goal
> Write Design Rationale and last fixes

## Monday
### Mockups
Since the web app is finished I can replace the dummy images on the homepage to real screenshots.

#### Homepage with new mockups
![hp](https://user-images.githubusercontent.com/33430653/84889533-4dcd3380-b099-11ea-8554-952c835b9302.gif)

#

### Design rationale 
I've spent the rest of the day to write chapters for the design rationale.

---

## Tuesday
### Design rationale
Wrote more chapters for the design rationale. Design rationale done for 90%.

#

### Functions data life cycle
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

## Wednesday
### Last fixes
Today is the last day for this course. We encountered some last bugs an I did an optimization that would minify HTML.

#

### Made gifs
I created some GIFs for both the design rationale and the readme. You've already seen most of them if you read this.

#

### Last additions to design rationale
I wrote some last additions for the design rationale.

#

### Preparations for presenting our web app
The last thing I did is to prepare what and how we would present our web app for Thursday and Friday. Frank already knows almost everything about our web app, but I do have the new offline history list to show him. We wanted to keep our presentation for Friday as simple as possible. We only wanted the show what the user will see and wouldn't get much into detail about the back-end. With the time we've gotten it didn't make much sense to explain the entire cluster and bucket system, unless someone from the audience asked about the data structure , we can shortly explain it.

---

## Conclusion
This week was more about some last fixes and writing the design rationale. It was important the web app looks finished when we are presenting it to the client and our fellow students. I think I've both pulled of a quality web app and a quality design rationale that explains the web app very well.