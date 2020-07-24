## Required tools
1. nodejs

    If you have already installed node version 12.13.1, ignore it

   [download node](https://nodejs.org/dist/v12.13.1/node-v12.13.1.pkg) and install 

2. code editor 

      visual studio code (current version)

      to install visual studio code [click here](https://code.visualstudio.com/docs/?dv=osx)

## Setup for development
To contribute for this project you need to do the following things.

1. clone the repository

`git clone https://github.com/mildshower/heap-overflow.git

2. install dependencies 

`npm install`

3. Dependancies

   **eslint** - developer dependency for standardising code. Rules are preset in `.eslintrc.json` and lint check can be done by running `npx eslint <filePath>`

   **mocha** - developer dependency for unit tests as a testing framework

   **supertest** - developer dependency for server test

   **morgan** - developer dependency for HTTP request logger

   **nodemon** - developer dependency for running the server code.

   **sinon** - mocking in tests

   **nyc** - test coverage

   **express** - server side dependency

   **cookie-parser** - parses cookies

   **moment** - time formatting 

   **sqlite3** - as database driver

   **pug** - for html template rendering

   **node-fetch** - for making http requests

## Environment Setup

| Name | Description | Default |
|-|-|-|
|HO_DB_PATH|To tell which db path to use|“data/ho_production.db”|
|HO_CLIENT_ID (*required)|To specify client_id for github OAuth|none|
|HO_CLIENT_SECRET (*required)|To specify client_secret for github OAuth|none|
|PORT|To specify the port to use|8000|

Optionally environment variables can be put in **.env** file



## Database

   We are using **sqlite3** as our database.

## Project skeleton

```
.
├── package.json
├── package-lock.json
├── public
│   ├── images
│   └── styles
├── scripts
├── src
└── views
```

   **public** directory for files those are directly available to the user. This directory have **images**, **styles**, **scripts** sub-directories for front-end images, css files and scripts

   **test** directory for test related code

   **src** directory for source files those are responsible for back-end.

   **views** directory for **.pug** template files

   **scripts** directory for dev setup, there are git hook; **make sure you run this script when you have cloned the repository.**

   **dotenv*** for populating environment variables

   #### to run hook scripts go to your project directory then run these commands

   `chmod +x scripts/gitHooks.sh`

   `./scripts/gitHooks.sh`



