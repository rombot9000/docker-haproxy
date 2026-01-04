# Haproxy docker container

## Networking
To get each container to use the same network, an *external* docker network needs to be created with
```bash
docker network create proxy_net
```
This network needs to be referenced in the `docker-compose.yaml` of the haproxy container as well as each container that should be connected:
```yaml
services:
  <service_name>:
    ...
    container_name: <container_name>
    networks:
      - proxy_net
    ...

networks:
  proxy_net:
    external: true
```
Each container can be refernced using the `<container_name>`.

## Create ssl certificate

### Create Root CA
```
openssl ecparam -genkey -name prime256v1 -out rootCA.key
openssl req -x509 -new -key rootCA.key -sha256 -days 3650 -out rootCA.pem \
-subj "/C=DE/ST=Local/L=LAN/O=MyOrg/OU=IT/CN=<Root CA Common Name>"
```
Adjust the subject as needed.

### Generate server key and CSR
```
openssl ecparam -genkey -name prime256v1 -out server.key
openssl req -new -key server.key -out server.csr \
-subj "/C=DE/ST=Local/L=LAN/O=MyOrg/OU=IT/CN=<domain>"
```

### Create SAN Configuration

Create a file named server.ext:
```
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = <domain>
```

### Sign server certificate
```
openssl x509 -req -in server.csr -CA rootCA.pem -CAkey rootCA.key -CAcreateserial \
-out server.crt -days 825 -sha256 -extfile server.ext
```

### Concatinate key and certificate
```
cat server.key server.crt > server.pem
```
Copy the file to the haproxy config folder on the host machine.

## Path-based reverse https proxy

### Backends and docker nameserver
In order to set up a path based reverse https proxy, first, define each backend
``` 
backend backend_1
    server server_1 <ip>:<port> check resolvers docker init-addr last,libc,none
```
as well as a the nameserver provided by docker,
```
resolvers docker
    parse-resolv-conf
    hold valid 10s
```
The latter is needed to allow delayed initialization of each backend via the config option `init-addr`, see also: https://www.haproxy.com/documentation/haproxy-configuration-tutorials/proxying-essentials/dns-resolution/#delay-dns-resolution-with-init-addr

### Https frontend
Having defined all backends, a frontent can redirect incoming request based on the request path
```
frontend https_front
    bind *:80
    bind *:443 ssl crt /usr/local/etc/haproxy/certs/server.pem
    redirect scheme https code 301 unless { ssl_fc }
    use_backend backend_1 if { path /path_1 } || { path_beg /path_1/ }
    use_backend backend_2 if { path /path_2 } || { path_beg /path_2/ }
    ...
```

## App-specific adjustments

### Jellyfin
Open the file `/path/to/jellyfin/config/network.xml` and add (or edit) the following line
```xml
...
<BaseUrl>/jellyfin</BaseUrl>
...
```

### Mopidy
Mopidy does not handle subpaths, but it seems to be sufficient to redirect all client urls to the mopidy backend, .e.g, for iris:
```
frontend https_front:
    ...
    use_backend mopidy_backend if { path /iris } || { path_beg /iris/ }
    ...
```