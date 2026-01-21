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
git clone <https://github.com/nuriacalo/BarManolo>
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

#### 2. Ejecutar en Modo Debug

```bash
flutter run -d windows
```

#### 3. Compilar para Producción

```bash
flutter build windows
```

Los archivos se generarán en: `build/windows/runner/Release/`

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

#### 2. Ejecutar en Modo Debug

```bash
flutter run -d macos
```

#### 3. Compilar para Producción

```bash
flutter build macos
```

La aplicación se generará en: `build/macos/Build/Products/Release/bar_manolo.app`

---

## Despliegue en Linux

### Requisitos Específicos

- Linux (Ubuntu 18.04 o superior recomendado)
- Clang, CMake, Ninja, pkg-config, GTK3

### Pasos para Despliegue

#### 1. Habilitar Soporte Linux

```bash
flutter config --enable-linux-desktop
```

#### 2. Ejecutar en Modo Debug

```bash
flutter run -d linux
```

#### 3. Compilar para Producción

```bash
flutter build linux
```

Los archivos se generarán en: `build/linux/x64/release/bundle/`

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

---

## Recursos Adicionales

- **Documentación Oficial Flutter**: https://docs.flutter.dev/
- **Flutter Deployment**: https://docs.flutter.dev/deployment
- **Flutter Desktop**: https://docs.flutter.dev/desktop
- **Stack Overflow Flutter**: https://stackoverflow.com/questions/tagged/flutter

---

**Nota**: Esta guía se actualiza regularmente. Para la versión más reciente, consulta el repositorio del proyecto.

*Última actualización: Enero 2026*
