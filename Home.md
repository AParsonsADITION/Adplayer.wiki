The Adplayer is a container on the ad placements which interacts with the ad and the placement and which offers the options of event handling, OBA/ Privacy Information and Webpage events for special rich media formats. 
The below sections will help to set up, configure and use the Adplayer.

* [Download latest Build of Adplayer](https://github.com/labadserver/Adplayer/downloads)
* [[Adplayer Creation Process and Hierarchy]]
* [[API Documentation]]
* [[Examples]]
* After that, check out our [[Adplayer FAQ]] page.

### Purpose: 
To offer a standard script based open ad environment in which publishers or networks can offer additional consumer ad options and vendor control, supporting the entire chain of delivery.
This set of tools has been tested to work in multiple delivery environments, and offers full CSS based control of presentation of the overlay solution.

### Solution: 
The AdPlayer is a DOM-Tree based Javascript solution is linked to the particular creative with an HTML container (div, span).

### Uses: 
This product was designed to be as flexible as possible and offer a simple way for information, or code elements to travel with the creative. Reporting on these events as well as cookie based opt out systems will need to be supported by the vendors in the chain, and the default opt out will be directed to mycookies.org (!) (in US NAI is the most referred to partner for this)

Adding information or allowing users to opt out of any part of the ad delivery chain are foreseen uses for this, but the product could also be used for synchronizing delivery statistics with a ‘universal pixel’ implementation coordinating reporting on delivery or events to multiple sources.

### Elements: 
The AdPlayer solution consists of the following elements…
(include documentation components, API)

adplayer-x.x.x.js
adplayer-x.x.x.min.js
json2.min.js
adplayer-x.x.x-style.css
adplayer-x.x.x-style-ie.css
oba_icon_15x20.jpg
stub file (apstub.html)
api documentation (JSDOC output)
demo pages (index.html, iframe.html)
gpl license (gpl.txt)

