Sometimes when you're working on some sync jobs like event emitter,
you may encounter recursive problem and want to avoid that, this util would help you.

```ts
import {mutex} from "@hyrious/utils"

let mux = mutex() // returns a function like `run`, see misc.ts for definition of run

let events = new EventEmitter()
// instead of
events.on('event', () => {
  events.emit('event') // bang!
})
// do this
events.on('event', () => {
  mux(() => events.emit('event')) // will not trigger twice
})

events.emit('event')
```

See a more real-life usage in [y-monaco](https://github.com/yjs/y-monaco/blob/master/src/y-monaco.js) (search `mux(`).