# Request handling (GET and POST)

* Always redirect after a [POST](https://en.wikipedia.org/wiki/Post/Redirect/Get)

# Coding Conventions

* [The convention I’m using is that URLs without a trailing slash are "action" URLs which modify the database.](http://www.obeythetestinggoat.com/book/chapter_06.html#_another_url_and_view_for_adding_list_items)

# Site Operation

* [always run your web apps as a nonroot user](http://www.obeythetestinggoat.com/book/chapter_08.html#_deploying_our_code_manually)

* [Each site (staging, live, or any other website) has its own folder. Within that we have a separate folder for the source code, the database, and the static files](http://www.obeythetestinggoat.com/book/chapter_08.html#_deploying_our_code_manually)

* [That’s the Debian/Ubuntu preferred way of saving Nginx configurations—​the real config file in sites-available, and a symlink in sites-enabled; the idea is that it makes it easier to switch sites on or off.](http://www.obeythetestinggoat.com/book/chapter_08.html#_deploying_our_code_manually)

* [Test-Drive Server Configuration and Deployment](http://www.obeythetestinggoat.com/book/chapter_08.html#_automating)