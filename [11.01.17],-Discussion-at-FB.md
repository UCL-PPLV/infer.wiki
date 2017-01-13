## Infer Discussion [11/01/17]

Currently, two branches coexist:

- TS (Thread Safety) -- writes outside of synchronizations;

- PS (Permission Safety) -- what we're doing at the moment;

### Nikos' development report:

Permission safety for the only object being "this", put permissions on
each field; constraints are generated on permissions, and invariants
are allocated one per critical section, putting more constraints as
we go forward with the abstract interpreter.

Then we solve the constraint for methods considered pairwise - by
taking a sum of permissions per each two (this is likely to be
unsound).

What should be a crude soundness check that 2-TS implies n-TS
(assumptions), so we can only check the the pairwise combinations of
methods. This sounds like a theorem to be proven, so what about
soundness of this approach? (IS)

###  Further steps:

- What's minimal amount of tracking values that you might want to do
  in order to get better than just considering the this-object. (POH)

### Reentrancy in Java

```
sync (this) {
  x = 42;
  sync (this) {
    x = y;
  }
}
|||
y = 87;
```

This is sound in CSL, as the second sync leads to a deadlock, but in
Java it is a race, because the sync-sectiosn are reentrant
(presumably, in order to have sequences of calls of "synchronized"
methods).

A possible fix: to assume that the resource invariant is restored
before entering a possibly reentrant locked section.

Conjecture: if we find a bug under non-reentrancy assumption, is it
also happening in a reentrant case?

### Context-sensitivity and synchronization

```
class C {
   B b;
   void foo() sync {b.m();}
   void goo() sync {b.m();}
}

class B {
  int x;
  void m() {x := x + 1;}
}  
```

This is safe under conditions that b.x does not escape C's scope.

Shall we worry about dynamic dispatch at the moment? Probably, not.

### More custom annotations

In Annotations.java example, a custom Android annotation @UiThread is
used, which grants exclusive permissions when executing in it. This is
manifested by the following example:

```
@UiThread
sync (this) {x = 42;}
y = x;
|||
sync (this) {z = x;}
|||
@UiThread
y = x;
```

This is safe, so can we handle it with permissions?
infer-notes.txt
Displaying infer-notes.txt.