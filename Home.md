# JavaScript: Thermostat Interface

This week we're looking at JavaScript, a very important language, since it is the only language that runs natively in client browsers.  It can also run on the server side, but as the de-facto client language it is hugely important.  Designed in 10 days in the 1990's by Brendan Eich since "if I didn't design it in less than 10 days, something much worse than JavaScript would have happened", JavaScript is a somewhat quirky language that combines various elements from different existing languages, and has both great power and some dangerous pitfalls.

Do check out the [Learning Objectives for this week](learning_objectives.md)

The project this week is to create a simple interface for a digital thermostat, using JavaScript, jQuery and Jasmine.

## This weeks lectures
(tjo - lets have some idea about what will be taught.. this can be complimented by extra subjects picked up in the bytes)

* Monday
  * Introduction to JavaScript (Stages 1-3)
  * Javascript functions and Scope.- (tjo - day 1 or 2.?)
  * Chrome Console
* Tuesday
  * Introduction to jQuery (Stage 4)
* Wednesday
  * API's, AJAX, Asynchronous transactions (Stage 5)
* Thursday
  * HTML and CSS
* Friday
  * Weekend Challenge release
  * Retrospective

## Specification - Thermostat interface

![Thermostat](../images/thermostat.png)
- Thermostat starts at 20 degrees
- You can increase the temp with the up button
- You can decrease the temp with the down button
- The minimum temperature is 10 degrees
- If power saving mode is on, the maximum temperature is 25 degrees
- If power saving mode is off, the maximum temperature is 32 degrees
- Power saving mode is on by default
- You can reset the temperature to 20 by hitting the reset button
- The thermostat should colour the display based on energy usage - < 18 is green, < 25 is yellow, otherwise red
- After every temperature change, the thermostat makes a POST request to localhost:4567/temperature_change, with the new temperature  (WTF is this?)

## Stage 1 - Intro to Javascript
* To get started learning JavaScript please work through the [JavaScript & Jasmine Pill](../pills/javascript&JasminePill.md).
* You now may wish to spend some further time learning some more JavaScript syntax. Have a look at the links at the bottom of this page, spend some time on this but not too long. The best way to learn is to give it a go rather than stepping through endless tutorials.

Resources
---------
* https://jquery.com/
* https://learn.jquery.com/
* http://jasmine.github.io/

***

## Stage 2 - Using Javascript to build a "back end"
* Split the specification given above into those that are specific to the thermostat "engine", focus on those first.
* Use the specification above to help you plan your Jasmine expectations.
* Using the knowledge learnt in stage 1 you should be able to use TDD to build a set of functions which allow you to create an instance of a thermometer and create functions to interact with it.
* Once built, try out your functions using the Chrome Console.

***

## Stage 3 - Building the interface
* Build a static [HTML](https://github.com/makersacademy/course/blob/master/pills/html.md) page to display your Thermometer on.
* Add Javascript to your web page to allow it to interact with your engine.  (tjo - need something here to get you started - maybe another pill on JavaScript in the browser)

***

## Stage 4 - Using jQuery - write less, do more!
jQuery is a framework used extensively within Javascript it provides a set of functions (written in Javascript) which makes it easier to do stuff. In particular it can be used for:
  * manipulating the [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
  * handle events. eg. button presses, page loads.
  * make AJAX calls. (more about that later)
Some of these tasks if written in native Javascript would need to be different depending on the browser you were using. jQuery takes away these cross browser compatibility issues. As the jQuery strapline says: write less, do more!

* Lets amend our HTML page to utilise the power of jQuery.
  * Let's get an [introduction to jQuery] (tjo - new pill? - or include a short list of resources)
  * To use jQuery you either need to download a local copy of jQuery or you need a jQuery CDN in the HTML file. We should use a jQuery CDN. You'll find this on the internet.
  * Create a separate file in your project called `custom.js`- the HTML will need to know about this file in the similar way to it knows about the CDN.
  * Amend your functions written in native javascript to do the same thing but utilising jQuery, the jQuery should be written in the `custom.js` file

See: https://github.com/tansaku/ThermostatBDD for a working example of using both JasmineJQuery fixtures and JQuery's document.ready in combination.

  * Test driven development of the front end? (tjo - not sure of instructions to do this?)

Resources
---------
  * https://github.com/velesin/jasmine-jquery

***

## Stage 5 - Connecting to an existing API
Wouldn't it be good if before setting your thermometer's temperature, you knew what the weather was like outside and then you could set the thermometers interface appropriately?

Additional Specification - add a display to the HTML to display the weather in the current city.

Luckily there are some API's which can provide us with this information. Such as: Open Weather Map: http://openweathermap.org/api

* Use a jQuery AJAX call to get the weather information from this page and display it to the user.
* You may wish to add further functionality to the screen so that the user can enter there current city and the weather provided is for that specific city.

***

## Stage 6 - You got style
* Style your thermostat using [CSS](https://github.com/makersacademy/course/blob/master/pills/css.md).  Go to town and make it look beautiful! - (tjo - Is this learning important at this stage?)

***

## Stage 7
There is an issue with your thermometer interface, if you close your browser and reopen it, it forgets what settings you had. It has no persistency. Over the last couple of weeks how have we managed to retain persistency in our applications with Sinatra?

Storing the thermostat settings allows us to ensure that user commands are not lost and getting the current temperature allows us to display that information to the user and to decide whether to turn the heating on

* Create a remote API that the thermostat can talk to. (hint: you can build your own server to provide a temperature API) (tjo - not sure of sentence here?)
* To store the temperature more permanently, you should set up a Sinatra server to act as an API, then use it to store the current temperature, and retrieve it on page refresh. For example, after every change, the thermostat could make a POST request to localhost:4567/temperature_change, with the new temperature.  On page refresh, the thermostat could make a JQuery getJSON request to localhost:4567/temperature_get to find the remembered status.

Resources
---------
See the video overview of Ajax for how to talk to a remote API with JQuery: https://www.youtube.com/watch?v=QDsrErWpizI

