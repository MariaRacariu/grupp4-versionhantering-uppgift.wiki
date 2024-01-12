[Maria R.](https://github.com/MariaRacariu)


1. First I add an eventListener on the search button which will run the main getCityName() function.

2. In the function getCityName() I firstly clear the container which holds all the results before I attempt a fetch.

3. I store the search button value which will be used to fetch the countries latitude and longitude which will be used by the getCityInfo() function.

4. One of the first input checks is when the user does not input a city name in the search input field, if the input value is empty a error message will pop up “Please input a city”

5. I use a try catch statement which fetches the city latitude and longitude by using its name.  The statement checks if the response is ok, if not it runs the catch error which will inform the user that this is currently unavailable. If the response is ok I have a second if statement which checks if the city that the user has input exists. If the array is empty the user will be met with an error message which informs the user that the city does not exist. If the array comes back with results the function getCityInfo will be run with the response data.

6. The getCityInfo() function will mainly fetch the city information using the latitude and longitude from the getCityName() function. The function creates a HTML div element which will wrap around every result. A HTML h3 element which will display the item.name value from the getCityName() function. A HTML p element which will display the country (abbreviation form) name from the getCityName() function, this was done because there are many city names in different countries with similar names this way the user can distinguish between them. This will happen for each item in the array called data.

7. After the general information about the city has been displayed I have another try catch statement which will use the latitude and longitude from the getCityName() function and perform another fetch which will return the city pollution rank (1 to 5, 1 being very good air quality and 5 being very polluted air quality). If the response is ok I run another for loop which will create a HTML h2 element and be assigned the city pollution rank. I also created an if statement which will check which number the rank is and depending on that it will create and display different values in a HTML p tag. Lastly there is a catch error if values are wrong/undefined this will only be displayed in the console and not to the user.
