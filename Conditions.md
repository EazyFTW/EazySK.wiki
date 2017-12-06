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

### **Server Version**. 

_Checks if your server version contains or doesn't contain a certain string!_

**Syntax(es)**

`[eazysk] [if] server version is %string%`

`[eazysk] [if] server version contains %string%`

**Example(s)**

    if server version contains "1.12":

        message "True, Your server is running 1.12"

    else:

        message "False, Your server is not running 1.12, it is running %server version%"

### **Skript Version**. 

_Checks if your server version contains or doesn't contain a certain string!_

**Syntax(es)**

`[eazysk] [if] skript version is %string%`

`[eazysk] [if] skript version contains %string%`

**Example(s)**

    if skript version is "2.2-dev32c":

        message "True, Your skript version is dev32c"

    else:

        message "False, Your skript version is not dev32c, it is running %skript version%"