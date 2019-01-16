### HTTP/2
__HTTP/2__ requiring enable HTTPs first(because we use standard Golang `net/http`)

### openssl
Remember `InsecureSkipVerify` is important, because we generate test `.crt` and `.key`
```go
&tls.Config{
	InsecureSkipVerify: true,
}
```