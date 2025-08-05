
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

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

## Bitly APIClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getOrganizationguidController()` | Provides access to Organizationguid controller. | `OrganizationguidController` |
| `getOrganizationsController()` | Provides access to Organizations controller. | `OrganizationsController` |
| `getCampaignguidController()` | Provides access to Campaignguid controller. | `CampaignguidController` |
| `getCampaignsController()` | Provides access to Campaigns controller. | `CampaignsController` |
| `getPreferencesController()` | Provides access to Preferences controller. | `PreferencesController` |
| `getBitlinksController()` | Provides access to Bitlinks controller. | `BitlinksController` |
| `getGroupguidController()` | Provides access to Groupguid controller. | `GroupguidController` |
| `getGroupsController()` | Provides access to Groups controller. | `GroupsController` |
| `getClicksController()` | Provides access to Clicks controller. | `ClicksController` |
| `getBitlinkController()` | Provides access to Bitlink controller. | `BitlinkController` |
| `getWebhookguidController()` | Provides access to Webhookguid controller. | `WebhookguidController` |
| `getWebhooksController()` | Provides access to Webhooks controller. | `WebhooksController` |
| `getCustombitlinkController()` | Provides access to Custombitlink controller. | `CustombitlinkController` |
| `getCustombitlinksController()` | Provides access to Custombitlinks controller. | `CustombitlinksController` |
| `getUserController()` | Provides access to User controller. | `UserController` |
| `getChannelguidController()` | Provides access to Channelguid controller. | `ChannelguidController` |
| `getChannelsController()` | Provides access to Channels controller. | `ChannelsController` |
| `getMiscController()` | Provides access to Misc controller. | `MiscController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getBearerAuthCredentials()` | The credentials to use with BearerAuth. | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

