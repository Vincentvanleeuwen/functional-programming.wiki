## 21/10/2020

Today I cleaned an extra row of Data. Yesterday I had cleaned the eye color column, and today I added the favorite color to the list. I also implemented two buttons that you can use to change the column (eye color or favorite color). It then shows all the colors found in the column.
 
I've also watched Fun Fun Functions about Reduce and Currying.

While cleaning my GitHub directory I came across a bug. I couldn't delete two folders because of Windows permissions. After looking for a solution together with Robert Spier for 30 minutes, we had fixed the solution without knowing what really fixed it.

Tomorrow I want to look if I could clean up my code. I also want to use the reduce function in my own code, because I'm not too familiar with it yet.

### Feedback 
Gijs said it would be fun if I made use of :target in CSS to switch between the two data columns. He also added I shouldn't spend too long on it since it's not focused on JavaScript, but if it doesn't take long it's nice to have!



## 22/10/2020

Today I've tried implementing the reduce function. 
First I created a function that counts how many times a color occurs per data column.  
When I felt a little more comfortable with reduce I decided to change the structure of the .json file from instead being an array item per person with all the questions and answers, into array items per question with all the people their answers in the column.


```jsx
  let keys = Object.keys(json[0]); // Get all questions

  let newData = json.reduce((acc, cur) => {
    
    // For each question, create a question if it doesn't exist and push the answers
    keys.map(keys => {

      if(!acc[keys]) { acc[keys] = []}
      acc[keys].push(cur[keys]);

    });

    return acc;

  }, []);
```
Lastly I've worked on making a wiki page about reduce.

Tomorrow I will be focusing on my Wiki and Readme page, so I can ask feedback about this in the afternoon.