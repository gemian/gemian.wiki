= Contacts

First export your contacts from existing device:

* [UbuntuTouchContactsExport](UbuntuTouchContactsExport)
* Other phones...

Then import it into Gemini:

> syncevolution backend=evolution-contacts --import contacts.vcf

NOTE: Assumption that we will use evolution-data-server as the contacts store on the device (this will be independent of the UI), you may also need to apt-get install syncevolution before the import command will work.