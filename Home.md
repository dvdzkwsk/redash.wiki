Welcome to the redash wiki!

## Redash vs. Ramda

### `not`

In Ramda, `not` simply casts a value to a boolean and inverts it (i.e. `''` -> `!''` -> `true`). Redash does the exact same, _except_ when the provided value is a function. In this event, it returns a function (curried to the same arity as the original) that, when invoked, calls the original function and inverts its return value. In Ramda, this exists as a separate method called `complement`.