

##Notes:

* For details of Mandrill, Mailchimp etc see [this](https://docs.google.com/document/d/1rIv5seRBxc7kAjiKI_XARzhnfE2VUS8yE30If6cNGyY/edit?usp=sharing)
* For original mock-ups see [this](https://drive.google.com/drive/u/0/#folders/0B91pKdPTCdPyVUlHQkdfRTZGZFE/0B91pKdPTCdPyd0R0bU5TOFNrZ0U) 

## Index

1. [Editing](#1-editing)
    * 1.1.1. Product type - Hardware - Advanced
    * 1.1.2. Product type - Hardware - Simple
    * 1.1.3. Product type - Hardware - Low-tech
    * 1.1.4. Product type - Software/App 
    * 1.1.5. Product type - Vocabulary
    * 1.1.6. Product type - Accessory
    * 1.1.7. Supplier
2. [Flat pages](#2-flat-pages)
3. [Contact form](#3-contact-form)
4. [Moderation](#4-moderation)
5. [User settings - view](#5-user-settings-view)
6. [Admin-User settings](#admin-user-settings)
7. [Display view](#7-display-view)
8. [Search (/homepage)](#8-search-homepage)
9. [Registration](#9-registration)
10. [Emails-out](#10-emails-out)

***


#1. Editing
##MUST
* Be allowed by registered users
* Anybody can edit any item already created. All edits are moderated by one of the users in the Moderator group
* Should be able to edit the five different aspects: Hardware, Suppliers, Software, Vocabulary,  
* Edit - same as create screen but with a textfield 'summary of changes for moderator'. 

##SHOULD
* Note that all pages should have a version history. Edits are made to the latest version.  
* If a edit is in place - Lock the page for editing until moderated. (i.e. place in moderation queue)
* All registered users should be able to edit Accessories. If not then this is only by admin. 

##COULD
* Auto Save
* Editors get notified by email of any new edits and to check the moderation queue
* Forms are long. How do we best display this? Multi-stage forms? (see issue [#7](https://github.com/ACECentre/SpeechBubble/issues/7) and latest dev build where Lyndon was converting to multi-stage forms)


#1.1.1 Product type - Hardware - Advanced
##MUST

##SHOULD

##COULD

#1.1.2 Product type - Hardware - Simple
##MUST

##SHOULD

##COULD

#1.1.3 Product type - Hardware - Low-tech
##MUST

##SHOULD

##COULD

#1.1.4 Product type - Software/App
##MUST

##SHOULD

##COULD

#1.1.5 Product type - Vocabulary
##MUST

##SHOULD

##COULD

#1.1.6 Product type - Accessory
##MUST

##SHOULD

##COULD


#1.1.6 Supplier 
##MUST

##SHOULD

##COULD

#2. Flat pages
##MUST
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

##SHOULD
* Most of these pages are text. Hence it makes sense putting them on the server as markdown if possible. 

##COULD
* Allow for a dynamic route e.g. /path - if path not defined then try and file the static file in /filesys/pages/path - and if not found then provide 404. 
* Use [harp](https://www.npmjs.com/package/harp)? 

#3. Contact form
## COULD
* Have a contact form page. Email sent to a predefined address in a config file. 
* Email sent by Mandrill API

#4. Moderation
##MUST
* Moderation only allowed to 'Moderators'
* All edits & creates of 1.1.1 to 1.1.5 must be put in modeation queue unless by a moderator/admin. 
* Queue displays a list of items to be moderated, who last edited, when and any notes followed by the action: Modearate, Publish, Decline edit
* On clicking 'moderate' it provides access to the edit screen. If accepted then moderator can press "Publish". 
* On clicking 'Decline' moderator is asked for a comment. Email sent to editor. Product is 'unlocked' and editor is asked to make any further changes again. The editied version is kept in the version history but not made live. i.e. the discussion and declined version can be seen if client clicks on the version history 

##SHOULD
* Version history should be seen by anyone 

##COULD
* Version history could be by signed in members only. 


#5. User settings view
##MUST
* Each user can access their own profile page. 
* Each user can change their firstname, lastname, role (professionnal,parent,aac user, other), region (UK, Europe, USA, Australia, Other) and whether to be on the mailing list

##SHOULD
* unchecking mailing list unsubscribes from mailchimp 

##COULD
* Each user could have displayed a list of their edited pages
* Each user could have displayed a list of their favourited pages 

#6. Admin-User settings
##MUST
* Admin should have access to a page to list current users and change their role from Standard,Moderator, Admin

##SHOULD
* be able to disable (inactive) a user

##COULD
* be able to delete a user with warning

#7. Display view
##MUST
* Display each product type individually. 
* Display in a intuitive manner (see User Stories brief for more information)

##SHOULD
* Show relationships between product types. E.g. If hit a Software - show related vocabularies and related hardware. 
* Provide a comments system. Disqus is fine. Ideally should link with the login/auth system of site. 
* Provide a rating system for hardware and software (see issue [#21](https://github.com/ACECentre/SpeechBubble/issues/21))  

>     Hardware
>     Reliability
>     Appearance
>     Ease of use

>     Software
>     Ease of use
>     Ease of editing
>     Reliability

##COULD

#8. Search (/Homepage)
##MUST

##SHOULD

##COULD

#9. Registration

##MUST
* Collect the following fields: firstname, lastname, role (professionnal,parent,aac user, other), region (UK, Europe, USA, Australia, Other) and whether to be on the mailing list (checkbox)
* Require firstname, email and password to create a new account
* Take the user to account page on success.
* If mailing-list checked then [subscribe to Mailchimp list](https://apidocs.mailchimp.com/api/2.0/lists/subscribe.php) 

`    mcout = mailchimp_client.lists.subscribe('ec5a06da07', {'email':_email_}, {'groupings': [{'id': 11085,'groups': ('SpeechBubble','')}], 'optin_ip':usersip, 'LOCATION':'Unspecified','POINT':'SpeechBubble','TYPE':_role_},'html', True, True, False)`


##SHOULD
* Send a welcome email. 
* Have a templatable email 

##COULD
* Require the user to click link in welcome email to validate their email address before being able to login
* Use Mandrill-API for mailings 


#10. Emails-out

##SHOULD
* Be templatable
* Make use of Mandrill-API for mailing out
