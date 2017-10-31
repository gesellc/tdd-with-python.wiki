# The TDD process

* Functional tests
* Unit tests
* The unit-test/code cycle
* Refactoring

> <cite>-- [Harry Percival](http://www.obeythetestinggoat.com/book/chapter_04.html#_recap_the_tdd_process)</cite>

# The TDD process with multiple languages

You may be wondering how these JavaScript tests fit in with our "double loop" TDD cycle. The answer is that they play exactly the same role as our Python unit tests.

* Write an FT and see it fail.
* Figure out what kind of code you need next: Python or JavaScript?
* Write a unit test in either language, and see it fail.
* Write some code in either language, and make the test pass.
* Rinse and repeat.

[->](https://www.obeythetestinggoat.com/book/chapter_javascript.html#_javascript_testing_in_the_tdd_cycle)


# Functional Tests vs. Unit Tests

**Functional Tests** verify the system from the user's perspective. They are the ultimate judge of whether our application satisfies the needs of our customers.

**Unit Tests** help us "along the way" while implementing customers features. With TDD and Unit Tests we manage to write well factored and maintainable code in a sustainable way.

# The big picture

![](http://www.obeythetestinggoat.com/book/images/twdp_0601.png)

# Unit Testing Principles

* Each test should test one thing

* Small Design When Necessary [^^](http://www.obeythetestinggoat.com/book/chapter_06.html#_small_design_when_necessary)

# Useful TDD Concepts and Rules Of Thumb

> <cite>-- [Harry Percival](http://www.obeythetestinggoat.com/book/chapter_05.html#_creating_our_production_database_with_migrate)</cite>

> <cite>-- [Harry Percival](http://www.obeythetestinggoat.com/book/chapter_06.html#_a_final_refactor_using_url_includes)</cite>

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

## Test Isolation and Global State
Different tests shouldn’t affect one another. This means we need to reset any permanent state at the end of each test. Django’s test runner helps us do this by creating a test database, which it wipes clean in between each test. (See also [isolation-chapter](http://www.obeythetestinggoat.com/book/chapter_19.html).)

## Working State to Working State (aka The Testing Goat vs. Refactoring Cat)
Our natural urge is often to dive in and fix everything at once…​but if we’re not careful, we’ll end up like Refactoring Cat, in a situation with loads of changes to our code and nothing working. The Testing Goat encourages us to take one step at a time, and go from working state to working state.

## YAGNI
You ain’t gonna need it! Avoid the temptation to write code that you think might be useful, just because it suggests itself at the time. Chances are, you won’t use it, or you won’t have anticipated your future requirements correctly. See [outside-in-chapter](http://www.obeythetestinggoat.com/book/chapter_18.html) for one methodology that helps us avoid this trap.

## Each test should test one thing [*](http://www.obeythetestinggoat.com/book/chapter_11.html#_using_the_form_s_own_save_method)
The heuristic is to be suspicious if there’s more than one assertion in a test. Sometimes two assertions are closely related, so they belong together. But often your first draft of a test ends up testing multiple behaviours, and it’s worth rewriting it as several tests. Helper functions can keep them from getting too bloated.

# A Classic Testing Problem...

> <cite>-- [Harry](http://www.obeythetestinggoat.com/book/chapter_06.html#_ensuring_test_isolation_in_functional_tests)</cite>


## Ensuring Test Isolation

In the beginning of chapter 6 we look at a dependency between our functional tests. This dependency is caused by using a real database and not cleaning up between tests: One way to tackle this would be to **roll our own solution**, and add some code to functional_tests.py which would do the cleaning up. The **setUp and tearDown methods** are perfect for this sort of thing.

Since Django 1.4 though, there’s a new class called **LiveServerTestCase** which can do this work for you. It will automatically create a test database (just like in a unit test run), and start up a development server for the functional tests to run against. As a tool it has some limitations which we’ll need to work around.

***

As usual... pictures and of time of writing practically all content is lifted from Harry (www.obeythetestinggoat.com)

# Tips on Organising Tests

## Use a tests folder
Just as you use multiple files to hold your application code, you should split your tests out into multiple files.

Use a folder called tests, with a \_\_init\_\_.py.

For functional tests, group them into tests for a particular feature or user story.

For unit tests, you want a separate test file for each tested source code file. For Django, that’s typically test_models.py, test_views.py, and test_forms.py.

Have at least a placeholder test for every function and class.

# Development-Driven Tests: Using Unit Tests for Exploratory Coding
([->](http://www.obeythetestinggoat.com/book/chapter_11.html#_moving_validation_logic_into_a_form))

Does this feel a bit like development-driven tests? That’s OK, now and again.

When you’re exploring a new API, you’re absolutely allowed to mess about with it for a while before you get back to rigorous TDD. You might use the interactive console, or write some exploratory code (but you have to promise the Testing Goat that you’ll throw it away and rewrite it properly later).

Here we’re actually using a unit test as a way of experimenting with the forms API. It’s actually a pretty good way of learning how it works.