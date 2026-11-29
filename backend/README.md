# Backend

Projeto Maven multi-módulo (Java 21, Spring Boot 3.5, Spring AI 1.1):

| Módulo | Papel |
|---|---|
| `common` | Contratos das mensagens (`QuestionMessage`, `AnswerMessage`), conversor Jackson e topologia RabbitMQ (exchanges, filas duráveis, DLQ), compartilhados pelos dois serviços |
| `gateway` | API HTTP (porta 8080): login/cadastro com JWT, publicação das perguntas, `@RabbitListener` das respostas e stream SSE por usuário |
| `worker` | Processo sem servidor web: consome `perguntas.queue`, enriquece o prompt, chama a LLM via Spring AI com retry e publica em `respostas.exchange` |

## Topologia RabbitMQ

```
perguntas.exchange --perguntas.nova-->   perguntas.queue --(rejeitada)--> perguntas.dlx --> perguntas.dlq
respostas.exchange (topic) --respostas.<userId>--> [binding respostas.#] --> respostas.queue
```

## Rodando

```bash
cp .env.example .env     # os dois serviços leem este arquivo automaticamente
./mvnw package           # Windows: mvnw.cmd package
java -jar worker/target/worker-0.0.1-SNAPSHOT.jar
java -jar gateway/target/gateway-0.0.1-SNAPSHOT.jar
```

O RabbitMQ (e, se quiser, o Ollama) sobe pelo `docker-compose.yml` da raiz. As instruções
completas estão no [README principal](../README.md).

## LLM (Gemini ou Ollama)

`LLM_PROVIDER` escolhe o provedor (vira `spring.ai.model.chat`):

- **`google-genai` (padrão):** API do Gemini. Defina `GEMINI_API_KEY` (gratuita em
  https://aistudio.google.com/apikey) e, se quiser, `GEMINI_MODEL` (padrão `gemini-3.5-flash-lite`) e
  `GEMINI_THINKING_BUDGET` (padrão vazio = padrão do modelo; use `0` com o `gemini-3.5-flash`). Sem a chave o Worker não inicia e o log
  mostra `Incomplete Google GenAI configuration`.
- **`ollama`:** modelo local. `OLLAMA_BASE_URL` e `OLLAMA_MODEL` (padrão `qwen3.5:4b`, com
  `LLM_THINKING=false`). Baixe o modelo antes com `ollama pull` (ou use
  `OLLAMA_PULL_STRATEGY=when_missing`). O Worker sobe mesmo com o Ollama fora do ar; nesse caso as
  perguntas recebem a resposta de erro após as tentativas.

Retry: `LLM_RETRY_MAX_ATTEMPTS` (3) e `LLM_RETRY_BACKOFF_MS` (2000). Teto de tokens por resposta:
`GEMINI_MAX_TOKENS` (8192) no Gemini e `LLM_MAX_TOKENS` (2048) no Ollama.
