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

I tried making use of the delete keyword to actually delete certain columns out of the data sets. However at this point it was only deleting one of the columns, instead of all of them.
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
      };	


    });	
 });
}
      
```

So I went to sleep and thought about what I could do different tomorrow.
I decided to loop over each entry and check if the entry doesn't contain one of the allowedColumns. Once it has checked that there isn't an allowed column with such a name, it'll delete it.

Delete doesn't delete the entry itself, just the value. So I also had to make a filter function that filters out all the empty values, and creates the needed structure.

```jsx
const mapDataSets = (endPoints) => {

  // Loop through the available data sets
  return endPoints.map(endPoint => {

    // Loop through each entry of the data set
    return endPoint.map(entry => {

        // Loop over each object from an endPoint
        let newEntry = Object.entries(entry).map(column => {

          // Check if the key doesn't match one of the allowed columns
          if(!allowedColumns.includes(column[0])) {

            delete column[0];
            delete column[1];

          } else {

            return column;

          }

        });

        // Return all entries that are not undefined
        return newEntry.filter(entry => entry !== undefined);


    });

  });

};
```