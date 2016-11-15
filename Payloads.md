### LEGEND:

- **R** - required
- **O** - optional
- **N** - do not send

| Module  | Event | hub_id | collection_id | post_id | object_id | account_id | Extras | Description |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LOGIN | VIEW | O | N | N | N | O | --- | Display login page/modal |
| LOGIN | PASSWORD_LOGIN_FAIL | O | N | N | N | O | --- | Failed to login: incorrect login/password |
| LOGIN | PASSWORD_LOGIN_OK | O | N | N | N | O | --- | Successful login with login/password |
| LOGIN | SSO_LOGIN_FAIL | O | N | N | **R** | O | --- | Failed to login with SSO, object_id = sso_config.id |
| LOGIN | SSO_LOGIN_OK | O | N | N | **R** | O | --- | Successful login with SSO, object_id = sso_config.id |
| LOGIN | SOCIAL_LOGIN_FAIL | O | N | N | **R** | O | `network=provider_name` | Failed to login with SSO, `object_id = sso_config.id` |
| LOGIN | SOCIAL_LOGIN_OK | O | N | N | **R** | O | `network=provider_name` | Successful login with SSO, `object_id = sso_config.id` |
| SIGNUP | --- | --- | --- | --- | --- | --- | --- | --- |
| USER_PROFILE | --- | --- | --- | --- | --- | --- | --- | --- |
| USER_SETTINGS | --- | --- | --- | --- | --- | --- | --- | --- |
| ORG_PROFILE | --- | --- | --- | --- | --- | --- | --- | --- |
| ORG_SETTINGS | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB_STREAM | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB_SPOTLIGHT | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB_TEAM | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB_FEEDS | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB_MANAGE_CONTENT | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB_NEWSLETTERS | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB_ANALYTICS | --- | --- | --- | --- | --- | --- | --- | --- |
| HUB_EMBEDS | --- | --- | --- | --- | --- | --- | --- | --- |
| FEED | --- | --- | --- | --- | --- | --- | --- | --- |

