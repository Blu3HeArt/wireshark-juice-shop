# Finding 01 — An empty query returned multiple products

## Investigation question

Could a reviewer recover the word I typed into Juice Shop from this HTTP exchange?

## Browser request

```http
GET /rest/products/search?q= HTTP/1.1
Host: 127.0.0.1:3000
```

The query parameter was present and empty. I recorded `apple` as the term I entered during the exercise.

## Matching response

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Content-Encoding: br
Transfer-Encoding: chunked
```

The decoded JSON included the following fields from the first product.

```json
{
  "id": 1,
  "name": "Apple Juice (1000ml)",
  "price": 1.99
}
```

I also found unrelated products in the same response. This is consistent with the browser filtering a broader product list locally. Confirming that behavior would require inspecting the browser's filtering logic or observing how requests change across searches.

## How to verify the exchange

Apply this display filter to the original browser capture.

```wireshark
tcp.port == 3000 && http.request.uri == "/rest/products/search?q="
```

Expand Hypertext Transfer Protocol and follow the response frame link. The same TCP stream carried multiple requests, including a version check, so matching the response to the request matters. The available stream excerpt omitted frame numbers.

## Security observation

The local service used plain HTTP. Wireshark could decode the Brotli-compressed JSON and display the product data. For deployments carrying sensitive data across a network, use HTTPS to protect it in transit.
