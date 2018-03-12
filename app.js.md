app.js is the entry point to the server side program. When ```node app.js``` is run, NodeJS starts running the program as a foreground process in the current terminal. This means it is also connected to the input and output of the terminal (and hence why you can see informational messages such as 'Example app listening on port 9000!').

```npm start``` calls ```node app.js``` indirectly - see package.json for exactly where this occurs.

app.js is responsible for a lot of things including:
* handling get requests
* handling post requests (currently only one - for sending an email via the webpage)
* validating input to requests
* authenticating email post request via reCAPTCHA (to prevent bots submitting requests)

In future, these responsibilities should probably be split over more files.