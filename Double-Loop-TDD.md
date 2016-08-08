# The TDD process

* Functional tests
* Unit tests
* The unit-test/code cycle
* Refactoring

> <cite>-- [Harry Percival](http://www.obeythetestinggoat.com/book/chapter_04.html#_recap_the_tdd_process)</cite>


# Functional Tests vs. Unit Tests

**Functional Tests** verify the system from the user's perspective. They are the ultimate judge of whether our application satisfies the needs of our customers.

**Unit Tests** help us "along the way" while implementing customers features. With TDD and Unit Tests we manage to write well factored and maintainable code in a sustainable way.

# The big picture

![](http://www.obeythetestinggoat.com/book/images/twdp_0404.png)

# Unit Testing Principles

* Each test should test one thing

* Small Design When Necessary instead of Big Design Up Front [^^](http://www.obeythetestinggoat.com/book/chapter_06.html#_small_design_when_necessary)

# Useful TDD Concepts

> <cite>-- [Harry](http://www.obeythetestinggoat.com/book/chapter_05.html#_creating_our_production_database_with_migrate)</cite>

## Regression
When new code breaks some aspect of the application which used to work.

## Unexpected failure
When a test fails in a way we weren’t expecting. This either means that we’ve made a mistake in our tests, or that the tests have helped us find a regression, and we need to fix something in our code.

## Red/Green/Refactor
Another way of describing the TDD process. Write a test and see it fail (Red), write some code to get it to pass (Green), then Refactor to improve the implementation.

## Triangulation
Adding a test case with a new specific example for some existing code, to justify generalising the implementation (which may be a "cheat" until that point).

## Three strikes and refactor
A rule of thumb for when to remove duplication from code. When two pieces of code look very similar, it often pays to wait until you see a third use case, so that you’re more sure about what part of the code really is the common, re-usable part to refactor out.

## The scratchpad to-do list
A place to write down things that occur to us as we’re coding, so that we can finish up what we’re doing and come back to them later.

# A Classic Testing Problem...

> <cite>-- [Harry](http://www.obeythetestinggoat.com/book/chapter_06.html#_ensuring_test_isolation_in_functional_tests)</cite>


## Ensuring Test Isolation

In the beginning of chapter 6 we look at a dependency between our functional tests. This dependency is caused by using a real database and not cleaning up between tests: One way to tackle this would be to **roll our own solution**, and add some code to functional_tests.py which would do the cleaning up. The **setUp and tearDown methods** are perfect for this sort of thing.

Since Django 1.4 though, there’s a new class called **LiveServerTestCase** which can do this work for you. It will automatically create a test database (just like in a unit test run), and start up a development server for the functional tests to run against. As a tool it has some limitations which we’ll need to work around.

***

As usual... pictures and of time of writing practically all content is lifted from Harry (www.obeythetestinggoat.com)