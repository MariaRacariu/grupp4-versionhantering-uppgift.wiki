[Luna B.](https://github.com/lunayr)

The logo and icons in the footer were dark and they were SVG files. And I was not able to change their colors in CSS, therefore I had to add a function to Maria’s function to style the icons and logo/change with another SVG file. Therefore I made a function called adjustingImg() and added that function inside of toggleTheme().

I took the IDs of each SVG file I wanted to change to another SVG file with a different color. I used their src attribute to change/swap the images.
So if the theme is stored as “light-style”, the src attribute of the pictures is going to be black. And if the theme is stored as “dark-style”, the src attributes of each picture is going to be white.
