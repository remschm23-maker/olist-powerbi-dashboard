# Dashboard de e-commerce Olist en Power BI

Ventas que crecen 2.4 veces, pero entregas tardías que bajan la calificación de 4.3 a 2.3 estrellas y solo un 3% de clientes que vuelve a comprar.

![Resumen](images/Resumen.PNG)

## Contexto
El Gerente de Operaciones de Olist, un marketplace brasileño, pidió un informe para la reunión trimestral: cómo va el negocio y dónde se pierden clientes. Periodo analizado: ene 2017 – ago 2018.

Preguntas de negocio:
1. ¿Cómo evolucionan las ventas, las órdenes y el ticket promedio en el tiempo?
2. ¿Qué categorías de producto y qué estados generan más ventas?
3. ¿Qué porcentaje de las entregas llega tarde y en qué estados se concentra?
4. ¿Los retrasos bajan la calificación que deja el cliente?
5. ¿Qué vendedores concentran más problemas de entrega?
6. ¿Cuántos clientes vuelven a comprar?

## Datos y limpieza
- Fuente: Brazilian E-Commerce Public Dataset by Olist (Kaggle), 7 de sus 9 archivos CSV.
- 112,279 productos vendidos en 98,353 órdenes.
- Periodo filtrado a ene 2017 – ago 2018: 2016 y sep–oct 2018 tienen muy pocas órdenes.
- 547 órdenes con más de una reseña: se promedian por orden para no duplicar ventas.
- Categorías traducidas al inglés y agrupadas en 12 macrocategorías.
- Ventas = GMV (suma del precio de los productos, sin flete). No es el ingreso de Olist, que cobra una comisión.

## Modelo
Modelo estrella: FactVentas (1 fila = 1 producto vendido) y 4 dimensiones (DimFecha, DimClientes, DimProductos y DimVendedores), con relaciones de 1 a muchos en una sola dirección. 25 medidas DAX, incluidas 6 de títulos dinámicos.

![Modelo](images/dimensiones.PNG)

## Hallazgos
- Crecimiento: ene–ago 2018 vendió 2.4 veces lo de ene–ago 2017 (R$7.39M contra R$3.11M).
- Retención: solo el 3.0% de los clientes volvió a comprar.
- Entregas: el 6.8% llega tarde; sube a 12.4% en noviembre 2017 (Black Friday) y a 14–19% en feb–mar 2018.
- Geografía: el Nordeste tiene 12.8% de entregas tardías, el doble que el Sudeste (6.1%). Los envíos al Nordeste se retrasan el doble, salgan de donde salgan.
- Satisfacción: una orden tardía recibe 2.3 estrellas contra 4.3 de una a tiempo; el 62% de las tardías deja una reseña mala, contra el 9% de las a tiempo.
- Vendedores: 38 vendedores con 30+ órdenes superan el 15% de entregas tardías. La correlación entre % de entregas tarde y calificación es −0.53 (calculada aparte en Python).

## Recomendaciones
1. Reforzar la logística antes de Black Friday.
2. Buscar socios de última milla en el Nordeste.
3. Investigar feb–mar 2018: los retrasos subieron sin un pico de demanda. Queda como pregunta abierta para el equipo de logística.
4. Dar seguimiento a los 38 vendedores con más de 15% de retrasos.
5. Probar un incentivo de segunda compra.

## Páginas del dashboard
| Página | Qué muestra |
|---|---|
| Resumen | KPIs, ventas mensuales, productos y estados |
| Logística | Retrasos por región y por mes, calificación y reseñas |
| Vendedores | Vendedores con problemas, dispersión y matriz origen–destino |

![Logística](images/Logistica.PNG)

![Vendedores](images/Vendedores.PNG)

## Herramientas
Power BI Desktop, Power Query y DAX.
