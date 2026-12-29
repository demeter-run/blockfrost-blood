# blockfrost-blood

A small client for Blockfrost-compatible Cardano APIs, written in
[Blood](https://github.com/anomalyco/blood).

```rust
provide { http.Client.Host, blockfrost.WithDemeterKey(key, .Preprod) } {
    let cardano = blockfrost.demeter()
    let tip = cardano.latest_block()?
    std.sys.Stdio.write_out("block ${tip.height ?? 0}: ${tip.tx_count} txs\n")?
}
```

> [!WARNING]
> This is a prototype. Blood is pre-alpha and changes with every release, and its TLS is
> unaudited. Use it on a testnet, with a key you can throw away.

## Run the example

You need Blood 0.0.26 ([install it](https://github.com/anomalyco/blood#get-started)) and the key of
a preprod Blockfrost port, free from [Demeter](https://demeter.run).

```sh
git clone https://github.com/demeter-run/blockfrost-blood
cd blockfrost-blood
export DEMETER_API_KEY=...   # the key from the port's page
blood run example.main
```

It prints the latest block and its epoch:

```text
block 5588147: 13 txs
epoch 334: 10788 blocks, 22095 txs
```

Pass an address to see what it holds: `blood run example.main -- addr_test1...`

## Endpoints

| Call | Path |
|---|---|
| `latest_block()` | `/blocks/latest` |
| `block(id)` | `/blocks/{hash or number}` |
| `latest_epoch()` | `/epochs/latest` |
| `epoch(number)` | `/epochs/{number}` |
| `tx(hash)` | `/txs/{hash}` |
| `address(address)` | `/addresses/{address}` |
| `utxos(address)` | `/addresses/{address}/utxos`, the first 100 |

There is no code behind each call. [`lib.blood`](lib.blood) declares the endpoints and
`@derive(http.Api)` generates the client, so adding one takes two lines and a struct for the
answer:

```rust
@http.get(path: "/epochs/{number}")
fn epoch(number: u64) -> Epoch
```

The structs in [`types.blood`](types.blood) carry the fields most programs need, not all of them.

## Use it in your project

Blood makes you grant each package the access it needs. Put this in your `package.blood`, then run
`blood pkg lock`:

```rust
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep {
            name: "blockfrost"
            source: .Git { url: "https://github.com/demeter-run/blockfrost-blood.git", tag: "v0.2.0" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

## Other providers

`WithDemeterKey` is a shortcut for our own API, not a requirement. For any other
Blockfrost-compatible API, use `WithKey`, which sends the key in the `project_id` header, and give
the client its URL:

```rust
provide { http.Client.Host, blockfrost.WithKey(key) } {
    let cardano = blockfrost.Api.Http.Client { base: "https://example.com/api/v0" }
}
```

## Tests

`blood test` runs offline, against canned answers.

## Not affiliated

This is an experiment by [Demeter](https://demeter.run). It is not an official Blockfrost SDK, and
neither Blockfrost nor Anomaly, who make Blood, had a part in it. Demeter's API is described in its
[Blockfrost docs](https://demeter.run/docs/blockfrost).

## License

[Apache-2.0](LICENSE)
