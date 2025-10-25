# Fast React Pizza Co.

Aplicación web desarrollada con React que muestra un menú de pizzas italianas, indicando nombre, ingredientes, precio y si están agotadas. También muestra si la pizzería está abierta según la hora actual.

---

## Instalación y ejecución

1. Clonar el repositorio:
   git clone <URL_DEL_REPOSITORIO>

2. Entrar en la carpeta del proyecto:
   cd <NOMBRE_DEL_PROYECTO>

3. Instalar dependencias:
   npm install

4. Ejecutar la aplicación:
   npm start

5. Abrir en el navegador:
   http://localhost:3000

---

## Dependencias

- React v18 o superior
- ReactDOM
- CSS para estilos

---

## Notas

- La lista de pizzas se encuentra en `index.js` como un arreglo de objetos (`name`, `ingredients`, `price`, `photoName`, `soldOut`).
- Las pizzas agotadas se muestran con la etiqueta `SOLD OUT`.
- La aplicación usa `ReactDOM.createRoot()` para renderizar los componentes.
