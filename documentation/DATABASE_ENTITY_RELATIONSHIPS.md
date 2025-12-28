# Database Entity Relationships

## D0010 Meter Reading System - Data Model Reference

This document provides a technical breakdown of the backend database schema, entity relationships, and data flow for the Kraken D0010 Electricity Meter Reading System.

---

This schema can support:
- Multi-meter supply points
- Multi-register meters (Economy 7, complex tariffs)
- Audit trail on imports
- Data Integrity / Non Duplication (unique constraints)

---

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                           D0010 DATA MODEL ARCHITECTURE                             │
└─────────────────────────────────────────────────────────────────────────────────────┘

                                    ┌──────────────┐
                                    │   FlowFile   │
                                    │──────────────│
                                    │ • filename   │
                                    │ • file_ref   │
                                    │ • imported_at│
                                    │ • record_cnt │
                                    └──────┬───────┘
                                           │
                                           │ 1:N (source)
                                           │
    ┌──────────────┐                       ▼
    │  MeterPoint  │              ┌──────────────┐
    │──────────────│              │   Reading    │
    │ • mpan (13)  │◄─────────────│──────────────│
    │ • created_at │    via       │ • register_id│
    │ • updated_at │    Meter     │ • read_date  │
    └──────┬───────┘              │ • read_value │
           │                      │ • read_type  │
           │ 1:N                  └──────┬───────┘
           │                             │
           ▼                             │ N:1
    ┌──────────────┐                     │
    │    Meter     │◄────────────────────┘
    │──────────────│
    │ • serial_no  │
    │ • meter_type │
    │ • created_at │
    └──────────────┘


    RELATIONSHIP SUMMARY:
    ─────────────────────
    MeterPoint  1 ─────► N  Meter       (One MPAN can have multiple meters)
    Meter       1 ─────► N  Reading     (One meter can have multiple readings)
    FlowFile    1 ─────► N  Reading     (One file imports multiple readings)
```

---

## Data Structures & Entities

### 1. FlowFile

**Purpose**: Tracks imported D0010 data files for audit and traceability.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | BigAutoField | PK | Auto-generated primary key |
| `filename` | CharField(255) | UNIQUE | Original filename (e.g., `DTC5259515123502080915D0010.uff`) |
| `file_reference` | CharField(50) | - | Reference from ZHV header record |
| `imported_at` | DateTimeField | auto_now_add | Timestamp of import |
| `record_count` | PositiveIntegerField | default=0 | Number of readings imported |

**Key Points**:
- Entry point for all meter data
- Provides complete import audit trail
- Used to prevent duplicate imports (unique filename)
- Enables rollback of specific file imports

---

### 2. MeterPoint

**Purpose**: Represents a physical supply point identified by MPAN.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | BigAutoField | PK | Auto-generated primary key |
| `mpan` | CharField(13) | UNIQUE, regex validated | Meter Point Administration Number |
| `created_at` | DateTimeField | auto_now_add | First seen timestamp |
| `updated_at` | DateTimeField | auto_now | Last update timestamp |

**MPAN Structure** (13 digits):
```
┌──────────────────────────────────────────┐
│  P | C  |  LLLL  |  DDDDDDDD  |  CHECK   │
│────┼────┼────────┼────────────┼──────----│
│  1 | 1  |   4    |     6      |   1      │
│────┴────┴────────┴────────────┴──────----│
│  Profile Class (01-08)                   │
│  Meter Time Switch Code                  │
│  Line Loss Factor Class                  │
│  Distributor ID + Unique Ref             │
│  Check Digit                             │
└──────────────────────────────────────────┘

Example: 1200023305967
- Profile: 1 (Domestic unrestricted)
- MTC: 2 (Domestic two-rate)
- LLFC: 0002
- Distributor/Ref: 330596
- Check: 7
```

**Key Points**:
- Central entity linking all meter equipment
- MPAN is the universal identifier in UK energy industry
- One MeterPoint can have multiple meters (meter exchanges, multi meter systems)

---

### 3. Meter

**Purpose**: Represents physical metering equipment at a supply point.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | BigAutoField | PK | Auto-generated primary key |
| `meter_point_id` | ForeignKey | FK → MeterPoint | Parent supply point |
| `serial_number` | CharField(20) | - | Physical meter serial (e.g., `K0123456`) |
| `meter_type` | CharField(1) | choices | S=Standard, C=Credit, D=Debit, P=Prepayment, U=Unknown |
| `created_at` | DateTimeField | auto_now_add | First seen timestamp |
| `updated_at` | DateTimeField | auto_now | Last update timestamp |

**Unique Constraint**: `(meter_point, serial_number)`

**Meter Type Codes** (from D0010 028 record):
| Code | Description | Typical Use |
|------|-------------|-------------|
| S | Standard | Default credit meter |
| C | Credit | Post-payment meter |
| D | Debit | Pre-payment style |
| P | Prepayment | Token/key meters |
| U | Unknown | Unclassified |

**Key Points**:
- Links physical equipment to supply point
- Supports meter exchanges (e.g multiple meters per MPAN or replacement)
- Serial number uniqueness scoped to MeterPoint

---

### 4. Reading

**Purpose**: Individual meter register readings with full provenance.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| `id` | BigAutoField | PK | Auto-generated primary key |
| `meter_id` | ForeignKey | FK → Meter | Parent meter |
| `flow_file_id` | ForeignKey | FK → FlowFile | Source file |
| `register_id` | CharField(2) | choices | Register identifier |
| `reading_date` | DateTimeField | - | Date/time of reading |
| `reading_value` | DecimalField(12,3) | - | kWh value |
| `reading_type` | CharField(10) | default='ACTUAL' | ACTUAL, ESTIMATED, etc. |
| `created_at` | DateTimeField | auto_now_add | Import timestamp |

**Unique Constraint**: `(meter, register_id, reading_date)`

**Register ID Codes**:
| Code | Description | Typical Tariff |
|------|-------------|----------------|
| S | Standard | Single rate |
| 01 | Register 1 | Primary register |
| 02 | Register 2 | Secondary register |
| DY | Day | Economy 7 day |
| NT | Night | Economy 7 night |
| WK | Weekend | Weekend rate |
| TO | Total | Aggregated total |

---

## Data Flow: D0010 Import Process

```
┌─────────────────────────────────────────────────────────────────┐
│                     D0010 FILE IMPORT FLOW                       │
└─────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │  D0010 .uff     │
    │  File Upload    │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ 1. Parse ZHV    │  ──► Create FlowFile record
    │    Header       │       (filename, file_reference)
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ 2. Parse 026    │  ──► Get/Create MeterPoint
    │    MPAN Record  │       (mpan from 026 line)
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ 3. Parse 028    │  ──► Get/Create Meter
    │    Meter Record │       (serial_number, meter_type)
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ 4. Parse 030    │  ──► Create Reading records
    │    Reading Recs │       (register, date, value)
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ 5. Parse ZPT    │  ──► Update FlowFile.record_count
    │    Trailer      │       Validate counts
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Import Complete │
    │ Transaction     │
    │ Committed       │
    └─────────────────┘
```

---

## D0010 Record Type Mapping

| D0010 Record | Django Model | Key Fields Extracted |
|--------------|--------------|---------------------|
| ZHV (Header) | FlowFile | file_reference |
| 026 (MPAN) | MeterPoint | mpan |
| 028 (Meter) | Meter | serial_number, meter_type |
| 030 (Reading) | Reading | register_id, reading_date, reading_value |
| ZPT (Trailer) | FlowFile | record_count (validation) |

---

## Codebase Query Patterns

### Get all readings for an MPAN
```python
Reading.objects.filter(
    meter__meter_point__mpan='1200023305967'
).select_related('meter', 'meter__meter_point', 'flow_file')
```

### Get readings from a specific import
```python
Reading.objects.filter(
    flow_file__filename='DTC5259515123502080915D0010.uff'
)
```

### Get latest reading per meter
```python
from django.db.models import Max

Reading.objects.values(
    'meter__serial_number',
    'meter__meter_point__mpan'
).annotate(
    latest_date=Max('reading_date')
)
```

### Meter history for an MPAN
```python
Meter.objects.filter(
    meter_point__mpan='1200023305967'
).order_by('created_at')
```

---

## Database Indexes

| Model | Index Name | Fields | Purpose |
|-------|------------|--------|---------|
| MeterPoint | idx_meterpoint_mpan | mpan | MPAN lookups |
| Meter | idx_meter_serial | serial_number | Serial lookups |
| Meter | idx_meter_mp_serial | meter_point, serial_number | Composite lookups |
| Reading | idx_reading_date | reading_date | Date range queries |
| Reading | idx_reading_meter_date | meter, reading_date | Meter history |
| Reading | idx_reading_flowfile | flow_file | Import traceability |
