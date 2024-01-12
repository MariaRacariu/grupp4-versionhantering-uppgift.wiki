[Maria R.] (https://github.com/MariaRacariu)

(This is an old function I created for fun and we implemented it. I made it specifically to be easily implemented if needed in any of my future projects. The code is not the best )

1. Firstly I add an event listener on the dark theme button, fetch the style link in the head and the switch theme button again.

2. Then I have a if function which checks if there is any local stored value on the user’s browser. If there is, it will run a specific function. By default the light theme will be assigned. This function is mostly to check if the user has been to the website before and prefers dark theme. 

3. I have 2 functions which run when called by the toggleTheme() function. They mostly apply the changes depending on which theme is selected. The functions will change the href attribute in the style link so it uses different files depending on the theme selected by the user. The functions will also change the inner HTML of the change theme button and its class.

4. When the user clicks the theme button the function toggleTheme() will run. This function will check which theme is active and change to the opposite and again by default it will be the light theme.  Lastly it runs a function called adjustingImg() which will be documented by my classmate Luna.

I believe that this solution is alright for this short project but the code can 100% be improved more with the new knowledge I have.