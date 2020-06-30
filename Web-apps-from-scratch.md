## Web apps from scratch by rubric

## :page_with_curl: Structure :page_with_curl:
The main part of the functionality i wrote, including data management is done within the dataManager.js and dataChecker.js module which i provided with comments explaining the usage. There is no pollution in the global scope as most of the variables are declared within the scope of the modules, there are a couple of global variables but these are needed for faking the database funtionality.

***

## :page_with_curl: Fetching, manipulating and showing data :page_with_curl:
Stefan wrote a module for fetching data which i used in an asynchronous function which fetches or manipulates data, this is the dataManager module.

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
### goals.js
```
> This is the function that gets executed when the goals page is requested, it waits for the dataManager to finish and then uses handlebars to render the data into the page. Some more data mnipulation is done within the dateChecken module which checks how many days are left until each dataset (which is a goal) expires.

### filter/map in dataManager.js
```javascript
if (req != undefined && req.editId === undefined && req.deleteId === undefined) {
    console.log("data wordt verplaatst...")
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
  }
```
> This is a snippet from the dataManager module in which a goal is selected using a filter from the userGoalsData array, data gets modified/added and the dataset is later moved to userGoalsData.completedGoals and removed from userGoalsData.setGoals

```javascript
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
```

> In this code snippet i used a map method to translate some data manually, most of the data is received in dutch but all of the goal types are stored in english for some reason.


***

## :page_with_curl: Handling states and routes :page_with_curl:

We created a server so we could use express to handle routing, no micro library was needed

:exclamation: We did not get to include loading states, on the goals page i did include some expty states using HBS to check if data was present.

![empty state](https://user-images.githubusercontent.com/36195440/86142043-09a74d80-baf3-11ea-9bf1-a14d630a226b.gif)
