## Child Details

When a child record is selected in the family panel, a _Child Details_ button appears in the toolbar along with a _Child Assessments_ menu and information about the selected child is displayed in the details panel.

Information about the selected individual's name, demographics, and any classroom assignments may all be set here.

These controls are, in many places, identical to those on the adult details panel. Links to those instructions are provided where appropriate.

### Name, Birthdate, and Gender

The person details control, in the upper left hand portion of the details panel is exactly the same for both child records and adult records. Please see:

[https://github.com/wire-rabbit/oarn-database/wiki/Adult-Details#name-birthdate-and-gender](https://github.com/wire-rabbit/oarn-database/wiki/Adult-Details#name-birthdate-and-gender)

### Demographics

The race and ethnicity control is also the same for both adults and children. Please see:

[https://github.com/wire-rabbit/oarn-database/wiki/Adult-Details#demographics](https://github.com/wire-rabbit/oarn-database/wiki/Adult-Details#demographics)

### Family Relationship Details

Every child record is linked to one or more families by a relationship record that describes the child's role in the family (e.g., 'Biological', 'Foster') and, optionally, beginning and end dates for the relationship. This is useful when describing, for example, the history of a child in foster care. A child can also have several relationships to the same family over time, as in the case of a foster child who is later adopted.

On the details panel the control displays the most current child-family relationship:

![Child Family Relationship Control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/child-family-relationship-basic.png)

To view or modify the relationship history, click the pencil icon. In the popup that appears, the relationship history appears at the top and a form to add a new relationship record appears at the bottom:

![Child-Family Relationship History](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/child-family-relationship-modify.png)

To add a new relationship record, fill out the begin and end date (both are optional) and the relationship type and then click the plus sign icon to create the record.

To modify a record, make your changes directly in the record and then click the disk icon to the right to save.

To delete a record, click the X next to it. **Use caution**: To appear in the search results, a person must be linked to a family. If you delete the last relationship record a person has to any family, they will no longer appear in a search. (In that case, you will need to create a link to another family through the Family Options menu for them to appear in the search results again.)

### Languages

Language proficiency records are handled identically in both child and adult records. Please see:

[https://github.com/wire-rabbit/oarn-database/wiki/Adult-Details#languages](https://github.com/wire-rabbit/oarn-database/wiki/Adult-Details#languages)

### Class Assignment

To assign a child to a class, use the _Assign to Class_ control:

![Classroom assignment control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/classroom-assignment.png)

Select the classroom and class from the drop down menus and enter first date of the assignment. Then click _Schedule Class_. A class schedule will then appear in the _Class Schedule_ control:

![Class schedule control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/class-schedule.png)

At first the default class schedule will appear. In the screenshot above, class is held Monday, Wednesday, and Friday. If the child has a schedule that doesn't match the default (e.g., if the child isn't scheduled to attend Fridays even though class is held that day for other children), change the checkboxes as appropriate. If the child is no longer in the class, add an end date. After making any changes, click the save disk.

To delete a class schedule record, click the _X_ next to the record.