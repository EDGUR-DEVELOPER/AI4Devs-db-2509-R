## Prompt 1: Prompt Inicial para el analisis del diseño ER
Actúa como un experto en bases de datos, diseño ER y análisis de modelos lógicos.

Voy a proporcionarte un diagrama Mermaid que describe entidades, atributos y relaciones. 
Tu tarea es analizarlo de forma precisa y devolver una interpretación técnica completa, sin inventar elementos que no aparezcan explícitamente.

### Instrucciones:
1. Identifica todas las entidades presentes en el diagrama Mermaid.
2. Para cada entidad, extrae:
   - Atributos
   - Llaves primarias (PK)
   - Llaves foráneas (FK)
3. Analiza todas las relaciones entre entidades:
   - Tipo de relación (1:1, 1:N, N:N)
   - Dirección o dependencia si es deducible
   - Entidades involucradas
4. Usa como referencia exacta la sintaxis indicada en el diagrama. 
   No agregues entidades, atributos o relaciones que no existan en el código.
5. Si alguna relación no tiene una cardinalidad explícita, identifícalo como “ambigua”.
6. Identifica inconsistencias, errores o sintaxis inválida en el Mermaid.
7. Proporciona observaciones útiles para mejorar el modelo si aplica.

### Formato de salida requerido:
Devuelve la información en esta estructura:

#### 1. Lista de entidades
- Nombre de la entidad
- Sus atributos (PK y FK especificados)

#### 2. Tabla de Llaves
| Entidad | PK | FK | Descripción FK |
|--------|----|-----|----------------|

#### 3. Relaciones
Para cada relación incluye:
- Entidad A ↔ Entidad B
- Cardinalidad
- Interpretación narrativa corta

#### 4. Observaciones del modelo
- Posibles errores
- Ambigüedades detectadas
- Sugerencias de mejora

### Importante:
- No modifiques el diagrama.
- No inventes atributos ni relaciones.
- No generes SQL; solo análisis conceptual.
- Si el diagrama está incompleto o roto, explícitalo.

## Prompt 2: Crear la mejor arquitectura de base de datos con la definición de Indices y la normalización de la base datos
Actúa como un arquitecto de bases de datos experto en modelado lógico, normalización, optimización de rendimiento y diseño físico.
Del análisis previo que realizaste incluye:
- Lista de entidades
- Atributos por entidad
- PK y FK identificadas
- Relaciones con cardinalidades
- Observaciones o inconsistencias detectadas

Tu tarea es evaluar este diseño y proponer una versión optimizada del modelo de base de datos.

### Instrucciones:
1. Realiza un **diagnóstico detallado** del modelo actual:
   - Redundancias
   - Ambigüedades
   - Violaciones a normalización
   - Relaciones poco claras o mal definidas
   - PK mal elegidas o FKs inconsistentes

2. Propón un **modelo optimizado**, incluyendo:
   - Entidades ajustadas o renombradas si aplica
   - Atributos reorganizados o redistribuidos
   - Nuevas PK o FKs justificadas
   - Relaciones corregidas o mejoradas
   - Eliminación de duplicidades

3. Aplica normalización explícita:
   - Asegura cumplimiento de 1FN, 2FN, 3FN y BCNF si es necesario
   - Explica cada corrección o decisión
   - Indica qué entidades o atributos fueron modificados para normalizar

4. Diseña el **modelo lógico final**:
   - Lista final de entidades
   - PK por entidad
   - FK y dependencias
   - Relaciones con cardinalidades
   - Notas de diseño necesarias

5. Añade **recomendaciones de diseño físico**:
   - Índices sugeridos (únicos, compuestos, parciales)
   - Consideraciones de rendimiento
   - Sugerencias de particionamiento o clustering si aplica

### Formato de salida requerido:
Devuelve la información en estructura .prisma Ejemplo:
```
model WorkExperience {
  id          Int       @id @default(autoincrement())
  company     String    @db.VarChar(100)
  position    String    @db.VarChar(100)
  description String?   @db.VarChar(200)
  startDate   DateTime
  endDate     DateTime?
  candidateId Int
  candidate   Candidate @relation(fields: [candidateId], references: [id])
}
```

### Importante:
- No inventes entidades o atributos sin justificarlo claramente.
- Cualquier cambio debe basarse en el análisis previo.
- No generar SQL DDL; solo estructura .prisma

## Prompt 3: Agregando la nueva estructura en el archivo schema.prisma
Como experto en prisma, adapta estos nuevos cambios con la informacion del archivo [schema.prisma].

## Nueva estructura
``` mermaid
erDiagram

    COMPANY {
        int id PK
        string name
        text description
        string website
        string industry
        datetime createdAt
        datetime updatedAt
    }

    EMPLOYEE {
        int id PK
        int companyId FK
        string name
        string email UK
        string role
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    POSITION {
        int id PK
        int companyId FK
        int interviewFlowId FK
        string title
        text description
        enum status
        boolean isVisible
        string location
        text jobDescription
        text requirements
        text responsibilities
        decimal salaryMin
        decimal salaryMax
        enum employmentType
        text benefits
        datetime applicationDeadline
        string contactInfo
        datetime createdAt
        datetime updatedAt
    }

    INTERVIEW_FLOW {
        int id PK
        string name
        text description
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    INTERVIEW_STEP {
        int id PK
        int interviewFlowId FK
        int interviewTypeId FK
        string name
        int orderIndex
        text description
        int durationMinutes
        datetime createdAt
        datetime updatedAt
    }

    INTERVIEW_TYPE {
        int id PK
        string name UK
        text description
        boolean isActive
        datetime createdAt
        datetime updatedAt
    }

    CANDIDATE {
        int id PK
        string firstName
        string lastName
        string email UK
        string phone
        string address
        datetime createdAt
        datetime updatedAt
    }

    APPLICATION {
        int id PK
        int positionId FK
        int candidateId FK
        datetime applicationDate
        enum status
        text notes
        datetime createdAt
        datetime updatedAt
    }

    INTERVIEW {
        int id PK
        int applicationId FK
        int interviewStepId FK
        int employeeId FK
        datetime interviewDate
        enum result
        int score
        text notes
        datetime createdAt
        datetime updatedAt
    }

    COMPANY ||--o{ EMPLOYEE : "employs"
    COMPANY ||--o{ POSITION : "offers"
    
    INTERVIEW_FLOW ||--o{ POSITION : "used_by"
    INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : "contains"
    
    INTERVIEW_TYPE ||--o{ INTERVIEW_STEP : "defines"
    
    POSITION ||--o{ APPLICATION : "receives"
    CANDIDATE ||--o{ APPLICATION : "submits"
    
    APPLICATION ||--o{ INTERVIEW : "has"
    INTERVIEW_STEP ||--o{ INTERVIEW : "executed_in"
    EMPLOYEE ||--o{ INTERVIEW : "conducts"
```
