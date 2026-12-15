# Retama Studio: web en 4 idiomas con un asistente de IA en WhatsApp

**Tipo:** mi propio estudio, hecho y gestionado por mí de principio a fin (no es un proyecto de cliente)
**Dónde:** Adeje, Tenerife
**Cuándo:** noviembre y diciembre de 2026
**En línea:** https://retama.eu

## El problema

Los pequeños negocios del sur de Tenerife (salones, barcos, excursiones, restaurantes) reciben casi todas las consultas por WhatsApp, en español, inglés, alemán y ruso, y muchas veces de noche. El dueño no puede contestar rápido a todos, y muchos negocios apenas aparecen en Google ni en las respuestas de los buscadores con IA. Quería una web para mi estudio que ofreciera una solución a esto y que demostrara que funciona, usándola primero en mi propio negocio.

## Qué hice

1. **Web del estudio, retama.eu.** Estática, pensada para móvil, en ES / EN / DE / RU, alojada en Netlify. Página local para Adeje, blog en varios idiomas, datos estructurados (schema), sitemap y un archivo llms.txt para que los buscadores con IA entiendan la oferta.
2. **Asistente de IA en la web y en WhatsApp.** Un solo Cloudflare Worker atiende el chat de la web y el webhook de WhatsApp. Responde solo con una ficha fija de datos del estudio: no inventa precios y no confirma reservas.
3. **Reglas para pasar la conversación a una persona.** El bot solo contesta a contactos nuevos. No escribe a contactos guardados ni a quien haya hablado conmigo en los últimos 6 meses. Si alguien pide hablar con una persona, quiere reservar o pagar, o pregunta algo fuera de los datos, avisa de que contesto yo en el mismo chat y se calla 24 horas. Cuando escribo yo a un cliente, el bot no entra en ese chat durante 72 horas.

## Tecnología

- Cloudflare Workers + KV (memoria de la conversación: últimos 12 mensajes, 7 días)
- WhatsApp Cloud API de Meta, webhook verificado con la firma X-Hub-Signature-256; también funciona en modo coexistencia con 360dialog
- Groq API, modelo openai/gpt-oss-120b, con instrucciones que se limitan a los datos del negocio
- Netlify para la web estática
- Pruebas en Node: 21 comprobaciones automáticas para los dos modos del bot (estudio y demo)

## Decisiones técnicas

- **Solo la API oficial.** Descarté los puentes no oficiales con WhatsApp Web: van contra las normas de WhatsApp y el número del negocio puede quedar bloqueado.
- **Privacidad por defecto.** El texto de los mensajes nunca se guarda en los registros; solo se guardan números de teléfono para la lista de "no contestar".
- **Límites contra abusos.** Límite de mensajes por contacto, tamaño máximo de entrada y salida, claves de API guardadas como secretos del Worker.
- **El idioma lo elige el cliente.** El bot contesta en el idioma del último mensaje, sea cual sea el idioma de la página.
- **Un código, muchos negocios.** Con un ajuste, el mismo bot se convierte en una demo para un restaurante, un salón o una empresa de barcos ficticios, que uso para enseñar cómo funciona.

## Resultado / qué está en marcha

- retama.eu está en línea en 4 idiomas; auditoría de Ahrefs con salud 100 (diciembre de 2026).
- El asistente de WhatsApp está conectado al número del estudio desde finales de noviembre de 2026. [PENDIENTE Tim: comprobar que contesta en vivo desde un número ajeno]
- [PENDIENTE Tim: número de conversaciones o contactos atendidos, algún cliente que llegó así, una cita o captura de un chat real sin datos personales]

## Qué demuestra

Cómo convierto un problema real del negocio ("se me escapan mensajes de WhatsApp") en algo que funciona: elegir una integración segura, poner límites claros al bot, ponerlo en marcha y usarlo primero en mi propio negocio antes de ofrecerlo.

**Enlaces:** https://retama.eu · [PENDIENTE: vídeo de demo o capturas en cases/assets/01-retama/]
