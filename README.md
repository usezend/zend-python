# zend-python

Official Python client for the [Zend](https://tryzend.com/) messaging platform. Send SMS, WhatsApp, email, and voice messages, and read message templates, from a single typed client with sync and async support.

📚 **[Read the docs →](https://tryzend.com/docs/sdks/python)**

## Installation

```bash
pip install usezend
```

Requires Python 3.10 or later. The package is called `usezend`; you import it as `zend`.

## Usage

Create a client with your API key:

```python
from zend import Zend

zend = Zend("sent_live_...")
```

The API key can also be supplied via the `ZEND_API_KEY` environment variable:

```python
zend = Zend()
```

Override the base URL or the request timeout, or set `ZEND_BASE_URL`:

```python
zend = Zend(
    "sent_live_...",
    base_url="https://api.tryzend.com",
    timeout=30.0,  # seconds
)
```

`base_url` defaults to `https://api.tryzend.com`, and `timeout` defaults to 30 seconds.

Use the client as a context manager so its HTTP connection pool is closed cleanly:

```python
with Zend("sent_live_...") as zend:
    result = zend.messages.send(to="+233201234567", body="Hello!")
```

Every call returns a `ZendResponse` holding either the data or an error. See [Errors](#errors).

### Async client

```python
from zend import AsyncZend

async with AsyncZend("sent_live_...") as zend:
    result = await zend.messages.send(to="+233201234567", body="Hello from Zend!")
    sms = result.unwrap()
    print(sms.id)
```

## Send SMS / WhatsApp

```python
sms = zend.messages.send(
    to="+233201234567",
    body="Hello from Zend!",
    preferred_channels=["sms"],
    sender_id="MyBrand",
    fallback_enabled=True,
    priority="high",
    delivery_priority="speed",
    webhook_url="https://your-app.com/webhooks/zend",
)

message = sms.unwrap()
print(f"Message {message.id} ({message.status})")
```

WhatsApp with a template, falling back to SMS:

```python
zend.messages.send(
    to="+233201234567",
    template_id="welcome",
    template_params={"first_name": "John"},
    preferred_channels=["whatsapp", "sms"],
    fallback_enabled=True,
    sender_id="MyBrand",
)
```

`template_params` keys are sent exactly as you write them, since they are your template's variable names.

Send to many recipients in one call:

```python
zend.messages.send_bulk(
    messages=[
        {"to": "+233201234567", "body": "Hi Ama!"},
        {
            "to": "+233207654321",
            "body": "Your code is 123456",
            "template_params": {"code": "123456"},
        },
    ],
    preferred_channels=["sms"],
    sender_id="MyBrand",
    fallback_enabled=True,
    webhook_url="https://your-app.com/webhooks/zend",
)
```

Other `messages` methods: `get(id)`, `list(limit=..., offset=...)`, `cancel(id)`, `retry(id)`.

## Send Email

```python
email = zend.emails.send(
    from_="you@example.com",
    to="user@gmail.com",
    subject="Hello world",
    html="<p>It works!</p>",
    text="It works!",
)

sent_email = email.unwrap()
print(f"Email {sent_email.id} sent")
```

The sender argument is `from_` because `from` is a Python keyword.

Attach files with `attachments`. `content` is `bytes` or a base64 string:

```python
zend.emails.send(
    from_="you@example.com",
    to="user@gmail.com",
    subject="Your invoice",
    html="<p>Invoice attached.</p>",
    attachments=[
        {"filename": "invoice.pdf", "content": pdf_bytes, "content_type": "application/pdf"}
    ],
)
```

Limits: at most 10 attachments, 7 MB total.

Other `emails` methods: `get(id)`, `list(limit=..., offset=...)`.

## Send Voice

Text-to-speech, falling back to SMS if the call isn't answered:

```python
zend.voice.send(
    recipients=["+233201234567"],
    text="Your order has shipped.",
    voice="female",
    retry=True,
    callback_url="https://your-app.com/webhooks/voice",
    fallback={
        "sms": True,
        "sms_text": "Your order has shipped.",
        "sender_id": "MyBrand",
    },
)
```

To play a local audio file, upload it first and pass the returned URL:

```python
with open("message.mp3", "rb") as f:
    voice_file = zend.voice.upload(f, "message.mp3").unwrap()

zend.voice.send(recipients=["+233201234567"], voice_url=voice_file.url)
```

Other `voice` methods: `get(batch_id)`, `list(limit=..., offset=...)`.

## Templates

Templates are read-only from this SDK:

```python
templates = zend.templates.list(
    category="transactional",
    status="active",
    limit=20,
    offset=0,
).unwrap()
print(f"You have {templates.total} templates")

template = zend.templates.get("welcome").unwrap()
print(template.name)
```

## Errors

API and network failures are returned, not raised. Check `error`, or call `unwrap()` to get the data or raise the error:

```python
sms = zend.messages.send(to="+233201234567", body="Hello!")

if sms.error is not None:
    print(sms.error.name, sms.error.status_code, sms.error)
else:
    print(sms.data.id)
```

Every error is a `ZendError` with:

- `name`: e.g. `"api_error"`, `"timeout"`, `"application_error"`
- `status_code`: the HTTP status, or `None` when no response arrived
- `code`: the provider error code, when available

Catch specific failures with its subclasses: `BadRequestError`, `AuthenticationError`, `PermissionDeniedError`, `NotFoundError`, `RateLimitError`, `ServerError`, `ZendTimeoutError`, `TransportError` (no response received), and `ResponseValidationError` (a success response that couldn't be read).

A timeout or transport failure doesn't tell you whether Zend accepted the message, so check with `get(id)` or your webhooks before retrying a send.

Invalid arguments are programming errors and raise Pydantic's `ValidationError` right away.

## Full example

See [`examples/quickstart.py`](./examples/quickstart.py) for a complete walkthrough.

## Credits

Originally built by [@kcnewman](https://github.com/kcnewman).

## License

MIT
