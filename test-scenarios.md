Feature: User Authentication, Account Management and Product Validation

**Scenario 1:** Login without password
- Given the user is on the login page
- When the user enters a valid email and leaves the password field empty
- Then the system should prevent login
- And display the message "Password is required."

**Scenario 2:** Login with invalid email and password
- Given the user is on the login page
- When the user enters an invalid email and an invalid password
- Then the system should prevent login
- And display the message "Authentication failed."

**Scenario 3:** Password recovery with unregistered email
- Given the user is on the password recovery page
- When the user enters an email that is not registered
- Then the system should display the message "There is no account registered for this email address."

**Scenario 4:** Create account with a new email
- Given the user is on the account creation page
- When the user enters an email that is not registered
- Then the system should allow account creation
- And display the message "Your account has been created."

**Scenario 5:** Create account with an already registered email
- Given the user is on the account creation page
- When the user enters an email that is already registered
- Then the system should prevent account creation
- And display the message "An account using this email address has already been registered."

**Scenario 6:** Access My Account page after login
- Given the user is authenticated
- When the user accesses the My Account page
- Then the system should display account management options

**Scenario 7:** Address creation with missing mandatory fields
- Given the user is on the address creation page
- When the user fills only one mandatory field and tries to save
- Then the system should prevent saving
- And display validation error messages for the missing fields

**Scenario 8:** Invalid postal code format
- Given the user is on the address creation page
- When the user enters an invalid postal code format
- Then the system should display a message indicating the correct format

**Scenario 9:** Successful address creation
- Given the user is on the address creation page
- When the user fills all mandatory fields correctly
- Then the system should save the address successfully
- And display the address in the address list

> **Observation:** The system did not display an explicit confirmation message after the successful save.

**Scenario 10:** Product availability consistency
- Given the user is browsing the product catalog
- And a product is displayed as available in the listing
- When the user accesses the product detail page
- Then the system should correctly inform the product availability
- And guide the user about other available options

> **Observation:** A discrepancy was observed where the product appears as available in the catalog, but is shown as unavailable on the product detail page.
