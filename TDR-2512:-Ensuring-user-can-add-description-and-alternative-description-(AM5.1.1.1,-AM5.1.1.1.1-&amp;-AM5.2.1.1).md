Jira ticket: [TDR-2608](https://national-archives.atlassian.net/browse/TDR-2608)

## Affected Pages
_([Page ID map](https://miro.com/app/board/uXjVPQCqpA0=/))_  
- AM5.1.1.1 - Closure - Main form  
- AM5.1.1.1.1 - Closure - Alt Title & Description   
- AM5.2.1.1 - Descriptive - Main form  


## History

- Up to this point Alternative title and Alternative description have been included in the Closure metadata section as a separate branching page (AM5.1.1.1.1) only if the user selects 'Yes' to the questions ("Is this title/description closed?") on the Main Form (AM5.1.1.1).
- Their is a requirement that an Alternative description cannot be made before a 'Description'. Therefore we previously made a decision to  add the 'description' field into this branching page. 
- This decicions duplicated the `description` field, making it accessible in two places (Descriptive - Main Form AM5.2.1.1 & Closure Alt Title & Description) 
- The above decisions were made during previous design rounds: [TDR-2451](https://national-archives.atlassian.net/browse/TDR-2451)

## Issues

This design presents a couple of problems:
1) Depenencies are still an issue in relation to the Yes/No field and content deletion
2) The intentions of the user are unclear when they delete closure metadata. We won't know where they created this description and therefore if they expect it to be deleted. 


## Proposed solutions:

1. ❌ (Current) Duplication of description field across Closure and Descriptive sections. 

Ensures that user can create a description when they are in Closure section at the point of creating an alt description.  

UX issue - Duplication of description field in multiple sections creates scenarios with ambiguous user intentions. e.g. when deleting closure metadata do they also intend to delete description from descriptive metadata? 

Dev issue - creates complexity with dependencies. Also, what DB actions to take when user changes is description closed from 'Yes' to 'No'.

2. ❌ description and alt description are only present in Descriptive section. 

This removes duplication of description - resolves some of the issues above 

There are scenarios (out of scope for alpha) in which title and description are closed but not the file. So this solution disassociates (i.e. moves away) alt title and alt description from file closure/closure section. (This presents other issues - see below)

Moving alt title and alt description out of Closure section proactivley accomodates the scenario above but those closed titles or descriptions still need the add other closure metadata (e.g. closure period, FOI codes). 

UX issue - (from Rachael) user might be encouraged to create alt description (or alt title if we also move that) without adding the appropriate necessary closure metadata. 

UR issue - some users have stated that they expect alt description to be with the other closure metadata. 

3. ✅ Encouraging user to complete description before alt description . Prevent user from entering alt description unless they have entered description.

Make Descriptive section appear first in ‘steps'. Prevent Is description closed from appearing unless a description has been added previously. Show description as ‘read only’ next to alternative description  in closure 

## Designs v3

See [Miro board](https://miro.com/app/board/uXjVPCXR9-w=/) and [prototype](https://tdr-prototype.herokuapp.com/metadata/additional-metadata)