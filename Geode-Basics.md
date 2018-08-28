# Geode Basics

Geode is a work in progress, compiled, llvm langauge C written in go. It's primary goal is to build on C's type system with things like unknown types, type classes and more but still maintain a level of interoperability with pure C.

## Variables

Variables in Geode are strongly typed. This means that they must have a type known at declaration time. Variables can be declared in two ways, either by explicit type or implicit type with the `let` statement.