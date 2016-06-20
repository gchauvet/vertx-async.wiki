#Class FlowsAsync
Package [io.zatarox.vertx.async](README.md)<br>

> *java.lang.Object* > [FlowsAsync](FlowsAsync.md)






##Summary
####Methods
| Type and modifiers | Method signature |
| --- | --- |
| **public static** **void** | [forever](#foreververtx-consumer-handler)(*io.vertx.core.Vertx* instance, *java.util.function.Consumer*<*io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>>> task, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>> handler) |
| **public static** **void** | [retry](#retryvertx-consumer-long-handler)(*io.vertx.core.Vertx* instance, *java.util.function.Consumer*<*io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>>> task, **long** times, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>> handler) |
| **public static** **void** | [series](#seriesvertx-collection-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<*java.util.function.Consumer*<*io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>>>> tasks, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.List*<>>> handler) |
| **public static** **void** | [waterfall](#waterfallvertx-iterable-handler)(*io.vertx.core.Vertx* instance, *java.lang.Iterable*<*java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>>>> tasks, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<?>> handler) |

---


##Methods
####forever(Vertx, Consumer<Handler<AsyncResult<T>>>, Handler<AsyncResult<T>>)
> Calls the asynchronous function  with a callback parameter
 that allows it to call itself again, in series, indefinitely. If an error
 is passed to the callback then  is called with the error,
 and execution stops, otherwise it will never be called.

> **Parameters**
* instance : Define Vertx instance.
* task : A function to call repeatedly.
* handler : when  passes an error to it's callback, this
 function will be called, and execution stops.


---

####retry(Vertx, Consumer<Handler<AsyncResult<T>>>, long, Handler<AsyncResult<T>>)
> Attempts to get a successful response from  no more than
  times before returning an error. If the task is successful,
 the  will be passed the result of the successful task. If
 all attempts fail, the callback will be passed the error and result (if
 any) of the final attempt.

> **Parameters**
* instance : Define Vertx instance.
* task : A function which receives two arguments: (1) a `callback(err,
 result)` which must be called when finished, passing  (which
 can be ) and the  of the function's execution,
 and (2) a  object, containing the results of the
 previously executed functions (if nested inside another control flow).
* times : The number of attempts to make before giving up.
* handler : An optional callback which is called when the task has
 succeeded, or after the final failed attempt. It receives the 
 and  arguments of the last attempt at completing the
 .


---

####series(Vertx, Collection<Consumer<Handler<AsyncResult<T>>>>, Handler<AsyncResult<List<T>>>)
> Run the functions in the  collection in series, each one
 running once the previous function has completed. If any functions in the
 series pass an error to its callback, no more functions are run, and
  is immediately called with the value of the error.
 Otherwise,  receives an array of results when
  have completed.

 It is also possible to use an object instead of an array. Each property
 will be run as a function, and the results will be passed to the final
  as an object instead of an array.

> **Parameters**
* instance : Define Vertx instance.
* tasks : A collection containing functions to run, each function is
 passed a  it must call on completion with an optional
 error and an optional  value.
* handler : An optional handler to run once all the functions have
 completed. This function gets a results array (or object) containing all
 the result arguments passed to the  handlers.


---

####waterfall(Vertx, Iterable<BiConsumer<I, Handler<AsyncResult<O>>>>, Handler<AsyncResult<?>>)
> Runs the  array of functions in series, each passing their
 results to the next in the array. However, if any of the 
 pass an error to their own callback, the next function is not executed,
 and the main  is immediately called with the error.

> **Parameters**
* instance : Define Vertx instance.
* tasks : An array of functions to run, each function is passed with
 previously computed result thougth the .
* handler : Handler to run once all the functions have completed. This
 will be passed the results of the last task's callback.


---

---

[![Marklet](https://img.shields.io/badge/Generated%20by-Marklet-green.svg)](https://github.com/Faylixe/marklet)