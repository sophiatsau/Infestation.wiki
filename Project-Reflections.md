##  - Struggles: 
   1. formatting dates for the startDate search query. The startDate query parameters were varied in format, thus I needed to use:
     * isNaN(new Date(startDate).getTime()) to differentiate between valid and invalid dates
     * new Date(`${startDate.slice(0,10)} 23:59:59`),
      new Date(`${startDate.slice(0,10)} 00:00:00`) as the max and min of dates to return
   2. formatting error codes to be exactly as instructions specify in production. I used a chain of conditionals based on error codes to handle how the errors are sent in the response body.
   3. testing endpoints with appropriate thoroughness
     * it was difficult to thoroughly test each endpoint after updating code. I found it easy to forget about edge cases that would be necessary to consider in real life apps. I learned that Postman could be used to create endpoints with variables for straightforward and thorough testing.

##  - Proud of:
   1. learning how to use express-validator for body validation middleware through documentation
   2. learning how to pass authorization functions as middleware to other endpoints
   3. DRYing up code by attaching query results to middleware such that the query does not need to be made twice
   4. learning how to reset databases on Render
   5. I didn't think I could make so many endpoints work so cleanly in one week, and I am proud of my work ethic and persistence during this project.

##  - Could improve:
   1. spend more time refactoring the code. I think my code is still quite lengthy, and I did not have time to DRY up helper functions that were re-used
   2. follow SRP better - many of my blocks of code had multiple different functions. I could split those up into helper functions.

##  - As a solo programmer:
   1. I find myself caught up in the details of how the response body should be formatted, especially when the documents are unclear. It is way more work to refactor the code after learning my interpretation of the documentation is wrong, so asking questions is very worth my time.
   2. When I find myself frustrated or out of ideas, it is helpful to take a break, socialize a bit, move onto something else, and come back later.

##  - Future goals:
   1. I look forward to learning how to use React and Redux to complete the front end of the project
   2. I am interested in learning more about how developers decide what libraries to make, what functionality to focus on, and how these tools are organized inside of node_modules.

I learned that backend development is fun, but could also become repetitive. Unclear instructions can turn organizing my code and structuring simple responses into a very stressful and complicated task, and I greatly appreciate my instructors' communication to clarify these instructions. Overall, I am happy with my progress and independence during this coding project. I think without an instructor, I would be able to set my own endpoint goals, learn how to use Postman to create testing endpoints, and publish a similar project on Render.