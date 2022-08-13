Calculations.

```ts
import {pow, rand, clamp, lerp} from "@hyrious/utils"

pow(2, 2) // 2^2 = 4

rand(6) // a random integer between 0..5
rand() // same as Math.random()

clamp(x, 0, 100) // make sure 0 <= x <= 100, but if x is NaN, returns NaN too

lerp(100, 200, 0.2) // 120 to 100~200, like 0.2 to 0~1
```