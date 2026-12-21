# Como corrigir gráficos que enganam ou confundem

Gráficos com problemas de design, refeitos em Python com base em **Cleveland-McGill**, **Gestalt** e **Edward Tufte**. Os dados são fictícios.

## Antes e depois

### 1. A "queda drástica" que era de 3,9%

| Antes | Depois |
|---|---|
| ![Barras com eixo a partir de 950](imagens/vendas-antes.png) | ![Linha com o valor de cada trimestre](imagens/vendas-depois.png) |

**Problema:** as barras começam em 950, e a queda do Q4 parece enorme.
**Solução:** uma linha com o valor de cada ponto. As vendas foram de 1.020 para 980. O eixo continua parcial, mas os números deixam claro o tamanho real da variação.

### 2. Oito fatias difíceis de comparar

| Antes | Depois |
|---|---|
| ![Pizza com oito produtos](imagens/produtos-antes.png) | ![Barras horizontais com os oito produtos](imagens/produtos-depois.png) |

**Problema:** comparar ângulos e áreas é impreciso, e as fatias têm tamanhos parecidos.
**Solução:** barras em uma escala comum. O ranking fica claro: o Produto 1 vende 150, contra 120 do segundo.

### 3. Cores que não significam nada

| Antes | Depois |
|---|---|
| ![Barras com uma cor por funcionário](imagens/funcionarios-antes.png) | ![Barras com cor única](imagens/funcionarios-depois.png) |

**Problema:** cada cor sugere um grupo que não existe.
**Solução:** uma cor só. A atenção vai para a pontuação.

## O que há no notebook

- **Parte 1, escolha do gráfico:** cinco cenários (comparação, distribuição, tendência, relação e composição), cada um com a justificativa da escolha.
- **Parte 2, refatoração:** cinco gráficos problemáticos, com o diagnóstico e a versão corrigida.

## Como executar

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Abra [`Desafios_de_Visualização_de_Dados.ipynb`](Desafios_de_Visualização_de_Dados.ipynb) e execute todas as células.

---

Projeto da disciplina Análise Avançada de Dados, 5º período de Engenharia de Software (UNIFSA).
