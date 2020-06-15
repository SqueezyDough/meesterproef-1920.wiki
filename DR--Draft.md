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





