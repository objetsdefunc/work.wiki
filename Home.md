# Expert to Expert: Rich Hickey and Brian Beckman - Inside Clojure

https://www.youtube.com/watch?v=wASCH_gPnDw
- Intro to Clojure
  - Concurrency
- Persistent Data Structures
  - Undo!
-  Clojure is a response to building big multi-threaded systems using OO
   - https://youtu.be/wASCH_gPnDw?t=2243
   - Talks about the problems
   - Identity and value
   - Immutable objects fix this (where they can be used obviously)
      - But why use mutable objects except with regard to I/O (UI, Storage, etc.)? And Clojure still has to do I/O, right?
         - Haskell video - box that gets hot
   - (KH quadrant diagram)
   - Observables!!
      - https://youtu.be/wASCH_gPnDw?t=3095


# Modeling in the age of Agility

https://vimeo.com/8235717

![](https://github.com/objetsdefunc/work/blob/main/KH.JPG)

- Modelling
   - Quite "abstract", but for me that's not an insult
   - Not practical? But practice can't be divorced from theory (Chesterton?)
   - There's no substitute for thinking
   - Jackson Requirements book
   - The benefit is in the -ing, the model-ing, not so much the model (diagram)
   - Ubiquitous Language is also about the discussion, the thrashing out of the shared (mis)understanding


# Webcast: Asynchronous Programming Demystified

https://www.youtube.com/watch?v=k81OaT_P6K0

![](https://github.com/objetsdefunc/work/blob/main/async.JPG)

- Concurrency! (Doing more than one thing at once - kinda)
   - async/await specifically (TAP)
   - Asynchronous (I/O, Events)
   - Parallelism (CPU-bound)
   - Nothing to do with threads
   - Concurrency (not standard)
      - Parallelism (More than one thing at a time using threads)
      - Asynchrony (Release the thread, don't block)
   - The whole point is it's clean, it's normal, no callbacks
