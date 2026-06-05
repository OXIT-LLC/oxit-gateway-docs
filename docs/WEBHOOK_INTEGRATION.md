# OXIT Gateway Portal - Webhook Integration Guide

## Overview

The OXIT Gateway Portal provides real-time webhook notifications for gateway diagnostic data. When your gateways report status updates, the portal automatically forwards this data to your configured endpoint, enabling seamless integration with your systems.

---

## Quick Start

### 1. Configure Your Webhook

> **Requires Owner access.** The **Configurations** page is only visible to users with the **Owner** role. If you log in and see only **Gateway Types** and **Users** under **Settings** (no **Configurations** option), your account has the **Administrator** role and cannot reach the webhook settings. Ask your account Owner to either enter the webhook details for you or promote your account to Owner. See [Don't See the Configurations Option?](#dont-see-the-configurations-option) below.

1. Log into the [OXIT Gateway Portal](https://carbon.oxtech.com)
2. Navigate to **Settings** → **Configurations**
3. Click **Edit**
4. Enter your webhook details:
   - **Webhook URL**: Your HTTPS endpoint (e.g., `https://api.yourdomain.com/gateway-data`)
   - **Webhook Token**: Your API key for authentication
5. Click **Save**

### 2. Configure Check-in Frequency (Optional)

Control how often your gateways send data (and trigger webhooks) by adjusting the **Diagnostic Payload Interval**:

1. Navigate to **Gateways** and select a gateway
2. Scroll to the **Advanced** section
3. Click **Set Interval** next to "Set Diagnostic Payload Value"
4. Enter your desired interval and click **Save**

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| **Diagnostic Interval** | 30 sec - 8 hours | 5 minutes | Primary webhook trigger frequency |
| **Heartbeat Interval** | 30 sec - 8 hours | 5 minutes | Basic connectivity check |
| **Position Interval** | 30 sec - 8 hours | 5 minutes | GPS location updates |

> **Note:** The Diagnostic Interval is the primary setting that controls webhook frequency. Heartbeat and Position data are bundled with diagnostic payloads.

### 3. Receive Data

The portal will POST gateway data to your endpoint at each diagnostic interval.

---

## Webhook Specification

### HTTP Request

```
POST {your_webhook_url}
Content-Type: application/json
x-api-token: {your_webhook_token}
```

### Authentication

Your webhook token is sent in the `x-api-token` HTTP header with every request. Use this to verify requests originate from the OXIT Gateway Portal.

```
x-api-token: your-secret-token-here
```

---

## Payload Structure

### Complete Payload Example

```json
{
  "eui": "A84041FFFF123456",
  "firmwareVersion": "2.1.0",
  "temp": "42.5",
  "GPSloc": "33.7490,-84.3880",
  "region": "US915",
  "subBands": [0, 1],
  "beaconing": "enabled",
  "BattCharg": "100",
  "BattLevel": "4.2",
  "PowerSrc": "AC",
  "ralconfig": "standard",
  "nw": "ethernet",
  "connectionStatus": "connected",
  "baseMac": "A8:40:41:12:34:56",
  "wifiMac": "A8:40:41:12:34:57",
  "ethMac": "A8:40:41:12:34:58",
  "bluetoothMac": "A8:40:41:12:34:59",
  "bleName": "OXIT-GW-123456",
  "wifi_rssi": "-65",
  "ppp_rssi": "-72",
  "modelName": "OXIT-8CH",
  "modelRev": "1.0",
  "model": "8CH-PRO",
  "serial": "GW-2024-001234",
  "imei": "123456789012345",
  "iccid": "89012345678901234567",
  "operator": "Verizon",
  "apn": "vzwinternet",
  "latitude": 33.7490,
  "longitude": -84.3880
}
```

### Field Reference

#### Core Identification

| Field | Type | Description |
|-------|------|-------------|
| `eui` | string | Gateway EUI (unique identifier) |
| `serial` | string | Gateway serial number |
| `modelName` | string | Gateway model name |
| `modelRev` | string | Model revision |
| `model` | string | Model identifier |

#### Location Data

| Field | Type | Description |
|-------|------|-------------|
| `latitude` | number | Gateway latitude coordinate |
| `longitude` | number | Gateway longitude coordinate |
| `GPSloc` | string | GPS location as "lat,long" string |

#### Network Status

| Field | Type | Description |
|-------|------|-------------|
| `connectionStatus` | string | Current connection status |
| `nw` | string | Network type (ethernet, wifi, cellular) |
| `wifi_rssi` | string | WiFi signal strength (dBm) |
| `ppp_rssi` | string | Cellular signal strength (dBm) |

#### Hardware Information

| Field | Type | Description |
|-------|------|-------------|
| `firmwareVersion` | string | Current firmware version |
| `temp` | string | Internal temperature (Celsius) |
| `baseMac` | string | Base MAC address |
| `wifiMac` | string | WiFi MAC address |
| `ethMac` | string | Ethernet MAC address |
| `bluetoothMac` | string | Bluetooth MAC address |
| `bleName` | string | Bluetooth device name |

#### Power Status

| Field | Type | Description |
|-------|------|-------------|
| `PowerSrc` | string | Power source (AC, Battery, Solar) |
| `BattLevel` | string | Battery voltage level |
| `BattCharg` | string | Battery charge percentage |

#### LoRaWAN Configuration

| Field | Type | Description |
|-------|------|-------------|
| `region` | string | LoRaWAN region (US915, EU868, etc.) |
| `subBands` | array | Active sub-bands |
| `beaconing` | string | Class B beaconing status |
| `ralconfig` | string | Radio abstraction layer config |

#### Cellular Details (if applicable)

| Field | Type | Description |
|-------|------|-------------|
| `imei` | string | Cellular modem IMEI |
| `iccid` | string | SIM card ICCID |
| `operator` | string | Cellular carrier name |
| `apn` | string | Access Point Name |

---

## Implementation Examples

### Node.js / Express

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Webhook endpoint
app.post('/gateway-webhook', (req, res) => {
  // Verify authentication
  const token = req.headers['x-api-token'];
  if (token !== process.env.OXIT_WEBHOOK_TOKEN) {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  const gatewayData = req.body;

  console.log(`Gateway ${gatewayData.eui} checked in`);
  console.log(`Location: ${gatewayData.latitude}, ${gatewayData.longitude}`);
  console.log(`Firmware: ${gatewayData.firmwareVersion}`);
  console.log(`Connection: ${gatewayData.connectionStatus}`);

  // Process your data here...
  // - Store in database
  // - Update monitoring dashboard
  // - Trigger alerts based on conditions

  res.status(200).json({ received: true });
});

app.listen(3000, () => {
  console.log('Webhook server listening on port 3000');
});
```

### Python / Flask

```python
from flask import Flask, request, jsonify
import os

app = Flask(__name__)

@app.route('/gateway-webhook', methods=['POST'])
def gateway_webhook():
    # Verify authentication
    token = request.headers.get('x-api-token')
    if token != os.environ.get('OXIT_WEBHOOK_TOKEN'):
        return jsonify({'error': 'Unauthorized'}), 401

    data = request.json

    print(f"Gateway {data.get('eui')} checked in")
    print(f"Location: {data.get('latitude')}, {data.get('longitude')}")
    print(f"Firmware: {data.get('firmwareVersion')}")
    print(f"Connection: {data.get('connectionStatus')}")

    # Process your data here...

    return jsonify({'received': True}), 200

if __name__ == '__main__':
    app.run(port=3000)
```

### C# / ASP.NET Core

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("gateway-webhook")]
public class GatewayWebhookController : ControllerBase
{
    private readonly IConfiguration _config;

    public GatewayWebhookController(IConfiguration config)
    {
        _config = config;
    }

    [HttpPost]
    public IActionResult ReceiveWebhook([FromBody] GatewayData data)
    {
        // Verify authentication
        if (!Request.Headers.TryGetValue("x-api-token", out var token) ||
            token != _config["OxitWebhookToken"])
        {
            return Unauthorized();
        }

        Console.WriteLine($"Gateway {data.Eui} checked in");
        Console.WriteLine($"Location: {data.Latitude}, {data.Longitude}");
        Console.WriteLine($"Firmware: {data.FirmwareVersion}");

        // Process your data here...

        return Ok(new { received = true });
    }
}

public class GatewayData
{
    public string Eui { get; set; }
    public string FirmwareVersion { get; set; }
    public double Latitude { get; set; }
    public double Longitude { get; set; }
    public string ConnectionStatus { get; set; }
    public string Temp { get; set; }
    public string PowerSrc { get; set; }
    public string BattLevel { get; set; }
    // Add other fields as needed...
}
```

### AWS Lambda (Node.js)

```javascript
exports.handler = async (event) => {
  // Verify authentication
  const token = event.headers['x-api-token'];
  if (token !== process.env.OXIT_WEBHOOK_TOKEN) {
    return {
      statusCode: 401,
      body: JSON.stringify({ error: 'Unauthorized' })
    };
  }

  const gatewayData = JSON.parse(event.body);

  console.log(`Gateway ${gatewayData.eui} checked in`);
  console.log(`Location: ${gatewayData.latitude}, ${gatewayData.longitude}`);

  // Store in DynamoDB, trigger SNS, etc.

  return {
    statusCode: 200,
    body: JSON.stringify({ received: true })
  };
};
```

---

## Best Practices

### Security

1. **Always use HTTPS** - Never expose a plain HTTP endpoint
2. **Validate the token** - Check `x-api-token` on every request
3. **Keep tokens secret** - Store in environment variables, not in code
4. **Rotate tokens periodically** - Update via Settings → Configurations

### Reliability

1. **Respond quickly** - Return 200 OK within 5 seconds
2. **Process asynchronously** - Queue heavy processing for background jobs
3. **Handle duplicates** - Use `eui` + timestamp for idempotency
4. **Log everything** - Keep records for debugging

### Error Handling

```javascript
app.post('/gateway-webhook', async (req, res) => {
  try {
    // Always respond 200 quickly
    res.status(200).json({ received: true });

    // Then process asynchronously
    processGatewayData(req.body).catch(err => {
      console.error('Processing error:', err);
    });
  } catch (err) {
    console.error('Webhook error:', err);
    res.status(500).json({ error: 'Internal error' });
  }
});
```

---

## Troubleshooting

### Don't See the Configurations Option?

The **Settings** → **Configurations** page is restricted to the **Owner** role. If **Settings** only shows **Gateway Types** and **Users**, your account is an **Administrator** and cannot access webhook configuration. You have two options:

- Ask your account Owner (or OXIT support) to enter the webhook URL and token for you.
- Have your account promoted to Owner so you can manage webhooks yourself. An existing Owner goes to **Settings** → **Users**, selects your user, and clicks **Promote To Owner**.

### Webhook Not Receiving Data

1. **Verify configuration** - Check Settings → Configurations for correct URL
2. **Check HTTPS** - Endpoint must be HTTPS with valid certificate
3. **Test endpoint** - Ensure your server is accessible from the internet
4. **Check firewall** - Allow inbound HTTPS traffic

### Authentication Failures

1. **Check token** - Ensure `x-api-token` header matches your configured token
2. **No special characters** - Avoid URL-unsafe characters in tokens
3. **Case sensitivity** - Tokens are case-sensitive

### Missing Data Fields

- Not all fields are present in every payload
- Fields depend on gateway model and connectivity
- Always check for field existence before accessing

```javascript
const temp = data.temp || 'N/A';
const rssi = data.wifi_rssi || data.ppp_rssi || 'N/A';
```

---

## Support

For technical support or questions about webhook integration:

- **Email**: support@oxit.com

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.2 | June 2026 | Clarified that the Configurations page (webhook setup) requires the Owner role; added troubleshooting for the missing Configurations menu |
| 1.1 | January 2026 | Added check-in frequency configuration documentation |
| 1.0 | January 2025 | Initial webhook integration release |

