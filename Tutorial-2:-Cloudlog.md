In the [previous tutorial](https://github.com/brosenan/axiom/wiki/Tutorial-1:-Writing-an-Axiom-Client) we saw how to use Axiom to store _facts_ and share them across clients.
In this tutorial we will learn how to add logic rules that are applied on the server.

To begin this tutorial you will need a project as described you'll find it at the end of [Tutorial 1](https://github.com/brosenan/axiom/wiki/Tutorial-1:-Writing-an-Axiom-Client).
If you do not have such a project, do the following:
```
$ lein new axiom-clj your-project
$ cd your-project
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
