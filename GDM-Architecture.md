# Rendering Flow

## Searching for an Individual
1. Search field text change event
    * Individual: SearchForIndividualMatches
1. Search for matches
    * Individual
        * Call /ImportGedcom/SearchForIndividual to get match list from database
        * Call TransformIndividualMatches to render match list
        * Select (simulate click on) first list item to trigger next rendering step
1. Render selected element
    * Individual
        * Inside EnableSearchListClicks, handle click on .matchlist-indi
        * If edit mode, SelectReferencedElement() to allow choosing new reference
        * If not edit mode, ShowIndividualMatchDetails() to render individual on the stack