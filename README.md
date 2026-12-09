# WireMock for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[WireMock](https://github.com/wiremock/wiremock)
— an HTTP API mock server for testing and
development — for TerraMaster NAS devices running
TOS 7.0+.

Single container; mock definitions (`mappings/` and
`__files/`) stay in the app folder, no external
database. Packaged from the official Docker Hub
image, `wiremock/wiremock:3.13.2` (amd64 + arm64).

## License

WireMock is released under the **Apache-2.0**
license; see `upstream-LICENSE.txt`.

## First run

WARNING: there is no authentication — anyone who can
reach it can read, create, change and reset mock
definitions via the admin API — and it serves plain
HTTP, so use it only on a trusted LAN and never
expose it to the internet. Stubs persist after
restart only when saved or as files in `mappings`.
The first download is about 127 MB.

## Package contents

The submitted package
(`wiremock-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`,
`wiremock-fe2131art.lang` and
`wiremock-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
