## lib.3d
- lib.3d [__DrawScreenQuad__](lib.3d.DrawScreenQuad) 
- lib.3d [__GridPlane__](lib.3d.GridPlane) 
- lib.3d [__Layer2d__](lib.3d.Layer2d) 
- lib.3d [__RenderQuad__](lib.3d.RenderQuad) 
- lib.3d [__Shear__](lib.3d.Shear)  -- Applies a shearing transformation to the transform matrix.
- lib.3d [__Text__](lib.3d.Text) 
- lib.3d [__TextGrid__](lib.3d.TextGrid) 
- lib.3d [__TextOutlines__](lib.3d.TextOutlines) 
- lib.3d [__Transform__](lib.3d.Transform)  -- Moves, Scales and Rotates the sub graph. 
## lib.3d.gizmo
- lib.3d.gizmo [__BoundingSphere__](lib.3d.gizmo.BoundingSphere)  -- A gizmo for debug visualization
- lib.3d.gizmo [__GridPlaneGizmo__](lib.3d.gizmo.GridPlaneGizmo) 
- lib.3d.gizmo [__Locator__](lib.3d.gizmo.Locator)  -- Provides a 3d position in world space that can but used to drive other components.
- lib.3d.gizmo [__SphereGizmo__](lib.3d.gizmo.SphereGizmo) 
- lib.3d.gizmo [__VisibleGizmos__](lib.3d.gizmo.VisibleGizmos)  -- Only executes the subgraph if the set visibility matches the visibility of the evaluation context.
- lib.3d.gizmo [__VisualizePoints__](lib.3d.gizmo.VisualizePoints) 
## lib.3d.helper
- lib.3d.helper [__ApplyTransformMatrix__](lib.3d.helper.ApplyTransformMatrix) 
- lib.3d.helper [__DrawLineGrid__](lib.3d.helper.DrawLineGrid)  -- Renders a grid of lines in the given scaling. 
- lib.3d.helper [__SwitchBlendState__](lib.3d.helper.SwitchBlendState)  -- Switches between different blend state ops.
- lib.3d.helper [__TransformMatrix__](lib.3d.helper.TransformMatrix)  -- Composes a transformation matrix from translate, scale and rotation that can be used inside shaders
- lib.3d.helper [__VisualizeTBN__](lib.3d.helper.VisualizeTBN)  -- Draws normals, Tangents and Bitangents as lines. This can be useful to verify that TBN space is spatially consitent.
## lib.3d.mesh
- lib.3d.mesh [__AssembleMeshBuffers__](lib.3d.mesh.AssembleMeshBuffers) 
- lib.3d.mesh [__CubeMesh__](lib.3d.mesh.CubeMesh)  -- Generates are Mesh that can be rendered with [DrawMesh].
- lib.3d.mesh [__CylinderMesh__](lib.3d.mesh.CylinderMesh) 
- lib.3d.mesh [__DisplaceMesh__](lib.3d.mesh.DisplaceMesh)  -- Displaces a Mesh with a perlin noise.
- lib.3d.mesh [__DrawMesh__](lib.3d.mesh.DrawMesh)  -- Uses PBR rendering to draw a mesh using the current settings for material, fog, point lights, transform and camera. For convenience Tooll adds a default reflection and two point lights attached to the camera to a RenderTarget. You can override these by adding [SetEnvironment] and [SetMaterial] operators further up (further right) in your graph.
- lib.3d.mesh [__DrawMeshAtPoints__](lib.3d.mesh.DrawMeshAtPoints)  -- Draws PBR shaded instances of a mesh defined by the connected point buffer. It uses the current settings for material, point lights, fog and environment. It can use the point’s W attribute to control the size of the instances.
- lib.3d.mesh [__DrawMeshHatched__](lib.3d.mesh.DrawMeshHatched)  -- A more abstract shading style
- lib.3d.mesh [__DrawMeshUnlit__](lib.3d.mesh.DrawMeshUnlit)  -- Draws a mesh without any shading.
- lib.3d.mesh [__ExtrudeCurves__](lib.3d.mesh.ExtrudeCurves)  -- Generates a mesh by extrudes a set of points along a set of other points.
- lib.3d.mesh [__FirstValidBuffer__](lib.3d.mesh.FirstValidBuffer)  -- Checks all connected <BufferWithView> buffers and picks the first one with a valid (Not NULL) input. This can be useful for overriding buffers.
- lib.3d.mesh [__LoadGltf__](lib.3d.mesh.LoadGltf) 
- lib.3d.mesh [__LoadObj__](lib.3d.mesh.LoadObj)  -- Generates Vertex and Index buffers from obj file
- lib.3d.mesh [__LoadObjEdges__](lib.3d.mesh.LoadObjEdges) 
- lib.3d.mesh [__MeshBufferComponents__](lib.3d.mesh.MeshBufferComponents)  -- Gives access to Vertex and Index-Buffers of a mesh.
- lib.3d.mesh [__MoveMeshToPointLine__](lib.3d.mesh.MoveMeshToPointLine)  -- Deforms a mesh in world space origin along a line define by points.
- lib.3d.mesh [__NGonMesh__](lib.3d.mesh.NGonMesh) 
- lib.3d.mesh [__PickBuffer__](lib.3d.mesh.PickBuffer)  -- Pick on of the connected GPU buffers. This can be useful for switching between differen sets of Points or Vertices.
- lib.3d.mesh [__PickMeshBuffer__](lib.3d.mesh.PickMeshBuffer)  -- Switch between different mesh buffers
- lib.3d.mesh [__QuadMesh__](lib.3d.mesh.QuadMesh)  -- Generates are tesselated mesh.
- lib.3d.mesh [__RepeatMeshAtPoints__](lib.3d.mesh.RepeatMeshAtPoints)  -- Creates a new mesh that repeats the incoming mesh at each point.
- lib.3d.mesh [__SelectVertices__](lib.3d.mesh.SelectVertices)  -- Sets the selection property of mesh vertices from a volume. This can later be used to selectively apply manipulations like displace.
- lib.3d.mesh [__SphereMesh__](lib.3d.mesh.SphereMesh) 
- lib.3d.mesh [__SplitMeshVertices__](lib.3d.mesh.SplitMeshVertices)  -- This can be relevant to "scatter" smooth shaded geometry or change shading to flat.
- lib.3d.mesh [__TorusMesh__](lib.3d.mesh.TorusMesh) 
- lib.3d.mesh [__TransformMesh__](lib.3d.mesh.TransformMesh)  -- Generates a new set of transformed vertices for a mesh.
- lib.3d.mesh [__TransformMeshUVs__](lib.3d.mesh.TransformMeshUVs) 
## lib.3d.mesh.fx
- lib.3d.mesh.fx [__MeshProjectUV__](lib.3d.mesh.fx.MeshProjectUV)  -- Sets the UV coordinates of the mesh.
- lib.3d.mesh.fx [__ScatterMeshFaces__](lib.3d.mesh.fx.ScatterMeshFaces)  -- This op is similar to [DisplaceMesh]. However it uses faces centers instead of the vertices, to can "scatters" a mesh while keeping the size of the individual faces.
## lib.3d.rendering
- lib.3d.rendering [__AddDOF__](lib.3d.rendering.AddDOF)  -- Adds a depth of field effect
- lib.3d.rendering [__Camera__](lib.3d.rendering.Camera) 
- lib.3d.rendering [__ContextCBuffers__](lib.3d.rendering.ContextCBuffers)  -- Get constant buffers (e.g. for rendering parameters) from  evaluation context.
- lib.3d.rendering [__DrawSprites__](lib.3d.rendering.DrawSprites)  -- Draws 2D Sprites defined in a sprite buffer. This can be used to render things like lense flare quads or other effects.
- lib.3d.rendering [__FourPointLights__](lib.3d.rendering.FourPointLights)  -- A simple test setup
- lib.3d.rendering [__GeometryShader__](lib.3d.rendering.GeometryShader) 
- lib.3d.rendering [__GetCamProperties__](lib.3d.rendering.GetCamProperties)  -- Gets properties of a camera operator further down (further left) in the render graph. This can be useful for effects like motion blur.
- lib.3d.rendering [__GetCamProperties2__](lib.3d.rendering.GetCamProperties2) 
- lib.3d.rendering [__GetPbrParameters__](lib.3d.rendering.GetPbrParameters)  -- Fetches the current render setting buffers from the context. This includes things like materials.
- lib.3d.rendering [__GetTextureFromContext__](lib.3d.rendering.GetTextureFromContext) 
- lib.3d.rendering [__OrthographicCamera__](lib.3d.rendering.OrthographicCamera) 
- lib.3d.rendering [__PickBlendMode__](lib.3d.rendering.PickBlendMode)  -- Provides a opinionat set of hareware blendstates.
- lib.3d.rendering [__PointLight__](lib.3d.rendering.PointLight)  -- A point light with gizmo
- lib.3d.rendering [__RandomCamera__](lib.3d.rendering.RandomCamera) 
- lib.3d.rendering [__SetContextTexture__](lib.3d.rendering.SetContextTexture)  -- An internal op that sets the prefilter specular map 
- lib.3d.rendering [__SetEnvironmet__](lib.3d.rendering.SetEnvironmet)  -- Sets the image based lighting (IBL) for the current RenderTarget. This texture can then be used by drawing operators for physically based rendering (PBR) further left in the graph.
- lib.3d.rendering [__SetFog__](lib.3d.rendering.SetFog)  -- Set fog rendering properties for the sub tree.
- lib.3d.rendering [__SetMaterial__](lib.3d.rendering.SetMaterial)  -- Sets the phyical base rendering (PBR) material for the current RenderTarget which is then used by [DrawMesh] and other PBR rendering operators. Each of the material properties can be controlled by a color or by connecting a texture input.
- lib.3d.rendering [__SetPointLight__](lib.3d.rendering.SetPointLight)  -- Adds a point light to the evaluation context. The maximum number of lights is 8.
- lib.3d.rendering [__TextureToCubeMap2__](lib.3d.rendering.TextureToCubeMap2) 
## lib.3d.rendering.lenseflares
- lib.3d.rendering.lenseflares [__DrawShimmer__](lib.3d.rendering.lenseflares.DrawShimmer)  -- Draw a lense flare shimmer effect at the given points.
## lib.anim
- lib.anim [__AnimValue__](lib.anim.AnimValue)  -- Generates a repetitive LFO-like signal syned to the current BPM rate. It supports various shapes, modes and forms.
- lib.anim [__AnimVec3__](lib.anim.AnimVec3) 
- lib.anim [__Counter__](lib.anim.Counter)  -- A very versatile operator that uses beat time to increment values periodically.
- lib.anim [__Jitter__](lib.anim.Jitter) 
- lib.anim [__Jitter2d__](lib.anim.Jitter2d)  --  Generates randomly moving position with within an area. 
- lib.anim [__OscillateVec2__](lib.anim.OscillateVec2) 
- lib.anim [__OscillateVec3__](lib.anim.OscillateVec3)  -- A helper that combines 3 sin waves into a vector
- lib.anim [__SequenceAnim__](lib.anim.SequenceAnim) 
- lib.anim [__TriggerAnim__](lib.anim.TriggerAnim) 
## lib.color
- lib.color [__AColor__](lib.color.AColor) 
- lib.color [__BlendColors__](lib.color.BlendColors) 
- lib.color [__BlendGradients__](lib.color.BlendGradients) 
- lib.color [__DefineGradient__](lib.color.DefineGradient)  -- Defines a Gradient from a set of Colors and positions.
- lib.color [__GradientsToTexture__](lib.color.GradientsToTexture) 
- lib.color [__HSBToColor__](lib.color.HSBToColor) 
- lib.color [__SampleGradient__](lib.color.SampleGradient) 
## lib.data
- lib.data [__DataList__](lib.data.DataList)  -- Shows a list table for the connected StructuredList input
- lib.data [__GetIteratedFloat__](lib.data.GetIteratedFloat) 
- lib.data [__GetIteratedVec3__](lib.data.GetIteratedVec3) 
- lib.data [__GetIteration__](lib.data.GetIteration)  -- Returns index and progress of iteration
- lib.data [__GetListItemAttribute__](lib.data.GetListItemAttribute)  -- Fetches a float from a list item attribute via Reflection. This is slow.
- lib.data [__IterateList__](lib.data.IterateList)  -- Iterates over the elements of a structured list
- lib.data [__Iterator__](lib.data.Iterator)  -- Returns the current element of the [IterateList] 
- lib.data [__JoinLists__](lib.data.JoinLists) 
- lib.data [__ListToBuffer__](lib.data.ListToBuffer) 
- lib.data [__PointList__](lib.data.PointList) 
## lib.dx11.buffer
- lib.dx11.buffer [__FloatsToBuffer__](lib.dx11.buffer.FloatsToBuffer) 
- lib.dx11.buffer [__GetBufferComponents__](lib.dx11.buffer.GetBufferComponents) 
- lib.dx11.buffer [__IndirectBuffer__](lib.dx11.buffer.IndirectBuffer) 
- lib.dx11.buffer [__ParamConstBuffer__](lib.dx11.buffer.ParamConstBuffer) 
- lib.dx11.buffer [__ResolutionConstBuffer__](lib.dx11.buffer.ResolutionConstBuffer) 
- lib.dx11.buffer [__SrvFromStructuredBuffer__](lib.dx11.buffer.SrvFromStructuredBuffer) 
- lib.dx11.buffer [__StructuredBuffer__](lib.dx11.buffer.StructuredBuffer) 
- lib.dx11.buffer [__StructuredBuffer2__](lib.dx11.buffer.StructuredBuffer2) 
- lib.dx11.buffer [__SwapBuffers__](lib.dx11.buffer.SwapBuffers)  -- A helper that swaps two Structured buffers if set.
- lib.dx11.buffer [__TimeConstBuffer__](lib.dx11.buffer.TimeConstBuffer) 
- lib.dx11.buffer [__TransformsConstBuffer__](lib.dx11.buffer.TransformsConstBuffer) 
- lib.dx11.buffer [__UavFromBuffer__](lib.dx11.buffer.UavFromBuffer) 
- lib.dx11.buffer [__UavFromStructuredBuffer__](lib.dx11.buffer.UavFromStructuredBuffer) 
## lib.dx11.compute
- lib.dx11.compute [__CalcDispatchCount__](lib.dx11.compute.CalcDispatchCount)  -- Uses the ThreadCount information from a compute shader to convert an element count into a thread group dispatch count.
- lib.dx11.compute [__ComputeShader__](lib.dx11.compute.ComputeShader) 
- lib.dx11.compute [__ComputeShaderFromSource__](lib.dx11.compute.ComputeShaderFromSource) 
- lib.dx11.compute [__ComputeShaderStage__](lib.dx11.compute.ComputeShaderStage) 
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
- lib.dx11.draw [__PixelShader__](lib.dx11.draw.PixelShader) 
- lib.dx11.draw [__PixelShaderStage__](lib.dx11.draw.PixelShaderStage) 
- lib.dx11.draw [__Rasterizer__](lib.dx11.draw.Rasterizer) 
- lib.dx11.draw [__RasterizerStateOp__](lib.dx11.draw.RasterizerStateOp) 
- lib.dx11.draw [__RenderTargetBlendDesc__](lib.dx11.draw.RenderTargetBlendDesc) 
- lib.dx11.draw [__SamplerStateOp__](lib.dx11.draw.SamplerStateOp) 
- lib.dx11.draw [__ShowTexture2d__](lib.dx11.draw.ShowTexture2d) 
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
- lib.exec [__ExecRepeatedly__](lib.exec.ExecRepeatedly)  -- Controls how frequently the sub graph is being executed. 
- lib.exec [__Execute__](lib.exec.Execute)  -- Performs a sequence of drawing operations and then restores the graphics context. You can use it for grouping or activating and deactivating parts of your graphs.
- lib.exec [__ExecuteBufferUpdate__](lib.exec.ExecuteBufferUpdate) 
- lib.exec [__ExecuteOnce__](lib.exec.ExecuteOnce)  -- Executes the subgraph only once. This can be useful for initializing buffers or resetting states.
- lib.exec [__ExecuteRawBufferUpdate__](lib.exec.ExecuteRawBufferUpdate) 
- lib.exec [__ExecuteTextureUpdate__](lib.exec.ExecuteTextureUpdate)  -- A helper that first evaluates a command input before returning a texture2d. This can be useful for compute shader processing.
- lib.exec [__Group__](lib.exec.Group)  -- Transforms a incoming connections. 
- lib.exec [__Loop__](lib.exec.Loop)  -- Executes the sub graph multiple times. This can be very useful for iterating a drawing functions.
- lib.exec [__Once__](lib.exec.Once) 
- lib.exec [__ResetSubtreeTrigger__](lib.exec.ResetSubtreeTrigger) 
- lib.exec [__Switch__](lib.exec.Switch) 
- lib.exec [__TimeClip__](lib.exec.TimeClip) 
## lib.exec.context
- lib.exec.context [__CamPosition__](lib.exec.context.CamPosition)  -- Returns the currentCamera properties
- lib.exec.context [__GetFloatVar__](lib.exec.context.GetFloatVar)  -- Fetches a float variable from the context. 
- lib.exec.context [__GetIntVar__](lib.exec.context.GetIntVar)  -- Reads a variable from context
- lib.exec.context [__SetContextVariable__](lib.exec.context.SetContextVariable)  -- Writes a float value to the context float variable dictionary. 
## lib.img
- lib.img [__PickPointList__](lib.img.PickPointList)  -- Switches between different point buffers.
- lib.img [__PickTexture__](lib.img.PickTexture) 
- lib.img [__RenderTarget__](lib.img.RenderTarget)  -- The primary method of rending 3d data into a 2d  image textue. 
- lib.img [__UseRenderTarget__](lib.img.UseRenderTarget)  -- Can be used to get a reference to a RenderTarget to implement feedback effects.
## lib.img.adjust
- lib.img.adjust [__AdjustColors__](lib.img.adjust.AdjustColors) 
- lib.img.adjust [__Blur__](lib.img.adjust.Blur) 
- lib.img.adjust [__ChannelMixer__](lib.img.adjust.ChannelMixer)  -- Adjusts the color of an incoming image.
- lib.img.adjust [__ColorGrade__](lib.img.adjust.ColorGrade) 
- lib.img.adjust [__ColorGradeDepth__](lib.img.adjust.ColorGradeDepth)  -- A advanced color grade that uses a depth buffer based gradient look for additional effects.
- lib.img.adjust [__Crop__](lib.img.adjust.Crop)  -- Crops an image. Negative crop values add padding to the image with giving background colorl
- lib.img.adjust [__DirectionalBlur__](lib.img.adjust.DirectionalBlur)  -- Blurs the incoming image along a direction angle. 
- lib.img.adjust [__RemapColor__](lib.img.adjust.RemapColor)  -- Replaces the colors of an image with a gradient depending on its brightness. 
- lib.img.adjust [__Tint__](lib.img.adjust.Tint)  -- Tints the bright and dark colors of an image.
- lib.img.adjust [__ToneMapping__](lib.img.adjust.ToneMapping) 
## lib.img.analyze
- lib.img.analyze [__CompareImages__](lib.img.analyze.CompareImages)  -- A simple helper to verify an image effect before and after. 
- lib.img.analyze [__ImageLevels__](lib.img.analyze.ImageLevels)  -- Visualize the image brightness distribution of an an image.
- lib.img.analyze [__WaveForm__](lib.img.analyze.WaveForm)  --  Renders a wave form of the incoming image effect intensity
- lib.img.analyze [__WaveForm2__](lib.img.analyze.WaveForm2)  -- Visualizes the color and intensity distribution within an image by overlaying a Waveform and a Vectroscope.
## lib.img.fx
- lib.img.fx [__AdvancedFeedback__](lib.img.fx.AdvancedFeedback)  -- An advanced version of the [FluidFeedback] effect which much more versatile but harder to control.
- lib.img.fx [__AfterGlow2__](lib.img.fx.AfterGlow2) 
- lib.img.fx [__AsciiRender__](lib.img.fx.AsciiRender) 
- lib.img.fx [__Blend__](lib.img.fx.Blend)  -- Blends two images.
- lib.img.fx [__BlendWithMask__](lib.img.fx.BlendWithMask)  -- Blends two images by the brightness of a 3rd mask image.
- lib.img.fx [__BubbleZoom__](lib.img.fx.BubbleZoom)  -- An image effect that enlarges the inner circular region with a smooth edge.
- lib.img.fx [__ChromaticDistortion__](lib.img.fx.ChromaticDistortion) 
- lib.img.fx [__Combine3Images__](lib.img.fx.Combine3Images)  -- A node to combine 3 input images into the RGBA-channels of a new one.
- lib.img.fx [__Displace__](lib.img.fx.Displace) 
- lib.img.fx [__DistortAndShade__](lib.img.fx.DistortAndShade) 
- lib.img.fx [__EdgeRepeat__](lib.img.fx.EdgeRepeat)  -- Repeats pixel values found along a line
- lib.img.fx [__FakeLight__](lib.img.fx.FakeLight) 
- lib.img.fx [__FluidFeedback__](lib.img.fx.FluidFeedback)  -- An example how feedback combined with displacement can lead to a variety of effects.
- lib.img.fx [__GlitchDisplace__](lib.img.fx.GlitchDisplace) 
- lib.img.fx [__Glow__](lib.img.fx.Glow) 
- lib.img.fx [__HexGridDisplace__](lib.img.fx.HexGridDisplace) 
- lib.img.fx [__MirrorRepeat__](lib.img.fx.MirrorRepeat) 
- lib.img.fx [__MotionBlur__](lib.img.fx.MotionBlur)  -- Applies a post processing motion blur to a RenderTaget texture and its DepthBuffer.
- lib.img.fx [__NormalMap__](lib.img.fx.NormalMap)  -- Converts a brightnes of an image into normal map that can be use with [SetMaterial].
- lib.img.fx [__OBSOLETE_Displace__](lib.img.fx.OBSOLETE_Displace)  --  An earlier test with compute shader. This is obsolete.
- lib.img.fx [__SortPixelGlitch__](lib.img.fx.SortPixelGlitch)  -- veAn interesting image glitch effect
- lib.img.fx [__Steps__](lib.img.fx.Steps) 
- lib.img.fx [__TransformImage__](lib.img.fx.TransformImage)  -- Rotates, Offsets and scales the incoming image
- lib.img.fx [__TriangleGridTransition__](lib.img.fx.TriangleGridTransition) 
## lib.img.fx.obsolete
- lib.img.fx.obsolete [__AfterGlow__](lib.img.fx.obsolete.AfterGlow) 
## lib.img.generate
- lib.img.generate [__Blob__](lib.img.generate.Blob)  -- A very versatile generator for rectangles, circles, blobs, vignets and many other things.
- lib.img.generate [__CheckerBoard__](lib.img.generate.CheckerBoard) 
- lib.img.generate [__DetectEdges__](lib.img.generate.DetectEdges) 
- lib.img.generate [__FractalNoise__](lib.img.generate.FractalNoise)  -- Generates an animated 2d perlin noise. 
- lib.img.generate [__Grain__](lib.img.generate.Grain)  -- Adds animated grain or (I.e. pixel noise) to an image.
- lib.img.generate [__ImageSequenceClip__](lib.img.generate.ImageSequenceClip)  -- Loads an image sequence from a folder.
- lib.img.generate [__KochKaleidoskope__](lib.img.generate.KochKaleidoskope) 
- lib.img.generate [__LinearGradient__](lib.img.generate.LinearGradient)  -- Renders a linear color ramp defined by a gradient. Can be very useful in combination with [Steps].
- lib.img.generate [__LoadImageFromUrl__](lib.img.generate.LoadImageFromUrl)  -- Loads an image file with the given URL. Does not do any caching
- lib.img.generate [__LoadTexture2d__](lib.img.generate.LoadTexture2d)  -- Loads an image file. 
- lib.img.generate [__NGon__](lib.img.generate.NGon)  -- Renders a polygone shape similar to [Blob] or [RoundedRect]
- lib.img.generate [__NumberPattern__](lib.img.generate.NumberPattern) 
- lib.img.generate [__PlayVideo__](lib.img.generate.PlayVideo) 
- lib.img.generate [__PlayVideoClip__](lib.img.generate.PlayVideoClip) 
- lib.img.generate [__RadialGradient__](lib.img.generate.RadialGradient) 
- lib.img.generate [__Raster__](lib.img.generate.Raster)  -- Generates a wide range of different raster patterns.
- lib.img.generate [__RaymarchFractal__](lib.img.generate.RaymarchFractal) 
- lib.img.generate [__Rings__](lib.img.generate.Rings) 
- lib.img.generate [__RoundedRect__](lib.img.generate.RoundedRect) 
- lib.img.generate [__RyojiPattern1__](lib.img.generate.RyojiPattern1) 
- lib.img.generate [__RyojiPattern2__](lib.img.generate.RyojiPattern2)  -- A pattern generator inspired by the work of Ryoji Ikeda. It subdivides the image space recursesivly and can generate a range of different patterns.
- lib.img.generate [__SinForm__](lib.img.generate.SinForm) 
- lib.img.generate [__VoronoiCells__](lib.img.generate.VoronoiCells) 
## lib.io
- lib.io [__KeyboardInput__](lib.io.KeyboardInput) 
- lib.io [__MouseInput__](lib.io.MouseInput) 
## lib.io.audio
- lib.io.audio [__AudioFrequencies__](lib.io.audio.AudioFrequencies) 
- lib.io.audio [__AudioReaction__](lib.io.audio.AudioReaction) 
- lib.io.audio [__DetectBpm__](lib.io.audio.DetectBpm) 
- lib.io.audio [__SoundTrackLevels__](lib.io.audio.SoundTrackLevels) 
## lib.io.file
- lib.io.file [__FilesInFolder__](lib.io.file.FilesInFolder) 
- lib.io.file [__LoadSvg__](lib.io.file.LoadSvg)  -- Loads an SVG file as points so it can be rendered as points or lines.
- lib.io.file [__UnsplashAPI__](lib.io.file.UnsplashAPI)  -- Fetch image urls from Unsplash API. Use [LoadImageFromUrl] to load the results.
## lib.io.midi
- lib.io.midi [__MidiClip__](lib.io.midi.MidiClip) 
- lib.io.midi [__MidiInput__](lib.io.midi.MidiInput)  -- Provides input from connected Midi devices. As a default, the Midi range from 0 ... 127 is mapped to an output range from 0 .. 1 which can be adjusted with the parameters.
- lib.io.midi [__SelectFloatFromDict__](lib.io.midi.SelectFloatFromDict)  -- Parses a dictionary and converts a single value to a float
## lib.io.osc
- lib.io.osc [__OscInput__](lib.io.osc.OscInput) 
## lib.io.presets
- lib.io.presets [__ActivatePresets__](lib.io.presets.ActivatePresets)  -- Presets are a very powerful tool to switch between different parameter sets with the help of a midi controller. 
## lib.io.time
- lib.io.time [__ClipTime__](lib.io.time.ClipTime) 
- lib.io.time [__ForwardBeatTaps__](lib.io.time.ForwardBeatTaps)  -- A helper op that forwards beat tapping to T3 interfaces. 
- lib.io.time [__LastFrameDuration__](lib.io.time.LastFrameDuration) 
- lib.io.time [__RunTime__](lib.io.time.RunTime) 
- lib.io.time [__SetBpm__](lib.io.time.SetBpm)  -- DANGER: Overriding the BPM-rate will interfere with your playback and animation speed. 
- lib.io.time [__SetCommandTime__](lib.io.time.SetCommandTime)  -- Overrides the animation time of a sub command graph.
- lib.io.time [__SetPlaybackTime__](lib.io.time.SetPlaybackTime)  -- An advanced playback control that will move the current playhead to the defined time. 
- lib.io.time [__SetTime__](lib.io.time.SetTime) 
- lib.io.time [__StopWatch__](lib.io.time.StopWatch)  -- A stopwatch that can stop, measure and keep time and thus measure durations.
- lib.io.time [__Time__](lib.io.time.Time) 
## lib.math.bool
- lib.math.bool [__And__](lib.math.bool.And) 
- lib.math.bool [__Any__](lib.math.bool.Any)  -- Returns true if any of its inputs are true
- lib.math.bool [__Boolean__](lib.math.bool.Boolean) 
- lib.math.bool [__BoolToFloats__](lib.math.bool.BoolToFloats) 
- lib.math.bool [__BoolToInt__](lib.math.bool.BoolToInt) 
- lib.math.bool [__DidTimeChange__](lib.math.bool.DidTimeChange)  -- Triggers a bool, if time was scrubbed back in timeline by user or by looping
- lib.math.bool [__HasValueChanged__](lib.math.bool.HasValueChanged) 
- lib.math.bool [__HasValueIncreased__](lib.math.bool.HasValueIncreased) 
- lib.math.bool [__Invert__](lib.math.bool.Invert) 
- lib.math.bool [__Not__](lib.math.bool.Not)  -- Combines two boolean values with a not operation.
- lib.math.bool [__Or__](lib.math.bool.Or)  -- Returns true if one of it's to imputs is true.
- lib.math.bool [__Trigger__](lib.math.bool.Trigger)  -- Returns a boolean that gets reset to false on the next frame.
## lib.math.curve
- lib.math.curve [__CurvesToTexture__](lib.math.curve.CurvesToTexture) 
- lib.math.curve [__SampleCurve__](lib.math.curve.SampleCurve) 
## lib.math.float
- lib.math.float [__Abs__](lib.math.float.Abs)  -- the absolute value of a number
- lib.math.float [__Add__](lib.math.float.Add) 
- lib.math.float [__AmplifyValues__](lib.math.float.AmplifyValues)  -- A helper that  smooths or amplifies a value list over time.
- lib.math.float [__BlendValues__](lib.math.float.BlendValues) 
- lib.math.float [__Ceil__](lib.math.float.Ceil)  -- Rounds to the next highest integer value.
- lib.math.float [__Clamp__](lib.math.float.Clamp) 
- lib.math.float [__Compare__](lib.math.float.Compare) 
- lib.math.float [__Cos__](lib.math.float.Cos) 
- lib.math.float [__Damp__](lib.math.float.Damp)  -- Damps (I.e. smooths or filters) an incoming value with the following methods:
- lib.math.float [__DetectPulse__](lib.math.float.DetectPulse)  -- Detects if rapid changes within an input signal exceed a threshold. This can be useful for detecting beats in OSC or audio signals.
- lib.math.float [__Div__](lib.math.float.Div) 
- lib.math.float [__FloatToInt__](lib.math.float.FloatToInt) 
- lib.math.float [__Floor__](lib.math.float.Floor) 
- lib.math.float [__HasValueDecreased__](lib.math.float.HasValueDecreased) 
- lib.math.float [__IsGreater__](lib.math.float.IsGreater) 
- lib.math.float [__Modulo__](lib.math.float.Modulo) 
- lib.math.float [__Multiply__](lib.math.float.Multiply) 
- lib.math.float [__PeakLevel__](lib.math.float.PeakLevel) 
- lib.math.float [__PerlinNoise__](lib.math.float.PerlinNoise) 
- lib.math.float [__PickFloat__](lib.math.float.PickFloat) 
- lib.math.float [__PickFloatList__](lib.math.float.PickFloatList) 
- lib.math.float [__Pow__](lib.math.float.Pow) 
- lib.math.float [__Random__](lib.math.float.Random) 
- lib.math.float [__Remap__](lib.math.float.Remap) 
- lib.math.float [__Round__](lib.math.float.Round)  -- Adanced version of rounding. See https://www.desmos.com/calculator/rojg8taxot for more additional details.
- lib.math.float [__Sin__](lib.math.float.Sin) 
- lib.math.float [__Sub__](lib.math.float.Sub)  -- Substracts two float values.
- lib.math.float [__Sum__](lib.math.float.Sum) 
- lib.math.float [__Value__](lib.math.float.Value) 
- lib.math.float [__ValueSlider__](lib.math.float.ValueSlider) 
- lib.math.float [__ValueToRate__](lib.math.float.ValueToRate) 
## lib.math.floats
- lib.math.floats [__ComposeVec3FromList__](lib.math.floats.ComposeVec3FromList)  -- Composes a Vector3 by selecting floats from a list. 
- lib.math.floats [__DampPeakDecay__](lib.math.floats.DampPeakDecay)  -- Compares the current input value to the current damped value. If the input value is great, it is imediately used and no damping applied.
- lib.math.floats [__DeltaSinceLastFrame__](lib.math.floats.DeltaSinceLastFrame)  -- Returns the change of the value during the last frame (or a giving smoothing average).
- lib.math.floats [__FloatListLength__](lib.math.floats.FloatListLength) 
- lib.math.floats [__FloatsToList__](lib.math.floats.FloatsToList) 
- lib.math.floats [__PlaybackFFT__](lib.math.floats.PlaybackFFT)  -- Returns the bass audio FFT buffer during soundtrack playback.
- lib.math.floats [__RemapValues__](lib.math.floats.RemapValues)  -- Takes in a list of Vector2 and picks the y component of the pair where X is closest to LoopupValue
- lib.math.floats [__SelectFloatFromList__](lib.math.floats.SelectFloatFromList) 
- lib.math.floats [__SumRange__](lib.math.floats.SumRange)  -- Takes a <FloatList> and sums up the values of the given index range'  limits.
- lib.math.floats [__ValuesToTexture__](lib.math.floats.ValuesToTexture) 
## lib.math.int
- lib.math.int [__AddInts__](lib.math.int.AddInts) 
- lib.math.int [__ClampInt__](lib.math.int.ClampInt) 
- lib.math.int [__CompareInt__](lib.math.int.CompareInt) 
- lib.math.int [__CountInt__](lib.math.int.CountInt)  -- A helper operator that counts evaluations as an integer. 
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
- lib.math.vec3 [__Magnitude__](lib.math.vec3.Magnitude)  -- Returns the length of a Vector3
- lib.math.vec3 [__NormalizeVector3__](lib.math.vec3.NormalizeVector3) 
- lib.math.vec3 [__PerlinNoise3__](lib.math.vec3.PerlinNoise3) 
- lib.math.vec3 [__PickVector3__](lib.math.vec3.PickVector3)  -- Select one Vector3 of many, like a switch.
- lib.math.vec3 [__ScaleVector3__](lib.math.vec3.ScaleVector3) 
- lib.math.vec3 [__Vector3ToFloat3__](lib.math.vec3.Vector3ToFloat3) 
## lib.math.vec4
- lib.math.vec4 [__Float4ToVector4__](lib.math.vec4.Float4ToVector4) 
- lib.math.vec4 [__PickColor__](lib.math.vec4.PickColor)  -- Picks a color of the connected inputs
- lib.math.vec4 [__PickSDXVector4__](lib.math.vec4.PickSDXVector4)  -- A helper to access elements of a transform matrix stored in a SharpDX.Vector4[]
- lib.math.vec4 [__Vector4ToFloat4__](lib.math.vec4.Vector4ToFloat4) 
## lib.point.combine
- lib.point.combine [__CombineBuffers__](lib.point.combine.CombineBuffers)  -- Combines multiple buffers of the same type (like points).
- lib.point.combine [__MixPoints__](lib.point.combine.MixPoints) 
- lib.point.combine [__PairPointsForGridWalkLines__](lib.point.combine.PairPointsForGridWalkLines)  -- Special effects operator that works nicely with [CollectSpawnPoints].
- lib.point.combine [__PairPointsForLines__](lib.point.combine.PairPointsForLines)  -- Combines to point buffers so they can be drawn with connection lines between points.
## lib.point.draw
- lib.point.draw [__DrawBillboards__](lib.point.draw.DrawBillboards)  -- Draws points as animated camera aligned sprites. 
- lib.point.draw [__DrawConnectionLines__](lib.point.draw.DrawConnectionLines) 
- lib.point.draw [__DrawLines__](lib.point.draw.DrawLines)  -- Draws the a point buffer as lines. The lines will be aligned to the camera, but their width will shrink with distance to the camera. You can override this with the ScaleWithDistance parameter. We use the point’s W attribute as a scale factor for the line width. If the W attribute of a point is NaN (Not a Number) that point is not being drawn and acts as a separator between the adjacent line segments. This allow a point buffer to contain multiple disconnected line segments.
- lib.point.draw [__DrawLinesBuildup__](lib.point.draw.DrawLinesBuildup)  -- Renders incomming points are growing strokes. The points' W attribute has the encode the U progress of the the extend of the strokes. 
- lib.point.draw [__DrawPoints__](lib.point.draw.DrawPoints)  -- Draws a point buffer with the set camera, transform and fog. The points are drawn as camera-facing billboards, ignoring the point orientation. The W attribute of the points is used for scaling. This can be controlled with the UseWForSize parameter.
- lib.point.draw [__DrawPointsAsSpheres__](lib.point.draw.DrawPointsAsSpheres)  -- Draws a point buffer as PBR shaded balls using the attributes defined by [SetMaterial].
- lib.point.draw [__DrawQuads__](lib.point.draw.DrawQuads)  -- Draws 3d rotated quads at point positions.
- lib.point.draw [__DrawRayLines__](lib.point.draw.DrawRayLines)  -- A special line renderer that draws camera facing 3d geometry lines without corner metering that can intersect the near plane.
- lib.point.draw [__DrawRibbons__](lib.point.draw.DrawRibbons) 
- lib.point.draw [__DrawVaryingQuads__](lib.point.draw.DrawVaryingQuads)  -- Draws instances at Point-positions with the W-attribute driving properties like Color, Size and Offset; This can be especially useful in compbination with [CollectSpawnPoints].
## lib.point.generate
- lib.point.generate [__APoint__](lib.point.generate.APoint)  -- A single point. You can use [JoinLists] and [ListToBuffer] to convert to GPU points.
- lib.point.generate [__GridPoints__](lib.point.generate.GridPoints)  -- Creates a buffer of GPU points distributed on a rectangular grid.
- lib.point.generate [__LinePoints__](lib.point.generate.LinePoints)  -- Define points from a source position to a direction.
- lib.point.generate [__MeshVerticesToPoints__](lib.point.generate.MeshVerticesToPoints)  -- A helper method to analyze meshes.
- lib.point.generate [__PointsOnMesh__](lib.point.generate.PointsOnMesh)  -- Get evenly distributed points on mesh. Note that the initial evaluation of the Mesh is extremely slow and should not be done on every frame.
- lib.point.generate [__PointsOnSphere__](lib.point.generate.PointsOnSphere) 
- lib.point.generate [__PointTrail__](lib.point.generate.PointTrail) 
- lib.point.generate [__RadialPoints__](lib.point.generate.RadialPoints) 
- lib.point.generate [__RepeatAtGPoints__](lib.point.generate.RepeatAtGPoints)  -- Repeats a list of GPU points at positions provided by another list of points. The orientation of the target points can be applied, so this operator can be used to create point instanciation.
- lib.point.generate [__RepetitionPoints__](lib.point.generate.RepetitionPoints)  -- Generate a list of points by repeating a transform operation.
- lib.point.generate [__SubdivideLinePoints__](lib.point.generate.SubdivideLinePoints)  -- Inserts additional points between line points
## lib.point.helper
- lib.point.helper [__CommonPointSets__](lib.point.helper.CommonPointSets)  -- Provides a set of useful point lists that can be used to draw shapes or lines.
- lib.point.helper [__CrossLinePoints__](lib.point.helper.CrossLinePoints)  -- A simple helper that generates a point list for 3 crossing lines that be be used as a visual marker.
- lib.point.helper [__LoadObjAsPoints__](lib.point.helper.LoadObjAsPoints)  -- Loads an OBJ point cloud file. These files can be generated with Blender or MeshLab and can contain color information.
- lib.point.helper [__PickPoints__](lib.point.helper.PickPoints)  -- llSelects points from the given criteria
## lib.point.modify
- lib.point.modify [__DisplacePoints2d__](lib.point.modify.DisplacePoints2d)  -- Applies a displacement to the currenty point position.
- lib.point.modify [__SamplePointAttributes__](lib.point.modify.SamplePointAttributes) 
- lib.point.modify [__SamplePoints__](lib.point.modify.SamplePoints) 
- lib.point.modify [__SamplePointsByCameraDistance__](lib.point.modify.SamplePointsByCameraDistance) 
- lib.point.modify [__SelectPoints__](lib.point.modify.SelectPoints)  -- Simulates a selection of points by setting the W attribute.
- lib.point.modify [__SetPointsW__](lib.point.modify.SetPointsW)  -- Sets the W attribute of points from a curve.
## lib.point.noise
- lib.point.noise [__AddNoise__](lib.point.noise.AddNoise) 
- lib.point.noise [__CustomPointShader__](lib.point.noise.CustomPointShader) 
- lib.point.noise [__PointAttributeFromNoise__](lib.point.noise.PointAttributeFromNoise) 
- lib.point.noise [__RandomizePoints__](lib.point.noise.RandomizePoints) 
## lib.point.sim
- lib.point.sim [__ApplyRandomWalk__](lib.point.sim.ApplyRandomWalk)  -- Applies random steps to the position and rotation of points.
- lib.point.sim [__CollectSpawnPoints__](lib.point.sim.CollectSpawnPoints)  -- Collects incoming points in a ring buffer and stores or updates their birth time in W.
- lib.point.sim [__DispersePoints__](lib.point.sim.DispersePoints)  -- A test to get nearest neighbour search working.
- lib.point.sim [__GridWalkPoints__](lib.point.sim.GridWalkPoints)  -- Move Points as agents along grid lines. This can be useful in combination with [CollectSpawnPoints]
- lib.point.sim [__GrowStrains__](lib.point.sim.GrowStrains)  -- Uses CollectedSpawnPoints and lines to animate W
- lib.point.sim [__PointSimulation__](lib.point.sim.PointSimulation)  -- Creates a simulation buffer for applying simulation like force fields, curl noise or flocking simulation. It initially creates a copy of the connected source point buffer. You can then reset to this initial state or constantly blend towards this original state. This can be very helpful to “mix in” a valid state and thus keeping a simulation under control.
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
- lib.point.transform [__SnapToPoints__](lib.point.transform.SnapToPoints)  -- Generate a new point buffer with points snapped to other points if distance is below a threshold.
- lib.point.transform [__SoftTransformPoints__](lib.point.transform.SoftTransformPoints)  -- Transforms points inside a volume. Experimenting with different FallOff parameters can provide a wide variety of effects.
- lib.point.transform [__TransformPoints__](lib.point.transform.TransformPoints)  -- Transforms incoming points.
- lib.point.transform [__WrapPoints__](lib.point.transform.WrapPoints)  -- Wraps points within a boundary volume.
## lib.string
- lib.string [__BlendDates__](lib.string.BlendDates) 
- lib.string [__BufferToString__](lib.string.BufferToString) 
- lib.string [__CombineStrings__](lib.string.CombineStrings)  -- Combines any number with strings with the provided optional seperator.
- lib.string [__CountDown__](lib.string.CountDown)  -- Prints a formatted string counting down a duration or time to/since a fixed date
- lib.string [__DateTimeToString__](lib.string.DateTimeToString) 
- lib.string [__FloatToString__](lib.string.FloatToString) 
- lib.string [__GetStringPart__](lib.string.GetStringPart)  -- Gets a lines, words or charactsr from the input string. Good for type writer effects, etc.
- lib.string [__IntToString__](lib.string.IntToString) 
- lib.string [__MockStrings__](lib.string.MockStrings)  -- A small selection of strings of different categories.
- lib.string [__PickFromStrings__](lib.string.PickFromStrings) 
- lib.string [__PickString__](lib.string.PickString) 
- lib.string [__ReadFile__](lib.string.ReadFile) 
- lib.string [__ScrambleBuffer__](lib.string.ScrambleBuffer) 
- lib.string [__ScrambleString__](lib.string.ScrambleString)  -- Produces a wide selection of text writer effects that 
- lib.string [__SplitString__](lib.string.SplitString) 
- lib.string [__String__](lib.string.String) 
- lib.string [__StringBuilder__](lib.string.StringBuilder) 
- lib.string [__StringInsert__](lib.string.StringInsert) 
- lib.string [__StringLength__](lib.string.StringLength) 
- lib.string [__StringRepeat__](lib.string.StringRepeat) 
- lib.string [__StringReplace__](lib.string.StringReplace) 
- lib.string [__TimeToString__](lib.string.TimeToString) 
- lib.string [__ToUpperCase__](lib.string.ToUpperCase) 
- lib.string [__WriteToFile__](lib.string.WriteToFile) 
