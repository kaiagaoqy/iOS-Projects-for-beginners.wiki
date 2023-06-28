## Metal Pipeline
<img width="1071" alt="Metal Pipeline" src="https://github.com/kaiagaoqy/iOS-Projects-for-beginners/assets/112206446/0d7201df-f83f-40cf-870d-4a3e6456e1b3">

- You can render different objects using different shader functions(state), so you are going to have different pipelines, which means you will send to GPU different commands, each with its own command encoder.
- That command will send in a batch to GPU when we `commit` them at the end

## Pipeline State
- shader only renders vertices, lines and triangles

1. MTLRenderPipelineState: Store shader functions needed to render objects + some other functions
2. MTLRenderPipelineDescriptor: Store a list of properties that you want the metal objects to have. Only the object to render after the change of properties will be influenced. [DO NOT CHANGE THE ORIGINAL OBJECT DIRECTLY]

- PipelineState must be created before the game loop, cuz it is expensive

## Indexed Drawing
- Use the index to replace redundant vertices -> Speed up execution
- Add Animation, here we add a constant movement to every vertex
``` swift
 struct Constants{ //Struct is a simple Class
        var animateBy:Float = 0.0;
    }
    
    var constants = Constants()
    var time:Float = 0.0

.......

//MARK: Add Animation
        time += 1/Float(view.preferredFramesPerSecond) //default = 60 fps
        let animateBy = abs(sin(time)/2+0.5)
        constants.animateBy = animateBy
```

- Create `IndexBuffer`, which is the same as vertexBuffer, to save index info
``` swift
        commandEncoder.setRenderPipelineState(pipelineState) // Set the pipeline state for command encoder
        commandEncoder.setVertexBuffer(vertexBuffer,
                                        offset: 0, // where the data begin
                                        index: 0) // set vertex buffer at index 0
        
        commandEncoder.setVertexBytes(&constants, //Set up a new encoder with new data but bind to vertex Buffer
                                      length: MemoryLayout<Constants>.stride,
                                      index: 1)
        
        commandEncoder.drawIndexedPrimitives(type: .triangle, // Type of primitives
                                             indexCount: indices.count,
                                             indexType: .uint16, 
                                             indexBuffer: indexBuffer, // Retrieve data from indexBuffer
                                             indexBufferOffset: 0) // Start reading indices from 0
```
<img width="819" alt="Indexed Drawing" src="https://github.com/kaiagaoqy/iOS-Projects-for-beginners/assets/112206446/72058d84-badf-4221-9e9d-fc6fc80fdfa5">

```shader
//
//  Shader.metal
//  raybreak
//
//  Created by Kaia Gao on 6/26/23.
//

#include <metal_stdlib>
using namespace metal;

struct Constants{
    float animateBy;
};


//MARK: Vertex Function -- to position vertices in 3D space
// Use an array of float in buffer 0, then calculate the new positions of the vertex
// Return float to "primitive assembler" stage
// vertexID: the vertex being processed by GPU
vertex float4 vertex_shader(const device packed_float3 *vertices [[buffer(0)]],
                            constant Constants &constants [[buffer(1)]],//data is in constant space(not device space), Type of property is Constants, the name of variable is constants
                            uint vertexId[[ vertex_id]]){ // Get Vertex value use the vertextID
    float4 position = float4(vertices[vertexId],1);
    position.x += constants.animateBy;
    return position;
//    return float4(vertices[vertexId],1);
}

// GPU will then assemble vertices into triangle primitives and rasterize triangles into fragments

//MARK: Fragment Function -> Fill in Color
fragment half4 fragment_shader(){
    return half4(1,1,0,1); // RGBA
}

```
## Shader
- shader functions run on GPU
- three types of shader function
   - Vertex Func -- Change Vertex position
   - Fragment Func -- Change Fragment colour
   - Kernel func -- Big Data
### Vertex Function
1. It's important to align the structure of the vertex in `shader` and in `Swift` code
2. Structure of the vertex is better to be `float4` for the rasterizer

<img width="721" alt="Vertex Descriptor" src="https://github.com/kaiagaoqy/iOS-Projects-for-beginners/assets/112206446/9e172ac7-a41d-4dad-b6a5-f6127dea54ee">

- Align Structure with `vertexdescriptor`
<img width="936" alt="Screen Shot 2023-06-28 at 12 04 01 AM" src="https://github.com/kaiagaoqy/iOS-Projects-for-beginners/assets/112206446/4cf585c0-5f48-4b06-9e2f-fa61f0c48f13">


<img width="872" alt="Screen Shot 2023-06-28 at 12 08 47 AM" src="https://github.com/kaiagaoqy/iOS-Projects-for-beginners/assets/112206446/b502ac6f-bcef-4aba-9251-cec0cf67a84e">

### Fragment Function
<img width="867" alt="Screen Shot 2023-06-28 at 12 14 40 AM" src="https://github.com/kaiagaoqy/iOS-Projects-for-beginners/assets/112206446/9eccebaa-ddae-49b3-adcd-3986255dd0b1">
