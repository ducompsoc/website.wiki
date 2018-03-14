So the CompSoc website copyright year needs to be updated every year... That's a pain. Let's automate it instead!

This guide assumes that you have successfully set up a development environment and can access the website at localhost:9000 without issues. This example may become out of date over time. As far as is possible, links to specific commits have been given so that you can run `git checkout <commit #>` and follow along. The relevant commit is cefa6098fd45d48df3a94e07a8f2e4980ca3b913.

Dynamic content in the context of a website is content the server has to process in some way to tailor to the client. On a website such as Facebook or Github, an example is your homepage which (hopefully) should only show you stuff related to your account. This example is a tad simpler but uses some of the same principles.

As of the [latest commit at time of writing](https://github.com/ducompsoc/website/tree/cefa6098fd45d48df3a94e07a8f2e4980ca3b913), the website year is hard baked into the code. As it is a value shown on every page, it will hopefully be included in one of the pug templates (located in views/templates/). Sure enough, the file [base.pug](https://github.com/ducompsoc/website/blob/cefa6098fd45d48df3a94e07a8f2e4980ca3b913/views/templates/base.pug) contains (on line 16-18):
```pug
block footer
  .footer
    div &copy; 2016-2017 Durham University CompSoc
```
But how would I ever know this? Please don't be disheartened if you cannot find something immediately. It takes a while to get used to how the project is laid out (if you require proof of this, just look back at our early commits!).

Pug is a templating language. Every time a route (the bit after the compsoc.tech) is requested, Pug is compiled into HTML. For the CompSoc homepage, this route is simply `/`. We can see how this route is handled (and where the Pug is compiled) by looking at [app.js](https://github.com/ducompsoc/website/blob/cefa6098fd45d48df3a94e07a8f2e4980ca3b913/app.js) (located in the project's root directory).

Express is the webserver module that handles routes. An instance of an express "application" creatively called app is created on line 26:
```javascript
var app = express();
```
This is the main way of interacting with express. The app has many functions attached to it, for an HTTP GET request to the homepage, the one we are interested in is imaginatively named `get`. To see the full list of functions available via Express, consult the [documentation](https://expressjs.com/en/4x/api.html) (there are far too many functions to enumerate here, and their docs are pretty good!).

We can see app.get in action on lines 63-65 of app.js:
```javascript
app.get('/', function (req, res) {
    res.render('index');
});
```

From this we can see that if a GET request is made to `/`, an anonymous function which is passed the request (`req`) and response(`res`) as parameters is called. This function in turn runs `res.render('index')` which renders (compiles) the index.pug page into HTML and sends it as a response to the request.