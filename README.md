# HydraFS

[GitHub Repository](https://github.com/Goyam02/HydraFS)

**A fault-tolerant, chunked distributed file system in C — cut two heads off and it still lives.**

![Language](https://img.shields.io/badge/language-C-blue)
![Platform](https://img.shields.io/badge/platform-Linux%2FUnix-lightgrey)
![Status](https://img.shields.io/badge/status-active--development-yellow)

---

## Overview

HydraFS is a distributed file system built from scratch in C. Files written to the system are split into chunks, distributed across a cluster of storage nodes, and replicated such that **any 2 of 4 servers being online is enough to fully reconstruct any file**. It implements its own binary wire protocol over raw TCP sockets, per-user authentication, and a simple interactive client — no external storage libraries, no frameworks, just sockets, forks, and hand-rolled serialization.

This project was built to explore the core mechanics behind real-world parallel/distributed file systems: chunking, placement, replication, and graceful degradation under node failure.

## Architecture

```
                         ┌──────────────┐
                         │  dfc (CLI)   │
                         │   Client     │
                         └──────┬───────┘
                                │
                   TCP · GET / PUT / LIST / MKDIR
                                │
        ┌───────────┬──────────┼──────────┬───────────┐
        │           │          │          │           │
        ▼           ▼          ▼          ▼           ▼
   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
   │  DFS1   │ │  DFS2   │ │  DFS3   │ │  DFS4   │
   │ :10001  │ │ :10002  │ │ :10003  │ │ :10004  │
   └─────────┘ └─────────┘ └─────────┘ └─────────┘

   Each file → split into 4 chunks → each chunk written to 2 of the
   4 servers (per the replication matrix) → any 2 live servers hold
   a full set between them.
```

Every server runs as an independent `dfs` process with its own namespace on disk (`<DFS_Root>/<Username>/<Path>/`). The client (`dfc`) is the only component that knows how to split, place, and reassemble files — servers are deliberately simple, dumb storage nodes.

## Key Features

- **Chunked storage** — every file is split into 4 pieces before being written to the cluster
- **Hash-based placement** — chunk-to-server mapping is derived from an MD5 hash of the file, so placement is deterministic and repeatable
- **Built-in replication** — a static replication matrix guarantees every chunk lives on 2 of the 4 servers, so the system tolerates up to 2 simultaneous node failures
- **Automatic failover on read** — `GET` requests transparently fall back to a chunk's replica if the primary holder is unreachable
- **Per-user authentication** — each server maintains its own username/password database and isolates each user's files into a private namespace
- **Concurrent client handling** — servers fork a new process per connection, so multiple clients can read/write in parallel
- **Custom wire protocol** — a hand-rolled binary framing protocol handles length-prefixed transfers and struct serialization over raw sockets, with no external RPC library

## How It Works

**Chunking & placement.** `split_file_to_pieces()` (`headers/dfcutils.c`) breaks each file into 4 chunks. `get_md5_sum_hash_mod()` (`headers/utils.c`) hashes the file and reduces it mod 4 to pick a starting placement, and the static `file_pieces_mapping` matrix (`headers/dfcutils.c`) maps each chunk to exactly 2 of the 4 servers — arranged so that any 2 online servers between them hold a complete copy of every chunk.

**Wire protocol.** `headers/netutils.c` implements the transport layer: `send_int_value_socket()` / `recv_int_value_socket()` move length-prefixed integers in network byte order, and `write_split_to_socket_as_stream()` / `write_split_from_socket_as_stream()` stream chunk payloads by sending a small header (chunk ID + length) followed by the raw bytes. Struct encoders like `encode_server_chunks_info_struct_to_buffer()` serialize metadata (e.g. for `LIST`) into the same byte-stream format.

**Authentication.** On each connection, `dfs_command_accept()` (`headers/dfsutils.c`) decodes the client's credentials and checks them against the server's local user table, loaded at startup by `read_dfs_conf()`.

**Concurrency.** `dfs.c`'s main loop forks a new child process per accepted connection, so one slow or misbehaving client can't block others.

**Fault tolerance in practice.** `fetch_remote_splits()` (`headers/dfcutils.c`) walks the list of servers holding a copy of each requested chunk and falls back to the replica the moment a primary is unreachable — so a `GET` succeeds as long as at least one holder of every chunk is still online.

**Chunk obfuscation.** `encrypt_decrypt_file_split()` (`headers/utils.c`) XORs each chunk's bytes with the user's password before it's written to disk. This is a lightweight obfuscation layer, not real encryption — see [Limitations](#design-tradeoffs--limitations).

## Getting Started

### Prerequisites

- GCC and `make`
- A POSIX-compliant OS (Linux/macOS)

### Build

```bash
git clone https://github.com/Goyam02/HydraFS
cd HydraFS
make dfs   # builds the server binary -> bin/dfs
make dfc   # builds the client binary -> bin/dfc
```

### Configure

Edit `conf/dfs.conf` to add the users allowed to authenticate against each server (space-separated `username password` pairs).

Edit `conf/dfc.conf` to list the active servers and the client's own credentials:

```
Server DFS1 127.0.0.1:10001
Server DFS2 127.0.0.1:10002
Server DFS3 127.0.0.1:10003
Server DFS4 127.0.0.1:10004
Username myuser
Password mypassword
```

### Run

Start all four servers at once:

```bash
make start   # launches DFS1-DFS4 on ports 10001-10004, logs to logs/
make run     # tails the logs directory
```

Or start a single server manually:

```bash
bin/dfs /DFS1 10001
```

Launch the client:

```bash
make client
# or manually:
bin/dfc conf/dfc.conf
```

### Reset / teardown

```bash
make kill    # stops all running server instances
make clear   # wipes stored file chunks from every server
make clean   # removes build artifacts
```

## Usage

Once connected, the client drops into an interactive prompt:

```
>>> PUT ./localfile.txt /notes/file.txt
>>> GET /notes/file.txt ./restored.txt
>>> LIST /notes
>>> MKDIR /notes/archive
```

| Command | Syntax | Description |
|---|---|---|
| `PUT` | `PUT <local-path> <remote-path>` | Splits, replicates, and uploads a local file |
| `GET` | `GET <local-path> <remote-path>` | Reconstructs and downloads a remote file |
| `LIST` | `LIST <remote-folder>` | Lists files/folders; flags any file missing chunks as `INCOMPLETE` |
| `MKDIR` | `MKDIR <remote-folder>` | Creates a remote directory |

## Design Tradeoffs & Limitations

Being upfront about what this doesn't do, since that's as important as what it does:

- **Fixed 4-node topology.** The replication matrix is hardcoded for exactly 4 servers, not a general N-node cluster with configurable replication factor.
- **Process-per-connection concurrency.** Forking a new process per client is simple and correct but doesn't scale as well as a thread pool under high connection counts.
- **No consensus or leader election.** There's no coordination protocol between servers — the client is the only component that understands the full cluster topology, so there's no protection against certain partial-write failure modes if a server dies mid-write.
- **XOR "encryption" is not real security.** It obfuscates chunk contents on disk but is trivially reversible and shouldn't be relied on for confidentiality.
- **No automated test suite yet.** Correctness has been validated manually (including killing server processes mid-transfer), not via CI.

## What I'd Improve With More Time

Move from a fixed 4-server layout to a configurable N-node cluster with consistent hashing, replace the fork-per-connection model with a thread pool, and add an integration test suite that automatically kills nodes mid-transfer to continuously verify the "any 2 of 4" resilience guarantee instead of relying on manual testing.

## License

MIT — see [LICENSE](LICENSE).
