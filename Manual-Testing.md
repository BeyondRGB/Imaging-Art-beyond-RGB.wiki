Not every step currently passes

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-54a00519-7fff-6f06-2bd8-fd27116fd715"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">BACKEND TUI</span></h1><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Test User Sorting</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens the TUI | User is greeted by the welcome screen
User navigates to the next screen | User is on the “Select Files” screen
User completes window steps | A file explorer window pops up and the user can select files.  User ends on “Select Output Folder” screen.
User completes window steps | A file explorer window pops up and the user can select folders.  User ends on “Order Files” screen.
User presses “enter” to start window steps | User sees a screen with 2 columns.  In the right has the uploaded files and the left has the roles.  The amount of roles in the right column is equal to the amount of files uploaded with the top 6 roles being Target A, Target B, Flatfield A, Flatfield B, Darkfield A, and Darkfield B.  The remaining should Art x A, Art x B pairs where x is a number.
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “right arrow key” | The selected file should be in the right column
User presses “enter” on “Target A” file role | The file in “Target A” file role is moved to the left column and “Target A” file role has no file associated with it
User presses “enter” on “Target A” file role | Nothing happens
User presses “left arrow key” | The selected file should be in the left column
User presses “c” | Nothing happens
User presses “down arrow key” | The selected file is now the 2nd top most file in the left column
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “up arrow key” | The selected file is now the top most file in the left column
User presses “enter” | The selected file moves to the “Target B” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “right arrow key” | The selected file should be in the right column
User presses “up arrow key” | The selected role top most role in the right column
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “left arrow key” | The selected file should be in the left column
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “enter” | The selected file moves to the “Flatfield A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “enter” on the remaining files in the left column | Each file should be moved to the right column and inserted next to the top most role that has yet to have a file selected.  The file should be removed from the left column
User presses “c” | User is taken to the “Target Selection” screen

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-e79d92ee-7fff-9ffc-6f7e-b4687250afbb"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Test TUI Autosort</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens the TUI | User is greeted by the welcome screen
User navigates to the next screen | User is on the “Select Files” screen
User completes window steps | A file explorer window pops up and the user can select files.  User selects files whose name follows the naming conventions.  User ends on “Select Output Folder” screen.
User completes window steps | A file explorer window pops up and the user can select folders.  User ends on “Order Files” screen.
User presses “enter” to start window steps | User sees a screen with 2 columns.  In the right has the uploaded files and the left has the roles.  The amount of roles in the right column is equal to the amount of files uploaded with the top 6 roles being Target A, Target B, Flatfield A, Flatfield B, Darkfield A, and Darkfield B.  The remaining should Art x A, Art x B pairs where x is a number.
User sees instruction for ‘press “a” to autosort’ on the screen |  
User presses “a” | All files from the left side should move to the right side and be associated with a file role.  Testing if autosort works correctly is done by unit testing.
User sees instruction for ‘press “r” to reset’ on the screen |  
User presses “r” | Left column is repopulated with the files and the right column has the correct file roles that do not have any files associated with them.
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column.
User presses “a” | All files from the left side should move to the right side and be associated with a file role.  The file the user manually selected is not bound to that role during autosorting.
User presses “r” | Left column is repopulated with the files and the right column has the correct file roles that do not have any files associated with them.
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column.
User presses “a” | All files from the left side should move to the right side and be associated with a file role.  The file the user manually selected is not bound to that role during autosorting.
User presses “c” | User is taken to the “Target Selection” screen

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-aa4d3be1-7fff-e5a6-6e25-8e475d13e724"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">TUI Target Selection – CCSG</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens the TUI | User is greeted by the welcome screen
User navigates to the next screen | User is on the “Select Files” screen
User completes window steps | A file explorer window pops up and the user can select files.  User selects files whose name follows the naming conventions.  User ends on “Select Output Folder” screen.
User completes window steps | A file explorer window pops up and the user can selecta folders.  User ends on “Order Files” screen.
User presses “enter” to start window steps | User sees a screen with 2 columns.  In the right has the uploaded files and the left has the roles.  The amount of roles in the right column is equal to the amount of files uploaded with the top 6 roles being Target A, Target B, Flatfield A, Flatfield B, Darkfield A, and Darkfield B.  The remaining should Art x A, Art x B pairs where x is a number.
User presses “a” | All files are moved to an associated role in the right column and removed from the left column
User presses “c” | Step is completed and user enters the “Target Selection” screen
User presses “enter” | Nothing happens
User presses a non-alpha character | Nothing happens
User presses an alpha character | The character appears on the screen in the “Type: “ field
User presses “delete” | The last character entered should be removed (continue deleting until field is empty
User enters “ccsg” | The “Type: “ field is populated with “CCSG”
User presses “c” | User is taken “Select Target” screen
User presses enter | A window opens with an image of the target
User clicks and drag mouse | There is a rectangle that has 10 columns and 14 rows

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-e2e82510-7fff-7f3a-b58f-32aad5885af2"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">TUI Target Selection – NGT</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens the TUI | User is greeted by the welcome screen
User navigates to the next screen | User is on the “Select Files” screen
User completes window steps | A file explorer window pops up and the user can select files.  User selects files whose name follows the naming conventions.  User ends on “Select Output Folder” screen.
User completes window steps | A file explorer window pops up and the user can select folders.  User ends on “Order Files” screen.
User presses “enter” to start window steps | User sees a screen with 2 columns.  In the right has the uploaded files and the left has the roles.  The amount of roles in the right column is equal to the amount of files uploaded with the top 6 roles being Target A, Target B, Flatfield A, Flatfield B, Darkfield A, and Darkfield B.  The remaining should Art x A, Art x B pairs where x is a number.
User presses “a” | All files are moved to an associated role in the right column and removed from the left column
User presses “c” | Step is completed and user enters the “Target Selection” screen
User presses “enter” | Nothing happens
User presses a non-alpha character | Nothing happens
User presses an alpha character | The character appears on the screen in the “Type: “ field
User presses “delete” | The last character entered should be removed (continue deleting until field is empty
User enters “ngt” | The “Type: “ field is populated with “NGT”
User presses “c” | User is taken “Select Target” screen
User presses enter | A window opens with an image of the target
User clicks and drag mouse | There is a rectangle that has 10 columns and 13 rows

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cb795491-7fff-bfd1-8798-ffe86b6f1604"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">TUI Target Selection – APT</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens the TUI | User is greeted by the welcome screen
User navigates to the next screen | User is on the “Select Files” screen
User completes window steps | A file explorer window pops up and the user can select files.  User selects files whose name follows the naming conventions.  User ends on “Select Output Folder” screen.
User completes window steps | A file explorer window pops up and the user can select folders.  User ends on “Order Files” screen.
User presses “enter” to start window steps | User sees a screen with 2 columns.  In the right has the uploaded files and the left has the roles.  The amount of roles in the right column is equal to the amount of files uploaded with the top 6 roles being Target A, Target B, Flatfield A, Flatfield B, Darkfield A, and Darkfield B.  The remaining should Art x A, Art x B pairs where x is a number.
User presses “a” | All files are moved to an associated role in the right column and removed from the left column
User presses “c” | Step is completed and user enters the “Target Selection” screen
User presses “enter” | Nothing happens
User presses a non-alpha character | Nothing happens
User presses an alpha character | The character appears on the screen in the “Type: “ field
User presses “delete” | The last character entered should be removed (continue deleting until field is empty
User enters “apt” | The “Type: “ field is populated with “APT”
User presses “c” | User is taken “Select Target” screen
User presses enter | A window opens with an image of the target
User clicks and drag mouse | There is a rectangle that has 6 columns and 4 rows

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c1fc77f3-7fff-f652-59e4-3683516c9c78"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">TUI Target Selection – CC</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens the TUI | User is greeted by the welcome screen
User navigates to the next screen | User is on the “Select Files” screen
User completes window steps | A file explorer window pops up and the user can select files.  User selects files whose name follows the naming conventions.  User ends on “Select Output Folder” screen.
User completes window steps | A file explorer window pops up and the user can select folders.  User ends on “Order Files” screen.
User presses “enter” to start window steps | User sees a screen with 2 columns.  In the right has the uploaded files and the left has the roles.  The amount of roles in the right column is equal to the amount of files uploaded with the top 6 roles being Target A, Target B, Flatfield A, Flatfield B, Darkfield A, and Darkfield B.  The remaining should Art x A, Art x B pairs where x is a number.
User presses “a” | All files are moved to an associated role in the right column and removed from the left column
User presses “c” | Step is completed and user enters the “Target Selection” screen
User presses “enter” | Nothing happens
User presses a non-alpha character | Nothing happens
User presses an alpha character | The character appears on the screen in the “Type: “ field
User presses “delete” | The last character entered should be removed (continue deleting until field is empty
User enters “cc” | The “Type: “ field is populated with “CC”
User presses “c” | User is taken “Select Target” screen
User presses enter | A window opens with an image of the target
User clicks and drag mouse | There is a rectangle that has 6 columns and 4 rows

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d8917fcc-7fff-2ba7-a109-cf29396b5112"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">FRONTEND</span></h1><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Processing an image</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens BeyondRGB | User is on the “home page”
User clicks on “Process” tab | User goes to the “Import Images” page
User clicks on “Select Files” button | A file manager will popup.
User uploads 8 images | File cards are generated
User clicks “next” button | User lands on “Output Destination” page
User clicks “select folder” button and selects output folder | A file manager will popup.  After selection, a card will be displayed with the selected folder
User clicks “next” button | User lands on “Specify Image Roles” page
User clicks “Next: Skip optional filtering” button | The file role boxes are colored red with an error message stating “Please ensure each dropzone is assigned an image”
User clicks and drags an image to “Object A” dropzone | The image is removed from the left side and is in the “Object A” dropzone colored green
User clicks “Auto-sort images” button | Images are removed from left side and each file role is populated with an image.  Actual ordering does not matter.
User clicks “Next: Skip optional filtering” button | User lands on the “Target Patch Selection” page
User clicks on “Click Here” button | The “Click Here” target is replaced by the “Calibration Target” panel.  A rectangle is drawn on the image to the left
User clicks “Reference Data” and selects a dropdown option | The rectangle on the left changes amount of rows and columns to the amount associated with the selection.  Rows and Columns fields are the same amount as the rectangle to the left.
User clicks “Begin Processing” button | An error message pops up with text letting the user know to select a white patch
User inputs the row and column of the white patch into inputs | The location on the rectangle is highlighted.
User clicks “Begin Processing” button | A popup with “Are you ready to proceed” is displayed
User clicks “Confirm” button | Processing page is display
User waits for processing to finish | A popup with options “Process another image”, “View Image”, and “Open Location” is displayed
User clicks “View Image” | The spectral picker page is displayed

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-2e2aa685-7fff-c786-b072-c366bb9e56d8"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Navigating Processing</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens BeyondRGB | User is on the “home page”
User clicks on “Process” Tab | User lands on the “Import Images” screen. The 1st navigation page indicator is blue and the others to the right are gray.
User clicks “Next” button | Nothing happens
User uploads 1 image |  
User clicks “Next” button | Nothing happens
User uploads 7 more photos |  
User clicks “Next” button | User lands on “Output Destination” Screen. The 2nd navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Back” button | User lands on “Import Images” screen with the 8 images uploaded visible. The 1st navigation page indicator is blue and the others to the right are gray.
User clicks “Next” button | User lands on “Output Destination” Screen. The 2nd navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Next” button | Nothing happens
User selects output folder |  
User clicks “Next” button | User lands on “Specify Image Roles” Screen. The 3rdnavigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Back” button | User lands on “Output Destination” screen with the output destination being where the user specified. The 2nd navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Back” button | User lands on “Import Images” screen with the 8 images uploaded visible. The 1st navigation page indicator is blue and the others to the right are gray.
User clicks “Next” button | User lands on “Output Destination” screen with the output destination being where the user specified. The 2nd navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Next” button | User lands on “Specify Image Roles” Screen. The 3rdnavigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Next & Skip Optional Filtering” button | File Role dropboxes are red and an error is displayed towards the bottom of the screen.  User does not go to a new screen.
User moves all images over to a file role so that the user can advance pages |  
User clicks “Next & Skip Optional Filtering” button | User lands on “Target Patch Selection” Screen. The 5th navigation page indicator is blue and the others are green
User clicks “Back” button | User lands on “Advanced Options” screen. The 4th navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Back” button | User lands on “Specify Image Roles” screen with the 8 images uploaded in their assigned roles. The 3rd navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Back” button | User lands on “Output Destination” screen with the output destination being where the user specified. The 2nd navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Back” button | User lands on “Import Images” screen with the 8 images uploaded visible. The 1st navigation page indicator is blue and the others to the right are gray.
User clicks “Next” button | User lands on “Output Destination” screen with the output destination being where the user specified. The 2nd navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Next” button | User lands on “Specify Image Roles” Screen with all images in their specified roles. The 3rd navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Optional Filtering” button | User lands on “Advanced Options” Page. The 4th navigation page indicator is blue, the others to the left are green, and the others to the right are gray.
User clicks “Next” button | User lands on “Target Patch Selection” Screen. The 5th navigation page indicator is blue and the others are green

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-97b01464-7fff-3499-dd07-bd0d2c972ab0"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Spectral picker Good BTRG file</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens BeyondRGB | User is on the “home page”
User selects “View” tab | User sees a page that prompts user to “select a project file to import into BeyondRGB”.  The indicator light should also be green.
User Uploads a BTRGB file and waits for BeyondRGB to load | User sees a loading screen followed by the processed image on the left with options on the right
User clicks on the image | The image zooms in around the area the user selects
User selects the “Enable Spectral Picker” toggle | The “Enable Spectral Picker” turns blue and after a few seconds, the user will see a red box around their mouse when hovering over the processed image.
User clicks on the processed image | A blue rectangle will appear on the image where the user clicked.  The rectangle will be the same size as the red box.  The “Estimated Spectrum” scatter plot will be populated.
User clicks on the processed image | The blue rectangle will be moved to where the new user selection.  The “Estimated Spectrum” scatter plot will remove the previous scatter plot and be repopulated with information from the new selection
User drags the “Set Brush Size” slider to the right. | The red box the user sees when hovering over the image should be larger
User clicks on the processed image | The blue rectangle will be moved to where the new user selection.  The “Estimated Spectrum” scatter plot will remove the previous scatter plot and be repopulated with information from the new selection
User selects the “Stack Spectal Curves” toggle | The “Stack Spectal Curves” turns blue.
User clicks on the processed image | The blue rectangle will be moved to where the new user selection.  The “Estimated Spectrum” scatter plot will not remove the previous scatter plot and will populate a new line with information from the new selection
User hovers over a line in the key beneath the “Estimated Spectrum” plot | The line that is not selected becomes faded while the line that is selected is not faded
User clicks on a line in the key beneath the “Estimated Spectrum” plot | The line that is selected is hidden from the plot, but not the key.  The other lines are full opacity
User selects the “Enable Spectral Picker” toggle | The “Enable Spectral Picker” turns gray
User clicks on the image | The image zooms in around the area the user selects
User selects the “Enable Spectral Picker” toggle | The “Enable Spectral Picker” turns blue and after a few seconds, the user will see a red box around their mouse when hovering over the processed image.
User selects the “Stack Spectal Curves” toggle | The “Stack Spectal Curves” turns blue.
User clicks on the image | The “Estimated Spectrum” scatter plot is depopulated of all past values and is repopulated with the values of the new selection.  The Blue box moves to the location the user selected.
User navigates to “Reports” from the left navigation panel | All reports should be prepopulated

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4d92fda2-7fff-8178-a8cc-09c8fed44c1b"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Image Viewer returns error with malformed btrgb files&nbsp;</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">remove SP from the output section</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens BeyondRGB | User is on the “home page”
User selects “View” tab | User sees a page that prompts user to “select a project file to import into BeyondRGB”.  The indicator light should also be green.
User Uploads a malformed BTRGB file and waits for BeyondRGB to load | User sees a loading screen followed by the processed image on the left with options on the right
User selects the “Enable Spectral Picker” toggle | The “Enable Spectral Picker” turns blue and after a few seconds, the user will see a red box around their mouse when hovering over the processed image.
User clicks on the image | An Error pop-ups with a message saying: “Key not found: ‘SP’”
User clicks on the “Retry” button | The same error reappears

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-738e472e-7fff-b793-e564-fc5dbf91962b"><h2 dir="ltr" style="line-height:1.38;margin-top:18pt;margin-bottom:6pt;"><span style="font-size:16pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Reports page</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens BeyondRGB | User is on the “home page”
User selects “View” tab | User sees a page that prompts user to “select a project file to import into BeyondRGB”.  The indicator light should also be green.
User Uploads a BTRGB file and waits for BeyondRGB to load | User sees a loading screen followed by the processed image on the left with options on the right
User clicks on “Calibration reports” on the left navigation panel | The user is taken to page and greeted with a heatmap
User scrolls down | There should be 4 graphs/heatmaps visible
User scrolls to the top of the page |  
User inspects the heatmap | Values less than 4 should be green with lower values being darker green.  Values greater than 8 should be red with larger values being darker red.  Values in the middle should be various shades of yellow
User clicks on the “grayscale” option | The grayscale checkbox is checked.  The text values should be red and shading go from white to dark with lighter shades being lower values
User clicks on the “Export” button | A window popups to save the file.  The user has to add “.csv” to the end of the file name
User clicks “save” | Calibration report is saved to CSV file
User scrolls to “a* vs b*” graph |  
User clicks on the “Export” button | A window popups to save the file.  The user has to add “.csv” to the end of the file name
User clicks “save” | Calibration report is saved to CSV file
User scrolls to “L* vs C*” graph |  
User clicks on the “Export” button | A window popups to save the file.  The user has to add “.csv” to the end of the file name
User clicks “save” | Calibration report is saved to CSV file
User scrolls to “L*ref vs L*cam” graph |  
User clicks on the “Export” button | A window popups to save the file.  The user has to add “.csv” to the end of the file name
User clicks “save” | Calibration report is saved to CSV file

</div></b><!--EndFragment-->
</body>
</html>