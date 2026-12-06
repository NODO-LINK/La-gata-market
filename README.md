# La Gata · Mini Market

Sistema de ventas, inventario, caja y fiado en un solo `index.html` (Tailwind + Firebase Firestore) para GitHub Pages.

## Firebase
Proyecto: `la-gata-16217` (la configuración ya está dentro del `index.html`). No usa inicio de sesión.

En **Firestore Database › Reglas** publicar:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{col}/{id} {
      allow read, create, update: if col in ['productos', 'clientes', 'ventas', 'movimientos', 'entradas', 'salidas', 'cajas', 'cajamov', 'abonos', 'resumenes', 'config', 'tasas'];
      allow delete: if col == 'productos';
    }
  }
}
```

Estas reglas dejan leer y guardar, pero no borrar facturas, cierres, clientes ni movimientos. Las acciones delicadas (anular, editar facturas, contar inventario, reabrir caja) piden el PIN de administrador que se configura en **Ajustes**.

Si `FIREBASE_CONFIG` es `null`, trabaja en modo local (datos solo en el navegador).
