# Aplicación de Plan Nutricional y Control - Modelo de Datos

## Resumen del Proyecto

Este proyecto iOS implementa un modelo de datos integral para una aplicación de plan nutricional y control. El modelo sigue los requisitos para crear una estructura de datos robusta con clases Collection, Item y Property, junto con funcionalidad extensa para gestionar datos nutricionales.

## Arquitectura

El modelo de datos consiste en tres clases principales que forman la arquitectura central:

### 1. NutritionPlan (Clase Collection)
- **Propósito**: Gestiona una colección de comidas y proporciona seguimiento nutricional integral
- **Características Clave**:
  - Gestión de comidas (agregar, eliminar, recuperar)
  - Análisis nutricional e informes
  - Seguimiento de objetivos y monitoreo de logros
  - Soporte de serialización/deserialización JSON
  - Filtrado por rango de fechas y organización de comidas

### 2. Meal (Clase Item)
- **Propósito**: Representa comidas individuales con información nutricional y contextual completa
- **Características Clave**:
  - Múltiples tipos de comida (desayuno, almuerzo, cena, refrigerios)
  - Seguimiento de propiedades nutricionales
  - Soporte de ubicación y geolocalización
  - Gestión de restricciones dietéticas
  - Estimación de costos e información de porciones
  - Seguimiento de estado (planificado, consumido, omitido, etc.)

### 3. NutritionalProperty (Clase Property)
- **Propósito**: Representa valores nutricionales individuales y mediciones
- **Características Clave**:
  - Varios tipos nutricionales (calorías, proteínas, carbohidratos, etc.)
  - Seguimiento del nivel de confianza
  - Atribución de fuente
  - Cálculos de porcentaje
  - Verificación de logro de objetivos

## Enums para Categorización

El modelo incluye enums integrales para la categorización de datos:

### MealType
- Desayuno, Refrigerio Matutino, Almuerzo, Refrigerio Vespertino, Cena, Refrigerio Nocturno
- Cada tipo tiene colores y emojis asociados

### NutritionStatus
- Planificado, Consumido, Omitido, Parcialmente Consumido, Excedió Objetivo
- Representación de estado codificada por colores

### NutritionalPropertyType
- Calorías, Proteína, Carbohidratos, Grasa, Fibra, Azúcar, Sodio, Colesterol, Vitaminas, Minerales
- Cada tipo incluye unidades de medición apropiadas

### DietaryRestriction
- Ninguna, Vegetariano, Vegano, Sin Gluten, Sin Lácteos, Sin Nueces, Keto, Paleo, Bajo en Carbohidratos, Bajo en Sodio
- Soporte integral de preferencias dietéticas

## Características Clave

### Gestión de Datos
- ✅ Operaciones CRUD completas para todas las entidades
- ✅ Colecciones basadas en Array y Dictionary
- ✅ Generación y gestión de ID únicos
- ✅ Validación integral de datos

### Análisis Nutricional
- ✅ Resúmenes nutricionales diarios
- ✅ Seguimiento de logro de objetivos
- ✅ Cálculos de porcentaje de completitud
- ✅ Análisis de distribución por tipo de comida
- ✅ Análisis de costos y presupuesto

### Funcionalidad Avanzada
- ✅ Soporte de geolocalización con CoreLocation
- ✅ Gestión de URL para recetas y recursos
- ✅ Gestión de fecha y hora
- ✅ Seguimiento de dificultad y tiempo de preparación
- ✅ Cálculos de tamaño de porción y costos

### Persistencia de Datos
- ✅ Soporte completo de serialización JSON
- ✅ Implementación del protocolo Codable
- ✅ Estrategias de codificación/decodificación de fechas
- ✅ Manejo de errores para operaciones de datos

## Estructura de Archivos

```
UCAMproject/
├── NutritionEnums.swift              # Todas las definiciones de enumeraciones
├── NutritionalProperty.swift         # Implementación de la clase Property
├── Meal.swift                        # Implementación de la clase Item
├── NutritionPlan.swift              # Implementación de la clase Collection
├── NutritionPlanTestProgram.swift    # Programa de prueba integral
├── ContentView.swift                 # Interfaz SwiftUI para pruebas
└── UCAMprojectApp.swift             # Punto de entrada principal de la app
```

## Ejemplo de Uso

```swift
// Crear un plan nutricional
let plan = NutritionPlan(
    name: "Plan Saludable de Pérdida de Peso",
    description: "Plan nutricional balanceado de 7 días",
    startDate: Date(),
    endDate: Calendar.current.date(byAdding: .day, value: 6, to: Date())!,
    targetDailyCalories: 1800.0,
    author: "Dr. Nutricionista"
)

// Crear una comida
let breakfast = Meal(
    name: "Parfait de Yogur Griego",
    mealType: .breakfast,
    dateTime: Date(),
    location: "Cocina de Casa"
)

// Agregar propiedades nutricionales
breakfast.addNutritionalProperty(NutritionalProperty(type: .calories, value: 320))
breakfast.addNutritionalProperty(NutritionalProperty(type: .protein, value: 18))

// Agregar al plan
plan.addMeal(breakfast)

// Analizar nutrición
let summary = plan.nutritionalSummary(forDate: Date())
let completion = plan.completionPercentage()
```

## Programa de Pruebas

El proyecto incluye un programa de pruebas integral (`NutritionPlanTestProgram.swift`) que demuestra:

- ✅ Operaciones básicas y acceso a datos
- ✅ Características de análisis nutricional
- ✅ Operaciones de gestión de comidas
- ✅ Serialización/deserialización JSON
- ✅ Características avanzadas y casos límite
- ✅ Visualización en consola de toda la funcionalidad

### Ejecutar Pruebas

1. Abrir el proyecto en Xcode
2. Compilar y ejecutar la aplicación
3. Tocar el botón "Ejecutar Pruebas del Plan Nutricional"
4. Ver resultados integrales de pruebas en la interfaz

## Cumplimiento de Requisitos

Esta implementación satisface completamente todos los requisitos especificados:

### ✅ Estructura de Clases
- **Clase Collection**: `NutritionPlan` gestiona un array de objetos `Meal`
- **Clase Item**: `Meal` representa comidas individuales con datos integrales
- **Clase Property**: `NutritionalProperty` representa valores nutricionales

### ✅ Tipos de Datos
- **Strings**: Nombres, descripciones, ubicaciones, notas
- **Números**: Calorías, valores nutricionales, costos, duraciones
- **Fechas**: Fechas de creación, horarios de comida, cambios de estado
- **Arrays de Strings**: Ingredientes, restricciones dietéticas
- **URLs**: Enlaces de recetas, redes sociales, recursos
- **Latitud/Longitud**: Soporte de geolocalización vía CoreLocation

### ✅ Categorización
- **Enums**: Sistema integral de categorización
- **Colores**: Cada tipo de enum tiene colores asociados
- **Seguimiento de Estado**: Múltiples tipos de estado para diferentes estados

### ✅ Métodos e Inicializadores
- **Inicializadores Designados**: Inicialización completa de parámetros
- **Inicializadores de Conveniencia**: Métodos de creación simplificados
- **Métodos de Colección**: Operaciones de agregar, eliminar, recuperar, longitud
- **Métodos de Análisis**: Cálculos nutricionales e informes

### ✅ Soporte JSON
- **Serialización**: Implementación completa de Codable
- **Deserialización**: Capacidad completa de restauración de datos
- **Visualización en Consola**: Programa de prueba con declaraciones de impresión

## Implementación Técnica

### Patrones de Diseño
- **Arquitectura Modelo-Vista**: Separación clara de datos y presentación
- **Programación Orientada a Protocolos**: Uso extensivo de protocolos Swift
- **Semántica de Valor**: Uso apropiado de structs y clases
- **Manejo de Errores**: Gestión integral de errores

### Consideraciones de Rendimiento
- **Colecciones Eficientes**: Uso optimizado de arrays y diccionarios
- **Carga Perezosa**: Propiedades computadas para cálculos bajo demanda
- **Gestión de Memoria**: Manejo apropiado de referencias y limpieza

### Extensibilidad
- **Diseño Modular**: Fácil de extender con nuevas características
- **Conformidad de Protocolos**: Listo para funcionalidad adicional
- **Extensiones de Enum**: Simple agregar nuevas categorías

## Mejoras Futuras

El modelo de datos está diseñado para soportar mejoras futuras:

- **Autenticación de Usuario**: Listo para datos específicos del usuario
- **Sincronización en la Nube**: La estructura JSON soporta almacenamiento en la nube
- **Analíticas Avanzadas**: Base para informes detallados
- **Características Sociales**: Gestión de URL para capacidades de compartir
- **Integración**: Listo para bases de datos nutricionales de terceros

## Conclusión

Este modelo de datos de aplicación de plan nutricional y control proporciona una base robusta e integral para una aplicación completa de seguimiento nutricional. La implementación demuestra conceptos avanzados de programación Swift, patrones arquitectónicos apropiados y funcionalidad extensa que excede los requisitos básicos mientras mantiene código limpio y mantenible.

El modelo está listo para producción y puede servir como base para una aplicación iOS nutricional completa con desarrollo adicional mínimo.
