### Code base for developing v1.0

The team decided to use Ingrid Gräfens prototype as the basis for the next adplayer version.
After a review of the code the team came to the conclusion that it’s a good starting point, but the team also identified a list of open items:

**NOTE: All outstanding To-Do's and next steps have been moved to the issues section under "AdPlayer v1" milestone**

### Class name definitions

* Registry: responsible for data registration, collects data seperated by ids and creates needed player instances. The Registry is the central component of the project.
* PrivacyInfo: holds the information for one entry in the OBA list, has a method to produce html view
* Player: reponsible for button and layer/popup creation. The player is the receiver of the click events.


### Specifications
* For security reasons the OBA information needs to be plain text and mustn’t contain html or javascript
* Registry contains table with data, but no references to other objects to ease transfer between frames
* fallback-button needs to be displayed if postMessage is not supported (if the browser doesn’t support it or the publisher has turned off the support)
* Position of the fallback button is always in the top left corner, the regular button/icon is positioned by the banner, recommendation will be top-right. Top-left for the regular button is not allowed to avoid conflicts with a potential fallback button.
* First version will not support event handling (received adimpressions etc) in the documentation we call every participant in the delivery chain a “party”, the abbreviation will be “p”. The first one (publisher) is p(0), the last one p(n). The last one is the one who creates the banner.
* standard text for OBA Remarks in Adplayer can be found in [this document](http://rolloutadplayer.de/wordpress/wp-content/uploads/OBA-standard-texts-for-AdPlayer-v1.0.docx)


### Documentation

We need to make sure that the following topics are covered in the documentation
the default button needs to be shown and positioned by the banner. The ad is responsible to move, hide and show the button if necessary
we need to document how the fallback button mechanism works
we must describe the wmode problem

### Some remarcs from the issue review

* (6): List structure on PrivacyPanel Problem: very often defined on the websites (style conflicts)
* (34): Security issues with $ADP.PostMessage? be careful when implementing the postMessage support
* (17): AdPlayer concept not working IE: make sure we properly test the new version
* (27): Proposal for a change of AdPlayer concept. review information and use it for the documentation
* (35): Sample index.html puts IE in Quirksmode due to comment before Doctype be careful when creating test pages: never put a comment before the doctype declaration.
* (36): Long info panels not visible where expandables not work
* (39): AdPlayer created on non-existent DOM-Element causes unhandled javascript error: make sure we properly handle exceptions
* (41): Handling of popup/popunder ads

### Problems
* information is lost when postMessage is not supported
* IE8 doesn’t support postMessage between windows
* timeout leads to fallback button, might be in the middle of the content.