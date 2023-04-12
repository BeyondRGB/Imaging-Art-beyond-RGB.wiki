<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-685eb14c-7fff-2d2f-65df-678131d11466"><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens the TUI | User is greeted by the welcome screen
User navigates to the next screen | User is on the “Select Files” screen
User completes window steps | A file explorer window pops up and the user can select files.  User ends on “Select Output Folder” screen.
User completes window steps | A file explorer window pops up and the user can select folders.  User ends on “Order Files” screen.
User presses “enter” to start window steps | User sees a screen with 2 columns.  The right has the uploaded files and the left has the roles.  The amount of roles in the right column is equal to the amount of files uploaded with the top 6 roles being Target A, Target B, Flatfield A, Flatfield B, Darkfield A, and Darkfield B.  The remaining should Art x A, Art x B pairs where x is a number.
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “right arrow key” | The selected file should be in the right column
User presses “enter” on “Target A” file role | The file in “Target A” file role is moved to the left column and “Target A” file role has no file associated with it
User presses “enter” on “Target A” file role | Nothing happens
User presses “left arrow key” | The selected file should be in the left column
User presses “c” | Nothing happens
User presses “down arrow key” | The selected file is now the 2nd top most file in the left column
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “up arrow key” | The selected file is now the topmost file in the left column
User presses “enter” | The selected file moves to the “Target B” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “right arrow key” | The selected file should be in the right column
User presses “up arrow key” | The selected role top most role in the right column
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “left arrow key” | The selected file should be in the left column
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “enter” | The selected file moves to the “Flatfield A” file role in the right column and is removed from the left column.  A new file is selected in the left column
User presses “enter” on the remaining files in the left column | Each file should be moved to the right column and inserted next to the topmost role that has yet to have a file selected.  The file should be removed from the left column
User presses “c” | User is taken to the “Target Selection” screen

</div></b><!--EndFragment-->
</body>
</html>