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
[:my-app/task "alice" "Need to create a new app" 1000]
```
has the name `:my-app/task`, and the data elements `"alice"`, `"Need to create a new app"` and `1000`.
This fact uses strings and numbers as its data elements, but any valid [EDN](https://github.com/edn-format/edn) expression is valid in a fact, so you can use vectors, maps, sets etc. to create facts with rich content.

The first data element of a fact (`"alice"` in the example above), is the fact's _key_.
Facts are stored in the database that Axiom uses, organized by their key.
Fetching facts can be done only by their key.
If we want to create compound keys (e.g., keys that include a user and a date), we can use compound data structures (e.g., a vector containing the key component).

Facts have other attributes, such as a _writers set_ and a _readers set_, but we will not discuss them in this tutorial.

In Axiom, unlike relational databases, there is no schema that defines the structure of facts.
Similar to many NoSQL database, facts are just created.
The client-side is responsible for the lifecycle of facts -- creating them, updating them and deleting them.
In this tutorial we will see how this is done. 

# Understanding Views
Axiom advocates declarative programming.
As we will see in the following tutorials, the application code that runs on the server is purely-declerative.
The client-side, however, needs to be somewhat imperative, because this is where we _do_ stuff.
This is where we change the state of the application by creating new facts, updating facts and deleting facts -- all imperative operations. 

But everything else in the client code can still be declarative.
Specifically, defining the structure of a fact and rendering UI based on facts can both be done declaratively. In this section we will discuss the former, and in the next section -- the latter.

## Start from Scratch
In the project you created in the [Getting Started](Getting-Started-with-Axiom) guide,
open the file `src/your_project/core_test.cljs` (note the `s` at the end).
Now delete everything except for the first two s-expressions.
```Clojure
(ns your-project.core
  (:refer-clojure :exclude [uuid?])
  (:require [reagent.core :as r]
            [axiom-cljs.core :as ax])
  (:require-macros [axiom-cljs.macros :refer [defview defquery user]]))

;; Remove this before going to production...
(enable-console-print!)
```

In the `ns` declaration we `:require` some stuff that we need, including the `axiom-cljs.core` library, which allows us to connect to Axiom, and some macros from the `axiom-cljs.macros` library.

The `(enable-console-print!)` command makes printing function (e.g., `prn` and `println`) take effect as Javascript's `console.log()`.

Now, write your first view:
```Clojure
(defview task-view [user]
  [:your-project/task user task ts])
```

[defview](http://axiom-clj.org/axiom-cljs.macros.html#defview) allows us to define _views_, which are bidirectional links between collections of facts in the database and on the client.

The view definition, similar to a `defn`, starts with a name and a vector of arguments.
This defines a function named (in our case), `task-view`, which takes one argument -- `user`.

The body of the view definition is a _fact template_.
Like any fact, it is a tuple (vector) that starts with a name (keyword), and has some number of arguments.
The first one (`user`, in this case) is the key.  
The fact template also includes other symbols giving names to the other data elements in the fact, like `task` and `ts` (timestamp) in our case.

A view definition can also include keyword arguments (key/value pairs that come after the fact template).
These will be discussed later.

# Reagent, the Magnificent
The Clojure ecosystem includes some really amazing projects, and in my opinion, [Reagent](https://reagent-project.github.io) is definitely one of the best.
It is a relatively small ClojureScript library that wraps over [React](https://facebook.github.io/react/), which is by itself one of the best things that happened to the client.
But Reagent isn't just a mapping of React's API.
The approach its developers took was to leverage the power of Clojure to overcome some of the challenges React leaves to its developers.
For example, React uses JSX -- a special language (with a special parser) for mixing HTML with Javascript code to create the `render()` methods.  Reagent simply uses Clojure vectors and maps to represent HTML fragments.

Another example is that in React you refer to state explicitly, by using the `setState()` method of your component.
In Reagent you use atoms to store state.
The only difference between that and what you'll normally do is that you need to use Reagent's own `r/atom` instead of a "normal" `clojure.core/atom`.
All the rest is the same.
If you consult such atoms when rendering components, Reagent (with React's help) will guarantee that whenever one of these atoms is updated, the component will be re-rendered.

## Displaying a Button
To use Reagent we need to have an entry-point in the `index.html`.
This file looks like this (`resource/public/index.html`):
```html
<!DOCTYPE html>
<html>
  <head></head>
  <body>
    <div id="app"></div>
    <script src="cljs/main.js" type="text/javascript"></script>
  </body>
</html>
``` 
Notice the line: `<div id="app"></div>`.  This is our entry-point.
This is where our ClojureScript program will render its content.

To do that, write the following code at the end of your `core.cljs` file:
```Clojure
(defn app []
  [:h1 "Boo"])

(defn render []
  (let [elem (js/document.getElementById "app")]
    (when elem
      (r/render [app] elem))))

(render)
```
If you still have `lein figwheel` working (from the [getting-started](Getting-Started-with-Axiom) tutorial),
you'll notice the text "Boo" appearing on in the browser (directed to [http://localhost:3449/index.html?#?_identity=foo](http://localhost:3449/index.html?#?_identity=foo), for example).

What we did is created a pure ClojureScript function for rendering the app.
In our case, the app is an `<h1>` element with the text `Boo`.
Then, in the function `render`, we identify our entry-point in the HTML by using the browser's `document.getElementById()` function.
If this element exists, we use Reagent's top-level function: `r/render`, giving it the `app` function and the element we chose as our entry-point.

Eventually, we call the `render` function to make this all happen.

But we wanted a button...

So let's create a component function for the task-list:
```Clojure
(defn task-list []
  [:button {:on-click #(println "New Task!")} "New Task"])
```
(Place this code _before_ the `app` function).

To integrate the `task-list` component in our app we have to simply call `task-list` from `app`.
Modify the `app` function to use `task-list`:
```Clojure
(defn app []
  (task-list))
```

Once you save the file, you should see a button with the caption "New Task" in the browser.
Clicking this button will print `New Task!` to the console (depending on the browser you use, you'll need to open the developer tools / console to see this).