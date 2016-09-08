# waltz

A simple, portable music theory DSL.

## The Idea

This whole thing started when I decided to make [a music theory library for Clojure](https://github.com/daveyarwood/music-theory) because there wasn't already one I could contribute to. Then I went to Vancouver and met and talked to a fellow musician/programmer, who made the interesting point that it's kind of a bummer that to codify domain knowledge like this into something programmers can use, you are kind of forced to choose a language, and then if you want to port it to another language, you have to reimplement your library in that language, and then you have to keep them in sync, etc. We started brainstorming ways to make a music theory library that could be portable between programming languages.

My first thought was that this could be a "lowest common denominator" kind of thing that higher-level languages could use. My thought was that maybe it could be a C library. [I've taken a stab at that, too](https://github.com/daveyarwood/libmusictheory) and I think it's kind of an interesting idea, but the downside is that it's not always easy to use C libraries in another programming language. For example, the native dependencies story in Java is not very good. And then there's the issue of writing and maintaining C code that is cross-platform compatible.

Some time later, I was talking with a few of my coworkers about the pros and cons of "cross-platform programming languages." It started as a minor argument about the conditional compilation feature of Clojure 1.7.0+, which can conditionally compile Clojure code to either Java bytecode or JavaScript, but can degenerate into a C-like nightmare of `ifdef`s. I think the consensus among us was that it's an interesting idea, but Java and JavaScript are fundamentally very different languages, and you can't necessarily provide abstractions to suit the way you write code in both languages.

This got me thinking back to this cross-platform music theory library idea... and it occurred to me that maybe I was thinking about it all backwards. Maybe instead of a common denominator *low-level* library usable by things that can consume C libraries, what if we made it a *high-level* thing, like a domain-specific language? The music theory library would be implemented entirely in this DSL. The host language providing the implementation would only need to provide an interpreter and a small set of basic data structures (e.g. numbers, arrays) and functions (e.g. math operators), just enough to bootstrap the language runtime. The language could do all the rest and run tiny little programs to do things like tell you the set of possible chords that can be represented by a list of notes, or the frequency in Hz of C#4 in the Pythagorean tuning based on D with a reference pitch of A432, or what MIDI note number D7 is, etc.

Once a language has an implementation of an interpreter for this language, it should almost never need to be updated again, as the library could otherwise be added to or modified in the language itself.

I'd like to explore this idea and see what happens.

It seems like it would be easiest for this language to be either a Lisp or a Forth. I don't know much about Forth yet, but I've heard that it may be well-suited for a DSL like this, and that it's even easier to implement a Forth interpreter than it is to implement a Lisp interpreter. I do think readability is important too, so that's something to consider.

## Choose Your Own Adventure

* [[Lisp ideas]]
* [[Forth ideas]]

## Host requirements

* Numbers/math
  * floating point arithmetic
  * min/max
  * number equality/ordering

* String operations / simple regex parsing
  * not strictly required, could also just provide a lookup of strings like `Cmaj7` to the right data structures

* A list/array structure and operations to work with it

* Booleans/conditions