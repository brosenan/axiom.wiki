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
