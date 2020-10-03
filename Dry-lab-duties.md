In July 2020, XingJie led a discussion on our lab's IT System, and as a group we set a plan for moving forward. Below you'll find a list of services with assigned people in charge, followed by the full spreadsheet with decisions made at that meeting. Also, for instructions on accessing these services, look to 

### Duties table
Service | Assigned Person
------- | ---------------
Google calendars and Google group email listserv | Chris
UCSF Box | Cody
Kortemme-Lab GitHub and this wiki | Chris
Slack | Amy, Chris
Public Website (Weebly) | Tanja
Guybrush | Lu, with sudo access for Lu, Rob, Connor
Lab MySQL database | Rob, XingJie
Ganon | Anum
Lab Desktops | Group effort, see the wiki page [[Lab Desktop PCs]]
CrashPlan backup/other backup | Cody
Backrub server | XingJie, Tanja

### These services used to work, but will be retired:
- Internal Website hosted on guybrush:. Still up for the moment, but no one assigned to maintenance
- kortemmeweb (old server): Down currently, as unable to update security as required by UCSF.


### Full spreadsheet from the July 2020 meeting
| Service status | Service type | Service | Duty | Suggestions | Responsible personnel | Comment|
| -------------- | ------------ | ------- | ---- | ----------- | --------------------- | ------ |
| Running | Cloud | Google calendar + group | Manage members | Very easy, no dedicated person required | | |
| Running | Cloud | BOX | Manage members, backup and archive shared data | Easy, need a person to upload current local data. Then it can be maintained by group effort. | Cody | |
| Running | Cloud | Github | Manage members | Very easy, can be assigned to an arbitrary personnel | Chris | |
| Running | Cloud | Slack | Manage members | Very easy, can be assigned to an arbitrary personnel | Chris, Amy | |
| Running | Cloud | Weebly | Update lab web page | Easy, can be assigned to an arbitrary personnel or be maintained by group effort | Tanja | |
| Running | Local server | Guybrush | Maintain guybrush. Upgrade the operating system, softwares and licenses. Fix security problems. Repair the machine when it's broken. | Medium (sometimes can be difficult), need a dedicated person. | Lu | sudo: Lu, Rob, Connor. password database                       |
| Running | Local server | Internal website | Maintain the website. | Difficult, better be assigned to the person that maintains guybrush. See also the planed internal website reform below. | | retire |
| Running | Local server | Kortemmeweb | Maintain kortemmeweb. Upgrade the operating system, softwares and licenses. Fix security problems. Repair the machine when it's broken. | Medium (sometimes can be difficult), need a dedicated person. I think kortemmeweb should be retired in the future. | | retire |
| Running | Local server | Lab MySQL database | Maintain the database. Update timely. | Medium, need a dedicated person. The database should be migrated to guybrush after kortemmeweb got retired. | Rob | |
| Running | Local server | Ganon | Maintain ganon. Take care of the RAID. Replace hard drives. | Medium (sometimes can be difficult), need a dedicated person. | Anum | Move old data to external hard drives/ long term cloud storage |
| Running | Desktops | Desktops | Take care of the lab desktops. Help new numbers set up work stations. | Medium, it would be nice to have a dedicated person. But can also be done by group effort. | Group effort, document on wiki | |
| Off | Cloud + local server | CrashPlan backup | If we decide to make CrashPlan work again, we need to get Hyrule's internet connection back and renew the CrashPlan license. Probably we need to reinstall and configure the CrashPlan client on ganon. | Difficult, CrashPlan is more secure than BOX in backup. But this might require a significant effort. | Cody | Crashplan may not be the best option |
| Off | Local server | Backrub server | The backrub server is down because the QB3Cluster is closed. | Very difficult, need to read through the scripts and web pages written by previous lab members. Then have to implement it on Wynton. Maybe it's better to migrate it to ROSIE. | Xingjie, Tanja | |
| Planned | Cloud | Wiki migration | Migrate the lab wiki to github or other cloud based services. | Medium, need a dedicated person to initiated. Then the wiki can be edited by group effort. Useful information in Shane's knowledge base, such as adding new lab members, should also be added to the new wiki. | Chris | |
| Planned | Local server | Lab MySQL database | Migrate the lab MySQL database to guybrush. | Medium, need a dedicated person who knows SQL. | Rob, Xingjie | |
| Planned | Local server | Retire kortemmeweb | Retire the kortemme after the migration of the wiki and lab MySQL database | Very easy, just pull the plug. But it's worth considering how would the machine and IP be reused. | | decide after the migration |
| Planned | Local server | Reform the internal website | Archive the functions that are no longer used. Adjust the website for the migrated MySQL database. | Difficult, need a dedicated person who knows Apache and SQL. | | keep the current version |