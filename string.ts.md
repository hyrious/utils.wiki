```ts
import {encode, decode, hash} from "@hyrious/utils"

// utf8
encode("hello") // Uint8Array { ... }
decode(encode("hello")) // "hello"

hash("hello") // some number
```