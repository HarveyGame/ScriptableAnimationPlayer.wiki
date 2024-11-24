# SAPBlendSpace2DRadial
A 2 Dimensional blend space for animations, made of rings of SAPBlendSpace1D's, place animations on the 2D plane and blend between them

# Methods:
### <sub>SAPPose</sub> sample (<sub>Vector2 position, double delta</sub>)
- sample from the blend space at the given position
- pass in the delta time of the frame to update, this is protected from multiple updates per frame so don't be afraid to use it. 
- returns the pose at the internal time and position along the line, blending between the various animations.

### add_point (<sub>Vector2 position, String animation_name</sub>)
- adds a new animation at the given position on the plane