Here you can find information about the bugs this translation currently has.  
The first category lists bugs that have yet to be fixed, the second category lists bugs that won't be fixed for the given reasons.

#### Known Bugs
_None_

#### Won't Fix
 * Too wide boxes for Location names on bottom screen
   * The game calculates the width of those boxes based on the width of the texts, which is designed to work with much wider japanese characters.
 * Wrong `Have` value or itemname for items in `Item Sack`
   * Itemnames with 15 to 20 characters length lead to a wrong value being displayed, but it only affects this particular menu.
   * Itemnames with 21 or more characters length display incorrectly.
 * Missing text in dialog boxes
   * The game cuts text off after 65(?) characters, which cannot be easily changed. This translation tries to avoid those scenarios.
