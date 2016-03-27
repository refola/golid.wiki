# `eval`

In dynamic languages like Lisps, Python, and even Bash, it's often useful to have an `eval` function that takes a string-ish representation of code as its argument and returns the result of executing that code. In Python and Bash, `eval` takes a raw string representation of code like `"myFunc(arg)"`. In Lisps, `eval` takes a "quoted" representation of code like `'(my-func arg)`. In literally every Lisp I've come across, eval is so important that it's taken for granted. Were this project [zygomys](https://github.com/glycerine/zygomys), without the constraint of "this code must _be_ Go", it would be (_relatively_) straightforward to add macros that match normal Lisp expectations....

But Piklisp is trying to fill the paradoxical niche of "be Lisp _and_ Go" instead of merely being a Lisp that _integrates with_ Go. So in Piklisp it's not even clear to me how to _define_ what a proper `eval` is meant to do here, much less how to implement it. Essentially, if all Piklisp code is meant to "compile" into Go, then it can't have any remaining "Lisp magic" (`eval`, modifying functions, macros, etc) after the conversion. So every magic thing has to be "compiled" away. Purely Piklisp structures can be manipulated into whatever's desired easily enough, but things get really complex really fast when trying to also "compile" into Go.

It's probably doable. There are several projects that do something close to "`eval` in go" (see below). But it's also extremely complex....


# Use cases, problems, and plan

* What about mixing things together like a macro that makes a function that takes functions and converts them to save all their `fmt.Printf` calls in a new variable and then returns that variable in addition to the normal variables? 
* What if you want to change that function-changing function at runtime to change calls to `fmt.Printf` to a custom logging function instead of an extra return value?
* What if you want to change it to convert `fmt.Printf` into something even fancier, like `if err := TryToLog(args); err != nil { return nil nil err; }`, while automatically inserting the correct number and type of zero values for the function's signature?

Once we're in Go, we can't do that anymore, at least not without a bunch of possibly-crazier hacking around and kludging. So Piklisp "Lisp magic" has some seemingly-inherent constraints.

* All use of `eval`, `quote`, `macro`, and other "Lisp magic" must "compile away" during Go conversion.
* "Lisp magic" will be limited to macros, with a few supporting builtins (likely `gensym`, `sym2str`, `str2sym`, and maybe a few others).
* ...

# Notes

**List of `eval`-like Go projects and discussions:**
* [sbinet/go-eval](https://github.com/sbinet/go-eval) - "the beginning of an interpreter for Go (fork off exp/eval)"
* [sbinet/igo](https://github.com/sbinet/igo) - "A simple interactive Go interpreter built on go-eval with some readline-like refinements"
* [0xfaded/eval](https://github.com/0xfaded/eval) - "A library for providing an eval function in Go"
* [rocky/ssy-interp](https://github.com/rocky/ssa-interp) - "A Go SSA Debugger and Interpreter"
* [x/tools/go/ssa/interp](https://godoc.org/golang.org/x/tools/go/ssa/interp) - "an interpreter for the SSA representation of Go programs"
* [sriram-srinivasan/gore](https://github.com/sriram-srinivasan/gore) - "An evaluator for go code"
* [shurcooL/goexec](https://github.com/shurcooL/goexec) - "A command line tool to execute Go functions."
* [go-goast/goast](https://github.com/go-goast/goast) - "goast is a Go AST utility with the aim of providing idiomatic meta-programming facilities for Go."
* [open source golang interpreter?](http://comments.gmane.org/gmane.comp.lang.go.general/96204)
* [Go language reflection examples](http://bitsfromthomas.blogspot.com/2010/05/go-language-reflection-examples.html)
* [Reflection in Golang](http://blog.ralch.com/tutorial/golang-reflection/)
* [Generating code](https://blog.golang.org/generate)