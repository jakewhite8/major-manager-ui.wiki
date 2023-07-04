# Pages
## [Home](../blob/master/src/views/Home.vue)
* The home page does not require any authentication and can be viewed by anyone
* Displays the Bootstrap Jumbotron title component
## [Login](../blob/master/src/views/Login.vue)
* The login page uses Bootstrap's card container to display the applications login page 
* Within the container is a HTML form that takes a user's email and password as input
* Upon submission of the form, the [VeeValidate](https://vee-validate.logaretm.com/v4/) library validates the inputs.
* The UI then triggers the [login action](../blob/master/src/store/auth.module.js#L14) via `this.$store.dispatch('auth/login', this.user)`. The action [POSTs](../blob/master/src/services/auth.service.js#L12) to the API's `/signin` route with the user's email and password. If the credentials are correct, the UI will update the browser's `localStorage` `user` property. Setting the `localStorage` enables the user's login session to persist when the current browser window is closed. The `login` action then calls the `loginSuccess` [mutation](../blob/master/src/store/auth.module.js) to update the `auth` module's `user` state.
* If all of this successful, the user is directed to the profile page. Otherwise, an error message is displayed and the user remains on the login page.
* When the user clicks on the Login button, the button is disabled and a spinner is shown while the UI waits to hear back from the server.
# Components
## [Clickable Row Table](../blob/master/src/components/ClickableRowTable.vue)
* The Clickable Row Table component is used throughout the application to display tables
* An example of one can be seen on the League Leaderboard page:
![clickableRowTableComponent](https://github.com/jakewhite8/major-manager-ui/assets/5599320/ab7de609-659e-4594-8888-c218d3bc68fb)
* In this example, clicking on a Tournament navigates the User to the Leaderboard of the selected Tournament
* The component receives three required properties and one optional one. `rowData` is an array of objects which contains the data that will populate the table. The `headers` property is an array comprised of strings holding the title of each column in the table. The `columns` property contains an array of strings that reference the keys needed from the `rowData` objects used to populate the table. Lastly, the ClickableRowTable component receives an optional `onClickFunction` property that is executed when a row in the table has been clicked on. For now, the onClickFunction is only used to navigate the User to the clicked upon Tournament's leaderboard, but could be used for other functionality
## PageTitle
## Past Tournaments Table
## Show All Button
