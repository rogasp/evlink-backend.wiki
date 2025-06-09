<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EVLinkHA – Home Assistant API Reference</h1>
<p>This page documents all REST endpoints available for integrating EVLinkHA with Home Assistant.</p>
<hr>
<h2>Status Endpoint</h2>
<h3>GET <code inline="">/api/status/{vehicle_id}</code></h3>
<p><strong>Authentication</strong><br>
Must provide a valid API key in the HTTP <code inline="">Authorization</code> header:</p>
<pre><code>Authorization: Bearer &lt;your-api-key&gt;
</code></pre>
<p><strong>Response Format</strong><br>
The response contains basic vehicle info and a detailed <code inline="">chargeState</code> object.</p>
<pre><code class="language-json">{
  "batteryLevel": 18,
  "range": 98.28,
  "isCharging": false,
  "isPluggedIn": false,
  "chargingState": "UNPLUGGED",
  "vehicleName": "XPENG G6",
  "lastSeen": "2025-05-20T15:48:12.933Z",
  "isReachable": true,
  "chargeState": {
    "batteryLevel": 18,
    "range": 98.28,
    "isPluggedIn": false,
    "isCharging": false,
    "batteryCapacity": 91,
    "chargeLimit": null,
    "chargeRate": null,
    "chargeTimeRemaining": null,
    "isFullyCharged": false,
    "lastUpdated": "2025-05-13T14:15:29.717Z",
    "powerDeliveryState": "UNPLUGGED",
    "maxCurrent": null
  }
}
</code></pre>
<blockquote>
<p>⚠️ <strong>Note:</strong> Top-level keys like <code inline="">batteryLevel</code>, <code inline="">isCharging</code>, and <code inline="">chargingState</code> are legacy and will be removed in a future version. Use the values inside <code inline="">chargeState</code> instead.</p>
</blockquote>
<h3>Field Reference</h3>
<ul>
<li>
<p><strong>chargeState.batteryLevel</strong>: Current battery percentage.</p>
</li>
<li>
<p><strong>chargeState.range</strong>: Estimated range in kilometers.</p>
</li>
<li>
<p><strong>chargeState.isCharging</strong>: Whether the vehicle is actively charging.</p>
</li>
<li>
<p><strong>chargeState.isPluggedIn</strong>: Whether the vehicle is physically connected.</p>
</li>
<li>
<p><strong>chargeState.batteryCapacity</strong>: Total battery capacity in kWh.</p>
</li>
<li>
<p><strong>chargeState.chargeLimit</strong>: Configured charge limit (%) if available.</p>
</li>
<li>
<p><strong>chargeState.chargeRate</strong>: Current charging rate in kW if available.</p>
</li>
<li>
<p><strong>chargeState.chargeTimeRemaining</strong>: Minutes remaining to full.</p>
</li>
<li>
<p><strong>chargeState.isFullyCharged</strong>: Battery full status.</p>
</li>
<li>
<p><strong>chargeState.maxCurrent</strong>: Max current in amps if available.</p>
</li>
<li>
<p><strong>chargeState.lastUpdated</strong>: Timestamp when this block was updated.</p>
</li>
<li>
<p><strong>chargeState.powerDeliveryState</strong>: Enum for detailed power state (e.g., <code inline="">PLUGGED_IN:CHARGING</code>).</p>
</li>
</ul>
<hr>
<h2>Control Charging Endpoint  <strong>[PRO β]</strong></h2>
<blockquote>
<p><strong>Beta:</strong> On-demand charging control.</p>
</blockquote>
<h3>POST <code inline="">/api/charging/{vehicle_id}</code></h3>
<p>Only users on the <strong>Pro tier</strong> can access this endpoint.</p>
<p><strong>Request Body</strong></p>
<pre><code class="language-json">{
  "action": "START" // or "STOP"
}
</code></pre>
<pre><code class="language-json">{
  "status": "success",
  "vehicle_id": "331c054f-b583-4284-b7b0-ce348c0a66fc",
  "enode_vehicle_id": "9801efc6-2d23-4fc5-bdc6-ba40b4e25e55",
  "action": "START",
  "enode_response": { /* … */ }
}
</code></pre>
<h3>Error Handling</h3>

Status | Description
-- | --
401 | Unauthorized: Missing or invalid API key
403 | Forbidden: User not on Pro tier or not owner of vehicle
404 | Not Found: Vehicle not found in EVLinkHA
400 | Bad Request: Invalid vehicle state (e.g., START when unplugged, STOP when not charging)
422 | Unprocessable Entity: Vehicle under scheduled or smart charging control
429 | Too Many Requests: Rate limit exceeded
500 | Internal Server Error: Missing Enode ID or unexpected error


<blockquote>
<p><strong>Note:</strong> The backend will retry until the vehicle’s <code inline="">powerDeliveryState</code> matches the desired state. It may take a few seconds for status updates.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>