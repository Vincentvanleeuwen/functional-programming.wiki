I have two data sets. The goal is to map specific columns from each of these data sets.
I started by creating an array with all the allowed columns that need to be extracted.
```jsx
// Filter all data sets by these columns
const allowedColumns = ['areaid', 'chargingpointcapacity', 'areageometryastext'];
```

Next up I tried to map through each data set, and try to return only the allowed columns.
```jsx
const allEndpoints = endPoints.map(endPoint => {
    return endPoint.reduce((acc, curr) => {
      console.log( curr);
      acc[curr.allowedColumns[0]]= curr;
      return acc;
    }, {});
    endPoint.forEach(entry => {
      allowedColumns.forEach(column => {
        // console.log(column);
        // console.log(entry);
        console.log(entry[column]);
      });
    });
    allowedColumns.forEach(column => endPoint.column);
  });
```

```jsx
const mapDataSets = (endPoints) => {

  const mappedData = endPoints.map(endPoint => {

    // Loop through each entry of the data set
    endPoint.forEach(entry => {	    endPoint.forEach(entry => {

      for(const [key, value] of Object.entries(entry)) {

        console.log('BeforeDelete====', Object.entries(entry));
        if(allowedColumns.includes(key)) {
           return entry[key];
        } else {
          delete entry[key];
          delete entry[value];
          console.log('afterDelete=====', Object.entries(entry));
        }
      });	


    });	
 });
}
      

```