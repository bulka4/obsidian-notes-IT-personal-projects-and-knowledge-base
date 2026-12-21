Tags: [[_Monitoring_applications_and_infrastructure]] [[_OpenTelemetry]]
#MonitoringAppsInfra #OpenTelemetry 

# Introduction

[OpenTelemetry](https://opentelemetry.io/) (OTel) is an open-source, vendor-neutral observability framework. It provides APIs, SDKs, instrumentation and data conventions for producing and exporting telemetry.

It is not itself a tracing UI or a storage backend.

## Main parts

- **API**: interfaces application code uses to create telemetry.
- **SDK**: implementation that records, processes, samples and exports telemetry.
- **Instrumentation**: code or agents that create telemetry for frameworks and libraries.
- **Propagators**: inject and extract context across boundaries.
- **Exporter**: sends telemetry to another system.
- **Collector**: optional service that receives, processes and forwards telemetry.
- **Backend**: stores and visualizes telemetry, for example a tracing platform.

## Typical architecture

```text
React browser SDK ───────────────┐
                                 v
                           OpenTelemetry
Spring Boot SDK ─────────> Collector
                                 |
                                 v
                        Trace storage / UI
```

The browser can export telemetry directly to an OTLP-compatible endpoint, or through a controlled gateway/collector. A collector is often useful for central processing, filtering, batching and routing.

## API versus SDK

Application code can call the OTel API to create spans. The SDK provides the implementation that records and exports them.

If no SDK/provider is configured, API calls may use a no-op implementation and produce no exported spans.

## Vendor neutrality

Applications can use OpenTelemetry instrumentation and export using OTLP. A compatible backend can then receive the data. This reduces coupling between application code and a specific observability vendor.

## OpenTelemetry and Spring Boot

Spring Boot uses Micrometer Observation and Micrometer Tracing abstractions. With the OpenTelemetry bridge and OTLP exporter configured, Spring Boot can export tracing data using OpenTelemetry.

Spring Boot's documentation recommends using Micrometer Observation or Tracing APIs in Spring applications rather than directly using the OTel API for ordinary application instrumentation.

## Browser maturity note

OpenTelemetry browser/client instrumentation has been documented as experimental and less mature than server-side instrumentation. Verify the status and compatibility of the browser SDK and instrumentation packages before selecting versions for a production application.

## Further reading

- [OpenTelemetry overview](https://opentelemetry.io/docs/what-is-opentelemetry/)
- [OpenTelemetry JavaScript](https://opentelemetry.io/docs/languages/js/)
- [Spring Boot observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
