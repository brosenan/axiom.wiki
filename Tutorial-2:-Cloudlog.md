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

# Test First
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

Delete the function to make the file compile again.

# Your First Rule
Imagine we want to tell `alice` that `bob` mentioned her in a task.
This may mean she is expected to do something...

We will do this in two steps.
First, we will create an (update-time) _rule_ for indexing tasks based on users mentioned in them,
and then we will create a (query-time) _clause_ for making the result of the rule available to queries.

We will start by creating a failing test for the rule, and then write the rule itself.

In `core_test.clj`, update the scenario as follows:
```Clojure
(fact
 (scenario
  (as "bob"
      (emit [:your-project/task "bob" "Show @alice my app" 1000]))
  (apply-rules [:your-project.core/user-mentioned-in-task "alice"])
  => #{["bob" "Show @alice my app" 1000]}))
```
We added a call to `apply-rules`.
`apply-rules` applies all available update-time rules on the scerio's facts (one fact, in our case),
and eventually give us the derived facts that match the name and key we provided.

In this case, following the TDD tradition, we provided a name of a rule that _does not exist yet_,
so we expect the test to fail.
```
======================================================================
Loading (your-project.core-test)

FAIL at (core_test.clj:11)
    Expected: #{["bob" "Show @alice my app" 1000]}
      Actual: {:keys #{[:your-project/task "bob"] [:your-project.core/task-where-user-is-mentioned "alice"]}, :rules #{:your-project.core/task-where-user-is-mentioned :your-project.core/tasks-i-was-mentioned-in :your-project.core/tasks-i-wrote}}
FAILURE: 1 check failed.
[Completed at 19:34:46]
```

Look at the `Actual` value.
Instead of being an empty set (the testing library found no facts to match our description),
the library returns a map with some diagnostic information to help us diagnose this problem.
The `:keys` entry shows us what keys do exist (in our case, the one we emitted in the scenario and another one that still exists from the code we removed),
and the `:rules` entry shows us which rules take effect.
The rules shown here are "phantom rules" that exist from before we removed the pre-existing code.
If we restart Midje, they will go away.
```
$ lein midje :autotest

======================================================================
Loading (perm.QmQodG29316hRLwuJVGpCP3CW7VCJEE5KTpK6ABDBDUT1H perm.QmWSUHFf5f7GdfmzQKyFQfZ6iGdfYbjj89enAcPLfkHPax perm.QmYANgLvtDmSc2PM5nJ2w2ZEHTs5R1tq71rW49LhnUX86P perm.QmNYKXgUt64cvXau5aNFqvTrjyU8hEKdnhkvtcUphacJaf your-project.core your-project.core-test)

FAIL at (core_test.clj:11)
    Expected: #{["bob" "Show @alice my app" 1000]}
      Actual: {:keys #{[:your-project/task "bob"]}, :rules #{}}
FAILURE: 1 check failed.
[Completed at 19:44:41]
```

Now it's time to make the test pass, by defining the rule we specified in the test.
In `core.clj`, define an empty rule inside the `perm/pure` macro.
```Clojure
(perm/pure
 (clg/defrule user-mentioned-in-task [user author task ts]))
```

We used the [defrule](http://axiom-clj.org/cloudlog.html#defrule) macro (part of the Cloudlog DSL) to define a new rule.
This rule is named `user-mentioned-in-task` and has four data elements:
- `user` -- the user mentioned in the task,
- `author` -- the user who wrote the task,
- `task` -- the task text, and
- `ts` -- the task's timestamp.

Saving this will show you this not-so-friendly error message:
```
======================================================================
Loading (your-project.core your-project.core-test)
LOAD FAILURE for your-project.core
clojure.lang.ArityException: Wrong number of args (0) passed to: QmNYKXgUt64cvXau5aNFqvTrjyU8hEKdnhkvtcUphacJaf/defrule, compiling:(your_project/core.clj:5:1)
FAILURE: 1 check failed.
[Completed at 19:49:32]
```
This is the DSL's awkward way to telling us we're missing a piece.
The body of a `defrule` cannot be empty.
It has to at least have one element, which must be a mention of a fact.
```Clojure
(perm/pure
 (clg/defrule user-mentioned-in-task [user author task ts]
   [:your-project/task author task ts]))
```

Now what?
```
======================================================================
Loading (your-project.core your-project.core-test)
LOAD FAILURE for your-project.core
java.lang.Exception: Rule is insecure. :your-project/task is not checked., compiling:(your_project/core.clj:5:1)
FAILURE: 1 check failed.
[Completed at 19:55:03]
```

This is a better error message, but still requires some explanation.

## A Little About Access Control

Observant readers may have noticed that there is nothing special about the `name` field of the `:your-project/task` fact.
Nothing about this field says _this must be to the logged-in user_.

In fact, you can go to `src/your_project/core.cljs` (note the **s** in .clj**s**), and in `task-list` replace `(user host)` with `"NOT-ME"`:
```Clojure
(defn task-list [host]
  (let [tasks (task-view host "NOT-ME")
        {:keys [add]} (meta tasks)]
    [:div
     [:ul
      (for [task tasks]
        (edit-task task))]
     [:button {:on-click #(add {:ts ((:time host))
                                :task ""})} "New Task"]]))
```

Now look at the browser page that is open on the application.
You'll notice that while the tasks you had previously on the page are now gone,
you can still create new tasks that are (wrongly) attributed to user `NOT-ME`.

Change this back to get your old tasks.
```Clojure
(defn task-list [host]
  (let [tasks (task-view host (user host))
        {:keys [add]} (meta tasks)]
    [:div
     [:ul
      (for [task tasks]
        (edit-task task))]
     [:button {:on-click #(add {:ts ((:time host))
                                :task ""})} "New Task"]]))
```

A reasonable response in at this point can be **WHAT????**

So the short answer is that access control works in Axiom a bit differently than it works in other places
(to the slightly longer answer we will dedicate a tutorial in the near future).
Any user can create any fact.
This releaves the application from the need to specify access control rules ahead of time.

It's like the Internet.
Anyone can post anything.
You can't blame someone for posting that greep people from Mars are coming to get us all.
You can blame yourself if you take them seriously.

This is exactly the approach Axiom takes.
Clients can post whatever they want, but rules have the ability (and in some sense, the obligation),
to check who stated them and ignore those not made by the appropriate users.

To remind us to do this, the Cloudlog DSL made it a compilation error to have an "unchecked" fact in its body.
To fix this error, check the creator of this fact using the `clg/by` macro:
```Clojure
(perm/pure
 (clg/defrule user-mentioned-in-task [user author task ts]
   [:your-project/task author task ts] (clg/by author)))
```

Now we get a different compilation error message from Midje:
```
======================================================================
Loading (your-project.core your-project.core-test)
LOAD FAILURE for your-project.core
java.lang.Exception: symbols #{user} are not allowed, compiling:(your_project/core.clj:5:1)
FAILURE: 1 check failed.
[Completed at 20:18:58]
```

## Guards

This is equivalent to telling us that `user` is not defined.
In other words, `user`, one of the rule's parameters, does not have a source in the body.
We can fix this by _binding_ it to a value.
For example:
```Clojure
(perm/pure
 (clg/defrule user-mentioned-in-task [user author task ts]
   [:your-project/task author task ts] (clg/by author)
   (let [user "foo"])))
```

We used something we call a [guard](http://axiom-clj.org/cloudlog.html#guards).
Guards are similar to some forms in Clojure (`let`, in this case, but `for`, `when` and `when-not` are also supported).
Their syntax and semantics is similar to that in Clojure, but they are missing the body.

A Clojure `let` form has the syntax:
```Clojure
(let [bindings...]
  body)
```

But in the guard above we neglected the `body`.
The way to look at this is that the body is actually the rule's output.
We do not need to mention it because it is implied by the rule.
All we need to mention are the bindings -- what `user` is bound to.

Now our code compiles, but we returned to a failing test.
```
======================================================================
Loading (your-project.core your-project.core-test)

FAIL at (core_test.clj:11)
    Expected: #{["bob" "Show @alice my app" 1000]}
      Actual: {:keys #{[:your-project/task "bob"] [:your-project.core/user-mentioned-in-task "foo"]}, :rules #{:your-project.core/user-mentioned-in-task}}
FAILURE: 1 check failed.
[Completed at 20:22:23]
```

So what do we do about it?

The `let` guard gave _some_ value to `user`, but not the _correct one_.
The reality is that there can by any (natural) number of users mentioned in a task.
We therefore need a different guard: the `for` guard.

Like the `for` form in Clojure, the `for` guard binds variables to elements in collections.
In this case, we wish to bind `user` to all the user names of the form `@username` in the task, omitting the `@`.
We can extract them by using [re-seq](https://clojuredocs.org/clojure.core/re-seq), which provides a sequence of matches of a regular expression in a string.
```Clojure
(perm/pure
 (clg/defrule user-mentioned-in-task [user author task ts]
   [:your-project/task author task ts] (clg/by author)
   (for [match (re-seq #"@[a-zA-Z0-9]+" task)])
   (let [user (subs match 1)])))
```
We still use the `let` guard to calculate `user`, but now using the [subs](https://clojuredocs.org/clojure.core/subs) 
function to remove the first character (`@`) from the match.

Now our test passes.
```
======================================================================
Loading (your-project.core your-project.core-test)
All checks (1) succeeded.
[Completed at 20:37:41]
```

# Your First Clause
The rule we wrote will index task facts by users mentioned in these tasks.
However, it does not give clients the ability to query the results.
To make the results accessible to users, we will _define a clause_.

Clauses provide answers to _predicates_.
A predicate can be seen as a _kind of query_ that may be made.
Several clauses can contribute answers to a single predicate.
But in our case, our predicate: `:user-task` will only have one.

A predicate has the form:
```Clojure
[:some/name input parameters -> output parameters]
```

Unlike Prolog and `core.logic`, in which there is no distinction between input and output parameters,
Here we have strict directionality.
This is one of the siplifying assumptions we made in Axiom's design to allow low latency and high throughput.

## The Test
To the test, we will now add a `query` made by `alice` to see what tasks are related to her, expecting the task in which `bob` mentioned her.
```Clojure
(fact
 (scenario
  (as "bob"
      (emit [:your-project/task "bob" "Show @alice my app" 1000]))
  (apply-rules [:your-project.core/user-mentioned-in-task "alice"])
  => #{["bob" "Show @alice my app" 1000]}
  (as "alice"
      (query [:your-project/user-task "alice"])
      => #{["bob" "Show @alice my app" 1000]})))
```

Unlike `apply-rules`, which works regardless of a user, a `query` is made by a user.
We want to see that when `alice` checks her tasks she sees `bob`'s task.

The test fails, as expected, since the clause that is supposed to provide this information does not yet exist.
```
======================================================================
Loading (your-project.core-test)

FAIL at (core_test.clj:13)
    Expected: #{["bob" "Show @alice my app" 1000]}
      Actual: {:keys #{[:your-project/task "bob"] [:your-project/user-task? "unique-2"] [:your-project.core/user-mentioned-in-task "alice"]}, :rules #{:your-project.core/user-mentioned-in-task}}
FAILURE: 1 check failed.  (But 1 succeeded.)
[Completed at 21:39:50]
```

## The Clause
We will use [defclause](http://axiom-clj.org/cloudlog.html#defclause) to define our clause.

Place the following code inside the `perm/pure` block, after the rule definition of `user-mentioned-in-task`.
```Clojure
 (clg/defclause user-task-by-mention
   [:your-project/user-task user -> author task ts])
```

This is the head of a `defclause`.
It has a name that is of no much consequence, and a predicate template with input and output parameter names.

This will not compile, giving the following error message:
```
======================================================================
Loading (your-project.core your-project.core-test)
LOAD FAILURE for your-project.core
java.lang.Exception: symbols #{task ts author} are not allowed, compiling:(your_project/core.clj:5:1)
FAILURE: 1 check failed.
[Completed at 21:43:28]
```

This is to say, the output parameters are not bound.

So where can we take these values from? 
Luckily for us we have just the right rule that calculates these values.
```Clojure
 (clg/defclause user-task-by-mention
   [:your-project/user-task user -> author task ts]
   [user-mentioned-in-task user author task ts])
```
We use the rule `user-mentioned-in-task`, giving it our input parameter as the key (recall that the first argument to a fact is its key),
and getting the output arguments from it.

Now our test passes.
```
======================================================================
Loading (your-project.core your-project.core-test)
All checks (2) succeeded.
[Completed at 21:49:54]
```

But why did we define a rule, if a clause had to be written anyway to provide answer for our query?

The answer is that query-time is too late to start looking for tasks in which you are mentioned.
Kind-of like starting to dig a well when you're already thirsty.

In fact, the Cloudlog DSL will not allow you to write such inefficient clauses (or rules).
Try, for example, to replace the call to `user-mentioned-in-task` with its body:
```Clojure
 (clg/defclause user-task-by-mention
   [:your-project/user-task user -> author task ts]
   [:your-project/task author task ts] (clg/by author)
   (for [match (re-seq #"@[a-zA-Z0-9]+" task)])
   (let [user (subs match 1)]))
```

This will not compile, providing the following error message:
```
======================================================================
Loading (your-project.core your-project.core-test)
LOAD FAILURE for your-project.core
java.lang.Exception: variables #{author} are unbound in the key for :your-project/task, compiling:(your_project/core.clj:5:1)
FAILURE: 1 check failed.
[Completed at 22:02:23]
```

This is to say that when accessing `:your-project/task` we use a variable (`author`) we don't yet have a value for in the key.
This means that we cannot fetch the fact by key, and therefore we do not allow it.

By placing this logic in an update-time rule we make sure that when we make a query we already have all tasks indexed by whom they mention.

The complete `core.clj` file should look like this:
```Clojure
(ns your-project.core
  (:require [permacode.core :as perm]
            [perm.QmNYKXgUt64cvXau5aNFqvTrjyU8hEKdnhkvtcUphacJaf :as clg]))

(perm/pure
 (clg/defrule user-mentioned-in-task [user author task ts]
   [:your-project/task author task ts] (clg/by author)
   (for [match (re-seq #"@[a-zA-Z0-9]+" task)])
   (let [user (subs match 1)]))

 (clg/defclause user-task-by-mention
   [:your-project/user-task user -> author task ts]
   [user-mentioned-in-task user author task ts]))
```

# Deploying
So our logic works, or at least, passes its own unit-tests.
But does it really do what we want?
There is only one way to find out.

Before we can test it in the browser we must _deploy_ our code to the Axiom back-end.

Stop Midje (Ctrl+C), and type:
```
$ lein axiom deploy
Aug 30 2017 22:11:14:225 IDT [II] [rabbit] Binding queue migrator.core/clause-migrator to routing key f.65f37ab74f4c3fb697e980e25648895e153d79f7.#
Aug 30 2017 22:11:14:659 IDT [II] [rabbit] Binding queue database-event-storage to routing key f.#
Aug 30 2017 22:11:15:209 IDT [II] [rabbit] Publishing {:kind :fact, :name "axiom/perm-versions", :key "dev-6032860", :data [{your-project.core perm.QmbrcPrHSWTWjFVHFNagwy7rav8U.
......
Deployed a new version: dev-6032860
Add &_ver=dev-6032860  to your URL
```

At the end of the output you'll see instruction to add `&_ver=dev-` and some random number to your URL.
Follow this instruction (with the number you got from deploying).
Then refresh the browser.

The `_ver` parameter represents the version ID your session works against.
Axiom is able to work with different versions of the same application.
This can be useful for A/B testing, gradual rollout of features, etc.
In production, Axiom will hold a mapping between domain name to version ID, and will not need this parameter.
However, for development we need to tell Axiom which version we want it to consult.

Now make sure `lein figwheel` and `lein axiom run` are running (in two different shells).
Restart them if they are not.

Open `core.cljs` in the editor.
We want to change it to also show tasks assigned to a user.

First we need to [define a query](http://axiom-clj.org/axiom-cljs.macros.html#defquery).
A query is similar to a view, but it refers to a predicate, not a collection of facts.

After the definition of `task-view`, enter our query definition:
```Clojure
(defquery user-task-query [user]
  [:your-project/user-task user -> author task ts]
  :store-in (r/atom nil)
  :order-by ts)
```

This is very similar to our view definition, but refers to `user-task` and not `task`.

Now create a component function for listing the results:
```Clojure
(defn user-task-list [host]
  (let [tasks (user-task-query host (user host))]
    [:ul
     (for [{:keys [author task ts]} tasks]
       [:li {:key ts}
        author ": " task])]))
```
and add this component to the `app`:
```Clojure
(defn app []
  [:div
   [:p "Hi, " (user host)]
   (task-list host)
   (user-task-list host)])
```

Save the file.

At this point it should look like this:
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

(defquery user-task-query [user]
  [:your-project/user-task user -> author task ts]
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

(defn user-task-list [host]
  (let [tasks (user-task-query host (user host))]
    [:ul
     (for [{:keys [author task ts]} tasks]
       [:li {:key ts}
        author ": " task])]))

(def host (ax/default-connection r/atom))

(defn app []
  [:div
   [:p "Hi, " (user host)]
   (task-list host)
   (user-task-list host)])

(defn render []
  (let [elem (js/document.getElementById "app")]
    (when elem
      (r/render [app] elem))))

(render)
```

After Figwheel manages to to update the page, add a task like: `Ask @foo for help` (assuming you are "authenticated" as user `foo`).
You should see this task listed below the "New Task" button.

![ask foo for help](https://raw.githubusercontent.com/brosenan/axiom/master/template/ask-foo-for-help.png)

As you edit this task you should see the line below updating.
If you edit the `@foo` to something else, you'll see it disappear right away, and come back once you restore it.

Try to mention some other user, and then "log in" as that other user (change the `_identity` value in the URL to another name and refresh).
Try mentioning multiple users and see that they can all see this task.

# Conclusion
In this (very long) tutorial we have coverted many topics:
- The concept of defining declarative rules as an alternative to providing an imperative implementation.
- The choice between (update-time) rules and (query-time) clauses.
- Permacode -- a module system that guarantees that expressions always evaluate to the same thing.
- Axiom's liberal approach to integrity: Anyone can post anything, but rules choose whom to believe.
- Queries -- client-side abstraction that gives access to results of applying the logic.

In the next tutorial we will dive deeper into the Axiom's access control features, to see how integrity and confidentiality are specified in a declarative manner.
