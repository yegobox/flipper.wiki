# Overview
Back up the data is a known mechanism of making sure the data are not lost in case of incident
users expect somehow that their data are preserved and they can rely on the system they are using.
# How does it work?
We adopt the same strategy as WhatsApp, where a user needs to opt-in with his Gmail account to upload
data to his google drive, after the first backup the other backups should be done at an interval of 5 minutes.
the expectation is that if we have two phones with the same email used as a backup, one should have all data from the other,
the only problem is that data could be overwritten by each other but that is fine as this is not synced.
> Before backing up we first download the latest data and name it something else e.g mdbx.dat.1
> Then we upload the local copy we have, after uploading the local copy then we override the local copy with the downloaded version

***

- [ ] Back up for the first time ask the email to use on backup
- [ ] If the first backup worked, it should back up every 5 minutes
- [ ] to test two devices should have the same data after 5 minutes. if these devices are using the same backup email.

## User story
As a user, I want to use my google drive to save my data so that when I change the phone, I can use the same backup and restore the data back.
The backup should happen afterward even without my knowledge