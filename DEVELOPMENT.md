# Build
```ps1
$env:SYMCRYPT_LIB_PATH="${PWD}\build\_deps\symcrypt_release-src\dll"
$env:PATH="$env:PATH;$env:SYMCRYPT_LIB_PATH"
cargo build
```

## grpc tests
```ps1
.\build\_deps\grpcurl-src\grpcurl.exe `
    -insecure `
    -import-path .\crates\samples\tonic_test\proto -proto helloworld.proto `
    -d '{"name" : "myname" }' `
    127.0.0.1:5047 helloworld.Greeter/SayHello
```

## Renew the OpenSSL test certificate

From the repository root in a POSIX shell, reissue the self-signed fixture with
its existing test-only key and verify it before replacing the certificate:

```sh
openssl x509 -in tests/cert.pem -signkey tests/key.pem -sha256 -days 3650 \
    -set_serial "0x$(openssl rand -hex 16)" -out tests/cert-renewed.pem &&
openssl verify -purpose sslclient -CAfile tests/cert-renewed.pem tests/cert-renewed.pem &&
mv tests/cert-renewed.pem tests/cert.pem
```