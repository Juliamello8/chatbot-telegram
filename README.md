# Bot de Clima no Telegram (n8n + OpenWeather)

Esse é o chatbot que montei no n8n para o desafio da pós-graduação da Rocketseat.
Como funciona: você manda o nome de uma cidade para o bot no Telegram e ele responde com a temperatura atual, que vem da API da OpenWeather.

O bot é o [@clima_rocketseat_bot](https://t.me/clima_rocketseat_bot), mas ele só responde quando o meu n8n e o ngrok estão ligados.

```
Eu:  Curitiba, PR, BR
Bot: 🌤️ A temperatura em Curitiba é de 18°C.

Eu:  Cidade Inexistente
Bot: ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

## Como o fluxo funciona

O workflow exportado está em `workflow-chatbot-telegram.json`. São 7 nós:

1. **Telegram Trigger**: recebe as mensagens que chegam no bot.
2. **Formata Cidade** (Edit Fields): coloca o texto na variável `queue`, já no formato que a OpenWeather entende. A expressão tira os acentos, deixa tudo em minúsculas, junta espaços repetidos e tira os espaços em volta das vírgulas. Por exemplo, `São Paulo, SP, BR` vira `sao paulo,sp,br`.
3. **Consulta OpenWeather** (HTTP Request): faz um GET em `https://api.openweathermap.org/data/2.5/weather` com *Send Query Parameters* ligado:
   - `q` e `queue`: `{{ $json.queue }}`
   - `units`: `metric` (temperatura em Celsius)
   - `lang`: `pt_br`
   - `appid`: `{{ $env.OPENWEATHER_API_KEY }}`

   Também liguei *Include Response Headers and Status* e *Never Error* nas opções. Assim o fluxo não para quando a cidade não existe, e o status HTTP vem junto com a resposta.
4. **If**: segue pelo true só se o `statusCode` for 200 e a resposta tiver `main.temp` e `name`. Qualquer outra coisa vai pelo false.
5. **Monta mensagem** (Edit Fields): monta a frase com o nome da cidade e a temperatura arredondada (`Math.round`).
6. **Envia temperatura** (Telegram): responde para quem mandou a mensagem.
7. **Envia erro** (Telegram): manda a mensagem de cidade não encontrada.

Nos dois nós de envio eu desliguei o *Append n8n Attribution* para que o n8n não coloque uma frase dele no fim de cada mensagem.

Sobre o `q` e o `queue`: o enunciado fala em `queue`, mas a OpenWeather só lê o parâmetro `q`. Com só o `queue`, a API devolve `400 Nothing to geocode`. Então deixei os dois com o mesmo valor, e a API ignora o que não conhece.

## O que precisa ter

- n8n self-hosted. Usei o **n8n 2.38.1** no Docker, no mesmo ambiente das aulas (Postgres, Redis e um worker, em modo fila).
- ngrok, porque o Telegram só entrega mensagens para endereço público com HTTPS.
- Um bot criado no Telegram [@BotFather](https://t.me/BotFather) com `/newbot`. É ele que te dá o token.
- Uma chave da OpenWeather, que aparece em <https://home.openweathermap.org/api_keys>.

## Variáveis de ambiente

| Variável | Para que serve |
|---|---|
| `OPENWEATHER_API_KEY` | Chave da OpenWeather. O nó HTTP lê com `{{ $env.OPENWEATHER_API_KEY }}`. |
| `TELEGRAM_BOT_TOKEN` | Token do bot. Vai na credencial do Telegram dentro do n8n. |
| `WEBHOOK_URL` | Endereço https do ngrok, com barra no final. |
| `N8N_BLOCK_ENV_ACCESS_IN_NODE` | Precisa ser `false`. No n8n 2.x o `$env` vem bloqueado por padrão. |

Eu deixei os valores em um `.env` (que não vai para o repositório) e adicionei estas linhas no `environment` do serviço `n8n` do `docker-compose.yml`:

```yaml
      - WEBHOOK_URL=${WEBHOOK_URL}
      - N8N_PROXY_HOPS=1
      - OPENWEATHER_API_KEY=${OPENWEATHER_API_KEY}
```

Como o meu n8n roda em modo fila, coloquei a `OPENWEATHER_API_KEY` no `n8n-worker` também, porque é o worker que executa o fluxo.

## Como importar

1. Rode `ngrok http 5678`, coloque o endereço que ele gerar no `WEBHOOK_URL` e suba o n8n.
2. Crie um workflow em branco no n8n.
3. No menu **⋯** ao lado do nome do workflow, escolha a opção de importar de arquivo e selecione o `workflow-chatbot-telegram.json`.

## Credenciais

**Telegram:** abra o nó **Telegram Trigger**, clique em **Create new credential** e cole o token do bot (o valor do `TELEGRAM_BOT_TOKEN`) em **Access Token**. Depois confira se **Envia temperatura** e **Envia erro** ficaram com a mesma credencial.

**OpenWeather:** não precisa criar credencial. A chave vem da variável `OPENWEATHER_API_KEY`, então não cole ela direto no nó. No editor, a prévia do `appid` mostra "not accessible via UI, please run node". Isso é normal: o n8n não mostra o valor do `$env` na tela, só usa quando o nó roda.

## Como rodar e testar

1. Clique em **Publish**.
2. Mande uma cidade para o bot, por exemplo `São Paulo, SP, BR`.
3. A resposta vem assim: `🌤️ A temperatura em São Paulo é de 22°C.`
4. Para testar o erro, mande algo como `Cidade inexistente`.

Cada mensagem aparece na aba **Executions** do n8n, com o que entrou e saiu de cada nó.

## Testes que fiz

Testei no dia 12/12/2026. As temperaturas são as daquele dia:

| Mensagem | Resposta do bot |
|---|---|
| `São Paulo, SP, BR` | 🌤️ A temperatura em São Paulo é de 22°C. |
| `Curitiba, PR, BR` | 🌤️ A temperatura em Curitiba é de 18°C. |
| `Belo Horizonte,MG,BR` | 🌤️ A temperatura em Belo Horizonte é de 22°C. |
| `Brisbane, QLD, AU` | 🌤️ A temperatura em Brisbane é de 34°C. |
| `Fulano` | ❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR). |

## Problemas que encontrei no caminho

- **O gatilho chegava vazio nos testes.** Com o modo fila e `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS=true`, quando eu rodava o fluxo pelo *Execute workflow*, o Telegram Trigger chegava como `{}` e tudo ia para o erro. Troquei para `false` no serviço `n8n` e os testes no editor voltaram a funcionar. Com o workflow publicado, as execuções continuam indo para o worker normalmente.
- **Duas respostas para a mesma mensagem.** Eu tinha criado sem querer uma ligação do Formata Cidade direto para o If, escondida atrás dos outros nós. O If rodava duas vezes e o bot mandava a temperatura e o erro juntos. Arrastei o If para baixo, a linha apareceu e eu apaguei.
- **ngrok fechado, bot mudo.** Se a janela do ngrok fecha, o endereço fica offline (`ERR_NGROK_3200`) e o bot para de receber mensagens. Tem que deixar ele rodando.

## Segurança

Nenhum token ou chave está neste repositório. O token do Telegram fica na credencial do n8n e a chave da OpenWeather vem de variável de ambiente. O JSON só tem uma referência à credencial pelo nome ("Telegram account"), sem o valor.

A parte opcional com o Gemini eu não fiz.
