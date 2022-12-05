# Services

## Engine

The Engine exposes small set of REST API methods (not to be confused with web socket methods). Qlik's documentation for these methods can be found [here](https://help.qlik.com/en-US/sense-developer/August2021/APIs/QIXAPI/index.html)

```javascript
import { QlikEngineClient } from "qlik-rest-api";
```

## Proxy

Manage sessions and tickets

```javascript
import { QlikProxyClient } from "qlik-rest-api";
```

## Repository

The service "behind" QMC

```javascript
import { QlikRepositoryClient } from "qlik-rest-api";
```

## Generic

All other clients are adding the required service prefix automatically (for example `qrs`, `qps` and `api`). Some REST request dont need prefix. In these cases the `Generic REST client` can be used. In general this client can be used as replacement for all other clients by adding the necessary prefix to the url

```javascript
import { QlikGenericRestClient } from "qlik-rest-api";
```

## Saas

Official documentation is [here](https://qlik-dev-portal.netlify.app/apis/rest)

```javascript
import { QlikSaaSClient } from "qlik-rest-api";
```
