# Alejandría MakeUp

Sistema de inventario y punto de venta para una tienda de maquillaje en Colombia. Funciona en un solo computador y sin internet.

**Java 21 · Spring Boot 4.1 · SQLite · Flyway · React 18 · Vite**

## Qué hace

- **Ventas:** cobro, recibo en PDF y anulación.
- **Inventario:** productos con variantes, stock mínimo, ajustes y carga inicial.
- **Compras:** proveedores, recepción, corrección y anulación.
- **Caja:** apertura, movimientos y cierre a ciegas.
- **Métricas:** resultados del negocio a partir de las ventas.
- **Usuarios:** PIN cifrado con BCrypt y dos roles.
- **Respaldos** de la base de datos.

## Decisiones técnicas

| Decisión | Motivo |
|---|---|
| El stock es la suma de los movimientos, no un campo | Cada unidad se puede rastrear. Los movimientos nunca se editan ni se borran |
| Cada venta guarda precio y costo del momento | Cambiar un precio no altera las métricas anteriores |
| El dinero es `long`, en pesos enteros | SQLite guarda los decimales como punto flotante |
| El costo promedio se recalcula recorriendo los movimientos | Una fórmula agregada falla si hay ventas entre dos compras |
| En el cierre de caja se cuenta antes de ver el valor esperado | El conteo no se ajusta al resultado |

La especificación completa está en [docs/ESPECIFICACION.md](docs/ESPECIFICACION.md).

## Cómo ejecutarlo en Ubuntu

Necesitas Java 21 y Maven. Maven descarga Node.js y compila el frontend.

```bash
git clone https://github.com/marcofidel-dev/Inventario-Alejandria-Make-Up-1.1.git
cd Inventario-Alejandria-Make-Up-1.1
mvn package
java -jar target/pos.jar --spring.profiles.active=dev
```

Abre http://localhost:8080. El perfil `dev` crea datos de ejemplo y muestra los PIN de prueba en la consola. En Ubuntu, los datos quedan en `~/.config/AlejandriaMakeUp/dev`.

En la tienda se usa en Windows. La app con ícono se genera con `empaquetado/empaquetar.ps1`.

## Pruebas

Casi 300 pruebas en el backend y 169 en el frontend.

```bash
mvn test
cd frontend && npm install && npm test
```

`npm run guardas` revisa además las reglas de diseño, como el contraste de los colores.

## Autor

Marco Fidel Chamarravi · [GitHub](https://github.com/marcofidel-dev) · [LinkedIn](https://www.linkedin.com/in/marco-fidel-dev)
