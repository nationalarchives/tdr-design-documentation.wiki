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


# Designs and UR


### July 2022

[[Dates: 'Closure start date' and 'Date of the record' (July 2022)]]  
([Git commit](https://github.com/nationalarchives/tdr-prototype/commit/c51d277b74fa7344ffd58ad61c9dffa1e775b9df#diff-16eb40f15992dc36495e67c80ec57be375555c2e3e1ef0b93dd1a13bb9133444))

### Sep-Nov 2022 
[[Dates: 'Closure start date' and 'Date of the record' (Sep-Nov 2022)]]  
([Jira issue TDR-2398](https://national-archives.atlassian.net/browse/TDR-2398))

### Jan-Feb 2023 - Public beta MVP
[[Dates: 'Closure start date' and 'Date of the record' (Jan-Feb 2023)]]  
([Jira issue TDR-2900](https://national-archives.atlassian.net/browse/TDR-2900))

### Feb 2023 onwards / Post public beta
[[Dates: 'Closure start date' and 'Date of the record' (Post-public beta)]]  


