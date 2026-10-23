# What's This
A quick note for self (and interviewers, if so inclined!) for initial thoughts after the call.

## Replacement Search vs Search
In the moment while we were talking on the call, this didn't really click. I didn't really get how providing the constraints/attributes of a part that a user wanted to replace was different from filtering by the provided constraints. What I've landed on post-call is they want the endpoint to have the following constraints:
* `mpn` -- this is the part they're trying to replace, _not a field to filter by_
* `roh_compliance`, `max_operating_temp`, etc. would be provided as overrides for the values from the part they're trying to replace.

If this understanding is correct, the flow would be something like:
POST with full body -> query DB for this attributes matching this product's stored attributes, overriding with whatever attributes are provided in the request

Really wish I was able to grasp that difference in the call... 😓 

## Overall Thoughts
Both interviewers were awesome! Seems like my initial table solution for the frontend solution wasn't really what they were expecting/looking for though. (Makes sense, since it was a form based scope in the README.) I wish we had decided to go back and forth on the frontend a bit more since we spent most of the time talking about the backend. I think the replacement search/search thing might have clicked if so? 🤷🏽‍♂️

Loved hearing how they work with AI! Seems like a scalable solution that allows for team agreement/alignment instead of an "everyone for themselves" approach.