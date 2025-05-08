# Saving GEDCOM Changes

## Set Parent Family for an Individual
`GedcomSetParentFamily(IndiElementId, FamElementId)`
1. For old parent reference, remove CHIL from FAM referenced by FAMC `GedcomRemoveElement(FamElementId, 'CHIL', RefElementId)`
1. In INDI, update FAMC to reference the new parent family
1. For new parent reference, add CHIL to FAM referenced by new FAMC value `GedcomAddElement(FamElementId, 'CHIL', RefElementId)`

## Set Spouse Family for an Individual
`GedcomSetSpouseFamily(IndiElementId, FamElementId)`
1. In FAM referenced by old FAMS value, remove HUSB or WIFE reference back to INDI `GedcomRemoveElement(FamElementId, 'HUSB|WIFE', RefElementId)`
1. In INDI, update FAMS to reference the new spouse family
1. In FAM referenced by new FAMS value
    1. In INDI referenced by old HUSB or WIFE value, remove FAMS reference `GedcomRemoveElement(IndiElementId, 'FAMS', RefElementId)`
    1. Update HUSB or WIFE value to reference INDI `GedcomSetElement(FamElementId, 'HUSB|WIFE', RefElementId)`

## Add Child to a Family
1. `GedcomSetParentFamily(IndiElementId, FamElementId)`

## Remove Child from a Family
1. `GedcomSetParentFamily(IndiElementId, NULL)`

## Set Husband for a Family
1. `GedcomSetSpouseFamily(IndiElementId, FamElementId)`

## Set Wife for a Family
1. `GedcomSetSpouseFamily(IndiElementId, FamElementId)`