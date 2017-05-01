Notes on Edsby's Design

Now, I'm not going to smear a product without backing my claims up, somewhat, so here are a few examples of Edsby's questionable design choices (I'm sure there's more that I either haven't yet come across or can't remember at the moment, but these are a few of the most illuminating examples):

- In EVERY API call, Edsby returns a wealth of data in their JSON response, including:

  - Possibly/maybe the data you actually _asked_ for (Edsby's backend is kind-of sort-of stateful, occasionally),

  - The above changes depending on cookies and headers,

  - The above also changes depending on what order you hit API endpoints in:
    - Edsby has a tendency to return data in different schemas and formats depending on the order in which you call endpoints.
    - If you don't do the above correctly, the API either:
       - returns nothing, 
       - returns data you didn't ask for,
       - returns one of several nonsensical errors, 
       - returns nearly unparseable garbage:
         - For example, see how [getClassAssignmentList](https://github.com/ctrezevant/PyEdsby/blob/master/edsby.py#L267) has to attempt to handle every different possible case for what Edsby might respond with. CoreFour have done a sensible thing and split closely related data up into two API calls which return different data types depending on what you call first and what parameters you pass. For example:
           - In retrieving assignment data from the API, you actually have to hit two different API endpoints to get all of the scoring information you need. 

            - The first of these returns only the score you received on the assignment, and nothing more. The index of the element is a sub property of the main index of the corresponding element in the second API call's response. The actual score returned is one of the following:
            - The score itself, as an integer number that is the property of `score`,
            - A letter grade (A-F),
            - The score itself, as an integer number that is the property of `score`, except that it's a string that you have to parse into a dict,
            - The score itself, as an integer number that is the property of a second property inside of the `score` property,
            - Or just no score at all (my favorite).

         - The second endpoint returns an object containing assignment metadata where each property is a second type of ID. You have to walk the object and cross reference the IDs from the first API response with properties in the second to determine what matches up with what. Not everything matches up with everything else, and not all data is present for all entries. Finding weighting data (max points possible) is much the same as finding the score data, above. 

      -  The `login` method is another example of Edsby's weird statefulness.

  - Additionally, data included in Edsby's responses sometimes depend on the HTTP headers and referer. For example, the `Bootstrap` endpoint includes overall averages for every class when on mobile, but omits this data when using the desktop client/endpoint. 

  - CoreFour has also done developers the good service of including something that kind of almost sort of looks like the schema for the data they're returning in the response for each API call,

  - In addition to that, they also return a bunch of application state information that you absolutely didn't ask for (turning what should be a 100-200 line JSON response object into many hundreds of lines),

  - In addition to the above, Edsby likes to include lots of raw markup, CSS, and JavaScript (which they just `eval()`) in every single response, because...

  - ... Rather than doing the sensible thing and use something like React or Angular, CoreFour has instead opted to roll their own framework for abstracting/manipulating the DOM. It works perfectly and [generates beautiful markup](https://www.ctis.me/projects/PyEdsby/edsbyMarkup.png).


