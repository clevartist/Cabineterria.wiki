Contents:
* [6th april 2025](https://github.com/clevartist/Cabineterria/wiki/Journal#6th-april-2025)

# 6th april 2025
if the user checks the `requires_questions` checkbox **and** submits, a new cabinet is "built" but not as a model, but rather as a dictionary that has nothing to do with the database. This dictionary is a sort of a _draft_. Once the user clicks `submit`, it collects all the inputed data, stores in `draft` and redirects the user to another URL dedicated to setting up a quiz for the cabinet.

The dictionary looks like so:
> `draft = {
>     "name" = "cabinet_name",
>     "description" = "cabinet_description",
>     # and so on...
> }`

Once the user hits the last `submit` button, the server collects all the inputted data and stores them again in the draft.

Only now the data from the draft is registered as a separate brand new `CabietModel`.