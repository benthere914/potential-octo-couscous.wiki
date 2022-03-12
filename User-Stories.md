Vendors
## Request a call
### As an unregistered user I want to be able to request access to becoming a vendor so that I can provide deliverables to potential customers

* Acceptance Criteria
   * I am logged out
   * I have clicked a 'Request a call' button on the splash page
      * I am redirected to 'Request a call' page
         * A form is presented with email, phone number, business name, and years in business fields
         * There is a 'request a call' button underneath the form
         * I click the 'request a call' button
            * I fill out the form correctly
               * I am redirected to the request successful page
                  * TBD
            * I fill out the form incorrectly
               * I am informed of the validations I failed
## Viewing vendor data
### As a logged in admin, I want to view my vendor account data to verify that it is correct

* Acceptance Criteria
   * I am logged in as an admin
      * There is navigation bar at the top of the page
      * There is a dropdown menu on the navigation bar
      * I have clicked the 'Vendor account' button from the dropdown menu
         * I am redirected to the vendor account page
         * There is a 'payment' tab
            * TBD
         * There is a 'security' tab
            * TBD
         * There is a 'basic info' tab
            * TBD
         

## Editing vendor data
### As a logged in admin, I want to edit my vendor account so that my vendor data is more accurate

* Acceptance Criteria
   * I am logged in as an admin 
   * I am on the vendor account page        
      * I am presented with my vendor data, with an edit button beside each piece of vendor data
         * I click one of the edit buttons
            * I am presented with a form asking for the new data and my password
            * There is a submit button underneath the form
            * I fill out the form successfully
               * I hit enter or click the submit button
                  * My vendor data is updated
            * I fill out the form unsuccessfully
               * I hit enter or click the submit button
                  * I am informed of the validations I failed

# Users
## Log in
### As a registered and unauthorized user, I want to be able to log in to the website so that I can use the site

* Acceptance Criteria
   * I am logged out
   * I have clicked the log in button from the main dropdown or the log in link from the sign up page
      * I am redirected to the login page
         * There is a sign up link
         * A form is presented with company id, email and password fields
         * There is a button on the password field that allows me to see the password typed in plain text
         * There is a login button under the form
         * I fill out the form successfully
            * I hit enter or click the signup button
               * I am logged in
         * I fill out the form unsuccessfully
            * I hit enter or click the signup button
               * I am informed of the validations I failed
         

## Log Out
### As a logged in user, I want to log out so that someone else can log in

* Acceptance Criteria
   * I am logged in
   * I have clicked the logout button from the main dropdown
      * I am redirected to the home splash page