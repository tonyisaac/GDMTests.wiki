Back to [GDM Tests](https://github.com/tonyisaac/GDMTests/wiki/GRANDMA-Database-Manager-Testing)

## Setup
1. Go to https://localhost:44340/GedcomManager

## Create a New Family
1. Click the dropdown next to "New Individual" and select "New Family".
1. Click "+Husband".
1. Enter an Individual # (GRANDMA #) of any man, and click "Lookup".
1. Click "Add Husband".
1. Confirm that the Family # is shown.
1. Confirm that the husband is added to the new family.
1. Click "+Wife".
1. Enter an Individual # (GRANDMA #) for any woman, and click "Lookup".
1. Click "Add Wife".
1. Confirm that the wife is added to the new family.
1. Enter an Individual # (GRANDMA #), and click "Lookup".
1. Click "Add Child".
1. Confirm that the child is added to the new family.
1. Add Date and Place of marriage.
1. Refresh the page (F5).
1. Enter the letter 'F' followed by the new Family # and click "Lookup".
1. Confirm all fields were saved.

## Change an Existing Family
1. Enter the letter 'F' followed by a Family # and click "Lookup". (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Change the Date and Place of marriage.
1. Confirm all changes were saved.

## Add a Child to a Family
1. Enter the letter 'F' followed by a Family # and click "Lookup". (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Click "+Child".
1. Enter an Individual # (GRANDMA #), and click "Lookup".
1. Click "Add Child".
1. Confirm that the Child is added to the Family.
1. Enter the child's Individual # (GRANDMA #) at the top of the page, and click "Lookup".
1. Confirm that the Child's Parent Family is the same family from Step 1.
1. If the Child was part of a different Family, confirm that the "Old" family no longer includes the Child.

## Change a Spouse
1. Enter the letter 'F' followed by a Family # and click "Lookup". (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Click "Husband" or "Wife".
1. Enter an Individual # (GRANDMA #), and click "Lookup".
1. Click "Add Husband" or "Add Wife".
1. Confirm that the Person is added to the Family.
1. Enter the Person's Individual # (GRANDMA #) at the top of the page, and click "Lookup".
1. Confirm that the Person's Spouse Family is the same family from Step 1.
1. If the Person was part of a different Family, confirm that the "Old" family no longer includes the Person.

## Remove a Spouse
1. Enter the letter 'F' followed by a Family # and click "Lookup". (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Click the trash can icon next to "Husband" or "Wife".
1. Confirm that the Person is removed from the Family.
1. Enter the Person's Individual # (GRANDMA #) at the top of the page, and click "Lookup".
1. Confirm that the Person no longer shows the Spouse Family or Children of the Family that they were removed from.

## Remove a Child
1. Enter the letter 'F' followed by a Family # and click "Lookup". (You can use the list at https://github.com/tonyisaac/GDMTests/wiki/Records-with-Specific-Properties)
1. Alternatively, you can look up an individual and update a parent or spouse family from that view.
1. Click the trash can icon next to a Child.
1. Confirm that the Child is removed from the Family.
1. Enter the Child's Individual # (GRANDMA #) at the top of the page, and click "Lookup".
1. Confirm that the Child no longer shows the Parent Family that they were removed from.