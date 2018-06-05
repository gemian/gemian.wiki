# Contacts & Calendar

First export your contacts from existing device:

* [UbuntuTouchExport](UbuntuTouchExport)
* Other phones...

Then import it into Gemini:

> syncevolution backend=evolution-contacts --import contacts.vcf

> syncevolution backend=evolution-calendar --import calendar.vcs

NOTE: You may also need to apt-get install syncevolution before the import command will work. You can verify the import by using the evolution application. There are also keyboard friendly UI's [Contacts](https://gemian.thinkglobally.org/#Contacts) and [Calendar](https://gemian.thinkglobally.org/#Calendar).
