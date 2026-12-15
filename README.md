# O que determina o valor de mercado dos jogadores da Série A?

Trabalho de Conclusão de Curso em Administração (UECE, 2026), que investiga quais fatores estão associados ao valor de mercado dos jogadores do Campeonato Brasileiro Série A nas temporadas de 2023 e 2024.

**Autor:** Rodrigo Walisson de Oliveira Santos · **Orientador:** Prof. Caio Victor de Paula

## Contexto

Em 2024, a receita dos clubes da Série A chegou a R$ 10,5 bilhões, e a venda de atletas é uma das fontes mais importantes. No mesmo mercado, o Palmeiras vendeu o Estêvão ao Chelsea por € 61,5 milhões (R$ 356,7 milhões), a maior venda do futebol brasileiro, enquanto outros atletas são negociados por R$ 7 milhões.

**O que explica essa diferença?**

## Hipóteses

| Hipótese | Enunciado |
|---|---|
| **H1 · Capital organizacional** | O capital organizacional do clube (valor de mercado do elenco) está positivamente associado ao valor de mercado dos jogadores. |
| **H2 · Capital humano** | As características de capital humano dos jogadores (idade, jogos, gols, assistências e roubadas de bola) estão associadas ao seu valor de mercado. |
| **H3 · Condição de SAF** | A condição de Sociedade Anônima do Futebol (SAF) está positivamente associada ao valor de mercado dos jogadores. |

## Dados e método

- **Amostra:** 434 observações jogador-temporada, 21 clubes, temporadas 2023 e 2024.
- **Fontes:** Transfermarkt, FBref, Sofascore e CBF.
- **Técnica:** regressão linear múltipla por Mínimos Quadrados Ordinários (MQO), com erros-padrão robustos HC3, seguindo Monte e Lopes Filho (2020).
- **Variável explicada:** logaritmo natural do valor de mercado do jogador (€). O logaritmo corrige a forte assimetria dos valores (de 3,34 para 0,09) e permite ler os coeficientes em porcentagem.

## Os quatro modelos

Os modelos acrescentam um grupo de variáveis por vez:

| Modelo | O que entra | R² | Principal resultado |
|---|---|---|---|
| I | Valor do clube | 0,267 | Sozinho, o clube explica 27% do valor |
| II | + capital humano | 0,769 | O coeficiente do clube cai de 0,813 para 0,668; gols, assistências, contrato e idade significativos |
| III | + posição | 0,796 | Assistências deixam de ser significativas; roubadas de bola passam a ser |
| **IV** | **+ SAF (completo)** | **0,796** | **SAF = −0,021 (p = 0,616); o R² não muda** |

As conclusões usam o **Modelo IV**, que explica cerca de 80% da variação do valor de mercado.

## Resultados

### H1 · Capital organizacional: confirmada

O coeficiente do valor do elenco é **0,641** (significativo a 1%): um elenco 10% mais valioso está associado a um jogador cerca de 6% mais valioso, mantendo o resto constante. O efeito aparece nos quatro modelos e é o determinante mais robusto do valor do jogador.

### H2 · Capital humano: confirmada parcialmente

- **Gols:** cerca de +7% no valor por gol.
- **Roubadas de bola:** cerca de +0,9% por roubada.
- **Idade:** o valor cai com a idade, e cai mais rápido nos jogadores mais velhos.
- **Assistências:** não significativas no modelo completo.
- **Jogos:** sinal negativo, associado ao rodízio nos elencos dos clubes mais ricos.

### H3 · Condição de SAF: não confirmada

O coeficiente da SAF é **−0,021**, com p-valor de **0,616**. Controlado o valor do elenco, ser SAF não está associado a um valor de mercado maior. O que pesa é o poder financeiro do clube, e não o regime jurídico: clubes associativos como Palmeiras e Flamengo já concentram alto capital organizacional.

## Síntese

| Hipótese | Resultado |
|---|---|
| H1 · Capital organizacional | Confirmada |
| H2 · Capital humano | Confirmada parcialmente |
| H3 · Condição de SAF | Não confirmada |

**Implicação prática:** para valorizar o elenco, o caminho é fortalecer o capital organizacional do clube (infraestrutura, captação de recursos e marca). A adoção da SAF, por si só, não está associada a jogadores mais valiosos.

## Limitações

- O valor do Transfermarkt é uma estimativa de mercado, não o valor de uma transação.
- Os dados são observacionais: os resultados indicam associações, não causa e efeito.
- A SAF entrou como variável binária, sem o tempo de adesão nem o valor do aporte recebido.
- Recorte de duas temporadas e apenas da Série A.

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
```

Coloque a planilha de dados na pasta `data/` (veja `data/LEIA-ME.md`) e abra o notebook `src/analise.ipynb`, selecionando o kernel do `.venv`. As tabelas e figuras são salvas em `resultados/`.

## Estrutura

```
├── data/            # dados de entrada (não versionados)
├── src/
│   └── analise.ipynb
├── resultados/      # tabelas e figuras geradas pelo notebook
├── requirements.txt
└── README.md
```

## Referência principal

MONTE, Paulo Aguiar do; LOPES FILHO, Leonardo Luiz. Fatores Determinantes do Valor de Mercado dos Jogadores de Futebol no Brasil. In: Congresso USP International Conference in Accounting, 20., 2020, São Paulo. Anais [...]. São Paulo: FIPECAFI, 2020.
