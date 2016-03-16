[YouTube Video](https://youtu.be/K_USxmdtBWo)
## Panels

The user interface is divided into a toolbar that runs along the top and three panels that divide the screen. From left-to-right they are:

1. The search results panel
2. The family panel
3. The details panel

![UI Layout](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/ui-layout.png)

To make more space available for the details panel, you can click and drag it over the top of the family panel or both the family panel and the search results panel. On a very small display (like a tablet) only one panel will be displayed at a time and you can swipe left or right to move between them.

Smaller displays will also hide the toolbar buttons, collapsing them into three dots. Clicking them will show the toolbar buttons as a dropdown menu:

![Collapsed toolbar buttons](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/toolbar-dots.png)

Even if it's hidden, the search results panel will always reappear if you begin typing in the search box.

## Searching

You can search for a family, a child, or an adult in several different ways. In the upper left hand corner of the page is a button that displays the currently selected search method. When you first log in, _Family by ID_ is selected.

If you are searching for the family with ID 1000, you can simply type 1000 into the search box and hit enter or click on the magnifying glass icon. 

Every member of the family will appear in the search results panel:

![Search results](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/search-results-basic.png)

_Note: The examples here, as in all of the documentation, are from the demo organization and are randomly generated._

Each record in the search results panel shows the person's unique ID followed by his or her name. You can find out a little more about a record by hovering your mouse over it:

![Search results hover details](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/search-results-hover.png)

The person's gender and date of birth are always shown, and if the search result is for a family's primary caregiver that fact will be displayed as well.

There are several different ways to search:

* Family by ID

As described above, this pulls up every child or adult record linked to the family.

* Child (or Adult) by ID

_If you know the Person ID this will pull up that individual's record._

* Child (or Adult) by full name

You can enter the full name either as _Jane Smith_ or as _Smith, Jane_. The database will return partial matches, too. For example, you can search for _S, J_ to find any record with a last name beginning with 'S' and a first name beginning with 'J'. (This is a useful trick if you only remember part of the name or are unsure of its spelling.)

* Child (or Adult) by last name

* Child (or Adult) by first name

* Child (or Adult) fuzzy search

This option is a little different. It expects the search to be an individual's full name in a format like _Jane Smith_, but will also include close spellings. For example, _Jane Smith_ would also find _Jane Smythe_. This is a useful option if you're trying to find potential duplicate records or simply don't recall the exact spelling of a client's name.

## The Family Panel

Once you have selected one of the search results by clicking it, all of the families that client is linked to will appear in the family panel:

![Family panel](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/family-panel-basic.png)

Any given adult or child record may be linked to multiple family records. This might happen, for example, when a child is in foster care. Both the child's biological family and his or her foster family might be in the system. In that case, both family records will appear at the top of the family panel when the child's record is selected in the search results.

The family records display the family ID number followed by the name of the family's primary caregiver.

When you click on one of the family records, the adults and children linked to that family appear below:

![Expanded family panel](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/family-panel-expanded.png)

In addition, the family details appear in the details panel to the right. This includes the case manager history, address details, and the family notes:

![Basic family details view](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/family-details-basic.png)

Notice also that as you select a family, an adult, or a child that the toolbar options along the top change as well. The child assessments menu, for example, is only available when a child record has been selected.