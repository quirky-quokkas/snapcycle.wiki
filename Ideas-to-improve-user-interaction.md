**QUESTION: Is it better to implement features really well or implement multiple features? breadth or depth?**
- user can delete account
- temporary alertVC when feature does not work
- activity indicators
- user can make their own categories
- chunky buttons, bold text, concise text, animated text?, clear color scheme
- move profile tab to far right
- [x] lock in portrait view
- have navigation tab bar color match our app's colors

NAVIGATION BAR: 
- [X] add snapcycle logo: https://helpx.adobe.com/creative-cloud/help/add-fonts.html

CAMERA:
- [X] slow zoom, also don't zoom in as much
- [X] apply tap to focus/exposure?
- [X] relax frame animation and update colors to match
- [X] button
- when new session opens, new camera screen opens
- double tap to zoom
- cancels tap so if double tap on focus, only one frame at a time

DETAILS:
- [x] make the photo view screen a bit bigger; user can tap image to view enlarged
- [x] update UI look
- [x] make image view aspect fit after all, center doesn't work as well with categories pic
- maybe cropped around the item in enlarged view?
- remove status bar in enlarged view

PROFILE:
- graph animations on profile screen only on viewDidLoad, not viewDidAppear
- click "Become a better Snapcycler!" status and see which items were disposed incorrectly
- [X] tap profile image placeholder to change profile pic
  - make obvious that user taps photo to update profile pic
  - add white circle around profile pic like FB's profile page
  - when user taps profile pic, option to open camera or camera roll
- is popup on trash details too big?

NEW USER:
- [x] ProfileVC: "Zero stats - log your trash to track your progress!" placeholder text


MELODY TIPS:
- green for recycle, pick icons
- winner gets notification that they won
- different pop up for choosing the wrong bin -> try again or better next time
- break image up into different trash objects
- user can add photo through categories page
- blur background with Kyle's dialog box image
- make everything center
- filter box
- tab on competition page for today/yesterday comps -> UIPageViewController,

https://www.thorntech.com/2015/08/need-to-create-an-onboarding-flow-for-your-mobile-app-heres-how-to-do-it-using-uipageviewcontroller-in-swift/

https://www.appcoda.com/uipageviewcontroller-storyboard-tutorial/

https://stackoverflow.com/questions/18398796/uipageviewcontroller-and-storyboard

- facebook icon library
- alert to welcome for new users
- splash screen to introduce new users

SARAH TIPS
- why is app slower on the first rundown? faster after you log the first piece of trash
- [x]dismiss keyboard from signup screen
- updating the "Good work" alert -> option to redo? heads up on disposing incorrectly?
- info on tapping trash from scroll view -> where should this data go? detailsVC?
- wraparound text
- [x] add snapcycle logo to header on profile and competition
- competition instructions
- somehow track which items you throw away most
- logout as a tab?
- 7 day vs. 14 day results
- onboarding splash screen
- pop up when user next opens the app after they have won the competition

LINKS:
- new tab bar library: https://github.com/PageMenu/PageMenu
- customize segmented control: https://www.codementor.io/kevinfarst/designing-a-button-bar-style-uisegmentedcontrol-in-swift-cg6cf0dok better tutorial: https://kenb.us/how-to-customize-uisegmentedcontrol-without-losing-your-mind
- segmented control to switch between VC's: https://cocoacasts.com/managing-view-controllers-with-container-view-controllers/
