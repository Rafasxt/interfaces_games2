# Projeto Interface II — Turbo Rush

> **Turbo Rush** é um jogo de corrida arcade infinita em que o jogador controla um carro em uma rodovia movimentada. O objetivo é desviar dos outros veículos, percorrer a maior distância possível e superar seus próprios recordes. A velocidade aumenta progressivamente até o jogador colidir com outro veículo.

---

## Ficha técnica

| **Item** | **Definição** |
| --- | --- |
| **Nome** | Turbo Rush |
| **Gênero** | Corrida arcade infinita, ação e sobrevivência 2D |
| **Plataforma** | PC (Windows) |
| **Público-alvo** | Jogadores casuais a partir de 8 anos |
| **Idiomas** | Português e inglês |

---

## Estilo de arte

Pixel art 2D com visão superior (top-down), visual colorido e elementos inspirados nos jogos clássicos de corrida arcade.

## Paleta de cores

| **Cor** | **Aplicação** |
| --- | --- |
| Cinza-escuro | Asfalto e elementos da pista |
| Amarelo | Sinalizações, pontuação e destaques |
| Vermelho | Carro principal e alertas de colisão |
| Azul | Menus, botões e elementos da interface |
| Branco | Textos, ícones e marcações da pista |

## Acessibilidade

- Controles simplificados.
- Personalização das teclas de movimentação.
- Ajuste individual do volume da música e dos efeitos sonoros.
- Textos legíveis e indicadores visuais.
- Opção de reduzir efeitos visuais.
- Filtro de cores para pessoas com daltonismo.

---

## Fluxo de telas

```mermaid
flowchart TD
    A[Tela inicial] -->|Jogar| B[Seleção de carros e mapas]
    A --> C[Configuração]
    A --> D[Ajuda]
    A --> E[Sair]
    B -->|Iniciar| F[Tela do jogo]
    B -->|Voltar| A
    C -->|Voltar| A
    D -->|Voltar| A
    F -->|Pausar| G[Pausa]
    G -->|Continuar / Voltar| F
    G -->|Reiniciar| F
    G -->|Tela inicial| A
    F -->|Colisão| H[Game Over]
    H -->|Jogar novamente| F
    H -->|Tela inicial| A
```

### Tela inicial

| **Botão** | **Ação** |
| --- | --- |
| **Jogar** | Abre a tela de seleção de carros e mapas |
| **Configuração** | Abre as configurações do jogo |
| **Ajuda** | Apresenta as instruções do jogo |
| **Sair** | Fecha o jogo |
| **Idioma** | Permite alternar entre português e inglês |

### Seleção de carros e mapas

Permite que o jogador escolha o carro e o mapa antes de iniciar a partida.

| **Elemento** | **Ação** |
| --- | --- |
| **Carros** | Permite alternar entre os carros disponíveis |
| **Mapas** | Permite alternar entre os mapas disponíveis |
| **Voltar** | Retorna à tela inicial |
| **Iniciar** | Inicia a corrida com as opções selecionadas |

### Tela do jogo

A interface durante a corrida apresenta as principais informações da partida.

| **Elemento** | **Função** |
| --- | --- |
| **Pontuação** | Exibe a pontuação atual |
| **Recorde** | Exibe a maior pontuação alcançada |
| **Tempo** | Indica o tempo decorrido na partida |
| **Distância** | Exibe a distância percorrida em quilômetros |
| **Velocímetro** | Indica a velocidade atual em km/h |
| **Pausa** | Abre o menu de pausa |

### Configuração

A tela de configuração é organizada em quatro categorias:

| **Categoria** | **Função** |
| --- | --- |
| **Controles** | Personalização das teclas de movimentação |
| **Áudio** | Ajuste do volume da música e dos efeitos sonoros |
| **Idioma** | Seleção entre português e inglês |
| **Acessibilidade** | Redução dos efeitos visuais e filtro para daltonismo |

O botão **Voltar** retorna à tela inicial.

### Ajuda

Apresenta as instruções de movimentação, o objetivo da partida e dicas para o jogador evitar colisões e alcançar uma pontuação maior.

O botão **Voltar** retorna à tela inicial.

### Pausa

| **Botão** | **Ação** |
| --- | --- |
| **Continuar** | Retoma a partida |
| **Reiniciar** | Reinicia a partida |
| **Tela inicial** | Retorna à tela inicial |
| **Voltar** | Fecha o menu de pausa |

### Game Over

Apresenta a pontuação final da partida e o recorde pessoal do jogador após uma colisão.

| **Botão** | **Ação** |
| --- | --- |
| **Jogar novamente** | Inicia uma nova partida |
| **Tela inicial** | Retorna à tela inicial |
