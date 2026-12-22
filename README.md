
# Getting Started with Twilio - Accounts

> **This is an unofficial SDK.** It is generated and maintained by [APIMatic](https://www.apimatic.io), not by Twilio, and is not affiliated with, endorsed by, or supported by Twilio. For Twilio's official Python library, see the [`twilio`](https://pypi.org/project/twilio/) package.

## Introduction

This SDK is a client for the public Twilio REST API (Accounts).

## Install the Package

The package is compatible with Python versions `3.7+`.
Install the package from PyPi using the following pip command:

```bash
pip install twilio-sdk==1.0.1
```

You can also view the package at:
https://pypi.python.org/pypi/twilio-sdk/1.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| http_client_instance | `Union[Session, HttpClientProvider]` | The Http Client passed from the sdk user for making requests |
| override_http_client_configuration | `bool` | The value which determines to override properties of the passed Http Client from the sdk user |
| http_call_back | `HttpCallBack` | The callback value that is invoked before and after an HTTP call is made to an endpoint |
| timeout | `float` | The value to use for connection timeout. <br> **Default: 30** |
| max_retries | `int` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| backoff_factor | `float` | A backoff factor to apply between attempts after the second try. <br> **Default: 2** |
| retry_statuses | `Array of int` | The http statuses on which retry is to be done. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array of string` | The http methods on which retry is to be done. <br> **Default: ["GET", "PUT"]** |
| proxy_settings | [`ProxySettings`](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/logging-configuration.md) | The SDK logging configuration for API calls |
| basic_auth_credentials | [`BasicAuthCredentials`](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/auth/basic-authentication.md) | The credential object for Basic Authentication |

The API client can be initialized as follows:

### Code-Based Client Initialization

```python
import logging

from twilioaccounts.configuration import Environment
from twilioaccounts.http.auth.basic_auth import BasicAuthCredentials
from twilioaccounts.logging.configuration.api_logging_configuration import LoggingConfiguration
from twilioaccounts.logging.configuration.api_logging_configuration import RequestLoggingConfiguration
from twilioaccounts.logging.configuration.api_logging_configuration import ResponseLoggingConfiguration
from twilioaccounts.twilioaccounts_client import TwilioaccountsClient

client = TwilioaccountsClient(
    basic_auth_credentials=BasicAuthCredentials(
        username='BasicAuthUserName',
        password='BasicAuthPassword'
    ),
    environment=Environment.PRODUCTION,
    logging_configuration=LoggingConfiguration(
        log_level=logging.INFO,
        request_logging_config=RequestLoggingConfiguration(
            log_body=True
        ),
        response_logging_config=ResponseLoggingConfiguration(
            log_headers=True
        )
    )
)
```

### Environment-Based Client Initialization

```python
from twilioaccounts.twilioaccounts_client import TwilioaccountsClient

# Specify the path to your .env file if it’s located outside the project’s root directory.
client = TwilioaccountsClient.from_environment(dotenv_path='/path/to/.env')
```

See the [Environment-Based Client Initialization](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/environment-based-client-initialization.md) section for details.

## Authorization

This API uses the following authentication schemes.

* [`accountSid_authToken (Basic Authentication)`](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/auth/basic-authentication.md)

## List of APIs

* [Accounts V1 Auth Token Promotion](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/controllers/accounts-v1-auth-token-promotion.md)
* [Accounts V1 Aws](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/controllers/accounts-v1-aws.md)
* [Accounts V1 Bulk Consents](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/controllers/accounts-v1-bulk-consents.md)
* [Accounts V1 Bulk Contacts](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/controllers/accounts-v1-bulk-contacts.md)
* [Accounts V1 Messaging Geopermissions](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/controllers/accounts-v1-messaging-geopermissions.md)
* [Accounts V1 Public Key](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/controllers/accounts-v1-public-key.md)
* [Accounts V1 Safelist](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/controllers/accounts-v1-safelist.md)
* [Accounts V1 Secondary Auth Token](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/controllers/accounts-v1-secondary-auth-token.md)

## SDK Infrastructure

### Configuration

* [ProxySettings](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/proxy-settings.md)
* [Environment-Based Client Initialization](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/environment-based-client-initialization.md)
* [AbstractLogger](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/abstract-logger.md)
* [LoggingConfiguration](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/logging-configuration.md)
* [RequestLoggingConfiguration](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/request-logging-configuration.md)
* [ResponseLoggingConfiguration](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/response-logging-configuration.md)

### HTTP

* [HttpResponse](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/http-response.md)
* [HttpRequest](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/api-helper.md)
* [HttpDateTime](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/http-date-time.md)
* [RFC3339DateTime](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/rfc3339-date-time.md)
* [UnixDateTime](https://www.github.com/apimatic/twilio-python-sdk/tree/1.0.1/doc/unix-date-time.md)

