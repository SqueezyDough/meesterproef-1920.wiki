## Introduction
### Problem definition
#### History
[De voorhoede](https://www.voorhoede.nl/nl/) has built an application for a client that can scan barcodes to get information about a medicine. From testing, this solution wasn't fully reliable. It can give false positives to the user. Because Consumer Medicine Information (CMI) leaflets contain sensitive information about medicine usage, CMIs should be accurate at all times. 

#### The assignment
Our client is looking for a better solution for their medicine scanner. They want to see if an application that uses Machine Learning (ML) or Deep Learning (DL) and Optical Character Recognition (OCR) gives more reliable results. 

They have asked us to research the OCR technology and built a new web app that implements it, so both solutions can be compared. The web app can stay conceptual, meaning the web app must be functional so both solutions can be compared. Making it work for just 3-4 medicines is sufficient to answer this question. A large data set is not required.

### Proposed solution
Our proposed solution can retrieve CMIs by scanning either the medicine name or registration number from the box. It uses a new data structure and ML to optimize performance and reliability.

------

## Team
This project was build by 2 students during the web development minor 19-20 at the University of applied sciences.

* [Leroy van Biljouw](https://github.com/SqueezyDough)
* [Damian Veltkamp](https://github.com/damian1997)

------

## Concept
Medscan gives people the ability to retrieve crucial information about their medicine either by scanning the box or by manual searching for the medicine name or registration number.
Medscan uses OCR (optical character recognition) in order to read text from an image, we then identify the usable words from the image which we can use to get a matching medicine
from our dataset.

#

### Screens

__Home screen__

Based on the requirements we knew we had to have at least 2 kinds of inputs in order to be able to say that everyone can use the application to find their medicine.
The main way of searching for your medicine would be scanning the medicine box either for the registration number or the name of the medicine, but not everyone has a
camera on their device so we decided to also implement a manual search that uses a text box. On the home page we tell the user the different ways of retrieving their
medicine information and that previously viewed medicines can be seen even when you are offline.

<details>
<summary>Home screen zero state</summary>

![home](https://user-images.githubusercontent.com/19706066/84655105-a2917280-af10-11ea-8d4e-137d7ae4f6b8.png)
</details>

When a user has disabled their javascript we notify the user that he is not able to use the scanner because this is all written with clientside javascript, we give the user a link
to the information he needs in order to turn on his javascript or the ability to perform the manual search.

<details>
<summary>Home screen javascript disabled</summary>

![home-nojs](https://user-images.githubusercontent.com/19706066/84655092-9f968200-af10-11ea-8cb1-62c30f3ea9b7.png)
</details>

After retrieving the information about a medicine the medicine will be stored in local storage of the user so the user can easily look back at its search history and even look up
these medicine when there is no Internet connection, this is really useful when the user is traveling and has no connection but still needs the information.

<details>
<summary>Home with search history</summary>

![home-searchhistory](https://user-images.githubusercontent.com/19706066/84655101-a1f8dc00-af10-11ea-9e80-d73c46129646.png)
</details>

#

__Scanner page__

On the scanner page we give the user some information about getting the best result from the scanner, we tel them 4 ways to improve the result.
* Make sure the name or registration number is clearly visible in the preview window
* Make sure there is good lighting
* Make sure there is as little useless text on the screen as possible
* Try to move as little as possible

<details>
<summary>Scanner page zero state</summary>

![scanner-empty](https://user-images.githubusercontent.com/19706066/84655112-a3c29f80-af10-11ea-96dc-3f8eb15ded9b.png)
</details>

When a user makes sure all 4 of these criteria are met he/she will get the best result and will get to see what the OCR has scanned that matched with a medicine in our dataset.
There are 3 possibilities:
1 The OCR scanned only the name of the medicine
2 The OCR scanned the name of the medicine and some additional words that may improve the search
3 The OCR detected a registration number prefix so it detects the registration number and searches in the dataset

The text highlighted in green is the main word or registration number that matched with a medicine from our set, the word highlighted with grey is a additional word that further improved the result but
is not the main key word.

<details>
<summary>Scanner page scanned text</summary>

![scanner-additionalwords](https://user-images.githubusercontent.com/19706066/84655109-a3c29f80-af10-11ea-8bbc-0896f0319999.png)

![scanner-rvg](https://user-images.githubusercontent.com/19706066/84655115-a45b3600-af10-11ea-8ff5-29189510e5ba.png)
</details>

#

__Overview page__

On the overview page the user can manually search for their medicine by either filling in the registration number or the name of the medicine.

<details>
<summary>Overview page filtered medicines</summary>

![overview-filtered](https://user-images.githubusercontent.com/19706066/84655264-f439fd00-af10-11ea-9184-d6d714da4f40.png)
</details>

When the user has found their medicine they can click to view more information and they will see the active ingredient of the medicine and a PDF file to the CMI (consumer medicine information) leaflet of the medicine.

<details>
<summary>Overview page detail overlay</summary>

![overview-overlay](https://user-images.githubusercontent.com/19706066/84655268-f734ed80-af10-11ea-87b8-c2d43e0d43b4.png)
</details>

------

## Design
### Colour scheme
Our colour scheme should provide enough options to differentiate in hierarchy while still providing enough contrast when they are combined for people who have a form of colour blindness.


__Primary colour - #1D1EFF__ 

![Rectangle 104](https://user-images.githubusercontent.com/33430653/84658104-a70c5a00-af15-11ea-8e6d-73cb37a5fb91.png)

Used for primary headings and when elements get `hover` or `focus`.

__Secondary colour - #0EE8B7__

![Rectangle 105](https://user-images.githubusercontent.com/33430653/84659028-120a6080-af17-11ea-8830-95d9ff87fa24.png)

Used for secondary buttons and as an accent colour to the primary colour.


__Tertiary colour - #EEEEEE__

![Rectangle 106](https://user-images.githubusercontent.com/33430653/84658122-aecbfe80-af15-11ea-9e84-d97d544dd116.png)

Used for tertiary buttons and as a background colour for lower hierarchy elements

__Attention colour - #FF3F36__

![Rectangle 107](https://user-images.githubusercontent.com/33430653/84658126-b1c6ef00-af15-11ea-9966-88f930f47a20.png)

Used for error messages and buttons that require more attention before an action in initiated by the user, like a delete action.

------

### Typography
We wanted a clinic font that would be easy to read and wouldn't be associated with different art styles or (sub)cultures.

<details>
<summary>See font styles</summary>

#

![fonts](https://user-images.githubusercontent.com/33430653/84663122-03bf4300-af1d-11ea-9f00-49e776a7f3be.png)

#

__Headers - Avenir Next Md, 36px__
Headers are blue to improve visual hierarchy.

__Subheaders - Avenir Next Md, 24px__
Subheaders are a bit smaller and black, but stand out from the body text

__Body text - Avenir Next Regular, 19px__
Body text is often 16px, but we want to make it slightly bigger to make it better readable for people who are visually impaired. 

</details>

#

### Buttons
In our button design we distinguish them between buttons that are relevant to scanning/searching medicines and buttons that perform an action on a found medicine.

#

#### Scanning/searching button design

__Primary button__

![btn p](https://user-images.githubusercontent.com/33430653/84663090-fa35db00-af1c-11ea-9c29-90dd78324fa1.png)

Our primary button design has bigger bounding boxes and uses the primary and secondary colours from our colour scheme.

__Secondary button__

![btn-s](https://user-images.githubusercontent.com/33430653/84663089-fa35db00-af1c-11ea-9a21-124e4ab9dcfe.png)

Our secondary button design has smaller bounding boxes and uses a dimmed colour scheme

__Hover/focus state__

![btn-t](https://user-images.githubusercontent.com/33430653/84663086-f99d4480-af1c-11ea-88a7-43b0f35fb150.png)

Our hover/focus design has an animation that changes the bounding box to indicate a focus on the text.

#

#### Default button design

![default-buttons](https://user-images.githubusercontent.com/33430653/84663071-f43ffa00-af1c-11ea-8588-af92a598d115.png)

Our default buttons fit a more traditional form factor to indicate basic usage like requesting more information about a medicine.

#

### Logo
For the logo we tried to implement a scanning like effect and make it look like a capturing device, we did this by putting bounding box corners
around the name of our application that indicates that its being captured by a camera. To mimic a scanning effect we started playing around with
putting a white bar over the words to make it look like a scanning bar. We had to make sure the text was still readable so we tried some variations with different positions of the white bar.
In our first iteration we put the bar over the middle part of the E, this made it look like Mcdscan. We decided that it was best to put the bar a bit lower so the user is able to see all the characters clearly.

<details>
<summary>Final logo and favicon</summary>

![logo](https://user-images.githubusercontent.com/19706066/84660048-97424500-af18-11ea-9ad1-6978a470e2ad.png)
</details>

For our favicon we had limited space so we decided to only display the letter M with the scanning white bar, we did this because the logo otherwise wouldn't be readable or be stretched.

<details>
<summary>Favicon</summary>

![favicon](https://user-images.githubusercontent.com/19706066/84660054-98737200-af18-11ea-8238-1ab79d50087d.png)
</details>

------

## Application
### Technologies used
__Algoliasearch__

Used for search functionality, implemented inside the overview page and scanner page when scanning registration number.
##
__Express__

Used as our node backend server.
##
__Express-handlebars__

Used as our serverside rendering template engine.
##
__Handlebars__

Used to compile html templates to send as response value.
##
__Mongodb__

Used as our database where we store medicines and compile medicines into clusters.
##
__Mongoose__

Used to do object modeling for our mongo database.
##
__String similarity__

Used to check for similarities in strings to get a best match.
##
__Mustache__

Used as a client side template engine that renders medicine history cards even when the user has no Internet connection.
##
__Gulp__

Used as a compiler for SASS, JS and HTML.
##
__Tesseract__

Used as our OCR.