# Task 4 README

## Validation Tests

* field _ input used _ expected result ___ actual result
* Full name _ (empty) _ Blocked (required) ___ Blocked as expected
* Full name _ Ab _ Blocked (minlength) ___ Blocked as expected
* Email _ userexample.com _ Blocked (invalid email) ___ Blocked as expected
* Username _ bad_user! _ Blocked (pattern) ___ Blocked as expected
* Age _ 15 _ Blocked (min/max) ___ Blocked as expected
* Password _ 123 _ Blocked (minlength) ___ Blocked as expected
* Agreement checkbox _ (unchecked) _ Blocked (required) ___ Blocked as expected

## GET vs. POST
* GET puts data in the URL query string ; POST sends data in the request body.

## Button Types
* submit submits the form, reset resets form fields to defaults, and button does nothing by default.

## Server Security
* Browser validation can be bypassed, so a real server must always validate input itself.