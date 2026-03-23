# Física - Cristalografia, Termodinâmica e Ótica

> **Era 4-8**: Dos fundamentos da energética até engenharia de nanoestruturas.

## 🌡️ Termodinâmica e Calor

### Caldeira a Vapor (Era 1)

**Caldeira de Carvão** (Tamanho 4x4)
- **Entrada**: Carvão (10 un/min) + Água bruta (50 L/min)
- **Saída**: Vapor saturado (100 L/min, ~180°C)
- **Tempo**: Contínuo
- **Custo Manutenção**: -40 C/s
- **Requisito Energia**: Combustão interna (carvão)
- **Eficiência**: 65% (muito calor wasted)
- **Pressão**: 10 bar

**Caldeira de Óleo Combustível** (Era 3)
- **Entrada**: Óleo Diesel (30 L/min) + Ar comprimido (50 L/min)
- **Saída**: Vapor super-aquecido (120 L/min, 250°C)
- **Tempo**: Contínuo
- **Custo Manutenção**: -60 C/s
- **Eficiência**: 75%
- **Pressão**: 20 bar

**Caldeira Elétrica** (Era 4)
- **Entrada**: 500 kW elétrico + Água destilada (40 L/min)
- **Saída**: Vapor de alta pressão (80 L/min, 300°C)
- **Tempo**: Contínuo
- **Custo Manutenção**: -100 C/s
- **Eficiência**: 95%
- **Pressão**: 50 bar
- **Nota**: Controle preciso de temperatura

### Fornalha de Cristal Czochralski (Era 5)

**Crescimento de Lingote de Silício** (Tamanho 4x4)
- **Entrada**: 
  - Polissilício ultra-puro (50 un)
  - Água deionizada para refrigeração (100 L/min)
  - Energia elétrica: **500 kW CONSTANTES**
- **Saída**: 1 Lingote de Silício monocristalino
- **Tempo**: $T = 120s$ (2 minutos ininterruptos)
- **Custo Manutenção**: -500 C/s (!)
- **Risco Crítico**: 
  - Se energia cair abaixo 500 kW por **≥ 1 segundo**: Cristal quebra, reinicia
  - Se temperatura sair da fenda 1415±5°C: Cristal falha
  - Se agua entupir: Superaquecimento
- **Requisito**: Pesquisa "Cristalografia", alimentação de energia redundante

### Forno de Recozimento (Era 5)

**Annealer de Temperatura Controlada** (Tamanho 3x3)
- **Entrada**: Wafers de silício (20 un) + Atmosfera controlada (Nitrogênio 50 L/min)
- **Saída**: Wafers recozidos/dopados (20 un)
- **Tempo**: $T = 90s$
- **Custo Manutenção**: -150 C/s
- **Requisito Energia**: 200 kW (aquecimento a ~1000°C)
- **Controle PID**: Préciso ±2°C
- **Finalidade**: Remove defeitos, ativa dopantes

### Resfriador Criogênico (Era 6)

**Criostato de Hélio Líquido** (Tamanho 3x3)
- **Entrada**: Hélio liquefeito (100 L) + Componentes eletrônicos
- **Saída**: Componentes resfriados para teste (-269°C)
- **Tempo**: Contínuo
- **Custo Manutenção**: -200 C/s
- **Requisito Energia**: 400 kW
- **Nota**: Testes de supercondutividade, transistores de baixa temperatura

---

## 🔬 Cristalografia e Purificação

### Polissilício Ultra-Puro (Era 5)

**Processo Siemens** (Tamanho 5x5) - Síntese de Polissilício
- **Entrada**: 
  - Sílica em pó (100 un, 99.9% pureza)
  - Carvão (30 un)
  - Hidrogênio (50 L)
- **Saída**: Polissilício de grau eletrônico (60 un, 99.9999999% pureza)
- **Tempo**: $T = 180s$ (3 minutos)
- **Custo Manutenção**: -400 C/s
- **Requisito Energia**: 600 kW
- **Processo**:
  1. Redução carbotérmica da sílica
  2. Triclorosilano (TCS) intermediário
  3. Purificação via destilação
  4. Redução a silício puro

**Purificação de Sílica** (Tamanho 4x4)
- **Entrada**: Sílica Bruta (200 un, 50% pureza) + HF 48% (100 L)
- **Saída**: Sílica técnica (120 un, 99% pureza)
- **Tempo**: $T = 90s$
- **Custo Manutenção**: -120 C/s
- **Requisito Energia**: 150 kW
- **Nota**: Requer tubos de Teflon (resistem a HF)

### Cristal de Safira (Era 6)

**Forno Kyropoulos** (Tamanho 4x4)
- **Entrada**: 
  - Óxido de alumínio puro (Al₂O₃, 50 un)
  - Semente de safira (1 un - reutilizável)
  - Água deionizada (50 L/min)
- **Saída**: 1 Cristal de Safira monocristalino (8 un)
- **Tempo**: $T = 150s$ (2.5 minutes)
- **Custo Manutenção**: -300 C/s
- **Requisito Energia**: 400 kW
- **Temperatura**: 2072°C (ponto de fusão Al₂O₃)
- **Uso**: Lentes de litografia, relógios peiza, janelas
- **Propriedade**: Índice de refração 1.76 (ótica precisa)

---

## 💡 Ótica e Nanotecnologia

### Lente de Diamante (Era 6)

**Síntese de Diamante CVD** (Tamanho 3x3)
- **Entrada**:
  - Metano (CH₄, 40 L)
  - Hidrogênio (H₂, 80 L)
  - Plasma 2000K
- **Saída**: Filme de diamante (1mm espessura, ~10 cm²)
- **Tempo**: $T = 200s$
- **Custo Manutenção**: -250 C/s
- **Requisito Energia**: 500 kW (plasma de micro-ondas)
- **Nota**: Resistência térmica e óptica extrema
- **Taxa Desgaste**: 1 lente dura ~500 ciclos de EUV

### Revestimento Anti-Reflexo (Era 6)

**Câmara de Deposição de Filmes** (Tamanho 3x3)
- **Entrada**:
  - Óptica bruta (lentes/prismas)
  - Óxido de silício (20 nm camada)
  - Óxido de tântalo (160 nm camada)
- **Saída**: Óptica revestida (multi-camada AR)
- **Tempo**: $T = 60s$ por lente
- **Custo Manutenção**: -80 C/s
- **Requisito Energia**: 120 kW
- **Reflexão Residual**: < 0.5% (banda EUV)

### Gravação por Feixe de Elétrons (Era 7)

**Evaporadora de Feixe de Elétrons** (Tamanho 4x4)
- **Entrada**: 
  - Substratos wafer (8 un)
  - Material a depositar (ouro, alumínio, etc. - 50 g)
- **Saída**: Substratos com camada depositada (8 un, ~100 nm)
- **Tempo**: $T = 45s$ por wafer
- **Custo Manutenção**: -150 C/s
- **Requisito Energia**: 300 kW (feixe de elétrons)
- **Vácuo**: < $10^{-6}$ Torr
- **Uso**: Máscaras para litografia, contatos elétricos nanoestruturas

---

## ⚛️ Engenharia de Nanoestruturas

### Nanopartículas de Sílica (Era 6)

**Síntese por Sol-Gel** (Tamanho 3x3)
- **Entrada**:
  - Tetraetoxisilano (TEOS, 30 L)
  - Etanol (50 L)
  - Água destilada (20 L)
  - HCl 1M (5 L)
- **Saída**: Nanopartículas de SiO₂ (40 um, diâmetro ~100 nm)
- **Tempo**: $T = 120s$
- **Custo Manutenção**: -100 C/s
- **Requisito Energia**: 100 kW (agitação/aquecimento)
- **Testes**: Requer análise de tamanho por DLS
- **Uso**: Dopante em epóxi, isolante em camadas

### Grafeno (Era 7)

**Esfoliação Química de Grafite** (Tamanho 4x4)
- **Entrada**:
  - Grafite puro (100 g)
  - Ácido sulfúrico concentrado (200 L)
  - Permanganato de potássio (50 g)
- **Saída**: Óxido de grafeno (50 g) + Subprodutos
- **Tempo**: $T = 200s$
- **Custo Manutenção**: -180 C/s
- **Requisito Energia**: 200 kW
- **Perigo**: Altamente corrosivo (usa tubos Teflon/vidro)

**Redução de Óxido de Grafeno** (Tamanho 3x3)
- **Entrada**: Óxido de grafeno (50 g) + Hidrazina (100 mL)
- **Saída**: Grafeno reduzido (35 g)
- **Tempo**: $T = 90s$
- **Custo Manutenção**: -100 C/s
- **Requisito Energia**: 150 kW
- **Propriedade**: Condutor elétrico, térmico, estruturalmente forte

### Nanotubos de Carbono (Era 7)

**CVD de Nanotubo** (Tamanho 4x4)
- **Entrada**:
  - Metano (100 L)
  - Hidrogênio (200 L)
  - Catalisador níquel (10 g)
  - Substrato (5 un)
- **Saída**: Nanotubo crescido em substrato (5 un)
- **Tempo**: $T = 150s$
- **Custo Manutenção**: -200 C/s
- **Requisito Energia**: 400 kW (chama 800°C)
- **Propriedade**: Condutor superior, resistência mecânica

---

## 📊 Propriedades de Materiais para Semicondutores

### Variação de Performance vs Pureza

$$\text{Rendimento Chip} = \text{Base} \times e^{-k \cdot (\text{PPM Defetos})}$$

- **Polissilício 99.9%**: Defeitos ~100 ppm → Rendimento 20%
- **Polissilício 99.9999%**: Defeitos ~1 ppm → Rendimento 85%
- **FZ-Silicon (Floating Zone)**: Defeitos ~0.1 ppm → Rendimento 98%

### Dopagem e Mobilidade

| Dopante | Nível (cm⁻³) | Mobilidade μ (cm²/V·s) | Uso |
|---------|-------------|------------------------|-----|
| Boro | $10^{16}$ | 480 | P-type |
| Fósforo | $10^{16}$ | 1350 | N-type |
| Arsênio | $10^{16}$ | 280 | N-type (alta dose) |

- **Maior dopagem** → Menor mobilidade, maior condutividade
- **Balance**: Necessário para transistores eficientes

---

## 💰 Custos e Tempos

| Processo | Tempo (s) | Custo Manutenção (C/s) | Energia (kW) | Rendimento |
|---------|----------|----------------------|--------------|-----------|
| Polissilício | 180 | -400 | 600 | 60% (perda 40%) |
| Lingote Cristal | 120 | -500 | 500 | 70% (quebra 30%) |
| Recozimento | 90 | -150 | 200 | 95% |
| Safira CVD | 150 | -300 | 400 | 85% |
| Diamante CVD | 200 | -250 | 500 | 40% (caro!) |
| Grafeno | 290 | -280 | 350 | 35% |

---

**Anterior**: [03 - Química](03-quimica.md) | **Próximo**: [05 - Eletrônica](05-eletronica.md)
