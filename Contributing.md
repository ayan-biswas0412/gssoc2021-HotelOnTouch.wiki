# Contributing Guide

## Setup and run React App

### We Currently have the following modules which are using ReactJs

1. hotel-admin-frontend
2. hotel-restraunt-frontend

To setup the above modules locally follow the instructions:

### Fork the repository

_**Note**_: *This is only needed if you want to contribute to the project.*

If you want to contribute to the project you will have to create your own copy of the project on GitHub. You can do this by clicking the Fork button that can be found on the top right corner of the [landing page](https://github.com/ayan-biswas0412/gssoc2021-HotelOnTouch) of the repository.

#### Clone

_**Note**_: *For this you need to install git on your machine. You can download the git tool from [here](https://git-scm.com/downloads).*

 * If you have forked the project, run the following command -
   
   `git clone https://github.com/YOUR_GITHUB_USER_NAME/gssoc2021-HotelOnTouch`

   where `YOUR_GITHUB_USER_NAME` is your GitHub handle.

 * If you haven't forked the project, run the following command -

   `git clone https://github.com/ayan-biswas0412/gssoc2021-HotelOnTouch`
   
 * Now after you cloned the repository, get into the anitab-org.github.io directory by -

   `cd gssoc2021-HotelOnTouch`

* Now navigate to your desired react project -

 e.g. `cd hotel-admin-frontend`

#### Remote

_**Note**_: *This is only needed if you want to contribute to the project.*

When a repository is cloned, it has a default remote named `origin` that points to your fork on GitHub, not the original repository it was forked from. To keep track of the original repository, you should add another remote named upstream. For this project it can be done by running the following command -

`git remote add upstream https://github.com/ayan-biswas0412/gssoc2021-HotelOnTouch`

You can check that the previous command worked by running `git remote -v`. You should see the following output:

```
$ git remote -v
origin  https://github.com/YOUR_GITHUB_USER_NAME/gssoc2021-HotelOnTouch (fetch)
origin  https://github.com/YOUR_GITHUB_USER_NAME/gssoc2021-HotelOnTouch (push)
upstream        https://github.com/ayan-biswas0412/gssoc2021-HotelOnTouch (fetch)
upstream        https://github.com/ayan-biswas0412/gssoc2021-HotelOnTouch (push)
```


### Run app

Download the latest stable version of NodeJs [here](https://nodejs.org/en/download/) and install it. Install `yarn`. Run `node --version` and `yarn --version` to verify successful installation.

To get the frontend running locally:

 * Clone this repository
 * `yarn` to install all required dependencies
 * `yarn start` to start the local server
 
 
 ## Prerequisites
 
 **Javascript** - We are using technologies such as javascript , HTML , CSS for our development.
 
 **ReactJs** - For the hotel end apps
 
 **React-Native** - For the customer facing mobile app.