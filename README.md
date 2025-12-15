¡Este proyecto implementa una solución de tipo Gateway o puente de integración. Su función principal es consumir datos desde un servidor GraphQL externo y exponerlos a través de una API REST convencional, permitiendo una gestión híbrida de la información.

Funcionamiento del Sistema
El sistema opera bajo una lógica de "Middleware de Consumo", actuando como intermediario entre el cliente y la fuente de datos original:

1.  Puente de Servicios: Se conecta mediante peticiones HTTP (`POST`) a un servidor GraphQL activo en `localhost:4000`.
2.  Persistencia Volátil: Los datos recuperados no se guardan en una base de datos física, sino en estructuras de memoria local (arrays) para permitir prototipado rápido y manipulación temporal
   
    Sincronización: A través del endpoint `/fetch`, el sistema "tira" (pull) los datos desde GraphQL y los normaliza localmente.
    CRUD Local: Una vez los datos están en memoria, se pueden administrar con verbos REST estándar (GET, POST, PUT, DELETE).


El proyecto sigue una estructura modular para garantizar la escalabilidad:

Patrón de Diseño: MVC (Modelo-Vista-Controlador), asegurando la separación entre la lógica de consumo/negocio y el enrutamiento.
Cliente HTTP: Implementación nativa de `fetch` para la ejecución de *queries* al servidor GraphQL.
Identidad: Generación de identificadores únicos (`localId`) mediante la librería nativa `crypto.randomUUID()`.

Endpoints de la API

Todas las rutas se encuentran bajo el prefijo: `/api/graphql`

| Método | Endpoint | Acción | Descripción Técnica |
| :--- | :--- | :--- | :--- |
| `GET` | `/fetch` | **Sincronizar** | **Punto de Entrada:** Ejecuta la query `getAllUsers` contra el servidor GraphQL y puebla la memoria local. |
| `GET` | `/` | **Listar** | Retorna todos los elementos almacenados actualmente en memoria (`findAll`). |
| `GET` | `/:id` | **Buscar** | Recupera un elemento específico por su ID local (`findById`). |
| `POST` | `/` | **Crear** | Inserta un nuevo objeto en el arreglo en memoria (`addItem`). |
| `PUT` | `/:id` | **Editar** | Actualiza los campos de un elemento existente (`updateItem`). |
| `DELETE`| `/:id` | **Eliminar** | Remueve un elemento del arreglo local (`deleteItem`). |
