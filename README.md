# A8_ADMY
App CSM Móvil
📦 soporteti_movil
├── android/
├── ios/
├── web/
├── lib/
│   ├── main.dart
│   ├── screens/
│   │   ├── login.dart
│   │   ├── home.dart
│   │   ├── nueva_incidencia.dart
│   │   ├── editar_incidencia.dart
│   ├── services/
│   │   ├── firebase_service.dart
├── pubspec.yaml
└── README.md
# 📱 SoporteTI Móvil – CSM México

Aplicación móvil desarrollada en **Flutter + Firebase** con operaciones **CRUD completas** para gestión de incidencias técnicas en una empresa de TI.

---

## 🚀 Funciones principales

✔ Registro y login con Firebase  
✔ Alta de incidencias (Create)  
✔ Visualización en tiempo real (Read)  
✔ Actualización de estatus (Update)  
✔ Eliminación de registros (Delete)  
✔ Base de datos en Firebase Realtime Database  

---

## 🛠 Tecnologías utilizadas

| Componente | Tecnología |
|----------|------------|
| Lenguaje | Dart (Flutter) |
| Base de datos | Firebase Realtime Database |
| Autenticación | Firebase Auth |
| IDE | Android Studio / VS Code |
| Control de versiones | GitHub |

---

## 📂 Instalación y ejecución

### 1. Clonar el repositorio
```bash
git clone https://github.com/tuusuario/soporteti_movil.git
cd soporteti_movil

flutter pub get

flutterfire configure

flutter run

flutter build apk --release

/build/app/outputs/flutter-apk/app-release.apk

