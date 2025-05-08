# Saving GEDCOM Changes

## Individual: Set Parent Family
`GedcomSetParentFamily(IndiElementId, FamElementId)`
1. For old parent reference, remove CHIL from FAM referenced by FAMC `GedcomRemoveElement(FamElementId, 'CHIL', RefElementId)`
1. In INDI, update FAMC to reference the new parent family
1. For new parent reference, add CHIL to FAM referenced by new FAMC value `GedcomAddElement(FamElementId, 'CHIL', RefElementId)`

## Individual: Set Spouse Family
`GedcomSetSpouseFamily(IndiElementId, FamElementId)`
1. In FAM referenced by old FAMS value, remove HUSB or WIFE reference back to INDI `GedcomRemoveElement(FamElementId, 'HUSB|WIFE', RefElementId)`
1. In INDI, update FAMS to reference the new spouse family
1. In FAM referenced by new FAMS value
    1. In INDI referenced by old HUSB or WIFE value, remove FAMS reference `GedcomRemoveElement(IndiElementId, 'FAMS', RefElementId)`
    1. Update HUSB or WIFE value to reference INDI `GedcomSetElement(FamElementId, 'HUSB|WIFE', RefElementId)`

## Family: Add Child
1. `GedcomSetParentFamily(IndiElementId, FamElementId)`

## Family: Remove Child
1. `GedcomSetParentFamily(IndiElementId, NULL)`

## Family: Set Husband
1. `GedcomSetSpouseFamily(IndiElementId, FamElementId)`

## Family: Set Wife
1. `GedcomSetSpouseFamily(IndiElementId, FamElementId)`