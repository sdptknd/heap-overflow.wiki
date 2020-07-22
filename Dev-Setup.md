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

<table cellpadding="2" cellspacing="0">
<tbody><tr style="font-weight: bold; background-color: #aaa;">
</tr>
<tr style="background-color: #f0f0f0">
<td>Name</td><td>use</td><td>Default</td>
</tr>
<tr style="background-color: #ffffff">
<td>ho_db_path</td><td>To tell which db path to use</td><td>“data/heap_overflow_production.db”</td>
</tr>
<tr style="background-color: #f0f0f0">
<td>ho_client_id (*required)</td><td>To specify client_id for github OAuth</td><td>none</td>
</tr>
<tr style="background-color: #ffffff">
<td>ho_client_secret (*required)</td><td>To specify client_secret for github OAuth</td><td>none</td>
</tr>
</tbody></table>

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

   #### to run hook scripts go to your project directory then run these commands

   `chmod +x scripts/gitHooks.sh`

   `./scripts/gitHooks.sh`



