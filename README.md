# Planejamento curricular individual — fase 3

GCC118 - Programação Matemática / UFLA / 2026/2.

Aluno: Caio Teixeira Ladeira.

O problema é distribuir os componentes pendentes no menor número de períodos e, com essa duração, equilibrar os créditos.

A entrega da fase 3 compara construção gulosa, busca local, GRASP e Branch and Bound limitado com a referência exata PuLP/CBC. A proposta da fase 0, a caracterização dos dados e a formulação das fases anteriores acompanham a entrega.

## Abrir e executar

O código e os resultados estão em [Planejamento_Curricular.ipynb](Planejamento_Curricular.ipynb).

Com Python 3.12, dentro desta pasta:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab Planejamento_Curricular.ipynb
```

Selecione o kernel do ambiente onde instalou as dependências e use **Restart Kernel and Run All Cells**.

Na seção **1. Parâmetros**:

- `REEXECUTAR = False` carrega as medições entregues; se não houver medições, executa os cenários.
- `REEXECUTAR = True` faz novas medições em uma pasta `resultados_novos_...`, preservando o conjunto entregue.
- `SEGUNDOS = 20` limita cada chamada ao CBC. Um cenário pode ter duas chamadas.
- `SEMENTES_GRASP = (1, 2, 3, 4, 5)`, `INICIOS_GRASP = 8` e `TAMANHO_LRC = 3` definem o protocolo do GRASP.
- `LIMITE_NOS = 50_000` define o orçamento de Branch and Bound por cenário.

Mesmo carregando os resultados, executar todas as células roda os testes pequenos, confere os planos e dimensões e apresenta tabelas e gráfico. O notebook entregue também conserva as saídas de sua execução completa.

## Arquivos importantes

| Caminho | Conteúdo |
| --- | --- |
| [Planejamento_Curricular.ipynb](Planejamento_Curricular.ipynb) | Código e análise em um único notebook |
| [Proposta da fase 0](relatorio/Proposta_Fase_0.pdf) | Proposta originalmente preparada |
| [Relatório em PDF](relatorio/Relatorio_Planejamento_Curricular_Jupyter.pdf) | Dados, formulação, métodos, testes e comparação da fase 3 |
| [Fonte do relatório](relatorio/Relatorio_Planejamento_Curricular_Jupyter.md) | Texto editável |
| `dados/computacao.csv` e `dados/veterinaria.csv` | Componentes e requisitos curriculares |
| [comparacao.csv](resultados/comparacao.csv) | Tempos, objetivos, sementes, status, nós, gaps e dimensões |
| [planos.json](resultados/planos.json) | Planos por cenário e semente, protocolo e verificações |
| [qualidade_tempo.png](resultados/qualidade_tempo.png) | Figura 1; também incorporada no notebook e no PDF |
| `resultados/logs/` | Registros do CBC com caminhos temporários abreviados |

## Dados e hipóteses

Computação usa a matriz 2023/1, com 47 componentes selecionados. O perfil base aprovou GAC124, GAC108 e GCC218: restam 44 componentes e 156 créditos. Veterinária usa a matriz 2022/2: 63 componentes e 282 créditos pendentes. Históricos, seleção de eletivas e limites de créditos são experimentais.

Os CSV têm código, nome, créditos, carga em unidades de 10 minutos, módulo sugerido, pré-requisitos (`pre`), correquisitos (`co`) e percentual mínimo. Pré-requisitos fortes e mínimos foram reunidos em `pre`, pois o estudo assume aprovação das disciplinas ao final do período. Um correquisito admite aprovação anterior ou matrícula simultânea; relações recíprocas impõem simultaneidade.

Em Computação, Ética exige 60% e os TCCs exigem 65% da carga total aprovada antes do período. O denominador fixo é 16.968 unidades (2.828 horas-relógio), incluindo 108 horas complementares. O histórico assume zero horas complementares aprovadas. Cada TCC tem zero créditos, mas 850 unidades de carga. Componentes do próprio período não liberam o percentual.

Oferta, horários, vagas, equivalências e reprovações futuras não são modelados.

## Métodos e comparação

- **Construtiva gulosa**. Preenche cada período por prioridade de liberação de pré-requisitos.
- **Busca local**. Aplica realocações e trocas viáveis ao plano guloso. O tempo inclui a construção.
- **GRASP**. Faz um início determinístico e sete inícios guloso-aleatorizados por semente. A busca local refina cada plano viável. O tempo inclui todos os inícios.
- **Branch and Bound limitado**. Parte da busca local e expande alocações parciais com podas. O tempo inclui construção, busca local e árvore.
- **CBC**. Resolve o modelo em duas etapas e registra os status, dimensões e limites.

Há nove cenários. As cinco execuções do GRASP por cenário estão no CSV e no JSON. A comparação do relatório usa a mediana e a faixa de B nas execuções viáveis, com T comum aos métodos. A figura exibe cada semente.

Em Branch and Bound, `Optimal` significa que a árvore certificou os dois objetivos. `NodeLimit` indica que a busca atingiu o orçamento e retornou o melhor plano disponível. O CBC conserva o status de cada chamada, inclusive `TimeLimit`. O Apêndice A do relatório descreve os certificados de equilíbrio obtidos separadamente.

Os tempos são observações do protocolo e variam entre execuções. O relatório se refere aos arquivos salvos em `resultados/`.

## Fontes

- [Computação - SIG 313](https://sig.ufla.br/modulos/publico/matrizes_curriculares/index.php?cod_matriz_curricular=313&op=abrir).
- [Veterinária - SIG 302](https://sig.ufla.br/modulos/publico/matrizes_curriculares/index.php?cod_matriz_curricular=302&op=abrir).
- [TCC I - ementa 9785](https://sig.ufla.br/modulos/publico/matrizes_curriculares/gerar_ementa.php?cod_disciplina=9785) e [TCC II - ementa 9786](https://sig.ufla.br/modulos/publico/matrizes_curriculares/gerar_ementa.php?cod_disciplina=9786).
- Enunciado GCC118, semestre 2026/2, fornecido na disciplina.
