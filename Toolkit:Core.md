## Nodes

* `core/empty` — node which is restricted to have any inlets
* `core/custom` — node which is able to have dynamically attached inlets and outlets
* `core/sum-of-three` — node to sum up three values
    * Inlets
        * `a` : `core/number` — first value
        * `b` : `core/number` — second value
        * `c` : `core/number` — third value
    * Outlets
        * `sum` : `core/number` — sum of three values
* `core/sum-of-three` — node to sum up three values
    * Inlets
        * `a` : `core/number` — first value
        * `b` : `core/number` — second value
        * `c` : `core/number` — (hidden) third value
    * Outlets
        * `sum` : `core/number` — sum of three values

## Channels

* `core/number` — send numbers
* `core/boolean` — send boolean values

## Link types

* `core/value` — send any value, default link
