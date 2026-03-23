# Mineração - Recursos Primários

> **Era 0-2**: Recursos brutos extraídos do ambiente. Tudo o resto é fabricado a partir destes elementos.

## 📦 Minérios Sólidos

### Madeira (Era 0)
- **Abundância**: Extremamente abundante
- **Uso**: Combustível inicial, estruturas básicas, carvão vegetal
- **Extrator**: Machado (manual) → Motosserra (mecanizada)
- **Custo Energético**: Nenhum (manual)
- **Tempo Extração**: 5s por unidade (manual), 1s (mecanizado)

### Pedra (Era 0)
- **Abundância**: Muito abundante
- **Uso**: Construção, pavimentação, base para cal
- **Extrator**: Picareta (manual) → Escavadeira (mecanizada)
- **Custo Energético**: 0 (manual), 5 kW (mecanizado)
- **Tempo Extração**: 8s por unidade (manual), 2s (mecanizado)

### Carvão Bruto (Era 1)
- **Abundância**: Abundante
- **Profundidade**: Superficial (facilita extração)
- **Uso**: Combustível para fornos, fonte de carbono para química
- **Extrator**: Picareta aprimorada → Escavadeira a vapor
- **Custo Energético**: 0 (manual), 15 kW (mecanizado)
- **Tempo Extração**: 10s (manual), 3s (mecanizado)
- **Nota**: Produz gas sulfuroso poluente com maquinário rudimentar

### Minério de Ferro (Era 1)
- **Abundância**: Abundante
- **Pureza**: 40% (requer processamento)
- **Uso**: Base para aço estrutural, eletromagnetos
- **Extrator**: Escavadeira a vapor → Escavadeira elétrica
- **Custo Energético**: 20 kW
- **Tempo Extração**: 4s por unidade
- **Requisito**: Pesquisa "Mineração Industrial"

### Minério de Cobre (Era 2)
- **Abundância**: Moderada
- **Pureza**: 25% (baixa pureza)
- **Uso**: Fios elétricos, tubulações, liga com alumínio
- **Extrator**: Escavadeira elétrica
- **Custo Energético**: 25 kW
- **Tempo Extração**: 6s por unidade
- **Requisito**: Pesquisa "Mineração em Profundidade"

### Areia de Quartzo / Sílica (Era 2)
- **Abundância**: Extremamente abundante
- **Pureza**: 50% (muita contaminação)
- **Uso**: Vidro, base para semicondutores (após purificação extrema)
- **Extrator**: Bomba de areia
- **Custo Energético**: 10 kW
- **Produção**: 50 L/min
- **Requisito**: "Processamento de Areia"

### Bauxite (Era 2)
- **Abundância**: Moderada
- **Pureza**: 30%
- **Uso**: Alumínio refratário, dissipadores de calor
- **Extrator**: Escavadeira alimentada (mecanizada)
- **Custo Energético**: 30 kW
- **Tempo Extração**: 8s por unidade
- **Requisito**: "Metalurgia Avançada"

### Minério de Ouro (Era 5+)
- **Abundância**: Raro
- **Profundidade**: Muito profundo
- **Uso**: Ligações de alta condutividade em chips
- **Extrator**: Escavadeira de profundidade extrema (requer tecnologia avançada)
- **Custo Energético**: 100 kW
- **Tempo Extração**: 20s por unidade
- **Rendimento**: 1 unidade/20s
- **Requisito**: "Mineração em Profundidade Extrema"

### Enxofre Sólido (Era 3)
- **Abundância**: Moderada (perto de vulcões)
- **Uso**: Química corrosiva, produção de ácido sulfúrico
- **Extrator**: Escavadeira térmica
- **Custo Energético**: 35 kW
- **Tempo Extração**: 5s por unidade
- **Requisito**: "Geotermia"

### Cobalto (Era 6+)
- **Abundância**: Rara
- **Profundidade**: Muito profundo
- **Uso**: Baterias avançadas, ímãs permanentes
- **Extrator**: Escavadeira de profundidade + Análise Geológica
- **Custo Energético**: 80 kW
- **Tempo Extração**: 12s por unidade
- **Requisito**: "Ligas Avançadas"

---

## 🌊 Fluidos e Gases

### Água Bruta (Era 0)
- **Locação**: Rios, lagos, poços
- **Abundância**: Abundante
- **Pureza**: 20% (muita contaminação)
- **Problemas**: Destrói máquinas avançadas se não filtrada
- **Extrator**: Bomba manual → Bomba a vapor
- **Custo Energético**: 0 (manual), 20 kW (bomba)
- **Produção**: 20 L/min (manual), 100 L/min (mecanizada)

### Petróleo Bruto (Era 3)
- **Locação**: Depósitos subterrâneos profundos
- **Abundância**: Moderada
- **Uso**: Inútil em estado bruto; requer destilação fracionada
- **Extrator**: Bomba de óleo alta pressão
- **Custo Energético**: 50 kW
- **Produção**: 30 L/min
- **Requisito**: "Extração de Petróleo"

### Gás Natural (Era 3)
- **Locação**: Junto com petróleo
- **Abundância**: Moderada
- **Uso**: Combustível limpo, base para plásticos
- **Extrator**: Separador de gás-óleo
- **Custo Energético**: 40 kW
- **Produção**: 20 L/min (em volume gás)
- **Requisito**: "Extração de Gás Natural"

### Ar Atmosférico (Era 4)
- **Componentes**: 78% N₂, 21% O₂, 1% Argônio/outros
- **Abundância**: Infinita (atmosfera)
- **Extrator**: Compressor de ar
- **Custo Energético**: 15 kW
- **Produção**: 200 L/min (ar), ~42 L/min O₂ puro (após separação)
- **Uso**: Oxigênio para fornos, Nitrogênio para ambientes inertes

### Vapor de Água (Era 1+)
- **Produção**: Aquecendo água bruta em caldeiras
- **Uso**: Turbinas a vapor, energia
- **Custo Energético**: Depende da fonte de calor

---

## ⚙️ Máquinas de Extração

### Mini-Mineradora (Tamanho 1x1)
- **Era**: 0-1
- **Entrada**: Combustível (madeira/carvão)
- **Saída**: Madeira/Pedra
- **Custo Manutenção**: -0,5 C/s
- **Velocidade**: 1 unidade/s

### Escavadeira a Vapor (Tamanho 3x3)
- **Era**: 1-2
- **Entrada**: Vapor (200 L/min)
- **Saída**: Minério selecionado
- **Custo Manutenção**: -10 C/s
- **Velocidade**: 1 unidade/2s
- **Requisito**: "Motores a Vapor"

### Bomba d'água Manual (Tamanho 1x2)
- **Era**: 0
- **Entrada**: Nenhuma (energia: manual, 1 operário)
- **Saída**: Água bruta (10 L/min)
- **Custo Manutenção**: -1 C/s

### Bomba de Óleo (Tamanho 2x2)
- **Era**: 3
- **Entrada**: 50 kW
- **Saída**: Petróleo bruto (30 L/min)
- **Custo Manutenção**: -50 C/s
- **Requisito**: "Extração de Petróleo"

### Compressor de Ar (Tamanho 2x2)
- **Era**: 4
- **Entrada**: 15 kW
- **Saída**: Ar comprimido (200 L/min)
- **Custo Manutenção**: -20 C/s

---

## 💰 Valores de Mercado (Base)

| Recurso | Preço (C) | Volatilidade | Notas |
|---------|-----------|--------------|-------|
| Madeira | 2 | Baixa | Sempre há procura |
| Pedra | 1 | Muito Baixa | Quase sem valor |
| Carvão | 5 | Baixa | Estável |
| Minério de Ferro | 8 | Média | Flutuante |
| Minério de Cobre | 15 | Média | Demanda cresce com eletrônica |
| Sílica Bruta | 2 | Muito Baixa | Quase sem valor se bruta |
| Água Bruta | 0,5 | Nenhuma | Quase grátis |
| Petróleo Bruto | 30 | Extrema | Altamente especulativo |

---

**Próximo**: [02 - Metalurgia](02-metalurgia.md)
