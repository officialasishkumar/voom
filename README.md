# Voom

Voom is a Go based, microservice style ride hailing backend with a Next.js web
client. It models the core pieces of a ride sharing platform: real time driver
location streaming, trip lifecycle orchestration, fare estimation, and payment
processing.

The repository is intentionally set up to run on a local Kubernetes cluster via
[Tilt](https://tilt.dev/) so the full topology (API gateway, services,
RabbitMQ, Jaeger) can be brought up with a single command.

## Architecture

```
              +---------+        WebSocket / REST
  Clients --> | Next.js | -----------------------+
              +---------+                         |
                                                  v
                                           +-------------+
                                           | api-gateway |
                                           +------+------+
                                                  |
                           +----------------------+----------------------+
                           | gRPC                                        | gRPC
                           v                                             v
                   +---------------+   RabbitMQ events     +----------------+
                   |  trip-service | <-------------------> | driver-service |
                   +-------+-------+                       +----------------+
                           |
                           | RabbitMQ events
                           v
                   +-----------------+
                   | payment-service | --> Stripe
                   +-----------------+
```

- `services/api-gateway`: Echo based HTTP / WebSocket edge. Fans requests out
  to trip and driver services over gRPC and streams updates back to clients.
- `services/trip-service`: Trip lifecycle, fare estimation, and OSRM based
  routing. Publishes and consumes RabbitMQ events.
- `services/driver-service`: Driver registration, geohash based proximity
  lookup, and trip assignment.
- `services/payment-service`: Stripe backed payment flow driven by trip events.
- `shared/`: Reusable contracts, messaging primitives (connection manager,
  queue consumer, publisher), OpenTelemetry tracing helpers, retry utilities,
  and generated protobuf stubs.
- `web/`: Next.js 15 frontend with Leaflet maps, Tailwind, and shadcn style UI
  components.

## Tech stack

- Go 1.24, Echo, gRPC / Protocol Buffers
- RabbitMQ for asynchronous messaging
- MongoDB (production manifests)
- Stripe for payments
- OpenTelemetry and Jaeger for distributed tracing
- Next.js 15, React, Tailwind, Leaflet
- Tilt and Kubernetes for local and production deployment

## Prerequisites

- [Docker](https://www.docker.com/products/docker-desktop/)
- [Go 1.24+](https://go.dev/dl/)
- [Tilt](https://tilt.dev/)
- A local Kubernetes cluster (Docker Desktop, Minikube, or kind)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- Node.js 20+ for the web client (see `web/.nvmrc`)

## Quick start

Clone and bring the full stack up on your local cluster:

```bash
git clone https://github.com/officialasishkumar/voom.git
cd voom
tilt up
```

Tilt watches source directories, rebuilds service images on change, and live
reloads pods. The web client is exposed via the Tilt UI; the API gateway is
port forwarded through the generated Kubernetes manifests.

To tear everything down:

```bash
tilt down
```

## Running pieces individually

Build all Go binaries:

```bash
go build ./...
```

Regenerate protobuf stubs (requires `protoc`, `protoc-gen-go`, and
`protoc-gen-go-grpc`):

```bash
make generate-proto
```

Run the web client standalone:

```bash
cd web
npm install
npm run dev
```

## Deployment

Production Kubernetes manifests live under `infra/production/k8s/`. A step by
step walkthrough of deploying to Google Kubernetes Engine (image build, push
to Artifact Registry, namespace setup, manifest apply order, and optional
managed TLS via Ingress) is available in the repository history; adapt the
commands to your own cloud provider and registry.

## Project layout

```
voom/
  docs/                architecture notes and diagrams
  infra/               Dockerfiles and Kubernetes manifests
  proto/               .proto source for trip and driver services
  services/            api-gateway, trip, driver, payment microservices
  shared/              shared Go packages (messaging, tracing, types, ...)
  tools/               repo tooling (service scaffolding, etc.)
  web/                 Next.js web client
  Makefile
  Tiltfile
  README.md
```

## License

Released under the [MIT License](LICENSE).
