Pack your agent binary with

- ELF runtime encryptor
- ELF infector

## ELF runtime encryptor

```bash
cp /path/to/agent ./agent
# now change passphrase in ./internal/utils/aes.go
./build.sh # generates ./cryptor.exe
./cryptor.exe -input agent
# your agent is packed as agent.packed.exe
```

This cryptor encrypts `agent` binary with AES, and embed it inside `stub`

Running `agent.packed.exe` decrypts `agent` and writes it into a memory location, `exec` it from memory, the parent process then exits

## ELF infector

TODO

## upx

If you think the generated binary is too fat, use `upx -9` to compress it (after packing)

## thanks

based on [guitmz](https://github.com/guitmz)'s [great work](https://github.com/guitmz/ezuri)