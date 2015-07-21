#COMPOSE IDM Overview.

## General Description
COMPOSE IDM offers an identity management platform.  COMPOSE IDM provides APIs (with or without captcha verification) to create users. Also, COMPOSE IDM has proper OAuth2 interfaces to make it friendly with external (to compose) applications that may desire to integrate users with COMPOSE IDM.

## The COMPOSE IDM Attribute Based Model

[[The Attribute Model]]

## Client Libraries

To enable users to take advantage of the authentication features offered by IDM, there are a number of client libraries available for this purpose:

* Use simple-oauth2 following the "examples" folder of this project
* Use the compose-auth node for NodeRed: https://github.com/nopbyte/compose-idm-node-red
## The Attribute Based Model of COMPOSE IDM
* There are also a number of pages accessing the functionalities from IDM from browser javascript in the idm-pages project: [https://github.com/nopbyte/idm-pages]


COMPOSE IDM is an attribute based IDM system described initially in this deliverable: 

http://www.compose-project.eu/sites/default/files/publications/D5.2.1%20Prototype%20providing%20identity%20management%20and%20provenance%20in%20COMPOSE.pdf

A later extension to cover generic attributes based on user-defined groups which enforce access control to attributes.  The idea behind this extension was published as a paper available here:

http://link.springer.com/chapter/10.1007/978-3-319-19656-5_40#



 

