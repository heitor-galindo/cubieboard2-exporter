# cubieboard2-exporter

[![CI](https://github.com/heitor-galindo/cubieboard2-exporter/actions/workflows/ci.yml/badge.svg)](https://github.com/heitor-galindo/cubieboard2-exporter/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Custom Prometheus exporter that surfaces the same metrics shown by `armbianmonitor` (CPU temp, PMIC temp, DC-IN voltage, cooling state, etc.) for boards not natively covered by `node_exporter`.

Built for the Cubieboard2 (Allwinner A20 + AXP209 PMIC) running Armbian, where these sensors are exposed through non-standard sysfs paths (`/sys/power/axp_pmu/...`) that `node_exporter`'s `hwmon` collector doesn't pick up. Originally written against Armbian's legacy sunxi kernel. Verified to work unchanged on the mainline `current` kernel (`6.18.53-current-sunxi`, Armbian 26.11), where Armbian still provides the same `axp_pmu` paths.

## Metrics

| Metric | Description |
| --- | --- |
| `armbian_cpu_temp_celsius` | SoC temperature |
| `armbian_pmic_temp_celsius` | PMIC (AXP209) temperature |
| `armbian_ac_voltage_volts` | DC-IN voltage from AC input |
| `armbian_ac_current_amps` | AC input current draw |
| `armbian_ac_connected` | 1 if AC power is connected, 0 otherwise |
| `armbian_vbus_voltage_volts` | USB VBUS voltage |
| `armbian_cooling_state` | Current thermal cooling/throttle state |
| `armbian_cooling_max_state` | Maximum thermal cooling/throttle state |
| `armbian_exporter_scrape_errors_total{sensor}` | Count of failed sysfs reads, per sensor |

## Usage

```
./cubieboard2-exporter [flags]
```

| Flag | Default | Description |
| --- | --- | --- |
| `-listen-address` | `:9101` | Address to listen on for metrics |
| `-cpu-temp-path` | `/sys/devices/virtual/thermal/thermal_zone0/temp` | Path to the CPU temperature sysfs file |
| `-pmic-temp-path` | `/sys/power/axp_pmu/pmu/temp` | Path to the PMIC temperature sysfs file |
| `-ac-voltage-path` | `/sys/power/axp_pmu/ac/voltage` | Path to the AC voltage sysfs file |
| `-ac-current-path` | `/sys/power/axp_pmu/ac/amperage` | Path to the AC current sysfs file |
| `-ac-connected-path` | `/sys/power/axp_pmu/ac/connected` | Path to the AC connected sysfs file |
| `-vbus-voltage-path` | `/sys/power/axp_pmu/vbus/voltage` | Path to the VBUS voltage sysfs file |
| `-cooling-state-path` | `/sys/class/thermal/cooling_device0/cur_state` | Path to the cooling state sysfs file |
| `-cooling-max-state-path` | `/sys/class/thermal/cooling_device0/max_state` | Path to the cooling max state sysfs file |

The flags let the exporter run on other Allwinner/AXP209 boards or kernels where these sysfs paths differ.

Metrics are served at `/metrics`.

## Example: checking the power supply under load

The DC-IN metrics come straight from the AXP209's ADC, so you can use the exporter to check whether a power supply or cable is good enough for the board. No multimeter needed. Undervoltage is a classic cause of SD card corruption on these boards.

Measured on a Cubieboard2 with a 5V/2A supply (5.10 V open-circuit on a multimeter) and a 128GB SATA SSD on a USB-SATA adapter, running Armbian 26.11 (kernel `6.18.53-current-sunxi`):

| Condition | `armbian_ac_current_amps` | `armbian_ac_voltage_volts` |
| --- | --- | --- |
| Idle | ~0.13–0.15 A | 4.95 V |
| Both cores at 100% + 1 GB `dd` write to the SSD | ~0.30 A | 4.87 V |

Both readings are within spec, and `dmesg` stayed free of USB resets and I/O errors. The 0.08 V drop for only +0.15 A points to a fairly resistive cable or barrel connector, though. A shorter, thicker cable or a 3A supply would add headroom.

To reproduce it, sample the metrics while the board is under load:

```sh
M() { curl -s localhost:9101/metrics | grep -E '^armbian_ac_(voltage_volts|current_amps)' | tr '\n' ' '; echo; }
M                                                   # idle
yes >/dev/null & yes >/dev/null &                   # load both cores
dd if=/dev/zero of=~/.loadtest bs=1M count=1024 oflag=direct status=none &
for i in $(seq 8); do sleep 4; M; done              # sample under load
kill %1 %2; wait; rm -f ~/.loadtest
```

Rough guide for the voltage at the board under load: above ~4.9 V is fine, 4.75–4.9 V is marginal (especially with a disk attached), and below ~4.75 V you should replace the supply or cable.

Note: `armbian_ac_current_amps` is the AXP209's ACIN current sense. Depending on the board's power routing, devices fed directly from the 5V rail (e.g. USB VBUS) may not be fully reflected in it, so treat it as a relative indicator rather than the total board draw.

## Build

Requires Go (see `go.mod` for the version). Cross-compiles for the Cubieboard2's ARMv7 target:

```
make build   # runs tests, then builds ./cubieboard2-exporter for GOOS=linux GOARCH=arm GOARM=7
make test    # go test -v
```

## License

MIT — see [LICENSE](LICENSE).
