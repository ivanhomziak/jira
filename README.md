DMR_API_KEY=not-needed qwen \
  --auth-type openai \
  --model docker.io/ai/qwen3.6:35b-a3b-q4_K_M

DMR_API_KEY=not-needed qwen \
  --auth-type openai \
  --model docker.io/ai/qwen3.8:latest



curl -fsS 'http://127.0.0.1:12434/engines/v1/models'

docker desktop enable model-runner --tcp=12434

docker model logs 2>&1 | grep -Ei 'error|failed|out of memory|insufficient memory|command buffer' | tail -30

docker model run ai/qwen3.8:latest "Reply with OK"
docker desktop restart
docker model status
docker desktop enable model-runner --tcp=12434



