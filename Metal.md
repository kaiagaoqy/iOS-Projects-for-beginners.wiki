## Metal Pipeline
<img width="1071" alt="Metal Pipeline" src="https://github.com/kaiagaoqy/iOS-Projects-for-beginners/assets/112206446/0d7201df-f83f-40cf-870d-4a3e6456e1b3">
- You can render different object using different shader functions(state), so you are going to have differnt pipelines, which means you will send to GPU different commands, each with their own command encoder.
- Those command will send in a batch to GPU when we `commit` them at the end

## Pipeline State
- shader only renders vertices, lines and triangles

1. MTLRenderPipelineState: Store shader functions needed to render objects + some other functions
2. MTLRenderPipelineDescriptor: Store a list of properties that you want the metal objects have. Only the object to render after change of properties will be influenced. [NOT CHANGE THE ORIGINAL OBJECT DIRECTLY]