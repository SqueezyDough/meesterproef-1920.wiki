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
Wrote more chapters for the design rationale. Design rationale done for 80%.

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
- Made gifs for homepage
- Fixed sw bug where it would try to cahce cdn script
- minified HTML
- DR and Readme are pretty much done