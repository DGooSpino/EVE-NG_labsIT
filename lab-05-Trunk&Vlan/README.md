# Lab 05: Conectar switches por un enlace troncal (802.1Q y Native VLAN)

En este laboratorio amplié la topología del Lab 01 para unir dos switches (`SW1` y `SW2`) con un solo cable capaz de llevar varias VLANs sin mezclarlas.

## Qué hice en palabras simples

- Conecté `SW1` y `SW2` por `GigabitEthernet0/1` usando un enlace troncal **802.1Q**, para que las etiquetas de VLAN crucen entre switches.
- Definí la **VLAN 99** como *Native VLAN* en ambos extremos (en lugar de dejar la VLAN 1 sin etiqueta) y bloqueé la negociación automática con `switchport nonegotiate`.
- Restringí el troncal solo a las VLANs `10,20,99` para no pasar tráfico innecesario.
- En `SW2`, creé las mismas VLANs (`10`, `20`, `99`), asigné `PC3` a la VLAN `10` (`Fa0/1`), activé `portfast` y `bpduguard`, y apagué los puertos libres (`Fa0/2-24` y `GigabitEthernet0/2`).

## Qué demostró la prueba

- `show interfaces trunk` confirma que el enlace está activo en modo troncal con Native VLAN `99` en ambos switches.
- Dos PCs en la **misma VLAN** (como `PC1` en `SW1` y `PC3` en `SW2`) sí pueden comunicarse cruzando el troncal.
- Dos PCs en **distintas VLANs** (como `PC3` en VLAN 10 y `PC2` en VLAN 20) siguen aisladas sin un router o capa 3.
