# Forms have several superpowers in Django ([->](http://www.obeythetestinggoat.com/book/chapter_11.html#_moving_validation_logic_into_a_form))

* They can process user input and validate it for errors.

* They can be used in templates to render HTML input elements, and error messages too.

* And, as we’ll see later, some of them can even save data to the database for you.

You don’t have to use all three form superpowers in every form. You may prefer to roll your own HTML, or do your own saving. But they are an excellent place to keep validation logic.