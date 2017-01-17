Welcome to the Debaser wiki!

# What is Debaser?

It's an "upsert helper" that works with Microsoft SQL Server, providing a pretty fast way to upsert many rows of data.

# What's an "upsert"?

"Upsert" is just a combination of the words "Update" and "Insert". It denotes the scenario where an existing row is updated if it already exists in the database, and otherwise it is inserted.

This can be accomplished with the [`MERGE` SQL statement](https://en.wikipedia.org/wiki/Merge_(SQL)), but it can be tedious to write that statement whenever you need it.