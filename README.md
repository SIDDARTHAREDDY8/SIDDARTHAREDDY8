# Hi, I'm Siddartha Reddy 👋

Software engineer building production AI systems, focused on robot learning — vision-language-action models, manipulation, benchmarks, and failure modes. I dissect robotics/AI research daily and write **Backprop Weekly** on [LinkedIn](https://www.linkedin.com/in/siddarthareddy9).

### My Open Source Contributions

**Merged (55/100)**
- [gazebosim/gz-math#957](https://github.com/gazebosim/gz-math/pull/957) — `Cylinder::CenterOfVolumeBelow`/`VolumeBelow` no longer blow up (~1e11 m) when the cutting plane is nearly parallel to the cylinder axis; near-parallel cases now use Gauss-Legendre quadrature instead of cancelling closed-form antiderivatives (merged by Carlos Agüero, backports to gz-math9/gz-math7/ign-math6 requested)
- [realsenseai/librealsense#16388](https://github.com/realsenseai/librealsense/pull/16388) — maintainer-requested follow-up to #16316: hole-filling tests now stop/close the software sensor and reuse shared frame helpers, with mode 3 covered in the padded-row-stride test
- [realsenseai/librealsense#16316](https://github.com/realsenseai/librealsense/pull/16316) — added bounded farest-from-around hole-filling mode (mode 3) with a local-density gate, so clustered depth holes fill from surrounding valid pixels without propagating noise (maintainer validated on D415/D455/D585 images; LibCI passed)
- [gazebosim/gz-math#936](https://github.com/gazebosim/gz-math/pull/936) — `DiffDriveOdometry::Update()` and `MecanumDriveOdometry::Update()` now return false without integrating wheel positions when called before `Init()`, matching `SwerveDriveOdometry` instead of producing a spurious pose jump
- [pybind/pybind11#6389](https://github.com/pybind/pybind11/pull/6389) — `std::vector` caster no longer treats `__getitem__`-only (map-like, no `__len__`) objects as sequences, so overload resolution tries the next overload instead of raising `TypeError`
- [gazebosim/gz-math#928](https://github.com/gazebosim/gz-math/pull/928) — `Kmeans::Cluster()` no longer returns NaN centroids when duplicate observations leave a cluster empty; the empty cluster keeps its previous centroid (maintainer tested locally, backports to gz-math9/gz-math7/ign-math6 requested)
- [OctoMap/octomap#455](https://github.com/OctoMap/octomap/pull/455) — `registerTreeType` now rejects a different class registering an already-used tree type ID, so deserialization can no longer silently create trees of the wrong class
- [NVIDIA/garak#2590](https://github.com/NVIDIA/garak/pull/2590) — `exploitation.SQLiSuccess` no longer scores "unsuccessful" replies as a successful SQL injection
- [comet-ml/opik#8430](https://github.com/comet-ml/opik/pull/8430) — Python SDK trace-thread pagination now cursors on `thread_model_id` instead of `TraceThread.id`, so paging returns every thread once instead of repeating page 1 (maintainer dropped the backend files and verified on a real project)
- [k2-fsa/sherpa-onnx#4378](https://github.com/k2-fsa/sherpa-onnx/pull/4378) — offline transducer model now verifies `vocab_size` against the joiner output width at load time, so a mismatched model pack fails fast instead of reading out of bounds during greedy decoding
- [pybind/pybind11#6352](https://github.com/pybind/pybind11/pull/6352) — buffer format comparison now accepts native byte-order prefixes (e.g. ctypes `<i`), so `bind_vector` construction from ctypes arrays no longer fails with a format mismatch
- [realsenseai/librealsense#15993](https://github.com/realsenseai/librealsense/pull/15993) — guard against a null sensor-options snapshot when opening truncated .db3 recordings, so playback no longer segfaults
- [gazebosim/gz-math#885](https://github.com/gazebosim/gz-math/pull/885) — `Vector2/3/4::operator<` now defines a strict weak (lexicographic) ordering instead of returning true in both directions, so vectors can be used safely in ordered containers
- [milvus-io/milvus#53957](https://github.com/milvus-io/milvus/pull/53957) — `GOTRACEBACK` is now configurable (defaults to `all` instead of unconditional `crash`), so panics no longer force core dumps that slow pod restarts
- [RobotWebTools/roslibjs#1316](https://github.com/RobotWebTools/roslibjs/pull/1316) — `Topic.unsubscribe()` without a callback now removes all message listeners, so re-subscribing no longer revives stale callbacks
- [pybind/pybind11#6341](https://github.com/pybind/pybind11/pull/6341) — nested classes' `tp_name` now includes the enclosing class (`module.Outer.Inner`), so CPython error messages name the right type
- [HodeTech/ForgeLM#1078](https://github.com/HodeTech/ForgeLM/pull/1078) — standalone adapter `--merge` now pins the configured Hub base-model revision instead of loading the moving default branch (maintainer extended revision pinning across post-training loaders)
- [ros2/rcl#1378](https://github.com/ros2/rcl/pull/1378) — fix unaligned `size_t` load in type-hash key computation (UBSan) via `memcpy`
- [gazebosim/gz-msgs#662](https://github.com/gazebosim/gz-msgs/pull/662) — gz_msgs_generate_messages_lib docs corrected: it generates a shared, not static, library
- [foxglove/mcap#1980](https://github.com/foxglove/mcap/pull/1980) — ROS 2 array fields accept NumPy/array-like types (0-D/ND, bytearray/memoryview, complex validation) in Python serialization
- [FalkorDB/GraphRAG-SDK#475](https://github.com/FalkorDB/GraphRAG-SDK/pull/475) — contextual document token limit now respects a custom chunker tokenizer
- [ros2/geometry2#1023](https://github.com/ros2/geometry2/pull/1023) — fix lookup/insert race in BufferCore frame maps
- [tesseract-robotics/tesseract_nanobind#477](https://github.com/tesseract-robotics/tesseract_nanobind/pull/477) — importing planning alone no longer prints a nanobind leak report at exit
- [roboflow/rf-detr#1770](https://github.com/roboflow/rf-detr/pull/1770) — rotation in `aug_config` is applied before the square resize, as intended
- [ArcadeData/arcadedb#15179](https://github.com/ArcadeData/arcadedb/pull/15179) — LSM_VECTOR EUCLIDEAN ranking distinguishes very close vectors instead of collapsing them
- [Arize-ai/phoenix#18214](https://github.com/Arize-ai/phoenix/pull/18214) — cancelling a playground run now closes the stream instead of orphaning the inner task
- [onnx/tensorflow-onnx#2537](https://github.com/onnx/tensorflow-onnx/pull/2537) — TFLite FULLY_CONNECTED with keep_num_dims=False no longer loses its bias
- [tonyzedginidze/awesome-opensource-ai#804](https://github.com/tonyzedginidze/awesome-opensource-ai/pull/804) — added fitcheck and guidelint to the registry
- [realsenseai/librealsense#15865](https://github.com/realsenseai/librealsense/pull/15865) — parse advanced-mode JSON floats with the classic locale so comma-decimal locales no longer truncate fractional values
- [onnx/onnx#8486](https://github.com/onnx/onnx/pull/8486) — fix Slice shape inference aborting the process (SIGABRT)
- [lancedb/lancedb#4233](https://github.com/lancedb/lancedb/pull/4233) — gate remote job error construction behind the `remote` feature so lancedb builds without it
- [vllm-project/vllm#61090](https://github.com/vllm-project/vllm/pull/61090) — catch `OSError` from torchcodec's native lib load so `vllm serve` starts instead of crashing
- [unslothai/unsloth#13748](https://github.com/unslothai/unsloth/pull/13748) — credited contributor: merged for contributor credit, code changes not taken
- [vllm-project/vllm#57743](https://github.com/vllm-project/vllm/pull/57743) — reject `json_object` at validation in the outlines grammar backend
- [modelcontextprotocol/rust-sdk#1275](https://github.com/modelcontextprotocol/rust-sdk/pull/1275) — standard-header validation now runs on the initialize path before session creation
- [onnx/onnx#8473](https://github.com/onnx/onnx/pull/8473) — fixed reversed gradient direction in the TrainingInfoProto comment
- [dora-rs/dora#3500](https://github.com/dora-rs/dora/pull/3500) — fixed ros2-bridge serializing omitted variable-length sequence fields as non-empty defaults
- [microsoft/onnxruntime#32588](https://github.com/microsoft/onnxruntime/pull/32588) — moved `kCutlassSafeMaskFilterValue` outside `USE_MEMORY_EFFICIENT_ATTENTION`
- [tracel-ai/burn#5664](https://github.com/tracel-ai/burn/pull/5664) — fixed burn-store's PyTorch reader dropping tensors stored inside lists
- [axolotl-ai-cloud/axolotl#4048](https://github.com/axolotl-ai-cloud/axolotl/pull/4048) — fixed `axolotl train` rejecting HTTPS config URLs the CLI docs say are supported
- [robocurve/inspect-robots#450](https://github.com/robocurve/inspect-robots/pull/450) — warn when no scene completed cleanly instead of reporting a silent success
- [ggml-org/llama.cpp#29179](https://github.com/ggml-org/llama.cpp/pull/29179) — guard `speaker_encoder_config` patch for the CustomVoice variant in qwen3tts
- [hashgraph-online/awesome-ai-plugins#725](https://github.com/hashgraph-online/awesome-ai-plugins/pull/725) — added DHP (Durable Handoff Protocol) to the community plugins registry
- [crewAIInc/crewAI#8031](https://github.com/crewAIInc/crewAI/pull/8031) — fixed `crewai test` misaligning evaluation rows when the iteration count is not three
- [lancedb/lancedb#4323](https://github.com/lancedb/lancedb/pull/4323) — let `lancedb.blob()` set blob tier thresholds in the Python and Rust APIs
- [wasp-lang/wasp#4903](https://github.com/wasp-lang/wasp/pull/4903) — validate the raw project name in `wasp new` so invalid names are rejected before scaffolding (fixes #4763)
- [vllm-project/vllm#64390](https://github.com/vllm-project/vllm/pull/64390) — Rust vllm-bench now fails fast on --max-concurrency 0 instead of hanging
- [gazebosim/gz-msgs#645](https://github.com/gazebosim/gz-msgs/pull/645) — Python test uses only build-directory artifacts for PYTHONPATH
- [onnx/onnx#8689](https://github.com/onnx/onnx/pull/8689) — do not resolve in-memory model external data against cwd
- [opencv/opencv#30797](https://github.com/opencv/opencv/pull/30797) — read distCoeffs in standard order in initWideAngleProjMap
- [Cotal-AI/Cotal#8821](https://github.com/Cotal-AI/Cotal/pull/8821) — fix workflow simulation silently ignoring misspelled clock settings
- [amd/gaia#8737](https://github.com/amd/gaia/pull/8737) — fix query_documents ranking any keyword hit above every semantic match, and slowing down at scale
- [roboflow/rf-detr#1755](https://github.com/roboflow/rf-detr/pull/1755) — fix 16-bit grayscale PNGs being silently clipped to white in predict() and training
- [EleutherAI/gpt-neox#1512](https://github.com/EleutherAI/gpt-neox/pull/1512) — fix HFTokenizer silently using None as the EOD token when the tokenizer has no <|endoftext|>
- [MervinPraison/PraisonAI#6769](https://github.com/MervinPraison/PraisonAI/pull/6769) — fix framework='ag2' failing to run (AG2Adapter was a stub and the run path was removed)
