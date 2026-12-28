# LogQuill next to OpenTelemetry and Langfuse

LogQuill is the logging library inside your process. It is not a trace backend or a hosted dashboard,
and it does not replace one.

| Job | LogQuill | OpenTelemetry / Langfuse |
|---|---|---|
| Redact and apply the content policy before anything leaves the process | yes | |
| Tamper-evident hash-chained logs, checked with `logquill verify` | yes | |
| Read one run's tree locally with `logquill trace`, with no service running | yes | |
| Collect traces from many services, search and chart them over time | | yes |
| Prompt management and evaluations | | Langfuse |

To use both, add `OTLPTransport` next to your file or console transport. It exports spans, tool calls and
LLM calls over OTLP/HTTP, so any backend with an OTLP endpoint can receive them, including an
OpenTelemetry Collector. Langfuse documents an OTLP endpoint; LogQuill's tests do not cover it.

```python
from logquill import FileTransport, Logger, OTLPTransport

log = Logger("agent", transports=[FileTransport("agent.jsonl"), OTLPTransport()])
```

`OTLPTransport()` reads the standard `OTEL_EXPORTER_OTLP_*` environment variables; `endpoint=` and
`headers=` set them in code. Python needs the `logquill[otel]` extra.
