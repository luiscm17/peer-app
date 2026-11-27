PRODUCT REQUIREMENTS DOCUMENT (PRD)

Nombre Provisional: PEER BO-HK (Directorio Verificado, Pagos B2B y

Reputación On-Chain)

Versión: 2.0 (MVP Técnico)

Corredor Comercial: Bolivia – Hong Kong

Infraestructura Blockchain: Solana Mainnet-Beta + USDC (SPL Token)

Conexión Web3: Solana Wallet Adapter

1. Resumen Ejecutivo y Visión del Producto

1.1 Problema

Los importadores bolivianos enfrentan barreras críticas al operar con proveedores

asiáticos:

1.

Desconfianza y falta de validación: Dificultad para confirmar si una

empresa proveedora en Hong Kong está legalmente constituida y operativa.

2.

Fricción cambiaria y bancaria: Restricciones de dólares, altos costos

SWIFT y demoras en transferencias internacionales desde Bolivia.

3.

Falta de historial comprobable: Nuevos importadores no tienen forma de

demostrar solvencia y seriedad ante proveedores internacionales.

1.2 Solución

Una plataforma B2B centrada en descubrimiento y confianza mutua entre

importadores de Bolivia y proveedores de Hong Kong. La plataforma combina:

Base de Datos Off-Chain: Almacena metadatos empresariales,

documentación KYB y perfiles públicos del directorio.

Capa Blockchain (Solana): Registra inmutablemente los pagos directos o

mediante Escrow opcional en USDC, alimentando un Score de Reputación

Comercial verificable.

1.3 Alcance del MVP (Fases)


- In-Scope (Fase 1 - Actual): KYB/KYC, Directorio bidireccional con antigüedad en plataforma, Pagos directos en USDC, Smart Contract de Escrow opcional, y Motor de Reputación.

- Out-of-Scope (Fase 2 - Futuro): Agrupación de importadores (Buying Pools), gestión de MOQs compartidos y rampas fiat nativas (On/Off Ramp).

## 2. Perfiles de Usuario (User Personas)

| Rol | Descripción | Objetivo en la Plataforma |
| --- | --- | --- |
|   | Empresa o comerciante | Encontrar proveedores verificados en Hong |
| Importador |   | registrado en Bolivia que importa Kong, pagar ágilmente en USDC (directo o |
| (Bolivia) | productos o insumos desde | con Escrow) y construir historial crediticio/ |
| Asia. |   | comercial. |
| Proveedor | Empresa comercializadora | Conectar con compradores verificados en |
| (Hong Kong) | (Trading Company) o fabricante | Bolivia y recibir pagos rápidos en USDC sin |
|   | registrado en Hong Kong. | bloqueos bancarios. |
| Compliance / | Equipo interno que audita los | Garantizar que solo empresas reales |
| Admin | casos borde del KYB y gestiona | obtengan la insignia de verificación. |
|   | disputas de Escrow (si aplica). |   |

## 3. Arquitectura Híbrida (Off-Chain + Solana Blockchain)

## 3.1 División de Responsabilidades

- Off-Chain (PostgreSQL + S3 Encriptado): Metadatos de empresas, catálogos, perfiles públicos, estado del KYB, mensajes internos y caché del Score para búsquedas rápidas.

- On-Chain (Solana):

- Pagos Directos: Transferencias SPL Token (USDC) firmadas por el usuario con un identificador único (vía Solana Memo Program) para indexar la factura.

- Escrow Opcional (Programa Anchor / Rust): Contrato inteligente basado en PDAs (Program Derived Addresses) que retiene el USDC hasta que se cumplan las condiciones pactadas entre importador y proveedor.

## 3.2 Stack Tecnológico


- Frontend: Next.js / React + @solana/wallet-adapter-react (soporte para Phantom, Solflare, Backpack, Ledger).

- Autenticación: SIWS (Sign-In With Solana) mediante firma de mensaje off- chain para emitir sesión JWT ligada a la Public Key (Base58).

- Smart Contracts: Rust + Anchor Framework (para el módulo de Escrow opcional y registro de eventos).

- Backend & Indexador: Node.js (NestJS) + Helius / QuickNode Webhooks (para escuchar transacciones de USDC en tiempo real).

- Base de Datos: PostgreSQL.

## 4. Requerimientos Funcionales Detallados

## Módulo 1: Identidad Web3 y Verificación Empresarial (KYB / KYC)

- RF-01.1 Conexión de Wallet: El usuario conecta su wallet de Solana mediante Solana Wallet Adapter. Cada dirección pública (Pubkey) representa una cuenta empresarial.

- RF-01.2 KYB Importador (Bolivia):

- Datos requeridos: Razón Social, NIT, Matrícula de Comercio (SEPREC), CI del Representante Legal y Poder de Representación.

- Integración con proveedor KYB (ej. Sumsub / Metamap) + validación documental.

- RF-01.3 KYB Proveedor (Hong Kong):

- Datos requeridos: Nombre legal de la empresa, Business Registration Number (BRN - 8 dígitos emitido por el Inland Revenue Department de HK), Certificado de Incorporación (Companies Registry) y KYC del director/representante.

- RF-01.4 Verificación Activa: Solo las cuentas con estado VERIFIED pueden aparecer en el directorio y emitir/recibir órdenes de pago oficiales.

## Módulo 2: Directorio Bidireccional de Confianza

- RF-02.1 Perfil Público del Directorio (Metadatos en DB):

- Nombre comercial y razón social verificada.

- País (Bolivia / Hong Kong) y rubro/industria.

- Antigüedad en la plataforma: Fecha exacta de registro y fecha de obtención del KYB (ej. "Miembro verificado desde Noviembre 2026").

- Métricas de reputación on-chain (Score, operaciones completadas, antigüedad comercial).


- RF-02.2 Búsqueda y Filtrado: Filtros por país, categoría de producto, antigüedad en la plataforma, Score de reputación y disponibilidad de aceptar pagos vía Escrow.

- RF-02.3 Contacto Directo: Sala de negociación o desbloqueo de canales directos (WhatsApp / WeChat / Email corporativo) exclusivo entre empresas verificadas.

## Módulo 3: Pasarela de Pagos en USDC (Directo y Escrow Opcional)

- RF-03.1 Creación de Orden Comercial: El proveedor o importador crea una orden especificando contraparte, monto en USDC (Mint: EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v), referencia de factura y

- Opción A: Pago Directo (Por defecto para relaciones con confianza).

- Opción B: Pago con Escrow Opcional (Recomendado para primeras operaciones).

- RF-03.2 Flujo Pago Directo:

- Se construye una transacción en Solana que transfiere USDC de la wallet del importador a la wallet del proveedor, adjuntando una instrucción del SPL Memo Program con el order_id hasheado.

- El indexador detecta la confirmación (finalized), guarda el tx_signature en la base de datos y actualiza el historial.

- RF-03.3 Flujo Escrow Opcional (Smart Contract Anchor):

- Depósito: El importador firma la transacción enviando los USDC a una cuenta PDA (Vault) controlada por el programa de Escrow en Solana.

- Liberación: Cuando el proveedor sube evidencia de embarque (Bill of Lading / guía aérea) o el importador confirma recepción, el importador firma la instrucción release_funds y el Smart Contract transfiere los USDC al proveedor.

- Resolución de Disputas: En caso de incumplimiento documentado, un mecanismo multisig (2 de 3: Importador, Proveedor, Árbitro Compliance) permite reembolsar o liberar los fondos.

## Modalidad de Pago:

## Módulo 4: Historial Comercial y Motor de Reputación

- RF-04.1 Registro Inmutable en Blockchain: Toda transacción (Directa o Escrow) queda registrada en Solana con su firma criptográfica (signature), monto y timestamp, permitiendo que cualquiera audite la veracidad del historial sin depender únicamente de la base de datos.

- RF-04.2 Cálculo del Score Comercial (0 a 1000 puntos):


- Antigüedad y Verificación KYB (25%): Tiempo activo desde la aprobación del KYB en la plataforma.

- Frecuencia y Recurrencia (35%): Cantidad de órdenes completadas y porcentaje de recompra entre las mismas partes (indicador clave de confianza real).

- Volumen Transaccionado (25%): Monto acumulado en USDC liquidado en la plataforma.

- Tasa de Éxito sin Disputas (15%): Porcentaje de operaciones (especialmente en Escrow) cerradas sin reclamos ni demoras.

## 5. Modelo de Datos (Híbrido DB + Referencia On-Chain)

## text

```
None
-- BASE DE DATOS OFF-CHAIN (PostgreSQL) --
[Users_Wallets]
- wallet_pubkey (PK, VARCHAR - Solana Base58)
- role (ENUM: IMPORTER, SUPPLIER, ADMIN)
- kyb_status (ENUM: PENDING, VERIFIED, REJECTED)
- joined_at (TIMESTAMP) -- Para mostrar "Cuándo empezó su
historial"
- verified_at (TIMESTAMP)
- reputation_score (INT, default 0)
[Company_Profiles]
- id (UUID, PK)
- wallet_pubkey (FK)
- legal_name (VARCHAR)
- registration_number (VARCHAR) -- NIT/SEPREC (BO) o BRN (HK)
- country (ENUM: BO, HK)
- industry (VARCHAR)
- description (TEXT)
- accepts_escrow (BOOLEAN)
[Orders_Ledger_Index]
- id (UUID, PK)
- importer_pubkey (FK)
- supplier_pubkey (FK)
- payment_mode (ENUM: DIRECT, ESCROW)
```


```
\- amount_usdc (DECIMAL)
- escrow_pda_address (VARCHAR, Nullable)
- solana_tx_signature (VARCHAR, Unique) -- Vínculo directo a
Solscan/Explorer
- status (ENUM: PENDING, FUNDED_ESCROW, COMPLETED, DISPUTED,
REFUNDED)
- settled_at (TIMESTAMP)
```

Usa el código con precaución.

## 6. Requerimientos No Funcionales y Seguridad

- 1. No Custodia Absoluta: En pagos directos, los fondos van wallet-to-wallet. En pagos con Escrow, los fondos están bloqueados en un Smart Contract auditado en Solana (PDA), nunca en una cuenta bancaria o wallet privada de la empresa.

- 2. Anti-Wash Trading (Integridad del Score):

- Solo puntúan transacciones entre wallets con KYB empresarial distinto (diferente NIT/BRN).

- Se cobra una comisión de protocolo (ej. 0.5% en pago directo / 1.0% en uso de Escrow) ejecutada atómicamente en la misma transacción de Solana, lo que monetiza la plataforma y hace costoso intentar simular volumen falso.

- 3. Finalidad Rápida: Gracias a Solana, la confirmación de pagos directos y bloqueos en Escrow ocurre en menos de 2 segundos, ofreciendo una experiencia de usuario fluida.

- 4. Privacidad Comercial: En el directorio público se muestra el Score, la antigüedad y rangos de volumen (ej. "10+ operaciones exitosas"), manteniendo ocultos los precios unitarios y detalles de facturas privadas.
