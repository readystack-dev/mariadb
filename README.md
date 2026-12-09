[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fmariadb-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/mariadb) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/mariadb)](https://hub.docker.com/r/readystack/mariadb)

# MariaDB: ReadyStack build kit

The offline build kit for the Docker image `readystack/mariadb:12.3.4-CE-ubuntu24.04-r5`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [12.3.4-CE-ubuntu24.04-r5](https://github.com/readystack-dev/mariadb/releases/tag/12.3.4-CE-ubuntu24.04-r5)
- Image: [`docker.io/readystack/mariadb:12.3.4-CE-ubuntu24.04-r5`](https://hub.docker.com/r/readystack/mariadb/tags), manifest digest `sha256:dc509624b3d8db46d027fdde28b2a5030d7e9fc25d0c116df853a599733d9794`
- Product page: https://readystack.dev/products/mariadb
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=mariadb

## The image

Single container. MariaDB Server 12.3.4 (12.3 LTS) compiled from the upstream source tag with CMake and installed in /usr/local/mariadb. The image is the whole database server: there is no external database and no sidecar, and Galera clustering is not compiled in. mariadbd runs in the foreground as the non-root mysql user. On the first start, when the data directory has no mysql subdirectory the entrypoint creates the data directory in /var/lib/mysql and sets the root password before the server opens a network port.

## Who uses MariaDB and why

Developers and database administrators who need a relational SQL database for websites and business applications.

MariaDB Server is an open-source relational database with an SQL interface, pluggable storage engines, replication and clustering, and JSON, GIS and vector search features.

A typical use: A web application keeps its customers, orders and content in MariaDB. A replica on a second server receives every change, so reports can run there without slowing the main database, and a current copy of the data is ready if the primary server fails.

From the upstream project's own description: https://github.com/MariaDB/server, https://mariadb.org/about/.

MariaDB is distributed under its upstream licence (GPL-2.0-only AND LGPL-2.1-or-later); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [12.3.4-CE-ubuntu24.04-r5 release](https://github.com/readystack-dev/mariadb/releases/tag/12.3.4-CE-ubuntu24.04-r5): `ReadyStack-mariadb-12.3.4-CE-ubuntu24.04-r5.tar.gz` (653.9 MB), SHA-256 `8d12efc4f80fb2b36302d3b75fff9193d524f19b2ea60f8ce8ffe56e81c4a613`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-mariadb-12.3.4-CE-ubuntu24.04-r5.rebuild.json.sigstore ReadyStack-mariadb-12.3.4-CE-ubuntu24.04-r5.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-mariadb-12.3.4-CE-ubuntu24.04-r5.tar.gz
cd 12.3.4-CE-ubuntu24.04-r5
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-mariadb-12.3.4-CE-ubuntu24.04-r5.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/mariadb/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
