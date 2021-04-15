# Welcome to EECS441 F20 Last Minute iOS Crew wiki!
Below is our Project Documentation. Enjoy!

# Glossary
 - [Team Members and Contributions](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#team-members-and-contributions)
 - [Installation](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#front-end-installation-instructions)
   - [Frontend](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#front-end-installation-instructions)
   - [Backend](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#back-end-installation-instructions)
 - [Story Map](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#story-map)
 - [UI/UX](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#uiux)
   - [Main Menu](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#main-menu-view)
   - [Voice Collection](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#voice-collection-view)
   - [Speaker Identification](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#speaker-identification-view)
 - [API Design](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#API-Design)
 - [Back End Architecture](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#Back-End-Architecture)
 - [Markdown](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#markdown)

# [Team Members and Contributions](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
1. Jennifer Chou: contributed to the front-end development. Responsible for building the speaker identification scene and implemented the automatic voice detection feature.
2. Max Untrecht: contributed to back-end development, mainly focused on ensuring a functional voice recognition feature.
3. Aditya Tewari: contributed to back-end development. Responsible for setting up flask app/aws server and building a functional API. Also built the web interface in HTML and JavaScript.
4. Ryan Hertz: contributed to the front-end development. Responsible for creating/designing the UI/UX designs as well as contributing to the Results scene and Voice Identification Scene.
5. David Wang: contributed to the front end development. Responsible for developing the identification scene, voice collection scene, and community scene using Swift. 
6. Manu Srimat: contributed to back-end development. Responsible for building functional database to store information and assisted with API development.

# [Front End Installation Instructions](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
1. Clone the GitHub Repo master branch
2. Traverse to the "AlzAppV2" directory with your terminal and enter the command "pod install." Next, Open up "AlzAppV2.xcworkspace."
3. In Signing & Capabilities, select "personal team."
4. Either drag and drop the certificate titled "selfsigned.crt" in the outer most directory into your simulator or install it on your iPhone. For further instructions, please refer to https://eecs441.eecs.umich.edu/asns/lab0-chatter-backend#on-ios-simulator and https://eecs441.eecs.umich.edu/asns/lab0-chatter-backend#on-ios-device. 
5. Select the simulator (iPhone 11 recommended) or device which you'd like to build your app and build it (press play button). Make sure to connect your iPhone to your computer if you're building the app on your iPhone. 
6. If you're using the web app on your laptop/desktop, please get your device to trust "selfsigned.crt" too. A quick tutorial for OS X users could be found here: https://tosbourn.com/getting-os-x-to-trust-self-signed-ssl-certificates/
> ---

# [Back End Installation Instructions](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
Prerequisite: setting up an AWS instance and cloning the code from our git repo to the server. Instructions on how to do this can be found here https://eecs485staff.github.io/p2-insta485-serverside/setup_aws.html
### Deploy to AWS
1. open up terminal/bash
2. go to the directory which contains the public key, https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNotDeploy.pem , to ssh into AWS instance

    > $ ssh -i forgetMeNotDeploy.pem ubuntu@ec2-18-217-201-244.us-east-2.compute.amazonaws.com
3. kill old gunicorn processes

    > $ pkill -f gunicorn
4. start server

    > $ gunicorn -b localhost:8000 -w 2 -D forgetMeNot:app
5. visit public ipv4 address to see main page
> ---https://18.217.201.244/


### List of Python Modules/Tools Used 
appnope==0.1.0   
decorator==4.0.10    
numpy==1.11.3    
pexpect==4.2.1   
pickleshare==0.7.4   
prompt-toolkit==1.0.9    
ptyprocess==0.5.1    
Pygments==2.1.3   
python-speech-features==0.4   
scikit-learn==0.18.1   
scipy==0.18.1  
simplegeneric==0.8.1   
six==1.10.0  
sklearn==0.0  
traitlets==4.3.1   
wcwidth==0.1.7  
json==1.1.0

### List of CocoaPods used
[FDSoundActivatedRecorder](https://github.com/fulldecent/FDSoundActivatedRecorder)


# [Story Map](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
![](https://github.com/UM-EECS-441/lastminuteioscrew/blob/david/Storymap.png)
### Stage One
> #### ****Frontend:**** In our ****Voice Collection Scene**** an audio recording button allows for the collection of voice samples locally
> #### ****Backend:**** The addVoice API endpoint is called to fine tune our voice recognition model after receiving a POST request with a b64 encoded audio string
### Stage Two
> #### ****Frontend:**** In our ****Identification Scene**** the interface offers for automatic and manual voice recording and submission
> #### ****Backend:**** The getSpeakers API allows returns a list of existing speakers to the user for easier entry
>
### Stage Three
> #### ****Frontend:**** In our ****Identification Scene**** the UI displays the data of the speaker after retrieving it from API
> #### ****Backend:**** The identify API returns the name and relationship of the user after receiving a POST request with a b64 encoded audio string
>
### Stage Four
> #### ****Frontend:**** In the case where a speaker ****cannot**** be identified by the application an alert will appear on the current page to notify the user
> #### ****Backend:**** The identify API calculates a score for each identification determining how close the voice sample aligns with an existing user. A score below .5 (out of 1) will result in a failure.
> ---

# [UI/UX](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
Below is a simple UI/UX diagram of forgetMeNot

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/UserInterface.png" width="384" height="591.4575">

> ---

![](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/UserExperience.png)

We have 3 views for our app, which consists of main menu view/speaker identification view, voice collection view, and Community view.
We could navigate to voice collection scene and speaker identification scene from main menu.

### Source code Scenes
 - [Home Page](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/MainVC.swift)
 - [Voice Collection](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/CollectVC.swift)
 - [Community](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/CommunityVC.swift)
- [Audio](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/AudioVC.swift)
 - [Image](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/PhotoVC.swift)
 - [Results](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/ResultVC.swift)


## [Main Menu View](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)

When we launch our app, this is the first view we would see.

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/MainScene1.png" width="319.5" height="691.5">

As shown above, the main menu view consists of 
* a title for the application
* a button that would take you to the voice collection view
* a button that would take you to the speaker identification view
* a button that would take you to the community view

## [Voice Collection View](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)

When we click the left button (a square with a plus sign) in the main menu view we will then navigate to the voice collection view.

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/NewSpeaker.png" width="319.5" height="691.5">   <img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/ExistingUser.png" width="319.5" height="691.5">
   
[Link to source code](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/CollectVC.swift)
  > Notice that we would first land on **New Speaker** for our picker. When we are on **New Speaker**, the app would always prompt the user to type in `Name` (of the speaker) and `Relationship` (to the Alzheimer's patient) in respective boxes. On the other hand, if we scroll to any existing speaker, there would be no boxes.

* To add a voice clip, start recording your voice by clicking the Audio button on the Voice Collection Scene Above then the Record Button on the Audio Scene Below (left figure below).

* If you finish recording, click the stop button to stop recording (right figure below).
 
<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/Audios.png" width="319.5" height="691.5">   <img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/AudioRec.png" width="319.5" height="691.5">

[Link to Source Code](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/AudioVC.swift)

  > Users are able to examine their recording voices. Click the play, pause, fast forward 10 seconds, rewind 10 seconds buttons.
  >
  > Users are also able to delete the audio or re-record their voices.

* There is an option to also add an image for each of the users as well which is displayed in the images below

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/addPhoto.png" width="319.5" height="691.5">   <img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/imageChosen.png" width="319.5" height="691.5">

>---

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/addUser1.png" width="319.5" height="691.5">   <img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/voiceSubmission.png" width="319.5" height="691.5">

* Continue to submit your voice clip by pressing the **submit** button once the desired fields are filled out.

  > Notice that for **New Speakers**, the app wont allow you to click the submission button if you do not enter the `Name`, `Relationship`, and Audio fields as shown in the image below.

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/fieldMissed.png" width="319.5" height="691.5">

* After you submit the voice clip, the app would navigate to the main scene and reload the list of voice collection. If you click on the voice collection button you would see the updated voice collection.

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/newUserAdded.png" width="319.5" height="691.5">

* Additionally this new user should then be added to the community scene (left figure below).
* You can click on the images in the Community scene to display additional information for each registered person (right figure below).

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/newUserInCommunity.png" width="319.5" height="691.5">   <img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/communityClicked.png" width="319.5" height="691.5">

## [Speaker Identification View](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)

When we click the Microphone button (a circle with an exclamation mark) in the main menu view we will then navigate to the speaker identification view.

* To start identifying, press the microphone button (left figure below).
* When you finish, press the microphone button again (right figure below).
* Alternatively, we have added an automatic voice detection feature which will not require the user to manually click the buttons. 

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/MainScene2.png" width="319.5" height="691.5">   <img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/MainScene.png" width="319.5" height="691.5">

* After you finished identifying, our app would send the audio clip to the backend and wait for the result.
* If our app successfully identifies the speaker, the `Name` and `Relationship` fields will appear on the app (left figure below).
* If our app fails to identify the correct speaker, the user can select the **Not Correct?** button which will display the Alert provided in the image below.
> Note that this button will only be displayed when identifying a user and not in the community scene.

<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/newUserIdentified.png" width="319.5" height="691.5">   <img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/voicePhoto/notCorrectAlert.png" width="319.5" height="691.5">

[Link to source code](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/AlzAppV2/AlzAppV2/ResultVC.swift)




> ---
## [Web Interface](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
The web interface can be found at https://18.217.201.244/
The main purpose of the web interface for the consumer is to allow speakers to input a sample of their voice without needing to use the patient's IOS device. Additional use cases of the web interface were to verify our voice recognition model worked correctly. https://18.217.201.244/identify provides a page to users to ensure their voice is being correctly identified. We also used this interface to debug our voice recognition model more thoroughly as it is easier to print error messages using JavaScript in web development. It is also much simpler to send audio in the correct format over the a web app rather than over IOS. 

The web interface was implemented by rendering a page on the same server we use to host our API. This was done by creating an HTML page which has capabilities of sending an audio file to our server. In general, the documentation to render a page through flask can be found here https://eecs485staff.github.io/p2-insta485-serverside/setup_flask.html. The module we relied on to send a blob (audio file) to our backend for processing from the front end web page can be found here https://github.com/mattdiamond/Recorderjs.

### Web Interface to Add Voice
<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/webapp.PNG" width="600" height="400">

Implementation: https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNot/templates/index.html
https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNot/static/js/app.js

### Web Interface to Identify 
<img src="https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/webappidentify.PNG" width="600" height="400">

Implementation: https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNot/templates/identify.html
https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNot/static/js/app_identify.js

> ---


## [API Design](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
One main error with our API is associated with training corrupted files in our model. This causes our model to return an error and cause the API to fail. This can be avoided by resetting the database and model. All implementations include the code for the API the web app uses as well as the IOS device.

### Speaker Identification (/identify)
> Method: POST
> 
> URL Parameters: {audio: A voice clip string} 
> 
> Returns: {    
>	name: A string holding the identified speaker's name.  
>	relationship: A string holding the identified speaker's relationship.   
>	photo: A string holding the speaker's photo.       
>       }   
>   
> Error Codes: 401 - Bad Request

Upon sending a post request from the front end, the identify endpoint will load a model with pickle which is trained on previous audio clips sent to it with addvoice. It will run the model then return a label and score. The key part of this API is to successfully convert incoming audio messages in order to be able to process them in our model.

Implementation: https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNot/api/identify.py

Endpoint: [https://18.217.201.244/api/ios/identify/](https://18.217.201.244/api/ios/identify/)

### Voice Collection (/addvoice)
> Method: POST
> 
> URL Parameters: {  
>	id: An integer representing the speaker's id starting from 0. -1 indicates a new speaker registration.  
>	name: A string holding the name of the speaker.   
>	relationship: A string holding the relationship of the speaker to the patient.  
>	audio: An audio string encoded in the aac format.  
>	photo: A string holding the photo.  
>       }  
> 
> Returns: {success: A boolean indicating if the voice upload was successful,
>           error: A string holding the error message}
> 
> Error Codes: 401 - Bad Request

The addvoice endpoint is used to add speakers into our database as well as fine-tune our speaker recognition model. We use the audio clip to fine-tune the model and store the label of the audio as the speaker's ID. We store the information regarding the speaker's name, relationship and photo in the database. His/Her submitted voice clip will be also be stored in the backend.  
Implementation: https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNot/api/addvoice.py

Endpoint: [https://18.217.201.244/api/ios/addvoice/](https://18.217.201.244/api/ios/addvoice/)


### Obtaining List of Existing Speakers (/getspeakers)
> Method: GET
> 
> URL Parameters: None
> 
> Returns: {speakers: A list of dictionaries {speakerID: int, fullname: string, relationship: string, photo: string} for all the speakers in the database}
> 
> Error Codes: 401 - Bad Request
>

The getspeakers endpoint simply queries all the speakers in our database and returns them to the front end.  
Implementation: https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNot/api/getspeakers.py

Endpoint: [https://18.217.201.244/getspeakers/](https://18.217.201.244/getspeakers/)


> ---



## [Back End Architecture](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
![Backend Image Not Found](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/ui_ux_v1_images/backend_updated.png)

### Speakers to Recognize
These speakers can currently send a sample of their voice to our backend through our iPhone application. 

### Frontend Patient
This box represents the patient using the ForgetMeNot application

### Web App
We have provided a web interface to allow users to input their voices and images for the app to use during voice recognition in the future. This is primarily used for people who do not want to download the app themselves, but still would like their voices to be recognized by dementia patients using the app. The web app can also be used by users wishing to experiment and test the usability of our application, as the web app is directly connected to the same backend that the app uses.

The web interface offers features to add voice samples, an image, and your relation to the patient.
Web interface found here: [web interface](https://18.217.201.244/)

You can also use the web interface to test voice recognition yourself using the same identify endpoint that the iPhone app utilizes. This has features for recording your voice and provides the result of such a voice input from our backend.
Voice identification found here: [voice identification](https://18.217.201.244/identify/)

Using the web interface may require the self signed certificate on some devices which is provided here: [selfsigned.crt](https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/selfsigned.crt)
If you need further help setting up your downloaded certificate see this [tutorial](https://tosbourn.com/getting-os-x-to-trust-self-signed-ssl-certificates/)

### Flask App on AWS Server
To host our web app and API, we used a flask app which is a lightweight web development framework. Next we used an AWS EC2 instance to host our website on a server to allow the front end to communicate with it.   Instructions on how to set up a flask app can be found here: https://eecs485staff.github.io/p2-insta485-serverside/setup_flask.html   Instructions for how to set up an AWS EC2 instance can be found here: https://eecs485staff.github.io/p2-insta485-serverside/setup_aws.html

### speaker recognition API
This box represents our voice recognition model. The two main Python packages used to implement this feature are Python_Speech_Features which provides an MFCC module. An MFCC is a way to represent an audio clips features numerically. We use a Gaussian Mixture Model to train our voice recognition model with these audio features. This is with the Gaussian Mixture module in Python's sklearn. The advantage of a GMM is that it is an unsupervised model which uses the features of the audio clip to find the most likely speaker without needing any parameterization of the features like a neural network. This is because audio clips are multi modal and have distinct characteristics which can be better represented with a probabilistic distribution.     
Implementation: https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/api/helpers.py

### SQLite Database
We set up an SQL database on our flask app. The SQL database stores data about users and speakers like their name, relationship and image. The instructions for this are contained in the instructions to set up the flask app.  
Implementation: https://github.com/UM-EECS-441/lastminuteioscrew/tree/master/forgetMeNot/sql
https://github.com/UM-EECS-441/lastminuteioscrew/blob/master/forgetMeNot/forgetMeNot/model.py

### [Markdown:](https://github.com/UM-EECS-441/lastminuteioscrew/wiki#welcome-to-eecs441-f20-last-minute-ios-crew-wiki)
- [Mastering](https://guides.github.com/features/mastering-markdown/)
- [Basic Syntax](https://www.markdownguide.org/basic-syntax)
- [Extended Syntax](https://www.markdownguide.org/extended-syntax/)
- [GitHub Flavored](https://github.github.com/gfm/)
***
