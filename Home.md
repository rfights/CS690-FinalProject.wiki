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
* FR2 - [the user can view the current list of guests](https://github.com/rfights/CS690-FinalProject/issues/4)
* FR3 - [the ability to add a new guest by entering their name, adding them to list](https://github.com/rfights/CS690-FinalProject/issues/5)
* FR4 - [the ability to remove a guest](https://github.com/rfights/CS690-FinalProject/issues/6)

### UC2: Manage menu and allergies sub-menu
* FR7 - [should be a function to add specify allergy information](https://github.com/rfights/CS690-FinalProject/issues/9)
* FR8 - [ability to add a new dish by entering the dish name and the person bringing it](https://github.com/rfights/CS690-FinalProject/issues/10)
* FR9 - [ability to remove an existing dish](https://github.com/rfights/CS690-FinalProject/issues/11)

### UC3: Manage the venue
* FR11 - [ability to view all the information about the venue in the tab](https://github.com/rfights/CS690-FinalProject/issues/13)
* FR12 - [user should be able to add venue information](https://github.com/rfights/CS690-FinalProject/issues/14)
  * NFR3 - [notes should save within five seconds of entry](https://github.com/rfights/CS690-FinalProject/issues/22)

### UC4: Manage budget
* FR14 - [in here should be the option to view the total budget as a table (or similar)](https://github.com/rfights/CS690-FinalProject/issues/16)
* FR15 - [the user will have the ability to set or otherwise modify the total budget](https://github.com/rfights/CS690-FinalProject/issues/17)
* FR16 - [with the total budget, an automated tracker that automatically recalculates and gives a new net total when adding an expense](https://github.com/rfights/CS690-FinalProject/issues/18)
* FR17 - [the ability to add an expense](https://github.com/rfights/CS690-FinalProject/issues/19)

### UC5: Navigation and QoL
* FR1 - [the user should be able to navigate to each subpage from the main page](https://github.com/rfights/CS690-FinalProject/issues/20)
  * NFR2 - [the user should be able to navigate back to the main page from each subpage](https://github.com/rfights/CS690-FinalProject/issues/21)
  * NFR4 - [app should be accessible offline](https://github.com/rfights/CS690-FinalProject/issues/23)

  * NFR 5 - [the user should be able to save info on closing](https://github.com/rfights/CS690-FinalProject/issues/29)
  * NFR 6 - [make menu vertical and allow for arrow key useage in addition to number selection](https://github.com/rfights/CS690-FinalProject/issues/30)

## Constraints
* Required use of dotnet version 8
* Produce a console project as the user interface