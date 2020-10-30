I wanted to create a function that loads in every endpoint in an array. I thought I could fix this by creating an object response, and using fetch to asynchronously get each endpoint.
```jsx
const endPoints = ['https://opendata.rdw.nl/resource/b3us-f26s.json',
                   'https://opendata.rdw.nl/resource/nsk3-v9n7.json'];

// Filter all data sets by these columns
const allowedColumns = ['areaid', 'chargingpointcapacity', 'areageometryastext'];

// Fetch the database URL
const fetchData = async (endPoints) => {

  const response = {
    'chargingPoints': await fetch(endPoints[0]),
    'geoLocation': await fetch(endPoints[1])
  };

  console.log(response);

  return await response.json();
};

fetchData(endPoints)
.then(result => {
  console.log(result);

  const mappedDataSet = mapDataSets(result);
  console.log(mappedDataSet);

}).then(result => {

  console.log(result);

});
```

When I tried this, it showed me that the request was fulfilled, but I never got an array with both the endpoints.
So I decided to ask Jonah what I've done wrong. He Told me that I could best use Promise.All in this case. By using Promise.All I can first fetch the data via a map() function. Promise.All changes each endpoint into a promise. This means I can change the data to JSON once I have received the results in the function 'fetchAllData', and now I can successfully restructure both data sets, and merge them. 

```jsx
const fetchAllData = async (endPoints) => {

  const allEndpoints = endPoints.map(endPoint => fetch(endPoint));
  return Promise.all(allEndpoints);

};


fetchAllData(endPoints)
.then(result => {

  // Loop through endPoints, convert them to JSON
  let dataSetsToJson = result.map(dataSet => dataSet.json());
  return Promise.all(dataSetsToJson).then(result => result);

})
```

