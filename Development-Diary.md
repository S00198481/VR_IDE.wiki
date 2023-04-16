# Development Week 06/11/2022

After many weeks playing with Unity and building test apps to get used to building VR UI elements, it is time to get into the meat of this project, the networking. As such I will now record each week's progress here.

* This week has been spent testing different implementations of the RDP protocol in the Unity application. I attempted to use Microsoft's own RDP dll package, however this proved fruitless as it was not compatible with the Android architecture.

* I have also struggled to get my repository pushed remotely, as Git LFS (Large File System) does not seem to be working correctly. I will continue committing locally until I can get the problem fixed.

* Also, I have begun work on the literature review for the project. I will be looking at the technical history of VR, as well as a look at the psychology and usability of working in VR.

* After some effort trying tom implement FreeRDP into the project, this has now proven to be a dead end as it cannot be built an Android application, it relies on .dll files compatible only with Windows machines

* I have also attempted to implement the VNC# .dll to access screensharing via the VNC protocol. However, this application depends heavily on WPF Panel objects. Seeing as this is an open-source project however, I have cloned the source code repository for VNC#, and have now begun to work through it to see if I can replicate its' behaviour and render the remote framebuffer to a Unity RenderTexture.

* I have also reached the free limit for Git LFS by trying to get this project pushed to an online repo. I have been left with no option but to subscribe to a data pack to increase the LFS limit for my account. 

* Success! I was finally able to get the repo pushed online, however at the cost of my previous commit history. My first commits were made with the .gitignore setup incorrectly, meaning that when I pushed, it was attempting to push the full /Library/ directory which was far too large to commit. After moving to a new branch, deleting the old one and renaming the new branch as 'master', I was able to finally push successfully.


# Development Week 13/11/2022

* I have begun moving source files from the VNC# repository into the Unity environment. Once these have all been added and the project successfully compiles, I will begin to prune these classes and attempt to present the VNC connection on a piece of VR UI.

* Issue discovered during implementation of VNC# classes - They rely on .Net's System.Drawing package, which will I do not believe will work correctly on Android. I will continue implementing VNC#'s networking classes and then look further into a solution.

* I tried utilising SixLabors ImageSharp package to replace the functionality of .Net's System.Drawing, and it did work for some basic utilities such as Rectangles and Points, however Bitmaps behave differently in ImageSharp. I am considering moving to a new approach, as with 2 months to go until interim presentations I have no fully working prototype.

* I am scoping out a new approach - This approach involves a Quest application, a web service and the virtual PC. The Quest app will load up, and a user will be selected. Once selected, the app will load up a web browser on a UI panel which will auto connect to a web application which handles the remote connection to the virtual PC. Will begin testing now.


# Development Week 20/11/2022

* I am beginning to implement a web browser in place of a VNC/RDP connection. I hope to have this web browser built into the Unity project in time for the interim presentations.

* UI refactored to bring in line with basic browser functionality. Browser buttons working, however browser display not appearing. Search bar also not editable.


# December / January - Focused on research & exams


# Development Week 13/02/2022

* After interim presentations and research, a decision was made to change the direction of the project into that of a research project. This application will now be used to compare the typing skills of users in virtual reality vs those who are not. The Interaction SDK will be used in order to see if the presence of a keyboard in VR improves typing skills.

* Hand tracking implemented, keyboard tracking in progress. Issues encountered relating to Oculus SDK tracked keyboard positioning and appearance in VR environment.


# Development Week 20/02/2022

* Keyboard tracking fully implemented and working correctly. 

* Hand interaction with UI elements in progress. Existing UI requires refactoring. Currently in progress. User will be able to interact with UI through pinch gestures pointed towards desired UI elements.

# Development Week 06/03/2022

* Existing UI requires refactored. Hand gesture interaction with UI panel working.

* Changes to UI panel causing issues with Bluetooth keyboard keystrokes. Research in progress as to cause, no solution as of yet.

# Development Week 20/03/2022

* Keystroke issues still present. No solution found as of yet. Research document and other projects taking time away from this project.

# Development Week 27/03/2022

* UI Restyled for purpose of usability testing study.

# Development Week 03/04/2022

* Experimented with scripts to directly read keycode of keyboard input. Promising initial tests, needs a lot of work to emulate full typing capabilities.

# Development Week 10/04/2022

* Further work into directly reading keycodes has proven successful. Majority of keyboard input functionality now present. A few remaining issues to be ironed out, and some clipping issues with hand models. Some scripting remains for interaction with Cloud services for storage of typing performance.

