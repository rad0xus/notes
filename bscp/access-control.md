### Access Control Labs

#### Lab: Unprotected admin functionality
Go to the lab and view robots.txt by appending /robots.txt to the lab URL. Notice that the Disallow line discloses the path to the admin panel.
In the URL bar, replace /robots.txt with /administrator-panel to load the admin panel.
Delete carlos.

#### Lab: Unprotected admin functionality with unpredictable URL
Review the lab home page's source using Burp Suite or your web browser's developer tools.
Observe that it contains some JavaScript that discloses the URL of the admin panel.
Load the admin panel and delete carlos.

#### Lab: User role controlled by request parameter
Browse to /admin and observe that you can't access the admin panel.
Browse to the login page.
In Burp Proxy, turn interception on and enable response interception.
Complete and submit the login page, and forward the resulting request in Burp.
Observe that the response sets the cookie Admin=false. Change it to Admin=true.
Load the admin panel and delete carlos.

#### Lab: User role can be modified in user profile
This lab has an admin panel at /admin. It's only accessible to logged-in users with a roleid of 2.
Solve the lab by accessing the admin panel and using it to delete the user carlos.
You can log in to your own account using the following credentials: wiener:peter

#### Lab: User ID controlled by request parameter
Log in using the supplied credentials and go to your account page.
Note that the URL contains your username in the "id" parameter.
Send the request to Burp Repeater.
Change the "id" parameter to carlos.
Retrieve and submit the API key for carlos.

#### Lab: User ID controlled by request parameter, with unpredictable user IDs
Find a blog post by carlos.
Click on carlos and observe that the URL contains his user ID. Make a note of this ID.
Log in using the supplied credentials and access your account page.
Change the "id" parameter to the saved user ID.
Retrieve and submit the API key.

#### Lab: User ID controlled by request parameter with data leakage in redirect
Log in using the supplied credentials and access your account page.
Send the request to Burp Repeater.
Change the "id" parameter to carlos.
Observe that although the response is now redirecting you to the home page, it has a body containing the API key belonging to carlos.
Submit the API key.

#### Lab: User ID controlled by request parameter with password disclosure
Log in using the supplied credentials and access the user account page.
Change the "id" parameter in the URL to administrator.
View the response in Burp and observe that it contains the administrator's password.
Log in to the administrator account and delete carlos.

#### Lab: Insecure direct object references
Select the Live chat tab.
Send a message and then select View transcript.
Review the URL and observe that the transcripts are text files assigned a filename containing an incrementing number.
Change the filename to 1.txt and review the text. Notice a password within the chat transcript.
Return to the main lab page and log in using the stolen credentials.

#### Lab: URL-based access control can be circumvented
Try to load /admin and observe that you get blocked. Notice that the response is very plain, suggesting it may originate from a front-end system.
Send the request to Burp Repeater. Change the URL in the request line to / and add the HTTP header X-Original-URL: /invalid. Observe that the application returns a "not found" response. This indicates that the back-end system is processing the URL from the X-Original-URL header.
Change the value of the X-Original-URL header to /admin. Observe that you can now access the admin page.
To delete carlos, add ?username=carlos to the real query string, and change the X-Original-URL path to /admin/delete.

#### Lab: Method-based access control can be circumvented
Log in using the admin credentials.
Browse to the admin panel, promote carlos, and send the HTTP request to Burp Repeater.
Open a private/incognito browser window, and log in with the non-admin credentials.
Attempt to re-promote carlos with the non-admin user by copying that user's session cookie into the existing Burp Repeater request, and observe that the response says "Unauthorized".
Change the method from POST to POSTX and observe that the response changes to "missing parameter".
Convert the request to use the GET method by right-clicking and selecting "Change request method".
Change the username parameter to your username and resend the request.

#### Lab: Multi-step process with no access control on one step
Log in using the admin credentials.
Browse to the admin panel, promote carlos, and send the confirmation HTTP request to Burp Repeater.
Open a private/incognito browser window, and log in with the non-admin credentials.
Copy the non-admin user's session cookie into the existing Repeater request, change the username to yours, and replay it.

#### Lab: Referer-based access control
Log in using the admin credentials.
Browse to the admin panel, promote carlos, and send the HTTP request to Burp Repeater.
Open a private/incognito browser window, and log in with the non-admin credentials.
Browse to /admin-roles?username=carlos&action=upgrade and observe that the request is treated as unauthorized due to the absent Referer header.
Copy the non-admin user's session cookie into the existing Burp Repeater request, change the username to yours, and replay it.



