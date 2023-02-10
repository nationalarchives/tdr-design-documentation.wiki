Within TDR there are two metadata sections where we offer the user opportunties to enter date information. 
- Descriptive metadata, where the user is offered the chance to provide optional date information about any record
- Closure metadata, where there is a requirement for a closure start date if a file is marked as closed

# Database values 

Not sure of exact naming conventions but adding all date values/fields I've heard mentioned in relation to these UI components.

- `last_date_modified` -  extracted on upload to TDR for every record
- `start_date` - Currently handled in 'Date of the Record' component in Descriptive metadata section. Used only for a range.
- `end_date` - Currently handled in 'Date of the Record' component in Descriptive metadata section. Used to indicate last change to the record as shown on discovery. Highly likely to be the same as `closure_start_date` if file is closed.
- `closure_start_date` - Handled in 'Closure start date' component in Closure metadata section. If record is closed then this field (which is separate from 'end_date' in the UI) is mandatory.  

**Date created**
- ~~`date_created`~~ - I'm not sure where this comes from, perhaps the wording on previous design but it has mostly been noted as problematic or redundant.
  - > "I think date_created and date_range are redundant fields if you’re asking for manual population, since you determine that from start_date (for date_created) and from the combination of date fields as described above if for date_range." from Anna 
  - > "I think calling it ‘date of creation’ is confusing, as you could have a meaningful date last modified, and a ‘date created’ (and if you provided both, this would be a date range)." from Rachael

--- 
* if a user knows their dlm is incorrect then they populate end_date
* if date range of the records is important to them (this does happen but rarely so far) they populate start_date
* If start_date and dlm are the only populated dates, they are concatenated to create a date range on export to Discovery
* If start_date and end_date are populated, then they are concatenated to create a date range on Discovery, and dlm is not displayed on Discovery.
* If end_date is populated, that is used as closure_start_date, and sent to the 
* Date field on Discovery (and dlm is not displayed)
* If a transfer has some end_date’s populated but not all, then dlm is used where end_date is not provided.

# Designs and User Research

### Designs - July 2022

[[Dates: Designs for 'Date last modified' (July 2022)]]  
([Git commit](https://github.com/nationalarchives/tdr-prototype/commit/c51d277b74fa7344ffd58ad61c9dffa1e775b9df#diff-16eb40f15992dc36495e67c80ec57be375555c2e3e1ef0b93dd1a13bb9133444))

### Designs - Sep to Nov 2022 
[[Dates: Designs for 'Closure start date' and 'Date of the record' (Sep-Nov 2022)]]  
([Jira issue TDR-2398](https://national-archives.atlassian.net/browse/TDR-2398))

### User Research - Sprint 76 / Nov 2022
[[Dates: User Research Sprint 76]]


From here we have branched the dates work in pre- and post- public beta.

### Designs - Public beta MVP
- [TDR-2900 - Closure & Descriptive Main forms (AM5.1.1.1/AM5.2.1.1) - Closure start date & Date of the Record - Public Beta MVP](https://national-archives.atlassian.net/browse/TDR-2900)

### Designs - Post public beta
- [TDR-2869 - Descriptive metadata main form (AM5.2.1.1) - Date of the record  (UT Sprint 76)](https://national-archives.atlassian.net/browse/TDR-2869)
- [TDR-2867 - Closure metadata main form (AM5.1.1.1) - Closure start date (UT Sprint 76)](https://national-archives.atlassian.net/browse/TDR-2867)




