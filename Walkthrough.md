### `step-00`

Just README and licenses.

### `step-01`

```
cargo init --bin --edition 2018 --name summer
```

### `step-02`

Simply iterate over the arguments.

### `step-03`

 - Add `hex` and `sha2` dependencies.

Generate random files:

```
seq 0 10 | parallel -j $(nproc) 'openssl rand -out tests/$(printf "%02d" {}).bin $((512 * 1024**2))'
```

Time `sha256sum` on them:

```
time sha256sum tests/*.bin
```

Build and time `summer` on them:

```
cargo build --release
target/release/summer tests/*.bin
```

### `step-04`

 - Add `rayon`
 - Refactor into parallel execution.

Build and time `summer` on them:

```
cargo build --release
target/release/summer tests/*.bin
```

Should be _n_ times faster.