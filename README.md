# Nemotron ML Lectura

Herramienta de uso personal que permite a un asistente de IA local consultar el catálogo de Mercado Libre Argentina para comparar productos y precios.

## Qué hace
- Busca productos en el catálogo (`/products/search`).
- Muestra el detalle de un producto y sus ofertas con precio (`/products/{id}`, `/products/{id}/items`).
- Arma comparaciones, por ejemplo los 5 monitores de 27" más baratos, nuevos y en pesos.

## Qué no hace
- No publica, no modifica publicaciones, no compra, no pregunta ni gestiona ventas.
- Solo hace consultas de lectura (GET) a api.mercadolibre.com.
- No guarda datos de otros usuarios.

## Seguridad
- Las credenciales de la aplicación se guardan solo en la PC del usuario, fuera de este repositorio.
- Permisos solicitados: lectura y acceso offline.
