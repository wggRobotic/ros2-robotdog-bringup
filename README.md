# ROS2 Robotdog Bringup

Dieses Repository enthält ein Docker Compose Setup, mit dem alle zuvor erstellten ROS2 Nodes als Container orchestriert und gemeinsam gestartet werden können. Ziel ist es, einen vollständigen Roboter-Stack einfach zu deployen und zu testen.

## Inhalt und Zielsetzung

- **Systemintegration:** Zusammenführen aller Nodes zu einem funktionierenden Gesamtsystem.
- **Docker Compose:** Einsatz von Docker Compose zur Verwaltung mehrerer Container.
- **Lehrinhalt:** Einführung in containerbasierte Orchestrierung und Parametrisierung komplexer Systeme.

## Hintergrundwissen

- **Docker Compose:** Grundlagen zur Definition und Steuerung von Multi-Container-Anwendungen.
- **ROS2 Netzwerke:** Wie ROS2-Nodes über das Netzwerk kommunizieren, insbesondere in containerisierten Umgebungen.
- **Systembringup:** Praktische Tipps und Tricks zum Debuggen und Konfigurieren eines verteilten Systems.

## Voraussetzungen

- Docker und Docker Compose installiert
- Verständnis der Grundlagen von ROS2 und Docker
- Interesse an Systemintegration und Multi-Container-Deployments

Die Ordnerstruktur zur Referenzierung der Docker-Compose.yaml gegenüber der jeweiligen dockerfiles erfordert folgende Abhängigkeit:

```
├── robotdog-bringup/
│   └── docker-compose.yaml 
├── ros2-imu-node/
│   └── dockerfile
├── ros2-joy-node/
│   └── dockerfile
├── ros2-joy-to-vel-node/
│   └── dockerfile 
├── ros2-virtual-foot-contact-node/
│   └── dockerfile 
├── ros2-state-estimator-node/
│   └── dockerfile
├── ros2-gait-scheduler-node/
│   └── dockerfile
├── ros2-trajectory-planner-node/
│   └── dockerfile
├── ros2-mpc-controller-node/
│   └── dockerfile 
├── ros2-inverse-kinematics-node/
│   └── dockerfile 
├── ros2-waveshare-servo-driver-node/
│   └── dockerfile
└── ros2-raspberry-pi-cam-node/
    └── dockerfile
```

## Aufbau der Docker Compose Datei

- **Services:** Definition der 12 einzelnen ROS2 Nodes als eigene Container.
- **Netzwerk:** Konfiguration eines gemeinsamen Netzwerks, damit sich die Container gegenseitig finden.
- **Parameter:** Möglichkeit, Umgebungsvariablen und Konfigurationsparameter global oder pro Service zu definieren.

## Wie starte ich das System?

1. Repository klonen:
    ```bash
    git clone https://github.com/wggRobotic/ros2-robotdog-bringup.git
    cd ros2-robotdog-bringup
2. Docker Compose starten:
    ```bash
    docker-compose up
3. Docker Compose starten und dabei Images aktualisieren:
    ```bash
    docker-compose up --build

## Wie richte ich PenGUIn ein?
Um PenGUIn einzurichten kann zunächst einmal die offizielle [Anleitung](https://github.com/wggRobotic/PenGUIn#Installation) befolgt werden. Anschließend kann unsere gemeinsame Konfiguration aus `penGUIn-config` nach `/config` kopiert werden. Für weitere Informationen kann auch hier in der [Dokumentation](https://github.com/wggRobotic/PenGUIn#Configuration) nachgelesen werden.
Letztlich sollte die Struktur dann so aussehen:
```
robotdog-bringup/
├── ...
├── PenGUIn-v2.1.0-packages/
|   └── ...
└── PenGUIn-v2.1.0-linux/
    ├── config/
    |   └── ...
    └── ...
```
Um das Frontend zu starten muss man vorher innerhalb von `PenGUIn-v2.1.0-packages/` den WebSocket Server und die Control Node starten:
```
source install/setup.bash
ros2 launch rosbridge_server rosbridge_websocket_launch.xml
ros2 run penguin_controll_package penGUIn_controller
```
Dann kann man in `PenGUIn-v2.1.0-linux` die UI mit Doppelklick auf `penGUIn` starten.
*Anmerkung: Man kann sich hier vielleicht auch mal ein gemeinsames Skript erstellen, welches diese 4 Schritte automatisch macht, sodass man nicht so viel manuell tippen muss.*
