# Caderneta de Notas

App Flutter de caderneta de notas com autenticação local (usuário/senha) e armazenamento SQLite.

## Pré-requisitos

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (>= 3.12.x) instalado e no `PATH`
- Editor (VS Code, Android Studio, ou terminal)
- Para **Android**: Android Studio com SDK configurado
- Para **Web**: navegador (Chrome, Edge, etc.)

## Como rodar

```powershell
# 1. Clone o repositório
git clone <url-do-repositorio> teste_open
cd teste_open

# 2. Verifique se tudo está ok
flutter doctor

# 3. Instale as dependências
flutter pub get

# 4. Gere os binários necessários para Web (sql.js WASM + Web Worker)
dart run sqflite_common_ffi_web:setup
```

Isto cria os arquivos `web/sqflite_sw.js` e `web/sqlite3.wasm`.

### Rodar no Android (dispositivo conectado ou emulador)

```powershell
flutter run
```

### Rodar no Web (Chrome)

```powershell
flutter run -d chrome
```

### Build para produção

```powershell
# APK Android
flutter build apk --debug

# Web
flutter build web
```

## Observações

- O app usa **SQLite local** — não há backend ou servidor. Tudo fica armazenado no próprio dispositivo/navegador.
- No **Web**, os dados persistem no IndexedDB do navegador (atrelado à porta/origem).
- No **Android**, os dados persistem no armazenamento interno do app.
- Se mudar de porta ao testar no Web (`localhost:8080` → `localhost:8081`), o banco do IndexedDB será outro. Use a mesma porta para manter os dados.
