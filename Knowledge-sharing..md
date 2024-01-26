# Mediator pattern.
It defines an object that encapsulates how a set of objects interact and it is considered to be a behavioral pattern due to the way it can alter the program's running behavior. It allows to interact with each other without knowing each other's behavior so it helps maintain of the code by loose coupling.



# CQRS - Read models.
https://medium.com/resolvejs/view-models-ephemeral-read-models-4ffd2bae8b56
# Bounded Contexts Define.
https://kisztof.medium.com/bounded-context-ddd-series-part-5-f1027132d434


# The Purpose of Unit testing. 
* To Identity the issue as early in the development lifecycle.
* Isolation code - Single unit testing(the individual components of software)
* Test with Stubs and Mocks for simulating external dependencies. By doing so, it helps the unit tests only consider the feature of the current unit.
* Verify each test case - Consider all potential types of factors(Including negative factors)

For the Unit testing, many applications use some  tools for Continuous Integration, allowing engineers to run unit tests.

Ref https://fortegrp.com/the-importance-of-unit-testing/


## Coding pattern for Unit testing
`UnitOfWork_StateUnderTests_ExpectedBehavior`
* Unit Of Work - The name of the method(or project being tested)
* State Under Test - Show the input values for the method.
* Expected Behavior - Represent the expected Return value based on the input.



* Things to read for the team management..

https://betterprogramming.pub/managing-team-health-tech-debt-and-avoiding-the-dreaded-rewrite-94878da7ca43
