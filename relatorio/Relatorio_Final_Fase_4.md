# Planejamento curricular individual sob incerteza
!meta **Caio Teixeira Ladeira**
!meta Universidade Federal de Lavras · GCC118 Programação Matemática · 2026/2
!meta Relatório consolidado da Fase 4 (Etapa 5)
!meta [Repositório do projeto](https://github.com/caiotlad/planejamento-curricular-jupyter)
**Abstract.** We minimize completion time and then balance semester credits in individual degree plans using two public curricula from UFLA. We validate the exact model, compare heuristics, and examine a local-search plateau. We evaluate disruptions involving failed courses, course availability and credit caps. The repair model retains completed coursework and prioritizes completion time and schedule stability.
**Resumo.** Minimizamos a duração do plano curricular e, nessa duração, o desequilíbrio de créditos em dois currículos públicos da UFLA. Validamos o modelo exato, comparamos heurísticas e analisamos um patamar da busca local. Simulamos reprovações, alterações de oferta e reduções no limite de créditos. A revisão preserva as aprovações e prioriza o prazo de conclusão e a estabilidade do calendário.
## 1. Problema e proposta
O estudante precisa distribuir os componentes pendentes do recorte respeitando o histórico, os requisitos de matrícula e o limite de créditos. O prazo é medido até a conclusão desses componentes. A proposta da Fase 0 minimiza primeiro a duração T. Depois, fixa T e minimiza B, a soma dos desvios absolutos de créditos em relação à média. Também prevê revisão após reprovações, restrições de oferta ou mudança de capacidade.
O planejamento individual por programação inteira é discutido por Bowman (2021) e Khamechian e Petering (2022). Slim et al. (2025) estudam formulações para planos equilibrados. Aqui, as eletivas são pré-selecionadas e a revisão preserva as aprovações já registradas.
## 2. Dados e instâncias
A Fase 1 transcreveu dois recortes de matrizes públicas da UFLA. Os CSVs registram código, créditos, carga horária, módulo sugerido, pré-requisitos, correquisitos e percentual mínimo. Conferimos unicidade de códigos, integridade das referências e cargas e créditos não negativos.
**Tabela 1.** Recortes das matrizes públicas utilizados no projeto.
| Curso e matriz | Componentes | Créditos | Arcos pré. | Arcos corr. | Limiares |
| --- | --- | --- | --- | --- | --- |
| Computação 2023/1 (SIG 313) | 47 | 172 | 37 | 7 | 3 |
| Veterinária 2022/2 (SIG 302) | 63 | 282 | 171 | 11 | 0 |
Em Computação, o perfil base aprovou GAC124, GAC108 e GCC218. O avançado inclui os módulos 1 e 2. Veterinária começa sem aprovações. A base experimental de Computação soma 16.320 unidades de 10 minutos do CSV e 648 complementares assumidas, totalizando 16.968 (2.828 horas). O histórico registra zero horas complementares. Cada TCC do recorte tem zero créditos e 850 unidades. Agrupamos os pré-requisitos fortes e mínimos na regra de aprovação anterior. Os limiares de Ética e TCC são 10.181 (60%) e 11.030 unidades (65%).
<!-- page -->
## 2.1. Instâncias dos experimentos
Os sintéticos têm quatro cadeias de pré-requisitos, créditos 2, 4 e 6 em ciclo e limite de 16 créditos. Os históricos individuais e os limites de carga das instâncias reais são experimentais. U indica o limite por período e H, o horizonte máximo.
**Tabela 2.** Instâncias usadas no estudo, antes das perturbações.
| Instância | Pendentes | Créditos | U | H | Uso |
| --- | --- | --- | --- | --- | --- |
| SINT_8 | 8 | 30 | 16 | 4 | Nominal |
| SINT_12 | 12 | 48 | 16 | 5 | Calibração |
| SINT_16 | 16 | 62 | 16 | 6 | Nominal, avaliação e diagnóstico |
| SINT_20 | 20 | 78 | 16 | 7 | Calibração |
| SINT_24 | 24 | 96 | 16 | 8 | Nominal |
| CC_18 | 44 | 156 | 18 | 12 | Nominal e incerteza |
| CC_24 | 44 | 156 | 24 | 10 | Nominal, avaliação e incerteza |
| CC_30 | 44 | 156 | 30 | 10 | Nominal e incerteza |
| CC_AVANCADO | 35 | 124 | 24 | 10 | Nominal, avaliação e incerteza |
| CC_PRAZO_6 | 44 | 156 | 24 | 6 | Nominal, teste de inviabilidade |
| VET_30 | 63 | 282 | 30 | 12 | Nominal, avaliação e incerteza |
## 3. Formulação nominal (Fase 2)
Sejam D os componentes pendentes e t os períodos de 1 a H. Para cada i em D, cᵢ é o crédito, wᵢ a carga e Pᵢ e Rᵢ os pré-requisitos e correquisitos pendentes. A₀ é a carga já aprovada. Com base fixa W, o limiar de integralização é o teto de Wpᵢ/100, para percentual pᵢ. Componentes aprovados são removidos de D e dos conjuntos Pᵢ e Rᵢ.
**F1.** As variáveis binárias xᵢₜ alocam componentes e yₜ indicam períodos ocupados. A atribuição única e a capacidade se aplicam em ambos os estágios. As relações de y mantêm o plano nominal sem lacunas.
$$ \min T=\sum_t y_t,\qquad \sum_t x_{it}=1\ (\forall i),\qquad C_t=\sum_{i\in D} c_i x_{it}\leq U\ (\forall t). $$
$$ x_{it}\leq y_t\leq \sum_{j\in D}x_{jt}\ (\forall i,t),\qquad y_{t+1}\leq y_t\ (t<H). $$
A aprovação prévia exige s < t. A condição s ≤ t dos correquisitos, quando imposta nos dois sentidos, força matrícula simultânea. A integralização considera somente a carga aprovada antes da matrícula.
$$ x_{it}\leq\sum_{s<t}x_{ps}\ (p\in P_i),\qquad x_{it}\leq\sum_{s\leq t}x_{qs}\ (q\in R_i),\qquad \forall i,t. $$
$$ \sum_{j\in D}\sum_{s<t}w_j x_{js}\geq \max(0,\lceil Wp_i/100\rceil-A_0)\,x_{it}\qquad (\forall i,t:\ p_i>0). $$
**F2.** Com T* provado, usamos os períodos 1 a T*, retiramos y e impomos ocupação em cada período. Preservamos as restrições de atribuição, capacidade e requisitos. Com S créditos pendentes e média S/T*, a minimização dos desvios dₜ ≥ 0 produz B.
$$ \min B=\sum_t d_t,\quad \sum_i x_{it}\geq 1,\quad d_t\geq C_t-S/T^*,\quad d_t\geq S/T^*-C_t \qquad (\forall t). $$
<!-- page -->
## 4. Métodos (Fase 3)
A construtiva adapta a prioridade por comprimento de cadeia em problemas de precedência (Hu, 1961). A busca local usa melhora iterativa em vizinhanças pequenas (Vaessens et al., 1996). A versão aplicada ao currículo usa realocações e trocas de disciplinas e exige viabilidade a cada passo.
### 4.1. Construção gulosa e busca local
```text
CONSTRUIR(dados, k, gerador)
  para cada período t, até H:
    enquanto houver candidatos elegíveis:
      montar pacotes com os correquisitos ainda necessários
      filtrar pelos pré-requisitos, limiares e créditos restantes
      ordenar por maior cadeia, maior carga horária e códigos
      incluir o primeiro pacote, ou sortear entre os k primeiros
    se o período ficar vazio, falhar
    registrar alocações e aprovações ao final do período
    se todos os componentes estiverem alocados, devolver plano
  devolver falha ao esgotar H

BUSCA_LOCAL(plano)
  repetir:
    tentar realocações e depois trocas, em ordem de códigos
    aceitar o primeiro vizinho viável que melhore (T, B)
    se nenhum vizinho melhorar, devolver plano
```
### 4.2. GRASP e Branch and Bound
O GRASP segue o esquema de construção adaptativa aleatorizada e busca local de Feo e Resende (1995). O Branch and Bound segue a ramificação e poda por limites de Land e Doig (1960), com árvore e limites próprios para o currículo.
```text
GRASP(dados, semente, n_inícios, k)
  criar gerador com a semente e começar sem incumbente
  para início = 1 até n_inícios:
    construir deterministicamente no primeiro início
    nos demais, construir com sorteio entre até k candidatos
    se a construção for viável, aplicar BUSCA_LOCAL
    manter o melhor par (T, B) encontrado
  devolver incumbente, ou falha se todos os inícios falharem

BRANCH_AND_BOUND(dados, incumbente, limite_de_nós)
  para T crescente desde o limite de capacidade e precedência
    até o prazo do incumbente inicial ou H, se não houver plano:
    explorar em profundidade as atribuições por disciplina
    podar por janela, créditos, limiares ou limite do objetivo
    atualizar incumbente ao encontrar alocação completa melhor
    ao esgotar nós, devolver incumbente e status NodeLimit
    ao certificar o primeiro T viável e sua melhor carga, parar
  se nenhum T for viável e a busca for completa, certificar isso
```
Em horizonte fixo, o limite inferior da árvore usa D = T·B. Combina o menor desvio possível com cargas múltiplas do máximo divisor comum e duas vezes a soma dos excessos positivos já presentes nas cargas parciais (os desvios escalados somam zero). Esse limite pode ser fraco quando as precedências e os percentuais eliminam muitos perfis.
<!-- page -->
## 5. Validação exata nominal
O protocolo original do CBC usou 20 s por chamada, uma thread, sementes CBC e CLP iguais a 1, gap-alvo zero e sem warm start. O tempo inclui a montagem e as chamadas. F1 provou T nos oito cenários viáveis. Em CC_PRAZO_6, 6 × 24 = 144 créditos disponíveis não cobrem os 156 pendentes, em concordância com o CBC.
**Tabela 3.** Resultados exatos e dimensões antes do presolve. V/R indica variáveis/restrições. O gap se refere a F2 e é calculado sobre o valor do incumbente.
| Instância | T | B | Tempo (s) | Status final | Gap de F2 | V/R F1 | V/R F2 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SINT_8 | 2 | 2,000 | 0,189 | Optimal | 0% | 36/67 | 18/24 |
| SINT_16 | 5 | 3,200 | 0,308 | Optimal | 0% | 102/201 | 85/96 |
| SINT_24 | 7 | 6,857 | 0,434 | Optimal | 0% | 200/399 | 175/192 |
| CC_18 | 9 | 8,000 | 22,363 | TimeLimit | — | 540/1051 | 405/413 |
| CC_24 | 7 | 6,857 | 21,490 | TimeLimit | 15,63% | 450/883 | 315/331 |
| CC_30 | 6 | 20,000 | 1,385 | Optimal | 0% | 450/883 | 270/290 |
| CC_AVANCADO | 6 | 5,333 | 21,234 | TimeLimit | 15,79% | 360/644 | 216/197 |
| CC_PRAZO_6 | — | — | 0,172 | Infeasible em F1 | — | 270/547 | — |
| VET_30 | 10 | 4,800 | 21,565 | TimeLimit | 25,01% | 768/3038 | 640/1923 |
### 5.1. Certificados complementares de equilíbrio
Com T* fixo, enumeramos vetores ordenados de cargas múltiplas de g, o máximo divisor comum dos créditos. Cada carga vai de 0 a U, a soma é S e a ordem é irrelevante para o valor de B. O teste usa a desigualdade inteira abaixo, com D₀ do plano nominal validado. Isso relaxa os requisitos para enumerar todos os candidatos que poderiam melhorar B.
$$ D = \sum_{t=1}^{T^*}\left|T^* C_t-S\right| \ <\ D_0. $$
**Tabela 4.** Perfis com D menor e resultado da verificação curricular.
| Instância | g | B certificado | Perfis estritamente melhores | Verificação |
| --- | --- | --- | --- | --- |
| CC_18 | 2 | 8 | 0 | Enumeração |
| CC_24 | 2 | 48/7 | 1 × 24 e 6 × 22 | Infeasible |
| CC_AVANCADO | 2 | 16/3 | 0 | Enumeração |
| VET_30 | 1 | 24/5 | 2×29 + 8×28 / 1×30 + 9×28 | Infeasible nos dois |
Para cada perfil candidato, adicionamos indicadores zₜᵥ à F2, com um valor v por período, carga Cₜ igual ao valor escolhido e contagem de v igual à ocorrência no perfil. O CBC testa viabilidade com objetivo constante, podendo permutar as cargas. Reproduzimos as três chamadas auxiliares e a enumeração. Em CC_18, F2 terminou sem incumbente, e a prova usa o plano de F1. Nos quatro casos, o certificado de B é independente do status original TimeLimit.
O notebook passou em 26 testes, seis deles de replanejamento. A validação nominal conferiu 72 planos, 13 melhoras locais e as dimensões das 17 chamadas do CBC.
<!-- page -->
## 6. Qualidade e tempo dos métodos
Nos oito casos nominais viáveis, todas as execuções tiveram a duração mínima, o que permite comparar B diretamente. O GRASP original usou oito inícios, LRC de até três candidatos e sementes 1 a 5. O Branch and Bound (B&B) usou até 50.000 nós. Os tempos abaixo incluem a solução inicial em todos os métodos que dela dependem.
**Tabela 5.** Qualidade B no mesmo T. Para o GRASP, mediana das cinco sementes viáveis.
| Instância | T | CBC | Gulosa | Local | B&B | GRASP | Igual ao ótimo (GRASP) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SINT_8 | 2 | 2,000 | 2,000 | 2,000 | 2,000 | 2,000 | 5/5 |
| SINT_16 | 5 | 3,200 | 17,600 | 17,600 | 3,200 | 10,400 | 0/5 |
| SINT_24 | 7 | 6,857 | 14,857 | 10,286 | 6,857 | 10,286 | 2/5 |
| CC_18 | 9 | 8,000 | 8,000 | 8,000 | 8,000 | 8,000 | 5/5 |
| CC_24 | 7 | 6,857 | 20,571 | 10,286 | 10,286 | 6,857 | 5/5 |
| CC_30 | 6 | 20,000 | 40,000 | 20,000 | 20,000 | 20,000 | 5/5 |
| CC_AVANCADO | 6 | 5,333 | 33,333 | 20,000 | 20,000 | 5,333 | 5/5 |
| VET_30 | 10 | 4,800 | 12,000 | 6,800 | 6,800 | 4,800 | 3/5 |
![Gráfico de qualidade versus tempo](../resultados/qualidade_tempo.png)
**Figura 1.** Qualidade × tempo. B menor é melhor ao mesmo T. Eixo horizontal logarítmico em segundos. Os painéis mostram três instâncias representativas. Cada losango corresponde a uma semente do GRASP, com possíveis sobreposições. Medições da Fase 3.
A gulosa forneceu um plano inicial em cada um dos oito cenários viáveis. A busca local reduziu B em cinco, com 13 movimentos aceitos no conjunto. Em CC_24, B caiu de 20,571 para 10,286 com busca local, e para 6,857 com GRASP. A busca local levou 0,119 s e o GRASP levou 1,090 s de mediana na execução nominal. Os reinícios melhoraram a busca local em 22 das 40 execuções viáveis e igualaram o ótimo em 30. As cinco falhas ocorreram em CC_PRAZO_6.
Em VET_30, GRASP obteve B mediano de 4,800 em 5,333 s, enquanto o CBC produziu esse B em 21,565 s no protocolo original. A prova de equilíbrio de VET_30 exigiu verificação complementar. O B&B limitado certificou quatro instâncias (SINT_8, SINT_16, SINT_24 e CC_18) e manteve o incumbente da busca local nas quatro instâncias em que atingiu o limite. Os tempos completos por método, cenário e semente constam em resultados/comparacao.csv.
<!-- page -->
## 7. Calibração e avaliação de parâmetros (Fase 4)
A calibração usa SINT_12 e SINT_20, separadas das quatro instâncias de avaliação do GRASP. Cruzamos LRC de 1, 2, 3 e 5 com 8 e 24 inícios (sementes 11 a 15). Cada configuração tem 10 execuções. O critério de escolha maximiza os acertos do ótimo certificado pelo CBC e desempata por menos inícios e menor LRC, nessa ordem. Para LRC = 1, a construção sempre escolhe o primeiro pacote disponível, de modo que repetir inícios apenas repete decisões.
**Tabela 6.** Calibração do GRASP. Tempos são medianas por execução. Falhas são tentativas de construção, e todas as execuções encontraram plano.
| Inícios | LRC | Ótimos / 10 | Falhas / tentativas | Tempo (s) |
| --- | --- | --- | --- | --- |
| 8 | 1 | 0 | 0/80 | 0,028 |
| 8 | 2 | 2 | 0/80 | 0,028 |
| 8 | 3 | 2 | 1/80 | 0,024 |
| 8 | 5 | 1 | 0/80 | 0,022 |
| 24 | 1 | 0 | 0/240 | 0,079 |
| 24 | 2 | 4 | 0/240 | 0,070 |
| 24 | 3 | 3 | 2/240 | 0,073 |
| 24 | 5 | 4 | 3/240 | 0,064 |
Os ótimos de calibração foram (T, B) = (4, 0) para SINT_12 e (6, 8) para SINT_20. A comparação usa o par completo, sem misturar desequilíbrios de instâncias ou durações diferentes. A configuração selecionada foi 24 inícios com LRC = 2, empatada em acertos com LRC = 5.
**Tabela 7.** Avaliação com as mesmas cinco sementes novas (21 a 25) para as duas configurações. Tempo mediano em segundos.
| Instância | Ótimos 8/3 | Tempo 8/3 | Ótimos 24/2 | Tempo 24/2 | B mediano em ambas |
| --- | --- | --- | --- | --- | --- |
| SINT_16 | 0/5 | 0,023 | 0/5 | 0,056 | 10,400 |
| CC_24 | 4/5 | 0,305 | 3/5 | 0,904 | 6,857 |
| CC_AVANCADO | 4/5 | 0,208 | 5/5 | 0,597 | 5,333 |
| VET_30 | 3/5 | 1,822 | 4/5 | 4,055 | 4,800 |
A configuração calibrada passou de 11/20 para 12/20 acertos. Nas comparações pareadas por instância e semente, ganhou o acerto em 4 casos, perdeu em 3 e manteve o resultado em 13. A mediana de B permaneceu igual em cada instância. As razões de tempo mediano ficaram entre 2,2 e 3,0 vezes. Com orçamento curto, 8/3 oferece praticamente a mesma frequência de acerto neste painel. Em CC_24, a configuração mais longa acertou uma vez a menos.
**Ambiente.** As medições novas foram realizadas em Intel Core i5-1345U de 13ª geração, 16 GiB de RAM, Windows 11 (build 26300), Python 3.12.6, PuLP 4.0.0 e cbcbox 2.935. O binário informa CBC “devel”, compilação Release x86-64 com AVX2. A versão do pacote também consta nas medições nominais. Os tempos incluem o método e o cálculo da solução inicial quando cabível, sob carga não controlada.
<!-- page -->
## 7.1. Orçamento de nós do Branch and Bound
Aplicamos 100, 1.000, 10.000 e 50.000 nós às duas instâncias de calibração e a SINT_16 e CC_24. O orçamento é por instância e inclui a exploração de todos os horizontes. Os tempos incluem a construção e a busca local, calculadas uma vez por instância e contabilizadas em cada orçamento. As soluções nas quatro instâncias têm T mínimo.
**Tabela 8.** B do incumbente por orçamento. † indica certificação pela árvore. Sem †, a execução atingiu o limite.
| Instância | 100 nós | 1.000 nós | 10.000 nós | 50.000 nós | Nós para certificar |
| --- | --- | --- | --- | --- | --- |
| SINT_12 | 4,000 | 0,000† | 0,000† | 0,000† | 125 |
| SINT_20 | 12,000 | 8,000 | 8,000† | 8,000† | 1.343 |
| SINT_16 | 9,600 | 3,200† | 3,200† | 3,200† | 234 |
| CC_24 | 10,286 | 10,286 | 10,286 | 10,286 | — |
SINT_20 já tinha B ótimo com 1.000 nós pela referência do CBC, mas só a execução com orçamento maior certificou a qualidade. Em CC_24, passar de 100 a 50.000 nós elevou o tempo total de 0,032 a 0,236 s sem melhorar o incumbente. Os limites de poda relaxam parte das restrições curriculares, e a árvore parcial explora apenas uma parcela das alocações possíveis de uma instância de 44 disciplinas. Nesse caso, a diversificação do GRASP encontrou planos que a árvore limitada não visitou.
## 7.2. Por que o GRASP falhou em SINT_16
Com T = 5, cada uma das quatro cadeias de comprimento quatro ocupa quatro períodos estritamente crescentes, escolhidos entre cinco. Das 5⁴ = 625 combinações, 295 satisfazem as restrições e 10 atingem B = 3,200. O rastreio das 40 tentativas históricas (cinco sementes, oito inícios) mostrou que a melhor busca local terminou com cargas [14, 16, 12, 8, 12] e B = 10,400.
**Tabela 9.** Um caminho viável do melhor plano histórico ao ótimo, com duas realocações.
| Passo | Alteração | Cargas por período | B |
| --- | --- | --- | --- |
| Plano local | Nenhuma | 14 / 16 / 12 / 8 / 12 | 10,400 |
| 1 | D11 do período 3 ao 4 | 14 / 16 / 8 / 12 / 12 | 10,400 |
| 2 | D5 do período 2 ao 3 | 14 / 12 / 12 / 12 / 12 | 3,200 |
Conferimos 6 realocações e 4 trocas viáveis em torno do melhor plano histórico. Nenhuma reduz B. A primeira alteração da Tabela 9 mantém B e é descartada pela regra de melhora estrita. A segunda só melhora depois da primeira.
Uma realocação neutra seguida de uma melhora chega ao ótimo em 1 dos 9 planos finais distintos (2 das 40 tentativas). O diagnóstico enumera essas transições a partir dos planos já obtidos. A condição explica o bloqueio observado e aponta um teste futuro com movimentos compostos.
Testamos também 560 inícios adicionais nas configurações (24, 3), (24, 5) e (64, 8), com as cinco sementes históricas. O melhor B permaneceu em 10,400. Ampliar a amostra e a LRC não resolveu o bloqueio nas trajetórias observadas.
<!-- page -->
## 8. Replanejamento sob incerteza
Partimos de um plano nominal do CBC para cada perfil viável de dados reais (CC_18, CC_24, CC_30, CC_AVANCADO e VET_30). A análise aplica sete perturbações isoladas a cada plano. A disciplina inicial é a do primeiro período com mais sucessores transitivos de pré-requisito. A disciplina final é a de maior crédito no último período. Empates são resolvidos por maior crédito, quando aplicável, e código.
**Tabela 10.** Cenários e momento em que o plano é revisto.
| Perturbação | Alteração | Revisão |
| --- | --- | --- |
| Reprovação inicial | Disciplina inicial cursada e reprovada | Após o 1º período |
| Reprovação final | Disciplina final cursada e reprovada | Após o último período nominal |
| Oferta inicial | Disciplina inicial indisponível no 1º período | Antes do 1º período |
| Oferta final | Disciplina final indisponível no último período nominal | Antes desse período |
| Oferta fora do plano | Disciplina final indisponível no 1º período | Antes do 1º período |
| Limite pontual | Capacidade cai de U para U − 4 apenas no 2º período | Antes do 2º período |
| Limite persistente | Capacidade cai para U − 6 do 2º período até H | Antes do 2º período |
No início da revisão r, preservamos as aprovações dos períodos anteriores. A disciplina reprovada retorna ao conjunto pendente e deixa de contar para a integralização e para os requisitos das futuras matrículas. A tentativa passada consome o período cursado. Reindexamos os períodos futuros a partir de r e usamos as restrições nominais de atribuição, requisitos e carga acumulada. O limite pode variar por período e uma indisponibilidade impõe xᵢₜ = 0. O horizonte residual Hᵣ é H − r + 1. Lacunas são permitidas.
A revisão minimiza o último período residual L e, ao prazo mínimo, o número M de disciplinas futuras deslocadas. F contém as disciplinas que já tinham um período residual aᵢ previsto. Uma reposição que não figurava em F fica fora da contagem de M. O prazo total é r − 1 + L.
$$ \min L,\qquad \sum_t t\,x_{it}\leq L\ (\forall i),\qquad \sum_i c_i x_{it}\leq U_t\ (\forall t). $$
$$ \min M=\sum_{i\in F}(1-x_{i,a_i})\qquad \mathrm{com}\quad L=L^*. $$
Seja g o máximo divisor comum dos créditos pendentes. A capacidade útil é o maior múltiplo de g que cabe no limite do período. O menor número de períodos cuja capacidade útil acumulada cobre os créditos é um limite inferior para L. O piso também respeita o prazo nominal, pois os eventos restringem o conjunto viável. Ao relaxar as restrições do evento e retirar a tentativa reprovada, qualquer reparo pode ser compactado em um plano nominal de duração igual ou menor.
Testamos primeiro M no piso de L. Um plano nesse piso prova a menor duração. Se a tentativa for inviável, excluímos esse prazo. Em caso inconclusivo, o piso permanece na busca. Se for necessário, o CBC minimiza L e, com o prazo certificado, resolve M. O orçamento é de 8 s por chamada, uma thread e as mesmas sementes e tolerâncias do protocolo nominal.
<!-- page -->
### Procedimento de revisão
```text
REPLANEJAR(plano nominal, evento, horizonte)
  congelar aprovações e montar o calendário residual
  se o futuro do plano permanecer viável, preservá-lo
  se a capacidade útil for insuficiente, provar inviabilidade
  calcular o piso de prazo e minimizar mudanças nesse prazo
  sem plano no piso, minimizar o prazo na faixa ainda possível
  com prazo certificado, minimizar mudanças, se necessário
  conferir o calendário e registrar as provas ou o incumbente
```
## 8.1. Efeito dos eventos sobre os cinco planos
Dos 35 casos, 5 conservaram o plano nominal e 29 receberam reparo com prazo e estabilidade certificados. Um caso foi inviável no horizonte. Entre os 34 viáveis, 20 mantiveram a duração nominal, 11 precisaram de um período a mais e 3 precisaram de dois.
**Tabela 11.** Períodos adicionais / disciplinas futuras deslocadas. P indica plano preservado.
| Evento | CC_18 (T=9) | CC_24 (T=7) | CC_30 (T=6) | CC_AVANCADO (T=6) | VET_30 (T=10) |
| --- | --- | --- | --- | --- | --- |
| Reprovação inicial | 0 / 2 | 0 / 2 | 0 / 8 | 0 / 1 | 0 / 19 |
| Reprovação final | +1 / 0 | +1 / 0 | +1 / 0 | +1 / 0 | +1 / 0 |
| Oferta inicial | 0 / 3 | 0 / 3 | 0 / 9 | 0 / 2 | 0 / 22 |
| Oferta final | +1 / 1 | +1 / 1 | +1 / 1 | +1 / 1 | +1 / 1 |
| Oferta fora do plano | 0 / 0 P | 0 / 0 P | 0 / 0 P | 0 / 0 P | 0 / 0 P |
| Limite pontual | 0 / 2 | 0 / 1 | 0 / 1 | 0 / 1 | 0 / 2 |
| Limite persistente | Inviável | +2 / 9 | +1 / 5 | +2 / 7 | +2 / 11 |
A reprovação inicial foi absorvida no prazo nominal nos cinco perfis. Em CC_18, GMM102 foi reprovada no primeiro período. Restaram 142 créditos. Com 18 por período, são necessários pelo menos oito períodos restantes. Ao fixar esse piso, o CBC certificou a conclusão no 9º período com duas mudanças mínimas (GAC107 do 4º para o 2º e GMM104 do 2º para o 4º). A reposição de GMM102 não integra a contagem. Em VET_30, o prazo também foi mantido, com 19 disciplinas futuras deslocadas.
A oferta inicial foi absorvida sem atraso. O menor número de disciplinas deslocadas variou de 2 a 22. Os eventos finais acrescentaram um período, pois a disciplina afetada só pôde ser concluída depois do fim nominal. A reprovação final teve M = 0 porque não havia matrículas futuras. A falta de oferta no último período deslocou a disciplina originalmente prevista (M = 1).
A redução pontual exigiu uma ou duas mudanças em cada perfil. Em CC_24, o limite do segundo período caiu de 24 para 20. O plano pôde terminar no sétimo período com uma realocação e o primeiro período preservado. Já a redução persistente de CC_18 deixa 11 × 12 = 132 créditos úteis para 138 pendentes. Nos demais perfis, essa redução acrescentou um ou dois períodos.
**Estágio de Veterinária.** No plano nominal do CBC, EMV0755 ficou no 5º período. Uma variante inspirada na cartilha de EMV0755 (UFLA, 2026) exige a conclusão dos 262 créditos dos demais componentes antes do estágio. São pelo menos nove períodos, mais um para o estágio. O CBC encontrou um plano em dez períodos com equilíbrio ótimo B = 18,800. No recorte nominal, B = 4,800.
<!-- page -->
## 8.2. Intensidade do corte e evento combinado
Acrescentamos três cortes persistentes, de 2, 4 e 8 créditos por período, em cada perfil. O evento combinado aplica a mesma reprovação inicial e o corte de 4 créditos a partir do segundo período. A linha de corte de 6 créditos reaproveita os cinco casos da Tabela 11 para mostrar a progressão de intensidade.
**Tabela 12.** Períodos adicionais / disciplinas futuras deslocadas. P indica plano preservado.
| Evento | CC_18 | CC_24 | CC_30 | CC_AVANCADO | VET_30 |
| --- | --- | --- | --- | --- | --- |
| −2 por período | +1 / 5 | +1 / 3 | 0 / 0 P | 0 / 0 P | +1 / 3 |
| −4 por período | +3 / 10 | +1 / 7 | +1 / 5 | +1 / 1 | +1 / 11 |
| −6 por período | Inviável | +2 / 9 | +1 / 5 | +2 / 7 | +2 / 11 |
| −8 por período | Inviável | +3 / 13 | +1 / 8 | +2 / 8 | Inviável |
| Reprovação e −4 | +3 / 10 | +1 / 8 | +1 / 7 | +1 / 5 | +2 / 22 |
Nos 20 testes novos, 2 conservaram o plano, 2 foram inviáveis no horizonte e 16 precisaram de reparo. O prazo foi certificado em 16 reparos e o menor número de mudanças, em 16. Comparamos os mesmos cinco planos com o mesmo momento de revisão.
Em CC_18, um corte de 4 deixa 14 créditos por período e 138 pendentes após o primeiro. A capacidade dá um piso de dez períodos restantes, ou 11 no total. O CBC provou inviabilidade nesse piso e certificou a conclusão no 12º período. A diferença mede o efeito das demais restrições sobre o prazo. Com corte de 6, a capacidade disponível já prova inviabilidade no horizonte.
Em CC_24, a reprovação isolada mantém T = 7 e desloca 2 componentes. O corte de 4 sem reprovação leva a T = 8 e 7 mudanças. Juntos, levam a T = 8 e 8 mudanças. Em VET_30, a combinação acrescenta um período ao resultado do corte isolado e eleva as mudanças de 11 para 22.
Após cada atualização de oferta ou de notas, o calendário mais recente vira a referência da próxima revisão. A capacidade útil permite descartar prazos impossíveis antes de chamar o solver.
### 8.3. Sensibilidade à base de carga horária
O PPC de Computação (UFLA, 2023) informa 3.201,7 horas para o curso completo. Usamos esse valor arredondado a 19.210 unidades de 10 minutos como base alternativa. Variamos apenas a base, preservando o recorte e o histórico. O limiar do TCC sobe de 11.030 para 12.487 unidades.
Antes do TCC I, cada crédito vale 85 unidades de carga. A carga que falta para esse limiar, dividida por 85 vezes o limite de créditos e arredondada para cima, dá um limite inferior para os períodos anteriores ao TCC I. Somamos dois períodos para TCC I e II. O CBC encontrou um calendário nesse limite inferior para cada perfil. O prazo cresce um período nos quatro casos.
**Tabela 13.** Prazo mínimo ao variar a base de carga horária, mantendo os componentes do recorte.
| Perfil | Prazo nominal | Prazo mínimo com a base do PPC |
| --- | --- | --- |
| CC_18 | 9 | 10 |
| CC_24 | 7 | 8 |
| CC_30 | 6 | 7 |
| CC_AVANCADO | 6 | 7 |
<!-- page -->
## 9. Conclusões e limitações
A formulação exata certificou o horizonte mínimo nos oito casos nominais viáveis. O protocolo de 20 segundos certificou B diretamente em quatro e a enumeração com testes de viabilidade completou a prova nos outros quatro. A gulosa produz um ponto de partida rápido, a busca local melhora vários planos com pouco custo e o GRASP pode recuperar o melhor equilíbrio da referência com tempo menor em alguns casos. A escolha de parâmetros teve efeito misto na avaliação. SINT_16 mostra que a regra de melhora estrita pode bloquear uma sequência curta de movimentos.
A reotimização com histórico congelado quantificou a diferença entre atrasar a conclusão e refazer o calendário. Todos os reparos do painel isolado foram certificados. Cortes persistentes reduziram a folga e, em CC_18, tornaram o horizonte inviável. A combinação de eventos mostra que as alterações de calendário podem crescer mesmo quando o prazo permanece igual ao de um corte isolado.
A calibração usa dois sintéticos da mesma família, cinco sementes por configuração e uma máquina. Os limites de nós e tempo podem devolver incumbentes sem prova. A revisão parte de um plano inicial por perfil e assume aprovações futuras. O desequilíbrio de créditos fica fora dos objetivos do reparo. O painel de eventos é hipotético, sem probabilidades empíricas. A indisponibilidade ocorre por um período. Horários, vagas, equivalências, correlações entre eventos e eletivas alternativas ficam fora do recorte.
### Reprodução
O pacote da Fase 4 inclui o notebook, os CSVs, o JSON com os planos, os logs do CBC e os certificados. O notebook carrega e verifica as medições entregues. REEXECUTAR_FASE4 repete os cálculos sobre os mesmos planos nominais e grava novas medições separadamente.
### Declaração de uso de inteligência artificial
Utilizei o ChatGPT (OpenAI), incluindo o Codex, para esclarecer dúvidas sobre a formulação e as heurísticas. Na Fase 4, a ferramenta auxiliou na correção de erros, em ajustes no código de replanejamento e na conferência dos resultados dos testes. Também usei a ferramenta para organizar a documentação e apoiar a redação e a revisão de trechos do relatório. Sou responsável por todo o conteúdo do trabalho, inclusive pelas partes feitas com apoio de IA.
## Referências
!ref Bowman, R. A. (2021). Developing Optimal Student Plans of Study. *INFORMS Journal on Applied Analytics*, 51(6), 409–421. [DOI](https://doi.org/10.1287/inte.2021.1083).
!ref Feo, T. A. e Resende, M. G. C. (1995). Greedy Randomized Adaptive Search Procedures. *Journal of Global Optimization*, 6, 109–133. [DOI](https://doi.org/10.1007/BF01096763).
!ref Hu, T. C. (1961). Parallel Sequencing and Assembly Line Problems. *Operations Research*, 9(6), 841–848. [DOI](https://doi.org/10.1287/opre.9.6.841).
!ref Khamechian, M. e Petering, M. E. H. (2022). A mathematical modeling approach to university course planning. *Computers & Industrial Engineering*, 168, 107855. [DOI](https://doi.org/10.1016/j.cie.2021.107855).
!ref Land, A. H. e Doig, A. G. (1960). An Automatic Method of Solving Discrete Programming Problems. *Econometrica*, 28(3), 497–520. [DOI](https://doi.org/10.2307/1910129).
!ref Slim, A., Abdallah, C., Allen, E., Hickman, M. e Slim, A. (2025). An Efficient Linearized Optimization Framework for Designing Balanced and Efficient Degree Plans. *Proceedings of EDM 2025*, 55–65. [DOI](https://doi.org/10.5281/zenodo.15870189).
!ref UFLA. SIG, [Computação, matriz 313](https://sig.ufla.br/modulos/publico/matrizes_curriculares/index.php?cod_matriz_curricular=313&op=abrir) e [Veterinária, matriz 302](https://sig.ufla.br/modulos/publico/matrizes_curriculares/index.php?cod_matriz_curricular=302&op=abrir). Enunciado de GCC118, semestre 2026/2.
!ref UFLA (2023). [Projeto Pedagógico do Curso de Ciência da Computação](https://icet.ufla.br/images/GRADUACAO/Ciencia_Computacao/PPC_Ciencia_da_Computacao-08-11-2023.docx_compressed.pdf). ICET, p. 26.
!ref UFLA (2026). [Cartilha de orientação de EMV0755](https://dmv.ufla.br/images/GUIA_MATRIZ_20222.pdf#page=2). DMV, seção 6.
!ref Vaessens, R. J. M., Aarts, E. H. L. e Lenstra, J. K. (1996). Job Shop Scheduling by Local Search. *INFORMS Journal on Computing*, 8(3), 302–317. [DOI](https://doi.org/10.1287/ijoc.8.3.302).
