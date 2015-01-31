* [Model](./Ref-Model)
    * `model/new` → `(Model)`
    * `node/add` → `(Node)`
    * `node/remove` → `(Node)`
* [Node](./Ref-Node)
    * `node/turn-on` → `()`
    * `node/ready` → `()`
    * `node/process` → `(Inlets, Outlets)`
    * `node/turn-off` → `()`
    * `inlet/add` → `(Inlet)`
    * `inlet/remove` → `(Inlet)`
    * `outlet/add` → `(Outlet)`
    * `outlet/remove` → `(Outlet)`
* [Outlet](./Ref-Outlet)
    * `outlet/update` → `(Any)`
    * `outlet/connect` → `(Link)`
    * `outlet/disconect` → `(Link)`
* [Inlet](./Ref-Inlet)
    * `inlet/update` → `(Any)`
* [Link](./Ref-Link)
    * `link/enable` → `()`
    * `link/disable` → `()`
    * `link/pass` → `(Any)`
    * `link/adapt` → `(Any, Any)`
