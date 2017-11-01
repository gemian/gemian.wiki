# Contacts & Calendar

First export your contacts from existing device:

* [UbuntuTouchExport](UbuntuTouchExport)
* Other phones...

Then import it into Gemini:

> syncevolution backend=evolution-contacts --import contacts.vcf

> syncevolution backend=evolution-calendar --import calendar.vcs

NOTE: Assumption that we will use evolution-data-server as the contacts/calendar store on the device (this will be independent of the UI), you may also need to apt-get install syncevolution before the import command will work. You can verify the import by using the evolution application.

# Text Messages

Need to decide upon backend for this. UT uses its own sqlite database, what do other Sailfish/Tizen use?