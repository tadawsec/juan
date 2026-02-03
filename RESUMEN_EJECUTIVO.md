# 📊 SISTEMA DE VENTAS DE PERFUMES - RESUMEN EJECUTIVO

**Fecha:** 3 de febrero de 2026  
**Propósito:** Sistema completo de gestión de ventas con multinivel, bonificaciones y control de inventario

---

## 🎯 INFORMACIÓN BÁSICA DEL PRODUCTO

| Concepto | Valor | Tipo |
|----------|-------|------|
| **Precio de Venta** | $5.00 USD | Fijo |
| **Costo del Producto** | 6.506 pesos colombianos | Configurable |
| **Costo de Mercancía** | $0.50 USD/unidad | Fijo |
| **Tasa de Cambio** | Variable | Configurable diariamente |

---

## 👥 RANGOS Y COMISIONES

### Estructura de Rangos

| Rango | < 20 Unidades | ≥ 20 Unidades | Notas |
|-------|---------------|---------------|-------|
| **Asesor Comercial** | 35% | 40% | Rango inicial |
| **Entrenador** | 40% | 45% | Segundo nivel |
| **Líder** | 45% | 50% | Rango superior |

### Ejemplo de Cálculo

**Vendedor:** Juan (Entrenador)  
**Ventas:** 25 unidades

```
Primeras 20 unidades: 20 × $5.00 × 40% = $40.00
Siguientes 5 unidades: 5 × $5.00 × 45% = $11.25
TOTAL COMISIÓN: $51.25
```

---

## 🌳 SISTEMA MULTINIVEL (4 NIVELES)

### Comisiones por Nivel

| Nivel | Comisión (cada 2 unidades) | Descripción |
|-------|---------------------------|-------------|
| **Nivel 1** | $0.35 | Reclutados directos |
| **Nivel 2** | $0.21 | Segundo nivel |
| **Nivel 3** | $0.14 | Tercer nivel |
| **Nivel 4** | $0.07 | Cuarto nivel (máximo) |

### Características Importantes

- ✅ Se calcula **DIARIAMENTE**
- ✅ Se descuenta del total de ventas del día
- ✅ Se paga **quincenal o mensualmente**
- ✅ Visible por período en el sistema

### Ejemplo de Cálculo Multinivel

**Estructura de Juan:**
- Nivel 1: María vendió 10 unidades → (10 ÷ 2) × $0.35 = $1.75
- Nivel 2: Pedro vendió 8 unidades → (8 ÷ 2) × $0.21 = $0.84
- Nivel 3: Ana vendió 6 unidades → (6 ÷ 2) × $0.14 = $0.42

**Total multinivel del día:** $3.01

---

## 💰 CAJA DE AHORRO

| Concepto | Valor | Regla |
|----------|-------|-------|
| **Aporte por unidad** | $0.50 USD | Por cada perfume vendido |
| **Meta total** | $100.00 USD | Una vez alcanzado, NO paga más |
| **Retiros** | Casos especiales | Se registran y descuentan del total |

### Características

- 📋 Casilla **OPCIONAL** para confirmar pago diario
- 🔄 Flexibilidad según situación del vendedor
- ⚠️ Retiros solo en emergencias (se registran en el sistema)

---

## 💵 DESCUENTOS DEL TOTAL DE VENTAS

### Cálculo de Ganancia Maira

```
Total Recaudado = Total unidades × $5.00

MENOS:
1. Costo del Producto = Total unidades × 6.506 pesos ÷ Tasa de cambio
2. Costo de Mercancía = Total unidades × $0.50
3. Total Multinivel = Suma de todas las ganancias multinivel del día
4. Gastos del Día = Monto variable (casilla opcional)

= GANANCIA MAIRA
```

---

## 🎁 BONIFICACIONES Y PREMIOS

### 1️⃣ Bonificación Diaria

| Requisito | Premio | Notas |
|-----------|--------|-------|
| Más de 30 unidades | 2 perfumes | Solo el mejor del día |
| | | Se registran como gasto a 6.506 pesos c/u |
| | | Del inventario general, NO de la carga |

### 2️⃣ Wild Star de la Semana

| Característica | Detalle |
|----------------|---------|
| **Período** | Lunes a Domingo |
| **Requisito** | Más de 150 unidades + ser el mejor |
| **Premio** | Editable cada semana |
| **Nombre** | Editable (puede cambiar) |
| **Foto** | Permite subir imagen del ganador/premio |

⚠️ **Importante:** Solo gana UNO. Todos compiten, pero debe superar 150 unidades.

---

## 📦 GESTIÓN DE INVENTARIO

### Conceptos Clave

**CARGAS:**
- Perfumes físicos que tiene cada vendedor
- NO se retornan al final del día
- Se actualizan según ventas + entregas

**Fórmula:**
```
Cargas mañana = Cargas hoy - Ventas hoy + Perfumes entregados hoy
```

**INVENTARIO GLOBAL:**
```
Inventario Total = Todas las cargas + Bodega
Inventario Final = Inventario Inicial + Entradas - Ventas del día
```

### Funciones del Sistema

- ✅ Registrar inventario real
- ✅ Ingresar nueva mercancía
- ✅ Descuento automático de ventas diarias
- ✅ Columna para "Perfumes entregados para mañana"

---

## 📍 CIUDADES Y REPORTES

### Ciudad del Reporte

- 🌎 Se selecciona en cada reporte diario
- 📊 Permite estadísticas por ciudad
- 🔄 La empresa se muda cada 1-2 meses
- 📍 **Ciudad actual:** Guayaquil

---

## 📋 ESTRUCTURA DEL REPORTE DIARIO

### Información General

1. ✅ Fecha del reporte
2. ✅ Ciudad
3. ✅ Tasa de cambio del día

### Por Cada Vendedor

- Nombre (lista desplegable)
- Cargas iniciales
- Unidades vendidas
- Perfumes restantes (auto-calculado)
- Comisión ganada (auto-calculado)
- Caja de ahorro (checkbox opcional)
- Perfumes entregados para mañana

### Totales del Día

- Total unidades vendidas
- Total recaudado
- Todos los descuentos
- Ganancia Maira

### Bonificaciones

- Ganador bonificación diaria (si aplica)
- Wild Star de la semana (al finalizar)

---

## 🔐 USUARIOS Y PERMISOS

### Super Administradores

**Autenticación:**
- Número de cédula
- Contraseña (NO encriptada en tabla)

**Permisos:**
- ✅ Ingresar reportes diarios
- ✅ Editar reportes (con palabra "CORREGIR")
- ✅ Asignar vendedores y rangos
- ✅ Configurar estructura multinivel
- ✅ Gestionar inventario
- ✅ Configurar parámetros del sistema
- ✅ Ver todo

### Vendedores (Solo Lectura)

**Pueden Ver (en orden de prioridad):**

1. **RANKINGS**
   - Ranking del día
   - Ranking de la semana
   - Ranking del mes
   - Wild Star semana pasada

2. **METAS Y BONIFICACIONES**
   - Progreso bonificación diaria (30 unidades)
   - Progreso Wild Star semanal (150 unidades)
   - Cuánto falta para alcanzar metas

3. **VENTAS Y GANANCIAS PERSONALES**
   - Unidades vendidas (día/semana/mes)
   - Comisiones ganadas (día/semana/mes)
   - Ganancias multinivel (día/semana/mes)
   - Progreso caja de ahorro

**NO Pueden:**
- ❌ Modificar nada
- ❌ Ingresar datos
- ❌ Editar información

---

## ✏️ EDICIÓN DE REPORTES

### Regla de Seguridad

Para editar un reporte anterior:

1. ⚠️ Escribir la palabra **"CORREGIR"** en casilla especial
2. 📝 Se registra automáticamente:
   - Fecha y hora de corrección
   - Usuario que corrigió
   - Qué se modificó
   - Valores anteriores y nuevos

---

## 🗄️ BASE DE DATOS (SUPABASE)

### Tablas Principales

1. **super_admins** - Usuarios administradores
2. **vendedores** - Información de vendedores
3. **rangos** - Catálogo de rangos
4. **multinivel_estructura** - Árbol multinivel
5. **reportes_diarios** - Reporte del día
6. **ventas_vendedor_diarias** - Detalle por vendedor
7. **caja_ahorro** - Acumulado por vendedor
8. **retiros_caja_ahorro** - Registro de retiros
9. **inventario** - Control de inventario
10. **configuracion** - Parámetros del sistema
11. **bonificaciones_semanales** - Wild Star
12. **bonificaciones_diarias** - Ganadores diarios
13. **multinivel_ganancias_diarias** - Cálculo multinivel
14. **log_ediciones** - Auditoría de cambios

---

## 📊 VISUALIZACIÓN PARA VENDEDORES

### Características de la Interfaz

- 📈 Gráficos visuales (barras, líneas)
- 🎨 Colores llamativos para rankings
- 🔔 Notificaciones de logros
- 👥 Comparativa con otros vendedores
- 📱 Responsive (funciona en móviles)
- 🔄 Actualización en tiempo real

---

## 📝 FÓRMULAS DE CÁLCULO RÁPIDO

### Comisión por Venta
```
Si unidades ≤ 20:
  Comisión = unidades × $5.00 × porcentaje_bajo

Si unidades > 20:
  Comisión = (20 × $5.00 × porcentaje_bajo) + 
             ((unidades - 20) × $5.00 × porcentaje_alto)
```

### Multinivel Diario
```
Por cada persona en nivel N:
  Ganancia = (unidades_vendidas ÷ 2) × comisión_nivel_N

Total multinivel = suma de todas las ganancias
```

### Caja de Ahorro
```
Aporte del día = unidades_vendidas × $0.50
Acumulado = suma histórica - retiros
Si acumulado ≥ $100: no paga más
```

### Ganancia Maira
```
Total recaudado = total_unidades × $5.00
Ganancia Maira = Total recaudado 
                - Costo productos 
                - Costo mercancía 
                - Multinivel total 
                - Gastos del día
```

### Cargas Siguiente Día
```
Cargas_mañana = Cargas_hoy - Ventas_hoy + Perfumes_entregados
```

---

## 🚀 PRÓXIMOS PASOS

### Fase 1: Base de Datos ✅
1. Ejecutar `supabase_tablas_completas.sql` en Supabase
2. Verificar creación de tablas
3. Ejecutar `guia_implementacion_consultas.sql` para configuración inicial

### Fase 2: Backend (API)
1. Crear endpoints para:
   - Login de super admins
   - Ingreso de reportes diarios
   - Consultas de rankings
   - Gestión de vendedores
   - Cálculos automáticos

### Fase 3: Frontend (Interfaz)
1. Panel de administración (super admins)
2. Dashboard de vendedores (solo lectura)
3. Sistema de visualización de datos
4. Gráficos y estadísticas

### Fase 4: Migración de Datos
1. Importar datos de enero 2023
2. Importar datos de febrero 2023
3. Importar datos actuales de febrero 2026

---

## 📞 CONTACTO Y SOPORTE

Para cualquier duda o modificación del sistema, consultar este documento como referencia principal.

**Archivos generados:**
1. `SISTEMA_VENTAS_PERFUMES_ESPECIFICACIONES.docx` - Documento completo
2. `supabase_tablas_completas.sql` - Scripts de base de datos
3. `guia_implementacion_consultas.sql` - Guía de uso y consultas
4. `RESUMEN_EJECUTIVO.md` - Este documento

---

**Última actualización:** 3 de febrero de 2026
