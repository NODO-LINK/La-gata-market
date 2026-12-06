# La Gata · Sistema de víveres

Un solo `index.html` (Tailwind + Firebase) para GitHub Pages.

## Conectar Firebase
1. Crear proyecto en https://console.firebase.google.com
2. Firestore Database → Crear base de datos (modo producción).
3. Authentication → Método de acceso → Correo/contraseña → Activar. Crear usuarios en la pestaña Users.
4. Configuración del proyecto → Tus apps → Web (</>) → copiar `firebaseConfig`.
5. Pegarlo en `const FIREBASE_CONFIG = {...}` al inicio del script del index.html (o en Ajustes › Base de datos).
6. Reglas de Firestore:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} { allow read, write: if request.auth != null; }
  }
}
```
Sin configuración trabaja en modo local (datos en el navegador).
