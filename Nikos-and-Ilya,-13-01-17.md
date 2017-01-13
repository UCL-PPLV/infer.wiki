## Key outcomes and TODOs:

- To do an interprocedural analysis, we need to track postconditions.
In the current setup, it seems it would be sufficient for the post to be
the permission variables at the final state of the method (together with
the constraints that are already stored in the summary).

- The procedure call rule (ignoring reentrancy) would be: build a
substitution that renames pre variables in the method summary with the
current state permission variables, plus the class invariant permission
vars in the summary with the invariant permission variables active at
the current state.  Then, apply this substitution to the constraints in
the method summary (freshening up all other variables in it
appropriately).  And, conjoin the resulting constraint to the active
one.  Then, rename the current state permission variables to those of
the post in the summary (again, possibly freshening them up).

- To deal with reentrancy, we can introduce an integer counter in the
abstract state (and summary?), recording how many locks minus unlocks
have happened.  Then, in the procedure call rule, if the current counter
is zero we apply the rule as above (and add to the current state counter
the counter in the method summary?).  If the counter is not zero then we
replace the class invariant permissions in the summary with zeros and
then we apply the rule as above.

- A generic todo list is at the top of `Perms.ml`