# Investigating a Juice Shop product search with Wireshark

I searched for `apple` in OWASP Juice Shop and investigated whether someone reviewing the network traffic could recover the search term.

**Result:** The browser sent an empty query parameter (`q=`). The server returned Apple Juice (1000ml) alongside unrelated products. The captured exchange establishes what the server returned, but the typed search term comes from my lab notes.

[Read the packet analysis and sanitized HTTP excerpts](findings/01-product-search.md)

## Lab setup

I ran Juice Shop 20.5.0 in Podman on Kali Linux and used Firefox to access it at `http://127.0.0.1:3000`. I captured traffic on the loopback interface (`lo`).

## Reproduce the analysis

1. Start a Wireshark capture on `lo` before opening Juice Shop.
2. Load the homepage, search for `apple`, and stop the capture.
3. Apply `tcp.port == 3000` to inspect the TCP connections.
4. Narrow the results with `tcp.port == 3000 && http.request.uri contains "/rest/products/search"`.
5. Follow the HTTP stream and compare the value after `q=` with the product names in the matching JSON response.

## Comparison exercise

To see what an explicit search term looks like on the wire, start a separate capture and run this command in Kali.

```bash
curl 'http://127.0.0.1:3000/rest/products/search?q=apple'
```

Compare the request lines in the two captures. The command supplies the search term directly, so this exercise cannot establish what Firefox sent earlier.

## Evidence handling

The report includes selected HTTP fields. Raw captures stay local because they can contain cookies and session identifiers.
