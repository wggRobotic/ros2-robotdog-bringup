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