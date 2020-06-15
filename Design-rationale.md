## Introduction
### Problem definition
#### History
[De voorhoede](https://www.voorhoede.nl/nl/) has built an application for a client named Medkit that can scan barcodes to get information about a medicine. From testing, this solution wasn't fully reliable. It can give false positives to the user. Because Consumer Medicine Information (CMI) leaflets contain sensitive information about medicine usage, CMIs should be accurate at all times. 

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

## Concept
Medscan gives people the ability to retrieve crucial information about their medicine either by scanning the box or by manual searching for the medicine name or registration number.
Medscan uses OCR (optical character recognition) in order to read text from an image, we then identify the usable words from the image which we can use to get a matching medicine
from our dataset.

------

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

------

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

------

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