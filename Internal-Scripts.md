The following internal scripts are considered mutable; they will change and grow as more is added to the game. These should all be made for easy plugging in/ripping out of methods.   
[[exe.py|internalScript exe]]   General bootstrap operations   
[[hud.py|internalScript hud]]   HUD-related operations   
[[m_control.py|internalScript m_control]]   Portal for player input, actions, and motion   
[[menu.py|internalScript menu]]   Menu-related operations   
[[particle.py|internalScript particle]]  Particle emitters and functions


These internal scripts are considered more 'private'. Unless doing deep development on the game, you should be leaving this scripts alone (these will not be documented for now).   
_direction2.py_   sprite direction and animation hook   
_nomip_    Disables mipmapping (preserves sharp pixels)   
_separate_frames_   Should be in the Assets Workshop instead. Used for ripping spritesheets into meshes.   