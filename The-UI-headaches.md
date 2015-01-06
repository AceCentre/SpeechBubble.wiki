The problem with [SpeechBubble](http://b.speechbubble.org.uk)
NB: This is a working document. 
We have a number of [detailed UI aspects on the issue queue](https://github.com/ACECentre/SpeechBubble/labels/UI). This page outlines some of the overall problems.

##What is SpeechBubble?

SpeechBubble is a website part funded by the Department for Education, that will allow professionals and individuals to search and compare the vast range of [AAC solutions](http://acecentre.org.uk/what-is-a-communication-aid). 

##What has been done to-date?

* We have had a lengthy consultation period with a range of questions and issues from design and functionality to sustainability. 
* This has led to a range of [wireframes](http://imgur.com/a/27SY9#6) and [basic structure](http://imgur.com/a/27SY9#0) being sketched out. 
* A number of the functions have been reduced to get to a working site (e.g. ratings and reviews are being postponed)
* We have a Bootstrap ready template with the basic design elements
* We have a backend that is based on [Flask](http://flask.pocoo.org/), [AngularJS](https://angularjs.org/) and using [Mongo](https://www.mongodb.org/) as the no-SQL database. In short this backend allows us to create and play with a flexible data structure for different Solutions. This would traditionally be a headache to create in standard a standard RDMS but using this system we can change, remove and add elements and crucially the relationship of different elements on the fly. This backend neatly deals with the display of elements in the edit form as well as final display screen (i.e. if item x is selected and has set number of options available then these are then displayed in the edit screen and final display screen)
* We have a moderation and versioning system in place. This would allow public editing of content but moderation by a group of editors. All changes and content can then be viewed in a wikipedia-style, open style of publishing

##So whats the problem?

Its all a UI/UX headache! Here are the top 5 things that need looking at..

1. Edit forms

 Note the site uses AngularJS to cleverly hide/show various elements on the screen depending on elements that have been clicked however the forms are still long. Sometimes very long if you expand certain elements. 

 ![](http://i.imgur.com/iGiUEo3.png)

  * How can we effectively split these up in the most usable way? Multi-paged forms is one approach. Any others?
  * The forms are dynamic - i.e. when I click on one aspect that may have a range of children questions these children questions are then displayed. But we imagine users may find it confusing the way elements just suddenly appear on the page in response to selections made above. Perhaps indenting child elements would help here? Any other suggestions?
  * Some items are multi-checkboxes and items are numerous. What user pattern would be better for this?
  * The positioning of the save/finalise/delete draft and moderation buttons. Given the length of the page, I'd imagine it'd be easy for users to not know where they are. We could implement auto-save which may help to a certain degree but some of these functions are still important for the moderation system. 

2. Moderation. 

  We currently have a workflow a bit like this:

  Regular user creates a product. This can take a bit of time. Any changes they make are as a draft form.
  When the user hits 'Finalise' and the entry validates correctly then the item is pushed to the moderation queue.
  Moderators are alerted via email.
  Moderators can then edit this entry and accept the changes. 

  We feel confident that this workflow is correct however we do realise that there are some UX aspects that could be improved. E.g. naming of buttons (e.g. Finalise) and making it clearer where the resource they are creating is in the process. 

3. Display 
  
  With quite a bit of checkboxes and select boxes what is the best way of displaying this? 

4. Search

 We have an example of how this could work [here](https://gist.github.com/willwade/697704fbae5f05c8f542)
  (download and extract it then run the search.html in a browser)
 ![Screenshot of demo](http://i.imgur.com/FniFJRB.png)
  Any suggestions welcome ;)

5. Compare

 This has been drafted for a little later along the path. Any suggestions on how this can be done and shown easily are welcome
