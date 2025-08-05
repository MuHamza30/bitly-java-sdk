
# Getting Started with Bitly API

## Introduction

Bitly's Postman Collection was last updated 5/01/22. Please visit our Developer Docs for the most up-to-date information: [https://dev.bitly.com/](https://dev.bitly.com/)

Contact Support:  
[https://bitly.is/API-support](https://bitly.is/API-support)

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>bitly-api</artifactId>
  <version>1.0.0</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/bitly-api/1.0.0

## Test the SDK

The generated code and the server can be tested using automatically generated test cases.
JUnit is used as the testing framework and test runner.

In Eclipse, for running the tests do the following:

1. Select the project BitlyAPILib from the package explorer.
2. Select `Run -> Run as -> JUnit Test` or use `Alt + Shift + X` followed by `T` to run the Tests.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```java
import com.bitly.apissl.BitlyAPIClient;
import com.bitly.apissl.Environment;
import com.bitly.apissl.authentication.BearerAuthModel;
import com.bitly.apissl.exceptions.ApiException;
import java.io.IOException;

BitlyAPIClient client = new BitlyAPIClient.Builder()
    .httpClientConfig(configBuilder -> configBuilder
            .timeout(0))
    .bearerAuthCredentials(new BearerAuthModel.Builder(
            "AccessToken"
        )
        .build())
    .environment(Environment.PRODUCTION)
    .build();
```

## Authorization

This API uses the following authentication schemes.

* [`bearer (OAuth 2 Bearer token)`](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Organizationguid](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/organizationguid.md)
* [Campaignguid](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/campaignguid.md)
* [Groupguid](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/groupguid.md)
* [Webhookguid](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/webhookguid.md)
* [Custombitlink](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/custombitlink.md)
* [Custombitlinks](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/custombitlinks.md)
* [Channelguid](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/channelguid.md)
* [Organizations](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/organizations.md)
* [Campaigns](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/campaigns.md)
* [Preferences](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/preferences.md)
* [Bitlinks](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/bitlinks.md)
* [Groups](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/groups.md)
* [Clicks](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/clicks.md)
* [Bitlink](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/bitlink.md)
* [Webhooks](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/webhooks.md)
* [User](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/user.md)
* [Channels](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/channels.md)
* [Misc](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/controllers/misc.md)

## SDK Infrastructure

### Configuration

* [Configuration Interface](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/api-helper.md)
* [FileWrapper](https://www.github.com/MuHamza30/bitly-java-sdk/tree/1.0.0/doc/file-wrapper.md)

