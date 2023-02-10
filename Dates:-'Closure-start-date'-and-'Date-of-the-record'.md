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

**Descriptive metadata - Date of the record (previously 'Date last modified')**

| | |
| ------------- | ------------- |
| ![Screenshot 2023-02-10 at 11-15-16 Add descriptive metadata](https://user-images.githubusercontent.com/500616/218091167-223d0c66-3cf7-4255-96ab-28a555b47bd2.png) | ![Screenshot 2023-02-10 at 11 15 40](https://user-images.githubusercontent.com/500616/218091137-0f700a31-793a-4307-987b-0abce077422c.png) |


- Using 'Date last modified' as field title was confusing and misleading
- The field itself would override DLM, not replace it. DLM acts as a suggested value. 
- The dropdown technically would allow a date value to be added but is also quite confusing and didn't allow multiple dates. 
  - At public beta we have decided to only allow single date values anyway but still a consideration for next stages


### Sep-Nov 2022 - [Jira issue TDR-2398](https://national-archives.atlassian.net/browse/TDR-2398)

**Descriptive metadata - Date of the record**

User need to provide accurate date information associated with this record
- User needs to be offered the Date Last Modified as the ‘Date of the Record’ to be shown in Discovery. 
- User needs to be able to change to a more accurate or appropriate specific single date
- User needs to be able to specify a date range

| V01 | V03 |
| ------------- | ------------- |
| ![Screenshot 2023-02-10 at 11 14 42](https://user-images.githubusercontent.com/500616/218093952-6483fbb8-e656-4741-8734-c0b1b3abfc14.png) | ![Screenshot 2023-02-10 at 11 15 40](https://user-images.githubusercontent.com/500616/218093976-3bd0d7a2-72f6-402b-84a7-f8f5b4e999a0.png)<br> [[TDR-2398:-User-may-need-to-add-two-dates-(start-and-end)-and-can-currently-only-add-one]] |





