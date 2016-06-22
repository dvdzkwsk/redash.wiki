Welcome to the redash wiki!

## Redash vs. Ramda

### Code Style

### `equals`

Redash, by default, uses referential equality. This means that if you have two identical objects, but they occupy a different space in memory (i.e. they were defined at different times) they will not be considered equal. The reason for this is primarily speed, since the alternative is to perform deep comparisons over potentially large objects. In my experience referential equality works for most use cases, and therefore it does not hurt to make deep comparisons opt-in. Ramda takes the alternate approach by performing deep comparisons by default to determine equality.

### `not`

In Ramda, `not` simply casts a value to a boolean and inverts it (i.e. `''` -> `!''` -> `true`). Redash does the exact same, _except_ when the provided value is a function. In this event, it returns a function (curried to the same arity as the original) that, when invoked, calls the original function and inverts its return value. In Ramda, this exists as a separate method called `complement`.