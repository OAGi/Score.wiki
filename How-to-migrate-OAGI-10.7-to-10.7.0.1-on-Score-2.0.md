
### 1. About 10.7.0.1
This explains how to migrate OAGI 10.7 data to 10.7.0.1 on Score 2.0.

In 10.7.0.1, `Sales Lead Header Base. Party` was replaced by `CRM Header Base. Party`.
Therefore, we provide the following java command line program to patch Score data.

[migration-10-7-0-1.jar.zip](https://drive.google.com/file/d/19KgCoktrYHdUJk10Mf0ZHZhJ_KPwnIzj/view?usp=sharing)

This program will connect to the Score DB and inspect the BIEs referring to the core component to be changed.
If BIE exists using `Sales Lead Header Base. Party`, update state of BIE to the `WIP` state for editing in Score. 
And patch the 10.7 to 10.7.0.1 when all BIEs are not using `Sales Lead Header Base. Party`.

### 2. Migration
You can start this program using the command line.
Make sure before running this program that [java](https://openjdk.java.net/install/) is available and able to access Score DB.

```
shell> java -jar migration-10-7-0-1.jar
```

Enter the information to access the Score database.

```
--------------------------------------
Migrate the OAGI 10.7 to OAGI 10.7.0.1
--------------------------------------
Step(1/3) Enter the Score database connection details
Hostname(default: localhost)>localhost
Port(default: 3306)>3306
Username(default: oagi)>oagi
Password> 
```

Find the BIEs that need to be modified and display the `URL` `name` `state` list.
```
Step(2/3) Validating BIEs
/profile_bie/edit/6	Get Sales Lead. Get Sales Lead	Production
/profile_bie/edit/5	Acknowledge Sales Lead. Acknowledge Sales Lead	WIP
There are 2 BIEs using "Sales Lead Header Base. Party. Party". These BIEs must be manually edited.
Do you want to change the status to "WIP" for editing?(y/n)y
State updated. Please edit the BIEs using Score and then re-run this after edit. 
```

1. If there are BIEs to be modified

If there are BIEs to be modified, the program will change the BIEs to the WIP state. 
Open your Score in browser and change BIEs to do not use `Sales Lead Header Base.Party`.
Re-run this program after all BIEs are modified.


2. If there is no BIE to modify
```
Step(2/3) Validating BIEs
No BIE is using "Sales Lead Header Base. Party. Party".
Press Enter to continue 10.7.0.1 migration.

Step(3/3) Migrate OAGI 10.7 to 10.7.0.1.
10.7.0.1 migration successfully finished.
```
If there is no BIE to modify, the program ends after patch the core components.
If you checked the replacement of 10.7 with 10.7.0.1, it is completed normally.

### 3. Update BIE to state

If BIEs are returned to WIP because there are 2-2 cases, please change BIE to the original state after all the work is completed.
