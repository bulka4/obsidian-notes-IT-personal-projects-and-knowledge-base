Tags: [[__Backend_Engineering]]
#BackendEngineering 

# Introduction
Context propagation transfers trace context between parts of an application so that spans created by different components can be connected to the same trace.

Without propagation, a frontend span and a backend span may both exist but appear as unrelated traces.
# HTTP propagation
OpenTelemetry commonly uses the W3C Trace Context format. The caller injects headers such as `traceparent` (and, when applicable, `tracestate`) into an outgoing HTTP request.

The receiving service extracts the headers and uses the extracted context as the parent of its server span.

Conceptually:
```text
Browser
  creates client span
  injects traceparent
       |
       | HTTP request + traceparent
       v
Spring Boot
  extracts traceparent
  creates server span with same Trace ID
```

Each service creates its own span ID. It does not simply copy the caller's span ID as its own.
# Automatic versus manual propagation
Most supported instrumentation libraries inject and extract context automatically. Manual propagation is needed only for unsupported transports, custom protocols, or unusual execution boundaries.

Do not generate a random trace ID independently in the frontend and backend for every request. That produces separate traces rather than one connected trace.
# Browser-to-API requirements
For a browser application calling a different origin:
- The browser instrumentation must inject trace headers into the API request.
- The backend or gateway must accept those headers.
- CORS must allow the browser to send `traceparent` and, if used, `tracestate`.
- The backend tracing implementation must extract the incoming context.
- Both sides must export spans to a compatible tracing backend or collector.

CORS is a browser security mechanism; it does not itself propagate traces.

A cross-origin preflight may be triggered when custom trace headers are added. Configure the API's CORS allowed headers accordingly.
# Other execution boundaries
Context can also be propagated through message headers, task metadata, or other transport-specific mechanisms. For asynchronous work, preserve the causal context when scheduling or publishing the work, then extract it in the consumer.
# Further reading
- [OpenTelemetry: Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
