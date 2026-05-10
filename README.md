# MAESTA Qwen3 Company Assistant GGUF

Fine-tuned Qwen3-1.7B company assistant model for MAESTA.

## Model

Download the GGUF model from the Releases page:

`qwen3-company-assistant-q4_k_m.gguf`

## Run with llama.cpp

```bash
/path/to/llama.cpp/build/bin/llama-server \
  -m qwen3-company-assistant-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8082 \
  -c 4096
The model should be used through llama.cpp server on port 8082.
The recommended system prompt should be used in the MAESTA RAG generator.
