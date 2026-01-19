# Reverse Proxy
The use of security keys with [WebAuthn](https://en.wikipedia.org/wiki/WebAuthn) necessitates using the HTTPS protocol.  Using a reverse proxy in a Docker container can automate the process for retrieving these certificates.

## Generating a Certificate
Let's Encrypt provides free SSL certificates that requires a domain name which can be obtained from [Duck DNS](https://www.duckdns.org/) after signup.  WebAuthn enables strong authentication and is designed to enable passwordless login through hardware keys, biometrics (fingerprint/face), or mobile authenticators.  With these in place you can remotely access your dashboard in a secure manner over the internet.

You will need to modify the docker compose file [previously shown](https://github.com/rstrouse/nodejs-poolController-dashPanel#quick-start-docker-compose) and confirmed running under http://localhost:5150.  Add the following additional services (retaining njspc & njspc-dash) and new volume (to existing volumes). Replace values for `DUCKDNS_DOMAIN` & `DUCKDNS_TOKEN` with the appropriate details from your Duck DNS account.

```yaml
services:
  ddns:
    image: docker.io/maksimstojkovic/duckdns:latest
    container_name: ddns
    environment:
      - DUCKDNS_DOMAIN=example.duckdns.org
      - DUCKDNS_TOKEN=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
      - DUCKDNS_DELAY=60
    restart: unless-stopped
  certs:
    image: docker.io/maksimstojkovic/letsencrypt:latest
    container_name: certs
    environment:
      - DUCKDNS_DOMAIN=example.duckdns.org
      - DUCKDNS_TOKEN=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
      - LETSENCRYPT_WILDCARD=true
    volumes:
      - proxy-config:/etc/letsencrypt
    restart: unless-stopped
  proxy:
    image: docker.io/mguinness/yarpwebauthn:latest
    container_name: proxy
    ports:
      - 8443:8443
    volumes:
      - proxy-config:/app/config
    restart: unless-stopped
volumes:
  proxy-config:
```

## Configuring the Proxy
On the initial run you will need to edit the `customsettings.json` file located in the `proxy-config` volume with the following and replace `example.duckdns.org` with your domain.

```json
{
  "Kestrel": {
    "Certificates": {
      "Default": {
        "Path": "config/live/example.duckdns.org/fullchain.pem",
        "KeyPath": "config/live/example.duckdns.org/privkey.pem"
      }
    }
  },
  "ReverseProxy": {
    "Routes": {
      "route1": {
        "ClusterId": "cluster1",
        "AuthorizationPolicy": "default",
        "Match": {
          "Hosts": [ "njspc.example.duckdns.org" ],
          "Path": "{**catch-all}"
        }
      }
    },
    "Clusters": {
      "cluster1": {
        "Destinations": {
          "destination1": {
            "Address": "http://njspc-dash:5150/"
          }
        }
      }
    }
  },
  "Hosts": {
    "njspc.example.duckdns.org": {
    }
  }
}
```

Once running, the proxy will be available on TCP port 8443. Typically you would configure your home router to setup a [port forward](https://www.noip.com/support/knowledgebase/general-port-forwarding-guide) rule accepting TCP port 443 and forwarding to TCP port 8433 on the machine running the proxy. Then your website should be publicly (and securely) accessible at https://njspc.example.duckdns.org/ (substituting example with the custom domain name that you selected).

You will then need to register your security key as described in https://github.com/mguinness/YarpWebAuthn#usage.  If you have any problems or questions, please create an issue at https://github.com/mguinness/YarpWebAuthn.