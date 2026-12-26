# Maximum Battery Current ($I_{DC}$) Calculation & Protection (TSDZ8 OSF + 860C Display)

This document explains how the TSDZ8 Open Source Firmware (OSF) determines, regulates, and protects the maximum battery current ($I_{DC}$) based on parameters received from the **860C display** and internal hardware/thermal limits.

---

## 1. Overview & Core Formula

At any given time, the maximum allowed battery current ceiling (`ui8_adc_battery_current_max`, expressed in 10-bit ADC steps of **0.16 A/step**) is dynamically calculated as the lowest value between the user's battery current limit, the active mode's power limit divided by the instantaneous battery voltage, and the controller's hardware ceiling:

$$I_{DC,\max} = \min\left(I_{\text{batt, display}},\; \frac{P_{\text{mode, display}}}{V_{\text{batt}}},\; I_{\text{HW, max}}\right)$$

---

## 2. Inputs Received from the 860C Display

The 860C display sends two distinct limit parameters over UART (`display_860c.c`):

| Parameter | UART Frame | Buffer Byte | Firmware Variable | Unit / Scaling |
| :--- | :--- | :--- | :--- | :--- |
| **Battery Max Current** | `COMM_FRAME_TYPE_CONFIGURATIONS` (sent at boot or menu save) | `rx_buffer[7]` | `ui8_battery_current_max` | **1 A** per unit |
| **Target Max Power** | `COMM_FRAME_TYPE_PERIODIC` (sent every 50 ms) | `rx_buffer[6]` | `ui8_target_battery_max_power_div25` | **25 W** per unit (e.g., `20` = 500 W) |

*Note: `ui8_target_battery_max_power_div25` reflects the active riding profile on the display (e.g., Street vs. Off-road power limits or level-specific power caps).*

---

## 3. Step-by-Step Limit Calculation (`update_current_limits`)

Whenever a configuration change occurs or the filtered battery voltage changes by **$\ge 1\text{ V}$**, `update_current_limits()` (`ebike_app.c`) calls the inline helpers in `current_protection.h`:

### Step 1: Hardware Power Clamping
Upon receiving the periodic frame, the requested power is immediately capped to the controller's hardware power limit:
* `CPROT_HW_POWER_MAX_DIV25 = 48` (**1200 W** max).

### Step 2: Battery Current Conversion & Hardware Clamping (`ui16_cfg`)
The display's battery current setting is converted into 10-bit ADC steps (`0.16 A/step`) and capped by `cprot_batt_cfg_steps()`:
* **Conversion:** $\text{steps} = \lfloor (I_{\text{display}} \times 100) / 16 \rfloor$
* **Hardware Ceiling:** `CPROT_HW_BATT_CURRENT_MAX_FULL_X10 = 210` (**21.0 A**, or **131 steps** when `CPROT_TEST_SCALE_PERCENT = 100`).

### Step 3: Power-to-Current Arbitration (`cprot_batt_reg_steps`)
The firmware computes the current allowed by the active power limit at the current filtered battery voltage (`ui16_battery_voltage_filtered_x1000`, in mV):

$$I_{\text{power, x100}} = \frac{P_{\text{div25}} \times 2\,500\,000}{V_{\text{batt, mV}}}$$

$$\text{steps}_{\text{power}} = \min\left(\left\lfloor \frac{I_{\text{power, x100}}}{16} \right\rfloor,\; 255\right)$$

The final regulation ceiling is then set to:
$$\text{ui8\_adc\_battery\_current\_max} = \min(\text{ui16\_cfg},\; \text{steps}_{\text{power}})$$

---

## 4. Practical Calculation Examples

The table below illustrates how `update_current_limits()` resolves the active $I_{DC}$ ceiling and overcurrent protection thresholds across typical 36 V, 48 V, and 52 V setups (assuming normal operation with `CPROT_TEST_SCALE_PERCENT = 100`):

| Scenario | Display Current Setting | Display Power Setting | Battery Voltage ($V_{\text{batt}}$) | `ui16_cfg` (clamped) | `steps_power` ($P / V_{\text{batt}}$) | Active $I_{DC,\max}$ Ceiling | Soft / Fatal $I_{DC}$ Trips |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 36 V Street Limit** | `20 A` | `500 W` (`div25 = 20`) | `36.0 V` | `125 steps` (`20.00 A`) | `86 steps` (`13.76 A`) | **86 steps (13.76 A)** — *Power limited* | Soft: `22.88 A`<br>Fatal: `28.00 A` |
| **2. 48 V Full Power** | `20 A` | `1000 W` (`div25 = 40`) | `48.0 V` | `125 steps` (`20.00 A`) | `130 steps` (`20.80 A`) | **125 steps (20.00 A)** — *Current limited* | Soft: `22.88 A`<br>Fatal: `28.00 A` |
| **3. 48 V Low Battery** | `20 A` | `750 W` (`div25 = 30`) | `42.0 V` | `125 steps` (`20.00 A`) | `111 steps` (`17.76 A`) | **111 steps (17.76 A)** — *Power limited* | Soft: `22.88 A`<br>Fatal: `28.00 A` |
| **4. 52 V Over-Configured** | `25 A` | `1500 W` (`div25 = 60 -> 48`) | `52.0 V` | `131 steps` (`20.96 A`) | `144 steps` (`23.04 A`) | **131 steps (20.96 A)** — *HW current limited* | Soft: `24.00 A`<br>Fatal: `29.28 A` |

### Key Takeaways from Examples
* **Power vs. Current Bottleneck (Scenarios 1 & 2):** In Scenario 1, even though the display allows `20 A`, the `500 W` power limit at `36 V` restricts $I_{DC}$ to **13.76 A**. Conversely, in Scenario 2 (`1000 W` at `48 V`), the power limit would allow `20.80 A`, so the user's `20 A` battery limit becomes the active bottleneck (**20.00 A**).
* **Voltage Sag Compensation (Scenario 3):** As battery voltage drops under load or state of charge (e.g., down to `42 V`), `cprot_batt_reg_steps()` automatically increases the allowed current steps to maintain the requested `750 W` power target (`17.76 A` at `42 V` vs. `15.52 A` at `48 V`), up to `ui16_cfg`.
* **Hardware Clamping & Unchanged Safety Thresholds (Scenario 4):** Setting values above hardware limits on the display (`25 A` and `1500 W`) safely clamps inputs to **21.0 A** (`131 steps`) and **1200 W** (`div25 = 48`). Note also that in Scenario 1, the soft/fatal protection thresholds remain fixed at `22.88 A` / `28.00 A` because they are derived strictly from `ui16_cfg` (`20 A`), not from the `500 W` mode limit.

---

## 5. Runtime Current Target Modulation (`ui8_adc_battery_current_target`)

Once `ui8_adc_battery_current_max` is established, the actual battery current target requested by the motor controller every 25 ms (`ebike_control_motor()`) depends on the active riding mode and operating conditions:

### A. Torque-Based Modes (Power, Torque, eMTB, Hybrid)
The 860C sends an encoded assist parameter (`0..249`) in `rx_buffer[3]` (and `rx_buffer[4]` for Hybrid torque). `decode_assist_parameter()` unpacks three values to pre-calculate a 161-entry Lookup Table (`adc_assist_current_lut`):
1. **Current Group (`0..4`):** Sets the mode's max share of `ui8_adc_battery_current_max` (`20%`, `40%`, `60%`, `80%`, or `100%`).
2. **Saturation Weight (`0..9`):** Pedal force required to reach that group's max current (`16 kg` up to `88 kg`, mapped to normalized torque `0..160`).
3. **Curve Profile (`0..4`):** Response shape (*Slow, Medium/Quadratic, High, Linear, Decreasing*).

The target current is computed as:
$$\text{Target} = \frac{\text{LUT}[\text{torque}_{\text{norm}}] \times \text{ui8\_adc\_battery\_current\_max}}{256}$$
*(In `HYBRID_ASSIST_MODE`, the controller evaluates both LUTs and selects the higher output).*

### B. Cadence Mode (`CADENCE_ASSIST_MODE`)
Target current is calculated directly from cadence and the assist parameter, then clamped to the ceiling:
$$\text{Target} = \min\left(\frac{\text{assist\_param} + \text{cadence}_{\text{RPM}}}{4},\; \text{ui8\_adc\_battery\_current\_max}\right)$$

### C. Throttle (`apply_throttle`)
The throttle ADC input (`0..255`) is linearly mapped from `0` to `ui8_adc_battery_current_max`. It overrides pedal assist only if it requests a strictly higher current.

### D. Speed Limit Tapering (`apply_speed_limit`)
Between `wheel_speed_max - 2 km/h` and `wheel_speed_max + 2 km/h`, `ui8_adc_battery_current_target` is linearly tapered down to **0 A**.

---

## 6. Secondary Limiters & Current Protections (`current_protection.h`)

Even when `ui8_adc_battery_current_target` is at its maximum, actual battery current ($I_{DC}$) can be restricted or cut off by phase current regulation, thermal modeling, and overcurrent protections.

### Phase Current & Thermal Derating (Indirect $I_{DC}$ Limiting)
Because $I_{DC} \approx 0.87 \times \text{duty} \times I_{\text{phase}}$, limiting phase current indirectly caps battery current:
* **Nominal Phase Regulation:** Capped at **40.0 A peak** (`CURRENT_REG2`, `1000 counts` at `0.040 A/count`).
* **Sensorless Motor Thermal Model:** Since the TSDZ8 has no temperature sensor, `update_motor_thermal_model()` integrates $|I_{\text{phase}}|^2$ using a slow IIR filter ($\tau \approx 410\text{ s}$).
  * Below **64%** of the thermal state corresponding to continuous current (`20.0 A peak` / ~750 W), no derating occurs.
  * Between **64% and 100%**, the phase regulation limit linearly scales down from **40.0 A** toward **20.0 A**, naturally reducing $I_{DC}$ under prolonged heavy loads without triggering an error code.

### Battery Overcurrent Protections
Unlike `cprot_batt_reg_steps()`, overcurrent safety thresholds depend **only** on `ui16_cfg` (the display's battery current setting) and **not** on the active mode's power limit:

| Level | Trigger Condition | Threshold Formula (at 100% scale) | Delay | Action & Error Code |
| :--- | :--- | :--- | :--- | :--- |
| **Soft (Slow)** | Filtered $I_{DC}$ | $\max(115\% \times I_{\text{cfg}},\; I_{\text{cfg}} + 2\text{ A})$ *(max 24.0 A)* | $> 100\text{ ms}$ | Duty reduced (`1/64` per ms); no ramp-up for `2000 ms`. Code `126` (`CPROT_SOFT_IDC_SLOW`). |
| **Fatal (Filtered)** | Filtered $I_{DC}$ | $\min\big(\max(140\% \times I_{\text{cfg}},\; I_{\text{cfg}} + 5\text{ A}),\; 52\text{ A}\big)$ *(max 29.3 A)* | $\ge 200\text{ ms}$ (`8 x 25 ms`) | PWM disabled until reboot. Code `42` (`CPROT_FATAL_BATT_OVERCURRENT`). |
| **Fatal (Fast)** | Instantaneous $I_{DC}$ | $130\% \times I_{\text{phase, nom}} = \mathbf{52.0\text{ A}}$ (`10400` in 15-bit) | Immediate (1 sample, ~53 µs) | PWM disabled until reboot. Code `56` (`CPROT_FATAL_IDC_FAST`). |
| **Fatal (Hardware)** | VADC Comparator | $125\% \times I_{\text{batt, fast}} = \mathbf{65.0\text{ A}}$ (`1625 counts`) | Hardware interrupt | Immediate PWM shutdown. Code `70` (`CPROT_FATAL_COMPARATOR`). |

---

## 7. Live Monitoring on the 860C Display

To inspect live current limits and peaks on the 860C screen without external tools, configure **"coaster brake ADC"** (`rx_buffer[81]`, range `5..40`) in the display's *Torque* menu. The value is shown in the **"motor current"** field on the main screen (multiplied by `2` with one decimal place, so `50` in buffer displays as `10.0`):

* **`22` (`MON_IDC_FILT_MAX`):** Peak filtered battery current recorded since boot or last light toggle, expressed as a **% of 21.0 A** (e.g., `10.0` = `100%` = `21.0 A`).
* **`23` (`MON_IDC_MAX`):** Peak instantaneous 15-bit battery current, expressed as a **% of 21.0 A**.
* **`25` (`MON_ERROR_CODE`):** Latched protection code (e.g., `12.6` = code `126` soft battery overcurrent).
* **`26` (`MON_ERROR_CURRENT`):** Current recorded at the exact moment the error code latched (% of `21.0 A` for battery codes, or % of `40.0 A` for phase codes).
