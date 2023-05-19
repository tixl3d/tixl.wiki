## lib.3d.draw
- lib.3d.draw [__DrawMesh__](lib.3d.draw.DrawMesh)  -- Uses PBR rendering to draw a mesh using the current settings for material, fog, point lights, transform and camera. For convenience Tooll adds a default reflection and two point lights attached to the camera to a RenderTarget. You can override these by adding [SetEnvironment] and [SetMaterial] operators further up (further right) in your graph.
- lib.3d.draw [__DrawMeshAtPoints__](lib.3d.draw.DrawMeshAtPoints)  -- Draws PBR shaded instances of a mesh defined by the connected point buffer. It uses the current settings for material, point lights, fog and environment. It can use the point's W attribute to control the size of the instances.
- lib.3d.draw [__DrawMeshHatched__](lib.3d.draw.DrawMeshHatched)  -- A more abstract shading style
- lib.3d.draw [__DrawMeshUnlit__](lib.3d.draw.DrawMeshUnlit)  -- Draws a mesh without any shading.
- lib.3d.draw [__DrawScreenQuad__](lib.3d.draw.DrawScreenQuad) 
- lib.3d.draw [__DustParticles__](lib.3d.draw.DustParticles)  -- Draws points that repeated wrapped and animated around the current camera position.
- lib.3d.draw [__FadingSlideShow__](lib.3d.draw.FadingSlideShow)  -- Blends smoothly between image files read from a directory.
- lib.3d.draw [__Layer2d__](lib.3d.draw.Layer2d) 
- lib.3d.draw [__Text__](lib.3d.draw.Text) 
- lib.3d.draw [__TextOutlines__](lib.3d.draw.TextOutlines) 
## lib.3d.gizmo
- lib.3d.gizmo [__BoundingBox__](lib.3d.gizmo.BoundingBox) 
- lib.3d.gizmo [__BoundingSphere__](lib.3d.gizmo.BoundingSphere)  -- A gizmo for debug visualization
- lib.3d.gizmo [__DrawCamGizmos__](lib.3d.gizmo.DrawCamGizmos)  -- An attempt to draw camera gizmos.
- lib.3d.gizmo [__DrawLineGrid__](lib.3d.gizmo.DrawLineGrid)  -- Renders a grid of lines in the given scaling. 
- lib.3d.gizmo [__GridPlane__](lib.3d.gizmo.GridPlane)  -- A helper gizmo that can uses a fragment shader to draw smooth grid lines.
- lib.3d.gizmo [__Locator__](lib.3d.gizmo.Locator)  -- Provides a 3d position in world space that can but used to drive other components.
- lib.3d.gizmo [__PlotValueCurve__](lib.3d.gizmo.PlotValueCurve)  -- Plots a history curve of a value.
- lib.3d.gizmo [__SphereGizmo__](lib.3d.gizmo.SphereGizmo) 
- lib.3d.gizmo [__VisibleGizmos__](lib.3d.gizmo.VisibleGizmos)  -- Only executes the subgraph if the set visibility matches the visibility of the evaluation context.
- lib.3d.gizmo [__VisualizePoints__](lib.3d.gizmo.VisualizePoints)  -- This helper operator visualizes points and their orientation. This one is permanently visible, but you can toggle the default for these gizmos with the output window "Gizmo" toggle.
- lib.3d.gizmo [__VisualizeTBN__](lib.3d.gizmo.VisualizeTBN)  -- Draws mesh normals, tangents and bitangents as lines for analysis. 
## lib.3d.mesh.generate
- lib.3d.mesh.generate [__CubeMesh__](lib.3d.mesh.generate.CubeMesh)  -- Generates are Mesh that can be rendered with [DrawMesh].
- lib.3d.mesh.generate [__CylinderMesh__](lib.3d.mesh.generate.CylinderMesh)  -- Creates a cylinder mesh with or without closing caps. You can use the Height, Fill, and RadiusOffset parameters to generate things like pie charts, torus diagrams, Cones and other shapes.
- lib.3d.mesh.generate [__ExtrudeCurves__](lib.3d.mesh.generate.ExtrudeCurves)  -- Generates a mesh by extrudes a set of points along a set of other points.
- lib.3d.mesh.generate [__LoadObj__](lib.3d.mesh.generate.LoadObj)  -- Generates Vertex and Index buffers from obj file
- lib.3d.mesh.generate [__NGonMesh__](lib.3d.mesh.generate.NGonMesh)  -- Generates a flat circular mesh with a joined center vertex.
- lib.3d.mesh.generate [__QuadMesh__](lib.3d.mesh.generate.QuadMesh)  -- Generates are tesselated mesh.
- lib.3d.mesh.generate [__RepeatMeshAtPoints__](lib.3d.mesh.generate.RepeatMeshAtPoints)  -- Creates a new mesh that repeats the incoming mesh at each point.
- lib.3d.mesh.generate [__SphereMesh__](lib.3d.mesh.generate.SphereMesh)  -- Generate a UV sphere mesh with the given tesselation.
- lib.3d.mesh.generate [__TorusMesh__](lib.3d.mesh.generate.TorusMesh) 
## lib.3d.mesh.modify
- lib.3d.mesh.modify [__DisplaceMesh__](lib.3d.mesh.modify.DisplaceMesh)  -- Displaces a Mesh with a perlin noise.
- lib.3d.mesh.modify [__MeshProjectUV__](lib.3d.mesh.modify.MeshProjectUV)  -- Sets the UV coordinates of the mesh.
- lib.3d.mesh.modify [__MoveMeshToPointLine__](lib.3d.mesh.modify.MoveMeshToPointLine)  -- Deforms a mesh in world space origin along a line define by points.
- lib.3d.mesh.modify [__PickMeshBuffer__](lib.3d.mesh.modify.PickMeshBuffer)  -- Switch between different mesh buffers
- lib.3d.mesh.modify [__ScatterMeshFaces__](lib.3d.mesh.modify.ScatterMeshFaces)  -- This op is similar to [DisplaceMesh]. However it uses faces centers instead of the vertices, to can "scatters" a mesh while keeping the size of the individual faces.
- lib.3d.mesh.modify [__SelectVertices__](lib.3d.mesh.modify.SelectVertices)  -- Sets the selection property of mesh vertices from a volume. This can later be used to selectively apply manipulations like displace.
- lib.3d.mesh.modify [__SplitMeshVertices__](lib.3d.mesh.modify.SplitMeshVertices)  -- This can be relevant to "scatter" smooth shaded geometry or change shading to flat.
- lib.3d.mesh.modify [__TextureDisplaceMesh__](lib.3d.mesh.modify.TextureDisplaceMesh)  -- Uses a projected texture with a normal map to dispace the mesh. 
- lib.3d.mesh.modify [__TransformMesh__](lib.3d.mesh.modify.TransformMesh)  -- Generates a new set of transformed vertices for a mesh.
- lib.3d.mesh.modify [__TransformMeshUVs__](lib.3d.mesh.modify.TransformMeshUVs) 
- lib.3d.mesh.modify [__Warp2dMesh__](lib.3d.mesh.modify.Warp2dMesh)  -- Uses a set of reference points to warp a mesh geometry. This can be useful for adjust ing project mapping.
## lib.3d.postfx
- lib.3d.postfx [__DepthOfField__](lib.3d.postfx.DepthOfField)  -- Adds a depth of field effect.
- lib.3d.postfx [__MotionBlur__](lib.3d.postfx.MotionBlur)  -- Applies a post processing motion blur to a RenderTaget texture and its DepthBuffer.
- lib.3d.postfx [__SSAO__](lib.3d.postfx.SSAO) 
## lib.3d.rendering
- lib.3d.rendering [__LenseFlareSetup__](lib.3d.rendering.LenseFlareSetup)  -- Pre-made complex light flare setups with various styles.
- lib.3d.rendering [__PointLight__](lib.3d.rendering.PointLight)  -- A point light with gizmo
- lib.3d.rendering [__SetEnvironment__](lib.3d.rendering.SetEnvironment)  -- Sets the image based lighting (IBL) for the current RenderTarget. This texture can then be used by drawing operators for physically based rendering (PBR) further left in the graph.
- lib.3d.rendering [__SetFog__](lib.3d.rendering.SetFog)  -- Set fog rendering properties for the sub tree.
- lib.3d.rendering [__SetMaterial__](lib.3d.rendering.SetMaterial)  -- Sets the phyical base rendering (PBR) material for the current RenderTarget which is then used by [DrawMesh] and other PBR rendering operators. Each of the material properties can be controlled by a color or by connecting a texture input.
- lib.3d.rendering [__SetPointLight__](lib.3d.rendering.SetPointLight)  -- Adds a point light to the evaluation context. The maximum number of lights is 8.
- lib.3d.rendering [__TextureToCubeMap__](lib.3d.rendering.TextureToCubeMap)  -- Converts a 2d texture into a cube map that can then be used by [SetEnvironment] for PBR image based lighting.
## lib.3d.transform
- lib.3d.transform [__Camera__](lib.3d.transform.Camera)  -- Sets the camera for the subgraph.
- lib.3d.transform [__Group__](lib.3d.transform.Group)  -- Transforms a incoming connections. 
- lib.3d.transform [__OrbitCamera__](lib.3d.transform.OrbitCamera)  -- Provides common camera movement utilities for an easy dynamic camera setup
- lib.3d.transform [__OrthographicCamera__](lib.3d.transform.OrthographicCamera)  -- Set an orthographic project matrix for the operators following further down (I.e. to the left).
- lib.3d.transform [__RotateAroundAxis__](lib.3d.transform.RotateAroundAxis)  -- Applies a rotation to the transform matrix.
- lib.3d.transform [__RotateTowards__](lib.3d.transform.RotateTowards) 
- lib.3d.transform [__Shear__](lib.3d.transform.Shear)  -- Applies a shearing transformation to the transform matrix.
- lib.3d.transform [__ShiftCamera__](lib.3d.transform.ShiftCamera)  -- Shifts the clip space of the current context projection matrix.
- lib.3d.transform [__SliceViewPort__](lib.3d.transform.SliceViewPort)  -- Modifies the Viewport and projection matrix to help drawing grid cells. 
- lib.3d.transform [__SpreadLayout__](lib.3d.transform.SpreadLayout)  -- Spatially distributes the incoming graph elements.
- lib.3d.transform [__Switch__](lib.3d.transform.Switch)  -- Switches between connected graphs.
- lib.3d.transform [__Transform__](lib.3d.transform.Transform)  -- Moves, Scales and Rotates the sub graph. 
## lib.anim
- lib.anim [__Accumulator__](lib.anim.Accumulator)  -- A very simple proportional-integral-derivative controller.
- lib.anim [__AnimValue__](lib.anim.AnimValue)  -- Generates a repetitive LFO-like signal syned to the current BPM rate. It supports various shapes, modes and forms.
- lib.anim [__AnimVec2__](lib.anim.AnimVec2)  -- Generates a repetitive LFO-like signal syned to the current BPM rate. It supports various shapes, modes and forms.
- lib.anim [__AnimVec3__](lib.anim.AnimVec3)  -- Generates a repetitive LFO-like signal syned to the current BPM rate. It supports various shapes, modes and forms.
- lib.anim [__Counter__](lib.anim.Counter)  -- A very versatile operator that uses beat time to increment values periodically.
- lib.anim [__FreezeValue__](lib.anim.FreezeValue)  -- Keeps the current input value as long as Keep is true.
- lib.anim [__OscillateVec2__](lib.anim.OscillateVec2) 
- lib.anim [__OscillateVec3__](lib.anim.OscillateVec3)  -- A helper that combines 3 sin waves into a vector
- lib.anim [__SequenceAnim__](lib.anim.SequenceAnim) 
- lib.anim [__TriggerAnim__](lib.anim.TriggerAnim)  -- Generate interactive animation values than can be triggered with a boolean value.
## lib.color
- lib.color [__AColor__](lib.color.AColor) 
- lib.color [__BlendColors__](lib.color.BlendColors) 
- lib.color [__BlendGradients__](lib.color.BlendGradients) 
- lib.color [__DefineGradient__](lib.color.DefineGradient)  -- Defines a Gradient from a set of Colors and positions.
- lib.color [__GradientsToTexture__](lib.color.GradientsToTexture) 
- lib.color [__HSBToColor__](lib.color.HSBToColor) 
- lib.color [__PickColorFromImage__](lib.color.PickColorFromImage)  -- Gets the color of a certain position in the texture
- lib.color [__SampleGradient__](lib.color.SampleGradient)  -- Defines a gradient that can then be sampled into a color or used further by [GradientsToTexture] or other operators.
## lib.dx11.buffer
- lib.dx11.buffer [__FloatsToBuffer__](lib.dx11.buffer.FloatsToBuffer) 
- lib.dx11.buffer [__GetBufferComponents__](lib.dx11.buffer.GetBufferComponents) 
- lib.dx11.buffer [__IndirectBuffer__](lib.dx11.buffer.IndirectBuffer) 
- lib.dx11.buffer [__ListToBuffer__](lib.dx11.buffer.ListToBuffer)  -- Sends the incoming structured list as StructedBuffers to the GPU.
- lib.dx11.buffer [__ParamConstBuffer__](lib.dx11.buffer.ParamConstBuffer) 
- lib.dx11.buffer [__PickBuffer__](lib.dx11.buffer.PickBuffer)  -- Pick on of the connected GPU buffers. This can be useful for switching between differen sets of Points or Vertices.
- lib.dx11.buffer [__ResolutionConstBuffer__](lib.dx11.buffer.ResolutionConstBuffer) 
- lib.dx11.buffer [__SplinePoints__](lib.dx11.buffer.SplinePoints)  -- Samples the incoming points into a set of spline points.
- lib.dx11.buffer [__SrvFromStructuredBuffer__](lib.dx11.buffer.SrvFromStructuredBuffer) 
- lib.dx11.buffer [__StructuredBuffer__](lib.dx11.buffer.StructuredBuffer)  -- Generates a "barebone" structured buffer with shader resource view.
- lib.dx11.buffer [__StructuredBuffer2__](lib.dx11.buffer.StructuredBuffer2)  -- Generates a GPU buffer with optional shader resource view and unordered access view.
- lib.dx11.buffer [__SwapBuffers__](lib.dx11.buffer.SwapBuffers)  -- A helper that swaps two Structured buffers if set.
- lib.dx11.buffer [__SwapTextures__](lib.dx11.buffer.SwapTextures)  -- A helper to swappes textures buffers. This can be useful for implementing buffer buffering in compute shader effects.
- lib.dx11.buffer [__TimeConstBuffer__](lib.dx11.buffer.TimeConstBuffer) 
- lib.dx11.buffer [__TransformsConstBuffer__](lib.dx11.buffer.TransformsConstBuffer) 
- lib.dx11.buffer [__UavFromBuffer__](lib.dx11.buffer.UavFromBuffer) 
- lib.dx11.buffer [__UavFromStructuredBuffer__](lib.dx11.buffer.UavFromStructuredBuffer) 
## lib.dx11.compute
- lib.dx11.compute [__CalcDispatchCount__](lib.dx11.compute.CalcDispatchCount)  -- Uses the ThreadCount information from a compute shader to convert an element count into a thread group dispatch count.
- lib.dx11.compute [__CalcSize2DispatchCount__](lib.dx11.compute.CalcSize2DispatchCount) 
- lib.dx11.compute [__ComputeShader__](lib.dx11.compute.ComputeShader) 
- lib.dx11.compute [__ComputeShaderFromSource__](lib.dx11.compute.ComputeShaderFromSource) 
- lib.dx11.compute [__ComputeShaderStage__](lib.dx11.compute.ComputeShaderStage) 
- lib.dx11.compute [__PixelShaderFromSource__](lib.dx11.compute.PixelShaderFromSource) 
- lib.dx11.compute [__PrefixSum__](lib.dx11.compute.PrefixSum) 
## lib.dx11.draw
- lib.dx11.draw [__BlendStateOp__](lib.dx11.draw.BlendStateOp) 
- lib.dx11.draw [__ClearRenderTarget__](lib.dx11.draw.ClearRenderTarget) 
- lib.dx11.draw [__DepthStencilStateOp__](lib.dx11.draw.DepthStencilStateOp) 
- lib.dx11.draw [__Draw__](lib.dx11.draw.Draw) 
- lib.dx11.draw [__DrawInstancedIndirect__](lib.dx11.draw.DrawInstancedIndirect) 
- lib.dx11.draw [__GeometryShaderStage__](lib.dx11.draw.GeometryShaderStage) 
- lib.dx11.draw [__InputAssemblerStage__](lib.dx11.draw.InputAssemblerStage) 
- lib.dx11.draw [__OutputMergerStage__](lib.dx11.draw.OutputMergerStage) 
- lib.dx11.draw [__PickBlendMode__](lib.dx11.draw.PickBlendMode)  -- Provides a opinionat set of hareware blendstates.
- lib.dx11.draw [__PixelShader__](lib.dx11.draw.PixelShader) 
- lib.dx11.draw [__PixelShaderStage__](lib.dx11.draw.PixelShaderStage) 
- lib.dx11.draw [__Rasterizer__](lib.dx11.draw.Rasterizer) 
- lib.dx11.draw [__RasterizerStateOp__](lib.dx11.draw.RasterizerStateOp) 
- lib.dx11.draw [__RenderTargetBlendDesc__](lib.dx11.draw.RenderTargetBlendDesc) 
- lib.dx11.draw [__SamplerStateOp__](lib.dx11.draw.SamplerStateOp) 
- lib.dx11.draw [__ShowTexture2d__](lib.dx11.draw.ShowTexture2d) 
- lib.dx11.draw [__SwitchBlendState__](lib.dx11.draw.SwitchBlendState)  -- Switches between different blend state ops.
- lib.dx11.draw [__VertexShader__](lib.dx11.draw.VertexShader) 
- lib.dx11.draw [__VertexShaderStage__](lib.dx11.draw.VertexShaderStage) 
- lib.dx11.draw [__Viewport__](lib.dx11.draw.Viewport) 
## lib.dx11.tex
- lib.dx11.tex [__GenerateMips__](lib.dx11.tex.GenerateMips) 
- lib.dx11.tex [__GetSRVProperties__](lib.dx11.tex.GetSRVProperties)  -- Returns the properties of a ShaderResourceView
- lib.dx11.tex [__GetTextureSize__](lib.dx11.tex.GetTextureSize) 
- lib.dx11.tex [__RtvFromTexture2d__](lib.dx11.tex.RtvFromTexture2d) 
- lib.dx11.tex [__ShowTexture3d__](lib.dx11.tex.ShowTexture3d) 
- lib.dx11.tex [__SrvFromTexture2d__](lib.dx11.tex.SrvFromTexture2d) 
- lib.dx11.tex [__Texture2d__](lib.dx11.tex.Texture2d) 
- lib.dx11.tex [__Texture3d__](lib.dx11.tex.Texture3d) 
- lib.dx11.tex [__Texture3dComponents__](lib.dx11.tex.Texture3dComponents) 
- lib.dx11.tex [__UavFromTexture2d__](lib.dx11.tex.UavFromTexture2d) 
## lib.exec
- lib.exec [__BlendImages__](lib.exec.BlendImages)  -- Blends the connected input images with cross-fading and using a float index.
- lib.exec [__BlendScenes__](lib.exec.BlendScenes)  -- Uses a float index to alpha blend between draw scenes.
- lib.exec [__ExecRepeatedly__](lib.exec.ExecRepeatedly)  -- Controls how frequently the sub graph is being executed. 
- lib.exec [__Execute__](lib.exec.Execute)  -- Performs a sequence of drawing operations and then restores the graphics context. You can use it for grouping or activating and deactivating parts of your graphs.
- lib.exec [__ExecuteBufferUpdate__](lib.exec.ExecuteBufferUpdate) 
- lib.exec [__ExecuteOnce__](lib.exec.ExecuteOnce)  -- Executes the subgraph only once. This can be useful for initializing buffers or resetting states.
- lib.exec [__ExecuteRawBufferUpdate__](lib.exec.ExecuteRawBufferUpdate) 
- lib.exec [__ExecuteTextureUpdate__](lib.exec.ExecuteTextureUpdate)  -- A helper that first evaluates a command input before returning a texture2d. This can be useful for compute shader processing.
- lib.exec [__LogMessage__](lib.exec.LogMessage)  -- Prints a message to console log. 
- lib.exec [__Loop__](lib.exec.Loop)  -- Executes the sub graph multiple times. This can be very useful for iterating a drawing functions.
- lib.exec [__Once__](lib.exec.Once) 
- lib.exec [__ResetSubtreeTrigger__](lib.exec.ResetSubtreeTrigger) 
- lib.exec [__TimeClip__](lib.exec.TimeClip) 
## lib.exec.context
- lib.exec.context [__CamPosition__](lib.exec.context.CamPosition)  -- Returns the currentCamera properties
- lib.exec.context [__GetFloatVar__](lib.exec.context.GetFloatVar)  -- Fetches a float variable from the context. 
- lib.exec.context [__GetForegroundColor__](lib.exec.context.GetForegroundColor)  -- Gets the current foreground color from context.
- lib.exec.context [__GetIntVar__](lib.exec.context.GetIntVar)  -- Reads a variable from context
- lib.exec.context [__GetPosition__](lib.exec.context.GetPosition)  -- Gets the current position, rotation and scale in world so it can be applied to other transforms.
- lib.exec.context [__SetFloatVar__](lib.exec.context.SetFloatVar)  -- Writes a float value to the context float variable dictionary. 
- lib.exec.context [__SetIntVariable__](lib.exec.context.SetIntVariable)  -- Sets or overwrite an int variable that can be retrieved by [GetIntVar] further down (left in) the graph.
## lib.img.adjust
- lib.img.adjust [__AdjustColors__](lib.img.adjust.AdjustColors)  -- Adjusts various color properties of the incoming image and adds a slight vignette.
- lib.img.adjust [__Blur__](lib.img.adjust.Blur) 
- lib.img.adjust [__ChannelMixer__](lib.img.adjust.ChannelMixer)  -- Adjusts the color of an incoming image.
- lib.img.adjust [__ColorGrade__](lib.img.adjust.ColorGrade)  -- Adjusts the color grading of the incoming image for the Gain (highlights), Gamma (mid tones), Lift (Shadows).
- lib.img.adjust [__ColorGradeDepth__](lib.img.adjust.ColorGradeDepth)  -- A advanced color grade that uses a depth buffer based gradient look for additional effects.
- lib.img.adjust [__Crop__](lib.img.adjust.Crop)  -- Crops an image. Negative crop values add padding to the image with giving background colorl
- lib.img.adjust [__DepthBufferAsGrayScale__](lib.img.adjust.DepthBufferAsGrayScale)  -- Converts the provided depth buffer into a gray scale texture.
- lib.img.adjust [__DirectionalBlur__](lib.img.adjust.DirectionalBlur)  -- Blurs the incoming image along a direction angle. 
- lib.img.adjust [__KeyColor__](lib.img.adjust.KeyColor)  -- A simple color keyer
- lib.img.adjust [__RemapColor__](lib.img.adjust.RemapColor)  -- Replaces the colors of an image with a gradient depending on its brightness. 
- lib.img.adjust [__Tint__](lib.img.adjust.Tint)  -- Tints the bright and dark colors of an image.
- lib.img.adjust [__ToneMapping__](lib.img.adjust.ToneMapping) 
- lib.img.adjust [__TransformImage__](lib.img.adjust.TransformImage)  -- Rotates, Offsets and scales the incoming image
## lib.img.analyze
- lib.img.analyze [__CompareImages__](lib.img.analyze.CompareImages)  -- A simple helper to verify an image effect before and after. 
- lib.img.analyze [__ImageLevels__](lib.img.analyze.ImageLevels)  -- Visualize the image brightness distribution of an an image.
- lib.img.analyze [__WaveForm2__](lib.img.analyze.WaveForm2)  -- Visualizes the color and intensity distribution within an image by overlaying a Waveform and a Vectroscope.
## lib.img.fx
- lib.img.fx [__AdvancedFeedback__](lib.img.fx.AdvancedFeedback)  -- An advanced version of the [FluidFeedback] effect which much more versatile but harder to control.
- lib.img.fx [__AfterGlow2__](lib.img.fx.AfterGlow2) 
- lib.img.fx [__AsciiRender__](lib.img.fx.AsciiRender)  -- Draws the incoming image as shaded ascii characters similar to the matrix.
- lib.img.fx [__BubbleZoom__](lib.img.fx.BubbleZoom)  -- An image effect that enlarges the inner circular region with a smooth edge. Other words for this would be "Bulge", "Blob distort", "Fish Eye zoom".
- lib.img.fx [__ChromaticAbberation__](lib.img.fx.ChromaticAbberation) 
- lib.img.fx [__ChromaticDistortion__](lib.img.fx.ChromaticDistortion) 
- lib.img.fx [__CustomPixelShader__](lib.img.fx.CustomPixelShader)  -- Creates custom shader from a source parameter. This can be useful for prototyping.
- lib.img.fx [__DetectEdges__](lib.img.fx.DetectEdges)  -- Detect edges in the incoming image. 
- lib.img.fx [__Displace__](lib.img.fx.Displace) 
- lib.img.fx [__DistortAndShade__](lib.img.fx.DistortAndShade) 
- lib.img.fx [__EdgeRepeat__](lib.img.fx.EdgeRepeat)  -- Repeats (stretches) pixels of the input image along a line.
- lib.img.fx [__FakeLight__](lib.img.fx.FakeLight)  -- Applies a fake shading to the image.
- lib.img.fx [__FluidFeedback__](lib.img.fx.FluidFeedback)  -- An example how feedback combined with displacement can lead to a variety of effects.
- lib.img.fx [__GlitchDisplace__](lib.img.fx.GlitchDisplace) 
- lib.img.fx [__Glow__](lib.img.fx.Glow) 
- lib.img.fx [__HoneyCombTiles__](lib.img.fx.HoneyCombTiles) 
- lib.img.fx [__MirrorRepeat__](lib.img.fx.MirrorRepeat) 
- lib.img.fx [__MosiacTiling__](lib.img.fx.MosiacTiling)  -- This subdevides the incoming image into resursive tiles.
- lib.img.fx [__NormalMap__](lib.img.fx.NormalMap)  -- Converts a brightnes of an image into normal map that can be use with [SetMaterial].
- lib.img.fx [__PolarCoordinates__](lib.img.fx.PolarCoordinates)  -- Applies a polar coordiante transformation that converts between circular and rectangluar coordinates. 
- lib.img.fx [__RgbTV__](lib.img.fx.RgbTV)  -- A vintage tv-glitch effect
- lib.img.fx [__SimpleLiquid__](lib.img.fx.SimpleLiquid)  -- A port of " simple detailed fluid" https://www.shadertoy.com/view/sl3Szs by lomateron
- lib.img.fx [__SimpleLiquid2__](lib.img.fx.SimpleLiquid2)  -- This Simple Detailed Fluid effect is a port the of https://www.shadertoy.com/view/sl3Szs by Lomateron.
- lib.img.fx [__SortPixelGlitch__](lib.img.fx.SortPixelGlitch)  -- veAn interesting image glitch effect
- lib.img.fx [__Steps__](lib.img.fx.Steps)  -- A versatile effect that uses the value of the input image to draw "steps". These can be shaded and animated.
- lib.img.fx [__TriangleGridTransition__](lib.img.fx.TriangleGridTransition) 
## lib.img.fx.obsolete
- lib.img.fx.obsolete [__AfterGlow__](lib.img.fx.obsolete.AfterGlow) 
## lib.img.generate
- lib.img.generate [__Blob__](lib.img.generate.Blob)  -- A very versatile generator for rectangles, circles, blobs, vignets and many other things.
- lib.img.generate [__Blob2__](lib.img.generate.Blob2)  -- An updated version of Blob with easier to control parameters.
- lib.img.generate [__CheckerBoard__](lib.img.generate.CheckerBoard) 
- lib.img.generate [__FractalNoise__](lib.img.generate.FractalNoise)  -- Generates an animated 2d perlin noise. 
- lib.img.generate [__FraserGrid__](lib.img.generate.FraserGrid)  -- Basis for the Fräser spiral illusion
- lib.img.generate [__Grain__](lib.img.generate.Grain)  -- Adds animated grain or (I.e. pixel noise) to an image.
- lib.img.generate [__KochKaleidoskope__](lib.img.generate.KochKaleidoskope) 
- lib.img.generate [__LinearGradient__](lib.img.generate.LinearGradient)  -- Renders a linear color ramp defined by a gradient. Can be very useful in combination with [Steps].
- lib.img.generate [__LoadImage__](lib.img.generate.LoadImage)  -- Loads an image file as a Texture2d.
- lib.img.generate [__LoadImageFromUrl__](lib.img.generate.LoadImageFromUrl)  -- Loads an image file with the given URL. Does not do any caching
- lib.img.generate [__NGon__](lib.img.generate.NGon)  -- Renders a polygone shape similar to [Blob] or [RoundedRect]
- lib.img.generate [__NumberPattern__](lib.img.generate.NumberPattern)  -- Renders columns for values numbers that can be driven be an input texture. 
- lib.img.generate [__RadialGradient__](lib.img.generate.RadialGradient) 
- lib.img.generate [__Raster__](lib.img.generate.Raster)  -- Generates a wide range of different raster patterns.
- lib.img.generate [__RenderTarget__](lib.img.generate.RenderTarget)  -- The primary method of rending 3d data into a 2d  image textue. 
- lib.img.generate [__RequestUrl__](lib.img.generate.RequestUrl)  -- Requests an api
- lib.img.generate [__Rings__](lib.img.generate.Rings) 
- lib.img.generate [__RoundedRect__](lib.img.generate.RoundedRect) 
- lib.img.generate [__RyojiPattern1__](lib.img.generate.RyojiPattern1) 
- lib.img.generate [__RyojiPattern2__](lib.img.generate.RyojiPattern2)  -- A pattern generator inspired by the work of Ryoji Ikeda. It subdivides the image space recursesivly and can generate a range of different patterns.
- lib.img.generate [__SinForm__](lib.img.generate.SinForm) 
- lib.img.generate [__Sketch__](lib.img.generate.Sketch)  -- Allows to add sketches as annoations or storyboards.
- lib.img.generate [__SlidingHistory__](lib.img.generate.SlidingHistory)  -- Generates a wave form image by feeding in a horizontal texture line at the bottom of the texture.
- lib.img.generate [__VoronoiCells__](lib.img.generate.VoronoiCells) 
- lib.img.generate [__ZollnerPattern__](lib.img.generate.ZollnerPattern) 
## lib.img.use
- lib.img.use [__Blend__](lib.img.use.Blend)  -- Blends two images.
- lib.img.use [__BlendWithMask__](lib.img.use.BlendWithMask)  -- Blends two images by the brightness of a 3rd mask image.
- lib.img.use [__Combine3Images__](lib.img.use.Combine3Images)  -- A node to combine 3 input images into the RGBA-channels of a new one.
- lib.img.use [__PickTexture__](lib.img.use.PickTexture)  -- Picks one of the connected textures.
- lib.img.use [__RenderWithMotionBlur__](lib.img.use.RenderWithMotionBlur)  -- This will render multiple instances of the incoming op each pass with slightly offset local time.
## lib.img.video
- lib.img.video [__PlayVideo__](lib.img.video.PlayVideo) 
- lib.img.video [__PlayVideoClip__](lib.img.video.PlayVideoClip) 
## lib.io.audio
- lib.io.audio [__AudioFrequencies__](lib.io.audio.AudioFrequencies) 
- lib.io.audio [__AudioReaction__](lib.io.audio.AudioReaction) 
- lib.io.audio [__DetectBeatOffset__](lib.io.audio.DetectBeatOffset)  -- Experimental attempt to constantly adjust BPM rate and sync offset to external audio source.
- lib.io.audio [__DetectBpm__](lib.io.audio.DetectBpm) 
## lib.io.file
- lib.io.file [__FilesInFolder__](lib.io.file.FilesInFolder) 
- lib.io.file [__LineTextPoints__](lib.io.file.LineTextPoints) 
- lib.io.file [__LoadSvg__](lib.io.file.LoadSvg)  -- Loads an SVG file as points so it can be rendered as points or lines.
- lib.io.file [__ReadFile__](lib.io.file.ReadFile) 
- lib.io.file [__UnsplashAPI__](lib.io.file.UnsplashAPI)  -- Fetch image urls from Unsplash API. Use [LoadImageFromUrl] to load the results.
- lib.io.file [__WriteToFile__](lib.io.file.WriteToFile) 
## lib.io.input
- lib.io.input [__KeyboardInput__](lib.io.input.KeyboardInput) 
- lib.io.input [__MouseInput__](lib.io.input.MouseInput) 
## lib.io.midi
- lib.io.midi [__LinkToMidiTime__](lib.io.midi.LinkToMidiTime)  -- This helper uses the midi time clock events to drive the playback time. 
- lib.io.midi [__MidiClip__](lib.io.midi.MidiClip) 
- lib.io.midi [__MidiInput__](lib.io.midi.MidiInput)  -- Provides input from connected Midi devices. As a default, the Midi range from 0 ... 127 is mapped to an output range from 0 .. 1 which can be adjusted with the parameters.
- lib.io.midi [__SelectFloatFromDict__](lib.io.midi.SelectFloatFromDict)  -- Parses a dictionary and converts a single value to a float
## lib.io.osc
- lib.io.osc [__OscInput__](lib.io.osc.OscInput) 
## lib.io.time
- lib.io.time [__ClipTime__](lib.io.time.ClipTime) 
- lib.io.time [__LastFrameDuration__](lib.io.time.LastFrameDuration) 
- lib.io.time [__RunTime__](lib.io.time.RunTime)  -- Returns the application runtime in seconds.
- lib.io.time [__SetCommandTime__](lib.io.time.SetCommandTime)  -- Overrides the animation time of a sub command graph.
- lib.io.time [__SetPlaybackSpeed__](lib.io.time.SetPlaybackSpeed)  -- An advanced option that allows to slowdown the playback (including audio). 
- lib.io.time [__SetPlaybackTime__](lib.io.time.SetPlaybackTime)  -- An advanced playback control that will move the current playhead to the defined time. 
- lib.io.time [__StopWatch__](lib.io.time.StopWatch)  -- A stopwatch that can stop, measure and keep time and thus measure durations.
- lib.io.time [__Time__](lib.io.time.Time) 
## lib.io.time.vj
- lib.io.time.vj [__ForwardBeatTaps__](lib.io.time.vj.ForwardBeatTaps)  -- A helper op that forwards beat tapping to T3 interfaces. 
- lib.io.time.vj [__SetBpm__](lib.io.time.vj.SetBpm)  -- DANGER: Overriding the BPM-rate will interfere with your playback and animation speed. 
- lib.io.time.vj [__SetSpeedFactors__](lib.io.time.vj.SetSpeedFactors)  -- Speed factors are multiplied to most animation operators like [AnimValue] and [Counter].
## lib.io.video
- lib.io.video [__NdiInput__](lib.io.video.NdiInput)  -- NDI live video input
- lib.io.video [__SpoutInput__](lib.io.video.SpoutInput)  -- Spout live video input
- lib.io.video [__SpoutOutput__](lib.io.video.SpoutOutput)  -- Spout live video output.
## lib.math.bool
- lib.math.bool [__All__](lib.math.bool.All)  -- Returns true if all of the connected booleans are true.
- lib.math.bool [__And__](lib.math.bool.And)  -- Returns True if both inputs are true.
- lib.math.bool [__Any__](lib.math.bool.Any)  -- Returns true if any of its inputs are true
- lib.math.bool [__Boolean__](lib.math.bool.Boolean) 
- lib.math.bool [__BoolToFloats__](lib.math.bool.BoolToFloats) 
- lib.math.bool [__BoolToInt__](lib.math.bool.BoolToInt) 
- lib.math.bool [__DelayTrigger__](lib.math.bool.DelayTrigger)  -- Delays the change of boolean flag. This can be useful for implementation interaction where a value needs to stay true for minimum duration.
- lib.math.bool [__FlipFlop__](lib.math.bool.FlipFlop)  -- Hold the "activated" state of a boolean.
- lib.math.bool [__HasTimeChanged__](lib.math.bool.HasTimeChanged)  -- Triggers a bool, if time was scrubbed back in timeline by user or by looping
- lib.math.bool [__HasValueChanged__](lib.math.bool.HasValueChanged) 
- lib.math.bool [__HasValueIncreased__](lib.math.bool.HasValueIncreased) 
- lib.math.bool [__Invert__](lib.math.bool.Invert) 
- lib.math.bool [__Not__](lib.math.bool.Not)  -- Combines two boolean values with a not operation.
- lib.math.bool [__Or__](lib.math.bool.Or)  -- Returns true if one of it's to imputs is true.
- lib.math.bool [__Trigger__](lib.math.bool.Trigger)  -- Returns a boolean that gets reset to false on the next frame.
## lib.math.curve
- lib.math.curve [__CurvesToTexture__](lib.math.curve.CurvesToTexture)  -- Tip: Hold Shift for snapping. Press F to extend view to selection.
- lib.math.curve [__SampleCurve__](lib.math.curve.SampleCurve) 
## lib.math.float
- lib.math.float [__Abs__](lib.math.float.Abs)  -- the absolute value of a number
- lib.math.float [__Add__](lib.math.float.Add) 
- lib.math.float [__AmplifyValues__](lib.math.float.AmplifyValues)  -- A helper that  smooths or amplifies a value list over time.
- lib.math.float [__Atan2__](lib.math.float.Atan2)  -- Returns the arc tangents of a vector.
- lib.math.float [__BlendValues__](lib.math.float.BlendValues)  -- Blend a number of incoming values with a float value.
- lib.math.float [__Ceil__](lib.math.float.Ceil)  -- Rounds to the next highest integer value.
- lib.math.float [__Clamp__](lib.math.float.Clamp) 
- lib.math.float [__Compare__](lib.math.float.Compare) 
- lib.math.float [__Cos__](lib.math.float.Cos) 
- lib.math.float [__Damp__](lib.math.float.Damp)  -- Damps (I.e. smooths or filters) an incoming value with the following methods:
- lib.math.float [__DampVec3__](lib.math.float.DampVec3)  -- Damps the incoming vector.
- lib.math.float [__DetectPulse__](lib.math.float.DetectPulse)  -- Detects if rapid changes within an input signal exceed a threshold. This can be useful for detecting beats in OSC or audio signals.
- lib.math.float [__Div__](lib.math.float.Div) 
- lib.math.float [__FloatToInt__](lib.math.float.FloatToInt) 
- lib.math.float [__Floor__](lib.math.float.Floor) 
- lib.math.float [__HasValueDecreased__](lib.math.float.HasValueDecreased) 
- lib.math.float [__IntsToBuffer__](lib.math.float.IntsToBuffer) 
- lib.math.float [__InvertFloat__](lib.math.float.InvertFloat)  -- Negates a float value.
- lib.math.float [__IsGreater__](lib.math.float.IsGreater) 
- lib.math.float [__Lerp__](lib.math.float.Lerp)  -- Blends between two values (lerp). 
- lib.math.float [__Modulo__](lib.math.float.Modulo) 
- lib.math.float [__Multiply__](lib.math.float.Multiply) 
- lib.math.float [__PeakLevel__](lib.math.float.PeakLevel) 
- lib.math.float [__PerlinNoise__](lib.math.float.PerlinNoise) 
- lib.math.float [__PickFloat__](lib.math.float.PickFloat)  -- Picks a Value from the connected float inputs.
- lib.math.float [__PickFloatList__](lib.math.float.PickFloatList) 
- lib.math.float [__PickInt__](lib.math.float.PickInt) 
- lib.math.float [__Pow__](lib.math.float.Pow) 
- lib.math.float [__Random__](lib.math.float.Random) 
- lib.math.float [__Remap__](lib.math.float.Remap) 
- lib.math.float [__Round__](lib.math.float.Round)  -- Adanced version of rounding. See https://www.desmos.com/calculator/rojg8taxot for more additional details.
- lib.math.float [__Sin__](lib.math.float.Sin) 
- lib.math.float [__SmoothStep__](lib.math.float.SmoothStep) 
- lib.math.float [__Sub__](lib.math.float.Sub)  -- Substracts two float values.
- lib.math.float [__Sum__](lib.math.float.Sum) 
- lib.math.float [__Value__](lib.math.float.Value) 
- lib.math.float [__ValueToRate__](lib.math.float.ValueToRate) 
## lib.math.floats
- lib.math.floats [__ComposeVec3FromList__](lib.math.floats.ComposeVec3FromList)  -- Composes a Vector3 by selecting floats from a list. 
- lib.math.floats [__DampPeakDecay__](lib.math.floats.DampPeakDecay)  -- Compares the current input value to the current damped value. If the input value is great, it is imediately used and no damping applied.
- lib.math.floats [__DeltaSinceLastFrame__](lib.math.floats.DeltaSinceLastFrame)  -- Returns the change of the value during the last frame (or a giving smoothing average).
- lib.math.floats [__FloatListLength__](lib.math.floats.FloatListLength) 
- lib.math.floats [__FloatsToList__](lib.math.floats.FloatsToList)  -- Combines conneted float values into a List.
- lib.math.floats [__KeepFloatValues__](lib.math.floats.KeepFloatValues)  -- Builds a list of float values (e.g. a Cycle buffer) but collecting float values at the beginning of the list.
- lib.math.floats [__PickFloatFromList__](lib.math.floats.PickFloatFromList)  -- Picks a float value from the connected float list. 
- lib.math.floats [__PlaybackFFT__](lib.math.floats.PlaybackFFT)  -- Returns the bass audio FFT buffer during soundtrack playback.
- lib.math.floats [__RemapValues__](lib.math.floats.RemapValues)  -- Takes in a list of Vector2 and picks the y component of the pair where X is closest to LoopupValue
- lib.math.floats [__SmoothValues__](lib.math.floats.SmoothValues)  -- Smooths a list of value by applying a smoothing window.
- lib.math.floats [__SumRange__](lib.math.floats.SumRange)  -- Takes a <FloatList> and sums up the values of the given index range'  limits.
- lib.math.floats [__ValuesToTexture__](lib.math.floats.ValuesToTexture) 
## lib.math.int
- lib.math.int [__AddInts__](lib.math.int.AddInts) 
- lib.math.int [__ClampInt__](lib.math.int.ClampInt) 
- lib.math.int [__CompareInt__](lib.math.int.CompareInt) 
- lib.math.int [__CountInt__](lib.math.int.CountInt)  -- A helper operator that counts evaluations as an integer. 
- lib.math.int [__DateTimeInSecs__](lib.math.int.DateTimeInSecs)  -- Returns the seconds since 1970.
- lib.math.int [__HasIntChanged__](lib.math.int.HasIntChanged) 
- lib.math.int [__IntAdd__](lib.math.int.IntAdd) 
- lib.math.int [__IntDiv__](lib.math.int.IntDiv) 
- lib.math.int [__IntToFloat__](lib.math.int.IntToFloat) 
- lib.math.int [__IntValue__](lib.math.int.IntValue) 
- lib.math.int [__IsIntEven__](lib.math.int.IsIntEven) 
- lib.math.int [__MaxInt__](lib.math.int.MaxInt)  -- Gets the maximum integer of the connected inputs.
- lib.math.int [__MinInt__](lib.math.int.MinInt) 
- lib.math.int [__ModInt__](lib.math.int.ModInt)  -- Modulo for integers
- lib.math.int [__MultiplyInt__](lib.math.int.MultiplyInt) 
- lib.math.int [__SubInts__](lib.math.int.SubInts)  -- Substracts int B from int A.
## lib.math.size2
- lib.math.size2 [__Int2ToSize2__](lib.math.size2.Int2ToSize2) 
- lib.math.size2 [__Int3FromInts__](lib.math.size2.Int3FromInts) 
- lib.math.size2 [__MakeResolution__](lib.math.size2.MakeResolution) 
- lib.math.size2 [__RequestedResolution__](lib.math.size2.RequestedResolution)  -- Returns the current resolution requested by the current output window.
- lib.math.size2 [__ScaleResolution__](lib.math.size2.ScaleResolution) 
- lib.math.size2 [__ScaleSize__](lib.math.size2.ScaleSize) 
- lib.math.size2 [__Size2Components__](lib.math.size2.Size2Components) 
## lib.math.vec2
- lib.math.vec2 [__AddVec2__](lib.math.vec2.AddVec2) 
- lib.math.vec2 [__DampVec2__](lib.math.vec2.DampVec2)  -- Smooths the incoming Vector2.
- lib.math.vec2 [__Float2ToVector2__](lib.math.vec2.Float2ToVector2) 
- lib.math.vec2 [__GridPosition__](lib.math.vec2.GridPosition)  -- Converts an index to a grid raster position and sizes that can be used to draw a [Layer2d].
- lib.math.vec2 [__Int2ToVector2__](lib.math.vec2.Int2ToVector2) 
- lib.math.vec2 [__PerlinNoise2__](lib.math.vec2.PerlinNoise2) 
- lib.math.vec2 [__PickVector2__](lib.math.vec2.PickVector2)  -- Select one Vector2 of many, like a switch.
- lib.math.vec2 [__ScaleVector2__](lib.math.vec2.ScaleVector2) 
- lib.math.vec2 [__Vector2ToFloat2__](lib.math.vec2.Vector2ToFloat2) 
## lib.math.vec3
- lib.math.vec3 [__AddVec3__](lib.math.vec3.AddVec3) 
- lib.math.vec3 [__BlendVector3__](lib.math.vec3.BlendVector3)  -- Blends (lerps) two vectors
- lib.math.vec3 [__EulerToAxisAngle__](lib.math.vec3.EulerToAxisAngle)  -- Converts 3 euler angels headling, pitch, yaw into an axis and angle representation.
- lib.math.vec3 [__Float3ToVector3__](lib.math.vec3.Float3ToVector3) 
- lib.math.vec3 [__LerpVec3__](lib.math.vec3.LerpVec3)  -- Blends between two values (Lerp). 
- lib.math.vec3 [__Magnitude__](lib.math.vec3.Magnitude)  -- Returns the length of a Vector3
- lib.math.vec3 [__NormalizeVector3__](lib.math.vec3.NormalizeVector3) 
- lib.math.vec3 [__PerlinNoise3__](lib.math.vec3.PerlinNoise3) 
- lib.math.vec3 [__PickVector3__](lib.math.vec3.PickVector3)  -- Select one Vector3 of many, like a switch.
- lib.math.vec3 [__RotateVector3__](lib.math.vec3.RotateVector3)  -- Rotates a vector around an axis
- lib.math.vec3 [__ScaleVector3__](lib.math.vec3.ScaleVector3) 
- lib.math.vec3 [__Vec3Distances__](lib.math.vec3.Vec3Distances)  -- Computes the distance between two vectors
- lib.math.vec3 [__Vector3ToFloat3__](lib.math.vec3.Vector3ToFloat3) 
## lib.math.vec4
- lib.math.vec4 [__Float4ToVector4__](lib.math.vec4.Float4ToVector4)  -- Defines a Vecor4 (I.e. a color) by  combining 4 float values.
- lib.math.vec4 [__PickColor__](lib.math.vec4.PickColor)  -- Picks a color of the connected inputs
- lib.math.vec4 [__RgbaToColor__](lib.math.vec4.RgbaToColor) 
- lib.math.vec4 [__Vector4ToFloat4__](lib.math.vec4.Vector4ToFloat4) 
## lib.point.combine
- lib.point.combine [__BlendMeshVertices__](lib.point.combine.BlendMeshVertices)  -- Blends between two sets of mesh vertices. This only yields meaningful (I.e. predicatable results) for mesh with same vertex count and topology.
- lib.point.combine [__BlendPoints__](lib.point.combine.BlendPoints) 
- lib.point.combine [__CombineBuffers__](lib.point.combine.CombineBuffers)  -- Combines multiple buffers of the same type (like points).
- lib.point.combine [__PairPointsForGridWalkLines__](lib.point.combine.PairPointsForGridWalkLines)  -- Special effects operator that works nicely with [CollectSpawnPoints].
- lib.point.combine [__PairPointsForLines__](lib.point.combine.PairPointsForLines)  -- Combines to point buffers so they can be drawn with connection lines between points.
- lib.point.combine [__PairPointsForSplines__](lib.point.combine.PairPointsForSplines)  -- Combines two lists of points into a buffer for rendering them as splines.
- lib.point.combine [__PickPointList__](lib.point.combine.PickPointList)  -- Switches between different point buffers.
## lib.point.draw
- lib.point.draw [__DrawBillboards__](lib.point.draw.DrawBillboards)  -- Draws points and billboard or quads. This a operators is very flexible and allows for a large spectrum of effects.
- lib.point.draw [__DrawConnectionLines__](lib.point.draw.DrawConnectionLines) 
- lib.point.draw [__DrawLines__](lib.point.draw.DrawLines)  -- Draws the a point buffer as lines. The lines will be aligned to the camera, but their width will shrink with distance to the camera. You can override this with the ScaleWithDistance parameter. We use the point’s W attribute as a scale factor for the line width. If the W attribute of a point is NaN (Not a Number) that point is not being drawn and acts as a separator between the adjacent line segments. This allow a point buffer to contain multiple disconnected line segments.
- lib.point.draw [__DrawLinesBuildup__](lib.point.draw.DrawLinesBuildup)  -- Renders incomming points are growing strokes. The points' W attribute has the encode the U progress of the the extend of the strokes. 
- lib.point.draw [__DrawPoints__](lib.point.draw.DrawPoints)  -- Draws a point buffer with the set camera, transform and fog. The points are drawn as camera-facing billboards, ignoring the point orientation. The W attribute of the points is used for scaling. This can be controlled with the UseWForSize parameter.
- lib.point.draw [__DrawPointsAsSpheres__](lib.point.draw.DrawPointsAsSpheres)  -- Draws a point buffer as PBR shaded balls using the attributes defined by [SetMaterial].
- lib.point.draw [__DrawRayLines__](lib.point.draw.DrawRayLines)  -- A special line renderer that draws camera facing 3d geometry lines without corner metering that can intersect the near plane.
- lib.point.draw [__DrawRibbons__](lib.point.draw.DrawRibbons) 
## lib.point.generate
- lib.point.generate [__APoint__](lib.point.generate.APoint)  -- A single point. You can use [JoinLists] and [ListToBuffer] to convert to GPU points.
- lib.point.generate [__DoyleSpiralPoints2__](lib.point.generate.DoyleSpiralPoints2) 
- lib.point.generate [__GridPoints__](lib.point.generate.GridPoints)  -- Creates a buffer of GPU points distributed on a rectangular grid.
- lib.point.generate [__HexGridPoints__](lib.point.generate.HexGridPoints) 
- lib.point.generate [__LinePoints__](lib.point.generate.LinePoints)  -- Define points from a source position to a direction.
- lib.point.generate [__MeshVerticesToPoints__](lib.point.generate.MeshVerticesToPoints)  -- A helper method to analyze meshes.
- lib.point.generate [__PointsOnMesh__](lib.point.generate.PointsOnMesh)  -- Get evenly distributed points on mesh. Note that the initial evaluation of the Mesh is extremely slow and should not be done on every frame.
- lib.point.generate [__PointTrail__](lib.point.generate.PointTrail) 
- lib.point.generate [__RadialPoints__](lib.point.generate.RadialPoints)  -- A versatile generate of circual point sets that can create a variaty of circles, spirals, helixes, etc.
- lib.point.generate [__RepeatAtGPoints__](lib.point.generate.RepeatAtGPoints)  -- Repeats a list of GPU points at positions provided by another list of points. The orientation of the target points can be applied, so this operator can be used to create point instanciation.
- lib.point.generate [__RepetitionPoints__](lib.point.generate.RepetitionPoints)  -- Generate a list of points by repeating a transform operation.
- lib.point.generate [__SpherePoints__](lib.point.generate.SpherePoints) 
- lib.point.generate [__SubdivideLinePoints__](lib.point.generate.SubdivideLinePoints)  -- Inserts additional points between line points
## lib.point.helper
- lib.point.helper [__CommonPointSets__](lib.point.helper.CommonPointSets)  -- Provides a set of useful point lists that can be used to draw shapes or lines.
- lib.point.helper [__CrossLinePoints__](lib.point.helper.CrossLinePoints)  -- A simple helper that generates a point list for 3 crossing lines that be be used as a visual marker.
- lib.point.helper [__LoadObjAsPoints__](lib.point.helper.LoadObjAsPoints)  -- Loads an OBJ point cloud file. These files can be generated with Blender or MeshLab and can contain color information.
- lib.point.helper [__PickPoints__](lib.point.helper.PickPoints)  -- llSelects points from the given criteria
## lib.point.io
- lib.point.io [__PointsToCPU__](lib.point.io.PointsToCPU)  -- Fetches a point-list from GPU to CPU. This can be useful for later exporting to file (e.g. with [ExportPointList])
## lib.point.modify
- lib.point.modify [__CustomPointShader__](lib.point.modify.CustomPointShader)  -- A very fast method of writing simple compute shaders to manipulate the connected points.
- lib.point.modify [__DisplacePoints2d__](lib.point.modify.DisplacePoints2d)  -- Applies a displacement to the currenty point position.
- lib.point.modify [__LinearSamplePointAttributes__](lib.point.modify.LinearSamplePointAttributes)  -- A variation of [SamplePointAttributes] that uses the point index instead of texture mapping.
- lib.point.modify [__ResampleLinePoints__](lib.point.modify.ResampleLinePoints) 
- lib.point.modify [__SamplePointAttributes__](lib.point.modify.SamplePointAttributes) 
- lib.point.modify [__SamplePointsByCameraDistance__](lib.point.modify.SamplePointsByCameraDistance) 
- lib.point.modify [__SelectPoints__](lib.point.modify.SelectPoints)  -- Simulates a selection of points by setting the W attribute.
- lib.point.modify [__SetPointsW__](lib.point.modify.SetPointsW)  -- Sets the W attribute of points from a curve.
## lib.point.noise
- lib.point.noise [__AddNoise__](lib.point.noise.AddNoise) 
- lib.point.noise [__PointAttributeFromNoise__](lib.point.noise.PointAttributeFromNoise) 
- lib.point.noise [__RandomizePoints__](lib.point.noise.RandomizePoints) 
## lib.point.sim
- lib.point.sim [__ApplyRandomWalk__](lib.point.sim.ApplyRandomWalk)  -- Applies random steps to the position and rotation of points.
- lib.point.sim [__DispersePoints__](lib.point.sim.DispersePoints)  -- A test to get nearest neighbour search working.
- lib.point.sim [__GridWalkPoints__](lib.point.sim.GridWalkPoints)  -- Move Points as agents along grid lines. This can be useful in combination with [CollectSpawnPoints]
- lib.point.sim [__GrowStrains__](lib.point.sim.GrowStrains)  -- Uses CollectedSpawnPoints and lines to animate W
- lib.point.sim [__ParticleSimulation__](lib.point.sim.ParticleSimulation)  -- Collects emit points into a buffer and increases their age over time. The age is stored in the W parameter of the points.
- lib.point.sim [__PointSimulation__](lib.point.sim.PointSimulation)  -- Creates a simulation buffer for applying simulation like force fields, curl noise or flocking simulation. It initially creates a copy of the connected source point buffer. You can then reset to this initial state or constantly blend towards this original state. This can be very helpful to "mix in" a valid state and thus keeping a simulation under control.
- lib.point.sim [__SamplePointSimAttributes__](lib.point.sim.SamplePointSimAttributes)  -- Affects a point simulation by sampling a 2d texture.
- lib.point.sim [__SimBlendTo__](lib.point.sim.SimBlendTo) 
- lib.point.sim [__SimCentricalForce__](lib.point.sim.SimCentricalForce)  -- Applies are directed force to points (acceleration stored in W). Use [SimForwardMovement] to move them as agents.
- lib.point.sim [__SimDirectedForce__](lib.point.sim.SimDirectedForce) 
- lib.point.sim [__SimFollowMeshSurface__](lib.point.sim.SimFollowMeshSurface)  -- An updated version of [FollowMeshSurface] that applies the movement on the original buffer.
- lib.point.sim [__SimForces__](lib.point.sim.SimForces) 
- lib.point.sim [__SimForwardMovement__](lib.point.sim.SimForwardMovement)  -- Moves point similar to particles into the direction of their Orientation and with W as their current velocity.
- lib.point.sim [__SimNoise__](lib.point.sim.SimNoise) 
## lib.point.svg
- lib.point.svg [__PrepareSvgLineTransition__](lib.point.svg.PrepareSvgLineTransition)  -- This will iterate over the length all line segments and compute offsets into W. 
## lib.point.transform
- lib.point.transform [__FindClosestPointsOnMesh__](lib.point.transform.FindClosestPointsOnMesh) 
- lib.point.transform [__OrientPoints__](lib.point.transform.OrientPoints)  -- Orients the rotation of points so that Z points towards a center. 
- lib.point.transform [__PolarTransformPoints__](lib.point.transform.PolarTransformPoints)  -- Reprojects points from a rectangular space to radial coordinate system
- lib.point.transform [__SnapToPoints__](lib.point.transform.SnapToPoints)  -- Generate a new point buffer with points snapped to other points if distance is below a threshold.
- lib.point.transform [__SoftTransformPoints__](lib.point.transform.SoftTransformPoints)  -- Transforms points inside a volume. Experimenting with different FallOff parameters can provide a wide variety of effects.
- lib.point.transform [__TransformFromClipSpace__](lib.point.transform.TransformFromClipSpace)  -- Transforms Point positions from world to clipspace.
- lib.point.transform [__TransformPoints__](lib.point.transform.TransformPoints)  -- Transforms incoming points.
- lib.point.transform [__TransformSomePoints__](lib.point.transform.TransformSomePoints)  -- Transform some points
- lib.point.transform [__WrapPoints__](lib.point.transform.WrapPoints)  -- Wraps points within a boundary volume.
## lib.sprite
- lib.sprite [__DrawPointSprites__](lib.sprite.DrawPointSprites) 
- lib.sprite [__DrawPointSpritesShaded__](lib.sprite.DrawPointSpritesShaded) 
- lib.sprite [__TextSprites__](lib.sprite.TextSprites)  -- Creates Points and Sprites from a text that can be animated and then rendered with [DrawPointSprites] or [DrawPointSpritesShaded].
## lib.string
- lib.string [__AString__](lib.string.AString)  -- Can be used to define a text string that can be used later.
- lib.string [__BuildRandomString__](lib.string.BuildRandomString)  -- Produces a wide selection of text writer effects that 
- lib.string [__ChangeCase__](lib.string.ChangeCase)  -- Changes a case of string to upper or lower case.
- lib.string [__CombineStrings__](lib.string.CombineStrings)  -- Combines any number with strings with the provided optional seperator.
- lib.string [__FloatToString__](lib.string.FloatToString)  -- Converts a float value into a string.
- lib.string [__IntToString__](lib.string.IntToString)  -- Converts an [IntValue] to a string.
- lib.string [__JoinStringList__](lib.string.JoinStringList)  -- Joins the members of a string with with a separator.
- lib.string [__MockStrings__](lib.string.MockStrings)  -- A small selection of strings of different categories.
- lib.string [__PickString__](lib.string.PickString)  -- Picks a string of multiple connected.
- lib.string [__PickStringPart__](lib.string.PickStringPart)  -- Gets a lines, words or charactsr from the input string. Good for type writer effects, etc.
- lib.string [__RandomString__](lib.string.RandomString)  -- Returns a random word per beat.
- lib.string [__SearchAndReplace__](lib.string.SearchAndReplace)  -- Looks for an characters or strings in within another string and returns are new string with the matches replaced.
- lib.string [__StringRepeat__](lib.string.StringRepeat)  -- Repeats a string multiple times.
## lib.string.buffers
- lib.string.buffers [__StringBuilder__](lib.string.buffers.StringBuilder) 
- lib.string.buffers [__StringBuilderToString__](lib.string.buffers.StringBuilderToString) 
- lib.string.buffers [__StringInsert__](lib.string.buffers.StringInsert) 
## lib.string.datetime
- lib.string.datetime [__CountDown__](lib.string.datetime.CountDown)  -- Prints a formatted string counting down a duration or time to/since a fixed date
- lib.string.datetime [__DateTimeToString__](lib.string.datetime.DateTimeToString) 
- lib.string.datetime [__TimeToString__](lib.string.datetime.TimeToString) 
## lib.string.list
- lib.string.list [__PickFromStringList__](lib.string.list.PickFromStringList) 
- lib.string.list [__SplitString__](lib.string.list.SplitString)  -- Splits a string by the provided separation character.
- lib.string.list [__StringLength__](lib.string.list.StringLength) 
