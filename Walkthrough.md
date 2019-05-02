### `step-00`

Just README and licenses.

### `step-01`

```
cargo init --bin --edition 2018 --name summer
```

### `step-02`

 - Add `hex` and `sha2` dependencies.

Generate random files:

```
seq 0 10 | parallel -j $(nproc) 'openssl rand -out tests/$(printf "%02d" {}).bin $((512 * 1024**2))'
```