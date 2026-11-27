# Apache Kvrocks for TOS 7

This package runs Apache Kvrocks 2.17.0 as a standalone key-value database backed by RocksDB. Install it through TOS App Center and start the `kvrocks` service.

1. Open a Docker Manager terminal for `kvrocks`.
2. Read the value of `requirepass` in `/var/lib/kvrocks/.tos-kvrocks.conf`. Keep this password private.
3. Connect through TCP port `19284` with a Redis-compatible client. With a recent `redis-cli`, the following command prompts for the generated password.

   ```sh
   redis-cli -h NAS-IP -p 19284 --askpass
   ```

Use the TCP endpoint on a trusted private network. Set up encrypted transport before exposing it across an untrusted network. The app data directory stores the configuration, password, and RocksDB database. Back up required state before upgrading or uninstalling.

[Privacy policy](PRIVACY.md) · [Apache Kvrocks guide](https://kvrocks.apache.org/docs/getting-started/) · [Upstream source and license](https://github.com/apache/kvrocks)
