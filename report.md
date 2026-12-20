# ДЗ 5. Поиск аудитории клуба

Я решил на 10.

Всё делал в Ubuntu через WSL 2.

## На 4. Проверка сервера

Запустил сервер и отправил четыре запроса через `curl`.

1. В `initialize` указал версию `2025-11-25`. Сервер вернул ту же версию.
2. Отправил `notifications/initialized` без `id`. Получил `202 Accepted` с пустым телом ответа.
3. Через `tools/list` посмотрел, какие инструменты есть на сервере. В списке был только `ping`.
4. Вызвал `ping` через `tools/call` и получил `pong`.

У `ping` в `inputSchema` поле `properties` пустое, а `required` нет. Значит, аргументы не нужны. Поэтому в `arguments` я передал `{}`.

<details>
<summary>Запуск сервера, четыре команды curl и ответы</summary>

```bash
export no_proxy=localhost,127.0.0.1
export NO_PROXY=localhost,127.0.0.1
.venv/bin/python server.py --host 127.0.0.1 --port 8000 > /tmp/hw5.log 2>&1 &
```

**initialize**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"student","version":"1.0"}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:28:07 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

**notifications/initialized**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 13:28:26 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

**tools/list**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:28:32 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

**tools/call**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:28:38 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

</details>

## На 6. Поиск аудитории

В [tools.py](starter/tools.py) дописал функцию `lookup_club_room`. В цикле сравниваю `club_id` каждого клуба с тем, что передал в функцию. Если они совпадают, возвращаю номер аудитории. Если совпадений нет, возвращаю «Клуб не найден».

В [server.py](starter/server.py) добавил эту функцию рядом с `ping` и запустил тесты.

```bash
.venv/bin/python -m unittest discover -s tests -v
```

```text
Ran 4 tests in 0.000s

OK
```

После перезапуска в `tools/list` появились оба инструмента. Я проверил, что поиск учитывает регистр.

| Что передал | Что получил | `isError` |
|---|---|---|
| `orbit` | Б-204 | `false` |
| `ORBIT` | Клуб не найден | `false` |

<details>
<summary>Список инструментов и оба вызова</summary>

**tools/list**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:32:14 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

**orbit**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:32:25 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

**ORBIT**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:32:31 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

</details>

## На 8. Запуск в Docker

Остановил сервер, чтобы освободить порт 8000. Затем собрал образ по [Dockerfile](starter/Dockerfile) и запустил контейнер.

```bash
sudo docker build -t club-server .
sudo docker run -d --name club-server -p 127.0.0.1:8000:8000 club-server
```

```bash
sudo docker ps
```

```text
CONTAINER ID   IMAGE         COMMAND                  CREATED         STATUS         PORTS                      NAMES
bdf6826b85a6   club-server   "python server.py --…"   2 minutes ago   Up 2 minutes   127.0.0.1:8000->8000/tcp   club-server
```

Повторил запросы через `curl`. В списке снова были `ping` и `lookup_club_room`. Для `orbit` получил тот же ответ — **Б-204**.

<details>
<summary>Dockerfile</summary>

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY server.py tools.py schedule.json .

CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

</details>

<details>
<summary>Запросы к серверу в Docker и ответы</summary>

**initialize**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"student","version":"1.0"}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:42:38 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

**notifications/initialized**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 13:42:38 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

**tools/list**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:42:38 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

**tools/call для orbit**

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
```

```http
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:42:38 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

</details>

## На 10. Вопрос ассистенту

Подключил сервер из Docker к Codex CLI 0.179.0 по HTTP. В Codex назвал его `clubs`.

```bash
codex mcp add clubs --url http://127.0.0.1:8000/mcp
codex mcp list
```

**Я**

> Где встречается клуб с идентификатором orbit? Проверь через MCP-сервер clubs.

**Codex**

> Проверю место встречи клуба `orbit` через MCP-сервер `clubs`.

Codex вызвал `lookup_club_room` с аргументом `{"club_id":"orbit"}` и получил `Б-204`.

<details>
<summary>Вызов инструмента из журнала Codex</summary>

```json
{
  "type": "item.completed",
  "item": {
    "id": "item_3",
    "type": "mcp_tool_call",
    "server": "clubs",
    "tool": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    },
    "result": {
      "content": [
        {
          "type": "text",
          "text": "Б-204"
        }
      ],
      "structured_content": {
        "result": "Б-204"
      }
    },
    "error": null,
    "status": "completed"
  }
}
```

</details>

**Ответ Codex**

> Клуб `orbit` встречается в аудитории **Б-204**. Проверено через MCP-сервер `clubs`.

[Фрагмент журнала Codex](dialog2_excerpt.jsonl)

<details>
<summary>Как я записал диалог</summary>

```text
Name   Url                        Bearer Token Env Var  Status   Auth
clubs  http://127.0.0.1:8000/mcp  -                     enabled  Unknown
```

Первый раз Codex не смог запросить подтверждение в режиме `exec`. Поэтому для одного запуска я заранее разрешил вызов `lookup_club_room`.

```bash
codex exec --skip-git-repo-check --json \
  -c 'mcp_servers.clubs.tools.lookup_club_room.approval_mode="approve"' \
  "Где встречается клуб с идентификатором orbit? Проверь через MCP-сервер clubs." | tee dialog2.jsonl
```

```bash
grep -E 'mcp_tool_call|agent_message' dialog2.jsonl
```

</details>
