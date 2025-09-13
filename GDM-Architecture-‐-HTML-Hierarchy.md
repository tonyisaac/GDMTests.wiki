# Titles (Main Element)
* ID="title" level1 tag
  * titlename

# Notes / Names / Sex
* sort tag level* form-check
  * input form-check-input level*
  * contents level*
  * (source references)

# Events / Attributes
Attributes, like occupation, take the form of events, with date and place.
* sort tag level* form-check
  * input form-check-input level*
  * contents level*
  * (source references)

# Source References
Source references can be attached to names, sex, events, attributes (events structure), facts, and notes.
Source references cannot be attached to family references (parent, spouse) or individual references (husband, wife, child).
* sort tag level* form-check reference
  * input form-check-input level*
  * originalsource
    * button source-btn gedcom-refbutton
    * contents level*
  * mergedsource
    * button source-btn gedcom-refbutton
    * contents level*

# Repository References
Repository references can only be attached to sources and source references.
* sort tag level* form-check reference
  * input form-check-input level*
  * originalrepo
    * button repo-btn gedcom-refbutton
    * contents level*
  * mergedrepo
    * button repo-btn gedcom-refbutton
    * contents level*

# Family Members
* sort tag level* form-check reference
  * input form-check-input level*
  * button individual-btn 
  * contents level*

# Family References (Parent, Spouse Families)
* sort tag level* form-check reference
  * input form-check-input level*
  * button family-btn
  * contents level*