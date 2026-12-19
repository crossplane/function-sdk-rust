FROM rust:1.100-trixie@sha256:a3425cc9e3be1e8aca3742fa9d3e149779c8c53f444da067f6747d5d0d6af882 AS build
WORKDIR /src
COPY . .
RUN cargo build --release -p example-function

FROM gcr.io/distroless/cc-debian13@sha256:d3060f1f46d2e4b2e11b5dfc1244df4402ec9f3e3cc2ecca5eae6bd1ee76890a AS image
COPY --from=build /src/target/release/example-function /usr/local/bin/function
EXPOSE 9443
USER nonroot:nonroot
ENTRYPOINT ["function"]
