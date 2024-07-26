[localhost (127.0.0.1)の自己署名証明書を手っ取り早く作りたい #OpenSSL - Qiita](https://qiita.com/okbear/items/b8f36b25370eaaed410f)

extfile.txt
```text
subjectAltName=DNS:localhost,IP:127.0.0.1
```

```bash
openssl genrsa -out server.key
openssl req -new -key server.key -out server.csr -subj "/CN=localhost"
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt -extfile extfile.txt
```