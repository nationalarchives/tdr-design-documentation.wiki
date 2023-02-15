## User insights from UR in Sprint 76

### AM5.2.1.1 - Date of the Record

Feedback on these designs from [[Sep-Nov 2022|Dates: Designs for 'Closure start date' and 'Date of the record' (Sep Nov 2022)]].

| ![Screenshot 2023-02-10 at 13 38 02](https://user-images.githubusercontent.com/500616/218108259-f65a94d6-7cd3-44e4-990e-a99c100fe9d5.png)|
| - |

**Date of the record**
- > User didn’t notice the LDM modified was incorrect and a creation date needed to be entered. It was clear to user she could enter this date in the boxes below ‘there are here for you to amend’
- > user wonders if he needs to enter the date of creation, would enter it in start date of range
- > 'overall if I was doing this on my own I would not know how to populate it. Need more explanation of what that bit is asking you for. Am not sure what it wants from me. So start date range is optional? Would be useful to know which bit is optional then. So I know I can ignore that bit.'

**LDM**
- > Users guesses that the date has been captured by the system – would like to know it does this.
- > 'what is this date here? Where is it pulled from? Why is it already pre populated? I would expect a subheading LDM'. User would like to know where this date is coming from.

**Start of date range**
- > ‘I don’t know where I would get that one’ – would need explaining that people don’t need to enter something that is unnecessary, user suggests to enter in brackets ‘not all files will require this field’. Another box popping up when the rest is populated? If you do this process on a regular basis you would know that'
- > ‘that would be the creation date’. User understands if the LDM is incorrect she would enter the creation date in the correct field. ‘If there is no date range I would leave start date range empty’.

### AM5.1.1.1 - Closure start date

When the prototype was tested, the instructions on screen for the field closure start date were ‘This is the date the file became closed’
The user insights were the following:
- > User assumes closure start date and FOI decision asserted are the same – don’t see anything in instructions (it has the date of the record, the user didn’t pick it up)
- > Closure start date: user not sure what date to enter - ‘tempted to say it is the date the file is created’.
- > was it when the record was created? User read the prompt and asked if it is  the date the AC met. It wasn’t obvious to the user what to enter. When does the closure start? Is it from LDM or created date? User would like some guidance

At the minute in the prototype, we changed to ‘The date of the last meaningful change to this record’. This needs rewording. It is the Last date modified unless this one isn’t correct then it is the date of creation.

**From Rachael**

> Date of creation - If I understand it we are using ‘Date of creation’ if date last modified isn’t correct - this isn’t quite right. It is more ‘date of last change to the record/when the record was last changed as part of business use (though better wording of course). I think calling it ‘date of creation’ is confusing, as you could have a meaningful date last modified, and a ‘date created’ (and if you provided both, this would be a date range).

> Closure start date - the user insights make sense - ‘date the file became closed’ is not useful - it doesn’t get across that the closure period is applied from the date of the record (not the date of the closure application/approval/transfer), so closure start date needs to be the date of the record. If they have a ‘good’ date last modified, then the closure start date should be the same as the date last modified. If they’ve provided a more accurate date of the record, then the closure start date should match this instead. 


## New Requirements
- [TDR-2869 - Descriptive metadata main form (AM5.2.1.1) - Date of the record  (UT Sprint 76)](https://national-archives.atlassian.net/browse/TDR-2869)
- [TDR-2867 - Closure metadata main form (AM5.1.1.1) - Closure start date (UT Sprint 76)](https://national-archives.atlassian.net/browse/TDR-2867)
- [TDR-2900 - Closure & Descriptive Main forms (AM5.1.1.1/AM5.2.1.1) - Closure start date & Date of the Record - Public Beta MVP](https://national-archives.atlassian.net/browse/TDR-2900)
