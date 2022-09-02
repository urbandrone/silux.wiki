# Silux documentation

### Table of contents

* [Basics](#basics)
* [Core](#core)
  * [Signals](#signals)
  * [Stores](#stores)
  * [Views](#views)
  * [Connect](#connect)
* [Addons](#addons)
  * [Effects](#effects)
  * [Router](#router)  

------

## Basics

Silux implements the Flux architecture with a centralized store that incorporates the dispatcher. This means that signals are dispatched to the store directly through a store's `dispatch` method, invoking a state transition via an `update` function (a reducer: `(state, signal, dispatch) -> state`). Whenever the state changes, the store notifies views which have subscribed via it's `subscribe` method about the changed state.

This documentation gives an in depth overview about the way silux is build and intended to be used. Don't worry, you usually don't need to work with all things described directly. The main pattern when using silux is:

* Define a (set of) signal(s)
* Define a (combination of) update function(s)
* Define a (set of) view function(s) that create(s) a virtual DOM tree

To setup an application and run it:

* Create a store with an initial state and the (combined) update function(s)
* Connect the store, the view function and a DOM node
* Run the app

In pseudo code:
```lisp
; # = placeholder
(defsum signal ((:type-a x)
                (:type-b y z)))

(defun update (state sign dispatch)
  #NEW-STATE#)

(defun view ({state} dispatch)
  #VDOM#)

(defvar *run* (silux-connect
                (silux-store #INITIAL-STATE# update)
                (hash :el #HTMLElement#
                      :view view)))

(*run*)
```

All essentials to accomplish the tasks described above are included 🔋🔋🔋

------

## Core

### Signals

Signals are used to pass information into a store about in which ways state should be transformed. The signal does not change the state itself, it just _communicates an intent_ to the store which then reacts to that intent (or it even might _not_ react). Updating the state and then broadcasting a changed state is the task of the store.

You are free to decide what you use as signals in your application. In a very simple case, you might just use strings that describe what action to perform, for more complex problems you might want to use a more structured solution like `(hash)` structures or tagged sum types via `(defsum)`.

Main functions:  
`none`

### Stores

The stores are the main building block in silux, acting as subscribable state (may be any value) containers that can take incomings signals via their `dispatch` method as well as publishing their contained state to subscriber functions added via `subscribe`. Subscriber functions receive a `(hash :state state)` like structure where the `:state` field contains whatever value is stored. It is common that this object is extended via `plugins`.

Main functions:  
```
silux-store :: (a, Update, List Plugin) -> Store a Update
where
  Plugin = Store a Update -> Store' a Update
  Update = (a, Signal, Dispatch) -> a'
  Dispatch = Signal -> ()
  Signal = any
  a = any
```

```
silux-fold-updates :: (&rest Update) -> Update
where
  Update = (a, Signal, Dispatch) -> a'
  Dispatch = Signal -> ()
  Signal = any
  a = any
```

Example:  
```lisp
;; A simple counter update function. Note the dispatch
;; parameter (unused), which allows to dispatch signals
;; asynchronously to the store
(defun update (state signal dispatch)
  (match-sum signal ((:incr ()
                      (+ state 1)))))

;; Stands in for a view function that produces a virtual
;; DOM tree
(defun log-state ({state})
  (.log console state))

(defvar *counter* (silux-store 0 update))

(.get-state *counter*)              ; => 0
(.dispatch *counter* (signal.incr)) ; => *counter*
(.get-state *counter*)              ; => 1
(.subscribe *counter* log-state)    ; => *counter*
(.dispatch *counter* (signal.incr)) ; => *counter*, logs 2
(.get-state *counter*)              ; => 2
(.notify *counter*)                 ; => *counter*, logs 2
```

### Views

View functions in Silux are pure functions that take a store's `StateCollection` and an `emit` function and produce a virtual DOM tree as a result.

Main functions:  
```
h :: (Tagname, Props, &rest String|VDOM) -> VDOM
where
  Tagname = String
  Props = Snabbdom Properties
  VDOM = Snabbdom VNode
```

Example:  
```lisp
(defun view ({state} emit)
  (h "div" (hash :props (hash :id "app"
                              :class-name "container")
                 :dataset (hash :foo "bar")
                 :on (hash :click (#>
                                    (.log console
                                          "clicked!"))))
    (h "h1" (hash) "Hello, Silux!")))
```

> **Macros**  
> _Silux ships a predefined macro file that includes macro definitions of most HTML elements as well as a general utility macro for elements that are missing. If you are a Sibilisp or Sibilant user, you can include the macro file and get a JSX like experience when writing your view code(s) without having to setup JSX processing in your build chain._ 🤩
```lisp
(include "silux/macros")
(import-namespace silux)

(defun view ({state} emit)
  ;; Look ma', no JSX
  ($div (:id "app"
         :class "container"
         :data-foo "bar"
         :onclick (#> (.log console "clicked!")))
    ($h1 () "Hello, Silux!")))
```
_Yep, this creates the same structure like the snippet above that uses `(h)`_

You will find a [list of supported elements](#element-macros) at the end of this documentation.

### Connect

To wire everything up, use `silux-connect`. It takes a store and one to many `(hash :el :view)` structures. The `:el` field has to point to an existing `HTMLElement` and the `:view` field has to reference a virtual DOM creating function (read: a `view` function). `silux-connect` then wires everything up so that state changes get propagated to all connected views.

Main functions:  
```
silux-connect :: (Store a Update, &rest ViewPairing) ->
                 (&optional Signal) ->
                 nil
where
  ViewPairing = (hash :el HTMLElement :view ViewFunction)
  ViewFunction = ((hash :state any), Dispatch) -> VDOM
  Update = ((a, Signal, Dispatch) -> a')
  Dispatch = (Signal -> ())
  Signal = any
  a = any
```

Example:
```lisp
(defvar *run*)
```

------

## Addons

### Effects

For certain tasks you might want to run a side effect on certain incoming signals and later dispatch follow-up signals when data that was earlier missing is available. One example for that scenario is an XMLHttpRequest to a server. However, you also want to have a more concise `update` function by _not_ calling the `dispatch` function inside of it.

Silux has you covered: By utilizing the `with-effects` function when returning a new state, you are free to run various side effects after the DOM tree has been updated. This includes things like the above mentioned HTTP communication, but also stuff like logging or persisting information in - for example - the `LocalStorage`.

Main functions:  
```
with-effects :: (a, EffectFactory) -> EffectfulStoreState
where
  EffectFactory = (&optional Config) -> ((Dispatch, a) -> any)
  Dispatch = Signal -> ()
  Config = any
  a = any
```

Example:
```lisp
;; a simple effect function that logs
;; the next state to the console. however,
;; notice the existance of dispatch, which
;; allows to dispatch actions into the store.
;; note that you should not modify the state in an
;; effect (doing so leads to unspecified behaviour)
(defun log-fx (topic)
  (#(dispatch state)
    (.log console topic state)))

(defun update (state signal)
  (with-effects (+ state 1)
                (log-fx "changed state")))
```

------

### Router

> ⚠️ _The router functions are highly experimental and the API is in flux_

Main functions:  
`silux-router`, `silux-router-plugin`,   
`go-route`, `resolve-route`

Example:
```lisp
;; TBD
```

------

### Element macros

This table lists all macros for element creation inside `silux/macros`.

| Element | Macro |
| ------- | ----- |
| `<main>` | `($main)` |
| `<section>` | `($section)` |
| `<aside>` | `($aside)` |
| `<article>` | `($article)` |
| `<header>` | `($header)` |
| `<footer>` | `($footer)` |
| `<nav>` | `($nav)` |
| `<menu>` | `($menu)` |
| `<ul>` | `($ul)` |
| `<ol>` | `($ol)` |
| `<li>` | `($li)` |
| `<div>` | `($div)` |
| `<table>` | `($table)` |
| `<thead>` | `($thead)` |
| `<tbody>` | `($tbody)` |
| `<tr>` | `($tr)` |
| `<th>` | `($th)` |
| `<td>` | `($td)` |
| `<h1>` | `($h1)` |
| `<h2>` | `($h2)` |
| `<h3>` | `($h3)` |
| `<h4>` | `($h4)` |
| `<h5>` | `($h5)` |
| `<h6>` | `($h6)` |
| `<p>` | `($p)` |
| `<span>` | `($span)` |
| `<strong>` | `($strong)` |
| `<em>` | `($em)` |
| `<sup>` | `($sup)` |
| `<sub>` | `($sub)` |
| `<br>` | `($br)` |
| `<hr>` | `($hr)` |
| `<form>` | `($form)` |
| `<button>` | `($button)` |
| `<label>` | `($label)` |
| `<input>` | `($input)` |
| `<output>` | `($output)` |
| `<select>` | `($select)` |
| `<textarea>` | `($textarea)` |
| `<fieldset>` | `($fieldset)` |
| `<legend>` | `($legend)` |
| `<img>` | `($img)` |
| `<picture>` | `($picture)` |
| `<figure>` | `($figure)` |
| `<figcaption>` | `($figcaption)` |
| `<canvas>` | `($canvas)` |
| `<video>` | `($video)` |
| `<audio>` | `($audio)` |
| `<source>` | `($source)` |
| `<track>` | - planned - |
| `<address>` | - planned - |
| `<blockquote>` | - planned - |
| `<dl>` | - planned - |
| `<dt>` | - planned - |
| `<dd>` | - planned - |
| `<dfn>` | - planned - |
| `<pre>` | - planned - |
| `<code>` | - planned - |
| `<abbr>` | - planned - |
| `<bdi>` | - planned - |
| `<bdo>` | - planned - |
| `<cite>` | - planned - |
| `<data>` | - planned - |
| `<rp>` | - planned - |
| `<rt>` | - planned - |
| `<kbd>` | - planned - |
| `<mark>` | - planned - |
| `<ruby>` | - planned - |
| `<small>` | - planned - |
| `<b>` | - planned - |
| `<i>` | - planned - |
| `<s>` | - planned - |
| `<u>` | - planned - |
| `<q>` | - planned - |
| `<samp>` | - planned - |
| `<time>` | - planned - |
| `<var>` | - planned - |
| `<wbr>` | - planned - |
| `<map>` | - 🚫 - |
| `<area>` | - 🚫 - |