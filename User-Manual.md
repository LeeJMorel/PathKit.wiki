PathKit is an all-in-one virtual GM Screen for the TTRPG Pathfinder 2e. Our project aims to eliminate the need for multiple notebooks and applications by offering a one-stop-shop solution for all game data, including NPC backstories, encounters, and shop information.

### Major Features
* Physics based dice roller
* GM customization options to all input
* Create Exploration or Encounter modes
* Add players/NPCS/Beasts/Shops
* Integrated search engine
* Notes Feature


# How to install the software. 
We recommend visiting our website to install the latest version: https://pathkit2e.com/
Alternatively, visit our [releases page](https://github.com/LeeJMorel/PathKit/releases) to download and install the latest version of PathKit.

If you are unfamiliar with the tabletop game Pathfinder we recommend also [downloading](https://github.com/LeeJMorel/PathKit/releases/download/tutorial/pathkit-campaign-PathKit.Tutorial.Demo.json) the tutorial campaign to walk you through how something like PathKit would work. 

# I installed Alpha release and now my app doesnt work
If you have installed our pre-releases, they did not have fully finalized database files. You will have to delete any db files you may have left over, as well as any local browser storage. 

1. Uninstall prior releases.

2. Unistall the database files To navigate to the AppData Roaming folders and delete the database file for the "com.pathkit2e.dev" application, you can follow these steps:

### Windows

Press the Windows key + R on your keyboard to open the Run dialog.
Type %appdata% and press Enter. This will open the Roaming folder in File Explorer.
In the Roaming folder, locate and open the folder named com.pathkit2e.dev.
Look for the database file within this folder. It might have a file extension like .db or .sqlite.
Select the database file and press the Delete key on your keyboard. Confirm the deletion if prompted.
After deleting the database file, you can try reinstalling the latest version of the application and see if the issue is resolved. Remember to back up any important data before making changes to the application's files.

### MacOS

Open a new Finder window.
Click on the Go menu in the menu bar at the top of the screen.
Press and hold the Option/Alt key on your keyboard. This will reveal the Library option in the Go menu.
Click on the Library option to open the user's Library folder.
Within the Library folder, navigate to the Application Support directory.
Look for the folder named com.pathkit2e.dev.
Locate and delete the database file within this folder. It might have a file extension like .db or .sqlite.

### Linux

Open a file manager application (e.g., Nautilus, Dolphin, Thunar).
Press Ctrl+H to show hidden files and folders.
Navigate to your home directory.
Look for the .config directory and open it.
Within the .config directory, locate the com.pathkit2e.dev folder.
Find and delete the database file within this folder. It might have a file extension like .db or .sqlite.

3. After deleting the database file, you can try reinstalling the latest version of the application and see if the issue is resolved.

4. If you are still having errors, you may also need to clear browser storage. PathKit runs in your default browser instance, so you will need to do this on the Pathkit screen and not your regular browser.

### Google Chrome

Right-click anywhere on the page and select "Inspect" or press Ctrl + Shift + I (or Cmd + Option + I on Mac) to open the Developer Tools.
In the Developer Tools window, click on the "Application" tab.
In the left sidebar, expand the "Application" section.
Click on "Clear storage" or "Clear storage" button (represented by a trash can icon).
Check the box next to "Clear site data" or "Clear storage" and click on "Clear" or "Clear site data".

### Mozilla Firefox

Right-click anywhere on the page and select "Inspect Element" or press Ctrl + Shift + I (or Cmd + Option + I on Mac) to open the Developer Tools.
In the Developer Tools window, click on the "Storage" tab.
In the left sidebar, expand the "Cookies" or "Storage" section.
Right-click on the website URL you want to clear and select "Delete" or "Clear All".
Confirm the action when prompted.

### Microsoft Edge

Right-click anywhere on the page and select "Inspect" or press Ctrl + Shift + I (or Cmd + Option + I on Mac) to open the Developer Tools.
In the Developer Tools window, click on the "Application" tab.
In the left sidebar, expand the "Storage" section.
Click on "Clear site data" or "Clear storage" button (represented by a trash can icon).
Check the box next to "Cookies and site data" or "Clear site data" and click on "Clear" or "Clear site data".

### Safari (for macOS)

Click on "Safari" in the top menu and select "Preferences".
Go to the "Advanced" tab.
Check the box next to "Show Develop menu in menu bar".
Close the Preferences window.
Click on "Develop" in the top menu and select "Empty Caches".
Confirm the action when prompted.

5. Please note that the exact steps may vary slightly depending on the browser version and operating system you are using. We hope this worked to debug any errors you may have from supporting us so early on!

# How to run the software. 
Once your PathKit application file is installed, just open the application and PathKit will launch with the initial layout displayed, ready to load a campaign or enter a new one.

If you downloaded the tutorial, at launch select "import Campaign" and import the tutorial. A walkthrough will appear in the upper right to tell you a bit about how you might run a campaign.

# How to use the software. 
PathKit has a lot of features, as we know how much a GM needs to track, update, and maintain. While we built PathKit to make the information you need as easy to access as possible, the control is ultimately in your hands as you tell the story before you. All GMs get a few custom things stored under their campaign: plans (encounter or exploration), various entities (monsters, players, NPCs...), and notes. For each of these you can create new ones by using the create menu to the upper left of the header at anytime.

You can view any of these in your personal binder, found under the main menu to the upper right of the header at any time, or you can keep it handy as a module in your right panel view. From here you can edit or delete things as needed, keeping your campaign dynamic and able to change on the fly to move with your player's party.

All of these are conveniently stored with each campaign you build, so you can easily create new campaigns, and GM multiple campaigns at a time. This means more gaming time because you can now prebuild all kinds of ways to play, maybe multiple one-shots, alongside your big 1 to 20 level!

We know that GM's need way more than just this custom information, that's why there is also an integrated search bar always located in the center of the top header. So long as your device has internet connection, the search bar gets information directly from Archives of Nethys, making sure you have access to the most update rules, magical items, and more.

Check out how to customize the module view so you can see the physics-based dice roller to help you along! You can select which modules you want to view at anytime in the menu under the View tab.

We hope you enjoy PathKit and it helps you play even more Pathfinder!

# How to report a bug. 
Go to the [issues tab](https://github.com/LeeJMorel/PathKit/issues) on PathKit
Select the green button to the upper right corner New Issue
Select "Get Started" on the Bug Report
Write your Title - it should be clear and concise
Fill out the Write section in the given format. It should include:
- A brief description
- Steps to reproduce the bug
- Expected behavior
- Screenshots is applicable
- The technology and browser used
- Any additional relevant information

# Known bugs. 
You can view a list of known bugs by navigating to the [issues tracker](https://github.com/LeeJMorel/PathKit/issues?q=is%3Aopen+is%3Aissue+label%3Abug) and filtering content to the bugs label