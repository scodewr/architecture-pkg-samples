# 🧱 Multi-módulo (o padrão ouro em libs grandes)

```
lib-parent
 ├── lib-api
 ├── lib-core
 ├── lib-spi
 ├── lib-impl
```
## 💡 Ideia

Separar fisicamente os contratos

## 👍 Vantagens

- isolamento forte
- dependências controladas
- versionamento mais claro

## 👎 Desvantagens

- mais complexo