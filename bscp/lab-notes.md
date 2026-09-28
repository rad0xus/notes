### Access Control Labs

- robots.txt
- website source code / observer js response using browser developer tools
- to repeatedly change interceptable parameters at every request use proxy
- modify json requests whereever possible. for example, if email is alone sent as a json, add an id/roleid field to modify roleid.
- test for horizontal privesc /my-account?id=weiner /my-account?id=carlos
- find someone's user id by checking their posts
- easy lev IDORs are just sequences, be in req id or anything - downloading transcript as X.txt where X is a number.
- X-Original-URL reqs can be processed by the backend server. Check for X-Original-URL: / as a req header via repeater. A response would mean the backend server processing the header.
- Change POST to POSTX and use the session cookie of a non-admin user in the request of the admin user trying to upgrade a user. Then, change request method to GET. Method based access control circumvent. Don't change the username of the upgrading user in POSTX, change the username only when explicitly - 'missing parameter- username' appears confirmed.
- If the upgrade request is intercepted-> take that intercepted request and replace the session cookie with the non-admin user session cookie and replace the username with the non-admin user name.
- If the upgrade access is GET request, and then you try to ofcourse - upgrade a non-admin to admin user simply by GET request! But then you need to be careful about missing headers! For example you might need the Referer header also - that is referer based access control vuln.

### Insecure Deserialization
- PHP object creation for serialization, 'O' means Object, 's' field indicates number of characters, 'b' indicates boolean.
- how PHP compares data of different types php version (eg: 7.X)
- datatype 'i' indicates integer (eg: i:0)
