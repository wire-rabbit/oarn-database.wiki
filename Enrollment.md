[YouTube Video](https://youtu.be/6SduVrmmKy8)

## Enrollment

Enrollment records describe how children, adults, and families as a whole receive services. They tell us what kind of services were delivered (the program), when services began, when they ended, and who received them. 

_Handling enrollment records correctly is probably the single most important data entry task in the database_. Even if every other piece of data is entered correctly, if the enrollment data is missing or incomplete the family will not be counted correctly in most reports.

The database looks at enrollment in two different ways. First, it looks at the family as a whole. Family enrollment is where we can say that a family is enrolled in Therapeutic Classroom services, in Outreach, or in some other program. 

We can also drill down into a family enrollment record to see which family members are receiving services. If we have a family with two parents and three children in the database, the family might be enrolled in Outreach, but if we drill down to the individual enrollment records, we can see which of the family members are actually receiving services. We might find one individual enrollment record for the mother and another individual enrollment record for one of the children, for example. 

The individual enrollment records also let us look at how who receives services changes over time. In the example above, if the family was enrolled in Outreach from April 1, 2010, we could see that the mother has been enrolled over the whole period since that date, that one of the older siblings was enrolled from April 1, 2010 through November 20, 2013, and a younger sibling from November 20, 2013 on.

This lets us take a bird's eye view of the family in the reports, and see that they have been enrolled consistently since 2010, but we can also dig into the details and see how the services for that family have changed as well. 

Some programs also have service levels. These are like family enrollment records in that they apply to the family as a whole and not to individual family members. Service levels can be thought of as sub-programs. For example, some agencies have a Basic and an Intensive service level for Outreach. A family could be enrolled over several years in Outreach and, during that time, change from Basic to Intensive.

### Family Enrollment

After selecting a family in the family panel, you'll see an enrollment button appear in the menu bar. Clicking this will bring you to the enrollment details screen:

![Empty family enrollment control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/family-enrollment-empty.png)

You can see that there are currently no enrollment records for this family. Click the blue-and-white plus sign to add a new enrollment record. In this case we will enroll the family in Therapeutic Classroom services beginning on January 1, 2016:

![New family enrollment popup](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/new-family-enrollment.png)

We need to choose the program and site from the dropdown lists and enter an open date. If the family is currently enrolled, simply leave the close date blank. Click _Create Record_ to confirm. You'll see a message that the new family enrollment record has been created. From there you can either enter another record or click _Close_ to return to the enrollment page.

**Always include a location when creating a family enrollment record.** Many reports require that the data be broken out by location, and without that detail the family may not be counted accurately. For classroom based programs, use the site of the classroom. For home based programs, usually you would use the office of the home visitor. Ask your supervisor if you aren't sure which value to use.

Now we have a family enrollment record we can work with:

![Family enrollment record](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/family-enrollment.png)

You can change the program, location, open date, or close date by updating the value in the control and clicking the save button (the disk on the right). If you change the program, you'll see a warning that reads:

[https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/family-enrollment-warning.png](Service level loss warning)

Because service level records are linked to family enrollment records and are program specific, changing the program type of a family enrollment record will delete all of the related service level records. (Changing the site or service dates for a family enrollment record is always safe and won't touch any related service level or individual enrollment records.)

To delete a family enrollment record, click the _X_ button next to the save button. You'll be asked to confirm the deletion, but if you continue this will delete any service level or individual enrollment records linked to that family enrollment record, so be careful.

### Individual Enrollment

Clicking the _Select_ button a family enrollment record allows you to drill down into the service level and enrollment details:

![Empty individual enrollment control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/individual-enrollment-empty.png)

Notice that under the family enrollment section, it says: _Selected Program: Therapeutic Classroom: 01/01/2016 - Present_ 

This line will always show you which family enrollment record you have selected. **When a family has been enrolled in several programs it's very important to verify that you've selected the correct family enrollment record before adding individual enrollment or service level details.**

To add an individual enrollment record, click the plus sign just as with the family enrollment records above.

The first field to complete in the add-record popup is to select the family member:

![Select family member](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/individual-enrollment-family-members.png)

In addition to the person ID and name, you'll see _(child)_ in parentheses next to the names of any children.

After selecting the individual from the dropdown list, enter the open date and (if necessary) the close date. The open date is required, but the close date is only needed if the person is no longer receiving services. The dates do not need to match the family enrollment record, but they should not begin before the family was enrolled or end after the family enrollment record's close date.

Just as above, you can make changes to the individual enrollment record directly in the control and save your changes by clicking the blue save button on the right. 

To delete an individual enrollment record, click the _X_ button next to the save button.

### Service Levels

Not all programs use this feature, and it's possible that your agency has not set up services levels for any of its programs. In that case this section can simply be ignored. Ask your supervisor if you're not sure.

If you do use service levels, they can be best thought of as sub-programs. They are linked to family enrollment records and describe slight changes to the kind of service the family is receiving. For example, a family enrolled in Outreach might spend its first three months in a Basic service level and then move to an Intensive service level for another six months. The family would be enrolled in Outreach for the entire nine months, but would have two service level records linked to it.

Here is an example of what would be seen when selecting an Outreach family enrollment record at an agency that uses service levels:

![Service level control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/service-level-empty.png) 

You can see that the individual enrollment control is below the service level control and that the _Selected Program_ description is under the family enrollment control.

To add a service level, click the plus sign. In the popup that appears, select the service level, the open date, and (if necessary) the close date:

![Service level popup](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/basic-service-level-popup.png)

In this case we've added a service level record that began on the open date of the family's enrollment in Outreach, but ended on December 31. If we add another record for the remaining time, enrolling the family in the intensive service level, we end up with something like this:

![Two service level records](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/service-levels-two-records.png)

This lets us see that the family has been enrolled in Outreach since September 1, 2015 and that during that time they were in the Basic service level until the end of the year and have been enrolled in the Intensive service level since January 1, 2016.

To change a service level simply make the change directly in the control and click the blue disk icon. 

To delete a service level click the _X_ button next to the save button.

### Closing a Family's Enrollment

When a family leaves the agency and is no longer receiving services it's important to follow these three steps:

1. Enter a close date in each family enrollment record.
2. For every family enrollment record, add a close date to each individual enrollment record.
3. If the program has service levels, add a close date to each of the service level records.