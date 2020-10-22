## What the Reduce?!

Reduce is a multi tool that you can use on an Array when filter or map doesn't work. You can basically customize reduce into anything you want. It does not modify the original array.

```jsx
array.reduce(reducer, initialValue)
```

**reducer** - is the function that runs for each array item.

**initialValue -** is the starting value.

```jsx
const array = [20, 50, 80, 110]
```

                      sum = 0                                               Always needs an object (or number)!

                       v                                                                      v

```jsx
array.reduce((sum, arrayItem) ⇒ sum + arrayItem.amount, 0)

// sum = 260
```

This function will count each arrayItem.amount and summarize it into the sum variable.

A more advanced way of typing a reduce function is made the following way.

```jsx
array.reduce((acc, cur) ⇒ acc + cur)
```

Notice how much smaller this is?

You can use these kind of variables in a reduce function:

**Accumulator** - Stores the newest value that is returned

**Current** - The current array item

**Index** - The index of the current array item

**Source** - The original Array, this one is usually not used, since reduce makes a copy of the original array already.

Besides counting numbers, reduce can also check the occurrences of a specific number.

```jsx
numberArray.reduce((acc, cur) ⇒ {
	acc[cur] ? acc[cur]++ : acc[cur] = 1;
	return acc;
}, {})
```

```jsx
**acc[cur] ? acc[cur]++ : acc[cur] = 1**
```

Is actually just 

```jsx
if (acc[cur]) {
	acc[cur]++
} else {
	acc[cur] = 1
}
```

[  ] stands for the key. It checks if the accumulator already contains a certain number. When it knows the number already it adds one to that specific number, else it creates a new number wit h1 as a value.

You can also read the array from right to left instead of left to right by using .reduceRight()

Higher Order Function

You can also give a variable to the reducer. For example:

```jsx
const reduceEven = (acc, cur) ⇒ {
	if (curr % 2 === 0) acc.push(cur) // Push number to acc if it's even
	return acc
}
const reduceOdd = (acc, cur) => {
	if (curr % 2 !== 0) acc.push({ cur})
	return acc
}

numberArray.reduce(reduceEven, [])
numberArray.reduce(reduceOdd, [])
```