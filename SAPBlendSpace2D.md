# SAPBlendSpace2D
A 2 Dimensional blend space for animations, place animations on the 2D plane and blend between them. Works by creating triangles and blending between them (Just like Godot's Animation Tree 2D blend space)

# Starting:
### <sub>SAPBlendSpace2D</sub> get_blend_space2D ()
- returns a SAPBlendSpace2D object to then add points to and sample

# Methods:
### <sub>SAPPose</sub> sample (<sub>Vector2 position, double delta</sub>)
- sample from the blend space at the given position
- pass in the delta time of the frame to update, this is protected from multiple updates per frame so don't be afraid to use it. 
- returns the pose at the internal time and position along the line, blending between the various animations.

### add_point (<sub>Vector2 position, String animation_name</sub>)
- adds a new animation at the given position on the plane