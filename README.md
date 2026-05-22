# lash

Argv parser for Lake — declarative schema, exhaustive matching,
predictable exit codes.  Phase 1 ships flag / option / positional
parsing; subcommands land in Phase 2.

## Install

Add to `lake.house`:

```
dep "lash" "0.1.0"
```

Then `house build` resolves it through the registry and exposes
the `lash` module to your project.

## Use

```lake
+lash.{ parser flag opt positional parse get_flag get_opt get_positional }
+std.io.{ println eprintln_buf }
@rt(rt_exit)

main is {
  _ -> {
    let p = parser(0)
    let p = flag(p "verbose" "v")
    let p = opt(p "name"    "n")
    let p = positional(p "input")
    let r = parse(p)
    when r.0 {
      :ok  -> {
        pin println("ok")
        rt_exit(0)
      }
      :err -> {
        pin eprintln_buf(r.1)
        rt_exit(2)
      }
    }
  }
}
```

Run:
```
$ ./build/main --verbose --name=foo bar    # ok      (exit 0)
$ ./build/main                              # ok      (exit 0)
$ ./build/main --bogus                      # err 2
```

## API

| Builder | Purpose |
|---------|---------|
| `parser(_)` | Fresh schema buf (4 KB; 32 flags + 32 opts + 16 positionals). |
| `flag(p long short)` | Boolean flag — `--<long>` or `-<short>`. |
| `opt(p long short)`  | Option with value — `--<long>=<val>`, `--<long> <val>`, `-<short> <val>`. |
| `positional(p name)` | Anonymous positional; bound by definition order. |

| Accessor | Returns |
|----------|---------|
| `parse(p)`               | `{atom buf}` — `{:ok p}` or `{:err msg}`. |
| `get_flag(p name)`       | `i64` — `1` if set, `0` otherwise. |
| `get_opt(p name)`        | `{atom buf}` — `{:some val}` or `{:none _}`. |
| `get_positional(p idx)`  | `{atom buf}` — same shape as `get_opt`. |

## Constraints

- Short names must be exactly 1 ASCII byte (`""` is undefined; the
  byte is taken from offset 0 of the str literal).
- Schema sizes are static: 32 flags, 32 opts, 16 positionals.
  Overflow silently drops the extra entry.
- `--` is not yet a special terminator (Phase 2).

## Source

Single-file: [`lash.lake`](lash.lake).  Smoke fixture at
[`examples/smoke/`](examples/smoke).

## License

MIT.
