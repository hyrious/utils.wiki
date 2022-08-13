Most utils in this scope requires a browser to run.

```ts
import {template, element, svg, $, $$, tick, batch} from "@hyrious/utils"

let tpl = template(`<button>hello world</button>`) as HTMLButtonElement
let btn = element("button") // HTMLButtonElement
let path = svg("path") // SVGPathElement

let btn = $('button') // = document.querySelector('button')
let btns = $$('button') // = document.querySelectorAll('button')

tick().then(() => console.log('run in next micro task'))
// = queueMicroTask(() => console.log('run in next micro task'))
// but tick() returns a promise, so you can await tick()

let refresh = () => console.log("refresh")
let update = batch(refresh)
update()
update()
update()
update()
await tick()
// only triggers one "refresh"
```