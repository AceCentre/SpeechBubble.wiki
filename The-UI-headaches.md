The problem with SpeechBubble

##What is SpeechBubble?

##What has been done to-date?

##So whats the problem?

Its all UI/UX based. Here are the top 5 things that are wrong.

1. Edit forms

Note the site uses AngularJS to cleverly hide/show various elements on the screen depending on elements that have been clicked however the forms are still long. Sometimes very long if you expand certain elements. 
![](http://i.imgur.com/iGiUEo3.png)
  * How can we effectively split these up in the most usable way? Multi-paged forms is one approach. Any others?
  * Some items are multi-checkboxes and items are numerous. What user pattern would be better for this?
  * There are some functions on these forms which are around moderation and accepting changes. Where should these be placed? Can we reduce the overhead for these buttons cleverly (e.g. is auto-save a good idea?)

2. Moderation. 

  We currently have a workflow a bit like this:

3. Display 
  
  With quite a bit of checkboxes and select boxes what is the best way of displaying this? 

4. Search

 We have an example of how this could work [here](https://gist.github.com/willwade/697704fbae5f05c8f542)
  (download and extract it then run the search.html in a browser)
 ![Screenshot of demo](http://i.imgur.com/FniFJRB.png)

4. Compare


