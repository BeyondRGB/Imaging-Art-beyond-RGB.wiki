<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-5c7616c1-7fff-66b2-2806-2d7797e731b6"><div dir="ltr" style="margin-left:0pt;" align="left">

Steps | Expected Result
-- | --
User opens the TUI | User is greeted by the welcome screen
User navigates to the next screen | User is on the “Select Files” screen
User completes window steps | A file explorer window pops up and the user can select files.  User selects files whose name follows the naming conventions.  User ends on “Select Output Folder” screen.
User completes window steps | A file explorer window pops up and the user can select folders.  User ends on “Order Files” screen.
User presses “enter” to start window steps | User sees a screen with 2 columns.  The right has the uploaded files and the left has the roles.  The amount of roles in the right column is equal to the number of files uploaded with the top 6 roles being Target A, Target B, Flatfield A, Flatfield B, Darkfield A, and Darkfield B.  The remaining should Art x A, Art x B pairs where x is a number.
User sees instruction for ‘press “a” to auto sort' on the screen |  
User presses “a” | All files from the left side should move to the right side and be associated with a file role.  Testing if autosort works correctly is done by unit testing.
User sees instruction for ‘press “r” to reset’ on the screen |  
User presses “r” | Left column is repopulated with the files and the right column has the correct file roles that do not have any files associated with them.
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column.
User presses “a” | All files from the left side should move to the right side and be associated with a file role.  The file the user manually selected is not bound to that role during auto-sorting.
User presses “r” | Left column is repopulated with the files and the right column has the correct file roles that do not have any files associated with them.
User presses “enter” | The selected file moves to the “Target A” file role in the right column and is removed from the left column.  A new file is selected in the left column.
User presses “a” | All files from the left side should move to the right side and be associated with a file role.  The file the user manually selected is not bound to that role during auto-sorting.
User presses “c” | User is taken to the “Target Selection” screen

</div></b><!--EndFragment-->
</body>
</html>