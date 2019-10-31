## What we do last week:
* Tom: AddPostFragment functionality and documentation
* Zixing: FireBase Helper, Authentication, made User Class to Parcelable
* Andy: AddPostFragment functionality and basic UI elements
* Danish: Made MoodEvents Parcelable, MoodList Backend, Added things to FireBase
* Lefan: AddPostFragment UI and Spinners
* Than: Add delete button for OwnMoodList, Enable parsing of color id

## What we're going to do next week:
* Tom: Refactor functions, AddPostFragment Unit Testing
* Zixing: More functionality to FireBase, Photos storage
* Andy: View/Edit MoodEvent Activity
* Danish: Filtering MoodEvent in MoodList, update UML
* Lefan: NavBar Redesign, Intent testing, Profile page
* Than: Intent Testing, Update Storyboard

## Discussion:

Filtering:
Locally filter MoodEvents

Requests:
We would have a Request Document on FireBase that stores a key (shows whether the request is accepted or not), a requester and a requestee.

Photo Upload: 
Using Storage. Upload photo to Storage, take the URL associated with the photo and add the URL to the `photo` of MoodEvent. Then, use any library that can load image from a URL.