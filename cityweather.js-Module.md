[Abdulla J.](https://github.com/SweepCodes)

Started with an async fetch function called weatherFetch(country ) to send a get request to the api. The country parameter gets its argument value from the search bar Input inside the form in main.js and replaces the query section of my URL with the help of a template literal. I later then declare my response variable as ”response” and give it the keyword “await”  which means do execute the code until step before is done then I Fetch(url). Here i do an if statement for handling my errors by saying if the response.ok is true which means that i have a response so if that's true then declare my data variable also with the keyword “await” then execute the  json() method on the response.

Which makes the response I get from fetching into a javascript object to later use in my next function. The next function is called displayData(fetchdata) and it does exactly that. it takes in the data made as JS object and displays it in the manner i tell it to.

In this case i only want 3 main things from my javascript object which is: 

- City.name
- City.temperature 
- Weather icon(based on the state of the weather in the city fetched)

And if i get a response without any data i put an else if statement in my weatherFetch which basically says if the response status is equal to “404” which the status code for error or data not found then throw an error that i named ’not found’ because in the case that we get 404
it's an input error where the user typed in a city name that does not exist but sometimes the API server can stop working which also results in an error where we don't even get a response back when we fetch and for that i throw the word ‘error’.

Which brings me to the last function i made which is errorHandler(error). It gets its argument value from my throws in my weatherFetch() and inside declare the variable “message” without giving it any value as a placeholder then i have an if statement that says if my error is equal to the first throw which is “not found” then make the message variable value to that in this case its “city not found” or if the second throw is thrown then display the message “something went wrong…try again later” which refers to that the user cannot do anything about this error because it has to do with api not working or a network error. Also I made an html element  for the error message to display it and inside the function for my error message i used queryselector to get it and made its innerText to whatever the error message is at the time.
