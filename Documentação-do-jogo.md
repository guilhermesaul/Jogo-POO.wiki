# Documentação do Projeto: Stardew Valley + The Last of Us em Python com Pygame

## 1. Visão Geral  
**Tecnologia Utilizada:** Python + Pygame  
**Descrição:** Desenvolvimento de um jogo que combina mecânicas de simulação de vida (inspirado em *Stardew Valley*) e elementos de ação e aventura com temática apocalíptica (inspirado em *The Last of Us*), utilizando a biblioteca Pygame para renderização gráfica e mecânicas de jogo.  
**Objetivo:** Criar um jogo onde o jogador lida com um ambiente pós-apocalíptico, passando por 5 níveis (cidades) sobrevivendo, explorando e combatendo os inimigos.

---

## 2. Descrição Detalhada do Projeto

### O que é o Deadlylight?  
**Deadlylight** é um jogo 2D com visão lateral, tipo o jogo do Mario. Seu gênero principal é de sobrevivência, onde se passa em um mundo pós-apocalíptico destruído por uma infecção que infectou todos os outros humanos, transformando eles em **infectados**.
O jogo combina elementos de simulação de vida e sobrevivência. Há exploração de áreas abandonadas, coleta de recursos e combate contra inimigos.
O jogo será dividido em três fases; a cada fase, a dificuldade será aumentada e, ao final da terceira fase, haverá um boss que precisará ser derrotado para que o jogo possa ser concluído.

**Curiosidade:** Você sabia que Deadlylight começou com uma ideia simples inspirada no jogo Stardew Valley? Mesmo sendo um jogo de fazenda e visual pacífico, foi dele que surgiu a inspiração inicial.

---

### 2.1 Funcionalidades Principais  

#### Motor do Jogo:
- **Exploração e combate:** O jogador pode explorar áreas urbanas, coletar recursos e enfrentar inimigos.
- **Sistema de recursos:** Gerenciamento de recursos para sobrevivência, armas e defesa.

#### Interface Gráfica:
- **Renderização do mundo:** Mapas com áreas urbanas e locais de exploração.
- **Exibição de recursos e status:** Mostra ao jogador seus recursos (itens, fome, sede e saúde).
- **Cenas de combate e exploração:** Áreas específicas para combate, com visão panorâmica.
- **Tela de pausa e menu:** acessar inventário, e ajustar configurações.

#### Extras:
- **Mecânicas de sobrevivência:** Necessidade de gerenciar comida, água e saúde.
- **Efeitos sonoros e música ambiental:** Sons de combate e momentos de tensão.
- **Sistema de evolução de personagem:** Habilidades que podem ser melhoradas com o tempo, como saúde, dano, velocidade e resistência.

---

### 2.2 Arquitetura do Código

```
Deadlylight/
├── main.py              # Ponto de entrada do jogo
├── player.py            # Classe do jogador e interações
├── voice.py             # Comando de voz
├── enemies/             # Inimigos e infectados
│   ├── base.py          # Classe base de inimigos (saúde, dano, velocidade e etc)
│   ├── infected.py      # Tipos de infectados 
│   └── ai.py            # Lógica de IA (se for precisar)
├── items/               # Sistema de inventário
│   ├── weapons.py       # Armas e munições
│   ├── supplies.py      # Suprimentos (kits médicos, comida, água)
├── ui/                  # Interface do usuário
│   ├── render.py        # Renderização gráfica (Pygame)
│   ├── hud.py           # HUD (vida, munição, inventário e etc)
│   └── sounds.py        # Gerenciamento de áudio
├── utils/               # Funções auxiliares
│   ├── config.py        # Constantes (armazenamento das cores e tamanhos)
│   └── save.py          # Salvamento do jogo
├── data/                # Recursos externos
│   ├── savegame.json    # Arquivos de salvamento irão aqui
│   ├── maps/            # Mapas das cidades
│   ├── images/          # Sprites, tiles
│   └── sounds/          # Efeitos sonoros e músicas
```
---

## 3. Etapas de Entrega (Cronograma Detalhado)

### Etapa 1: Protótipo Básico (Semana 1-2)
- Configuração do ambiente (Python 3.10+, Pygame 2.5+).
- Estrutura inicial do projeto (módulos principais).
- Implementação da mecânica básica de fazenda (plantio, colheita).
- Exibição da interface gráfica inicial (mapa, recursos).

### Etapa 2: Lógica de Sobrevivência e Exploração (Semana 3-4)
- Implementação de combate básico e inimigos.
- Sistema de exploração e coleta de recursos.
- Implementação do sistema de missões.
- Interações básicas com NPCs.

### Etapa 3: Polimento e Missões Avançadas (Semana 5)
- Missões principais e secundárias com foco na história.
- Evolução do personagem (habilidades).
- Ajustes de combate e mecânicas de sobrevivência.
- Efeitos sonoros e música de fundo.

### Etapa 4: Testes e Entrega Final (Semana 6)
- Testes de usabilidade e feedback.
- Correção de bugs (ex.: otimização do combate).
- Documentação final (README.md e comentários no código).

---

## 4. Requisitos Técnicos

### 4.1 Exemplo de dependências (`requirements.txt`)
```
Python 3.12.10
Pygame 2.6.1
```