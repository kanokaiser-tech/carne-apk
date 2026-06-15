# Carnes a Domicilio - APK Android

APK WebView para la tienda de carne a domicilio.

## URL
https://kanocarnes.duckdns.org/

## Credenciales por defecto
- **Usuario:** `admin`
- **Contraseña:** `admin123`

## Build local
```bash
cd android
./gradlew assembleDebug
# APK en: app/build/outputs/apk/debug/app-debug.apk
```

## GitHub Actions
El workflow `build-apk.yml` compila automáticamente la APK en cada push a `main`.
