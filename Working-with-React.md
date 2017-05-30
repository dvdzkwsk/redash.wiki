## Functional setState

```js
import { transform, trim } from 'redash'

// ...
this.setState(transform({
  firstName: trim,
  lastName: trim,
}))
```