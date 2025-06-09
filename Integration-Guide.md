# Integration Guide

Follow these steps to connect your EV to EVLinkHA and Home Assistant.

---

## 1. Create an Account

1. Go to [[evlinkha.se/register](https://evlinkha.se/register)](https://evlinkha.se/register)
2. Log in using Magic Link or GitHub

---

## 2. Create API Key

1. Go to your [[Profile](https://evlinkha.se/profile)](https://evlinkha.se/profile)
2. Click **"Create API Key"** and copy the key

---

## 3. Link Your Vehicle

1. Go to the Dashboard
2. Click **"Link Vehicle"** and follow the manufacturer’s login
3. Currently, only **XPENG** is supported. More brands will follow.
4. After linking, click **"Copy ID"** to get your Vehicle ID

---

## 4. Configure Home Assistant

### `secrets.yaml`

```yaml
evlink_api_key: "Bearer <API_CODE>"
evlink_status_url: "https://evlinkha.se/api/status/<VEHICLE_ID>"
```

### `configuration.yaml`

```yaml
sensor:
  - platform: rest
    name: "EVLink Location"
    unique_id: "evlink_vehicle_location"
    resource: !secret evlink_status_url
    method: GET
    headers:
      Authorization: !secret evlink_api_key
    value_template: "ok"
    scan_interval: 300
    json_attributes:
      - latitude
      - longitude

  - platform: rest
    name: "EVLink Vehicle"
    unique_id: "evlink_vehicle_sensor"
    resource: !secret evlink_status_url
    method: GET
    headers:
      Authorization: !secret evlink_api_key
    value_template: "{{ value_json.batteryLevel }}"
    unit_of_measurement: "%"
    scan_interval: 300
    json_attributes:
      - range
      - isCharging
      - isPluggedIn
      - chargingState
      - vehicleName

template:
  - sensor:
      - name: "EV Battery Level"
        state: "{{ states('sensor.evlink_vehicle') }}"
      - name: "EV Battery Range"
        unique_id: "evlink_battery_range"
        unit_of_measurement: "km"
        state: "{{ state_attr('sensor.evlink_vehicle', 'range') }}"
      - name: "EV Charging State"
        unique_id: "evlink_charging_state"
        state: "{{ state_attr('sensor.evlink_vehicle', 'chargingState') }}"
      - name: "EV Vehicle Name"
        unique_id: "evlink_vehicle_name"
        state: "{{ state_attr('sensor.evlink_vehicle', 'vehicleName') }}"
  - binary_sensor:
      - name: "EV Is Charging"
        unique_id: "evlink_is_charging"
        state: "{{ state_attr('sensor.evlink_vehicle', 'isCharging') }}"
        device_class: battery_charging
      - name: "EV Is Plugged In"
        unique_id: "evlink_is_plugged_in"
        state: "{{ state_attr('sensor.evlink_vehicle', 'isPluggedIn') }}"
        device_class: plug
```

> ⚠️ **Rate limit recommendations:**
>
> * **Free tier** (3 calls / 30 min): set `scan_interval` ≥ **600 s**
> * **Pro tier** (60 calls / min; soon \~10 calls/minute/vehicle): set `scan_interval` ≥ **60 s**
> * If you exceed these limits, the API will return **429 Too Many Requests**.

---

## 5. Verify in Home Assistant

1. Go to **Developer Tools → States**
2. Search for `sensor.evlink_battery_level`, `sensor.evlink_is_charging` etc.
3. Ensure values update at your chosen interval