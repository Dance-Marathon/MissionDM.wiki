# MissionDM Wiki

Here is the Wiki for the repository. Keep this up to date when anything important is changed, make sure to provide good documentation to future developers in the project!

---
## Keys Needed

In order for this application to work correctly, the `config.json` file located in `src/app/missiondm_server` directory must be created and uploaded with the necessary API keys.   

__Keys Needed__   
* [Facebook API](https://developers.facebook.com/) - Handles Facebook connection for users
* [Mailgun API](https://www.mailgun.com/) - Handles email dispatch to users
* [Sentry.io API (Raven)](https://sentry.io/welcome/) - Handles error logging
* [Github API](https://developer.github.com/) - Handles Github integration

---
## Known Bugs & Fixes
### These are known issues that occur when using the app.

All of these issues are on the list of todo fixes for future updates.

__Issue:__ Mobile login will not work.   
__Solution:__ Mobile login for iOS devices should use the Safari browser to login. Android users should be able to use the Chrome or other browser for login successfully.

__Issue:__ Login fails or login pages says an error has occurred with Facebook login.   
__Solution:__ Make sure to close any previously open Facebook login windows that were still open on your computer. Clear your browser cookies.

__Issue:__ The text entry box for the sign up for emails box can be edited by multiple users in parallel
__Solution:__ Very strange bug but most of the time the users will not edit it as it automatically fills with their facebook attached email. 

