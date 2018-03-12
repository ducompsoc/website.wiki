First of all, if you're not using some kind of unix-like operating system (linux, osx, freeBSD, ...) life is going to be more painful. For most people, Ubuntu is a great operating system for development work. If you have the space on your HDD (or dare I say SSD or NVMe drive) you can even dual boot!

With this warning out of the way, let's run down the list of things you'll need to have installed on your system.
* [Git](https://git-scm.com/) - for cloning of, committing to and keeping up to date with the website repository.
* [NodeJS](https://nodejs.org/en/) (Latest LTS (v8.10.0 at the time of writing)) - this is what the back end of the website runs on.
* NPM (v5.6.0 or better. Included with NodeJS) - for package management. Think like apt for JavaScript. Sort of. NPM handles all the packages needed to run the website so there should be no issues with "my package x is the wrong version" or "my operating system doesn't support package x". If you can run ```npm``` in your terminal you're pretty much good to go!

All of these things are available for Windows but YMMV. There is no reason why it shouldn't work. Versions have been given, but don't feel they need to be strictly adhered to. The latest Long Term Support (LTS) of any of this software should be sufficient. If you have any issues, don't hesitate to reach out on the [CompSoc Slack](ducompsoc.slack.com)!