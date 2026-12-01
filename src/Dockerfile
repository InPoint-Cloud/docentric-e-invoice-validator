# syntax=docker/dockerfile:1

ARG MUSTANG_COMMIT=0abf1abf24934d327ffa0366f4ec334a0a84883b

# Build Mustang, including its tests.
FROM --platform=$BUILDPLATFORM maven:latest AS mustang-build
ARG MUSTANG_COMMIT

RUN apt-get update \
    && apt-get install -y --no-install-recommends git ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /mustang
RUN git init \
    && git remote add origin https://github.com/ZUGFeRD/mustangproject.git \
    && git fetch --depth 1 origin "${MUSTANG_COMMIT}" \
    && git checkout --detach FETCH_HEAD \
    && test "$(git rev-parse HEAD)" = "${MUSTANG_COMMIT}"

# Build Docmetric's web UI
# Stage 1: Build the React SPA
FROM --platform=$BUILDPLATFORM node:lts-alpine AS spa-build
WORKDIR /src/WebUI

# Copy package files and install dependencies
COPY WebUI/package*.json ./
RUN npm ci && \
    npm cache clean --force

# Copy the rest of the SPA source code
COPY WebUI/ ./

# Build the SPA for production
RUN npm run build

# Stage 2: Build the .NET application - use latest Noble variant - Better security
# Build on the target platform so publish output matches the runtime image architecture
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS dotnet-build
WORKDIR /src

# Copy Directory.Build.props file
COPY Directory.Build.props Server/

# Copy project file and restore dependencies
COPY Server/RestServer.csproj Server/

# Pass IsDockerBuild=true so the .esproj reference is skipped
RUN dotnet restore Server/RestServer.csproj \
    /p:IsDockerBuild=true

# Copy the rest of the application source code
COPY Server/ Server/

# Copy the built SPA from the previous stage to wwwroot
COPY --from=spa-build /src/WebUI/dist /src/Server/wwwroot

# Build and publish the application (skip SPA build targets, mark Docker build)
WORKDIR /src/Server
RUN dotnet publish RestServer.csproj \
      -c Release \
      -o /app/publish \
      --no-restore \
      /p:UseAppHost=false \
      /p:RunSpaInDebug=false \
      /p:BuildProjectReferences=false \
      /p:IsDockerBuild=true
    && rm -f /app/publish/Mustang-CLI-*.jar

# Stage 3: Runtime image with Java and .NET
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
ARG MUSTANG_COMMIT

LABEL org.opencontainers.image.title="Docentric e-Invoice Validator" \
      org.opencontainers.image.mustang-revision="${MUSTANG_COMMIT}"

# First install security updates, then OpenJDK 17 (required for Mustang CLI) and curl (for health check)
RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends \
        openjdk-25-jre-headless curl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
    && groupadd --gid=1001 zugferdappuser \
    && useradd --uid=1001 --gid 1001 \
        --no-create-home --home-dir=/app \
        --shell= /user/sbin/nologin zugferdappuser

# Create app directory
WORKDIR /app

# Copy published application from build stage
COPY --from=dotnet-build --chown=1001:1001 /app/publish/ ./
COPY --from=mustang-build --chown=1001:1001 \
      /out/Mustang-CLI-custom.jar ./

# Create logs directory with appropriate permissions
RUN mkdir -p /app/logs \
    && chown 1001:1001 /app/logs \
    && chmod 750 /app/logs

# Set environment variables
ENV ASPNETCORE_ENVIRONMENT=Docker \
    ASPNETCORE_URLS=http://+:8080 \
    ASPNETCORE_HTTP_PORTS=8080

# Switch to non-root user
USER 1001:1001

# Expose HTTP
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
    CMD curl --fail --silent --max-time 4 \
        http://localhost:8080/api/health || exit 1

# Run the application
ENTRYPOINT ["dotnet", "Docentric.EInvoice.Validator.RestServer.dll"]
