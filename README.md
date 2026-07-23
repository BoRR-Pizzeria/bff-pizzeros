# bff-pizzeros

**Puente de sincronización cloud ↔ cluster** de la app de pizzeros. Desde [ADR-0007](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0007-cluster-local-de-cocina-pizzeros.md) ya **no es un BFF de browser**: baja los pedidos nuevos de Supabase al [cluster de cocina](https://github.com/BoRR-Pizzeria/cluster-pizzeros) y sube al cloud las transiciones de estado que el cluster reporta. Ver el [flujo de cocina en cluster](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/flujos/cocina-cluster.md).

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-0005](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0005-nomenclatura-de-repositorios.md); todavía sin código.

## Contexto

Parte del sistema [BoRR Pizzería](https://github.com/BoRR-Pizzeria). La arquitectura, los flujos de negocio y las decisiones viven en la [documentación de la organización](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/README.md).

- Reenvía el JWT y actualiza el estado del pedido en Supabase; las transiciones son RPCs ([ADR-0004](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0004-logica-de-dominio-en-rpcs.md)). No sirve páginas ni habla con los nodos: eso lo hace el cluster.
- **Runtime a decidir**: Cloudflare Workers (consistente con [ADR-0003](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0003-un-bff-por-aplicacion.md)) o Supabase Edge Functions (cerca de la base). Ver *Pendiente de decidir* en ADR-0007.
- Sync con el cluster: reconciliación e idempotencia al reconectar (a diseñar).

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
