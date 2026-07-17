# bff-pizzeros

BFF de la pantalla de confección ([front-pizzeros-web](https://github.com/BoRR-Pizzeria/front-pizzeros-web)), como Worker de Cloudflare: auth de dispositivo y endpoint de cola de cocina del [flujo de confección](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/flujos/confeccion.md).

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-0005](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0005-nomenclatura-de-repositorios.md); todavía sin código.

## Contexto

Parte del sistema [BoRR Pizzería](https://github.com/BoRR-Pizzeria). La arquitectura, los flujos de negocio y las decisiones viven en la [documentación de la organización](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/README.md).

- Es un adaptador ([ADR-0003](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0003-un-bff-por-aplicacion.md)): autentica el dispositivo, llama a RPCs o vistas de Supabase y da forma a la respuesta. Las transiciones de estado son RPCs ([ADR-0004](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0004-logica-de-dominio-en-rpcs.md)).
- Transporte previsto: polling HTTP cada 2–3 s; WebSocket a Durable Object solo si hiciera falta push real.
- Stack previsto: Cloudflare Workers.

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
