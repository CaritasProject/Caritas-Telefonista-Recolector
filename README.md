# Cáritas de Monterrey | Calls and collections for iPhone

**English** · [Español](#documentación-en-español) · [Demo](#demo) · [Architecture](#system-architecture) · [iPad and backend](https://github.com/CaritasProject/IOS-Project-Caritas)

Phone operators log donor calls, record pledges and schedule pickups. Collectors use the same iPhone app to view their daily route and record whether a donation was collected, the donor was unavailable or the visit was cancelled.

Built by a student team at Tecnológico de Monterrey for Cáritas de Monterrey during TC2007B. The project addresses a practical problem for the fundraising team. Manual follow-up made donor history difficult to review and routine reports depended on IT staff. This is an academic prototype.

## Demo

https://github.com/user-attachments/assets/743ee049-87ca-42bf-88df-8ad266708fd9

**30 seconds · Silent · Fictional records.** This edited walkthrough uses selected simulator screens from the team presentation. Donor details and payment history have been replaced. The screens show the iPad donor view, the iPhone call form and a collection appointment. A scheduled visit is still pending until a collector records the outcome.

## System architecture

```mermaid
flowchart TB
    A["iPad · Administrator"]
    B["iPhone · Phone operator"]
    C["iPhone · Collector"]
    A -->|HTTP + JSON| F
    B -->|HTTP + JSON| F
    C -->|HTTP + JSON| F
    F["Flask REST API · JWT session and route permissions"]
    F --> D["Donor history and reporting"]
    F --> E["Call and pledge service"]
    F --> V["Scheduling and collections"]
    D -->|pyodbc| S[("SQL Server")]
    E -->|One transaction| S
    V -->|pyodbc| S
    classDef client fill:#E0F5F1,stroke:#14847B,color:#103C40
    classDef api fill:#13324A,stroke:#13324A,color:#FFFFFF
    classDef logic fill:#EEF3FF,stroke:#5376B0,color:#142D50
    classDef db fill:#FFF2D6,stroke:#BA792A,color:#613A0F
    class A,B,C client
    class F api
    class D,E,V logic
    class S db
```

The three roles share two SwiftUI apps. Only Flask connects to SQL Server. The boxes below Flask represent code in the same backend process. Each client sends requests directly to the API.

### What happens when a donor makes a pledge?

1. The phone operator chooses a donor and submits `POST /donantes/{id}/llamadas`. The route checks the `TELEFONISTA` role and takes the operator ID from the authenticated session.
2. A `PROMESA` requires commitment details. The API inserts the call and pledge in one SQL transaction. If either write fails, it rolls back both. A refusal (`RECHAZO`) or unanswered call (`NO_CONTESTO`) saves only the call.
3. For cash or check, the operator can schedule a visit in a separate request. The API checks for an existing pending visit before it writes the collection and appointment together. An unsuccessful scheduling request does not undo the original pledge.
4. The collector sees the daily route and records the visit outcome. The distinction between promised and collected amounts matters when reviewing fundraising progress.

## Running the iPhone app

1. Start the [shared API](https://github.com/CaritasProject/IOS-Project-Caritas#running-the-backend) with a test database and test accounts for both operational roles.
2. Open [CaritasTelefonistaRecolector.xcodeproj](CaritasTelefonistaRecolector.xcodeproj) in Xcode with an iOS 26.5 or later simulator. Use portrait orientation.
3. Point `APIClient.urlBase` at a reachable development server. The call-registration service uses this setting by default. Keep local addresses and credentials out of commits.
4. Sign in as a phone operator to test the call queue, then sign out and switch to a collector account to check scheduled work. The app stores the session token in Keychain and sends it as a bearer token.

### API reference

| Screen | Request | Result |
| --- | --- | --- |
| Llamadas del día | `GET /llamadas/pendientes` | Calls awaiting follow-up |
| Registrar llamada | `GET /llamadas/form-options` | Valid options for the form |
| Registrar llamada | `GET /llamadas/donantes/{id}` | Donor context |
| Registrar llamada | `POST /donantes/{id}/llamadas` | Call ID and pledge ID when applicable |
| Agendar visita | `POST /visitas` | Collection appointment |
| Cobros del día | `GET /cobros/hoy` | Daily collection schedule |
| Registrar visita | `POST /cobros/{id}/visita` | Visit outcome |

### Manual verification with fictional records

- Record an unanswered call. Verify that no pledge or visit is created.
- Submit a pledge without an amount. Verify that validation prevents an incomplete record.
- Save a cash pledge and schedule a visit. Check the assigned collector’s route for the scheduled day.
- Sign out and confirm that the next user must authenticate again.

The [backend tests](https://github.com/CaritasProject/IOS-Project-Caritas/blob/main/api/tests/test_llamadas.py) cover the call transaction and authorization rules. They do not exercise the iOS interface.

---

## Documentación en español

### Cáritas de Monterrey - Telefonista y Recolector

Aplicación iOS (SwiftUI) para los roles operativos de **Telefonista** y **Recolector** de Cáritas de Monterrey, A.B.P. El Administrador usa la app de iPad.

- iPhone, iOS 26.5, solo en vertical.
- Se conecta a la misma API Flask y base de datos de la app de iPad ([IOS-Project-Caritas](https://github.com/CaritasProject/IOS-Project-Caritas)).

---

## 1. Pantallas

| Rol | Pantalla | Qué hace |
|---|---|---|
| Ambos | Login | Correo institucional y contraseña; el rol define la pantalla de entrada. |
| Telefonista | Llamadas del día | Donantes por llamar y contactados hoy. |
| Telefonista | Registrar llamada | Resultado, compromiso, forma de pago y frecuencia. |
| Telefonista | Agendar visita | Monto comprometido resaltado; fecha, hora y dirección con vista en el mapa; la zona sale del municipio. Pide confirmación antes de guardar y al terminar regresa a Llamadas del día. Solo para pagos en efectivo o cheque. |
| Recolector | Cobros del día | Ruta por horario con dirección e importe. |
| Recolector | Registrar visita | Cobrado, donante ausente o cancelado. |
| Ambos | Perfil | Hoja desde el avatar con los datos del usuario y cerrar sesión. |

---

## 2. Arquitectura

Se sigue la organización vista en clase (Consumo de servicios REST):

```
   View (SwiftUI)     Solo dibuja la pantalla y responde a lo que toca el usuario.
     │                Llama al servicio dentro de un Task { }.
     ▼
   Service            Funciones async throws con URLSession: arman la petición,
     │                validan el código HTTP y decodifican el JSON.
     ▼
   Model              Structs Codable con los mismos campos que el JSON de la API.
```

Reglas:

- Nunca se usa `URLSession` dentro de una View.
- Nunca se codifica o decodifica JSON dentro de una View.
- GET con `URLSession.shared.data(for:)`; POST con `URLRequest`, `httpMethod = "POST"` y `httpBody` con `JSONEncoder`.

### 2.1 Estructura del proyecto

```text
CaritasTelefonistaRecolector/
├── App/
│   ├── CaritasTelefonistaRecolectorApp.swift
│   └── ContentView.swift
├── Core/                      # Lo que comparten todas las pantallas
│   ├── Services/APIClient.swift   # URL de la API y token de la sesión
│   └── Utils/Palette.swift        # Colores de la app
└── Features/                  # Una carpeta por rol
    ├── Login/
    ├── Telefonista/
    │   ├── Views/
    │   ├── Components/
    │   ├── Services/
    │   └── Model/
    └── Recolector/
Config/Info.plist              # Permite HTTP a la API (NSAllowsLocalNetworking)
```

El proyecto usa carpetas sincronizadas de Xcode: un archivo nuevo dentro de `CaritasTelefonistaRecolector/` se agrega solo al target.

---

## 3. Conexión con la API

- **URL base:** `APIClient.urlBase` (`https://losjamones.tc2007b.tec.mx:10206`).
- **Sesión:** el Login guarda el token en `APIClient.tokenSesion` y cada servicio lo manda en el header `Authorization: Bearer <token>`.

Ejemplo de un servicio:

```swift
func obtenerMunicipios() async throws -> [Municipio] {
    guard let url = URL(string: "\(APIClient.urlBase)/visitas/municipios") else {
        throw URLError(.badURL)
    }

    var request = URLRequest(url: url)
    if let token = APIClient.tokenSesion {
        request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
    }

    let (data, response) = try await URLSession.shared.data(for: request)

    guard let httpResponse = response as? HTTPURLResponse, httpResponse.statusCode == 200 else {
        throw URLError(.badServerResponse)
    }

    return try JSONDecoder().decode([Municipio].self, from: data)
}
```

### 3.1 Endpoints de Agendar visita

| Método | Ruta | Uso |
|---|---|---|
| GET | `/visitas/compromisos/<id_donativo>` | Donante, monto, forma de pago, frecuencia y visita pendiente del compromiso (solo rol Telefonista). |
| GET | `/visitas/municipios` | Municipios con su zona de recolección. |
| POST | `/visitas` | Agenda la visita (solo rol Telefonista). |

Cuerpo del POST:

```json
{
  "idDonativo": 541,
  "fecha": "2026-10-07",
  "hora": "10:30",
  "calle": "Hidalgo 1250 Pte.",
  "colonia": "Obispado",
  "idMunicipio": 9
}
```

Registrar llamada guarda primero la llamada y el compromiso, y después abre Agendar visita con `AgendarVisitaView(idDonativo:registrandoLlamada:)`. La pantalla pide los datos del compromiso a la API con ese id.

El botón "Ver en el mapa" busca las coordenadas de la dirección con `MKGeocodingRequest` (MapKit, iOS 26) y muestra un pin. No usa la ubicación del teléfono, así que no pide permiso.

### 3.2 Registro de llamadas

Después del login se selecciona un donante del listado de la API. `RegisterCallView`
recibe su `donorID` y el binding `registrandoLlamada`. `CallService` usa
`APIClient.urlBase` y `APIClient.tokenSesion`, igual que los servicios de `main`.

| Método | Ruta | Uso |
|---|---|---|
| GET | `/llamadas/donantes/<id>` | Nombre e identificador para registrar la llamada; no sustituye la ficha `/donantes/<id>`. |
| GET | `/llamadas/form-options` | Formas de pago y frecuencias. |
| POST | `/donantes/<id>/llamadas` | Guarda llamada y compromiso juntos; devuelve `id_llamada` e `id_donativo`. |

Las tres rutas requieren rol `TELEFONISTA`. El backend obtiene el usuario del JWT;
el cliente no envía un identificador de usuario. Las rutas se implementan en
`api/routers/llamadas.py` del repositorio `IOS-Project-Caritas`, usando la configuración
compartida de esa API. Es necesario desplegar esos cambios junto con la app.

Una promesa en efectivo o cheque abre `AgendarVisitaView` con el `id_donativo`
recién creado. Volver desde la agenda conserva ese compromiso para evitar otro
registro al continuar. Los demás resultados y formas de pago terminan con una
confirmación. Se retiró el proyecto independiente Entrega3 y su servidor local.
