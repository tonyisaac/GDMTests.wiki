# Rendering Flow

## Searching for an Element
1. Search field text change event
    * Individual: SearchForIndividualMatches
    * Family: SearchForFamilyMatches
    * Place: SearchForPlaceMatches
1. Search for matches
    * Individual - SearchForIndividualMatches
        * Call /ImportGedcom/SearchForIndividual to get match list from database
        * Call TransformIndividualMatches to render match list
        * Simulate click on first list item to trigger next rendering step
    * Family - SearchForFamilyMatches
        * Call /ImportGedcom/SearchForFamily to get match list from database
        * Call TransformFamilyMatches to render match list
        * Simulate click on first list item to trigger next rendering step
    * Place - SearchForPlaceMatches
        * Call /ImportGedcom/SearchForPlaceto get match list from database
        * Call TransformPlaceMatchesto render match list
        * Simulate click on first list item to trigger next rendering step
1. Render selected element - event handler
    * Individual - .matchlist-indi
        * Inside EnableSearchListClicks, handle click on .matchlist-indi
        * If edit mode, SelectReferencedElement() to allow choosing new reference
        * If not edit mode, ShowIndividualMatchDetails() to render individual on the stack
    * Family - .matchlist-fam
        * Inside EnableSearchListClicks, handle click on .matchlist-fam
        * If edit mode, SelectReferencedElement() to allow choosing new reference
        * If not edit mode, ShowFamilyMatchDetails() to render family on the stack
    * Place - .matchlist-placref
        * Inside EnableSearchListClicks, handle click on .matchlist-placref
        * If edit mode, SelectReferencedElement() to allow choosing new reference
        * If not edit mode, ShowPlaceMatchDetails() to render place on the stack

## Selecting a new reference
1. Get selected element ID - SelectReferencedElement
    * Get ID from list item's elementId attribute
    * Call GetReferencedElementHTML to get the abbreviated HTML for that element
1. Get referenced element HTML - GetReferencedElementHTML
    * Call /ImportGedcom/GetReferencedElementXML to retrieve the XML for the referenced element from the database
    * Call TransformGedcom() to transform the XML to HTML
    * Call ReplaceTagHtml() to replace the referenced HTML for the old reference with the new reference

## Rendering a referenced element on the stack
1. Get selected element ID - ShowIndividualMatchDetails
    * Get ID from the list item's elementId attribute
    * Call GetExistingElementById() to retrieve the full XML for that element
1. Get element XML - GetExistingElementById
    * Places
        * Call /ImportGedcom/GetExistingPlace to get the XML for the existing place
        * Call RenderExistingElement() to transform the XML to HTML
    * All GEDCOM elements
        * Call /ImportGedcom/GetExistingElement to get the XML for the existing element
        * Call RenderExistingElement() to transform the XML to HTML
1. Render existing element XML - RenderExistingElement
    * Call SortRows() to render the sub-elements in the proper order.
    * Call HighlightDiff() to highlight differences between the left and right sides
    * Call SetDefaultCheckboxes() to set the checkboxes in an appropriate way
    * Call VisuallyOrderFirstMergedElementBasedOnCheckboxes()
    * Call ShowMergedElementsBasedOnCheckboxes() to show the left or right side, as appropriate, based on the checkbox states
    * Call FormatMergeColumn() to add formatting such as text edit fields
    * Call CloseEditor() to make sure edit mode is not immediately active