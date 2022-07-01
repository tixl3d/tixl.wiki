## lib.3d
- lib.3d [__Camera__](lib/3d/Camera) 
- lib.3d [__DrawScreenQuad__](lib/3d/DrawScreenQuad) 
- lib.3d [__GridPlane__](lib/3d/GridPlane) 
- lib.3d [__Layer2d__](lib/3d/Layer2d) 
- lib.3d [__OrthographicCamera__](lib/3d/OrthographicCamera) 
- lib.3d [__RandomCamera__](lib/3d/RandomCamera) 
- lib.3d [__RenderQuad__](lib/3d/RenderQuad) 
- lib.3d [__Shear__](lib/3d/Shear)  -- Applies a shearing transformation to the transform matrix.
- lib.3d [__Switch__](lib/3d/Switch) 
- lib.3d [__Text__](lib/3d/Text) 
- lib.3d [__TextGrid__](lib/3d/TextGrid) 
- lib.3d [__TextOutlines__](lib/3d/TextOutlines) 
- lib.3d [__Transform__](lib/3d/Transform) 
## lib.3d._
- lib.3d._ [___LenseFlareHoopPosition__](lib/3d/_/_LenseFlareHoopPosition) 
- lib.3d._ [___LenseFlareSprites__](lib/3d/_/_LenseFlareSprites)  -- Generates a list of Sprite positions that can be joined and rendered as sprites.
- lib.3d._ [__RenderImageQuad__](lib/3d/_/RenderImageQuad)  -- This is attempt to render quads with textures
- lib.3d._ [__ReuseCamera__](lib/3d/_/ReuseCamera)  -- Set the projection matrix to the properties provided by another camera.
- lib.3d._ [__ReuseCamera2__](lib/3d/_/ReuseCamera2) 
- lib.3d._ [__TypoGridBuffer__](lib/3d/_/TypoGridBuffer)  -- once upon a time...
## lib.3d.gizmo
- lib.3d.gizmo [__BoundingSphere__](lib/3d/gizmo/BoundingSphere)  -- A gizmo for debug visualization
- lib.3d.gizmo [__GridPlaneGizmo__](lib/3d/gizmo/GridPlaneGizmo) 
- lib.3d.gizmo [__Locator__](lib/3d/gizmo/Locator)  -- Provides a 3d position in world space that can but used to drive other components.
- lib.3d.gizmo [__SphereGizmo__](lib/3d/gizmo/SphereGizmo) 
- lib.3d.gizmo [__VisibleGizmos__](lib/3d/gizmo/VisibleGizmos)  -- Only executes the subgraph if the set visibility matches the visibility of the evaluation context.
- lib.3d.gizmo [__VisualizePoints__](lib/3d/gizmo/VisualizePoints) 
## lib.3d.helper
- lib.3d.helper [___RenderFontBuffer__](lib/3d/helper/_RenderFontBuffer) 
- lib.3d.helper [__ApplyTransformMatrix__](lib/3d/helper/ApplyTransformMatrix) 
- lib.3d.helper [__DrawLineGrid__](lib/3d/helper/DrawLineGrid)  -- Renders a grid of lines in the given scaling. 
- lib.3d.helper [__SwitchBlendState__](lib/3d/helper/SwitchBlendState)  -- Switches between different blend state ops.
- lib.3d.helper [__TransformMatrix__](lib/3d/helper/TransformMatrix)  -- Composes a transformation matrix from translate, scale and rotation that can be used inside shaders
- lib.3d.helper [__VisualizeTBN__](lib/3d/helper/VisualizeTBN)  -- Draws normals, Tangents and Bitangents as lines. This can be useful to verify that TBN space is spatially consitent.
## lib.3d.mesh
- lib.3d.mesh [__AssembleMeshBuffers__](lib/3d/mesh/AssembleMeshBuffers) 
- lib.3d.mesh [__CubeMesh__](lib/3d/mesh/CubeMesh)  -- Generates are Mesh that can be rendered with [DrawMesh].
- lib.3d.mesh [__CylinderMesh__](lib/3d/mesh/CylinderMesh) 
- lib.3d.mesh [__DisplaceMesh__](lib/3d/mesh/DisplaceMesh) 
- lib.3d.mesh [__DrawMesh__](lib/3d/mesh/DrawMesh) 
- lib.3d.mesh [__DrawMeshAtPoints__](lib/3d/mesh/DrawMeshAtPoints)  -- VVVsdf
- lib.3d.mesh [__DrawMeshHatched__](lib/3d/mesh/DrawMeshHatched)  -- A more abstract shading style
- lib.3d.mesh [__ExtrudeCurves__](lib/3d/mesh/ExtrudeCurves)  -- Generates a mesh by extrudes a set of points along a set of other points.
- lib.3d.mesh [__FirstValidBuffer__](lib/3d/mesh/FirstValidBuffer)  -- Checks all connected <BufferWithView> buffers and picks the first one with a valid (Not NULL) input. This can be useful for overriding buffers.
- lib.3d.mesh [__LoadObj__](lib/3d/mesh/LoadObj)  -- Generates Vertex and Index buffers from obj file
- lib.3d.mesh [__LoadObjEdges__](lib/3d/mesh/LoadObjEdges) 
- lib.3d.mesh [__MeshBufferComponents__](lib/3d/mesh/MeshBufferComponents)  -- Gives access to Vertex and Index-Buffers of a mesh.
- lib.3d.mesh [__PickBuffer__](lib/3d/mesh/PickBuffer)  -- Pick on of the connected GPU buffers. This can be useful for switching between differen sets of Points or Vertices.
- lib.3d.mesh [__PickMeshBuffer__](lib/3d/mesh/PickMeshBuffer)  -- Switch between different mesh buffers
- lib.3d.mesh [__QuadMesh__](lib/3d/mesh/QuadMesh)  -- Generates are tesselated mesh.
- lib.3d.mesh [__SelectVertices__](lib/3d/mesh/SelectVertices)  -- Sets the selection property of mesh vertices from a volume. This can later be used to selectively apply manipulations like displace.
- lib.3d.mesh [__SphereMesh__](lib/3d/mesh/SphereMesh) 
- lib.3d.mesh [__SplitMeshVertices__](lib/3d/mesh/SplitMeshVertices)  -- This can be relevant to "scatter" smooth shaded geometry or change shading to flat.
- lib.3d.mesh [__TorusMesh__](lib/3d/mesh/TorusMesh) 
- lib.3d.mesh [__TransformMesh__](lib/3d/mesh/TransformMesh)  -- Generates a new set of transformed vertices for a mesh.
- lib.3d.mesh [__TransformMeshUVs__](lib/3d/mesh/TransformMeshUVs) 
## lib.3d.mesh.fx
- lib.3d.mesh.fx [__ScatterMeshFaces__](lib/3d/mesh/fx/ScatterMeshFaces)  -- This op is similar to [DisplaceMesh]. However it uses faces centers instead of the vertices, to can "scatters" a mesh while keeping the size of the individual faces.
## lib.3d.rendering
- lib.3d.rendering [__AddDOF__](lib/3d/rendering/AddDOF)  -- Adds a depth of field effect
- lib.3d.rendering [__ContextCBuffers__](lib/3d/rendering/ContextCBuffers)  -- Get constant buffers (e.g. for rendering parameters) from  evaluation context.
- lib.3d.rendering [__DrawSprites__](lib/3d/rendering/DrawSprites)  -- Draws 2D Sprites defined in a sprite buffer. This can be used to render things like lense flare quads or other effects.
- lib.3d.rendering [__FourPointLights__](lib/3d/rendering/FourPointLights)  -- A simple test setup
- lib.3d.rendering [__GeometryShader__](lib/3d/rendering/GeometryShader) 
- lib.3d.rendering [__GetCamProperties__](lib/3d/rendering/GetCamProperties)  -- Gets properties of a camera operator further down (further left) in the render graph. This can be useful for effects like motion blur.
- lib.3d.rendering [__GetCamProperties2__](lib/3d/rendering/GetCamProperties2) 
- lib.3d.rendering [__GetPbrParameters__](lib/3d/rendering/GetPbrParameters)  -- Fetches the current render setting buffers from the context. This includes things like materials.
- lib.3d.rendering [__GetTextureFromContext__](lib/3d/rendering/GetTextureFromContext) 
- lib.3d.rendering [__PickBlendMode__](lib/3d/rendering/PickBlendMode)  -- Provides a opinionat set of hareware blendstates.
- lib.3d.rendering [__PointLight__](lib/3d/rendering/PointLight)  -- A point light with gizmo
- lib.3d.rendering [__SetContextTexture__](lib/3d/rendering/SetContextTexture)  -- An internal op that sets the prefilter specular map 
- lib.3d.rendering [__SetEnvironmet__](lib/3d/rendering/SetEnvironmet)  -- Sets the Image based lighting (IBL) texture for PBR rendering.
- lib.3d.rendering [__SetFog__](lib/3d/rendering/SetFog)  -- Set fog rendering properties for the sub tree.
- lib.3d.rendering [__SetMaterial__](lib/3d/rendering/SetMaterial)  -- Intializes a buffer for the primary prb colors values
- lib.3d.rendering [__SetPointLight__](lib/3d/rendering/SetPointLight)  -- Adds a point light to the evaluation context. The maximum number of lights is 8.
- lib.3d.rendering [__TextureToCubeMap2__](lib/3d/rendering/TextureToCubeMap2) 
## lib.3d.rendering.lenseflares
- lib.3d.rendering.lenseflares [__DrawShimmer__](lib/3d/rendering/lenseflares/DrawShimmer)  -- Draw a lense flare shimmer effect at the given points.
## lib.anim
- lib.anim [__Counter__](lib/anim/Counter)  -- A very versatile operator that uses beat time to increment values periodically.
- lib.anim [__Jitter__](lib/anim/Jitter) 
- lib.anim [__Jitter2d__](lib/anim/Jitter2d)  --  Generates randomly moving position with within an area. 
- lib.anim [__LFO__](lib/anim/LFO) 
- lib.anim [__OscillateVec2__](lib/anim/OscillateVec2) 
- lib.anim [__OscillateVec3__](lib/anim/OscillateVec3)  -- A helper that combines 3 sin waves into a vector
- lib.anim [__Pulsate__](lib/anim/Pulsate) 
- lib.anim [__Pulse__](lib/anim/Pulse)  -- Generate a pulse value with a linear decay. 
## lib.audio
- lib.audio [__AudioReaction__](lib/audio/AudioReaction)  -- Can be used to drive float parameters through audio reaction. This requires [SetAudioReaction] to be added first.
- lib.audio [__SetAudioReaction__](lib/audio/SetAudioReaction) 
## lib.color
- lib.color [__AColor__](lib/color/AColor) 
- lib.color [__BlendColors__](lib/color/BlendColors) 
- lib.color [__BlendGradients__](lib/color/BlendGradients) 
- lib.color [__DefineGradient__](lib/color/DefineGradient)  -- Defines a Gradient from a set of Colors and positions.
- lib.color [__GradientsToTexture__](lib/color/GradientsToTexture) 
- lib.color [__HSBToColor__](lib/color/HSBToColor) 
- lib.color [__SampleGradient__](lib/color/SampleGradient) 
## lib.data
- lib.data [__DataList__](lib/data/DataList)  -- Shows a list table for the connected StructuredList input
- lib.data [__GetIteratedFloat__](lib/data/GetIteratedFloat) 
- lib.data [__GetIteratedVec3__](lib/data/GetIteratedVec3) 
- lib.data [__GetIteration__](lib/data/GetIteration)  -- Returns index and progress of iteration
- lib.data [__GetListItemAttribute__](lib/data/GetListItemAttribute)  -- Fetches a float from a list item attribute via Reflection. This is slow.
- lib.data [__IterateList__](lib/data/IterateList)  -- Iterates over the elements of a structured list
- lib.data [__Iterator__](lib/data/Iterator)  -- Returns the current element of the [IterateList] 
- lib.data [__JoinLists__](lib/data/JoinLists) 
- lib.data [__ListToBuffer__](lib/data/ListToBuffer) 
- lib.data [__PointList__](lib/data/PointList) 
## lib.dx11._
- lib.dx11._ [___ImageFxShaderSetup__](lib/dx11/_/_ImageFxShaderSetup) 
- lib.dx11._ [___ImageFxShaderSetup2__](lib/dx11/_/_ImageFxShaderSetup2)  -- 0 This is new version the uses a Fragment shaders instead of ComputeShader as in [_ImageFxShaderSetup]
- lib.dx11._ [___ImageFxShaderSetupStatic__](lib/dx11/_/_ImageFxShaderSetupStatic)  -- A version that has not time dependency with improved caching performance.
- lib.dx11._ [__GfxPipelineExample__](lib/dx11/_/GfxPipelineExample) 
- lib.dx11._ [__RenderImageFx__](lib/dx11/_/RenderImageFx)  -- This is probably obsolete.
## lib.dx11.buffer
- lib.dx11.buffer [__FloatsToBuffer__](lib/dx11/buffer/FloatsToBuffer) 
- lib.dx11.buffer [__GetBufferComponents__](lib/dx11/buffer/GetBufferComponents) 
- lib.dx11.buffer [__IndirectBuffer__](lib/dx11/buffer/IndirectBuffer) 
- lib.dx11.buffer [__ParamConstBuffer__](lib/dx11/buffer/ParamConstBuffer) 
- lib.dx11.buffer [__ResolutionConstBuffer__](lib/dx11/buffer/ResolutionConstBuffer) 
- lib.dx11.buffer [__SrvFromStructuredBuffer__](lib/dx11/buffer/SrvFromStructuredBuffer) 
- lib.dx11.buffer [__StructuredBuffer__](lib/dx11/buffer/StructuredBuffer) 
- lib.dx11.buffer [__StructuredBuffer2__](lib/dx11/buffer/StructuredBuffer2) 
- lib.dx11.buffer [__SwapBuffers__](lib/dx11/buffer/SwapBuffers)  -- A helper that swaps two Structured buffers if set.
- lib.dx11.buffer [__TimeConstBuffer__](lib/dx11/buffer/TimeConstBuffer) 
- lib.dx11.buffer [__TransformsConstBuffer__](lib/dx11/buffer/TransformsConstBuffer) 
- lib.dx11.buffer [__UavFromBuffer__](lib/dx11/buffer/UavFromBuffer) 
- lib.dx11.buffer [__UavFromStructuredBuffer__](lib/dx11/buffer/UavFromStructuredBuffer) 
## lib.dx11.compute
- lib.dx11.compute [__CalcDispatchCount__](lib/dx11/compute/CalcDispatchCount)  -- Uses the ThreadCount information from a compute shader to convert an element count into a thread group dispatch count.
- lib.dx11.compute [__ComputeShader__](lib/dx11/compute/ComputeShader) 
- lib.dx11.compute [__ComputeShaderStage__](lib/dx11/compute/ComputeShaderStage) 
- lib.dx11.compute [__PrefixSum__](lib/dx11/compute/PrefixSum) 
## lib.dx11.draw
- lib.dx11.draw [__BlendStateOp__](lib/dx11/draw/BlendStateOp) 
- lib.dx11.draw [__ClearRenderTarget__](lib/dx11/draw/ClearRenderTarget) 
- lib.dx11.draw [__DepthStencilStateOp__](lib/dx11/draw/DepthStencilStateOp) 
- lib.dx11.draw [__Draw__](lib/dx11/draw/Draw) 
- lib.dx11.draw [__DrawInstancedIndirect__](lib/dx11/draw/DrawInstancedIndirect) 
- lib.dx11.draw [__GeometryShaderStage__](lib/dx11/draw/GeometryShaderStage) 
- lib.dx11.draw [__InputAssemblerStage__](lib/dx11/draw/InputAssemblerStage) 
- lib.dx11.draw [__OutputMergerStage__](lib/dx11/draw/OutputMergerStage) 
- lib.dx11.draw [__PixelShader__](lib/dx11/draw/PixelShader) 
- lib.dx11.draw [__PixelShaderStage__](lib/dx11/draw/PixelShaderStage) 
- lib.dx11.draw [__Rasterizer__](lib/dx11/draw/Rasterizer) 
- lib.dx11.draw [__RasterizerStateOp__](lib/dx11/draw/RasterizerStateOp) 
- lib.dx11.draw [__RenderTargetBlendDesc__](lib/dx11/draw/RenderTargetBlendDesc) 
- lib.dx11.draw [__SamplerStateOp__](lib/dx11/draw/SamplerStateOp) 
- lib.dx11.draw [__ShowTexture2d__](lib/dx11/draw/ShowTexture2d) 
- lib.dx11.draw [__VertexShader__](lib/dx11/draw/VertexShader) 
- lib.dx11.draw [__VertexShaderStage__](lib/dx11/draw/VertexShaderStage) 
- lib.dx11.draw [__Viewport__](lib/dx11/draw/Viewport) 
## lib.dx11.tex
- lib.dx11.tex [__GenerateMips__](lib/dx11/tex/GenerateMips) 
- lib.dx11.tex [__GetSRVProperties__](lib/dx11/tex/GetSRVProperties)  -- Returns the properties of a ShaderResourceView
- lib.dx11.tex [__GetTextureSize__](lib/dx11/tex/GetTextureSize) 
- lib.dx11.tex [__RtvFromTexture2d__](lib/dx11/tex/RtvFromTexture2d) 
- lib.dx11.tex [__ShowTexture3d__](lib/dx11/tex/ShowTexture3d) 
- lib.dx11.tex [__SrvFromTexture2d__](lib/dx11/tex/SrvFromTexture2d) 
- lib.dx11.tex [__Texture2d__](lib/dx11/tex/Texture2d) 
- lib.dx11.tex [__Texture3d__](lib/dx11/tex/Texture3d) 
- lib.dx11.tex [__Texture3dComponents__](lib/dx11/tex/Texture3dComponents) 
- lib.dx11.tex [__UavFromTexture2d__](lib/dx11/tex/UavFromTexture2d) 
## lib.exec
- lib.exec [__ExecRepeatedly__](lib/exec/ExecRepeatedly)  -- Controls how frequently the sub graph is being executed. 
- lib.exec [__Execute__](lib/exec/Execute) 
- lib.exec [__ExecuteBufferUpdate__](lib/exec/ExecuteBufferUpdate) 
- lib.exec [__ExecuteOnce__](lib/exec/ExecuteOnce)  -- Executes the subgraph only once. This can be useful for initializing buffers or resetting states.
- lib.exec [__ExecuteRawBufferUpdate__](lib/exec/ExecuteRawBufferUpdate) 
- lib.exec [__ExecuteTextureUpdate__](lib/exec/ExecuteTextureUpdate)  -- A helper that first evaluates a command input before returning a texture2d. This can be useful for compute shader processing.
- lib.exec [__Once__](lib/exec/Once) 
- lib.exec [__ResetSubtreeTrigger__](lib/exec/ResetSubtreeTrigger) 
- lib.exec [__TimeClip__](lib/exec/TimeClip) 
## lib.exec.context
- lib.exec.context [__CamPosition__](lib/exec/context/CamPosition)  -- Returns the currentCamera properties
- lib.exec.context [__ContextFloat__](lib/exec/context/ContextFloat)  -- Fetches a float variable from the context. 
- lib.exec.context [__SetContextVariable__](lib/exec/context/SetContextVariable)  -- Writes a float value to the context float variable dictionary. 
## lib.img
- lib.img [__PickPointList__](lib/img/PickPointList)  -- Switches between different point buffers.
- lib.img [__PickTexture__](lib/img/PickTexture) 
- lib.img [__UseRenderTarget__](lib/img/UseRenderTarget)  -- Can be used to get a reference to a RenderTarget to implement feedback effects.
## lib.img.adjust
- lib.img.adjust [__AdjustColors__](lib/img/adjust/AdjustColors) 
- lib.img.adjust [__Blur__](lib/img/adjust/Blur) 
- lib.img.adjust [__ChannelMixer__](lib/img/adjust/ChannelMixer)  -- Adjusts the color of an incoming image.
- lib.img.adjust [__ColorGrade__](lib/img/adjust/ColorGrade) 
- lib.img.adjust [__Crop__](lib/img/adjust/Crop)  -- Crops an image. Negative crop values add padding to the image with giving background colorl
- lib.img.adjust [__RemapColor__](lib/img/adjust/RemapColor)  -- Replaces the colors of an image with a gradient depending on its brightness. 
- lib.img.adjust [__Tint__](lib/img/adjust/Tint)  -- Tints the bright and dark colors of an image.
- lib.img.adjust [__ToneMapping__](lib/img/adjust/ToneMapping) 
## lib.img.analyze
- lib.img.analyze [__CompareImages__](lib/img/analyze/CompareImages)  -- A simple helper to verify an image effect before and after. 
- lib.img.analyze [__ImageLevels__](lib/img/analyze/ImageLevels)  -- Visualize the image brightness distribution of an an image.
- lib.img.analyze [__WaveForm__](lib/img/analyze/WaveForm)  --  Renders a wave form of the incoming image effect intensity
- lib.img.analyze [__WaveForm2__](lib/img/analyze/WaveForm2)  -- Visualizes the color and intensity distribution within an image by overlaying a Waveform and a Vectroscope.
## lib.img.fx
- lib.img.fx [___AdjustFeedbackImage__](lib/img/fx/_AdjustFeedbackImage)  -- An internal image processing step that adjusts and stabilizes the values of a feedback buffer. 
- lib.img.fx [__AfterGlow2__](lib/img/fx/AfterGlow2) 
- lib.img.fx [__AsciiRender__](lib/img/fx/AsciiRender) 
- lib.img.fx [__Blend__](lib/img/fx/Blend)  --  BlendMode
- lib.img.fx [__BlendWithMask__](lib/img/fx/BlendWithMask)  -- Blends two images by the brightness of a 3rd mask image.
- lib.img.fx [__ChromaticDistortion__](lib/img/fx/ChromaticDistortion) 
- lib.img.fx [__Displace__](lib/img/fx/Displace) 
- lib.img.fx [__DistortAndShade__](lib/img/fx/DistortAndShade) 
- lib.img.fx [__FakeLight__](lib/img/fx/FakeLight) 
- lib.img.fx [__GlitchDisplace__](lib/img/fx/GlitchDisplace) 
- lib.img.fx [__Glow__](lib/img/fx/Glow) 
- lib.img.fx [__HexGridDisplace__](lib/img/fx/HexGridDisplace) 
- lib.img.fx [__MirrorRepeat__](lib/img/fx/MirrorRepeat) 
- lib.img.fx [__MotionBlur__](lib/img/fx/MotionBlur)  -- Applies a post processing motion blur to a RenderTaget texture and its DepthBuffer.
- lib.img.fx [__NormalMap__](lib/img/fx/NormalMap)  -- Converts a brightnes of an image into normal map that can be use with [SetMaterial].
- lib.img.fx [__OBSOLETE_Displace__](lib/img/fx/OBSOLETE_Displace)  --  An earlier test with compute shader. This is obsolete.
- lib.img.fx [__SortPixelGlitch__](lib/img/fx/SortPixelGlitch)  -- veAn interesting image glitch effect
- lib.img.fx [__Steps__](lib/img/fx/Steps) 
- lib.img.fx [__TransformImage__](lib/img/fx/TransformImage)  -- Rotates, Offsets and scales the incoming image
- lib.img.fx [__TriangleGridTransition__](lib/img/fx/TriangleGridTransition) 
## lib.img.fx._
- lib.img.fx._ [___multiImageFxSetup__](lib/img/fx/_/_multiImageFxSetup) 
- lib.img.fx._ [___SpecularPrefilter__](lib/img/fx/_/_SpecularPrefilter)  -- GGX prefiltering for input cubemap. Different roughness prefilterings are store in mip levels.
- lib.img.fx._ [__BlurWithMask__](lib/img/fx/_/BlurWithMask)  -- Applying a masked blur can be a very powerful effect for simulating tilt shift cameras (with [LinearRamp] or depth of field (with [Blob]). 
- lib.img.fx._ [__BuildAsciiFontSorting__](lib/img/fx/_/BuildAsciiFontSorting) 
- lib.img.fx._ [__ColorGradeConstBuffer__](lib/img/fx/_/ColorGradeConstBuffer) 
- lib.img.fx._ [__UseFallbackBuffer__](lib/img/fx/_/UseFallbackBuffer)  -- Uses a fallback buffer if the primary input is not connected or not initialized. 
- lib.img.fx._ [__UseFallbackTexture__](lib/img/fx/_/UseFallbackTexture) 
## lib.img.fx.obsolete
- lib.img.fx.obsolete [__AfterGlow__](lib/img/fx/obsolete/AfterGlow) 
- lib.img.fx.obsolete [__EdgeRepeat__](lib/img/fx/obsolete/EdgeRepeat)  -- WARNING: This operators corrently broken
## lib.img.generate
- lib.img.generate [__Blob__](lib/img/generate/Blob)  -- A very versatile generator for rectangles, circles, blobs, vignets and many other things.
- lib.img.generate [__CheckerBoard__](lib/img/generate/CheckerBoard) 
- lib.img.generate [__DetectEdges__](lib/img/generate/DetectEdges) 
- lib.img.generate [__FractalNoise__](lib/img/generate/FractalNoise)  -- Generates an animated 2d perlin noise. 
- lib.img.generate [__Grain__](lib/img/generate/Grain)  -- Adds animated grain or (I.e. pixel noise) to an image.
- lib.img.generate [__ImageSequenceClip__](lib/img/generate/ImageSequenceClip)  -- Loads an image sequence from a folder.
- lib.img.generate [__KochKaleidoskope__](lib/img/generate/KochKaleidoskope) 
- lib.img.generate [__LinearGradient__](lib/img/generate/LinearGradient)  -- Renders a linear color ramp defined by a gradient. Can be very useful in combination with [Steps].
- lib.img.generate [__LoadImageFromUrl__](lib/img/generate/LoadImageFromUrl)  -- Loads an image file with the given URL. Does not do any caching
- lib.img.generate [__LoadTexture2d__](lib/img/generate/LoadTexture2d)  -- Loads an image file. 
- lib.img.generate [__NGon__](lib/img/generate/NGon)  -- Renders a polygone shape similar to [Blob] or [RoundedRect]
- lib.img.generate [__NumberPattern__](lib/img/generate/NumberPattern) 
- lib.img.generate [__PlayVideo__](lib/img/generate/PlayVideo) 
- lib.img.generate [__RadialGradient__](lib/img/generate/RadialGradient) 
- lib.img.generate [__Raster__](lib/img/generate/Raster)  -- Generates a wide range of different raster patterns.
- lib.img.generate [__RaymarchFractal__](lib/img/generate/RaymarchFractal) 
- lib.img.generate [__Rings__](lib/img/generate/Rings) 
- lib.img.generate [__RoundedRect__](lib/img/generate/RoundedRect) 
- lib.img.generate [__RyojiPattern1__](lib/img/generate/RyojiPattern1) 
- lib.img.generate [__RyojiPattern2__](lib/img/generate/RyojiPattern2)  -- A pattern generator inspired by the work of Ryoji Ikeda. It subdivides the image space recursesivly and can generate a range of different patterns.
- lib.img.generate [__SinForm__](lib/img/generate/SinForm) 
- lib.img.generate [__VoronoiCells__](lib/img/generate/VoronoiCells) 
## lib.io
- lib.io [__KeyboardInput__](lib/io/KeyboardInput) 
- lib.io [__MouseInput__](lib/io/MouseInput) 
## lib.io.audio
- lib.io.audio [___SetAudioAnalysis__](lib/io/audio/_SetAudioAnalysis)  -- An internal operator that stores the result of the current FFT audio analysis in the context, so it can be used by [AudioReaction] Ops further down the graph.
- lib.io.audio [__DetectBpm__](lib/io/audio/DetectBpm) 
- lib.io.audio [__SoundInput__](lib/io/audio/SoundInput) 
- lib.io.audio [__SoundTrackLevels__](lib/io/audio/SoundTrackLevels) 
## lib.io.file
- lib.io.file [__FilesInFolder__](lib/io/file/FilesInFolder) 
- lib.io.file [__UnsplashAPI__](lib/io/file/UnsplashAPI)  -- Fetch image urls from Unsplash API. Use [LoadImageFromUrl] to load the results.
## lib.io.midi
- lib.io.midi [__MidiInput__](lib/io/midi/MidiInput)  -- Provides input from connected Midi devices. As a default, the Midi range from 0 ... 127 is mapped to an output range from 0 .. 1 which can be adjusted with the parameters.
## lib.io.presets
- lib.io.presets [__ActivatePresets__](lib/io/presets/ActivatePresets)  -- Presets are a very powerful tool to switch between different parameter sets with the help of a midi controller. 
## lib.io.time
- lib.io.time [__ClipTime__](lib/io/time/ClipTime) 
- lib.io.time [__ForwardBeatTaps__](lib/io/time/ForwardBeatTaps)  -- A helper op that forwards beat tapping to T3 interfaces. 
- lib.io.time [__LastFrameDuration__](lib/io/time/LastFrameDuration) 
- lib.io.time [__RunTime__](lib/io/time/RunTime) 
- lib.io.time [__SetBpm__](lib/io/time/SetBpm)  -- DANGER: Overriding the BPM-rate will interfere with your playback and animation speed. 
- lib.io.time [__SetCommandTime__](lib/io/time/SetCommandTime)  -- Overrides the animation time of a sub command graph.
- lib.io.time [__SetPlaybackTime__](lib/io/time/SetPlaybackTime)  -- An advanced playback control that will move the current playhead to the defined time. 
- lib.io.time [__SetTime__](lib/io/time/SetTime) 
- lib.io.time [__StopWatch__](lib/io/time/StopWatch)  -- A stopwatch that can stop, measure and keep time and thus measure durations.
- lib.io.time [__Time__](lib/io/time/Time) 
## lib.math.bool
- lib.math.bool [__And__](lib/math/bool/And) 
- lib.math.bool [__Any__](lib/math/bool/Any)  -- Returns true if any of its inputs are true
- lib.math.bool [__Boolean__](lib/math/bool/Boolean) 
- lib.math.bool [__BoolToFloats__](lib/math/bool/BoolToFloats) 
- lib.math.bool [__BoolToInt__](lib/math/bool/BoolToInt) 
- lib.math.bool [__HasValueChanged__](lib/math/bool/HasValueChanged) 
- lib.math.bool [__HasValueIncreased__](lib/math/bool/HasValueIncreased) 
- lib.math.bool [__Invert__](lib/math/bool/Invert) 
- lib.math.bool [__Not__](lib/math/bool/Not)  -- Combines two boolean values with a not operation.
- lib.math.bool [__Or__](lib/math/bool/Or)  -- Returns true if one of it's to imputs is true.
## lib.math.curve
- lib.math.curve [__CurvesToTexture__](lib/math/curve/CurvesToTexture) 
- lib.math.curve [__SampleCurve__](lib/math/curve/SampleCurve) 
## lib.math.float
- lib.math.float [__Add__](lib/math/float/Add) 
- lib.math.float [__AmplifyValues__](lib/math/float/AmplifyValues)  -- A helper that  smooths or amplifies a value list over time.
- lib.math.float [__BlendValues__](lib/math/float/BlendValues) 
- lib.math.float [__Ceil__](lib/math/float/Ceil)  -- Rounds to the next highest integer value.
- lib.math.float [__Clamp__](lib/math/float/Clamp) 
- lib.math.float [__Compare__](lib/math/float/Compare) 
- lib.math.float [__Damp__](lib/math/float/Damp)  -- Damps an incoming value with the following methods:
- lib.math.float [__Div__](lib/math/float/Div) 
- lib.math.float [__FloatToInt__](lib/math/float/FloatToInt) 
- lib.math.float [__Floor__](lib/math/float/Floor) 
- lib.math.float [__HasValueDecreased__](lib/math/float/HasValueDecreased) 
- lib.math.float [__IsGreater__](lib/math/float/IsGreater) 
- lib.math.float [__Modulo__](lib/math/float/Modulo) 
- lib.math.float [__Multiply__](lib/math/float/Multiply) 
- lib.math.float [__PeakLevel__](lib/math/float/PeakLevel) 
- lib.math.float [__PerlinNoise__](lib/math/float/PerlinNoise) 
- lib.math.float [__PickFloat__](lib/math/float/PickFloat) 
- lib.math.float [__PickFloatList__](lib/math/float/PickFloatList) 
- lib.math.float [__Pow__](lib/math/float/Pow) 
- lib.math.float [__Random__](lib/math/float/Random) 
- lib.math.float [__Remap__](lib/math/float/Remap) 
- lib.math.float [__Round__](lib/math/float/Round)  -- Adanced version of rounding. See https://www.desmos.com/calculator/rojg8taxot for more additional details.
- lib.math.float [__Sin__](lib/math/float/Sin) 
- lib.math.float [__Sub__](lib/math/float/Sub)  -- Substracts two float values.
- lib.math.float [__Value__](lib/math/float/Value) 
- lib.math.float [__ValueSlider__](lib/math/float/ValueSlider) 
- lib.math.float [__ValueToRate__](lib/math/float/ValueToRate) 
## lib.math.floats
- lib.math.floats [__DampPeakDecay__](lib/math/floats/DampPeakDecay)  -- Compares the current input value to the current damped value. If the input value is great, it is imediately used and no damping applied.
- lib.math.floats [__DeltaSinceLastFrame__](lib/math/floats/DeltaSinceLastFrame)  -- Returns the change of the value during the last frame (or a giving smoothing average).
- lib.math.floats [__FloatListLength__](lib/math/floats/FloatListLength) 
- lib.math.floats [__FloatsToList__](lib/math/floats/FloatsToList) 
- lib.math.floats [__PlaybackFFT__](lib/math/floats/PlaybackFFT)  -- Returns the bass audio FFT buffer during soundtrack playback.
- lib.math.floats [__RemapValues__](lib/math/floats/RemapValues)  -- Takes in a list of Vector2 and picks the y component of the pair where X is closest to LoopupValue
- lib.math.floats [__SelectFloatFromList__](lib/math/floats/SelectFloatFromList) 
- lib.math.floats [__Sum__](lib/math/floats/Sum) 
- lib.math.floats [__SumRange__](lib/math/floats/SumRange)  -- Takes a <FloatList> and sums up the values of the given index range'  limits.
- lib.math.floats [__ValuesToTexture__](lib/math/floats/ValuesToTexture) 
## lib.math.int
- lib.math.int [__AddInts__](lib/math/int/AddInts) 
- lib.math.int [__ClampInt__](lib/math/int/ClampInt) 
- lib.math.int [__CompareInt__](lib/math/int/CompareInt) 
- lib.math.int [__Cos__](lib/math/int/Cos) 
- lib.math.int [__CountInt__](lib/math/int/CountInt)  -- A helper operator that counts evaluations as an integer. 
- lib.math.int [__DidTimeChange__](lib/math/int/DidTimeChange)  -- Triggers a bool, if time was scrubbed back in timeline by user or by looping
- lib.math.int [__HasIntChanged__](lib/math/int/HasIntChanged) 
- lib.math.int [__IntAdd__](lib/math/int/IntAdd) 
- lib.math.int [__IntDiv__](lib/math/int/IntDiv) 
- lib.math.int [__IntToFloat__](lib/math/int/IntToFloat) 
- lib.math.int [__IntValue__](lib/math/int/IntValue) 
- lib.math.int [__IsIntEven__](lib/math/int/IsIntEven) 
- lib.math.int [__MaxInt__](lib/math/int/MaxInt)  -- Gets the maximum integer of the connected inputs.
- lib.math.int [__MinInt__](lib/math/int/MinInt) 
- lib.math.int [__ModInt__](lib/math/int/ModInt)  -- Modulo for integers
- lib.math.int [__MultiplyInt__](lib/math/int/MultiplyInt) 
- lib.math.int [__SubInts__](lib/math/int/SubInts)  -- Substracts int B from int A.
## lib.math.size2
- lib.math.size2 [__Int2ToSize2__](lib/math/size2/Int2ToSize2) 
- lib.math.size2 [__Int2ToVector2__](lib/math/size2/Int2ToVector2) 
- lib.math.size2 [__Int3FromInts__](lib/math/size2/Int3FromInts) 
- lib.math.size2 [__MakeResolution__](lib/math/size2/MakeResolution) 
- lib.math.size2 [__RequestedResolution__](lib/math/size2/RequestedResolution)  -- Returns the current resolution requested by the current output window.
- lib.math.size2 [__ScaleResolution__](lib/math/size2/ScaleResolution) 
- lib.math.size2 [__ScaleSize__](lib/math/size2/ScaleSize) 
- lib.math.size2 [__Size2Components__](lib/math/size2/Size2Components) 
## lib.math.vec2
- lib.math.vec2 [__Float2ToVector2__](lib/math/vec2/Float2ToVector2) 
- lib.math.vec2 [__GridPosition__](lib/math/vec2/GridPosition)  -- Converts an index to a grid raster position and sizes that can be used to draw a [Layer2d].
- lib.math.vec2 [__ScaleVector2__](lib/math/vec2/ScaleVector2) 
- lib.math.vec2 [__Vector2ToFloat2__](lib/math/vec2/Vector2ToFloat2) 
## lib.math.vec3
- lib.math.vec3 [__AddVec2__](lib/math/vec3/AddVec2) 
- lib.math.vec3 [__AddVec3__](lib/math/vec3/AddVec3) 
- lib.math.vec3 [__BlendVector3__](lib/math/vec3/BlendVector3)  -- Blends (lerps) two vectors
- lib.math.vec3 [__EulerToAxisAngle__](lib/math/vec3/EulerToAxisAngle)  -- Converts 3 euler angels headling, pitch, yaw into an axis and angle representation.
- lib.math.vec3 [__Float3ToVector3__](lib/math/vec3/Float3ToVector3) 
- lib.math.vec3 [__NormalizeVector3__](lib/math/vec3/NormalizeVector3) 
- lib.math.vec3 [__PerlinNoise3__](lib/math/vec3/PerlinNoise3) 
- lib.math.vec3 [__ScaleVector3__](lib/math/vec3/ScaleVector3) 
- lib.math.vec3 [__Vector3ToFloat3__](lib/math/vec3/Vector3ToFloat3) 
## lib.math.vec4
- lib.math.vec4 [__Float4ToVector4__](lib/math/vec4/Float4ToVector4) 
- lib.math.vec4 [__PickSDXVector4__](lib/math/vec4/PickSDXVector4)  -- A helper to access elements of a transform matrix stored in a SharpDX.Vector4[]
- lib.math.vec4 [__Vector4ToFloat4__](lib/math/vec4/Vector4ToFloat4) 
## lib.particle
- lib.particle [__CalcParticleDispatchCount__](lib/particle/CalcParticleDispatchCount) 
- lib.particle [__CurlNoiseWithGizmo__](lib/particle/CurlNoiseWithGizmo) 
- lib.particle [__EmitFromMesh__](lib/particle/EmitFromMesh) 
- lib.particle [__GetParticleSystem__](lib/particle/GetParticleSystem) 
- lib.particle [__Int3ToDispatchCount__](lib/particle/Int3ToDispatchCount) 
- lib.particle [__LifetimeUpdate__](lib/particle/LifetimeUpdate) 
- lib.particle [__LoadPointCloud__](lib/particle/LoadPointCloud) 
- lib.particle [__ParticleBuffer__](lib/particle/ParticleBuffer) 
- lib.particle [__ParticleConstants__](lib/particle/ParticleConstants) 
- lib.particle [__ParticleCountConstBuffer__](lib/particle/ParticleCountConstBuffer) 
- lib.particle [__ParticleDraw__](lib/particle/ParticleDraw) 
- lib.particle [__ParticleIndexBuffer__](lib/particle/ParticleIndexBuffer) 
- lib.particle [__ParticleSystemComponents__](lib/particle/ParticleSystemComponents) 
- lib.particle [__ParticleSystemSetup__](lib/particle/ParticleSystemSetup) 
- lib.particle [__PlanePointCloud__](lib/particle/PlanePointCloud) 
- lib.particle [__PointCloudFromObj__](lib/particle/PointCloudFromObj) 
- lib.particle [__PointCloudSlicer__](lib/particle/PointCloudSlicer) 
- lib.particle [__PointsToBuffer__](lib/particle/PointsToBuffer) 
- lib.particle [__SetParticleSystem__](lib/particle/SetParticleSystem) 
- lib.particle [__ShadowMapTransformsConstBuffer__](lib/particle/ShadowMapTransformsConstBuffer) 
- lib.particle [__SizeToDispatchCount__](lib/particle/SizeToDispatchCount) 
- lib.particle [__SpherePointCloud__](lib/particle/SpherePointCloud) 
## lib.particle._research
- lib.particle._research [__CopyStructureCount__](lib/particle/_research/CopyStructureCount) 
- lib.particle._research [__ParticleShadowmapExample__](lib/particle/_research/ParticleShadowmapExample) 
## lib.particle.emit
- lib.particle.emit [____ImageQuadEmitterOBSOLETE__](lib/particle/emit/__ImageQuadEmitterOBSOLETE) 
- lib.particle.emit [__EmitPointClound__](lib/particle/emit/EmitPointClound) 
- lib.particle.emit [__ParticleEmitter__](lib/particle/emit/ParticleEmitter) 
- lib.particle.emit [__TestEmitter__](lib/particle/emit/TestEmitter) 
## lib.particle.updates
- lib.particle.updates [__CurlNoise__](lib/particle/updates/CurlNoise) 
## lib.point._internal
- lib.point._internal [____OBSOLETEFollowMeshSurface__](lib/point/_internal/__OBSOLETEFollowMeshSurface)  -- Move grid-points towards and along a mesh surface
- lib.point._internal [___FloorPointsToGird__](lib/point/_internal/_FloorPointsToGird)  -- Floors the position of points onto a grid, e.i. snaps them to the position of a grid.
- lib.point._internal [__AnalyzeBuffers__](lib/point/_internal/AnalyzeBuffers)  -- An internal operator that generates counts that can be used to combine multiple GPU buffers into a new buffer.
- lib.point._internal [__MixPoints__](lib/point/_internal/MixPoints) 
- lib.point._internal [__MultiUpdatePoints__](lib/point/_internal/MultiUpdatePoints)  -- A helper to combine multiple point modifiers like [ApplyNoise] or [ApplyForce] to the same Point buffer.
- lib.point._internal [__NoisePoints__](lib/point/_internal/NoisePoints) 
- lib.point._internal [__WrapPointPosition__](lib/point/_internal/WrapPointPosition)  -- Can be used to wrap positions around a cubic volume, e.g. around the current camera position
## lib.point.cpu
- lib.point.cpu [__APoint__](lib/point/cpu/APoint)  -- A single point. You can use [JoinLists] and [ListToBuffer] to convert to GPU points.
- lib.point.cpu [__LinearPoints__](lib/point/cpu/LinearPoints) 
- lib.point.cpu [__LinePoints__](lib/point/cpu/LinePoints) 
- lib.point.cpu [__Paint__](lib/point/cpu/Paint)  -- A quick hack to allow sketching with mouse.
- lib.point.cpu [__PrepareSlidingLineTransition__](lib/point/cpu/PrepareSlidingLineTransition)  -- This will iterate over the length all line segments and compute offsets into W. 
- lib.point.cpu [__RadialPoints__](lib/point/cpu/RadialPoints) 
- lib.point.cpu [__RepeatAtPoints__](lib/point/cpu/RepeatAtPoints) 
- lib.point.cpu [__RepetitionPoints__](lib/point/cpu/RepetitionPoints)  -- Generate a list of points by repeating a transform operation.
## lib.point.draw
- lib.point.draw [__DrawBillboards__](lib/point/draw/DrawBillboards)  -- Draws points as animated camera aligned sprites. 
- lib.point.draw [__DrawConnectionLines__](lib/point/draw/DrawConnectionLines) 
- lib.point.draw [__DrawLines__](lib/point/draw/DrawLines) 
- lib.point.draw [__DrawLinesBuildup__](lib/point/draw/DrawLinesBuildup)  -- Renders incomming points are growing strokes. The 
- lib.point.draw [__DrawPoints__](lib/point/draw/DrawPoints) 
- lib.point.draw [__DrawQuads__](lib/point/draw/DrawQuads)  -- Draws 3d rotated quads at point positions.
- lib.point.draw [__DrawRayLines__](lib/point/draw/DrawRayLines)  -- A special line renderer that draws camera facing 3d geometry lines without corner metering that can intersect the near plane.
- lib.point.draw [__DrawRibbons__](lib/point/draw/DrawRibbons) 
- lib.point.draw [__DrawVaryingQuads__](lib/point/draw/DrawVaryingQuads)  -- Draws instances at Point-positions with the W-attribute driving properties like Color, Size and Offset; This can be especially useful in compbination with [CollectSpawnPoints].
## lib.point.fx
- lib.point.fx [__ReflectionLines__](lib/point/fx/ReflectionLines)  -- Intersecs rays from a list of oriented points with geometry. This operation is slow!
- lib.point.fx [__SelectPoints__](lib/point/fx/SelectPoints)  -- Simulates a selection of points by setting the W attribute.
## lib.point.gpu
- lib.point.gpu [__AddNoise__](lib/point/gpu/AddNoise) 
- lib.point.gpu [__AppendPoints__](lib/point/gpu/AppendPoints) 
- lib.point.gpu [__CombineBuffers__](lib/point/gpu/CombineBuffers)  -- Combines multiple buffers of the same type (like points).
- lib.point.gpu [__CurlLinePoint__](lib/point/gpu/CurlLinePoint)  -- An experimental point effect
- lib.point.gpu [__DisplacePoints2d__](lib/point/gpu/DisplacePoints2d)  -- Applies a displacement to the currenty point position.
- lib.point.gpu [__FindClosestPointsOnMesh__](lib/point/gpu/FindClosestPointsOnMesh) 
- lib.point.gpu [__GridGPoints__](lib/point/gpu/GridGPoints)  -- Creates a buffer of GPU points distributed on a rectangular grid.
- lib.point.gpu [__LineGPoints__](lib/point/gpu/LineGPoints)  -- Define points from a source position to a direction.
- lib.point.gpu [__MeshVerticesToPoints__](lib/point/gpu/MeshVerticesToPoints)  -- A helper method to analyze meshes.
- lib.point.gpu [__MixGPoints__](lib/point/gpu/MixGPoints) 
- lib.point.gpu [__OffsetPoints__](lib/point/gpu/OffsetPoints) 
- lib.point.gpu [__PairPointsForGridWalkLines__](lib/point/gpu/PairPointsForGridWalkLines)  -- Special effects operator that works nicely with [CollectSpawnPoints].
- lib.point.gpu [__PairPointsForLines__](lib/point/gpu/PairPointsForLines)  -- Combines to point buffers so they can be drawn with connection lines between points.
- lib.point.gpu [__PickPoints__](lib/point/gpu/PickPoints)  -- llSelects points from the given criteria
- lib.point.gpu [__PointAttributeFromNoise__](lib/point/gpu/PointAttributeFromNoise) 
- lib.point.gpu [__PointsFromMeshData__](lib/point/gpu/PointsFromMeshData)  -- You can use [PointCloudFromObj] to load an object and then get points on its surface.
- lib.point.gpu [__PointsOnSphere__](lib/point/gpu/PointsOnSphere) 
- lib.point.gpu [__PointTrail__](lib/point/gpu/PointTrail) 
- lib.point.gpu [__RadialGPoints__](lib/point/gpu/RadialGPoints) 
- lib.point.gpu [__RandomizePoints__](lib/point/gpu/RandomizePoints) 
- lib.point.gpu [__RepeatAtGPoints__](lib/point/gpu/RepeatAtGPoints)  -- Repeats a list of GPU points at positions provided by another list of points. The orientation of the target points can be applied, so this operator can be used to create point instanciation.
- lib.point.gpu [__SamplePointAttributes__](lib/point/gpu/SamplePointAttributes) 
- lib.point.gpu [__SamplePoints__](lib/point/gpu/SamplePoints) 
- lib.point.gpu [__SamplePointsByCameraDistance__](lib/point/gpu/SamplePointsByCameraDistance) 
- lib.point.gpu [__SnapToPoints__](lib/point/gpu/SnapToPoints)  -- Generate a new point buffer with points snapped to other points if distance is below a threshold.
- lib.point.gpu [__SoftTransformPoints__](lib/point/gpu/SoftTransformPoints)  -- Transforms points inside a volume. Experimenting with different FallOff parameters can provide a wide variety of effects.
- lib.point.gpu [__SubdivideLinePoints__](lib/point/gpu/SubdivideLinePoints)  -- Inserts additional points between line points
- lib.point.gpu [__TransformPoints__](lib/point/gpu/TransformPoints)  -- Transforms incoming points.
- lib.point.gpu [__WrapPoints__](lib/point/gpu/WrapPoints)  -- Wraps points within a boundary volume.
## lib.point.helper
- lib.point.helper [__CommonPointSets__](lib/point/helper/CommonPointSets)  -- Provides a set of useful point lists that can be used to draw shapes or lines.
- lib.point.helper [__CrossLinePoints__](lib/point/helper/CrossLinePoints)  -- A simple helper that generates a point list for 3 crossing lines that be be used as a visual marker.
- lib.point.helper [__LoadObjAsPoints__](lib/point/helper/LoadObjAsPoints)  -- Loads an OBJ point cloud file. These files can be generated with Blender or MeshLab and can contain color information.
## lib.point.sim
- lib.point.sim [__ApplyBlend__](lib/point/sim/ApplyBlend) 
- lib.point.sim [__ApplyCentricForce__](lib/point/sim/ApplyCentricForce) 
- lib.point.sim [__ApplyDirectionalForce__](lib/point/sim/ApplyDirectionalForce) 
- lib.point.sim [__ApplyFollowMeshSurface__](lib/point/sim/ApplyFollowMeshSurface)  -- An updated version of [FollowMeshSurface] that applies the movement on the original buffer.
- lib.point.sim [__ApplyForceToPoints__](lib/point/sim/ApplyForceToPoints)  -- Applies are directed force to points (acceleration stored in W). Use [SimulatePoints] to move them as agents.
- lib.point.sim [__ApplyNoise__](lib/point/sim/ApplyNoise) 
- lib.point.sim [__ApplyRandomWalk__](lib/point/sim/ApplyRandomWalk)  -- Applies random steps to the position and rotation of points.
- lib.point.sim [__CollectSpawnPoints__](lib/point/sim/CollectSpawnPoints)  -- Collects incoming points in a ring buffer and stores or updates their birth time in W.
- lib.point.sim [__DispersePoints__](lib/point/sim/DispersePoints)  -- A test to get nearest neighbour search working.
- lib.point.sim [__GridWalkPoints__](lib/point/sim/GridWalkPoints)  -- Move Points as agents along grid lines. This can be useful in combination with [CollectSpawnPoints]
- lib.point.sim [__GrowStrains__](lib/point/sim/GrowStrains)  -- Uses CollectedSpawnPoints and lines to animate W
- lib.point.sim [__KeepPoints__](lib/point/sim/KeepPoints) 
- lib.point.sim [__SimulatePoints__](lib/point/sim/SimulatePoints)  -- Moves point similar to particles into the direction of their Orientation and with W as their current velocity.
## lib.string
- lib.string [__BlendDates__](lib/string/BlendDates) 
- lib.string [__BufferToString__](lib/string/BufferToString) 
- lib.string [__CountDown__](lib/string/CountDown)  -- Prints a formatted string counting down a duration or time to/since a fixed date
- lib.string [__DateTimeToString__](lib/string/DateTimeToString) 
- lib.string [__FloatToString__](lib/string/FloatToString) 
- lib.string [__GetStringPart__](lib/string/GetStringPart)  -- Gets a lines, words or charactsr from the input string. Good for type writer effects, etc.
- lib.string [__IntToString__](lib/string/IntToString) 
- lib.string [__MockStrings__](lib/string/MockStrings)  -- A small selection of strings of different categories.
- lib.string [__PickFromStrings__](lib/string/PickFromStrings) 
- lib.string [__PickString__](lib/string/PickString) 
- lib.string [__ReadFile__](lib/string/ReadFile) 
- lib.string [__ScrambleBuffer__](lib/string/ScrambleBuffer) 
- lib.string [__ScrambleString__](lib/string/ScrambleString)  -- Produces a wide selection of text writer effects that 
- lib.string [__SplitString__](lib/string/SplitString) 
- lib.string [__String__](lib/string/String) 
- lib.string [__StringBuilder__](lib/string/StringBuilder) 
- lib.string [__StringConcat__](lib/string/StringConcat) 
- lib.string [__StringInsert__](lib/string/StringInsert) 
- lib.string [__StringLength__](lib/string/StringLength) 
- lib.string [__StringRepeat__](lib/string/StringRepeat) 
- lib.string [__StringReplace__](lib/string/StringReplace) 
- lib.string [__TimeToString__](lib/string/TimeToString) 
- lib.string [__ToUpperCase__](lib/string/ToUpperCase) 
- lib.string [__WriteToFile__](lib/string/WriteToFile) 
