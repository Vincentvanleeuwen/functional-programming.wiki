I wanted to create a function that loads in every endpoint in an array. I thought I could fix this by creating an object response, and using fetch to asynchronously get each endpoint.
![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a94ff392-f3df-405e-a76e-29052413d103/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a94ff392-f3df-405e-a76e-29052413d103/Untitled.png)

When I tried this, it showed me that the request was fulfilled, but I never got an array with both the endpoints.
So I decided to ask Jonah what I've done wrong. He Told me that I could best use Promise.All in this case. By using Promise.All I can first fetch the data via a map() function. Promise.All changes each endpoint into a promise. This means I can change the data to JSON once I have received the results in the function 'fetchAllData', and now I can successfully restructure both data sets, and merge them. 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4e8d730d-fedc-40d4-a938-f630c006ac17/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4e8d730d-fedc-40d4-a938-f630c006ac17/Untitled.png)

