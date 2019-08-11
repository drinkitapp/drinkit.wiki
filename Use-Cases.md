### Scenario 0
```
I, as a user, want to be able to get an overview of what cocktails
the app offers and just scroll mindlessly through a feed of cocktails
```
- Given a user in the initial app screen
- Given that it can scroll through all cocktails
- When it clicks on an option
- Then the app must show a detailed view of the cocktail

### Scenario 1
```
I, as a user, want to be able to search through the cocktails by their name
```
- Given a user in the app
- When it inputs a drink name or ingredient on the search bar
- Then the app must show a list with matching cocktails

### Scenario 2
```
I, as a user, have some cocktail ingredients available and want
to be able to know what cocktails I can make with my ingredients
```
- Given a user in the app
- It can create "bars" with its available ingredients
- When it accesses one of its bars
- Then the app must show it a list of cocktails it can make