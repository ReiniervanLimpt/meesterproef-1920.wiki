## Data management

Because we only use the API and did not connect a database i faked the database functionality on the goals page, this happens withing the dataManager module.

🌟 The dataManager module allows users to modify data on the server, the data that is generated through the forms maintains the same structure as the data which is received from the api

The data manager starts working when the goals page is requested.

```javascript
function goals(req, res) {

  dataManager(req.body).then(function(result) {
    const goalsToCheck = result.setGoals
    goalsToCheck.forEach(element => element.daysToExpiry = dateChecker(element.expiry_date));
    res.render('goals.hbs', {
      setGoals: result.setGoals,
      completedGoals: result.completedGoals,
      goals: true
    });
  });
}
```

### in the module

```javascript
let userGoalsData = {
  setGoals: [],
  completedGoals: []
};
let persistedData = false;
let fakeId = 29;
let userGoals = ''
```

> In these variables data is stored on the server, the data thats fetched from the API is stored in userGoalsData which has the same data structure as the data received from the API but its split up into `setGoals []` and `completedGoals []`

```javascipt
  if (persistedData == false && req == undefined) {
    try {
      const baseURL = 'https://lyvup.com/api/';
      const query = `getUserGoals/2/?token=${process.env.TOKEN}&lang=dutch`;
      const goalsURL = baseURL.concat(query);

      // Get user goals
      userGoals = await Fetcher.get(goalsURL);
      userGoals = userGoals.getUserGoals.data;

      // Retrieves the description from an array within the object
      userGoals.forEach(element => element.description = element.skills[0].description);

      // Some data from the api did not translate to dutch
      userGoals.map((curr) => {
        console.log(curr.goal_type)
        if (curr.goal_type === "Improve") {
          curr.goal_type = "Ontwikkelen"
        } else if (curr.goal_type === "Apply") {
          curr.goal_type = "Toepassen"
        } else {
          curr.goal_type = "Toepassen / Ontwikkelen"
        }
      })
      userGoals.forEach(element => userGoalsData.setGoals.push(element))

      persistedData = true
      return userGoalsData

    }
```

> The first part of the module checks if there is data on the server, if that isnt the case it stores it on the server and sets persistedData to true, letting the module know there is data present the next time the page is requested.


***


```javascipt
else if (req != undefined && req.editId === undefined && req.completeId === undefined && req.deleteId === undefined) {
    console.log("nieuwe data wordt toegevoegd...")
    const newData = {};
    newData.id = fakeId.toString();
    newData.title = req.competentie;
    newData.goal_type = req.doel;
    newData.expiry_date = req.deadline;
    newData.description = req.toelichting;
    userGoalsData.setGoals.unshift(newData);
    fakeId++;
    return userGoalsData

    // if there is data received from a delete form using a POST but it does not contain an editId
  }
```

> Because there are multiple forms which all serve a different purpose; manipulating, deleting and creating data i gave them an Id for the dataManager to check which of the three manipulations is required.


***
### Completing a goal, moving and deleting data

```javascript
lse if (req != undefined && req.editId === undefined && req.deleteId === undefined) {
    const completedGoal = userGoalsData.setGoals.filter(function(selected) {
      return selected.id === req.completeId
    })

    // puts the deleted data into userGoalsData.completedGoals and sets their completion values
    completedGoal[0].complete_date = req.completionDate
    completedGoal[0].complete_percentage = req.completionRate
    completedGoal[0].complete_comment = req.completionText
    userGoalsData.setGoals.splice(userGoalsData.setGoals.findIndex(item => item.id === req.completeId), 1)
    userGoalsData.completedGoals.unshift(completedGoal[0])

    return userGoalsData
    // if there is data received from an edit form using a POST method and the data has an id
  }
```


***
### Modifying data

```javascript
else if (req != undefined && req.deleteId === undefined) {
    userGoalsData.setGoals.map((curr) => {
      if (curr.id == req.editId) {
        if (curr.title != req.competentie) {
          curr.title = req.competentie
        }
        if (curr.goal_type != req.doel) {
          curr.goal_type = req.doel
        }
        if (curr.description != req.toelichting && req.toelichting != "") {
          curr.description = req.toelichting
        }
        curr.expiry_date = req.deadline
      }
    })
    return userGoalsData;
  }
```

***
### removing data

```javascript
else if (req != undefined) {
    userGoalsData.completedGoals.splice(userGoalsData.completedGoals.findIndex(item => item.id === req.deleteId), 1)
    return userGoalsData;
  }
```


***
### returning the persisted data

```javascript
else {
    return userGoalsData;
  }
```

## dateChecker module

```javascript
function checkDate(data) {
  const today = new Date();
  const date = today.getFullYear() + '-' + (today.getMonth() + 1) + '-' + today.getDate();
  const expiryDate = new Date(data);
  const currentDate = new Date(date);
  const timeBetweenDates = expiryDate - currentDate;
  const timeToExpiry = Math.floor(timeBetweenDates / (3600000 * 24));
  const daysAfterExpiry = timeToExpiry.toString().substring(1);

  if (currentDate > expiryDate) {
    const result = `${daysAfterExpiry} dagen geleden verlopen`;
    return result;
  } else if (expiryDate > currentDate) {
    const result = `${timeToExpiry} dagen om je doel te behalen`;
    return result;
  }
}
```

> this module checks every dataset present in the data returned by the dataManager to add a new value to each set.

