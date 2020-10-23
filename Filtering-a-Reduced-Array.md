I wanted to filter the reduced list of colors and their occurrences to only show colors that have been picked more than once.

```jsx
  //Checks how many times a colorcode exists.
  let occurrances = correctData.reduce((acc, cur) => {
    acc[cur] ? acc[cur]++ : acc[cur] = 1;
    return acc;
  }, []);

```

Here we can see the reduced array will show as key-value-pairs 
['#000000': 1, '#111111': 2 ...]
 
I began trying to filter this array with the following code.

```jsx
 occurrances.filter(color => {
     return Object.values(color) !== 1;
 });

```
I thought that by returning each array item, I could return just the object values, and check if the value is higher than 1 or not.
Sadly I was mistaken and the filter did not do a single thing.

I asked Jonah how he would tackle this problem. He advised me to make use of Tuples.
I first had to change the data structure of the occurrences. The goal was to get the data like this:
[ ['#000000', 1], ['#111111, 2] ... ]

```jsx
 let occurrences = correctData.reduce((acc, cur) => {

    // Tuple for finding the index of a certain color
    let i = acc.findIndex(([color]) => color === cur);

    // If index exists, add an occurrence in an array for each hexcode
    // [color, occurrence]
    i > 0 ? acc[i][1]++ : acc.push([cur, 1]);

    return acc;

  }, []);
```

Now that we've succeeded in getting the data to show correctly we can focus on the filter that filters colors with less than 2 occurrences.

I firstly went right on the occurances array to filter it.
```jsx
  // _ stands for the unused variable color
  occurrences.filter(([_, amount]) => amount !== 1);
  console.log('Only more than one occurrences', occurences);
```

After struggling why this wasn't working I realized that filter always creates a new array, therefore the old array will never be changed. I fixed this by putting the filter into a variable like this:

```jsx
  // _ stands for the unused variable color
  let filteredOccurences = occurrences.filter(([_, amount]) => amount !== 1);
  console.log('Only more than one occurrences', filteredOccurences);

```