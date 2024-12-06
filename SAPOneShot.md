# SAPOneShot
An animation that plays once, then resets for the next play, good for short actions like swinging a sword, picking an item up, etc.

# Starting:
### <sub>SAPOneShot</sub> get_one_shot (<sub>String animation_name, fade_in_time = .1, fade_out_time = .1, fade_in_internal = true, fade_out_internal = true</sub>)
- returns a SAPOneShot object with the animation from animation_name linked
- fade_in_time & fade_out_time control how long in seconds the fade in/out last
- fade_in_internal & fade_out_internal control if the fade in/out is within the animation (default) or added to the front & back

# Methods:
### <sub>SAPPoseWeighted</sub> sample (<sub>double delta</sub>)
- pass in the delta time of the frame to update, this is protected from multiple updates per frame so don't be afraid to use it. 
- returns the pose at the internal time.
- SAPPoseWeighted includes the weight, meaning when used with SAPPose.blend(), the weight value is controlled from this pose

### fire ()
- fires off the one shot animation, this is ignored if the animation is already running

### abort ()
- immediately cancels the animation

### fade_out_early ()
- start fade out early to cancel the animation, much smoother than abort

### <sub>bool</sub> is_active ()
- returns true if the animation has been fired and is running at any state

### <sub>float</sub> get_weight ()
- returns the current weight

### <sub>float</sub> get_time ()
- returns the internal time of the animation

### <sub>float</sub> get_end_time ()
- returns the end time of the animation, not including fades

### add_method_key (<sub>float time, NodePath path, StringName method, Array parameters</sub>)
- Adds a new method track/key, so it will always be called at the time during animation
- Has the extra benefit of up to 4 parameters being able to be passed to it

### set_start_pause ()
- sets a pause at the start of the animation, if you wish to hold the initial pose a bit

### set_end_pause ()
- sets a pause at the end of the animation, if you wish to hold the final pose a bit