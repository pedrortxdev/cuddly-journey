# Química - Reações, Síntese e Processamento

> **Era 2-7**: Do refino de combustíveis até a síntese de moléculas complexas.

## 🔄 Processos Químicos Básicos

### Destilação Fracionada (Era 3)

**Torre de Destilação Fracionada** (Tamanho 5x5)
- **Entrada**: Petróleo Bruto (50 L/min)
- **Saída**:
  - Gás de Petróleo (GLP) - 10 L/min
  - Nafta - 20 L/min
  - Óleo Diesel - 15 L/min
  - Óleo Pesado - 20 L/min
- **Tempo Processo**: Contínuo
- **Custo Manutenção**: -100 C/s
- **Requisito Energia**: 200 kW
- **Temperatura Trabalho**: 350°C gradualmente
- **Gargalo Crítico**: Se um tubo de saída entupir, **toda a torre para**
- **Subproduto**: Resíduo de petróleo (descarte ou queimação)

**Controle de Fluxo** (Requer Sistema de Grafos)
- Cada saída precisa estar conectada a um consumidor
- Se rejeição > buffer, pressão aumenta
- → Falha estrutural da torre após 30s de pressão alta

### Craqueamento (Era 4)

**Reator de Craqueamento Catalítico** (Tamanho 4x4)
- **Entrada**: Óleo Pesado (30 L) + Catalisador zeolita (5 un) + Vapor (200 L)
- **Saída**: 
  - Nafta extra (20 L)
  - Gás combustível (15 L)
- **Tempo**: $T = 60s$
- **Custo Manutenção**: -80 C/s
- **Requisito Energia**: 150 kW + Vapor
- **Função**: Quebra moléculas longas em curtas com mais valor
- **Nota**: Catalisador se degrada, necessária substituição a cada 100 ciclos

---

## ⚗️ Química Inorgânica

### Ácido Sulfúrico (Era 2)

**Cadeia de Produção**

1. **Queimador de Enxofre** (Tamanho 2x2)
   - **Entrada**: Enxofre Sólido (10 un) + Oxigênio (50 L)
   - **Saída**: Dióxido de Enxofre (SO₂) - 60 L (gás)
   - **Tempo**: $T = 15s$
   - **Custo Manutenção**: -15 C/s
   - **Requisito Energia**: 20 kW

2. **Conversor de Contato** (Tamanho 3x3)
   - **Entrada**: SO₂ (60 L) + Oxigênio (30 L) + Catalisador
   - **Saída**: Trióxido de Enxofre (SO₃) - 70 L
   - **Tempo**: Contínuo
   - **Custo Manutenção**: -40 C/s
   - **Requisito Energia**: 60 kW
   - **Catalisador**: Platina ou Vanádio (8 g por ciclo)

3. **Absorvedor de Ácido** (Tamanho 2x2)
   - **Entrada**: SO₃ (70 L) + Água destilada (100 L)
   - **Saída**: Ácido Sulfúrico concentrado (150 L, 98%)
   - **Tempo**: Contínuo
   - **Custo Manutenção**: -30 C/s
   - **Requisito Energia**: 30 kW
   - **Nota**: Reação extremamente exotérmica, requer resfriamento

**Subprodutos**: Dióxido de Enxofre (tóxico, polui)

### Ácido Nítrico (Era 4)

**Processo Ostwald** (Tamanho 4x4)
- **Entrada**: Amônia (30 L) + Oxigênio (40 L) + Ar
- **Saída**: Óxidos de Nitrogênio (80 L)
- **Tempo**: $T = 40s$
- **Custo Manutenção**: -50 C/s
- **Requisito Energia**: 100 kW
- **Catalisador**: Platina + Ródio (10g por ciclo)
- **Requer**: Pesquisa "Síntese de Nitrogênio"

### Hidróxido de Sódio (Era 4)

**Célula Eletrolítica de Cloro-Álcali** (Tamanho 3x3)
- **Entrada**: Salmoura (NaCl aquoso 30% - 100 L) + Eletrônica 200A
- **Saída**:
  - Hidróxido de Sódio (NaOH) - 50 L
  - Cloro (Cl₂) - 30 L
  - Hidrogênio (H₂) - 20 L
- **Tempo**: Contínuo
- **Custo Manutenção**: -90 C/s
- **Requisito Energia**: 250 kW
- **Eficiência**: 3 produtos simultâneos

---

## 🧪 Química Orgânica e Polímeros

### Plástico Tipo FR-4 (Era 3)

**Síntese de Resina Epóxi** (Tamanho 3x3)
- **Entrada**: Nafta (20 L) + Cloro (10 L) + Catalisador
- **Saída**: Resina Epóxi (15 un)
- **Tempo**: $T = 40s$
- **Custo Manutenção**: -35 C/s
- **Requisito Energia**: 80 kW
- **Temperatura Crítica**: **Exato 150°C**, desvio causa falha
  - Se < 150°C por 5s: Resina solidifica nos tubos (quebra de máquina)
  - Se > 160°C: Queima da resina, perda total
- **Controle**: Requer sistema PID (Pesquisa "Controle de Temperatura")

### Poliestireno (Era 4)

**Polimerizador de Estireno** (Tamanho 4x4)
- **Entrada**: Etilbenzeno (30 L) + Catalisador Ziegler-Natta
- **Saída**: Poliestireno (12 un)
- **Tempo**: $T = 50s$
- **Custo Manutenção**: -50 C/s
- **Requisito Energia**: 120 kW
- **Nota**: Material versátil, isolante térmico

### Poliéster (Era 5)

**Reator de Policondensação** (Tamanho 4x4)
- **Entrada**: Etilenoglicol (40 L) + Ácido Tereftálico (25 un)
- **Saída**: Poliéster (18 un)
- **Tempo**: $T = 60s$
- **Custo Manutenção**: -60 C/s
- **Requisito Energia**: 140 kW
- **Uso**: Fibras ópticas, películas resistentes

### Epóxi Avançado (Era 6)

**Síntese de Epóxi High-Temp** (Tamanho 5x5)
- **Entrada**: 
  - Fluido Epóxi base (30 L)
  - Endurecedor aromático (15 L)
  - Nanopartículas de Sílica (5 un)
- **Saída**: Epóxi para semicondutores (20 un)
- **Tempo**: $T = 80s$
- **Custo Manutenção**: -120 C/s
- **Requisito Energia**: 200 kW
- **Propriedades**: Resiste até 300°C, baixa absorção de umidade
- **Requisito**: Pesquisa "Epóxi Avançado"

---

## 💧 Purificação de Água

### Destilação (Era 2)

**Destilador Industrial** (Tamanho 3x3)
- **Entrada**: Água Bruta (100 L)
- **Saída**: Água Destilada (85 L) + Resíduo mineral (15 L)
- **Tempo**: Contínuo
- **Custo Manutenção**: -25 C/s
- **Requisito Energia**: 150 kW (aquecimento)
- **Produção**: 85 L/min

### Deionização (Era 4)

**Leito Desionizador** (Tamanho 2x2)
- **Entrada**: Água Destilada (50 L)
- **Saída**: Água Deionizada (48 L)
- **Tempo**: ~30s por ciclo
- **Custo Manutenção**: -15 C/s
- **Requisito Energia**: 20 kW
- **Resina**: Precisa regeneração com HCl + NaOH
- **Nota**: Água com condutividade < 1 μS/cm

### Ultrafiltragem (Era 5)

**Filtro Ultramembrana** (Tamanho 2x2)
- **Entrada**: Água Deionizada (50 L)
- **Saída**: Água Ultrapura (47 L)
- **Tempo**: ~40s por ciclo
- **Custo Manutenção**: -35 C/s
- **Requisito Energia**: 80 kW (pressão)
- **Propriedade**: Remove até nanopartículas
- **Uso**: Litografia EUV, crescimento de cristal

---

## 🔬 Química de Gases

### Oxigênio Líquido (Era 5)

**Criogênico de Destilação** (Tamanho 4x4)
- **Entrada**: Ar comprimido (200 L)
- **Saída**:
  - Oxigênio Líquido (80 L)
  - Nitrogênio Gasoso (120 L)
- **Tempo**: Contínuo
- **Custo Manutenção**: -100 C/s
- **Requisito Energia**: 300 kW (resfriamento a -183°C)
- **Nota**: Armazenamento em tanques criogênicos especiais

### Nitrogênio para Sala Limpa (Era 4)

**Gerador de Nitrogênio** (Tamanho 2x2)
- **Entrada**: Ar comprimido (100 L) + Energia
- **Saída**: Nitrogênio puro (85 L)
- **Tempo**: Contínuo
- **Custo Manutenção**: -30 C/s
- **Requisito Energia**: 80 kW
- **Nota**: Essencial para ambientes inertes em salas limpas

---

## 📊 Cadeia Completa do Ácido Sulfúrico

```
Enxofre Sólido (10)
    ↓ [Queimador: 15s]
    ↓
SO₂ (60 L)
    ↓ [Conversor Contato: Contínuo]
    ↓
SO₃ (70 L)
    ↓ [Absorvedor: Contínuo]
    ↓
Ácido Sulfúrico 98% (150 L) ✓
```

## 💰 Valores de Mercado

| Químico | Preço (C) | Volatilidade | Notas |
|---------|-----------|--------------|-------|
| Nafta | 20 | Média | Combustível/plásticos |
| Óleo Diesel | 35 | Média | Combustível |
| Ácido Sulfúrico | 100 | Média | Indústria química |
| Cloro | 80 | Alta | Tóxico, demanda especulativa |
| Resina Epóxi | 150 | Média | Base para PCBs |
| Poliestireno | 120 | Baixa | Embalagem |
| Poliéster | 140 | Baixa | Têxteis, fibras |
| Água Deionizada | 5 | Nenhuma | Commodity |
| Água Ultrapura | 50 | Nenhuma | Cara de fazer |

---

**Anterior**: [02 - Metalurgia](02-metalurgia.md) | **Próximo**: [04 - Física](04-fisica.md)
