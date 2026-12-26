[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">DMVPN fase 2 con EIGRP</h1>

<p align="center"><a href="https://youtu.be/W1ePrYkyxNs">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/Documentacion%20Tecnica%20Profesional.pdf">Informe técnico</a> &nbsp; · &nbsp; <a href="./configs/">Archivos de configuración</a></p>

Relaciona el concentrador y las dos sucursales con los registros NHRP. Revisa las sesiones e IPsec por separado de la prueba entre sede y sucursal.

> **Laboratorio histórico.** IKEv1 está obsoleto. Se conserva para comparar y mantener instalaciones anteriores. [RFC 9395](https://www.rfc-editor.org/rfc/rfc9395.html)

![Topología original · DMVPN fase 2 con EIGRP](images/01_topologia_general.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [Registros en el concentrador](images/04_r1_show_ip_nhrp.png) | Imagen 04 |
| 2 | [Par de la sucursal](images/05_r3_show_crypto_isakmp_sa.png) | Imagen 05 |
| 3 | [Detalle IPsec I](images/06_r2_show_crypto_ipsec_sa_parte1.png) | Imagen 06 |
| 4 | [Detalle IPsec II](images/07_r2_show_crypto_ipsec_sa_parte2.png) | Imagen 07 |
| 5 | [Sede a sucursal](images/02_ping_pc_hub_a_pc_spoke1.png) | Imagen 02 |

Para demostrar una ruta directa entre sucursales hace falta más que un ping desde la sede. Registra el siguiente salto y la traza entre sucursales.

[Todas las capturas](./images/) · [Hoja de comprobación](docs/check.es.md) · [Cisco DMVPN](https://www.cisco.com/c/en/us/support/docs/security/dynamic-multipoint-vpn-dmvpn/111976-dmvpn-troubleshoot-00.html)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
