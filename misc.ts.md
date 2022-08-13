Miscellaneous trivial utils that cannot be classified easily.

```ts
import {
  _, noop, run, runAll, times, wait,
  notEqual, safeNotEqual, spread, isFunction
} from "@hyrious/utils"

_ === undefined // true
let a: _ // a is undefined

let dispose = noop // dispose = () => {}
dispose = start(effect) || noop

run(dispose) // dispose()
runAll([dispose1, dispose2])

times(3, dispose) // call dispose 3 times

await wait(1000) // setTimeout(resolve, 1000)

notEqual(1, 2) // true
notEqual([], []) // true
notEqual(-0, +0) // false, because -0 === +0
notEqual(NaN, NaN) // false, because NaN is euqal to NaN

// safe means any object/function may be changed, so they are not equal
safeNotEqual(-0, +0) === notEqual(-0, +0)
safeNotEqual(NaN, NaN) === notEqual(NaN, NaN)
safeNotEqual(Object, Object) // true
safeNotEqual(noop, noop) // true

// helper function to call `Array.from` and do type-casting
let [a, b] = spread<HTMLButtonElement[]>(document.querySelectorAll('.btn'))
a: HTMLButtonElement
b: HTMLButtonElement

// typeof a === 'function'
if (isFunction(f)) f()
```