# Proyecto Predicción de Finca Raíz — Estimador de precios de vivienda
Aplicación web académica que utiliza machine learning para estimar el precio de venta de casas y apartamentos en Medellín y Bogotá, a partir de características del inmueble.

El proyecto combina un modelo predictivo con un formulario web y un mapa que ayuda a seleccionar la ubicación. También permite consultar inmuebles comparables cuando hay registros disponibles para el sector.
Proyecto independiente y académico. No es un servicio oficial de avalúos ni está afiliado al portal inmobiliario FincaRaíz. Las estimaciones no sustituyen una valoración profesional.

## Funcionalidades
- Estimación del precio de venta de casas y apartamentos.
- Selección de ciudad, barrio o sector, estrato y antigüedad.
- Ingreso de área construida, habitaciones, baños y garajes.
- Mapa interactivo para orientar la selección del sector.
- Visualización del precio estimado y de anuncios comparables, cuando existen datos disponibles.
- Validación de campos del formulario.
  
## Tecnologías
- **Modelo predictivo** en	Python, scikit-learn, Random Forest
- **Backend:**	FastAPI, Uvicorn
- **Frontend:**	HTML, Jinja2, Bootstrap 5, JavaScript
- Mapa	Leaflet

## Variables utilizadas
Tipo de propiedad, ciudad, barrio o sector, estrato, antigüedad, área construida (m²), número de habitaciones, baños y garajes.

## Flujo de funcionamiento
1. El usuario registra las características del inmueble.
2. La aplicación valida los datos introducidos.
3. El backend prepara las características para el modelo entrenado.
4. El modelo RandomForestRegressor genera la estimación.
5. La interfaz muestra el resultado y, si existen, inmuebles comparables.

## Integrantes:
Ximena Gaibao
Juan Camilo Espinosa
Jaider Barrios
Santiago Higuita

Este es el final de Proyecto Tech 2
