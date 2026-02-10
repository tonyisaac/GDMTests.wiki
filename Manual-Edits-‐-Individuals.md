Back to [GDM Tests](https://github.com/tonyisaac/GDMTests/wiki/GRANDMA-Database-Manager-Testing)

## Setup
1. Go to https://mennonitedna.org/GedcomManager

## Create New Person
1. Click "New Individual".
1. Enter Name, Sex, Birth info.
1. With each change, confirm that the status bar shows that the field was saved.
1. Refresh the page (F5).
1. Type the new Individual # and click Lookup.
1. Confirm that the data was saved.

## Edit Existing Person
1. Type an Individual # (GRANDMA #) and click Lookup.
1. Change the name
1. Change the birthplace and date
1. With each change, confirm that the status bar shows that the field was saved.
1. Refresh the page (F5).
1. Type the Individual # and click lookup.
1. Confirm that the data was saved.

## Add Person (with no parents) to Parent Family
1. Find an Individual # with no parents. (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Click "+Parent Family".
1. Enter a Family #. (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Click "Add Parent Family".
1. Confirm that the correct parent family was added to the Individual display.
1. Confirm that the parent family now includes the individual as a child.

## Add Person (with no parents) to New Parent Family
1. Find an Individual # with no parents. (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Click "+Parent Family".
1. Click "New Family".
1. Update any family data in the new family.
1. Click "Add Parent Family".
1. Confirm that the correct parent family was added to the Individual display.
1. Confirm that the parent family now includes the individual as a child.

## Add Person (with parents) to Different Parent Family ## Need to fix ##
1. Find an Individual # with parents. (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Click "Parent Family".
1. Enter a Family #. (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Click "Update Parent Family".
1. Confirm that the correct parent family was changed in the Individual display.
1. Confirm that the parent family now includes the individual as a child.
1. Confirm that the old parent family no longer includes the individual as a child.

## Add Person (with parents) to New Parent Family
1. Search for a person with parents.
1. Begin Editing.
1. Click "Parents".
1. Click "Add New Family". (A new empty family will appear, containing only one child: the original person.)
1. Begin Editing.
1. Select a husband and/or wife.
1. Save changes.
1. Confirm that the new family was added as parents to the child.
1. Confirm that the parent family now includes the individual as a child.
1. Confirm that the original parent family no longer includes the individual as a child.

## Add Wife to Husband Family (that Didn't Already Have a Wife)
1. Search for a Person with no Wife.
1. Begin Editing.
1. Click Wife Family (Add Wife Family).
1. Select a new Wife Family.
1. Save changes.
1. Confirm all changes were saved.
1. Confirm that the original Person is added as a Husband to the new Wife Family. (Click Wife button.)

## Add Wife to Husband Family (Replacing a Previous Wife)
1. Search for a Person with a Wife.
1. Begin Editing.
1. Make a note of the current Wife Family.
1. Click Wife Family.
1. Select a new Wife Family.
1. Save changes.
1. Confirm all changes were saved.
1. Confirm that the original Person is added as a Husband to the new Wife Family. (Click Wife button.)
1. Confirm that the original Wife Family no longer includes the original Person as a Husband.

## Add Husband to Wife Family (that Didn't Already Have a Husband)
1. Search for a Person with no Husband.
1. Begin Editing.
1. Click Husband Family (Add Wife Family).
1. Select a new Husband Family.
1. Save changes.
1. Confirm all changes were saved.
1. Confirm that the original Person is added as a Wife to the new Husband Family. (Click Husband button.)

## Add Husband to Wife Family (Replacing a Previous Husband)
1. Search for a Person with a Husband.
1. Begin Editing.
1. Make a note of the current Husband Family.
1. Click Husband Family.
1. Select a new Husband Family.
1. Save changes.
1. Confirm all changes were saved.
1. Confirm that the original Person is added as a Wife to the new Husband Family. (Click Husband button.)
1. Confirm that the original Husband Family no longer includes the original Person as a Wife.
