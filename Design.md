* Codecad uses two representations of geometry

  * On the API level, subclasses of `Shape` class represent idealized 2D or 3D solids
    * Absolute precision
    * Has a few modifiers returning new shapes (`offset()`, `extrude()`, ...)
    * Distinction between 2D and 3D shapes (`Shape2D` and `Shape3D`) for a little bit of type safety
    * Only provides bounding box and transformation to nodes, no way to directly display or process these
    * See `codecad/shapes/base.py`, `codecad/shapes/simple2d.py`, `codecad/shapes/simple2d.py`

  * For calculations, geometry is represented by a [signed distance function](https://en.wikipedia.org/wiki/Signed_distance_function) and its gradient.
    * These functions are formed by a DAG of operations
      * Each node represents a single operation
      * Node vaguely corresponds to a shape object, but not exactly 1:1
        * transformation needs 2 nodes (transform coordinates to the new space, transform result back)
        * some shapes might share node with different parameters
      * Operations are implemented in OpenCL
    * DAG gets linearized using a scheduler (`codecad/compute/scheduler.py`) and interpreted by OpenCL function `evaluate()` (`codecad/compute/codegen.py`)
    * Evaluation works on a simple register machine
      * Registers are an array of `float4`
      * Operation has two input registers, one output register and any number of constant `float` parameters.
    * OpenCL code is collected in `codecad/compute/codegen.py`
      * The `evaluate()` function is completely generated
        * List of available operations is taken from Node class
      * All `*.cl` files found in the project are used