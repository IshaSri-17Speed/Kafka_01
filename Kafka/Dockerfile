# Stage 1: download the OpenTelemetry Java agent
FROM eclipse-temurin:17-jre AS otel

ARG OTEL_AGENT_VERSION=2.8.0
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL -o /opentelemetry-javaagent.jar \
  https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/download/v${OTEL_AGENT_VERSION}/opentelemetry-javaagent.jar

# Stage 2: Kafka broker image
FROM confluentinc/cp-kafka:7.5.1

USER root
RUN mkdir -p /otel
COPY --from=otel /opentelemetry-javaagent.jar /otel/opentelemetry-javaagent.jar
USER appuser
