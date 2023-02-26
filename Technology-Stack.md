This section explains the technology used in the Major Manager User Interface and briefly shows how they are used
# [Vue.js](https://vuejs.org/)
* JavaScript framework for building user interfaces
* Builds on top of HTML, CSS, and JavaScript
* Provides a declarative (extends standard HTML with a template syntax) and component-based (uses JavaScript and state to dynamically display data) programming model that helps you efficiently develop User Interfaces
* Works closely with Vue Router and Vuex to provide efficient routing and state management
# [Vue Router](https://router.vuejs.org/)
* Official router for Vue.js
* Connect the Vue Router to Vue.js in the [/src/main.js](../blob/master/src/main.js) file
* Map routes to components in the [/src/router/index.js](../blob/master/src/router/index.js) file
* `router-link` component allows Vue Router to change the URL without reloading the page 
* Example can be seen in the navbar in [/src/App.vue](../blob/master/src/App.vue)
```html
<router-link to="/home">
```
* Switch pages by calling `this.$router.push('/login')`
# [Vuex](https://vuex.vuejs.org/)
* State management pattern and library for Vue.js applications
* Central state store for all the components in an application
* Vuex provides rules to ensure that the state can only be mutated in a predictable fashion
* Vuex Store is passed to Vue in the [/src/main.js](../blob/master/src/main.js#L38) file
* An example of when it is used is in the `logOut` function in [/src/App.vue](../blob/master/src/App.vue#L127) file
```js
this.$store.dispatch('auth/logout')
```
* The logout dispatch function is called (above), which then triggers the `auth` [logout()](../blob/master/src/store/auth.module.js#L23) function to be called. This then updates the application's user state to null and clears the local storage in the browser
* [Pinia](https://pinia.vuejs.org/) is now the official state management library for Vue.js
  * [Compared to Vuex, Pinia provides a simpler API with less ceremony, offers Composition-API-style APIs, and most importantly, has solid type inference support when used with TypeScript](https://pinia.vuejs.org/introduction.html#comparison-with-vuex)
# [Axios](https://www.npmjs.com/package/axios?activeTab=readme)
* Promise based HTTP client for the browser and Node.js
* Enables the use of Promises to easily make HTTP requests
* A simple example of it in use can be seen when creating an account [/src/services/auth.services.js](../blob/master/src/services/auth.services.js#L28)
```js
register(user) {
  return axios.post(`${API_URL}/signup`, {
    team_name: user.team_name,
    email: user.email,
    password: user.password,
  });
}
```
# Form Validation
## [Vee-Validate](https://vee-validate.logaretm.com/v4/)
* The Vee-Validate library is used for our various form validation needs
* VeeValidate is a popular Vue.js form library
* It takes care of value tracking, validation, errors, submissions and more
* VeeValidate is initialized in the [/src/main.js](../blob/master/src/main.js#L31) file
* A good example of VeeValidate in use can be found in the [Register.vue](../blob/master/src/views/Register.vue) view
```html
<div class="form-group">
  <label for="team_name">Team Name</label>
  <input
    v-model="user.team_name"
    v-validate="'required|min:3|max:40'"
    type="text"
    class="form-control"
    name="team_name"
  />
  <div
    v-if="submitted && errors.has('team_name')"
    class="alert-danger"
  >{{errors.first('team_name')}}</div>
</div>
```
* Via the `v-validate="'required|min:3|max:40'"` attribute, VeeValidate ensures this input field is not null and is between three and 40 characters upon submission
* When the form is submitted, VeeValidate will evaluate the inputs via the `this.$validator.validate()` call. If there are any issues, they will be placed in an `errors` object, which is then detected in the template and displayed for the User. If the form is submitted without any errors, the `isValid` parameter will return `true` and the User Interface can proceed
## [reCAPTCHA](https://developers.google.com/recaptcha/docs/display)
* Google's reCAPTCHA widget is used on the [Registration page](../blob/master/src/views/Register.vue) to make sure that Users signing up for an account are real humans. Fake accounts were being made by non-humans. In order to combat this, the reCAPTCHA widget was implemented as a required step to the Registration process. When clicked, the service is able to decipher if the User is a real Human or not
* To implement the widget, an account has to be made on the reCAPTCHA website. The [vue-recaptcha](https://www.npmjs.com/package/vue-recaptcha) package is then used to display a reCAPTCHA component that is configured with the given site key. Now, when the checkbox is clicked, an API call is made to the server (`/recaptcha/validate`) that tells the User Interface if the test passed or failed
* To integrate the reCAPTCHA widget with the form validation, a flag (`this.recaptcha.verified`) is set that holds the status of the service. When the form is submitted, the flag's status is checked and only passes when all fields in the form are complete
# Styling
## CSS Format
* The CSS styles are defined inside of each component with the scoped attribute included
* The scoped attribute restricts the styles defined within the component from being referenced outside of it. This helps avoid conflicts that occur when two classes are defined with the same name
* An example can be seen in the [Settings.vue](../blob/master/src/views/Settings.vue#L262) view
```html
<style scoped>
  ...
  div.error-settings-page {
    text-align: center;
    padding: 10px 0;
    margin: 10px 0;
  }
</style>
```
If another element within the application has a class called `.error-settings-page`, the styles defined above would not be used on it
* W3 says that the scoped style attribute is deprecated, but the [Vue website recommends](https://vuejs.org/api/sfc-css-features.html#scoped-css) using it
  * An alternative to using scoped CSS would be to use CSS modules, or the shadow-DOM
## [Bootstrap](https://getbootstrap.com/)
* Bootstrap provides a prebuilt grid system that makes implementing a responsive User Interface very easy. With Bootstrap, customizing views based on screen size is as easy as adding a class to an element
* An example can be seen in the [Settings.vue](../blob/master/src/views/Settings.vue#L14) view:
```html
<div class="row">
  <div class="col-12 col-md-3">
  ...
  </div>
  <div class="col-12 col-md-9">
  ...
  </div>
</div>
```
The `.col-12` class seen in both of the above `<div>` elements makes it so that each element will span an entire row. None of its sibling elements will be to it's left or right. The `.col-md-<integer between 1 and 12>` class means that this class will take priority when the screen width is of size medium or larger (unless otherwise specified). In Bootstrap a screen is size 'medium' when the screen width is >= 768px. The `.col-md-3` class establishes that when the screen width is of 'medium' size or larger, the `<div>` needs to be 1/4 of it's parent element's width. As such, the corresponding sibling `<div>`, which contains the `.col-md-9` class, needs to occupy 3/4 of it's parent element's width. This makes it so when the screen is size medium or larger the two elements will be inline. This example shows how easy the Bootstrap flexbox grid makes it to provide User Interfaces with custom responsive designs
* Bootstrap also provides out-of-the-box professional styling that makes it easy to quickly build good looking interfaces. For example it's [Jumbotron](../blob/master/src/views/Settings.vue#L3), [Spinner](../blob/master/src/views/Login.vue#L42) and [Card](../blob/master/src/views/Login.vue#L3)
## [Font Awesome](https://fontawesome.com/)
* Font Awesome is the Internet's icon library and toolkit, used by millions of designers, and content creators
* Font Awesome Icons are used throughout the application
* The icons used are imported via the [/src/main.js](../blob/master/src/main.js#L5) file
* The logout icon found in the navbar is implemented via the `font-awesome-icon` component. [/src/App.vue](../blob/master/src/App.vue#L86) view:
```html
<font-awesome-icon icon="sign-out-alt" />
```
# Testing
## Unit Tests
* The Major Manager UI is built with the [Vue Mocha plugin](https://cli.vuejs.org/core-plugins/unit-mocha.html) `@vue/cli-plugin-unit-mocha` that provides unit tests through the use of Mocha and Chai
* Mocha is an open-source javaScript test framework that runs on Node.js and in the browser. It enables asynchronous testing
* Chai is an open-source BDD/TDD assertion library for node and the browser that can be paired with any javaScript testing framework
* Unit tests can be run via the `npm run test:unit` command from the project's root directory
## End to End Tests
* Scaffolding to use the [Vue Nightwatch plugin](https://cli.vuejs.org/core-plugins/e2e-nightwatch.html) `@vue/cli-plugin-e2e-nightwatch` for e2e tests came out of the box when configuring the Vue application
* Nightwatch provides fast, easy and reliable end-to-end testing
* E2E tests can be run via the `npm run test:e2e` command from the project's root directory
