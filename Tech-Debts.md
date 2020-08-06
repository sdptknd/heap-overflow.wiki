## Tech Debt Documentation


**Introduction of sass:** Writing Css and managing them is messy. So we’re planning to introduce sass in our project for fast and easy styling using features provided by sass.

**Query Builder:** Managing db queries is a hard job. We tried to solve this problem by moving all the queries to another module. Now we are thinking of using a query builder (most possibly knex).

**Different Route for user actions:** Some endpoints are strictly made for logged in users and thus we need to put authorization middleware in every endpoint like that. So we are planning to introduce a different express route for user action endpoints.

**Models:** Now we only have dbWrapper abstraction over db client. And some responsibility of answer or question or vote specific actions are leaked in handlers. So, we're gonna introduce abstraction over entities(like Questions, Answers, Votes, Comments, Users, Tags).

**Separate script for editor settings**: We are using quill in two pages(askQuestion and question) and for quill settings we are using the same function in both page’s scripts. We can make a common script for editor settings and use it in both the places.

**Frontend script refactoring:** Frontend scripts need to be refactored(some renaming).

**Renaming user_id column:** every id field we have, has ‘id’ as name. But the id field in the users table has the name ‘user_id’. That is causing inconsistency in naming. We’re thinking of renaming it.

**Refactoring test modules:** Test modules have become huge due to mocking. Refactoring needed in test modules to make them maintainable.

