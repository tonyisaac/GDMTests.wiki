# Saving GEDCOM Changes

## Individual: Set Parent Family
1. Remove child from old parent family. `GedcomRemoveRelatedFamily @IndiElementId = @ElementId, @OldFamElementId = @RefElementId,
          @FamRefType = 'FAMC', @FamMemberType='CHIL'`
1. Set parent family reference (FAMC) in the individual record.
1. Add individual as a child to the new parent family. `GedcomAddElement(@NewFamElementId, 'CHIL', @IndiElementId)`

## Individual: Set Wife Family
`GedcomSetWifeFamily(@IndiElementId, @OldFamElementId, @NewFamElementId)`
1. Remove spouse (HUSB) from old wife family. `GedcomRemoveElement(@OldFamElementId, 'HUSB', @IndiElementId)`
1. Set spouse family reference (FAMS) in the individual record to the new wife family.
1. In the new wife family:
    1. Remove spouse family reference (FAMS) from the individual previously referenced as the husband (HUSB). `GedcomRemoveElement(@IndiElementId, 'FAMS', @NewFamElementId)`
    1. Set the husband (HUSB) value to reference the individual `GedcomSetElement(@NewFamElementId, 'HUSB', @IndiElementId)`

## Individual: Set husband Family
`GedcomSetHusbandFamily(@IndiElementId, @OldFamElementId, @NewFamElementId)`
1. Remove spouse (WIFE) from old husband family. `GedcomRemoveElement(@OldFamElementId, 'WIFE', @IndiElementId)`
1. Set spouse family reference (FAMS) in the individual record to the new husband family.
1. In the new husband family:
    1. Remove spouse family reference (FAMS) from the individual previously referenced as the wife (WIFE). `GedcomRemoveElement(@IndiElementId, 'FAMS', @NewFamElementId)`
    1. Set the wife (WIFE) value to reference the individual `GedcomSetElement(@NewFamElementId, 'WIFE', @IndiElementId)`

## Family: Add Child
1. `GedcomSetParentFamily(@IndiElementId, @FamElementId)`

## Family: Remove Child
1. `GedcomSetParentFamily(@IndiElementId, NULL)`

## Family: Set Husband
1. `GedcomSetHusbandFamily(@IndiElementId, @FamElementId)`

## Family: Set Wife
1. `GedcomSetWifeFamily(@IndiElementId, @FamElementId)`