guideline

-model parts
-weight painting
-rigging
-importing to toolbox
-textures
-materials
-skeleton animations
-texture animations
-voice mods
-ui mods
-list of hair bones

tour costume importing guide (no animations, model only)
-import tour dae to blender
-delete ambient light it had for some reason
-scale * 1000
-if has props (we don't need them)
--merge by distance (easier to edit)
--separate meshes by loose parts
--remove parts you don't need (props)
-separate by material to get face model
-rename body to Body__m_Body and face to Body__m_Eye (same for meshes)
-rename materials from body to m_Body and face to m_Eye
-export as fbx (scale = 0.01)
-open model in toolbox
-replace with new one
-untick "use material"
-replace body textures (and face if needed - will be lower res)
-click bake, on right edit > fill color, red (#ff0000)