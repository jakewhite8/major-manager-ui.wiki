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
