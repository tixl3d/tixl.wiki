#  __VisualTest__
in [Lib.flow.testing](lib)

___

Executes visual integration tests needs [ExecuteTests]. 


___

## Input Parameters
|Name (Relevancy & Type)|Description|
|----|-----------|
|__Image__ (Texture2D)|-|
|__Threshold__ (Single)|The threshold for when tests will fail.<BR/>For noisy and very complex scene this value can be adjustsed to avoid false positives.<BR/>Values above 1 are no longer meaningful.|
|__TimeRange__ (Vector2)|For animations like projects, with multiple scenes it can be useful to generate multiple images.<BR/>Use the StepCount parameter to adjust the number of images.<BR/>The WarmUpSteps will be applied to for every step.<BR/>|
|__StepCount__ (Int32)|The number of references images generate for  giving TimeRange.|
|__WarmUpStepCount__ (Int32)|Non-Deterministic effects like feedback and particles will need a warmup of 2-30 frames to generate meaningful images.<BR/>Shader graph also require a single frame for compiling the shader.|
|__Resolution__ (Int2)|You can override this for outputs like GradientsToTextures of ValuesToTextures.|
## Outputs
|Name|Type|
|----|---|
|__Result__|System.String|

___

⚠ Everything else is automatically generated and will be overwritten regularly.
