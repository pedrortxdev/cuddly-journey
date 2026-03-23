# Metalurgia - Fundição e Tratamento de Metais

> **Era 1-6**: Transformação de minérios em metais puros e ligas estruturais.

## 🔥 Processos Metalúrgicos

### Fundição Básica (Era 1)

**Conceito**: Quebra da estrutura mineral via calor extremo, deixando o metal puro.

**Forno de Fundição Simples** (Tamanho 3x3)
- **Entrada**: Minério de Ferro (10 un) + Carvão (5 un)
- **Saída**: Ferro Fundido Bruto (5 un)
- **Tempo**: $T = 30s$
- **Custo Manutenção**: -15 C/s
- **Requisito Energia**: 30 kW contínuos
- **Temperatura Operacional**: 1200°C
- **Problema**: Ferro de baixa qualidade, muitas impurezas

### Fundição de Cobre (Era 2)

**Forno de Cobre** (Tamanho 2x2)
- **Entrada**: Minério de Cobre (15 un) + Carvão (3 un)
- **Saída**: Cobre Fundido (7 un)
- **Tempo**: $T = 25s$
- **Custo Manutenção**: -12 C/s
- **Requisito Energia**: 25 kW
- **Temperatura**: 1084°C
- **Nota**: Cobre puro pode ser usado em fios elétricos após laminação

### Moagem de Minério (Era 1)

**Britador Mecânico** (Tamanho 2x2)
- **Entrada**: Minério bruto (qualquer um)
- **Saída**: Minério em pó (2x quantidade, 50% pureza)
- **Tempo**: $T = 8s$ por lote
- **Custo Manutenção**: -5 C/s
- **Requisito Energia**: 20 kW
- **Benefício**: Prepara minério para processos químicos

---

## ♨️ Refino e Purificação

### Aço (Era 2)

**Conversor Bessemer** (Tamanho 4x4)
- **Entrada**: Ferro Fundido Bruto (10 un) + Calcário (4 un) + Ar comprimido (100 L)
- **Saída**: Aço Estrutural (8 un)
- **Tempo**: $T = 40s$
- **Custo Manutenção**: -40 C/s
- **Requisito Energia**: 60 kW + Ar
- **Temperatura**: 1600°C
- **Qualidade**: 85% de pureza, aço resistente
- **Subproduto**: Escória (material de descarte)

**Forno de Arco Elétrico** (Tamanho 5x5) [Era 4+]
- **Entrada**: Sucata de aço (8 un) + Ferro puro (5 un) + Aditivos (2 un)
- **Saída**: Aço Inoxidável (10 un)
- **Tempo**: $T = 60s$
- **Custo Manutenção**: -80 C/s
- **Requisito Energia**: 200 kW contínuos
- **Qualidade**: 99% de pureza
- **Nota**: Permite reciclagem de aço

### Alumínio (Era 3)

**Forno de Bauxite** (Tamanho 3x3)
- **Entrada**: Bauxite (20 un) + Calcário (5 un) + Carvão (8 un)
- **Saída**: Alumina em pó (10 un)
- **Tempo**: $T = 50s$
- **Custo Manutenção**: -30 C/s
- **Requisito Energia**: 80 kW
- **Temperatura**: 1700°C (alta!)

**Célula Eletrolítica de Hall** (Tamanho 3x3) [Era 4]
- **Entrada**: Alumina em pó (10 un) + Corrente elétrica (150 A) + Criolita
- **Saída**: Alumínio Puro fundido (6 un)
- **Tempo**: $T = 45s$
- **Custo Manutenção**: -70 C/s
- **Requisito Energia**: 150 kW
- **Nota**: Alto consumo energético, mas alumínio de qualidade superior

### Cobre Refinado (Era 2)

**Eletrorrefino de Cobre** (Tamanho 2x2)
- **Entrada**: Cobre Fundido (8 un) + Eletrodos de cobre
- **Saída**: Cobre Eletrolítico (7 un) [Pureza 99,99%]
- **Tempo**: $T = 30s$
- **Custo Manutenção**: -25 C/s
- **Requisito Energia**: 40 kW
- **Usa**: Tanque eletrolítico, ácido sulfúrico diluído

---

## 🔗 Ligas Avançadas

### Bronze (Era 2)

**Forno de Liga** (Tamanho 2x2)
- **Entrada**: Cobre refinado (8 un) + Estanho refund (2 un)
- **Saída**: Bronze de qualidade (9 un)
- **Tempo**: $T = 20s$
- **Custo Manutenção**: -10 C/s
- **Requisito Energia**: 20 kW
- **Propriedades**: Resistente à corrosão, antigo mas confiável

### Latão (Era 2)

**Forno de Liga Avançado** (Tamanho 3x3)
- **Entrada**: Cobre refinado (10 un) + Zinco (3 un)
- **Saída**: Latão (12 un)
- **Tempo**: $T = 25s$
- **Custo Manutenção**: -15 C/s
- **Requisito Energia**: 30 kW
- **Propriedades**: Maleável, bom para tubos e ornamentos

### Aço Inoxidável (Era 4)

**Refino de Inoxidável** (Tamanho 4x4)
- **Entrada**: Aço comum (10 un) + Cromo (3 un) + Níquel (2 un)
- **Saída**: Aço Inoxidável (12 un)
- **Tempo**: $T = 50s$
- **Custo Manutenção**: -50 C/s
- **Requisito Energia**: 100 kW
- **Propriedades**: Resistente à corrosão extrema, uso em ambientes químicos

### Titânio (Era 5)

**Forno de Titânio** (Tamanho 4x4)
- **Entrada**: Ilmenita (20 un) + Cloro (100 L) + Eletricidade
- **Saída**: Titânio Puro (10 un)
- **Tempo**: $T = 80s$
- **Custo Manutenção**: -80 C/s
- **Requisito Energia**: 150 kW
- **Processo**: Complexo, requer purificação via "Processo de Kroll"
- **Propriedades**: Extremamente resistente, leve, caro

---

## 🌊 Processamento de Fluidos

### Cal Hidratada (Era 1)

**Forno de Cal** (Tamanho 2x2)
- **Entrada**: Pedra calcária (10 un) + Calor
- **Saída**: Cal em pó (8 un)
- **Tempo**: $T = 30s$
- **Custo Manutenção**: -5 C/s
- **Requisito Energia**: 40 kW
- **Uso**: Neutralizar ácidos, fundição

---

## 📊 Diagrama Cadeia de Aço

```
Minério de Ferro (40% pureza)
    ↓ [Moagem]
    ↓
Minério em pó (50% pureza)
    ↓ [Forno de Fundição]
    ↓
Ferro Fundido Bruto (60% pureza)
    ↓ [Conversor Bessemer + Calcário]
    ↓
Aço Estrutural (85% pureza)
    ↓
    ├→ [Laminadora] → Chapas de Aço
    ├→ [Trefilaria] → Fios de Aço
    └→ [Tubo] → Tubos de Aço
```

---

## 💰 Valores de Mercado

| Produto | Preço (C) | Volatilidade | Notas |
|---------|-----------|--------------|-------|
| Ferro Fundido Bruto | 20 | Média | Intermediário |
| Aço Estrutural | 50 | Média | Demanda estável |
| Aço Inoxidável | 120 | Média-Alta | Uso químico aumenta procura |
| Cobre Eletrolítico | 80 | Alta | Base para eletrônica |
| Alumínio Puro | 90 | Alta | Procura crescente |
| Bronze | 100 | Baixa | Nicho de mercado |
| Latão | 75 | Baixa | Nicho |
| Titânio | 500 | Muito Alta | Raro e caro |

---

**Anterior**: [01 - Mineração](01-mineracao.md) | **Próximo**: [03 - Química](03-quimica.md)
