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