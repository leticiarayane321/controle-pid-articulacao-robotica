# Modelagem e Controle de Posição Angular de uma Articulação Robótica utilizando PID

## Sobre o projeto

Este projeto consiste na modelagem matemática, implementação e simulação de um sistema de controle de posição angular de uma articulação de braço robótico acionada por um motor de corrente contínua (CC).

O objetivo é desenvolver um controlador Proporcional-Integral-Derivativo (PID) capaz de regular a posição angular da articulação, melhorar a resposta dinâmica do sistema e reduzir os efeitos de perturbações externas.

O projeto envolve a análise do modelo matemático da planta, o projeto e a sintonia dos ganhos do controlador, a implementação utilizando biblioteca de controle e a construção de uma implementação numérica própria.

## Objetivos

- Modelar matematicamente a dinâmica de uma articulação robótica acionada por motor CC.
- Desenvolver um controlador PID para controle de posição angular.
- Determinar os ganhos proporcional, integral e derivativo por otimização numérica.
- Comparar o sistema em malha fechada com e sem controlador PID.
- Implementar o controlador utilizando a biblioteca Python Control.
- Desenvolver uma implementação numérica própria do controlador PID.
- Analisar o comportamento do sistema diante de perturbações externas.
- Avaliar estabilidade, tempo de acomodação, sobressinal e erro em regime permanente.

## Modelagem do sistema

A planta representa uma articulação de braço robótico acionada por um motor de corrente contínua de ímã permanente (PMDC).

A tensão aplicada à armadura do motor é considerada a entrada do sistema, enquanto a posição angular do eixo representa a saída.

A função de transferência utilizada nas simulações é:

\[
G(s)=\frac{5}{s^3+5{,}847826s^2+6{,}636739s}
\]

## Controlador PID

O controlador PID é composto pelas ações proporcional, integral e derivativa, calculadas a partir do erro entre a posição angular desejada e a posição obtida.

\[
u(t)=K_p e(t)+K_i\int_0^t e(\tau)d\tau+K_d\frac{de(t)}{dt}
\]

Os ganhos do controlador são determinados por meio de um processo de otimização numérica utilizando o algoritmo de evolução diferencial.

## Metodologia

O desenvolvimento contempla:

1. Modelagem matemática da planta.
2. Análise do sistema em malha fechada sem controlador.
3. Desenvolvimento da função de transferência do PID.
4. Otimização numérica dos ganhos do controlador.
5. Verificação da estabilidade e dos requisitos de desempenho.
6. Implementação do PID utilizando a biblioteca Python Control.
7. Implementação numérica própria utilizando integração trapezoidal e diferenças finitas.
8. Integração numérica da dinâmica da planta pelo método Runge-Kutta de quarta ordem (RK4).
9. Comparação entre as implementações.
10. Análise da rejeição de perturbações externas.

## Requisitos de desempenho

| Indicador | Requisito |
|---|---|
| Tempo de acomodação | ≤ 1,5 s |
| Sobressinal | ≤ 10% |
| Erro | ≤ 5% |

## Tecnologias e bibliotecas

- Python
- NumPy
- SciPy
- Matplotlib
- Python Control
- Google Colab

## Métodos numéricos utilizados

- Evolução diferencial para otimização dos ganhos do PID.
- Método trapezoidal para cálculo da parcela integral.
- Diferenças finitas para cálculo da parcela derivativa.
- Runge-Kutta de quarta ordem (RK4) para integração da dinâmica da planta.

## Análise de perturbações

O sistema é avaliado diante de uma perturbação externa aditiva de 0,1 V aplicada à entrada do motor a partir de 3 segundos, permitindo analisar o desvio da posição angular em relação à resposta de referência.

## Estrutura do projeto

- Código-fonte da modelagem, otimização, implementação e simulação do controlador.
- Artigo científico utilizado como referência teórica.

## Contexto acadêmico

Projeto desenvolvido no contexto acadêmico da Engenharia de Computação, envolvendo modelagem matemática, sistemas de controle, simulação computacional e métodos numéricos.
