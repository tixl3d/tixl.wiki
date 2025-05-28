#  __LoadGltfScene__
in [Lib.render.scene](lib)

___

Experimental op for loading complex scene setups using the glTF Format. Scenes have to be connected to a [DrawScene]-Op to be rendered.
This Operator supports *.glb and *.gltf + .bin + textures.







Also see [HowToDrawThings] 

___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Path__ (String)|-|
|__Setup__ (SceneSetup)|-|
|__CombineBuffer__ (Boolean)|-|
|__TriggerUpdate__ (Boolean)|-|
|__OffsetRoughness__ (Single)|This is a temporary offset that probably will become obsolete soon.|
|__OffsetMetallic__ (Single)|This is a temporary offset that probably will become obsolete soon.|
|__MeshChildIndex__ (Int32)|Defines which visible child will be used for Mesh and Material output.|
## Outputs
|Name|Type|
|----|---|
|__ResultSetup__|System.Single|
|__Mesh__|T3.Core.DataTypes.MeshBuffers|
|__Material__|T3.Core.Rendering.Material.PbrMaterial|

___

Please help use to improve this documentation. Feel free to improve the description.

⚠ Everything else is automatically generated and will be overwritten regularly.
