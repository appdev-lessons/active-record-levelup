# ActiveRecord Querying: LevelUp

Get some more querying practice with this game we built:

[levelup.firstdraft.com](https://levelup.firstdraft.com/)

Your points here will come from the questions at the bottom of this lesson; there are no points given in the actual game, but the questions will be hard to answer unless you've played through a good chunk of it. Please give the levels a try and have some fun getting practice with querying.

Some tips:

- Your task for each level is in bold at the top of the page.
- Below that, you can see the structure of the database (the "schema") i.e., all of the tables and what columns each table has.
  - At the bottom of each table, you can click "view data" to see the actual records in the table.
- Below the schema on the left is a grey box containing a mini-lesson describing a method or technique that will be helpful for the task.
  - At the bottom of the grey box, you can click "view examples" to see a few ways of writing the method.
- Below the schema on the right are the model files. You can modify them (e.g. to define an instance method) if you want to.
- Below the models is a box to enter your query. The box will grow if you add multiple lines (e.g. to create intermediate variables). When you click "Run", the return value of the last line is what will be used as your result.
- After you click "Run", there will be a banner below indicating whether you passed the task or not.
  - The banner will tell you the **class** of the value that your code returned. Pay attention to it.
  - You can click "error details" to see more information about why the tests didn't pass.
- Below the banner, the actual value that was returned will be displayed (you can also find this value in the error details, under "got").
- For the last level (many to many), a hint: recall that [you can give .where an Array of criteria (as opposed to a single value) and it will return a Relation containing all the records that match any of the values in the Array](/lessons/130-contact-book-first-database#using-where-with-an-array-of-criteria).

Good luck! Ask lots of questions!

## Check your understanding

Once you've made it through at least the first ten levels of the game (up through "Offset selected records"), you're ready for these questions.

They use a table that is _not_ in the game, so you'll have to apply what you practiced rather than re-run your old queries. Imagine a cookbook app with this `recipes` table:

| id | title | servings | minutes |
|---|---|---|---|
| 4 | Pancakes | 4 | 20 |
| 9 | Chili | 8 | 45 |
| 13 | Caesar Salad | 2 | 15 |
| 16 | Lasagna | 6 | 90 |
| 22 | Smoothie | 1 | 5 |
| 26 | Fried Rice | 3 | 25 |

These six records are _all_ of the records in the table, and there's a `Recipe` model connected to it, just like the `Movie` model in the game. For each question, read the query and work out what it would return.

First: the class of the return value.

- What class of object does `Recipe.all` return?
- `Array`
  - Not quite. You can do a lot of Array-like things with it, but the banner in the game would show you a different class name.
- `ActiveRecord::Relation`
  - Correct! `.all` returns an `ActiveRecord::Relation`: an object representing a list of records from the table.
- `Recipe`
  - Not quite. A single record would be an instance of `Recipe`, but `.all` returns the whole list.
{: .choose_best #all_returns title="What does .all return?" points="1" answer="2" }

Now put a number on that list.

- What does `Recipe.all.count` return?
- 6
  - Correct! There are six records in the table, and `.count` returns that number as an `Integer`.
- any
  - Not quite.
{: .free_text_number #recipe_count title="Counting recipes" points="1" answer="1" }

Next, the two ways of grabbing a single record, which are easy to mix up.

- What does `Recipe.find(13)` return?
- An error, because there's no 13th record in a table with only 6 rows.
  - Not quite. `.find` doesn't look at positions at all; look at the `id` column again.
- `nil`, because position 13 is out of range.
  - Not quite. `.find` doesn't look at positions at all; look at the `id` column again.
- The Caesar Salad record.
  - Correct! `.find` looks up a record by the value in its `id` column, not by its position in the list, and Caesar Salad's `id` is 13.
{: .choose_best #find_thirteen title="What does .find(13) return?" points="1" answer="3" }

- What does `Recipe.all[3]` return?
- The Lasagna record.
  - Correct! `[]` retrieves by position, and positions start at 0, so `[3]` is the fourth record in the list.
- The Caesar Salad record.
  - Half right! `[]` does retrieve by position, but positions start at 0 (just like with an `Array`), so `[3]` is the fourth record, not the third.
- `nil`, because no record has 3 in its `id` column.
  - Not quite. `[]` doesn't look at the `id` column at all; it retrieves by position, the way it does on an `Array`.
{: .choose_best #index_three title="What does [3] return?" points="1" answer="1" }

Now chain two methods together.

- What does `Recipe.all.order({ :minutes => :asc }).first` return?
- The Lasagna record.
  - Not quite. `:asc` puts the _smallest_ value first; you're thinking of `:desc`.
- The Smoothie record.
  - Correct! Sorted by `minutes` ascending, the 5-minute Smoothie comes first.
- The Pancakes record.
  - Not quite. Pancakes is first in the table's default order, but the list was re-ordered by `minutes` before `.first` was called.
{: .choose_best #order_first title="Order, then first" points="1" answer="2" }

Once you have one record, you can reach into its columns.

- What does `Recipe.find(16)[:servings]` return?
- The Lasagna record.
  - Not quite. `Recipe.find(16)` alone would return the record, but then `[:servings]` reaches into it and pulls out one column's value.
- The Integer `90`.
  - Half right! You found the right record, but grabbed the wrong column: 90 is Lasagna's `minutes` value.
- The Integer `6`.
  - Correct! `.find(16)` returns the Lasagna record, and `[:servings]` pulls the value out of its `servings` column.
{: .choose_best #attribute_access title="Reaching into a record" points="1" answer="3" }

Or grab one column from _every_ record at once.

- What does `Recipe.all.pluck(:title)` return?
- An `ActiveRecord::Relation` containing all six records.
  - Not quite. That's what `Recipe.all` is _before_ the `.pluck`; the `.pluck` transforms it into something else.
- An `Array` of `String`s: `["Pancakes", "Chili", "Caesar Salad", "Lasagna", "Smoothie", "Fried Rice"]`.
  - Correct! `.pluck` collects the value in that column from every record and returns them in an `Array`.
- The `String` `"Pancakes"`.
  - Not quite. `.pluck` doesn't stop at the first record; it collects the value from every record in the list.
{: .choose_best #pluck_titles title="What does .pluck return?" points="1" answer="2" }

Two levels were about taking just a slice of the list.

- Which records are in `Recipe.all.offset(4)`?
- Smoothie and Fried Rice.
  - Correct! `.offset(4)` skips the first four records and keeps whatever is left.
- Pancakes, Chili, Caesar Salad, and Lasagna.
  - Half right! Those are the right four records, but backwards: `.offset(4)` _skips_ them. You're describing `Recipe.all.limit(4)`.
- Fried Rice only.
  - Not quite. `.offset(4)` skips the first _four_ records, so two remain.
{: .choose_best #offset_four title="What does .offset(4) keep?" points="1" answer="1" }

Last one, from deeper in the game: the "Calculate" levels.

- What does `Recipe.all.maximum(:minutes)` return?
- The Lasagna record.
  - Not quite. The calculation methods return a single _value_, not the record that holds it.
- The Integer `8`.
  - Not quite. 8 is the largest value in the `servings` column; check which column was passed as the argument.
- The Integer `90`.
  - Correct! `.maximum` scans the `minutes` column and returns the largest value in it.
{: .choose_best #maximum_minutes title="What does .maximum return?" points="1" answer="3" }

---

- Approximately how long (in minutes) did you spend on the levelup game?
{: .free_text_number #time_taken title="Time taken" points="1" answer="any" }
