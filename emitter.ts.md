Dead simple sync event emitter.

```ts
import {observable} from "@hyrious/utils"

let events = observable<{ click: void, count: number }>()
// or, you can pass sample { event: payload } to the params to infer the types
let events = observable({ click: void 0, count: 0 })

let dispose = events.on("click", () => console.log("click"))
events.emit("click")
dispose()
```