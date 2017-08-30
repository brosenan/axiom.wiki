In the [previous tutorial](https://github.com/brosenan/axiom/wiki/Tutorial-1:-Writing-an-Axiom-Client) we saw how to use Axiom to store _facts_ and share them across clients.
In this tutorial we will learn how to add logic rules that are applied on the server.

To begin this tutorial you will need a project as described you'll find it at the end of [Tutorial 1](https://github.com/brosenan/axiom/wiki/Tutorial-1:-Writing-an-Axiom-Client).
If you do not have such a project, do the following:
```
$ lein new axiom-clj your-project
$ cd your-project
$ lein axiom deps
```
Then, edit `your-project/src/your_project/core.cljs` to have the following content:
```Clojure
(ns your-project.core
  (:refer-clojure :exclude [uuid?])
  (:require [reagent.core :as r]
            [axiom-cljs.core :as ax])
  (:require-macros [axiom-cljs.macros :refer [defview defquery user]]))

;; Remove this before going to production...
(enable-console-print!)

(defview task-view [user]
  [:your-project/task user task ts]
  :store-in (r/atom nil)
  :order-by ts)

(defn edit-task [task-entry]
  (let [{:keys [task ts swap! del!]} task-entry]
    [:li {:key ts}
     [:input {:value task
              :on-change #(swap! assoc :task (.-target.value %))}]
     [:button {:on-click del!} "X"]]))

(defn task-list [host]
  (let [tasks (task-view host (user host))
        {:keys [add]} (meta tasks)]
    [:div
     [:ul
      (for [task tasks]
        (edit-task task))]
     [:button {:on-click #(add {:ts ((:time host))
                                :task ""})} "New Task"]]))

(def host (ax/default-connection r/atom))

(defn app []
  [:div
   [:p "Hi, " (user host)]
   (task-list host)])

(defn render []
  (let [elem (js/document.getElementById "app")]
    (when elem
      (r/render [app] elem))))

(render)
```

Then launch, in two separate shells: `lein figwheel` and `lein axiom run`.
Navigate your browser to http://localhost:3449/index.html?#?_identity=foo, and you're set.

# Of Mice and Men
In the previous tutorial we have celebrated facts.
Facts are the way we represent data in Axiom, and they are not very different from database records.
However, what makes facts unique is our ability to apply logic to them.

Traditional web applications follow a _Three-Tier Architecture (3TA)_, in which the state of the application is stored as a set of records in a database (the _data tier_),
And the logic for processing this data is code running in the _logic tier_.
The thrid tier is the _presentation tier_, consisting of the client.

The 3TA puts a lot of mental load on the logic-tier.
The logic tier is the "last frontier", guarding the "stupid" data tier (which stores data but does not know what needs to be done with it),
and the potentially malicious presentation tier.

Axiom addresses this concern by shifting some of the responsibilities between the different tiers.
Instead of having a "stupid" data tier, Axiom has a slightly smarter _information tier_, which stores facts _alongside rules_ that give them meaning.
This takes the "logic" out of the "logic tier", leaving us with a simpler _gateway tier_, only responsible for providing access control to the information tier.

As we saw in [tutorial 1](https://github.com/brosenan/axiom/wiki/Tutorial-1:-Writing-an-Axiom-Client),
we write the code that runs in the presentation tier.
This is not different than what you'll find in traditional web applications.

The difference is that in traditional applications a lot of code goes into the logic tier.
Here, however, the gateway and information tiers are part of Axiom.
We do not _program_ them for our application, at least not in the traditional sense.

Instead, we _deploy rules_ to the information tier.
Although these rules are in fact code, there is a subtle difference.

In his book "hitchhiker's guide to the galaxy", Douglas Adams writes about mice being behind the most intelligent creatures on Earth,
who actually built Earth as a sort of an experiment.

In his book he states that Humans tend to think of themselves as more intelligent than mice because,
among other things, they are able to perform scientific experiments and mice are merely used as test subjects.
However, mice use these experiments as part of their own experiment -- by influencing the results of these experiment.

In this comparison, Axiom is the Humans, and the rules provided by the application are the mice.
The rules are purely declarative, and like the mice, cannot do anything on their own.
But just like Humans perform tests on mice, Axiom consults rules to convert facts to query results.
By doing so, the rules can influence what Axiom does.

# A Gentle Introduction to Cloudlog
Cloudlog is a DSL that allows us to write rules for transforming facts into query results.
This is done through some form of [logic programming](https://en.wikipedia.org/wiki/Logic_programming).
If you are familiar with Prolog or [core.logic](https://github.com/clojure/core.logic) things may be somewhat familiar.
If not, no worries, I'll try to step slowly through things.

Our goal is to draw _conclusions_ out of facts.
Imagine we have the following facts in our `family` application:
- `[:family/parent "Aniken" "Lea"]`
- `[:family/parent "Lea" "Ben"]`

stating that Aniken is Lea's parent, and Lea is Ben's parent.

We may wish to draw the conclusion that Aniken is Ben's grandparent.
This can be done with a rule stating that for every `x`, `y` and `z`, if `x` is `y`'s parent and if `y` is `z`'s parent, then `x` is `z`'s parent.

With such a rule and the above two facts we can draw this conclusion.
However, there are two different strategies in which such a rule can be applied.

One strategy is to apply the rule when we wish to answer a question.
For example, when we are asked "Who Aniken's grandchildren are?" or "Who are Ben's granparents?".

An alternative way is to draw this conclusion when new information arrives.
For example, if we already know (since [Episode VI](http://www.imdb.com/title/tt0086190/))
that Aniken is Lea's parent and then we watch [Episode VII](http://www.imdb.com/title/tt2488496/) and learn that Lea is Ben's parent,
we don't need to wait until we are asked to draw this conclusion.
We can do it right then, and store the _fact_ that Aniken is Ben's grandfather.
This new fact is called a _derived fact_, as it is not stated by a user, but rather derived from other facts by the logic.
When when we are asked, we can draw the answer right away.

If you know Prolog or `core.logic`, you know that they do this kind of reasoning only when asked a question.
If you know [Datalog](https://en.wikipedia.org/wiki/Datalog), you may know that it (usually) performs its computation as data arrives.

Which approach is better?
This is a tough question.
Applying logic at update time will typically result in faster queries.
However, if we apply logic at update time we need to store the conclusion (the derived fact) in the database.
If we have many of them (the number of derived facts can sometimes be significantly greater than the number of raw facts on which they are based),
this can increase the cost of running the application significantly.

Because we do not want to decide on one single way to evaluate rules, Cloudlog defines two kinds of rules --
one that operates at update time and the other that operates at query time.

We will start the practical part of our tutorial with update-time rules, which we simply call _rules_.
(Query-time rules are called _clauses_, after [Horn Clauses](https://en.wikipedia.org/wiki/Horn_clause) used in Prolog).

# Let's Code! (and tests!)
Let's go back to the task application we started creating on the previous tutorial.

In a new shell, enter the project directory and type:
```
$ lein midje :autotest


======================================================================
Loading (perm.QmQodG29316hRLwuJVGpCP3CW7VCJEE5KTpK6ABDBDUT1H perm.QmWSUHFf5f7GdfmzQKyFQfZ6iGdfYbjj89enAcPLfkHPax perm.QmYANgLvtDmSc2PM5nJ2w2ZEHTs5R1tq71rW49LhnUX86P perm.QmNYKXgUt64cvXau5aNFqvTrjyU8hEKdnhkvtcUphacJaf your-project.core your-project.core-test)
All checks (3) succeeded.
[Completed at 18:20:10]
```
[Midje](https://github.com/marick/Midje) is a testing framework for Clojure, which takes a declarative approach, where tests are states as:
```Clojure
(fact
  (foo) => "bar")
```
The term `fact` here is unrelated to the logic facts we are using in Axiom.
This expression is a test that checks that the function `foo` returns the string `"bar"` when called without parameters.
The fat arrow (`=>`) makes this assertion look like a spec you would write in a document.
They chose the word "fact" for the top-level macro because if the test passes, it can be stated _as fact_ that `foo` returns `"bar"`.

The `:autotest` keyword tells `midje` to loop forever, listening to changes.
If one of the source files are modified, it will be reloaded and all affected tests will get executed again.

We will keep `midje` working on that shell and will turn to it whenever we make a change to our code or our tests,
to see if the tests pass or fail.
It will help us develop our logic [TDD](https://en.wikipedia.org/wiki/Test-driven_development)-style.

Open `test/your_project/core_test.clj` in your editor.
Remove everything but the `ns` declaration.
```Clojure
(ns your-project.core-test
  (:require [midje.sweet :refer :all]
            [your-project.core :refer :all]
            [cloudlog-events.testing :refer [scenario as emit query apply-rules]]))
```

Midje will now say that there are no tests to run.
```
======================================================================
Loading (your-project.core-test)
No facts were checked. Is that what you wanted?
[Completed at 18:31:55]
```

Just to see that you can, add one failing test:
```Clojure
(fact
  1 => 2)
```

You'll see the result immediately.
```
======================================================================
Loading (your-project.core-test)

FAIL at (core_test.clj:8)
    Expected: 2
      Actual: 1
FAILURE: 1 check failed.
[Completed at 18:33:36]
```

Now fix this test:
```Clojure
(fact
  1 => 1)
```

And see that it passes.
```
======================================================================
Loading (your-project.core-test)
All checks (1) succeeded.
[Completed at 18:34:44]
```

# Writing your First Scenario
Axiom comes with a [DSL just for testing application logic](http://axiom-clj.org/cloudlog-events.testing.html).
This DSL is based on the idea of a _scenario_.

A scenario is an isolated test environment that includes facts being emitted and queries beting, well, queried.

The `scenario` macro defines the scope of a scenario.
Replace the silly `1 => 1` with an empty scenario:
```Clojure
(fact
 (scenario))
```

```
======================================================================
Loading (your-project.core-test)
No facts were checked. Is that what you wanted?
[Completed at 18:39:58]
```

Because an application is collaborative, and gets inputs from multiple users,
a scenario can have multiple `as` clauses, where operations are being performed by / on behalf of users.

Let's say that `bob` wrote the task: `"Show @alice my app"`.
This can be simulated by the following scenario code:
```Clojure
(fact
 (scenario
  (as "bob"
      (emit [:your-project/task "bob" "Show @alice my app" 1000]))))
```
(recall the format of the `:your-project/task` fact we created in tutorial 1).

# A Little About Permacode
In the file `src/your_project/core.clj`, delete everything except the `ns` header and the `perm/pure` macro itself
(do remove everything inside it).
```Clojure
(ns your-project.core
  (:require [permacode.core :as perm]
            [perm.QmNYKXgUt64cvXau5aNFqvTrjyU8hEKdnhkvtcUphacJaf :as clg]))

(perm/pure)
```

Two things are worth mentioning here.
One is the wierd-looking namespace on the second line of the `:require` clause.
This is a [permacode](http://axiom-clj.org/permacode.html) namespace.
Permacode is part of Axiom.
Its name is derived from the term "permalink" (a URL that is guaranteed to always point to the same content),
but replaced _link_ with _code_.

A permacode expression is an expression that is guaranteed to _always evaluate to the same value_.
For example, a number is a valid permacode expression, whereas a function that returns the current time or gets input from the user is not.
As a matter of fact, permacode expressions are guaranteed to be _purely declarative_.

But not only changes in the environment (such as the current time) can cause code to behave differently.
Another thing that can change and cause an expression to evaluate to a different value is the code itself.

To make sure code changes do not effect permacode expressions, the only functions allowed in such expressions are a subset of Clojure's standard library,
and function defined in permacode modules.
Permacode trusts Clojure's standard library not to change the behavior of existing functions,
while permacode modules are named based on their content -- [the name is a hash of the value](https://en.wikipedia.org/wiki/Content-addressable_storage).
Therefore, if we modify our code, we will in fact create a new module _with a new name_, and the old module will still work the old way.

The permacode module we `:require` here was not accessible to Clojure when we created the project.
When preparing this project we ran `lein axiom deps`, which recursively fetched permacode modules needed by our code.

The `perm/pure` macro does an important part permacode's work.
It makes sure the code inside it conforms to a pure subset of Clojure.
Many parts of Clojure are not allows inside `prem/pure`, such as Java-interop and many non-pure functions in Clojure's standard library.
Fortunately, Clojure has enough pure functions and features.

Try to break `perm/pure`.
For example, try to define the following function inside it:
```Clojure
(perm/pure
 (defn foo []
   (println "foo")))
```

Midje will tell you you can't.
```
======================================================================
Loading (your-project.core your-project.core-test)
LOAD FAILURE for your-project.core
java.lang.Exception: symbols #{println} are not allowed, compiling:(your_project/core.clj:5:1)
FAILURE: 1 check failed.
[Completed at 19:14:26]
```

# Your First Rule
Imagine we want to tell `alice` that `bob` mentioned her in a task.
This may mean she is expected to do something...

We will do this in two steps.
First, we will create an (update-time) _rule_ for indexing tasks based on users mentioned in them,
and then we will create a (query-time) _clause_ for making the result of the rule available to queries.
