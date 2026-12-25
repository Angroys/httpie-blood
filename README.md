# httpie-blood

An independent port of [HTTPie](https://github.com/httpie/cli) 3.2.4 to [Blood](https://github.com/anomalyco/blood). It is not made or endorsed by the HTTPie project. The aim is an exact copy: same options, output, files and exit codes. What is not there yet is listed under [Missing](#missing) and [Different](#different).

> **The TLS code has had no security audit.** `https` uses Blood's own TLS 1.3 package with changes, and a TLS 1.2 client written for this port; see [tls/PATCHES.md](tls/PATCHES.md). Certificates and host names are always checked unless you give `--verify=no`, but do not send passwords, tokens or anything else that matters through it. Use HTTPie or curl for those.
>
> **Blood is pre-alpha.** This was built with 0.0.23.

## Build

```
blood test
blood build --release -o httpie-blood
```

HTTPie installs three commands. The program behaves like each of them when it is called by that name, so link it:

```
ln -s httpie-blood http      # requests, http:// by default
ln -s httpie-blood https     # the same, https:// by default
ln -s httpie-blood httpie    # httpie cli export-args, httpie cli sessions upgrade, httpie cli check-updates
```

Called as `httpie-blood` it works like `http`.

## Use

```
http example.org                              # GET
http :3000/items name=pen price:=2.5          # POST {"name": "pen", "price": 2.5} to localhost:3000
http PUT :3000/items/1 X-Trace:abc q==blue    # header and URL parameter
http :3000/x 'user[tags][]=a' 'user[id]:=7'   # nested JSON
http -f :3000/login name=me photo@me.png      # form, multipart when there is a file
http --session=me -a user:pass :3000/me       # keep headers, cookies and credentials
http --download :3000/file.zip                # save to a file; --continue -o FILE resumes
http --offline :3000/x a=1                    # print the request, send nothing
```

`http --help` and `http --manual` describe every option. [HTTPie's documentation](https://httpie.io/docs/cli) applies.

## Missing

- **Plugins.** They are Python packages. The `httpie plugins` commands and `--auth-type` values of plugins are refused with a message.
- **TLS 1.0 and 1.1**, and for TLS 1.2 every cipher that is not ECDHE with AES-GCM or ChaCha20-Poly1305. OpenSSL's defaults allow a few more, so some old servers cannot be reached.
- Client keys encrypted with DES or 3DES.
- `https` addresses through a proxy that is itself reached over `https`.
- Colours for 429 of the 544 media types Pygments knows. JSON, HTML, XML, CSS, JavaScript and the other common ones are there; the rest is printed without colours.
- The character sets `euc_jis_2004`, `euc_jisx0213`, `hz`, `iso2022_*`, `shift_jis_2004` and `shift_jisx0213`.
- The update check in the background. `httpie cli check-updates` works.
- macOS's system proxy settings. The proxy environment variables and `--proxy` work.

## Different

- Trusted certificates come from the system, not from Python's `certifi`.
- The character set of text that does not name one is guessed with simpler rules. In 84 samples in 11 languages the result was the same 83 times.
- `--traceback` and `--debug` print the last line of a traceback only.
- In JSON objects that repeat a key with values that cannot be compared, HTTPie crashes; this program keeps their order.
- When output does not go to a terminal, events of a `text/event-stream` reply are written as they arrive; HTTPie holds them back until its buffer is full or the reply ends.
- `--manual` without an installed manual page breaks long lines differently. `--help` is identical.
- Python's own warnings, for example for `--ssl=tls1.2`, are not printed.

## Tested

`blood test` runs 63 tests, some over a loopback socket.

**HTTPie's own test suite** has 1028 tests. On HTTPie itself, without internet access, 997 pass and 3 fail. Its helpers were changed to run this program instead: 789 tests ran it and passed, and 88 failed. The failures:

- 84 cannot apply: they load Python plugins (31), compare Python objects (32), or replace or count Python functions (21).
- 2 fail because of the changed helpers. The same commands were compared by hand and gave the same result.
- 2 are real: TLS 1.0 and 1.1.

A further 123 tests passed without running this program, so they say nothing about it.

**Side by side with HTTPie** against local servers: the same output, messages, files and exit code for 154 of 154 commands (after evening out ports, dates and durations) and 174 of 175 longer scenarios; in the other, one expiry time fell into the next second. For 21 password prompts, interruptions and quiet errors on a terminal everything was the same.

**TLS**, always against local servers:

- 50 of 53 scenarios were the same as with HTTPie. The others: a client key that does not belong to its certificate is refused by both with a different message, a Python warning is missing, and a 3DES key is refused here.
- Refused with TLS 1.3 and 1.2: certificates that are expired, for another host, self-signed or from an unknown issuer, and replies cut off in the middle when their length is known. Also refused: a connection pushed down from 1.3 to 1.2 (even with `--verify=no`), TLS 1.1, and CBC, RSA and DHE key exchange ciphers.
- In recorded TLS 1.2 sessions one bit of every byte from the server was changed in turn, and each change was noticed. In live connections 160 bits changed before the last record were all noticed. Changes to the closing record that follows a complete reply go unnoticed.
- **As in HTTPie, a reply without a length that is cut off counts as complete**, without a message. With a length or in chunks it is an error.
- The tests of Blood's TLS package pass with the changes: 527 of 527, after adapting three expectations to the deliberate changes in [tls/PATCHES.md](tls/PATCHES.md).

## Measured

Medians of 2 or 3 runs on an Apple silicon Mac, against a server on the same machine. Other programs were running, so the times are approximate. Memory is the peak. The output was the same in every row.

| | HTTPie 3.2.4 | httpie-blood |
|---|---|---|
| `--version` | 0.11 s, 52 MB | under 0.01 s, 3 MB |
| `--offline`, small JSON body | 0.09 s, 51 MB | under 0.01 s, 3 MB |
| 1.5 KB JSON, coloured | 0.10 s, 53 MB | under 0.01 s, 4 MB |
| 200 KB JSON, coloured | 0.15 s, 61 MB | 0.02 s, 5 MB |
| 4.8 MB JSON, formatted | 1.4 s, 147 MB | 0.17 s, 31 MB |
| 4.8 MB JSON, coloured | 8.1 s, 204 MB | 0.28 s, 32 MB |
| 4.8 MB, not formatted | 0.60 s, 52 MB | 0.02 s, 4 MB |

## Credit and licence

The behaviour, texts and file formats are those of HTTPie, copyright Jakub Roztocil and contributors, under the BSD 3-Clause licence in [LICENSE](LICENSE), which also covers this program. Other sources are listed in [NOTICE](NOTICE).
