### Boot Logic

this runs once upon startup to prepare the PS and PL for operation. mainly just loading the model into ps memory and sending configs to PL

1. File I/O & Model Loading
* Source: MicroSD Card.
* Action: Locate and open the `.gguf` file.
* Logic: Parse the GGUF header to extract model metadata (Layer count, Head count, etc.)

2. Memory Allocation (Heap Management)
* Action: Dynamic memory allocation (`malloc`) for model weights based on parsed metadata.
* Data Structure: `ModelManager` allocates a structured tensor array:
    * `Matrix[6][NUM_LAYERS][HEAD_STRIDE]`
    * The "6" corresponds to the specific transformer block components: Q, K, V, O, W1 (Gate), W2 (Down).

3. Parameter Configuration
* Action: Populate the software-side `register_maps` structure with addresses and quantization scalars from the GGUF file.
* Action: PL Configuration: Send all inference parameters (addresses, scalars, geometry) to the PL via AXI-Lite.

4. Handover
* Action: Initialize the `Inference Engine` thread.
* Action: Launch `CLI` thread and await user input.

### Inference Loop

executes every time the user enters a prompt.

1. Input Handling (CLI Thread)
* Wait: Block until user inputs text.
* Signal: Push the user prompt into the internal `ThreadQueue`.
* Notify: Signal the `Inference Engine` that a request is pending.

2. Pre-Processing (Embedding Manager)
* Action: `Inference Engine` pops the prompt from the queue.
* Action: Convert text string → Token IDs → Embeddings.
* Logic: `embeddings_in = tokenize(prompt)`

3. Hardware Execution (Interaction via HAL)
* Data Transfer: Send input embeddings to PL.
    * `hal.axistream_in(embeddings)`
* Control Trigger: Start the PL accelerator.
    * `hal.axilite_write(CTRL_START, 0x1)`
* Synchronization: Block and wait for completion.
    * Mechanism: Wait on a flag set by the `IRQ Handler`.
    * Error Handling: If `IRQ_STATUS` indicates error, read status registers to diagnose.

4. Post-Processing
* Data Retrieval: Read output logits/embeddings from PL.
    * `embeddings_out = hal.axistream_out()`
* Decoding: Convert output embeddings → Token IDs → Text string.
    * `output = detokenizer(embeddings_out)`
* Output: Send `output` string back to `CLI` for display.
* Loop: Return to Step 1.

### Object Definitions

potential breakdown of software objects

#### 1. CLI (Thread)
* Role: User Interface.
* Responsibility: Accepts STDIN, prints STDOUT.
* IPC: Pushes strings to `Queue`; waits for strings from `InferenceManager`.

#### 2. Inference Manager (Thread)
* Role: The orchestrator.
* Responsibility:
    * Dequeues requests.
    * Calls Embedding/Weights managers.
    * Calls HAL execution functions.
    * IRQ Handling: Implements the logic: "Only read status regs if IRQ_STATUS indicates error, set IRQ_STATUS = 0x1 to clear"

#### 3. Embedding Manager (Tokenizer)
* Role: Data Transformation.
* Responsibility:
    * Holds the Vocabulary map.
    * `tokenize()`: Text to Vector.
    * `detokenize()`: Vector to Text.

#### 4. Model Manager
* Role: Model & DMA Management.
* Responsibility:
    * Load `.gguf` from SD card, parse the header for model metadata
    * Handle all PL inference parameters via AXI-Lite.
    * Manages the Heap pointer for the `Matrix[6]...` structure.
    * Tiling Logic: Handles the logic for "tiled organization of weights"
    * Calculates physical addresses (`BASE_ADDR`) for the PL.
    * Interface: The provided DDR addresses for PL-initiated DMA.

#### 5. Hardware Abstraction Layer (HAL)
* Role: Driver Interface.
* Responsibility: Encapsulates `mmap` calls to `/dev/mem` or UIO drivers. Provides clean C functions (`hal_write_reg`, `hal_stream_send`) to the upper layers.