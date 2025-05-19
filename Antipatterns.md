5 of the most common bad programming practices 
* Ambigous Naming - if you dont appropriately name your functions, variables & functions  
```
Dont do this 
// this function will send an email
function execute() {

}

Do this 
function sendEmail() {

}
```
* Magic Stings/Numbers 
```
Dont do this 
if (age > 21) {
   // do something
}

Do this 
const legalDrinkingAge = 21;
if (age > legalDrinkingAge) {
   //
}
``` 
* Lava Flow - not working on a project using github
* Cut and Paste 
* Poltergeist 
