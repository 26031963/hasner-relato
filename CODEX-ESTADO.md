# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 09:59** · publicado em **20/12/2026 09:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 09:59 · sessao f4bff7ca4865 · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suite, seguido do opus verificador | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:17

**Verde de sintaxe.** Certificação comportamental [nao verificado]. [nao verificado]

## 1. Decisões implementadas

| Decisão | Implementação |
|---|---|
| D1 | Consulta única das rejeitadas por colaborador, maior fim por data inicial e derivação canônica quando o fim é nulo. `app/ponto/management/commands/marcar_abandono_provisorio.py:17-26` |
| D1 | Consulta K6 para todas as competências do intervalo, com cache por empresa, mês e ano. Qualquer entrega impede a chamada à porta e incrementa o contador. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-131` |
| D2 | Empresas travadas em ordem crescente, seguida da trava coletiva dos colaboradores e releitura pelo mesmo queryset de elegibilidade. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-98` |
| D3 | Empresa relida fora do conjunto travado adia o candidato e imprime a mensagem de cadastro alterado. `app/ponto/management/commands/marcar_abandono_provisorio.py:100-105` |
| D4 | Preservados o intervalo candidato, a porta canônica, os contadores existentes e o rollback do dry-run. `app/ponto/management/commands/marcar_abandono_provisorio.py:116-159` |

**D5 — conferência da porta.** A leitura de `garantir_ausencia` identifica `_reabrir` como caminho de alteração da ausência existente. Os retornos por sobreposição devolvem a linha existente sem salvá-la. A transição da rejeitada persiste também o `data_fim` derivado, justificando expressamente T1b. `app/ponto/services/ausencia.py:576`, `:589-599`, `:754-763`, `:1165-1175`.

## 2. Testes entregues [nao verificado]

Resultados esperados por inspeção estática. Execução [nao verificado].

| Teste | Resposta exigida | Local | [nao verificado]
|---|---|---|
| T1 | Rejeitada, trilha e acervo intactos. Quatro dias ignorados e zero criações. | `app/ponto/tests/test_abandono_nucleo.py:298` |
| T1b | Mesma proteção com `data_fim=None` e `dias_corridos=2`. | `app/ponto/tests/test_abandono_nucleo.py:304` |
| T1c, adicional | Protege o maior fim entre duas rejeitadas do mesmo dia. | `app/ponto/tests/test_abandono_nucleo.py:313` |
| T2 | Reabre a linha original e cria somente as faltas de 22 e 23/10. | `app/ponto/tests/test_abandono_nucleo.py:321` |
| T3 | Transferência para empresa fora das travas, zero faltas e mensagem de adiamento. | `app/ponto/tests/test_abandono_nucleo.py:369` |
| T4 entregue | Empresa nova já travada, zero faltas e oito dias ignorados. | `app/ponto/tests/test_abandono_nucleo.py:408` |
| T4 aberta | Ambos os candidatos recebem as quatro faltas esperadas. | `app/ponto/tests/test_abandono_nucleo.py:413` |
| T5 | Desligamento entre seleção e trava impede a escrita. | `app/ponto/tests/test_abandono_nucleo.py:418` |
| T6 | Corte 3, janeiro de 2027 entregue. Somente 03, 04 e 05/01 recebem faltas. | `app/ponto/tests/test_abandono_nucleo.py:430` |
| T7 | Comparação da linha inteira do contador. | `app/ponto/tests/test_abandono_nucleo.py:127`, `:158`, `:171`, `:202`, `:237` |

A simulação de mudança cadastral chama a trava original e grava pela porta `salvar_inteiro`, com instância recém-lida e `ato_da_fixture`. `app/ponto/tests/test_abandono_nucleo.py:342-366`.

## 3. RED-CERTO — motivo esperado na BASE

- **T1.** A competência 10 permite a reabertura que alcança a competência 11 entregue. Falha esperada na igualdade das linhas e na ausência de chamadas à porta. `app/ponto/tests/test_abandono_nucleo.py:290-292`.
- **T1b.** O salvamento da reabertura deriva e persiste o fim em 21/10. Falha esperada na igualdade das linhas. `app/ponto/services/ausencia.py:1175`, `app/ponto/models.py:917-922`, `app/ponto/tests/test_abandono_nucleo.py:290`.
- **T3.** A instância antiga autoriza faltas pela empresa anterior. Falha esperada na inexistência de ausências. `app/ponto/tests/test_abandono_nucleo.py:379`.

T1c, T4 entregue e T5 também têm RED comportamental esperado. T2, T4 aberta e T6 são controles das respostas que precisam ser preservadas. `app/ponto/tests/test_abandono_nucleo.py:313`, `:321`, `:408`, `:413`, `:418`, `:430`.

RED executado [nao verificado].

## 4. Mutantes para o Code

Cada mutante abaixo deve ser aplicado individualmente. Morte efetiva [nao verificado]. [nao verificado]

| Mutante | Antes → depois | Asserção esperada que o mata |
|---|---|---|
| M1 — olhar somente o dia | `fim = fins_rejeitadas.get(dia, dia)` → `fim = dia` | T1, igualdade das linhas. `app/ponto/tests/test_abandono_nucleo.py:290` |
| M2 — ignorar dias corridos | `fim = data_fim or derivar_data_fim(...) or data` → `fim = data_fim or data` | T1b, igualdade das linhas. `app/ponto/tests/test_abandono_nucleo.py:290` |
| M3 — primeira competência | `competencias_do_fato(colab, dia, fim)` → `competencias_do_fato(colab, dia, fim)[:1]` | T1, igualdade das linhas. `app/ponto/tests/test_abandono_nucleo.py:290` |
| M4 — ausência de releitura | `colab = relidos.get(anterior.pk)` → `colab = anterior` | T3, zero ausências. `app/ponto/tests/test_abandono_nucleo.py:379` |
| M5 — releitura sem elegibilidade | `ativos.filter(pk__in=colab_ids)` → `Colaborador.objects.filter(pk__in=colab_ids)` | T5, zero ausências. `app/ponto/tests/test_abandono_nucleo.py:426` |
| M6 — seguir com empresa não travada | Remover o bloco `if colab.empresa_id not in empresas_travadas:` incluindo seu `continue`. | T3, mensagem obrigatória e contador zero. `app/ponto/tests/test_abandono_nucleo.py:380-382` |
| M7 — inverter travas | Mover `PerguntaDisputa.trava_na_ordem(colab_ids)` para antes do laço de empresas. | Precedência das travas. `app/ponto/tests/test_abandono_nucleo.py:235-236` |
| M8 — perder maior fim | `.order_by()` → `.order_by('pk')` e `fins[data] = max(fins.get(data, data), fim)` → `fins[data] = fim` | T1c, preservação das rejeitadas. `app/ponto/tests/test_abandono_nucleo.py:290`, `:313` |
| M9 — consulta por dia | Mover `fins_rejeitadas = _fins_das_faltas_rejeitadas(colab)` para dentro do laço de datas. | Cardinalidade exata de uma consulta. `app/ponto/tests/test_abandono_nucleo.py:293` |
| M10 — trava individual | `PerguntaDisputa.trava_na_ordem(colab_ids)` → chamar a porta individualmente para cada PK. | Primeira chamada contém o lote completo. `app/ponto/tests/test_abandono_nucleo.py:233` |
| M11 — contador incorreto | Na impressão, `{ignorados_entregue}` → `{ignorados_entregue * 10}` | T7, linha inteira. `app/ponto/tests/test_abandono_nucleo.py:127` |
| M12 — impedir reabertura aberta | `if any(entregues[chave] for chave in chaves):` → acrescentar `or len(chaves) > 1`. | T2, status reaberto. `app/ponto/tests/test_abandono_nucleo.py:327` |
| M13 — adiar toda transferência | Acrescentar `or colab.empresa_id != anterior.empresa_id` à condição de D3. | T4 aberta, datas esperadas. `app/ponto/tests/test_abandono_nucleo.py:404` |
| M14 — ano fixo | `(colab.empresa_id, mes, ano)` → `(colab.empresa_id, mes, 2026)` | T6, igualdade das datas. `app/ponto/tests/test_abandono_nucleo.py:441` |
| M15 — corte fixo | Inserir `colab.empresa.dia_inicio_competencia = 21` antes da derivação das competências. | T6, igualdade das datas. `app/ponto/tests/test_abandono_nucleo.py:441` |

## 5. LEI-AKITA

- Origem: `app/ponto/management/commands/marcar_abandono_provisorio.py:120`.
- Testemunhas: `app/folha/export.py:668` e `app/ponto/services/fechamento.py:1962`.
- Escritor canônico da ausência: `app/ponto/services/ausencia.py:754`.
- Autoridades de trava: `app/folha/export.py:599` e `app/chamados/models.py:3239`.
- Juízes novos: zero. `app/ponto/management/commands/marcar_abandono_provisorio.py:24`, `:121-131`.
- Padrão: o mesmo da volta 1, conforme o brief.

## 6. Prova e pendências

`PYTHONDONTWRITEBYTECODE=1 python3 -m py_compile` executado nos dois arquivos autorizados. **RC 0**, com cache temporário removido e nenhuma saída na busca por bytecode nos diretórios dos arquivos.

- [marcar_abandono_provisorio.py](ponto/management/commands/marcar_abandono_provisorio.py)
- [test_abandono_nucleo.py](ponto/tests/test_abandono_nucleo.py)

Suite, RED na BASE, morte dos mutantes, confirmação independente do hash e impacto em produção [nao verificado]. [nao verificado]

A certificação permanece com o Code e o opus verificador.

## 20/12 09:57 · sessao 1d99933b1c5d · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir as divergencias remanescentes do desenho e reconferir | onde: bin/simular_folha.sh:68

## 1. Reconferência das divergências

| Item | Veredito | Conferência |
|---|---|---|
| E1 suite | Verde | Sim. O temporário independente de `_RCF` preserva o repasse de sinais e permite publicar o bruto depois da devolução da vez. `bin/suite.sh:210-223,959-998` |
| E1 sombra | **Vermelho** | A herança está incompleta e a unidade por ocupação pode esconder tentativas distintas. `bin/sombra.sh:606-615`, `bin/simular_folha.sh:67-70` |
| E3 | **Vermelho** | A fotografia identifica mudança do arquivo, mas ainda permite atribuí-la à tentativa errada. `bin/registro_job.py:429-445,512-518` |
| E5 | Verde | Frase corrigida. Todos os avisos, inclusive os do próprio Bash quando o módulo falta, usam o canal seguro ou `/dev/null`. `bin/suite_impacto_host.sh:27-33`, `bin/volta_intermediaria.sh:31-57` |
| E6 | **Vermelho** | Ainda falta distinguir executor que não nasceu de executor que devolveu legitimamente 126 ou 127. `bin/registro_job.py:417-427,487,512-518` |
| E7 | **Vermelho** | A representação perde a descrição da árvore já medida e deixa indefinido o momento da declaração imutável. `bin/suite.sh:180-195,307-318,668-689,935-944` |
| E8 | Verde no desenho | As três fixtures restauradas ficam sem escritor adjacente. Execução futura [nao verificado]. `bin/tests/test_suite_impacto_host_mundo.sh:106-113,223-229`, `bin/tests/test_suite_impacto.py:114-119`, `bin/tests/test_volta_intermediaria_rc.sh:10-40` |
| `executa` | Verde no princípio | A exceção explícita resolve a incompatibilidade apontada por x_5. O orçamento anterior ao comando inclui reserva, publicação de `rodando` e recuperação. `x_3_contrato_atual.md:8-9`, `bin/registro_job.py:429-518` |
| Comando | **Vermelho** | Selecionar todo argumento iniciado por `--` pode gravar um valor posicional secreto. `executa` admite comandos arbitrários. `bin/registro_job.py:710-714` |

### E6 — frase corrigida

Bruto da pista vem do recibo identificado, inclusive quando uma decisão posterior de transporte ou certificação impede o verde. Bruto desconhecido permanece nulo. A recusa de montagem anterior ao Ruff também deixa bruto nulo, pois o `ruff_rc=71` é atribuído pela porta. A exigência de decisão pela CLI e API está resolvida no texto. (`bin/suite.sh:787-815,833-853`, `bin/volta_intermediaria.sh:75-94`, `bin/registro_job.py:335-351,407-414,725-732`).

### E7 — frase corrigida

A árvore conserva também a descrição de `ARVORE_RUN`, que distingue cópia suja, ausência de Git, subpasta e falha de medição. A reconferência na vez ocorre somente quando há `DIR`. Falta definir como conservar a declaração imutável quando a suite abre seu ID antes da volta e da escolha da rota. (`bin/suite.sh:62-71,180-208,307-318,679-698`, `app/docs/CORTES.md:756`).

A regra de obra está resolvida no texto. O caminho seletivo recebe o ambiente herdado por `vizinhos_da_volta.py` e `suite_impacto.py`. (`bin/vizinhos_da_volta.py:27-33`, `bin/suite_impacto.py:298-306`).

Para o comando, conservar somente nomes de opções identificados como tais pela porta. Em comando opaco, um argumento como `--SEGREDO` pode ser simplesmente um valor entregue ao programa. (`bin/registro_job.py:423,710-714`).

## 2. E1 sombra — universo e titulares

A equivalência cabe para etapas internas de uma mesma operação. A regra geral por ocupação **não cabe integralmente no contrato literal**.

Uma foto chama `sombra.sh --conferir` e `--cobre-competencia`, cada qual com RC próprio. Além disso, `--com-a-sombra` admite qualquer comando, inclusive duas sondas `sombra.sh --rodar` distintas sob a mesma trava. A exceção de `suite --na-vez` trata expressamente da mesma execução. A ocupação da trava, isoladamente, é insuficiente para estabelecer essa identidade. (`bin/simular_folha.sh:67-77`, `bin/sombra.sh:606-615,637-647`, `x_3_contrato_atual.md:7-9,25`).

Há ainda duas divergências operacionais.

- `simular_folha par` e `diff_janela_he_total.sh` também podem ser chamados com trava herdada pelo comando admitido em `--com-a-sombra`. A regra de herança precisa alcançá-los. (`bin/sombra.sh:606-615`, `bin/sombra_trava.sh:21-22`).
- Fechar FD 8 no titular garante o fechamento daquele descritor. Descendentes podem conservar o descritor herdado. O fechamento do registro precisa respeitar a devolução efetiva, sem alterar a posse da trava existente. (`bin/sombra_trava.sh:4-7,26-38`).

**Titulares encontrados na cópia**

| Titular | Aquisição |
|---|---|
| `sombra.sh` | `bin/sombra.sh:592,605,610,641` |
| `simular_folha.sh` | `bin/simular_folha.sh:67,96` |
| `diff_janela_he_total.sh` | `bin/diff_janela_he_total.sh:18` |

Existem também aquisições breves para sondagem em `bin/handoff_sessao.sh:263-275` e `bin/disjuntor.py:435-454`. As fixtures adquirem travas descartáveis em `bin/tests/test_disjuntor.sh:244,251,307,646` e `bin/tests/test_b3_solta_sozinho.sh:817-818`.

Nenhum selo pétreo encontrado nomeia os dois scripts. A referência a `simular_folha.sh` está em `bin/tests/test_crons_na_documentacao.sh:18-23`, fora da lista de `bin/codex_pergunta.sh:345-358`.

## 3. E3 — identidade do recibo

A foto distingue reescrita byte a byte idêntica quando muda o inode, mtime ou ctime. Em reescrita no mesmo inode, depende da mudança observável dos timestamps. A casa já utiliza essa comparação, acrescentando `st_dev`. Garantia absoluta da resolução do sistema de arquivos [nao verificado]. (`bin/colher_rc.py:54-63`, `bin/codex_pergunta.sh:868-879`).

| Rotina | Efeito encontrado |
|---|---|
| Compressão | Seleciona `.log`. `bin/retencao_disco.py:385-407` |
| Colheita | Confere o recibo e publica PROXIMO e RELATO. `bin/colher_rc.py:94-111,155-168` |
| ACORDA | Lê o recibo e registra sua própria trilha. `bin/acorda.py:82-114` |
| Rito dos avais | Documenta movimentação do `r.rc` para `vN/`, preservando mtime. Efeito sobre ctime [nao verificado]. `bin/rc_sem_colher.py:115-125` |

O rito dos avais está fora da varredura atual de pastas de obras. Corrigir a expressão de x_1 para `logs/<OBRA>/`, conforme x_3. (`bin/registro_job.py:541-549`, `x_3_contrato_atual.md:10`).

**Contraexemplo decisivo.** A tentativa A fotografa um recibo velho. Uma tentativa B, cuja reserva falhou, executa diretamente e reescreve o mesmo recibo. A termina sem escrevê-lo e fotografa a versão produzida por B. Pela regra de x_1, existe exatamente um registro terminado com a foto atual. O recibo de B seria falsamente COBERTO. (`bin/registro_job.py:429-445,512-518`, `app/docs/MODO-CHAT-CODEX.md:24-30`).

Mudança da foto precisa estar acompanhada de vínculo comprovado ao produtor. Sem essa prova, permanece INDETERMINADO. A etapa preparada previamente também requer vínculo pelo insumo declarado, pois a regra atual ainda depende de sobreposição temporal. A busca do vínculo deve alcançar registros anteriores à janela que tenham produzido recibos dentro dela. (`bin/registro_job.py:536-552,636,655`).

## 4. E8 — retorno dos três selos

Pela inversão dos hunks de x_6, as fixtures restauradas deixam de copiar o módulo. Assim, nenhuma delas escreveria JSON do registro.

| Selo | Local da porta | Destino hipotético com o módulo adjacente e a raiz padrão de x_1 |
|---|---|---|
| MUNDO | `$T/porta/` e `$T/git-montagem/` | `$T/logs/registro_jobs` |
| Impacto | `self.root/porta/bin/` | `self.root/porta/logs/registro_jobs` |
| Volta RC | `$T/<caso>/bin/` | `$T/<caso>/logs/registro_jobs` |

(`bin/tests/test_suite_impacto_host_mundo.sh:106-113,223-229`, `bin/tests/test_suite_impacto.py:74-119`, `bin/tests/test_volta_intermediaria_rc.sh:10-40`, `bin/registro_job.py:59-68`).

O retorno é compatível com as portas registrando, desde que os avisos de escritor ausente respeitem E5. Há provas que exigem diagnóstico exato e seriam afetadas por esses avisos. (`bin/tests/test_volta_intermediaria_rc.sh:83-90`, `bin/tests/test_suite_impacto.py:1025-1037`).

Igualdade byte a byte com o blob da main e execução dos três selos [nao verificado]. A cópia fornecida não contém o repositório Git.

## 5. REDs ainda furados

| RED | Regra quebrada que poderia passar | Asserção que falta |
|---|---|---|
| E1 suite | Publicação prematura em `_RCF` ou demora no repasse de sinais. | Bruto separado, prontidão de `_RCF` e repasse de TERM, INT e HUP enquanto o executor existe. `bin/suite.sh:959-990` |
| E1 sombra | `par` ou diff abre registro sob trava herdada. | Executá-los também dentro de um titular anterior e observar a devolução efetiva. `bin/sombra.sh:610-615`, `bin/simular_folha.sh:96-101` |
| E3 | Foto de relance descoberto atribuída à tentativa registrada. | Relance concorrente sem registro, reescrita idêntica e tentativa ainda aberta declarando o caminho. `bin/registro_job.py:429-445,512-518` |
| E4 | Perda com rastro desaparece do censo. | Cobrar também a classificação do rastro independente e a declaração de quantidade desconhecida quando não há rastro. `bin/registro_job.py:525-622` |
| E5 | Escritor permanentemente desativado. | Exercitar a porta verdadeira com escritor disponível e indisponível, incluindo FD fechado. `bin/tests/test_registro_job.sh:240-246` |
| E6 | Falha de `execvpe` registrada como bruto 127. | Comparar comando inexistente com comando que efetivamente devolve 127. `bin/registro_job.py:417-427,512-518` |
| E7 | Obra correta apenas na volta inteira, árvore incorreta ou segredo em argumento iniciado por `--`. | Exercitar também a volta seletiva, conferir SHA efetivamente medido, descrição e argumento secreto posicional. `bin/suite.sh:307-318,180-195`, `bin/registro_job.py:710-714` |
| E8 | Ambas as variantes omitem o registro e apresentam decisões iguais. | Exigir execução da porta nas duas variantes e JSON terminado com o RC observado na variante com escritor. `bin/tests/test_suite_impacto_host_mundo.sh:139-159`, `bin/tests/test_registro_job.sh:606-615` |

**Decisão:** o construtor ainda precisa receber as correções de E1 sombra, E3, E6, E7 e comando. Elas alteram o comportamento a construir. (`app/docs/CORTES.md:756`, `bin/sombra.sh:606-615`, `bin/registro_job.py:417-445`, `bin/suite.sh:180-195`).

Conferência exclusivamente por leitura. Uma janela do subagente excedeu a dieta, com 152 linhas em `bin/tests/test_suite_impacto_host_mundo.sh:552-703`. Nenhum teste foi executado. Efeito em produção [nao verificado].

## 20/12 09:56 · sessao fa3b65b61fd9 · ATA-X-TURNO-PAUSA · leitura · origem=Code

RESUMO: achado 54 | proximo: integrar o acusador como fatia da DIA, depois da entrada única, e repetir a sonda e o DIFF | onde: app/ponto/motor_calculo_v2.py:3013

## 1. Onde o motor deve acusar

A publicação específica `l084_pausa` está faltando no motor. O ponto de integração é `MotorBase.calcular_mes`, imediatamente antes da publicação de `resultado.dias_cadastro_x_realidade`. (`app/ponto/motor_calculo_v2.py:2979-3013`)

Nesse ponto já existem as duas alimentações necessárias.

| Alimentação | Autoridade atual |
|---|---|
| Turnos reconhecidos pelo juiz | `self._turnos_juiz_calc` — `app/ponto/motor_calculo_v2.py:2656` |
| Par real da pausa | `intervalos_do_turno(turno)` — `app/ponto/turnos.py:485-529` |
| Dia do turno | `turno.data_turno` — `app/ponto/motor_calculo_v2.py:2599-2609` |
| Dono dos marcos | `_md_o73`, escolhido entre vínculo e template — `app/ponto/motor_calculo_v2.py:2979-2983` |
| Pausas cadastradas | `EscalaColaborador.pausas_do_dia` e `TipoEscala.pausas_do_dia` — `app/escala/models.py:1313-1355`, `:290-317` |
| Marcos em instantes absolutos | `cadeia_do_dia` — `app/escala/utils.py:354-364` |
| Predicado das duas distâncias | `_cadastro_nao_descreve` — `app/ponto/motor_calculo_v2.py:2184-2202` |

### Escritores atuais

| Escritor | Formato publicado | [nao verificado]
|---|---|
| `_janela_do_dia` | `dia`, `causa=l084_do_dia`, entrada e saída reais e cadastradas, deltas. `app/ponto/motor_calculo_v2.py:1803-1813` |
| `_acusa_cadastro_x_realidade` | `dia`, `causa`, `real`, `cadastrado`, `minutos_fora`. `app/ponto/motor_calculo_v2.py:1839-1857` |
| `aplicar_tolerancia` | `dia`, pontas reais e cadastradas, deltas, sem causa explícita. `app/ponto/motor_calculo_v2.py:2241-2258` |

A coleção nasce vazia em cada cálculo e é entregue ao resultado pelo motor. (`app/ponto/motor_calculo_v2.py:2534-2536`, `:3013`)

O formato aproveitável de x_3 é:

```python
{
    'dia': data_turno,
    'causa': 'l084_pausa',
    'pausa_real': [ida_iso, volta_iso],
    'pausa_cadastrada': [ida_cadastrada_iso, volta_cadastrada_iso],
    'delta_ida_min': ...,
    'delta_volta_min': ...,
}
```

Referência do formato — `x_3_raia.patch`, trecho de `app/ponto/motor_calculo_v2.py:1685`.

**Deduplicação.** Uma ocorrência de `l084_pausa` por colaborador-dia, com reinicialização junto da coleção mensal. Preservar as outras causas existentes. A composição de resultados concatena listas de fatias, portanto o dedupe por instância de x_3 precisa também da prova de ausência de duplicação entre fatias e do recorte ao dia da competência. (`app/ponto/motor_calculo_v2.py:2534-2536`, `app/ponto/services/fechamento.py:120-124`, `:393-430`)

## 2. Raia x_3, trecho a trecho

As referências da raia abaixo correspondem aos hunks do patch fornecido.

| Trecho de x_3 | Destino na cópia atual |
|---|---|
| `motor_calculo_v2.py:1685` — `_acusar_pausa_l084` | **Serve.** Predicado existente, causa explícita, deltas assinados e publicação na coleção do motor. `app/ponto/motor_calculo_v2.py:2184-2202`, `:3013` |
| Mesmo trecho — `_acusar_pausas_dos_turnos` | **Adaptar.** Usar todas as pausas do dia, a cadeia absoluta existente e o dia da fatia. A aritmética particular de meia-noite da raia perdeu a necessidade. `app/escala/models.py:1313-1355`, `app/escala/utils.py:331-364`, `app/ponto/services/fechamento.py:393-430` |
| `motor_calculo_v2.py:2362` — reset do dedupe | **Serve**, junto do reset atual em `app/ponto/motor_calculo_v2.py:2536`. |
| `motor_calculo_v2.py:2796` — chamada antes da publicação | **Serve conceitualmente.** Ponto atual `app/ponto/motor_calculo_v2.py:3010-3013`. |
| `motor_calculo_v2.py:879` e `turnos.py:1512` — alimentação por papel da ata | **Pertence à DIA.** O pareador financeiro já recebe papel por outro caminho, assim como `turnos_do_colab`. `_turnos_do_juiz` ainda tem a entrada distinta. `app/ponto/motor_calculo_v2.py:528-554`, `:970-985`, `app/ponto/turnos.py:1526-1544`, `:1905` |
| `escala/utils.py:1835` — `_orfa_civil` | **Fora.** A árvore atual possui tratamento por identidade da batida e das sobras. `app/escala/utils.py:2156-2160`, `:2195-2197` |
| `escala/utils.py:2063` — METADE PAUSA | **Fora.** Reacende lâmpadas, remove órfãs e redefine ocupação após o casador. Contraria x_2. `app/escala/utils.py:515-521`, `:594-605`, `:669-688` |
| `cxr_na_lista.py:26` — campos e serialização | **Serve.** A allowlist atual perde os quatro campos da pausa. `app/ponto/services/cxr_na_lista.py:29-44` |
| `cadastro_realidade.py:394` — texto da pausa | **Serve.** O formatador atual cairia no texto de entrada e saída com campos ausentes. `app/escala/services/cadastro_realidade.py:447-466` |
| `diff_janela_he.py:67` — contador | **Serve.** A pausa acusada não deve aumentar o contador rotulado como retirada da janela. `app/ponto/management/commands/diff_janela_he.py:58-71`, `:130-134` |
| `test_medida_turno_do_par.py:254` — atualização de linhas | **Obsoleto.** A catraca atual trabalha com contagens por função e critério. `app/core/tests/test_medida_turno_do_par.py:250-257`, `:535-550` |
| `test_ata_x_turno_pausa.py:1` | Aproveitar premissas do juiz e controle de igualdade financeira. Descartar expectativas de reacendimento da ata, retirada das órfãs e ocupação forçada. `app/docs/CORTES.md:672` |
| `test_ata_pausa_l084_cxr.py:1` | Aproveitar testes do acusador, duas pausas, dedupe, transporte dos campos e integração pelo espelho. Adaptar a fixture à árvore atual. `app/ponto/tests/test_cxr_tela_le_o_motor.py:84`, `:172` |
| `test_juiz_do_par_uma_entrada.py:1` | Aproveitar o caso como prova de entrada única na DIA. `app/docs/CORTES.md:526`, `:842-849` |

**A guarda decidida em x_2 já está implementada.** A exceção exige simultaneamente distância do próprio marco ≤90 minutos e distância da dona do marco vizinho >15 minutos. A autoridade da ocupação continua `_match_marcos`. (`app/escala/utils.py:515-521`, `:594-605`, `:669-688`, `app/core/juizes.py:222`)

## 3. Leitores e consequências da causa nova

| Leitor | Resposta à causa nova |
|---|---|
| `cxr_na_lista.medir` | Aceita a causa arbitrária. Precisa transportar `pausa_real`, `pausa_cadastrada` e os dois deltas. Deduplica registros idênticos. `app/ponto/services/cxr_na_lista.py:29-44`, `:79-110` |
| `cadastro_realidade` | C12 recebe o item. Precisa do formatador da pausa para mostrar real, cadastrado e distâncias. `app/escala/services/cadastro_realidade.py:447-466` |
| `e6_oraculo` | Lê pertinência por dia, independentemente da causa. Pode mudar o dono residual de ESTRUTURA para CADASTRO. Preserva a precedência dos demais ramos. `app/ponto/management/commands/e6_oraculo.py:98-110`, `:162-195` |
| Espelho e janela de HE | As pendências exigem causa contendo `janela de HE`. O contador acima do teto exige a causa de chegada fora da janela. `l084_pausa` fica fora desses filtros. `app/ponto/janela_he.py:356-367`, `app/ponto/services/espelho.py:762-764`, `:1320-1322` |
| Export e retenção | Leem protestos, veredito, lâmpadas e exceção de furo exclusivamente de intervalo. `app/folha/export.py:1325-1353`, `:1422-1429`, `:1482-1488` |
| Porta do export | Consome pendências próprias de HE. `app/folha/porta_export.py:181-229` |
| Tela e PDF CxR | Imprimem o detalhe do C12. A ação apresentada depende do dono. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:891-905`, `:1435-1444` |
| Sinais Django | Receivers vinculados aos eventos de batida, ausência e justificativa. `app/ponto/signals.py:97-114`, `:167-204`. Disparo por acréscimo da acusação [nao verificado]. |
| Sinal C13 | Possui snapshot e regra próprios de par relâmpago. `app/ponto/services/par_relampago_na_lista.py:302-378` |
| Vigia da pausa | Lê a mesma decisão `nao_retem_pela_pausa`. `app/folha/services/vigia_pausa.py:48-74` |
| Vigia do fio | Um dia novo em CADASTRO pode mudar o diagnóstico para o balde `fio_do_admin`. `app/escala/services/cadastro_realidade.py:1365-1387`, `app/chamados/services/vigia_fio.py:185-216`, `:252-279` |
| Pauta dos discordantes | Dia já discordante, ativo e sem fio pode ingressar na Pauta DP pela mudança de dono. `app/ponto/services/pautas_dos_discordantes.py:46-98`, `:147-165`, `:201-213` |

### Achado lateral importante — razão da órfã

A grade consulta a CxR lavrada. A presença do dia pode alterar a razão de uma sobra externa de `PERIODO_ADICIONAL` para `PERIODO_FORA_ESCALA_CADASTRO`. (`app/escala/utils.py:1028-1058`, `app/escala/orfa_classe.py:91-119`)

Essa razão alcança texto da ata, espelho, calendário e PDF. (`app/ponto/services/cartorio.py:807-810`, `app/ponto/services/espelho.py:775-782`, `app/colaboradores/services/calendario.py:746`, `app/relatorios/pdf_espelho.py:594`)

O supra-juiz usa a razão como detalhe do código de órfã. A razão que interfere na identificação de ponta faltante, `SAIDA_SEM_ENTRADA`, pertence a outro ramo. A emissão de perguntas segue os protestos e marcos do cartório. (`app/ponto/supra_juiz.py:565-586`, `app/escala/orfa_classe.py:48-55`, `app/ponto/services/cartorio.py:1739-1750`, `:2141-2177`)

Incidência efetiva dessa mudança de texto e das pautas na população de x_1 [nao verificado].

### Contadores

- `l084_sem_causa` é o balde das causas vazias. Acrescentar `l084_pausa` aumenta a contagem da nova causa, preservando a conta das entradas antigas. (`app/ponto/services/cxr_na_lista.py:119-129`)
- `diff_janela_he` conta toda a lista como dias retirados da janela. A exclusão da nova causa proposta em x_3 serve. (`app/ponto/management/commands/diff_janela_he.py:70`, `:130-134`)
- **Outro leitor esquecido por x_3.** `diff_reclassificar_partido` também conta toda a lista e a rotula como dias que deixaram de gerar pontualidade. Precisa preservar a semântica desse contador ao receber a pausa. (`app/ponto/management/commands/diff_reclassificar_partido.py:204-229`, `:315-329`)

## 4. DINHEIRO IGUAL

A inspeção permite demonstrar a separação dos caminhos de cálculo.

| Rubrica | Caminho financeiro que deve permanecer intacto |
|---|---|
| Períodos e minutos | `_periodos_pelo_marco`, `periodos_do_dia` e cálculo mensal. `app/ponto/motor_calculo_v2.py:664-752`, `:2742-2778` |
| Atraso e saída antecipada | Escolha dos marcos, tolerância e Zona 5. `app/ponto/motor_calculo_v2.py:2241-2258`, `:3353-3374` |
| Intrajornada | Valoração dos intervalos e cálculo do período. `app/ponto/motor_calculo_v2.py:2145`, `:3053-3096` |
| Noturno | `_escrever_noturnas` recebe períodos e intervalos. `app/ponto/motor_calculo_v2.py:1114-1147` |
| Totais mensais | Propriedades derivadas dos períodos. `app/ponto/motor_calculo_v2.py:315-391` |

A lista é escrita e publicada pelo motor. Os métodos atuais de janela e tolerância também possuem efeitos financeiros próprios. O acusador da pausa deve reutilizar exclusivamente o predicado `_cadastro_nao_descreve` e acrescentar o relato à coleção. (`app/ponto/motor_calculo_v2.py:1803-1813`, `:2184-2202`, `:2241-2258`, `:3013`)

A prova estática da mudança fica condicionada ao patch final conter apenas essas operações de leitura e publicação.

**O que exige DIFF executado:**

- Igualdade de cada período, seus instantes, intervalos e minutos, por colaborador-dia.
- Igualdade de atraso, antecipada, intrajornada, noturno, HE e demais rubricas, por colaborador-competência.
- Igualdade da retenção e das pendências de HE.
- Integridade do gravado de setembro.

Essas condições decorrem dos caminhos financeiros acima e do aval literal em `app/docs/CORTES.md:518`. Resultado efetivo do DIFF [nao verificado].

O `diff_frota.medir` existente oferece as colunas GRAVADO, HOJE e NOVO pelo escritor real. Entretanto, seu universo parte dos fechamentos gravados e a leitura padrão da competência guardada retorna o próprio gravado. Para setembro, a porta atual admite derivação em memória com `somente_leitura=True, calcular_devido=True`. (`app/ponto/services/diff_frota.py:45-98`, `app/ponto/services/fechamento.py:648-671`, `:792-810`)

## 5. Resposta da regra aos casos de borda

| Caso | Resposta |
|---|---|
| L-084 pelas pontas externas | A causa do turno inteiro permanece. Se houver também par real da pausa que satisfaz as duas distâncias, publicar `l084_pausa` uma vez. `app/ponto/motor_calculo_v2.py:1803-1813`, `app/docs/CORTES.md:518` |
| Pausa pré-assinalada sem batida | Sem par real reconhecido, sem acusação específica da pausa. Preservar a decisão da INTERVALO e o resultado vigente em dia L-084. `app/ponto/turnos.py:525-529`, `app/docs/PROMPTS.md:3996` |
| Meia pausa realmente ausente | Sem par completo, sem acusação. Segue a regra existente do furo exclusivamente de intervalo. `app/ponto/turnos.py:525-529`, `app/docs/LEIS.md:83` |
| Meia pausa órfã na ata, mas inteira no juiz | Acusar se as duas distâncias excederem 180 minutos. A situação da órfã continua decidida pelo casador. `app/docs/CORTES.md:518`, `:672` |
| Duas pausas reais ou declaradas | Comparar cada par real com todos os pares declarados. Se alguma pausa cadastrada o descreve, aquele par fica sem acusação. Uma ocorrência da causa por dia. `app/escala/models.py:1313-1355`, `x_3_raia.patch` — `app/ponto/motor_calculo_v2.py:1685` |
| Escala atravessando meia-noite | Comparar instantes absolutos e publicar no dia do turno. `app/escala/utils.py:331-364` |
| Marco de pausa ausente na célula | A célula existente sem par declarado completo devolve ausência de pausa cadastrada. Motivo de CADASTRO, sem fabricar comparando pelo template. `app/escala/models.py:1336-1355`, `app/docs/PROMPTS.md:2095` |
| Colaborador desligado | Considerar o histórico que pertence à competência. O universo oficial inclui desligamentos cuja data alcança a janela. `app/ponto/services/fechamento.py:505-566` |
| Competência exportada | Medir a acusação em memória. Preservar TXT, fechamento e DiaPago entregues. `app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:648-671` |
| Par abaixo de 15 minutos | `intervalos_do_turno` exclui da valoração do descanso. O casador continua podendo ler sua geometria. `app/ponto/turnos.py:525-549`, `app/escala/utils.py:453-469` |

Há ainda a composição por borda posicional de dois turnos, que o realizado reconhece por caminho próprio. Quantos dos 54 AUSENTES dependem dessa forma [nao verificado]. (`app/ponto/turnos.py:621-682`, `:708-715`)

## 6. Condição literal de pouso e sonda [nao verificado]

### Placar demonstrado

| Competência | Dias AUSENTES |
|---|---:|
| 09/2026 exportada | 15 |
| 10/2026 aberta | 5 |
| 11/2026 aberta | 14 |
| 12/2026 aberta | 20 |
| **Total** | **54** |

Dos 86 dias com ambas as pontas acima de 180 minutos, 32 já têm alguma publicação na CxR e 54 estão ausentes, envolvendo 18 colaboradores. Dos 54, 39 pertencem às competências abertas. (`x_1_cxr_da_pausa.txt:63-75`)

A condição histórica continua sendo 10 de 10 turnos explicados, com dinheiro igual. A identidade individual dos dez turnos históricos e sua correspondência com os 86 dias atuais [nao verificado]. (`app/docs/CORTES.md:518`, `x_4_avais.txt:1`)

### Repetir a sonda fornecida

Usar a mesma `sonda.py`, indicada pelo hash `360a441c8610c700`, sobre a mesma fotografia da sombra, com instante e competências fixados. O conteúdo executável dessa sonda e a relação individual dos 54 dias [nao verificado]. (`x_1_cxr_da_pausa.txt:1-7`, `:67-75`)

Funções reais para a medição:

| Operação | Função |
|---|---|
| Universo de cada competência | `universo_da_competencia` — `app/ponto/services/fechamento.py:505` |
| Janela por empresa | `janela_fechamento` — `app/ponto/janelas.py:66` |
| Batidas e grade viva | `batidas_apuraveis`, `montar_grade_prevista_periodo` — `app/ponto/turnos.py:2992`, `app/escala/utils.py:2245` |
| Alimentação em lote | `CargaDaJanela` — `app/ponto/turnos.py:3295-3393` |
| Vínculo do dia | `vinculo_do_dia` — `app/escala/alimentacao.py:240` |
| Pares do juiz | `turnos_do_colab`, `intervalos_do_turno` — `app/ponto/turnos.py:1864`, `:485` |
| Pausas e marcos soberanos | `pausas_do_dia`, `cadeia_do_dia` — `app/escala/models.py:1313`, `app/escala/utils.py:354` |
| Publicação real | `espelho_do_colab(..., agora=...)['resultado'].dias_cadastro_x_realidade` — `app/ponto/services/espelho.py:1260-1322` |
| Transporte à lista | `cxr_na_lista.medir(agora=..., competencias=4)` — `app/ponto/services/cxr_na_lista.py:47-140` |

A lavra usual cobre apenas duas competências. Para a prova, conferir as quatro janelas efetivamente devolvidas. A ausência de cobertura da lavra possui resposta distinta de uma lista coberta e vazia. (`app/ponto/services/cxr_na_lista.py:27`, `:34`, `:165`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:299-315`)

O fechamento da sonda deve entregar dois placares:

- Os dez turnos históricos, individualmente, com `l084_pausa` ou motivo demonstrado por turno.
- Os 54 dias AUSENTES identificados no ANTES, acompanhados individualmente no DEPOIS.

Cada motivo precisa sair da resposta real do juiz e do cadastro. Uma `l084_sem_causa` isolada é insuficiente para explicar a pausa. Falha do motor, dia fora da cobertura e divergência de alimentação precisam aparecer com número próprio. (`app/ponto/services/cxr_na_lista.py:91-129`, `app/docs/CORTES.md:518`)

Resultado desses dois placares [nao verificado].

## 7. Cruzamento com obras em voo

| Obra | Cruzamento |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO | `ponto/juiz_batida.py::periodos_do_dia` e previsto do builder em `escala/utils.py`. `app/ponto/juiz_batida.py:225`, `app/escala/utils.py:1784`, `app/docs/CORTES.md:794`, `app/docs/RELATO.md:1704` |
| DIA-DA-BATIDA-JUIZ-UNICO | Entrada do juiz, dia do turno e marcos usados pelo motor. Cruzamento direto em `app/ponto/motor_calculo_v2.py:970-985`, `app/ponto/turnos.py:1526-1544`. |
| ABONO-LE-O-CATALOGO | Cobertura de ausência no builder, em turnos e escritor de ausência. `app/escala/utils.py:1274-1313`, `app/ponto/turnos.py:2867-2890`, `app/ponto/services/ausencia.py:1989`, `app/docs/BACKLOG.md:1372`, `:2326` |

**Ordem para evitar conflito:**

1. INTERVALO pousa separadamente, conforme o corte de 19/12. (`app/docs/CORTES.md:845`)
2. Resolver as alterações compartilhadas com ABONO antes de integrar a fatia concorrente de turnos/ausência. A ordem absoluta entre ABONO e INTERVALO [nao verificado].
3. DIA estabiliza a entrada única pelas portas e trabalha os sítios do motor depois da INTERVALO. (`app/docs/CORTES.md:842-849`)
4. Integrar o acusador como fatia da DIA, pois consome o juiz cuja entrada está em unificação. (`app/docs/CORTES.md:854-855`)

O BACKLOG registra a ATA interrompida, a invalidação do DIFF antigo e a necessidade de refazê-lo por competência, incluindo setembro. (`app/docs/BACKLOG.md:1941`)

## 8. Brief para o construtor

### Arquivos

| Arquivo | Intervenção delimitada |
|---|---|
| `app/ponto/motor_calculo_v2.py:3013` | Acusador, chamada mensal e dedupe junto da coleção existente. Reutilizar o predicado de `:2184-2202`. |
| `app/ponto/services/cxr_na_lista.py:29-44` | Transporte dos quatro campos da pausa. |
| `app/escala/services/cadastro_realidade.py:447-466` | Detalhe legível da causa no C12. |
| `app/ponto/management/commands/diff_janela_he.py:70` | Preservar o significado do contador de retirada da janela. |
| `app/ponto/management/commands/diff_reclassificar_partido.py:315-329` | Preservar o significado do contador de pontualidade. |

As mudanças de ocupação, guarda, ata e alimentação do juiz da raia ficam fora desta fatia. (`app/docs/CORTES.md:672`, `:842-855`)

### RED e mutantes

| RED | Resposta exigida | Mutante que deve morrer |
|---|---|---|
| Ambas as pontas >180 | Uma acusação com causa explícita | Suprimir o append |
| Uma ponta longe | Sem acusação | Trocar AND por OR |
| Exatamente 180 | Sem acusação | Trocar `>` por `>=` |
| Ambas 180 min + 1 s | Acusa | Arredondar antes da comparação |
| Pausa adiantada e pausa atrasada | Mesma decisão por distância absoluta | Remover `abs` |
| Par completo do juiz, uma órfã na ata | Acusa se longe nas duas pontas | Exigir duas órfãs ou dois missing |
| Meia pausa real ou subpiso | Sem acusação específica | Reparear ba

[truncado em 20000 de 21878 caracteres]

## 20/12 09:56 · sessao 8bde3a922ee6 · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: achado | proximo: redesenhar, unificar a carga de perguntas do GET | onde: app/api/views.py:991,1007,1094,1121,1156

## 1. O laço e sua origem

**É a mesma classe de defeito.** A i5 substituía a fotografia recente pela antiga ao decidir a correção. A i6 restaurou a instância recente para a correção, mas o rótulo continua misturando as duas fotografias e pode contaminar o julgamento seguinte pelo memo do C6. `app/api/views.py:1094,1121,1156`.

O bloqueio da i5 referente ao titular gestor pertence a outra classe e foi resolvido pelo brief D1/T2. `x_4_brief_i6.md:11-22`, `app/api/tests/test_rotulo_da_espera_no_app.py:256-263`.

O GET realiza duas cargas principais, com universos diferentes.

| Carga | Por que existe |
|---|---|
| `consulta_do_app` | Lista perguntas vivas do colaborador, inclusive de disputas não eleitas. `app/api/views.py:991`, `app/chamados/services/pergunta_no_app.py:45-79`. |
| `carga_dos_cartoes_do_fio` | Elege a disputa e carrega as perguntas do cartão, inclusive mortas, necessárias à disponibilidade de correção. `app/api/views.py:1007`, `app/chamados/services/fio.py:260-349`. |

Há ainda duas possíveis leituras sobrepostas.

- Eleição pelo destino quando falta disputa no container. `app/chamados/services/fio.py:173-184`.
- Projeção dos marcos faltantes dos chamados de furo. `app/api/views.py:1065-1081`, `app/chamados/services/declaracao_texto.py:612-621`.

Portanto, são duas cargas diretamente responsáveis pelos três campos em questão, podendo chegar a quatro caminhos de leitura de perguntas no GET. A quantidade efetiva de consultas em produção está [nao verificado].

A i6 acrescentou um mapa de instâncias por PK entre essas cargas. A origem da incoerência permanece anterior ao serializador do cartão. `app/api/views.py:991,1007-1017,1094`.

## 2. Julgamento dos bloqueios da i6

### Bloqueio 1 — Procede

Para uma única pergunta viva de conversa, em disputa própria eleita:

1. A consulta inicial carrega a pergunta pendente. `app/api/views.py:991`.
2. O POST de resposta grava texto, instante e ato. `app/api/views.py:2582-2602`, `app/chamados/services/disputa_emissao.py:1698-1739`.
3. O fio carrega a pergunta respondida. `app/api/views.py:1007`.
4. O rótulo recebe a instância pendente e a correção recebe a respondida. `app/api/views.py:1094,1121,1156`.

| Campo | Main, conforme x_3 | i6 |
|---|---|---|
| Rótulo | Com o DP | Falta a sua resposta |
| Resposta no payload | Pendente | Pendente |
| Disponibilidade de correção | `True` | `True` |

Referências da derivação em `app/api/views.py:1121,1130-1156`, `app/chamados/models.py:2700-2706`, `app/chamados/services/verbos.py:114-122,162-167`.

A variante da pergunta nascida entre as cargas também procede. A reabertura administrativa pode criar uma conversa que entra no fio e fica ausente da lista anteriormente carregada. `app/chamados/services/acoes_disputa.py:271-284`, `app/api/views.py:991,1007-1017`.

- **Duração:** limitada à fotografia daquele GET. Um novo GET, com dados estabilizados, refaz as cargas. `app/api/views.py:991,1007`.
- **Gravação pelo defeito:** nenhuma na pergunta ou disputa. São campos da resposta HTTP. `app/api/views.py:1121,1130-1156`.
- **Main:** já admitia divergência entre payload e correção. A contradição explícita envolvendo a nova cobrança foi introduzida pela obra, conforme o diff fornecido.

**Bloqueia.** Existe produtor pela porta real, e o efeito alcança precisamente a entrega obrigatória da fatia. Ser transitório reduz sua gravidade, mas não elimina a regressão pelo princípio vigente. `CLAUDE.md:162-169`.

### Bloqueio 2 — Procede

1. A consulta inicial elimina a pergunta trancada. Seu memo de tranca é privado. `app/chamados/services/pergunta_no_app.py:65-79`, `app/chamados/juizes.py:1308-1332`.
2. O fio carrega a pergunta, ausente do mapa de julgadas. `app/chamados/services/fio.py:327-347`, `app/api/views.py:1094`.
3. O rótulo julga a morte pelo C6 e aquece o memo da instância, além do memo avulso da tranca. `app/api/views.py:1121`, `app/chamados/juizes.py:963-978,1269-1292,1603-1607`.
4. O administrador reabre a competência pela porta existente. `app/ponto/views.py:1546-1569`, `app/ponto/services/fechamento.py:1803-1819`.
5. A correção encontra o julgamento anterior. A chave do memo contém a estampa das travas da transação corrente, que não acompanha a reabertura em outro request. `app/chamados/juizes.py:925-978,1234-1245`, `app/chamados/services/trava_do_colaborador.py:65-71`.

Na configuração de uma pergunta ainda sem carimbo de encerramento, com célula acusando furo, a reabertura permite que o C6 volte a julgá-la viva. `app/chamados/juizes.py:1603-1607,1649-1653`.

| Disponibilidade de correção | Resultado esperado no contraexemplo |
|---|---|
| Main, com julgamento ainda frio | `False` |
| i6, com julgamento aquecido pelo rótulo | `True` |

`app/chamados/models.py:2700-2706`, `app/chamados/juizes.py:963-978`.

- **Duração:** limitada ao request, pois os memos são descartados com suas respectivas instâncias e contextos. `app/chamados/juizes.py:953-955,1269-1274,1308-1332`.
- **Gravação pelo defeito:** nenhuma na pergunta ou disputa. O POST de correção reavalia a disponibilidade, inclusive sob trava. `app/chamados/models.py:2776-2818`.
- **Main:** também está sujeita a leituras desatualizadas entre requests. A antecipação do julgamento pelo próprio rótulo é nova nesta sequência, conforme x_3.

**Bloqueia.** O campo de correção, anterior à obra, pode ter seu resultado alterado pela introdução do rótulo. `CLAUDE.md:162-169`.

Os dois contraexemplos têm produtores de produção identificados. Reprodução executada das corridas e ocorrência em produção [nao verificado]. A dúvida permanece bloqueante pelo próprio princípio. `CLAUDE.md:166-169`.

O GET já possui a escrita de carimbo de leitura das notas, e o caminho da tranca pode alcançar o `get_or_create` do usuário de sistema. Essas operações são preexistentes. `app/api/views.py:1020`, `app/chamados/services/nota.py:126-134`, `app/chamados/juizes.py:1405-1407`, `app/core/utils.py:6-17`.

## 3. Uma fotografia para os três campos

**É possível compartilhar uma fotografia das perguntas, preservando os resultados da main com dados estáveis. Isso exige redesenhar a carga em `fio.py`.**

Há duas condições que impedem simplesmente escolher uma das listas atuais.

- A lista da API precisa conservar perguntas vivas de disputas não eleitas. R9 exige expressamente isso. `app/api/tests/test_rotulo_da_espera_no_app.py:176-185`.
- A correção precisa conservar o universo completo das perguntas da disputa eleita, mesmo quando todas estão mortas. A existência desse conjunto participa da decisão. `app/chamados/models.py:2700-2706`.

### Menor desenho viável

| Arquivo e sítio | Mudança |
|---|---|
| `app/chamados/services/fio.py:284-349` | Permitir ao GET carregar em lote a união dos dois universos, aproveitando `q_vivas()` e o recorte existente das disputas. Cada pergunta carregada alimentaria ambos os mapas conforme seu universo. |
| `app/chamados/services/pergunta_no_app.py:45-79` | Permitir que a consulta julgue as instâncias já carregadas, preservando a ordenação, o C6 e `particao_do_app`. |
| `app/api/views.py:991-1017,1094-1156` | Consumir a carga compartilhada e retirar a substituição por PK. Avaliar a disponibilidade e a espera sobre as mesmas instâncias, antes da apresentação do rótulo. |

A consulta deve aproveitar o lote de tranca existente sobre o universo necessário, inclusive as perguntas do fio eliminadas pelo prefiltro do app. `app/chamados/juizes.py:1308-1332`, `app/chamados/models.py:4232-4250`.

A eleição pelo destino merece aproveitar a carga quando aplicável, mantendo a precedência e o desempate existentes, inclusive quando a disputa eleita é externa. `app/chamados/services/fio.py:161-184`.

O custo é alterar o carregador compartilhado e permitir entrada de instâncias previamente carregadas na consulta do app. Os juízes existentes já fornecem a decisão necessária. `app/chamados/juizes.py:936-978`, `app/chamados/services/fio.py:226-257`.

### Quem mais lê

| Função | Outros leitores de produção localizados |
|---|---|
| `carga_dos_cartoes_do_fio` | Detalhe web, porta de correção, disponibilidade de ações, montagem do fio. `app/chamados/views.py:235`, `app/chamados/models.py:2725`, `app/chamados/services/fio.py:421,471`. |
| `_perguntas_das_disputas_do_fio` | Carga principal e carga complementar da explicação administrativa. `app/chamados/services/fio.py:335,490`. |
| `disputas_do_chamado_em_lote` | Eleição avulsa, outra API de disputa e escalonamento. `app/chamados/services/fio.py:134,348`, `app/api/views.py:2527`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:149`. |
| `perguntas_do_app` | Consulta, juiz `_no_app`, medição, consulta por dia e ficha do colaborador. `app/chamados/services/pergunta_no_app.py:79,241,264`, `app/chamados/juizes.py:1886`, `app/colaboradores/services/ficha.py:166`. |
| `consulta_do_app` | Outra API de disputa, avisos, cobrança e projeção do app. `app/api/views.py:2466`, `app/chamados/services/aviso_pendencia.py:9`, `app/chamados/services/cobranca.py:48`, `app/chamados/services/pergunta_no_app.py:133`. |

**Limite do desenho:** preservar literalmente cada resultado concorrente da main e obter uma fotografia única são exigências incompatíveis. A main podia devolver a resposta anterior no payload e a disponibilidade posterior no mesmo cartão. A fotografia compartilhada elimina justamente essa possibilidade. `app/api/views.py:991,1007,1130-1156`.

A proposta garante uma fotografia compartilhada pelos leitores do GET. Uma fotografia transacional de todas as tabelas, inclusive atos carregados por prefetch, permanece [nao verificado].

## 4. Contrato x_5

| Item | Situação |
|---|---|
| 5 — Rótulo da espera na API | Cumprido para dados estáveis, com os sete estados e o mesmo predicado do detalhe. `app/api/views.py:1121`, `app/api/tests/test_rotulo_da_espera_no_app.py:100-115`. |
| 5 — Coerência durante mudanças concorrentes | Pendente pelos dois bloqueios acima. `app/api/views.py:1094,1121,1156`. |
| 4 — Manual versus tela | O manual já descreve a espera no detalhe. O diff x_3 não inclui alteração do manual. O descompasso específico do item 4 não está detalhado no contrato fornecido. `app/templates/core/manual.html:248-259` [nao verificado]. |
| 1 — Estado desconhecido | Continua retornando `Encerrado`. `app/chamados/services/verbos.py:166-167`. |
| 2 — Texto do SLA | Continua dizendo genericamente «sem resposta», embora a referência seja a última resposta do DP ou o nascimento do chamado. `app/chamados/management/commands/alertar_chamados_sla.py:38-47`, `app/chamados/services/sla.py:17-24`. |
| 3, 6 a 9 — Saídas simples | Destinadas dessa forma pelo contrato fornecido. Cumprimento individual [nao verificado]. `x_5_contrato.txt:1`. |

O alcance informado no contrato é de **380 colaboradores e 3.687 chamados**. O dado fornecido não contém as fotografias individuais necessárias para reconferir o caso de origem após a i6. Melhoria medida em produção [nao verificado]. `x_5_contrato.txt:1`.

A cópia do BACKLOG não contém a linha RF2 indicada no anexo. O contrato considerado nesta leitura foi o fornecido em x_5.

## 5. Decisão e REDs

**DECIDIDO PELA LEI — REDESENHAR | contestável.** A LEI-AKITA manda curar a origem, compartilhar a autoridade e evitar derivação paralela. A MENOS-E-MAIS reforça a eliminação da complexidade que vem sustentando o laço. `CLAUDE.md:12-16,22-25,174-179,211-219`.

O corte mais recente também reconhece o disparo pela repetição da classe, além da repetição do arquivo. `app/docs/CORTES.md:854-857`.

O próximo brief precisa substituir a estratégia de D1/D2/D5 da i6 e autorizar a alteração do carregador. A asserção de T1 que exige conservar a resposta antiga no payload também precisa acompanhar a fotografia compartilhada. `x_4_brief_i6.md:14-18`, `app/api/tests/test_rotulo_da_espera_no_app.py:235-254`.

### REDs que permanecem

Todos no arquivo existente `app/api/tests/test_rotulo_da_espera_no_app.py:235-263`, usando as portas reais.

| RED | Resultado exigido |
|---|---|
| Resposta concorrente | Executar o POST de resposta entre as duas antigas cargas. Para a única pergunta do cartão, exigir coerência entre resposta, espera e correção. A i6 falha pela mistura demonstrada em `app/api/views.py:1094,1121,1156`. |
| Pergunta nascida entre cargas | Executar a reabertura administrativa real. A cobrança e a inclusão da pergunta na lista precisam acompanhar a mesma fotografia. `app/chamados/services/acoes_disputa.py:271-284`. |
| Reabertura de competência | Executar a porta real após o primeiro julgamento C6. Exigir um único julgamento frio daquela pergunta na fotografia compartilhada, disponibilidade calculada antes da apresentação do rótulo e atualização coerente no GET seguinte. A i6 julga a pergunta eliminada novamente, em outra instância. `app/chamados/services/pergunta_no_app.py:65-67`, `app/api/views.py:1094,1121,1156`, `app/ponto/services/fechamento.py:1803-1819`. |

O terceiro RED deve preservar também o contraexemplo literal de x_2 como caracterização do comportamento anterior. Na fotografia compartilhada, a reabertura anterior à carga produz uma pergunta viva. A reabertura posterior à carga será refletida no GET seguinte. `app/chamados/juizes.py:1603-1607`.

Manter os casos R1–R9, T2 e as três asserções originais do OS6. Reaproveitar R10 para medir uma e cinco perguntas, incluindo o cenário de mortas datadas. `app/api/tests/test_rotulo_da_espera_no_app.py:100-233,256-263`, `app/folha/tests/test_os6_botao_do_dia_c6.py:300-326`.

### Fila com dono

| Achado | Destino e dono |
|---|---|
| Colisão de identificadores GLPI | ESMERIL, Code. Preexistente. `app/chamados/views.py:244-250`. |
| Custo adicional das mortas datadas | Code, na própria revisão da carga compartilhada. A duplicação está demonstrada, mas sua frequência e custo executado estão [nao verificado]. `app/api/views.py:1094,1121`, `app/chamados/juizes.py:1389-1505`. |
| Compatibilidade dos consumidores nativos | Code, verificação pendente. [nao verificado]. |
| Item 4 do contrato | Code, conferência da divergência original e eventual ajuste textual. `app/templates/core/manual.html:248-259`, `x_5_contrato.txt:1`. |
| Itens 1–3 e 6–9 | Code, saídas simples conforme o contrato. `x_5_contrato.txt:1`. |

**Saldo final da i6: dois bloqueios mantidos.** O novo desenho deve atacar a carga duplicada antes de qualquer construtor novo. `CLAUDE.md:211-219`.

Leitura somente. Nenhum arquivo foi criado, editado ou apagado. Houve sobreposição de seis linhas na leitura de `app/chamados/services/pergunta_no_app.py:110-115`. Suite, mutantes e hash da cópia não foram certificados independentemente [nao verificado].

## 20/12 09:55 · sessao c2bb912c49ae · - · - · origem=Ronald (tmux)

- **E3 ainda exige correção de desenho.** A fotografia identifica mudança de versão dentro da tentativa, mas um relance sem registro pode produzir o recibo enquanto outra tentativa registrada está aberta. A execução direta após falha de reserva permite esse contraexemplo. A ocorrência em produção é [nao verificado]. (`bin/registro_job.py:429-445,512-518`, `app/docs/MODO-CHAT-CODEX.md:24-30`)
- A fotografia distingue reescrita idêntica por arquivo novo e rename mediante inode. Escrita no mesmo inode depende da mudança de mtime ou ctime. A casa já emprega essa comparação, incluindo também `st_dev`. (`bin/codex_pergunta.sh:868-879`, `bin/colher_rc.py:54-63`)
- Compressão seleciona apenas `.log`, colheita publica PROXIMO e RELATO e ACORDA lê recibos. O rito dos avais move `r.rc` para `vN/`, preservando mtime. O caminho muda. O efeito real sobre ctime é [nao verificado]. (`bin/retencao_disco.py:385-407`, `bin/colher_rc.py:155-168`, `bin/acorda.py:82-114`, `bin/rc_sem_colher.py:115-125`)
- A medida atual exclui `logs/avais` e percorre `vN/r.rc` sob pastas de obras. A expressão de x1 deve usar `logs/<OBRA>/`, conforme x3:10. (`bin/registro_job.py:541-549`)
- O tratamento da etapa preparada antecipadamente permanece indefinido. A regra atual exige sobreposição temporal para `lanca.sh`, `r.md`, `.out` e `.log`. O desenho precisa explicitar o uso do insumo declarado e os casos ambíguos. (`bin/registro_job.py:536-552`)
- **`executa`** resolve a divergência de princípio mediante exceção explícita do desenho. Persiste a necessidade de distinguir executor ausente de comando que efetivamente devolveu 126 ou 127. O fluxo atual converte ambos em status do filho. (`bin/registro_job.py:417-427,487,512-518`)

Os REDs de E3 precisam cobrar reescrita byte a byte idêntica, tentativa aberta declarando o caminho e relance concorrente com registro frustrado. O R16 atual utiliza somente `LANCADO` e `job.out`. (`bin/tests/test_registro_job.sh:552-584`)

## 20/12 09:55 · sessao 94877d40a04a · - · - · origem=Ronald (tmux)

**E8 — verde no desenho**, condicionado à implementação integral de E5. As três fixtures restauradas pelos hunks de x_6 ficam sem o escritor adjacente: [nao verificado]

| Selo | Localização da porta | Destino hipotético com escritor local |
|---|---|---|
| MUNDO | `$T/porta/` e `$T/git-montagem/` | `$T/logs/registro_jobs` |
| Impacto | `self.root/porta/bin/` | `self.root/porta/logs/registro_jobs` |
| Volta RC | `$T/<caso>/bin/` | `$T/<caso>/logs/registro_jobs` |

Fundamento em `bin/tests/test_suite_impacto_host_mundo.sh:106-113,223-229`, `bin/tests/test_suite_impacto.py:74-119`, `bin/tests/test_volta_intermediaria_rc.sh:10-40` e `bin/registro_job.py:59-68`. A restauração do blob da main e a execução futura estão [nao verificado].

**E5 — frase corrigida, verde:** todos os avisos, inclusive os emitidos pelo Bash quando o módulo está ausente, devem usar o descritor seguro ou `/dev/null`. Dois selos restaurados cobram diagnóstico exatamente igual ao original. `bin/tests/test_volta_intermediaria_rc.sh:83-90`, `bin/tests/test_suite_impacto.py:1025-1037`, `bin/volta_intermediaria.sh:33-36`, `bin/suite_impacto_host.sh:29-32`.

**RED residual de E8:** a igualdade de decisão entre as variantes pode passar se ambas desativarem o registro. Cobrar também, na variante com escritor, o JSON terminado de `selos_host`, com o RC observado, e confirmar a execução da porta em ambas. `bin/tests/test_registro_job.sh:606-615`, `bin/tests/test_suite_impacto_host_mundo.sh:139-159`.

Uma janela de leitura de 152 linhas excedeu a dieta por engano. Nenhum arquivo foi criado, alterado ou apagado.

## 20/12 09:54 · sessao 71b6379dfcd3 · - · - · origem=Ronald (tmux)

**E1 sombra — verde na unidade da tentativa, vermelho na herança incompleta.** A frase precisa abranger toda tentativa titular, incluindo aquisição negada e modos diretos sem trava. `--com-a-sombra` admite comando arbitrário, portanto `simular_folha par` e `diff_janela_he_total.sh` também podem receber a trava herdada e precisam dispensar abertura própria. O RED dos titulares isolados deixaria passar essa falha. (`bin/sombra.sh:606-630`, `bin/simular_folha.sh:67-101`, `bin/diff_janela_he_total.sh:17-22`).

Os três titulares operacionais encontrados são:

- `bin/sombra.sh:592,605,610,641`.
- `bin/simular_folha.sh:67,96`.
- `bin/diff_janela_he_total.sh:18`.

Há aquisições breves para sondagem em `bin/handoff_sessao.sh:263-275` e `bin/disjuntor.py:435-454`. As fixtures adquirem a trava descartável em `bin/tests/test_disjuntor.sh:244,251,307,646` e `bin/tests/test_b3_solta_sozinho.sh:817-818`.

Nenhum selo pétreo encontrado nomeia os dois scripts. A referência a `simular_folha.sh` pertence a `bin/tests/test_crons_na_documentacao.sh:18-23`, fora da definição de `bin/codex_pergunta.sh:345-358`.

A devolução efetiva da trava exige que nenhum descendente conserve seu descritor. Fechar FD8 no titular sozinho não garante esse predicado para o comando arbitrário admitido por `--com-a-sombra`. (`bin/sombra_trava.sh:4-7,26-38`, `bin/sombra.sh:610-615`). Ocorrências externas à cópia [nao verificado].

## 20/12 09:54 · sessao 44b833cc8cb7 · - · - · origem=Ronald (tmux)

## Motor e limite da alteração

- `MotorBase.calcular_mes` reúne os turnos do juiz em `self._turnos_juiz_calc`, resolve os marcos pelo vínculo ou template e publica a lista existente. O ponto apropriado para a acusação fica imediatamente antes da publicação, em `app/ponto/motor_calculo_v2.py:2656-2658,2979-2983,3010-3015`.
- Reaproveitar `_cadastro_nao_descreve`, que exige ambas as distâncias absolutas estritamente maiores que 180 minutos, e `intervalos_do_turno`, que retorna os pares reconhecidos pelo juiz com piso de 15 minutos. `app/ponto/motor_calculo_v2.py:2184-2202`, `app/ponto/turnos.py:485-529`.
- Ler todas as pausas por `EscalaColaborador.pausas_do_dia` e materializar os instantes por `cadeia_do_dia`, incluindo a madrugada seguinte. A célula existente sem marcos de pausa devolve coleção vazia. `app/escala/models.py:1313-1355`, `app/escala/utils.py:331-364`.
- Deduplicar a causa `l084_pausa` por dia do turno, reiniciando o estado a cada cálculo, conforme o padrão existente. Preservar outras causas. `app/ponto/motor_calculo_v2.py:1796-1812,2534-2536,2658`.
- A raia antiga precisa restringir a acusação ao dia elegível na fatia. O fechamento fornece batidas com pad de um dia dos dois lados e concatena a lista entre fatias. Sem essa restrição, o laço antigo pode acusar o vizinho da competência. `app/ponto/services/fechamento.py:317-318,393-430`, `app/ponto/motor_calculo_v2.py:2713-2716`.

## Neutralidade financeira

A busca de todas as referências à coleção no motor encontrou sua declaração, três escritores, reinicialização e publicação. As propriedades financeiras somam campos de `periodos` e `periodos_ft`. `app/ponto/motor_calculo_v2.py:309,315-391,1803-1812,1854-1856,2242-2257,2536,3013`.

A acusação pode usar apenas o predicado comum. `_janela_do_dia` desativa a janela ao reconhecer L-084 e `aplicar_tolerancia` devolve pontualidade zero. `app/ponto/motor_calculo_v2.py:1790-1813,2241-2258`.

Os caminhos financeiros existentes são:

- Períodos e intervalos reconhecidos pela ata. `app/ponto/motor_calculo_v2.py:664-751`.
- Cálculo por período, desconto da pausa, intrajornada e trabalhado. `app/ponto/motor_calculo_v2.py:2742-2744,3053-3096`.
- Noturno e HE noturna. `app/ponto/motor_calculo_v2.py:1114-1147,3101`.
- Zona 5 e pontualidade. `app/ponto/motor_calculo_v2.py:3353-3371`.
- Subclasses recebem o resultado do `super()` e recalculam rubricas nos próprios períodos, preservando a referência CxR. `app/ponto/motor_calculo_v2.py:2950-2956,3220-3252,3608-3633`.

A igualdade efetiva depende de DIFF de períodos, intervalos, minutos, atraso, intrajornada, noturno, rubricas e gravado exportado. [nao verificado]

## Casos e raia antiga

- L-084 externa continua protegida por seu produtor atual. `app/ponto/motor_calculo_v2.py:1790-1813`.
- Pausa pré-assinalada sem batida e meia pausa realmente ausente ficam sem acusação específica, pois a regra lê o par real reconhecido. Uma ponta órfã na ata com par inteiro reconhecido continua elegível. `app/ponto/turnos.py:525-529,739-747`.
- Dois pares devem ser comparados às pausas declaradas completas, evitando acusar a segunda contra a primeira. `app/escala/models.py:290-317,1313-1355`.
- Meia-noite pela cadeia do dia. `app/escala/utils.py:331-364`.
- Sem marco de pausa, motivo CADASTRO. `app/docs/PROMPTS.md:2095`, `app/escala/models.py:1344-1355`.
- Desligado é escopado pela competência. O universo inclui desligados cuja demissão ocorreu a partir do início da janela da empresa. `app/ponto/services/fechamento.py:520-534,555-566`.
- O bloco da raia que reescreve órfãs e lâmpadas fica fora. O papel já entra no alinhamento pela origem e a guarda vigente permanece nos dois ramos. `app/escala/utils.py:450-487,515-521,617-688`.
- A alimentação com papel já existe para o pareamento dos períodos em `turnos_via_autoridade`. `app/ponto/motor_calculo_v2.py:542-554`. A outra entrada `_turnos_do_juiz` ainda chama `turnos_de_batidas` sem papel. `app/ponto/motor_calculo_v2.py:970-985`, `app/ponto/turnos.py:1526-1544`. A cura pertence à DIA, conforme `app/docs/BACKLOG.md:2553`.

A L-115 também expõe uma pausa posicional pela função `_borda_posicional`, consumida por `realizado_dos_turnos`. A incidência dessa forma entre os 54 AUSENTE permanece [nao verificado]. `app/ponto/turnos.py:621-682,708-715`.

## 20/12 09:54 · sessao 9f6f3f2724dd · - · - · origem=Ronald (tmux)

## Leitores e efeitos

| Leitor | Tratamento de `l084_pausa` |
|---|---|
| Lavra CxR | Aceita a causa, porém elimina os quatro campos de detalhes da pausa pela allowlist atual. Deduplica apenas registros idênticos. `app/ponto/services/cxr_na_lista.py:29-44`, `:79-110`. |
| Contagem `l084_sem_causa` | É o balde de causas vazias. Acrescentar uma linha explicitamente denominada `l084_pausa` preserva sua contagem. `app/ponto/services/cxr_na_lista.py:119-129`. |
| C12 | Produz texto de entrada/saída com valores ausentes para uma linha que contém exclusivamente os dados da pausa. Aproveitar os hunks de allowlist e formatação de x_3. `app/escala/services/cadastro_realidade.py:447-466`. |
| Tela e PDF CxR | Imprimem o detalhe produzido pelo serviço. C12 escolhe a porta de regularização ou cadastro conforme o dono. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:844-848`, `:891-905`, `:1435-1444`. |
| E6 | Transforma a pertinência do dia à lista em dono CADASTRO no ramo residual. BATIDA, paridade, folga indefinida, ausência de vínculo e fase conservam precedência. `app/ponto/management/commands/e6_oraculo.py:98-110`, `:162-195`. |
| Espelho | A tradução para pendências de HE exige causa contendo `janela de HE`. A lista de dias acima do teto exige causa exatamente `chegada fora da janela de HE`. A causa proposta passa por ambos os filtros sem gerar pendência. `app/ponto/janela_he.py:356-367`, `app/ponto/services/espelho.py:762-764`, `:1320-1322`. |
| Retenção | Lê protestos, veredito e lâmpadas da célula, incluindo a isenção L-033 da pausa. `app/folha/export.py:1325-1353`, `:1422-1429`, `:1482-1488`. |
| Retenção HE | Lê pendências próprias de HE e limite de decisão. A nova causa fica fora por construção do filtro anterior. `app/folha/porta_export.py:181-229`, `app/folha/export.py:1109-1144`. |
| Sinais | Receivers de batida, ausência e justificativa chamam o cartório após eventos próprios. `app/ponto/signals.py:97-114`, `:167-204`. Não encontrei disparo por publicação CxR `[nao verificado]`. Sinais C13 de par relâmpago leem snapshot próprio. `app/ponto/services/par_relampago_na_lista.py:302-378`. |
| Vigia de pausa | Consulta a mesma função `nao_retem_pela_pausa` da retenção. `app/folha/services/vigia_pausa.py:48-74`. |
| Vigia do fio | A presença de novo dia com dono BATIDA/CADASTRO pode mudar o balde de diagnóstico para `fio_do_admin`, mantendo a fonte da lista. `app/escala/services/cadastro_realidade.py:1365-1387`, `app/chamados/services/vigia_fio.py:185-216`, `:252-279`. |
| Vigia do export | Atualiza retrato HE com pendências da medição e guarda de competência entregue. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29-60`. |
| Pauta de discordantes | Um dia já discordante, ativo e sem fio que muda de ESTRUTURA para CADASTRO pode gerar Pauta DP pelo caminho existente. `app/ponto/management/commands/pautas_discordantes.py:72-86`, `:116-134`, `app/ponto/services/pautas_dos_discordantes.py:46-98`, `:147-165`, `:201-213`. |

## Efeito sobre a razão da sobra

`app/escala/utils.py:1028-1058`, `:2231` consulta `cxr_lavrado` para classificar uma sobra. O classificador distingue miolo e sobra de turno fechado. A nova pertinência do dia pode trocar o rótulo externo `PERIODO_ADICIONAL` por `PERIODO_FORA_ESCALA_CADASTRO`. `app/escala/orfa_classe.py:91-119`. Este comportamento por pertinência já é testado em `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:834-862`.

A razão pode chegar à ata em julgamento posterior, ao texto do espelho, PDF e calendário. `app/ponto/services/cartorio.py:807-810`, `app/escala/services/leitor_celula.py:247-275`, `app/ponto/services/espelho.py:775-782`, `app/colaboradores/services/calendario.py:746`, `app/relatorios/pdf_espelho.py:594`, `app/templates/ponto/espelho.html:267`.

O supra-juiz usa a razão no detalhe de um código cujo predicado depende de horas realizadas e existência de órfãs. `app/ponto/supra_juiz.py:565-586`. A razão que alimenta ponta faltante é especificamente `SAIDA_SEM_ENTRADA`, ramo independente da CxR. `app/escala/orfa_classe.py:48-55`. Os marcos faltantes e protestos comandam a emissão de perguntas. `app/ponto/services/cartorio.py:1657`, `:1739-1750`, `:2141-2177`.

A identificação do turno aberto utiliza instante da batida vinculada à sobra. `app/ponto/juiz_dia_aberto.py:12-23`, `app/escala/services/leitor_celula.py:278-327`. Uma alteração exclusiva na razão não muda essa identificação.

A conveniência de distinguir a causa de pausa na classificação de uma sobra externa demanda RED e medição. Aval para mudar o classificador vigente `[nao verificado]`. Excluir globalmente essa causa de `cxr_lavrado` alteraria a leitura do E6.

## Contadores, deduplicação e sonda

- `app/ponto/management/commands/diff_janela_he.py:58-71`, `:130-134` conta a lista inteira com rótulo de dias retirados da janela pela L-084. Serve o filtro de x_3 para `l084_pausa`.
- `app/ponto/management/commands/diff_reclassificar_partido.py:204-229`, `:315-329` tem o mesmo problema, contando toda a lista como dias que deixaram de gerar pontualidade. A raia omitiu esse consumidor.
- `app/ponto/services/fechamento.py:120-124` concatena listas das fatias. Dedupe de x_3 por instância precisa de RED de duplicação entre fatias.
- `app/ponto/services/cxr_na_lista.py:27`, `:47-79` permite `medir(agora=..., competencias=4)`, cobrindo uma janela maior que as duas competências usuais. O comando `app/ponto/management/commands/lavrar_cxr_do_motor.py:23-43` é dry por padrão.
- `app/ponto/services/cxr_na_lista.py:142-162` grava exclusivamente `MetricaSnapshot` quando chamada a lavra. `app/config/crons.py:1915-1935` posiciona a lavra existente após cartório e vigia pareador, antes do selo export.
- O medidor inclui batidas de colaboradores desligados através de `_base_manager`, sem filtro de situação. `app/ponto/services/cxr_na_lista.py:68-79`. Desligados não retêm folha. `app/folha/export.py:1376-1407`.

DIFF de frota, imutabilidade efetiva de rubricas, incidência das novas razões, perguntas, retenções e pautas na população x_1 `[nao verificado]`.

## 20/12 09:54 · sessao 3ed2e80d38a6 · - · - · origem=Ronald (tmux)

**Recorte da raia**

- Aproveitar o acusador da pausa, os deltas assinados, a causa `l084_pausa`, a deduplicação por dia e a comparação com todas as pausas declaradas. O aval está em `app/docs/CORTES.md:518`.
- Adaptar a obtenção dos marcos à autoridade existente `EscalaColaborador.pausas_do_dia` (`app/escala/models.py:1313-1355`) e a cronologia a `cadeia_do_dia` (`app/escala/utils.py:354-364`).
- Descartar a reconciliação das lâmpadas e órfãs do trecho METADE PAUSA. A guarda vigente atua nos dois ramos e preserva a exceção cumulativa de 90/15 minutos (`app/escala/utils.py:515-521,594-605,669-688`, `app/docs/CORTES.md:672`).
- Preservar o casador. A autoridade declarada da ocupação é `_match_marcos` (`app/core/juizes.py:222`). A leitura do papel do par já chegou à fonte (`app/escala/utils.py:450-487,617-659`).
- A alimentação pelo papel da ata já existe no pareador financeiro (`app/ponto/motor_calculo_v2.py:528-554`) e em `turnos_do_colab` (`app/ponto/turnos.py:1905`). Ainda falta em `_turnos_do_juiz` (`app/ponto/motor_calculo_v2.py:970-985`, `app/ponto/turnos.py:1526-1544`). Este trecho pertence à entrada única da DIA.
- O hunk antigo de atualização das linhas da catraca perdeu validade. Hoje ela compara contagens de ocorrências (`app/core/tests/test_medida_turno_do_par.py:250-257,535-550`).

**RED e respostas**

| Caso | Resposta | Fonte |
|---|---|---|
| Ambas as pontas >180 | Acusa, independentemente da ocupação | `CORTES.md:518` |
| Uma ponta longe ou exatamente 180 | Sem causa nova | `LEIS.md:118`, `motor_calculo_v2.py:2186` |
| Pausa abaixo do piso | Sem causa nova. A geometria continua pelo casador | `turnos.py:525-549`, `utils.py:453-469` |
| Meia pausa órfã, par completo pelo juiz | Acusa se ambas distâncias excederem 180 | `CORTES.md:518` |
| Meia pausa realmente ausente | Segue pergunta legítima, furo exclusivamente de intervalo pagável | `LEIS.md:83` |
| Dois pares | Verifica ambos contra todas as pausas cadastradas, dedupe da causa por dia | `models.py:1313-1355`, x3 acusador |
| Meia-noite | Instantes absolutos pela cadeia, dia do turno | `utils.py:331-364` |
| Célula existente sem marco de pausa | Sem comparando válido, motivo de CADASTRO | `models.py:1344-1355`, `PROMPTS.md:2095` |
| Desligamento atual | Histórico apurável segue elegível | `turnos.py:2327-2351` |
| Exportada 09/2026 | Medida em memória, gravado preservado | `LEIS.md:160-161` |

Mutantes do acusador a eliminar incluem trocar AND por OR, usar `>=180`, comparar apenas a primeira pausa declarada, trocar `all` por `any`, usar a data civil ou HH:MM e manter dedupe entre colaboradores. Os controles antigos de ocupação seguem pelos testes `app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:30-70,95-114` e pelo corte `app/docs/CORTES.md:672`. Execução dos RED e DIFF [nao verificado].

**Ordem**

1. INTERVALO pousa sozinha, concentrando a decisão de intervalo em `periodos_do_dia` (`app/docs/CORTES.md:794,845`). A alteração de previsto no builder está registrada em `app/docs/RELATO.md:1704`.
2. Respeitar ABONO nos arquivos compartilhados antes de alterações concorrentes em turnos/ausência. `app/docs/BACKLOG.md:1372,2326`, `app/escala/utils.py:1274-1313`, `app/ponto/turnos.py:2867-2890`, `app/ponto/services/ausencia.py:1989`. Ordem absoluta entre ABONO e INTERVALO [nao verificado].
3. DIA resolve entrada única antes dos sítios do motor e integra após INTERVALO (`app/docs/CORTES.md:842-849`).
4. ATA-PAUSA entra como fatia da DIA se consome a entrada ainda em unificação, conforme a regra expressa `app/docs/CORTES.md:854-855`. O BACKLOG registra ATA interrompida, com DIFF antigo inválido e classe L-084 externa somente registrada em `app/docs/BACKLOG.md:1941`.

## 20/12 09:51 · sessao 484b1066b922 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o desenho e reconferir antes de abrir construtor | onde: bin/sombra.sh:77

## 1. Conferência de E1 a E9

A decisão de redesenhar está amparada pelo corte do LAÇO por classe. A construção permanece suspensa até a conferência do desenho corrigido. (`app/docs/CORTES.md:856-857`, `CLAUDE.md:162-167,214-219`).

| Item | Veredito do desenho | Conferência da origem |
|---|---|---|
| E1 | **Vermelho** | Retirar a anotação de dentro da vez cura parte do bloqueio 4. Falta transportar o bruto entre processos, retirar a espera antes do repasse de sinais e tratar a abertura e o fechamento sob trava herdada. `bin/suite.sh:210-223,962-979`, `bin/sombra.sh:77-79`, `bin/sombra_trava.sh:21-38`. |
| E2 | **Verde com correção de escopo** | Restituir o Bash direto cura os bloqueios 1 e 5, desde que a medida conte somente `LANCADO` e a chamada própria da ACORDA continue registrada na fatia a. `bin/acorda.py:196-229,258-261,270-300`, `bin/codex_admissao.py:295-305`. |
| E3 | **Vermelho** | Eliminar intervalos temporais é correto. Um caminho declarado antecipadamente ainda pode apontar para recibo velho. Falta estabelecer quais portas efetivamente conhecem o recibo e sua identidade. `bin/registro_job.py:429,518,530-597,681`. |
| E4 | **Verde na origem do bloqueio 3** | Retirar a escrita auxiliar elimina a segunda operação de disco fora do orçamento. A cobertura das perdas sem rastro continua indeterminada. `bin/registro_job.py:74-91,391-405,616-622`. |
| E5 | **Verde condicionado** | O isolamento precisa alcançar todas as chamadas e os próprios erros de redirecionamento do Bash. O fallback para FD 2 pode reproduzir o bloqueio 6. `bin/volta_intermediaria.sh:38-57`, `bin/suite_impacto_host.sh:19-33`. |
| E6 | **Vermelho** | A direção é correta. Faltam o bruto da volta composta, a distinção entre RC do transporte e do executor, e a aplicação da decisão também na API Python. `bin/volta_intermediaria.sh:38-63,117-150`, `bin/suite.sh:701-723,833-857`, `bin/registro_job.py:407-414,727-732`. |
| E7 | **Vermelho** | A árvore tem dois componentes e a rota remota sai antes da medição VM. A obra também precisa seguir pelo caminho seletivo da volta. `bin/suite.sh:180-195,307-314,668-679,875-876,935-944`. |
| E8 | **Verde condicionado** | Restaurar o contrato de montagem fecha o bloqueio 9. A prova deslocada precisa exercitar a porta verdadeira, com escritor presente e ausente. `bin/tests/test_suite_impacto_host_mundo.sh:163-218`, `bin/tests/test_registro_job.sh:606-615`. |
| E9 | **Verde no desenho** | O recuperador existente atende ao caso local. Sua chamada deve anteceder a leitura da medida, dentro do orçamento desta. `bin/registro_job.py:365-389,616-648`. |

Há ainda uma incompatibilidade com o princípio geral de x_1. A entrada `executa`, que permanece na fatia a, segura o nascimento do comando no pipe enquanto publica `rodando` e chama o recuperador. Também acrescenta tratadores de sinais. A retirada desse intermediário da ACORDA resolve apenas um dos seus produtores. O desenho precisa explicitar o encaixe da entrada usada pelos lançadores da sessão. (`bin/registro_job.py:429-518`, `x_3_contrato_atual.md:8-9`).

## 2. E2, E3 e E4 perante o contrato e o aval

### E2 — A ACORDA

Cabe deslocar **o registro dos lançamentos efetuados pela ACORDA** para a fatia b.

A frase que decide é:

> a parte dependente (o lancador e o selo dele) sai da fatia a, espera e puxa a PETREA-CODEX-1212-0945.

(`x_3_contrato_atual.md:14`).

A condição de PRONTO 1 já está explicitamente subordinada à fatia b, em `x_3_contrato_atual.md:11`. O aval preserva o universo inteiro e proíbe mudar o fluxo ou a ordem dos jobs. (`app/docs/CORTES.md:756`).

A chamada da própria ACORDA possui abertura e fechamento independentes do Bash que ela dispara. Sua retirada integral excederia a parte dependente identificada. (`bin/acorda.py:270-300`, `x_3_contrato_atual.md:7,13`).

**Frase corrigida de E2:** restaurar `_executa` e sua chamada ao texto da main. Conservar o registro da passagem própria da ACORDA na fatia a. Os disparos ficam descobertos, um por evento `LANCADO`, até a entrega dependente da fatia b. (`bin/acorda.py:196-229,258-261,270-300`, `bin/rc_sem_colher.py:299-309`).

### E3 — INDETERMINADO

Cabe no contrato. A frase decisiva é:

> Cobertura indeterminada impede declarar PRONTO.

(`x_3_contrato_atual.md:10`).

A mesma linha exige que `r.rc` novo sem registro que o aponte conte como DESCOBERTO. Portanto, INDETERMINADO cabe para associação ambígua ou identidade insuficiente. O recibo comprovadamente sem registro continua DESCOBERTO.

**Frase corrigida de E3:** um recibo cobre a tentativa que comprovadamente o produziu, mediante identidade ou referência conhecida pelo dono no fechamento. Recibo sem vínculo conta como DESCOBERTO. Associação ambígua conta como INDETERMINADO. O horário serve para delimitar a janela da medida. (`x_3_contrato_atual.md:10`, `bin/registro_job.py:530-597`).

### E4 — Arquivo de perdas

A retirada cabe no corte. O contrato exige o comportamento do instrumento, sem exigir esse arquivo auxiliar.

> Toda operacao tem prazo de 2 s, trava inclusa.

(`x_3_contrato_atual.md:30`).

O arquivo atual viola esse orçamento. Sua eliminação resolve a origem específica do bloqueio. (`bin/registro_job.py:74-91,391-405`).

**Frase corrigida de E4:** abertura frustrada com rastro independente conta como DESCOBERTO. Perda sem rastro tem quantidade desconhecida e mantém a cobertura indeterminada. O aviso usa o canal admissível de E5. A medida declara o corte temporal utilizado e a impossibilidade de fechar o censo por si só. (`bin/registro_job.py:616-636`, `x_3_contrato_atual.md:10,30`).

## 3. E1 — Onde termina a trava

### Suite [nao verificado]

O dono da vez é `trava_teste.sh`, que abre o FD 9, adquire o `flock`, executa o comando e marca a devolução da vez no EXIT. (`bin/trava_teste.sh:35-42`).

O Bash de `--na-vez` conhece o bruto em `_NV_RC`. A suite exterior conhece o RC devolvido pela trava, já traduzido. São processos distintos. (`bin/suite.sh:210-223,936-946,962,991-998`).

O fechamento cabe na suite exterior, depois de `_espera_rc` e da leitura de `_RCF`, em `bin/suite.sh:990-998`.

O recorte precisa preservar a função de prontidão de `_RCF`. Atualmente, o laço de repasse de sinais termina quando esse arquivo recebe conteúdo. Antecipar sua escrita durante o `--na-vez` pode antecipar a saída do laço. (`bin/suite.sh:959-979`).

Também é preciso retirar a anotação durável do executor em `bin/suite.sh:964-966`, situada depois do nascimento do filho e antes do repasse de TERM, INT e HUP. A identidade deve ser observada enquanto disponível. A publicação vem depois da vez.

### Sombra

O dono efetivo é o processo que realizou `exec 8>>...`, adquiriu o `flock` e definiu `SOMBRA_TRAVA_ID="$$-$t0"`. A marca `SOMBRA_TRAVA_HERDADA` faz os filhos reutilizarem a trava. (`bin/sombra_trava.sh:21-38`).

| Caminho | Dono e ponto de fechamento |
|---|---|
| Sombra direta | O shell de `sombra.sh`, após a operação e a efetiva devolução da trava. Abrange as saídas de `falhou`, o `exit` de `--com-a-sombra` e o epílogo. `bin/sombra.sh:105,592-615,641-652`. |
| `simular_folha foto` direto | O shell de `simular_folha.sh`, na saída após a foto e seu carimbo. `bin/simular_folha.sh:67-77`. |
| `simular_folha par` | O shell do `par`, depois das duas fotos e da comparação. `bin/simular_folha.sh:96-101`. |
| `diff_janela_he_total` | O shell do diff, depois da medição e do carimbo da trava. `bin/diff_janela_he_total.sh:17-22,30-42`. |

O problema adicional está na **abertura** de `sombra.sh:77`. Os chamadores acima já possuem a trava quando entram em `--conferir` ou `--cobre-competencia`. Mover somente o fechamento conserva a escrita sob trava.

Além disso, o pai tentar fechar um ID reservado pelo filho será recusado pela autoridade atual de `registro_job.py:273,297-299,344-359`.

**Frase corrigida de E1:** abertura e fechamento do registro ficam fora da ocupação da trava operacional. A subporta entrega os fatos ao lançador que possui autoridade sobre sua tentativa. Na sombra herdada, a devolução depende do titular efetivo, preservando a posse durante toda a operação. O desenho do repasse e da autoridade das tentativas filhas precisa estar definido antes da construção. (`bin/sombra_trava.sh:4-7,21-38`, `bin/registro_job.py:297-299`).

O repasse completo desses fatos pelos canais atuais, para todos os comandos admitidos por `--com-a-sombra`, está [nao verificado].

## 4. E3 — Recibo disponível em cada porta

| Porta | Fato conhecido no fechamento | Caminho até o registro |
|---|---|---|
| Suite VM | Bruto de `--na-vez`, RC final colhido em `_RCF`, árvore medida. `_RCF` é temporário e apagado. `bin/suite.sh:210-223,935-944,990-998`. | Fechamento do ID da suite exterior, em `bin/suite.sh:42-46`. Falta o repasse do bruto. |
| Suite pista | ID aceito `host:id`, recibo de espera, RC observado, log e decisão da rota. `bin/suite.sh:711-724,735-759,833-857`. | Hoje `anota --pista` e `fecha`. Os IDs aceitos precisam chegar à conclusão mesmo após uma repetição. `bin/registro_job.py:315-333`. |
| Volta inteira | `OUT.log`, `OUT.porque`, `OUT.fim` e RC composto. `bin/volta_intermediaria.sh:117-150`. | `_JOB_PROVA` pode apontar para `OUT.log` no fechamento. |
| Volta somente host | Saída da bateria, RC recebido e RC traduzido. `bin/volta_intermediaria.sh:38-63`. | `_job_fecha`, com bruto capturado dentro de `_roda_host`. |
| Sombra | RC da operação e, em `--rodar`, o caminho do `.out`. `bin/sombra.sh:615,636-652`. | `_job_fecha` atualmente aponta genericamente para a porta. `bin/sombra.sh:67-74`. |
| Selos de host | RC da bateria e entregas temporárias do MUNDO. `bin/suite_impacto_host.sh:35-85,443-462`. | Fechamento do ID próprio. Os recibos temporários são removidos pela limpeza. `bin/suite_impacto_host.sh:399`. |
| ACORDA | Recibo que destrava a etapa anterior, caminho do próximo lançador, geração e PID anunciado. `bin/acorda.py:95-114,243-261`. | Registro próprio da passagem. O disparo distinto será registrado na b. |
| `executa` | RC colhido pelo `waitpid` e referências fornecidas pela sessão. `bin/registro_job.py:505-518,675-683`. | `fecha_porta` → `termina` → `_resultado` → publicação durável. `bin/registro_job.py:335-359,407-414`. |

O `r.rc` da etapa é escrito pelo `lanca.sh` da sessão. As portas internas não recebem automaticamente esse caminho. (`bin/codex_pergunta.sh:101-103`).

O contraexemplo decisivo é `executa --evidencia caminho/r.rc`. A referência pode ser declarada antes da execução e gravada depois, ainda apontando para um recibo deixado por tentativa anterior. (`bin/registro_job.py:429,518,681,713-714`).

Permanecem indeterminados:

- Recibos reutilizados cuja tentativa produtora não foi comprovada.
- Rastros de pista ou vaga sem identidade suficiente para associação.
- Perdas sem qualquer fonte independente observável.

(`bin/registro_job.py:530-597,619-620`).

Uma porta direta com estado final e decisão próprios pode ter cobertura pelo seu ID. Exigir universalmente um `r.rc` dessa porta introduziria uma condição impossível para chamadas como `suite --help`. (`bin/suite.sh:252`, `x_3_contrato_atual.md:7-10`).

## 5. E8 — Retorno à main

O produtor da montagem é o helper da árvore do executor. Ele mede a porta da candidata e entrega `.out`, `.rc` e `.sha256`. O leitor da candidata julga esses arquivos. (`bin/suite_impacto_host.sh:443-450`, `bin/tests/test_suite_impacto_host_mundo.sh:174-192`).

### O retorno dos três arquivos

| Arquivo | Volta ao texto anterior apresentado em x_6 | Precisa ficar |
|---|---|---|
| `bin/tests/test_suite_impacto_host_mundo.sh` | Retirar segunda variante, importação e inspeção do escritor, marca obrigatória, despacho exclusivo de R18 e chamadas cruzadas ao selo do registro. Linhas 19-24, 106-171, 193-218, 225-227, 408-413, 577-687. | Fotografia da porta, SHA, prova Git real, montagens, fronteira de escrita, RC e saída, teto, limpeza, recusas de entregas inválidas e execução real ao final. Linhas 7-12, 25-105, 113-135, 174-192, 414-426, 689-703. |
| `bin/tests/test_suite_impacto.py` | Retirar a fixture acrescentada para o registro e o teste de JSON. Restaurar a cópia específica de `vizinhos_da_volta.py`. Linhas 89-91, 117-119, 999-1010. | Teste anterior de host vermelho, diagnóstico, RC, limpeza e demais testes de impacto. Linhas 992-997, 1012 em diante. |
| `bin/tests/test_volta_intermediaria_rc.sh` | Restaurar `mktemp` com TMPDIR original. Retirar cópia/importação do escritor, guarda específica da sua pasta e contagem de 40 JSON. Linhas 11-37, 171-189. | Matriz anterior de vereditos, RCs e mutantes. Linhas 43-170. |

A volta integral dos hunks desses arquivos está demonstrada pelo diff fornecido. Igualdade independente com o blob da main [nao verificado].

**Condição de segurança da restauração:** qualquer fixture que conserve o escritor disponível precisa conservar o desvio da raiz de registro para o descartável. `raiz_padrao()` prefere a árvore viva quando a variável própria está ausente. (`bin/registro_job.py:59-68`). A prova deslocada fica nas fixtures isoladas do selo próprio. (`bin/tests/test_registro_job.sh:179-198,355-386`).

## 6. Recortes para o brief do construtor

O corte vigente determina que o brief leve os trechos recortados e diga **“comece daqui; explore so o que faltar”**. (`app/docs/CORTES.md:860`).

Os recortes abaixo identificam o encaixe a corrigir após a reconferência.

### Portas

| Arquivo e linhas atuais | Trecho a mudar | Escritores e leitores |
|---|---|---|
| `bin/acorda.py:196-218,260` | `comando = [sys.executable, ...]`, `_executa(..., raiz, passo.sha)` | ACORDA escreve argv/GO. Titular lê e lança. Restaurar argv direto do Bash. |
| `bin/acorda.py:270-300` | `RJ.abre_porta(...)`, `RJ.fecha_porta(...)` | ACORDA fornece fatos da própria passagem. Módulo publica. Adequar E5/E6 e conservar o ID pai. |
| `bin/suite.sh:42-71` | `_job_fecha`, `_JOB_OBRA`, `abre`, `REGISTRO_SUITE_ID` | Suite exterior fornece declaração e decisão. Subporta herda identidade. |
| `bin/suite.sh:210-223` | `_JOB_BRUTO=$_NV_RC`, `anota ... --bruto`, tradução 3→1 | Subporta fornece bruto. Suite exterior recebe os fatos após a vez. |
| `bin/suite.sh:307-314` | `bash ... --somente-host`, `python3 ... vizinhos_da_volta.py` | Suite fornece obra e canal de aviso aos dois caminhos. |
| `bin/suite.sh:701-723,833-876` | `_rp_executa`, `anota --pista`, `_JOB_BRUTO`, `_JOB_DECISAO` | Rota fornece identidade, bruto observado e decisão. Reiniciar fatos de cada pedido, conservando os IDs aceitos. |
| `bin/suite.sh:935-998` | `_mede_arvore`, `_RCF`, `anota --executor`, `_espera_rc`, `exit "$_RC_RUN"` | Medidor fornece árvore. Filho fornece RC. Pai colhe fatos e publica depois da devolução da vez. |
| `bin/volta_intermediaria.sh:19-63` | `_job_fecha`, `_JOB_OBRA`, `aviso_fd`, `_roda_host` | Host fornece saída e RC. Volta traduz e decide. Guardar o bruto antes do `case`. |
| `bin/volta_intermediaria.sh:96-150` | Chamadas de suite, `testes_rc`, `rc_final`, `_JOB_PROVA` | Ruff e suite fornecem resultados. A volta decide o composto. Preservar `.log`, `.fim` e RC. |
| `bin/suite_impacto_host.sh:19-33,313,399,459-462` | `REGISTRO_JOB_AVISO_FD:-2`, `abre`, decisão de bwrap e EXIT | Host fornece fatos à conclusão. Volta lê o diagnóstico operacional. |
| `bin/sombra.sh:68-82,592-652` | `_job_fecha`, `abre`, `trap EXIT`, ramos com trava | Sombra fornece fatos. Titular da trava e dono da tentativa precisam ter o encaixe definido conforme seção 3. |

O trecho original de liberação e os produtores de herança a considerar no desenho são `bin/sombra_trava.sh:21-39`, `bin/simular_folha.sh:67-77,96-101` e `bin/diff_janela_he_total.sh:17-42`.

O caminho seletivo da obra atravessa `bin/vizinhos_da_volta.py:27-33` e `bin/suite_impacto.py:298-306`, com ambiente herdado.

### Escritor único

| Recorte de `bin/registro_job.py` | Trecho atual e destino |
|---|---|
| 32-56, 74-91 | `avisa`, `prazo`, `_abertura_perdida`. Eliminar a persistência auxiliar e garantir aviso admissível. |
| 254-286 | `_referencia`, declaração da reserva. Receber os fatos autorizados da porta. |
| 315-359 | `anota`, `_resultado`, `termina`. Colher bruto, referências e árvore na conclusão, preservando autoridade e idempotência. |
| 391-414 | `abre_porta`, `fecha_porta`. Retirar perdas auxiliares e o preenchimento automático de bruto com RC final. |
| 429-518 | `executa`, pipe de autorização, repasse de sinais e espera. Resolver a incompatibilidade com o princípio de observação de x_1. |
| 525-614 | `_cobertura`, agrupamento por intervalos, `_perdas`. Retirar as inferências de identidade e o leitor do arquivo eliminado. |
| 616-663 | `medida`. Recuperar primeiro, ler depois, contar as pendências e declarar o corte da janela. |
| 675-732 | Argumentos e despachos CLI. Transportar os fatos do fechamento e exigir a decisão para qualquer causa declarada. |

As portas são produtoras dos fatos. O módulo é escritor dos JSON por `_publica_novo` e `_publica`, reutilizando a publicação durável existente. Os leitores são `_le`, `recupera` e `medida`. (`bin/registro_job.py:199-245,374-389,625-648`, `bin/colher_rc.py:66-83`).

### Duas correções adicionais do texto

**E6.** A frase deve aplicar a exigência de decisão tanto à CLI quanto à API Python. Bruto ausente permanece `null`, inclusive quando a decisão da porta é conhecida. Em particular, a ausência comprovada de bwrap continua AMBIENTE com RC 1, enquanto o executor não nasceu. (`bin/registro_job.py:349-351,407-414,727-732`, `bin/suite_impacto_host.sh:313`).

**E7.** A árvore compreende SHA e descrição da medição. O campo atual aceita exclusivamente SHA de 40 caracteres. A declaração deve aproveitar também a foto da pista e distinguir medida anterior à vez de execução reconferida. A obra deve vir do motivo válido, observando que `volta-inteira <base>` tem significado interno. (`bin/registro_job.py:286`, `bin/suite.sh:180-195,205-208,372-377,668-679`).

Há outra omissão contratual na própria declaração. O aval exige comando, e a reserva atual não possui esse campo. A representação segura do comando precisa estar definida, preservando a exclusão de segredos e texto livre. (`app/docs/CORTES.md:756`, `bin/registro_job.py:269-286`, `x_3_contrato_atual.md:30`).

## 7. Mordida dos REDs

| RED | Lacuna do caso enunciado | Correção no selo existente |
|---|---|---|
| E1 | Pode passar se a disputa ocorrer fora da escrita bloqueante. R7 usa travas simuladas. | Usar as travas reais em mundo descartável, sincronização por condição observada e casos direto/herdado. Cobrar abertura, fechamento e devolução da vez. `bin/tests/test_registro_job.sh:200-228,454`. |
| E2 | Igualdade do arquivo inteiro eliminaria o registro próprio da ACORDA. O teste atual verifica apenas o final do argv. | Cobrar argv completo do executor, Bash direto e registro próprio da passagem, inclusive com escritor indisponível. `bin/tests/test_registro_job.sh:263-294,496-532`. |
| E3 | O relance isolado pode passar se a medida classificar tudo como descoberto. R16 omite dois eventos reais. | Cobrar caso positivo de vínculo único, recibo velho, relance, etapa preparada previamente e os três eventos do produtor. Contagens esperadas distintas. `bin/tests/test_registro_job.sh:552-584`, `bin/acorda.py:258-261`. |
| E4 | Uma escrita indevida rápida passa pelo teste exclusivamente cronometricado. | Observar chamadas de escrita após expiração do orçamento e cobrar RC preservado, com e sem rastro independente. `bin/tests/test_registro_job.sh:100-117,535-549`. |
| E5 | O caso atual utiliza FD válido. O RC isoladamente pode esconder saída adulterada. | Forçar indisponibilidade real do canal e conferir RC 1 e diagnóstico original. `bin/tests/test_registro_job.sh:240-246`. |
| E6 | Os dois contraexemplos deixam passar causa sem decisão e bruto inventado em TERM. | Cobrar tradução 1→71, repetição antes do bruto, causa sem decisão, ausência de executor e preservação do RC operacional. `bin/tests/test_re

[truncado em 20000 de 22338 caracteres]

## 20/12 09:50 · sessao 3c87e2b01b86 · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: revisar D1 para abranger o fim derivado na reabertura | onde: app/ponto/models.py:917

**D5 acionada.** Existe um caminho adicional em que a porta altera uma ausência existente e ultrapassa o intervalo previsto por D1.

- A porta seleciona a rejeitada pelo colaborador, tipo e data inicial. `app/ponto/services/ausencia.py:516-576`
- A reabertura chama `mudar_estado`, que inclui `data_fim` entre os campos gravados. `app/ponto/services/ausencia.py:1550`, `:1171-1175`
- O modelo deriva `data_fim` quando o fim está nulo, `dias_corridos > 1` e o tipo possui duração determinada. `app/ponto/models.py:917-922`
- O comando existente de cura dessas inconsistências exclui expressamente as rejeitadas. `app/ponto/management/commands/curar_ausencia_sem_fim.py:29-31`

### Reprodução deduzida por leitura

Considere o cenário T1 com uma diferença na linha preexistente.

| Campo | Valor |
|---|---|
| Data | 20/10/2026 |
| Status | rejeitada |
| Data fim | NULL |
| Dias corridos | 2 |

Com corte 21, D1 examinaria somente 20/10. A reabertura derivaria e gravaria o fim em 21/10, alcançando a competência 11 entregue. `app/ponto/janelas.py:36-45`, `app/ponto/models.py:917-922`

A existência dessa combinação no acervo de produção está [nao verificado].

### Entrega

O próximo brief precisa contemplar também o fim que a porta derivará de `dias_corridos`, utilizando a autoridade existente em `app/ponto/services/ausencia.py:245-257`, e acrescentar um RED para essa condição.

Interrompi a construção conforme D5. Nenhum arquivo foi alterado. D1–D4, T1–T7, sintaxe, REDs e mutantes permanecem pendentes [nao verificado].

## 20/12 09:50 · sessao 6d2882dfaae5 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: devolver ao construtor para corrigir a incoerencia entre as leituras | onde: app/api/views.py:1094,1121,1156

## 1. Paridade entre GET v2 e detalhe web

Para o titular comum, com dados estáveis, os dois leitores consultam o mesmo universo do fio e delegam aos mesmos juízes. `app/api/views.py:1007,1094,1121`, `app/chamados/views.py:223-236`.

| Caso | Resultado | Referência |
|---|---|---|
| Disputa própria eleita | Mesma espera | `app/chamados/services/fio.py:260-276` |
| Disputa própria não eleita pelo container | Excluída do rótulo | `app/chamados/services/fio.py:267-275` |
| Disputa externa eleita | Perguntas externas excluídas | `app/chamados/services/fio.py:265-275` |
| Disputa fechada | Perguntas excluídas | `app/chamados/services/fio.py:327-334` |
| Destino distinto | Espera no destino ou, na ausência dele, no container | `app/chamados/services/fio.py:98-118,344-347` |
| Chamado silenciado | Ausente do GET. Detalhe mostra o estado | `app/chamados/services/janela_colab.py:70-74`, `app/chamados/views.py:223-236` |
| GLPI com registro local correspondente | Mesma preparação da espera | `app/chamados/views.py:281-293`, `app/templates/chamados/detalhe.html:38-47` |

A exclusão de perguntas externas é distinta da eleição do cabeçalho. Uma pergunta própria oriunda de outro container eleito pode apontar para esse cartão. Ambos os leitores conservam essa pergunta no universo da espera. `app/chamados/services/fio.py:265-275,344-349`.

**Titular que também é gestor.** Com chamado aberto próprio e pergunta viva pendente, o GET mostra «Falta a sua resposta» e o detalhe web mostra «Com o DP». A divergência foi expressamente autorizada no brief e está coberta por T2. `x_3_brief.md:11`, `app/chamados/views.py:38-41,223-226`, `app/api/views.py:958-962,1121`, `app/api/tests/test_rotulo_da_espera_no_app.py:256-263`.

### FILA 1 — Colisão de identificadores GLPI

Chamado interno #42 e chamado #7 com `ticket_id_glpi=42`. O detalhe GLPI procura primeiro o chamado interno #42 e redireciona para ele, enquanto o GET serializa #7. Problema anterior à obra. `app/chamados/models.py:53`, `app/chamados/views.py:244-250`, `app/api/views.py:1115-1121`.

Ocorrência em produção [nao verificado].

## 2. Substituição das instâncias

A i6 corrigiu a substituição direta que afetava `pode_solicitar_correcao` na i5. O argumento agora é o mesmo da main. `app/api/views.py:1156`.

Entretanto, existem três leituras relevantes no mesmo cartão.

| Campo | Instância utilizada |
|---|---|
| `perguntas_disputa` | Consulta anterior do app |
| `status_display` | Universo do fio, preferindo a instância anterior quando encontrada pelo PK |
| `pode_solicitar_correcao` | Instância recém-carregada do fio |

`app/api/views.py:991,1007-1017,1094,1121,1130-1156`.

As instâncias podem discordar quando uma resposta, reabertura ou outro ato ocorre entre as cargas. T1 comprova precisamente essa situação, inclusive exigindo que o payload ainda contenha a resposta anterior. `app/api/tests/test_rotulo_da_espera_no_app.py:235-254`.

Isso resolve a corrida específica da i5. A igualdade do booleano com a main em todos os casos continua comprometida pelo BLOQUEIA 2 abaixo.

## 3. Consumidores de `status_display`

- Os detalhes web e o cartão de atendimento renderizam `|espera`. A cor é selecionada pelo código `status_local`. `app/templates/chamados/detalhe.html:38-47`, `app/templates/chamados/detalhe_local.html:45-54`, `app/templates/chamados/partials/_card_atendimento.html:18-24`.
- O filtro `espera` delega a `rotulo_para_pessoa`. `app/chamados/templatetags/chamados_tags.py:72-79`.
- O GET conserva o código em `status` e entrega a palavra em `status_display`. `app/api/views.py:1118-1121`.

A busca na cópia não localizou um consumidor JS ou nativo que compare o texto recebido. Compatibilidade dos filtros, cores e comparações do aplicativo instalado [nao verificado].

## 4. Custo

No cenário de perguntas vivas e pendentes de R10, a contagem estática de julgamentos frios do C6 é a seguinte.

| Versão | Uma pergunta | Cinco perguntas |
|---|---:|---:|
| Main | 2 | 6 |
| i5 | 1 | 5 |
| i6 | 2 | 6 |

A consulta julga todas. Na i6, a correção julga adicionalmente a primeira pendente da carga do fio, por curto-circuito. O rótulo reutiliza os julgamentos anteriores nesse cenário. `app/chamados/services/pergunta_no_app.py:65-67`, `app/chamados/juizes.py:963-978,1707-1720`, `app/api/views.py:1094,1121,1156`.

### FILA 2 — Consultas adicionais por pergunta morta datada

O achado da i5 permanece.

**Contraexemplo.** Disputa aberta no teto de duas correções, cinco perguntas sem resposta, datadas na mesma competência trancada, com células e chamados vinculados e sem toque humano posterior. A consulta inicial elimina as perguntas pelo C6. A carga do fio ainda as carrega, e cada uma volta a ser julgada pelo rótulo. Na main, o teto de correções dispensava esse julgamento adicional. `app/chamados/services/pergunta_no_app.py:65-79`, `app/chamados/services/fio.py:327-347`, `app/chamados/models.py:2700-2706`, `app/api/views.py:1094,1121`.

O cenário pode existir entre o ato de trancar e o encerramento da fila em processo separado. `app/ponto/services/fechamento.py:1790-1799`, `app/chamados/services/competencia_trancada.py:305-330`.

| Consulta adicional, com memo do request frio | Quantidade |
|---|---:|
| Empresa | 1 |
| Tranca da competência | 1 |
| Usuário de sistema existente | 1 |
| Busca de toque humano, sem testemunha, percorrendo todas as etapas | 5 por pergunta |

`app/chamados/juizes.py:1162-1208,1269-1292,1308-1332,1389-1505`, `app/core/utils.py:6-17`.

São oito consultas adicionais para uma pergunta e 28 para cinco, nessa configuração. Contagem em execução e frequência em produção [nao verificado].

Permanecem também custos anteriores à obra, como a consulta de followups dentro do laço por chamado e as resoluções de respostas dropdown. `app/api/views.py:1101-1108`, `app/chamados/models.py:4477-4500`.

## 5. POST e outras rotas

| Rota | Retorno | Referência |
|---|---|---|
| POST chamados v2 | Status da operação e aviso | `app/api/views.py:985` |
| POST abrir chamado | ID, aviso, área e categoria | `app/api/views.py:2136-2144` |
| POST responder pergunta | Status da operação, ID e instante | `app/api/views.py:2598-2602` |
| POST solicitar correção | Status da operação, contador e limite | `app/api/views.py:2665-2669` |
| GET disputa/perguntas | Pendentes, respostas e histórico | `app/api/views.py:2530-2540` |
| API chamados v1 | HTTP 410 | `app/api/views.py:867-873` |

O produtor de `status_display` de chamado localizado na API da cópia é o GET v2. `app/api/views.py:1121`.

## 6. Teste OS6 [nao verificado]

**Preservado.** O teste compila o laço real do serializador, executa os casos de disputa própria e externa e mantém as três asserções originais de ID, disponibilidade de correção e rótulo. `app/folha/tests/test_os6_botao_do_dia_c6.py:300-326`.

Sua cobertura permanece restrita ao cartão sem perguntas, com a disponibilidade de correção simulada. `app/folha/tests/test_os6_botao_do_dia_c6.py:313-321`.

## 7. RED e mutantes

O controle fornecido registra 223 testes verdes. O RED e os sete mutantes falham. `x_4_placar.txt:1-9`. [nao verificado]

| Prova | Falhas | Motivo compatível com o código |
|---|---:|---|
| RED | 16 | Ausência do rótulo da espera na main. `app/api/tests/test_rotulo_da_espera_no_app.py:86-92` |
| M1 | 16 | Retirada da espera. `app/api/tests/test_rotulo_da_espera_no_app.py:100-115,263` |
| M2 | 2 | Exclusão da morta e inclusão da pergunta não eleita. `app/api/tests/test_rotulo_da_espera_no_app.py:141-154,176-185` |
| M3 | 5 | Restrição indevida aos dois estados. `app/api/tests/test_rotulo_da_espera_no_app.py:108-115` |
| M4 | 1 | Supressão do julgamento C6 da pergunta morta. `app/api/tests/test_rotulo_da_espera_no_app.py:152-153` |
| M5 | 1 | Julgamento frio adicional antes do rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:217-218` |
| M6 | 1 | Correção indevidamente disponível após reabertura. `app/api/tests/test_rotulo_da_espera_no_app.py:235-254` |
| M7 | 1 | Julgamento frio adicional antes do rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:217-218` |

Contagens conforme `x_4_placar.txt:2-9`. O placar contém os nomes dos testes que falharam. As mensagens exatas das asserções e a confirmação dos motivos observados em execução [nao verificado]. [nao verificado]

R10 conserva a igualdade de consultas e passa a medir os julgamentos frios antes da produção do rótulo. R6 exige efetivamente a passagem pelo juiz C6. Ambos têm mordida demonstrável. `app/api/tests/test_rotulo_da_espera_no_app.py:152-153,201-233`.

### Classes de reprovação

| Classe | Verificação |
|---|---|
| Segundo juiz | Delegação aos juízes existentes. `app/chamados/services/fio.py:226-257` |
| Segundo escritor | Nenhum escritor de pergunta, disputa ou folha acrescentado ao serializador. A leitura da tranca pode alcançar o `get_or_create` preexistente de usuário de sistema. `app/api/views.py:1094,1121`, `app/core/utils.py:6-17` |
| Relógio fora da borda | Permanece possível a leitura de `localdate()` dentro do C6, pois o GET não entrega um instante comum. `app/api/views.py:991`, `app/chamados/juizes.py:649-661` |
| Derivação paralela | O predicado de espera existente é reutilizado. `app/api/views.py:1121`, `app/chamados/services/fio.py:226-252` |
| Selo sem mordida | R6, R10 e T1 possuem asserções que detectam as alterações propostas. `app/api/tests/test_rotulo_da_espera_no_app.py:152-153,217-233,254` |
| Campo com dois significados | `status_display` representa estado ou espera, conforme a regra da obra. Compatibilidade dos consumidores nativos [nao verificado]. `app/api/views.py:1118-1121`, `app/chamados/services/verbos.py:162-167` |

## 8. Resolução dos achados da i5

| Achado anterior | Resultado na i6 |
|---|---|
| Titular também gestor | Divergência autorizada pelo brief e selada por T2. `x_3_brief.md:11`, `app/api/tests/test_rotulo_da_espera_no_app.py:256-263` |
| Correção solicitada entre as cargas | Corrigido o caso específico. T1 usa a porta verdadeira e exige `False`. `app/api/tests/test_rotulo_da_espera_no_app.py:235-254` |
| Colisão GLPI | Continua na fila. `app/chamados/views.py:244-250` |
| Custo por pergunta morta datada | Continua na fila. `app/api/views.py:1094,1121` |

A resposta à pergunta sobre igualdade de `pode_solicitar_correcao` com a main **em todo caso é negativa**, pelo compartilhamento adicional do memo descrito a seguir. `app/chamados/juizes.py:957-978`, `app/api/views.py:1094,1121,1156`.

## 9. Novos bloqueios da i6 contra a main

### BLOQUEIA 1 — Rótulo de pendência simultâneo à autorização de correção

**Contraexemplo.** Um chamado aberto, uma disputa própria eleita, nenhuma correção utilizada e uma única pergunta viva de conversa, inicialmente sem resposta. `app/api/tests/test_rotulo_da_espera_no_app.py:58-70,100-106`, `app/chamados/models.py:2700-2706`.

1. O GET carrega a pergunta pendente pela consulta do app. `app/api/views.py:991`.
2. O colaborador responde por outro request. A porta grava texto, instante e ato de resposta. `app/api/views.py:2582-2596`, `app/chamados/services/disputa_emissao.py:1698-1739`.
3. O GET carrega o fio, agora com a pergunta respondida. `app/api/views.py:1007`.
4. O rótulo usa a instância pendente. A correção usa a respondida. `app/api/views.py:1094,1121,1156`.

| Campo | Main | i6 |
|---|---|---|
| `status_display` | Com o DP | Falta a sua resposta |
| `perguntas_disputa[0].respondida_em` | `null` | `null` |
| `pode_solicitar_correcao` | `True` | `True` |

`app/api/views.py:1121,1130-1156`, `app/chamados/models.py:2700-2706`, `app/chamados/services/verbos.py:114-122,162-167`.

A divergência entre payload e correção já era possível na main. A i6 acrescenta uma contradição explícita entre a cobrança de resposta e a disponibilidade de corrigir a única pergunta do cartão.

Há ainda a variante de uma pergunta nascida entre as cargas. Uma reabertura administrativa pode criar uma nova conversa após a consulta inicial. O rótulo então anuncia «Falta a sua resposta», com `perguntas_disputa` vazio. A main entregava «Com o DP» para esse chamado aberto. `app/chamados/services/acoes_disputa.py:271-284`, `app/api/views.py:991,1007-1017,1094,1121,1130-1149`.

Classificação por regressão demonstrável do contrato de apresentação. Reprodução em execução e ocorrência em produção [nao verificado].

### BLOQUEIA 2 — O rótulo pode alterar o julgamento da correção mesmo recebendo as instâncias da main

**Contraexemplo.** Disputa aberta, abaixo do teto, uma pergunta datada sem resposta, célula acusando furo e competência trancada. A fila ainda aguarda o encerramento. `app/chamados/juizes.py:1603-1607`, `app/chamados/services/competencia_trancada.py:305-330`, `app/api/tests/test_rotulo_da_espera_no_app.py:187-199`.

1. A consulta do app elimina a pergunta pelo C6. Seu memo da tranca é privado dessa consulta. `app/chamados/services/pergunta_no_app.py:65-67`, `app/chamados/juizes.py:1308-1332`.
2. O fio carrega a pergunta. Como ela está ausente de `perguntas_julgadas`, `perguntas_cartao` conserva a própria instância do fio. `app/chamados/services/fio.py:327-347`, `app/api/views.py:1094`.
3. O rótulo pergunta ao C6, que encontra a tranca e guarda o resultado `False` naquela instância. `app/api/views.py:1121`, `app/chamados/juizes.py:963-978,1603-1607`.
4. Entre o rótulo e a avaliação da correção, outro request administrativo reabre a competência. Existe porta para esse ato. `app/ponto/views.py:1546-1569`, `app/ponto/services/fechamento.py:1803-1819`.
5. Na i6, a correção reutiliza a instância que já tem o memo de morte. A chave do memo não inclui a situação da tranca no banco. Na main, esse julgamento ainda estava frio e poderia encontrar a competência reaberta. `app/api/views.py:1156`, `app/chamados/juizes.py:925-934,963-978`, `app/ponto/services/fechamento.py:1835-1842`.

Com uma única pergunta que volta a ser viva pela reabertura da competência, o resultado é este.

| Campo | Main | i6 |
|---|---|---|
| `pode_solicitar_correcao` | `False` | `True` |

`app/chamados/models.py:2700-2706`, `app/chamados/services/fio.py:226-237`, `app/chamados/juizes.py:1603-1607,963-978`.

A porta de correção na i6 pode receber o mesmo objeto que o rótulo acabou de julgar. Restaurar o argumento da main, portanto, não basta para restaurar integralmente o comportamento da main. `app/api/views.py:1094,1121,1156`.

Classificação por regressão do booleano. Reprodução em execução e ocorrência em produção [nao verificado].

## Placar final

- **BLOQUEIA 2.** Contradição entre rótulo e disponibilidade de correção, e alteração possível do julgamento da correção pelo memo aquecido pelo próprio rótulo. `app/api/views.py:1094,1121,1156`.
- **FILA 2.** Colisão GLPI e crescimento de consultas por pergunta morta datada. `app/chamados/views.py:244-250`, `app/chamados/juizes.py:1389-1505`.

O anexo da volta informa 21.003 testes verdes e Ruff zero para `b6b97eaa370cce3de5cead519ec4fdc606a57283`. `x_5_volta.txt:1`. Hash da cópia confirmado independentemente [nao verificado].

A verificação foi somente por leitura. Houve uma janela de 155 linhas sem justificativa prévia, em `app/chamados/juizes.py:1222-1376`, excedendo a dieta solicitada. Nenhum arquivo foi criado, editado ou apagado.

## 20/12 09:50 · sessao f02e3ebaf9c2 · - · - · origem=Ronald (tmux)

**E2** cabe no contrato mediante o deslocamento exclusivo do lançamento do `lanca.sh` pela ACORDA para a fatia b, pelo rito pétreo. A chamada da própria ACORDA continua registrada na a. O trecho `_executa` volta ao GO direto da main, preservando a trilha. A igualdade integral de `acorda.py` eliminaria também esse registro. `x_3_contrato_atual.md:11-16`, `app/docs/CORTES.md:756`, `bin/acorda.py:196-229,258-300`, `bin/codex_admissao.py:295-307`, `bin/codex_pergunta.sh:345-358`.

**E3** exige distinguir os recibos que cada porta efetivamente conhece.

- Suite VM conhece o RC temporário do subshell. Na pista conhece `host:id` e o recibo SSH. `bin/suite.sh:702-787,833-836,959-995`.
- Volta completa conhece `OUT.log`, `OUT.porque`, `OUT.fim` e RC composto. `--somente-host` conhece saída e RC da bateria. `bin/volta_intermediaria.sh:38-63,97-149`.
- Sombra conhece o RC da sua operação e, em `--rodar`, o caminho do `.out`. `bin/sombra.sh:605-615,636-652`.
- Host conhece a decisão da bateria e arquivos temporários do MUNDO. `bin/suite_impacto_host.sh:38-85,443-462`.
- ACORDA conhece o recibo gatilho e o lançamento seguinte. O `r.rc` deste último pertence ao `lanca.sh` da sessão. `bin/acorda.py:95-114,258-261`, `bin/codex_pergunta.sh:98-103`.
- `executa` recebe `--evidencia` antes do comando e a grava depois. A existência desse argumento não prova que aquela tentativa produziu o recibo. `bin/registro_job.py:429,518,675-680,706-709`.

Frase corrigida de E3: o recibo fica coberto quando há vínculo observado com a tentativa que o produziu. Caminho reutilizado, recibo antigo, rastro sem atribuição inequívoca e identidade insuficiente ficam INDETERMINADOS. Recibo sem registro apontando para ele permanece DESCOBERTO. A prova exige conservar a evidência da decisão além do vínculo do recibo. `x_3_contrato_atual.md:10`, `bin/registro_job.py:285,335-359,530-597`.

**E4** pode retirar o arquivo auxiliar, pois o contrato exige aviso, prazo e cobertura. Deve dizer expressamente que uma abertura perdida com rastro identificável conta como DESCOBERTO e a perda sem rastro é incalculável. A execução direta de `/bin/true` fornece contraexemplo à afirmação de que toda falha deixa rastro. `bin/registro_job.py:74-91,403,429-441,444,470,502,600-662`, `bin/tests/test_registro_job.sh:535-549`, `x_3_contrato_atual.md:10,30`.

**E9** fecha na origem chamando `recupera` dentro do prazo já iniciado pela `medida`, antes da leitura para o placar. Deve preservar o fechamento SEM CAUSA com RC nulo somente após comprovação de morte, mantendo externo, vivo e incerto abertos. `bin/registro_job.py:361-389,616-648`.

Os RED precisam de contraprovas adicionais.

- E2 cobra `argv[3:]` inteiro, pois `argv[-2:]` aceita o Python intermediário. `bin/tests/test_registro_job.sh:275`.
- E3 cobra associação positiva inequívoca e associação ambígua recusada, inclusive os três eventos do produtor real. `bin/tests/test_registro_job.sh:552-584`, `bin/acorda.py:258-261`.
- E4 cobra ausência de escrita auxiliar posterior ao orçamento mediante injeção, além do RC. O limite cronológico de 2,3 segundos sozinho deixa passar uma escrita indevida suficientemente rápida. `bin/tests/test_registro_job.sh:100-117`.
- E9 cobra recuperação persistida chamando somente `medida`. O R5 atual chama `recupera` diretamente. `bin/tests/test_registro_job.sh:121-159`.

Resultados de execução, cobertura real e equivalência sob carga [nao verificado].

## 20/12 09:49 · sessao ed169f0264ac · - · - · origem=Ronald (tmux)

## E1 — vermelho

A retirada de `anota` elimina a escrita específica dentro da vez, mas as variáveis de `--na-vez` pertencem a outro processo Bash. O pai recebe somente o RC traduzido pelo mecanismo de `_RCF`. É necessário definir como os fatos chegam ao fechamento sem alterar o RC, a prontidão do arquivo ou o repasse dos sinais. `bin/suite.sh:197-223,936-998`, `bin/trava_teste.sh:35-42`.

A anotação do PID após o nascimento do subshell também pode atrasar o repasse de sinais enquanto o executor já ocupa a vez. A identidade deve ser observada enquanto o processo existe, pois a coleta posterior pode encontrar o PID morto. `bin/suite.sh:962-979`, `bin/registro_job.py:315-325`.

### Sombra

- O dono efetivo é quem abriu o FD 8 e conseguiu o `flock`. A marca herdada evita adquirir novamente. `bin/sombra_trava.sh:21-39`.
- Na chamada direta, o fechamento cabe depois da devolução efetiva da trava, inclusive nos caminhos de saída de `falhou`, `--com-a-sombra` e do epílogo. `bin/sombra.sh:79,105,610-615,649-652`.
- Na chamada herdada, o filho já entra com a trava presa. Tanto a abertura quanto o fechamento atuais violam E1. Os produtores comprovados são `simular_folha` e `diff_janela_he_total`, além do comando arbitrário de `--com-a-sombra`. `bin/sombra.sh:77-79,610-615`, `bin/simular_folha.sh:67-76,96-101`, `bin/diff_janela_he_total.sh:17-22,41-42`.
- O dono efetivo precisa receber os fatos das chamadas filhas. A autoridade atual impede o ancestral de fechar um registro reservado em nome do filho. `bin/registro_job.py:127-136,297-299,344-359`.

**Frase corrigida** — A sombra reserva e conclui fora da ocupação da trava. Quando herdada, os fatos chegam ao dono efetivo, que publica após a devolução, com autoridade compatível com o registro. A costura deste caminho permanece [nao verificado].

## E5 — condicionado

O canal precisa ser independente das capturas em todos os chamadores. A volta captura stdout e stderr para julgar a expressão ancorada, e outros caminhos redirecionam a sua saída para arquivos. `bin/volta_intermediaria.sh:38-57,76-135`, `bin/suite.sh:307-317`, `bin/suite_impacto.py:290-306`.

Sem canal válido, inclusive os diagnósticos do próprio Bash ao abrir um descritor inválido, falhas de inicialização do Python e mensagens das portas precisam ficar fora da saída julgada. `bin/suite_impacto_host.sh:15-33`, `bin/suite.sh:42-70`, `bin/volta_intermediaria.sh:19-36`, `bin/sombra.sh:68-82`.

A prova atual usa descritor disponível. O RED precisa executar o caso de indisponibilidade real e conferir RC 1 e diagnóstico. `bin/tests/test_registro_job.sh:240-246`.

## E6 — condicionado

- Volta host, guardar RC bruto antes do `case`. Na volta composta, os fatos intermediários são `ruff_rc` e `testes_rc`. Um bruto único carece de demonstração. `bin/volta_intermediaria.sh:38-63,86-150`.
- Suite, zerar bruto, causa, prova e decisão no início de `_rp_executa`. Preservar identidade de todos os pedidos aceitos. O retorno SSH pode ser normalizado de 255 para 0, portanto precisa ser distinguido do RC autenticado do executor. `bin/suite.sh:701-724,735-800,833-857`.
- Sombra, colher RC do pipeline antes do `echo` em `--rodar`, preservando o RC final da porta. `bin/sombra.sh:644-652`.
- A causa AMBIENTE comprovada na ausência de bwrap ou antes do nascimento da suite precisa de decisão explicitamente declarada, com bruto nulo. `bin/suite_impacto_host.sh:313`, `bin/suite.sh:887,927,932`.
- Corrigir também a API Python `fecha_porta`, o fallback de `termina` e a CLI. Atualmente valores brutos ausentes podem ser substituídos pelo RC final ou anotação anterior. A exigência de decisão abrange somente RC zero. `bin/registro_job.py:344-353,407-414,727-732`.

O RED deve incluir causa não verde sem decisão, sinal com bruto não observado e repetição de pista com falha antes da segunda coleta. R11 atualmente exige bruto zero no caso de TERM, e R13 depende da anotação que E1 retira. `bin/tests/test_registro_job.sh:420-433,479-493`.

Nenhum selo executado. Resultado sob concorrência e carga [nao verificado].

## 20/12 09:49 · sessao 6fc6110d21e3 · - · - · origem=Ronald (tmux)

**E7 precisa de correção.** A suite mede dois fatos, `SHA_RUN` e `ARVORE_RUN`, e os reconfere sob a trava. O registro atualmente aceita somente SHA hexadecimal e seu fechamento não recebe árvore. A rota da pista também conhece o SHA da fotografia e termina antes da medição VM. (`bin/suite.sh:180-208,593-679,875-876,935-944`, `bin/registro_job.py:269-286,344-359,727-732`).

Frase corrigida — Entregar no fechamento a árvore declarada pela medição existente, com SHA quando conhecido, e distinguir a execução efetivamente confirmada. Propagar a obra pela variável exclusiva do registro nos dois sentidos suite/volta, inclusive pelo seletor Python. Preservar `CODEX_OBRA` e os argumentos. (`bin/suite.sh:50-64,307-314`, `bin/vizinhos_da_volta.py:27-33`, `bin/suite_impacto.py:298-305`, `bin/volta_intermediaria.sh:27-42,100-109`, `bin/suite_impacto_host.sh:26`).

O motivo interno `volta-inteira <base>` contém uma base, e tratá-la como identificador de obra é incorreto. (`bin/suite.sh:54-55,372-377`).

**E8 fecha o bloqueio de compatibilidade**, desde que os três arquivos voltem às responsabilidades originais demonstradas pelo x_6.

- `bin/tests/test_suite_impacto_host_mundo.sh` — reverter as duas variantes, a cópia do escritor, as verificações JSON, a marca adicional e o acoplamento com R18. Preservar a fotografia SHA, a montagem real, o teto, os controles de saída/RC/SHA e a propagação do RC na chamada manual. (`:6-12,16-218,225-227,408-426,567-687,689-703`).
- `bin/tests/test_suite_impacto.py` — reverter a cópia de todos os módulos, a preparação exclusiva do registro e o teste adicional de JSON. Preservar as provas originais de decisão, diagnóstico, isolamento e limpeza. (`:89-91,117-119,992-1010,1059-1115`).
- `bin/tests/test_volta_intermediaria_rc.sh` — restaurar o TMPDIR original e a fixture que copia somente a volta. Retirar a contagem obrigatória de 40 registros. Preservar a matriz de RC, diagnóstico, vereditos e mutantes. (`:11-37,43-170,171-189`).

Com escritor copiado em alguma fixture, continuam necessários o destino descartável explícito, as dependências locais e a limpeza do ambiente de registro herdado. Seu destino padrão pode apontar para a árvore viva. (`bin/registro_job.py:59-68`, `bin/colher_rc.py:15-16,66-83`). Esses cuidados pertencem à prova do escritor em `bin/tests/test_registro_job.sh:179-198,355-386,606-615`.

**REDs insuficientes.**

- O R17 atual entra pela volta diretamente e substitui a suite por um dublê. Passaria com a transmissão suite→volta quebrada; também aceita árvore nula. (`bin/tests/test_registro_job.sh:589-603`). A prova deve usar a suite real, conferir cadeia de obra e IDs, árvore medida e `CODEX_OBRA` observado pelo job.
- Aceitar uma entrega antiga sozinha também passaria com um leitor que sempre devolvesse zero. Preservar os casos negativos de saída, RC e SHA; preservar a prova do despacho manual e montagem real. (`bin/tests/test_suite_impacto_host_mundo.sh:174-192,631-703`, `app/docs/LEIS.md:99`).
- Transferir a prova sem escritor para R18 com as portas e descartáveis existentes, exercitando o corpo da porta e conferindo o RC e a saída tanto verde quanto vermelha. O R18 atual depende do juiz da montagem ou de bwrap real, com timeout de 120 segundos. (`bin/tests/test_registro_job.sh:355-386,606-615`).

A identidade byte a byte com a main fora dos hunks apresentados, a execução dos REDs e seus tempos sob carga estão [nao verificado].

## 20/12 09:46 · sessao e4d15324a40a · DIA-FILA-ABANDONO-COMPETENCIA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: fechar a guarda sobre o intervalo real da ausencia e reler a empresa sob trava | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:90

## 1. Ainda existe caminho que mexe em competência entregue?

**Sim. Dois caminhos sobrevivem à cura.** A guarda funciona para o lançamento de um único dia quando a empresa do colaborador permanece estável. Os dois escapes estão no alcance efetivo da reabertura e na identificação da empresa. `app/ponto/management/commands/marcar_abandono_provisorio.py:73-107`

### BLOQUEIO 1 — Reabertura de falta que atravessa competências

O comando consulta a competência do dia solicitado. A porta pode reabrir uma ausência preexistente cujo intervalo é maior que esse dia. `app/ponto/management/commands/marcar_abandono_provisorio.py:90-107`, `app/ponto/services/ausencia.py:576`

**Reprodução pela porta real, deduzida estaticamente:**

1. Empresa com corte 21, competência 10 sem TXT e competência 11 entregue. `app/ponto/janelas.py:36-45`
2. Turno aberto desde 19/10 às 07h. Preparar uma falta rejeitada de 20/10 a 21/10. A porta admite faltas de vários dias. `app/ponto/services/ausencia.py:245-257`, `app/ponto/views.py:2550-2557`
3. Executar `marcar_abandono_provisorio --apply` em 24/10. O primeiro dia candidato é 20/10, pertencente à competência 10. K6 permite a passagem. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-99`
4. A porta encontra a rejeitada pela igualdade de colaborador, tipo e data inicial. O intervalo consultado para sobreposição é o do novo pedido de um dia. `app/ponto/services/ausencia.py:495-559`
5. `_reabrir` acrescenta a descrição e muda o estado da linha original, preservando seu `data_fim`. A falta de 20 a 21/10 passa a cobrir novamente 21/10, que pertence à competência entregue. `app/ponto/services/ausencia.py:1547-1557`, `app/ponto/models.py:909-923`

O efeito ultrapassa a descrição. A ausência deixa de ser rejeitada, volta a suspender cobranças em todo o intervalo e seu salvamento dispara o julgamento dos dias cobertos. `app/ponto/turnos.py:2599-2623`, `app/ponto/signals.py:151-183`

O contador pode inclusive indicar que 21/10 foi ignorado, embora a reabertura anterior já tenha alcançado esse dia. `_reabrir` devolve `_criada=False`. `app/ponto/management/commands/marcar_abandono_provisorio.py:94-109`, `app/ponto/services/ausencia.py:1556`

**Motivo do bloqueio:** alteração de ausência que cobre competência entregue, pela porta efetivamente utilizada pelo comando. Execução da reprodução e existência desse intervalo no acervo raspado [nao verificado].

### BLOQUEIO 2 — Empresa alterada depois da seleção

A instância de `Colaborador` é carregada antes das travas de empresa e permanece na lista `abandonos`. A porta de ausência trava o colaborador posteriormente, sem renovar a empresa dessa instância antes de criar a linha. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-74`, `app/ponto/services/ausencia.py:479-486`

**Reprodução pela porta real, deduzida estaticamente:**

1. Colaborador da empresa A com abandono elegível. A competência correspondente está aberta em A e entregue em B. O comando carrega o colaborador. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-68`
2. Antes da aquisição das travas da linha 73, efetuar uma transferência para um posto da empresa B. A porta real de transferência atribui a nova empresa e grava pelo `salvar_inteiro`. `app/colaboradores/views.py:1514-1529`
3. A transferência termina. O comando retoma com a instância antiga, trava A e consulta K6 para A. `app/ponto/management/commands/marcar_abandono_provisorio.py:73-93`
4. A porta trava o colaborador pelo PK, mas continua usando o objeto antigo. O INSERT grava a ausência vinculada ao colaborador, cujo cadastro agora pertence a B. `app/ponto/services/ausencia.py:84-94`, `app/ponto/services/ausencia.py:627-638`, `app/ponto/services/ausencia.py:706`
5. A folha de B seleciona os colaboradores pela empresa do cadastro. A ausência acaba pertencendo a um colaborador cuja competência em B está entregue. `app/folha/export.py:833`, `app/folha/export.py:904`

A trava tomada por `salvar_inteiro` permite serializar os atos sobre o colaborador. Falta ao comando a releitura do cadastro depois de adquirir essa trava. A própria autoridade de travamento documenta essa necessidade. `app/colaboradores/services/colaborador.py:84-91`, `app/colaboradores/services/colaborador.py:152-161`, `app/chamados/models.py:3249`

**Motivo do bloqueio:** escrita em competência entregue utilizando a autorização de outra empresa. Execução concorrente e ocorrência em produção [nao verificado].

### Demais fronteiras

| Situação | Resultado pela leitura |
|---|---|
| Corte diferente de 21 | Respeitado pela janela da empresa, incluindo a passagem dezembro/janeiro. `app/ponto/janelas.py:22-75` |
| Virada do dia | O laço termina antes de `hoje`, capturado no início do comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:27-29`, `:86-89` |
| Competência administrativamente reaberta, TXT vigente | Continua entregue. Reabrir período altera `PeriodoFechado` e `FechamentoMensal`. `app/ponto/services/fechamento.py:1803-1823`, `app/folha/export.py:700-706` |
| TXT vigente invalidado sem substituta | K6 responde falso. A competência fica elegível ao lote. `app/folha/export.py:676-706` |
| TXT substituído por outro vigente | K6 responde verdadeiro pelo registro mais recente. `app/folha/models.py:203-226`, `app/folha/export.py:703-706` |
| Ausência viva de vários dias | A sobreposição devolve a existente, sem salvá-la nesse caminho. `app/ponto/services/ausencia.py:589-599` |
| Ausência rejeitada de vários dias | Aplica-se o bloqueio 1. `app/ponto/services/ausencia.py:576`, `:1547-1557` |

## 2. A resposta em `entregues` pode envelhecer?

**Para uma tripla estável, os escritores de produção encontrados respeitam a trava.**

- A geração do TXT pela tela abre transação, trava a empresa e posteriormente registra a exportação. `app/folha/views.py:125-127`, `:156-157`, `:300-303`
- A regeneração do TXT também trava a empresa antes de registrar a substituta e invalidar a anterior. `app/folha/management/commands/regerar_txt_dominio.py:64-75`, `:123-129`
- O comando mantém a trava até o encerramento da transação. `app/folha/export.py:599-618`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`

As portas de modelo `registrar` e `invalidar` dependem da disciplina dos chamadores quanto à trava. Seus chamadores de produção localizados fazem essa aquisição. `app/folha/models.py:143-188`, `app/folha/views.py:157`, `app/folha/management/commands/regerar_txt_dominio.py:67`

A chave do cache contém empresa, mês e ano. Todas as empresas presentes nas tuplas de `abandonos` são travadas previamente, em ordem crescente. O conjunto efetivo pode envelhecer pela transferência descrita no bloqueio 2. `app/ponto/management/commands/marcar_abandono_provisorio.py:68-93`

A edição do corte cadastral da própria empresa grava a linha de `Empresa`, que é a linha travada pelo comando. A aquisição dessa trava precede a leitura da competência. `app/colaboradores/views.py:578`, `app/colaboradores/services/estrutura.py:18-22`, `app/folha/export.py:612-613`, `app/ponto/management/commands/marcar_abandono_provisorio.py:73-90`

## 3. Quem escreve e quem lê

Censo dos valores envolvidos na alteração e das portas diretamente acionadas.

| Campo ou valor | Escritor/derivador | Leitor e significado |
|---|---|---|
| `Batida.timestamp`, `tipo` | `app/ponto/registro_batida.py:223-225` | Núcleo do turno e corte de 72 horas. `app/ponto/turnos.py:292-330`, `app/ponto/management/commands/marcar_abandono_provisorio.py:55-58` |
| `Turno.data_turno`, `entrada`, `aberto` | `app/ponto/turnos.py:319-331` | Comando deriva o intervalo de abandono. `app/ponto/management/commands/marcar_abandono_provisorio.py:51-62` |
| `Colaborador.empresa_id` | Cadastro e transferência pela porta `salvar_inteiro`. `app/colaboradores/views.py:1432`, `:1461`, `:1516-1517` | Trava, competência do fato e folha. `app/ponto/management/commands/marcar_abandono_provisorio.py:73-93`, `app/folha/export.py:904` |
| `situacao`, `usuario`, `onboarding_completo` | Cadastro, desligamento e conclusão de onboarding. `app/colaboradores/views.py:1322`, `app/colaboradores/services/desligamento.py:230`, `app/colaboradores/models.py:420-426` | Seleção inicial dos elegíveis. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-42` |
| `Empresa.dia_inicio_competencia` | Cadastro de empresa. `app/colaboradores/views.py:578`, `:593` | Autoridade `corte_da_empresa` e `janela_atual`. `app/ponto/janelas.py:48-75` |
| `(mes, ano)` do fato | `competencia_do_fato` delega a `competencias_do_intervalo`. `app/ponto/services/fechamento.py:1983-1993`, `app/ponto/services/dia_pago.py:748-765` | K6 recebe mês e ano do fim da janela. `app/ponto/management/commands/marcar_abandono_provisorio.py:90-93` |
| `ExportacaoDominio.empresa`, `mes`, `ano`, `gerado_em`, `pk` | `ExportacaoDominio.registrar` e modelo. `app/folha/models.py:75-86`, `:174-188` | Vigência por tripla e desempate por instante/PK. `app/folha/models.py:203-226` |
| `invalidada_em`, `invalidada_motivo`, `substituida_por` | `ExportacaoDominio.invalidar`. `app/folha/models.py:143-170` | K6 consulta a invalidade do vigente. `app/folha/export.py:700-706` |
| Registro de trava da empresa | `travar_entrega`. `app/folha/export.py:599-618` | `entregas_travadas`, `entrega_travada_antes`, porta de ausência e testes. `app/folha/export.py:621-642`, `app/ponto/services/ausencia.py:89-94` |
| `entregues` | O próprio comando, pela resposta de K6. `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `:91-93` | Guarda imediatamente anterior à porta. `app/ponto/management/commands/marcar_abandono_provisorio.py:94-99` |
| `Ausencia.data`, `data_fim`, `dias_corridos` | Porta de ausência e derivação no modelo. `app/ponto/services/ausencia.py:245-257`, `:627-629`, `app/ponto/models.py:909-922` | Juiz de cobertura, sobreposição e fechamento. `app/ponto/turnos.py:2611-2623`, `:2922-2972` |
| `tipo`, `minutos`, `status` | Porta, juiz do estado inicial e transição; minutos derivados na aprovação. `app/ponto/services/ausencia.py:627-635`, `:1087-1105`, `:1160-1175`, `app/ponto/models.py:892-902` | Folha lê aprovadas e cobrança lê não rejeitadas. `app/ponto/turnos.py:2599-2607`, `app/ponto/services/fechamento.py:875-877` |
| `descricao` e marcador `[ABANDONO_PROVISORIO]` | Comando fornece o texto; porta grava ou acrescenta na reabertura. `app/ponto/management/commands/marcar_abandono_provisorio.py:104`, `app/ponto/services/ausencia.py:1547-1549` | Teste identifica linhas pelo prefixo. `app/ponto/tests/test_abandono_nucleo.py:80-83` |
| `chamado_origem` | Emissores de `turno_aberto_24h` originam o chamado; comando seleciona o mais recente; porta grava a FK. `app/ponto/management/commands/processar_alertas_avancados.py:131-136`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:152-155`, `app/ponto/management/commands/marcar_abandono_provisorio.py:80-83`, `app/ponto/services/ausencia.py:637-638` | Trilha de criação registra a origem. `app/ponto/services/ausencia.py:732-740` |
| `registrado_por` e trilha | Bot obtido pelo comando, porta de ausência e escritor canônico de auditoria. `app/ponto/management/commands/marcar_abandono_provisorio.py:31-36`, `app/ponto/services/ausencia.py:732-740`, `app/core/observ.py:94-108` | Auditoria do nascimento e da decisão. `app/ponto/services/ausencia.py:1182-1186` |
| `_criada` | Porta de ausência. `app/ponto/services/ausencia.py:598`, `:745`, `:1556` | `garantir_ausencia` devolve o booleano e o comando conta somente nascimentos. `app/ponto/services/ausencia.py:754-763`, `app/ponto/management/commands/marcar_abandono_provisorio.py:108-109` |

### Contadores e contrato textual

- `Candidatos` conta colaboradores com entrada suficientemente antiga, inclusive os que ainda são excluídos pelo mínimo de quatro dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:55-66`
- `Ausencias criadas` conta linhas novas. Reaberturas ficam fora dessa contagem. Os leitores textuais de C5 e C7 conservam o contrato anterior. `app/ponto/services/ausencia.py:1556`, `app/ponto/tests/test_lost_update_ausencia_c5.py:392-395`, `app/ponto/tests/test_lost_update_ausencia_c7.py:91-93`
- `Dias em competencia entregue ignorados` conta pedidos por colaborador-dia recusados antes da porta, incluindo pedidos que encontrariam uma ausência existente. O rótulo novo é coerente com a mudança de alcance. `app/ponto/management/commands/marcar_abandono_provisorio.py:94-96`, `:116`

**Campo com dois significados identificado:** o `dia` do pedido é um dia isolado, enquanto a linha rejeitada que a porta reabre representa um intervalo. Essa diferença produz o bloqueio 1. `app/ponto/services/fechamento.py:1976-1993`, `app/ponto/services/ausencia.py:576`

## 4. Remover `alcancado_antes` altera datas em competência aberta?

O conjunto de datas candidatas permanece igual. A mudança remove a autorização automática para os dias alcançados pela regra antiga. Com K6 falso, a chamada recebe os mesmos valores de antes. Anexo x_1, `app/ponto/management/commands/marcar_abandono_provisorio.py:55-107`.

| Caso | Resultado |
|---|---|
| Entrada diurna em 19/10 às 07h, execução em 23/10 | 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:235-242` |
| Entrada de madrugada em 20/10 às 00h50, pertencente ao turno de 19/10 | O dia inicial é 19/10 pelo juiz do turno. `app/ponto/turnos.py:292-330`, `app/ponto/tests/test_abandono_nucleo.py:89-91` |
| Mesmo caso, após 71h59 | Nenhuma ausência. `app/ponto/tests/test_abandono_nucleo.py:85-93` |
| Mesmo caso, exatamente após 72h | 20, 21 e 22/10, quando abertas. `app/ponto/tests/test_abandono_nucleo.py:94-97` |
| Entrada diurna há exatamente 72h, com diferença de três datas | Aguarda o requisito adicional de quatro dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:57-66` |

Há uma consequência indireta em intervalos mistos. Uma falta rejeitada iniciada em 20/10 entregue, estendida até 22/10 aberto, permanece rejeitada pela cura. Os dias 21 e 22 podem então receber linhas isoladas, pois a sobreposição exclui rejeitadas. A representação das faltas abertas pode mudar nesse caso, em decorrência da preservação da competência entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:94-107`, `app/ponto/turnos.py:2963-2972`

**Fila 1 — Relógio e fotografia do candidato.** `agora` e `hoje` são duas leituras do relógio. Além disso, o turno é selecionado antes das travas e sem fornecer `ate=agora`. Uma saída registrada entre a seleção e a escrita pode tornar o candidato obsoleto. É comportamento preexistente, sem evidência de regressão desta alteração. `app/ponto/management/commands/marcar_abandono_provisorio.py:27-29`, `:48-74`, `app/ponto/turnos.py:1864-1879`. Ocorrência [nao verificado].

## 5. Dry-run e `--apply` respondem igual?

**Sim, para a mesma fotografia inicial, quanto à guarda, às chamadas da porta e aos contadores calculados dentro da transação.** A distinção de modo ocorre no final, com rollback explícito no dry-run. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `:73-127`

O consumidor de ausência também agenda suas ações posteriores por `on_commit`, que somente executam após confirmação da transação. `app/ponto/signals.py:289-318`

O teste C5 exige preservação do acervo e inexistência do bot após o dry-run. Também exige rollback integral quando a segunda reabertura falha durante o apply. `app/ponto/tests/test_lost_update_ausencia_c5.py:379-411`

Os bloqueios 1 e 2 existem na execução da regra compartilhada. O apply pode consolidar seus efeitos. A igualdade entre duas execuções feitas em instantes diferentes depende dos dados encontrados. `app/ponto/management/commands/marcar_abandono_provisorio.py:27-29`, `:99-127`

## 6. Os testes mordem? [nao verificado]

### Asserções alteradas

| Teste ou asserção | Veredicto | [nao verificado]
|---|---|
| `_rodar_abandono`, igualdade das datas | Preservada integralmente. `app/ponto/tests/test_abandono_nucleo.py:109-114` |
| R5, somente competência 10 entregue, 23/10 | Continua exigindo 21 e 22, com um ignorado. Sem afrouxamento. `app/ponto/tests/test_abandono_nucleo.py:124-126` |
| Mesmo R5, 24/10 | Continua exigindo 21, 22 e 23, com um ignorado. Sem afrouxamento. `app/ponto/tests/test_abandono_nucleo.py:125-127` |
| R5, competências 10 e 11 entregues, 23/10 | Continua exigindo zero faltas e três ignorados. `app/ponto/tests/test_abandono_nucleo.py:148-157` |
| Mesmo R5, 24/10 | Endureceu: zero faltas e quatro ignorados. `app/ponto/tests/test_abandono_nucleo.py:155-158` |
| Consultas de K6 sob trava | Preservadas as asserções existentes e acrescentada cardinalidade exata de duas consultas na execução observada de 23/10. `app/ponto/tests/test_abandono_nucleo.py:148-156` |
| Ausência antiga em entregue | Exige inexistência de qualquer ausência, além do contador. `app/ponto/tests/test_abandono_nucleo.py:168-170` |
| Reabertura em entregue | Exige status preservado, igualdade de todas as linhas e trilhas e ausência de chamadas à porta. Morde diretamente. `app/ponto/tests/test_abandono_nucleo.py:192-201` |
| Duas empresas | Exige datas distintas, ordem das travas, precedência sobre colaboradores e contador. `app/ponto/tests/test_abandono_nucleo.py:226-232` |
| Volta 2, preparo da ordem | Acrescentou a asserção de registro vazio de colaboradores antes do comando e preservou as demais. Sem afrouxamento. `app/ponto/tests/test_abandono_nucleo.py:212-232` |

O primeiro R5, com apenas a competência 10 entregue, tem vermelho esperado na base pelo rótulo textual, pois suas datas e contagens antigas continuam corretas. A demonstração comportamental da cura vem dos demais REDs. Anexo x_1, `app/ponto/tests/test_abandono_nucleo.py:124-158`.

A cura do preparo da volta 2 é legítima. O segundo cadastro trava o maior colaborador para numerar a matrícula. `ato_da_fixture()` aceita zero donos e retira somente os sentinelas adquiridos dentro do preparo. `app/colaboradores/models.py:427-439`, `app/chamados/tests/_ato_da_fixture.py:16-27`

O outro teste de trava cria um único colaborador, usa batida por `bulk_create` e verifica a ordem da consulta de K6. O mesmo resíduo do segundo cadastro não aparece nesse preparo. `app/ponto/tests/test_abandono_nucleo.py:55-78`, `:130-154`

### Mutantes

| Mutação | Resultado deduzido |
|---|---|
| Desligar a guarda de entrega | Morre nas asserções de criação, preservação e datas. `app/ponto/tests/test_abandono_nucleo.py:169`, `:197-200`, `:226` |
| Consultar K6 a cada dia | Morre na cardinalidade das consultas. `app/ponto/tests/test_abandono_nucleo.py:156` |
| Travar empresas individualmente na ordem dos colaboradores | Morre na ordem esperada das empresas. `app/ponto/tests/test_abandono_nucleo.py:228` |
| Adquirir a trava depois da primeira ausência | Morre na ordem das empresas ou na precedência sobre colaboradores. `app/ponto/tests/test_abandono_nucleo.py:228-231` |
| Retirar `ato_da_fixture()` | Deve morrer no registro residual do cadastro. `app/ponto/tests/test_abandono_nucleo.py:223`, `app/colaboradores/models.py:436` |

### Fila 2 — Lacunas do selo

Há mutantes sobreviventes **por inspeção estática**, com execução [nao verificado].

- Fixar o ano em 2026 na chave de K6. Os casos de entrega do comando usam exclusivamente 2026. `app/ponto/tests/test_abandono_nucleo.py:85-242`
- Fixar o corte em 21. As duas empresas dos testes usam esse mesmo corte. `app/ponto/tests/test_abandono_nucleo.py:21-22`, `:209-210`
- Multiplicar `ignorados_entregue` por dez apenas na impressão. As asserções por substring aceitam `10`, `30` e `40` nas verificações de `1`, `3` e `4`, respectivamente. `app/ponto/tests/test_abandono_nucleo.py:126-127`, `:157-158`, `:170`, `:201`, `:232`

Faltam também casos do comando para TXT invalidado e reabert

[truncado em 20000 de 25211 caracteres]

## 20/12 09:46 · sessao dd444dcee8ec · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: redesenhar | proximo: conferir o encaixe do registro nas portas que ja lancam e colhem os jobs | onde: bin/acorda.py:196

## 1. MESMA CLASSE? SIM.

O gatilho do laço está satisfeito pela classe. Os dois laudos têm dez bloqueios, embora o arquivo do `onde:` tenha mudado. O corte Ronald de 19/12 prevê expressamente essa situação e vale desde a próxima colheita de toda obra viva. (`app/docs/CORTES.md:854-857`, `CLAUDE.md:214-219`).

| Classe recorrente | Laudo anterior, a11 | Último laudo, a15b |
|---|---|---|
| Cobertura inferida incorretamente | B7: “Cobertura falsa” | B2: “A identidade da tentativa continua insuficiente para medir cobertura”. `bin/registro_job.py:530-597` |
| Perdas invisíveis | B6: “Abertura perdida desaparece do censo” | B3: “O arquivo de perdas pode perder contagens e ultrapassar o prazo”. `bin/registro_job.py:74-91` |
| Interferência nas travas | B4: “Ordem da trava e rc 75” | B4: “A espera do registro altera a ocupação de travas reais”. `bin/suite.sh:210-223` |
| Lançamento anunciado prematuramente | B5: “ACORDA pode declarar lançado sem lançar” | B5: “A ACORDA ainda anuncia o lançamento antes de o lançador nascer”. `bin/acorda.py:196-229` |
| RC registrado incorretamente | B9: “RC bruto incorreto” | B7: “A classe do RC bruto incorreto permanece”. `bin/volta_intermediaria.sh:42-62` |
| Incompatibilidade entre versões | B2: “Regressão da bateria de host” | B9: “R18 exige uma entrega que o executor anterior não produz”. `bin/tests/test_suite_impacto_host_mundo.sh:174-196` |
| Contrato incompleto | B8 e B10: reconciliação e declaração incompletas | B8 e B10: declaração e recuperação incompletas. `bin/registro_job.py:280-286,616-662` |

A cura do caso específico do Docker 3→1, da importação inválida e da cópia antiga examinada pelo executor novo deixou outros casos das mesmas classes. As três últimas voltas incluíram novas condições e testes sem eliminar essas causas. (`bin/tests/test_registro_job.sh:479-621`, `bin/registro_job.py:349-351`, `bin/tests/test_suite_impacto_host_mundo.sh:163-196`).

## 2. Triagem dos dez bloqueios

Aplico o PRINCÍPIO 7b. Regressão criada pela volta, bug provado no caminho da fatia e entrega obrigatória incompleta bloqueiam. Reprodução exclusivamente em memória, com ausência de produtor demonstrada, pode ir à fila. A dúvida bloqueia. (`CLAUDE.md:162-170`).

A frequência abaixo distingue chamadas previstas pelo código de ocorrências efetivamente medidas. Instalação da candidata, quantidade de jobs executados e incidência das falhas em produção são [nao verificado].

| Nº | Conferência do código, produtor e consequência | Destino |
|---|---|---|
| **1** | **Confirma.** A ACORDA escreve três eventos por lançamento. A cobertura consome um registro por linha, inclusive SHA_PLANO e RESERVADO. Com uma tentativa corretamente registrada, pelo menos duas linhas sobram no contraexemplo. Produtor ordinário, a cada lançamento efetivo. Erro determinístico da medida. `bin/acorda.py:258-261`, `bin/registro_job.py:579-597` | **BLOQUEIA** |
| **2** | **Confirma.** Caminho e intervalo temporal admitem associação entre tentativas diferentes. O último intervalo é ilimitado. A preparação anterior de um `lanca.sh` também pode deixar uma etapa registrada como descoberta. Produtores são os relances, recibos e etapas da esteira. Frequência [nao verificado]. Pode esconder job perdido ou declarar descoberta falsa. `bin/registro_job.py:530-597` | **BLOQUEIA** |
| **3** | **Confirma.** A escrita de perdas ocorre depois do orçamento da abertura e ignora o tamanho efetivamente escrito. Pode atrasar o job e subcontar perdas. A ACORDA tem chamada prevista a cada minuto, mas a frequência de abertura frustrada, escrita parcial ou disco cheio é [nao verificado]. `bin/registro_job.py:74-91,391-405,429-439,600-614`, `app/config/crons.py:346` | **BLOQUEIA** |
| **4** | **Confirma.** A suite escreve o bruto enquanto ocupa a vez. A sombra fecha o registro antes de devolver o descritor da trava. Uma espera adicional pode fazer outro job perder a vez ou alcançar o timeout. Caminho ordinário de suite VM e operações da sombra com trava. Concorrência efetiva nesses limites [nao verificado]. `bin/suite.sh:210-223`, `bin/trava_teste.sh:35-42`, `bin/sombra.sh:68-79,592-641`, `bin/sombra_trava.sh:21-38` | **BLOQUEIA** |
| **5** | **Confirma.** O titular anuncia o PID do Python intermediário. O Bash ainda depende da reserva e de um fork posterior. O TERM nessa janela pode impedir seu nascimento, tendo a trilha registrado LANCADO. Produtor a cada lançamento da ACORDA. Incidência da janela [nao verificado]. Pode impedir execução e declarar consumo indevido. `bin/acorda.py:196-229,260-261`, `bin/codex_admissao.py:295-302`, `bin/registro_job.py:429-463`, `bin/rc_sem_colher.py:299-305` | **BLOQUEIA** |
| **6** | **Confirma o ramo defeituoso.** Se a alocação do descritor falhar, o aviso do registro volta à saída examinada pela expressão ancorada. Com a sequência descrita no laudo, vermelho 1 vira infra 71. Toda volta com bateria de host alcança a tentativa de alocação. Ocorrência conjunta das falhas [nao verificado]. `bin/volta_intermediaria.sh:38-55`, `bin/suite_impacto_host.sh:27-33` | **BLOQUEIA** |
| **7** | **Confirma.** A volta captura o RC após a tradução. Uma nova tentativa de pista pode terminar antes de substituir o bruto anterior. A CLI exige declaração específica somente para zero. Há produtores nas voltas de host e repetições de pista. Frequência [nao verificado]. O registro pode mentir sobre RC e causa. `bin/volta_intermediaria.sh:42-62`, `bin/suite.sh:680-698,702-717,833-842`, `bin/registro_job.py:727-732` | **BLOQUEIA** |
| **8** | **Confirma.** A suite calcula SHA e descrição da árvore, mas deixa a árvore fora da abertura. Também existe chamada de volta que perde a obra declarada pelo motivo. A primeira omissão alcança as suites instrumentadas que chegam à execução VM. A segunda depende da combinação de argumentos indicada no laudo. Frequência efetiva [nao verificado]. Declaração obrigatória incompleta ou incorreta. `bin/suite.sh:54-64,307-310,934-944`, `bin/volta_intermediaria.sh:27-42` | **BLOQUEIA** |
| **9** | **Confirma a incompatibilidade.** O executor usa o helper da própria árvore. A exigência da nova linha foi acrescentada pelo diff fornecido. Uma entrega válida do produtor anterior é recusada pelo leitor novo. Qual versão estava instalada na prova a15 [nao verificado]. Pode tornar vermelha uma bateria anteriormente verde. `bin/suite_impacto_host.sh:302,443-450`, `bin/tests/test_suite_impacto_host_mundo.sh:174-196` | **BLOQUEIA** |
| **10** | **Confirma.** A medida identifica registros recuperáveis sem recuperá-los. A porta local `executa` permite produzir esse estado. Seu uso efetivo pela sessão [nao verificado]. A recuperação na medida é entrega explícita do contrato, `x_3_contrato.md:23`. `bin/registro_job.py:365-389,429,616-662` | **BLOQUEIA** |

**Resultado sob o contrato vigente — dez bloqueios permanecem.** Os itens puramente de medida também impedem a entrega, pois o censo fechado e o percentual medido pelo registro integram o PRONTO. (`app/docs/CORTES.md:756`, `CLAUDE.md:162-167`).

### O que cabe na fila

- Campos de recursos nulos, reconciliação de externos e retenção podem permanecer como saldo adiado pela decisão D9 de `x_4_relatos.md`. A recuperação local na medida continua obrigatória. O saldo de externos ainda impede declarar cumprido o PRONTO integral. (`bin/registro_job.py:280-286,302-313,365-372`, `app/docs/CORTES.md:756`).
- F1, F3 e F4 dos laudos podem seguir para a fila, pelos respectivos produtores defeituosos ou incidência em produção [nao verificado]. Voltam a bloquear se a conferência demonstrar regressão por uma porta real. (`CLAUDE.md:162-170`, `bin/registro_job.py:222-240,248-286,344-359`).
- Custo e retenção, F2, permanecem saldo, ressalvado o custo que já interfere nas travas, tratado no bloqueio 4. (`bin/registro_job.py:103-116,199-215,374-389`, `bin/retencao_disco.py:397-405`).

### Quanto afeta

A unidade pertinente é tentativa de job, correspondente ao próprio aval. O corte de medir impacto antes da decisão do laço exige números na fonte. (`app/docs/CORTES.md:744,756`).

- ACORDA tem **1.440 chamadas previstas por dia**, potencialmente 4.320 em três dias. Isso permite dimensionar a exposição do instrumento, independentemente da quantidade de lançamentos efetivos. (`app/config/crons.py:346`).
- Cada lançamento efetivo gera três linhas de disparo, produzindo pelo menos dois descobertos falsos no contraexemplo do bloqueio 1. (`bin/acorda.py:258-261`, `bin/registro_job.py:579-597`).
- A sombra possui chamadas diárias previstas e chamadas de conferência pelo deploy. (`app/config/crons.py:385-386`, `bin/deploy.sh:144-146`).

Quantidade real de lançamentos, perdas, disputas pela trava e segundos adicionais [nao verificado]. Impacto em colaboradores ou dinheiro [nao verificado].

## 3. Causas comuns

Identifico **três causas comuns de desenho e dois defeitos independentes**, com sobreposição entre alguns bloqueios.

| Causa | Bloqueios que explica |
|---|---|
| Reconstruir identidade por caminhos e relógios, a partir de rastros que representam eventos distintos | 1 e 2. A tentativa de compensar as lacunas também motivou o arquivo de perdas do 3. `bin/registro_job.py:530-614` |
| Executar o instrumento dentro do caminho operacional do job | 3, 4, 5 e 6. A escrita, a espera, o intermediário e o diagnóstico passam a interferir na execução. `bin/registro_job.py:74-91,429-488`, `bin/suite.sh:210-223`, `bin/volta_intermediaria.sh:38-55` |
| Colher os fatos do job em momentos distintos da decisão que lhes dá significado | 7 e 8. O bruto pode pertencer a outra execução, a causa pode anteceder a decisão e a declaração pode preceder a medição da árvore. `bin/suite.sh:64,702-717,833-842,934-944` |
| Acoplamento da prova de montagem ao registro | 9. `bin/tests/test_suite_impacto_host_mundo.sh:163-196` |
| Omissão da chamada ao recuperador | 10. `bin/registro_job.py:365-389,616-662` |

O mecanismo de anotação separada do RC contribui simultaneamente para os bloqueios 4 e 7. O intermediário do lançamento contribui para os bloqueios 2 e 5. Uma correção na unidade de cobertura, isoladamente, deixaria esses problemas operacionais intactos. (`bin/suite.sh:210-216`, `bin/registro_job.py:429-488,579-597`).

## 4. Decisão do laço — REDESENHAR

**DECIDIDO PELA LEI CLAUDE.md, PRINCÍPIO 7b e PARADA 3, e pelo corte ENTRADA-E-LACO-POR-CLASSE-1912-1600: redesenhar | contestavel.** (`CLAUDE.md:158-179,204-229`, `app/docs/CORTES.md:854-859`).

O aval literal exige registro próprio, durável, com declaração, identidade, três estados e causa. Também proíbe mudar a ordem e o fluxo dos jobs. O futuro orquestrador depende dessa entrega. (`app/docs/CORTES.md:756,762-765`).

### Desenho proposto

- Conservar o escritor único e a publicação durável, com a mecânica de `colher_rc._publica`. (`bin/registro_job.py:199-215,242-245,269-295,344-359`, `bin/colher_rc.py:66-83`).
- Colher identidade, declaração e decisão nas portas que já dispõem desses fatos. Retirar a escrita durável das seções críticas e utilizar os canais de RC existentes. (`bin/suite.sh:210-223,958-998`, `bin/codex_admissao.py:295-307`).
- Preservar o lançamento direto pelo titular existente. A parte de registro que depender da porta pétrea segue para a fatia própria já prevista em `x_3_contrato.md:14-16`. (`bin/codex_pergunta.sh:345-358`).
- Fazer a medida ler registros e evidências vinculadas à tentativa. Caminhos e horários podem apontar pendências de cobertura. A cobertura ambígua fica indeterminada, conforme o contrato. (`bin/registro_job.py:530-597`, `x_3_contrato.md:10`).
- Devolver à prova de montagem seu contrato original de RC, saída e SHA. O selo próprio do registro prova abertura, fechamento e preservação dos jobs com escritor indisponível. (`bin/tests/test_suite_impacto_host_mundo.sh:174-196`, `bin/tests/test_registro_job.sh:100-117,355-386,606-615`).

### Menor núcleo que atende ao aval

| Fica | Destino da complexidade atual |
|---|---|
| ID da tentativa, pai, identidades, obra, tipo, declaração segura do comando, insumos, recursos e árvore | A declaração vem das portas existentes. `bin/registro_job.py:269-313`, `bin/suite.sh:934-944` |
| Estados e conclusão única com RC, causa e evidência | A política continua nas portas. O bruto desconhecido fica nulo, conforme D2. `bin/registro_job.py:335-359`, `bin/suite.sh:833-857` |
| Reconciliação comprovada | Recuperador existente, inclusive na medida. Identidades externas ainda pendentes seguem o saldo de D9. `bin/registro_job.py:365-389` |
| Medida por tentativa e por tipo | Retirar os pareamentos especulativos como prova de cobertura. Preservar as trilhas existentes como evidência e indicação de descobertos. `bin/registro_job.py:524-597,616-663` |
| Falha observável dentro do prazo | Retirar a segunda tentativa de persistência fora do orçamento. A impossibilidade de provar uma abertura perdida impede declarar cobertura fechada. `bin/registro_job.py:74-91,391-405,616-622` |

O MENOS-E-MAIS favorece eliminar a complexidade que gerou essas voltas. A lei de efeito real exige que a primeira utilização em produção seja comprovada com arquivo e hora. Até lá, o estado previsto é **NO AR SEM EFEITO**, caso a fatia pouse. (`CLAUDE.md:175-179`, `.claude/skills/raias-e-pouso/SKILL.md:67-72`).

**Limite da autonomia.** O Code pode corrigir o encaixe técnico pela PARADA 5. Reduzir definitivamente o universo de jobs, abandonar os estados intermediários, dispensar o censo ou mudar os três itens de PRONTO alteraria o corte literal do Ronald. Isso exige decisão dele. (`.claude/skills/paradas-e-avais/SKILL.md:40-45`, `app/docs/CORTES.md:756`, `app/docs/LEIS.md:62`).

A cobertura universal sob perda simultânea do registro e do seu arquivo auxiliar carece de fonte demonstrada. O próprio código reconhece tentativas que deixam somente stderr. Fechar o PRONTO nessas condições continuaria sem prova. (`bin/registro_job.py:616-622`, `x_3_contrato.md:10,30`).

### O que pesa contra redesenhar

- A publicação durável, a exclusividade e a idempotência já possuem implementação aproveitável. Refazer esse núcleo aumentaria o trabalho. (`bin/registro_job.py:269-295,344-359`).
- Os bloqueios 1, 6, 8 e 10 admitem correções locais relativamente pequenas. Uma continuação por reparos ainda é tecnicamente possível. (`bin/registro_job.py:579-597,616-662`, `bin/volta_intermediaria.sh:27-55`).
- Separar a parte pétrea pode atrasar o orquestrador, que espera o registro. O BACKLOG registra o pouso da fatia do wrapper em 18/12, ainda à espera do primeiro efeito. (`app/docs/CORTES.md:763`, `app/docs/BACKLOG.md:2986`).

O peso contrário é insuficiente frente às interferências recorrentes na execução e à necessidade de preservar o aval integral. (`CLAUDE.md:162-179`, `app/docs/CORTES.md:756`).

## 5. Menor cura na origem e RED de cada bloqueio

Os testes abaixo são casos para acrescentar aos selos existentes. Seus resultados esperados em RED decorrem da leitura. Execução dos casos [nao verificado]. [nao verificado]

| Bloqueio | Menor mudança na origem | Caso RED |
|---|---|---|
| **1** | Interpretar a unidade do disparo conforme os eventos escritos pela ACORDA, reaproveitando a semântica de LANCADO já existente. `bin/acorda.py:110-114,258-261`, `bin/rc_sem_colher.py:299-305`, `bin/registro_job.py:579-597` | R16 com as três linhas reais de um lançamento e um registro correspondente. Exigir zero descobertos. `bin/tests/test_registro_job.sh:552-575` |
| **2** | Vincular o registro à identidade observada no nascimento da tentativa, incluindo os identificadores que a ACORDA já dispõe. Vincular recibos e insumos à tentativa que os produziu ou utilizou. Ambiguidade impede fechar cobertura. `bin/acorda.py:110-114,196-229`, `bin/registro_job.py:269-286,530-597` | R16 com relance do mesmo caminho, recibo anterior e etapa preparada antes da abertura. O registro posterior não pode cobrir a tentativa anterior perdida. `bin/tests/test_registro_job.sh:552-584` |
| **3** | Eliminar operações de disco fora do orçamento. Caso se conserve a escrita de perdas, o retorno parcial precisa invalidar a contagem e permanecer dentro do mesmo prazo. `bin/registro_job.py:38-56,74-91,391-405,429-439` | R4 e R15 com atraso e escrita parcial injetados na abertura perdida, chamando as portas reais. Exigir RC preservado, orçamento respeitado e ausência de contagem falsamente exata. `bin/tests/test_registro_job.sh:100-117,535-549` |
| **4** | Retirar `anota` durável do `--na-vez`. Publicar o resultado depois da devolução da vez. Na sombra, fazer o fechamento após a liberação da trava pelo dono efetivo, respeitando herança. `bin/suite.sh:210-223,992-998`, `bin/sombra.sh:68-79,649-652`, `bin/sombra_trava.sh:21-38` | R7 com trava do registro presa e duas suites concorrentes pela trava real. A segunda deve receber a vez que receberia na base. Repetir para a sombra, usando barreiras por condição. `bin/tests/test_registro_job.sh:200-228`, `bin/trava_teste.sh:35-42` |
| **5** | Restituir o Bash diretamente ao titular. Aproveitar a identidade e o canal PID/RC já fornecidos pela porta existente. Se a captura completa exigir alteração do titular, deslocar essa costura para o rito pétreo previsto no contrato. `bin/acorda.py:196-229`, `bin/codex_admissao.py:295-307`, `bin/codex_pergunta.sh:345-358` | R14 com falha de inicialização posterior à importação e TERM na janela anterior ao fork. Conferir que PID anunciado corresponde ao executor que efetivamente nasceu e que a indisponibilidade do registro preserva o lançamento. `bin/tests/test_registro_job.sh:496-532` |
| **6** | Garantir isolamento dos avisos desde a origem da chamada. Em indisponibilidade do canal de aviso, executar a porta com o registro inoperante e preservar o diagnóstico que `_roda_host` já julga. `bin/volta_intermediaria.sh:38-55`, `bin/suite_impacto_host.sh:16-33` | Caso em `test_volta_intermediaria_rc.sh` com falha da duplicação, escritor indisponível e primeiro selo vermelho. RC esperado 1. O caso atual de aviso separado cobre somente o canal funcionando. `bin/tests/test_registro_job.sh:243-246` |
| **7** | Capturar o bruto antes da tradução da volta. Limpar o estado da tentativa no começo de cada execução de pista. Condicionar toda causa à decisão que a comprova, inclusive falhas legítimas anteriores ao executor. `bin/volta_intermediaria.sh:42-62`, `bin/suite.sh:702-717,833-857`, `bin/registro_job.py:727-732` | Ampliar R13 com host 1 traduzido para 71 e pista repetida que falha antes de obter novo bruto. Exigir bruto observado ou nulo, jamais bruto herdado. Exigir SEM CAUSA se faltar decisão comprovada. `bin/tests/test_registro_job.sh:479-493` |
| **8** | Entregar a árvore a partir da medição existente, distinguindo árvore declarada da confirmação de execução. Propagar a obra por variável exclusiva do registro em toda a cadeia suite → volta → host. `bin/suite.sh:54-64,307-310,934-944`, `bin/volta_intermediaria.sh:27-42`, `bin/suite_impacto_host.sh:26` | R17 pela entrada `suite --volta --motivo 'pre-opus OBRA'`, com CODEX_OBRA=OUTRA. Cobrar a obra comum, preservar o ambiente do job e verificar a árvore já medida pela suite. `bin/tests/test_registro_job.sh:587-603` |
| **9** | Restaurar o contrato comum da entrega de montagem. Transferir a prova de ausência do escritor ao selo próprio, chamando a porta real com a fixture existente, sem segundo bwrap. Preservar as asserções de montagem real. Isso revê expressamente o encaixe D1–D3 da a14. `bin/tests/test_suite_impacto_host_mundo.sh:163-196`, `bin/tests/test_registro_job.sh:355-386,606-615` | Entrega antiga com RC 0, saída válida e SHA correto tem de passar no juiz da montagem. Separadamente, escritor ausente tem de preservar a decisão da porta. Os casos atuais exigem rejeição pela simples ausência da nova marca. `bin/tests/test_suite_impacto_host_mundo.sh:649-657` |
| **10** | Chamar o recuperador existente dentro do orçamento da medida, antes da leitura q

[truncado em 20000 de 21024 caracteres]

## 20/12 09:40 · sessao 1c877e9c7376 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 10 | fila 4 | proximo: corrigir a cobertura da ACORDA, a compatibilidade do R18 com o executor anterior e os demais bloqueios de instrumento | onde: bin/registro_job.py:579

## 1. Bloqueios

### 1 — BLOQUEIA — A cura da cobertura introduziu DESCOBERTO em disparos legítimos

A ACORDA escreve **três linhas por lançamento**: `SHA_PLANO`, `RESERVADO` e `LANCADO`. A medida ignora a coluna do evento e consome um registro distinto para cada uma dessas linhas.

Contraexemplo: um lançamento regularmente registrado, com abertura no mesmo segundo das três linhas, deixa pelo menos duas linhas descobertas. O R16 usa exclusivamente linhas sintéticas `LANCADO`, deixando escapar o produtor real. `bin/acorda.py:258-261`, `bin/registro_job.py:579-597`, `bin/tests/test_registro_job.sh:563-567`.

### 2 — BLOQUEIA — A identidade da tentativa continua insuficiente para medir cobertura

O cruzamento utiliza caminhos e intervalos temporais. Ainda admite os seguintes casos:

- Uma tentativa posterior pode cobrir a última linha anterior do mesmo lançador, cujo limite superior é infinito.
- Um recibo antigo com mtime dentro do intervalo pode ser coberto por outra tentativa.
- Uma etapa preparada com `lanca.sh` antes da abertura pode continuar descoberta mesmo quando o lançamento posterior tem registro completo.

A geração, o evento e o PID registrados pela ACORDA permitem identificar a origem do disparo, mas são descartados nesse cruzamento. `bin/acorda.py:110-114`, `bin/registro_job.py:530-548`, `bin/registro_job.py:579-597`.

### 3 — BLOQUEIA — O arquivo de perdas pode perder contagens e ultrapassar o prazo

`_abertura_perdida` realiza `mkdir`, `open` e `write` depois de sair do orçamento de abertura. `O_NONBLOCK` não impõe prazo de escrita em arquivo regular. Uma abertura que já consumiu seu prazo pode ficar esperando novamente pela operação de disco. `bin/registro_job.py:74-91`, `bin/registro_job.py:391-405`, `bin/registro_job.py:429-439`.

Além disso, o retorno de `os.write` é descartado. Com espaço disponível para apenas parte da linha, a escrita parcial pode ser aceita silenciosamente. A próxima tentativa pode completar a mesma linha física e `_perdas` contará as duas como uma. O cron da ACORDA constitui produtor repetido desse caminho. `bin/registro_job.py:85-89`, `bin/registro_job.py:600-614`, `app/config/crons.py:346`.

### 4 — BLOQUEIA — A espera do registro altera a ocupação de travas reais

A espera sob a trava da suite continua presente. O `--na-vez` anota o RC antes da limpeza e antes de devolver a vez. Com a trava do registro presa, uma segunda suite com `--espera 1` pode receber 75 quando, na base, teria recebido a vez. `bin/suite.sh:210-223`, `bin/trava_teste.sh:35-42`.

A classe também alcança a sombra. O descritor da trava permanece aberto até o término do shell. O novo fechamento do registro ocorre dentro desse intervalo. Uma segunda operação da sombra pode esgotar sua espera durante o fechamento da primeira. `bin/sombra.sh:68-79`, `bin/sombra.sh:592,605,610,641`, `bin/sombra_trava.sh:21-38`.

### 5 — BLOQUEIA — A ACORDA ainda anuncia o lançamento antes de o lançador nascer

A validação por importação corrige o exemplo do módulo com erro de sintaxe. A execução efetiva continua dependendo de uma segunda abertura do arquivo, da inicialização de outro Python e da criação do filho. O titular anuncia o PID do intermediário antes dessas operações terminarem. `bin/acorda.py:196-229`, `bin/codex_admissao.py:295-302`, `bin/registro_job.py:429-488`.

Contraexemplo: TERM recebido pelo intermediário durante a reserva, antes de instalar os tratadores e realizar o fork. O lançador Bash pode jamais nascer, embora a ACORDA já tenha recebido o PID e escrito `LANCADO`. A trilha antiga interpreta esse evento como consumo. `bin/acorda.py:260-261`, `bin/registro_job.py:429-463`, `bin/rc_sem_colher.py:299-305`.

### 6 — BLOQUEIA — A regressão de stderr da volta permanece no caminho de recuperação

Quando a duplicação do descritor de aviso funciona, a separação do diagnóstico está correta. Quando falha, `_roda_host` volta a reunir stderr e stdout do instrumento no texto que julga.

Contraexemplo: o descritor adicional não pode ser alocado, o registro está indisponível e o primeiro selo devolve 1. O aviso antecede `SELOS HOST: test_... vermelho`. A expressão ancorada no início deixa de reconhecer o vermelho e a volta devolve 71. `bin/volta_intermediaria.sh:38-55`, `bin/suite_impacto_host.sh:27-33`.

### 7 — BLOQUEIA — A classe do RC bruto incorreto permanece

A correção do B9 anterior é válida para o Docker que devolve 3: se a anotação falhar, o fechamento poderá guardar `rc_executor=null`. `bin/suite.sh:42-46,210-216`, `bin/registro_job.py:344-353`.

Há outros caminhos com tradução já efetuada:

- `volta --somente-host` pode receber 1 da bateria, traduzi-lo para 71 em `_roda_host` e gravar 71 como RC bruto. `bin/volta_intermediaria.sh:42-62`.
- Na suite de pouso, uma primeira pista pode ter RC bruto 0 e certificação recusada. A segunda tentativa pode falhar antes da nova atribuição de `_JOB_BRUTO`. O fechamento conserva o bruto da primeira tentativa. `bin/suite.sh:680-698,716-717,833-842`.

Também falta condicionar causas não verdes à decisão correspondente. O fechamento CLI exige `--decidido` apenas para zero. Durante uma repetição da rota, a causa da tentativa anterior permanece disponível até a substituição posterior. `bin/suite.sh:452,683-695,833-834`, `bin/registro_job.py:727-732`.

### 8 — BLOQUEIA — A declaração da tentativa segue incompleta

A suite mede a árvore efetiva e a transmite ao executor, mas nunca entrega essa árvore ao registro. Isso permanece fora da cura D6, independentemente da dispensa dos recursos nulos em D9. `bin/suite.sh:64,934-944`, `bin/registro_job.py:280-286`.

Outro caminho restante: `suite --volta --motivo 'pre-opus OBRA'`, com `CODEX_OBRA=OUTRA`, abre a suite como OBRA e chama `volta --somente-host` sem transmitir o motivo. Essa volta abre como OUTRA e entrega OUTRA à bateria filha. `bin/suite.sh:54-55,307-310`, `bin/volta_intermediaria.sh:27-42`.

### 9 — BLOQUEIA — R18 exige uma entrega que o executor anterior não produz

A direção **executora nova → candidata antiga** foi corrigida pela variante sem escritor.

A direção inversa permanece problemática. A volta pode utilizar a porta instalada, que executa o helper da própria árvore do executor sobre a candidata. O helper da base produzia a prova de montagem sem a nova linha `git_montagem sem escritor: OK`. Tanto o leitor atualizado quanto R18 exigem essa linha para aceitar a entrega.

Contraexemplo: medir uma candidata a15 pelo executor ainda na main anterior ao pouso. Uma montagem verde da base será rejeitada pelo leitor novo. `bin/volta_intermediaria.sh:107-111`, `bin/suite_impacto_host.sh:443-450`, `bin/tests/test_suite_impacto_host_mundo.sh:174-196`, `bin/tests/test_registro_job.sh:606-615`, `x_1_diff.patch` — comportamento anterior do helper apresentado no anexo.

A versão efetivamente instalada no executor da prova a15 é [nao verificado].

### 10 — BLOQUEIA — A medida deixou de realizar a recuperação contratada

`medida` conta recuperáveis, mas não chama `recupera`. Uma tentativa local com dono, executor e grupo comprovadamente mortos permanece aberta caso a próxima operação seja apenas uma medição.

O contrato exige recuperação na abertura seguinte **e na medida**. A dispensa D9 trata registros externos, enquanto este contraexemplo utiliza a entrada local `executa`. `bin/registro_job.py:365-389,429,616-662`, `x_2_contrato.md:23`.

## 2. Resposta à volta a15

**A correção específica da âncora está presente.**

| Caminho | RC e decisão no trecho corrigido |
|---|---|
| Pouso certificado | Conserva o RC da rota e declara a decisão. `bin/suite.sh:841-843,875-876` |
| Recorte | Conserva o RC calculado, inclusive a tradução remota de 3 e 75. `bin/suite.sh:855-857,875-876` |
| Infra da rota | Conserva o RC da recusa. Uma falha de limpeza sai antes da marcação. `bin/suite.sh:452-455,874-876` |
| ROTA VM | Segue para a trava com `_JOB_DECISAO` ainda vazia. `bin/suite.sh:437-450,875-883` |

Os caminhos anteriores que marcam `_JOB_DECISAO` encerram a porta. A passagem normal para a trava não herda essa marca. O encerramento VM declara sua decisão após colher o RC. `bin/suite.sh:137-138,222-223,252,396-397,995-998`.

A âncora restaurada aparece uma vez em `bin/suite.sh:876`. Ela atende aos mutantes de `bin/tests/test_suite_rota_pista.sh:753,755` e `bin/tests/test_suite_pouso_na_pista.sh:1139`.

Também permanecem os trechos examinados da limpeza, tradução do RC, repasse de sinais e veredito da volta. `bin/tests/test_rm_com_guarda.sh:209,262,270,370,383,391`, `bin/tests/test_suite_motivo.sh:316`, `bin/tests/test_volta_intermediaria_rc.sh:113,160,166`.

Nenhuma outra âncora perdida foi identificada nessa busca. A execução de todos os mutantes e a comparação direta com a árvore a14 ficam [nao verificado].

## 3. Resposta à volta a14

| Pergunta | Resultado |
|---|---|
| Prova avulsa sem escritor | Presente. Duas fixtures independentes e RC composto. `bin/tests/test_suite_impacto_host_mundo.sh:23,163-171,214-218` |
| Bateria com MUNDO completo | R18 utiliza o juiz existente, sem preparar outro bwrap. `bin/tests/test_registro_job.sh:609-614`, `bin/tests/test_suite_impacto_host_mundo.sh:200-204` |
| Bateria dispensada integralmente | O seletor não chega a executar nenhum dos selos de host. `bin/suite_impacto.py:298-306` |
| Bateria parcial que contém R18 sem a entrega de montagem | R18 fica vermelho. Se MUNDO existir, recusa a entrega ausente. Se não existir, tenta a prova avulsa. A medição é condicionada à presença do selo mundo. `bin/suite_impacto_host.sh:397,443-450`, `bin/tests/test_registro_job.sh:609-615` |
| SHA dos dois leitores | Ambos conferem a porta da própria candidata. A fotografia do produtor é feita da porta passada pelo executor. `bin/tests/test_suite_impacto_host_mundo.sh:7-12,188-202,597-600`, `bin/suite_impacto_host.sh:447` |
| Teto de 120 segundos | Continua sendo compartilhado pelas duas variantes. A duração real sob carga está [nao verificado]. `bin/suite_impacto_host.sh:445-447` |

Mover a preparação para depois de `--julgar-git-montagem` é correto para o leitor, que precisa somente dos três arquivos entregues. Os caminhos de prova real continuam preparando bwrap e descartável. As verificações de montagem permanecem no selo. `bin/tests/test_suite_impacto_host_mundo.sh:54-105,174-218`.

O bloqueio 9 permanece decisivo para essa volta.

## 4. Resposta à volta a13

| Bloqueio anterior | Conferência atual |
|---|---|
| B1 — Pétrea | **Fechado no texto da candidata.** A coleta passou para `BIN.glob('*.py')`. Os selos modificados foram examinados pelo conjunto de nomes da lista fechada. `bin/tests/test_suite_impacto.py:117-119`, `bin/codex_pergunta.sh:345-358` |
| B2 — Cópia antiga | **Fechado naquela direção.** A prova aceita ausência do escritor. A direção inversa apresenta o bloqueio 9. `bin/tests/test_suite_impacto_host_mundo.sh:107-111,137-171` |
| B3 — Verde por TERM | **Corrigido no exemplo.** As quatro portas exigem declaração para zero. A classe de RC e causa anterior permanece no bloqueio 7. `bin/registro_job.py:727-732`, `bin/tests/test_registro_job.sh:420-470` |
| B5 — ACORDA | **Corrigido para importação inválida.** O lançamento posterior ainda tem a janela do bloqueio 5. `bin/acorda.py:201-229` |
| B6 — Abertura perdida | **Parcial.** Existe arquivo de perdas, com as falhas do bloqueio 3. `bin/registro_job.py:74-91,600-614` |
| B7 — Cobertura | **Reprovado.** A tentativa deixou de ser reutilizada em linhas sucessivas, mas o produtor real escreve três eventos por lançamento. Bloqueios 1 e 2. `bin/acorda.py:258-261`, `bin/registro_job.py:579-597` |
| B9 — Bruto traduzido | **Fechado para a tradução 3→1 da suite.** A classe permanece na volta e na repetição de pista. Bloqueio 7. `bin/registro_job.py:349-351`, `bin/volta_intermediaria.sh:42-62` |
| B10 — Declaração | **Fechado para a chamada direta da volta à bateria.** Árvore da suite e outro caminho de herança da obra permanecem incompletos. Bloqueio 8. `bin/tests/test_registro_job.sh:587-603`, `bin/suite.sh:307-310,934-944` |

D9 autorizou deixar de fora a recuperação de externos, os recursos nulos e a retenção. A espera do instrumento possui produtores reais capazes de mudar o resultado de jobs concorrentes, conforme o bloqueio 4. `bin/trava_teste.sh:35-42`, `bin/sombra_trava.sh:26-36`.

## 5. Preservação dos jobs

| Porta | Conferência |
|---|---|
| Suite | Comando Docker e sequência imagem → trava → run preservados. Introduz anotação antes do repasse de sinais e dentro da vez. `bin/suite.sh:925-979` |
| Volta | A decisão composta foi preservada. O tratamento do stderr ainda possui a regressão do bloqueio 6. `bin/volta_intermediaria.sh:38-55,117-153` |
| ACORDA | Conserva GO, mas muda o processo anunciado pelo titular e o momento em que o lançador nasce. `bin/acorda.py:196-229` |
| Sombra | Conserva o comando e seu RC no caminho normal. Acrescenta fechamento durante a ocupação da trava. `bin/sombra.sh:605-615,649-652` |
| Selos de host | Conserva os comandos principais e os tetos. A prova Git incorporou uma nova condição de aceitação, com o bloqueio 9. `bin/suite_impacto_host.sh:35-85,443-458` |

**Falhas específicas**

- Pasta sem escrita, ENOSPC e trava presa possuem tratamento por exceção. A publicação pode ter criado o JSON antes da falha final de fsync. O arquivo de perdas acrescenta o problema do bloqueio 3. `bin/registro_job.py:199-215,391-405`.
- Python ausente nas portas Bash permite continuar após aviso. A entrada `executa` depende do Python para alcançar seu fallback. `bin/suite.sh:64-71`, `bin/registro_job.py:1,429-441`.
- TERM e INT no intermediário passam por tratadores novos. Um sinal dirigido ao grupo pelo titular pode atingir o filho diretamente e também pelo repasse. `bin/codex_admissao.py:142-145`, `bin/registro_job.py:446-488`.
- RC 75 direto é preservado no caminho normal. A disputa pela trava pode mudar o RC de outro job. `bin/tests/test_registro_job.sh:60-68,100-117`, `bin/trava_teste.sh:35-38`.
- A reexecução normal `--na-vez` conserva o ID. `bin/suite.sh:62-71,210-216,936-944`.

Equivalência integral sob ENOSPC real, TERM, INT e carga concorrente [nao verificado].

## 6. Escritor, verdade e reconciliação

Identifiquei somente o módulo como escritor de produção da pasta. A publicação reutiliza `colher_rc._publica`. As reservas iguais são serializadas por trava estável e link exclusivo. O vínculo pai-filho é armazenado como ID, sem adquirir a trava do pai. `bin/registro_job.py:99-116,199-215,242-245,269-295`, `bin/colher_rc.py:66-83`.

Não identifiquei ciclo envolvendo duas travas de registros. A permanência de travas operacionais enquanto se escreve o registro é o bloqueio 4. `bin/registro_job.py:374-389`, `bin/suite.sh:212-213`, `bin/sombra.sh:71-72`.

| Situação | Resultado |
|---|---|
| Dono morto, executor vivo | Aberto, DONO MORTO |
| PID reciclado | Identidade anterior morta pelo starttime |
| Máquina reiniciada | Identidade anterior morta pelo boot |
| Dono, executor e grupo locais comprovadamente mortos | Recuperável, SEM CAUSA e `rc_job=null` |
| Executor externo ou identidade incerta | Permanece aberto |
| Reserva órfã comprovadamente não nascida | Recuperável |

`bin/registro_job.py:138-192,361-389,643-648`.

O recuperador escreve apenas SEM CAUSA. A porta fornece as demais classificações. Os problemas restantes de integridade entre causa, bruto e decisão estão no bloqueio 7. `bin/registro_job.py:335-359,384-386,727-732`.

## 7. Medida e contrato x_2

Para os JSON legíveis dentro da janela, a soma por tipo fecha assim:

`verde + CODIGO + AMBIENTE + SUPERADO + SEM CAUSA + sem_final` [nao verificado]

DONO MORTO é subconjunto de `sem_final`. DESCOBERTO inclui novamente DONO MORTO, pistas descobertas e linhas de perdas. Os ilegíveis são contados antes do filtro temporal. Esses números não são parcelas disjuntas do universo. `bin/registro_job.py:625-662`.

`CLOCK_REALTIME_COARSE` ainda admite dois casos de borda:

- Reserva efetuada depois do corte pode receber o instante do tick anterior e ficar fora da janela.
- Recibo anterior à reserva, situado no mesmo tick, pode satisfazer o intervalo inclusivo.

Um recibo copiado com mtime antigo também fica fora da busca. `bin/registro_job.py:282,530-546,636`.

### Conferência das exigências

| Exigência de x_2 | Resultado |
|---|---|
| Universo da fatia a | Todas as portas possuem chamadas ao instrumento. Cobertura efetiva reprovada pelos bloqueios 1–3 e 5. |
| ID exclusivo, pai e publicação durável | Implementados. `bin/registro_job.py:269-295` |
| Conclusão idempotente | Implementada com recusa da conclusão divergente. `bin/registro_job.py:344-359` |
| Identidades de dono e executor | Presentes. Container permanece `None`. A reconciliação externa está declaradamente adiada. `bin/registro_job.py:302-313,365-372` |
| Recuperação na medida | Bloqueio 10. `bin/registro_job.py:616-662` |
| Prazo e job preservado | Bloqueios 3–6. |
| Numerador e denominador | Implementados, inclusive SEM CAUSA. `bin/registro_job.py:649-662` |
| Referência histórica | 393/942 e ressalva da comparabilidade presentes. `bin/registro_job.py:663` |
| Wrapper e leitor Stop | Declarados para fatia b. `x_2_contrato.md:15-16` |
| Primeiro efeito real, percentual superior a 42%, APROVA-DIFF e reversão operacional | [nao verificado] |

## 8. Aviso de abertura indisponível e chamadores que copiam portas

Sem o módulo ao lado, perde-se o registro. A abertura sequer alcança `_abertura_perdida`. Nas portas Bash o RC do corpo tende a ser preservado, com acréscimo de stderr. `bin/suite.sh:64-71`, `bin/volta_intermediaria.sh:31-36`, `bin/sombra.sh:77-82`, `bin/suite_impacto_host.sh:27-33`.

| Chamador | Consequência |
|---|---|
| `test_suite_motivo.sh:54` | Aviso adicional. RC e verificações de diagnóstico continuam. Sem registro. `bin/tests/test_suite_motivo.sh:82,112` |
| `test_suite_rota_pista.sh:41` | Aviso no stderr separado. Sem registro. `bin/tests/test_suite_rota_pista.sh:165,351` |
| `test_rm_com_guarda.sh:114` | A maioria das chamadas descarta a saída. Sem registro. `bin/tests/test_rm_com_guarda.sh:151,184-186` |
| `test_suite_pista_c16.sh:172` | Aviso na saída combinada. O selo julga RC e trechos. Sem registro. `bin/tests/test_suite_pista_c16.sh:180-200` |
| `test_acorda.sh:359` | Aviso em `suite.out`. RC colhido separadamente. Sem registro da suite copiada. `bin/tests/test_acorda.sh:424-428` |
| `test_suite_pouso_na_pista.sh:971,976,998,1018` | Aviso separado do stdout. Sem registro. `bin/tests/test_suite_pouso_na_pista.sh:357-358` |
| `test_volta_intermediaria_rc.sh:21-22` | Agora copia o escritor e exige 40 registros. Sua ausência reprova a fixture. `bin/tests/test_volta_intermediaria_rc.sh:171-187` |
| `test_suite_impacto.py:117-119` | Agora copia os módulos e fornece raiz descartável. `bin/tests/test_suite_impacto.py:89-91,999-1010` |
| `test_suite_impacto_host_mundo.sh:107-111` | A montagem possui variante com escritor e variante sem escritor. A última aceita o aviso. `bin/tests/test_suite_impacto_host_mundo.sh:132-171` |
| `test_sombra_captura_teste.sh:15` e `test_sombra_bloco_falhou_rc.sh:15` | Extraem funções. A abertura geral da porta fica fora da prova. `bin/tests/test_sombra_captura_teste.sh:36-43`, `bin/tests/test_sombra_bloco_falhou_rc.sh:29-35` |
| `test_pista_certifica.sh:66` | Usa a suite como fonte da definição de flags. `bin/pista_certifica.sh:87` |

A distinção entre **“não abriu” e “não houve job”** segue impossível em todos os casos. A própria docstring declara que perdas sem linha persistida ficam somente no stderr. A medida não lê esse stderr nem publica um indicador de cobertura indeterminada. `bin/registro_job.py:600-662`.

## 9. Pétrea e selos existentes

O diff fornecido não altera diretamente item da JUIZ-FECHADA. A varredura dos módulos eliminou os nomes que haviam tornado `test_suite_impacto.py`

[truncado em 20000 de 24584 caracteres]

## 20/12 09:37 · sessao ba45306b5d25 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED, mutantes e suite | onde: app/colaboradores/views.py:3121

### Cura

- Função interna `recusar` chama o registrador canônico e entrega o mesmo motivo na resposta HTTP. `app/colaboradores/views.py:3121`
- As quatro recusas preservam seus status, textos e ordem das checagens. A recusa por permissão passa `cid`, as demais passam `colab`. `app/colaboradores/views.py:3126`, `:3132`, `:3150`, `:3156`

### Testes [nao verificado]

- Quatro testes HTTP verificam usuário, colaborador, motivo, exatamente uma linha de log, status, corpo da resposta e ausência de criação de `RegularizacaoExterna`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:118`
- GET do formulário e regularizações válidas verificam ausência de logs de recusa. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:85`, `:99`, `:109`

### RED e mutantes

O RED esperado dos quatro testes novos é a ausência de registro capturado por `assertLogs`. A execução fica pendente de certificação pelo Code. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:120` [nao verificado]

Cada mutante restaura a resposta HTTP original exclusivamente em uma recusa. Os quatro patches passaram individualmente por `git apply --check`.

**M1 — Sem permissão.** Teste `test_regularizar_sem_permissao_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:130`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3125,3 +3125,3 @@
     if not tem_acao(request.user, 'regularizar_batida'):  # J3 rbac 20/07: juiz por acao
-        return recusar(HttpResponseForbidden, 'Sem permissao para regularizar.', cid)
+        return HttpResponseForbidden('Sem permissao para regularizar.')
     colab = get_object_or_404(Colaborador, pk=cid)
```

**M2 — Categoria inválida.** Teste `test_regularizar_categoria_invalida_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:136`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3131,3 +3131,3 @@
         if categoria not in validas:
-            return recusar(HttpResponseBadRequest, 'Escolha o motivo da regularizacao.', colab)
+            return HttpResponseBadRequest('Escolha o motivo da regularizacao.')
         motivo = (request.POST.get('motivo') or '').strip()
```

**M3 — Nenhum item.** Teste `test_regularizar_sem_itens_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:141`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3149,3 +3149,3 @@
         if not itens:
-            return recusar(HttpResponseBadRequest, 'Nenhum item informado.', colab)
+            return HttpResponseBadRequest('Nenhum item informado.')
         reg = criar_regularizacao_externa(
```

**M4 — Vínculo encerrado.** Teste `test_regularizar_vinculo_encerrado_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:145`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3155,3 +3155,3 @@
             from chamados.services.trilha_reabertura import MENSAGEM_VINCULO_ENCERRADO
-            return recusar(HttpResponseBadRequest, MENSAGEM_VINCULO_ENCERRADO, colab)
+            return HttpResponseBadRequest(MENSAGEM_VINCULO_ENCERRADO)
         return resposta_acao(request, ok=True, volta_padrao=reverse('core:dashboard'),
```

### Verificação local

- Sintaxe por `ast.parse`, com `PYTHONDONTWRITEBYTECODE=1`, aprovada nos dois arquivos alterados.
- `git diff --check` aprovado.
- RED, execução dos mutantes, censo e suite inteira [nao verificado], conforme o rito solicitado. [nao verificado]

O verde do resumo refere-se à construção e às verificações estáticas realizadas. [nao verificado]

_5564 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
