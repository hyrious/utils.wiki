```ts
import {go} from "@hyrious/utils"

// save you a try-catch block
let [ok, err] = await go(fetchUser())
if (err) {
  return showError(err)
}
renderUser(ok)
```