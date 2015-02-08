#SpeechBubble MoSCoW 


##Notes:

* For original mock-ups see [this](https://drive.google.com/drive/u/0/#folders/0B91pKdPTCdPyVUlHQkdfRTZGZFE/0B91pKdPTCdPyd0R0bU5TOFNrZ0U) 
* For original 'Edit view' screen 'if' logic (NB: This is pseudocode) see [this](https://drive.google.com/folderview?id=0B91pKdPTCdPyfkhhbkFzcmJpbVV6ZGdVVE1zdWwzLU1uNDl5OVJDTU5MMG53N3VpUy03UzA&usp=sharing) (NB: Most of this logic is in place in current dev branch. Individual links are linked below)
* Just as an aside.. Server details: We have in place a [BigV server from ByteMark](http://www.bigv.io) running Debian Wheezy and running a modified version of [symbiosis](http://symbiosis.bytemark.co.uk). Server is running a couple of small flask based site (http://aacinfo.com) and a couple of small scripts.  Happy to consider looking at something else for SpeechBubble if needed. 


## Index

1. [Creating](#1-creating)
2. [Editing](#2-editing)
    * [2.1. Product type - Hardware - Advanced](#21-product-type---hardware---advanced)
    * [2.2. Product type - Hardware - Simple](#22-product-type---hardware---simple)
    * [2.3. Product type - Hardware - Low-tech](#23-product-type---hardware---low-tech)
    * [2.4. Product type - Software/App](#24-product-type---software-app) 
    * [2.5. Product type - Vocabulary](#25-product-type---vocabulary)
    * [2.6. Supplier](#26-product-type---supplier)
    * [2.7. Product type - Accessory](#27-product-type---accessory)
3. [Flat pages](#3-flat-pages)
4. [Contact form](#4-contact-form)
5. [Moderation](#5-moderation)
6. [User settings - view](#6-user-settings-view)
7. [Admin-User settings](#7-admin-user-settings)
8. [Display views](#8-display-view)
9. [Search (/homepage)](#9-search-homepage)
10. [Registration](#10-registration)
11. [Emails-out](#2-emails-out)
12. [Compare](#12-compare)
13. [Comments](#13-comments)
14. [Ratings](#14-ratings)

***

#1. Creating

NB: Some of the Must-Should-Could elements specific to different areas are found in Moderation & Editing. 

###Must
* Provide a easy to use interface to allow a regular logged in user to create the different Product types available (2.1-2.6) creation process. (see current dev branch for the startings of this). These can end up being very long with numerous checkboxes and select boxes.   
* Allow a user to create entries for each of the Product types discussed below (See [2.1](#21-product-type---hardware---advanced)-[2.6](#26-product-type---supplier)) - excluding accessory pages. For an overview of these [see also this image](https://drive.google.com/file/d/0B91pKdPTCdPybEcwMEFTdm83MTA/view?usp=sharing).
* The logic and definition of each product type needs to be flexible. As new features get added or become redundant we need a way of maintaining the system. (This was one of the core decisions behind going to a bespoke system rather than developing django). It can be some kind of template, XML file or something else. i.e. it will not be regular in the long term but in the first 6 months it is expected this logic may get altered quite a bit. 
* On submitting new entries, some validation should occur of the form fields and the entry put into the moderation queue. See [Moderation](#5-moderation) for more information. 

###Should
* Any logged in user can create. 

#Could
* [select2](https://select2.github.io/examples.html) may be of use
* To make options easier it has been suggested to display elements on a IF/ELSE style - so IF i selected 'Symbols' a whole range of options are then shown. If I don't then the supporting options are not shown. The entire process could be designed like this - or just the major steps.

#1. Editing/Creating

###Must
* Be allowed by registered users
* Anybody can edit any item already created. All edits are [moderation](#5-moderation) by one of the users in the Moderator group
* Should be able to edit the five major product types: Hardware, Suppliers, Software, Vocabulary. 
* Creation of an Accessory page not required - only by Admin or moderators. Edit however is allowed of the accessory page. 
* Edit - same as create screen but with a textfield displayed neatly 'summary of changes for moderator'. Think of this as a line in a git commit. 
* Deletes only possible by admin. Equipment can be marked as "Discontinued" which makes it unavailable to the simplified search interface. 
* Each item must have a unique url. URL's should be simple as possible. domain.com/_title_ of product for example. A moderator (not editor) can change the URL but this does not need to be shown explicitly (e.g. Under an "advanced" tab for example). If a route for _title_ already exists then urls should be _title_n where n is incremental. 
 

###Should
* Note that all pages should have a version history. Edits are made to the latest version.  
* If a edit is in place - Lock the page for editing until moderated. (i.e. place in moderation queue). 

###Could
* Auto Save
* Editors get notified by email of any new edits and to check the moderation queue
* For different versions of the entry its suggested that domain.com/1010151234/_title_ may be suitable where 101010141234 is DMYHM . Happy for a better suggestion. 

#2.1 Product type - Hardware - Advanced

Think of this as a PC/iPad/Tablet. An example of this is a iPad, an [Accent 1000](http://www.liberator.co.uk/accent-1000.html) or [SB10](http://www.smartboxat.com/products/sb10/) (which by the way are both a Dell Latitude 10 tablets. We will be putting in a generic tablet from a PC supplier when its appropriate)

There is associated Software (and thus Vocabulary)  for these systems
 
###Must

* Have the range of fields available to edit/create as seen in [forms.py](https://github.com/ACECentre/SpeechBubble/blob/dev/speechbubble/forms.py#L287)
* Have [additional fields](https://docs.google.com/file/d/0B91pKdPTCdPydzlLajRMUEZPcWM/edit) such as Multiple images (maximum of 4) which are uploaded to the site 
* Note if a associated Software is selected then user is directed to choose the Software.
* If software does not exist to user then they a hint is provided that they must make this first. 


#2.2 Product type - Hardware - Simple

Think of this as a talking button. i.e. it has a standard AA battery and a recordable chip in it that can record your voice then play it back when a button is hit. Devices can have one more or many buttons on them. An example of this is a [TechTalk](http://www.evas.com/Datasheets/AMDITECH.htm) or a [LittleStep](http://www.inclusive.co.uk/ablenet-littlemack-p2041)

Note there is no associated Software or Vocabulary for these systems. 

###Must

* Have the range of fields available to edit/create as seen in [forms.py](https://github.com/ACECentre/SpeechBubble/blob/dev/speechbubble/forms.py#L92)
* Have [additional fields](https://docs.google.com/file/d/0B91pKdPTCdPydzlLajRMUEZPcWM/edit) such as Multiple images (maximum of 4) which are uploaded to the site 

#2.3 Product type - Hardware - Low-tech

Think of this as a paper based book - or resource you create to print in paper. An example of this is [PODD](http://www.novita.org.au/Content.aspx?p=683) or [Look2Talk](http://acecentre.org.uk/look2talk-complete2)

Note there is no associated Software or Vocabulary for these systems. 
Note this type is a SHOULD overall.

###Must
* Low-tech has the following fields: Title, Description (Long Text), Associated Links (3 max urls), Support Link (1 url), Images (4 max), Cost (£,$,Aud), Requirements (Text), Manufacturer/Author. 

###Should
* Comments and ratings (This is explicit in [Comments](#13-comments) and [Ratings](#14-ratings) however the real strength of this area is in the ratings and comments)


#2.4 Product type - Software/App

This is software that runs on a Hardware - Advanced system. Examples include [Tobii Communicator](http://www.tobii.com/en/assistive-technology/global/products/software/tobii-communicator/), [The Grid 2](http://sensorysoftware.com/grid-software-for-aac/grid2_aac_software/) or apps such as [Proloquo2Go](http://www.assistiveware.com/product/proloquo2go). Note some Hardware can run multiple Software's. (e.g. an iPad can have multiple apps.) Some hardware can only run one software (e.g. [Nova Chat](http://www.liberator.co.uk/nova-chat-8.html)). Some software can run on multiple systems (e.g. [Compass](http://www.tobiidynavox.com/compass-overview/) runs on iOS, Windows and Android)

See [Edit detail for Software](https://docs.google.com/file/d/0B91pKdPTCdPyWmRvdzNxUDZYbjg/edit) for more information for the fields. Note that these are most up-to-date in the current dev branch. 

###Must

* Have the range of fields available to edit/create as seen in [forms.py](https://github.com/ACECentre/SpeechBubble/blob/dev/speechbubble/forms.py#604)
* Support other aspects in the forms notably linking to associated Vocabulary and Hardware. An overview can be seen [here](https://docs.google.com/file/d/0B91pKdPTCdPyWmRvdzNxUDZYbjg/edit). 
* Note if a user selects "Works on a dedicated device" then it will provide a select box with only devices marked 'Dedicated'.

###Should

* Note the intricacy of selecting vocabs. This is a Should

#2.5 Product type - Vocabulary

This is how the words are laid out in the system (NB: Software, Hardware-Simple and Hardware-Low-tech can all have vocabulary). For example we could lay the words out with 'core' words (e.g. Me, Go, Want) or lots of nouns in topic pages 'School', 'Food', 'Cinema'). We may use phrases  or we may use singular words. We also may use [symbols](http://www.widgit.com/symbols/index.htm) (its the same as an icon) to help support individuals with poor eyesight or literacy. Here is an [example of some types of Vocabulary that run in the Grid 2 software](http://www.smartboxat.com/software/grid-sets/). Some software has only one Vocabulary (such as many iPad apps). Some (such as the Grid) have many. Some may have None but allow the language to be laid out in a certain way. 

Vocabularies take on some of their features from the parent Software. E.g. think of an app - it may have only Vocabulary installed therefore it has the same price, urls, etc, access method .. But a lot of these can be over-ridden at the vocabulary level. Take for example an  [Accent 1000](http://www.liberator.co.uk/accent-1000.html) which runs [NuVoice Software](http://www.prentrom.com/downloads/pass?id=205). This software is technically free (supplied only with a Accent device) supports all access methods. However the Vocabulary [CoreScanner](https://aaclanguagelab.com/blog/core-scanner-an-aac-language-program-designed-for-switch-scanning) is only designed for Switch Scanning. So at the software level everything would be ticked - but at the Vocabulary level CoreScanner would only have Switch access as the access method. 

###Must
* Have the range of fields available to edit/create as seen in [forms.py](https://github.com/ACECentre/SpeechBubble/blob/dev/speechbubble/forms.py#489) . (Note logic in [Edit view](https://docs.google.com/file/d/0B91pKdPTCdPyVWdHeEFoYWk0TE0/edit) has been further tweaked and is correct in the forms.py currently.)


#2.6 Supplier 
###Must
* Each supplier has a name, URL, support details (text field), region
* One region for each Supplier
* If a supplier has multiple regions they should enter their details in multiple times

###Should
* regions are listed in a region table in the database or file (i.e. editable by a sysadmin). Just a string. 
* regions should be at outset: UK, Europe, Australia, USA, Worldwide. 

###Could
* regions could have an admin view
* Each supplier could have multiple regions. 

#2.7 Product type - Accessory

This is a standalone page with a table listing things. E.g. Cases for iPads or Speakers or Different specialist mice. Each entry does not have to have its own page. [This gives you an idea of the kind of thing I'm thinking](http://appsforaac.net/content/ipad-cases).  

NB: This is not a MUST overall. It's a should. If we have flat pages then this may be possible with flat pages in the first instance.

See [Edit detail for Software](https://docs.google.com/file/d/0B91pKdPTCdPyOTZfVUx3QWxZc1k/edit) for more information for the fields. NB: Was called "AssociatedList" in original mockups. 

###Must
* Each "Accessory Page" has title, Long Text, Images (Multiple), and an associated List
* Each associated accessory list entry has: Title, Text (450), Associated Links (3 max), Images (3 max), Cost, Manufacturer/Author. 
* All accessory pages are listed under /accessories - a list of the accessory lists are then presented. 

###Should
* Each entry is just presented to the end user as a table. Each item in the list does not have to have its own separate page. 
 

#3. Flat pages
###Must
* A number of static pages need to exist. These are at present 

    * accessibility
    * privacy-policy
    * contact-details
    * help/
        * overview
        * Glossary
    * resources/
        * what-is-a-communication-aid
        * assessing-for-a-communicaion-aid

* These pages need to be editable

###Should
* Should be a standard design that follows the design pattern of the site i.e. a template with a drop-in area
* Most of these pages are styled text with some images/links. Hence it makes sense putting them on the server as markdown if possible. 

###Could
* Allow for a dynamic route e.g. /path - if path not defined then try and file the static file in /filesys/pages/path - and if not found then provide 404.
* Could be a jade file.  
* Could be simply a template 'flat-pages.html' with the main body variable calling in a jade template lookup from the path. 
* Jade is nice but would like to make use of the markdown particularly for the non-savvy users in the office. Think this is just a filter in Jade. 


(For the record I'm leaving this here.. make use of [markdown extensions](https://en.wikipedia.org/wiki/Markdown#Extensions), notably [TOC (node-gfmtoc)](https://github.com/hail2u/node-gfmtoc) ([or marked-toc](https://www.npmjs.com/package/marked-toc), [or maybe node-discount which does this built-in](https://github.com/tj/node-discount)) for better styling - particularly for long pages. [This may help!](https://github.com/cko/markdown-node-guide))

#4. Contact form
##Must
* have a contact page (see flat-pages)

##Could
* Have a contact form page. Email sent to a predefined address in a config file. 
* Email sent by Mandrill API

#5. Moderation

NB: This is one area that Lyndon's dev branch has pretty much cracked. 

###Must
* Moderation only allowed to 'Moderators'
* All edits & creates of 2.1 to 2.5 must be put in modeation queue unless by a moderator/admin. 
* Queue displays a list of items to be moderated, who last edited, when and any notes followed by the action: Modearate, Publish, Decline edit
* On clicking 'moderate' it provides access to the edit screen. If accepted then moderator can press "Publish". 
* On clicking 'Decline' moderator is asked for a comment. Email sent to editor. Product is 'unlocked' and editor is asked to make any further changes again. The editied version is kept in the version history but not made live. i.e. the discussion and declined version can be seen if client clicks on the version history 

###Should
* Version history should be seen by anyone 

###Could
* Version history could be by signed in members only. 


#6. User settings view
###Must
* Each user can access their own profile page. 
* Each user can change their firstname, lastname, role (professionnal,parent,aac user, other), region (UK, Europe, USA, Australia, Other) and whether to be on the mailing list

###Should
* unchecking mailing list unsubscribes from mailchimp 

###Could
* Each user could have displayed a list of their edited pages
* Each user could have displayed a list of their favourited pages 

#7. Admin-User settings
###Must
* Admin should have access to a page to list current users and change their role from Standard,Moderator, Admin

###Should
* be able to disable (inactive) a user

###Could
* be able to delete a user with warning

#8. Display view
###Must
* Display each product type individually. 
* Display in a intuitive manner (see User Stories brief for more information and [issue #20](https://github.com/ACECentre/SpeechBubble/issues/20) for discussion re: icons)

###Should
* Show relationships between product types. E.g. If hit a Software - show related vocabularies and related hardware. 
* Provide a [comments system](#13-comments). 
* Provide a [ratings system](#14-ratings).
* Any links to play.google.com or itunes needs to go via a LinkDoubler account to help pay for the ongoing development and upkeep of the site. 
* Display suppliers

###Could
* Display associated supported products for each supplier 
* If a user is from the states the site could change the regional information shown to the user. e.g. default to $ for pricing and region: US making all other regions in search lower priority. 
* The site will have a lot of terms that we need to standardise. We intend to do this in a flat page ("Glossary") however these terms could automagically  be styled across the site to indicate that there is a definition available. When clicked a short 'tooltip' could occur defining the word. 

#9. Search (/Homepage)
 

###Must
* Provide an interface to specifically choose all types that run on a particular type of hardware or operating system
* Provide an interface to also search for Devices, Vocabulary and Software. 
* On clicking this it would provide a form of relevant items (similar to the edit form of each) to allow a user to search on features 


###Should
* Be able to search on a range of predefined aspects - which may map to multiple fields across multiple different product types. 
* Allow to search across all product types (excluding Suppliers and Accessories) which meet the criteria. Note there will need to be a mapping between these front-end search terms and the relevant fields in the product types.  An example mock-up can be seen following the links here [(issue #17)](https://github.com/ACECentre/SpeechBubble/issues/14). Note that not all items are in Vocabularies. For example if you select "NO" to predefined vocabulary then the search will look through ALL items with or without associated vocabularies AND Devices AND Software which meet the other criteria (Access and dedicated features). 

###Could
* Provide an interface to list all suppliers, with a filter of region.
* Provide an interface to search all-text across site
* Provide a way of getting a hard link to the search for future use. This has another benefit - we could create links to these searches e.g. "iPad Apps that are text based only", "Devices that support eyegaze" etc. 

#10. Registration

###Must
* Collect the following fields: firstname, lastname, role (professionnal,parent,aac user, other), region (UK, Europe, USA, Australia, Other) and whether to be on the mailing list (checkbox)
* Require firstname, email and password to create a new account
* Take the user to account page on success.
* If mailing-list checked then [subscribe to Mailchimp list](https://apidocs.mailchimp.com/api/2.0/lists/subscribe.php) 

`    mcout = mailchimp_client.lists.subscribe('ec5a06da07', {'email':_email_}, {'groupings': [{'id': 11085,'groups': ('SpeechBubble','')}], 'optin_ip':usersip, 'LOCATION':'Unspecified','POINT':'SpeechBubble','TYPE':_role_},'html', True, True, False)`


###Should
* Send a welcome email. 
* Have a templatable email 

###Could
* Require the user to click link in welcome email to validate their email address before being able to login
* Use Mandrill-API for mailings 
* Try and detect spam accounts

#2. Emails-out

###Should
* Be templatable
* Make use of Mandrill-API for mailing out

#12. Compare 
Please see 'User stories brief' for more information
Also see [issue #16](https://github.com/ACECentre/SpeechBubble/issues/16) for more info

###Must
* Maximum of 4 items to compare. (may reduce this to three if we don't have the screen space)
* You can only compare any product type with any other of the same type (e.g. a hardware with a hardware, software with a software).
* A visual 'compare queue' in a static pane on the page (side bar somewhere)
* A method of adding items from each item description (in detail view etc)
* A method of removing items from the queue.
* A display view of seeing items side by side.

#13. Comments
###Must
* Comments on all types excluding accessory pages.  [2.1](#21-product-type---hardware---advanced)-[2.6](#26-product-type---supplier). 
* Have a method of reviewing comments. 

###Should
* Comments should be moderated. This can be done via Disqus or other external site if required
* Have some spam filtering systems. 
* [SSO](https://help.disqus.com/customer/portal/articles/236206-integrating-single-sign-on) if using a external comments provider

###Could
* Moderation be done via a admin screen available to moderators. 

#14. Ratings
###Must
* Provide a rating system for hardware, software and suppliers (see issue [#21](https://github.com/ACECentre/SpeechBubble/issues/21))  

>     Hardware
    >>     Reliability
    >>     Appearance
    >>     Ease of use

>     Software
    >>     Ease of use
    >>     Ease of editing
    >>     Reliability

>     Suppliers
    >>     Support


