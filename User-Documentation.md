## Description
LetsMeet is a scheduling app focused on mobile users that allows users to create a default schedule and schedule meetings through making LetsMeet groups. It makes scheduling events quicker and easier by avoiding the long conversations people need to have about each of their personal calendars in order to schedule events together. Other alternatives like When2Meet, Google Calendar and Doodle either have an unintuitive UI or require multiple steps to find an ideal meeting time for a group. Our app asks each user to have a default schedule with their availability and as soon as multiple people join a group, the app suggests the times that work for all people in the group. Members can request a meeting time with knowledge of group availability beforehand and vote on it to decide the ideal time for the group.

## How to install
1. Install Node.js on your computer. We recommend the latest LTS or current release. You may download Node.js from the [official website](https://nodejs.org/).

2. Once you have the source code from cloning the master branch, open up a terminal, and `cd` to project location. 

3. Make sure you are in the root directory of the project and run the `init.sh` script with `bash init.sh` or on your terminal if on Mac or Unix or from a Git Bash terminal if you’re on Windows. Wait until the script adds all the required dependencies to the project. 

4. After it is done installing it will display a message that tells you to install expo-cli. Use the command `yarn global add expo-cli` in an administrator terminal if on Windows or `sudo npm install -g expo-cli` if you are on macOS or a Unix distribution. Use command `expo-cli` on a terminal to make sure `expo-cli` is installed; you should get an output like this:  
![](https://github.com/milannair/LetsMeet/blob/master/.github/images/install1.PNG)

If you don’t get this then try the instructions to install expo-cli from https://www.npmjs.com/package/expo-cli

5. To successfully run the backend, you should also install nodemon using the same method, by running `yarn global add nodemon` or `sudo npm install -g nodemon`.

## How to run
1. To run the backend, go to the /api directory with `cd api` and run `npm start`. If successful, you should get a message in the console like `Running LetsMeet API @ localhost:8000`.  
![](https://github.com/milannair/LetsMeet/blob/master/.github/images/run1.png)

2. To run the frontend, cd into the /frontend directory with `cd frontend`  and run `npm start` to compile the frontend. A tab should popup on your browser, if it does not, then just navigate to http://localhost:19002/ on your browser. The left panel in the browser should look like this:  
![](https://github.com/milannair/LetsMeet/blob/master/.github/images/run2.PNG)

From here, you can either run the application on Android (emulator), iOS (emulator), or web by clicking on “Run on Android device/emulator”, “Run on iOS simulator”, or “Run in web browser”, respectively. To run on your mobile device, install the Expo app on your device then scan the QR code.

**(NOTE: Make sure to read the directions given by the script carefully. It details how to install expo-cli globally; a requirement to run the frontend. In particular, it will probably ask you to `sudo npm install -g expo-cli`)**
![](https://github.com/milannair/LetsMeet/blob/master/.github/images/run3.png)

**(Running the script a second time will ONLY produce a connection string that can be used in mongoDB compass for DB access)**

## How to use
You can assume that your user is familiar with your particular platform (e.g., use of a Web browser, desktop applications, or mobile applications). For missing functionality, your documentation should simply indicate that this functionality is work in progress.
A: When you open the app, you will first be asked to Login. If you have not yet created an account, you can click on the “Sign Up” button, fill out the required fields, and click on “Finish” to create your account. After logging in or signing up, you will be taken to the main screen.
There are 4 main tabs on the main screen: 
* Meetings (Work in progress)
    * When you first log in or sign up, you will be taken to the Meetings tab where you can view your upcoming confirmed and tentative meetings.
* Groups (Work in progress)
    * The Groups tab shows you all of the groups you’re in. You can click on a group to see the group schedule, request meeting times, and vote on meeting times. You can also press on the “+” FAB to create a group and choose members to invite by username. 
* Notifications (Work in progress)
    * The Notifications tab shows you all of the group requests you’ve received. You can either “Accept” or “Decline” each group request. 
* Profile (Work in progress)
    * The Profile tab shows your basic information (display name, username, email) as well as your schedule. You can edit your profile (display name, username, email, password), delete your account, and edit your schedule using the FAB.


## How to report a bug

If you’ve found a bug, please submit an Issue to the Issues tab of our [Github repo](https://github.com/milannair/LetsMeet/issues). Please follow the template shown in the web editor, we would really appreciate it
