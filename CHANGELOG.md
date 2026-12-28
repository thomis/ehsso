# Changelog of ehsso

## 0.8.2 / 2026-12-28

* Fall back to empty roles when the service returns a null or non-array roles value

## 0.8.1 / 2026-12-27

* Add ci support for ruby 4.0 and 4.1, and drop ci support for 3.2
* Upgrade gem dependencies

## 0.8.0 / 2026-06-10

* Strip whitespace from HTTP_NIBR* header values (reference, first name, last name, email)
* Reject whitespace-only reference header as invalid
* Use end_with? for role method checking in method_missing and respond_to_missing?
* Fix typo in error message ("porperties" -> "properties")

## 0.7.1 / 2025-11-09

* Enable Trusted Publishing

## 0.7.0 / 2025-10-22

* Fix Rails 8.1 compatibility - make Rails engine loading conditional
* Fix Typhoeus constant resolution in Person class
* Achieve 100% test coverage with additional specs for error handling and edge cases

## 0.6.0 / 2025-08-20

* Upgrade gem dependencies

## 0.5.0 / 2025-01-22

* Upgrade gem dependencies
* Have support for ruby 3.1 up to 3.4, and drop support for 2.7 and 3.0
* Accept 2 arguments for respond_to_missing?

## 0.4.0 / 2022-11-20

* Upgrade gem dependencies
* Add ci support for ruby 3.2
* Switch to GitHub actions incl. workflow to push relase to rubygems
* Use of standard style guide, linter and formatter
* Check test coverage
* Use of Dependabot
* Remove support for ruby 2.5 and 2.6

## 0.3.0 / 2019-02-20

* Upgrade dependencies: bundler 2.0, rspec 3.8, rake 12.3, typhoeus 1.3.1
