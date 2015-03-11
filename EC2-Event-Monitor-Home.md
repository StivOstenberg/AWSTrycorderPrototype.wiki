This is my first application accessing AWS API calls, and may be quite useful to those trying to do likewise.

The application is written in C#, accessing the AWS API from the AWS Developer Toolkit.  You will need to install that if you want to edit this project.

A couple useful items in this project:
1: It accesses the credentials stored in the AWS Credential file (C:\Users\$USER\.aws) to build a list of accounts you may wish to access. For reference these are populated in a dropbox.
2: Accesses a list of AWS regions,  then removes Beijing and USGov, which require special handling.
3: Iterates through each Account Profile, then each region in the profile, in this case building a list of running EC2 instances and their statuses.
4: Populates the result into a data table which can be sorted by column.
