Within TDR there are two metadata sections that require date information. 
- Descriptive metadata, where the user is offered the chance to provide optional date information about any record
- Closure metadata, where there is a requirement for a closure start date if a file is marked as closed


# Database values 

Not sure of exact naming conventions but adding all date values I've heard mentioned in relation to these UI components.

- `last_date_modified` - extracted on upload
- `start_date`
- `end_date` 
- `closure_start_date`
- ~~`date_created`~~ - 
  - > "I think date_created and date_range are redundant fields if you’re asking for manual population, since you determine that from start_date (for date_created) and from the combination of date fields as described above if for date_range."

--- 
* if a user knows their dlm is incorrect then they populate end_date
* if date range of the records is important to them (this does happen but rarely so far) they populate start_date
* If start_date and dlm are the only populated dates, they are concatenated to create a date range on export to Discovery
* If start_date and end_date are populated, then they are concatenated to create a date range on Discovery, and dlm is not displayed on Discovery.
* If end_date is populated, that is used as closure_start_date, and sent to the 
* Date field on Discovery (and dlm is not displayed)
* If a transfer has some end_date’s populated but not all, then dlm is used where end_date is not provided.


# Designs 


### July 2022 - [Git commit](https://github.com/nationalarchives/tdr-prototype/commit/c51d277b74fa7344ffd58ad61c9dffa1e775b9df#diff-16eb40f15992dc36495e67c80ec57be375555c2e3e1ef0b93dd1a13bb9133444)

[[Dates: 'Closure start date' and 'Date of the record' (July 2022) ]]

### Sep-Nov 2022 - [Jira issue TDR-2398](https://national-archives.atlassian.net/browse/TDR-2398)

**Descriptive metadata - Date of the record**

User need to provide accurate date information associated with this record
- User needs to be offered the Date Last Modified as the ‘Date of the Record’ to be shown in Discovery. 
- User needs to be able to change to a more accurate or appropriate specific single date
- User needs to be able to specify a date range

#### V01 
| ![Screenshot 2022-11-07 at 16-58-08 Add descriptive metadata](https://user-images.githubusercontent.com/500616/218094222-1986f3e7-f463-4e63-a8fa-ccefcfdeb009.png)  |
| - |

- 👎 Still using DLM as the title of the field.
- 👎 Contains duplicate fields (effectively there are two `end_dates` because a single date is the `end_date`
- 👍 Language is clear - 'Specific date' vs 'Date range' 


#### V02 
DISREGARDED


#### V03 

[[TDR-2398:-User-may-need-to-add-two-dates-(start-and-end)-and-can-currently-only-add-one]]

| ![Screenshot 2022-11-07 at 16-47-47 Add descriptive metadata](https://user-images.githubusercontent.com/500616/218094248-b1b29514-9703-4563-90f7-a2e8c5b00a87.png) |
| - |

| ![Sprint 73 - TDR-2398 - Date of the record - Version 3](https://user-images.githubusercontent.com/500616/218102828-e90c7813-2eb4-41ce-b7c7-4b091c485a3d.jpg) |
| - |

##### Agreed actions
- Reduce the amount of explanation text before reaching the input fields and remove DLM as separate text to review.
- Pre-populate specific / end date with DLM
- Keep warning message to draw attention to user action. (Therefore avoiding users just accepting the prepopulated field)
- Remove the ‘end date’ from the range.
- Simplify to remove need to for conditionally revealing inputs with JS (at least for public beta)

#### V04

| [![Sprint 73 - TDR-2398 - Date of the record - Version 4](https://user-images.githubusercontent.com/500616/218103788-03ca0a40-7cad-4c2c-8606-c407454a4c84.jpg)](https://user-images.githubusercontent.com/500616/218103788-03ca0a40-7cad-4c2c-8606-c407454a4c84.jpg) |
| -|

#### V05




| [![Sprint 73 - TDR-2398 - Date of the record - Version 5](https://user-images.githubusercontent.com/500616/218105170-bf8f654d-bc08-4400-8952-0475c52762a5.jpg)](https://user-images.githubusercontent.com/500616/218105170-bf8f654d-bc08-4400-8952-0475c52762a5.jpg) |
| -|




