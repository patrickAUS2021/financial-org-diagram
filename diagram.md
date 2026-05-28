# Estructura Organizacional - Sistema de Gestión Financiera

```mermaid
graph TD
    %% Estilos Generales
    classDef holding fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef nuevaSA fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef componentes fill:#fff,stroke:#0288d1,stroke-width:1px;
    classDef externos fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    classDef mercado fill:#efebe9,stroke:#5d4037,stroke-width:2px;

    %% Nodos Principales
    H[TU EMPRESA MADRE / HOLDING<br>Actividad comercial: Agro, Real Estate, Energía]:::holding
    
    SA[NUEVA S.A. INDEPENDIENTE<br>Objeto Social Único y Exclusivo: ALyC / AN]:::nuevaSA

    %% Componentes Internos de la Nueva S.A.
    Mesa[MESA DE DINERO INTERNA<br>Operadores con Examen<br>de Idoneidad de CNV]:::componentes
    Compliance[OF. CUMPLIMIENTO / PLA-FT<br>Director S.A. coordina auditoría<br>externa con estudio contable]:::componentes
    Contrapartida[CONTRAPARTIDA LÍQUIDA<br>20% a 50% del PN invertido<br>en activos de bajo riesgo]:::componentes

    SAP[SISTEMA DE GESTIÓN INTERNO Ej: SAP<br>Registra la contabilidad y el impacto en caja]:::componentes

    %% Entidades Externas y Mercados
    AlycI[ALYC INTEGRAL Mayorista<br>Estructura externa que liquida y compensa]:::externos
    
    Caja[CAJA DE VALORES<br>Custodia de tus activos<br>financieros a tu nombre]:::mercado
    Bolsa[MERCADOS LOCALES BYMA / ROFEX<br>Ejecución real del trade]:::mercado

    %% Relaciones y Flujos
    H -->|Es dueña del 100% de las acciones| SA
    
    SA --> Estrutura:::hidden --> Mesa
    SA --> Control:::hidden --> Compliance
    SA --> Tesoreria:::hidden --> Contrapartida

    Mesa -->|Carga la orden de compra/venta vía API| SAP
    SAP -->|Envía la instrucción técnica| AlycI
    
    AlycI -->|Garantiza fondos / títulos| Caja
    AlycI -->|Cruza la operación| Bolsa

    %% Ajuste estético para el layout de ramas internas
    style Estrutura fill:none,stroke:none,color:none;
    style Control fill:none,stroke:none,color:none;
    style Tesoreria fill:none,stroke:none,color:none;
```

## Descripción de Componentes

- **HOLDING**: Empresa madre con actividades en Agro, Real Estate y Energía
- **NUEVA S.A.**: Entidad independiente enfocada en ALyC (Agencia de Bolsa y Casas de Bolsa) y AN (Agencia de Negociación)
- **Mesa de Dinero**: Operadores regulados por CNV
- **Compliance/PLA-FT**: Oficina de cumplimiento normativo
- **Contrapartida Líquida**: Inversión defensiva (20-50% del patrimonio neto)
- **SAP**: Sistema interno de gestión contable
- **ALYC Integral**: Broker mayorista externo
- **Caja de Valores**: Custodia de activos
- **Mercados**: BYMA y ROFEX para ejecución de operaciones
