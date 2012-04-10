* [What browsers are supported?](#browser-support)
* [What sizes/delivery are supported?](#size-delivery)
* [What if I don’t add information to the chain?](#dont-add-information)
* [What about a noscript solution?](#noscript-solution)
* [How do I add my content?](#add-content)
* [Is there mandatory metadata?](#meta-data)
* [Does my adserver support AdPlayer?](#adserver-support)
* [How would I change the icon?](#change-icon)
* [How do I use the API?](#use-api)
* [How is the Opt Out process be handled and confirmed?](#opt-out-process)
* [Does it work with iFrames?](#iframe-support)
* [How do you ensure the the last partner in the chain fires the AdImpression event?](#fire-ai-event)

***

### <a name="browser-support"/>What browsers are supported?

All major browsers are supported. Tested on IE 6+, FF 3.6+, Opera 10+,  Chrome, Safari 5.  In addition, testing has been done on mobile OS browsers; Android and iOS.


### <a name="size-delivery"/>What sizes/delivery are supported? 

All types of display advertising are supported. We are looking at ways to support in-player video in the future, as well as mobile solutions.

### <a name="dont-add-information"/>What if I don’t add information to the chain? 

It is not required that every or any party add to the chain.

### <a name="noscript-solution"/>What about a noscript solution?

This is not meant to support non JS environments, which most users support.

### <a name="add-content"/>How do I add my content?

The AdPlayer API provides the ability to add information. Please see the API documentation on implementation details.

### <a name="meta-data"/>Is there mandatory metadata?

No.

### <a name="adserver-support"/>Does my adserver support AdPlayer?

This solution was designed to work with any adsever, but will require that JS files be manually changed for now. ADTECH is looking to support this solution with it’s flexible creative UI, for now. Other vendors are encouraged to also build hooks into their systems to support this framework.

### <a name="change-icon"/>How would I change the icon?

The default location of the icon is on the top right, but can altered by chaning the CSS file.

### <a name="use-api"/>How do I use the API?

See intra-code documentation.

### <a name="opt-out-process"/>How is the Opt Out process be handled and confirmed?
One click opt out can be instituted or you can direct the users to an opt-out website if you prefer.

### <a name="iframe-support"/>Does it work with iFrames?
Yes, we have designed the product to support iFrames, with both a stub file based solution for breaking out of the frame and a solution built not to need to support breaking out of the frame.

### <a name="fire-ai-event"/>How do you ensure the the last partner in the chain fires the AdImpression event?
We are looking at support for this concern, and hope to have a guaranteed method with a fallback in the near future.

The AdPlayer API allows the ability to listen to events fired across an AdPlayer delivery chain.  When an impression, or any event, is tracked through the AdPlayer, all subscribers to this event will be notified.  Please see the API documentation on implementation details. 

![Flow chart](https://github.com/labadserver/Adplayer/wiki/adplayerflowdiagram.jpg)