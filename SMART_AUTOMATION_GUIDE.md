# MPPHA Smart Automation & Scheduling Guide

## Overview

This document describes the Smart Automation & Scheduling features implemented in the MPPHA ESPHome firmware for solar inverter management. These features provide intelligent battery protection, time-based scheduling, and automated mode switching to optimize solar energy usage and battery lifespan.

---

## Table of Contents

1. [Features Overview](#features-overview)
2. [Hysteresis Battery Protection](#hysteresis-battery-protection)
3. [Time-Based Scheduler](#time-based-scheduler)
4. [Smart Battery Protection](#smart-battery-protection)
5. [Auto Mode Switching](#auto-mode-switching)
6. [Load Shedding Monitor](#load-shedding-monitor)
7. [Additional Sensors](#additional-sensors)
8. [Configuration Guide](#configuration-guide)
9. [Quick Action Buttons](#quick-action-buttons)
10. [Troubleshooting](#troubleshooting)

---

## Features Overview

The Smart Automation system includes five main automation features:

| Feature | Purpose | Default State | Update Interval |
|---------|---------|---------------|-----------------|
| **Hysteresis Battery Protection** | Prevents battery deep discharge using red/green line algorithm | **ON** | 10 seconds |
| **Time-Based Scheduler** | Off-peak charging and peak hour battery priority | OFF | 60 seconds |
| **Smart Battery Protection** | Temperature-based charging reduction | **ON** | 30 seconds |
| **Auto Mode Switching** | Dynamic mode changes based on solar/battery conditions | OFF | 120 seconds |
| **Load Shedding Monitor** | Critical battery level monitoring and alerts | OFF | 15 seconds |

---

## Hysteresis Battery Protection

### Description

Implements a two-threshold (hysteresis) algorithm to prevent rapid mode switching and protect batteries from deep discharge. Based on the Solar Assistant battery control algorithm.

### How It Works

```
Battery %
  100 ┤
      │
   80 ┤
      │
   60 ┤         ╔════════════════╗
      │         ║  NORMAL MODE   ║
   50 ┤─────────╫  (Green Line)  ╫───────────    ← Switch to Solar/Battery/Utility
      │         ║                ║
   40 ┤         ║  HYSTERESIS    ║
      │         ║     ZONE       ║
   30 ┤         ║  (No Change)   ║
      │         ║                ║
   20 ┤─────────╫   (Red Line)   ╫───────────    ← Switch to Utility First
      │         ╚════════════════╝
   10 ┤
      │
    0 ┤
```

### Behavior

#### When Battery is Above Green Line (Normal Mode):
- **Operating Mode**: Solar/Battery/Utility
- **Action**: Inverter prioritizes solar and battery power
- **Trigger**: Only switches when battery drops **below red line**

#### When Battery is Below Red Line (Grid Mode):
- **Operating Mode**: Utility First
- **Action**: Inverter prioritizes grid power to protect battery
- **Trigger**: Only switches when battery rises **above green line**

#### In the Hysteresis Zone (Between Red and Green):
- **Action**: **No mode change** - stays in current mode
- **Purpose**: Prevents rapid switching that could damage the inverter

### Configuration

**Location**: `firmware.yaml` lines 990-1016

```yaml
number:
  - platform: template
    name: Battery Red Line (Switch to Grid)
    id: num_battery_red_line
    min_value: 10
    max_value: 50
    step: 1
    initial_value: 20        # Default: 20%

  - platform: template
    name: Battery Green Line (Switch to Solar)
    id: num_battery_green_line
    min_value: 30
    max_value: 80
    step: 1
    initial_value: 50        # Default: 50%
```

### Configuration Examples

| Use Case | Red Line | Green Line | Description |
|----------|----------|------------|-------------|
| **Conservative** | 30% | 70% | More grid usage, maximum battery protection |
| **Balanced** (Default) | 20% | 50% | Good balance between solar usage and protection |
| **Aggressive** | 15% | 40% | Maximize solar/battery use, minimal grid |

### Control Switch

**Location**: `firmware.yaml` lines 848-854

```yaml
switch:
  - platform: template
    name: Enable Hysteresis Battery Protection
    id: switch_hysteresis_protection
    restore_mode: RESTORE_DEFAULT_ON    # Enabled by default
```

### Status Sensors

#### Binary Sensor: Hysteresis State
- **ID**: `hysteresis_state_sensor`
- **Values**:
  - `true` = Normal mode (above green line)
  - `false` = Grid mode (below red line)

#### Text Sensor: Battery Protection Zone
- **ID**: `battery_protection_zone`
- **Values**:
  - "Normal Mode (Above Green)"
  - "Grid Mode (Below Red)"
  - "Disabled"
  - "Unknown"

### Log Messages

```
[W][hysteresis] Battery 18% below red line 20% - Switching to Utility First
[I][hysteresis] Battery 52% above green line 50% - Switching to Solar/Battery/Utility
[D][hysteresis] Battery 35% in below red zone (Red: 20%, Green: 50%)
[W][hysteresis] Green line (45%) must be higher than red line (50%)
```

### Example Scenario

```
Time    Battery%   Current Mode          Action
────────────────────────────────────────────────────────────
08:00   60%        Solar/Battery/Utility  (Normal operation)
12:00   45%        Solar/Battery/Utility  (In hysteresis zone, no change)
14:00   35%        Solar/Battery/Utility  (Still in zone, no change)
16:00   18%        Utility First          ⚠️ SWITCHED! (Below red line)
18:00   25%        Utility First          (Charging from grid, in zone)
20:00   40%        Utility First          (Still in hysteresis zone)
22:00   52%        Solar/Battery/Utility  ✅ SWITCHED! (Above green line)
```

---

## Time-Based Scheduler

### Description

Automatically adjusts inverter operating modes based on time of day to take advantage of off-peak electricity rates and ensure battery availability during peak hours.

### Scheduling Zones

```
Hour  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
      ├──────────────┤                              ├──────────────┤
      OFF-PEAK HOURS                                   PEAK HOURS
      (Charge from grid)                           (Use battery, avoid grid)
                      └────────────────────────────┘
                              NORMAL HOURS
                        (Solar/Battery/Utility)
```

### Off-Peak Hours (Default: 0:00 - 7:00)

**Purpose**: Charge battery from grid when electricity is cheapest

**Actions**:
- Switches to **Solar/Utility/Battery** mode
- Sets AC charging current to **40A**
- Only charges if battery is below target percentage

**Configuration**:
```yaml
number:
  - name: Off-Peak Start Hour
    initial_value: 0          # Midnight
  - name: Off-Peak End Hour
    initial_value: 7          # 7 AM
  - name: Off-Peak Target Battery %
    initial_value: 100        # Charge to 100%
```

**Log Message**:
```
[I][scheduler] Off-peak charging: Battery 75% < 100%
```

### Peak Hours (Default: 17:00 - 22:00)

**Purpose**: Maximize battery usage during expensive electricity hours

**Actions**:
- Switches to **Solar/Battery/Utility** mode (battery priority)
- Avoids grid usage when possible
- Warns if battery is too low for peak demand

**Configuration**:
```yaml
number:
  - name: Peak Start Hour
    initial_value: 17         # 5 PM
  - name: Peak End Hour
    initial_value: 22         # 10 PM
  - name: Minimum Battery for Peak %
    initial_value: 50         # Need at least 50%
```

**Log Messages**:
```
[I][scheduler] Peak hours: Using battery priority
[W][scheduler] Peak hours but battery low: 35% < 50%
```

### Normal Hours (All other times)

**Purpose**: Standard solar-first operation

**Actions**:
- Switches to **Solar/Battery/Utility** mode
- Normal solar charging priority

### Configuration

**Location**: `firmware.yaml` lines 903-987

```yaml
number:
  # Off-Peak Charging Schedule
  - platform: template
    name: Off-Peak Start Hour
    min_value: 0
    max_value: 23
    initial_value: 0

  - platform: template
    name: Off-Peak End Hour
    min_value: 0
    max_value: 23
    initial_value: 7

  - platform: template
    name: Off-Peak Target Battery %
    min_value: 50
    max_value: 100
    step: 10
    initial_value: 100

  # Peak Hours Schedule
  - platform: template
    name: Peak Start Hour
    initial_value: 17

  - platform: template
    name: Peak End Hour
    initial_value: 22

  - platform: template
    name: Minimum Battery for Peak %
    min_value: 20
    max_value: 80
    step: 10
    initial_value: 50
```

### Control Switch

**Location**: `firmware.yaml` lines 814-830

```yaml
switch:
  - platform: template
    name: Enable Time-Based Scheduler
    id: switch_scheduler
    restore_mode: RESTORE_DEFAULT_OFF
```

### Time Zone Configuration

**Location**: `firmware.yaml` lines 131-134

```yaml
time:
  - platform: homeassistant
    id: homeassistant_time
    timezone: Europe/Bucharest    # Change to your timezone
```

### Example Schedules

#### Residential Use (Default)
```
Off-Peak: 00:00-07:00, Target: 100%
Peak:     17:00-22:00, Min Battery: 50%
```

#### Commercial Use
```
Off-Peak: 22:00-06:00, Target: 90%
Peak:     08:00-18:00, Min Battery: 60%
```

#### Weekend Optimization
```
Off-Peak: 01:00-05:00, Target: 80%
Peak:     19:00-23:00, Min Battery: 40%
```

---

## Smart Battery Protection

### Description

Monitors inverter heat sink temperature and automatically reduces charging current when temperature exceeds threshold to prevent thermal damage.

### How It Works

- **Check Interval**: Every 30 seconds
- **Temperature Sensor**: Inverter heat sink temperature
- **Action**: Reduces max charging current to **30A** when threshold exceeded

### Configuration

**Location**: `firmware.yaml` lines 889-901

```yaml
number:
  - platform: template
    name: High Temperature Threshold
    id: num_high_temp_threshold
    min_value: 50
    max_value: 80
    step: 5
    initial_value: 65        # Default: 65°C
    unit_of_measurement: "°C"
```

### Control Switch

**Location**: `firmware.yaml` lines 832-838

```yaml
switch:
  - platform: template
    name: Enable Battery Protection
    id: switch_battery_protection
    restore_mode: RESTORE_DEFAULT_ON    # Enabled by default
```

### Log Message

```
[W][automation] High temperature detected: 68.0°C - Reducing charging
```

### Recommended Thresholds

| Battery Type | Threshold | Description |
|--------------|-----------|-------------|
| **Lead Acid** | 60°C | More heat tolerant |
| **LiFePO4** | 65°C | Standard threshold |
| **Li-Ion** | 55°C | More temperature sensitive |

---

## Auto Mode Switching

### Description

Automatically switches the charger source priority based on solar production and battery state to optimize energy usage.

### Decision Logic

```
┌─────────────────────────────────────────────────────────┐
│  Check every 2 minutes                                  │
│  (with 5-minute cooldown between switches)              │
└─────────────────────────────────────────────────────────┘
              │
              ▼
    ┌─────────────────────┐
    │ PV Power > 500W     │
    │ AND                 │
    │ Battery < 90%       │
    └─────────────────────┘
              │
              ├─ YES ──► Switch to "Solar First"
              │          (Maximize solar charging)
              │
              ▼ NO
    ┌─────────────────────┐
    │ Battery < 30%       │
    │ AND                 │
    │ PV Power < 200W     │
    └─────────────────────┘
              │
              ├─ YES ──► Switch to "Solar and Utility"
              │          (Grid assist for low battery)
              │
              ▼ NO
         No change
```

### Trigger Conditions

#### Condition 1: Good Solar Production
- **Trigger**: PV Power > 500W AND Battery < 90%
- **Action**: Switch to **"Solar First"**
- **Purpose**: Maximize solar charging when sun is strong

#### Condition 2: Low Battery Emergency
- **Trigger**: Battery < 30% AND PV Power < 200W
- **Action**: Switch to **"Solar and Utility"**
- **Purpose**: Enable grid assist to prevent battery damage

### Cooldown Protection

- **Minimum Time Between Switches**: 5 minutes (300,000 ms)
- **Purpose**: Prevent rapid mode switching and inverter wear
- **Implementation**: Uses `last_mode_switch_time` global variable

### Configuration

**Location**: `firmware.yaml` lines 796-812

```yaml
switch:
  - platform: template
    name: Enable Auto Mode Switching
    id: switch_auto_mode
    restore_mode: RESTORE_DEFAULT_OFF    # Disabled by default
```

### Log Messages

```
[I][automation] Good solar production, prioritizing solar charging
[I][automation] Low battery & low solar, enabling grid assist
```

### Status Sensor

**Location**: `firmware.yaml` lines 487-492

```yaml
binary_sensor:
  - platform: template
    name: Auto Mode Active
    id: auto_mode_active
```

---

## Load Shedding Monitor

### Description

Monitors battery percentage and logs warnings when critical thresholds are reached. Can be extended to trigger relay outputs for load shedding.

### Alert Levels

```
Battery %
  100 ┤
      │  ╔════════════════════════╗
   80 ┤  ║   NORMAL OPERATION     ║
      │  ║                        ║
   60 ┤  ║                        ║
      │  ╚════════════════════════╝
   40 ┤
      │
   20 ┤  ┌────────────────────────┐  ← Low Battery Alert
      │  │   WARNING ZONE         │    (Default: 20%)
   15 ┤  └────────────────────────┘
      │
   10 ┤  ┏━━━━━━━━━━━━━━━━━━━━━━━┓  ← Critical Level
      │  ┃   CRITICAL ZONE        ┃    (Default: 10%)
    5 ┤  ┃  LOAD SHEDDING ACTIVE  ┃
      │  ┗━━━━━━━━━━━━━━━━━━━━━━━┛
    0 ┤
```

### Alert Thresholds

#### Low Battery Alert
- **Default**: 20%
- **Action**: Warning log message
- **Purpose**: Early warning to prepare for load reduction

#### Critical Battery Level
- **Default**: 10%
- **Action**: Critical warning + load shedding trigger point
- **Purpose**: Prevent battery damage from deep discharge

### Configuration

**Location**: `firmware.yaml` lines 860-887

```yaml
number:
  - platform: template
    name: Low Battery Alert Level
    id: num_low_battery_alert
    min_value: 10
    max_value: 50
    step: 5
    initial_value: 20

  - platform: template
    name: Critical Battery Level
    id: num_critical_battery
    min_value: 5
    max_value: 30
    step: 5
    initial_value: 10
```

### Control Switch

**Location**: `firmware.yaml` lines 840-846

```yaml
switch:
  - platform: template
    name: Enable Load Shedding
    id: switch_load_shedding
    restore_mode: RESTORE_DEFAULT_OFF
```

### Log Messages

```
[W][automation] Low battery warning: 18%
[W][automation] CRITICAL battery level: 9% - Load shedding active
```

### Extending for Relay Control

To trigger physical relays for load shedding, add this to the critical section in `firmware.yaml` line 1214:

```yaml
if (battery_pct <= critical_level) {
  ESP_LOGW("automation", "CRITICAL battery level: %.0f%% - Load shedding active", battery_pct);

  // Add relay control here:
  // id(relay_non_essential_loads).turn_off();
  // id(relay_heating_cooling).turn_off();
}
```

---

## Additional Sensors

### Total PV Power

Combines PV1 and PV2 power for total solar production monitoring.

**Location**: `firmware.yaml` lines 327-340

```yaml
sensor:
  - platform: template
    name: "Total PV Power"
    id: total_pv_power
    unit_of_measurement: "W"
    device_class: power
    state_class: measurement
    update_interval: 10s
```

**Usage**:
- Displayed in Home Assistant as total solar production
- Used by Auto Mode Switching logic
- Useful for solar production monitoring

### Battery Power Flow

Calculates power flow in/out of battery (positive = charging, negative = discharging).

**Location**: `firmware.yaml` lines 342-355

```yaml
sensor:
  - platform: template
    name: "Battery Power Flow"
    id: battery_power_flow
    unit_of_measurement: "W"
    device_class: power
    state_class: measurement
    update_interval: 10s
```

**Calculation**:
```
Battery Power Flow = (Charging Current - Discharge Current) × Battery Voltage
```

**Values**:
- **Positive**: Battery is charging
- **Negative**: Battery is discharging
- **Zero**: No power flow

### Self Consumption Power

Placeholder for future implementation of household consumption calculation.

**Location**: `firmware.yaml` lines 314-325

```yaml
sensor:
  - platform: template
    name: "Self Consumption Power"
    id: self_consumption_power
    unit_of_measurement: "W"
    device_class: power
    state_class: measurement
    lambda: |-
      return 45.0;    # Placeholder value
```

**Future Enhancement**:
```yaml
lambda: |-
  float load = id(inverter0).ac_output_active_power_sensor->state;
  float pv = id(total_pv_power).state;
  float battery_flow = id(battery_power_flow).state;
  return load - pv - battery_flow;
```

---

## Configuration Guide

### Initial Setup

1. **Flash the Firmware**
   ```bash
   cd /Users/icata/WORK/MPPHA
   esphome run firmware.yaml
   ```

2. **Configure Time Zone**
   Edit `firmware.yaml` line 133:
   ```yaml
   timezone: Europe/Bucharest    # Change to your timezone
   ```

3. **Set Your Electricity Schedule**
   In Home Assistant, configure:
   - Off-peak start/end hours
   - Peak hours start/end
   - Target battery percentages

### Recommended Configuration Workflow

#### Step 1: Start with Hysteresis Protection Only
- **Enable**: Hysteresis Battery Protection ✅
- **Disable**: All other automation
- **Monitor**: Watch logs for 24-48 hours
- **Tune**: Adjust red/green lines based on usage patterns

#### Step 2: Add Time-Based Scheduler
- **Enable**: Time-Based Scheduler ✅
- **Configure**: Set your utility's off-peak hours
- **Monitor**: Verify charging during off-peak
- **Tune**: Adjust target battery percentage

#### Step 3: Enable Temperature Protection
- **Already enabled by default** ✅
- **Monitor**: Heat sink temperature in summer
- **Tune**: Adjust threshold if needed

#### Step 4: Optional Advanced Features
- **Auto Mode Switching**: For dynamic optimization
- **Load Shedding**: For critical battery alerts

### Timezone List

Common timezones for the `timezone` setting:

| Region | Timezone String |
|--------|----------------|
| **Europe** | |
| Bucharest, Romania | `Europe/Bucharest` |
| London, UK | `Europe/London` |
| Paris, France | `Europe/Paris` |
| Berlin, Germany | `Europe/Berlin` |
| **Americas** | |
| New York, USA | `America/New_York` |
| Los Angeles, USA | `America/Los_Angeles` |
| Toronto, Canada | `America/Toronto` |
| **Asia Pacific** | |
| Tokyo, Japan | `Asia/Tokyo` |
| Shanghai, China | `Asia/Shanghai` |
| Sydney, Australia | `Australia/Sydney` |

Full list: https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

---

## Quick Action Buttons

### Force Grid Charge Now

Immediately starts grid charging at high current.

**Location**: `firmware.yaml` lines 151-160

```yaml
button:
  - platform: template
    name: Force Grid Charge Now
    entity_category: config
    icon: mdi:battery-charging
    on_press:
      - select.set:
          id: inverter0_output_source_priority_select
          option: "Solar/Utility/Battery"
      - select.set:
          id: select_max_ac_charging_current
          option: "60A"
```

**When to Use**:
- Emergency battery charging needed
- Preparing for planned power outage
- Weather forecast shows cloudy days ahead
- Before high-demand events

**Safety Note**: Monitor battery temperature during forced charging.

### Restart ESP32

Restarts the ESP32 controller.

**Location**: `firmware.yaml` lines 135-139

```yaml
button:
  - platform: restart
    name: Restart
    entity_category: config
    disabled_by_default: True
```

### Factory Reset

Resets all settings to defaults.

**Location**: `firmware.yaml` lines 141-144

```yaml
button:
  - platform: factory_reset
    name: "Reset to Factory Defaults"
    entity_category: config
    disabled_by_default: True
```

---

## Troubleshooting

### Common Issues

#### 1. Time-Based Scheduler Not Working

**Symptoms**:
- Off-peak charging not triggering
- Logs show "Time not synced yet"

**Solutions**:
```yaml
# Check Home Assistant integration
# Verify time component in firmware.yaml:
time:
  - platform: homeassistant
    id: homeassistant_time
    timezone: Europe/Bucharest    # Check this matches your location
```

**Verify in Logs**:
```
[W][scheduler] Time not synced yet
```
If you see this, ensure ESP is connected to Home Assistant API.

#### 2. Hysteresis Protection Not Switching

**Symptoms**:
- Battery below red line but mode doesn't change
- No log messages from hysteresis

**Check**:
1. Is the switch enabled?
   ```
   Enable Hysteresis Battery Protection: ON
   ```

2. Are thresholds configured correctly?
   ```
   Green Line MUST be > Red Line
   Example: Red=20%, Green=50% ✅
   Bad: Red=50%, Green=20% ❌
   ```

3. Check logs:
   ```
   [W][hysteresis] Green line (20%) must be higher than red line (50%)
   ```

#### 3. Temperature Protection Triggering Too Often

**Symptoms**:
- Charging current frequently reduced to 30A
- Logs show temperature warnings

**Solutions**:
1. **Check actual temperature**:
   - Monitor "Heat sink temperature" sensor
   - Verify threshold is appropriate for your climate

2. **Adjust threshold**:
   ```yaml
   High Temperature Threshold: 70°C    # Increase from default 65°C
   ```

3. **Improve cooling**:
   - Ensure inverter has adequate ventilation
   - Check cooling fan operation

#### 4. Auto Mode Switching Not Working

**Symptoms**:
- Mode doesn't change despite meeting conditions
- No automation logs

**Check**:
1. **Is cooldown active?**
   - Minimum 5 minutes between switches
   - Wait and monitor

2. **Are thresholds met?**
   ```
   PV Power > 500W AND Battery < 90%
   OR
   Battery < 30% AND PV Power < 200W
   ```

3. **Check logs**:
   ```
   [I][automation] Good solar production, prioritizing solar charging
   ```

#### 5. Multiple Automations Conflicting

**Symptoms**:
- Modes switching rapidly
- Unexpected behavior

**Solution**:
Enable only one primary automation:

| Priority | Automation | Purpose |
|----------|-----------|---------|
| **1** (Highest) | Hysteresis Protection | Battery safety |
| **2** | Time-Based Scheduler | Cost optimization |
| **3** | Auto Mode Switching | Dynamic optimization |

**Recommended**: Start with Hysteresis Protection only, then add others one at a time.

### Debug Mode

To enable detailed logging:

**In Home Assistant**:
```yaml
# Go to entity: "Log Level"
# Select: "VERY_VERBOSE"
```

**Or in firmware.yaml** line 56:
```yaml
logger:
  level: VERY_VERBOSE
```

### Monitoring Commands

**View Live Logs**:
```bash
esphome logs firmware.yaml
```

**Filter Specific Automation**:
```bash
esphome logs firmware.yaml | grep "hysteresis"
esphome logs firmware.yaml | grep "scheduler"
esphome logs firmware.yaml | grep "automation"
```

---

## Advanced Customization

### Adjust Automation Intervals

**Location**: `firmware.yaml` lines 1021-1219

```yaml
interval:
  # Hysteresis Protection
  - interval: 10s        # Change to 5s for faster response

  # Temperature Protection
  - interval: 30s        # Change to 60s for less frequent checks

  # Time Scheduler
  - interval: 60s        # Keep at 60s for hourly schedule

  # Auto Mode Switching
  - interval: 120s       # Change to 180s for 3-minute checks

  # Load Shedding
  - interval: 15s        # Change to 10s for more frequent alerts
```

### Custom Thresholds for Auto Mode Switching

**Location**: `firmware.yaml` lines 1185-1196

```yaml
# Change PV power threshold for solar charging
if (pv_power > 500 && battery_pct < 90) {    # Change 500 to 300 for lower threshold

# Change battery/solar threshold for grid assist
} else if (battery_pct < 30 && pv_power < 200) {    # Adjust 30 and 200
```

### Modify Off-Peak Charging Current

**Location**: `firmware.yaml` line 1138

```yaml
auto call2 = id(select_max_ac_charging_current).make_call();
call2.set_option("40A");    # Change to "60A" for faster charging
call2.perform();
```

---

## Version Information

- **Firmware Version**: 1.2.3
- **ESPHome Minimum Version**: 2025.5.1
- **Board**: ESP32-S3-DEVKITC-1
- **Inverter Protocol**: PIPsolar (custom component)

---

## File Locations

| File | Path | Description |
|------|------|-------------|
| **Main Firmware** | `/Users/icata/WORK/MPPHA/firmware.yaml` | Complete ESPHome configuration |
| **This Guide** | `/Users/icata/WORK/MPPHA/SMART_AUTOMATION_GUIDE.md` | Documentation |

---

## Support

### Log Analysis

When seeking help, include these logs:

```bash
# Full logs
esphome logs firmware.yaml > logs.txt

# Automation-specific
esphome logs firmware.yaml | grep -E "hysteresis|scheduler|automation" > automation_logs.txt
```

### Reporting Issues

Include:
1. **Configuration**: Your number input values
2. **Enabled Switches**: Which automations are ON
3. **Logs**: Relevant log messages
4. **Behavior**: Expected vs actual behavior
5. **Battery Info**: Type, capacity, voltage

### Community Resources

- **ESPHome Documentation**: https://esphome.io
- **PIPsolar Component**: https://github.com/mchiriciuc/pipsolaru
- **Home Assistant Forum**: https://community.home-assistant.io

---

## Safety Warnings

⚠️ **IMPORTANT SAFETY INFORMATION** ⚠️

1. **Battery Safety**:
   - Monitor battery temperature during charging
   - Ensure proper ventilation for inverter
   - Do not set thresholds outside battery specifications

2. **Grid Connection**:
   - Ensure compliance with local grid regulations
   - Verify anti-islanding protection is functional
   - Do not disable safety features

3. **Automation Conflicts**:
   - Do not enable all automations simultaneously without testing
   - Monitor system for 24 hours after enabling new automations
   - Keep Hysteresis Protection enabled for battery safety

4. **Temperature Limits**:
   - Default 65°C is for LiFePO4 batteries
   - Check your battery datasheet for maximum temperature
   - Adjust threshold accordingly

5. **Load Shedding**:
   - Test load shedding relays before relying on them
   - Have manual override capability
   - Critical loads should have separate protection

---

## Changelog

### Version 1.2.3 - Smart Automation Update

**Added**:
- ✅ Hysteresis Battery Protection (Solar Assistant algorithm)
- ✅ Time-Based Scheduler (off-peak/peak hours)
- ✅ Smart Battery Protection (temperature-based)
- ✅ Auto Mode Switching (dynamic optimization)
- ✅ Load Shedding Monitor (critical alerts)
- ✅ Total PV Power sensor
- ✅ Battery Power Flow sensor
- ✅ Force Grid Charge button
- ✅ Battery Protection Zone status sensor
- ✅ Hysteresis State binary sensor

**Configuration Additions**:
- 11 new number input entities
- 5 new switch entities
- 2 new sensor entities
- 2 new status sensors
- 1 new action button

**Automation Logic**:
- 5 interval-based automations
- Intelligent mode switching with hysteresis
- Time-synchronized scheduling
- Temperature monitoring
- Battery level alerts

---

## License

This firmware configuration is part of the MPPHA project.
- **Project**: mchiriciuc.mppha
- **Version**: 1.2.3
- **Repository**: github://mchiriciuc/mppha/firmware.yaml@main

---

**Document Last Updated**: February 1, 2026
**Author**: Claude AI Assistant (with mchiriciuc)
**Firmware Version**: 1.2.3
