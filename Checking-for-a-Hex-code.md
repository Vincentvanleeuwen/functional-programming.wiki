At this moment, I'm checking if something is a hexcode by looking if the string length is 6, and starts with a #. In the case of I.E. "Violet" it would result in an error. Jonah advised me to try and use parseInt to figure out wether something is a hexcode or not. 
```jsx
     console.log(color, parseInt(color, 16));
     let checkColor = parseInt(color, 16);

     if (checkColor.length < 6 && !color.startsWith('#')) {
       incorrectData.push(color);
       return;
     }
```

The way I'm using parseInt is incorrectly, so I went on and looked for another method to use for checking a hex code.
I've found that you can use just regex to figure out if something is a hex code.
It even provides options for 3 letter hex codes.

```jsx
// source: https://stackoverflow.com/questions/8027423/how-to-check-if-a-string-is-a-valid-hex-color-representation/8027444
    if(!color.startsWith('#') && color.match(/^([0-9A-F]{3}){1,2}$/i)) {

      color = '#' + color; // Add Hashtag before each Hexcolor.
    }
```