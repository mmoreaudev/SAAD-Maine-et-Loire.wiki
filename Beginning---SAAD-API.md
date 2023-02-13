**The SAAD API is coded in PHP, but it can be used in several languages.**

## Make the first request:
For your first query we will display the communes.

```http
  GET https://api.maine-et-loire/saad/communes
```

| Parameter | Type     | Description                |
| :-------- | :------- | :------------------------- |
| `api_key` | `string` | **Required**. Your API key |

Possible answers:

Code|Message|Description
---|---|---
200|OK|The request was received successfully
401|Unauthorized|Insufficient permission


