# The HiQP Tutorials

### About
Marcus A Johansson

### Available geometric primitives
- GeometricPoint
- GeometricLine
- GeometricPlane
- GeometricBox
- GeometricCylinder
- GeometricSphere
- GeometricCapsule (not available yet)

### Available tasks
- TaskJntLimits, set joint position and velocity limitations. Uses its own task dynamics.
- TaskJntConfig, set one joint's position
- TaskFullPose, set all joint's positions
- TaskGeometricProjection, project one geometric primitive onto another
- TaskGeometricAlignment, align one geometric primitive with another

### Available task dynamics
- DynamicsFirstOrder, exponential decay
- DynamicsMinimalJerk, minimizes the jerk of the motion throughout the movement
- DynamicsJntLimits, special dynamics used by the TaskJntLimits task



