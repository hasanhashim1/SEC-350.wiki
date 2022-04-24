# Creating an Authentication Index:
I did the following steps:
1. I went to the graylog via mgmt01from there:
* system -> indices
2. I created a new index and then I changed the following entry:
* Title:  authentication
* Descripition: An authentication events
* Index prefix: auth
3. From the top menu: streams
4. I clicked create stream button and then I changed the following:
* Title: authentication stream
* Description: linux and vyos authentication events
* Index Set: authentification
5. and then I clicked at the box that says 'remove mathches from 'All messages' stream' (add blue check mark)
6. save
-scroll down to the newly created authentication, click manage rules, click add stream rule, change/add the following settings
--Field: tag
--Type: match regular expression
--Value: zeek_*
-save
-click start stream

# Create an authentication stream
I did the following steps for it:
1. I clicked on the log that says 'failed password for invalid user'
2. in the line with the envelope I clicked the 'Test Against Streams" dropdown menu, I selected authentication and then I Changed the following:
* facilitty_num =4
* level =6
* Manage stream rules = a message must match all of the following rules
* I'm done




