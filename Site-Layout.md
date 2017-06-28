## Site Layout

Index Page: Describes app, link to github's oauth authorization page.  
Auth Page: Saves user token, sets up PHP session with user  
Query Page: Takes user input, passes to result page  
Result Page: Performs query based on user's token, displays results  

We could also combine the Query/Result pages (e.g. by checking if the POST header has data - if so, run query) so the user doesn't have to click back to run a new query.

### AJAX

I think it would be neat to eventually set it up for AJAX (site layout would be mostly the same, we'd probably still use sessions [and have the AJAX pass a session token back with the new query or whatever] and the Query page would be JS). I think the PHP would simply perform the query and hand the JSON object from github to the client. This would make the "load more" feature much easier, as the client would handle the sorting & calculations - otherwise, to "load more", the client would have to send it's current data set back to the server so the server can sort all of them. (Load more will still have to tell it what `cursor` to start the query at). 

Oh, oh, we could even do the query client side! That's a little ways off...