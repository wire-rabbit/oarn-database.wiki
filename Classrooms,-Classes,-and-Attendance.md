## Classrooms, Classes, and Attendance

Before tracking classroom attendance is possible, a user at your agency with administrative access to the database needs to set up classrooms and class sessions.

1. Go to _Options_ in the toolbar and select _Manage Classrooms_. (If the menu option is not available you may not have been set up with administrative access to your agency. Please contact your supervisor.)
2. Click the blue and white plus sign in the _Physical Classrooms_ control. 
3. In the popup that appears, enter the name of the classroom and select a location from the dropdown menu. Then click _Create Record_:

![New Classroom Popup](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/new-classroom.png)

A physical classroom is different from a class. A class has a schedule, like Monday, Wednesday, and Friday, and takes place in a physical classroom. A physical classroom can have multiple classes assigned to it.

Now that we have a physical classroom record, we can add a class to it by clicking _Select_. A new control will appear below, listing all of the classes in this classroom: 

![Classroom Selected No Classes](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/classrom-selected-no-classes.png)

To add the class, click the blue and white plus sign. In the popup that appears, enter a name for the class and select the days when class is scheduled:

![New Class Setup](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/new-class.png)

In this case the class is called 'Morning MWF' and the checkboxes are set for Monday, Wednesday, and Friday.

A single physical classroom can have multiple classes linked to it, if needed. Here for example, we might add an 'Afternoon MWF' or a class on Tuesdays and Thursdays. It's not required, but it is recommended to include some mention of the days the class is held somewhere in the name. This will make it easier to select the correct class in the dropdown menus when assigning schedules to children (see below).

Now that we have a classroom with a class schedule, we can begin setting up attendance schedules for children.

First, find the family record and select a child. On the child details page, select the classroom where the class is held, in the _Assign to Class_ control:

![Schedule a Class](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/schedule-class.png)

When the _Classroom_ is changed in the dropdown, the values in the _Classroom Schedule_ dropdown will change to match those classes that are linked to that classroom.

The _Begin Date_ is the first date for which the system will check attendance for that child in that class.

When you click _Schedule Class_, a record will appear in the _Class Schedule_ control above:

![Class Schedule](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/class-attendance-setup.png)

The first two fields, _Classroom_ and _Class_ are read-only. The _Begin Date_ was set in the previous step, but can be modified here. Entering an _End Date_ will tell the system the date after which it should no longer assume that the child will be attending this class.

You may notice that the checkboxes for the days of the week match those of the class. By default, a child is always scheduled to attend each day the class is held. If you have a special case, for example, if this child were not scheduled to attend on Fridays, simply uncheck that box. (You could also do the reverse and schedule the child to attend for days when class is not scheduled to be held, but this would be unusual.)

At this point, we can take attendance by going to _Options_ and selecting _Attendance_:

![Setting the Attendance Date](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/attendance-set-date.png)