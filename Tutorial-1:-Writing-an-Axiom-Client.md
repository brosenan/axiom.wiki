Assuming you successfully [set-up your Axiom environment and created a project](Getting-Started-with-Axiom),
in this tutorial we will write our first Axiom app.

For simplicity, this app will be client-only, meaning that we will only create client-side code.  
However, Axiom will still be there to store our state and to share it among clients.

# Let's Talk Facts
Axiom is based on logic programming.
It is based on the notion of _facts_ and _rules_.
In Axiom, facts are pieces of data, kind of records in relational databases.
Similar to a record, a fact is a tuple of a certain arity (a certain number of elements).
Its first element, however, is always a name, represented as a Clojure keyword.
For example, the fact:
```Clojure
[:my-app/task "alice" "Need to create a new app"]
```
has the name `:my-app/task`, and the data elements `"alice"` and `"Need to create a new app"`.
This fact uses strings as its data elements, but any valid [EDN](https://github.com/edn-format/edn) expression is valid in a fact, so you can use vectors, maps and sets to create facts with rich content.

The first data element of a fact (`"alice"` in the example above), is the fact's _key_.
Facts are stored in the database that Axiom uses, organized by their key.
Fetching facts can be done only by their key.
If we want to create compound keys (e.g., keys that include a user and a date), we can use compound data structures (e.g., a vector containing the key component).

Facts have other attributes, such as a _writers set_ and a _readers set_, but we will not discuss them in this tutorial.