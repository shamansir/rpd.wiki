## Nodes

* `pd/number` — node which is restricted to have any inlets
    * Inlets
        * `in` : `pd/t-num` — provides ability to override a value
        * `spinner` : `pd/spinner` — (hidden) sends values from spinner
    * Outlets
        * `out` : `pd/t-num` — value from a spinner or `in`-inlet, depending on what changed last
* `pd/osc` — oscillator
    * Inlets
        * `wave` : `pd/t-wave` — wave type
        * `freq` : `pd/t-num` — frequency
    * Outlets
        * `sound` : `pd/t-obj` — resulting sound
* `pd/wave` — wave chooser
    * Inlets
        * `wave` : `pd/t-wave` — (hidden) wave type, sends values from combo-box
    * Outlets
        * `wave` : `pd/t-wave` — selected wave type
* `pd/plot` — plot a sound
    * Inlets
        * `sound` : `pd/t-obj` — sound to plot

## Channels

* `pd/t-num` — send number, wrapped in `T` — timbre object
* `pd/t-wave` — send wave type, wrapped in `T` — timbre object
* `pd/t-obj` — transfer any T-object
* `pd/spinner` — special channel to send values from `pd/number` node spinner, saves time of change
