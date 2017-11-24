# Contacts & Calendar

Within terminal you can export from the evolution-data-server backend:
> syncevolution --export /home/phablet/Documents/contacts.vcf backend=evolution-contacts
> syncevolution --export /home/phablet/Documents/calendar.vcs backend=evolution-calendar

# Text Messages

Copy the sqlite3 database file from the phone:
> /home/phablet/.local/share/history-service/history.sqlite

Note: We will probably need a script to import this into whatever we choose as a message store on the Gemini.

# Notes (Reminders?)
Stored as pairs of .info and .enml files in this directory:
> /home/phablet/.local/share/com.ubuntu.reminders/@local/

