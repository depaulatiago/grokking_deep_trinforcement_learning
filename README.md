# Grokking Deep Reinforcement Learning - Study Notes

Este repositório reúne meu material de estudo do livro **Grokking Deep Reinforcement Learning**, organizado ao longo de alguns meses de leitura, anotações e prática.

A proposta deste projeto é servir como um **resumo estruturado** dos principais conceitos abordados no livro, combinando explicações teóricas, interpretações pessoais e implementações práticas em Python. Além de me ajudar a consolidar o aprendizado, este material também pode ser útil para outras pessoas que estejam começando ou aprofundando seus estudos em **Reinforcement Learning** e **Deep Reinforcement Learning**.

## Sobre o material

O notebook presente neste repositório foi construído como um guia de estudo progressivo, cobrindo desde os fundamentos do aprendizado por reforço até algoritmos mais avançados e aplicações práticas.

Ao longo do conteúdo, são abordados temas como:

- interação entre **agente e ambiente**
- definição de **estados, ações e recompensas**
- **políticas**
- **funções de valor**
- **retorno acumulado**
- equilíbrio entre **exploration** e **exploitation**
- métodos de **programação dinâmica**
- métodos de **Monte Carlo**
- métodos de **Diferença Temporal (TD)**
- algoritmos com **eligibility traces**
- técnicas **on-policy** e **off-policy**
- estratégias de **planejamento**
- criação de **ambientes customizados**
- exemplos práticos com **Gym/Gymnasium**

## Conteúdos estudados

Entre os principais tópicos e algoritmos presentes no resumo, estão:

### Fundamentos
- O que é Deep Reinforcement Learning
- Ciclo de interação agente-ambiente
- Políticas
- Avaliação de política
- Melhoria de políticas
- Recompensa, retorno e função de valor

### Programação Dinâmica
- Policy Evaluation
- Policy Improvement
- Policy Iteration
- Value Iteration

### Métodos de Monte Carlo
- First-Visit Monte Carlo
- Every-Visit Monte Carlo
- Monte Carlo Control

### Métodos de Diferença Temporal
- TD Target
- TD Learning
- TD(λ)

### Controle
- SARSA
- Q-Learning
- Double Q-Learning
- SARSA(λ)
- Watkins’s Q(λ)

### Planejamento e aprendizado baseado em modelo
- Planning
- Dyna-Q
- Trajectory Sampling

### Aplicações e prática
- Exemplos em ambientes como Random Walk
- Construção de ambiente customizado com Gymnasium
- Protótipo aplicado a tomada de decisão em mercado de energia

## Estrutura do repositório

```bash
.
├── Estudo_do_Livro_Grokkin_Deep_Reinforciment_Learning.ipynb
└── README.md
