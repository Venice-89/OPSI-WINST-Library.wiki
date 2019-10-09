## removeMSI ##
This script can help you to easiely remove a bunch of installed programs.\
For example if a software consists of several MSI Packages.\
Just collect all the MSIIDs and put them together in a simple config file.\
This function will do the rest for you. Including error handling !

## **Call:**
`set $result$ = removeMSI("configfile")`\
**NOTE:**\
* $result$ must be from Type "StringList"\
* "configfile" must be a file in the rootdirectory (%scriptpath%) of your Package. If your file is not found, we are searching for msi.conf

## **configfile Syntax:**
`<desciption>:<MSIID>[:<continueOnErrorflag>]`

description -> A desciption of the software product\
MSID -> The MSIID, look at your Registry ! (x86 or x64 - both is working)\
continueOnErrorflag ->(optional) If it's set to "True" the script won't stop in the case of an error (for example bad exitcode)\

## **Configfile Example:**
In this Case, if the MSI Installer gives a bad Exitcode, the script doesn't stop \
`vcredist_x64_2008_Part1:{8220EEFE-38CD-377E-8595-13398D740ACE}:true`\
\
In this case, if the MSI Installer gives a bad Exitcode, the a isFatalError is called and the script will stop \
`vcredist_x64_2010:{1D8E6291-B0D5-35EC-8441-6616F567A0F7}`

## **Retrurn StringList (Output):**
You will get the following information back (in case of an error):

[0] = Description\
[1] = ExitCode\
[2] = Error Desciption (If known, otherwise UNKNOWN)\
-> isFatalError

In case of ExitCode 0, 1605, 1641 or 3010 you will only get the following Information back:

[0] = All Products uninstalled\
[1] = 0\
[2] = All Products uninstalled