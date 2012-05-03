### Code base for developing v1.0

The team decided to use Ingrid Gräfens prototype as the basis for the next adplayer version.
After a review of the code the team came to the conclusion that it’s a good starting point, but the team also identified a list of open items:

### Open items / ToDo's **(Task assignment and status)**

* Friendly Iframe Support (transfer of data from parent into friendly iframe)
**--> Ingrid (IG) will provide a first version (done)**
**--> AB (ADITION) is working on this task based on IG’s version -> 2012-05-10**

* Fallback-Button: the team decided to support a fallback button position which is specified by the party who creates the first adplayer. The solution works, but it’s unclear how to handle popups.
**--> for V1.0 no further action required**

* Non-Friendly-Iframe-Support: we make it optional, publisher can decide whether he wants to support non-friendly-iframes.	postMessage support needs to be added to registry
**--> AB (ADITION) is working on this task based on IG’s version -> 2012-05-10**

* Display of OBA information: we will support two modes: layer (default) and popup. To avoid style conflicts we decided to place a iframe inside the layer. Per default the layer is used to show the information but everyone in the chain can change the setting into ‘popup’. The setting ‘popup’ has always priority and can’t be changed back into layer.
**--> TASK NOT ASSIGNED YET. Support for this needs to get implemented**

* Define click events for OBA button in html, otherwise it might happen that the event handler gets lost when banner is moved by innerHTML copy	We will start with a regular event handler (not html). 
**--> for V1.0 no further action required**

* We need a interface for the header and footer definitions. We want to support a standard header and footer (defined by bvdw or IAB) plus an extra section which can be used by the publisher
**--> Marius Naumann wants to implement this until 04.05.2012**

* Move all styles into seperate file and use safe selectors
**--> Marius Naumann, until 04.05.2012**

* ID-Generation: add a safe method that returns a new adplayer ID
**--> Still open if that’s necessary/beneficial. Marius Naumann will provide an example, until 04.05.2012.**

* Namespace: we decided to user $ADP as namespace	

* Decision: for security reasons the OBA information needs to be plain text and mustn’t contain html or javascript
	
* Add a method to access the data in an adplayer instance, for example if the button is display inside a flash movie.
**--> TASK NOT ASSIGNED YET**
 
* When the message is called ‘unregister’ needs to be called to remove the data and clear the timeout. 	
**--> TASK NOT ASSIGNED YET**

* Create sample code / code template for trafficker	
**--> TASK NOT ASSIGNED YET**

* Test page: add a non-friendly-iframe example, add examples for banner movements, make the testpage public
**--> Dennis Riedel (until?)**


### Next steps

Move the current (old) version of the adplayer into branch -done
Ingrids prototype becomes new trunk (2nd of May) -done
close all issues that aren’t relevant any more -done



### Class name definitions

Registry: responsible for data registration, collects data seperated by ids and creates needed player instances. The Registry is the central component of the project.
PrivacyInfo: holds the information for one entry in the OBA list, has a method to produce html view
Player: reponsible for button and layer/popup creation. The player is the receiver of the click events.


### Specifications

Registry contains table with data, but no references to other objects to ease transfer between frames
fallback-button needs to be displayed if postMessage is not supported (if the browser doesn’t support it or the publisher has turned off the support)
Position of the fallback button is always in the top left corner, the regular button/icon is positioned by the banner, recommendation will be top-right. Top-left for the regular button is not allowed to avoid conflicts with a potential fallback button.
First version will not support event handling (received adimpressions etc)
in the documentation we call every participant in the delivery chain a “party”, the abbreviation will be “p”. The first one (publisher) is p(0), the last one p(n). The last one is the one who creates the banner.


### Documentation

We need to make sure that the following topics are covered in the documentation
the default button needs to be shown and positioned by the banner. The ad is responsible to move, hide and show the button if necessary
we need to document how the fallback button mechanism works
we must describe the wmode problem

### Some remarcs from the issue review

(6): List structure on PrivacyPanel
Problem: very often defined on the websites (style conflicts)
(34): Security issues with $ADP.PostMessage?
be careful when implementing the postMessage support
(17): AdPlayer concept not working IE: make sure we properly test the new version
(27): Proposal for a change of AdPlayer concept.
review information and use it for the documentation
(35): Sample index.html puts IE in Quirksmode due to comment before Doctype
be careful when creating test pages: never put a comment before the doctype declaration.
(36): Long info panels not visible where expandables not work
(39): AdPlayer created on non-existent DOM-Element causes unhandled javascript error: make sure we properly handle exceptions
(41): Handling of popup/popunder ads

### Problems
information is lost when postMessage is not supported
IE8 doesn’t support postMessage between windows
timeout leads to fallback button, might be in the middle of the content.