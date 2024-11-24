# SAPAnimation
The SAP version of Godot's Animation, used to sample animations, the core of SAP.

# Starting:
### <sub>SAPAnimation</sub> get_animation (<sub>String animation_name</sub>)
- Pass in the name of an animation, then returns a SAPAnimation that can be sampled and manipulated.

# Methods:
### <sub>SAPPose</sub> sample (<sub>double delta</sub>)
- pass in the delta time of the frame to update, this is protected from multiple updates per frame so don't be afraid to use it. 
- returns the pose at the internal time.

### set_loop_mode (<sub>Animation.LoopMode loopmode</sub>)
- changes the loop mode of this instance of SAPAnimation, overriding what is set in the godot importer.

### set_time (<sub>float new_time, bool clear_update_frame = false</sub>)
- overrides the animations time to a new time.
- if clear_update_frame is true, will also allow sample's delta time to update again.

### add_method_key (<sub>float time, NodePath path, StringName method, Array parameters</sub>)
- Adds a new method track/key, so it will always be called at the time during animation
- Has the extra benefit of up to 4 parameters being able to be passed to it