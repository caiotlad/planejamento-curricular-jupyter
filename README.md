# Planejamento curricular individual

GCC118 · Programação Matemática · UFLA · 2026/2  
Caio Teixeira Ladeira · Fase 4 (Etapa 5)

O modelo nominal distribui componentes pendentes no menor número de períodos e, nessa duração, minimiza o desequilíbrio de créditos. Quando há uma perturbação, a revisão preserva as aprovações anteriores e minimiza o prazo de conclusão. Nesse prazo, minimiza o número de disciplinas futuras deslocadas.

## Executar e reproduzir

Abra [Planejamento_Curricular.ipynb](Planejamento_Curricular.ipynb) a partir deste diretório. Instale as dependências em um ambiente Python 3.12. No PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab Planejamento_Curricular.ipynb
```

No JupyterLab, selecione o kernel desse ambiente e use **Restart Kernel and Run All Cells**. As saídas da execução também estão armazenadas no notebook.

- **Seções 1 a 9.** `REEXECUTAR = False` carrega os resultados nominais da Fase 3 e verifica os planos, as melhoras locais e as dimensões dos modelos. Mude para `True` para repetir as medições nominais.
- **Seções 10.1 a 10.4.** `REEXECUTAR_FASE4 = False` carrega e verifica a calibração, a avaliação, os certificados e os cenários de incerteza. Com `True`, o notebook refaz os experimentos e as provas auxiliares sobre os planos de referência arquivados em `resultados/`. O orçamento padrão de revisão é de 8 s por chamada do CBC.

Novas medições são salvas em diretórios com data e hora. Tempos e incumbentes de chamadas interrompidas podem variar conforme a máquina e a carga do sistema. Mantenha a estrutura do pacote para executar as verificações. As assinaturas SHA-256 registradas no JSON vinculam as medições aos CSVs curriculares e aos planos nominais de referência.

## Ler os resultados

| Arquivo | Conteúdo |
| --- | --- |
| [Relatório final](relatorio/Relatorio_Final_Fase_4.pdf) | Proposta, dados, formulações, pseudocódigos, experimentos, discussão e referências |
| [Fonte editável](relatorio/Relatorio_Final_Fase_4.md) | Texto e fórmulas do relatório |
| [Proposta](relatorio/Proposta_Fase_0.pdf) | Documento entregue na Fase 0 |
| [Relatório da Fase 3](relatorio/Relatorio_Planejamento_Curricular_Jupyter.pdf) | Registro da entrega anterior |
| [Comparação nominal](resultados/comparacao.csv) | Tempos, objetivos, sementes, status, gaps e dimensões da Fase 3 |
| [Planos nominais](resultados/planos.json) | Atribuições por método, cenário e semente |
| [Qualidade × tempo](resultados/qualidade_tempo.png) | Comparação original com a referência exata do CBC |
| [Calibração](resultados_fase4/calibracao.csv) e [avaliação](resultados_fase4/avaliacao.csv) | Uma linha por execução do GRASP, com configuração, semente, tempo, objetivos e acerto do ótimo |
| [Orçamentos de nós](resultados_fase4/arvore.csv) | Qualidade, tempo, nós e status do Branch and Bound |
| [Diagnóstico SINT_16](resultados_fase4/diagnostico.csv) | Uma linha por início, com configuração, semente, distância do ótimo e acerto |
| [Cenários de incerteza](resultados_fase4/incerteza.csv) | 35 eventos isolados, com prazo, atraso, disciplinas deslocadas e certificação |
| [Sensibilidade](resultados_fase4/sensibilidade.csv) | 20 casos adicionais com intensidade variável da redução de créditos e combinação com reprovação |
| [Base de carga horária do PPC](resultados_fase4/base_ppc.json) | Quatro testes de prazo mínimo com a carga total de Computação como referência para os limiares |
| [Estágio final de Veterinária](resultados_fase4/estagio_veterinaria.json) | Prazo e equilíbrio no teste conservador em que EMV0755 ocorre após os demais componentes |
| [Experimentos detalhados](resultados_fase4/experimentos.json) | Planos, prefixos aprovados, transições em SINT_16, protocolo, ambiente e chamadas do solver |
| [Certificados](resultados_fase4/certificados.json) | Perfis de carga considerados e status das provas auxiliares |

Os diretórios `resultados/logs/` e `resultados_fase4/logs/` contêm os registros do CBC. `TimeLimit` indica interrupção por tempo. Um plano disponível nesse status é um incumbente. `NodeLimit` indica interrupção pelo orçamento de nós da árvore em Python. Cada revisão usa o menor prazo permitido pela capacidade como ponto de partida. Os campos `prazo_certificado` e `mudancas_certificadas` indicam quais objetivos foram provados, e `chamadas` contém os status originais do solver.

## Dados

Os conjuntos `dados/computacao.csv` e `dados/veterinaria.csv` contêm recortes das matrizes públicas, com eletivas predefinidas e históricos experimentais. Um requisito em `pre` exige aprovação antes do período. Um `co` permite aprovação anterior ou matrícula simultânea. O percentual de integralização usa carga horária aprovada, inclusive componentes sem créditos. Os eventos de incerteza foram definidos como hipóteses para avaliar atraso e esforço de replanejamento.

O prazo mede a conclusão dos componentes do recorte. A base experimental de 2.828 horas em Computação soma os componentes selecionados e uma parcela complementar assumida. A seção 10.3 verifica o prazo quando se usa a carga total de 3.201,7 horas publicada no PPC para calcular os limiares, mantendo as disciplinas do recorte.

- [Computação, matriz 313](https://sig.ufla.br/modulos/publico/matrizes_curriculares/index.php?cod_matriz_curricular=313&op=abrir).
- [PPC de Ciência da Computação, 2023](https://icet.ufla.br/images/GRADUACAO/Ciencia_Computacao/PPC_Ciencia_da_Computacao-08-11-2023.docx_compressed.pdf).
- [Veterinária, matriz 302](https://sig.ufla.br/modulos/publico/matrizes_curriculares/index.php?cod_matriz_curricular=302&op=abrir).
- [Cartilha de orientação de EMV0755, 2026](https://dmv.ufla.br/images/GUIA_MATRIZ_20222.pdf#page=2).
- [Ementa de TCC I](https://sig.ufla.br/modulos/publico/matrizes_curriculares/gerar_ementa.php?cod_disciplina=9785) e [ementa de TCC II](https://sig.ufla.br/modulos/publico/matrizes_curriculares/gerar_ementa.php?cod_disciplina=9786).
