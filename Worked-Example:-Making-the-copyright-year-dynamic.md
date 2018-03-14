So the CompSoc website copyright year needs to be updated every year... That's a pain. Let's automate it instead!

This guide assumes that you have successfully set up a development environment and can access the website at localhost:9000 without issues. This example may become out of date over time. As far as is possible, links to specific commits have been given so that you can run `git checkout <commit #>` and follow along. The relevant commit is cefa6098fd45d48df3a94e07a8f2e4980ca3b913.

Dynamic content in the context of a website is content the server has to process in some way to tailor to the client. On a website such as Facebook or Github, an example is your homepage which (hopefully) should only show you stuff related to your account. This example is a tad simpler but uses some of the same principles.

As of the [latest commit at time of writing](https://github.com/ducompsoc/website/tree/cefa6098fd45d48df3a94e07a8f2e4980ca3b913), the website year is hard baked into the code. As it is a value shown on every page, it will hopefully be included in one of the pug templates (located in views/templates/). Sure enough, the file [base.pug](https://github.com/ducompsoc/website/blob/cefa6098fd45d48df3a94e07a8f2e4980ca3b913/views/templates/base.pug) contains (on line 16-18):
```pug
block footer
  .footer
    div &copy; 2016-2017 Durham University CompSoc
```