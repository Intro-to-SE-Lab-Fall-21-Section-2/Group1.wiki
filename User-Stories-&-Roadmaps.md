# 1. As an end-user, I want to quickly and easily log in to my email account so I can be more productive.
* The application needs to have support for client authentication through a Google account using OAUTH in order to allow users to login.
* Gmail API libraries include python functions for server side OAUTH 2.0
* Once authentication is granted, application can begin offering dynamic content to client using `Flask`.
* [Gmail API OATH 2.0](https://developers.google.com/gmail/api/auth/web-server)
* [Flask Documentation](https://flask.palletsprojects.com/en/2.0.x/quickstart/#file-uploads)

TASK BREAK DOWN:
- Provide login and sign-up page with no complexity issues 
- Provide entry fields to receive information 

Ability:
- The user can quickly login with their google account or create one.

# 2. As an end-user, I need my login to be secure so that my account is as secure as possible.
* The application must support HTTPS to ensure that all traffic between the client and server is encrypted.
* Certificate to be obtained from [letsencrypt.org](https://letsencrypt.org)
* HTTPD server to be configured with SSL enabled.
* [SSL/TLS Strong Encryption (Apache)](https://httpd.apache.org/docs/2.4/ssl/ssl_intro.html)

TASK BREAK DOWN:
- Create security questions so the users can verify it is them  
- Two factor authentication 
- Enforce username and password match to gain access  
- Hide password entry  

Ability:
- The user's login is secure with using google to sign-up and login

# 3. As an end-user, I need to be able to view my emails in a neat, compact fashion so that I may view as much information as possible.
* The Gmail API needs to be used in order to provide access to the user's inbox and drafts as well as give the application the ability to send emails. The server must also support hosting pages with dynamic content, where certain pages can only be accessed by authenticated users, and the content of the pages being served is variable depending on a number of conditions.
* Once authenticated, Gmail API returns inbox as array of `Thread` objects after the server sends a request to the remote Gmail servers.
* Server-side `Flask` function can iterate through `Thread` array, returning HTML code for each object in array.
* `Flask` to act as server and provide user-interactivity
* [`Threads` Object - Gmail API](https://developers.google.com/gmail/api/guides/threads)
* [Flask docs](https://flask.palletsprojects.com/en/2.0.x/quickstart/#)

TASK BREAK DOWN: 
- Organize the emails so they are neat  

Ability:
- The user is able to view their emails in a neat order.

# 4. As an end-user, I should be able to quickly compose an email with an easy-to-use editor so that my time is not wasted trying to deal with a confusing interface.
* The application should be able to support text entry as well as the ability to save text to the server so that the user can create and edit drafts. 
* `Flask` can receive input from the user via HTTP requests to then be passed to the Gmail API.
* Gmail API includes support for creating and sending drafts via `drafts.create` and `drafts.send` methods.
* [Sending Drafts - Gmail API](https://developers.google.com/gmail/api/guides/sending)

TASK BREAK DOWN: 
- Create an editor for compose feature 

Ability:
- The user can quickly compose an email.

# 5. As an end-user, I need to be able to send emails directly from the compose screen so that I can ensure my email is properly written before sending it.
* The application must be able to send user input back to the server, so that the server can immediately pass the input to the Gmail API as a `messages` object.
* `Flask` can construct `messages` object from user input (HTML form with text inputs for parameters `sender`, `to`, `subject`, and `message_text`). The 'messages.send' method can be used to send emails via Gmail API.
* [Sending Messages - Gmail API](https://developers.google.com/gmail/api/guides/sending)

TASK BREAK DOWN: 
- Create pop up box for users to compose a message  

Ability:
- 

# 6. As an end-user, I need to be able to search through my emails quickly so that I do not waste time trying to find a specific email.
* 'Flask' needs to receive user input for search terms via an HTTP request using an HTML form.
* Application must then use regular expressions to determine search terms.
* Once search terms are parsed, the application will execute an HTTP request to the Gmail API server.
* The Gmail API server will then return an array of `messages` objects.
* [Filtering Messages - Gmail API](https://developers.google.com/gmail/api/guides/filtering)

TASK BREAK DOWN: 
- Ensure pop up compose box allows user to stay on the page

Ability: 
- The use is able to search through the emails quickly with looking for certain key words.

# 7. As an end-user, I need my email search feature to be easy to use so that strange syntax does not hinder me from quickly searching for an email.
* Application's use of regular expression should make it easy for user to search their inboxes for emails using a variety of parameters.
* Gmail API supportsw a variety of operators in the search queery, including
  * Sender (`from:`)
  * Subject (`subject:`)
  * Attachment (`has:attachment`)
  * Attachment File Type (`filename:`)
  * Etc.
* [Gmail API Filters](https://support.google.com/mail/answer/7190)
* [Regular Expressions](https://www3.ntu.edu.sg/home/ehchua/programming/howto/Regexe.html]

TASK BREAK DOWN: 
- Create search box  

Ability:
- The user cannot search without syntax hindering them at the moment.

# 8. As an end user, I should be able to forward important emails so I do not have to worry about copy and pasting an email to send to another person.
* Client must have access to user text entry when user is viewing viewing a `messages` object so that the user may specify a recipient of the forward, as well as a button that submits the form along with an instruction to forward to Flask via an HTTP request.
* Server-side code must then create a new `messages` object, adding a preamble to the `message_text` and `subject` parameter to notify the recipient that the email is forwarded, as well as to inform the recipient of the original sender's email address.
* Finally, the server will use the `messages.send` method to send the email to a new recipient.
* [GET requests in Flask](https://flask.palletsprojects.com/en/2.0.x/quickstart/#accessing-request-data)

TASK BREAK DOWN: 
- Provide forwarding options for the user 

Ability:
- The user has the ability to forward emails to someone else.

# 9. As an end-user, I need to be able to send attachments so that crucial images and documents can be received my peers and coworker.
* Application needs to support file upload via Flask.
* Gmail API can recieve attachments using POST request.
* More information on [using Flask for file upload](https://flask.palletsprojects.com/en/2.0.x/quickstart/#file-uploads) and [uploading attachments via the Gmail API](https://developers.google.com/gmail/api/guides/uploads)

TASK BREAK DOWN: 
- Allow user to send attachments 

Ability:
- The user has the ability to send pictures, files, and etc. to other users. 