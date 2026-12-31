# Entra ID for sign-in, departments and levels

## Decision
People sign in with Entra ID, and we recognise them only by tenant ID and object ID. Departments and levels come from Entra groups that an Administrator has linked in our app. Our only app roles are Administrator and Compliance, and both are given in Entra.

## Why
When someone changes jobs, IT changes it in one place and our app follows. Names and email addresses change, so they never identify anyone.
