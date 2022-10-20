Before implementation there was a decision between 3 different options.

1. [alphagov/accessible-autocomplete](https://github.com/alphagov/accessible-autocomplete)
2. [mynamesleon/aria-autocomplete](https://github.com/mynamesleon/aria-autocomplete)
3. Bespoke component made for NewsFinder. Explained in [this article](https://accessibility.blog.gov.uk/2019/04/08/accessibility-lessons-dealing-with-a-large-amount-of-form-inputs/).

Went with option number 2 because it was clear how to implement and customise. Number 3 is something implemented currently on gov.uk, which makes it a very safe option, but it has more features than we need and isn't designed as a component therefore more time to implement. If dev team wants to explore that route I'm happy to support but for now the Aria-Autocomplete (option 2 is in the prototype).

More details on research here: [[UX Research: Autocomplete select for multiple files]]
 