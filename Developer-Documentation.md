## How to obtain the source code
Clone the github repo at https://github.com/milannair/LetsMeet

## Directory Structure
* `api`: code for the back-end server
    * `server/controllers`: controllers that send and receive data to and from the database.
    * `server/models`: the data models that correspond to the documents on the database in MongoDB
    * `__tests__`: unit tests
* `frontend`: code for the front-end app
    * `components`: React Native UI components to use in screens
    * `controllers`: controllers that send and receive data to and from the backend API
    * `models`: data models that correspond to documents in the MongoDB database
    * `navigation`: navigation system for our application
    * `screens`: React Native UI screens to house any number of components
    * `App.js`: React Native entry point (parent component)
    * `__tests__`: unit tests
* `scripts`: useful scripts for the building and developing process
* `init.sh`: the init script that creates the `api/.env` file, which stores database credentials
* `README.md`: the README file for GitHub repository
* Some hidden files and directories start with `.`: configuration files for Git, GitHub, CI, etc.
* `reports`: weekly reports for CSE 403 - please ignore this directory for development purposes

## How to build the software
Our project uses JavaScript and Node.js, so it can run directly without any compilation. However, you need to install dependency packages with `npm` before running it.
To set up dependencies, you may follow the installation instruction in our [User Documentation](https://github.com/milannair/LetsMeet/wiki/User-Documentation#how-to-install). 
After that, to run backend and frontend, change your working directory to `/api` and `/frontend` respectively, and run `npm start`.

## How to test the software
Run tests in the backend and frontend by going to the `/api` and `/frontend` directories respectively and running `npm test`.

## How to add new tests
We use Jest for our testing framework.  
All test files should have their file name end with `.test.js`.  
Back-end and front-end tests should be put into `api/__tests__` and `frontend/__tests__` respectively.

## How to build a release of the software
At this early stage of development, we are doing rolling releases, so you cannot build a point release of the software at this point. The head of the master branch is always the latest version of the app.
