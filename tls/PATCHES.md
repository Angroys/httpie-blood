# Changes to Blood's TLS package

The files in this folder are the `tls` package of [Blood](https://github.com/anomalyco/blood), commit `f3fc22c`, without its tests. Its MIT licence is in [LICENSE](LICENSE). The namespace is `httpie.tls` instead of `tls`. Everything else that differs is listed here and marked `httpie-blood` in the source.

**Neither the package nor these changes have had a security audit.**

## Added files

- `old.blood`: a TLS 1.2 client, for servers without TLS 1.3. ECDHE key exchange with X25519 or P-256, AES-GCM or ChaCha20-Poly1305, extended master secret. No RSA key exchange, CBC, RC4, 3DES, compression, resumption or renegotiation. It uses the package's own ciphers, signatures and certificate checks.
- `old_tests.blood`: its tests, with sessions recorded from OpenSSL.
- `identity.blood`: reads client certificates and signs with them; reads the key of a certificate that is not being checked (`--verify=no`).

## Changed files

- `types.blood`: `ClientConfig` has `insecure` (off unless `--verify=no` is given) and `identity`. New errors `SelfSigned`, `SelfSignedRoot` and `Old`.
- `handshake.blood`, `handshake/client.blood`: carry these settings, and send the client certificate if the server asks for one.
- `handshake/wire.blood`: remembers which signatures the server accepts from a client certificate; skips the chain, name and date checks if `insecure` is set, but still checks the handshake signature; tells self-signed certificates from other unknown issuers.
- `x509/verify.blood`: reports an unknown issuer before a wrong name, and that before a wrong date, as OpenSSL does. All checks still have to pass.

## Checks that are looser than in the package

Both follow OpenSSL, which HTTPie uses. The extensions themselves are still checked.

- `x509.blood`: a critical subjectAltName next to a subject is accepted.
- `x509/verify.blood`: a critical extKeyUsage is accepted. It must still allow server authentication.
