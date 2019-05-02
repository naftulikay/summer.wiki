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
openssl rand -out tests/00.bin $((512 * 1024**2))
```