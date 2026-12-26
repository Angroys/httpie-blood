# httpie-blood: an HTTPie alternative in Blood for command-line HTTP requests

httpie-blood is an independent command-line HTTP client written in [Blood](https://github.com/anomalyco/blood) and modelled on [HTTPie](https://github.com/httpie/cli). It is for developers who want HTTPie's request syntax and formatted output without Python and with millisecond startup times. **Blood is pre-alpha** (built with 0.0.23), so expect rough edges and breaking changes, and this project is not made or endorsed by HTTPie. **Blood's TLS library has not been audited**, so do not rely on `https` here for passwords, tokens, or anything else that matters; use HTTPie or curl for those.

**Blood is pre-alpha** (this was built with 0.0.23), so expect rough edges and breaking changes. **Blood's TLS library has not been audited.** Do not rely on `https` here for passwords, tokens or anything else that matters; use HTTPie or curl for those.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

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

## Questions

### Can httpie-blood replace HTTPie for daily HTTP and HTTPS work?

No, httpie-blood is built with pre-alpha Blood 0.0.23, is not made or endorsed by HTTPie, and Blood's TLS library has not been audited, so use HTTPie or curl for HTTPS requests with passwords, tokens, or other sensitive data. It is also missing sessions, --download, --output, --stream, --compress, --chunked, config files, plugins, digest authentication, .netrc, proxies, client certificates, --verify=no, HTTP/2, connection reuse across redirects, non-auto styles, and non-JSON syntax colours. Only TLS 1.3 is spoken, and https was only tried against a local server with a test certificate.

### How fast is httpie-blood compared to HTTPie?

In measurements by this project on a busy Apple silicon Mac against a local server (medians of 3 to 7 runs), a small formatted and coloured GET took 0.008 s and 3.1 MB peak memory versus 0.36 s and 52 MB for HTTPie 3.2.4. Formatting and colouring a 4 MB JSON response took 0.16 s and 97 MB versus 7.6 s and 177 MB, and the compiled binary is one 2.1 MB file compared to 26 MB for HTTPie's virtual environment without Python.

### How closely does httpie-blood match HTTPie 3.2.4 syntax and output?

In tests by this project against a local server, 146 of 154 command lines matched HTTPie 3.2.4 in output, messages, and exit codes across supported features like JSON fields, nested JSON, forms, redirects, auth, --offline, and --check-status. Notable differences include sending := fields in multipart forms, refusing a Transfer-Encoding header, not forwarding a custom Host header across redirects, and shorter network error messages.
