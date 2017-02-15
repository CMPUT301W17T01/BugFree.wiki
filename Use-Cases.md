### UC 01.01
Item          | Description
:-----------: | :----------------
Title         |   Add Mood Event
Primary Actor | User
Goal          | Add a mood event for the user
Trigger       | Click on add mood event button
Precondition  | Want to record a mood event
Postcondition | Mood event added and shows the date and time,  a required emotional state, optional trigger, and optional social situation. Emotional states has been chosen(anger, confusion, disgust, fear, happiness, sadness, shame, and surprise).
Basic Flow    | <ol><li>System start a new activity which allows user to input text, add pic, choose mood state, social situation, trigger and location.</li><li>User input text</li><li>User add picture</li><li>User click on the pull down menu</li><li>System shows the items in the pull down menu for user to choose</li><li>User choose a mood state given by the system</li><li>User click on the Social Situation pull down menu</li><li>System shows the social situation for user to choose</li><li>User choose a social situation</li><li>User input the trigger</li><li>User click on the Location</li><li>System shows a checkbox</li><li>User click on the checkbox</li><li>System find the current location of the user and save it</li><li>User click on the ‘check’ button on the top right corner</li><li>System change the activity to the main activity and shows the current mood event of the user</li></ol>
Exceptions    | <ul><li>Can’t add mood event</li><li>The size of picture exceeds the limit</li></ul>
Related Use Cases | UC 02.01.01 & UC 02.02.01 & UC 02.03.01 & UC 02.04.01 
Related User Stories | US 01.01.01 & US 01.01.02 & US 02.04.01
Test Cases    | 

### UC 01.02
Item          | Description
:-----------: | :----------------
Title         |   Delete Mood Event
Primary Actor | User
Goal          | Delete a  mood event for the user
Trigger       | Click on delete event button
Precondition  | Want to delete the mood event
Postcondition | Selected mood will be removed from the Mood History list.
Basic Flow    | <ol><li>The delete button of a selected mood is pressed in the Main page or View Details page</li><li>The selected mood will be removed from Mood History List</li><li>Refresh the Mood History List</li></ol>
Exceptions    | <ul><li>The mood doesn’t belong to the user, cannot be deleted</li></ul>
Related Use Cases | UC 01.04
Related User Stories | US 01.06.01
Test Cases    | 

### UC 01.03
Item          | Description
:-----------: | :----------------
Title         |   Edit  Mood Event
Primary Actor | User
Goal          | Edit the details of a given mood event of mine
Trigger       | Click the menu and select the edit 
Precondition  | User wants to edit one of his/her own post
Postcondition | The selected moods are available to change and save on Mood History.
Basic Flow    | <ol><li>Clicked the menu button at the right top corner</li><li>Go to the add_activity </li><li>The posted text and picture will be sent to this activity and show on the screen </li><li>Users are available to change the picture and posted information</li><li>Update the changed data to the Mood History List</li><li>Refresh the Mood History List</li></ol>
Exceptions    | <ul><li>If the mood doesn’t belong to the user, cannot be edited</li></ul>
Related Use Cases | UC 01.01
Related User Stories | US 01.05.01
Test Cases    | 

### UC 01.04
Item          | Description
:-----------: | :----------------
Title         |   View Mood Event
Primary Actor | User
Goal          | View the details of a given mood event of mine
Trigger       | Press the Mood which the user want to view.
Precondition  |  The user wants to view the details and the mood exits.
Postcondition | The details/attributes of a mood will be shown in a new page.
Basic Flow    | <ol><li>The mood is selected in the Main page</li><li>The available details will be shown in a new page</li></ol>
Exceptions    | <ul><li>The mood doesn’t belong to the user, cannot be deleted</li></ul>
Related Use Cases | 
Related User Stories | US 01.04.01
Test Cases    | 
