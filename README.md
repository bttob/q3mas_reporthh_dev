# Q3+ Report – Módulo Horas Hombre

PWA offline-first para el reporte de **Horas Hombre (HH)** en terreno, orientada al sector construcción y minería.

---

## Características

- **Offline-first**: Funciona sin conexión desde celular o computador
- **IndexedDB**: Almacenamiento local de reportes y datos maestros
- **Service Worker**: Cache de assets y sincronización en background
- **Sync Queue**: Cola de envío automática al recuperar conexión
- **Instalable**: PWA instalable como app nativa (Android/iOS)
- **Responsive**: Diseño adaptativo para desktop y móvil

## Demo en Vivo

> Disponible vía GitHub Pages: `https://<tu-usuario>.github.io/q3plus-report/`

## Modelo de Datos

```
mandante (1) ── (N) proyecto (1) ── (N) contrato (N) ── (1) contratista
                                          │
                                (1) ── (N) centro_costo (1) ── (N) item
                                          │
                                (1) ── (N) trabajador_contrato
                                                  │
                                          (N) ── (1) trabajador (N) ── (1) cargo
                                                        │
                                                (1) ── (N) registro_horas ── tipo_ir
```

### Cambios de Nomenclatura (vs diagrama original)

| Original | Nuevo | Nota |
|----------|-------|------|
| Obra | **Proyecto** | Dueño = Mandante |
| Cliente (contrato) | **Contratista** | Empresa que ejecuta |
| Frente | **Centro de Costo** | Unidad de imputación |
| Actividad | **Item** | Partida del presupuesto |

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Frontend | HTML5 + CSS3 + JS vanilla (PWA) |
| Storage local | IndexedDB (10 object stores) |
| Cache | Service Worker (cache-first / network-first) |
| Backend | AWS API Gateway + Lambda (Python) |
| DB Cloud | DynamoDB (opción A) o RDS PostgreSQL (opción B) |

## Estructura del Proyecto

```
q3plus-report/
├── index.html          # App principal (SPA)
├── sw.js               # Service Worker
├── manifest.json       # PWA manifest
├── docs/
│   └── modulo_hh_arquitectura_mvp.docx  # Arquitectura detallada
├── .github/
│   └── workflows/
│       └── deploy.yml  # GitHub Pages auto-deploy
└── README.md
```

## Uso Local

```bash
# Opción 1: npx
npx serve .

# Opción 2: Python
python3 -m http.server 8080

# Abrir http://localhost:8080
```

## Instalar en Celular

1. Abrir la URL en Chrome/Safari
2. Aparecerá prompt "Instalar Q3+ Report"
3. O ir a menú → "Agregar a pantalla de inicio"
4. Funciona offline después de la primera carga

## AWS Backend (Sprint 2+)

### Lambda Function (Python)
```python
import json, boto3
from datetime import datetime

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('reportes_hh')

def handler(event, context):
    body = json.loads(event['body'])
    item = {
        'contrato_id': body['contrato_id'],
        'reporte_id': body['reporte_id'],
        'proyecto_id': body['proyecto_id'],
        'fecha': body['fecha'],
        'nro_reporte': body['nro_reporte'],
        'hora_inicio': body['hora_inicio'],
        'hora_cierre': body['hora_cierre'],
        'hh_total': str(body['hh_total']),
        'hh_ir_total': str(body['hh_ir_total']),
        'trabajadores': json.dumps(body['trabajadores']),
        'received_at': datetime.utcnow().isoformat(),
    }
    table.put_item(Item=item)
    return {
        'statusCode': 200,
        'headers': { 'Access-Control-Allow-Origin': '*', 'Content-Type': 'application/json' },
        'body': json.dumps({'message': 'OK', 'reporte_id': body['reporte_id']})
    }
```

### DynamoDB Table
```bash
aws dynamodb create-table \
  --table-name reportes_hh \
  --attribute-definitions \
    AttributeName=contrato_id,AttributeType=S \
    AttributeName=reporte_id,AttributeType=S \
  --key-schema \
    AttributeName=contrato_id,KeyType=HASH \
    AttributeName=reporte_id,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST
```

## Roadmap

- [x] **Sprint 1**: MVP Reporte HH (PWA offline + sync queue)
- [ ] **Sprint 2**: Login / autenticación (AWS Cognito)
- [ ] **Sprint 3**: Registro de equipos (formulario registro_equipo)
- [ ] **Sprint 4**: Dashboard de reportes y métricas
- [ ] **Sprint 5**: Descarga de datos maestros desde API
- [ ] **Sprint 6**: Reportes PDF exportables

## Datos Demo

Al iniciar por primera vez se cargan automáticamente:
- 1 Proyecto (Expansión Planta Concentradora)
- 2 Contratos (Civil + Mecánica)
- 2 Contratistas
- 5 Centros de Costo
- 11 Trabajadores con RUT
- 6 Cargos + 4 Tipos I/R

---

**Q3+ Report** · Módulo HH · v1.1 · Febrero 2026
