#Class DefaultAsyncResult
Package [io.zatarox.vertx.async](README.md)<br>

> *java.lang.Object* > [DefaultAsyncResult](DefaultAsyncResult.md)

All implemented interfaces :
> *io.vertx.core.AsyncResult*<>




##Summary
####Constructors
| Visibility | Signature |
| --- | --- |
| **public** | [DefaultAsyncResult](#defaultasyncresultthrowable-t)(*java.lang.Throwable* cause, *java.lang.Object* result) |

####Methods
| Type and modifiers | Method signature |
| --- | --- |
| **public** *java.lang.Throwable* | [cause](#cause)() |
| **public static** *io.vertx.core.AsyncResult*<> | [fail](#failthrowable)(*java.lang.Throwable* cause) |
| **public static** *io.vertx.core.AsyncResult*<> | [fail](#failasyncresult)(*io.vertx.core.AsyncResult*<?> result) |
| **public** **boolean** | [failed](#failed)() |
| **public** *java.lang.Object* | [result](#result)() |
| **public static** *io.vertx.core.AsyncResult*<> | [succeed](#succeedt)(*java.lang.Object* result) |
| **public static** *io.vertx.core.AsyncResult*<*java.lang.Void*> | [succeed](#succeed)() |
| **public** **boolean** | [succeeded](#succeeded)() |

---


##Constructors
####DefaultAsyncResult(Throwable, T)
> 


---


##Methods
####cause()
> 


---

####fail(Throwable)
> 


---

####fail(AsyncResult<?>)
> 


---

####failed()
> 


---

####result()
> 


---

####succeed(T)
> 


---

####succeed()
> 


---

####succeeded()
> 


---

---

[![Marklet](https://img.shields.io/badge/Generated%20by-Marklet-green.svg)](https://github.com/Faylixe/marklet)