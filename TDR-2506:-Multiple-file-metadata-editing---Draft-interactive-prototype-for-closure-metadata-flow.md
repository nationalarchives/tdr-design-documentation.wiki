# Lo-fi Interactive Prototype

[Figma prototype](https://www.figma.com/proto/T8rF9QRkiAqBrTVnv46U03/Multiple-File-Metadata---Lo-fi-Wireframe?page-id=3489%3A6008&node-id=3489%3A6029&viewport=428%2C347%2C0.12&scaling=min-zoom&starting-point-node-id=3489%3A6029)

# Review of Lo-fi interactive wireframe: Thursday 20th October

## Top level Goals

At it’s most flexible this design intends to allow for non-linear bulk editing, which can leave files in various states of metadata completion. This flexibility is contrasted with individual file editing route which forces the user the through whole form to complete closure data input before moving onto the next file. The intention is to expedite this process for a user editing many files with some similar or repeating data. 

## Features

- There are multiple new features here to support the wireflows from [this ticket](https://national-archives.atlassian.net/browse/TDR-2348):
  - Adding closure to multiple files. 
  - A filtered file selection page by ‘Closed files’ and ‘Needs more editing’
  - An progress indicator per file to show how much metadata entry still required
  - Selecting field(s) to edit for multiple or single files
- Other features:
  - Prompt for user if they are about to overwrite data
  - Ability to exclude file if it has existing data
  - Ability to select multiple files, select a field, then add data to ‘individual’ files on a single page (e.g. mirroring a single column spreadsheet).  

## Notes from discussion

- There were some concerns about the complexity of UX and potential for dev implementation. 
- This would replace the single file editing flow, which is concerning when we know it is reliable and tested. 
- Could we potentially have multiple modes (simple vs advanced)
- Clarity of progress indicator is good
- Discussion around the need to understand TDR as in some cases separate from other process (paper-based and also further along the digital pipeline) and therefore we can be more specific about what we ask of users (correct me if I’m wrong about this one). 
- A UI for this type of complex task will most likely require some learning from the user. 
- The UX complexity reflects the complexity in the task but we still need to distill down what is included in this prototype to something more feasible for beta release. 
- Can we potentially workshop these low-fidelity prototypes (or a simplified version of them) with users?
- Can we have 1 route instead of 2? Ony have the ‘Add to individual files’ route which takes you [here](https://www.figma.com/proto/T8rF9QRkiAqBrTVnv46U03/Multiple-File-Metadata---Lo-fi-Wireframe?page-id=3489%3A6008&node-id=3491%3A8184&viewport=428%2C347%2C0.12&scaling=min-zoom&starting-point-node-id=3489%3A6029)? This removes the benefit of entering 1 piece of metadata into many files at once. Could we therefore have something on [that page](https://www.figma.com/proto/T8rF9QRkiAqBrTVnv46U03/Multiple-File-Metadata---Lo-fi-Wireframe?page-id=3489%3A6008&node-id=3491%3A8184&viewport=428%2C347%2C0.12&scaling=min-zoom&starting-point-node-id=3489%3A6029) which fills all ‘cells’ with a choosen piece of data.


## Summary

- The design’s new flows and UX patterns might create too much cognitive overhead for the user.
- A balance needs to be struck between giving user high degree of control, which requires some cognitive overhead and learning the UI, and guiding/constraining them through a simplified but potentially more time-consuming UX. 
- Do we replace the individual file editing route or create a UX branch for multiple file edit?
- The demo included a lot of edge cases to demonstrate the most complex routes/features. There may have been some merit to showing a simple example first. 
