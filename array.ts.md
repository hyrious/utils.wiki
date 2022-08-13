Utils around array.

```ts
import {uniq, shuffle, last, at, First, Last} from "@hyrious/utils"

uniq([1,1,2,2,2,3,3]) // [1,2,3]

shuffle([1,2,3]) // [2,1,3]

last([1,2,3]) // 3

at([1,2,3],-1) // 3

type One = First<[1,2,3]> // 1 (type)

Type Three = Last<[1,2,3]> // 3 (type)
```