# Conditions Documentation

You can find all of EazySK's Conditions below!

### **Max Players**. 

_Checks if the max player's of your server is a certain integer!_

**Syntax(es)**

`[eazysk] [if] max players [of server] (is not|isn't) %integer%`

`[eazysk] [if] max players [of server] is %integer%`

**Example(s)**

    if max players of server is "12":

        message "True, There are 12 max people allowed on this server!"

    else:

        message "False, There are %max players% max people allowed on this server!"

### **Server Version Contains**. 

_Checks if your server version contains or doesn't contain a certain string!_

**Syntax(es)**

`[eazysk] [if] server version (does not|doesn't) contain %string%`

`[eazysk] [if] server version contains %string%`

**Example(s)**

    if server version contains "1.12":

        message "True, Your server is running 1.12"

    else:

        message "False, Your server is not running 1.12, it is running %server version%"