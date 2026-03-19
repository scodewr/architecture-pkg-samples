## 🧠 O que libs maduras fazem (resumo realista)

Na prática, libs grandes combinam:

👉 **API + SPI + Internal + módulos**

**Exemplo mental:**
```
com.exemplo.lib.api
com.exemplo.lib.spi
com.exemplo.lib.internal
```


+ módulos Maven separados

---

## 🎯 Convenções importantes (quase ninguém fala)

### 📌 1. Nome `internal` é padrão de mercado
- sinaliza: “não use isso”
- mesmo sendo público no Java

---

### 📌 2. `impl` é usado, mas menos moderno
Hoje preferem:
- `internal` (mais explícito)

---

### 📌 3. `spi` só se tiver extensão real
Não cria por criar 👀

---

### 📌 4. API deve ser mínima
> Quanto menor a API, mais estável a lib

---

## 🔥 Regra de ouro

Se a lib for:

- **simples** → layered
- **média** → api + internal
- **extensível** → api + spi + internal
- **grande** → multi-módulo + api/spi/internal

---

## 🧠 Insight final 

> Estrutura de pacote em lib não é sobre organização  
> é sobre **controle de contrato público**

Se você acerta isso:

- evita breaking changes
- facilita evolução
- melhora DX (developer experience)