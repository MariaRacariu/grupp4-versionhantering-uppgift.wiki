[Abdulla J.](https://github.com/SweepCodes)

I started with getting the html element “Search form” with the document.querySelector() object method. And then added an eventListener() to it of type “Submit” along with a searchHandler function that I created in Main.js.

searchhandler Function takes the event as parameter to later use for event.Preventdefault() to prevent the default behavior of the submit event.
inside the search handler i get the html element #searchInput with document.querySelector() and declare it as a variable for later use inside my fetchWeather() function.

fetchWeather(searchInput) is an async await function that takes 1 argument which is the user input, the then(displayData) function takes in an argument that is the data fetched and pass it as and argument for my displayData function because its a higher order function and waits for the call back from fetchWeather() and if anything is wrong with weatherFetch() like for example errors or no response it jumps to the catch function which takes is my displayErrorMsg() function as argument.

displayErrorMsg(error) is a function that gets its argument value if errors occurred and displays them accordingly. 
At the end I put the searchForm.reset() to reset the form to its default state after every search.
