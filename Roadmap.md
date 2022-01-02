# MVP
The MVP prototype that should be able to:
- Navigate to 4 different tabs: Today, History, Stats and Settings
- A stat in the "Stats" page showing the time worn in the last 24 hours
- Start and end a wear session via a FAB button in "Today" page
- Visualize past sessions in a list
- Define a setting called "session length" to store the number of hours the ring needs to be worn per day.

# Today page
When the user arrives to the page:
- A "stopwatch-like" label is in the center of the screen. It shows hours, minutes and seconds in the following format: HHh MMm SSs
- Above the stopwatch label, there is another label "Worn Time"
- A FAB button should allow to end and start a ring wear session. The fab button should contain a "Play" icon when the user first arrives to this screen.

When the user clicks on the "Play" FAB button:
- The internal stopwatch starts counting, updating the label at each second that goes by.
- The icon on the FAB button becomes a red square, indicating it now stops the current session.
- The session is created with the start date timestamp (day, month, year, hour, minute, and seconds) and saved into the application's offline storage.


While the timer is running:
- If the user closes the app or puts the app in the background, they should be still able to return to the app and see the timer at the correct value. Closing or putting the app in the background should invalidate the stopwatch's current value.
- While the total hours have not reached the goal set in the settings within the field "Goal Worn Time", the stopwatch label text color should be red.
- When the total hours reach the "Session Length Goal" the text becomes green.

When the user clicks on the "Stop" FAB button:
- The counter stops counting and displays everything at zero again.
- The session that was saved with the start date timestamp is recovered from the offline storage, and assigned an the end date to the end date timestamp when the user clicked on the Stop button.
- The session is saved updated in the offline storage and should be now visible inside the "History" page
- The button becomes the "Play" button again

# Future
- Ability to "Pause sessions"
- Calendar showing details for each day in the past
- More interesting stats in the Stats page
- More settings for allowing custom theming, notification settings and user profile

# Framework
A framework is needed to build the app. 
The app should be able to run at least on:
- Android
- iOS
- Windows 10/11

Basic APIs / features needed:
- Offline storage for relational data that gives access to CRUD
- Access to a background service that doesn't get killed by the system (stopwatch)
- Toast notifications for messages within the app
- Possibility to store key-value pairs easily in settings.
- Having a tabbed view similar to the image below
- Possibility to localize the app in multiple languages
- System-wide notifications to alert when the wear session needs to start and when the session can end
- Basic navigation to go from tab to tab, and to click on an item to see its detail.
- Ability to migrate database versions easily if data model changes without data loss (cf [EF Migrations](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli))

BONUS APIs / features:
- App theming that can be dynamically changed by the user from the app's settings: changing accent and primary colors
- Possibility to have a customizable calendar control capable of doing something like this: ![image](https://user-images.githubusercontent.com/19156405/147877757-785076fd-8a71-4039-b054-47d6a1654e53.png)
- Possibility to include animations: in the future Today page will show also a loop getting filled as the stopwatch  goes by, can be stylized in different ways to make cool stuff if there's animations available.


The potential candidates for the moment are: 
1. Ionic
1. NET MAUI
1. Uno Platform
1. Full Native (swift/kotlin-jetpack) 
1. Uno Platform
1. Xamarin Forms
