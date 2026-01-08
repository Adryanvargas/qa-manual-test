# Test Scenarios Justification

The selected test scenarios were designed to validate the main user flows of the application,
covering positive scenarios, negative scenarios, and business rule validations.

## Authentication Scenarios
Login scenarios were selected to validate error handling when users provide invalid or incomplete credentials.
These negative tests ensure that the system prevents unauthorized access and provides clear feedback messages.

## Account Creation Scenarios
Account creation scenarios validate critical business rules, such as email uniqueness.
Testing both successful registration and duplicate email attempts ensures data integrity
and proper user guidance.

## Account Management Scenario
The "My Account" scenario validates that authenticated users can access account management features,
ensuring correct session handling and navigation flow.

## Address Management Scenarios
Address-related scenarios focus on mandatory field validation and data format integrity.
Negative scenarios ensure the system blocks incomplete or invalid data,
while the positive scenario confirms successful address persistence.

## Product Availability Scenario
The product availability scenario validates consistency between the product catalog and product detail pages.
This ensures that availability information is accurately communicated to users and alternative options are suggested when applicable.
