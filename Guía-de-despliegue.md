# Guía de Despliegue - Bar Manolo

Esta guía detalla cómo compilar y desplegar la aplicación Bar Manolo en las diferentes plataformas soportadas por Flutter.

---

## Tabla de Contenidos

1. [Requisitos Previos](#requisitos-previos)
2. [Configuración Inicial](#configuración-inicial)
3. [Despliegue en Android](#despliegue-en-android)
4. [Despliegue en iOS](#despliegue-en-ios)
5. [Despliegue en Web](#despliegue-en-web)
6. [Despliegue en Windows](#despliegue-en-windows)
7. [Despliegue en macOS](#despliegue-en-macos)
8. [Despliegue en Linux](#despliegue-en-linux)
9. [Solución de Problemas](#solución-de-problemas)

---

## Requisitos Previos

### Software Necesario

- **Flutter SDK** (versión 3.0 o superior)
  - Descarga: https://docs.flutter.dev/get-started/install
- **Git** para clonar el repositorio
- **Editor de código** (VS Code o Android Studio recomendados)

### Verificar Instalación

```bash
flutter doctor
```

Este comando verificará que todas las dependencias necesarias estén instaladas correctamente.

---

## Configuración Inicial

### 1. Clonar el Repositorio

```bash
git clone <URL_DE_TU_REPOSITORIO>
cd BarManolo
```

### 2. Instalar Dependencias

```bash
flutter pub get
```

### 3. Verificar Configuración

```bash
flutter doctor -v
```

---

## Despliegue en Android

### Requisitos Específicos

- **Android Studio** con Android SDK
- **Java Development Kit (JDK)** versión 11 o superior
- Dispositivo Android físico o emulador configurado

### Pasos para Despliegue

#### 1. Configurar Dispositivo

**Dispositivo físico**:
- Habilitar "Opciones de desarrollador"
- Activar "Depuración USB"
- Conectar el dispositivo al ordenador

**Emulador**:
```bash
# Listar emuladores disponibles
flutter emulators

# Iniciar un emulador
flutter emuladores --launch <nombre_emulador>
```

#### 2. Compilar en Modo Debug

```bash
flutter run
```

#### 3. Generar APK para Distribución

**APK universal** (compatible con todos los dispositivos):
```bash
flutter build apk
```

El APK se generará en: `build/app/outputs/flutter-apk/app-release.apk`

**APK optimizado por arquitectura**:
```bash
flutter build apk --split-per-abi
```

Esto genera APKs más pequeños para cada arquitectura en:
- `app-armeabi-v7a-release.apk` (32-bit ARM)
- `app-arm64-v8a-release.apk` (64-bit ARM)
- `app-x86_64-release.apk` (64-bit Intel)

#### 4. Generar App Bundle (recomendado para Google Play)

```bash
flutter build appbundle
```

El archivo se generará en: `build/app/outputs/bundle/release/app-release.aab`

#### 5. Instalar APK en Dispositivo

```bash
flutter install
```

### Configuración de Firma (para Producción)

1. Crear un keystore:
```bash
keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

2. Crear el archivo `android/key.properties`:
```properties
storePassword=<tu-password>
keyPassword=<tu-password>
keyAlias=upload
storeFile=<ruta-a-tu-keystore>
```

3. Configurar `android/app/build.gradle` para usar el keystore (ya debería estar configurado).

---

## Despliegue en iOS

### Requisitos Específicos

- **macOS** (obligatorio para compilar apps iOS)
- **Xcode** (versión 12 o superior)
- **CocoaPods** instalado
- **Cuenta de Apple Developer** (para distribución)

### Pasos para Despliegue

#### 1. Instalar CocoaPods

```bash
sudo gem install cocoapods
```

#### 2. Configurar Proyecto iOS

```bash
cd ios
pod install
cd ..
```

#### 3. Abrir en Xcode

```bash
open ios/Runner.xcworkspace
```

#### 4. Configurar Firma

En Xcode:
1. Seleccionar "Runner" en el navegador de proyectos
2. Ir a "Signing & Capabilities"
3. Seleccionar tu equipo de desarrollo
4. Xcode configurará automáticamente el Bundle Identifier

#### 5. Compilar para Simulador

```bash
# Listar simuladores disponibles
flutter devices

# Ejecutar en simulador
flutter run
```

#### 6. Compilar para Dispositivo Físico

```bash
flutter run -d <device-id>
```

#### 7. Generar Build para App Store

```bash
flutter build ios --release
```

#### 8. Subir a App Store Connect

1. Abrir Xcode
2. Product > Archive
3. Una vez completado, Window > Organizer
4. Seleccionar el archivo y pulsar "Distribute App"
5. Seguir el asistente para subir a App Store Connect

---

## Despliegue en Web

### Requisitos Específicos

- Navegador web moderno
- Servidor web para hosting (opcional)

### Pasos para Despliegue

#### 1. Ejecutar en Modo Desarrollo

```bash
flutter run -d chrome
```

#### 2. Compilar para Producción

```bash
flutter build web
```

Los archivos se generarán en: `build/web/`

#### 3. Desplegar en Servidor Web

**Opción 1: Firebase Hosting**

```bash
# Instalar Firebase CLI
npm install -g firebase-tools

# Inicializar Firebase
firebase init hosting

# Desplegar
firebase deploy --only hosting
```

**Opción 2: GitHub Pages**

```bash
# Copiar archivos build/web a tu repositorio gh-pages
git checkout -b gh-pages
cp -r build/web/* .
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages
```

**Opción 3: Servidor propio**

Copiar el contenido de `build/web/` a tu servidor web (Apache, Nginx, etc.)

#### 4. Probar Localmente

```bash
# Usando servidor HTTP de Python
cd build/web
python3 -m http.server 8000
```

Abrir en navegador: `http://localhost:8000`

---

## Despliegue en Windows

### Requisitos Específicos

- Windows 10 o superior
- Visual Studio 2022 con "Desktop development with C++"

### Pasos para Despliegue

#### 1. Habilitar Soporte Windows

```bash
flutter config --enable-windows-desktop
```

#### 2. Crear Proyecto Windows (si no existe)

```bash
flutter create --platforms=windows .
```

#### 3. Ejecutar en Modo Debug

```bash
flutter run -d windows
```

#### 4. Compilar para Producción

```bash
flutter build windows
```

Los archivos se generarán en: `build/windows/runner/Release/`

#### 5. Crear Instalador

**Usando Inno Setup**:

1. Descargar e instalar Inno Setup
2. Crear un script `.iss` para tu aplicación
3. Compilar el instalador

**Script básico de ejemplo**:
```iss
[Setup]
AppName=Bar Manolo
AppVersion=1.0
DefaultDirName={pf}\BarManolo
OutputDir=installer
OutputBaseFilename=BarManoloSetup

[Files]
Source: "build\windows\runner\Release\*"; DestDir: "{app}"; Flags: recursesubdirs
```

---

## Despliegue en macOS

### Requisitos Específicos

- macOS 10.14 o superior
- Xcode instalado

### Pasos para Despliegue

#### 1. Habilitar Soporte macOS

```bash
flutter config --enable-macos-desktop
```

#### 2. Crear Proyecto macOS (si no existe)

```bash
flutter create --platforms=macos .
```

#### 3. Ejecutar en Modo Debug

```bash
flutter run -d macos
```

#### 4. Compilar para Producción

```bash
flutter build macos
```

La aplicación se generará en: `build/macos/Build/Products/Release/bar_manolo.app`

#### 5. Crear DMG para Distribución

```bash
# Crear carpeta temporal
mkdir -p build/dmg
cp -r build/macos/Build/Products/Release/bar_manolo.app build/dmg/

# Crear DMG
hdiutil create -volname "Bar Manolo" -srcfolder build/dmg -ov -format UDZO build/BarManolo.dmg
```

---

## Despliegue en Linux

### Requisitos Específicos

- Linux (Ubuntu 18.04 o superior recomendado)
- Clang, CMake, Ninja, pkg-config, GTK3

### Pasos para Despliegue

#### 1. Instalar Dependencias

**Ubuntu/Debian**:
```bash
sudo apt-get install clang cmake ninja-build pkg-config libgtk-3-dev
```

**Fedora/RHEL**:
```bash
sudo dnf install clang cmake ninja-build gtk3-devel
```

#### 2. Habilitar Soporte Linux

```bash
flutter config --enable-linux-desktop
```

#### 3. Crear Proyecto Linux (si no existe)

```bash
flutter create --platforms=linux .
```

#### 4. Ejecutar en Modo Debug

```bash
flutter run -d linux
```

#### 5. Compilar para Producción

```bash
flutter build linux
```

Los archivos se generarán en: `build/linux/x64/release/bundle/`

#### 6. Crear Paquete AppImage

```bash
# Descargar appimagetool
wget https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage
chmod +x appimagetool-x86_64.AppImage

# Crear estructura AppDir
mkdir -p AppDir/usr/bin
cp -r build/linux/x64/release/bundle/* AppDir/usr/bin/

# Crear AppImage
./appimagetool-x86_64.AppImage AppDir BarManolo.AppImage
```

---

## Solución de Problemas

### Error: "Unable to locate Android SDK"

**Solución**:
```bash
flutter config --android-sdk /ruta/a/android-sdk
```

### Error de Gradle en Android

**Solución**:
```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
```

### Problemas de CocoaPods en iOS

**Solución**:
```bash
cd ios
pod repo update
pod install
cd ..
```

### Error de Permisos en Linux

**Solución**:
```bash
sudo chmod -R 755 build/
```

### Compilación Lenta

**Solución**:
```bash
# Limpiar caché
flutter clean

# Actualizar dependencias
flutter pub upgrade

# Usar modo release
flutter run --release
```

### Errores de Red durante flutter pub get

**Solución**:
```bash
# Usar mirror de Flutter (en China, por ejemplo)
export PUB_HOSTED_URL=https://pub.flutter-io.cn
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn

flutter pub get
```

---

## Recursos Adicionales

- **Documentación Oficial Flutter**: https://docs.flutter.dev/
- **Flutter Deployment**: https://docs.flutter.dev/deployment
- **Flutter Desktop**: https://docs.flutter.dev/desktop
- **Stack Overflow Flutter**: https://stackoverflow.com/questions/tagged/flutter

---

**Nota**: Esta guía se actualiza regularmente. Para la versión más reciente, consulta el repositorio del proyecto.

*Última actualización: Enero 2026*
