# httpie-blood

A command line HTTP client written in [Blood](https://github.com/anomalyco/blood), modelled on [HTTPie](https://github.com/httpie/cli). It takes the same request syntax and prints the same output for the features below, but starts in milliseconds and needs no Python.

**Blood is pre-alpha** (this was built with 0.0.23), so expect rough edges and breaking changes. **Blood's TLS library has not been audited.** Do not rely on `https` here for passwords, tokens or anything else that matters; use HTTPie or curl for those.

## Build

```
blood pkg fetch
blood test
blood build --release -o httpie-blood
```

## Use

```
httpie-blood example.org                              # GET
httpie-blood :3000/items name=pen price:=2.5          # POST {"name": "pen", "price": 2.5} to localhost:3000
httpie-blood PUT :3000/items/1 X-Trace:abc q==blue    # header and URL parameter
httpie-blood :3000/x 'user[tags][]=a' 'user[id]:=7'   # nested JSON
httpie-blood -f :3000/login name=me photo@me.png      # form; multipart when there is a file
httpie-blood :3000/import @data.json                  # file as the body; standard input works too
httpie-blood -v --follow --check-status :3000/old     # show both sides, follow redirects, exit 3/4/5 on errors
httpie-blood -A bearer -a TOKEN :3000/me              # or -a user:password; -a user asks for the password
httpie-blood --offline :3000/x a=1                    # print the request, send nothing
```

`httpie-blood --help` lists every option. In scripts, add `--ignore-stdin` (`-I`): as with HTTPie, input that is not a terminal is read as the body.

Exit codes: 0 success, 1 error, 2 timeout, 6 too many redirects; with `--check-status`, 3, 4 and 5 for 3xx, 4xx and 5xx.

## Missing

- Sessions, `--download`, `--output`, `--stream`, `--compress`, `--chunked`, config file, plugins
- Digest authentication, `.netrc`, proxies (proxy environment variables are ignored), client certificates
- `--verify=no`: certificates are always checked. `--verify=FILE` trusts the certificates in a PEM file. Only TLS 1.3 is spoken.
- HTTP/2, and connection reuse between redirects
- Styles other than `auto`, colours for HTML, XML, CSS and JavaScript, and marking of errors in invalid JSON
- Guessing the character set of text that is neither UTF-8 nor marked as Latin-1

## Different from HTTPie 3.2.4

- `a:='{"x":[1]}' a[x][]:=2` gives `{"a": {"x": [1, 2]}}`; HTTPie drops the second item.
- `:=` fields are sent in multipart forms; HTTPie leaves them out when there is also a file.
- `-qq` also silences the `--check-status` warning when output is redirected.
- A `Transfer-Encoding` header is refused, because the body is always sent with its length.
- A `Host` header you set is not sent on to a different server after a redirect.
- JSON nested more than 900 levels deep is not formatted, and array indexes stop at 100000.
- Network error messages are shorter.

## Tested

`blood test` runs 36 tests, some over a loopback socket. httpie-blood and HTTPie 3.2.4 were also run on the same 154 command lines against a local server: 146 gave the same output, messages and exit code, after allowing for the program name, the measured time a prefix on one message and a documentation link. In four error cases only the exit code, the output and the presence of a message were compared. Five of the others differ only in the wording or silence of a message or the colouring of invalid JSON, two are the first two differences above, and one is a connection error with a shorter text. 400 random JSON values were formatted exactly as Python does. `https` was tried only against a local server with a test certificate.

## Measured

Medians of 3 to 7 runs on an Apple silicon Mac against a server on the same machine. The machine was busy, so the times are approximate.

| | HTTPie 3.2.4 | httpie-blood |
|---|---|---|
| `--version` | 0.33 s, 52 MB | 0.007 s, 2.4 MB |
| `--offline`, small JSON body | 0.69 s, 51 MB | 0.007 s, 2.8 MB |
| Small GET, formatted and coloured | 0.36 s, 52 MB | 0.008 s, 3.1 MB |
| 4 MB JSON, unformatted | 0.71 s, 53 MB | 0.01 s, 3.0 MB |
| 4 MB JSON, formatted and coloured | 7.6 s, 177 MB | 0.16 s, 97 MB |

Memory is the peak. The program is one 2.1 MB file; HTTPie's virtual environment took 26 MB, without Python itself.

## Credit and licence

Part of the Mac on Blood project. The behaviour, option names and output format follow HTTPie by Jakub Roztocil and contributors, whose BSD 3-Clause licence is in [LICENSE](LICENSE) and also covers this program. This is an independent project, not made or endorsed by HTTPie.
