# Data on the Server

What a CreditAPI server stores, field by field, and who can read it. This page
follows the code as of December 2026. [SECURITY.md](SECURITY.md) explains how it
is protected.

There is no database. Everything is in `DATA_DIR`, and nothing is encrypted end
to end.

## Fields

| File | Fields | Protection |
| --- | --- | --- |
| `keys.json` | Key | SHA-256 hash, and a hint with its first and last characters |
| `keys.json` | Name, id, created, last used, disabled | Readable |
| `keys.json` | Number of requests, input and output tokens | Readable |
| `subscriptions.json` | Id, name, provider, allowed keys, disabled, created | Readable |
| `subscriptions/<id>/credential` | Claude token or Cursor API key | Readable, file mode `0600` |
| `subscriptions/<id>/home` | Sign-in and files of the CLI | Readable. The CLI decides what it writes there |
| `session-secret` | Secret that signs administrator sessions | Readable, file mode `0600` |

`ADMIN_PASSWORD` comes from the environment and is not stored. Administrator
sessions are not stored either.

## Prompts, Pictures and Replies

| Provider | On the server |
| --- | --- |
| Claude | In memory while the request runs. The CLI gets them through its input and saves no session |
| Cursor | Pictures, and conversations above 96 KiB, are files in a temporary folder while the request runs. The folder is deleted afterwards. Shorter conversations are an argument of the CLI process |

A crash or a killed server can leave a temporary folder behind. The temporary
folder is outside `DATA_DIR`, in the container's own file system.

The log has the method, path, status, duration, key name, subscription, model
and token counts of a request. It never has prompts or replies.

## Where End-to-End Encryption Does Not Apply

| Case | Why |
| --- | --- |
| Prompts and replies | The CLI on the server sends them to Anthropic or Cursor, so the server and the provider read them |
| Saved credentials | The server signs in with them when nobody is there |
| Usage of a key | The server counts it |

Whoever has `DATA_DIR` can use the subscriptions. Encrypt the disk, and protect
a backup like a password.

## Differences From the Design

Found while writing this page and not changed.

1. The table in [SECURITY.md](SECURITY.md#what-is-protected) says that prompts
   and photos are in memory only and not written to disk. For Cursor, pictures
   and long conversations are on disk until the request ends. The section about
   Cursor on the same page says so for pictures, and not for conversations.
