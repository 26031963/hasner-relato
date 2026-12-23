# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 14:35** · publicado em **23/12/2026 14:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 14:35 · sessao ec759a68fda3 · - · - · origem=Ronald (tmux)

- A chamada solicitada deriva fechamento em memória, inclusive sob guarda, com `grava=False`. A escrita mensal e de `DiaPago` ficam em ramos excluídos pelas flags. `app/ponto/services/fechamento.py:755-766,801-818,1184-1201,1389-1506,1570-1576`.
- Há mensagens de log possíveis durante leitura, inclusive nome numa falha. O SaaS possui `RotatingFileHandler` em `/app/logs/ponto.log`. Suprimir logging no processo da sonda e usar `propagar_falha=True`. `app/ponto/services/fechamento.py:1100-1101,1272-1273,1586-1594`, `app/config/settings/saas.py:160-183`.
- O fechamento consulta células diretamente e consulta outra vez através da grade. Para o contrafactual integral, substituir somente os objetos `CelulaDia` correspondentes à ata rejulgada em memória, instrumentando temporariamente `ModelIterable.__iter__`. `app/ponto/services/fechamento.py:849-850,1304-1305`, `app/folha/export.py:329-339`, `app/escala/services/leitor_celula.py:494-518`. Execução dessa instrumentação [nao verificado].
- Comparar o gravado mensal, a leitura atual sem substituição e a leitura com substituição. O efeito isolado da ata é a diferença entre as duas leituras atuais. A soma de efeitos individuais pode divergir do efeito do grupo [nao verificado].
- Os três mapas diários de minutos devidos podem ser coletados de `por_dia_da_grade`, na chamada real do fechamento. A porta de lavratura diária escreve, portanto não deve ser chamada. `app/ponto/services/fechamento.py:1338-1342`, `app/ponto/services/dia_pago.py:380-421`. Os campos diários restantes são calculados na lavratura, sem retorno de linhas diárias pela porta mensal. `app/ponto/services/dia_pago.py:147-382`, `app/ponto/services/fechamento.py:1389-1395`.
- A comparação de rubricas emitíveis deve utilizar `eventos_do_fechamento_da_competencia`. A rubrica 8069 é desconto de atraso mais saída antecipada. Horas extras, folga, noturno e intrajornada são acréscimos. DSR reflexo é derivado no Domínio. `app/folha/export.py:388-475`.
- Pagamento efetivamente realizado, tempo de execução e quantidade atual de divergências [nao verificado].

## 23/12 14:35 · sessao 92f838ee8b28 · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: colher suite inteira | onde: app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:306

## 1. Retirada dos quatro bloqueios

| Bloqueio anterior | Veredito |
|---|---|
| S2 — vigência e classificação | Retirado. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:220–241` |
| col1023 — resposta contrária à L-084 | Retirado. O arquivo termina na linha 733. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:733` |
| col879 — geometria e decisão | Retirado. `app/ponto/tests/test_o280_bateria_da_lei.py:6304` |
| col879 — montagem e controle | Retirado junto com o caso. `app/ponto/tests/test_o280_bateria_da_lei.py:6304` |

Os quatro bloqueios de conteúdo desapareceram. Os imports adicionados pelo diff têm uso nos casos restantes. Persiste uma provável sobra nominal de S2, registrada na fila 3. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:30`, `:33`, `:183`, `:229`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:305`.

A comparação independente contra a main `b83ca6726` permanece [nao verificado], pois a cópia veio sem metadados Git.

## 2. Contas refeitas pela regra

| Caso | Conta manual | Veredito |
|---|---|---|
| S1 | CLT, 6x1. 00–04 = 240; 05–08 = 180 de prorrogação. Total 420 × 60 ÷ 52,5 = **480 legais**. | Correto. `app/docs/LEIS.md:85`, `app/docs/PROMPTS.md:1937`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:192–224` |
| S4 — vínculo antigo | 12x36, CCT cadastrada, pausa 21–22. Janela noturna 22–05 = 420 × 1 = **420 legais**. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:58–72`, `:85–89` |
| S4 — vínculo novo | 6x1. 22–02 = 240; 03–05 = 120. Total 360 × 60 ÷ 52,5 = **411,428571 legais**. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:505–515` |
| Sábado | 08–12 = 240. Override sem pausa, piso legal zero. Resultado **240 minutos integrais**. | Correto. `app/docs/LEIS.md:71`, `:82`, `app/escala/models.py:6–15`, `:307–317`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:277–295` |
| col211 | 19–07 = 720. Pausa 21–22 = 60. A saída repetida de 21:02 dista dois minutos do marco, enquanto 21:00 coincide com ele. Resultado **660 minutos**. | Correto. `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1605–1626` |

## 3. Expected failures e provas

| Caso | Asserção normativa | Gêmeo de hoje |
|---|---|---|
| S1 | 420 minutos de relógio | 240 de relógio e 274,285714 legais. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:234–241` |
| S4 | 420 legais no plantão antigo | 480 legais no plantão antigo; ambos exigem 411,428571 no novo. `app/ponto/tests/test_inventario_escala.py:535–542` |
| Sábado | `(0, 0, 0, 240)` | `(0, 60, 0, 240)`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:300–310` |

Os três gêmeos executam os mesmos auxiliares, incluindo cadastro, consultas e asserções intermediárias. A divergência está nas asserções normativas. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:234–241`, `app/ponto/tests/test_inventario_escala.py:518–542`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:302–310`.

O recorte fornecido terminou com 320 testes, 15 skips, 16 expected failures e `rc=0`. Os tracebacks individuais e a vinculação independente da execução ao hash desta cópia permanecem [nao verificado]. `x_3_recorte.txt:1–2`. [nao verificado]

**col211:** o mutante MA derrubou precisamente o teste novo, com uma única falha em 53 testes. Isso demonstra sensibilidade à mutação. O valor efetivo produzido pelo mutante nesta volta permanece [nao verificado]. `x_3_recorte.txt:3`. [nao verificado]

## 4. Relógio, cadastro e regressões

- **Relógio:** congelado nos quatro casos, com datas explícitas. `app/ponto/tests/test_bateria_lavratura.py:1604`, `app/ponto/tests/test_inventario_escala.py:25`, `:494`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182`.
- **Cadastro:** nomes de fixture e registros criados pelos próprios testes. A origem fictícia dos identificadores numéricos e sua eventual correspondência com pessoas reais permanecem [nao verificado]. `app/ponto/tests/test_inventario_escala.py:503`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:203`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:274`, `app/ponto/tests/test_bateria_lavratura.py:454`.
- **Regressões:** nenhuma demonstrada pelo recorte fornecido. Suíte inteira [nao verificado]. `x_3_recorte.txt:2`. [nao verificado]

## 5. Fila

1. **col211 — alcance da referência.** A LEI-PAR-ANINHADO trata de pausa interna completa. A fixture cobre uma saída repetida dentro da pausa externa. O número 660 encontra respaldo no corte de preferência pelo marco. `app/docs/PROMPTS.md:2003`, `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1614`.

2. **Sábado — vizinho concorrente.** O teste antigo exige 60 minutos para override fixo vazio. A futura correção do leitor datado precisará alinhar esse contrato ao gabarito normativo novo. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:204–205`, `:310`.

3. **Sobra nominal de S2.** A classe `NoturnoProrrogadoEIntraMistaTest` conserva a expressão `IntraMista` embora seus métodos cubram somente S1. A origem exata desse nome na volta anterior permanece [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:183–241`.

**Veredito:** liberado pelo conteúdo dos quatro casos. Resultado da suíte inteira [nao verificado]. [nao verificado]

## 23/12 14:35 · sessao 31fa66840ae5 · - · - · origem=Ronald (tmux)

- Acervo histórico de 61 atas, 55 entregues e 6 trancadas, com `!` próprio. Quantidade atual [nao verificado]. `app/docs/BACKLOG.md:947`.
- K6 verifica TXT vigente e não invalidado. K4 verifica tranca ainda viva. Conservar os dois indicadores, inclusive quando ambos forem verdadeiros. `app/folha/export.py:670-708`, `app/ponto/services/fechamento.py:1857-1864`.
- Entregue vai à Pauta DP por lista fechada, com gravado e devido. A porta de retificação individual exige staff, motivo, trilha e material para TXT retificador. A guarda da 09 permanece. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:5-32`, `app/ponto/portas/regen_exportada.py:2-27,93-104`, `app/ponto/services/fechamento.py:30-53`.
- Trancada tem porta de reabertura com autorização, motivo e trilha, devolvendo aprovados a aberto. `app/ponto/views.py:1547-1576`, `app/ponto/services/fechamento.py:1816-1836`.
- Diferença positiva devido menos gravado em HE, adicional noturno, intra, folga trabalhada ou abono indica crédito a menos no gravado. Em falta e atraso/saída antecipada, indica desconto a menos. Diferença negativa inverte o sentido. Abono é hora paga sem trabalho. Falta no TXT é em dias, e 8069 soma atraso e antecipada. DSR reflexo é calculado pelo Domínio. `app/folha/export.py:400-475,215-221,853-857`, `app/ponto/models.py:330-356`. Pagamento efetivo [nao verificado].
- Separar deriva anterior comparando gravado, devido atual sem intervenção e devido com apenas a ata contrafactual. O comando de pauta documenta que diferença gravado/devido pode conter deriva anterior. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:20-21`, `app/ponto/management/commands/celula_veredito_velho.py:53-57`.
- Usar `veredito_que_a_lavra_escreve` e `celula_como_o_julgamento_deixa`, funções puras que respeitam decisão humana e produzem cópia em memória. `lavrar_veredito(save=False)` pode escrever auditoria. `app/ponto/portas/celula.py:1633-1670,1730-1742,1779-1790`, `app/core/observ.py:137-152`.
- Ronald decide com `!`. `CLAUDE.md:193-196`, `app/docs/BACKLOG.md:947`.

## 23/12 14:35 · sessao bf031801ff60 · - · - · origem=Ronald (tmux)

- A cobertura vencedora deve ser consultada duas vezes, para folha e para cobrança. A primeira exige aprovação, a segunda aceita ausência não rejeitada. O desempate é pelo lançamento mais recente. `app/ponto/turnos.py:2604-2613,2631-2653`
- O juiz `ausencia_explica_o_dia_inteiro` responde sobre cobertura integral. `_coberto_por_ausencia` também silencia cobrança de parcial sem período, encaminhando o cadastro ao DP. `app/ponto/turnos.py:2807-2814`, `app/chamados/services/materializacao.py:60-87`
- O veredito atual pode ser obtido pelo cartório com `apply_=False, forcar=True`, capturando em memória a ata e o par produzido por `veredito_que_a_lavra_escreve`. A execução deve abranger toda a janela do colaborador para preservar a geometria dos turnos. `app/ponto/services/cartorio.py:69-89,1015-1039,1811-1816`
- A projeção da ata pode usar `celula_como_o_julgamento_deixa`, cuja implementação copia a célula em memória e preserva a decisão humana. `app/ponto/portas/celula.py:1633-1669`
- O ramo sem adesão só calcula o veredito dentro de `apply_`. A ausência de captura nesse ramo requer `NAO_SEI`. `app/ponto/services/cartorio.py:1513-1570`
- A quantidade atual de atas atingidas permanece [nao verificado]. O ponto de partida documentado é 61. `app/docs/BACKLOG.md:947`

## 23/12 14:34 · sessao 751b18a1e9f8 · - · - · origem=Ronald (tmux)

Foram identificados 144 scripts de host, enumerados pelo glob de `bin/suite_impacto_host.sh:20`. A bateria interrompe no primeiro selo reprovado (`:67`).

O vermelho confirmado é `test_import_tardio_contra_o_ar.sh:24-30`. O inventário pessoal foi corrigido em `bin/sombra_regras_pessoais.py:107`. Os demais selos relevantes e suas previsões foram encaminhados ao agente principal. A execução integral permanece [nao verificado].

Há incompatibilidades potenciais adicionais durante B que escapam à comparação de nomes do importador (`bin/import_tardio_contra_o_ar.py:197-203`):

- Assinatura nova `excluidos=` em `app/chamados/views_cobrar.py:36,104`.
- Chave nova `holerite_publicado` em `app/ponto/management/commands/materializar_turnos.py:41`.
- `p.excluidos.map` no template novo contra resposta de view residente antiga, em `app/templates/chamados/painel_gestao.html:70`.

A incidência dessas misturas em produção permanece [nao verificado].

## 23/12 14:34 · sessao 50cc1f749d9e · - · - · origem=Ronald (tmux)

Partição de 25 arquivos entregue ao agente principal. Os mapas podem acompanhar A, pois `app/core/management/commands/gerar_diagrama.py:712–716` declara que os leitores efetivos saem na saída do comando, fora do mapa commitado.

Há uma dependência adicional entre os consumidores de B. `app/templates/chamados/painel_gestao.html:70` exige `p.excluidos`, `app/chamados/views_cobrar.py:104` exige o argumento `excluidos` e `app/ponto/management/commands/materializar_turnos.py:41` exige `holerite_publicado`. A publicação de contratos aditivos em A, mantendo a semântica anterior de cobrança e pagamento, permite preservar a interface visível e obter a árvore final idêntica a x4.

A passagem efetiva dos selos, das suites intermediárias e das misturas permanece [nao verificado].

## 23/12 14:33 · sessao 3d3a26933367 · - · - · origem=Ronald (tmux)

**Mesma classe: sim. Dois pousos: cabe**, como publicação ordenada da mesma entrega.

- Ambos os laudos classificam a reprovação como `ACHADO`. O primeiro identifica “regressao criada por esta volta, com produtor em producao”. O segundo identifica “a FORMA DE POUSAR”. Ambos são regressões em portões obrigatórios introduzidas pela entrega, com causas imediatas distintas. (x_1, x_2, `CLAUDE.md:166-170`).
- O teto permanece uma volta e uma leitura. A divisão de publicação cabe na decisão técnica por dependência, prevista na PARADA 5. Uma construção adicional que altere o desenho excederia o teto. (`CLAUDE.md:231-235`, `:277-281`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`, `app/docs/RELATO.md:1536`).
- P14 estabeleceu “mi7 em dois pousos pelo deploy existente (fornecedores compativeis, depois consumidores)”. Ronald posteriormente confirmou o pouso daquele caso. A precedência técnica existe, sem constituir dispensa geral de teto. (`app/docs/RELATO.md:1063-1064`, `:2384`, `:2424`, `:2431`, `app/docs/CORTES.md:979-980`).
- Cada árvore requer sua aprovação independente e suite verde. O B3 de ACHADO admite a aprovação de novo opus final com `ERRO-BOBO` no handback. (`.claude/skills/paradas-e-avais/SKILL.md:20-28`, `CLAUDE.md:175-178`).
- O menor caminho é publicar fornecedores antes dos consumidores. O próprio checador determina “A CURA, quando ele acusa, e uma so: `bin/deploy.sh`. Nao se ‘ajusta o selo’.” (`bin/import_tardio_contra_o_ar.py:20,215`).
- Entre pousos, cabe aviso simples ao DP/admin sobre a marca registrada ainda sem efeito na cobrança. A conclusão de B depende da troca comprovada dos workers, mesmo no mesmo dia. (`CLAUDE.md:270-272`, `bin/deploy.sh:330-351`, `app/folha/admin.py:49-56`).
- Há incompatibilidades de mistura além dos imports. A assinatura `excluidos`, as novas chaves JSON e `holerite_publicado` devem preceder seus consumidores. (`app/chamados/services/cobranca_folha.py:39`, `app/chamados/views_cobrar.py:36,104,112`, `app/templates/chamados/painel_gestao.html:70`, `app/ponto/management/commands/materializar_turnos.py:41`, `app/ponto/services/fechamento.py:1937`). Prova executada [nao verificado].
- Reverter B preserva cadastro, marcas e inventário. Reverter também A preserva a tabela física pela migration, mas retira modelo e inventário. Manter `TEXTO` sem modelo também falha. Isentar colunas de texto livre pode silenciar o selo e deixar motivos crus. A reversão integral segura permanece [nao verificado]. (`app/folha/migrations/0014_competenciapagaforadosistema.py:46-49`, `bin/inventario_pessoal_dos_modelos.py:52-60`, `bin/sombra_selo_pessoal.py:24-36,74-80`, `bin/sombra_mascara_pessoal.py:44-64`).

## 23/12 14:32 · sessao 10cc82941b0b · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: concluir inteira_k1r7, medir sombra, conferir 09, rodar selos de host e smoke da cobrança | onde: app/folha/services/competencia_paga.py:23

Os mecanismos dos quatro bloqueios anteriores foram retirados. A marca altera a cobrança e o marco de pagamento. As portas do dia e da HE voltaram às autoridades K6 e K9. `app/folha/export.py:732`, `app/chamados/services/vigia_fio.py:852`.

A cópia não contém metadados Git. A identidade dos hashes e a igualdade byte a byte contra a main estão **[nao verificado]**. A comparação abaixo usa x_1, x_3 e o código presente.

## 1. Lista fechada

O censo de produção encontrou estes consumidores.

| Consumidor | Uso | Onde |
|---|---|---|
| K10 individual e lote | Consulta marca ativa e TXT | `app/folha/services/competencia_paga.py:23-63` |
| Cobrança | Exclui chamado com motivo e destino | `app/chamados/services/cobranca_folha.py:78-82` |
| Cobrança individual e massa | Consulta a mesma regra antes do push | `app/chamados/views_cobrar.py:36,104` |
| Marcos | Expõe pagamento e sua fonte | `app/ponto/services/fechamento.py:1920-1937` |
| Admin | Cadastro e desfazimento | `app/folha/admin.py:49-56` |
| Pré-fechamento | Imprime marco e violações | `app/folha/management/commands/pre_fechamento.py:74-76` |

Dois consumidores indiretos merecem atenção. A guarda financeira lê exclusivamente `exportada`. A materialização lê `exportada` e `holerite_publicado`. A marca isolada não altera esses predicados. `app/ponto/services/fechamento.py:1902,1926`, `app/ponto/management/commands/materializar_turnos.py:39-42`.

**Lista de produção apresentada em x_1**, integralmente contida na autorização de x_2:

```text
app/chamados/services/cobranca_folha.py
app/chamados/views_cobrar.py
app/core/censo_escritas.py
app/core/juizes.py
app/core/portas.py
app/folha/admin.py
app/folha/migrations/0014_competenciapagaforadosistema.py
app/folha/models.py
app/folha/services/competencia_paga.py
app/ponto/services/fechamento.py
app/ponto/management/commands/materializar_turnos.py
app/templates/chamados/painel_gestao.html
```

A confirmação independente da lista contra `b83ca672` está [nao verificado].

A alteração adicional de inventário está presente na cópia, cobrindo os dois motivos livres. `bin/sombra_regras_pessoais.py:107`.

## 2. B1 a B4

| Bloqueio anterior | Caminho atual | Resultado |
|---|---|---|
| B1 — Folga gravada sem correção da célula | Cartão → validação → declaração pelo K6 → `lancar_folga` → regeneração pelo K9 → fechamento da pergunta | Resolvido. `app/chamados/views.py:534`, `app/ponto/services/declarar_dia.py:116,221`, `app/escala/folgas.py:534-536`, `app/folha/export.py:732-742`, `app/chamados/services/validacao.py:598-606` |
| B2 — HE atravessando a marcação | Consumidor → `decidir_eventos` → `recusar_ponta_pequena` → composição de entrega pelo K6 | Resolvido. A marca deixou de ser condição da decisão. `app/chamados/reconciliador.py:1718`, `app/ponto/portas/he.py:386-397`, `app/chamados/services/vigia_fio.py:852-861` |
| B3 — Regeneração após conclusão da marca | Signal de vigência → regeneração → competências exportadas → K9 → escrita da célula | Resolvido. A marca deixou de integrar `_exp`. `app/escala/signals.py:69-75`, `app/ponto/management/commands/gerar_celulas.py:182`, `app/ponto/portas/celula.py:254,354-375` |
| B4 — Evento consumido sem oportunidade de decisão após desfazer | Ponta pequena → K6 → decisão → baixa do evento | Resolvido. A marca deixou de provocar o descarte da oportunidade. `app/ponto/services/ponta_pequena.py:58-59,94-106`, `app/chamados/reconciliador.py:1718,1732` |

Os demais caminhos conferidos também recuperaram a fronteira da entrega:

- Cartório, fábrica e emissão de perguntas leem a composição K6. `app/ponto/services/cartorio.py:1431`, `app/chamados/services/fabrica_da_celula.py:233`, `app/chamados/services/disputa_emissao.py:1231,2150`.
- Abandono provisório consulta K6. `app/ponto/management/commands/marcar_abandono_provisorio.py:99`.
- Retrato da HE anterior consulta K6, compartilhado pela central, pelo cadastro e pela pauta de folga. `app/ponto/services/he_pendente_lavrado.py:344`, `app/ponto/services/gestao_he.py:477`, `app/escala/services/cadastro_realidade.py:633`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:96`.
- Tarefa administrativa consulta K6 com as exportações carregadas. `app/chamados/services/tarefa_do_dia.py:612-639,743`.

## 3. Competência sem marca

`empresas_exportadas_no_escopo` conserva as quatro populações de consulta, inclusive conjuntos explícitos vazios, e retorna empresas pelo campo `exportada`. `app/ponto/services/fechamento.py:1880-1902`.

| Sítio | Resultado |
|---|---|
| Cobrança em massa | Preserva exclusão por TXT vigente e ausência de data. `app/chamados/services/cobranca_folha.py:65-82` |
| Cobrança individual | Passa a excluir TXT vigente. Sem data continua podendo cobrar. Diferença prevista pela integração da cobrança. `app/chamados/views_cobrar.py:36-52` |
| `anotar_vigencia` | O modo padrão conserva a consulta ao acervo e o desempate por `(gerado_em, pk)`. O modo completo usa as mesmas linhas entregues ao K6. `app/folha/models.py:233-259` |
| Marcos | TXT sozinho passa a indicar pagamento. Holerite sozinho permanece evidência individual. `app/ponto/services/fechamento.py:1926-1937` |
| Materialização | Reproduz os impedimentos anteriores por TXT e holerite publicado. `app/ponto/management/commands/materializar_turnos.py:37-48` |
| Censo de escritas | Reconhece gravações de ModelAdmin e preserva a inferência anterior das demais escritas. `app/core/censo_escritas.py:465-468,589-627` |

A 09 conserva a guarda condicionada à exportação, com reconfirmação antes da escrita. A 10 continua fora dela. `app/ponto/services/fechamento.py:39-53,1124-1148,1959-1963`.

Os controles da 10 marcada exigem recálculo efetivo e mudança das horas gravadas de 123 para zero. `app/folha/tests/test_competencia_paga_lote2.py:106-117`.

## 4. Marca ativa sem TXT e desfazimento

A cobrança individual retorna recusa com motivo `paga_fora` e destino DP antes do push. O lote exclui o chamado antes de formar o conjunto de colaboradores a cobrar. `app/chamados/views_cobrar.py:34-41,100-112`.

O marco devolve `paga=True`, `exportada=False` e `fonte_pagamento='paga_fora_do_sistema'`. `app/ponto/services/fechamento.py:1920-1937`.

Desfazer preserva a linha histórica, inativa a marca e restaura a elegibilidade da cobrança, sujeita às condições ordinárias. Os três testes HTTP verificam prévia, massa e individual após desfazer. `app/folha/services/competencia_paga.py:116-137`, `app/folha/tests/test_consumidores_competencia_paga.py:717-758`.

**FILA 1 — Marco visual parcialmente integrado.** A prévia identifica pagamento externo, e o admin apresenta o cadastro. O censo encontrou o marco consolidado sendo exibido pelo comando `pre_fechamento`, sem consumidor identificado nas telas de relatórios. A distinção visual completa entre paga e exportada permanece por demonstrar. `app/templates/chamados/painel_gestao.html:69-74`, `app/folha/admin.py:14-18`, `app/folha/management/commands/pre_fechamento.py:74-76`.

## 5. K10 individual e lote

O individual delega integralmente ao lote de uma tripla. `_tripla` normaliza objeto Empresa, identificador numérico e texto numérico. `app/folha/services/competencia_paga.py:23-27,66-68`.

| Caso | Fonte |
|---|---|
| Empresa `None` ou inexistente | `None` |
| TXT vigente | `exportacao` |
| TXT revogado, sem marca ativa | `None` |
| Marca ativa sem TXT vigente | `paga_fora_do_sistema` |
| Marca inativa sem TXT vigente | `None` |
| TXT vigente e marca ativa | `exportacao` |

As respostas decorrem de `app/folha/services/competencia_paga.py:38-63` e `app/folha/export.py:694-708`.

**FILA 2 — Corrida na cobrança.** Há uma resposta composta de duas consultas. Considere TXT vigente e ausência de marca na primeira consulta. Entre consultas, registra-se a marca e revoga-se o TXT. O K10 pode responder competência aberta, embora sempre tenha existido uma das evidências de pagamento. Além disso, uma marcação posterior à seleção pode deixar passar um push já selecionado. Os produtores são as duas portas de cobrança. `app/folha/services/competencia_paga.py:46-62`, `app/chamados/views_cobrar.py:36-63,100-146`.

O teste de substituição concorrente de TXT cobre a eleição sobre o acervo já lido. A alternância concorrente entre as duas fontes de pagamento permanece sem prova de teste. `app/folha/tests/test_competencia_ja_paga.py:86-106,150-156`.

## 6. Migration

- A reversão de estado preserva fisicamente tabela e histórico. A reaplicação verifica colunas, índice parcial válido e chaves estrangeiras. `app/folha/migrations/0014_competenciapagaforadosistema.py:10-49`.
- A restrição única parcial garante uma marca ativa por empresa, mês e ano. `app/folha/migrations/0014_competenciapagaforadosistema.py:88-92`.
- A criação é de tabela nova. Existem referências à Empresa e ao usuário. Duração e bloqueios efetivos em produção [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:59-83`.
- A dependência aponta para a 0013 presente na cópia e para o modelo de usuário configurado. Compatibilidade independente com o hash da main [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:53-56`.

Há testes da ida, volta, reaplicação e rejeição de estrutura incompleta. `app/folha/tests/test_competencia_ja_paga.py:444-532`, `app/folha/tests/test_competencia_paga_lote2.py:117-141`.

## 7. Admin e trilha

- Permissão de alteração exige permissão do ModelAdmin e marca ativa. `app/folha/admin.py:34-35`.
- Motivo obrigatório no formulário e novamente na porta. `app/folha/admin.py:8-9`, `app/folha/services/competencia_paga.py:71-75`.
- Exclusão pela tela recusada. Campos históricos protegidos contra alteração direta. `app/folha/admin.py:19-38`.
- Outro administrador autorizado pode desfazer a marca. O teste faz precisamente esse ato e verifica que os campos de empresa, mês e ano enviados indevidamente são ignorados. `app/folha/tests/test_competencia_ja_paga.py:253-279`.
- Marcação e desfazimento são transacionais, serializados pela Empresa, com auditoria estrita e fotografia do antes/depois. `app/folha/services/competencia_paga.py:93-137`, `app/core/observ.py:98-110,152`.

A falha simulada da auditoria exige rollback integral de ambos os atos. `app/folha/tests/test_competencia_ja_paga.py:426-440`.

## 8. Testes e mutantes [nao verificado]

Os dois dublês corrigidos preservam suas provas:

- **E4 backfill.** A assinatura aceita `exportacoes=` e repassa ao K6 real. Permanecem as asserções de entrega visível após reversão, recusa integral e preservação do TXT, mensal e estado. `app/chamados/tests/test_e4_backfill.py:214-219,250-270`.
- **Feriado C11N.** O dublê repassa `exportacoes=` e continua registrando a resposta do K6. As asserções exigem consulta antes do update e ausência de update quando entregue. `app/ponto/tests/test_feriado_guarda_c11n.py:221-239`.

**FILA 3 — Asserção antiga perdeu força.** `test_MORDE_a_maquina_em_ordem_nao_tem_violacao` passou a esperar `marco='paga'` mesmo depois de trancar. Isso é coerente com a nova precedência, mas deixou de provar que `m['trancada']` efetivamente passou a verdadeiro na competência exportada. O produtor é a composição dos marcos. `app/ponto/tests/test_marco_da_competencia.py:53-61`, `app/ponto/services/fechamento.py:1927-1930`.

### Mutantes

O x_5 relata 12 mutantes mortos. A execução independente está [nao verificado]. As asserções correspondentes existem:

| Mutante | Testemunha da mordida |
|---|---|
| M1 — K9 lê marca | `app/folha/tests/test_competencia_ja_paga.py:196-200` |
| M2 — Composição compartilhada | `app/folha/tests/test_consumidores_competencia_paga.py:608,760-798` |
| M3 — Ponta pequena | `app/folha/tests/test_consumidores_competencia_paga.py:200,290` |
| M4 — Porta HE | `app/folha/tests/test_consumidores_competencia_paga.py:223-252` |
| M5 — Abandono | `app/folha/tests/test_consumidores_competencia_paga.py:332-354` |
| M6 — Materialização | `app/folha/tests/test_consumidores_competencia_paga.py:644-675` |
| M7 — Retrato HE | `app/folha/tests/test_consumidores_competencia_paga.py:135-190` |
| M8 — Tarefa do dia | `app/folha/tests/test_consumidores_competencia_paga.py:799-831` |
| M9 — Cobrança | `app/folha/tests/test_consumidores_competencia_paga.py:707-758` |
| M10 — Marco visual | `app/ponto/tests/test_marco_da_competencia.py:84-95` |
| M11 — K10 individual separado | `app/folha/tests/test_competencia_ja_paga.py:103-148` |
| M12 — K10 individual ignora marca | `app/folha/tests/test_competencia_ja_paga.py:282-306` |

M2 e M4 também registraram erros, acompanhados de falhas de asserção pertinentes. A causa exata dos erros e a correspondência de cada traceback estão [nao verificado].

O material apresentado ainda não demonstra testes de permissões com funcionários comuns, transações concorrentes reais de marcação/desfazimento e renderização da lista de exclusões em navegador. [nao verificado] [nao verificado]

## 9. Prévia da cobrança

- O escape está correto pelo caminho `hxConfirm` → `hxConfirmar` → `textContent`. `app/templates/chamados/painel_gestao.html:75`, `app/templates/core/_dialogo.html:190,223-226`.
- Zero excluídos produz lista vazia, sem cabeçalho adicional. `app/templates/chamados/painel_gestao.html:70-74`.
- Centenas de exclusões têm texto rolável com altura máxima de `60vh` e quebra de palavras. `app/templates/chamados/painel_gestao.html:39`.

**Smoke de clique necessário**, incluindo celular, zero exclusões, centenas de exclusões e cancelamento. Comportamento efetivo no navegador [nao verificado].

## 10. Órfãos, mapas e corte da 10

**FILA 4 — Mapa detalhado e prosa desatualizados.** K10 está corretamente registrado e consta dos mapas gerais de juízes. O mapa detalhado da bolha folha ainda omite sua inscrição. Há também comentário atribuindo o marco `paga` ao holerite, e o retorno documentado de `marcos_da_competencia` omite os dois campos novos. `app/core/juizes.py:189,364-367`, `app/docs/MAPA-JUIZES.md:130`, `app/docs/MAPA/folha.md:5-18`, `app/ponto/management/commands/passivo_disputa_retro.py:37`, `app/ponto/services/fechamento.py:1906`.

A função `marco_da_competencia` permanece sem chamador de produção identificado no censo. Sua utilização nos testes continua presente. `app/ponto/services/fechamento.py:1946-1948`, `app/ponto/tests/test_marco_da_competencia.py:58`.

O registro literal do nascimento do K10 já consta em CORTES. `app/docs/CORTES.md:697`.

**FILA 5 — Diferença devido × pago externo.** O corte da 10 determina o destino DP. O produtor existente da pauta comparativa exclui competências sem TXT vigente. Os valores efetivamente pagos externamente e outro produtor dessa lista estão [nao verificado]. `app/docs/PROMPTS.md:2967`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-137`.

## Próximo

Conforme os dados fornecidos, a inteira_k1r6 terminou com 21.608 testes e zero vermelhos, o recorte teve zero mutantes vivos e o inventário passou após a inclusão dos dois campos. A execução independente e o resultado final da inteira_k1r7 estão [nao verificado]. [nao verificado]

Restam a certificação da junção que pousa, a sombra antes/depois/desfazimento, a comparação com 1.134 chamados e 620 colaboradores, a integridade da 09 e os selos de host. [nao verificado]

Parecer entregue em somente leitura, sem criação de `r.md`.

## 23/12 14:30 · sessao 19aed042076c · JUSTIFICATIVA-PAGA-O-PERIODO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda em 4 partes e medir a classe | onde: app/ponto/services/dia_pago.py:386-421

## 1. O que o código paga hoje

**O corte de 14/11 continua válido. O fechamento não aplica a conta da justificativa aprovada.** A condição para abonar permanece ligada ao tipo `ausencia`, enquanto a justificativa conserva o tipo `trabalho`. (`app/docs/CORTES.md:693`, `app/escala/utils.py:1386-1391`, `app/ponto/services/dia_pago.py:408-421`)

### Caminho do cadastro ao pagamento

| Etapa | Comportamento atual | Fonte |
|---|---|---|
| Aprovação | Com entrada vinculada e saída informada, pode criar a batida de saída. Nos demais casos, aprova a justificativa e invalida o fechamento. | `app/ponto/services/justificativa.py:385-455` |
| Grade | Dispensa os marcos faltantes e marca o dia como justificado, conservando `tipo_dia='trabalho'`. | `app/escala/utils.py:1386-1391` |
| Ata | Carimba os marcos dispensados por justificativa. | `app/ponto/services/cartorio.py:881-894` |
| Efeito da ausência | Inclui todas as justificativas aprovadas em `justificadas`. O crédito parcial soma somente registros de `Ausencia`. | `app/ponto/services/efeito_ausencia.py:40-65` |
| Fechamento | Monta seu próprio conjunto `datas_justificadas` e o entrega ao motor. | `app/ponto/services/fechamento.py:913-978` |
| Motor | Abona o previsto inteiro quando o dia obrigatório justificado carece de período normal trabalhado. Com período normal, o abono é zero. | `app/ponto/motor_calculo_v2.py:3023-3050` |
| DSR | Exclui as datas justificadas da lista de faltas injustificadas. | `app/ponto/motor_calculo_v2.py:3028-3036,3918-3924` |
| Fechamento financeiro | Chama `por_dia_da_grade` e soma seu mapa de abono. | `app/ponto/services/fechamento.py:1338-1342` |
| DiaPago | Recebe o mesmo mapa de abono do fechamento, em minutos. | `app/ponto/services/fechamento.py:1470-1496`, `app/ponto/services/dia_pago.py:303-310` |
| Espelho | Inicialmente lê o abono do motor. Depois aplica os totais do fechamento ou da lavratura, quando disponíveis. | `app/ponto/services/espelho.py:1353-1379`, `app/relatorios/cartao_pela_celula.py:354-386` |

### As três situações

Para dia de trabalho com justificativa aprovada, sem ausência abonada coexistente:

| Realizado | Motor, considerando seus períodos normais | Fechamento e DiaPago | Lei de 14/11 |
|---|---:|---:|---:|
| Zero | Previsto inteiro, se obrigatório e sem período normal | 0 | Previsto inteiro |
| 300 de 480 | 0, havendo período normal | 0 | 180 |
| 480 ou mais de 480 | 0, havendo período normal | 0 | 0 |

Fontes da tabela: `app/ponto/motor_calculo_v2.py:3023-3050`, `app/ponto/services/dia_pago.py:408-421`, `app/docs/CORTES.md:693`.

A distinção entre realizado da grade e períodos normais do motor importa. A divergência entre essas duas entradas em batida aberta já consta como K2. (`app/docs/BACKLOG.md:3508`)

**Descontos:** a falta financeira tem autoridade própria em `minutos_de_falta_por_dia`. A justificativa, isoladamente, também não entra na guarda que zera a pontualidade por ausência de dia inteiro. Podem coexistir atraso ou saída antecipada. (`app/folha/export.py:125-143`, `app/ponto/services/fechamento.py:1279-1288`, `app/ponto/motor_calculo_v2.py:1244-1266`)

### Controle col1004, 27/10

O HJ-093 registra a JUST 3331, `esqueci_saida`, sem saída informada, realizado zero e três marcos dispensados. (`app/docs/BACKLOG.md:816`)

- Pela lei, deve receber o previsto inteiro. (`app/docs/CORTES.md:693`)
- Se a ata conserva `tipo_dia='trabalho'`, recebe zero abono pelo fechamento. (`app/ponto/services/dia_pago.py:408-421`)
- Valor exato do previsto, abono lavrado e entrega dessa competência: [nao verificado].

### Existe corte posterior que mudou a conta?

Não encontrei alteração posterior da fórmula nos quatro documentos solicitados.

- Em 14/11, às 21:4x, o aval reafirma `max(0, previsto - trabalhado)` e a porta de HE existente. (`app/docs/PROMPTS.md:2312`)
- Em 15/11, há aval de desenho, com declaração de nenhuma lei nova. (`app/docs/PROMPTS.md:2315`)
- Em 16/11, a obra reabre pela medição. (`app/docs/CORTES.md:709`)
- O BACKLOG conserva a fórmula e exige a medição pela função real antes do pedido de `!`. (`app/docs/BACKLOG.md:791,2570`)
- A lei permanece registrada em `app/docs/LEIS.md:442`.

## 2. Sonda

A sonda usa uma chamada de `autoridade_do_periodo` por colaborador e competência, aproveitando suas células na grade. O abono vem da função que alimenta o fechamento, `por_dia_da_grade`. O trabalhado vem do realizado bruto da grade, pois o mapa financeiro limita o realizado ao previsto. (`app/ponto/services/espelho.py:1262-1264`, `app/escala/services/leitor_celula.py:494-518`, `app/ponto/services/dia_pago.py:386-421`)

O realizado da grade soma os turnos do dia, inclusive os pares fechados de turno aberto. (`app/ponto/turnos.py:690-754`, `app/escala/utils.py:2233-2249`)

A comparação diária mede o abono que o código calcula hoje e apresenta também as rubricas lavradas em `DiaPago`, quando existentes. A competência entregue é julgada por `competencia_entregue`. (`app/ponto/services/dia_pago.py:303-310`, `app/folha/export.py:670-708`)

```python
import signal
from collections import Counter, defaultdict
from datetime import date, timedelta

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.services.leitor_celula import grade_da_celula
from folha.export import (
    competencia_entregue,
    minutos_de_falta_por_dia,
)
from ponto.models import DiaPago, Justificativa
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import janela_fechamento, periodo_apuracao
from ponto.services.credito_parcial import (
    abater_no_proprio_dia,
    atraso_por_dia,
    creditos_por_dia,
)
from ponto.services.dia_pago import por_dia_da_grade
from ponto.services.espelho import autoridade_do_periodo


PARTE = 0
ANO = 2026
MESES = (10, 11, 12)
CONTROLE = (1004, date(2026, 10, 27))
PRAZO = 60

assert PARTE in range(4)


class PrazoExcedido(BaseException):
    pass


def prazo(signum, frame):
    raise PrazoExcedido()


cont = defaultdict(Counter)
pessoas = defaultdict(set)
afetados = defaultdict(set)
afetados_entregues = defaultdict(set)
pessoas_nao_sei = defaultdict(set)
pendentes = {}
grupos = defaultdict(lambda: defaultdict(list))
janelas = {}
entregues = {}

universo_pronto = False
controle_encontrado = False
incompleta = False


def emitir_nao_sei(chave, motivo):
    mes, cid, dia = chave
    dados = pendentes.pop(chave)
    cont[mes]["dias_nao_sei"] += 1
    pessoas_nao_sei[mes].add(cid)

    rotulo = "CONTROLE NAO_SEI" if (cid, dia) == CONTROLE else "NAO_SEI"
    print(rotulo, dados, "motivo", motivo, flush=True)


signal.signal(signal.SIGALRM, prazo)
signal.alarm(PRAZO)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as c:
                c.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                c.execute("SET LOCAL statement_timeout = '12000ms'")

            # Envelope máximo dos cortes de empresa (janelas.py:22-33).
            ini0 = periodo_apuracao(10, ANO, 2)[0]
            fim0 = periodo_apuracao(12, ANO, 28)[1]

            # Somente Justificativa aprovada. Uma carga inicial.
            linhas = [
                (cid, dia, tipo, saida is not None)
                for cid, dia, tipo, saida in
                Justificativa.objects.filter(
                    status="aprovada",
                    data_turno__range=(ini0, fim0),
                ).order_by().values_list(
                    "colaborador_id",
                    "data_turno",
                    "tipo",
                    "saida_informada",
                )
                if cid % 4 == PARTE
            ]

            ids = {cid for cid, _, _, _ in linhas}
            colabs = {
                col.pk: col
                for col in Colaborador.objects.filter(
                    pk__in=ids
                ).select_related("empresa")
            }

            # Competência pela empresa, nunca pelo mês civil do dia.
            for cid, dia, tipo, tem_saida in linhas:
                col = colabs[cid]

                for mes in MESES:
                    k = (col.empresa_id, mes)
                    if k not in janelas:
                        janelas[k] = janela_fechamento(
                            mes, ANO, col.empresa
                        )

                    ini, fim = janelas[k]
                    if not ini <= dia <= fim:
                        continue

                    grupos[cid, mes][dia].append((tipo, tem_saida))
                    cont[mes]["justificativas_lidas"] += 1
                    pessoas[mes].add(cid)

            for (cid, mes), dias in grupos.items():
                col = colabs[cid]
                for dia, justs in dias.items():
                    chave = (mes, cid, dia)
                    pendentes[chave] = dict(
                        comp=f"{mes:02d}/{ANO}",
                        col=cid,
                        empresa=col.empresa_id,
                        dia=dia.isoformat(),
                        justificativas=tuple(sorted(justs)),
                        situacao=col.situacao,
                        entregue="NAO_SEI",
                    )
                    cont[mes]["dias_universo"] += 1
                    if (cid, dia) == CONTROLE:
                        controle_encontrado = True

            universo_pronto = True

            print("PARTE", PARTE, "PESSOAS",
                  len({cid for cid, _ in grupos}), flush=True)

            for mes in MESES:
                if not pessoas[mes]:
                    cont[mes]["universo_nao_sei"] += 1
                    print("NAO_SEI", mes, "universo_vazio_na_parte",
                          flush=True)

            for (cid, mes), justs in sorted(grupos.items()):
                col = colabs[cid]
                k = (col.empresa_id, mes)
                ini, fim = janelas[k]

                try:
                    # Savepoint para recuperar erro de leitura isolado.
                    with transaction.atomic():
                        if k not in entregues:
                            entregues[k] = competencia_entregue(
                                col.empresa_id, mes, ANO
                            )

                        estado = "ENTREGUE" if entregues[k] else "ABERTA"
                        for dia in justs:
                            pendentes[mes, cid, dia]["entregue"] = estado

                        # Uma apuração real por colaborador/competência.
                        aut = autoridade_do_periodo(
                            col, ini, fim, competencia=(ANO, mes)
                        )
                        r = aut.resultado

                        # Reutiliza as células carregadas pela autoridade.
                        # leitor_celula.py:494-518.
                        cels = {
                            d: cel for (_, d), cel in aut.celulas.items()
                        }
                        grade = grade_da_celula(
                            col, ini, fim, celulas=cels
                        )
                        gd = {d["data"]: d for d in grade["dias"]}

                        # Função real usada pelo mensal e pela lavratura.
                        # dia_pago.py:386-421.
                        ab, prev_exigivel, real_limitado = por_dia_da_grade(
                            grade
                        )

                        # Descontos que o escritor do fechamento consome.
                        # fechamento.py:1181-1183,1279-1288.
                        faltas = minutos_de_falta_por_dia(col, ini, fim)
                        atrasos = atraso_por_dia(
                            r.periodos, r.dia_da_jornada
                        )
                        creditos = creditos_por_dia(col, ini, fim)

                        antecipadas = defaultdict(float)
                        trabalho_motor = defaultdict(float)

                        for p in r.periodos:
                            if p.entrada is None:
                                continue
                            d = r.dia_da_jornada[id(p)]
                            antecipadas[d] += p.minutos_saida_antecipada or 0

                        for p in periodos_do_resultado(r):
                            if p.entrada is None:
                                continue
                            d = r.dia_da_jornada[id(p)]
                            trabalho_motor[d] += p.minutos_trabalhados or 0

                        # Foto diária existente, uma consulta no recorte.
                        # Campos do modelo: ponto/models.py:328-356.
                        lavrados = {
                            x.data: x
                            for x in DiaPago.objects.filter(
                                colaborador_id=cid,
                                ano=ANO,
                                mes=mes,
                                versao="motor",
                                tipo=DiaPago.TIPO_DIA,
                                data__in=justs.keys(),
                            )
                        }

                        # A lista real de faltas do motor decide o DSR.
                        # motor_calculo_v2.py:3023-3083.
                        furos = set(r.datas_falta)
                        furos_justificados = furos.intersection(justs)
                        semanas = {
                            d - timedelta(days=d.weekday())
                            for d in furos_justificados
                        }

                        cont[mes]["semanas_dsr_total_motor"] += (
                            r.semanas_dsr_perdido
                        )
                        cont[mes]["semanas_dsr_com_furo_justificado"] += (
                            len(semanas)
                        )

                        print(
                            "DSR", mes, cid, col.empresa_id, estado,
                            "perdidas_total", r.semanas_dsr_perdido,
                            "com_furo_justificado", len(semanas),
                            "datas", sorted(furos_justificados),
                            "abono_motor_mes_min", r.horas_abono * 60,
                            flush=True,
                        )

                        for dia in sorted(justs):
                            chave = (mes, cid, dia)
                            g = gd.get(dia)
                            cel = cels.get(dia)
                            ata = (cel.ata or {}) if cel is not None else {}

                            if (
                                g is None
                                or g.get("tipo_dia") in (
                                    "sem_celula", "indefinido"
                                )
                            ):
                                emitir_nao_sei(chave, "grade_sem_resposta")
                                continue

                            tipo_dia = g.get("tipo_dia")

                            # O leitor usa or 0 para realizado ausente.
                            # Exigir fato declarado, salvo fora_vinculo,
                            # que é resposta expressa da grade.
                            if (
                                tipo_dia != "fora_vinculo"
                                and ata.get("minutos_realizados") is None
                            ):
                                emitir_nao_sei(
                                    chave, "realizado_nao_lavrado"
                                )
                                continue

                            pv = g.get("minutos_previstos")
                            real = g.get("minutos_realizados")
                            if pv is None or real is None:
                                emitir_nao_sei(
                                    chave, "minutos_sem_resposta"
                                )
                                continue

                            hoje = ab.get(dia, 0)
                            regra = max(0, pv - real)

                            atraso, _ = abater_no_proprio_dia(
                                {dia: atrasos.get(dia, 0)}, creditos
                            )
                            falta = faltas.get(dia, 0)
                            antecipada = antecipadas.get(dia, 0)

                            menos = max(0, regra - hoje)
                            mais = max(0, hoje - regra)

                            diverge = menos > 0 or mais > 0
                            desconto = falta > 0 or atraso > 0 or antecipada > 0
                            furo = dia in furos

                            cont[mes]["dias_divergentes" if diverge
                                      else "dias_iguais"] += 1

                            if diverge:
                                afetados[mes].add(cid)
                                if entregues[k]:
                                    afetados_entregues[mes].add(cid)
                                    cont[mes]["dias_divergentes_entregues"] += 1
                                cont[mes]["minutos_a_menos"] += menos
                                cont[mes]["minutos_a_mais"] += mais

                            if desconto:
                                cont[mes]["dias_com_desconto"] += 1
                            if furo:
                                cont[mes]["dias_com_furo_motor"] += 1
                            if real > pv:
                                cont[mes]["dias_com_excedente"] += 1
                                cont[mes]["minutos_excedentes"] += real - pv

                            lavra = lavrados.get(dia)
                            foto = None
                            lavra_diverge = False

                            if lavra is None:
                                cont[mes]["dias_sem_lavratura"] += 1
                            else:
                                foto = dict(
                                    abono=lavra.minutos_abonados,
                                    previsto=lavra.minutos_previstos,
                                    realizado_limitado=lavra.minutos_realizados,
                                    falta=lavra.horas_falta * 60,
                                    atraso=lavra.horas_atraso * 60,
                                    antecipada=lavra.horas_saida_antecipada * 60,
                                    furo=lavra.furo_apurado,
                                )
                                lavra_diverge = (
                                    lavra.minutos_abonados != regra
                                )
                                if lavra_diverge:
                                    cont[mes]["dias_lavrados_divergentes"] += 1

                            nominal = (cid, dia) == CONTROLE
                            if (
                                nominal or diverge or desconto or furo
                                or lavra_diverge or lavra is None
                            ):
                                dados = pendentes[chave]
                                dados.update(
                                    tipo_dia=tipo_dia,
                                    efeito_ausencia=g.get("ausencia_efeito"),
                                    isento=col.isento_ponto,
                                    marcos_dispensados_justificativa=sum(
                                        x.get("dispensada") == "justificativa"
                                        for x in ata.get("lampadas", [])
                                        if isinstance(x, dict)
                                    ),
                                    previsto=pv,
                                    previsto_exigivel=prev_exigivel.get(dia),
                                    trabalhado=real,
         

[truncado em 20000 de 28296 caracteres]

## 23/12 14:29 · sessao 6017c3575a77 · ENTRADA-LOTE2-2312 · leitura · origem=Code

RESUMO: achado | proximo: REJULGAR-61-COBPARC — medir o saldo das 61 atas e separar a lista que exige ! | onde: app/docs/BACKLOG.md:947

## Critério da entrada

A lei vigente exige medida pela função real, estratificação por causa, aproveitamento das saídas existentes, identificação da obra dona e teto escrito de voltas. Abaixo de 10 colaboradores, sem dinheiro errado exportado, cabe lista ao DP ou cadastro. (CLAUDE.md:255-288, app/docs/CORTES.md:979, app/docs/LEIS.md:124)

Os tetos abaixo são propostas de contrato. A medida atual de produção e a identidade Git da cópia estão [nao verificado].

Para as sondas de dinheiro, a porta existente é `recalcular_fechamento_mes`, com `somente_leitura=True`, `lavrar_dias_pagos=False` e `calcular_devido=True`, confrontando gravado e devido. (app/ponto/services/fechamento.py:654-682,801-806)

## 1. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

**(0) Viva como aviso.** A entrada de 13/12 classificou como saída simples. Os dois impedimentos registrados pousaram em 14/12 às 23:17. (app/docs/BACKLOG.md:833,2531,2709)

**(1) Faz parcialmente.** A criação e a edição consultam `ausencias_sobrepostas` e o juiz de precedência. As mensagens ainda omitem parte dos fatos da outra ausência, especialmente status e documento, e as ações disponíveis ao administrador. (app/ponto/turnos.py:2946-2978, app/ponto/precedencia.py:166, app/ponto/services/ausencia.py:575-605,622-644,793-824)

**(2) Medida.** Caso col298, #5209 e #5210, registrado no backlog. Sonda pelas funções acima, contando colaboradores e dias de interseção das recusas por competência. A persistência das tentativas recusadas está [nao verificado]. Colaboradores, dias e minutos afetados na frota [nao medido]. (app/docs/BACKLOG.md:833)

**(3) Saída existente.** Completar o aviso que as três portas já devolvem ao administrador através de `str(e)`, seguindo L-002. (app/ponto/views.py:2603,2852,3046, app/docs/LEIS.md:60, app/docs/CORTES.md:616)

**(4) Dependência.** O juiz de sobreposição existente responde à pergunta. Dependência funcional das seis obras vivas [nao verificado].

**(5) Apetite.** Uma volta de apresentação em `ponto/services/ausencia.py`, `ponto/views.py`, templates e teste. Sem alteração proposta no motor, gravado exportado, escala ou vínculo. (CLAUDE.md:193-195,270-281)

## 2. O148-EDITAR

**(0) Viva como complemento.** A O148 principal consta como pousada. O corte de 20/11 13:30 resolveu expressamente a edição por versão com vigência, mantendo a exigência de aval próprio de construção. (app/docs/BACKLOG.md:1614, app/docs/CORTES.md:753, app/docs/PROMPTS.md:2698)

**(1) Faz parcialmente.**

- A edição atual grava a definição no lugar e sincroniza as folgas futuras. (app/escala/folgas.py:799-899)
- O calendário ainda carece de versão com vigência e `FolgaDia` utiliza `SET_NULL` para a origem. (app/escala/models.py:1692-1720,1748)
- A lista já apresenta quantidade de usuários e quem utiliza o calendário. A caixa do vínculo apresenta somente o nome. (app/escala/views.py:519-546, app/templates/escala/folga_calendarios_lista.html:33-44, app/templates/colaboradores/partials/painel_vinculo.html:204-209)

**(2) Medida.** Em 16/11, 62 calendários tinham somente a grade de 31 dias, dos quais 32 em uso, abrangendo 37 vínculos. Essa é a medida da grade incompleta. Impacto específico da edição por versão [nao medido]. (app/docs/BACKLOG.md:839)

Sonda por `vinculos_com_calendario_no_mes`, `datas_que_o_calendario_manda` e `divergencia_foto_x_calendario`, confrontando dias materializados e minutos de DiaPago por competência. (app/escala/folgas.py:43,59,169)

**(3) Saída existente.** Aproveitar a lista de uso, a validação de cadastro e o componente de busca já utilizado em `/escala/tipos/`. Versionamento e arquivamento permanecem como saldo estrutural. (app/templates/escala/tipos_lista.html:71, app/docs/BACKLOG.md:838,3367)

**(4) Dependência.** A sincronização de calendário consome a entrada de célula e vínculo tratada por ORDEM-CADASTRO-CELULA e O121. O saldo deve entrar na fatia de calendário da O121, preservando o corte próprio da O148. (app/escala/folgas.py:833-899, app/docs/BACKLOG.md:1415-1416,2232)

**(5) Apetite.** Duas voltas propostas, versão/arquivamento e UI/busca. `escala/models.py`, migração, `folgas.py`, `views.py`, URLs, templates e testes. Exige aval próprio de construção e ! para intervenção em dados de escala ou vínculo. (app/docs/CORTES.md:753, CLAUDE.md:193-195)

## 3. CHAMADO-PRESO-CLASSE-PORTAS-2611

**(0) Viva como fatia de ESCRITOR-UNICO-DE-CHAMADO.** A dona foi reaberta para a classe de chamado preso na regeneração. (app/docs/BACKLOG.md:854-855, app/docs/PROMPTS.md:3023)

**(1) O código atual já possui caminhos de correção.** Corrigir chama validar e condiciona o sucesso ao retorno da validação. Validar relê sob trava e materializa. Resolver dia simula a operação antes de registrar as batidas. A reincidência atual dos quatro defeitos registrados em 26/11 está [nao verificado]. (app/chamados/services/acoes_disputa.py:451-476, app/chamados/services/validacao.py:708-780,872-954, app/ponto/services/veredito_celula.py:494-616)

**(2) Medidas.**

- 24/11, 11:1x — seis chamados, com Resolver dia oferecido em 1/6. (app/docs/RELATO.md:16429-16430,16437)
- 20/12 — classe de órfãs da regeneração com 54 perguntas, nove colaboradores e zero em exportada. Essa medida é da classe, separadamente dos seis casos nominais. (app/docs/BACKLOG.md:2936)

Sonda pelas funções `resolver_dia_oferecido_nas_datas`, `simular_trabalhou`, `pergunta_viva` e `estado_aplicacao_pergunta`, confrontando batidas efetivas, dia do fato e DiaPago. Minutos por competência [nao medido]. (app/colaboradores/services/calendario.py:293, app/ponto/services/veredito_celula.py:388, app/chamados/juizes.py:936, app/chamados/services/materializacao.py:983)

**(3) Saída existente.** #36687 pela decisão do administrador, #37336, #35243 e #34070 pela mesa de validação, #40589 e #40588 pela classe de regeneração. Reconfirmar as portas antes de encaminhar. (app/docs/RELATO.md:16429,16437, app/docs/BACKLOG.md:855)

**(4) Dependência.** FOLGA-TRABALHADA-RESOLVE compartilha a porta Resolver dia. ORDEM-CADASTRO-CELULA e O121 afetam regeneração e guarda de competência. (app/docs/BACKLOG.md:854,1165,1415,2232)

**(5) Apetite.** Zero voltas para a lista. Uma volta proposta dentro da dona, somente para saldo estrutural demonstrado, em `contexto.py`, `reconciliador.py`, `materializacao.py`, `validacao.py` ou `veredito_celula.py`, e selos correspondentes. Incide ! caso envolva gravado exportado ou intervenção em escala/vínculo. (app/docs/LEIS.md:65,124,143, CLAUDE.md:193-195,270-281)

## 4. FECHO-NAO-PROTESTA-UMA-UNIDADE

**(0) Absorvida e pousada.** DST-L2-JZ1 C6 e C7 pousaram em 19/11. (app/docs/BACKLOG.md:2454,2516-2517, app/docs/RELATO.md:18232)

**(1) Já faz o núcleo pedido.** Os dois fechos do cartório utilizam `rejeitar_justificativas_dos_chamados`, assim como a retratação pelo reconciliador. O escritor busca pendentes pela origem ou pelo ponteiro, respeitando a aprovação em curso. (app/ponto/services/cartorio.py:1146-1155,1877-1885, app/chamados/reconciliador.py:647-669, app/ponto/services/justificativa.py:501-532,575-620)

**(2) Medida.** Em 19/11, 37 pares medidos, com D4a/D4b igual a zero. Ensaio C3 com dinheiro zero. (app/docs/RELATO-ARQUIVO.md:44691,44648)

Sonda atual pelo cartório em leitura, `pendentes_do_vinculo` e contador D4, agrupando por competência. Colaboradores, dias e minutos atuais [nao medido]. (app/ponto/services/cartorio.py:1015, app/ponto/services/justificativa.py:501,640-660)

**(3) Saída existente.** A própria porta unificada e os selos cobrem o contrato. (app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:149,157,244,299,394)

**(4) Dependência.** O núcleo do fecho já pousou. JUSTIFICATIVA-PAGA-O-PERIODO permanece dona do efeito financeiro da justificativa. (app/docs/BACKLOG.md:2454,2570)

**(5) Apetite.** Zero voltas. Fechar esta entrada por absorção.

## 5. AUSENCIA-EFEITO-PELO-ESTADO

**(0) Fechada.** No ar em 16/11, merge `44e0be955`, com smoke aprovado em 17/11 07:3x. (app/docs/BACKLOG.md:864)

**(1) Já faz.** O veredito da ausência considera o estado do registro. Rejeitada resulta em SEM EFEITO. Coluna, filtros e contadores consultam a autoridade do veredito. (app/ponto/dia_decidido.py:84,512-540, app/ponto/views.py:2250-2309,2340-2341, app/templates/ponto/ausencias.html:161)

**(2) Medida.** Em 16/11, 201 de 404 ausências rejeitadas abonariam pelo tipo. São registros, com colaboradores, dias e minutos [nao medido]. (app/docs/BACKLOG.md:879)

Sonda de regressão pelo universo de ausências, confrontando `veredito_de`, filtro, chip e contador, agrupando os dias cobertos por competência. (app/ponto/dia_decidido.py:512-540, app/ponto/turnos.py:2927)

**(3) Saída existente.** A própria lista corrigida, conforme L-002. (app/docs/LEIS.md:60, app/ponto/views.py:2195,2340)

**(4) Dependência.** JUSTIFICATIVA-PAGA-O-PERIODO trata outro saldo, o pagamento do período. Esta entrada trata a apresentação do estado. (app/docs/BACKLOG.md:864,2570)

**(5) Apetite.** Zero voltas. JA FAZ.

## 6. LAUDO-[nome]-COL94-1610

**(0) Laudo entregue.** O aval V2 substituiu o anterior e encaminhou as classes 8 e 9 para PERGUNTA-SEM-SELO, que consta como pousada em 11/12. O saldo dessas classes precisa ser relido individualmente. (app/docs/CORTES.md:576, app/docs/BACKLOG.md:824)

**(1) Situação atual.**

- A guarda `_vizinha_mesmo_tipo` continua lendo o tipo gravado. (app/chamados/services/materializacao.py:96-128)
- A regularização busca a entrada pelo tipo gravado antes de consultar o dia do turno. (app/ponto/services/regularizacao.py:45-63)
- A correção passou pela porta `anotar`, que ainda admite alteração de timestamp. (app/ponto/services/regularizacao_ext.py:145-169, app/ponto/registro_batida.py:304-351)
- A causa do FECHAR3 associada à #6984 foi tratada em 28/10. A retratação humana dispõe de porta na tela. (app/docs/RELATO-ARQUIVO.md:49351-49354, app/ponto/views.py:3510)

**(2) Medida.** O laudo de 27/10 registrou 592 perguntas vivas, 157 barradas e quatro divergentes por tipo gravado. O col94 ficou fora dessas quatro. A hipótese nominal envolvendo a batida #129417 foi refutada pela leitura. (app/docs/RELATO-ARQUIVO.md:49730-49740)

Sonda por `pergunta_viva`, `_vizinha_mesmo_tipo`, `turnos_do_colab`, `dia_do_turno_da_batida` e acervo de alterações da batida. Colaboradores, dias e minutos atuais [nao medido]. (app/chamados/juizes.py:936, app/chamados/services/materializacao.py:96, app/ponto/turnos.py:1864,3084)

**(3) Saída existente.** Lista ao administrador para decisão documental sobre a batida. O corte proíbe escolher entre 18:54 e 19:01 pelo sistema. (app/docs/CORTES.md:576)

**(4) Dependência.** Saldo estrutural dos leitores do tipo deve ser confrontado com a entrada do juiz do dia e com PIRAMIDE-DOS-JUIZES. A autoridade do par já tem lei, L-087. (app/docs/LEIS.md:121, app/docs/BACKLOG.md:1943,2421)

**(5) Apetite.** Zero voltas para o laudo. Eventual residual comprovado tem proposta de uma volta por classe, nos leitores e escritores citados. Qualquer intervenção em gravado exportado exige !. (CLAUDE.md:193-195,277-281)

## 7. FOLHA-ENTRA-COM-DISPUTA-ABERTA

**(0) Viva, sem aval de construção.** Os cortes de 17/11 decidiram o predicado e autorizaram o juiz `pessoa_segura_a_folha_por_pergunta`. A construção depende de aval que cite a entrega do pré-desenho. (app/docs/BACKLOG.md:905, app/docs/CORTES.md:727-728)

**(1) O corte novo ainda falta no código.** `classificar_export` consulta os motivos de retenção associados à célula. A regra aprovada exige pergunta viva com ação de pessoa no dia da janela, mantendo a exceção da L-033. O PDF ainda tem sua guarda de disputa aberta. (app/folha/export.py:881,1098-1104,1334-1488, app/relatorios/pdf_espelho.py:812-826,851, app/docs/LEIS.md:83)

**(2) Medida.**

- 17/11 — 49 colaboradores entravam no TXT da comp11 com disputa dentro da janela, 39/8/2 por empresa. (app/docs/RELATO-ARQUIVO.md:45242)
- Medida intermediária pelo critério de perguntas identificou 70 pessoas que segurariam a comp11, 58/9/3 por empresa. O alcance pelo corte final [nao medido]. (app/docs/RELATO-ARQUIVO.md:45227)

Sonda por `janela_competencia`, `competencia_entregue`, `pergunta_viva`, dia da pergunta, tarefa C19 e `nao_retem_pela_pausa`, confrontando o retorno de `classificar_export` e os minutos das rubricas que sairiam no TXT. Dias e minutos atuais [nao medido]. (app/folha/export.py:47,670,881,1334, app/chamados/juizes.py:346,936, app/chamados/services/tarefa_do_dia.py:1274-1280)

**(3) Saída existente.** A conferência dos retidos possui lista e ações em `fora_da_folha`. O saldo é aplicar o predicado na porta do TXT. (app/folha/fora_da_folha.py:191,318, app/docs/CORTES.md:728)

**(4) Dependência.** FATIA DE O121, pelos leitores K2/K6 e pela semântica do TXT vigente. A tarefa C19 também consome a fila afetada pela ORDEM-CADASTRO-CELULA. (app/docs/CORTES.md:727-728,996-1010,1486, app/chamados/services/tarefa_do_dia.py:498)

**(5) Apetite.** Duas voltas propostas, juiz e RED, depois leitores TXT/PDF e selo. `chamados/juizes.py`, `tarefa_do_dia.py`, `folha/export.py`, `pdf_espelho.py` e testes. O corte alcança competência aberta. Alterar gravado exportado exige ! próprio. (app/docs/CORTES.md:727-728, CLAUDE.md:193-195)

## 8. SILENCIO-VENCIDO-VOLTA

**(0) Viva, interrompida.** A especificação está registrada para pouso conjunto com QUARENTENA-DO-COLAB. (app/docs/BACKLOG.md:928-929)

**(1) Ainda diverge.** `qs_na_fila` inclui o vencido. `particionar_verbos` pode classificá-lo em HISTORICO e a lista o omite. A janela do colaborador também possui filtro próprio de silêncio. (app/chamados/services/painel.py:158-190,312-332, app/chamados/services/verbos.py:45-51, app/chamados/services/janela_colab.py:69-72)

**(2) Medida.** Em 28/10 às 07:22, total da lista 2.957 contra 2.935 ativos, diferença líquida de 22. Eram 12 vencidos omitidos e 34 silenciados exibidos, com divergência em 13 de 34 recortes. Dos 12 vencidos, oito correspondiam a isentos. (app/docs/BACKLOG.md:928, app/docs/RELATO-ARQUIVO.md:49276-49278)

Sonda comparando os conjuntos de `qs_na_fila`, `particionar_verbos` e janela do colaborador no mesmo instante, estratificando vencidos, isentos e silenciados sem verbo. Agrupar pelo dia do fato. Colaboradores distintos, dias e minutos por competência [nao medido]. (app/chamados/juizes.py:177, app/chamados/services/painel.py:158, app/chamados/services/verbos.py:30)

**(3) Saída existente.** A fila, seus contadores e a lista do colaborador são os leitores a alinhar pela autoridade existente. (app/docs/CORTES.md:613, app/docs/LEIS.md:60,98)

**(4) Dependência.** FATIA DE QUARENTENA-DO-COLAB. O corte posterior contempla quarentena por período. Reconfirmar o alcance depois da K1 da ORDEM-CADASTRO-CELULA, que altera cobrança. (app/docs/CORTES.md:624-626,1486, app/docs/BACKLOG.md:929,2232)

**(5) Apetite.** Uma volta proposta junto da dona, em `verbos.py`, `painel.py`, `janela_colab.py` e selos. Sem intervenção proposta no motor, gravado exportado ou dados de escala/vínculo.

## 9. ATA-DEFASADA-COMP09

**(0) Refutada.** A hipótese original de 16 atas defasadas caiu em 01/11. O controle sem forçar identificou a classe COBPARC-ATA-DEFASADA-09, da qual saiu PAR-NAO-ADJACENTE. Esta foi encerrada em 23/12. (app/docs/BACKLOG.md:932,936,1378, app/docs/RELATO-ARQUIVO.md:47282-47284)

**(1) O gravado do caso estrutural está correto.** Col211, 03/09, tem 660 minutos gravados, conforme a regra. O recálculo atual produz 599. (app/docs/BACKLOG.md:1378)

**(2) Medidas.**

- 01/11 — diferença de 61 minutos no col211, ESTRUTURA. Col926, 60 minutos ligados ao bump, BATIDA. Três casos deixaram de reproduzir. (app/docs/RELATO-ARQUIVO.md:55043-55044)
- 23/12 às 08:34 — sete dias de seis pessoas em aberta, com diferença zero de minutos. Um dia exportado com gravado correto. (app/docs/BACKLOG.md:1378)

Sonda pelo recálculo somente leitura, sem forçar a impressão da ata, comparando gravado, devido e `InsumosDoDono.dono` por competência. (app/ponto/services/fechamento.py:654-682, app/ponto/management/commands/e6_oraculo.py:195-212)

**(3) Saída existente.** Lista ao DP e caso da V3-BATERIA, já encaminhados. (app/docs/BACKLOG.md:1378,1779)

**(4) Dependência.** V3-BATERIA recebe o caso pela regra L-110. (app/docs/LEIS.md:138, app/docs/BACKLOG.md:1779)

**(5) Apetite.** Zero voltas de construção. Fechar a linha original.

## 10. RECONCILIAR-SEM-GATILHO

**(0) Viva como saldo a medir.** O dono do disparo ainda precisa ser identificado pela causa. (app/docs/BACKLOG.md:943, app/docs/PROMPTS.md:3165)

**(1) O sistema já possui gatilhos e vigia.** Há reação à batida, à morte de filho e consumidor do outbox. A porta `reconciliaria` permite consultar a elegibilidade. (app/ponto/signals.py:245-255, app/chamados/signals.py:383-403, app/chamados/models.py:712-747, app/chamados/management/commands/reconciliar_chamados.py:6-14,46-102)

**(2) Medida.** Em 27/11 às 17:22 foi registrado o número de 112 chamados. Às 19:49, a sonda dos três vigias pela função real encontrou zero na empresa 2, comp11. O universo original dos 112 ficou desconhecido. (app/docs/RELATO-ARQUIVO.md:56771,56824)

Sonda pela mesma elegibilidade dos vigias e pelo `reconciliaria`, cruzando estado, premissa, evento e dia do fato. Colaboradores, dias e minutos atuais na frota [nao medido]. (app/chamados/reconciliador.py:1848-1930, app/chamados/models.py:712-716)

**(3) Saída existente.** Aproveitar o evento e o vigia existentes. A lista ao DP cabe quando a causa for decisão humana ou dado. (app/docs/PROMPTS.md:1875, app/docs/LEIS.md:97,124)

**(4) Dependência.** Se a causa remanescente for competência paga ou cobrança, integra ORDEM-CADASTRO-CELULA. A incidência dessa classe nos 112 está [nao verificado]. (app/docs/BACKLOG.md:2232,943)

**(5) Apetite.** Uma volta de leitura para nomear o dono e medir. Construção somente após apetite definido pela causa, nos sinais, reconciliador ou consumidor existente. (CLAUDE.md:262-281)

## 11. REJULGAR-61-COBPARC

**(0) Viva, espera !.** Obra própria reservada pelo aval de 08/11. (app/docs/BACKLOG.md:947, app/docs/RELATO-ARQUIVO.md:47373-47380)

**(1) O juiz atual existe.** `ausencia_explica_o_dia_inteiro` é utilizado pela materialização. O cartório preserva atas antigas pela impressão e pelo horizonte da regra. O saldo é o acervo anterior ao carimbo `sem_periodo`. (app/ponto/turnos.py:2807-2828, app/chamados/services/materializacao.py:77-87, app/ponto/services/cartorio.py:1657-1694, app/docs/LEIS.md:147)

**(2) Medida.** Em 08/11 às 11:04, 61 atas:

| Situação | Atas | Competências |
|---|---:|---|
| Entregue | 55 | Emp2 08/09 e emp3/4 09 de 2026 |
| Trancada | 6 | Emp3/4 08 de 2026 |

Fonte: app/docs/BACKLOG.md:947, app/docs/RELATO-ARQUIVO.md:47380. Colaboradores distintos, dias distintos e minutos [nao medido].

Sonda mínima, ler as atas sem carimbo, confrontar o juiz de ausência com o veredito gravado, classificar K6/K4 e calcular a diferença devida em minutos por competência, integralmente em leitura. (app/ponto/turnos.py:2807, app/folha/export.py:670, app/ponto/services/fechamento.py:654-682,1857)

**(3) Saída existente.** Lista nominal à Pauta DP, com os dois números. A porta de competência exportada já existe. (app/ponto/services/regen_exportada.py:79-90,186-203, app/docs/LEIS.md:160-161)

**(4) Dependência.** O121 e ORDEM-CADASTRO-CELULA alteram entradas relacionadas à entrega e cobrança. A medida deve distinguir esses efeitos do rejulgamento das atas antigas. (app/docs/BACKLOG.md:1414-1416,2232)

**(5) Apetite.** Uma volta de leitura para apresentar a lista ao Ronald. Eventual correção de acervo terá teto próprio. Toca potencialmente gravado exportado, portanto exige !. (app/docs/BACKLOG.md:947, CLAUDE.md:193-195,277-281)

## 12. CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA

**(0) Fechada sem obra.** Decisão registrada em 13/12 às 23:02. (app/docs/BACKLOG.md:954, app/docs/RELATO.md:10050)

**(1) 

[truncado em 20000 de 23887 caracteres]

## 23/12 14:28 · sessao a2116d5fc60e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: desenho no papel pelo Opus verificador | onde: app/docs/CORTES.md:1114

## 1. Conferência dos cortes e leis

**Zero bloqueios.**

- **Moratória.** A regra continua viva: «Moratoria de instrumento segue» (`.claude/skills/fila-e-dossie/SKILL.md:29`). O aval autoriza estudo e desenho escrito, compatíveis com ela (`x_1_aval.txt:1,9`).
- **CONTRATO-DE-INSTRUMENTO.** Continua exigível antes de eventual construção: «CONTRATO de 5 linhas no RELATO (quem chama, quem espera, falha/limite, medida, quem desliga), mandado UMA vez ao Codex» (`.claude/skills/fila-e-dossie/SKILL.md:36`). O contrato em quatro pontos é material para decisão.
- **Quem lê.** O CODEX item 2 de `CLAUDE.md:325-340` está emendado pelo corte vigente até 26/12 18:58: «Passa a agente Opus verificador [...] so a leitura que nao alimenta portao» (`app/docs/CORTES.md:1112-1116`). A conferência do aval continua com o Codex.
- **Escopo e ordem.** Os cortes anteriores exigem registro de todo job, fixam a medida dos 42% e subordinam o orquestrador ao pouso do registro (`app/docs/CORTES.md:821,830,1351`). O x_1 pede alternativas para decisão posterior do Ronald (`x_1_aval.txt:10`). Permanecem aplicáveis as proibições relativas à política, à pétrea e à troca do wrapper (`app/docs/CORTES.md:1352`).

## 2. Referências

| Referência | Conferência |
|---|---|
| RELATO 11:53 | Confirmado: «ENCERRA sem pouso e sai do comboio; a fatia b nao abre» (`app/docs/RELATO.md:1596`). |
| a11 e a15b | 10 e 10. «o laudo anterior (a11) tambem tinha 10» (`app/docs/RELATO.md:3100,5007`). |
| a16d1 a 3 | 5 + 6 + 7 = 18 bloqueios, correspondentes a 14 defeitos após deduplicação (`app/docs/RELATO.md:1385-1397`). |
| u1 a u3 | 8 + 5 + 9 = 22 bloqueios (`app/docs/RELATO.md:1596-1598`). |
| Verde por sinal | Confirmado na a11: «TERM apos comando verde, trap ve 0, processo sai 143» (`app/docs/RELATO.md:5007`). Repetição específica na u2 [nao verificado]. |
| mapa_runner | Entrega registrada, com 2.132 linhas de mecânica (`app/docs/RELATO.md:14961`). Conteúdo integral [nao verificado]. |
| RUNNER-REGISTRO-DO-JOB | Existe e corresponde ao x_2: «identidade, declaracao imutavel [...] estados reservado -> rodando -> terminado» (`app/docs/CORTES.md:821`). |
| ea800fac7 | Referência confirmada: «volta verde em ea800fac7» (`app/docs/RELATO.md:1584`). Árvore efetiva [nao verificado]. |
| 2.376 linhas, 1.196 de teste | [nao verificado]. | [nao verificado]

**Fila:** a sequência 10, 10, 18, 22 está correta como soma de bloqueios dos laudos. Houve estabilidade na segunda volta e repetições na terceira (`app/docs/RELATO.md:3100,1397`). Os oito laudos integrais e a colagem das 14:18 [nao verificado].

## 3. Unidade transitória

**Cabe no aval.** Há precedente no próprio código: «unit transitoria do systemd --user» (`bin/tests/test_codex_estado_evento.sh:99-106`).

A execução dos comandos inofensivos está expressamente autorizada no anexo (`x_1_aval.txt:3,9`), respeitando as cercas da VM (`.claude/skills/infra-operacional/SKILL.md:14`) e a exclusividade da bateria de host, restabelecida às 11:36 (`app/docs/RELATO.md:1587`).

Disponibilidade e comportamento efetivo do systemd na VM [nao verificado]. Nenhuma prova foi executada nesta conferência.

## 23/12 14:27 · sessao 647e862b7519 · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutante | onde: bin/tests/test_pista_admissao.sh:249

**Cura**

- `saiu()` passa a retornar `True` também diante de `ProcessLookupError` (`bin/tests/test_pista_admissao.sh:249`).
- `encerra()` já trata essa exceção (`bin/tests/test_pista_admissao.sh:282`).
- Preservadas as verificações de identidade em `mata()` (258), do comando pai (39) e dos descritores (158, 928). Nenhum outro leitor com a semântica de saída foi encontrado.

**Verificação local**

- RED na base — `caso24`, rc 1 por `ProcessLookupError`.
- Cópia corrigida — `OK caso24`, rc 0.
- Caso de origem — `OK caso18`, rc 0.
- `bash -n` — rc 0.

O `caso24` verifica tanto o dono vivo quanto o ESRCH injetado, sem espera (`bin/tests/test_pista_admissao.sh:1079-1107`). Bateria host completa [nao verificado].

**Mutante**

```diff
--- a/bin/tests/test_pista_admissao.sh
+++ b/bin/tests/test_pista_admissao.sh
@@ -246,6 +246,6 @@
             try:
                 stat = Path(f"/proc/{pid}/stat").read_text().rsplit(")", 1)[1].split()
                 return stat[0] == "Z" or stat[19] != self.dono(id)[2]
-            except (FileNotFoundError, ProcessLookupError):
+            except FileNotFoundError:
                 return True
         ate(saiu, "saida do executor")
```

Mutante executado em memória, morto pelo `caso24` com rc 1 e `ProcessLookupError` (`bin/tests/test_pista_admissao.sh:1094`).

LEI-AKITA: origem=bin/tests/test_pista_admissao.sh:249, testemunha=bin/tests/test_pista_admissao.sh:282, RED=caso24 (1079), quem-mais-le=bin/suite_impacto_host.sh:20, juizes novos=0, padrao=n/a (instrumento).

## 23/12 14:26 · sessao bf18d05849fa · - · - · origem=Ronald (tmux)

### RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

- **Viva como aviso.** A entrada de 13/12 determina saída simples. Os bloqueios LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA pousaram em 14/12 às 23:17. `app/docs/BACKLOG.md:833,2531,2709`
- O veto já consulta `ausencias_sobrepostas` e `linha_que_veta`. A criação informa tipo e período, a edição informa número, tipo e data inicial. Ainda faltam fatos e ações exigidos pelo corte, sobretudo status e documento. `app/ponto/turnos.py:2946`, `app/ponto/precedencia.py:166`, `app/ponto/services/ausencia.py:575,622,819`, `app/docs/CORTES.md:616`, `app/docs/LEIS.md:60`
- O aviso existente recebe `str(e)` nas três portas. Basta completar a apresentação pela autoridade existente. `app/ponto/views.py:2603,2852,3046`
- Sonda proposta: tentativas recusadas, juiz plural por período e `linha_que_veta`, agrupamento por colaborador, dias de interseção e competência. Persistência das tentativas [nao verificado]. Caso col298, #5209/#5210 registrado, frota e minutos [nao medido]. `app/docs/BACKLOG.md:833`
- Uma volta proposta, em `ponto/services/ausencia.py`, `ponto/views.py`, templates e selo. Sem alteração de juiz ou necessidade de `!`. `app/docs/CORTES.md:616`, `CLAUDE.md:193,270`

### O148-EDITAR

- **Viva como complemento O148/O152.** O corte de 20/11 13:30 resolveu a lei da versão com vigência. Falta aval próprio para construção. `app/docs/CORTES.md:753`, `app/docs/PROMPTS.md:2698`, `app/docs/RELATO.md:17059`
- A edição atual grava a definição no lugar, preservando a foto passada na sincronização futura. O modelo não tem versão/vigência e `FolgaDia.calendario_origem` usa `SET_NULL`. `app/escala/folgas.py:799,833`, `app/escala/models.py:1692,1748`
- A lista já mostra quantidade e nomes de colaboradores vinculados. A caixa de vínculo mostra somente nome do calendário. O filtro universal existe em `/escala/tipos/`. `app/escala/views.py:519`, `app/templates/escala/folga_calendarios_lista.html:33`, `app/templates/colaboradores/partials/painel_vinculo.html:204`, `app/templates/escala/tipos_lista.html:71`
- Sonda proposta: `vinculos_com_calendario_no_mes`, `datas_que_o_calendario_manda`, `divergencia_foto_x_calendario`, fotos materializadas e rubricas DiaPago agrupadas por competência. Impacto da versão [nao medido]. A medida de 16/11 de 62 calendários só com grade de 31 dias, 32 em uso e 37 vínculos refere-se à grade vazia. `app/escala/folgas.py:43,59,169`, `app/ponto/models.py:321`, `app/docs/BACKLOG.md:839`
- Duas voltas propostas, versão/arquivamento e UI/filtro. Arquivos de modelos, migração, folgas, views, URLs e templates. A sincronização consome a entrada de célula em ORDEM-CADASTRO-CELULA e a guarda de competência da O121, e mexe em cadastro de escala/vínculo, exigindo `!`. `app/escala/folgas.py:833`, `app/docs/BACKLOG.md:2232`, `CLAUDE.md:193`

### CHAMADO-PRESO-CLASSE-PORTAS-2611

- **Viva como fatia da ESCRITOR-UNICO-DE-CHAMADO.** A classe de órfãs da regeneração tem encaminhamento posterior para saneamento. `app/docs/BACKLOG.md:854,855,2936`, `app/docs/PROMPTS.md:3023`
- Medida de 24/11, Resolver oferecido em 1/6 dos chamados. Três requerem mesa do admin, dois pertencem à classe regeneração, nenhum fecha por script. A medida de 20/12 da classe regeneração corresponde a 54 perguntas, 9 colaboradores e zero em exportada. `app/docs/RELATO.md:16429,16430,16437`, `app/docs/BACKLOG.md:2936`
- Corrigir chama validar e só responde sucesso quando retorna `ok`. Validar relê sob trava e materializa pelo escritor canônico. Resolver simula e registra as batidas ou recusa. Reincidência nominal dos quatro defeitos de 26/11 [nao verificado]. `app/chamados/services/acoes_disputa.py:451`, `app/chamados/services/validacao.py:708,872`, `app/chamados/services/materializacao.py:2171`, `app/ponto/services/veredito_celula.py:494,559`
- Sonda proposta: `resolver_dia_oferecido_nas_datas`, `simular_trabalhou`, `pergunta_viva`, `estado_aplicacao_pergunta`, batidas e rubricas DiaPago por dia e competência. Minutos [nao medido]. `app/colaboradores/services/calendario.py:293`, `app/ponto/services/veredito_celula.py:27,388`, `app/chamados/juizes.py:936`, `app/chamados/services/materializacao.py:983`, `app/ponto/services/fechamento.py:2004`
- A mesa existente resolve os casos de mérito. Residual estrutural demonstrado integra a dona, com atenção à porta compartilhada com FOLGA-TRABALHADA-RESOLVE e à regeneração/guarda da ORDEM-CADASTRO-CELULA e O121. Zero voltas para lista, uma proposta para residual comprovado, nos serviços de contexto, reconciliador, materialização, validação ou Resolver e selos. `app/docs/BACKLOG.md:854,1165,2232`, `app/chamados/services/contexto.py:108`, `app/docs/LEIS.md:65,124,143`, `CLAUDE.md:270`

### FECHO-NAO-PROTESTA-UMA-UNIDADE

- **Encerrada por absorção na DST-L2-JZ1.** C6 e C7 pousaram em 19/11. `app/docs/BACKLOG.md:2454,2516,2517`, `app/docs/RELATO-ARQUIVO.md:44577`, `app/docs/RELATO.md:18232`
- Os dois fechos crus usam o mesmo escritor de rejeição, dentro da transação, como o reconciliador. O vínculo é consultado por origem ou ponteiro, excluindo a justificativa em aprovação. O D4 só contabiliza pendente nascida depois do fecho. `app/ponto/services/cartorio.py:1146,1877`, `app/chamados/reconciliador.py:647`, `app/ponto/services/justificativa.py:501,575,640`
- Medida de 19/11 00:26, 37 pares com ponteiro igual à origem, D4a/D4b zero. Ensaio c3 registrou dinheiro zero. `app/docs/RELATO-ARQUIVO.md:44691,44648`
- Sonda proposta: cartório `julgar_colab` com `apply_=False`, `pendentes_do_vinculo` e contador D4, agregando por competência. Minutos atuais [nao medido]. `app/ponto/services/cartorio.py:1015`, `app/ponto/services/justificativa.py:501,640`
- **FECHAR**, zero voltas ou arquivos novos. Os selos cobrem ponteiro, origem, fecho imediato, adiado e pendente posterior. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:149,157,244,299,394`



## 23/12 14:26 · sessao 66b0814b7b4a · - · - · origem=Ronald (tmux)

- **AUSENCIA-EFEITO-PELO-ESTADO — JA FAZ.** Fechada em 17/11, conforme BACKLOG.md:864. Coluna, filtros e contadores obedecem ao veredito do registro, incluindo rejeitada = SEM EFEITO (dia_decidido.py:84,512-540, ponto/views.py:2250-2309,2340, templates/ponto/ausencias.html:161). Zero voltas.
- **LAUDO-COL94-1610 — LISTA AO DP e saldos das classes 8/9.** O laudo de 27/10 refutou conflito de tipo no caso nominal e encontrou quatro perguntas divergentes na frota de 592. A guarda continua lendo tipo gravado (materializacao.py:96-128), assim como a regularização (regularizacao.py:45-63). O escritor usa a porta `anotar`, ainda capaz de alterar timestamp (regularizacao_ext.py:145-169, registro_batida.py:304-305). Medição histórica e encaminhamentos em RELATO-ARQUIVO.md:49730-49740, CORTES.md:576 e BACKLOG.md:824. O admin tem porta de retratação (ponto/views.py:3510). Impacto atual [nao medido].
- **FOLHA-ENTRA-COM-DISPUTA-ABERTA — FATIA DE O121.** Viva, aguardando aval de construção (BACKLOG.md:905, CORTES.md:727-728). O export ainda julga retenção pela célula (folha/export.py:1098-1104,1429-1488), enquanto o corte exige pergunta viva com ação de pessoa, respeitada L-033. Medição de 17/11 registrou 49 pessoas na comp11 pelo critério anterior e 70 pelo critério intermediário (RELATO-ARQUIVO.md:45227,45242). Dias e minutos pelo corte final [nao medido]. Teto proposto de duas voltas, condicionado ao aval.
- **SILENCIO-VENCIDO-VOLTA — FATIA DE QUARENTENA-DO-COLAB.** Interrompida, com pouso conjunto previsto em BACKLOG.md:928-929. Juiz da fila inclui vencidos, lista os esconde (painel.py:158-190, verbos.py:45-51, janela_colab.py:69-72). Em 28/10, 12 chamados vencidos, oito de isentos, e divergência de 22 no contador (RELATO-ARQUIVO.md:49276-49278, BACKLOG.md:928). Colabs, dias e minutos atuais [nao medido]. Uma volta proposta junto à dona, após remedição. [nao verificado]

## 23/12 14:26 · sessao 2a795558d537 · - · - · origem=Ronald (tmux)

- **ATA-DEFASADA-COMP09 — não, FECHAR.** Refutada em 01/11, substituída pelo diagnóstico COBPARC-ATA-DEFASADA-09, que encontrou o defeito PAR-NAO-ADJACENTE. Em 23/12, este encerrou sem pouso, com 6 colabs/7 dias/0 minutos em aberta e um dia exportado cujo gravado correto é 660 minutos. O caso segue à lista DP e à V3-BATERIA. BACKLOG.md:932,936,1378,1779; RELATO-ARQUIVO.md:55024,55043-55044,47282-47284. Sonda mínima: `recalcular_fechamento_mes(somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)` e `InsumosDoDono.dono` por competência/dia, comparando gravado e devido. `fechamento.py:654-682`, `e6_oraculo.py:195-212`. Zero voltas de construção. L-099/L-113/L-124, LEIS.md:124,147,160-161. [nao verificado]

- **RECONCILIAR-SEM-GATILHO — sim, FATIA do dono do gatilho, a identificar pela medida.** Em 27/11, registro de 112 chamados. Na mesma data, a sonda dos três vigias pela função real encontrou zero na empresa 2, comp11, e não identificou o universo original dos 112. Colabs/dias/minutos restantes [nao medido]. BACKLOG.md:943; PROMPTS.md:3165; RELATO-ARQUIVO.md:56771,56824. Existe juiz de reconciliação acionado por batida, filho morto e consumidor do outbox. `ponto/signals.py:245-255`, `chamados/signals.py:383-403`, `chamados/reconciliador.py:1848-1930`. Sonda mínima reaproveita `reconciliar_chamados.py:46-102` e `ChamadoColaborador.reconciliaria` (`models.py:712-716`), por classe, dia de fato e competência, juntando valores lavrados. Uma volta de leitura, teto da construção após medida. Lei de evento/vigia existente, PROMPTS.md:1875. Dependência da ORDEM-CADASTRO-CELULA se a causa for cobrança/competência paga [nao verificado].

- **REJULGAR-61-COBPARC — sim, ESPERA !.** Corte de 08/11 reservou obra própria, 55 atas entregues e 6 trancadas, e autorização nominal pendente. BACKLOG.md:947; PROMPTS.md:1984; RELATO.md:17585-17590. Colabs e minutos [nao medido]. Juiz atual `ausencia_explica_o_dia_inteiro` em `ponto/turnos.py:2807-2828`, leitor `chamados/services/materializacao.py:77-87`, impressão e pulo `cartorio.py:1657-1694`. Sonda de leitura das atas sem carimbo, resultado do juiz real, diferenças em minutos, K6 `folha/export.py:670`/K4 `fechamento.py:1857`. Uma volta para lista DP. Eventual retificação nominal pela porta `regen_exportada.py:186-203`, após autorização. O121 e ORDEM-CADASTRO-CELULA afetam as entradas de entrega/cobrança. L-124/L-113, LEIS.md:147,160-161.

- **CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA — não, FECHAR.** Encerrada sem obra em 13/12 23:02, após medir 11 pessoas/96 dias de dezembro às 22:57. Lavrar ESTRUTURA mudaria rótulo e contagem, sem ação nova demonstrada. Minutos [nao medido], dinheiro exportado [nao verificado]. BACKLOG.md:954; RELATO.md:10041-10050. O universo da lavra depende de batida (`cxr_na_lista.py:68-77`), a cobertura faltante retorna None (`:165-181`), o leitor sem motor conserva a ausência de resposta (`e6_oraculo.py:195-212`), e a lista a consome (`cadastro_realidade.py:206-241`). Sonda mínima: cruzar dias do `vigia_fio.censo_alcance` (`:524`) com cobertura lavrada e `InsumosDoDono.dono` fora do request, estratificar por competência e confrontar DiaPago/ata. Zero voltas de construção; caso comprovado novo passaria à entrada da dona CXR-TELA-LE-O-MOTOR, já pousada (BACKLOG.md:944). L-040/L-099, LEIS.md:90,124.

## 23/12 14:26 · sessao cfb3ad03ad8a · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suite e mutantes, opus verificar diff | onde: app/chamados/tests/test_e4_backfill.py:214

**D-1 — Patch aplicado integralmente.** Os três hashes resultantes coincidem com `x_1`. [nao verificado]

| Arquivo:linha | Hash |
|---|---|
| app/chamados/tests/test_e4_backfill.py:214 | `bf64ab2fc` |
| app/ponto/tests/test_feriado_guarda_c11n.py:221 | `424872ca0` |
| bin/sombra_regras_pessoais.py:107 | `83d4a8575` |

**D-2 — Provas preservadas.**

- K6 consultado antes do primeiro `update_tipo` e entrega bloqueando a atualização. `app/ponto/tests/test_feriado_guarda_c11n.py:229-239`.
- Entrega externa visível somente após gravar e reler a reversão. Preservadas as verificações de ausência de escrita, estado final, hash e conteúdo. `app/chamados/tests/test_e4_backfill.py:221-270`.

**D-2b — Inventário pessoal.** Somente os dois motivos casam com `PADRAO_PESSOAL`. `marcado_por_id` e `desfeito_por_id` identificam indiretamente os usuários responsáveis pelos atos de auditoria. Os demais campos são identificadores, datas e estado da competência. `app/folha/migrations/0014_competenciapagaforadosistema.py:61-83`, `bin/sombra_regras_pessoais.py:163-166`.

**D-3 — Outros dublês.** Nenhum outro identificado com assinatura incompatível no caminho do marco. Há assinaturas restritas em consumidores que consultam K6 diretamente, como:

- `app/folha/tests/test_he_retem_so_o_colab.py:437` → `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:45`.
- `app/folha/tests/test_porta_sem_beco.py:363` → `app/ponto/services/he_pendente_lavrado.py:344`.
- `app/chamados/tests/test_e1_v5_portas_backfill.py:279` → `app/chamados/management/commands/backfill_decisoes_pergunta.py:505`.

Cobertura dinâmica dos demais caminhos [nao verificado].

**RED e mutantes.**

- Retirar `exportacoes` das assinaturas e repasses reproduz os dois `TypeError` de `x_2`. `app/folha/services/competencia_paga.py:58`.
- Antecipar a atualização do tipo à consulta K6 deve derrubar a asserção de ordem. `app/ponto/tests/test_feriado_guarda_c11n.py:231`.
- O mutante existente `ato_ignora_entrega` substitui a consulta da guarda por `False`. `app/chamados/tests/e4b_c4_verificar.py:34-37`.
- Retirar a entrada do inventário reproduz o RC 1 de `x_3`. O anexo registra RC 0 após a inclusão. `bin/sombra_regras_pessoais.py:107`.

Suíte e execução dos mutantes nesta cópia [nao verificado], conforme proibição expressa. [nao verificado]

## 23/12 14:26 · sessao a03a116c307f · - · - · origem=Ronald (tmux)

- A justificativa aprovada dispensa a cobrança de marcos em dia de trabalho, preservando o `tipo_dia`. A ata grava a dispensa e o leitor transporta o fato. `app/escala/utils.py:1317-1324,1386-1391`, `app/ponto/services/cartorio.py:881-894`, `app/escala/services/leitor_celula.py:134-145,577-578`.
- O fechamento chama `por_dia_da_grade`, que só abona dias classificados como ausência abonada. Assim, uma justificativa sem ausência coexistente produz abono zero nos três casos de realizado. Uma ausência abonada coexistente paga `previsto - min(realizado, previsto)`. `app/ponto/services/dia_pago.py:386-421`, `app/ponto/services/fechamento.py:1304-1305,1338-1342`.
- A sonda pode aproveitar `aut.celulas` de `autoridade_do_periodo` e chamar `grade_da_celula(col, ini, fim, celulas={d: c for (_, d), c in aut.celulas.items()})`. A grade fornece realizado bruto, inclusive turnos anteriores do mesmo dia. Não fornecer `aut.escalas` ao leitor porque a lista é janelada e o contrato exige lista completa. `app/ponto/services/espelho.py:1108-1117,1151-1158,1262-1264`, `app/escala/services/leitor_celula.py:494-508,541-559`, `app/ponto/turnos.py:690-754`.
- O desconto por falta vem de `folha.export.minutos_de_falta_por_dia`. Atraso vem de `credito_parcial.atraso_por_dia` com `abater_no_proprio_dia` aplicado ao próprio dia. Saída antecipada é a soma dos períodos normais do dia, mediante `resultado.dia_da_jornada`. `app/ponto/services/fechamento.py:1181-1183,1279-1288`, `app/ponto/services/dia_pago.py:184-197,280-310`.
- O espelho inicialmente usa abono do motor e parcial, depois recebe os totais da folha ou lavratura. `app/ponto/services/espelho.py:1353-1359,1372-1379`, `app/relatorios/cartao_pela_celula.py:354-386,111,179`.
- `competencia_entregue(empresa_id, mes, ano)` decide se há TXT vigente. O abono integra o mensal e a prontidão, enquanto o TXT emite desconto de atraso e saída antecipada em 8069 e falta decidida em 8792. Diferença efetivamente entregue depende do gravado e dos eventos publicados. `app/folha/export.py:670-708,400-416,845-857,1254-1258`.
- A saída existente para exportada é `pauta_pago_x_devido_exportada`, com lista fechada, gravado versus devido e hash preservado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:1-32`.

## 23/12 14:26 · sessao 3b6e7e5088a8 · - · - · origem=Ronald (tmux)

- **Origem:** a justificativa aprovada dispensa os marcos e marca `justificado=True`, conservando `tipo_dia='trabalho'`. O cartório carimba as dispensas e o leitor transporta a informação. `app/escala/utils.py:1317`, `app/escala/utils.py:1386`, `app/ponto/services/cartorio.py:883`, `app/escala/services/leitor_celula.py:575`.
- **Pagamento atual:** `por_dia_da_grade` abona somente dias classificados como ausência com efeito ABONA ou ata legada. Dia de trabalho justificado recebe zero abono, mesmo com realizado zero ou inferior ao previsto. `app/ponto/services/dia_pago.py:386`.
- **Motor:** em dia previsto justificado, sem período normal trabalhado, contabiliza o previsto inteiro em `horas_abono`. Com qualquer período normal, contabiliza zero abono. A justificativa exclui o dia da lista de faltas injustificadas usada para DSR. `app/ponto/motor_calculo_v2.py:3023`.
- **Descontos:** o teto zera pontualidade para ausência de dia inteiro, enquanto a justificativa isolada recebe os tetos ordinários. `app/ponto/motor_calculo_v2.py:1244`. O fechamento calcula falta decidida pela função `minutos_de_falta_por_dia` e atraso abatido pelo crédito parcial do próprio dia. `app/ponto/services/fechamento.py:1181`, `app/ponto/services/fechamento.py:1279`.
- **Espelho:** inicialmente utiliza o resultado do motor. O resumo da competência recebe os totais do fechamento lido ou do DiaPago, quando disponíveis. `app/ponto/services/espelho.py:1353`, `app/ponto/services/espelho.py:1372`, `app/relatorios/cartao_pela_celula.py:111`, `app/relatorios/cartao_pela_celula.py:179`, `app/relatorios/cartao_pela_celula.py:353`.
- **Sonda:** uma chamada de `autoridade_do_periodo` por colaborador/competência, passando seu mapa de células convertido para chaves `date` a `grade_da_celula`, seguida de `por_dia_da_grade`. Utilize `minutos_realizados` da grade sem o cap dos mapas. O juiz soma todos os turnos do dia e declara zero quando nenhum turno é encontrado. `app/ponto/services/espelho.py:1262`, `app/escala/services/leitor_celula.py:494`, `app/ponto/services/dia_pago.py:409`, `app/ponto/turnos.py:702`, `app/ponto/turnos.py:754`, `app/escala/utils.py:2246`.
- **DSR:** ler `resultado.semanas_dsr_perdido` e contar separadamente as segundas-feiras únicas das datas justificadas presentes em `resultado.datas_falta`. O total real soma os resultados por fatia. `app/ponto/services/fechamento.py:120`, `app/ponto/services/fechamento.py:437`, `app/ponto/motor_calculo_v2.py:3028`.
- **Entrega:** `competencia_entregue(empresa_id, mes, ano)` é o juiz. O TXT não emite rubrica de abono, mas emite atraso e antecipada unidos na rubrica 8069. Divergência de abono em competência entregue não prova erro monetário no TXT. `app/folha/export.py:670`, `app/folha/export.py:453`. Valores efetivamente entregues [nao verificado].

## 23/12 14:26 · sessao e2598eca329d · O121 · verificador · origem=Code

RESUMO: verde | proximo: despachar a volta extra unica dos 4 pontos; se cair, encerrar a fatia | onde: CLAUDE.md:214 [nao verificado]

## 1. Compatibilidade do aval com a lei viva

**Verde.** A autorização expressa do Ronald resolve a restrição de apetite apontada pelo LAÇO. [nao verificado]

- Regra vigente — “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar”. `CLAUDE.md:280`.
- Autoridade para a exceção — “`corte Ronald` (decisao do proprio Ronald) ou `!` dele, que valem como ordem nos seus limites”. `CLAUDE.md:214`.
- Resposta literal — “opcao (a), mais uma volta so dos 4 pontos; se cair, encerra”. `x_1_aval.txt:1`, resposta ao `PAREI !` de `x_2_pergunta.txt:1`.
- Precedente — “e excecao ao teto de 2 voltas de verificador so para esta volta”. `app/docs/CORTES.md:1241`.

Continuam exigíveis os demais portões, inclusive suite inteira e opus final. A terceira volta Codex também exige o escalonamento ao opus previsto no rito. `CLAUDE.md:175-178`, `.claude/skills/cura-e-selos/SKILL.md:50-52`.

## 2. Correspondência entre pergunta e brief

**Verde.** Os quatro pontos correspondem ao escopo autorizado. [nao verificado]

| Ponto da pergunta | Trecho literal do brief | Conferência |
|---|---|---|
| Derivação de dia | “a contagem fica em 45” | D-1 e D-2. Catraca preservada. `x_3_brief.md:17-18`, `app/core/tests/test_medida_turno_do_par.py:140` |
| Vigência do vínculo | “Nada de comparar data_inicio e data_fim em ponto/turnos.py” | D-3. Autoridade existente preservada. `x_3_brief.md:19`, `app/escala/alimentacao.py:213-236` |
| Asserção desatualizada | “E a unica assercao existente que muda” | D-4. Escopo correspondente. `x_3_brief.md:20`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:117` |
| Leitura antecipada das folgas | “Falha nessa leitura responde igual com e sem a carga” | D-5. Responde diretamente ao bloqueio anterior. `x_3_brief.md:21`, `x_5_verificador.md:5` |

Os RED, mutantes e limites de consulta são provas dos próprios quatro pontos. D-6 exclui expressamente os demais achados. `x_3_brief.md:22-29`, `CLAUDE.md:24-25`, `CLAUDE.md:177-178`.

## 3. Caminho sugerido na D-1

**Verde.** Consumir o envelope calculado pelo carregador existente constitui alimentação do mesmo juiz. [nao verificado]

O trecho que decide está em `app/ponto/turnos.py:3201-3214`:

```python
dias_civis = {b.pk: data_local(b.timestamp) for b in batidas}
```

O próprio carregador calcula os extremos e forma:

```python
envelope = (frozenset(cids), carga_ini, carga_fim)
```

A resposta sobre o dia continua sendo produzida por `_dia_das_batidas_puro`, depois do julgamento dos turnos. `app/ponto/turnos.py:3238-3240`.

D-1 permite reutilizar os limites já calculados, respeitando a L-002 e a proibição de juiz novo. `app/docs/LEIS.md:60`, `CLAUDE.md:74-76`, `x_3_brief.md:17,37`.

## Fila

- **Precisão do envelope.** As células usam `carga_fim`, enquanto os vínculos candidatos usam `fim_carga`, acrescidos das geradoras. D-2 exige preservar essa distinção. `app/ponto/turnos.py:3212-3216,3229-3231`.
- **Precisão da D-5.** A consulta histórica é dispensada quando `vinculos` está vazio. A foto do vínculo ativo e as geradoras declaradas pelas células também integram o comportamento anterior. `app/ponto/precedencia.py:380-397`, `app/colaboradores/services/calendario.py:531,730-743`.
- **Referências trocadas.** O quarto bloqueio e as duas filas vêm de x_5. O placar dos nove vermelhos vem de x_2. `x_5_verificador.md:5,11`, `x_2_pergunta.txt:1`, `x_3_brief.md:10,22,28`.

## [nao verificado]

A cópia disponível apresenta a assinatura de `CargaDaJanela` sem `historico_ensaio` e outra função na linha 3400. A implementação descrita nos anexos corresponde a outra revisão. `app/ponto/turnos.py:3318,3400`.

Viabilidade do alargamento único, RED, mutantes, suite, Ruff, quantidade de consultas e ganho de desempenho na frota [nao verificado]. A medida do caso de origem permanece portão até o pouso. `CLAUDE.md:46-49`. [nao verificado]

## 23/12 14:25 · sessao 0a099b44a606 · - · - · origem=Ronald (tmux)

- Regra vigente: `app/docs/CORTES.md:693`, `app/docs/LEIS.md:442`, `app/docs/PROMPTS.md:2302`, `app/docs/BACKLOG.md:791`. Em `PROMPTS.md:2312`, Ronald reafirma `max(0, previsto - trabalhado)` e mantém a porta de HE existente. Os registros posteriores tratam de desenho e medição, sem mudança dessa regra (`PROMPTS.md:2315,2400`, `BACKLOG.md:2570`).
- Limiar: dez colaboradores ou dinheiro errado exportado. Abaixo desse limite, cadastro ou lista DP. Proposta de teto expressa e dependências obrigatórias na entrada da obra (`CLAUDE.md:250–289`).
- Caso HJ-093 registrado em `BACKLOG.md:816`, com 24 dias de 22 colaboradores em outubro/empresa 2. Exportação [nao verificado].
- Motor exige novo `!`. `BACKLOG.md:3508` informa que o aval anterior foi gasto em `86c1d70ef`. Regra de pouso exige DIFF e exportada intacta (`CORTES.md:693`, `BACKLOG.md:2570`).
- O121 altera portas administrativas e preserva o juiz de exportação para relatórios e atos em lote (`CORTES.md:996–1010`). Juiz real `app/folha/export.py:670–708`.
- K1 reduzida à cobrança e marco (`LEIS.md:647`, `BACKLOG.md:2232`). Folga trabalhada muda a entrada do dia pela decisão administrativa (`BACKLOG.md:1165`). A Pirâmide rege composição e migração dos juízes (`CORTES.md:928,970`). A bateria V3 recebe casos pela regra (`BACKLOG.md:1779`, `CORTES.md:555`).
- A saída existente para entregue é Pauta DP com pago e devido, por lista fechada, com comando dry por padrão (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:5–32`). O «pago» desse comando é o gravado atual, conforme `:53–57`. Pagamento histórico efetivo [nao verificado].

_6832 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
