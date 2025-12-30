# TP24 - Smart Home: Angular + Spring Boot + Docker

<div align="center">

# 🏠 Smart Home Dashboard

```
    ╭────────────────────────────────────────╮
    │  💡 Lights   🌡️ Temp   🔒 Security    │
    │    ON          22°C       ARMED        │
    │                                        │
    │  📊 Real-time IoT Dashboard           │
    ╰────────────────────────────────────────╯
```

**Application Full-Stack pour la domotique**

</div>

---

## 🛠️ Stack Technique

| Couche | Technologie |
|--------|-------------|
| Frontend | Angular 17 |
| Backend | Spring Boot 3 |
| Database | MySQL 8 |
| Container | Docker Compose |
| UI | Angular Material |

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    DOCKER COMPOSE                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐          │
│  │ Angular │ ──► │ Spring  │ ──► │  MySQL  │          │
│  │  :4200  │     │  :8080  │     │  :3306  │          │
│  └─────────┘     └─────────┘     └─────────┘          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## 📁 Structure

```
TP24/
├── frontend/              # Angular App
│   └── src/app/
│       ├── components/
│       ├── services/
│       └── models/
│
├── backend/               # Spring Boot API
│   └── src/main/java/
│       ├── controllers/
│       ├── entities/
│       └── repositories/
│
└── docker-compose.yml     # Orchestration
```

## 🐳 Démarrage Docker

```bash
# Build et lancement
docker-compose up --build -d

# Vérifier les conteneurs
docker-compose ps

# Logs
docker-compose logs -f
```

## 🔌 Endpoints

| Route | Description |
|-------|-------------|
| `GET /api/devices` | Liste des appareils |
| `POST /api/devices/{id}/toggle` | Allumer/Éteindre |
| `GET /api/sensors` | Données capteurs |
| `GET /api/dashboard` | Résumé global |

## 🌐 Accès

| Service | URL |
|---------|-----|
| Frontend | http://localhost:4200 |
| Backend API | http://localhost:8080/api |
| MySQL | localhost:3306 |

## 📸 Interface

![Dashboard](img_1.png)
![Devices](img_2.png)
![Sensors](img_3.png)

---
*TP24 - Full-Stack IoT Dashboard*
