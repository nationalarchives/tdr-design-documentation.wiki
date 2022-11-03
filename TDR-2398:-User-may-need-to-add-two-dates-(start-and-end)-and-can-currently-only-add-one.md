# Proposed Design

In this proposed design we are using conditional radio buttons to reveal 1 of 2 different options - either a single date or a date range.
 
![Screenshot 2022-11-03 at 14 49 15](https://user-images.githubusercontent.com/500616/199753681-552c4587-c531-47e4-9cd2-75bb01d308bf.png)

# UX Research

I was encouraged to try this design after finding [some discussions](https://accessibility.blog.gov.uk/2021/09/21/an-update-on-the-accessibility-of-conditionally-revealed-questions/) on the Gov.uk Accessibility Blog about concerns raised by GDS team with the Aria working group about the pattern of conditionally revealing related form elements. The article concludes that the pattern is still accessible but depends on implementation. The revealed content should be kept simple, usually only 1 additional form field. This is shown in the examples for [radios](https://design-system.service.gov.uk/components/radios/#conditionally-revealing-a-related-question) and [checkboxes](https://design-system.service.gov.uk/components/checkboxes/#conditionally-revealing-a-related-question) on the GDS Design System docs.

## Concerns
In this design there can be two _sets_ of date inputs revealed. If the user chooses option two there are therefore 6 additional fields. This might cause some issues with screen readers. If we decide to continue with this design we will need to do some thorough accessibility testing.

### Nested Fieldset issue

There is a [specific comment](https://github.com/alphagov/govuk-design-system-backlog/issues/59#issuecomment-905470337) in the discussion about conditional reveals using radio buttons that mentions an issue with nested fieldsets.
> When I selected the ‘Yes’ radio button further content appeared on the page. The additional content was situated inside of a fieldset and legend. This fieldset and legend was contained within an overall fieldset and legend. This was initially confusing as it was not clear where the overall fieldset and legend began and ended. 

Suggested solution:
> It is recommended to not nest fieldsets as this makes it difficult for screen reader users to determine where each set of grouped content starts and ends. 

## Links and Resources

- [Checkboxes – GOV.UK Design System](https://design-system.service.gov.uk/components/checkboxes/#conditionally-revealing-a-related-question)
- [Radios – GOV.UK Design System](https://design-system.service.gov.uk/components/radios/#conditionally-revealing-a-related-question)
- [An update on the accessibility of conditionally revealed questions - Accessibility in government](https://accessibility.blog.gov.uk/2021/09/21/an-update-on-the-accessibility-of-conditionally-revealed-questions/)
- [Radios · Issue #59 · alphagov/govuk-design-system-backlog · GitHub](https://github.com/alphagov/govuk-design-system-backlog/issues/59)
