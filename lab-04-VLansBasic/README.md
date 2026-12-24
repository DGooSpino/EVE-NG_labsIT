# Lab 01: Separar equipos en un switch (VLANs)

En este laboratorio aprendí la lógica básica de cómo un switch divide una red en grupos aislados, sin meterme todavía en routers ni internet.

## Qué hice en palabras simples

- Dividí el switch (`Catalyst 2960-24TT`) en dos grupos separados usando **VLANs**: **VLAN 10 (`TI`)** para `PC1` (`Fa0/1`) y **VLAN 20 (`SELL`)** para `PC2` (`Fa0/2`).
- Dejé ambas PCs en la misma subred (`10.1.10.0/24`) sin *gateway* para comprobar que el bloqueo ocurre en el switch, no por tener rangos distintos.
- Apagué los puertos libres (`Fa0/3` a `Fa0/21` y resto del rango) para que nadie pueda enchufar un equipo por error o con malas intenciones.
- Confirmé con `show vlan brief` y `show int status` que los puertos activos están en su grupo y los demás apagados.

## Qué demostró la prueba

- Si `PC1` intenta hacer `ping` a `PC2`, falla (`Request timed out`), porque el switch no deja pasar tráfico entre grupos distintos sin un router o capa 3 de por medio.
- El switch sigue mostrando los puertos apagados dentro de la `VLAN 1` en `show vlan brief`; eso es normal y no significa que estén funcionando.

## Lo que me falta cerrar

- Ponerle nombre claro al equipo (`SW1`).
- Apagar los puertos Gigabit que no estoy usando (sobre todo `GigabitEthernet0/2`).
- Guardar los cambios en memoria (`write memory`) para no perderlos al reiniciar.