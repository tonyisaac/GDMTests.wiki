# Saving GEDCOM Changes

## GedcomSetParentFamily - Set Parent Family for an Individual
1. GedcomRemoveElement(FamElementId, 'CHIL', RefElementId) - For old parent reference, remove CHIL from FAM referenced by FAMC
1. N/A - In INDI, update FAMC to reference the new parent family
1. GedcomAddElement(FamElementId, 'CHIL', RefElementId) - For new parent reference, add CHIL to FAM referenced by new FAMC value

## Set Spouse Family for an Individual
1. In FAM referenced by old FAMS value, remove HUSB or WIFE reference back to INDI
1. In INDI, update FAMS to reference the new spouse family
1. In FAM referenced by new FAMS value
    1. In INDI referenced by old HUSB or WIFE value, remove FAMS reference
    1. Update HUSB or WIFE value to reference INDI