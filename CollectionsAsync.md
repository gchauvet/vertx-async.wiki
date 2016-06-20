#Class CollectionsAsync
Package [io.zatarox.vertx.async](README.md)<br>

> *java.lang.Object* > [CollectionsAsync](CollectionsAsync.md)






##Summary
####Methods
| Type and modifiers | Method signature |
| --- | --- |
| **public static** **void** | [concat](#concatvertx-collection-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> iterable, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Collection*<>>>> consumer, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Collection*<>>> handler) |
| **public static** **void** | [detect](#detectvertx-collection-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> collection, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Boolean*>>> function, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>> handler) |
| **public static** **void** | [each](#eachvertx-collection-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> iterable, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Void*>>> consumer, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Void*>> handler) |
| **public static** **void** | [each](#eachvertx-map-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Map*<, > iterable, *java.util.function.BiConsumer*<*org.javatuples.KeyValue*<, >, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Void*>>> consumer, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Void*>> handler) |
| **public static** **void** | [every](#everyvertx-collection-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> collection, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Boolean*>>> function, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Boolean*>> handler) |
| **public static** **void** | [filter](#filtervertx-collection-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> iterable, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Boolean*>>> consumer, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Collection*<>>> handler) |
| **public static** **void** | [map](#mapvertx-list-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.List*<> iterable, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>>> consumer, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Collection*<>>> handler) |
| **public static** **void** | [reduce](#reducevertx-collection-o-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> collection, *java.lang.Object* memo, *java.util.function.BiConsumer*<*org.javatuples.Pair*<, >, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>>> function, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>> handler) |
| **public static** **void** | [reject](#rejectvertx-collection-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> iterable, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Boolean*>>> consumer, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Collection*<>>> handler) |
| **public static** **void** | [some](#somevertx-collection-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> collection, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Boolean*>>> function, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.lang.Boolean*>> handler) |
| **public static** **void** | [sort](#sortvertx-collection-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> iterable, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Collection*<>>> handler) |
| **public static** **void** | [sort](#sortvertx-collection-comparator-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> iterable, *java.util.Comparator*<> comparator, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Collection*<>>> handler) |
| **public static** **void** | [transform](#transformvertx-collection-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Collection*<> iterable, *java.util.function.BiConsumer*<, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<>>> consumer, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Collection*<>>> handler) |
| **public static** **void** | [transform](#transformvertx-map-biconsumer-handler)(*io.vertx.core.Vertx* instance, *java.util.Map*<, > iterable, *java.util.function.BiConsumer*<*org.javatuples.KeyValue*<, >, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*org.javatuples.KeyValue*<, >>>> consumer, *io.vertx.core.Handler*<*io.vertx.core.AsyncResult*<*java.util.Map*<, >>> handler) |

---


##Methods
####concat(Vertx, Collection<I>, BiConsumer<I, Handler<AsyncResult<Collection<O>>>>, Handler<AsyncResult<Collection<O>>>)
> Applies  to each item in ,
 concatenating the results. Returns the concatenated list. The
 s are called in parallel, and the results are
 concatenated as they return. There is no guarantee that the results array
 will be returned in the original order of  passed to
 the  function.

> **Parameters**
* instance : Define Vertx instance.
* iterable : A collection to iterate over.
* consumer : 
* handler : 


---

####detect(Vertx, Collection<T>, BiConsumer<T, Handler<AsyncResult<Boolean>>>, Handler<AsyncResult<T>>)
> Returns the first value in  that passes an async truth
 test. The  is applied in parallel, meaning the first
 iteratee to return  will fire the detect 
 with that result. That means the result might not be the first item in
 the original  (in terms of order) that passes the test.

> **Parameters**
* instance : Define Vertx instance.
* collection : A collection to iterate over.
* function : A truth test to apply to each item in .
 The iteratee is passed a  which must be called with a
 boolean argument once it has completed.
* handler : A callback which is called as soon as any iteratee returns
 , or after all the  functions have finished.
 Result will be the first item in the array that passes the truth test
 (function) or the value  if none passed.


---

####each(Vertx, Collection<T>, BiConsumer<T, Handler<AsyncResult<Void>>>, Handler<AsyncResult<Void>>)
> Applies the function  to each item in ,
 in parallel. The  is called with an item from the list,
 and a callback when it has finished. If the  passes an
 error to its , the main  (for the
  function) is immediately called with the error.

 Note, that since this function applies  to each item in
 parallel, there is no guarantee that the consumer functions will complete
 in order.

> **Parameters**
* instance : The Vertx instance to use.
* iterable : A collection to iterate over.
* consumer : A function to apply to each item in . The
 iteratee is passed a  which must be called once it has
 completed. If no error has occurred, the  should be run
 without arguments or with an explicit  argument. The array
 index is not passed to the consumer. If you need the index, use
 .
* handler : A callback which is called when all 
 functions have finished, or an error occurs.


---

####each(Vertx, Map<K, V>, BiConsumer<KeyValue<K, V>, Handler<AsyncResult<Void>>>, Handler<AsyncResult<Void>>)
> Like , except that it passes the tuple key/value as argument
 to the consumer.

> **Parameters**
* instance : The Vertx instance to use.
* iterable : A collection to iterate over.
* consumer : A function to apply to each item in . The
  is the item's key. The iteratee is passed a 
 which must be called once it has completed. If no error has occurred, the
 callback should be run without arguments or with an explicit 
 argument.
* handler : A callback which is called when all 
 functions have finished, or an error occurs.


---

####every(Vertx, Collection<T>, BiConsumer<T, Handler<AsyncResult<Boolean>>>, Handler<AsyncResult<Boolean>>)
> Returns  if every element in  satisfies an
 async test. If any iteratee call returns , the main
  is immediately called.

> **Parameters**
* instance : Define Vertx instance.
* collection : A collection to iterate over.
* function : A truth test to apply to each item in the collection in
 parallel.
* handler : A callback which is called after all the {code collection}
 functions have finished. Result will be either  or
  depending on the values of the async tests.


---

####filter(Vertx, Collection<T>, BiConsumer<T, Handler<AsyncResult<Boolean>>>, Handler<AsyncResult<Collection<T>>>)
> Returns a new collection of all the values in  which pass
 an async truth test. This operation is performed in parallel, but the
 results array will be in the same order as the original.

> **Parameters**
* instance : Define Vertx instance.
* iterable : A collection to iterate over.
* consumer : A truth test to apply to each item in .
 The  is passed a , which must be called
 with a boolean argument once it has completed.
* handler : A callback which is called after all the 
 functions have finished.


---

####map(Vertx, List<I>, BiConsumer<I, Handler<AsyncResult<O>>>, Handler<AsyncResult<Collection<O>>>)
> Produces a new collection of values by mapping each value in
  through the  function. The
  is called with an item from  and a
 callback for when it has finished processing. Each of these callback
 takes 2 arguments: an , and the transformed item from
 . If  passes an error to its callback,
 the main  (for the  function) is immediately
 called with the error.

 Note, that since this function applies the  to each item
 in parallel, there is no guarantee that the  functions
 will complete in order. However, the results array will be in the same
 order as the original .

> **Parameters**
* instance : Define Vertx instance.
* iterable : A collection to iterate over.
* consumer : A function to apply to each item in . The
 iteratee is passed a  which must be called once it has
 completed with an error and a transformed item. Invoked with (item,
 callback).
* handler : A callback which is called when all 
 functions have finished, or an error occurs. Results is a List of the
 transformed items from the .


---

####reduce(Vertx, Collection<I>, O, BiConsumer<Pair<I, O>, Handler<AsyncResult<O>>>, Handler<AsyncResult<O>>)
> Reduces  into a single value using an async
  to return each successive step.  is the
 initial state of the reduction. This function only operates in series.

 This function is for situations where each step in the reduction needs to
 be async; if you can get the data before reducing it, then it's probably
 a good idea to do so.

> **Parameters**
* instance : Define Vertx instance.
* collection : A collection to iterate over.
* memo : Initial state of the reduction.
* function : A function applied to each item in the array to produce
 the next step in the reduction. The  is passed a
  which accepts an optional error as its first argument,
 and the state of the reduction as the second. If an error is passed to
 the callback, the reduction is stopped and the main  is
 immediately called.
* handler : 


---

####reject(Vertx, Collection<T>, BiConsumer<T, Handler<AsyncResult<Boolean>>>, Handler<AsyncResult<Collection<T>>>)
> The opposite of . Removes values that pass an 
 truth test.

> **Parameters**
* instance : Define Vertx instance.
* iterable : A collection to iterate over.
* consumer : A falsy test to apply to each item in .
 The  is passed a , which must be called
 with a boolean argument once it has completed.
* handler : A callback which is called after all the 
 functions have finished.


---

####some(Vertx, Collection<T>, BiConsumer<T, Handler<AsyncResult<Boolean>>>, Handler<AsyncResult<Boolean>>)
> Returns  if at least one element in the 
 satisfies an async test. If any iteratee call returns , the
 main  is immediately called.

> **Parameters**
* instance : Define Vertx instance.
* collection : A collection to iterate over.
* function : A truth test to apply to each item in the array in
 parallel.
* handler : A callback which is called as soon as any iteratee returns
 , or after all the iteratee functions have finished. Result
 will be either  or  depending on the values of
 the async tests.


---

####sort(Vertx, Collection<T>, Handler<AsyncResult<Collection<T>>>)
> Sorts a list by the results of running each  value
 through the internal comparator.

> **Parameters**
* instance : Define Vertx instance.
* iterable : A collection to iterate over.
* handler : A callback which is called after all the `iteratee`
 functions have finished, or an error occurs. Results is the items from
 the original  sorted by the values returned by the
 `iteratee` calls.


---

####sort(Vertx, Collection<T>, Comparator<T>, Handler<AsyncResult<Collection<T>>>)
> Sorts a list by the results of running each  value
 through an async .

> **Parameters**
* instance : Define Vertx instance.
* iterable : A collection to iterate over.
* comparator : A function used as comparator.
* handler : A callback which is called after all the `iteratee`
 functions have finished, or an error occurs. Results is the items from
 the original  sorted by the values returned by the
 `iteratee` calls.


---

####transform(Vertx, Collection<I>, BiConsumer<I, Handler<AsyncResult<O>>>, Handler<AsyncResult<Collection<O>>>)
> A relative of . Takes a Collection, and iterates over each
 element in series, each step potentially mutating an 
 value. The type of the accumulator defaults to the type of collection
 passed in.

> **Parameters**
* instance : Define Vertx instance.
* iterable : A collection to iterate over.
* consumer : A function applied to each item in the collection that
 potentially modifies the accumulator. The  is passed a
 . If an error is passed to the callback, the transform is
 stopped and the main  is immediately called with the
 error.
* handler : A callback which is called after all the 
 functions have finished. Result is the transformed accumulator.


---

####transform(Vertx, Map<K, V>, BiConsumer<KeyValue<K, V>, Handler<AsyncResult<KeyValue<T, R>>>>, Handler<AsyncResult<Map<T, R>>>)
> A relative of . Takes a Map, and iterates over each element
 in series, each step potentially mutating an  value.
 The type of the accumulator defaults to the type of collection passed in.

> **Parameters**
* instance : Define Vertx instance.
* iterable : A collection to iterate over.
* consumer : A function applied to each item in the collection that
 potentially modifies the accumulator. The  is passed a
 . If an error is passed to the callback, the transform is
 stopped and the main  is immediately called with the
 error.
* handler : A callback which is called after all the 
 functions have finished. Result is the transformed accumulator.


---

---

[![Marklet](https://img.shields.io/badge/Generated%20by-Marklet-green.svg)](https://github.com/Faylixe/marklet)