Create values that can be observed, so it's a poor man's MobX.

```ts
import {writable} from "@hyrious/utils"

let count$ = writable(0)
let dispose = count$.subscribe(console.log) // logs: 0
count$.set(1) // logs: 1
count$.set(1) // no log, since 1 === 1, internally it uses safeNotEqual, see misc.ts
dispose()
```

To use it in React 18:

```tsx
import { update } from "@hyrious/utils"
import { useSyncExternalStore } from "react"

const subscribe = count$.subscribe.bind(count$)
const getSnapshot = () => count$.value
const increment = () => update(count$, c => c + 1)

function App() {
  const count = useSyncExternalStore(subscribe, getSnapshot)
  return <button onClick={increment}>{count}</button>
}
```

To derive an existing value:

```ts
import { combine, derived } from "@hyrious/utils"

const foo$ = writable(3);
const bar$ = writable(5);

const foobar$ = combine([foo$, bar$]); // foobar$.value = [3, 5]
const sum$ = derived([foo$, bar$], ([foo, bar]) => foo + bar); // sum$.value = 8
const countdown$ = derived([foo$], ([foo], set) => { while (foo--) set(foo) }); // countdown$.value = 0, which was 2, 1, 0
```

To mock RxJS behavior:

```ts
import { connect, pipe, map, scan, filter } from "@hyrious/utils"

const foo$ = writable(0);
const foo2$ = writable(0);
const dispose = connect(foo$, foo2$) // will make foo2$.value === foo$.value
const add2 = map(x => x + 2) // add2 = f => x => f(x + 2)
const bar$ = pipe(foo$, [add2, f => x => f(x * 2)]);
bar$.value // 4 = (0 + 2) * 2
```