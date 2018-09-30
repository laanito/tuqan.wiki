# Starting point, evolution and roadmap

## Foreword

This app was originally developed in 2005 and 2006, the company who developed it no longer exists. I am using this code as an experiment, I want to see how this old code can be evolutioned to these days, and also, I think this can be very useful for other people.

## Original arquitecture

This was a really advanced code for its time (why are talking about a full-featured ajax app back on 2005, when Firefox was on 1.5, there was no Chrome and internet explorer was on its version 6).
Main idea was, we load a page and instead of loading the whole page on each change we define a series of regions and request their content from a javascript for the different actions on the app.

![architecture diagram]( https://github.com/laanito/tuqan/raw/master/wiki/old_architecture.png )

* On load user had to login into his company (multi-tenant) and into his user.
* After Login user was redirected to main page and browser data was sent on the request, since there were no media queries at this point page was adapted on creation (size of all elements was created dynamically with the page object)
* Once javascript was loaded, all requests were done through the ajax handler and page was never again reloaded.
* Requests and responses were serialized with custom methods
* All data was dynamically created from database depending on which sections user had permission, no form or listing were hardcoded.

This is how the app looked when it was working:

![old app image](https://github.com/laanito/tuqan/raw/master/wiki/oldqnova.png)

This is how it looks on the starting point:



## Starting point
When I rescued the source code it was not even running on current PHP, all first changes are not included on the repository