## Metal Pipeline
<img width="1071" alt="Metal Pipeline" src="https://github.com/kaiagaoqy/iOS-Projects-for-beginners/assets/112206446/0d7201df-f83f-40cf-870d-4a3e6456e1b3">

- You can render different objects using different shader functions(state), so you are going to have different pipelines, which means you will send to GPU different commands, each with its own command encoder.
- That command will send in a batch to GPU when we `commit` them at the end

## Pipeline State
- shader only renders vertices, lines and triangles

1. MTLRenderPipelineState: Store shader functions needed to render objects + some other functions
2. MTLRenderPipelineDescriptor: Store a list of properties that you want the metal objects to have. Only the object to render after the change of properties will be influenced. [DO NOT CHANGE THE ORIGINAL OBJECT DIRECTLY]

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
