---
name: testing-principles
description: General testing principles and best practices for implementing testing - language agnostic. Use whenever needing to write tests or planning testing strategies.
---

# Fundamental Principles
Testing should have the overarching aim of making code better and more maintainable.
Every single test should aim to do one of the following:
1. Provide safety that human-provided or affirmed requirements are not being overridden.
2. Take away the need to do some manual testing.
3. Protect again unintentional regressions. The word unintentional is key here - for example testing that a constant stays the same is usually unnecessary - if the constant changes that would be an obvious intentional change!

Every single time a test fails due to some implementation detail, this is a weakness of the testing system. This sometimes happens unavoidably, sometimes a refactor will cause test failures.
However failures that are "I've refactored the underlying code to do the exact same thing in a different way" in practice, should ideally never cause errors in the tests that are unchanged. 

Readability is key - typical behaviour is to over-write tests with too much boilerplate. Test names must be clear. Raise if it's impossible to do meaningful tests for whatever reason. 

## What not to test
We should not test constant = constant. 
When required to do so, we should make sure that the constants are maintainable.
Incredibly trivial functions should not get lots of examples. 

## Logistical formatting
Tests should use a Gherkin style // Given, // When, // Then format.

// Given functions can almost always be extracted into a setup helper. 
// When functions can sometimes be extracted into a setup helper - use judgement on this. 
// Then functions should usually be less 

Tests should only do one assertion per test. This can sometimes be stretched to two for readability purposes, but almost always we should split tests instead.

## Test Data Generation
Test data should be randomly generated data that covers every single possible example of data we could have.
Create data builders early and aggressively. 
A structure we might have is a "randomString" builder of (min, max) chars (with sensible but large limits of course). For a DB field, we may then have validString = () => { randomString(...) } and invalidString = () => (...). 
We should be as liberal as possible here - for optional values for example we should include the null value as a random option. Ideally deriving from the types themselves is ideal if possible.
Either individual tests, or a generalised // Given function should be used. 

## Mocking
We should almost never mock.
Mocking is a sign of test weakness, or in unit tests it's a sign that an integration test might be better.
This includes both outer components - where we should set up an environment for testing to naturally work, and inner components, where we should be either testing against predefined values (such as error message X exists instead of "does error component exist").

## What should be integration tests
Anything that requires access to an external system should not have unit tests, but instead should have integration tests.
This could be either an external system altogether like a DB, or simply an external aspect to a function, an example being a React Context.
Do not favour mocking/patching alternatives here, instead use integration tests. 

# How should tests interact with test coverage and mutation testing
Guardrails will dictate that mutation testing and unit testing coverage is at 100%.
This should not mean that we need to add boilerplate testing however for the sake of it.
However, this means we should use exclusions.
Generally, projects should have a proper (non-default) exclusion system set up, for example with certain files for test-excluded aspects.
An example would be the constant = constant testing example. We could put all constants in constants.ts file extending files. 