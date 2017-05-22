# chandelier
production management for people who produce

[![Code Climate](https://codeclimate.com/github/foundersandcoders/chandelier/badges/gpa.svg)](https://codeclimate.com/github/foundersandcoders/chandelier) [![Build Status](https://travis-ci.org/foundersandcoders/chandelier.svg?branch=dev)](https://travis-ci.org/foundersandcoders/chandelier)

## Run
You will need a creds file of the format outlined in creds.example.json. You will also need postgres installed, a db called 'test' with a user called 'test' and a password of 'test' (if you want to populate it with dummy data) and use the url for that local postgres db in the creds file.

```
git clone https://github.com/foundersandcoders/chandelier.git
cd chandelier
npm install
npm run mk
npm run build
npm start
```

If you wish to populate the db with dummy data and be able to log in, go to `test/api/helpers/helpers`, comment in the 3 lines at the bottom, and run the following (use @gmail.com rather than @googlemail.com):
```
EMAIL=insert_your_google_email_for_login WHY=TRYING_IT_OUT node test/api/helpers/helpers.js
```  
You may have to kill the process after it runs. Now you should be able to run `npm start` and open up `localhost:8080` in your browser and try out the app.

## Test
```
// all
npm test
// frontend
npm test:front
// backend
npm test:back
```

## Dev Scripts
```
npm run lint
npm run build:watch
npm run live-reload
npm run devserve
```
