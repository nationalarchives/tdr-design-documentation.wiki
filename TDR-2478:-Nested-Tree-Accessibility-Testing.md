Concerns were raised on the X-Gov Slack about the [ARIA Tree View Pattern](https://www.w3.org/WAI/ARIA/apg/example-index/treeview/treeview-1/treeview-1b.html), which our implementation is based on. 

# Accessibility testing guidance

This encouraged me to do some testing with screen readers based on the guidance in the Government Service Manual article: 
- **[Testing with Assisstive Technology](https://www.gov.uk/service-manual/technology/testing-with-assistive-technologies).**

Here is a quote from the article above:
> To meet the Service Standard, your service must work with at least the following combinations of assistive technologies and browsers before it goes into public beta.

And these are the assisstive technologies you are encouraged to test with:
![Meeting the service standards](https://user-images.githubusercontent.com/500616/196988994-27251a18-ad4c-494e-996d-c17a9f75066d.png)

# Initial Testing results

- JAWS and NVDA on Windows didn't work at all well. They keyboard controls didn't function correctly and the announcements were either too verbose or not helpful. 
- I found that JAWS and NVDA do perform quite well with the [ARIA Tree View Pattern](https://www.w3.org/WAI/ARIA/apg/example-index/treeview/treeview-1/treeview-1b.html) example therefore it is something wrong with our implementation of the ARIA pattern
- Removing the `<input type="checkbox">` elements from our tree made our implementation peform much better in those screen readers tested.  

# Actions

- Removing the html `<input>`s from our rendered page will mean that the JS disabled experience will not function
- So we are swapping the `<input>`s for `<span>`s when the JS loads therefore not confusing the screenreaders

# Testing results with modified JS

## JAWS on Windows
![Watch video](https://user-images.githubusercontent.com/500616/196992065-41e67708-1219-496d-bdad-82b10cbd1ce0.mov)

## NVDA on Windows
![Watch video](https://user-images.githubusercontent.com/500616/196993221-2a9f2aad-9d6e-4326-a72f-a7b2e6c2bba3.mov)


# Comments

There are still some problems with the screenreaders, which can be worked on over time but this is an improvement. 

