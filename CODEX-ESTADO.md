# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 00:59** · publicado em **21/12/2026 00:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 00:59 · sessao 10c9c1ce2898 · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e volta dz16 | onde: app/chamados/services/validacao.py:1324

### Redução de escopo

- Retiradas a fotografia dos motivos e a comparação textual. O aviso identifica pelo PK a irmã cuja pendência foi confirmada na releitura e apresenta a recusa como fato da tentativa deste clique. `validacao.py:893,1023-1032,1273,1284,1324-1325`.
- O desfecho factual da pergunta validada permanece idêntico ao da base. Os contratos K6 e espera_163 foram preservados. `validacao.py:1326-1360`, `materializacao.py:2150-2154,2195-2202`.
- Dublês c45 e resolver_f1a restaurados à versão anterior à dz13. A c48 reutiliza o dublê do resolver. `test_saida_noturna_c45_sem_banco.py:88-89`, `test_resolver_f1a.py:48-52`, `test_saida_noturna_c48_sem_banco.py:18`.

### RED-CERTO

O teste `test_RED_o38_causa_da_irma_vetada_sem_carimbo` cobre as 16 combinações. Na base, o novo assert da linha 696 deve falhar porque o aviso apresenta a causa diretamente, sem explicitar a tentativa e a pendência relida. `test_validar_diz_o_desfecho.py:639-721`. [nao verificado]

| Mutante | Falha esperada |
|---|---|
| `o38_recibo_sem_pk` — retirar o PK do aviso | Linha 695 |
| `o38_recibo_sem_pendencia` — retirar a confirmação textual da pendência relida | Linha 696 |

Substituídos os mutantes da causa vigente no registro existente. `e4c_f5_voltaD_mutantes.py:48-61`.

### Prova

Sintaxe Python, âncoras dos mutantes e igualdade do desfecho próprio com a base conferidas em memória. `validacao.py:1326-1360`.

RED executado, morte efetiva dos mutantes, suíte e Ruff [nao verificado]. [nao verificado]

### Saldo

B1 residual e atualidade da causa entre tentativas concorrentes seguem ao ESMERIL, com reentrada por impacto medido. Casos individuais de cadastro e batida seguem à lista do administrador. `CORTES.md:736`, `LEIS.md:124`.

### Mensagem para commit da sessão [nao verificado]

Commit reservado à sessão conforme `bin/codex_pergunta.sh:962`.

```text
O38 dz16: reduzir o aviso das irmas ao recibo factual do clique

LEI-AKITA: origem=validacao.py aviso das irmas, testemunha=releitura da pendencia na porta, RED=test_RED_o38_causa_da_irma_vetada_sem_carimbo, quem-mais-le=inline/lote e acao_validar_pergunta, juizes novos=0, padrao=Single Source of Truth
```



## 21/12 00:54 · sessao 57a0adbdd944 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: devolver impedimento 3 ao chat | onde: /home/ronald/wt-codex-competencia-paga-um-juiz-195854/app/folha/management/commands/carregar_competencias_pagas.py:85

## 0. Conferência do V2

A cópia m9 foi localizada em `/home/ronald/wt-codex-competencia-paga-um-juiz-195854`, com o HEAD `f309e69d1` indicado em `app/docs/RELATO.md:812`. Uso `m9/` como prefixo dessa árvore.

**Os dois impedimentos anteriores estão respondidos pelo V2, mas a implementação da carga revela um terceiro.**

1. **K1 — Confere para marcar e desfazer.** A exceção autoriza a aquisição de Empresa pelas portas da marca. Ambas adquirem uma única Empresa e prosseguem para a escrita da marca e sua trilha. `m9/app/folha/services/competencia_paga.py:101-144`.

2. **Pauta — Confere.** Restaurar o encerramento da rodada diante de cabeça existente elimina a corrida introduzida pela complementação incremental da m9. Os descobertos passam à lista do DP, conforme x_1. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-131`; `m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`.

### Impedimento 3 — A carga adquire várias Empresas na mesma transação

A exceção literal do V2 exige adquirir a Empresa da marca e nada depois dela. A carga da m9 funciona assim:

- O `handle` inteiro é atômico. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-62`.
- Adquire **todas as Empresas**, em ordem de PK, antes de calcular quais marcas precisam ser criadas. Uma segunda carga, sem nenhuma marca a criar, também adquire todas elas. `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-36,85-97`.
- A reversão adquire todas as Empresas do manifesto antes de selecionar as marcas ainda ativas. Há RED que exige expressamente esse comportamento. `m9/app/folha/management/commands/carregar_competencias_pagas.py:113-128`; `m9/app/folha/tests/test_competencia_ja_paga.py:425-457`.

Fatiar a transação por Empresa altera outro contrato existente. O RED exige reversão integral do estoque quando falha a segunda escrita da trilha, tanto na aplicação quanto no desfazimento. `m9/app/folha/tests/test_competencia_ja_paga.py:459-491`.

Um ciclo novo causado pela carga ordenada está [nao verificado]. A divergência demonstrada é de **escopo literal**, conforme LEI-AKITA 9 e PRINCIPIO. `CLAUDE.md:26-27,162-169`.

O corte precisa decidir se a exceção compreende o conjunto ordenado de Empresas da carga, preservando sua atomicidade integral, ou se a própria atomicidade da carga será revista.

**PAREI no item 0, impedimento 3**, conforme a instrução de conferência do V2.

## 21/12 00:54 · sessao dd8a22b5aa83 · - · - · origem=Ronald (tmux)

**B4 e pauta conferem.** O V2 restaura a interrupção da rodada diante de cabeça existente, inclusive feita pelo DP, eliminando a complementação introduzida na m9. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-145`; `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`.

- Manter K10, fonte, ambas as marcas de cabeça e a identidade explícita `col<ID> - nome`. Eliminar `Count`, consulta por nome atual e fallback `chave=pessoa`. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:29-43,111-124,144-178`.
- Adaptar T8c para encaminhar 25/10 e 26/10 à lista DP, preservando integralmente a cabeça e filhas legadas. Segunda rodada idêntica. Cobrir nome reutilizado, renomeação, homônimo e texto legado coincidente com `col<ID>`. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:607-691`.
- Manter C11 corrente paga e conferência cadastral em leitura, preservando `agora` da main. `wt-m9/app/escala/services/cadastro_realidade.py:539-559,626-660,1121`; `app/escala/services/cadastro_realidade.py:573`.

A consulta enviada ao agente principal usa `tenant_command shell` com transação `READ ONLY`, K10, o predicado C11 e cobertura exclusivamente por ID explícito. Produz referências das legadas e pares descobertos `col<ID>/data` para âncoras já pautadas. `bin/sombra.sh:138,255-260`; `app/pautas/models.py:60-64,83-104`; `app/escala/services/cadastro_realidade.py:492-498,597-609`.

Terceiro impedimento na pauta [nao verificado]. Lista efetiva, cardinalidade e resultados dos testes [nao verificado]. [nao verificado]

## 21/12 00:53 · sessao c071e61d0a6c · - · - · origem=Ronald (tmux)

RESUMO: sem-sitio | proximo: registrar encerramento sem pouso da jan4 e manter a divida em fila | onde: app/docs/CORTES.md:922

## 1. Catraca viva

**30 sítios J — 14 no motor e 16 fora.** Censo executado em memória sobre 804 arquivos, com zero divergência entre código e inventário. `app/ponto/tests/test_contract_no_batida_date.py:391-410,430-437`

| Instrumento | Número na cópia |
|---|---:|
| `DIVIDA_DIA_DA_BATIDA` | 30 |
| Pareadores | 9 |
| Derivações de dia | 47 |
| Censo B1 | 44 |
| Censo B2 | 165 |

Referências dos dois instrumentos: `app/ponto/tests/test_contract_no_batida_date.py:410`, `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`.

Selos obrigatórios:

- `ContractNoBatidaDateTest.test_registro_por_sitio` — `app/ponto/tests/test_contract_no_batida_date.py:430-437`.
- `test_celula_vermelha_enquanto_houver_divida` — `app/ponto/tests/test_contract_no_batida_date.py:600-606`.
- `CatracaTurnoDoParTest.test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` — `app/core/tests/test_medida_turno_do_par.py:518-533`.

A célula turno/marcos permanece declarada vermelha, com o PRONTO global em aberto. `app/core/contratos_estruturais.py:225-231`, `app/docs/CORTES.md:790`

### 16 sítios fora do motor

| Nº | Sítio | Situação |
|---:|---|---|
| 1 | `app/chamados/services/disputa_emissao.py:810` | Guarda da entrada do órfão |
| 2 | `app/chamados/services/disputa_emissao.py:811` | Guarda da saída do órfão |
| 3 | `app/escala/utils.py:1969` | Jornada intermitente |
| 4 | `app/folha/export.py:518` | Presença em férias, gate do TXT |
| 5 | `app/ponto/calculador/nucleo.py:141` | Oráculo, fallback do par sem dia |
| 6 | `app/ponto/calculador/nucleo.py:241` | Oráculo, fallback da sequência |
| 7 | `app/ponto/janelas.py:96` | Tentado na jan1–jan3 |
| 8 | `app/ponto/propositor.py:364` | **D7 — jan4–jan6 — V3-BATERIA** |
| 9 | `app/ponto/services/cartorio.py:1437` | Piso da adesão |
| 10 | `app/ponto/services/credito_parcial.py:77` | Consumidor de períodos do motor |
| 11 | `app/ponto/services/dia_pago.py:132` | Consumidor de períodos do motor |
| 12 | `app/ponto/services/fechamento.py:253` | Seleção da fatia |
| 13 | `app/ponto/services/fechamento.py:1031` | Presença em dias órfãos |
| 14 | `app/ponto/services/fechamento.py:1077` | Dia do período órfão |
| 15 | `app/ponto/services/fechamento.py:1946` | `timezone.localtime(quando).date()` |
| 16 | `app/ponto/services/fechamento.py:1946` | `quando.date()` |

Inventário oficial e histórico das tentativas: `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251-258,314,320-345`, `app/docs/RELATO.md:3403-3415,852`, anexo `x_3_proximo.md:1-9`.

### 14 sítios do motor — zona !

Todos em `app/ponto/motor_calculo_v2.py`:

| Função | Sítios |
|---|---|
| `_periodos_pelo_marco` | :626, :734, :735 |
| `_dia_do_turno_do_par` | :1054 |
| `_previsto_do_dia` | :1399 |
| `_intervalo_descontado_no_dia` | :1485 |
| `_julgar_pontualidade` | :2306, :2346, :2371, :2451, :2453, :2463 |
| `calcular_mes` | :2663, :2691 |

O ! existente autoriza exclusivamente a troca dessas derivações pela leitura do juiz, sob as invariantes do corte e DIFF 10/11/12 antes do pouso. `app/ponto/tests/test_contract_no_batida_date.py:299-310`, `app/docs/CORTES.md:789-791,845,850-855`

### Destinos da jan4

- **V3-BATERIA:** D7 permanece como dívida viva na origem `app/ponto/propositor.py:364`. Anexo `x_3_proximo.md:1`.
- **ESMERIL:** custo de cargas e regressão do tripwire, conforme encerramento fornecido. O chokepoint está em `app/chamados/services/disputa_emissao.py:138-167`. Anexo `x_3_proximo.md:1-7`, `app/docs/BACKLOG.md:1935`.
- D1–D6 saíram do contrato anterior. São saldos de verificação, transação e cobertura tratados por seus respectivos destinos. `app/docs/RELATO.md:809,840,852`.

A baixa efetiva da jan4 na main permanece [nao verificado]. O censo da cópia ainda encontra D7.

## 2. ENTRADA-DE-OBRA e MENOS-E-MAIS

**Nenhum sítio demonstrou passar pela entrada com o dado disponível.** Aplicam-se a medida estratificada, a saída existente, a origem e a dependência de outras obras. `CLAUDE.md:175-180,233-238`, `app/docs/CORTES.md:752,759,863-865,922`

| Candidato | Motivo para segurar a construção |
|---|---|
| Disputa | Já consulta `turnos_do_colab`. O delta próprio das duas guardas civis e o custo da troca estão [nao verificado]. `app/chamados/services/disputa_emissao.py:786-812,875-882` |
| Grade | A derivação participa da jornada intermitente e tem leitores vivos. Impacto [nao verificado]. `app/escala/utils.py:1969,2252` |
| Férias | A derivação participa do gate do TXT. Impacto [nao verificado]. `app/folha/export.py:518,523-530,910` |
| Janelas | A guarda hoje verifica tanto o dia civil quanto o dia julgado. A tentativa jan1–jan3 encontrou bloqueio transacional. `app/ponto/janelas.py:87-104`, `app/docs/RELATO.md:1547,3415,852` |
| Cartório | Participa da decisão de adesão. Impacto [nao verificado]. `app/ponto/services/cartorio.py:1437,1749` |
| Crédito parcial | A mesma migração já consta como encerrada pela medida. Novo impacto [nao verificado]. `app/docs/BACKLOG.md:2373`, `app/ponto/services/credito_parcial.py:77` |
| DiaPago e fechamento | Participam da atribuição de períodos, rubricas ou competências. Delta funcional [nao verificado]. `app/ponto/services/dia_pago.py:109-132`, `app/ponto/services/fechamento.py:253,1031,1077,1935-1947` |

### Menor raio para eventual nova leitura

**`app/ponto/calculador/nucleo.py:141`**, fallback civil dos pares sem dia.

- **Já faz?** Os caminhos atuais de alimentação entregam o dia atribuído pelo mapa. A compatibilidade com pares de dois elementos continua expressamente implementada e testada. `app/ponto/calculador/alimentacao.py:91-103`, `app/ponto/calculador/nucleo.py:120-141`, `app/ponto/tests/test_calculador_regras.py:171,187`.
- **Quanto afeta?** Colaboradores, dias, minutos e TXT nas competências 10/11/12 [nao verificado].
- **Cabe na origem?** A troca seria localizada, porém a retirada da compatibilidade depende de comprovar seus consumidores. A função continua viva, inclusive no oráculo independente. `app/ponto/management/commands/e6_oraculo.py:163`, `app/ponto/calculador/alimentacao.py:518,522`.
- **MENOS-E-MAIS:** conservar a implementação até demonstrar o defeito e sua incidência. `CLAUDE.md:175-180`, `app/docs/LEIS.md:139`.

### D7 e o apetite consumido

O dado mais recente registra **6 dias de pertencimento e zero TXT**, seguido de três voltas para um teto de uma. Anexo `x_3_proximo.md:1-9`, `app/docs/RELATO.md:852`.

A última volta registra 230 consultas para teto 224 e um vermelho do tripwire. Anexo `x_3_proximo.md:3`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381`.

**DECIDIDO PELA LEI ENTRADA-COM-APETITE-V2 (3)(5): encerrar a fatia sem pouso | contestável.** `app/docs/CORTES.md:922`

## 3. Saída simples e estado proposto

- **DP:** encaminhar os casos individualizados de CADASTRO/BATIDA, incluindo a lista residual de D3 prevista no contrato. Identidades e quantidade atualmente elegível [nao verificado]. `app/docs/RELATO.md:852`, `app/docs/LEIS.md:124`.
- **V3:** conservar os casos pela regra de D7. `app/docs/BACKLOG.md:1768`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:75-115`.
- **ESMERIL:** conservar os laudos das duas regressões no destino existente. `app/docs/BACKLOG.md:1935`, anexo `x_3_proximo.md:1`.
- **DIA:** **ABERTA POR DÍVIDA — SEM CONSTRUTOR — AGUARDA MEDIDA DE SÍTIO ELEGÍVEL.** Fatia jan4 encerrada. Catraca 30, PRONTO global pendente. `app/docs/CORTES.md:786-791,922`.

O brief de construção fica sem aplicação nesta entrada. Nova fatia depende de caso demonstrado e teto escrito próprio. `app/docs/CORTES.md:922`.

Nenhum arquivo criado, editado ou apagado. Identidade Git do HEAD da main, execução da suíte e reprodução em produção [nao verificado]. [nao verificado]

## 21/12 00:53 · sessao cdeaa7b02583 · - · - · origem=Ronald (tmux)

**2. Portão LU2-06**

- **Espinha: não está comprovada a conclusão exigida.** B2b permanece pendente (`app/docs/BACKLOG.md:842`), com apenas F0 pousado (`app/docs/BACKLOG.md:2498`). A guarda das perguntas vivas e a costura continuam consultando K6 (`app/chamados/models.py:416`, `app/chamados/services/fio.py:1058,1655`, `app/chamados/services/vigia_fio.py:853-861`). A correspondência histórica exata com `fio.py:815` está [nao verificado].
- **Destino dos chamados: não.** K10 recusa pagamentos externos e conta `paga_fora` (`wt-m9/app/chamados/services/cobranca_folha.py:62-72`), mas a prévia exclui esses chamados do envio sem expor o contador ou alterar seu estado (`app/chamados/views_cobrar.py:76-114`).
- **Medida real antes/depois: [nao verificado].** Os 1.134 chamados e 620 colaboradores são resultados de simulação (`app/docs/RELATO-ARQUIVO.md:45711`).

Ambas as pendências condicionam somente o pouso, conforme x_1 e `app/docs/CORTES.md:652`. A construção pode prosseguir.

## 21/12 00:53 · sessao 875927f91f54 · - · - · origem=Ronald (tmux)

**sem-sitio — nenhum sítio restante demonstrou passar pela entrada com o dado disponível.**

- **Propositor:** D7 é o candidato já tentado e encaminhado à bateria V3 pelo anexo x_1. `app/ponto/propositor.py:341-369`.
- **Órfão na virada:** já consulta o pareador canônico e conserva a guarda do cruzamento civil. O delta particular dessa guarda permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:786-812,875-882`.
- **Crédito parcial:** o leitor existe em `app/ponto/services/fechamento.py:1265`. A mesma migração foi encerrada sem obra pela medida histórica registrada no `app/docs/BACKLOG.md:2373`. Novo impacto [nao verificado].
- **Grade, férias, cartório:** funções vivas, com efeito potencial na grade, retenção do TXT e adesão. Seus deltas estão [nao verificado]. `app/escala/utils.py:1969,2252`, `app/folha/export.py:518,523-530,910`, `app/ponto/services/cartorio.py:1437,1749`.
- **Competência e fechamento:** a guarda verifica ambos os dias, civil e atribuído ao turno. As outras derivações entram na seleção de fatias, períodos órfãos e competências de recálculo. Impacto [nao verificado]. `app/ponto/janelas.py:97-104`, `app/ponto/services/fechamento.py:253,1031,1077,1935-1947`.
- **DiaPago:** o fallback documentado atua quando falta o mapa do período. A lavratura consome a função. Impacto [nao verificado]. `app/ponto/services/dia_pago.py:109-131,198,250,262,276`.

**Menor raio aparente para futura conferência:** o fallback de calendário em pares sem dia em `app/ponto/calculador/nucleo.py:141`. Os caminhos atuais fornecem o dia pelo mapa (`app/ponto/calculador/alimentacao.py:91-103`, `app/ponto/calculador/periodo.py:611-615,755`), mas a compatibilidade com tuplas de dois elementos segue expressamente documentada e testada. `app/ponto/calculador/nucleo.py:120-141`, `app/ponto/tests/test_calculador_regras.py:171,187`.

A L-111 permite apagar a função que perdeu o último chamador de produção. `minutos_do_oraculo` permanece viva, inclusive pelo ramo independente de sequência. `app/docs/LEIS.md:139`, `app/ponto/management/commands/e6_oraculo.py:163`, `app/ponto/management/commands/diff_calculador.py:448`, `app/ponto/calculador/alimentacao.py:518,522`. Nenhuma deleção integral foi justificada. Incidência do fallback e autorização para remover a compatibilidade [nao verificado].

A obra deve ficar sem nova fatia construtora, com dívida pendente e retomada condicionada a caso e impacto demonstrados. `app/docs/CORTES.md:788-791,922`.

## 21/12 00:52 · sessao 32abab8bd03c · - · - · origem=Ronald (tmux)

**Catraca da obra:** 30 ocorrências J, incluindo 14 no motor e 16 externas. Censo real em memória sobre 804 arquivos, sem divergência entre o inventário e o código. `app/ponto/tests/test_contract_no_batida_date.py:391-410,430-437,600-606`.

**Catraca AST complementar:** 9 pareadores e 47 derivações, respectivamente 9 e 99 ocorrências. A1=6, A2=15, B1=44, B2=165. `app/core/tests/test_medida_turno_do_par.py:131-132,191-304,518-550`.

Inventário J por origem:

- `app/chamados/services/disputa_emissao.py:810-811`
- `app/escala/utils.py:1969`
- `app/folha/export.py:518`
- `app/ponto/calculador/nucleo.py:141,241`
- `app/ponto/janelas.py:96`
- `app/ponto/motor_calculo_v2.py:626,734-735,1054,1399,1485,2306,2346,2371,2451,2453,2463,2663,2691`
- `app/ponto/propositor.py:364` — D7, jan4, V3-BATERIA conforme anexo.
- `app/ponto/services/cartorio.py:1437`
- `app/ponto/services/credito_parcial.py:77`
- `app/ponto/services/dia_pago.py:132`
- `app/ponto/services/fechamento.py:253,1031,1077,1946` — duas expressões na última linha.

A dívida mantém a célula turno/marcos vermelha. `app/core/contratos_estruturais.py:225-231`.

Identidade do HEAD da main [nao verificado]. A cópia não disponibiliza metadados Git.

## 21/12 00:52 · sessao 9df6091ee9e5 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: diverge | proximo: corrigir a unidade de contagem no corte antes de abrir a primeira classe | onde: app/core/medida_turno_do_par.py:425-438.

Catraca real medida: **47 itens (44 funções B1 + 3 sítios nomeados), com 99 ocorrências**. Distribuição por arquivo: 11 no motor e 36 fora. A dívida J registra **30 sítios (14 motor + 16 fora)**, conforme `app/ponto/tests/test_contract_no_batida_date.py:391-410` e `app/docs/BACKLOG.md:1930`. Portanto, a soma por sítios exigida pelo corte não corresponde à catraca de 47.

## 21/12 00:51 · sessao e4c438f8391f · O38 · leitura · origem=Code

RESUMO: reduzir | proximo: retirar a promessa de causa vigente das irmãs entre atos concorrentes e certificar o recibo factual do clique | onde: app/chamados/services/validacao.py:1330

**DECIDIDO PELA LEI — PRINCIPIO 7b e ENTRADA-DE-OBRA: REDUZIR ESCOPO | contestavel.** (`CLAUDE.md:162-180,212-238`)

## 1. Teto de apetite

O `laco_dz10` escreveu **uma volta curativa**, limitada aos B1–B3 e aos selos afetados. O teto original da O38 consta como [nao verificado] no próprio laudo. (`x_3_laco_dz10.md:1,29`)

**O limite residual foi ultrapassado.** Depois daquela decisão vieram cinco construtores, dz11 a dz15, e duas novas colheitas de verificador, ambas com bloqueio. (`x_4_proximo_o38.md:1-12`)

A formalização desse teto no contrato está [nao verificado]. A cópia disponível de `app/docs/CORTES.md` termina na linha 841. O item (5) da ENTRADA-COM-APETITE-V2, informado como `CORTES.md:922`, e a redação integral da saída (3) estão [nao verificado].

## 2. Por que reduzir

| Critério | Evidência |
|---|---|
| Disparo do laço | Mesmo arquivo, bloqueios 1 → 1. `x_2_verif_dz12.md:1`, `x_1_verif_dz15.md:1`, `CLAUDE.md:212-217`. |
| Progresso | A dz15 cobre os 16 cenários de veto sem carimbo. `app/chamados/tests/test_validar_diz_o_desfecho.py:624-698`. |
| Limite do desenho | A igualdade de texto não identifica uma nova tentativa de materialização. `validacao.py:1330`, `materializacao.py:1931-1937`. |
| Impacto do B1 residual | Colaboradores, dias e minutos afetados por competência [nao verificado]. |

A sequência F6 → espera_163 → F6 demonstra a insuficiência da fotografia de `recusa_motivo`. A espera conserva o registro anterior e a segunda recusa F6 pode conservar exatamente o mesmo texto. (`materializacao.py:2195-2202,1931-1937`, `validacao.py:900-905,1330`)

Pela MENOS-E-MAIS, instituir identidade persistente de cada tentativa, contador de recusas ou novo juiz exigiria justificativa de necessidade e custo. O benefício desse mecanismo para o residual está [nao verificado]. (`CLAUDE.md:175-180,233-238`)

## 3. ENTRADA-DE-OBRA

- **Já faz?** A origem devolve os erros efetivos da tentativa. Para perguntas tipo `hora`, a testemunha existente também informa o impedimento atual e já é consumida pelo fio. (`validacao.py:889-895`, `materializacao.py:948-1048`, `fio.py:363-369`)
- **Quanto afeta?** O laudo anterior informa 64 escolhas de 13 pessoas em 30 dias. O BACKLOG registra 361 perguntas de 88 colaboradores para a ROTULO. Esses números sustentam o problema original. A incidência do B1 residual está [nao verificado]. (`x_3_laco_dz10.md:26`, `app/docs/BACKLOG.md:2520`)
- **Cabe em aviso simples?** Sim, mediante recibo que identifique o motivo da tentativa realizada e informe a pendência confirmada na releitura. A determinação do impacto residual segue a exigência do LACO-MEDE-IMPACTO. (`validacao.py:1248-1286,1317-1333`, `app/docs/CORTES.md:736,743`)

## 4. Recorte decidido

| Destino | Escopo |
|---|---|
| **Pouso candidato** | Desfecho factual da pergunta validada, autoria, contagem, reaproveitamento, folga e prova de batida. `validacao.py:1334-1368`, `app/docs/BACKLOG.md:1499`. |
| **Aviso simples das irmãs** | Informar a tentativa ocorrida neste clique, identificada pelo PK, e a pendência confirmada na releitura. `validacao.py:1270-1286,1317-1333`. |
| **ESMERIL — ESTRUTURA** | Atualidade da causa nominal entre tentativas concorrentes, incluindo B1 residual. Reentrada mediante impacto medido. `validacao.py:1330`, `app/docs/CORTES.md:736`. |
| **Lista do administrador** | Casos individuais comprovados de CADASTRO ou BATIDA, pela L-099. `app/docs/LEIS.md:124`. |

A fotografia de motivos e a comparação textual saem do recorte. Os vetos K6 e espera_163 conservam seus contratos de preservação do registro. (`validacao.py:896-905,1275,1286,1330`, `materializacao.py:2150-2154,2195-2202`)

As cinco pendências anteriores seguem registradas no ESMERIL, acrescidas do B1 retirado do escopo. A fatia 2 permanece saldo de apresentação. (`x_1_verif_dz15.md:1`, `x_3_laco_dz10.md`, seção 4)

## 5. Condição de pouso [nao verificado]

Certificar o recorte pelas duas portas reais, preservando as provas de autoria, Batida, K6, espera_163 e retratação. O aviso histórico deve explicitar a tentativa a que pertence, sem apresentar sua causa como diagnóstico vigente. (`app/chamados/tests/test_validar_diz_o_desfecho.py:574-698`, `CLAUDE.md:20-25,162-174`)

A dz15 integral continua bloqueada. A certificação independente do recorte está [nao verificado]. Se a entrega reduzida não puder ser certificada, encerrar sem pouso, pelo limite informado no enunciado. [nao verificado]

**Nenhuma dz16 para perseguir B1 pelo mesmo mecanismo.** (`x_3_laco_dz10.md:1,29`, `CLAUDE.md:175-180`)

---

Somente leitura. Nenhum arquivo alterado. Hash Git independente, banco, logs e execução de testes [nao verificado]. Houve duas janelas de leitura de 129 e 125 linhas, além de uma busca inicial excessivamente ampla. [nao verificado]

## 21/12 00:51 · sessao 2503e4cf1a61 · - · - · origem=Ronald (tmux)

- A catraca continua obrigatória até zero, com turno/marcos verde e contratos estruturais 20/20. O aval do motor é restrito aos 14 sítios, com DIFF 10/11/12 antes do pouso. `app/docs/CORTES.md:786–791,845,850–855`
- A entrada exige medir a classe pela função real, incluindo colaboradores, dias e minutos por competência. A estratificação requer falsos positivos e negativos zerados. `CLAUDE.md:233–238`, `app/docs/CORTES.md:752,759`
- A quarta pergunta exige verificar dependência de juiz ainda em unificação por outra obra. `app/docs/CORTES.md:863–865`
- O apetite escrito é obrigatório. Esgotado, cabe redução ao teto ou encerramento pela saída existente. `app/docs/CORTES.md:922`
- Cadastro e batida seguem à lista do DP, com validação na origem ou aviso simples. `app/docs/LEIS.md:124`, `CLAUDE.md:168–180`
- Sem sítio elegível, cabe propor encerramento sem pouso da intervenção atual, registrar destinos no RELATO e BACKLOG e manter explícita a dívida pendente. O PRONTO global continua por cumprir. `app/docs/CORTES.md:790,920,922`, `CLAUDE.md:238`
- O padrão AKITA aplicável é `padrao=juiz unico`. Os casos devem ser escritos pela regra antes do código. `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:146`, `CLAUDE.md:39–45,58–66`

Nenhum arquivo foi alterado.

## 21/12 00:51 · sessao 85ad77490432 · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: A | proximo: recorte+volta+verificador | onde: app/chamados/services/fio.py:306

## 1. Dependências de x_1

**Nenhuma.** Os contratos consumidos por i8 já existem na main ou são introduzidos pelo próprio x_2. `app/api/views.py:1006`, `app/chamados/services/fio.py:306`, `app/chamados/services/pergunta_no_app.py:45` (i8).

O grep das linhas acrescentadas por x_2 retornou zero ocorrências de `pendentes_a_cobrar`, `respostas_que_o_reabrir_retira`, `perguntas_da_disputa_no_fio`, `reabrir_tem_pendentes`, `corrigiveis_sob_a_trava`, `recobrar_questionario` e `respostas_que_o_reabrir_apaga`. Conferência dos consumidores em `app/api/views.py:1006` e `app/chamados/services/fio.py:342` (i8).

### Prova pelo grep na main 86c488ede

| Símbolos consumidos por x_2 | Existência na main |
|---|---|
| `aguarda_o_colaborador`, `pode_solicitar_correcao` | `app/chamados/services/fio.py:226`, `:255` |
| `rotulo_para_pessoa`, inclusive argumento de espera | `app/chamados/services/verbos.py:162` |
| Eleição, âncora, carga de perguntas | `app/chamados/services/fio.py:98`, `:161`, `:284`, `:298` |
| `perguntas_por_disputa`, inclusive inicialização vazia | `app/chamados/services/fio.py:322` |
| C6, cálculo frio, lote da tranca, identidade | `app/chamados/juizes.py:936`, `:1595`, `:1308`, `:1349` |
| Consulta e partição do app | `app/chamados/services/pergunta_no_app.py:45`, `:70`, `:106` |

Os argumentos `perguntas_carregadas` e `perguntas` da carga unificada e a anotação `no_universo` nascem no próprio x_2. `app/chamados/services/fio.py:161`, `:306`, `:355`, `app/chamados/services/pergunta_no_app.py:45` (i8).

### Conferência dos testes [nao verificado]

| Casos de i8 | Fundamento existente na main |
|---|---|
| R1–R9, paridade com o detalhe | `app/chamados/views.py:223`, `app/chamados/templatetags/chamados_tags.py:73`, `app/templates/chamados/detalhe_local.html:45` |
| R10 e T3, custo de vivas e mortas | `app/chamados/juizes.py:1308`, `:1595`, `app/chamados/models.py:4232` |
| T1, resposta após carga | `app/api/views.py:2540` |
| T1, pergunta nascida por reabertura | `app/chamados/services/acoes_disputa.py:241`, `:277` |
| T1, correção entre cargas | `app/chamados/models.py:2731`, `app/chamados/services/disputa_emissao.py:1801` |
| T2, reabertura da competência | `app/ponto/views.py:1546` |
| T5, leitores sem fotografia | `app/chamados/services/fio.py:298`, `app/chamados/services/pergunta_no_app.py:70` |

A fixture `dar_vinculo` também consta da main em `app/chamados/tests/_vinculo_do_dia.py:15`. O teste AST declara seu próprio ambiente em `app/folha/tests/test_os6_botao_do_dia_c6.py:318` (i8).

O possível ponto de cruzamento é o RED da reabertura administrativa. Ele aciona a porta de disputa fechada e verifica o nascimento da pergunta e sua apresentação pela API. A porta já existe na main. `app/api/tests/test_rotulo_da_espera_no_app.py:311` (i8), `app/chamados/services/acoes_disputa.py:241` (main).

## 2. Ajuste do construtor

**Dispensado.** A carga unificada e os leitores usados pela obra estão completos no delta próprio. `app/chamados/services/fio.py:306`, `app/chamados/services/pergunta_no_app.py:70` (i8).

## 3. Veredito

**A — seguir com recorte + volta + verificador.**

Preservar os seis RED registrados em `x_4_placar_i7.txt:2`, presentes em `app/api/tests/test_rotulo_da_espera_no_app.py:229`, `:252`, `:285`, `:311`, `:337`, `:396` (i8).

A reprodução do placar na main e na candidata i8 permanece [nao verificado]. A conclusão desta leitura é de independência de x_1.

## 21/12 00:50 · sessao cc38d0276c45 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: opus final c21 | onde: app/escala/services/leitor_celula.py:39

## 1. Equivalência da migração — confirmada

A autoridade extraída responde exatamente à conjunção anterior: demissão preenchida, dia estritamente posterior e situação efetivamente desligada. `app/escala/services/leitor_celula.py:39-46`; `app/colaboradores/services/desligamento.py:36-41`.

O carregador conserva os mesmos insumos, inclusive a exigência de batida atribuída ao próprio dia. `app/ponto/supra_juiz.py:222-252`.

Na lavra nominal, todo integrante de `desligados` necessariamente satisfaz `esta_desligado`. O ramo diário também exige essa condição antes de percorrer as batidas. Portanto, o filtro adicional de efetivação é redundante nesse universo. `app/escala/services/previsto_cego.py:148-168`.

Cadastro de controle, com demissão em 30/11 e dia consultado em 01/12:

| Situação | Predicado anterior | Predicado novo |
|---|---|---|
| Ativo | Falso | Falso |
| Afastado | Falso | Falso |
| Desligado | Verdadeiro | Verdadeiro |
| Desligado sem data | Falso | Falso |

Prova pela implementação de `esta_desligado` e pela seleção nominal. `app/colaboradores/services/desligamento.py:36-41`; `app/escala/services/previsto_cego.py:148-150`.

R3 materializa esses controles, acrescentando o desligado com ausência aprovada. `app/escala/tests/test_o143_batida_sem_vinculo.py:300-326`.

## 2. `_fora` — equivalência e custo

A antiga classe `DENTRO` armazenada para o ativo tinha `apos_demissao=False`, permitindo a execução das bordas. O código novo alcança diretamente as mesmas bordas, mantendo inclusive a hipótese de admissão posterior ao dia consultado. Nenhuma diferença de resposta para cadastro constante. `x_1_diff.patch`; `app/escala/services/leitor_celula.py:31-32,49-74`.

O custo adicional é de processamento Python. `esta_desligado` recebe um mapa de situação e retorna antes dos ramos que consultam o banco. A consulta de existência de batidas continua limitada a uma por leitura posterior efetivada. `app/colaboradores/services/desligamento.py:36-54`; `app/escala/services/leitor_celula.py:52-66`.

A fotografia cadastral passa a ser tomada na criação de `_fora`, enquanto a versão anterior lia a situação no primeiro dia posterior. Uma alteração em memória entre esses dois momentos poderia produzir diferença. Não encontrei produtor dessa alteração nos caminhos examinados. A fábrica relê o colaborador antes de criar seu juiz. `app/escala/services/leitor_celula.py:49-57,509-524`; `app/ponto/services/dia_pago.py:477-487`; `app/ponto/services/cartorio.py:1302,1487,1633`; `app/chamados/services/fabrica_da_celula.py:414-416`.

Existe atualização de situação em memória nas portas que releem o dono sob trava, mas sua incidência sobre a mesma instância durante uma leitura T4.2 permanece [nao verificado]. `app/chamados/services/trava_do_colaborador.py:146-159`.

## 3. Censo dos consumidores

| Consumidor | Resultado |
|---|---|
| Cartório | Lê `_fora` e reutiliza o juiz no carregador. `app/ponto/services/cartorio.py:1302,1336-1338` |
| Dia pago | Lê `fora_vinculo`. `app/ponto/services/dia_pago.py:477-481` |
| Fábrica | Lê `apos_demissao` e confirma batida própria. `app/chamados/services/fabrica_da_celula.py:416-422` |
| Comando supra_juiz | Lê o carregador. `app/ponto/management/commands/supra_juiz.py:155-157` |
| Emitir furo retroativo | Lê o carregador. `app/ponto/management/commands/emitir_furo_retroativo.py:79-80` |
| E6 | Consome o insumo cadastral e decide o dono. `app/ponto/management/commands/e6_oraculo.py:102-104,195-206` |
| Cadastro realidade | Ambos os carregadores delegam. A C14 revalida o fato retornado. `app/escala/services/cadastro_realidade.py:202,1358-1379` |

**F1 da c20 curado nos três sítios de produção previstos.** `app/escala/services/leitor_celula.py:57`; `app/ponto/supra_juiz.py:229`; `app/escala/services/previsto_cego.py:150,166`.

## 4. Certificação

| Prova | Resultado informado |
|---|---|
| RED | 3 FAIL em R1, pelas comparações duplicadas |
| M1 | R1 mordeu |
| M2 | R1 mordeu |
| M3 | R1 mordeu |
| M4 | R3 mordeu |
| M5 | R2 mordeu |

Os testes correspondem às decisões exigidas. `x_5_placar.txt:3-8`; `app/escala/tests/test_o143_batida_sem_vinculo.py:42-60,287-326`.

O controle registra 410 testes verdes. A volta registra 21.137 testes, zero vermelhos e Ruff zero. `x_5_placar.txt:2`; `x_6_volta.txt:1`. [nao verificado]

R5 sela a distinção entre passivo global e batida própria, inclusive o orçamento de uma consulta seguida de zero. R7 amplia a população e os dias, conservando consultas e idempotência. `app/escala/tests/test_o143_batida_sem_vinculo.py:419-449,1013-1047`.

- **LEI-AKITA:** a entrega declara `padrao=Single Source of Truth`, correspondente à extração e ao vocabulário vigente. `app/docs/GLOSSARIO.md:11`; `app/escala/services/leitor_celula.py:39-57`. Presença no corpo do commit [nao verificado].
- **Juízes novos:** zero no diff fornecido, que extrai a condição do T4.2 existente. `app/escala/services/leitor_celula.py:39-66`.
- **Dinheiro:** nenhuma alteração de valor identificada pela equivalência das classes consumidas pela grade da folha e pelo dia pago. O teste da exportada compara integralmente o acervo. `app/folha/export.py:329-338`; `app/ponto/services/dia_pago.py:477-487`; `app/escala/tests/test_o143_batida_sem_vinculo.py:780-799`. DIFF monetário em produção [nao verificado].

## Fila

**F1 — Predicado residual em instrumento legado.** O comando `fechar_vinculo_de_desligado` seleciona desligados efetivados, exige data preenchida e conta células com `data__gt=c.data_demissao`. Reproduz a condição cadastral em SQL para diagnóstico. Está fora do caminho decisório migrado. Destino: unificação dos instrumentos de diagnóstico. `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:35-51`.

**F2 — Regularizar a prova do recorte.** RED e M1–M5 têm um ERROR adicional de módulo inexistente. As asserções esperadas falham, mas M1 e M3 apresentam também falhas funcionais inesperadas para restaurações literais de predicados equivalentes. Conferir os patches efetivos e repetir o recorte sem o defeito do script. `x_5_placar.txt:1-8`. Execução de M6/M7 [nao verificado].

**Parecer:** a equivalência está demonstrada para os caminhos produtivos examinados. Nenhuma regressão material identificada na fatia. Certificação do corpo do commit pendente no opus final. `app/escala/services/leitor_celula.py:39-74`; `app/escala/services/previsto_cego.py:148-179`; `app/ponto/supra_juiz.py:222-252`; `CLAUDE.md:58-66`.

## 21/12 00:47 · sessao be4e10eadbb0 · O38 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: RED F6 → espera_163 → F6 com motivo persistido idêntico | onde: app/chamados/services/validacao.py:1330

A dz15 cura os 16 cenários novos, mas permanece uma variante do B1 em que a causa vigente muda sem alterar o texto persistido. `test_validar_diz_o_desfecho.py:624-698`, `validacao.py:1330`, `x_6_volta.txt:1`.

## 0. Contrato dos retornos

**Sem bloqueio.**

- Os retornos antecipados sem `motivos_no_ato` trazem erros vazios. Os retornos com irmãs nominais passam pela construção da foto. `validacao.py:762-830,887-905,916-1004`.
- A foto e a separação dos erros usam o mesmo `dono_do_erro`. A principal também entra explicitamente em `donos`, cobrindo o erro nominal sintetizado por `erros_da_pergunta`. `validacao.py:125-163,900-905`.
- O contrato anterior da casca poderia produzir `KeyError` se entregasse uma irmã nominal sem a foto. Nenhum produtor desse retorno foi encontrado nas portas reais examinadas. `validacao.py:1254-1257,1270-1286`.

| Porta | Consumo |
|---|---|
| Inline e lote | Recolhem a foto e fazem a releitura. `views_cobrar.py:230-240`, `validacao.py:1444-1462` |
| Detalhe e fio | Recebem a mensagem formatada pela ação. `views.py:534`, `fio.py:891`, `acoes_disputa.py:34-38` |
| Copiloto e chat | Consomem o resultado agregado. `_copiloto.html:249-261`, `views_ia.py:181-209` |

## 1. Trava e posição da foto

**Sem bloqueio demonstrado.**

As duas portas agregadoras mantêm a trava do colaborador durante a chamada inteira de `acao_validar_pergunta`, incluindo a foto. `views_cobrar.py:219-230`, `validacao.py:1427-1444`.

A foto sucede a devolução da validação, o laço da disputa e sua cauda de fechamento. Os escritores síncronos de recusa do materializador executam antes dela. `validacao.py:875-905`, `materializacao.py:1565-1566,1935-1937,2292,2521-2533`.

Após a foto, a validação relê carimbos, registra auditoria e compõe o retorno. `validacao.py:908-1004`, `core/auditoria.py:8-22`.

Existem callbacks posteriores ao commit, mas um escritor de motivo alcançado por eles que produza recibo incorreto está [nao verificado]. `chamados/signals.py:252-265,398-403`.

## 2. B1 residual — igualdade textual sem identidade da tentativa

**BLOQUEIA 1.**

A comparação da linha 1330 identifica mudanças no conteúdo da coluna. Uma nova recusa pelo mesmo texto é indistinguível da ausência de alteração. O próprio escritor canônico omite a gravação quando o motivo coincide. `validacao.py:1330`, `materializacao.py:1931-1937`.

### Contraexemplo pelas portas de produção

Considere C, irmã anteriormente validada, sem materialização, integrante das 163, cuja hora declarada diverge do marco. É o estado exercitado pelo RED novo. `test_validar_diz_o_desfecho.py:636-648`.

1. **Competência aprovada, sem entrega K6.** Uma tentativa anterior de materializar C devolve F6 e grava o motivo M de competência aprovada. F6 precede a espera das 163. `materializacao.py:1042-1047,1682-1698,1736-1738,2292`, `registro_batida.py:206-210`.
2. O DP reabre a competência pela porta real. O escritor altera os campos de aprovação do mensal. `ponto/views.py:1457-1480`, `ponto/services/fechamento.py:1681-1687`.
3. O administrador valida A. C agora cai na espera das 163, conserva M e fornece o erro de espera. A foto guarda M. `materializacao.py:2195-2202`, `validacao.py:889-905`.
4. Entre os itens, o DP aprova novamente o mensal elegível. Outro administrador valida B pelo detalhe. O laço tenta C novamente e devolve F6, com o mesmo texto M, pois competência, instante e situação de aprovação coincidem. `_carimbar_recusa` considera o motivo idêntico. `ponto/views.py:1530-1538`, `ponto/janelas.py:101-105`, `views.py:534`, `materializacao.py:1931-1937,2503-2524`.
5. Na releitura do clique original, C continua sem materialização. Como `perg.recusa_motivo == motivo_no_ato`, o recibo apresenta a espera das 163, embora a tentativa posterior tenha sido recusada por F6. `juizes.py:1698-1702`, `validacao.py:1317-1333`.

A janela entre itens existe nas duas portas. O RED anterior já emprega o mecanismo de outro administrador validar B antes da releitura final. `views_cobrar.py:230-240`, `validacao.py:1444-1462`, `test_validar_diz_o_desfecho.py:588-613`.

**O contraexemplo é demonstrável pelo código dos escritores reais.** A ocorrência efetiva em produção e sua execução como teste estão [nao verificado]. [nao verificado]

O RED anterior de `COMPETENCIA_APROVADA` permanece correto porque nele o motivo muda de conteúdo. `test_validar_diz_o_desfecho.py:597-622`, `validacao.py:1330`, `x_6_volta.txt:1`.

## 3. REDs novos e mutantes

| Verificação | Parecer |
|---|---|
| Duas portas, dois vetos, quatro motivos | 16 combinações. `test_validar_diz_o_desfecho.py:628-632` |
| K6 | Exportação criada e guarda real exercitada. `test_validar_diz_o_desfecho.py:650-667`, `materializacao.py:2150-2154` |
| Espera das 163 | Pertencimento injetado, derivação e veto reais. `test_validar_diz_o_desfecho.py:650-667`, `materializacao.py:819-827,2198-2202` |
| Preservação do registro e espelho | Asserções explícitas de validação, materialização, motivo e batidas. `test_validar_diz_o_desfecho.py:669-674` |

Os motivos anteriores são injetados diretamente. Representam as categorias de dados pretendidas, embora as duas sentinelas curtas de paridade e data sejam simplificações dos textos dos produtores. `test_validar_diz_o_desfecho.py:628,640`, `materializacao.py:1627-1632,2172-2178`.

A linha **676** verifica o PK da irmã. A causa nominal é exigida na linha **680**. O placar comprova 16 falhas na dz12, mas o traceback individual está [nao verificado]. `test_validar_diz_o_desfecho.py:675-680`, `x_5_placar.txt:2`.

O mutante `o38_causa_veto_sem_carimbo` deve morrer na linha 680, pois restaura precisamente a seleção do motivo anterior. Sua morte individual executada está [nao verificado]. `e4c_f5_voltaD_mutantes.py:59-61`.

O novo `else` abrange exclusivamente `espera_163`. O laço contém exatamente os dois vetos esperados. `test_validar_diz_o_desfecho.py:630,684-687`.

## 4. Exposição de texto

**FILA nova 1 — ampliação do texto bruto.**

Para K6 e espera com motivo anterior contendo identificação do administrador, a cura elimina essa identificação do aviso. Se o motivo persistido mudar posteriormente, ele continua sujeito ao comportamento anterior do catálogo. `validacao.py:1133-1134,1330`, `test_validar_diz_o_desfecho.py:689-694`, `catalogo/recusa.py:96-107`.

Há, porém, uma ampliação do conteúdo apresentado quando se escolhe o erro bruto. O escritor limita `recusa_motivo` a 240 caracteres, enquanto o agregador novo pode devolver o erro integral. `materializacao.py:1908`, `validacao.py:1330`.

Contraexemplo concreto de entrada aceita pela produção. Uma resposta `data_hora` com prefixo válido no formato, data impossível e texto adicional maior que 240 caracteres passa pelo crivo da resposta. O parser recusa e inclui a resposta integral no erro. O catálogo preserva esse texto desconhecido, agora alcançando também o recibo agregado e o chat. `views.py:1296-1315`, `disputa_emissao.py:1623-1625`, `materializacao.py:1784-1798`, `catalogo/recusa.py:107`, `views_ia.py:206-209`.

Ampliação de público autorizado ou exposição efetiva de identificação pessoal em produção [nao verificado].

## 5. Classes de regressão

| Classe | Parecer |
|---|---|
| Segundo juiz de materialização | Nenhum acrescentado pelo delta. A comparação textual defeituosa está no B1 acima. `validacao.py:1317-1333` |
| Campo com dois significados | A tupla nominal fica no acumulador interno. O retorno público `irmas` continua sendo lista de erros. `validacao.py:948-1004,1270-1286,1326-1333` |
| Relógio fora da borda | Nenhuma nova leitura de relógio na foto. `validacao.py:896-905` |
| Competência exportada | O delta acrescenta leitura da pergunta. O veto K6 permanece no escritor, antes da materialização. `validacao.py:904`, `materializacao.py:2150-2154` |
| Consulta adicional | **FILA nova 2.** Uma consulta agrupada por tentativa com erros, dentro do laço de itens. `validacao.py:896-905,1407-1448` |

Um lote com dez tentativas que produzam erros pode acrescentar dez consultas, independentemente de quantas irmãs cada tentativa alcance. O custo medido está [nao verificado]. `validacao.py:896-905,1407-1448`.

## 6. Dz15 — foto, dublês e M1

- **A.** A hipótese de `get` por dono corresponde à dz14. Na cópia dz15 há `dict.fromkeys(donos)` seguido de uma consulta `filter().values_list()`. O dono ausente conserva a chave com `None`, evitando o `DoesNotExist` daquela implementação. `validacao.py:900-905`, `x_9_volta_dz14.txt:1-4`.
- **B.** O `None` permite recolher a irmã nominal. Para um dono inexistente na releitura final, não há pergunta iterada que possa fabricar uma causa. `validacao.py:1275,1317-1333`.
- **C.** Os dublês reproduzem adequadamente essa operação específica. Aceitam `pk__in` com conjunto e devolvem pares. A ordem é irrelevante para `dict.update`. A semântica geral do ORM, inclusive combinações inválidas de `flat`, permanece além da cobertura desses dublês. `test_cef_c1_sem_banco.py:80-96`, `test_saida_noturna_c45_sem_banco.py:32-55,88-92`, `test_resolver_f1a.py:33-56`, `test_resolver_passa_na_frente.py:77`.
- **D.** Nenhum ramo exclusivo de teste foi acrescentado à produção para essa consulta. `validacao.py:896-905`. [nao verificado]
- **E.** M1 morreu efetivamente. O teste 01 exige a chave `999999: None`, ausente quando se substitui `dict.fromkeys(donos)` por `{}`. `test_validar_diz_o_seu.py:61`, `x_5_placar.txt:3`. [nao verificado]

O número máximo real de donos por tentativa está [nao verificado]. O seletor pode alcançar todas as irmãs validadas e ainda não materializadas da disputa. `materializacao.py:2405-2413`.

## 7. Placar e decisão

| Prova fornecida | Resultado |
|---|---|
| Controle | 550 verdes. `x_5_placar.txt:1` |
| RED dz12 | 16 falhas e 1 erro. `x_5_placar.txt:2` |
| M1 | 1 falha. `x_5_placar.txt:3` |
| Volta dz15 | 21.020 testes, zero vermelhos, Ruff zero. `x_6_volta.txt:1` | [nao verificado]

Fila total de cinco, considerando as duas ressalvas novas e as três herdadas do laudo dz12 — procedência da batida substituída, envelope vazio do Copiloto e fatia 2. `validacao.py:1351-1357`, `views_cobrar.py:301-303`, `app/docs/BACKLOG.md:1499`.

**O pouso permanece bloqueado pelo B1 na sequência F6 → espera_163 → F6.** O próximo RED deve comprovar a causa vigente nas duas portas quando a tentativa posterior conserva exatamente o motivo persistido anterior. `validacao.py:1330`. [nao verificado]

Hash confirmado independentemente, execução independente dos testes e dados efetivos de produção [nao verificado]. [nao verificado]

## 21/12 00:44 · sessao 90233d988e80 · ORDEM-VIVA-1912-1012 · leitura · origem=Code

RESUMO: diverge | proximo: corrigir as duas travas mortas comprovadas e conferir os produtores da jp4 | onde: app/docs/RELATO.md:1536,2150,643

## 1. Conferência de disponibilidade — 21/12 00:42

- Último HEAD registrado: `f5b2f93bd`, em 20/12, com colheitas até 21:34. `app/docs/HANDOFF-SESSAO.md:5`.
- `bin/trava_teste.sh --quem`, às 00:41:23, retornou `volta-sozinha:1659797`, da BO-ROTULO-FILA-DO-VERIF-RF2, desde 00:04:06. O PID não apareceu no `ps` da cópia às 00:42:48. Ocupação efetiva da VM [nao verificado]. Leitor: `bin/trava_teste.sh:28`.
- A cópia não contém `logs/` nem metadados Git. Existência atual dos arquivos `.rc`, processos de produção, jobs das pistas e vagas de construtor [nao verificado].

A precedência vigente dá a primeira vaga andável à cadeia SELOS-LENTOS → ESMERIL e à PISTA-PESO. A referência atual é `app/docs/CORTES.md:838`.

## 2. Conferência por obra

### PUBLICADOR-NUMA-PASSADA — TRAVA MORTA [nao verificado]

**Prova.** A `inteira_cj2/r.rc` saiu às 10:42 de 20/12 com rc=9, cancelada antes de rodar e superada pela cj4. A cj4 virou cj5 às 14:36. O pouso_in1 também foi superado às 19:29 pela in2. `app/docs/RELATO.md:1534-1539,1713-1714,797`.

**Espera verdadeira.** O pouso da SEM-TRANSBORDO-VM da PISTA-PESO. A st2 `48e1643e6`, sobre `2327d979d`, caiu por infraestrutura às 02:49, rc=71, e seus verificadores e inteira ficaram sem abrir. A cura prévia segue pelo pouso_in2, cuja inteira verde foi colhida às 20:35. A situação posterior da host_in2 [nao verificado]. `app/docs/RELATO.md:1115,1200-1202,814,920,2073`.

**PROXIMO pronto:**

> - 21/12 00:42: p6 espera SEM-TRANSBORDO-VM no ar; cj2 superada, ultimo comboio registrado in2 -- travada por: pouso da PISTA-PESO [nao verificado]

**Passo andável.** A p6 deve recompor a p2 `b47b63aad` sobre a main após o pouso da PISTA-PESO e repetir volta, verificador e inteira. Reusar a cadeia p5 como molde, com `bin/suite.sh --volta`. Existência do lançador específico [nao verificado]. A PISTA-PESO tem precedência para a própria retomada. `app/docs/RELATO.md:107,920-922,2073`, `bin/suite.sh:27`, `app/docs/CORTES.md:838`.

**RELATO pronto:**

> - 21/12 00:42 PUBLICADOR-NUMA-PASSADA: TRAVA MORTA, inteira_cj2 rc=9 (20/12 10:42); espera o pouso da PISTA-PESO, cuja cura depende do comboio in2; p6 depois desse pouso. [nao verificado]

### CUSTO-DE-COORDENACAO-TURNOS-1012-0235 — ESPERA VIVA

**Prova.** O instrumento pousou em `77853afbf` em 17/12 às 12:30. Em 18/12 às 17:06 havia zero ocorrências de processo de fundo vivo na trilha e nos 885 agentes examinados. O corte exige o primeiro efeito real. `app/docs/RELATO.md:11757,13538`, `app/docs/CORTES.md:803`.

O produtor do evento permanece previsto em `medir_b1`, que devolve `disparo=False` quando encontra um filho vivo e registra o motivo no estado do agente. `bin/disjuntor.py:690-720`. Ocorrências posteriores a 18/12 17:06 [nao verificado].

**Passo andável.** Conferir a trilha do disjuntor e o estado dos agentes. Encontrado o efeito, registrar arquivo e hora e encerrar. A espera atual é válida. Nenhuma etapa de construção decorre desse corte. `app/docs/BACKLOG.md:2989`, `app/docs/CORTES.md:803`.

**RELATO pronto:**

> - 21/12 00:42 CUSTO-DE-COORDENACAO-TURNOS-1012-0235: ESPERA VIVA pelo primeiro efeito real do item 2; ultimo censo 18/12 17:06, 0 em 885 agentes; efeito posterior [nao verificado].

### VAO-DA-JORNADA-JUIZ — ESPERA VIVA

**Prova.** Existe PROXIMO no anexo x_4, que registra a obra estacionada até 20/20. O RELATO também registra a criação do arquivo às 22:50. O último placar disponível continua 19/20. `x_4_proximo_VAO-DA-JORNADA-JUIZ.md:1-5`, `app/docs/RELATO.md:10144`, `app/docs/HANDOFF-SESSAO.md:34`.

O antigo impedimento pelo pouso da DIA caiu em 05/12 às 18:24, mas o corte TRES-NUM estabeleceu a vez da ESMERIL-V2 após 20/20. `app/docs/RELATO.md:2035`, `app/docs/PROMPTS.md:3545`, `app/docs/BACKLOG.md:2416`.

**Passo andável.** Construtor Codex após 20/20, reutilizando o DOSSIE colhido às 22:28, com um sítio e zero perguntas de lei. Base histórica `aa0fc4cf2`; base de execução será a main disponível na ocasião. O `!` do motor acompanha o sítio :2691. `app/docs/RELATO.md:9576,9580,5296`. Lançador específico [nao verificado].

**RELATO pronto:**

> - 21/12 00:42 VAO-DA-JORNADA-JUIZ: ESPERA VIVA, PROXIMO existente; fatia da ESMERIL-V2 sem vez antes do 20/20, ultimo placar 19/20; DOSSIE pronto.

### PIRAMIDE-DOS-JUIZES — ESPERA VIVA documental

**Prova.** A jp4 `a032ea33c`, sobre `72b4c4691`, foi despachada em 20/12 às 16:49 para volta na pista e três verificadores Codex. `app/docs/RELATO.md:643`, `x_5_proximo_PIRAMIDE-DOS-JUIZES.md:1`.

RCs, jobs e produtores atuais dos três verificadores [nao verificado]. A existência do despacho permite reconhecer a espera registrada, mas seu veredito operacional atual permanece [nao verificado].

**Passo andável condicionado à colheita.**

- Se os três verificadores estiverem verdes, bateria de host, inteira, opus final com APROVA-DIFF e pouso próprio. [nao verificado]
- Se a volta tiver sido interrompida e os produtores desapareceram, retomar a cadeia jp4 sobre a árvore `a032ea33c`, conferindo a recomposição necessária.

Fonte: `x_5_proximo_PIRAMIDE-DOS-JUIZES.md:1`, `app/docs/RELATO.md:643`. Os lançadores específicos [nao verificado]. Cabe na vaga compatível após a precedência de `app/docs/CORTES.md:838`.

A P1 foi respondida pela opção B em 19/12 às 19:45. P1 e P2 estão fechadas. `app/docs/RELATO.md:54`, `app/docs/BACKLOG.md:2406`. L-117 manda a fila seguir, `app/docs/LEIS.md:140`.

**RELATO pronto:**

> - 21/12 00:42 PIRAMIDE-DOS-JUIZES: ultimo despacho jp4 a032ea33c, 20/12 16:49; produtores e rcs atuais [nao verificado]; conferir volta e tres verificadores para retomar a P3; P1 respondida.

### CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA — TRAVA MORTA

**Prova.** O opus final da tf1 `568e1ba29` terminou às 18:19 com REPROVADO DESENHO. A tf2 `291417fb5`, árvore `6768d4ee`, foi entregue às 18:49 e também reprovada por desenho às 18:57. `app/docs/RELATO.md:2031,2144,2150`.

**Espera verdadeira.** Resposta à lei da tf2, às 18:56, sobre a validade temporal do pouso para `cabecas()`, incluindo obras reabertas. `app/docs/RELATO.md:597`.

**PROXIMO pronto:**

> - 21/12 00:42: tf1 superada pela tf2 291417fb5, opus final REPROVADO DESENHO -- travada por: lei: CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA tf2 (RELATO.md:597)

**Passo andável.** Após a resposta, retomar a mesma cópia em `291417fb5`, com construtor opus para a parte pétrea, RED, mutantes e novo opus final. `app/docs/RELATO.md:2033,2144,2150`. A obra já tem destino no runner da ESMERIL, registrado em `app/docs/BACKLOG.md:2645,2997`. Sua admissão depende da vez da obra dona.

**RELATO pronto:**

> - 21/12 00:42 CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA: TRAVA MORTA, opus tf1 encerrado 18:19 e tf2 REPROVADO DESENHO 18:57; espera a lei tf2 do RELATO:597.

## 3. B3-SOLTA-INSTAVEL

**FEITA**, comprovada documentalmente. A bateria da volta_cl1 fechou em 19/12 às 23:39, com 142 selos verdes e o selo B3 dentro do teto. A volta saiu rc=0 em 20/12 às 01:17. O efeito foi registrado às 01:28. `app/docs/RELATO.md:1116,1124`.

O ESTADO já começa por `**FECHADA** 20/12 01:28`, conforme o vocabulário do hook. `app/docs/BACKLOG.md:1198`, `bin/hook_stop_fila1.py:66,175-177`.

**Texto exato para BACKLOG.md:9**, retirando exclusivamente B3-SOLTA-INSTAVEL:

```html
<!-- RAIAS ORDEM-VIVA-1912-1012: INSTRUMENTO=SELOS-LENTOS-CENSO-300,ESMERIL-DA-FABRICA,PISTA-PESO,PUBLICADOR-NUMA-PASSADA,CUSTO-DE-COORDENACAO-TURNOS-1012-0235,PIRAMIDE-DOS-JUIZES,LIMPEZA-3-ORIGEM-1212-2010,REGISTRO-LIMPO;PRODUTO=DIA-DA-BATIDA-JUIZ-UNICO,COMPETENCIA-PAGA-UM-JUIZ,VAO-DA-JORNADA-JUIZ,EC141-JORNADA-42H-1012-1110;PAREI=ESMERIL-V2,O243 --> [nao verificado]
```

## 4. TRAVA-VENCIDA-0512-1306

A dona está em `app/docs/BACKLOG.md:2468`. O aval literal está em `app/docs/PROMPTS.md:3537`. As fatias existentes estão em:

- `app/docs/BACKLOG.md:1529-1530` — TRAVA-VENCIDA-JUIZ-CEGO-UI-RESCISAO e TRAVA-VENCIDA-FONTE.
- `app/docs/BACKLOG.md:1540` — E4B-PROXIMO-ARMADA-VELHA.
- `app/docs/BACKLOG.md:2963` — VIGIA-OCIOSA-LE-SO-A-1A-LINHA.

**Texto pronto para anexar à prova da família:**

> 21/12 00:42 — Casos ORDEM-VIVA-TRAVA-MORTA-2112-0045: PUBLICADOR retido por rc=9 de comboio superado (RELATO:1536,797); a propria CUSTO-OBRA-PRONTA-ACORDA conserva opus final tf1 em voo depois das reprovacoes tf1 e tf2 (RELATO:2031,2150). B3 FECHADA com efeito medido continua em RAIAS (BACKLOG:9,1198). Controles: CUSTO-TURNOS espera evento real (RELATO:13538); VAO espera 20/20 (HANDOFF-SESSAO:34); PIRAMIDE jp4 tem despacho registrado, produtores atuais [nao verificado] (RELATO:643). Anexar às fatias existentes da TRAVA-VENCIDA, destino runner da ESMERIL. [nao verificado]

## 5. Divergências do aval

| Premissa | Conferência |
|---|---|
| B3 feita e ainda na ORDEM VIVA | Confere. `BACKLOG.md:9,1198` |
| PUBLICADOR espera comboio desfeito | Confere. A sequência chegou à in2. `RELATO.md:1536,1714,797` | [nao verificado]
| CUSTO-TURNOS espera evento | Confere. `RELATO.md:13538` |
| VAO sem PROXIMO | Diverge. `x_4_proximo_VAO-DA-JORNADA-JUIZ.md:1-5`, `RELATO.md:10144` |
| PIRAMIDE com lei P1 aberta | Diverge. Respondida em 19/12 19:45. `RELATO.md:54` |
| Três verificadores jp4 ainda vivos | [nao verificado]. Último despacho em `RELATO.md:643`. |
| EC141 espera sua lei e COMPETENCIA | Lei registrada em `RELATO.md:431`, INTERVALO encerrada em `CORTES.md:920`. Exclusividade dessas duas esperas [nao verificado]. |
| Opus final da ACORDA em voo | Diverge. Tf2 reprovada às 18:57, com lei pendente. `RELATO.md:597,2150` |
| Vagas atualmente ociosas | [nao verificado]. |

**Conclusão:** duas travas mortas comprovadas, duas esperas válidas e uma espera com situação operacional pendente de verificação. Nenhum despacho imediato de construção ficou comprovado pelo material disponível. `RELATO.md:1536,2150,13538,643`, `HANDOFF-SESSAO.md:34`.

Conferência devolvida ao chat conforme o aval. Nenhum arquivo foi criado, editado ou apagado.

## 21/12 00:41 · sessao 885991105b9d · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: devolver ao chat a incompatibilidade entre K1, B4 e a reducao sem travas | onde: wt-m9/app/folha/services/competencia_paga.py:108

## 1. Partição

A redução é viável como direção de escopo, mas há dois impedimentos para despachar o construtor pelo texto literal de x_1.

- O cadastro de pagamento externo, indispensável à LU2-06, adquire Empresa.
- A complementação incremental da pauta corrente, mantida juntamente com B4, pode introduzir duplicação concorrente ao perder a serialização da m9.

`app/docs/CORTES.md:652`; `wt-m9/app/folha/services/competencia_paga.py:108,130`; `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105-203`

### Base comprovada

Na worktree indicada, `git rev-parse main HEAD` e `git merge-base main HEAD` retornaram:

```text
main       86c488ede858d030cc148b9647df3583a342b990
HEAD m9    f309e69d14c3995d5860419b4f8980311a88d729
merge-base e3b107e69bf13fb63ffcf5fb36df95c6291a3f70
```

O HEAD da m9 coincide com `app/docs/RELATO.md:812`.

Adoto `wt-m9/` como prefixo da worktree indicada. Os demais caminhos correspondem à cópia do vivo fornecida.

**Base do construtor deve ser main.** O diff `main...HEAD` delimita 67 arquivos da obra. A comparação direta `main HEAD` alcança 215 arquivos, incluindo alterações posteriores de outras obras. Há inclusive diferença na assinatura de `_carga_do_cadastro`, que no vivo exige `agora`. `app/escala/services/cadastro_realidade.py:186-203,573`; `wt-m9/app/escala/services/cadastro_realidade.py:587`.

### 1.1. Consumidores que ficam

A tabela indica os trechos aproveitáveis, preservando as fronteiras transacionais do vivo.

| Arquivo | Vivo | m9 | Fica |
|---|---:|---:|---|
| `app/chamados/services/cobranca_folha.py` | 39-70 | 39-70 | K10, cache e fonte do pagamento. |
| `app/ponto/services/he_pendente_lavrado.py` | 330-350 | 330-350 | Seleção das competências a lavrar. |
| `app/ponto/services/gestao_he.py` | 459-520 | 459-520 | Leitura de pagamento no resumo da HE. |
| `app/ponto/services/ponta_pequena.py` | 39-64 | 39-65 | Predicado K10 e motivo da recusa. |
| `app/folha/export.py` | 715-740 | 715-740 | K9 passa a compor K10 com holerite individual. |
| `app/ponto/management/commands/gerar_celulas.py` | 135-213 | 135-217 | Enumeração das competências fechadas, incluindo marca ativa, e fonte da lavra. |
| `app/escala/services/cadastro_realidade.py` | 501-640 | 501-661,1120-1121 | C11, conferência cadastral de leitura, janela paga e destino do beco. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py` | 72-99 | 72-105 | Substituição K6 → K10 sob as travas já existentes no vivo. |
| `app/folha/views.py` | 155-158 | 155-159 | Releitura de Empresa após aquisição preexistente, sem mudar sua ordem. |
| `app/templates/relatorios/index.html` | 127-131 | 128-132 | Texto e apresentação das competências pagas. |

Ficam também as adaptações instrumentais de leitura que sustentam K6/K10 em uma leitura coerente do acervo. `app/folha/models.py:203-225`; `wt-m9/app/folha/models.py:234-265`; `wt-m9/app/folha/export.py:699-701`; `wt-m9/app/folha/haiku_export.py:69`; `wt-m9/app/folha/services/vigia_txt.py:215,300`; `wt-m9/app/folha/management/commands/regerar_txt_dominio.py:75-76`; `wt-m9/app/chamados/services/tarefa_do_dia.py:619`.

O selo de motivo da lavra s1/s2 é separável da aquisição de Empresa. `wt-m9/app/ponto/portas/celula.py:140,175,714,924,1363`; `wt-m9/app/ponto/portas/regen_exportada.py:95-102`; `wt-m9/app/ponto/management/commands/aplicar_col900.py:144-150`; `wt-m9/app/colaboradores/management/commands/corrigir_escala_retroativa.py:62-64`.

### 1.2. Aquisições e mudanças de ordem que saem

| Parte | Vivo | m9 |
|---|---|---|
| Regeneração autônoma e composta | `app/ponto/portas/celula.py:248-279` | `wt-m9/app/ponto/portas/celula.py:251-293` |
| Edição | `app/ponto/portas/celula.py:698-721` | `wt-m9/app/ponto/portas/celula.py:711-738` |
| Reversão | `app/ponto/portas/celula.py:1335-1355` | `wt-m9/app/ponto/portas/celula.py:1360-1391` |
| Recusa de ponta pequena, ampliação da trava e exigência E → C | `app/ponto/portas/he.py:151-167,371-397` | `wt-m9/app/ponto/portas/he.py:369-410` |
| Segundo atomic do outbox, que sustenta a nova exigência acima | `app/chamados/reconciliador.py:1712-1722` | `wt-m9/app/chamados/reconciliador.py:1714-1734` |
| Antecipação das Empresas no fechamento em lote | `app/ponto/services/fechamento.py:770-791,1109-1136` | `wt-m9/app/ponto/services/fechamento.py:747-763,1135-1142` |
| Pauta, aquisição E → C e releitura sob trava | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:92-133` | `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104-132` |
| Reata do beco, aquisição e reconfirmação sob trava | `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-119` | `wt-m9/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:103-137` |
| Publicador | `app/holerite/management/commands/processar_lote_holerite.py:124-147` | `wt-m9/app/holerite/management/commands/processar_lote_holerite.py:138-147` |

Nas portas da célula, fica a pergunta a K9 nos pontos do vivo. Na HE, fica a troca do predicado por K10, preservada a trava original da guarda e o `LOCK TABLE` do TXT. `app/ponto/portas/celula.py:248-279,698-721,1335-1355`; `app/ponto/portas/he.py:371-397`.

O conjunto destinado à ORDEM-CADASTRO-CELULA inclui todas as entradas abaixo, mesmo quando sua correção ainda não foi construída na m9.

| Entrada | Prova no vivo |
|---|---|
| B1: salvar calendário | `app/escala/folgas.py:667-688` |
| Trocar calendário do vínculo | `app/colaboradores/services/vinculo.py:478-493` |
| Fechar e reabrir vigência | `app/colaboradores/services/vinculo.py:668-692,757-780` |
| Restaurar snapshot | `app/colaboradores/services/vinculo.py:1053-1071` |
| Propagar template | `app/escala/services/cadastro_tipo.py:334-388` |
| Declarar folga | `app/ponto/services/declarar_dia.py:179-211` |
| Desfazer ajuste ESCALA-AUTO | `app/escala/services/escala_auto_executor.py:118-153` |
| Suplemento futuro do executor de vínculo | `app/colaboradores/services/vinculo.py:244-277,355-366` |
| Signals de vigência e âncora | `app/escala/signals.py:19-134` |
| Trocar e permutar plantões | `app/ponto/portas/celula.py:872-907,1160-1237` |
| Aplicação de calendário em lote | `app/escala/views.py:625-655` |
| Correção retroativa de escala | `app/colaboradores/management/commands/corrigir_escala_retroativa.py:242-245` |
| Reparentar folgas, comando e signal | `app/escala/folgas.py:562-575`; `app/escala/signals.py:184-206`; `app/escala/management/commands/reparentar_folgas.py:22-34` |
| Cron `gerar_celulas` | `app/config/crons.py:467`; `app/ponto/management/commands/gerar_celulas.py:321-352` |
| Cron `lavrar_foto_folgas` | `app/config/crons.py:466`; `app/escala/management/commands/lavrar_foto_folgas.py:163-171`; `app/escala/folgas.py:171-177,231-234,308-314` |
| B2: transferência | `app/colaboradores/services/colaborador.py:84-91,152-161` |
| B3: publicador | `app/holerite/management/commands/processar_lote_holerite.py:124-147` |
| B5: abandono e filiação relida | `app/ponto/management/commands/marcar_abandono_provisorio.py:72-105` |
| Feriado do posto | `app/colaboradores/services/feriado_do_posto.py:364-372`; `app/colaboradores/services/vinculo.py:928-952` |
| Município do posto | `app/colaboradores/services/estrutura.py:66-79`; `app/colaboradores/services/vinculo.py:989-998` |
| Feriado por signal | `app/core/signals.py:28-43`; `app/ponto/services/cadastro_futuro.py:52-66` |

Os três últimos caminhos também estão registrados expressamente em `app/docs/RELATO.md:2,879`.

### 1.3. Dependências e regressões

**Primeiro impedimento — K1.** A marca externa depende do modelo, migração e escritores novos. As portas `marcar` e `desfazer` tomam Empresa. A carga histórica também toma Empresa antes da leitura. O contrato de K10 exige a própria trava para quem decide escrita pela resposta do juiz.

- `wt-m9/app/folha/models.py:77-105`
- `wt-m9/app/folha/migrations/0014_competenciapagaforadosistema.py:59-97`
- `wt-m9/app/folha/services/competencia_paga.py:37-46,101-144`
- `wt-m9/app/folha/management/commands/carregar_competencias_pagas.py:88,115`
- `wt-m9/app/folha/admin.py:48-56`

O vivo ainda carece da marca. Portanto, manter esses escritores requer esclarecer o alcance de «qualquer aquisição de Empresa» em x_1. Retirá-los impede cumprir a tela com trilha e desfazimento do corte LU2-06. `app/folha/admin.py:1-2`; `app/docs/CORTES.md:652`.

**Segundo impedimento — pauta corrente.** Há um contraexemplo de regressão independente de B1.

1. Existe uma cabeça corrente já escrita.
2. Duas execuções encontram o mesmo novo `col<ID>` e dia sem cobertura.
3. Ambas leem as mesmas filhas existentes.
4. Sem a serialização da m9, ambas podem criar a filha.

A m9 permite complemento em cabeça existente. O vivo encerra a rodada nessa condição. O escritor cria diretamente e o modelo carece de unicidade dessa identidade. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`; `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-145`; `app/pautas/services.py:203-212`; `app/pautas/models.py:111-132`.

Assim, a premissa de x_1 de conservar a corrida do vivo ainda falha para a complementação incremental. Incidência em produção [nao verificado].

Há dependência adicional entre o outbox e a exigência de Empresa na recusa da HE. Retirar o primeiro e conservar a segunda pode provocar `EntregaNaoTravada`. Ambos precisam sair em conjunto, conservando o caminho do vivo. `wt-m9/app/chamados/reconciliador.py:1724-1734`; `wt-m9/app/ponto/portas/he.py:374-399`.

**Compila e passa isoladamente?** [nao verificado]. A suíte verde de 21.021 testes refere-se à m9 completa. Há REDs que exigem precisamente as travas retiradas. `app/docs/RELATO.md:823,829`; `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:186-222,278-326,1075-1236`.

O sentinela E2 deve retornar à expectativa do vivo de um callback e teto de quatro consultas, pois o segundo callback da m9 representa a aquisição adicional retirada. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-340`; `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`.

## 2. B4

Mudança proposta em `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:151-178`:

- Remover `nomes_unicos`, a consulta `Count('pk')` e a união `cobertos[nome]`.
- Aceitar cobertura somente de item com identificador explícito `col<ID> - nome`.
- Ignorar a legada sem ID no cálculo da cobertura identificada. Remover também o fallback `chave = pessoa`, pois um texto legado pode coincidir com a chave de um ID.
- Preservar a cabeça e as filhas históricas. Encaminhar os itens sem titular demonstrável ao DP.

No teste `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:672-691`, substituir a expectativa de reconhecimento pelo nome. A nova filha identificada deve conter 25/10 e 26/10, a segunda rodada deve ser idempotente e a fotografia da filha legada deve permanecer igual. Acrescentar os casos de nome reutilizado, renomeação e homônimo descritos no B4 de x_3.

É alteração de código e teste. A consulta ao DP é leitura. A eventual criação posterior de filha identificada acontece pela porta já existente. A segurança concorrente desse complemento continua sendo o impedimento do item 1.3. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`.

## 3. Saldo F1

**É consumidor. Fica.**

O comando consulta os marcos antes de realizar o backfill. Sua documentação já explicita a publicação concorrente sem serialização. O atomic do recálculo existe na porta chamada pelo comando. `app/ponto/management/commands/materializar_turnos.py:3-5,24-48`; `wt-m9/app/ponto/management/commands/materializar_turnos.py:37-48`; `app/ponto/nucleo.py:40-70`.

O marco `paga` continua representando holerite publicado. Uma marca externa ativa sem TXT ou holerite passa pela guarda atual. `app/ponto/services/fechamento.py:1880-1907`; `wt-m9/app/ponto/services/fechamento.py:1897-1924`.

Cabe consultar K10 adicionalmente, preservando as recusas existentes. RED: marca externa ativa, sem TXT e sem holerite, recusa antes do backfill. Mutante: retirar a pergunta a K10. O comando permanece avulso sob ordem. `app/config/crons.py:1514`.

## 4. Portão LU2-06

### Telas e leitores

Para a competência 10/2026 das empresas 2, 3 e 4, o comportamento esperado após uma fatia reduzida válida seria:

| Tela ou caminho | Vivo | m9 e comportamento pretendido |
|---|---|---|
| Cadastro Django | `app/folha/admin.py:1-2` | Marcar/desfazer pela tela, com motivo e trilha. `wt-m9/app/folha/admin.py:12-56` |
| Central de chamados e card de HE dos relatórios | K6 em `app/ponto/services/gestao_he.py:459-524` | K10 e `todas_pagas`. `wt-m9/app/ponto/services/gestao_he.py:459-524`; `wt-m9/app/templates/relatorios/index.html:129` |
| Gestão de HE, tela/PDF | `app/ponto/views.py:780-795,898-973` | Seleção da janela anterior por K10. `wt-m9/app/ponto/services/he_pendente_lavrado.py:330-346` |
| Cadastro × Realidade, lista C11 | `app/escala/views.py:756`; `app/escala/services/cadastro_realidade.py:620-640` | Anterior paga excluída, corrente com tratamento explícito. `wt-m9/app/escala/services/cadastro_realidade.py:631-660,1121` |
| Cobrança em massa | K6 em `app/chamados/services/cobranca_folha.py:39-72` | K10 exclui candidatos pagos externamente. `wt-m9/app/chamados/services/cobranca_folha.py:39-72` |
| Calendário e edição da célula | K9 = K6 ou holerite individual. `app/folha/export.py:709-739` | K9 = K10 ou holerite individual. `wt-m9/app/folha/export.py:715-740` |
| Fechamento | Guarda de exportação K6. `app/ponto/services/fechamento.py:1880-1907` | Preserva essa distinção. `wt-m9/app/ponto/services/fechamento.py:1897-1924` |

A distinção fechamento/célula está decidida expressamente em `app/docs/RELATO.md:1692`.

**Há uma lacuna no destino da cobrança.** A prévia da cobrança em massa ainda publica os contadores de exportada e sem data, embora o leitor m9 passe a contar `paga_fora`. Excluir envio em massa não demonstra o destino dos chamados vivos. `app/chamados/views_cobrar.py:78-115`; `wt-m9/app/chamados/services/cobranca_folha.py:68-70`.

Além disso, os pontos atualmente correspondentes à família da espinha ainda chamam `competencia_do_dia_entregue`, que delega a K6, em ambas as árvores. `app/chamados/models.py:405-416`; `app/chamados/services/fio.py:1056-1058,1645-1655`; `app/chamados/services/vigia_fio.py:839-860`; mesmos sítios na wt-m9.

A chegada da espinha à condição histórica de pouso e a migração integral desses destinos estão [nao verificado]. [nao verificado]

### Medida na sombra

A referência histórica é **620 colaboradores e 1.134 chamados vivos**, obtida com três triplas marcadas mediante cadastro simulado em memória. A tabela da marca ainda não existia naquela sombra. `app/docs/RELATO-ARQUIVO.md:45711`.

O portão deve comparar antes/depois, por empresa, os colaboradores que mudam de estado, chamados que saem da cobrança e seus destinos, mais a integridade da competência 09. `app/docs/CORTES.md:652`.

Comandos auxiliares existentes, para execução futura no ambiente autorizado:

```bash
python manage.py tenant_command vigiar_txt_dominio --schema=juliani --empresa 2,3,4

python manage.py tenant_command pauta_folga_nao_definida_exportada --schema=juliani --mes 10 --ano 2026 --dry

python manage.py tenant_command lavrar_he_pendente --schema=juliani --empresas 2,3,4
```

Referências `app/folha/management/commands/vigiar_txt_dominio.py:46-74`; `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:41-45`; `app/ponto/management/commands/lavrar_he_pendente.py:21-42`.

Para o censo contratual, as funções existentes são K9/K10, `muda_a_folha`, `particionar_verbos`, `pendentes_na_central`, `competencias_a_lavrar` e `q1_vigente_x_gravado`. `wt-m9/app/folha/services/competencia_paga.py:23-69`; `wt-m9/app/folha/export.py:728-739`; `app/chamados/views_cobrar.py:78`; `app/ponto/services/gestao_he.py:459-524`; `app/folha/services/vigia_txt.py:207-271`.

Comando único existente que entregue a medida completa de 1.134/620, destinos e hash da 09 [nao verificado]. A tentativa `roda_m10` registrada falhou pela ausência da tabela K10 na sombra. `app/docs/RELATO.md:868`.

### Condições literais de pouso [nao verificado]

De `app/docs/CORTES.md:652`:

> COMPETENCIA-PAGA pousa so depois da espinha passar por chamados/models.py:364 e fio.py:815; tela do cadastro e medida na sombra (item 3) como lateral; JUSTIFICATIVA-PAGA reabre pelo censo como lateral

> Valor nasce como CADASTRO pela tela (competencia paga por empresa), com trilha e desfazivel pela mesma tela, nada por shell; antes de valer em prod, medida na sombra com o cadastro real (chamados que saem da cobranca com destino, colaboradores que mudam de estado; 09 intacta com hash); surpresa contra 1.134 e 620 = PAREI com a tabela. Nao entra na frente de BUG-PAR, F1 B2, F2 nem F4; BUG-PAR sem condicao nova.

Resultado efetivo antes/depois [nao verificado].

## 5. Textos de registro

Minutas retidas para o chat pela divergência identificada. O próprio x_1 determina a conferência antes do registro.

### (a) BACKLOG — ESTADO

Terceira célula da linha `app/docs/BACKLOG.md:2552`, com 272 caracteres contando os espaços exteriores, conforme `bin/backlog_estado.py:22,47-59`.

```text
LU2-06 comp10 emp2/3/4 PAGA (admin,trilha,desfazivel); pouso apos chamados/models.py:364/fio.py:815; sombra 1.134/620. COMPETENCIA-REDUZ-2112-0035: 1 fatia/1 verif; B4 lista DP, F1; travas -> ORDEM-CADASTRO-CELULA. Diverge: K1 e pauta; retida, chat; estourou: saida (3).
```

### (b) CORTES.md

Preservar **integralmente** a minuta (b) de x_2 para o V3, inclusive seu estado de divergência, e o texto RELATO correspondente. Após ela, inserir a seguinte linha, no formato das vizinhas de `app/docs/CORTES.md:922`.

```markdown
| **COMPETENCIA-REDUZ-2112-0035** | 2026-12-21 00:35 | conferencia diverge: K1 adquire Empresa; complemento da pauta sem trava cria corrida nova; registro retido, retorna ao chat | COMPETENCIA-PAGA-UM-JUIZ; ORDEM-CADASTRO-CELULA | aval Ronald: COMPETENCIA-REDUZ-2112-0035 -- corte Ronald; responde o PAREI do topo (00:26) pela conferencia_m10c (logs/COMPETENCIA-PAGA-UM-JUIZ/conferencia_m10c/r.md): teto do COMPETENCIA-M10-OPCAO-A-V3-2112-0025 estourou. Resposta: (a) REDUZIR. Ficam consumidores m1-m9 que so leem o juiz da competencia sem adquirir Empresa e B4 (retirar imputacao pelo nome atual; legadas sem titular na lista do DP pela consulta 3(d) do laudo). Todas as travas B1 (todas as entradas, inclusive gerar_celulas e lavrar_foto_folgas), B2, B3, B5 e os 3 caminhos passam inteiras para ORDEM-CADASTRO-CELULA (BACKLOG.md:2217), com provas conferencia_m10, m10b e m10c. Corrida igual ao vivo; nenhuma trava nova pousa. A ORDEM espera este pouso, a COMPETENCIA reduzida nao espera a ORDEM. MAPA-TRAVAS nao responde. Registro: valem (b) CORTES e RELATO de m10c como divergencia V3; ESTADO reescrito; 2/2 nao se aplica. Teto 1 fatia e 1 volta de verificador; estourou, encerra pela saida (3) da ENTRADA-COM-APETITE-V2-2012-1905. F1 classificado nessa volta (se trava, vai a ORDEM). LU2-06: comp10 emp2/3/4 PAGA fora, portao telas+sombra antes/depois e condicoes CORTE-LU2-06-PAGA; JUSTIFICATIVA-PAGA-O-PERIODO lateral. PROIBIDO: lei nova, aquisicao de Empresa nesta obra, tocar motor, gravado de exportada ou dado de escala e vinculo sem !. PRONTO: RED B4 e consumidores mantidos, caso origem conferido, lista DP, registro e travas na ORDEM com provas. Conferencia do Codex antes de registrar; divergencia volta ao chat. Segue a fila; PAREI so em lei ou ! |
```

A linha é a representação Markdown. O registro efetivo nasce no `CORTES.json` pelo gerador existente. `bin/gerar_cortes.py:1-10,23-24,99`.

### (c) ORDEM-CADASTRO-CELULA

Acrescentar à **segunda célula**, preservando o contrato existente. O teto de 300 car

[truncado em 20000 de 29790 caracteres]

## 21/12 00:38 · sessao 2be8563e3d7c · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: encerrar | proximo: registrar encerramento sem pouso da jan4–jan6 e encaminhar D7 à bateria v3 | onde: app/docs/CORTES.md:922

## 1. Teto confirmado e estourado

O contrato jan4 fixa **uma fatia, um sítio, uma volta construtora**. A referência correta nesta cópia é `app/docs/RELATO.md:852`.

O contrato vizinho da COMPETENCIA especifica expressamente «1 volta de verificador». A distinção confirma que a volta intermediária consome o apetite da jan4, inclusive quando termina vermelha. `app/docs/RELATO.md:869`, `CLAUDE.md:212-218`

Pelo histórico fornecido, foram consumidas três voltas de uma autorizada. A jan6 tem dois vermelhos comprovados pelo x_2. Os laudos completos da jan4 e jan5 estão [nao verificado].

**DECIDIDO PELA LEI ENTRADA-COM-APETITE-V2 (3)(5): encerrar sem pouso | contestável.** A decisão CONTINUAR do x_1 fica superada. `app/docs/CORTES.md:922`

## 2. Por que nenhuma redução cabe

A jan6 já contém a troca estrutural de D7, selecionando as batidas pelo dia atribuído à PK pelo juiz existente. `app/ponto/propositor.py:341-369`

Entretanto:

- O selo de escrita registrou 230 consultas para um teto de 224, conforme x_2. A economia das seis consultas pela antecipação proposta no desempate permanece [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,531-534`, `app/chamados/services/disputa_emissao.py:138-167`
- O lote introduziu a contagem `len(candidatos) > 1` que disparou o tripwire. Retirar o lote preservando D7 e satisfazendo o teto de consultas está [nao verificado]. `app/chamados/reconciliador.py:1957-1978`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381`

**Saldo apto a pousar dentro do teto: nenhum demonstrado.** A suíte verde e a ausência de regressões são condições obrigatórias do pouso. `CLAUDE.md:162-174` [nao verificado]

## 3. Destinos pela saída existente

| Item | Destino |
|---|---|
| D7 | V3-BATERIA-DE-CASOS-PELA-REGRA. Preservar os casos de pertencimento na virada, veto posicional, furo real e comportamento conservador. `app/docs/BACKLOG.md:1768`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:75-115` |
| Regressão de consultas | ESMERIL, como subsídio à fila existente DIA-FILA-CUSTO-DAS-CARGAS. A identidade da causa das seis consultas permanece [nao verificado]. `app/docs/BACKLOG.md:1935`, `CLAUDE.md:168-170` |
| Regressão do tripwire | ESMERIL, preservando o laudo e o selo existente. Manter o universo VIVOS da reconciliação e a exigência de allowlist decrescente. `app/chamados/reconciliador.py:1936-1963`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381` |

A ocorrência das duas regressões na main permanece [nao verificado].

## 4. MENOS-E-MAIS e ENTRADA-DE-OBRA

Os 181, 184 e 325 colaboradores com turnos abertos nas competências 10, 11 e 12, informados no x_3, medem exposição. O delta funcional, os minutos corrigidos e o dinheiro errado exportado estão [nao verificado]. A própria colheita do contrato registra a falta do delta. `app/docs/RELATO.md:852,871-878`

- **Lista ao DP:** somente casos individualizados de CADASTRO/BATIDA, quando apurados pela L-099. Quantidade elegível [nao verificado]. `app/docs/LEIS.md:124`
- **MENOS-E-MAIS:** eventual erro cadastral recebe validação na origem ou aviso simples. `CLAUDE.md:175-180`
- **ENTRADA-DE-OBRA:** a retomada depende da medida estratificada do impacto e da saída existente. `app/docs/CORTES.md:752,759,922`

## 5. Encerramento operacional

- Preservar as cópias jan4–jan6, recortes e laudos como história, sem pouso, pelo precedente da INTERVALO. `app/docs/BACKLOG.md:2935`
- Declarar superado o recorte e cancelar sua execução caso ainda esteja ativa. Estado atual [nao verificado]. `app/docs/PROMPTS.md:3906`
- Registrar o encerramento do contrato ativo da DIA no RELATO e no BACKLOG, com o teto consumido e os destinos acima. `app/docs/CORTES.md:922`

**O saldo estrutural permanece pendente.** O PRONTO global exige catraca zero e 20/20 contratos verdes, condição ainda aberta. `app/docs/CORTES.md:786-791`

Nenhum arquivo foi criado, editado ou apagado.

## 21/12 00:37 · sessao 05ac933ef688 · - · - · origem=Ronald (tmux)

**Diverge.** Há dois impedimentos específicos à redução literal.

1. O cadastro da marca, introduzido em k1 e ainda ausente do vivo, adquire Empresa em `wt-m9/app/folha/services/competencia_paga.py:108,130`. A carga também adquire em `wt-m9/app/folha/management/commands/carregar_competencias_pagas.py:88,115`. O corte exige cadastrar pela tela com trilha e desfazimento, e simultaneamente proíbe qualquer aquisição de Empresa. `app/docs/CORTES.md:652`
2. A complementação incremental da pauta corrente depende de serialização. Retirar E/C de `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:105-132`, mantendo `:145-203`, permite duas rodadas criarem a mesma nova filha. No vivo, encontrar cabeça existente encerra a rodada em `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:111-122`. O escritor cria diretamente e o modelo carece de unicidade para essa identidade. `app/pautas/services.py:203-212`, `app/pautas/models.py:111-132`

**Base da recomposição:** main `86c488ede858d030cc148b9647df3583a342b990`, m9 `f309e69d14c3995d5860419b4f8980311a88d729`, ancestral comum `e3b107e69bf13fb63ffcf5fb36df95c6291a3f70`. Prova pelos comandos `git rev-parse main HEAD`, `git merge-base main HEAD` na wt. Há 67 arquivos no diff da obra (`main...HEAD`), 215 na comparação direta e dez arquivos modificados também pela main pós-ancestral. A m9 contém a versão anterior de `_carga_do_cadastro` sem `agora`, enquanto a main exige o relógio. `app/escala/services/cadastro_realidade.py:186-203,573`; `wt-m9/app/escala/services/cadastro_realidade.py:587`.

### Inventário complementar

- Leitores sem aquisição: cobrança `chamados/services/cobranca_folha.py:39-70`; HE `ponto/services/he_pendente_lavrado.py:330-350`, `ponto/services/gestao_he.py:459-520`; ponta `ponto/services/ponta_pequena.py:39-65`; enumeração K9 `ponto/management/commands/gerar_celulas.py:135-217`; K9 `folha/export.py:715-740` (faixas m9, correspondências do vivo enviadas).
- Vigência K6 em uma leitura fica com `wt-m9/app/folha/models.py:234-265`, `export.py:699-701`, `haiku_export.py:69`, `services/vigia_txt.py:215,300`, `management/commands/regerar_txt_dominio.py:75-76`, `app/chamados/services/tarefa_do_dia.py:619`.
- Selo de motivo da lavra s1/s2 fica em `wt-m9/app/ponto/portas/celula.py:140,175,714,924,1363`, `ponto/portas/regen_exportada.py:95-102`, `ponto/management/commands/aplicar_col900.py:144-150`, `colaboradores/management/commands/corrigir_escala_retroativa.py:62-64`.
- O lote de fechamento antecipa E na m9 `app/ponto/services/fechamento.py:747-763`, contra vivo `:770-791`. Deve preservar a ordem viva. Releitura simples sobre aquisição preexistente pode ficar em `folha/views.py:155-159` da m9, vivo `:155-158`.
- A rejeição da ponta pequena exige E antes de C na m9 `ponto/portas/he.py:369-410`, extrapolando a trava preexistente restrita à guarda do vivo `:151-167,371-397`. Preservar o caminho vivo e substituir o predicado pelo K10. O segundo atomic do outbox m9 deve sair com essa exigência. `wt-m9/app/chamados/reconciliador.py:1714-1734`
- O abandono pode ler K10 dentro das travas já existentes. `app/ponto/management/commands/marcar_abandono_provisorio.py:24,72-99`, `wt-m9/app/ponto/management/commands/marcar_abandono_provisorio.py:24-25,72-105`.
- Ficam as partes exclusivamente de leitura da conferência de cadastro, empresa esperada e atividade, inclusive lista administrativa, mantendo a assinatura `agora` da main. `app/escala/services/cadastro_realidade.py:501-640`, `wt-m9/app/escala/services/cadastro_realidade.py:501-661`. A reata com aquisição E→C sai. `wt-m9/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:103-137`.

### RED

- Preservar REDs funcionais T1, T2, T3, T5, T6, T7, T8 funcional e T6h. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:98,119,129,149,172,252,506,538,946,964,982`.
- Encaminhar os REDs específicos de concorrência e ordem T4, T9, T6b–g, T8a/b/d com suas exigências de trava. Mesmo arquivo `:186-222,278-326,722-940,1075-1236`. Separar os asserts funcionais de T9a/b/c e T10 `:384-441`.
- B4 deve aceitar somente a chave demonstrável `col<ID> - nome`. Eliminar também o fallback `chave=pessoa`, que permite que um texto legado coincida com a chave estável. A legada fica intacta e vai ao DP. Sob complemento autorizado, o RED de `:672-691` exige os dois dias 25/10 e 26/10 na nova filha identificada, segunda execução idempotente e fotografia da legada intacta. Matar mutantes que restauram a identificação por nome corrente, removem ID ou repetem dias identificados. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:151-178`.
- E2 deve voltar a exigir exatamente um callback e teto de quatro consultas conforme o vivo. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-340`. Os dois callbacks da m9 incorporam a aquisição removida. `wt-m9/app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-342`.
- K10 depende da migração `wt-m9/app/folha/migrations/0014_competenciapagaforadosistema.py:8-55,59-97`, modelo `app/folha/models.py:77-105` e escritores certificados por `app/folha/tests/test_competencia_ja_paga.py:111-154,234-313,425-458,496-579` na m9.

A suíte isolada e a compilação da partição permanecem [nao verificado]. O verde registrado da m9 abrange a árvore completa, com as travas. `app/docs/RELATO.md:823,829`

Nenhum arquivo foi alterado. Houve sobreposição de cinco linhas em duas janelas de leitura de `test_competencia_paga_lote2.py:168-172`.

## 21/12 00:37 · sessao 070ff4efb8a3 · - · - · origem=Ronald (tmux)

- F1 fica como consumidor. A guarda de `materializar_turnos` consulta pagamento antes do backfill. A publicação concorrente já está expressamente fora da serialização. O RED deve exigir recusa diante da marca externa ativa sem TXT ou holerite. `app/ponto/management/commands/materializar_turnos.py:3-5,24-48`; `wt-m9/app/ponto/services/fechamento.py:1897-1924`.

- LU2-06 mantém como portão as condições de `CORTES.md:652`, inclusive cadastro pela tela, trilha, reversibilidade, medida real em sombra, destinos dos chamados, hash intacto da 09 e PAREI perante surpresa contra 1.134/620. Esses números vieram de cadastro simulado em memória. `app/docs/RELATO-ARQUIVO.md:45711`. Resultado real antes/depois [nao verificado].

- A tela de marcação da m9 exige aquisição da Empresa pelas portas `marcar` e `desfazer`. O próprio contrato K10 também exige essa trava para decisões de escrita. A proibição literal da redução cria divergência a resolver. `wt-m9/app/folha/admin.py:48-56`; `wt-m9/app/folha/services/competencia_paga.py:37-46,108,130`.

- A cobrança em massa consulta K10 na m9, mas a prévia não publica o contador específico de pagamento externo e a exclusão do envio não prova destino do chamado. `wt-m9/app/chamados/services/cobranca_folha.py:68-70`; `wt-m9/app/chamados/views_cobrar.py:78-115`. Os pontos da espinha ainda delegam à composição K6. `wt-m9/app/chamados/models.py:405-416`; `wt-m9/app/chamados/services/fio.py:1645-1655`; `wt-m9/app/chamados/services/vigia_fio.py:839-860`.

Comandos auxiliares e referências foram enviados ao agente principal. Comando único da medida contratual completa [nao verificado]. Nenhum arquivo alterado.

## 21/12 00:37 · sessao f459900c7f0c · - · - · origem=Ronald (tmux)

**ENCERRAR a fatia jan4–jan6 sem pouso.** Nenhum recorte menor demonstrou atender aos dois selos dentro do teto. `CLAUDE.md:162-174`, `app/docs/CORTES.md:922`

- **D7:** a cópia seleciona as batidas pelo dia atribuído à PK pelo juiz existente. Preservar os casos de virada e veto posicional como insumo da V3-BATERIA-DE-CASOS-PELA-REGRA. `app/ponto/propositor.py:341-367`, `app/ponto/turnos.py:3027-3063`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:75-180`, `app/docs/BACKLOG.md:1768`
- **Regressão de custo:** a seleção do lote da jan6 alcança classe distinta daquela exercitada pelo selo de 224 queries. A cura por redução do lote permanece [nao verificado]. Guardar o achado na fila de custos de carga e no ESMERIL. `app/chamados/catalogo/premissa.py:47-59`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291,512-534`, `app/docs/BACKLOG.md:1935`
- **Regressão do tripwire:** o `len(candidatos)` introduz a contagem detectada. Encerrar a cópia elimina a necessidade de curá-la nesta fatia. Preservar o universo VIVOS na reconciliação e o selo original. `app/chamados/reconciliador.py:1957-1978`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:266-305,368-381`, `app/chamados/services/painel.py:158-190`
- **Lista ao DP:** os casos individualizados de CADASTRO/BATIDA são [nao verificado]. Os agregados fornecidos não identificam quais dias possuem erro funcional. `app/docs/LEIS.md:124`
- Guardar cópias, recorte e laudos como referência histórica, pelo precedente da INTERVALO. Registrar o saldo estrutural sem declarar o PRONTO da dívida. `app/docs/BACKLOG.md:2935`, `app/docs/CORTES.md:786-791,920,922`

Nenhum arquivo foi alterado.

## 21/12 00:37 · sessao d235b468caff · - · - · origem=Ronald (tmux)

**ENCERRAR SEM POUSO a fatia jan4–jan6.** As regressões impedem pouso e nenhum subconjunto verde está demonstrado. `CLAUDE.md:162-174`, `app/docs/CORTES.md:922`.

- **D7:** preservar os casos pela regra na `V3-BATERIA-DE-CASOS-PELA-REGRA`, conforme o precedente da INTERVALO. `app/docs/BACKLOG.md:1768,2935`.
- **Regressões:** conservar evidências nos selos existentes e registrar o saldo no ESMERIL para eventual retomada. Não há prova de que ocorram na main [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:531-534`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381`, `.claude/skills/cura-e-selos/SKILL.md:23-29`.
- **Lista DP:** depende do delta funcional estratificado. A exposição de D7 não constitui medida de afetados. `app/docs/RELATO.md:852,871-878`, `app/docs/CORTES.md:752,759`. CADASTRO/BATIDA seguem L-099. Diferença exportada segue L-092. `app/docs/LEIS.md:124,127`.
- **Cópias:** conservar jan4–jan6 e seus laudos como referência, sem pouso. Cancelar recorte superado caso ainda ativo, estado atual [nao verificado]. `app/docs/BACKLOG.md:2935`, `app/docs/PROMPTS.md:3906`.
- **Saldo estrutural:** o encerramento deste contrato não comprova o PRONTO global da DIA. A exigência de catraca zero e 20/20 continua registrada. `app/docs/CORTES.md:786-791`.

A localização do teto na cópia consultada é `app/docs/RELATO.md:852`. Nenhum arquivo foi alterado.

_6011 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
