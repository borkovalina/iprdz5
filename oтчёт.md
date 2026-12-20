Отчет по ДЗ 5

Я нарешала на 6

4. Готовый инструмент на localhost

- `initialize`: 
команда: curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "client",
        "version": "1.0.0"
      }
    }
  }'

ответ: HTTP/1.1 200 OK
       date: Sun, 20 Dec 2026 16:50:27 GMT
       server: uvicorn
       content-type: application/json
       content-length: 275
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
- `notifications/initialized`:
команда: curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
  
статус: HTTP/1.1 202 Accepted
        date: Sun, 20 Dec 2026 16:54:30 GMT
        server: uvicorn
        content-type: application/json
        content-length: 0
- `tools/list`:
команда: curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list"
  }'

ответ: HTTP/1.1 200 OK
         date: Sun, 20 Dec 2026 16:56:31 GMT
         server: uvicorn
         content-type: application/json
         content-length: 334
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
- `tools/call`:
команда: curl -i http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'
ответ: HTTP/1.1 200 OK
       date: Sun, 20 Dec 2026 16:57:37 GMT
       server: uvicorn
       content-type: application/json
       content-length: 131
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: на поле properties, оно пустое, значит ping нужно вызывать с пустым 'arguments': {}

## 6. Поиск аудитории на localhost

- Вывод тестов:
Ran 4 tests in 0.001s

OK
- Список инструментов после регистрации поиска: ping и lookup_club_room
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
1. для 'orbit':
вызов с {
  "name": "lookup_club_room",
  "arguments": {
    "club_id": "orbit"
  }
}
результат: {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}, то есть ответ 'Б-204'
2. для 'ORBIT':
вызов с: {
  "name": "lookup_club_room",
  "arguments": {
    "club_id": "ORBIT"
  }
}
результат: {"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}, то есть 'Клуб не найден'
