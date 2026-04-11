# ACCESS CONTROL

- Access control means --> who can perform and what actions can be performed by the same or access resources

- Authentication confirms that the user is who they say they are.
- Session management identifies which subsequent HTTP requests are being made by that same user.
- Access control determines whether the user is allowed to carry out the action that they are attempting to perform


## TYPES OF ACCESS CONTROl:

- VERTICAL ACCESS CONTROL --> Here differnt access based on privilage ( admin and users)

- HORIZONTAL ACCESS CONTROL --> users have their own acc and can perform action onlt withing their account [ user 1 and user 2 ]
    
- CONTEXT DEPENDENT ACCESS CONTROL --> Context-dependent access controls restrict access to functionality and resources based upon the state of the application or the user's interaction with it.



# Unprotected admin functionality

- Here using `robots.txt` i was able to get `Disallowed:endpoints` [ endpoint which users can use ] 

- `security by obscurity` --> making endpoint bit more complicated so the attackers can guess it easily , still once they get the endpoint name , they can access the admin page [ before : `\admin` After: `\admin-yr3e1`]
##

#  Unprotected admin functionality with unpredictable URL

- In this lab , i chose `view page source` and then there i could fini the endpoint for admin [ this time `robots.txt` did not give the endpoint required ]


# Parameter based access control methods

- Some applications store the users credential and roles in a user-controllable location ,  such as :
    - The hidden field
    - A Cookie
    - A preset query String parameter

## LAB -  User role controlled by request parameter

- The lab has an admin panel [ WE NEED ACCESS TO THIS ]
- I tried ` robots.txt` --> nothing found 
- Then viewed page source and browsed --> NOTHING FOUND
- Then used Burp-Suite and captured the https via intercept and then sent to repeater
- Then I logged into the account and again captured the `https` .
- Then there i found `ADMIN=false` i changed it to `ADMIN=true` and hit send
- I found i was able to access the admin panel 
- Then i went to website and went to `inspect-->Storage-->Cookies` and changed the `ADMIN=true`
- Hence got the access !