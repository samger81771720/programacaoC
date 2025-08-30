# 🃏 Jogo de Cartas — Super Trunfo Cidades  

Este projeto é uma implementação em **linguagem C** de um jogo inspirado no clássico **Super Trunfo**, onde duas cartas de cidades competem entre si em diferentes atributos.  

---------------------------------------------------------------------------------------------------------------

## 🚀 Como funciona  

1. O jogador cadastra duas cartas, cada uma representando uma cidade:  
   - Estado (A–H)  
   - Código da carta (ex: 01, 02, 03)  
   - Nome da cidade  
   - População  
   - Área em km²  
   - PIB  
   - Número de pontos turísticos  

2. O programa calcula automaticamente atributos derivados:  
   - **Densidade populacional**  
   - **PIB per capita**  
   - **Super Poder** (soma ponderada de todos os atributos)  

3. O jogador escolhe **dois atributos** para competir.  

4. O programa compara as cartas:  
   - Exibe o vencedor de cada atributo escolhido.  
   - Faz a soma dos valores escolhidos e declara o vencedor final.  

---

## 📋 Atributos disponíveis  

- **1** → População  
- **2** → Área  
- **3** → PIB per Capita  
- **4** → Nº de Pontos Turísticos  
- **5** → Densidade Populacional  
- **6** → Super Poder  


---------------------------------------------------------------------------------------------------------------
## 🖥️ Como executar  

1. Compile o programa com:  

bash
gcc jogo.c -o jogo


2. Execute

./jogo

---------------------------------------------------------------------------------------------------------------
🎮 Exemplo de uso:


=== CADASTRO DA PRIMEIRA CARTA ===
Digite a letra do estado (A-H): A
Digite o número do código da carta (ex: 01, 02, 03): 01
Digite o nome da cidade: São Paulo
Digite a população: 12000000
Digite a área em km²: 1521
Digite o PIB (em reais): 6990000000000
Digite o número de pontos turísticos: 20

=== CADASTRO DA SEGUNDA CARTA ===
Digite a letra do estado (A-H): B
Digite o número do código da carta (ex: 01, 02, 03): 02
Digite o nome da cidade: Rio de Janeiro
Digite a população: 6700000
Digite a área em km²: 1182
Digite o PIB (em reais): 4500000000000
Digite o número de pontos turísticos: 30

Escolha dois atributos para competir:
1 - População
2 - Área
...

O programa irá exibir o vencedor de cada atributo e o vencedor da rodada pela soma final.
---------------------------------------------------------------------------------------------------------------

🛠️ Tecnologias utilizadas

Linguagem C

Compilador GCC

📚 Aprendizados

---------------------------------------------------------------------------------------------------------------

Este projeto é um exercício de programação em C, aplicando conceitos como:

Variáveis globais

Funções

Estruturas condicionais (if, switch)

Entrada e saída de dados (scanf, printf)
