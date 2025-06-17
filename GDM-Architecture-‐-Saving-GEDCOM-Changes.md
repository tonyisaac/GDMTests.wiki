# Saving GEDCOM Changes

## Individual: Set Parent Family
1. Remove child (CHIL) from old parent family.
1. Set parent family reference (FAMC) in the individual record.
1. Add individual as a child (CHIL) to the new parent family.

## Individual: Set Wife Family
1. Remove spouse (HUSB) from old wife family.
1. Set spouse family reference (FAMS) in the individual record to the new wife family.
1. In the new wife family:
    1. Remove spouse family reference (FAMS) from the individual previously referenced as the husband (HUSB).
    1. Set the husband (HUSB) value to reference the individual.

## Individual: Set husband Family
1. Remove spouse (WIFE) from old husband family.
1. Set spouse family reference (FAMS) in the individual record to the new husband family.
1. In the new husband family:
    1. Remove spouse family reference (FAMS) from the individual previously referenced as the wife (WIFE).
    1. Set the wife (WIFE) value to reference the individual.

## Family: Add Child
1. Remove child (CHIL) from old parent family.
1. Set parent family reference (FAMC) in the individual record.
1. Add individual as a child (CHIL) to the new parent family.

## Family: Remove Child
1. Remove child (CHIL) from parent family.
1. Remove parent family reference (FAMC) in the individual record.

## Family: Set Husband
1. Remove husband (HUSB) from old spouse family
1. Set spouse family reference (FAMS) in the individual record
1. Set husband (HUSB) in the new spouse family.

## Family: Set Wife
1. Remove wife (WIFE) from old spouse family
1. Set spouse family reference (FAMS) in the individual record
1. Set wife (WIFE) in the new spouse family.
