# The assigned scenario:

Morning

* Emma sits at her kitchen table with a notebook, trying to plan a family reunion. She jots down some ideas: “Food, venue, activities.” After a few minutes, she realizes she doesn’t even know how many people are coming yet. “Did Aunt Sophie say she’s bringing her kids?” she wonders.

Late Morning

* At work, Emma gets a text from her brother, Ben. “Hey, did you decide on the menu yet? I can help with drinks,” he writes. Emma realizes she hasn’t even started on the menu and feels overwhelmed by all the tasks left to do.

Lunch

* During lunch, Emma remembers a cousin mentioning dietary restrictions at the last family dinner. “Was it no dairy or no gluten?” she thinks. She jots down a reminder to check, but it quickly gets buried under other sticky notes.

Afternoon

* On the way home, Emma stops by a party store to look at decorations. She wonders if her budget will stretch to cover everything she needs. “Do I even have enough saved for the food and venue?” she mutters, realizing she hasn’t tracked her expenses yet.

Evening

* Back home, Emma spreads her notes across the table. There are half-written guest lists, a rough budget, and ideas for activities scattered everywhere. “If only I had a single place to organize all of this,” she sighs, setting the notebook aside.

## Business requirement 
Build an app that allows for the simple organization of ideas and plans for a family reunion, specifically for menu, food allergies, guest list, venue, and a way to track budget all in one place.

## Use cases
### UC1: Manage guest list
* FR1 - the user navigates to the "Guest List" tab
* FR2 - the user can view the current list of guests
* FR3 - the ability to add a new guest by entering their name, adding them to list
* FR4 - the ability to remove a guest

* #### UC2: Manage menu and allergies sub-menu 
* FR5 - the user should be able to navigate to the menu tab
* FR6 - The user can assign who is bringing each dish
* FR7 - should be a drop-down or similar function with specify allergy information
* Add a new dish by entering the dish name, the person bringing it, and any allergy information.
* Remove an existing dish by entering its name.


* #### UC3: Manage the venue
* FR10 - the user should be able to navigate to the venue tab
* FR11 - ability to view all the information about the venue in the tab
* FR12 - user should be able to add or delete or otherwise modify the venue information

* #### UC4: Manage budget
* FR13 - the user should be able to navigate to the budget tab
* FR14 - in here should be the option to view the total budget as a table (or similar)
* FR15 - the user will have the ability to set or otherwise modify the total budget
* FR16 - with the total budget, an automated tracker that automatically recalculates and gives a new net total when adding an expense
* FR17 - the ability to add an expense