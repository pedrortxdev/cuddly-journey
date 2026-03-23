# CapEx - Silicon Tycoon

**Um jogo de logística extrema e economia de mercado** focado na indústria de semicondutores, desde a extração de recursos primários até a fabricação de processadores de 3nm com IA.

## 📋 Visão Geral

O jogo simula a progressão tecnológica ao longo de 9 eras, começando com extração básica de madeira e pedra, passando por revolução industrial e chegando até nanotecnologia avançada.

## 🎮 Mecânicas Principais

- **Extração de Recursos**: Mineração, bombagem de fluidos, extração de madeira/pedra
- **Processamento**: Máquinas especializadas com requisitos de energia, temperatura e espaço
- **Cadeias de Suprimento**: Sistema de grafos para otimização de fluxos
- **Economia**: Mercado flutuante, custos de manutenção, falência e resgates
- **Pesquisa & Desenvolvimento**: Árvore tecnológica desbloqueada por produção real

## 📚 Documentação

A documentação está organizada por áreas de especialização:

### Recursos & Mineração
- [**01 - Mineração**](docs/01-mineracao.md) - Recursos primários sólidos e fluidos

### Processamento Industrial
- [**02 - Metalurgia**](docs/02-metalurgia.md) - Fundição, forja e tratamento de metais
- [**03 - Química**](docs/03-quimica.md) - Reações químicas, destilação e síntese
- [**04 - Física**](docs/04-fisica.md) - Cristalografia, termodinâmica e ótica

### Infraestrutura & Energia
- [**05 - Elétrica & Eletrônica**](docs/05-eletronica.md) - Geração de energia, semicondutores, circuitos
- [**06 - Mecânica & Mecatrônica**](docs/06-mecanica.md) - Motores, bombas, automação mecânica
- [**07 - Combustíveis**](docs/07-combustiveis.md) - Obtenção, refino e utilização de combustíveis

### Sistema de Progressão
- [**08 - Automação**](docs/08-automacao.md) - Veículos autônomos, robótica, IA
- [**09 - Árvore Tecnológica**](docs/09-arvore-tecnologica.md) - Progressão completa de 1 a 10 (3nm)
- [**10 - Economia**](docs/10-economia.md) - Balanceamento, preços e mecanismos de falência

## 🏗️ Estrutura de Eras

```
Era 0: Primitiva    (Madeira, Pedra, Força Bruta)
  ↓
Era 1: Vapor        (Motor a Vapor, Mecanização Básica)
  ↓
Era 2: Industrial   (Ferro, Aço, Mecanização Avançada)
  ↓
Era 3: Petroquímica (Petróleo, Plásticos, Química Básica)
  ↓
Era 4: Eletricidade (Geradores, Motores Elétricos, Eletrônica Básica)
  ↓
Era 5: Microeletr.  (Transistores, Chips 90nm, Computadores)
  ↓
Era 6: Nanotec 1    (Chips 45nm, Nanopartículas, Engenharia Molecular)
  ↓
Era 7: Nanotec 2    (Chips 7nm, Grafeno, Computação Quântica)
  ↓
Era 8: Nanotech 3   (Chips 3nm, IA Avançada, Fusão)
  ↓
Era 9: Singularidade(IA Superinteligente - Vitória)
```

## 🎯 Fluxo de Jogo

1. **Começar** com um mapa procedural com depósitos de madeira, pedra e carvão
2. **Construir infraestrutura** progressivamente conforme aprende as cadeias de produção
3. **Pesquisar tecnologias** usando produtos que fabrica
4. **Gerenciar economia** para não ir à falência
5. **Escalar produção** até fabricar processadores de 3nm com IA
6. **Vencer** ao atingir a Era 9

## 🛠️ Desenvolvimento

- **Motor**: Graph-based flow optimization (sem cálculos de colisão)
- **Plataforma**: Web (navegador)
- **Tech Stack**: TBD

---

**Última atualização**: Março 2026