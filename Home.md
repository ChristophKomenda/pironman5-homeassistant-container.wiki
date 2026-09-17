<html><body>
</p><h1>Pironman 5 Home Assistant</h1><p>A local Home Assistant custom integration for the <strong>SunFounder Pironman 5 and Pironman 5 Max</strong>.</p><p>This integration connects Home Assistant directly to the local Pironman REST API.</p><p><strong>No MQTT broker, cloud service or additional software is required.</strong></p><hr><h2>📖 Table of Contents</h2><ul><li><p><a href="#-overview">Overview</a></p></li><li><p><a href="#-features">Features</a></p></li><li><p><a href="#-supported-hardware">Supported Hardware</a></p></li><li><p><a href="#-requirements">Requirements</a></p></li><li><p><a href="#-installation">Installation</a></p><ul><li><p><a href="#hacs">HACS</a></p></li><li><p><a href="#manual-installation">Manual Installation</a></p></li></ul></li><li><p><a href="#-configuration">Configuration</a></p></li><li><p><a href="#-home-assistant-entities">Home Assistant Entities</a></p><ul><li><p><a href="#sensors">Sensors</a></p></li><li><p><a href="#binary-sensor">Binary Sensor</a></p></li><li><p><a href="#select-entities">Select Entities</a></p></li><li><p><a href="#rgb-light">RGB Light</a></p></li><li><p><a href="#number-entities">Number Entities</a></p></li><li><p><a href="#oled-switch">OLED Switch</a></p></li></ul></li><li><p><a href="#-local-api">Local API</a></p></li><li><p><a href="#-home-assistant-container">Home Assistant Container</a></p></li><li><p><a href="#-example-automations">Example Automations</a></p></li><li><p><a href="#-dashboard-ideas">Dashboard Ideas</a></p></li><li><p><a href="#-architecture">Architecture</a></p></li><li><p><a href="#-privacy">Privacy</a></p></li><li><p><a href="#-known-limitations">Known Limitations</a></p></li><li><p><a href="#-development">Development</a></p></li><li><p><a href="#-contributing">Contributing</a></p></li><li><p><a href="#-troubleshooting">Troubleshooting</a></p></li><li><p><a href="#-license">License</a></p></li><li><p><a href="#-links">Links</a></p></li><li><p><a href="#-quick-start">Quick Start</a></p></li><li><p><a href="#-project-philosophy">Project Philosophy</a></p></li></ul><hr><h1>🔎 Overview</h1><p>The <strong>Pironman 5 Home Assistant</strong> integration allows Home Assistant to monitor and control a SunFounder Pironman 5 locally.</p><p>It was created primarily for <strong>Home Assistant Container</strong> installations, where the official SunFounder Home Assistant integration may not provide the required functionality.</p><p>Instead of relying on a cloud service, the integration communicates directly with the Pironman software running on the Raspberry Pi.</p><h3>Communication Flow</h3><pre><code class="language-text">Home Assistant
      │
      │ HTTP / REST
      ▼
Pironman 5 Integration
      │
      │ Local Network
      ▼
Pironman REST API
      │
      ▼
SunFounder Pironman 5 / 5 Max</code></pre><p>Everything stays on the local network.</p><hr><h1>✨ Features</h1><h2>📊 Monitoring</h2><p>The integration provides monitoring for:</p><ul><li><p>CPU temperature</p></li><li><p>GPU temperature</p></li><li><p>CPU usage</p></li><li><p>CPU frequency</p></li><li><p>Memory usage</p></li><li><p>Memory used</p></li><li><p>NVMe usage</p></li><li><p>Network download speed</p></li><li><p>Network upload speed</p></li><li><p>Fan speed</p></li><li><p>Fan running status</p></li></ul><p>These values can be used in:</p><ul><li><p>Home Assistant dashboards</p></li><li><p>Automations</p></li><li><p>Notifications</p></li><li><p>Statistics</p></li><li><p>System monitoring</p></li><li><p>Long-term performance analysis</p></li></ul><hr><h2>🌀 Fan Control</h2><p>The Pironman fan can be controlled directly from Home Assistant.</p><p>Supported fan modes:</p><ul><li><p><code>Always On</code></p></li><li><p><code>Performance</code></p></li><li><p><code>Cool</code></p></li><li><p><code>Balanced</code></p></li><li><p><code>Quiet</code></p></li></ul><p>The fan mode is exposed as a Home Assistant <strong>Select</strong> entity.</p><hr><h2>💡 GPIO Fan LED</h2><p>The GPIO fan LED can be controlled directly from Home Assistant.</p><p>Available modes:</p><ul><li><p><code>On</code></p></li><li><p><code>Off</code></p></li><li><p><code>Follow</code></p></li></ul><p>The <code>Follow</code> mode allows the LED behaviour to follow the fan state according to the Pironman configuration.</p><hr><h2>🌈 RGB Control</h2><p>The Pironman RGB lighting can be controlled directly from Home Assistant.</p><p>Supported functions include:</p><ul><li><p>RGB on/off</p></li><li><p>Brightness</p></li><li><p>RGB color</p></li><li><p>RGB effect</p></li><li><p>RGB effect speed</p></li></ul><p>Supported effects:</p><ul><li><p><code>Solid</code></p></li><li><p><code>Breathing</code></p></li><li><p><code>Flow</code></p></li><li><p><code>Flow Reverse</code></p></li><li><p><code>Rainbow</code></p></li><li><p><code>Rainbow Reverse</code></p></li><li><p><code>Hue Cycle</code></p></li></ul><hr><h2>🖥️ OLED Control</h2><p>The integration supports local control of the <strong>Pironman 5 Max OLED display</strong>.</p><p>Supported functions include:</p><ul><li><p>Enable / disable OLED</p></li><li><p>OLED rotation</p></li><li><p>OLED sleep timeout</p></li><li><p>OLED page selection</p></li><li><p>Local control</p></li><li><p>Automatic state synchronization</p></li></ul><p>Supported rotations:</p><pre><code class="language-text">0°
180°</code></pre><p>Available OLED pages:</p><ul><li><p><code>Mix</code></p></li><li><p><code>Performance</code></p></li><li><p><code>IPs</code></p></li><li><p><code>Disk</code></p></li></ul><hr><h1>🧩 Supported Hardware</h1><p>The integration is designed for:</p><ul><li><p>SunFounder Pironman 5</p></li><li><p>SunFounder Pironman 5 Max</p></li></ul><h3>Tested Hardware</h3><p>Currently tested with:</p><p><strong>SunFounder Pironman 5 Max</strong></p><p>Other Pironman 5 variants may work if they provide the same compatible local REST API.</p><hr><h1>📋 Requirements</h1><p>You need:</p><ul><li><p>Home Assistant</p></li><li><p>SunFounder Pironman 5 or Pironman 5 Max</p></li><li><p>Pironman software</p></li><li><p>Pironman local REST API</p></li><li><p>Pironman Dashboard/API running on port <code>34001</code></p></li></ul><p>The integration does <strong>not</strong> require:</p><ul><li><p>MQTT</p></li><li><p>A cloud account</p></li><li><p>A cloud API</p></li><li><p>Additional bridge software</p></li></ul><hr><h1>📦 Installation</h1><h2>HACS</h2><p>The recommended installation method is <strong>HACS</strong>.</p><p>If the integration is available in the HACS default repository:</p><ol><li><p>Open <strong>HACS</strong></p></li><li><p>Select <strong>Integrations</strong></p></li><li><p>Search for:</p></li></ol><pre><code class="language-text">Pironman 5</code></pre><ol start="4"><li><p>Install the integration</p></li><li><p>Restart Home Assistant</p></li><li><p>Go to:</p></li></ol><pre><code class="language-text">Settings
→ Devices &amp; services
→ Add Integration</code></pre><ol start="7"><li><p>Search for:</p></li></ol><pre><code class="language-text">Pironman 5</code></pre><ol start="8"><li><p>Enter the Pironman API host</p></li><li><p>Enter the API port</p></li></ol><h3>Custom Repository</h3><p>If the integration is not yet available in the HACS default repository, add the repository manually:</p><pre><code class="language-text">https://github.com/ChristophKomenda/pironman5-homeassistant</code></pre><p>Select:</p><pre><code class="language-text">Integration</code></pre><p>as the repository type.</p><hr><h1>🛠️ Manual Installation</h1><p>Clone the repository:</p><pre><code class="language-bash">git clone https://github.com/ChristophKomenda/pironman5-homeassistant.git</code></pre><p>Copy:</p><pre><code class="language-text">custom_components/pironman5</code></pre><p>to:</p><pre><code class="language-text">/config/custom_components/pironman5</code></pre><p>The resulting structure should look like:</p><pre><code class="language-text">/config
└── custom_components
    └── pironman5
        ├── __init__.py
        ├── binary_sensor.py
        ├── config_flow.py
        ├── const.py
        ├── coordinator.py
        ├── entity.py
        ├── light.py
        ├── number.py
        ├── oled.py
        ├── select.py
        ├── sensor.py
        ├── strings.json
        ├── switch.py
        └── manifest.json</code></pre><p>Restart Home Assistant afterwards.</p><p>Then open:</p><pre><code class="language-text">Settings
→ Devices &amp; services
→ Add Integration</code></pre><p>Search for:</p><pre><code class="language-text">Pironman 5</code></pre><hr><h1>⚙️ Configuration</h1><p>The integration uses the Home Assistant configuration flow.</p><p>During setup, configure:</p><ul><li><p>Pironman API host</p></li><li><p>Pironman API port</p></li></ul><h2>Default Configuration</h2><pre><code class="language-text">Host: 127.0.0.1
Port: 34001</code></pre><hr><h1>🏠 Home Assistant Entities</h1><p>The integration exposes the Pironman hardware through native Home Assistant entities.</p><p>The current integration provides:</p>
Platform | Entities
-- | --
Sensor | CPU Temperature, GPU Temperature, CPU Usage, CPU Frequency, Memory Usage, Memory Used, NVMe Usage, Network Download, Network Upload, Fan Speed
Binary Sensor | Fan Running
Select | Fan Mode, GPIO Fan LED, RGB Effect, OLED Rotation, OLED Page
Light | RGB
Number | RGB Effect Speed, OLED Sleep Timeout
Switch | OLED

<hr><h2>RGB Effect Speed</h2><p>Controls the speed of the selected RGB effect.</p><pre><code class="language-text">Minimum: 0
Maximum: 100
Step: 1
Unit: %</code></pre><p>Home Assistant presents this as a slider.</p><hr><h2>OLED Sleep Timeout</h2><p>Controls the OLED sleep timeout.</p><pre><code class="language-text">Minimum: 0
Maximum: 3600
Step: 1
Unit: seconds</code></pre><p>Home Assistant presents this as a numeric input.</p><hr><h1>🖥️ OLED Switch</h1><p>The integration exposes the OLED power state as a native Home Assistant <strong>Switch</strong>.</p><p>Entity name:</p><pre><code class="language-text">OLED</code></pre><p>Possible states:</p><pre><code class="language-text">ON
OFF</code></pre><h3>Turn On</h3><p>Turning the switch on enables the OLED display through the Pironman API.</p><h3>Turn Off</h3><p>Turning the switch off disables the OLED display through the Pironman API.</p><p>The integration refreshes its state after changing the OLED configuration.</p><hr><h1>🧩 Complete Entity Overview</h1><pre><code class="language-text">Pironman 5
│
├── Sensors
│   ├── CPU Temperature
│   ├── GPU Temperature
│   ├── CPU Usage
│   ├── CPU Frequency
│   ├── Memory Usage
│   ├── Memory Used
│   ├── NVMe Usage
│   ├── Network Download
│   ├── Network Upload
│   └── Fan Speed
│
├── Binary Sensor
│   └── Fan Running
│
├── Selects
│   ├── Fan Mode
│   ├── GPIO Fan LED
│   ├── RGB Effect
│   ├── OLED Rotation
│   └── OLED Page
│
├── Light
│   └── RGB
│
├── Numbers
│   ├── RGB Effect Speed
│   └── OLED Sleep Timeout
│
└── Switch
    └── OLED</code></pre><hr><h1>🔌 Local API</h1><p>The integration communicates with the local Pironman REST API.</p><p>Default API base:</p><pre><code class="language-text">http://&lt;host&gt;:34001/api/v1.0/</code></pre><p>Example:</p><pre><code class="language-text">http://127.0.0.1:34001/api/v1.0/</code></pre><p>No cloud connection is required.</p><hr><h1>🧪 Testing the API</h1><p>Before troubleshooting Home Assistant, test the API directly.</p><p>On the Raspberry Pi:</p><pre><code class="language-bash">curl http://127.0.0.1:34001/api/v1.0/get-data</code></pre><p>A successful response should contain:</p><pre><code class="language-json">{
  "status": true
}</code></pre><hr><h1>🐳 Home Assistant Container</h1><p>This integration is particularly useful with <strong>Home Assistant Container</strong>.</p><p>If Home Assistant and the Pironman service are running on the same Raspberry Pi and Home Assistant uses host networking, you can normally use:</p><pre><code class="language-text">Host: 127.0.0.1
Port: 34001</code></pre><p>Example:</p><pre><code class="language-text">Home Assistant Container
        │
        │ Host Network
        ▼
127.0.0.1:34001
        │
        ▼
Pironman REST API</code></pre><p>If Home Assistant runs in an isolated Docker network, <code>127.0.0.1</code> refers to the Home Assistant container itself.</p><p>In that case, use the Raspberry Pi's LAN address.</p><p>Example:</p><pre><code class="language-text">Host: 192.168.178.30
Port: 34001</code></pre><hr><h1>🔍 Checking the Pironman Service</h1><p>Check whether the Pironman service is running:</p><pre><code class="language-bash">systemctl status pironman5</code></pre><p>To start it:</p><pre><code class="language-bash">sudo systemctl start pironman5</code></pre><p>To enable it at boot:</p><pre><code class="language-bash">sudo systemctl enable pironman5</code></pre><hr><h1>🤖 Example Automations</h1><h2>Switch Fan to Performance Mode</h2><pre><code class="language-yaml">action:
  - service: select.select_option
    target:
      entity_id: select.pironman_5_fan_mode
    data:
      option: Performance</code></pre><hr><h2>Return to Balanced Mode</h2><pre><code class="language-yaml">action:
  - service: select.select_option
    target:
      entity_id: select.pironman_5_fan_mode
    data:
      option: Balanced</code></pre><hr><h2>Set RGB Color</h2><pre><code class="language-yaml">action:
  - service: light.turn_on
    target:
      entity_id: light.pironman_5_rgb
    data:
      brightness: 255
      rgb_color:
        - 255
        - 0
        - 0</code></pre><hr><h2>Select Rainbow Effect</h2><pre><code class="language-yaml">action:
  - service: select.select_option
    target:
      entity_id: select.pironman_5_rgb_effect
    data:
      option: Rainbow</code></pre><hr><h2>Change OLED Page</h2><pre><code class="language-yaml">action:
  - service: select.select_option
    target:
      entity_id: select.pironman_5_oled_page
    data:
      option: Performance</code></pre><hr><h2>Disable OLED</h2><pre><code class="language-yaml">action:
  - service: switch.turn_off
    target:
      entity_id: switch.pironman_5_oled</code></pre><blockquote><p><strong>Note:</strong> Entity IDs are examples. Use the actual entity IDs generated by your Home Assistant installation.</p></blockquote><hr><h1>📊 Dashboard Ideas</h1><p>The integration can be used to create a dedicated Pironman dashboard.</p><p>Suggested layout:</p><pre><code class="language-text">┌───────────────────────────────────────────┐
│              PIRONMAN 5 MAX              │
├───────────────────────────────────────────┤
│ CPU Temperature       GPU Temperature     │
│      48 °C                  44 °C          │
│                                           │
│ CPU Usage             Memory Usage        │
│       23 %                  38 %           │
│                                           │
│ NVMe Usage            Fan Speed           │
│       41 %                  72 %            │
├───────────────────────────────────────────┤
│ Fan Mode: Balanced                        │
│ RGB: ON                                   │
│ OLED: ON                                  │
└───────────────────────────────────────────┘</code></pre><p>The entities can also be combined with other Raspberry Pi integrations to create a complete local server dashboard.</p><hr><h1>🏗️ Architecture</h1><p>The integration is structured as a standard Home Assistant custom integration.</p><pre><code class="language-text">custom_components/pironman5/
│
├── __init__.py
├── binary_sensor.py
├── config_flow.py
├── const.py
├── coordinator.py
├── entity.py
├── light.py
├── number.py
├── oled.py
├── select.py
├── sensor.py
├── switch.py
│
├── manifest.json
│
├── translations/
│   └── de.json
│
└── brand/
    ├── icon.png
    └── icon@2x.png</code></pre><hr><h1>🔄 Data Coordinator</h1><p>The integration uses a central coordinator to communicate with the Pironman API.</p><p>Conceptually:</p><pre><code class="language-text">Pironman REST API
        │
        ▼
   Coordinator
        │
        ├── Sensors
        ├── Binary Sensor
        ├── Selects
        ├── RGB Light
        ├── Numbers
        └── OLED Switch</code></pre><p>This allows the entities to share the data retrieved from the local API.</p><hr><h1>🧱 Home Assistant Integration Type</h1><p>The integration is registered as:</p><pre><code class="language-text">integration_type: device</code></pre><p>and uses:</p><pre><code class="language-text">iot_class: local_polling</code></pre><p>The integration provides a configuration flow and supports a single configuration entry.</p><p>Current integration version:</p><pre><code class="language-text">1.0.3</code></pre><hr><h1>🔐 Privacy</h1><p>This integration is designed to operate locally.</p><p>It does not require:</p><ul><li><p>Cloud services</p></li><li><p>MQTT</p></li><li><p>External API servers</p></li><li><p>A SunFounder cloud account</p></li></ul><p>Communication takes place directly between Home Assistant and the local Pironman REST API.</p><pre><code class="language-text">Home Assistant
      │
      │ Local HTTP
      ▼
Pironman REST API</code></pre><p>No external service is required for normal operation.</p><hr><h1>⚠️ Known Limitations</h1><h2>Hardware Compatibility</h2><p>The integration has currently been tested with:</p><pre><code class="language-text">SunFounder Pironman 5 Max</code></pre><p>Other Pironman 5 variants may work if they expose compatible API functionality.</p><hr><h2>API Dependency</h2><p>The integration depends on the local Pironman REST API.</p><p>If SunFounder changes the API behaviour, some functionality may require updates.</p><hr><h2>Home Assistant Container Networking</h2><p>Home Assistant Container installations require particular attention to networking.</p><p>Especially:</p><pre><code class="language-text">127.0.0.1</code></pre><p>and:</p><pre><code class="language-text">localhost</code></pre><p>refer to the Home Assistant container when it uses its own network namespace.</p><p>If the Pironman service runs on the Raspberry Pi host, use the host's IP address or configure Home Assistant appropriately.</p><hr><h1>🧑‍💻 Development</h1><p>Clone the repository:</p><pre><code class="language-bash">git clone https://github.com/ChristophKomenda/pironman5-homeassistant.git</code></pre><p>Enter the repository:</p><pre><code class="language-bash">cd pironman5-homeassistant</code></pre><p>The Home Assistant integration is located at:</p><pre><code class="language-text">custom_components/pironman5</code></pre><hr><h1>🧪 Validation</h1><p>The repository contains GitHub Actions validation workflows.</p><p>A typical development workflow is:</p><pre><code class="language-text">1. Modify integration
       ↓
2. Test with Home Assistant
       ↓
3. Check Pironman API behaviour
       ↓
4. Run validation
       ↓
5. Commit changes
       ↓
6. Push to GitHub</code></pre><hr><h1>📁 Repository Structure</h1><pre><code class="language-text">pironman5-homeassistant/
│
├── .github/
│   └── workflows/
│
├── custom_components/
│   └── pironman5/
│       ├── brand/
│       ├── translations/
│       ├── __init__.py
│       ├── binary_sensor.py
│       ├── config_flow.py
│       ├── const.py
│       ├── coordinator.py
│       ├── entity.py
│       ├── light.py
│       ├── number.py
│       ├── oled.py
│       ├── select.py
│       ├── sensor.py
│       ├── switch.py
│       ├── hacs.json
│       └── manifest.json
│
├── hacs.json
├── LICENSE
└── README.md</code></pre><hr><h1>🤝 Contributing</h1><p>Contributions are welcome.</p><p>If you find a bug, please provide:</p><ul><li><p>Pironman model</p></li><li><p>Home Assistant version</p></li><li><p>Installation type</p></li><li><p>Pironman software version</p></li><li><p>Integration version</p></li><li><p>Relevant logs</p></li><li><p>API response where applicable</p></li><li><p>Steps to reproduce the problem</p></li></ul><p>Before opening an issue, verify that the local Pironman API is responding:</p><pre><code class="language-bash">curl http://127.0.0.1:34001/api/v1.0/get-data</code></pre><hr><h1>🐛 Troubleshooting</h1><h2>Integration Cannot Connect</h2><p>Check the following.</p><h3>1. Is Pironman running?</h3><pre><code class="language-bash">systemctl status pironman5</code></pre><h3>2. Is port 34001 listening?</h3><pre><code class="language-bash">sudo ss -ltnp | grep 34001</code></pre><h3>3. Does the API respond?</h3><pre><code class="language-bash">curl http://127.0.0.1:34001/api/v1.0/get-data</code></pre><h3>4. Is the correct host configured?</h3><p>If Home Assistant and Pironman run on the same host using host networking:</p><pre><code class="language-text">127.0.0.1</code></pre><p>may be correct.</p><p>If they use separate network namespaces, use the Raspberry Pi's LAN address instead.</p><p>Example:</p><pre><code class="language-text">192.168.178.30</code></pre><hr><h1>🌈 RGB Control Does Not Work</h1><p>Check:</p><ol><li><p>RGB functionality is enabled in the Pironman configuration.</p></li><li><p>The Pironman service is running.</p></li><li><p>The API is reachable.</p></li><li><p>The RGB hardware is correctly connected.</p></li></ol><p>Test the API before troubleshooting Home Assistant.</p><hr><h1>🖥️ OLED Does Not Respond</h1><p>The OLED functionality is intended for the <strong>Pironman 5 Max</strong>.</p><p>Check:</p><ul><li><p>The device is a Pironman 5 Max.</p></li><li><p>The Pironman service is running.</p></li><li><p>The API responds.</p></li><li><p>The configured API host is correct.</p></li><li><p>Port <code>34001</code> is reachable.</p></li></ul><hr><h1>🌀 Fan Control Does Not Work</h1><p>Check:</p><pre><code class="language-bash">systemctl status pironman5</code></pre><p>Then test:</p><pre><code class="language-bash">curl http://127.0.0.1:34001/api/v1.0/get-data</code></pre><p>If the API works but fan control does not, check the Pironman software configuration and verify that the fan hardware is correctly detected.</p><hr><h1>🐳 Container Networking Problems</h1><p>One of the most common problems with Home Assistant Container is misunderstanding <code>localhost</code>.</p><p>Inside a container:</p><pre><code class="language-text">127.0.0.1</code></pre><p>means:</p><pre><code class="language-text">the container itself</code></pre><p>It does not necessarily mean:</p><pre><code class="language-text">the Raspberry Pi host</code></pre><p>If Pironman runs on the host, consider using the Raspberry Pi's LAN address:</p><pre><code class="language-text">192.168.x.x</code></pre><p>or use host networking for Home Assistant.</p><hr><h1>📜 License</h1><p>This project is released under the:</p><p><strong>MIT License</strong></p><p>See the <code>LICENSE</code> file in the repository for the complete license text.</p><hr><h1>🔗 Links</h1><h2>Repository</h2><p><a href="https://github.com/ChristophKomenda/pironman5-homeassistant">https://github.com/ChristophKomenda/pironman5-homeassistant</a></p><h2>Issues</h2><p><a href="https://github.com/ChristophKomenda/pironman5-homeassistant/issues">https://github.com/ChristophKomenda/pironman5-homeassistant/issues</a></p><h2>Documentation</h2><p><a href="https://github.com/ChristophKomenda/pironman5-homeassistant">https://github.com/ChristophKomenda/pironman5-homeassistant</a></p><hr><h1>⭐ Support the Project</h1><p>If this integration is useful to you:</p><ul><li><p>⭐ Star the repository</p></li><li><p>🐛 Report bugs</p></li><li><p>💡 Suggest improvements</p></li><li><p>🔧 Contribute code</p></li><li><p>📖 Improve the documentation</p></li></ul><p>Every contribution helps improve local Pironman support for Home Assistant.</p><hr><h1>🚀 Quick Start</h1><p>For experienced users:</p><pre><code class="language-text">1. Install Pironman software
        ↓
2. Make sure port 34001 is available
        ↓
3. Install Pironman 5 through HACS
        ↓
4. Restart Home Assistant
        ↓
5. Settings → Devices &amp; services
        ↓
6. Add "Pironman 5"
        ↓
7. Enter API host
        ↓
8. Enter port 34001
        ↓
9. Finish setup
        ↓
10. Monitor and control Pironman locally</code></pre><hr><h1>💙 Project Philosophy</h1><p>The goal of this project is simple:</p><blockquote><p><strong>Bring local Pironman 5 and Pironman 5 Max hardware monitoring and control to Home Assistant without requiring cloud services.</strong></p></blockquote><p>The integration uses the existing local Pironman API and exposes the available hardware functionality through native Home Assistant entities.</p><pre><code class="language-text">LOCAL
PRIVATE
OPEN
HOME ASSISTANT</code></pre><hr><p><strong>Pironman 5 Home Assistant</strong></p><p><em>Local control for your Raspberry Pi.</em></p></body></html><!--EndFragment-->
</body>
</html>Klar 😄 Ich gebe dir die **komplette aktuelle Wiki-Datei als einen einzigen Markdown-Block**, inklusive der korrigierten Entity-Dokumentation. So kannst du sie direkt als z. B. `Wiki.md` einfügen.

# Pironman 5 Home Assistant

A local Home Assistant custom integration for the **SunFounder Pironman 5 and Pironman 5 Max**.

This integration connects Home Assistant directly to the local Pironman REST API.

**No MQTT broker, cloud service or additional software is required.**

---

## 📖 Table of Contents

* [[Overview](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-overview)](#-overview)
* [[Features](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-features)](#-features)
* [[Supported Hardware](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-supported-hardware)](#-supported-hardware)
* [[Requirements](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-requirements)](#-requirements)
* [[Installation](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-installation)](#-installation)

  * [[HACS](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#hacs)](#hacs)
  * [[Manual Installation](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#manual-installation)](#manual-installation)
* [[Configuration](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-configuration)](#-configuration)
* [[Home Assistant Entities](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-home-assistant-entities)](#-home-assistant-entities)

  * [[Sensors](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#sensors)](#sensors)
  * [[Binary Sensor](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#binary-sensor)](#binary-sensor)
  * [[Select Entities](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#select-entities)](#select-entities)
  * [[RGB Light](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#rgb-light)](#rgb-light)
  * [[Number Entities](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#number-entities)](#number-entities)
  * [[OLED Switch](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#oled-switch)](#oled-switch)
* [[Local API](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-local-api)](#-local-api)
* [[Home Assistant Container](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-home-assistant-container)](#-home-assistant-container)
* [[Example Automations](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-example-automations)](#-example-automations)
* [[Dashboard Ideas](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-dashboard-ideas)](#-dashboard-ideas)
* [[Architecture](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-architecture)](#-architecture)
* [[Privacy](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-privacy)](#-privacy)
* [[Known Limitations](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-known-limitations)](#-known-limitations)
* [[Development](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-development)](#-development)
* [[Contributing](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-contributing)](#-contributing)
* [[Troubleshooting](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-troubleshooting)](#-troubleshooting)
* [[License](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-license)](#-license)
* [[Links](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-links)](#-links)
* [[Quick Start](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-quick-start)](#-quick-start)
* [[Project Philosophy](https://github.com/ChristophKomenda/pironman5-homeassistant-container/wiki/_new#-project-philosophy)](#-project-philosophy)

---

# 🔎 Overview

The **Pironman 5 Home Assistant** integration allows Home Assistant to monitor and control a SunFounder Pironman 5 locally.

It was created primarily for **Home Assistant Container** installations, where the official SunFounder Home Assistant integration may not provide the required functionality.

Instead of relying on a cloud service, the integration communicates directly with the Pironman software running on the Raspberry Pi.

### Communication Flow

```text
Home Assistant
      │
      │ HTTP / REST
      ▼
Pironman 5 Integration
      │
      │ Local Network
      ▼
Pironman REST API
      │
      ▼
SunFounder Pironman 5 / 5 Max
```

Everything stays on the local network.

---

# ✨ Features

## 📊 Monitoring

The integration provides monitoring for:

* CPU temperature
* GPU temperature
* CPU usage
* CPU frequency
* Memory usage
* Memory used
* NVMe usage
* Network download speed
* Network upload speed
* Fan speed
* Fan running status

These values can be used in:

* Home Assistant dashboards
* Automations
* Notifications
* Statistics
* System monitoring
* Long-term performance analysis

---

## 🌀 Fan Control

The Pironman fan can be controlled directly from Home Assistant.

Supported fan modes:

* `Always On`
* `Performance`
* `Cool`
* `Balanced`
* `Quiet`

The fan mode is exposed as a Home Assistant **Select** entity.

---

## 💡 GPIO Fan LED

The GPIO fan LED can be controlled directly from Home Assistant.

Available modes:

* `On`
* `Off`
* `Follow`

The `Follow` mode allows the LED behaviour to follow the fan state according to the Pironman configuration.

---

## 🌈 RGB Control

The Pironman RGB lighting can be controlled directly from Home Assistant.

Supported functions include:

* RGB on/off
* Brightness
* RGB color
* RGB effect
* RGB effect speed

Supported effects:

* `Solid`
* `Breathing`
* `Flow`
* `Flow Reverse`
* `Rainbow`
* `Rainbow Reverse`
* `Hue Cycle`

---

## 🖥️ OLED Control

The integration supports local control of the **Pironman 5 Max OLED display**.

Supported functions include:

* Enable / disable OLED
* OLED rotation
* OLED sleep timeout
* OLED page selection
* Local control
* Automatic state synchronization

Supported rotations:

```text
0°
180°
```

Available OLED pages:

* `Mix`
* `Performance`
* `IPs`
* `Disk`

---

# 🧩 Supported Hardware

The integration is designed for:

* SunFounder Pironman 5
* SunFounder Pironman 5 Max

### Tested Hardware

Currently tested with:

**SunFounder Pironman 5 Max**

Other Pironman 5 variants may work if they provide the same compatible local REST API.

---

# 📋 Requirements

You need:

* Home Assistant
* SunFounder Pironman 5 or Pironman 5 Max
* Pironman software
* Pironman local REST API
* Pironman Dashboard/API running on port `34001`

The integration does **not** require:

* MQTT
* A cloud account
* A cloud API
* Additional bridge software

---

# 📦 Installation

## HACS

The recommended installation method is **HACS**.

If the integration is available in the HACS default repository:

1. Open **HACS**
2. Select **Integrations**
3. Search for:

```text
Pironman 5
```

4. Install the integration
5. Restart Home Assistant
6. Go to:

```text
Settings
→ Devices & services
→ Add Integration
```

7. Search for:

```text
Pironman 5
```

8. Enter the Pironman API host
9. Enter the API port

### Custom Repository

If the integration is not yet available in the HACS default repository, add the repository manually:

```text
https://github.com/ChristophKomenda/pironman5-homeassistant
```

Select:

```text
Integration
```

as the repository type.

---

# 🛠️ Manual Installation

Clone the repository:

```bash
git clone https://github.com/ChristophKomenda/pironman5-homeassistant.git
```

Copy:

```text
custom_components/pironman5
```

to:

```text
/config/custom_components/pironman5
```

The resulting structure should look like:

```text
/config
└── custom_components
    └── pironman5
        ├── __init__.py
        ├── binary_sensor.py
        ├── config_flow.py
        ├── const.py
        ├── coordinator.py
        ├── entity.py
        ├── light.py
        ├── number.py
        ├── oled.py
        ├── select.py
        ├── sensor.py
        ├── strings.json
        ├── switch.py
        └── manifest.json
```

Restart Home Assistant afterwards.

Then open:

```text
Settings
→ Devices & services
→ Add Integration
```

Search for:

```text
Pironman 5
```

---

# ⚙️ Configuration

The integration uses the Home Assistant configuration flow.

During setup, configure:

* Pironman API host
* Pironman API port

## Default Configuration

```text
Host: 127.0.0.1
Port: 34001
```

---

# 🏠 Home Assistant Entities

The integration exposes the Pironman hardware through native Home Assistant entities.

The current integration provides:

| Platform          | Entities                                                                                                                                       |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sensor**        | CPU Temperature, GPU Temperature, CPU Usage, CPU Frequency, Memory Usage, Memory Used, NVMe Usage, Network Download, Network Upload, Fan Speed |
| **Binary Sensor** | Fan Running                                                                                                                                    |
| **Select**        | Fan Mode, GPIO Fan LED, RGB Effect, OLED Rotation, OLED Page                                                                                   |
| **Light**         | RGB                                                                                                                                            |
| **Number**        | RGB Effect Speed, OLED Sleep Timeout                                                                                                           |
| **Switch**        | OLED                                                                                                                                           |

The exact entity IDs generated by Home Assistant may differ depending on the device name and Home Assistant configuration.

---

# 📊 Sensors

The integration currently provides **10 sensor entities**.

| Sensor               | Unit | Description                    |
| -------------------- | ---- | ------------------------------ |
| **CPU Temperature**  | °C   | Current CPU temperature        |
| **GPU Temperature**  | °C   | Current GPU temperature        |
| **CPU Usage**        | %    | Current CPU utilization        |
| **CPU Frequency**    | MHz  | Current CPU frequency          |
| **Memory Usage**     | %    | Current memory utilization     |
| **Memory Used**      | B    | Current amount of used memory  |
| **NVMe Usage**       | %    | Usage of `/dev/nvme0n1`        |
| **Network Download** | B/s  | Current network download speed |
| **Network Upload**   | B/s  | Current network upload speed   |
| **Fan Speed**        | %    | Current PWM fan speed          |

---

## CPU Temperature

Reports the current CPU temperature in degrees Celsius.

```text
Name: CPU Temperature
Unit: °C
Device Class: Temperature
```

---

## GPU Temperature

Reports the current GPU temperature in degrees Celsius.

```text
Name: GPU Temperature
Unit: °C
Device Class: Temperature
```

---

## CPU Usage

Reports current CPU utilization.

```text
Name: CPU Usage
Unit: %
```

---

## CPU Frequency

Reports the current CPU frequency.

```text
Name: CPU Frequency
Unit: MHz
```

---

## Memory Usage

Reports the percentage of system memory currently in use.

```text
Name: Memory Usage
Unit: %
```

---

## Memory Used

Reports the amount of system memory currently used.

```text
Name: Memory Used
Unit: B
Device Class: Data Size
```

---

## NVMe Usage

Reports the storage utilization of:

```text
/dev/nvme0n1
```

```text
Name: NVMe Usage
Unit: %
```

---

## Network Download

Reports the current network download rate.

```text
Name: Network Download
Unit: B/s
Device Class: Data Rate
```

---

## Network Upload

Reports the current network upload rate.

```text
Name: Network Upload
Unit: B/s
Device Class: Data Rate
```

---

## Fan Speed

Reports the current PWM fan speed.

```text
Name: Fan Speed
Unit: %
```

---

# 🟢 Binary Sensor

The integration provides one binary sensor.

## Fan Running

```text
Name: Fan Running
Device Class: Running
```

Possible states:

```text
ON  → Fan running
OFF → Fan not running
```

The state is derived from the Pironman API's:

```text
gpio_fan_state
```

value.

---

# 🎛️ Select Entities

The integration provides five Select entities.

| Entity            | Available Options                                                         |
| ----------------- | ------------------------------------------------------------------------- |
| **Fan Mode**      | Always On, Performance, Cool, Balanced, Quiet                             |
| **GPIO Fan LED**  | On, Off, Follow                                                           |
| **RGB Effect**    | Solid, Breathing, Flow, Flow Reverse, Rainbow, Rainbow Reverse, Hue Cycle |
| **OLED Rotation** | 0°, 180°                                                                  |
| **OLED Page**     | Mix, Performance, IPs, Disk                                               |

---

## 🌀 Fan Mode

The **Fan Mode** select controls the operating mode of the Pironman fan.

Available options:

```text
Always On
Performance
Cool
Balanced
Quiet
```

Internally these correspond to:

| Home Assistant Option | Pironman Value |
| --------------------- | -------------: |
| Always On             |              0 |
| Performance           |              1 |
| Cool                  |              2 |
| Balanced              |              3 |
| Quiet                 |              4 |

---

## 💡 GPIO Fan LED

The **GPIO Fan LED** select controls the LED associated with the Pironman fan.

Available options:

```text
On
Off
Follow
```

### On

The LED is enabled.

### Off

The LED is disabled.

### Follow

The LED follows the fan state according to the Pironman configuration.

---

## 🌈 RGB Effect

The **RGB Effect** select provides a dedicated way to select the RGB lighting effect.

Available options:

```text
Solid
Breathing
Flow
Flow Reverse
Rainbow
Rainbow Reverse
Hue Cycle
```

---

## 🔄 OLED Rotation

The **OLED Rotation** select controls the orientation of the Pironman OLED display.

Available options:

```text
0°
180°
```

---

## 🖥️ OLED Page

The **OLED Page** select controls the primary page displayed on the Pironman 5 Max OLED.

Available options:

```text
Mix
Performance
IPs
Disk
```

The integration changes the primary OLED page while preserving the remaining page configuration returned by the Pironman API.

---

# 💡 RGB Light

The integration exposes the Pironman RGB system as a native Home Assistant **Light** entity.

Entity name:

```text
RGB
```

Supported color mode:

```text
RGB
```

The RGB Light supports:

* On / Off
* Brightness
* RGB color
* RGB effect

---

## Brightness

Home Assistant represents brightness from:

```text
0–255
```

The Pironman API uses:

```text
0–100 %
```

The integration automatically converts between these ranges.

---

## RGB Color

Home Assistant provides RGB color values.

Example:

```text
Home Assistant
RGB(255, 0, 0)
        ↓
Pironman API
#ff0000
```

---

## RGB Effects

The RGB Light exposes:

```text
solid
breathing
flow
flow_reverse
rainbow
rainbow_reverse
hue_cycle
```

The dedicated **RGB Effect** select entity provides the same effects using human-readable names.

---

# 🎚️ Number Entities

The integration provides two Number entities.

| Entity                 | Minimum | Maximum | Step | Unit |
| ---------------------- | ------: | ------: | ---: | ---- |
| **RGB Effect Speed**   |       0 |     100 |    1 | %    |
| **OLED Sleep Timeout** |       0 |    3600 |    1 | s    |

---

## RGB Effect Speed

Controls the speed of the selected RGB effect.

```text
Minimum: 0
Maximum: 100
Step: 1
Unit: %
```

Home Assistant presents this as a slider.

---

## OLED Sleep Timeout

Controls the OLED sleep timeout.

```text
Minimum: 0
Maximum: 3600
Step: 1
Unit: seconds
```

Home Assistant presents this as a numeric input.

---

# 🖥️ OLED Switch

The integration exposes the OLED power state as a native Home Assistant **Switch**.

Entity name:

```text
OLED
```

Possible states:

```text
ON
OFF
```

### Turn On

Turning the switch on enables the OLED display through the Pironman API.

### Turn Off

Turning the switch off disables the OLED display through the Pironman API.

The integration refreshes its state after changing the OLED configuration.

---

# 🧩 Complete Entity Overview

```text
Pironman 5
│
├── Sensors
│   ├── CPU Temperature
│   ├── GPU Temperature
│   ├── CPU Usage
│   ├── CPU Frequency
│   ├── Memory Usage
│   ├── Memory Used
│   ├── NVMe Usage
│   ├── Network Download
│   ├── Network Upload
│   └── Fan Speed
│
├── Binary Sensor
│   └── Fan Running
│
├── Selects
│   ├── Fan Mode
│   ├── GPIO Fan LED
│   ├── RGB Effect
│   ├── OLED Rotation
│   └── OLED Page
│
├── Light
│   └── RGB
│
├── Numbers
│   ├── RGB Effect Speed
│   └── OLED Sleep Timeout
│
└── Switch
    └── OLED
```

---

# 🔌 Local API

The integration communicates with the local Pironman REST API.

Default API base:

```text
http://<host>:34001/api/v1.0/
```

Example:

```text
http://127.0.0.1:34001/api/v1.0/
```

No cloud connection is required.

---

# 🧪 Testing the API

Before troubleshooting Home Assistant, test the API directly.

On the Raspberry Pi:

```bash
curl http://127.0.0.1:34001/api/v1.0/get-data
```

A successful response should contain:

```json
{
  "status": true
}
```

---

# 🐳 Home Assistant Container

This integration is particularly useful with **Home Assistant Container**.

If Home Assistant and the Pironman service are running on the same Raspberry Pi and Home Assistant uses host networking, you can normally use:

```text
Host: 127.0.0.1
Port: 34001
```

Example:

```text
Home Assistant Container
        │
        │ Host Network
        ▼
127.0.0.1:34001
        │
        ▼
Pironman REST API
```

If Home Assistant runs in an isolated Docker network, `127.0.0.1` refers to the Home Assistant container itself.

In that case, use the Raspberry Pi's LAN address.

Example:

```text
Host: 192.168.178.30
Port: 34001
```

---

# 🔍 Checking the Pironman Service

Check whether the Pironman service is running:

```bash
systemctl status pironman5
```

To start it:

```bash
sudo systemctl start pironman5
```

To enable it at boot:

```bash
sudo systemctl enable pironman5
```

---

# 🤖 Example Automations

## Switch Fan to Performance Mode

```yaml
action:
  - service: select.select_option
    target:
      entity_id: select.pironman_5_fan_mode
    data:
      option: Performance
```

---

## Return to Balanced Mode

```yaml
action:
  - service: select.select_option
    target:
      entity_id: select.pironman_5_fan_mode
    data:
      option: Balanced
```

---

## Set RGB Color

```yaml
action:
  - service: light.turn_on
    target:
      entity_id: light.pironman_5_rgb
    data:
      brightness: 255
      rgb_color:
        - 255
        - 0
        - 0
```

---

## Select Rainbow Effect

```yaml
action:
  - service: select.select_option
    target:
      entity_id: select.pironman_5_rgb_effect
    data:
      option: Rainbow
```

---

## Change OLED Page

```yaml
action:
  - service: select.select_option
    target:
      entity_id: select.pironman_5_oled_page
    data:
      option: Performance
```

---

## Disable OLED

```yaml
action:
  - service: switch.turn_off
    target:
      entity_id: switch.pironman_5_oled
```

> **Note:** Entity IDs are examples. Use the actual entity IDs generated by your Home Assistant installation.

---

# 📊 Dashboard Ideas

The integration can be used to create a dedicated Pironman dashboard.

Suggested layout:

```text
┌───────────────────────────────────────────┐
│              PIRONMAN 5 MAX              │
├───────────────────────────────────────────┤
│ CPU Temperature       GPU Temperature     │
│      48 °C                  44 °C          │
│                                           │
│ CPU Usage             Memory Usage        │
│       23 %                  38 %           │
│                                           │
│ NVMe Usage            Fan Speed           │
│       41 %                  72 %            │
├───────────────────────────────────────────┤
│ Fan Mode: Balanced                        │
│ RGB: ON                                   │
│ OLED: ON                                  │
└───────────────────────────────────────────┘
```

The entities can also be combined with other Raspberry Pi integrations to create a complete local server dashboard.

---

# 🏗️ Architecture

The integration is structured as a standard Home Assistant custom integration.

```text
custom_components/pironman5/
│
├── __init__.py
├── binary_sensor.py
├── config_flow.py
├── const.py
├── coordinator.py
├── entity.py
├── light.py
├── number.py
├── oled.py
├── select.py
├── sensor.py
├── switch.py
│
├── manifest.json
│
├── translations/
│   └── de.json
│
└── brand/
    ├── icon.png
    └── icon@2x.png
```

---

# 🔄 Data Coordinator

The integration uses a central coordinator to communicate with the Pironman API.

Conceptually:

```text
Pironman REST API
        │
        ▼
   Coordinator
        │
        ├── Sensors
        ├── Binary Sensor
        ├── Selects
        ├── RGB Light
        ├── Numbers
        └── OLED Switch
```

This allows the entities to share the data retrieved from the local API.

---

# 🧱 Home Assistant Integration Type

The integration is registered as:

```text
integration_type: device
```

and uses:

```text
iot_class: local_polling
```

The integration provides a configuration flow and supports a single configuration entry.

Current integration version:

```text
1.0.3
```

---

# 🔐 Privacy

This integration is designed to operate locally.

It does not require:

* Cloud services
* MQTT
* External API servers
* A SunFounder cloud account

Communication takes place directly between Home Assistant and the local Pironman REST API.

```text
Home Assistant
      │
      │ Local HTTP
      ▼
Pironman REST API
```

No external service is required for normal operation.

---

# ⚠️ Known Limitations

## Hardware Compatibility

The integration has currently been tested with:

```text
SunFounder Pironman 5 Max
```

Other Pironman 5 variants may work if they expose compatible API functionality.

---

## API Dependency

The integration depends on the local Pironman REST API.

If SunFounder changes the API behaviour, some functionality may require updates.

---

## Home Assistant Container Networking

Home Assistant Container installations require particular attention to networking.

Especially:

```text
127.0.0.1
```

and:

```text
localhost
```

refer to the Home Assistant container when it uses its own network namespace.

If the Pironman service runs on the Raspberry Pi host, use the host's IP address or configure Home Assistant appropriately.

---

# 🧑‍💻 Development

Clone the repository:

```bash
git clone https://github.com/ChristophKomenda/pironman5-homeassistant.git
```

Enter the repository:

```bash
cd pironman5-homeassistant
```

The Home Assistant integration is located at:

```text
custom_components/pironman5
```

---

# 🧪 Validation

The repository contains GitHub Actions validation workflows.

A typical development workflow is:

```text
1. Modify integration
       ↓
2. Test with Home Assistant
       ↓
3. Check Pironman API behaviour
       ↓
4. Run validation
       ↓
5. Commit changes
       ↓
6. Push to GitHub
```

---

# 📁 Repository Structure

```text
pironman5-homeassistant/
│
├── .github/
│   └── workflows/
│
├── custom_components/
│   └── pironman5/
│       ├── brand/
│       ├── translations/
│       ├── __init__.py
│       ├── binary_sensor.py
│       ├── config_flow.py
│       ├── const.py
│       ├── coordinator.py
│       ├── entity.py
│       ├── light.py
│       ├── number.py
│       ├── oled.py
│       ├── select.py
│       ├── sensor.py
│       ├── switch.py
│       ├── hacs.json
│       └── manifest.json
│
├── hacs.json
├── LICENSE
└── README.md
```

---

# 🤝 Contributing

Contributions are welcome.

If you find a bug, please provide:

* Pironman model
* Home Assistant version
* Installation type
* Pironman software version
* Integration version
* Relevant logs
* API response where applicable
* Steps to reproduce the problem

Before opening an issue, verify that the local Pironman API is responding:

```bash
curl http://127.0.0.1:34001/api/v1.0/get-data
```

---

# 🐛 Troubleshooting

## Integration Cannot Connect

Check the following.

### 1. Is Pironman running?

```bash
systemctl status pironman5
```

### 2. Is port 34001 listening?

```bash
sudo ss -ltnp | grep 34001
```

### 3. Does the API respond?

```bash
curl http://127.0.0.1:34001/api/v1.0/get-data
```

### 4. Is the correct host configured?

If Home Assistant and Pironman run on the same host using host networking:

```text
127.0.0.1
```

may be correct.

If they use separate network namespaces, use the Raspberry Pi's LAN address instead.

Example:

```text
192.168.178.30
```

---

# 🌈 RGB Control Does Not Work

Check:

1. RGB functionality is enabled in the Pironman configuration.
2. The Pironman service is running.
3. The API is reachable.
4. The RGB hardware is correctly connected.

Test the API before troubleshooting Home Assistant.

---

# 🖥️ OLED Does Not Respond

The OLED functionality is intended for the **Pironman 5 Max**.

Check:

* The device is a Pironman 5 Max.
* The Pironman service is running.
* The API responds.
* The configured API host is correct.
* Port `34001` is reachable.

---

# 🌀 Fan Control Does Not Work

Check:

```bash
systemctl status pironman5
```

Then test:

```bash
curl http://127.0.0.1:34001/api/v1.0/get-data
```

If the API works but fan control does not, check the Pironman software configuration and verify that the fan hardware is correctly detected.

---

# 🐳 Container Networking Problems

One of the most common problems with Home Assistant Container is misunderstanding `localhost`.

Inside a container:

```text
127.0.0.1
```

means:

```text
the container itself
```

It does not necessarily mean:

```text
the Raspberry Pi host
```

If Pironman runs on the host, consider using the Raspberry Pi's LAN address:

```text
192.168.x.x
```

or use host networking for Home Assistant.

---

# 📜 License

This project is released under the:

**MIT License**

See the `LICENSE` file in the repository for the complete license text.

---

# 🔗 Links

## Repository

[https://github.com/ChristophKomenda/pironman5-homeassistant](https://github.com/ChristophKomenda/pironman5-homeassistant)

## Issues

[https://github.com/ChristophKomenda/pironman5-homeassistant/issues](https://github.com/ChristophKomenda/pironman5-homeassistant/issues)

## Documentation

[https://github.com/ChristophKomenda/pironman5-homeassistant](https://github.com/ChristophKomenda/pironman5-homeassistant)

---

# ⭐ Support the Project

If this integration is useful to you:

* ⭐ Star the repository
* 🐛 Report bugs
* 💡 Suggest improvements
* 🔧 Contribute code
* 📖 Improve the documentation

Every contribution helps improve local Pironman support for Home Assistant.

---

# 🚀 Quick Start

For experienced users:

```text
1. Install Pironman software
        ↓
2. Make sure port 34001 is available
        ↓
3. Install Pironman 5 through HACS
        ↓
4. Restart Home Assistant
        ↓
5. Settings → Devices & services
        ↓
6. Add "Pironman 5"
        ↓
7. Enter API host
        ↓
8. Enter port 34001
        ↓
9. Finish setup
        ↓
10. Monitor and control Pironman locally
```

---

# 💙 Project Philosophy

The goal of this project is simple:

> **Bring local Pironman 5 and Pironman 5 Max hardware monitoring and control to Home Assistant without requiring cloud services.**

The integration uses the existing local Pironman API and exposes the available hardware functionality through native Home Assistant entities.

```text
LOCAL
PRIVATE
OPEN
HOME ASSISTANT
```

---

**Pironman 5 Home Assistant**

*Local control for your Raspberry Pi.*