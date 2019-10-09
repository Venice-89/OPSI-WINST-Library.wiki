## removeMSI ##
This script can help you to easiely remove a bunch of installed programs.\
For example if a software consists of several MSI Packages.\
Just collect all the MSIIDs and put them together in a simple config file.\
This function will do the rest for you. Including error handling !

**Aufruf:**\
set $result$ = removeMSI("dummy")\
**NOTE:** $result$ must be from Type "StringList"

**config**\
Im %ScriptDir% muss eine Datei msi.conf liegen. Diese enthält das Mapping MSI:Description im folgenden Format:\
Beschreibung der Software:{meine-msi-id}\
Beispiel Paket: apple-itunes

**Retrurn StringList**\
You will get the following information back (in case of an error):

[0] = Description\
[1] = ExitCode\
[2] = Error Desciption (If known, otherwise UNKNOWN)\
-> isFatalError

In case of ExitCode 0, 1605, 1641 or 3010 you will only get the following Information back:

[0] = All Products uninstalled\
[1] = 0\
[2] = All Products uninstalled