## Family Details Overview

Once a family has been selected in the family panel, the buttons in the menu bar change and the family details appear in the details panel.

The family details display information relevant to the family as a whole, including:

1. The family's current case manager
2. The family's primary address
3. Notes regarding the family.

Each of these controls is discussed in the sections below.

### Case Managers

The case manager control appears at the top of the family details and displays the name of the staff person currently assigned to the family.

![Case manager control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/case-manager-basic.png)

To assign a case manager or edit the case manager history, click the pencil to the right of the control. The window that pops up is arranged in two sections:

![Case manager list](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/case-manager-list.png)

The top section is a list of every case manager the family has ever been assigned, with the most recent at the top. Each list item has the name of the case manager, the begin and end dates of his or her assignment to the family, and two buttons - a disk to save and an _X_ to delete the record.

Beneath the list you will see _New Case Manager_ followed by one more row. This row only has one button, a plus sign, to the right.

To assign a new case manager to the family, in this bottom row select the name from the dropdown and add a start date. If the case manager is currently assigned to the family, leave the end date blank. Then, to confirm the addition, click the plus sign.

A popup message will let you know that the record was created successfully, and the record will appear in the list above. 

To end the case manager's assignment, select and end date in that row and click the blue disk to save your changes. If the family has no open case manager records assigned to it, the most recent will appear on the family details panel.

It is possible to assign more than one case manager at a time to a given family. For reporting purposes, if multiple case manager records have dates that overlap (or no end dates at all) each one will typically be included. 

When you have finished editing or adding case manager records, click _OK_ to close the control. 

### Addresses

Beneath the case manager control is the family's primary address:

![Primary address control](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/primary-address-basic.png)

A single family record may have several addresses linked to it, but only one at a time can be marked as the primary address. The control displays the current primary address.

To add a new address, click the blue and white plus sign. A popup will appear with the address details:

![New address popup](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/primary-address-new.png)

Most of the form fields are self-explanatory. but a few details are important to note:

1. It is important to include the county where possible. Reports frequently aggregate data by county.
2. The _primary address_ checkbox determines which residence is displayed in the control. Checking this box will uncheck it for every other address linked to this family record.
3. The _residence end date_ is optional. It indicates the last date a family was associated with this address.

To create the record and link it to the family, click _Create Record_. Once you have completed entering the address records for the family, click the _Close_ button.

To view the family's address history, make changes to an address, or to delete an address click the pencil icon. In the window that pops up, each address linked to the family appears in the top of the control. 

To delete an address, click the _X_ to its right. To change an address, select it with the mouse. 

It will be highlighted in blue and the address details will appear below:

![Editing family addresses](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/primary-address-edit.png)

After making any changes to the address, click _Save Changes_.  When you're finished, click _Close_.

### Family Notes

The family notes control is very simple. Just click the control to select it and begin typing:

![Family notes](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/family-notes.png)

There are several buttons along the top of the control: 

* The blue left and right arrow buttons offer undo and redo functionality, although the browser's built-in undo/redo features should work as well.

* The disk button saves your work. While it's gray there are no changes to save. After editing the notes, the disk will turn blue. You can click to save or, if no action is taken, the changes will be saved after fifteen seconds of inactivity. Hovering your mouse over the save button will display the time of the last save in a tooltip.

* Clicking the clock icon will add a timestamp with your username to the notes.