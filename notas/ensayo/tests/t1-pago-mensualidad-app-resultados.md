---
source: real
test: T1
test_type: fake-door
belief: "[feature: pago-mensualidad-app] [value] Al menos el 15 % de los mensualistas de The Parking que pagan en taquilla o por link y no tienen Flypass se registra y paga una mensualidad por la app cuando se le ofrece."
signal: "registros con medio de pago desde el link del grupo A ÷ mensajes entregados al grupo A. Umbral: ≥ 15 %. Dato descriptivo, sin umbral: % de esos registros que marcaron la casilla de cobro automático."
dates: 2026-12-23 a 2027-01-06
planned: 110
ran: 113
---

# Resultados de T1: puerta falsa "paga tu mensualidad en la app"

## Registros

Una fila por visitante de la página de oferta con `grupo=A`. Los visitantes que no se registraron
quedan como sesión anónima. Datos de envío al final, en las notas de la ejecución.

| id | usuario | procedencia | parqueadero (`parqueadero=`) | canal | visita a la página | registro iniciado | registro con medio de pago | medio de pago | `cobro_auto` | comentario | notas |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | Andrés Felipe Rojas | real | Torre Caoba | WhatsApp | 2026-12-23 08:14 | 2026-12-23 08:16 | 2026-12-23 08:21 | tarjeta de crédito | si | | 7 min de punta a punta |
| P02 | Luz Marina Ospina | real | Torre Caoba | WhatsApp | 2026-12-23 08:40 | 2026-12-23 08:42 | 2026-12-23 08:55 | recarga PSE | no | "Yo pago siempre con PSE, ¿eso sí sirve o toca tarjeta?" (chat de soporte) | escribió a soporte antes de terminar |
| P03 | Jhon Fredy Castaño | real | Torre Caoba | WhatsApp | 2026-12-23 12:10 | 2026-12-23 12:11 | 2026-12-23 12:19 | tarjeta de crédito | si | | |
| P04 | Camila Restrepo | real | Torre Caoba | WhatsApp | 2026-12-24 07:52 | 2026-12-24 07:53 | 2026-12-24 08:01 | tarjeta de crédito | si | "El señor de la taquilla me dijo que mejor lo hiciera de una" (chat de soporte) | registro hecho en la taquilla, el cajero le ayudó con la app |
| P05 | Hernando Vélez | real | Torre Caoba | WhatsApp | 2026-12-24 07:58 | 2026-12-24 08:03 | 2026-12-24 08:20 | | no | | taquilla, ayuda del cajero. tipo de medio de pago no quedó guardado |
| P06 | Daniela Muñoz | real | Torre Caoba | WhatsApp | 2026-12-24 08:05 | 2026-12-24 08:07 | 2026-12-24 08:15 | tarjeta débito | no | | taquilla, ayuda del cajero |
| P07 | Sebastián Arango | real | Torre Caoba | WhatsApp | 2026-12-28 19:30 | 2026-12-28 19:31 | 2026-12-28 19:40 | tarjeta de crédito | no | "Mi hermano me pasó esto, yo parqueo ahí a veces pero por horas" (chat de soporte) | link reenviado. dice que no es mensualista |
| P08 | Paola Gutiérrez | real | Torre Caoba | WhatsApp | 2026-12-29 21:05 | 2026-12-29 21:06 | 2026-12-29 21:14 | tarjeta de crédito | si | | |
| P09 | sesión anónima | real | Torre Caoba | WhatsApp | 2026-12-23 09:30 | | | | | | solo visita, 40 s en la página |
| P10 | sesión anónima | real | Torre Caoba | WhatsApp | 2026-12-28 13:12 | | | | | | |
| P11 | Mauricio Ríos | real | Torre Caoba | WhatsApp | 2026-12-23 18:02 | 2026-12-23 18:04 | | | si | | se fue en el paso de medio de pago |
| P12 | Natalia Herrera | real | Plaza Nogal | correo | 2026-12-23 10:02 | 2026-12-23 10:05 | 2026-12-23 10:30 | tarjeta de crédito | si | | abrió en computador, terminó en el celular |
| P13 | Ricardo Salazar | real | Plaza Nogal | correo | 2026-12-23 14:20 | 2026-12-23 14:22 | 2026-12-24 09:10 | tarjeta de crédito | no | | terminó al día siguiente desde el celular |
| P14 | Adriana Cárdenas | real | Plaza Nogal | correo | 2026-12-24 11:45 | 2026-12-24 11:47 | 2026-12-24 11:58 | recarga PSE | no | | |
| P15 | Felipe Montoya | real | Plaza Nogal | correo | 2026-12-28 08:30 | 2026-12-28 08:31 | 2026-12-28 08:44 | tarjeta de crédito | si | "Por fin, la fila de fin de mes es eterna" (respuesta al correo) | |
| P16 | Gloria Patiño | real | Plaza Nogal | correo | 2026-12-30 23:10 | 2026-12-30 23:12 | 2026-12-31 07:35 | | no | | medio de pago registrado el día después del corte |
| P17 | Marcela Duque | real | Plaza Nogal | correo | 2026-12-23 10:15 | 2026-12-23 10:18 | | | no | | en computador. la pantalla pedía descargar la app |
| P18 | sesión anónima | real | Plaza Nogal | correo | 2026-12-24 15:40 | | | | | | |
| P19 | Óscar Jiménez | real | Plaza Nogal | correo | 2026-12-28 17:05 | 2026-12-28 17:07 | | | no | | intentó tarjeta débito dos veces, rechazada |
| P20 | sesión anónima | real | Plaza Nogal | correo | 2026-12-23 10:20 y 2026-12-28 16:02 | | | | | | misma sesión, dos visitas |
| P21 | Wilson Pérez | real | Calle 72 | WhatsApp | 2026-12-23 08:20 | 2026-12-23 08:22 | 2026-12-23 08:35 | tarjeta de crédito | no | | el onboarding detectó cuenta existente. cuenta Flypass creada en 2024, inició sesión y agregó otra tarjeta |
| P22 | Diana Lucía Bernal | real | Calle 72 | WhatsApp | 2026-12-24 13:00 | 2026-12-24 13:01 | 2026-12-24 13:09 | tarjeta de crédito | si | "Listo, pero ojalá sí lo activen, porque este mes igual me tocó ir" (chat de soporte) | |
| P23 | Carlos Eduardo Niño | real | Calle 72 | WhatsApp | 2026-12-29 18:45 | 2026-12-29 18:47 | 2026-12-29 18:58 | tarjeta débito | no | | |
| P24 | sesión anónima | real | Calle 72 | WhatsApp | 2026-12-23 08:31 | | | | | | |
| P25 | sesión anónima | real | Calle 72 | WhatsApp | 2026-12-24 12:50 | | | | | | |
| P26 | Yesenia Torres | real | Calle 72 | WhatsApp | 2026-12-28 20:15 | 2026-12-28 20:16 | | | no | "Me pidió foto de la cédula y ahí lo dejé" (chat de soporte) | se fue en verificación de identidad |
| P27 | sesión anónima | real | Calle 72 | WhatsApp | 2026-12-29 07:44 | | | | | | |
| P28 | Jorge Iván Mejía | real | Alcázar | correo | 2026-12-24 09:15 | 2026-12-24 09:18 | 2026-12-24 09:40 | tarjeta de crédito | no | | |
| P29 | Sandra Milena Quintero | real | Alcázar | correo | 2026-12-28 11:00 | 2026-12-28 11:03 | 2026-12-28 11:30 | recarga PSE | no | | |
| P30 | Germán Ruiz | real | Alcázar | correo | 2026-12-24 09:50 | 2026-12-24 09:52 | | | no | | se fue en medio de pago |
| P31 | Liliana Acosta | real | Alcázar | correo | 2026-12-28 15:20 | 2026-12-28 15:24 | | | si | "No me deja seguir desde el computador, ¿toca bajar la app sí o sí?" (respuesta al correo) | nadie le contestó el correo antes del corte |
| P32 | sesión anónima | real | Alcázar | correo | 2026-12-24 10:05 | | | | | | |
| P33 | sesión anónima | real | Alcázar | correo | 2026-12-29 14:30 | | | | | | |
| P34 | sesión anónima | real | Alcázar | correo | 2026-12-30 08:12 | | | | | | |
| P35 | sesión anónima | real | (vacío) | | 2026-12-29 11:48 | | | | | | llegó con `grupo=A` pero sin `parqueadero` |

## Notas de la ejecución

- Corte el 2026-12-30. The Parking envió el 2026-12-23 por WhatsApp (Torre Caoba, Calle 72) y por correo (Plaza Nogal). Alcázar salió el 2026-12-24 por correo, un día tarde, por un error en su lista.
- The Parking reportó 126 mensajes enviados y 113 entregados al grupo A. Además mandó, sin que se le pidiera, el desglose enviados / entregados: Torre Caoba 36 / 34, Plaza Nogal 33 / 29, Calle 72 28 / 27, Alcázar 29 / 23. Torre Caoba y Plaza Nogal tienen lista de espera; Calle 72 y Alcázar no.
- El 2026-12-24 en la mañana, el cajero de Torre Caoba mostró el mensaje en la taquilla y ayudó a instalar la app a quienes llegaban a pagar. No estaba en el diseño; se supo por el chat de soporte.
- El reporte por grupo del onboarding no distingue cuenta nueva de cuenta existente. P21 se identificó revisando a mano la fecha de creación de su cuenta; no se revisaron las demás.
- En 2 registros con medio de pago no quedó guardado el tipo de medio (P05, P16).
- Consolidación cerrada el 2027-01-06.
