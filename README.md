# Run Ollama in docker locally
- run docker compose up -d
- open http://localhost:8080/ in browser
- create account and login
- #После docker compose up -d подтяните модель вручную:
- #docker exec -it <ollama-контейнер> ollama pull hf.co/lmstudio-community/LFM2-24B-A2B-GGUF:Q4_K_M
- [download model from Ollama library (use search input under 'Select a model')](https://ollama.com/library)
- enjoy