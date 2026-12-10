# ThermoGuard — Server Cabinet Overheat Guard
A Java Swing desktop app that watches the climate inside an equipment cabinet over USB Serial and reacts to overheating: it opens a vent flap (servo), shows the status on an RGB LED and sounds a buzzer alarm.

## The problem
A server or network cabinet traps heat. If the air inside gets too hot, the equipment throttles or dies. ThermoGuard measures the air inside the cabinet and reacts on its own: above the limit the vent opens, the light turns red and the buzzer beeps; when it cools down the vent closes again. A Java app on the desk shows live readings, a chart and a log, and lets the user take manual control.

## Components (all from the Laboratory Inventory, room 5-101)
| Part | Lab code | Qty | Role |
|---|---|---|---|
| Arduino UNO R3 | KS0001 | 1 | Controller, USB Serial |
| DHT11 temperature & humidity sensor | KS0034 | 1 | Input: air inside the cabinet |
| Micro servo 9G | KS0209 | 1 | Vent flap, 0–180° |
| RGB LED module | KS0032 | 1 | Status: blue cold · green OK · red alarm |
| Passive buzzer alarm module | KS0019 | 1 | Audible alarm |
| Breadboard, jumper wires, 3 × 220 Ω, USB cable | — | — | Connections |

Every part above is in the lab inventory, so the Wokwi circuit and the real board use the same parts (only the sensor differs: DHT22 in Wokwi, DHT11 on the board).

## Repository Structure
- `/arduino` — `thermoguard.ino` sketch + Wokwi `diagram.json`
- `/java-app` — Maven project (Swing GUI, jSerialComm)
- `/docs` — GitHub Pages report (`index.html`), `proposal.md` (Step 1), `defense-guide.md`, `images/`

## How to Run
1. Wokwi: create a new UNO project, paste `thermoguard.ino` and `diagram.json`, add library "DHT sensor library", press Play.
2. Real board: set `DHT_TYPE DHT11`, upload with Arduino IDE.
3. **Easiest way to run the app (no VS Code, no Maven):** unzip the project, open the `java-app` folder and double-click **`thermoguard.jar`**. If nothing happens, open a terminal in that folder and run `java -jar thermoguard.jar`. This needs Java 17 or newer installed on the computer.
4. In VS Code, use **File → Open Folder…** and open the whole `java-app` folder. Install Microsoft's **Extension Pack for Java**, wait for the project import to finish, then open `src/main/java/thermoguard/Main.java` and click **Run**.
5. If VS Code says that `ClimateFrame` or `SerialService` cannot be resolved, press **Cmd+Shift+P** (Mac) or **Ctrl+Shift+P** (Windows), choose **Java: Clean Java Language Server Workspace**, then choose **Restart and delete**. Wait for Java to show **Ready**, then click **Run** again.
6. Alternatively, with JDK 17+ and Maven installed, run `cd java-app && mvn compile exec:java`.
7. Pick the COM port, press **Connect**. Without hardware, use **▶ Demo** to exercise the interface.

A one-page printable checklist for the lab session is in [`docs/lab-card.html`](docs/lab-card.html).

## Serial Protocol (9600 baud, one message = one line, `\n`)
| Direction | Message | Meaning |
|---|---|---|
| A → J | `HELLO;ThermoGuard;v3.0` | Boot |
| A → J | `DATA;T=24.5;H=52.0;WIN=0;MODE=AUTO;ALARM=0` | Telemetry every RATE ms |
| A → J | `ACK;<cmd>` / `ERR;<code>` | Reply |
| J → A | `PING` → `PONG` | Health check |
| J → A | `MODE AUTO` / `MODE MANUAL` | Automatic or GUI control |
| J → A | `WIN OPEN` / `WIN CLOSE` / `WIN <0-180>` | Servo vent (manual only) |
| J → A | `LED <r> <g> <b>` | RGB 0-255 (manual only) |
| J → A | `BUZZ ON` / `BUZZ OFF` | Buzzer |
| J → A | `THR T <°C>` / `THR H <%>` | Alarm limits |
| J → A | `RATE <200-10000>` | Telemetry interval |

### Automatic rule
Above the temperature limit (default 28 °C) or the humidity limit (70 %): vent opens to 90°, LED red, buzzer beeps. When it cools, the vent closes and the LED goes green (blue below 18 °C).

Extra features: auto-reconnect after unplugging, timeout/PING watchdog, ▶ Demo mode, CSV logging (`thermoguard-log.csv`).

Errors: `UNKNOWN_CMD`, `BAD_ANGLE`, `BAD_LED`, `BAD_RATE`, `BAD_LIMIT`, `WIN_IN_AUTO`, `LED_IN_AUTO`, `SENSOR_READ`.

## Documentation
GitHub Pages report: https://arya01-i.github.io/thermoguard/

## Evidence
![Wokwi overheating test](docs/images/wokwi-circuit.png)
![Wokwi recovery test](docs/images/wokwi-normal.png)

[Watch the recorded Wokwi demonstration](docs/media/wokwi-demo.mp4)

Still to add before the final submission: `docs/images/gui.png` (running Java window) and `docs/images/hardware.jpg` (real lab board).
