# Planejamento curricular individual

GCC118 · Programação Matemática · UFLA · 2026/2

Entrega da fase 3 · Caio Teixeira Ladeira

Repositório [caiotlad/planejamento-curricular-jupyter](https://github.com/caiotlad/planejamento-curricular-jupyter)

## 1. Proposta e caracterização dos dados

O projeto organiza os componentes pendentes de um estudante ao longo dos semestres. O primeiro objetivo é concluir no menor número de períodos T. Entre planos com o mesmo T, minimiza-se o desequilíbrio B dos créditos. A proposta de uma página da fase 0 acompanha a entrega.

As matrizes públicas do SIG/UFLA são identificadas como 313 (Computação) e 302 (Veterinária). A tabela descreve o recorte transcrito nos dois CSVs.

| Matriz | Componentes | Créditos | Pré-requisitos | Correquisitos | Percentuais |
| --- | --- | --- | --- | --- | --- |
| Computação 2023/1 | 47 | 172 | 37 | 7 | 3 |
| Veterinária 2022/2 | 63 | 282 | 171 | 11 | 0 |

Os códigos são únicos e todos os pré-requisitos e correquisitos cadastrados apontam para códigos presentes no respectivo conjunto. Créditos e cargas são não negativos. Os percentuais são registrados separadamente da carga horária. Esses controles verificam a consistência interna dos dados utilizados.

O perfil base de Computação considera GAC124, GAC108 e GCC218 aprovadas, deixando 44 componentes e 156 créditos pendentes. O perfil avançado também considera os módulos 1 e 2 aprovados. Veterinária parte de um perfil sem aprovações. Os históricos, a seleção de eletivas e os limites de créditos são parâmetros experimentais. Assume-se aprovação nos componentes cursados.

Cada TCC de Computação tem zero créditos e 850 unidades de carga de 10 minutos. A base fixa para percentuais é 16.968 unidades, equivalentes a 2.828 horas-relógio. Ela inclui 108 horas complementares, com zero horas complementares no histórico experimental. Ética exige 60% e os TCCs, 65% da carga total aprovada antes do período. Os limiares inteiros são 10.181 e 11.030 unidades.

A viabilidade dos planos refere-se às regras curriculares incorporadas. Oferta de turmas, choques de horário e vagas ficam fora do recorte. Pré-requisitos fortes e mínimos usam aprovação anterior. Correquisitos aceitam aprovação anterior ou matrícula simultânea. Relações recíprocas exigem simultaneidade.

Fontes [Computação - matriz 313](https://sig.ufla.br/modulos/publico/matrizes_curriculares/index.php?cod_matriz_curricular=313&op=abrir) e [Veterinária - matriz 302](https://sig.ufla.br/modulos/publico/matrizes_curriculares/index.php?cod_matriz_curricular=302&op=abrir).

## 2. Formulação exata

Seja D o conjunto de disciplinas pendentes e t = 1,...,H o conjunto de períodos disponíveis. A carga em créditos de i é c[i]; U é o limite por período. P[i] contém os pré-requisitos pendentes e R[i] os correquisitos pendentes. Requisitos já aprovados não precisam de novas variáveis.

| Variável | Domínio | Significado |
| --- | --- | --- |
| x[i,t] | Binária | 1 se i é cursada no período t |
| y[t] | Binária | 1 se o período t é usado |
| d[t] | Contínua, >= 0 | Desvio absoluto de créditos na segunda etapa |

### Primeira etapa: menor duração

```text
Minimizar T = soma_t y[t]
```

Cada disciplina deve aparecer exatamente uma vez, e a soma dos créditos do período deve respeitar a capacidade:

```text
soma_t x[i,t] = 1                         para cada i
```

```text
soma_i c[i] x[i,t] <= U                   para cada t
```

As três relações abaixo associam as disciplinas aos períodos usados e impedem lacunas entre períodos. Assim, contar os períodos usados equivale a medir a duração até a conclusão:

```text
x[i,t] <= y[t]                           para cada i,t
```

```text
y[t] <= soma_i x[i,t]                     para cada t
```

```text
y[t+1] <= y[t]                           para t < H
```

### Requisitos temporais

Se p é pré-requisito de i, precisa aparecer em um período anterior. Se q é correquisito de i, pode aparecer antes ou no mesmo período:

```text
x[i,t] <= soma_{s<t} x[p,s]               para p em P[i]
```

```text
x[i,t] <= soma_{s<=t} x[q,s]              para q em R[i]
```

As duas desigualdades são aplicadas para cada período t. Uma soma vazia vale zero. Se x[i,t]=1, a atribuição única obriga o requisito a ter sido alocado no intervalo permitido.

## 3. Percentuais e equilíbrio

### Percentual concluído antes da matrícula

Seja w[j] a carga horária de j em unidades de 10 minutos; A0 é a carga já aprovada no histórico. W é o total fixo do curso e p[i] é o percentual exigido. Define-se q[i] = teto(W p[i]/100), calculado nos dados.

```text
soma_j soma_{s<t} w[j] x[j,s] >= max(0, q[i]-A0) x[i,t]
```

A desigualdade é aplicada às disciplinas com percentual mínimo. Quando x[i,t]=1, a carga anterior deve cobrir o que falta ao histórico. Componentes do próprio período não entram na soma. Quando o histórico já satisfaz o limiar, o lado direito é zero.

### Segunda etapa: distribuir os créditos

A segunda chamada só é executada se o CBC provar T* na primeira. Reconstrói-se o modelo com os períodos 1,...,T*, mantendo atribuição, capacidade e requisitos. Cada período deve conter ao menos uma disciplina. As variáveis y deixam de ser necessárias.

```text
soma_i x[i,t] >= 1                       para t = 1,...,T*
```

```text
C[t] = soma_i c[i] x[i,t]
```

```text
media = soma_i c[i] / T*
```

```text
d[t] >= C[t] - media
```

```text
d[t] >= media - C[t]
```

```text
Minimizar B = soma_t d[t]
```

Na solução ótima, d[t] é o valor absoluto da diferença entre a carga do período e a média. Essa linearização mantém o problema como PLIM. Um B menor indica mais equilíbrio, mas só deve ser comparado depois do número de períodos: T tem prioridade.

### Tamanho e implementação

A primeira etapa possui nH+H variáveis binárias, sendo n o número de disciplinas pendentes. A segunda possui nT* binárias e T* contínuas. O número de restrições depende das relações curriculares e dos percentuais. As dimensões efetivamente construídas, antes do presolve, estão na tabela de resultados.

A implementação está na seção 3 do notebook, nas funções montar_modelo e resolver_exato. O plano final também é conferido diretamente pelos dados, sem depender das variáveis e restrições do solver. Se uma chamada para por tempo, seu status é preservado. Um plano válido não é automaticamente uma prova de ótimo.

## 4. Métodos da fase 3

### Heurística construtiva gulosa

O algoritmo monta um período de cada vez. Para uma disciplina candidata, reúne os correquisitos pendentes necessários naquele período. O pacote é elegível quando os requisitos de aprovação anterior e de carga mínima estão satisfeitos e os créditos cabem na capacidade restante. Os pacotes são priorizados pelo comprimento da maior cadeia de pré-requisitos que podem desbloquear. Os empates usam a carga horária do pacote e os códigos. Seleciona-se o primeiro pacote dessa ordem até esgotar as opções.

### Busca local

O plano guloso é a solução inicial. As vizinhanças movem uma disciplina para outro período ou trocam os períodos de duas disciplinas. A busca aceita a primeira melhora viável no par (T, B) e reinicia a exploração. Ela termina quando as duas vizinhanças deixam de oferecer melhora. Cada movimento aceito passa pelo validador de capacidade, requisitos e consistência dos períodos.

### Metaheurística GRASP

O GRASP (Greedy Randomized Adaptive Search Procedure) combina construção gulosa aleatorizada e busca local. O primeiro início de cada semente usa a construção determinística e sua busca local. Nos demais, a construção sorteia uniformemente um dos até três melhores pacotes elegíveis da lista restrita de candidatos (LRC). O tamanho da LRC controla a diversificação. A busca local melhora cada construção viável e, ao final dos inícios, preserva-se o melhor par (T, B).

Cada execução usa oito inícios e uma semente. O primeiro início fornece a referência determinística, de modo que toda execução que parte de uma construção viável pode preservar aquele resultado. O tempo do GRASP inclui todos os inícios e buscas locais. A comparação verifica se a diversificação melhora o plano o suficiente para compensar esse tempo adicional.

### Branch and Bound com limite de nós

O método começa com o plano da busca local e examina horizontes em ordem crescente. Cada nó fixa parte das alocações e cada ramo escolhe um período para a disciplina seguinte. A busca em profundidade elimina ramos inviáveis ou cujo limite inferior já alcança o incumbente.

Para T fixo e S créditos totais, usamos o maior entre dois limites para D = T × B. Um considera os múltiplos do máximo divisor comum dos créditos. O outro soma duas vezes os desvios positivos T × C[t] - S das cargas parciais, pois elas só podem aumentar e os desvios do plano completo somam zero. Com o orçamento de 50.000 nós, NodeLimit indica que a busca devolveu o melhor plano encontrado até a interrupção.

## 5. Instâncias e protocolo de execução

| Cenário | Pendentes | Créditos | Limite U | Horizonte H |
| --- | --- | --- | --- | --- |
| SINT_8 | 8 | 30 | 16 | 4 |
| SINT_16 | 16 | 62 | 16 | 6 |
| SINT_24 | 24 | 96 | 16 | 8 |
| CC_18 | 44 | 156 | 18 | 12 |
| CC_24 | 44 | 156 | 24 | 10 |
| CC_30 | 44 | 156 | 30 | 10 |
| CC_AVANCADO | 35 | 124 | 24 | 10 |
| CC_PRAZO_6 | 44 | 156 | 24 | 6 |
| VET_30 | 63 | 282 | 30 | 12 |

Os sintéticos aumentam de 8 para 24 disciplinas e usam quatro cadeias de pré-requisitos. Computação varia capacidade, histórico e horizonte. Veterinária avalia outro currículo em uma instância de maior porte. CC_PRAZO_6 tem 156 créditos pendentes e comporta 6 × 24 = 144, o que certifica inviabilidade por capacidade.

Execução em 21/11/2026 às 21:40 (UTC-3), com Python 3.12.6, JupyterLab 4.6.3, ipykernel 7.4.0, PuLP 4.0.0 e CBC do pacote cbcbox 2.935. CBC usou uma thread, sementes CLP/CBC iguais a 1, sem warm start, e limite de 20 segundos por chamada.

Gulosa, busca local e Branch and Bound foram executados uma vez por cenário. GRASP foi executado com as sementes 1, 2, 3, 4 e 5. Cada execução usa oito inícios e LRC de tamanho até três, totalizando 360 tentativas de construção. Houve 42 tentativas sem plano. Os tempos foram medidos sem controle de carga da máquina e a comparação é descritiva.

## 6. Referência exata do CBC

O CBC certificou a duração mínima nos oito cenários viáveis. A tabela registra o plano inteiro disponível ao final do protocolo. O tempo cobre montagem do modelo e chamadas ao solver. O status se refere à última chamada.

| Cenário | T | B | Tempo (s) | Última chamada | Gap |
| --- | --- | --- | --- | --- | --- |
| SINT_8 | 2 | 2,000 | 0,189 | Optimal | 0,00% |
| SINT_16 | 5 | 3,200 | 0,308 | Optimal | 0,00% |
| SINT_24 | 7 | 6,857 | 0,434 | Optimal | 0,00% |
| CC_18 | 9 | 8,000 | 22,363 | TimeLimit | - |
| CC_24 | 7 | 6,857 | 21,490 | TimeLimit | 15,63% |
| CC_30 | 6 | 20,000 | 1,385 | Optimal | 0,00% |
| CC_AVANCADO | 6 | 5,333 | 21,234 | TimeLimit | 15,79% |
| CC_PRAZO_6 | - | - | 0,172 | Infeasible | - |
| VET_30 | 10 | 4,800 | 21,565 | TimeLimit | 25,01% |

O gap é |objetivo - limite inferior| / |objetivo|. Os limites recuperados do log são arredondados. O traço indica ausência de incumbente ou de chamada. Em CC_18, F2 terminou por tempo sem incumbente, e o plano veio de F1. O Apêndice A fornece certificados complementares dos valores de B para as quatro chamadas F2 com TimeLimit.

### Dimensões antes do presolve

| Cenário | Variáveis F1 | Restrições F1 | Variáveis F2 | Restrições F2 |
| --- | --- | --- | --- | --- |
| SINT_8 | 36 | 67 | 18 | 24 |
| SINT_16 | 102 | 201 | 85 | 96 |
| SINT_24 | 200 | 399 | 175 | 192 |
| CC_18 | 540 | 1051 | 405 | 413 |
| CC_24 | 450 | 883 | 315 | 331 |
| CC_30 | 450 | 883 | 270 | 290 |
| CC_AVANCADO | 360 | 644 | 216 | 197 |
| CC_PRAZO_6 | 270 | 547 | - | - |
| VET_30 | 768 | 3038 | 640 | 1923 |

## 7. Comparação de qualidade e tempo

Nos casos viáveis, os métodos e todas as sementes atingiram o mesmo T mínimo. Por isso, B é comparado à mesma duração. A última coluna conta as sementes do GRASP que igualaram o ótimo de referência, incluindo os certificados do Apêndice A.

| Cenário | T | B CBC | B gulosa | B local | B B&B | B GRASP (mín. / med. / máx.) | Ótimos |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SINT_8 | 2 | 2,000 | 2,000 | 2,000 | 2,000 | 2,000 / 2,000 / 2,000 | 5/5 |
| SINT_16 | 5 | 3,200 | 17,600 | 17,600 | 3,200 | 10,400 / 10,400 / 13,600 | 0/5 |
| SINT_24 | 7 | 6,857 | 14,857 | 10,286 | 6,857 | 6,857 / 10,286 / 10,286 | 2/5 |
| CC_18 | 9 | 8,000 | 8,000 | 8,000 | 8,000 | 8,000 / 8,000 / 8,000 | 5/5 |
| CC_24 | 7 | 6,857 | 20,571 | 10,286 | 10,286 | 6,857 / 6,857 / 6,857 | 5/5 |
| CC_30 | 6 | 20,000 | 40,000 | 20,000 | 20,000 | 20,000 / 20,000 / 20,000 | 5/5 |
| CC_AVANCADO | 6 | 5,333 | 33,333 | 20,000 | 20,000 | 5,333 / 5,333 / 5,333 | 5/5 |
| CC_PRAZO_6 | - | - | - | - | - | - | - |
| VET_30 | 10 | 4,800 | 12,000 | 6,800 | 6,800 | 4,800 / 4,800 / 6,400 | 3/5 |

GRASP retornou plano viável em 40/45 execuções e igualou o ótimo em 30/40 execuções viáveis. Melhorou a busca local em 22/40 execuções viáveis, em pelo menos uma semente de 5 cenários e na mediana de 4. Em CC_AVANCADO, a busca local obteve B = 20,000, e a mediana do GRASP foi 5,333 com a mesma duração. A mediana de tempo do GRASP foi 0,6316 s. O ótimo de referência é 5,333.

### Tempos totais em segundos

| Cenário | CBC | Gulosa | Busca local | B&B | GRASP (mediana) | GRASP viável |
| --- | --- | --- | --- | --- | --- | --- |
| SINT_8 | 0,1887 | 0,0008 | 0,0012 | 0,0013 | 0,0042 | 5/5 |
| SINT_16 | 0,3077 | 0,0009 | 0,0061 | 0,0092 | 0,0705 | 5/5 |
| SINT_24 | 0,4338 | 0,0035 | 0,0394 | 0,0725 | 0,2302 | 5/5 |
| CC_18 | 22,3630 | 0,0105 | 0,0926 | 0,0938 | 0,7916 | 5/5 |
| CC_24 | 21,4897 | 0,0071 | 0,1186 | 0,8186 | 1,0895 | 5/5 |
| CC_30 | 1,3854 | 0,0091 | 0,1293 | 0,8133 | 1,0038 | 5/5 |
| CC_AVANCADO | 21,2338 | 0,0084 | 0,0971 | 1,5142 | 0,6316 | 5/5 |
| CC_PRAZO_6 | 0,1721 | 0,0092 | 0,0092 | 0,0095 | 0,0610 | 0/5 |
| VET_30 | 21,5654 | 0,0147 | 0,5648 | 1,1655 | 5,3325 | 5/5 |

Busca local inclui a construção inicial. Branch and Bound inclui a construção, a busca local e a árvore. GRASP inclui os oito inícios e as buscas locais de cada semente. O CSV contém os valores individuais.

## 8. Figura e verificação

![Figura 1 - Qualidade versus tempo](../resultados/qualidade_tempo.png)

Figura 1. Qualidade versus tempo para três instâncias. Cada diamante verde representa uma das sementes do GRASP. O eixo do tempo é logarítmico. A duração T é comum aos pontos do mesmo painel.

Os resultados mostram ganhos de equilíbrio com reinícios em parte das instâncias. Em VET_30, a mediana de B do GRASP foi 4,800 em 5,3325 s, ante B = 6,800 em 0,5648 s na busca local. O plano de referência do CBC teve B = 4,800 em 21,5654 s. Tempos são medições do protocolo.

O Branch and Bound provou ótimo em SINT_8, SINT_16, SINT_24, CC_18. Melhorou o equilíbrio da busca local em SINT_16, SINT_24. O limite de nós foi atingido em CC_24, CC_30, CC_AVANCADO, VET_30. Em SINT_16, obteve B = 3,200, com 234 nós e duração de 5 períodos. O CSV registra o status e os nós de cada execução.

### Verificação e reprodução

O notebook foi executado em um kernel Jupyter. Passaram 20 testes, incluindo reprodução por semente, recuperação da busca local com um só início, registro de falhas de construção e preservação do incumbente no limite de nós. Foram conferidos 72 planos, 13 melhoras da busca local, 45 execuções GRASP e as dimensões das 17 chamadas ao CBC.

Abra Planejamento_Curricular.ipynb e execute todas as células em um kernel novo. A configuração padrão carrega e verifica as medições incluídas. REEXECUTAR = True salva novas medições em uma pasta separada. O arquivo comparacao.csv registra objetivos, tempos, status e sementes. O arquivo planos.json guarda as atribuições e os resultados por execução. Os logs registram as chamadas do CBC.

## Apêndice A. Certificados complementares de otimalidade

A etapa F1 do protocolo original provou a menor duração T em todos os cenários viáveis. Fixamos essa duração nos quatro casos com TimeLimit em F2 e recalculamos o desequilíbrio dos planos válidos disponíveis em resultados/planos.json, inclusive o plano de F1 em CC_18.

### Enumeração exata das cargas por período

Sejam S o total de créditos pendentes, U o limite por período e g o máximo divisor comum dos créditos das disciplinas pendentes. Cada carga C[t] é um múltiplo de g entre 0 e U. Enumeramos perfis de T cargas em ordem não decrescente, com soma S. Para comparar sem arredondamentos, usamos D = T × B = soma de |T × C[t] - S|. Um perfil só pode melhorar o plano se seu D for estritamente menor que o D do plano.

| Cenário | T | S | U | g | B ótimo exato | Perfis de carga estritamente melhores |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| CC_18 | 9 | 156 | 18 | 2 | 8 | Nenhum |
| CC_24 | 7 | 156 | 24 | 2 | 48/7 | 6 períodos de 22 e 1 de 24 |
| CC_AVANCADO | 6 | 124 | 24 | 2 | 16/3 | Nenhum |
| VET_30 | 10 | 282 | 30 | 1 | 24/5 | 8 períodos de 28 e 2 de 29, ou 9 de 28 e 1 de 30 |

A enumeração relaxa os requisitos curriculares e B independe da ordem das cargas. Logo, a ausência de um perfil melhor certifica a solução em CC_18 e CC_AVANCADO diretamente.

### Testes de viabilidade dos perfis restantes

Para CC_24 e VET_30, testamos cada perfil melhor no modelo de F2 com a duração fixa e as restrições curriculares. Para reproduzir o teste, use montar_modelo(dados, T) e substitua a função objetivo por zero. Para cada carga v do perfil, use um indicador binário z[t,v]. Em cada período, imponha que a soma dos indicadores seja 1 e que a carga C[t] seja a soma de v × z[t,v]. Para cada v, fixe a soma de z[t,v] ao número de períodos dessa carga no perfil. Assim, o solver pode escolher a ordem das cargas.

Nos testes complementares, as três chamadas auxiliares ao CBC retornaram Infeasible: o perfil de CC_24 com B = 24/7 e os dois perfis de VET_30 com B = 16/5 e B = 18/5. Como os planos da tabela são viáveis e todos os perfis estritamente melhores foram excluídos, os valores de B são ótimos na duração mínima.

Com a execução original e os certificados complementares, os dois objetivos estão provados ótimos nos oito cenários viáveis. Os status, gaps e tempos das chamadas originais permanecem os do protocolo de 20 segundos por chamada. Os testes complementares constituem evidência de otimalidade à parte.
