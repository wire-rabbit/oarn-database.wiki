## Adult Details Overview

When an adult record is selected in the family panel, an _Adult Details_ button appears in the toolbar and information about the selected adult is displayed in the details panel.

Information about the selected individual's name, demographics, and contact information may all be set here.

### Name, Birthdate, and Gender

Basic information about an individual is available in the person details control:

![Person Details](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/person-details.png)

Only the first and last name fields are required. Most of the other fields are self-explanatory. You can hover your mouse over the field labels to see the [CEDS](https://ceds.ed.gov/) (Common Education Data Standards) definitions of the fields.

* Prefix: Something like 'Dr.' or 'Mrs.' 
* Generation Code: Something like 'Jr.' or 'III' 

After making changes, the disk icon will turn blue. Click the icon to save your changes. After fifteen seconds of inactivity changes will be saved automatically. Hover your mouse over the icon to see the time of the last save in a tooltip.

Note that if you change the person's name, this is not immediately reflected in the family panel. If you deselect the family record and re-select it, the changes should appear then.

### Demographics

The OARN database uses the federal categories for race and ethnicity, represented as a series of checkboxes:

![Demographics control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/person-demographics.png)

Several agencies requested a separate _Multiracial_ option, but it is equivalent (and preferable) to simply check more than one option when necessary.

_Unreported_ is an option that allows us to distinguish between an individual who has declined to respond and demographics that were reported but not entered.

If the _Other_ checkbox is checked, the _Other Details_ text box must be completed and vice-versa.

To save your changes, click the disk icon. After fifteen seconds of inactivity, changes will be saved automatically.

### Family Relationship Details

Each adult is linked to a family by one or more relationship records. Each relationship record defines the adult's role in the family, such as 'Biological Mother', and has optional begin and end dates. 

The most current relationship record is displayed on the family details panel:

![Adult family relationship details](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/adult-family-relationship-basic.png)

To edit, add, or delete a relationship record, click the pencil icon. The popup that appears displays all of the relationship records between this adult and the selected family at the top and, at the bottom, displays a control where new relationship records can be created:

![Adult family relationship edit popup](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/adult-family-relationship-modify.png)

To delete a record, click the _X_ next to it. **Use caution:** To appear in the search results, a person _must_ be linked to a family. If you delete the last relationship record a person has to any family, they will no longer appear in a search. (In that case, you will need to create a link to another family through the _Family Options_ menu for them to appear in the search results again.)

To modify a record, make your changes directly in the record and then click the disk icon to the right to save.

To add a new record, fill the form out below _New Adult-Family Relationship Record_ and click the blue and white plus sign icon.

For each family record there is exactly one adult set as the primary. If you check this box it will uncheck it for any other family relationship records. If you try to uncheck the primary caregiver box rather than assigning it to someone else, an error will result and the database will reject the change.

When you've finished making any changes, deletions, or additions, click _Cancel_.

### Languages

The languages control is very simple:

![Languages control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/languages-control.png)

The top section of the control lists every language proficiency record for this adult. The lower section, beneath _New Language Proficiency Record_, is a form where a new record can be added. 

To add a new record select the language, the proficiency type, and (optionally) any notes. Then click the blue and white plus sign icon.

To modify a language record, change the field you want to modify and then click the disk icon to the right.

To delete a record, click the _X_ next to the record.

### Telephone Numbers

The telephone numbers control is very similar to the languages control. It has the list of telephone records at the top and a form to add a new telephone number at the bottom, beneath _New Telephone Number_:

![Telephone numbers control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/telephone-control.png)

To modify a record, simply make the change directly in the field and click the disk icon to the right.

To delete a record, click the _X_ next to the record.

To add a new telephone number, enter the number, select a type from the dropdown, and then click the blue-and-white plus sign.

### Email Addresses

The email control follows the same pattern we've seen above for languages and telephone numbers. The list of email addresses is at the top and a form for adding a new email address is at the bottom:

![Email control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/email-control.png)

To modify a record, make the change directly in the field and click the disk icon to the right.

To delete a record, click the _X_ next to the record.

To add a new email address, enter the address, select a type from the dropdown, and then click the blue-and-white plus sign.
