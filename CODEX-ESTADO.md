# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 17:39** · publicado em **30/12/2026 17:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 17:39 · sessao be0ec961210a · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED e suíte | onde: app/ponto/tests/test_o10d_troca_na_tela.py:48

**Diff entregue na cópia.** Uma linha acrescentada e sete removidas, dentro do teto.

- **D-1:** `montar_cadastro` cria E TROCA com CNPJ `02558157000162`. `app/ponto/tests/test_o10d_troca_na_tela.py:48`
- **D-2:** Removido o `setUpTestData` redundante. `app/core/tests/test_smoke_resolver_portas.py:1087`
- **D-3:** Nenhuma dependência da empresa escondida ou colisão de CNPJ encontrada nos herdeiros. O teste com outra empresa usa CNPJ distinto. `app/ponto/tests/test_o10d_troca_na_tela.py:540`
- **D-4:** Diff restrito aos dois arquivos autorizados. Os erros esperados permanecem como definidos em `app/core/tests/test_smoke_resolver_lista.py:689`.

**Oito classes herdeiras de `TrocaNaTelaBase`**

- `CasoDeOrigem`, `Recusas`, `Desfazer`, `QuemUsa`, `Entradas` — `app/ponto/tests/test_o10d_troca_na_tela.py:161`, `:263`, `:349`, `:462`, `:563`.
- `AvisoTrocaTest` — `app/chamados/tests/test_avisos_resolver.py:335`.
- `TrocaResolverPortasTest` — `app/core/tests/test_smoke_resolver_portas.py:1087`.
- `TrocaListaPortasTest` — `app/core/tests/test_smoke_resolver_lista.py:619`.

Consumidores diretos adicionais de `montar_cadastro`:

- `CliquesDaTroca` — `app/ponto/tests/test_o10d_troca_no_navegador.py:184`.
- `TrocaEmDuasConexoes` — `app/ponto/tests/test_o10d_troca_duas_conexoes.py:39`.

**RED e mutante:** restaurar o CNPJ `11222333000710` na linha 48. A exclusão em `app/colaboradores/queries.py:91` deve reproduzir o 404 e o vermelho do teste existente em `app/core/tests/test_smoke_resolver_lista.py:622`.

Resposta 200, GREEN da suíte e morte do mutante [nao verificado], conforme o rito solicitado. Nenhum teste novo. [nao verificado]

## 30/12 17:37 · sessao 0f32887b0a6a · - · - · origem=Ronald (tmux)

**c) Banco — 20 compatíveis pela leitura estrutural, 4 incompatíveis, 6 não medidos.** A classificação considera o banco imediatamente após a migration. Compatibilidade funcional depois de a versão nova gravar dados permanece [nao verificado].

**Quatro que impedem a volta**

- 08/11 FIO-E0-V4-E1 — tabela e quatro colunas renomeadas, campo obrigatório, regras únicas novas e conversão de dados. `app/chamados/migrations/0051_decisao_pergunta.py:41`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:57`, `app/ponto/migrations/0057_a4_backfill_pendente.py:43`.
- 10/12 ATELA-PERGUNTA-PROPRIA-SEM-PAR — `origem_marco` obrigatório, default apenas Python. `app/chamados/migrations/0060_perguntadisputa_origem_marco.py:10`.
- 29/12 FOLGA-NO-RESOLVER-DIA — `botao_no_resolver_dia` obrigatório, default apenas Python. `app/ponto/migrations/0083_tipo_ausencia_botao_no_resolver_dia.py:7`.
- 29/12 ESCOPO-POR-BASE conta de campo — converte espécie, invalida senhas, retira `is_staff`, altera regra única e instala triggers. `app/colaboradores/migrations/0064_conta_campo.py:98`.

**20 compatíveis pela estrutura**

- 14/11 HJ-091 — FK nula. `app/ponto/migrations/0078_ausencia_agendamento_ferias.py:15`.
- 16/11 E3-RESTO-R3 — help_text. `app/folha/migrations/0013_retrato_lavrado_em_help_text_e3r3.py:13`.
- 17/11 E4C-F2 P1 — defaults permanentes no banco satisfazem os checks. `app/chamados/migrations/0054_decisao_da_ressuscitacao.py:19`, `app/chamados/migrations/0055_decisao_resposta_mantem_validacao.py:20`.
- 18/11 E4C-F2 P2 — backfill de campo novo pela regra anterior, escritores P1 já escrevem o campo. `app/chamados/migrations/0056_decisao_resposta_mantem_validacao_historico.py:1`.
- 28/11 E4C-F5-INSTANTE — defaults SQL, backfill exclusivamente em campos novos. `app/chamados/migrations/0057_decisao_entrada_do_ato.py:16`, `app/chamados/migrations/0058_decisao_entrada_do_ato_historico.py:21`.
- 03/12 C7-TELA-ADMIN-ENCERRA — JSON nulo. `app/chamados/migrations/0059_disputa_selecao_do_fechamento.py:14`.
- 06/12 UI-RESCISAO — campos nulos, relaxamento de nulabilidade. `app/relatorios/migrations/0003_registro_pdf_livre.py:8`, `app/relatorios/migrations/0004_registropdfauditavel_gerado_por_nulo.py:9`.
- 06/12 E4B-SCA-25 — campos nulos. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8`.
- 13/12 ORIGEM-DISPUTA-S84-RETRO — amplia choices. `app/ponto/migrations/0079_alter_batida_origem_s84.py:11`.
- 13/12 RC1-1 — help_text. `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:11`.
- 17/12 O10-D-PERMUTA — tabela nova. `app/ponto/migrations/0081_cartapermuta.py:14`.
- 18/12 DESLIGADO-PORTA-DO-CHAMADO — amplia choices. `app/chamados/migrations/0061_via_desligamento.py:8`.
- 22/12 GESTAO-DE-CAMPO — adiciona permissão. `app/colaboradores/migrations/0058_acao_gestao_campo.py:5`.
- 23/12 ORDEM-CADASTRO-CELULA — tabela nova. `app/folha/migrations/0014_competenciapagaforadosistema.py:58`.
- 24/12 GESTAO-DE-CAMPO-PAINEL — tabela nova. `app/colaboradores/migrations/0059_ligacao_conta.py:14`.
- 26/12 PERGUNTA-CHEGOU-E-VIU — tabela nova. `app/chamados/migrations/0062_pergunta_no_aparelho.py:9`.
- 28/12 CHAMADOS-NAO-LIDO-FORA-DA-TELA — campo nulo. `app/chamados/migrations/0064_origem_mensagem_dp.py:8`.
- 29/12 ESCOPO-POR-BASE senha — tabela nova, semente nela. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:36`.
- 30/12 ESCOPO-POR-BASE peça A — alias nulo, unique/check incidem quando verdadeiro. Inserts antigos omitem o campo. `app/colaboradores/migrations/0065_alias_da_conta.py:29`.
- 30/12 CENTRAL-DE-ACAO-LISTA-F5 — campo nulo. `app/chamados/migrations/0065_abertura_lida_dp.py:6`.

**Seis não medidos**

- 20/12 ABONO-LE-O-CATALOGO — converte `suprime` para `desconta`. O comentário declara zero linhas afetadas em produção, sem medida no anexo. `app/ponto/migrations/0082_semente_desconta_parcial.py:1`.
- 27/12 EC141-JORNADA-42H — anexo cortado, arquivo atual mostra tabela e semente nova. `app/core/migrations/0018_carga_semanal.py:44`.
- 27/12 CENTRAL-DE-ACAO-LISTA-F2 — anexo cortado, arquivo atual mostra duas tabelas novas. `app/chamados/migrations/0063_lista_resolver.py:8`, `app/chamados/migrations/0063_lista_resolver.py:79`.
- 29/12 TXT-RESCISAO-DOMINIO — anexo cortado, arquivo atual mostra campos nulos e novas tabelas. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:80`.
- 29/12 ESCOPO-POR-BASE miolo — anexo cortado, arquivo atual também adiciona check e trigger em ligação antiga. `app/colaboradores/migrations/0061_contas_e_setores.py:265`, `app/colaboradores/migrations/0061_contas_e_setores.py:138`.
- 30/12 UNIFORMES-PARTE-1 — anexo cortado, arquivo atual mostra default SQL, novas tabelas e semente. `app/colaboradores/migrations/0066_uniformes.py:22`.

Não há `.git` acessível para estabelecer a identidade dos arquivos atuais com as revisões históricas [nao verificado]. A contagem conserva os cortes do anexo.

## 30/12 17:37 · sessao 569d905f5d6a · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: achado | proximo: resolver P-5 e certificar REDs | onde: app/relatorios/cartao_pela_celula.py:447

Diff entregue na cópia, sem commit, dentro do teto. [nao verificado]

| Entrega | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 45 | 45 |
| Testes | 125 | 125 | [nao verificado]

Contagem conferida contra a BASE. Sintaxe Python conferida por AST. REDs, mutantes e suíte não executados, conforme solicitado. [nao verificado]

### P-1 a P-8

- **P-1** — Regra centralizada em `_parcelas_de_falta`, exclusivamente para atraso e saída antecipada. `app/folha/export.py:132,144,170`.
- **P-2** — Vigência por empresa e guarda existentes. `app/folha/export.py:134`.
- **P-3** — Descontos dos demais tipos e falta sobreposta preservados. `app/folha/tests/test_parcial_nao_e_dia.py:66,76`.
- **P-4/P-4b** — Palavra específica no status, espelho e Gestão de campo. `app/ponto/status_dia.py:327`, `app/ponto/services/dia_decidido.py:555`, `app/templates/core/_gestao_campo_pessoa.html:41`.
- **P-4c** — Cartão livre retira a falta do motor e conserva o dia decidido. `app/relatorios/cartao_pela_celula.py:430,442`.
- **P-4d** — Contagem por registro ampliada. Absenteísmo preservado. `app/folha/export.py:174,186`.
- **P-5 — Pendência.** A folha reutiliza suas consultas existentes. O cartão livre com faltas de outros dias ainda exige consulta adicional ao previsto do dia retirado. `app/relatorios/cartao_pela_celula.py:447`.
- **P-6** — Dois testes existentes ajustados, conforme abaixo. [nao verificado]
- **P-7** — Novos imports no topo dos módulos. `app/ponto/status_dia.py:29`, `app/ponto/services/dia_decidido.py:26`, `app/colaboradores/services/calendario.py:27`, `app/relatorios/cartao_pela_celula.py:21`.
- **P-8** — Para eliminar a consulta adicional do cartão, seria necessário transmitir o previsto já carregado em `app/ponto/services/espelho.py:1215,1376`. Arquivo fora do escopo autorizado.

### Testes existentes alterados [nao verificado]

Arquivo `app/folha/tests/test_falta_coberta_por_abono.py`.

| Teste | Antes | Depois | [nao verificado]
|---|---|---|
| `test_F3_rateia_antes_de_retirar_e_preserva_multiplicidade`, linha 125 | Data repetida, 500 min | Data única, 480 min |
| `test_F4_so_falta_e_so_abono_integral`, linha 135 | Oito dias de 440 min | Seis dias de 440 min |

### Oito defeitos a plantar

Testes em [test_parcial_nao_e_dia.py](folha/tests/test_parcial_nao_e_dia.py). Mordida ainda [nao verificado].

| Defeito | Teste | [nao verificado]
|---|---|
| Excluir somente antecipada | `test_parcial_atraso_8069:51` |
| Excluir somente atraso | `test_parcial_origem_8069:48` |
| Excluir todos os tipos parciais | `test_outros_descontos_iguais:76` |
| Exigir minutos positivos | `test_parcial_sem_minutos_e_sem_batidas:57` |
| Ignorar vigência, empresa ou guarda | `test_parcial_horizonte_empresa_guarda:82` |
| Eliminar falta verdadeira sobreposta | `test_parcial_com_falta_e_abono:66` |
| Reabrir o dia decidido | `test_parcial_cartao_livre:93` |
| Conservar a palavra Falta na Gestão | `test_parcial_gestao_campo:108` |

**AVISO AO RONALD:** pela sonda fornecida, a vigência alcança uma pessoa e um dia da rubrica 8792, com zero minuto de falta a retirar. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:37 · sessao 15c45dddc9c8 · - · - · origem=Ronald (tmux)

Inventário complementar de dependências encaminhado ao agente principal, com referências para rotinas do host, comandos encadeados, sondas, sombra, prova de casca, carimbos, logs, mídia, estáticos e mensageria.

Destaque: `app/logs` contém também dados funcionais da folha e provas de reversão. Sua separação exige preservar os arquivos existentes e os caminhos dos respectivos leitores (`bin/artefatos_de_estado.txt:29`, `app/folha/services/certificacao.py:22`, `app/ferias/management/commands/realinhar_concedidos_ferias.py:151`).

A quantidade total de dependentes individuais permanece [nao verificado]. O número 107 informado no anexo representa rotinas que citam a pasta viva, cuja relação integral não foi fornecida.

## 30/12 17:37 · sessao 0410a534c1ff · - · - · origem=Ronald (tmux)

**Obras abertas aposentáveis, após a pele entrar em funcionamento**

- DEPLOY-RESPAWN-SEM-PORTAO. O processo renasce do pacote já aprovado (app/docs/BACKLOG.md:2607).
- EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO. Desaparece a janela entre disco novo e memória antiga (app/docs/BACKLOG.md:1860).
- IMPORT-TARDIO-PREMISSA-DO-TOPO. Desaparece a mesma mistura de versões (app/docs/BACKLOG.md:3027).
- INTEGRADOR-COMMIT-RECUSADO-SEGUE-AO-DEPLOY. Absorvida se a publicação exigir um commit certificado e eliminar o reload da cópia (app/docs/BACKLOG.md:808).

**Resíduos que exigem tratamento**

- RESIDUO-PREMIG-NO-BIND-MOUNT. Desaparece a exposição dos resíduos ignorados pelo Git, mas permanece a limpeza da fábrica (app/docs/BACKLOG.md:1861).
- GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA. Precisa gerar na cópia de trabalho (app/docs/BACKLOG.md:1997).
- DEPLOY-PORTAO-RESTOS-V6 e DEPLOY-EXCLUSAO-ENVELOPE. Permanecem os requisitos de recusa, diagnóstico e proteção dos comandos em curso (app/docs/BACKLOG.md:2615-2616).

**Selo aposentável**

- `test_import_tardio_contra_o_ar.sh`. Compara o disco mutável com os módulos da versão carregada (bin/tests/test_import_tardio_contra_o_ar.sh:2-18,24-43).

**Selos cuja pergunta muda**

- `test_deploy_recusa_conflito.sh`. Conferir o pacote candidato e preservar a importação dos dois URLconfs (bin/tests/test_deploy_recusa_conflito.sh:11-17,25-61).
- `test_deploy_reload_gracioso.sh`. Conferir troca e drenagem, preservando o comando longo (bin/tests/test_deploy_reload_gracioso.sh:2-23).
- `test_deploy_portoes_antes_do_migrate.sh`. Preservar os portões antes da migration e substituir a prova de HUP pela de ativação (bin/tests/test_deploy_portoes_antes_do_migrate.sh:2-53).
- `test_placar_nao_afirma_fora_do_ar.sh`. Consultar o pacote ativo, pois o tronco pode estar adiante da produção (bin/tests/test_placar_nao_afirma_fora_do_ar.sh:12-17,57-80).
- `test_montagem_vem_do_arvore_do_push.sh` e `test_prepush_testa_o_commit.sh`. Conferir os estáticos da própria candidata e manter a prova do commit (bin/tests/test_montagem_vem_do_arvore_do_push.sh:4-13,54-57,101-111; bin/tests/test_prepush_testa_o_commit.sh:2-7,75-81).
- `test_orcamento_contexto.sh`. Preservar histórico somente após ativação provada (bin/tests/test_orcamento_contexto.sh:267-270).
- `test_vigia_logins_sem_sobreposicao.sh`. Manter exclusão na reversão automática (bin/tests/test_vigia_logins_sem_sobreposicao.sh:2-13).

Fora da pasta `bin/tests`, revisar `bin/selo_fora_do_git_em_prod.sh:5-39`, `bin/selo_reciclagem.sh:2-24` e `bin/contrato_deploy.sh:22-32,53-80`.

A aposentadoria efetiva depende da prova da pele. [nao verificado]

## 30/12 17:35 · sessao 5f852e702b73 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | erros de programa 0 | proximo: AVISO | onde: app/ponto/services/fechamento.py:1367

**1. A CONTA**

| Competência | Ambos vazios | Resposta certa na sombra | Erro reproduzido | Só previsto_em vazio | Fonte |
|---|---:|---:|---:|---:|---|
| 10/2026 | 8 | 8 | 0 | 54 | x_2_prod.txt:4, x_3_sombra.txt:27 |
| 11/2026 | 9 | 9 | 0 | 6 | x_2_prod.txt:15, x_3_sombra.txt:52 |
| 12/2026 | 7 | 7 | 0 | 6 | x_2_prod.txt:27, x_3_sombra.txt:73 |
| 01/2027 | 5 | 5 | 0 | 1 | x_2_prod.txt:37, x_3_sombra.txt:90 |
| **Total** | **29** | **29** | **0** | **67** | Soma das linhas acima |

- Confirmada a conta da sessão. Os 29 fechamentos, de 11 pessoas distintas, reproduziram `_GradeSemCelula` na sombra. Os 12 controles responderam com números. (x_3_sombra.txt:16-90, anexado na mensagem.)
- A sombra de novembro diverge da produção em um carimbo: 5 contra 6 linhas com somente `previsto_em` vazio. (x_2_prod.txt:15, x_3_sombra.txt:28.)
- As 67 linhas são compatíveis com a invalidação da escala, que limpa somente o carimbo. O evento individual que causou cada invalidação é [nao verificado]. (app/escala/signals.py:138-151, app/ponto/services/fechamento.py:2135.)
- A sonda alcançou todos os vazios atuais do schema `juliani`, mais três controles por competência. Erros transitórios, corrigidos por recálculo posterior, escapam. Exceções absorvidas dentro de outras funções também escapam. (x_4_s.py:14-19,21-29,42-52.)
- O `except` não registra a causa. O recálculo seguinte sobrescreve os campos e renova `derivado_em`. Não há histórico específico dessa falha no mensal. (app/ponto/services/fechamento.py:1367-1379,1404-1453.)
- Erros históricos em produção: [nao verificado]. Os anexos foram conferidos pelo conteúdo fornecido na mensagem, pois os quatro arquivos não estavam presentes na cópia.

**2. O QUE CAI NO MESMO LUGAR**

Chamadas e operações que podem provocar exceções técnicas:

- Importação e chamada de `grade_do_fechamento`, incluindo consultas e leitura das células. (app/ponto/services/fechamento.py:1305-1306, app/folha/export.py:383-392.)
- `_g.get`, `d.get`, `all` e a filtragem dos dias. (app/ponto/services/fechamento.py:1308,1331-1333.)
- Importação e chamada de `por_dia_da_grade`, desempacotamento, `values()` e somas de abono e realizado. (app/ponto/services/fechamento.py:1339-1343.)
- Importação e chamada de `motivos_retencao_espelho`, conversão em lista. (app/ponto/services/fechamento.py:1345-1347.)
- Importação de `classificar_causa`, fora do `try` interno. (app/ponto/services/fechamento.py:1356.)
- `getattr(esc, ...)` e `classificar_causa` têm seu próprio `except`: apenas `causa_espelho=None`, silenciosamente, e os números continuam. (app/ponto/services/fechamento.py:1357-1361.)
- Soma do previsto, `len`, contagem dos dias incertos e `timezone.now()`. (app/ponto/services/fechamento.py:1362-1366.)

O `except` externo limpa os seis campos e prossegue. Motivos e causa anteriores podem sobreviver se a falha anteceder suas atribuições. (app/ponto/services/fechamento.py:1199-1216,1345-1379.)

Na escrita, o mensal pode ser persistido assim. Os mapas diários começam vazios, mas podem já estar preenchidos quando ocorre a falha. A lavratura diária recebe esses mapas. (app/ponto/services/fechamento.py:1113,1340,1404-1453,1482.)

**3. QUEM LÊ O None**

- **TXT:** mesmo com `propagar_falha=True`, o erro absorvido não chega à recusa de geração. As rubricas continuam vindo das horas apuradas. (app/folha/views.py:260-272, app/folha/export.py:473-528,900-930.)
- **Retenção:** o juiz consulta novamente as células. Dias passados sem célula, dentro do vínculo e sujeitos à auditoria, retêm. O `None` mensal sozinho não libera a pessoa. (app/folha/export.py:1166-1171,1420-1457,1540-1573.)
- **Prontidão:** ambos os tipos de vazio provocam leitura ao vivo. Pode recuperar o número, apresentar `cego/sem_escala` ou propagar uma nova exceção. (app/folha/export.py:1291-1349.)
- **Cartão:** previsto, abono e saldo nulos deixam sobreviver os valores anteriores do resumo. A mesma regra alcança PDF e espelho. (app/relatorios/cartao_pela_celula.py:112-116,196-208,376-405.)
- **Tela:** a causa nula pode aparecer como “Sem causa”. O tique da folha vem do juiz do TXT. (app/folha/retrato_folha.py:1372-1384, app/ponto/services/fechamento_lista.py:100-135.)
- **Outros:** a comparação pago/devido abandona o caso como `sem_devido`; a conferência da lavratura pula campos mensais nulos. (app/pautas/management/commands/pauta_pago_x_devido_exportada.py:128-135, app/folha/porta_export.py:519-535.)

Portanto, há perda de fiscalização por falta de resposta. Pessoa indevidamente liberada no TXT por esse erro: [nao verificado].

**4. CONTRATO DE CONSERTO**

Recomendação pelo aval: somente deixar rastro, pois foram reproduzidos zero erros de programa. (x_1_aval.txt:15.)

Reaproveitar `registrar_engolido`, que contabiliza a falha e registra contexto, causa e traceback no log. (app/core/observ.py:60-83, app/config/settings/saas.py:161-181.)

Trecho literal proposto, com importação no topo de `app/ponto/services/fechamento.py` e substituições em :1360 e :1367:

```python
from core.observ import registrar_engolido

# Except interno
except Exception as exc:
    registrar_engolido(__name__, 'causa_espelho', exc,
                       colaborador_id=colab.pk, competencia=f'{mes:02d}/{ano}')
    fechamento.causa_espelho = None

# Except externo
except Exception as exc:
    if not isinstance(exc, _GradeSemCelula):
        registrar_engolido(__name__, 'previsto_da_grade', exc,
                           colaborador_id=colab.pk, competencia=f'{mes:02d}/{ano}')
    fechamento.minutos_previstos = None
    fechamento.dias_previstos = None
    fechamento.dias_incertos = None
    fechamento.minutos_abonados = None
    fechamento.minutos_realizados = None
    fechamento.previsto_em = None
```

- **RED:** na fixture com célula e jornada, forçar `ValueError` em `grade_do_fechamento`. Exigir os seis `None`, um incremento no contador da operação e log com pessoa, competência e motivo. Repetir para `classificar_causa`, preservando os números. Controle sem célula exige zero incrementos. (app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:90-145, app/core/tests/test_engolir_loud.py:31-37.)
- Três defeitos a plantar: retirar o registro externo, registrar `_GradeSemCelula` como erro, retirar o registro interno.
- Teto proposto para futura construção: 15 linhas de produto e 70 de teste, uma volta. Estimativa [nao verificado]. [nao verificado]
- Rito de mão única: novo aval, copia, RED certo, mutantes, GREEN, volta intermediária, verificador Codex, suite inteira e opus final antes do pouso. (CLAUDE.md:162-177,330-337, .claude/skills/cura-e-selos/SKILL.md:16, .claude/skills/suite-e-pistas/SKILL.md:21-22.)
- Para ir além: medir pessoas com falha técnica real, impacto por competência e campo, e obter autorização específica para mudar o comportamento. (x_1_aval.txt:15, app/docs/CORTES.md:3694.)

**5. JUIZ EM OBRA**

- A O280 tem mudanças futuras em `recalcular_fechamento_mes` provenientes da DIA-DA-BATIDA-JUIZ-UNICO. Sobreposição com o bloco do `except` é [nao verificado]. (app/docs/BACKLOG.md:1784,1950.)
- PREVISTO-ZERADO-SEM-GUARDA já pousou e trata os invalidadores. (app/docs/BACKLOG.md:1554.)
- O contrato de observabilidade cabe no ESMERIL-V2, mediante nova autorização de construção. (app/docs/BACKLOG.md:1966, app/docs/CORTES.md:3694.)

PERGUNTAS DE LEI: 0

## 30/12 17:31 · sessao 52e7a6915d7d · ESPERA-O-ATESTADO · construtor · origem=Code

RESUMO: verde | proximo: Code confirmar RED, mutantes e suíte, seguido de Opus final | onde: app/chamados/services/tarefa_do_dia.py:814

Diff entregue na cópia, sem commit. AST dos nove arquivos e `git diff --check` passaram. Execução dos testes e mutantes [nao verificado]. [nao verificado]

### A-1 a A-6

- **A-1.** Dono colaborador no último degrau, com prazo vigente, inclusive no vencimento. Usa `_hoje(self.agora)`. `app/chamados/services/tarefa_do_dia.py:814`
- **A-2.** Prazo transportado até a foto em ISO, com leitura opcional. `app/chamados/services/tarefa_do_dia.py:1249`, `app/folha/portas_retencao.py:154`, `app/folha/retrato_folha.py:1479`
- **A-3.** Frase única **Espera o documento até DD/MM**, publicada na linha, gaveta e consulta individual. `app/folha/portas_retencao.py:480`, `app/folha/retrato_folha.py:643`, `app/folha/retrato_folha.py:1245`, `app/folha/fora_da_folha.py:361`
- **A-4.** Precedências, retenção e exclusão de Cobrar todos preservadas. `app/chamados/services/tarefa_do_dia.py:241`, `:309`, `:339`, `:805`, `app/chamados/views_cobrar.py:176`
- **A-5.** L10 e C10 renomeados para documento sem prazo, com as expectativas originais. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:95`, `:156`
- **A-6.** Variante de absorção preservada. Limitação do botão de anexar registrada conforme o aval, tela nativa [nao verificado]. `app/chamados/services/tarefa_do_dia.py:204`, `app/api/views.py:1046`

### Teto contra a BASE

| Produto | Linhas adicionadas |
|---|---:|
| `tarefa_do_dia.py` | 11 |
| `portas_retencao.py` | 11 |
| `fora_da_folha.py` | 4 |
| `retrato_folha.py` | 16 |
| **Total** | **42/60** |

| Testes | Linhas adicionadas | [nao verificado]
|---|---:|
| `test_e2_tarefa_do_dia.py` | 42 |
| `test_e3_degrau_dono_e_porta.py` | 2 |
| `test_e5b_cobrar_massa.py` | 27 |
| `test_dono_cadastral_do_dia.py` | 32 |
| `test_retrato_porta_pelo_motivo.py` | 27 |
| **Total** | **130/130** |

Contagem de adições por `git diff --numstat HEAD`.

### RED-CERTO

Motivos do RED identificados pela leitura da BASE.

| Teste | Falha esperada na BASE | [nao verificado]
|---|---|
| `test_RED_espera_documento_so_no_degrau_final` | Prazo vigente ainda devolve `nada`. `app/chamados/tests/test_e2_tarefa_do_dia.py:1113` |
| `test_RED_atestado_respondido_espera_documento_na_folha` | A publicação do dia retido tem fio `nada`. `app/folha/tests/test_dono_cadastral_do_dia.py:147` |
| `test_RED_prazo_publicado_na_foto_unica_e_mista` | O prazo ISO está ausente da ação publicada. `app/folha/tests/test_retrato_porta_pelo_motivo.py:423` |
| `test_RED_espera_documento_fica_fora_de_cobrar_todos` | O juiz ainda devolve `nada` para o dia. `app/chamados/tests/test_e5b_cobrar_massa.py:73` |

RED executado e confirmação do motivo [nao verificado].

### Oito defeitos para plantar

| Nº | Troca literal proposta | Teste que deve pegar | [nao verificado]
|---|---|---|
| 1 | Mover o bloco `prazo = next(...)` até `return dict(...)` para antes da consulta ao Resolver, com `tarefa = tarefas[dia]`. `tarefa_do_dia.py:814` | `test_RED_espera_documento_so_no_degrau_final` |
| 2 | Mover o mesmo bloco para antes da consulta `acao_dp_da_retencao`. `tarefa_do_dia.py:811` | Mesmo teste | [nao verificado]
| 3 | Trocar o retorno do dono existente por `return dict(tarefa, fio='colab', rota='porta_app')` quando houver prazo nas instâncias. `tarefa_do_dia.py:806` | Mesmo teste | [nao verificado]
| 4 | Trocar a condição da promoção por `if tarefa['fio'] == 'nada' and (prazo is None or prazo >= _hoje(self.agora)):`. `tarefa_do_dia.py:816` | Mesmo teste | [nao verificado]
| 5 | Trocar `prazo >= _hoje(self.agora)` por `True`. `tarefa_do_dia.py:816` | Mesmo teste | [nao verificado]
| 6 | Trocar `>=` por `>` na comparação do prazo, ou substituir `self.agora` por `timezone.now()`. `tarefa_do_dia.py:816` | Mesmo teste | [nao verificado]
| 7 | Trocar `if porta.get('prazo_documento'):` por `if False:` na publicação, ou `if esperas:` por `if esperas and len(por_dono) > 1:`. `portas_retencao.py:154`, `retrato_folha.py:649` | `test_RED_prazo_publicado_na_foto_unica_e_mista` |
| 8 | Trocar `if verbo == 'cobrar'` por `if verbo == 'cobrar' or qs.filter(pk=cid, ausencias_geradas__status='aguardando_documento').exists()`. `app/chamados/views_cobrar.py:176` | `test_RED_espera_documento_fica_fora_de_cobrar_todos` |

### Contadores

Efeito previsto pelo dado raspado fornecido, condicionado ao universo de cada leitor.

- Folha — `dias_por_fio.nada` −6, `dias_por_fio.colab` +6 e `dias_sem_porta` −6. `app/folha/fora_da_folha.py:280`
- Barra, PDF e Raio-X — redistribuição de responsáveis por pessoa. `app/folha/retrato_folha.py:688`, `:970`
- Vigia — aumento de `fio_vivo` e `alcance_porta_app`, com redução dos respectivos baldes sem porta. `app/chamados/services/vigia_fio.py:407`, `:652`
- Furo sem canal — redução de `total`, aumento de `com_porta_app`. `app/chamados/services/furo_sem_canal.py:110`
- Retido calado — possível redução de `calados` ou `roteados` após nova lavra. `app/folha/vigia_retido_calado.py:78`
- Pauta dos discordantes e C11 — exclusão dos dias que ganharem fio dentro dos respectivos universos. `app/ponto/services/pautas_dos_discordantes.py:95`, `app/escala/services/cadastro_realidade.py:558`

Dos sete dias sem responsável enumerados no anexo, seis devem migrar e um permanecer. Confirmação em produção [nao verificado].

**LEI-AKITA:** origem=app/chamados/services/tarefa_do_dia.py:814, testemunha=prazo_documento (app/ponto/models.py:792), RED=test_RED_espera_documento_so_no_degrau_final, quem-mais-le=Folha, foto e vigias do fio, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 30/12 17:30 · sessao 09c738635566 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: liberar a peça e registrar as contraprovas | onde: app/core/views_ia.py:945

**Os dois bloqueios anteriores fecharam.** A confirmação identificada é recusada pelo processo antigo e o consumo concorrente ganhou prova com duas conexões. `app/core/views_ia.py:891,958`, `app/core/tests/test_ia_botoes_da_proposta.py:167`.

### 1. Convivência e concorrência

| Situação | Resposta | Gravação |
|---|---|---|
| Página nova, processo antigo | HTTP 400, proposta vencida na tela | Nenhuma ação |
| Página antiga, processo novo, proposta legada | `proposta_vencida` ao digitar sim | Nenhuma ação |
| Página antiga, processo novo, proposta identificada | Confirmação digitada funciona | Uma ação, se autorizada |
| Dois Confirmar simultâneos | `escrita_aplicada` e `proposta_vencida` | Uma troca, um `ia_sim`, um `ia_trocou_escala` |

Fontes — `app/templates/core/_copiloto.html:176,186`, `app/core/views_ia.py:891,951,960`, `app/core/tests/test_ia_botoes_da_proposta.py:187`.

### 2. O campo `confirmacao`

Não identifiquei ampliação de permissão. O campo reutiliza o despachante anterior e exige a identidade da proposta da sessão. `app/core/views_ia.py:945,954,960`.

- Sem `proposta` e sem `pergunta`, devolve 400.
- Identidade alheia ou vencida devolve `proposta_vencida`, preservando a proposta válida existente.
- Confirmar sem `respondeu=1` consome a proposta, registra `ia_sim` e devolve `proposta_nao_mostrada`, sem executar a ação.
- Cancelar dispensa `respondeu`, consome a proposta e encerra o intake.
- Com os dois campos presentes, `confirmacao` válida prevalece sobre `pergunta`. A página produz somente um deles.

`app/core/views_ia.py:263,945,954,961,980`, `app/templates/core/_copiloto.html:176`.

### 3. Tratamento dos erros

- **400 no clique:** mostra “Essa proposta não vale mais. Peça de novo.” e reabilita o envio. Há cobertura no navegador. `app/templates/core/_copiloto.html:186`, `app/core/tests/test_smoke_operador_botoes.py:52`.
- **400 na digitação:** conserva a mensagem genérica com `http 400`.
- **403:** conserva a mensagem genérica com `http 403`.
- **Queda de rede:** mostra o erro de comunicação e reabilita o envio. Se a resposta se perdeu após a gravação, o resultado do ato fica [nao verificado].

`app/templates/core/_copiloto.html:187,191,192`.

### 4. Travas

A sessão usa o backend de banco do Django. O modelo nomeado `Session` trava pela mesma `session_key`, confere o conteúdo persistido e registra o consumo dentro do bloco atômico. `app/config/settings/base.py:144`, `app/core/views_ia.py:257`.

A trava é liberada antes do escritor da ação. A ordem Colaborador → Disputa → Chamado → Pergunta permanece preservada. `app/core/views_ia.py:267,964`, `app/chamados/models.py:3264`.

### 5. Fila de contraprovas

O anexo informa 32 e 198 testes verdes e 23 defeitos derrubados pelo teste esperado. `x_4_prova.txt:1` — execução independente [nao verificado]. [nao verificado]

Restam três lacunas de cobertura, sem defeito correspondente demonstrado na versão atual.

1. **Protocolo incompleto.** Retirar a exigência da presença de `proposta` na leitura de `confirmacao` escaparia dos casos novos apresentados. Cobrir também os dois campos juntos e `respondeu` ausente. `app/core/views_ia.py:945`.
2. **Separação dos erros HTTP.** Retirar `&&acao` ou ampliar o tratamento para qualquer erro HTTP escaparia da sonda atual. `app/templates/core/_copiloto.html:186`, `app/core/tests/test_smoke_operador_botoes.py:46`.
3. **Confirmar concorrendo com Cancelar.** A prova concorrente exercita dois Confirmar. Vale provar também que Cancelar participa da mesma exclusão mútua. `app/core/tests/test_ia_botoes_da_proposta.py:181`.

### 6. Escopo e teto

| | Linhas acrescentadas | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 115 | 115 | 0 |
| Testes | 266 | 270 | 4 | [nao verificado]

Contagem pelo diff integral fornecido. Escopo limitado aos seis arquivos de teste e produto do chat mais o arquivo de teste de intake. A cura da ausência ficou fora da peça, conforme `x_5_aval.txt:1`. [nao verificado]

Os anexos estavam no texto recebido. A comparação direta com o commit `6829204f66` ficou [nao verificado], pois a cópia não contém histórico Git.

PERGUNTAS DE LEI: 0

## 30/12 17:30 · sessao 555a2c43db81 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | constroi nao | minutos ganhos 12,87 | cabe nao | proximo: recuperar as bases dos vermelhos e refazer a conta | onde: x_1_aval.txt:7-13

A escolha por dependências alcançaria 23min58s. Entretanto, oito selos ainda carecem da prova histórica da letra g. Mantendo-os obrigatórios, o ganho máximo medido cai para 12min52s. A autorização para construir depende dessa conta. (x_3_tempos.txt:152; x_1_aval.txt:7,13)

## 1. O caminho do pouso [nao verificado]

- A porta da bateria é `bin/suite_impacto_host.sh <cópia>`. Ela percorre `bin/tests/test_*.sh` da candidata, serialmente. (bin/suite_impacto_host.sh:16-28,305,456-463)
- `bin/volta_intermediaria.sh --somente-host <cópia>` chama essa porta e propaga seu resultado. A chamada também ocorre na volta com motivo `pre-opus` ou `pouso`. (bin/volta_intermediaria.sh:16-34,74-83)
- Na volta do meio, `bin/suite.sh --volta <base>` chama `vizinhos_da_volta.py`, que passa `host=True` e a base ao seletor. Ele decide se roda a bateria inteira ou a dispensa inteira. (bin/suite.sh:271-275; bin/vizinhos_da_volta.py:27-33; bin/suite_impacto.py:199-215,290-307)
- Somente na volta do meio o censo recebe `--volta-intermediaria` e pode aproveitar a prova dos mutantes. (bin/suite_impacto_host.sh:49-54)
- O lançador c58 espera `host/r.rc`, exige o SHA do topo, rc=0, os 168 mutantes do censo e pelo menos 140 selos verdes. Depois lê a certificação da suíte e abre os merges. (x_5_lancador_do_pouso.sh:20-24,47,81-89)
- A chamada que produziu aquele `host/r.rc` está fora do lançador anexado. Seu comando literal de largada é [nao verificado].
- Há outro leitor importante. `host_integral` exige o número exato de selos da árvore e o usa para certificar a prova anterior do censo. (bin/tests/test_censo_antes_da_vaga.sh:252-267,325-331)

| Local da cobrança | Avaliação |
|---|---|
| `bin/commit_msg.sh` | **Recomendado.** Recebe a árvore efetiva do índice e já julga o merge pela revisão aprovada. Pode recusar antes do commit. (21-28,36-53) |
| `bin/disjuntor.py` | Recebe a árvore, mas é o juiz do B3 e da aprovação de alterações guardadas. (2472-2505) |
| `bin/pista_certifica.sh` | Certifica as três provas da suíte Django da pista. O contrato atual limita seu julgamento a essas provas. (2-13,25-31) |
| `bin/pre-push.sh` | O push ocorre depois do merge e pode ter o arsenal dispensado pela régua. (5,15-19,69-72) |

A cobrança no `commit_msg.sh` deve ocorrer no merge de pouso da main, usando o juiz extraído do HEAD aprovado. O recibo deve vincular o topo certificado do comboio e a sequência exata das árvores dos elos. (bin/commit_msg.sh:41-48; app/docs/PISTA.md:32-44; x_5_lancador_do_pouso.sh:34-41)

Os três primeiros candidatos e o pre-push estão na lista pétrea. Nesta fatia nova, a construção deles é do Codex, com mão única, opus final e APROVA-DIFF. (bin/codex_pergunta.sh:345; CLAUDE.md:344-357; x_1_aval.txt:19)

## 2. Os 81 selos

Em cada linha, **S** é o próprio selo, incluindo seu caminho `bin/tests/`. Na coluna execução, os nomes abreviados pertencem a `bin/`. Dublês são arquivos e processos criados pelo próprio teste. Oito candidatos foram mantidos no grupo obrigatório pela ausência da prova g. [nao verificado]

**Selo e referência | Caminhos lidos | Código de bin/ executado | Mundo vivo | Entra | Motivo**

bin/tests/test_acorda.sh:68,119,723-794 | S, bin/{acorda.py,rc_sem_colher.py,pausar.sh,suite.sh,codex_vagas.conf,codex_pergunta.sh,codex_health.sh,codex_admissao.py,mao_unica.py,hook_stop_fila1.py,disjuntor.py,orcamento_contexto.py}, app/core/juizes.py | mesmos scripts, wrapper parcial | não, processos próprios | sim | dependências delimitadas (bin/mao_unica.py:37,257).
bin/tests/test_apagar_residuo_tudo_ou_nada.sh:53-56 | S, bin/esteira_classes.py, app/core/esteira_vigia.py, .git | esteira_classes.py | sim, HEAD real | não | mensagem do HEAD.
bin/tests/test_avais_na_mesa.sh:43,73-89 | S, app/docs/{PENDENTES_RONALD.json,AVAIS.md} | — | sim, avais atuais | não | estado vivo.
bin/tests/test_bloco_repoe_a_lavra.sh:18-33 | S, bin/sombra.sh | — | não | sim | leitura textual.
bin/tests/test_claude_md_regras_preservadas.sh:43-47,131-145 | S, CLAUDE.md, .claude/skills/, app/docs/{LAPIDES.md,PISTA.md}, bin/tests/{claude_md_regras.ref,claude_md_linhas.ref,pista_blocos.ref} | — | não | não | falta prova g (x_6_vermelhos.md:85-90).
bin/tests/test_codex_estado.sh:49,55,94-100 | S, bin/{gerar_codex_estado.py,codex_limite_estado.py,raspar_publico.py,nome_no_texto.py,relato.sh,codex_estado.sh}, logs/codex/ | gerador, limite e raspadores | sim, chamadas.log | não | gerador lê raiz real (bin/gerar_codex_estado.py:167-176).
bin/tests/test_codex_estado_evento.sh:18-46,60-108 | S, bin/{codex_estado.sh,gerar_codex_estado.py,codex_limite_estado.py,raspar_publico.py,nome_no_texto.py,relato.sh,relato_nomes.sh,recursos.sh,hasner-codex-estado.service,hasner-codex-estado.path} | estado, gerador, raspadores, recursos | sim, data e systemd | não | ambiente atual.
bin/tests/test_codex_limite.sh:13,21,53,68-80 | S, bin/{codex_pergunta.sh,recursos.sh,raspar_publico.py,nome_no_texto.py,codex_limite_estado.py,gerar_estado.py}, .git | wrapper, recursos, raspadores, limite | sim | não | HEAD real.
bin/tests/test_codex_n_vagas.sh:136-168,249,330-348,667-676 | S, bin/{codex_pergunta.sh,disjuntor.py,codex_admissao.py,pausar.sh,codex_health.sh,codex_vagas_estado.py} | mesmos, disjuntor parcial | não, dublês | não | falta prova g (x_6_vermelhos.md:106-116).
bin/tests/test_codex_papel_estado.sh:9-28,39-46 | S, bin/{codex_limite_estado.py,gerar_codex_estado.py,gerar_estado.py} | limite e gerador Codex | não | sim | sessão e data fixas.
bin/tests/test_codex_pergunta.sh:22-25,94-140,999,1336-1341 | S, bin/{codex_pergunta.sh,codex_admissao.py,recursos.sh,acorda.py,mao_unica.py,tests/test_codex_pergunta_mutantes.sh,tests/prova_codex_pergunta_real.sh} | wrapper, admissão, recursos, acorda, mão única e prova em cópia | não, dublês | não | falta prova g (x_6_vermelhos.md:122-130).
bin/tests/test_codex_pergunta_mutantes.sh:5 | S, caminhos da linha codex_pergunta | mesmos, mais test_codex_pergunta.sh | não | sim | executa o modo mutantes (bin/tests/test_codex_pergunta.sh:1732-1765).
bin/tests/test_codex_sonda.sh:27-37,73-88,312-315 | S, bin/{codex_pergunta.sh,recursos.sh,raspar_publico.py,nome_no_texto.py,tests/prova_codex_pergunta_real.sh} | mesmos | possível prova real | não | opção de ambiente não fixada.
bin/tests/test_colher_rc.sh:23-29,52-68,94-163 | S, bin/{colher_rc.py,acorda.py,rc_sem_colher.py,mao_unica.py,codex_admissao.py,hook_stop_fila1.py,codex_pergunta.sh,codex_health.sh} | mesmos, wrapper parcial | não | sim | raiz sintética.
bin/tests/test_copias_por_obra.sh:12,87-95,158 | S, .claude/skills/raias-e-pouso/SKILL.md | — | não | sim | regra textual.
bin/tests/test_crons_na_documentacao.sh:8-22 | S, bin/{trava.sh,sombra.sh,sombra_db.sh,simular_folha.sh} | — | não | sim | procura referências e horários.
bin/tests/test_crons_sh_nao_passa_o_crontab_do_host.sh:18-52,57-126 | S, bin/crons.sh | crons.sh | não, crontab/Docker simulados | sim | fixture.
bin/tests/test_deploy_portoes_antes_do_migrate.sh:58,65-114 | S, bin/deploy.sh | deploy.sh | não, Docker e demais portas simulados | sim | fixture.
bin/tests/test_deploy_reload_gracioso.sh:26,33-42,85-95 | S, bin/deploy.sh | deploy.sh | não | sim | Docker simulado.
bin/tests/test_disjuntor_agentes_em_fluxo.sh:24-28,76-157 | S, bin/{disjuntor.py,orcamento_contexto.py,hook_stop_fila1.py} | mesmos | não, transcripts sintéticos | sim | fixture.
bin/tests/test_ensaio_de_dinheiro_sincroniza_lavra.sh:10-25 | S, bin/sombra.sh | — | não | sim | leitura textual.
bin/tests/test_fabricante_backlog.sh:13-21,35,53-54 | S, app/docs/{BACKLOG.md,CORTES.json}, bin/fabricante_alvo.py | fabricante_alvo.py | sim | não | fila atual.
bin/tests/test_fabricante_le_a_ordem.sh:20-33,58-62 | S, app/docs/{BACKLOG.md,CORTES.json}, bin/fabricante_alvo.py | fabricante_alvo.py | sim | não | fila atual.
bin/tests/test_fonte_unica_antes_do_uso.sh:22-26,54,74 | S, bin/*.sh, bin/molde_fatia/*.sh | — | não | sim | varredura delimitada a bin/.
bin/tests/test_git_b3_direto.sh:28-41,175-180 | S, bin/*.py | disjuntor.py | não, Git sintético | sim | varredura de bin/.
bin/tests/test_grep_q_sem_sigpipe.sh:19-26 | S, bin/*.sh, bin/tests/*.sh | — | não | sim | varredura de bin/.
bin/tests/test_hook_esperando_com_prova.sh:25-27,53-61,160,199-228 | S, bin/{hook_stop_fila1.py,disjuntor.py,handoff_sessao.sh,orcamento_contexto.py,relato_afirma_com_prova.py,codex_limite_estado.py,disco_estado.py,tests/_saida_do_stop.sh} | mesmos | sim, PID1 e ps | não | dependência do ambiente.
bin/tests/test_hook_estado_e_a_coluna.sh:26-36,80 | S, bin/hook_stop_fila1.py, app/docs/BACKLOG.md | hook_stop_fila1.py | sim | não | BACKLOG real.
bin/tests/test_hook_le_o_marcador.sh:31-54 | S, bin/{hook_stop_fila1.py,disjuntor.py,orcamento_contexto.py,relato_afirma_com_prova.py,tests/_saida_do_stop.sh,tests/afirma_sem_prova_base.txt} | quatro módulos e helper | não | sim | raiz sintética.
bin/tests/test_hook_nao_cobra_congelado.sh:67,117,178 | S, caminhos da linha anterior, app/docs/BACKLOG.md | hook e auxiliares | sim | não | BACKLOG real.
bin/tests/test_hook_nao_escreve_parei.sh:11-14 | S, bin/hook_stop_fila1.py | — | não | sim | leitura textual.
bin/tests/test_hook_nao_para_por_processo.sh:21-50,76 | S, caminhos de hook_le_o_marcador | mesmos | não, ps simulado | sim | raiz sintética.
bin/tests/test_hook_parei_casa_id_inteiro.sh:33-52 | S, bin/{hook_stop_fila1.py,disjuntor.py} | ambos | não | sim | BACKLOG/RELATO sintéticos.
bin/tests/test_hook_parei_com_andavel.sh:17-36 | S, bin/{hook_stop_fila1.py,disjuntor.py} | ambos | não | sim | fixture.
bin/tests/test_hook_parei_so_lei.sh:23-44,54-74 | S, caminhos de hook_le_o_marcador | mesmos | não | sim | fixture.
bin/tests/test_hook_parei_trava_o_item_em_curso.sh:31-48 | S, bin/{hook_stop_fila1.py,disjuntor.py} | ambos | não | sim | fixture.
bin/tests/test_hook_stop_borda.sh:41-49,169-174,352-360,615-616 | S, bin/ | hook, disjuntor, orcamento_contexto, relato_afirma_com_prova, backlog_estado, handoff_sessao, disco_estado, gerar_avais | não | sim | cópia de bin/ e dados sintéticos.
bin/tests/test_hook_stop_saida_valida.sh:14-34,46-53 | S, bin/{hook_stop_fila1.py,disjuntor.py,orcamento_contexto.py,relato_afirma_com_prova.py,tests/afirma_sem_prova_base.txt} | quatro módulos | não | sim | fixture.
bin/tests/test_hora_da_secao_nao_e_futura.sh:17,34-54,118,174 | S, app/docs/RELATO.md, .git | — | sim, relógio e Git blame | não | data real.
bin/tests/test_instrumento_so_com_efeito.sh:11,24-39 | S, .claude/skills/raias-e-pouso/SKILL.md | — | não | sim | texto.
bin/tests/test_interrompidas_estado.sh:22-35,91-93 | S, bin/{interrompidas_estado.py,gerar_estado.py}, app/docs/BACKLOG.md | interrompidas_estado.py | sim, fila e data | não | estado atual.
bin/tests/test_inventario_gerador.sh:6-9 | S, bin/{gerar_inventario.py,placar_grade.py,nome_no_texto.py,relato.sh,tests/test_grade_fonte_em_dados.py,tests/test_grade_publicada.py,tests/test_leis_indice.sh}, app/docs/, app/{folha,ponto}/tests/, app/folha/export.py | gerador, testes, placar, raspador | sim, BACKLOG/RELATO reais | não | demais caminhos [nao verificado] (bin/gerar_inventario.py:378-395).
bin/tests/test_leis_indice.sh:18-35,68-85 | S, app/docs/{CORTES.json,LEIS.md} | — | não | não | falta prova g (x_6_vermelhos.md:459-466).
bin/tests/test_medicao_de_cron_nao_expira.sh:35-75 | S, bin/crons_duracao.py, app/config/{crons.py,orcamento_cron.py,crons_duracao.json} | crons_duracao.py | não, data e crontab simulados | sim | fixture.
bin/tests/test_nome_numa_varredura.sh:5-11,26-42 | S, bin/nome_no_texto.py | nome_no_texto.py | não | sim | textos sintéticos.
bin/tests/test_orcamento_contexto.sh:24-42,73-76,112-115,816 | S, bin/ | hook, _saida_do_stop, orcamento_contexto, marco_de_clear, disjuntor, relato_afirma_com_prova | não | sim | copia bin/ e simula registros.
bin/tests/test_painel_e_do_code.sh:8-26 | S, bin/gerar_estado.py | importar gerar_estado.py | não, tmux simulado | sim | constante do alvo.
bin/tests/test_parei_estaciona_so_a_obra.sh:18-38,160-180,216-306,438-446 | S, bin/ | hook, disjuntor, rc_sem_colher, admissão, acorda, mão única, disco_estado, orçamento, relato_afirma | não | sim | AST e processos próprios.
bin/tests/test_pista_admissao.sh:145-180,724,847,1048,1087-1088 | S, bin/{pista.sh,pista_roda.sh,pista_retorno.sh,suite.sh} | pista, roda e retorno | não, processos próprios | não | falta prova g (x_6_vermelhos.md:524-529).
bin/tests/test_pista_certifica.sh:15-30,58-69 | S, bin/{pista_certifica.sh,recursos.sh,regua.sh,suite.sh} | certificador e recursos | não, Docker e recibo simulados | sim | entradas delimitadas.
bin/tests/test_placar_grade.sh:6-21 | S, bin/{tests/test_grade_fonte_em_dados.py,placar_grade.py,relato.sh,raspar_publico.py}, app/docs/GRADE-MESTRA.{json,md} | teste, placar, trechos de relato | não | sim | grade versionada.
bin/tests/test_pos_push_fecha_o_topo.sh:14-48 | S, bin/{pos_push.sh,push.sh,pre-push.sh} | — | não | sim | leitura textual.
bin/tests/test_prepush_veredito_e_o_rc.sh:24-69 | S, bin/pre-push.sh | — | não, processos simulados | sim | contrato de retorno.
bin/tests/test_prompt_virou_item.sh:17-18,60-61,124 | S, app/docs/{PROMPTS.md,BACKLOG.md}, bin/{gerar_backlog.py,hook_stop_fila1.py} | ambos | sim | não | fila real.
bin/tests/test_raia_declarada_no_estado.sh:17-41,46-77 | S, CLAUDE.md, bin/ | raias_estado.py | não, worktree fictícia | sim | varredura de bin/.
bin/tests/test_raias_viva.sh:19-23,57-84 | S, app/docs/BACKLOG.md, bin/{rc_sem_colher.py,hook_stop_fila1.py,codex_admissao.py,acorda.py,mao_unica.py} | mesmos | sim, HEAD e BACKLOG | não | estado real.
bin/tests/test_rc_sem_colher.sh:96-105,810-820,1169,1599-1608 | S, bin/{rc_sem_colher.py,hook_stop_fila1.py,codex_admissao.py,disjuntor.py,acorda.py,mao_unica.py,orcamento_contexto.py} | mesmos | não, processos da fixture | sim | raiz temporária (bin/rc_sem_colher.py:465-484).
bin/tests/test_rc_sem_colher_trava_vencida.sh:40-70,83-100,124-146 | S, bin/{rc_sem_colher.py,hook_stop_fila1.py,codex_admissao.py,disjuntor.py,acorda.py,mao_unica.py,orcamento_contexto.py,relato_afirma_com_prova.py,codex_limite_estado.py} | mesmos | não | sim | processo próprio.
bin/tests/test_regua_tickets_padrao_de_fatia.sh:16-31 | S, bin/regua_tickets.sh | regua_tickets.sh | não, Git e TICKETS sintéticos | sim | fixture.
bin/tests/test_relato_afirma_com_prova.sh:20-45,54-63 | S, bin/{relato_afirma_com_prova.py,relato.sh,tests/afirma_sem_prova_base.txt} | relato_afirma_com_prova.py | não | sim | textos sintéticos.
bin/tests/test_relato_prova_no_stop.sh:15-41 | S, bin/{hook_stop_fila1.py,relato_afirma_com_prova.py,relato_prova_no_commit.sh,tests/afirma_sem_prova_base.txt,disjuntor.py,orcamento_contexto.py} | mesmos | fixture | não | fechamento transitivo [nao verificado].
bin/tests/test_relato_publica_claude_md.sh:7-29 | S, bin/{relato.sh,raspar_publico.py} | — | não | sim | texto e existência.
bin/tests/test_rito.sh:20-50,90-106,184-214 | S, bin/{rito.py,colher_rc.py,rc_sem_colher.py,disjuntor.py,acorda.py,mao_unica.py,codex_admissao.py,hook_stop_fila1.py} | mesmos | não | sim | Git e logs sintéticos.
bin/tests/test_selo_proporcao.sh:188-190 | S, bin/selo_proporcao.sh, .git | selo_proporcao.sh | sim, HEAD~1 | não | histórico real.
bin/tests/test_sombra_bloco_falhou_rc.sh:5-16,25-49,60-85 | S, bin/sombra.sh | funções extraídas de sombra.sh | não | sim | fixture.
bin/tests/test_sombra_guarda_num_sitio.sh:21-29 | S, bin/sombra.sh | — | não | sim | leitura textual.
bin/tests/test_sombra_texto_todo.sh:3-16,18-57 | S, bin/sombra_regras_pessoais.py | mesmo | não | sim | textos sintéticos.
bin/tests/test_sondas_rollback.sh:8-13,41-72 | S, bin/{sondas_rollback.py,sondas.sh} | — | não | sim | AST/texto.
bin/tests/test_suite_impacto.sh:4 | S, bin/{tests/test_suite_impacto.py,suite_impacto*,volta_intermediaria.sh,vizinhos_da_volta.py,suite.sh,gerar_estado.py}, app/ | testes e instrumentos citados | fixtures | não | fechamento dos imports [nao verificado] (bin/tests/test_suite_impacto.py:110-119,428-434,1283-1300).
bin/tests/test_suite_motivo.sh:19-38,52-75,225-245 | S, bin/{suite.sh,recursos.sh} | ambos | não | não | falta prova g (x_6_vermelhos.md:715-722).
bin/tests/test_suite_pista_c16.sh:17-33,64-75,286-324 | S, bin/{suite.sh,pista_certifica.sh} | ambos | não, Git real só no RED opcional | sim | execução padrão por fixture.
bin/tests/test_suite_pouso_na_pista.sh:61-79,126-150,184-217,1003-1114 | S, bin/{suite.sh,pista_certifica.sh} | ambos | não | não | falta prova g (x_6_vermelhos.md:728-733).
bin/tests/test_suite_rota_pista.sh:37-50,158-172,459-462 | S, bin/{suite.sh,pista_certifica.sh,arvore_do_push.sh} | os três | não | sim | SSH, Git e Docker simulados.
bin/tests/test_suite_sh.sh:20-22,64-96,145-173 | S, CLAUDE.md, .claude/skills/, bin/{suite.sh,recursos.sh} | suite.sh e recursos.sh | não | sim | comando canônico.
bin/tests/test_suite_uma_vez_por_arvore.sh:22-58,63-78,230-233 | S, bin/{arvore_hash.sh,pre-push.sh,regua.sh} | arvore_hash.sh | não | sim | histórico sintético.
bin/tests/test_teto_construtores_fonte_unica.sh:11-15 | S, bin/{codex_admissao.py,codex_vagas.conf}, CLAUDE.md, .claude/skills/ | — | não | não | falta prova g (x_6_vermelhos.md:754-761).
bin/tests/test_trava_teste.sh:41,70,103-107,262-270 | S, bin/, app/docs/{CORTES.json,BACKLOG.md} | trava_teste.sh, demais [nao verificado] | sim | não | BACKLOG real.
bin/tests/test_verificador_grava_so_laudo.sh:23-56,90-95,145-185 | S, bin/, .claude/agents/verificador.md, app/core/esteira_vigia.py | disjuntor, wrapper parcial, orçamento, hook, relato_afirma | não | sim | cópia de bin/ e transcripts sintéticos.
bin/tests/test_vigia_logins_sem_sobreposicao.sh:23-54,66-67 | S, bin/{vigia_logins.sh,vigia_logins_conta.py} | ambos | não | sim | Git, Docker e deploy simulados.
bin/tests/test_vigia_sem_veredito.sh:5-13 | S, bin/vigia_veredito.sh | mesmo | não | sim | logs sintéticos.
bin/tests/test_volta_intermediaria_rc.sh:16-23,63-97,142-145 | S, bin/volta_intermediaria.sh | mesmo | não | sim | ferramentas simuladas.

## 3. A conta

Dos 81, 61 são candidatos pela leitura de arquivos. Deles, 26 têm medida, somando 1.438s. Retiradas as oito provas históricas inconclusivas, sobram 53 elegíveis, 21 com medida, somando 772s. (x_3_tempos.txt:4-152; classificação acima)

Usei o maior dos dois tempos e zero para selo sem medida. Para as varreduras delimitadas a bin/, usei a pasta como dependência, incluindo arquivos novos nela. (x_3_tempos.txt:1-2; x_1_aval.txt:8-9)

R/D = rodados/dispensados entre os elegíveis. SM = rodados/dispensados sem medida.

| Comboio e fonte | R/D, 61 candidatos | SM | Ganho s | R/D, 53 elegíveis | SM | Ganho s |
|---|---:|---:|---:|---:|---:|---:|
| c58, x_4_comboios.txt:1 | 1/60 | 0/35 | 1379 | 1/52 | 0/32 | 713 |
| c57, x_4_comboios.txt:25 | 11/50 | 3/32 | 1158 | 10/43 | 3/29 | 503 |
| 30/12 13:04, x_4_comboios.txt:113 | 3/58 | 2/33 | 1427 | 1/52 | 1/31 | 772 |
| 30/12 03:53, x_4_comboios.txt:228 | 9/52 | 3/32 | 1228 | 9/44 | 3/29 | 562 |
| 29/12 22:18, x_4_comboios.txt:249 | 1/60 | 1/34 | 1438 | 1/52 | 1/31 | 772 |
| 29/12 19:35, x_4_comboios.txt:284 | 0/61 | 0/35 | 1438 | 0/53 | 0/32 | 772 |
| 29/12 14:25, x_4_comboios.txt:364 | 12/49 | 5/30 | 1217 | 9/44 | 3/29 | 562 |
| 29/12 12:33, x_4_comboios.txt:378 | 10/51 | 3/32 | 1169 | 10/43 | 3/29 | 503 |
| 29/12 10:08, x_4_comboios.txt:538 | 1/60 | 0/35 | 1379 | 1/52 | 0/32 | 713 |
| 29/12 02:48, x_4_comboios.txt:611 | 0/61 | 0/35 | 1438 | 0/53 | 0/32 | 772 |
| 28/12 23:47, x_4_comboios.txt:628 | 0/61 | 0/35 | 1438 | 0/53 | 0/32 | 772 |

São onze comboios no anexo, contando o c58 inteiro. A conta considera os intervalos base..topo fornecidos. (x_4_comboios.txt:1-647)

`MAPA.md` sozinho não aciona nenhum dos 53. No comboio de 29/12 22:18, é `app/config/crons.py` que aciona `medicao_de_cron_nao_expira`. (bin/tests/test_medicao_de_cron_nao_expira.sh:35-75; x_4_comboios.txt:249-283)

O

[truncado em 20000 de 29633 caracteres]

## 30/12 17:23 · sessao 3c02ac6b3f2c · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: fechar os briefs das pecas 1 e 2 | onde: CLAUDE.md:285 [nao verificado]

1. **AUSENCIA-UMA-VIGENTE — segue.** Teto de 45/125 e exceção ao mínimo de dez pessoas expressamente autorizados. Vigência e proteção do gravado preservadas. app/docs/CORTES.md:3330, CLAUDE.md:273.
   - Observação 1. A sonda indica somente col558, um dia da 8792. Confirmar a elegibilidade no pouso. [nao verificado] [nao verificado]

2. **FOLHA-GESTAO-ETAPA-4 — segue.** Última volta em 200/300, linhas apenas movidas fora da contagem e gaveta sem filtro. A retirada da marca foi expressamente autorizada. app/docs/CORTES.md:3785,4070.
   - Observação 2. Preservar o teste de igualdade da Resolver. O cabimento do desenho ainda é estimativa. [nao verificado] [nao verificado]

3. **ALÍVIO — segue condicionado ao dossiê.** A integração do import tardio atende ao corte vigente, incluindo a atualização do CLAUDE.md no mesmo pouso. app/docs/CORTES.md:2452.
   - Observação 3. Ganho mínimo de 15 minutos ainda [nao verificado]. Preservar os dois comboios de anotação integral, o teto e a leitura final da cláusula pétrea. CLAUDE.md:352.

4. **ARQUIVO POR MÊS — segue encerrado.** O aval autoriza guardar a construção.
   - Observação 4. A devolução individual continua dependente do arquivo mensal no ar. app/docs/CORTES.md:4068.

Observação 5. Os anexos não existem como arquivos na cópia. Usei os textos fornecidos. O registro dos avais mais recentes permanece [nao verificado].

O rito comum é compatível. O ALÍVIO terá pouso próprio de ferramenta, conforme a L-105. app/docs/LEIS.md:133, CLAUDE.md:172, app/docs/CORTES.md:4066.

## 30/12 17:23 · sessao c2598cbc1b9b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/chamados/services/resolver_caso.py:40

**Item (4) entregue na cópia, dentro do teto.**

| Decisão | Implementação |
|---|---|
| T-1 | Apresentação centralizada em `resolver_caso.py:40`, compartilhada pela lista viva, lavrada e gaveta. |
| T-2 | Reconhecimento por módulo e subcategoria, campos existentes em `models.py:60-61`. |
| T-3 | Rótulos existentes reaproveitados com os acentos do dossiê. `resolver_caso.py:43-50`. |
| T-4 | Avisos traduzidos pelo estado devolvido pelo fio. `resolver_caso.py:58-78`. |
| T-5 | Crivo identificado pelo estado `invalida` e pela marca existente `default do relogio`. `materializacao.py:730`, `resolver_caso.py:60-62`. |
| T-6 | `subcategoria` incluída no `.only()`. `resolver_lavrado.py:70`. Teto de consultas [não verificado]. |
| T-7 | Reutilizado o campo `c.resposta` que o template já consome. `resolver.py:280`, `_resolver_pessoa.html:55`. Compatibilidade em execução [não verificado]. |
| T-8 | Importações no topo e alterações restritas à apresentação. `resolver.py:20`, `resolver_caso.py:10-30`. |

A coluna `resposta_lista` conserva a resposta vigente utilizada na conferência. O botão recebe o assunto traduzido quando precisa exibir o chamado. `resolver.py:271-280`.

### Estados e frases

| Estado | Frase | Onde |
|---|---|---|
| Crivo do relógio | A pessoa respondeu 07:00, e esse horário não está no previsto do dia. Confira a escala; se a hora certa for outra, use Outro horário. | `resolver_caso.py:61` |
| `aplicada` | Resposta registrada no espelho. | `resolver_caso.py:64` | [nao verificado]
| `encerrada_desligamento` | Pergunta encerrada por desligamento. | `resolver_caso.py:64` |
| `aplicavel` | Confirmar registra no espelho. | `resolver_caso.py:65` |
| `ja_satisfeita` | A batida já está registrada. Confirmar apenas encerra a pendência. | `resolver_caso.py:65` |
| `bloqueada_paridade` | As batidas não formam um par de entrada e saída. Confira o dia. | `resolver_caso.py:66` |
| `bloqueada_data` | Não é possível registrar a batida neste dia. Confira a data. | `resolver_caso.py:67` |
| `bloqueada_competencia` | O período está fechado. A confirmação não altera o espelho. | `resolver_caso.py:68` |
| `bloqueada_competencia_entregue` | A folha já foi entregue. A resposta fica guardada para o DP. | `resolver_caso.py:69` |
| `bloqueada_sem_dia_do_fato` | Falta a data do dia. Nada será gravado. | `resolver_caso.py:70` |
| `indisponivel` | Não foi possível conferir o registro. Tente novamente. | `resolver_caso.py:70` |
| `invalida` | A resposta não pode ser registrada no espelho. Confira o horário. | `resolver_caso.py:71` |
| `recusada_paridade` | Pendência encerrada sem nova batida. Se discordar, corrija a batida vizinha. | `resolver_caso.py:72` |
| `recusada_fato_ocupado` | Pendência encerrada: já existe uma batida de tipo oposto perto desse horário. | `resolver_caso.py:73` |
| `espera_declarado_x_gravado` | O registro que seria feito difere do declarado. Aguarde a correção. | `resolver_caso.py:74` |
| Estado desconhecido | Texto original sem o número da pergunta. | `resolver_caso.py:78` |

Horários recebidos da testemunha são preservados, com entrada e saída por extenso. `resolver_caso.py:76-77`.

### Oito mutantes para o Code

Testes em `app/chamados/tests/test_resolver_texto_em_portugues.py`.

| Defeito a plantar | Teste que deve pegar | [nao verificado]
|---|---|
| Retornar os três assuntos crus | `test_tres_leituras_e_acervo:13` |
| Reconhecer pelo prefixo textual | `test_tres_leituras_e_acervo:13` |
| Restaurar o assunto cru na lista viva | `test_tres_leituras_e_acervo:33` |
| Restaurar o assunto cru na lavrada | `test_tres_leituras_e_acervo:33` |
| Restaurar o título cru no botão | `test_tres_leituras_e_acervo:38` |
| Retirar `subcategoria` do `.only()` | `test_tres_leituras_e_acervo:46` |
| Apagar a tradução da recusa do relógio | `test_crivo_do_relogio_na_gaveta:52` |
| Restaurar os avisos crus do fio | `test_aviso_por_estado_e_sem_numero:66` |

### Apetite

| | Linhas | Teto |
|---|---:|---:|
| Produto | 51 inserções + 9 exclusões = **60** | 60 |
| Teste | **90** | 90 | [nao verificado]

Contagem conferida no diff contra a BASE. Sintaxe dos quatro arquivos conferida via AST.

**RED, mutantes e suíte** [não verificado], conforme o rito solicitado. Nenhum commit realizado. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:22 · sessao b9469ddd3887 · - · - · origem=Ronald (tmux)

Dos 27 selos FABRICA examinados, 18 são elegíveis, com economia máxima de **541 segundos (9 min 1 s)**. Oito não têm medida. A classificação, as dependências transitivas e as contas por comboio foram encaminhadas ao agente principal.

Os casos `codex_sonda` e `hook_esperando_com_prova` ficaram de fora por conservadorismo, respectivamente por prova real opcional e dependência de processos vivos (`bin/tests/test_codex_sonda.sh:312`, `bin/tests/test_hook_esperando_com_prova.sh:160,228`). Nenhum arquivo foi alterado.

## 30/12 17:22 · sessao a88880165167 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: reforçar os testes | onde: app/core/tests/test_haiku_cirurgico.py:109

O diff atende ao pedido de produto pela leitura estática. Encontrei três lacunas na cobertura dos testes. A execução permanece [nao verificado]. [nao verificado]

## 1. Caso de origem

- **Já desligado na prévia:** recebe `intake_recusado` com a frase pedida, antes de guardar proposta ou lançar ausência. `app/ponto/services/checar_ausencia.py:24` (diff), `app/core/views_ia.py:963`.
- **Desligado entre a prévia e o sim:** a porta consulta novamente o banco pelo PK, levanta `AusenciaInvalida` antes da escrita e a resposta é traduzida corretamente. `app/ponto/services/checar_ausencia.py:51` (diff), `app/core/views_ia.py:1020`.
- Um `sim` solto após a prévia recusada pode seguir para o modelo, pois nenhuma proposta foi armada. A resposta desse turno está [nao verificado]. `app/core/views_ia.py:894`, `app/core/views_ia.py:934`.

## 2. Tela Lançar ausência

**Preservada.** A função compartilhada reproduz exatamente o filtro anterior e a ordenação por nome. O POST continua buscando o PK dentro da mesma lista, com a mesma frase de recusa. `app/ponto/services/checar_ausencia.py:14` (diff), `app/ponto/views.py:2525`, `app/ponto/views.py:2563`.

## 3. Situações do cadastro

| Situação | Tela | Chat depois do diff |
|---|---|---|
| `ativo` | Aceita | Aceita |
| `afastado` | Aceita | Aceita |
| `ferias` | Recusa | Passa a recusar |
| `desligado` | Recusa | Passa a recusar |

São as quatro situações declaradas no modelo. A restrição adicional sobre quem está em férias corresponde à lista aprovada no pedido. `app/colaboradores/models.py:297`, `app/ponto/views.py:2525`, `app/ponto/services/checar_ausencia.py:14` (diff).

## 4. Outros consumidores

- `views_ia.py` chama diretamente as duas funções. `app/core/views_ia.py:959`, `app/core/views_ia.py:1012`.
- `intake.py` declara os dois caminhos e os resolve dinamicamente. As assinaturas permanecem compatíveis. `app/core/intake.py:108`, `app/core/intake.py:481`.
- O teste de absolvição do range usa colaborador **ativo**, portanto a guarda nova permite que ele continue chegando ao juiz de sobreposição. `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:63`, `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:139`.

Nenhuma regressão nesses consumidores foi identificada pela leitura. A execução está [nao verificado].

## 5. Escopo

| Decisão | Veredito | Evidência |
|---|---|---|
| A-1 | Cumprida | `app/ponto/services/checar_ausencia.py:14` (diff) |
| A-2 | Cumprida | `app/ponto/services/checar_ausencia.py:24` e `:51` (diff) |
| A-3 | Cumprida | `app/ponto/services/checar_ausencia.py:25` e `:52` (diff) |
| A-4 | Cumprida | Import no topo, módulo sem importações de nível superior que criem círculo. `app/ponto/views.py:10` (diff), `app/ponto/services/checar_ausencia.py:1` |
| A-5 | Cumprida | Três arquivos alterados no diff fornecido. `x_1_o_diff.diff:1` |

Contagem das linhas acrescentadas no diff fornecido:

- Produto — 8 no serviço e 2 na view. **10/10**.
- Teste — 1 no golden e 14 nos novos testes. **15/15**. [nao verificado]

`criar_ausencia` permanece intacta no diff. `app/ponto/services/ausencia.py:391`, `x_1_o_diff.diff:1`.

## 6. Achados para a fila

**1. O RED da prévia é insuficiente.** Só verifica `intake_recusado`. Passaria com mensagem errada ou escrita indevida seguida de recusa. Faltam as verificações da frase e da inexistência da ausência. `app/core/tests/test_haiku_cirurgico.py:109` (diff).

**2. Falta testar quem está em férias e a equivalência da lista.** Uma cura que excluísse somente desligados poderia passar nos três testes, apesar de admitir quem está em férias. `app/core/tests/test_haiku_cirurgico.py:94` (diff), `app/colaboradores/models.py:297`.

**3. Falta um selo da localização da guarda.** Uma cura que colocasse a recusa dentro de `criar_ausencia`, acompanhada da recusa na prévia, poderia passar nos três testes e violar o escopo autorizado. `app/core/tests/test_haiku_cirurgico.py:94` (diff), `app/ponto/services/ausencia.py:391`.

O RED do desligamento antes do sim é o mais forte dos três. Força uma instância antiga, ainda ativa em memória, e exige a frase correta e ausência de gravação. Ele detecta tanto a retirada da guarda da escrita quanto o uso indevido da situação em memória. `app/core/tests/test_haiku_cirurgico.py:113` (diff).

**Veredito:** produto aprovado por leitura estática, com três lacunas de teste. Resultados RED/verde executados e dados de produção [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:21 · sessao 81b9b1ed2c46 · - · - · origem=Ronald (tmux)

31 selos conferidos da coluna f=FABRICA. Destes, 24 podem entrar na escolha e 7 devem rodar sempre. A economia máxima deste grupo é 341 segundos, com 9 selos medidos e 15 sem medida (x_3_tempos.txt, anexo).

A bateria `test_rc_sem_colher.sh` usa raízes, processos, Git e registros sintéticos, inclusive o HOME e TMPDIR próprios. Seus 207 segundos entram na estimativa. A dependência transitiva de `bin/orcamento_contexto.py` também deve constar no mapa (`bin/tests/test_rc_sem_colher.sh:96–105`, `:1169`, `:1599`, `bin/disjuntor.py:216`).

A matriz completa, referências por selo e recortes dos comboios foram enviados ao agente principal. Nenhum arquivo foi alterado.

## 30/12 17:21 · sessao 786ad43f848f · O280 · leitura · origem=Code

RESUMO: achado | novas piores 8 candidatas [nao verificado] | causas 3 | proximo: conferir o fim do par usado na segunda passagem | onde: x_3_turnos_com_a_2b.py:1575

Os anexos vieram no texto da pergunta. A cópia local contém o código anterior à 2B. As referências aos anexos seguem a numeração do material fornecido.

## 1. As oito sobras novas

O x_1 mostra somente até três exemplos dos grupos A, C e D. Nenhuma das oito aparece individualmente nesses grupos antes da 2B. O grupo anterior de cada uma permanece **[nao verificado]**.

| Comp. | Marca nova | Trecho do x_1 depois | Tempo desde a primeira E anterior até a S atual |
|---|---|---|---:|
| 01 | 23/12 21:19 | `22-23:43E 23-03:12S 23-04:12E >23-21:19E >24-02:01S` — x_1:360 | 26h18 |
| 11 | 20/11 12:49 | `19-12:48E 19-15:40S 19-16:49E >20-12:49E >20-15:40S` — x_1:195 | 26h52 |
| 11 | 18/11 09:56 | `17-12:33E 17-14:33S 17-15:43E >18-09:56E >18-15:06S` — x_1:196 | 26h33 |
| 12 | 21/11 12:48 | `20-12:49E 20-15:40S 20-16:48E >21-12:48E >21-15:40S` — x_1:281 | 26h51 |
| 12 | 25/11 12:48 | `24-12:48E 24-15:40S 24-16:49E >25-12:48E >25-15:39S` — x_1:282 | 26h51 |
| 12 | 26/11 12:48 | `25-12:48E 25-15:39S 25-16:48E >26-12:48E >26-15:40S` — x_1:283 | 26h52 |
| 12 | 17/12 12:48 | `16-12:49E 16-15:40S 16-16:48E >17-12:48E >17-15:39S` — x_1:284 | 26h50 |
| 12 | 11/12 07:00 | `10-06:53E 10-11:58S 10-12:56E >11-07:00E >11-11:56S` — x_1:285 | 29h03 |

As oito têm a mesma característica. A saída atual ultrapassa 26 horas desde a primeira entrada anterior exibida.

**A diferença relevante da 2B** está entre duas passagens do pareador:

- A primeira considera a próxima saída ao calcular `fim_bloco`. `app/ponto/turnos.py:1339-1343`.
- A segunda, na 2B, começa com `fim = t.saida` e só procura trechos de trabalho fechados quando esse campo existe. `x_3_turnos_com_a_2b.py:1574-1582`.

Quando o bloco contém um par fechado seguido de entrada sem saída, essa segunda passagem pode perder o fim já conhecido e deixar de aplicar o teto de 26 horas. É a hipótese comum às oito novas. A confirmação individual exige conhecer os blocos físicos intermediários e os vínculos **[nao verificado]**.

O x_4 termina na condição `if r.jornadas[e.pk][2] == 'duvida'`, linhas 306-307. O trecho que imprime a classificação individual foi cortado. Sua linha exata **[nao verificado]**.

Portanto, há oito candidatas a regressão e nenhuma regressão individual antes/depois comprovada pelo grupo anterior.

## 2. As 12 sobras por causa

Agrupamento pela figura das marcas, com minutos inteiros conforme o x_1.

| Causa provável | Casos | Minutos | Exemplo |
|---|---:|---:|---|
| Perda do fim conhecido na segunda passagem, prejudicando o teto de 26h | 8 | 1.739 | 25/11 `12:48E 15:39S 16:48E`, 26/11 `12:48E 15:40S 16:50E`. x_1:195-196,281-285,360 |
| Entrada confirmada pela célula, cujo papel não chega ao pareador | 1 | 417 | 28/09 `07:03E 14:00S 19:00E`, célula com `hi 07:03` e `hf 19:00`. x_1:103 |
| Saída anterior faltante, capaz de mudar o dia dentro do envelope de 26h | 3 | 568 | 14/11 `12:48E 14:41S 15:48E`, precedido de 13/11 `12:48E 14:40S 15:49E`. x_1:194,197,286 |
| **Total** | **12** | **2.724** | |

A contagem e os minutos fecham com os totais dos quatro meses. A associação dos mecanismos aos blocos físicos permanece **[nao verificado]**.

## 3. Dia certo ou dúvida legítima

- **Oito casos do teto:** se o par fechado e o início anterior forem os mostrados na tabela, o dia é o da entrada atual. A saída conhecida ultrapassa o envelope de 26h, qualquer que seja a saída faltante intermediária. `app/ponto/turnos.py:398-404`, `app/docs/CORTES.md:3873`.
- **28/09:** o dia da entrada das 07:03 é certo pela célula. A batida intermediária das 14h não cabe nas regras de marca excedente ou pausa declarada e pode fazer a alimentação descartar o papel do dia inteiro. A certeza do dia independe do julgamento da saída das 19h. `app/ponto/turnos.py:1894-1900`, `app/docs/LEIS.md:121`, x_1:103.
- **14/11, 08/11 e 05/12:** há saída anterior faltante e o envelope ainda comporta a continuidade. Se não houver prova de entrada nova ou troca de vínculo, **a resposta certa é ficar em dúvida**. `app/ponto/turnos.py:398-404`, `app/docs/CORTES.md:3873`.

A régua recupera uma `S` gravada imediatamente depois da entrada quando não existe saída física. Isso pode identificar um trecho fechado anterior à última entrada solta e explicar por que a própria régua encontra um dia único enquanto o motor ainda tem dúvida. `x_4_regua.py:227-243`.

## 4. Menor conserto por causa

Propostas em papel. Os alcances e os testes estão **[nao verificado]**. [nao verificado]

### Causa 1 — usar o último trecho fechado mesmo no bloco aberto

Em `x_3_turnos_com_a_2b.py:1575-1582`, retirar a guarda externa `if fim:` e usar o mesmo leitor de pares marcados:

```python
e, ultima = t.entrada.timestamp, None
for a, z in sorted(_pares_marcados(t)) + ([(fim.timestamp, fim.timestamp)] if fim else []):
    if e <= a and (fim is None or z <= fim.timestamp):
        ultima = a if not _par_degenerado((a-e).total_seconds()) else ultima
        e = z
fim = fim if fim and ultima == fim.timestamp else next((b for b in t.batidas if b.timestamp == ultima), None)
```

Em `x_3_turnos_com_a_2b.py:1606`, acrescentar `t.saida and` à condição de `fim_ant`, preservando a incerteza da saída final faltante.

O teste deve reproduzir a figura de dois dias consecutivos com par fechado e última E solta, afirmando o dia e os minutos dos dois pares. A bateria já possui casos de 26h exatas e 26h mais um segundo no diff fornecido. [nao verificado]

**Conta proposta:** 7 linhas de produto introduzidas e 3 de teste, usando a tabela de `app/ponto/tests/test_o280_bateria_da_lei.py:6557`.

### Causa 2 — preservar a entrada já confirmada

Em `app/ponto/turnos.py:1899`, substituir o descarte integral da ata neste ramo:

```python
if not (_par_inteiro or _perna_solta):
    if separadores_v3 is None or _reiv.get(_ini_vao) != 'E' or _ini_vao in out.disputadas:
        continue
    _luzes, _reiv = {_ini_vao}, {_ini_vao: 'E'}
    _orfas, _resto, _iv_acesas = [], [], []
```

A entrada segue pela guarda de colisão existente em `app/ponto/turnos.py:1935`. O teste reproduz as quatro marcas de 27-28/09 com a célula confirmando a entrada.

**Conta proposta:** 4 linhas de produto introduzidas e 3 de teste. [nao verificado]

### Causa 3 — não é conserto, é dúvida legítima

**0 linhas de produto e 0 de teste adicionais**, desde que os casos de saída anterior faltante já presentes na bateria 2B cubram a figura. `x_2_a_2b.diff`, casos 50, 53 e 62. [nao verificado]

## 5. O que segura a 2B de subir para diagnóstico

A cópia registra dois impedimentos:

- A leitura final encontrou perda da dúvida anterior, permitindo afirmar um dia errado. `app/docs/RELATO.md:30500`.
- O conserto posterior está registrado com **30/30 linhas de produto e 37/30 de teste**, aguardando aval para as sete linhas excedentes e nova prova. `app/docs/RELATO.md:3,30514`.

O corte exige a 2B antes de folha, tela ou TXT passarem a consumir o motor novo. O diagnóstico já tem porta própria de leitura em `app/ponto/management/commands/diff_calculador.py:63-80`, conforme `app/docs/CORTES.md:4014`.

**Não há exigência de zerar as dúvidas legítimas para subir.** A exigência é preservar a resposta correta da regra, certificar os casos e provar a igualdade dos consumidores atuais. `app/docs/LEIS.md:138,159`, `app/docs/CORTES.md:3876-3877`.

A pendência do aval de tamanho registrada na cópia é uma decisão de execução.

PERGUNTAS DE LEI: 0

## 30/12 17:19 · sessao cc450183bbe0 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | acordadas 2014 | mecanicas entre 0 e 1762 | proximo: aviso | onde: x_3_conta.txt:3,43-60

## 1. A soma

| Apuração | Acordadas | Turnos | Leitura (milhões) |
|---|---:|---:|---:|
| Total declarado | 2.014 | 11.537 | 2.942,8 |
| Por quem | 2.014 | 11.537 | 2.942,8 |
| Por classe | 2.014 | 11.537 | 2.942,7 |
| Por dia | 2.014 | 11.537 | 2.942,8 |

A conta fecha. A diferença de 0,1 milhão por classe é compatível com o arredondamento do script. (x_3_conta.txt:3,39-60; x_4_regra_do_script.py:115)

## 2. Mecânicas na letra do aval

O x_6 contém as 66 acordadas, somando precisamente 256 turnos. Em 29 há linha anterior, somando 104 turnos. (x_6_proximo_antes_de_cada_largou.txt:2-198)

| Resultado da conferência das 29 | Quantidade | Acordadas |
|---|---:|---|
| Correspondência exata comprovada | 0 | — |
| Outro trabalho demonstrado na amostra | 2 | 827, 1344 |
| Despacho exato indeterminado | 27 | 7, 9, 87, 90, 140, 524, 590, 646, 980, 986, 1086, 1092, 1112, 1142, 1187, 1257, 1331, 1431, 1444, 1473, 1572, 1577, 1643, 1653, 1656, 1664, 1677 |

Fontes: x_6_proximo_antes_de_cada_largou.txt:2-198; x_5_amostra.txt:394-407,650-663.

**O defeito decisivo da medida** é que o script reconhece lançamentos pelo comando `setsid` ou `nohup`. Ele não compara o despacho com o PROXIMO.md. Além disso, encurta os nomes, produzindo identificações como `D`, `P`, `V` e `x`. (x_4_regra_do_script.py:68-86,99)

Há divergências aparentes em 524, 1572, 1577, 1653, 1656, 1664 e 1677. Os nomes registrados para os lançamentos diferem dos passos descritos, mas faltam os comandos completos para estabelecer a correspondência. (x_6_proximo_antes_de_cada_largou.txt:62-63,161-192)

**A conclusão de zero comprovadas entre as cinco da amostra continua de pé.** A 1331, embora tenha recebido o sim previsto no PROXIMO.md, também precisou tratar um aval novo. (x_5_amostra.txt:635-648; x_6_proximo_antes_de_cada_largou.txt:140-141)

## 3. A faixa corrigida

**Contado**

| Universo | Acordadas | Turnos | Leitura (milhões) |
|---|---:|---:|---:|
| Mecânicas comprovadas | 0 | 0 | 0 |
| Marcadas LARGOU pelo script | 66 | 256 | 69,2 |
| LARGOU, descontadas as cinco recusadas da amostra | Até 61 | Até 228 | Até 69,2 |

(x_3_conta.txt:49; x_5_amostra.txt:141-147,394-407,600-610,635-663)

**Estimado**

A faixa anterior de 0–139 é estreita demais. Ela atribui zero possíveis mecânicas a toda a classe LARGOU após examinar apenas cinco casos. Também emprega proporções por classe, embora a amostra tenha sido sorteada por origem e classe. (x_2_leitura.md:33-41,56-67; x_4_regra_do_script.py:100-102)

Reponderando os cinco possíveis casos de ESCREVEU pelos grupos do sorteio e acrescentando os 61 LARGOU restantes, obtém-se este cenário parcial:

| Acordadas | Turnos | Leitura (milhões) |
|---:|---:|---:|
| 0–204 | 0–1.471 | 0–393,6 |

A representatividade da amostra e a distribuição proporcional do gasto são [nao verificado]. Cálculo sobre x_3_conta.txt:4,7,43,49 e x_4_regra_do_script.py:100-102.

O teto comprovável para o universo inteiro é muito mais frouxo, de 1.762 acordadas e 11.509 turnos, descontando as 247 sem turno próprio e as cinco recusadas. O total de mecânicas permanece **não medido**. (x_3_conta.txt:3,45; x_5_amostra.txt:141-147,394-407,600-610,635-663)

## 4. Os dez exemplos

Cinco candidatos cuja natureza mecânica permanece indeterminada:

| Nº | Hora | O que aparece |
|---:|---|---|
| 90 | 27/12 21:30 | Havia pedido pronto esperando a base. |
| 140 | 27/12 23:46 | Havia leitura pronta para largar após a prova verde. | [nao verificado]
| 980 | 29/12 10:07 | Havia sequência de prova e leitura escrita. |
| 1431 | 29/12 23:26 | Havia verificador previsto depois da prova. |
| 1643 | 30/12 05:35 | Havia segunda leitura prevista. |

(x_6_proximo_antes_de_cada_largou.txt:17-18,23-24,98-99,146-147,179-180)

Cinco que parecem mecânicas e não satisfazem o aval:

| Nº | Hora | O que ocorreu |
|---:|---|---|
| 383 | 28/12 09:04 | Corrigiu um lançador defeituoso. |
| 827 | 29/12 06:17 | Investigou provas e abriu outro teste. | [nao verificado]
| 1223 | 29/12 16:13 | Investigou fila presa e alterou lançadores. |
| 1331 | 29/12 19:51 | Tratou um aval novo. |
| 1344 | 29/12 20:28 | Corrigiu um roteiro de medida incompleto. |

(x_5_amostra.txt:141-147,394-407,600-610,635-663)

## 5. O que fica não medido

- Quantas acordadas cumpriram integralmente a definição do aval.
- A correspondência dos lançamentos com cada passo previamente escrito.
- A leitura efetivamente gasta pelas mecânicas.
- O tempo economizável, o custo e o consumo dos subagentes.
- Quantas das 226 mensagens foram automáticas.

[nao verificado]

## 6. AVISO AO RONALD

Ronald, em três dias o Code acordou 2.014 vezes. (x_3_conta.txt:3)  
Foram 226 mensagens, 1.299 resultados de trabalho ou de espera e 110 recados de agentes. (x_3_conta.txt:51-56)  
Houve ainda 220 chamadas de rotina, 138 esperas vencidas e 21 esperas sem causa determinada. (x_3_conta.txt:54-60)  
A ferramenta encontrou 66 acordadas que largaram trabalho, gastando 256 turnos e 69,2 milhões em leitura. (x_3_conta.txt:49)  
Cinco delas foram comprovadamente além do simples despacho previsto. (x_5_amostra.txt:141-663)  
**Ainda não temos a quantidade de acordadas puramente mecânicas, nem seu gasto separado.** [nao verificado]  
O gasto geral foi de 11.537 turnos e 2,943 bilhões em leitura, incluindo texto relido. (x_3_conta.txt:3; x_4_regra_do_script.py:51)  
O tempo economizável e o custo em dinheiro não foram medidos. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:19 · sessao de968f67f669 · - · - · origem=Ronald (tmux)

Conferi 23 selos da coluna f. Classificação preliminar: 19 elegíveis, 7 com medida total de 556 segundos e 12 sem medida. Os quatro excluídos são `test_relato_prova_no_stop.sh`, `test_selo_proporcao.sh`, `test_suite_impacto.sh` e `test_trava_teste.sh` (referências e caminhos enviados ao agente principal).

A prova histórica de `test_suite_motivo.sh` e `test_suite_pouso_na_pista.sh` permanece [nao verificado]. Se ambos continuarem rodando sempre por falta dessa prova, a economia máxima do trecho cai para 221 segundos (x_3 e x_6).

Nenhum teste foi executado nem arquivo alterado. [nao verificado]

## 30/12 17:16 · sessao d0f97323c4e9 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e mutantes | onde: app/core/views_ia.py:945

Diff entregue na cópia, sem commit. [nao verificado]

- **B-1.** Campo `confirmacao` e mensagem HTTP 400 conforme o laço. `app/core/views_ia.py:945`, `app/templates/core/_copiloto.html:176,186`.
- **B-2.** Ausência fora desta volta.
- **B-3.** Corrida com fixture própria, barreira, dois PIDs, fechamento das conexões e conferência de escrita única. `app/core/tests/test_ia_botoes_da_proposta.py:166`.
- **B-4.** Import de `Session` no topo e trava pelo modelo nominal. Motor confirmado como `django.contrib.sessions.backends.db`. `app/core/views_ia.py:21,258`, `app/config/settings/base.py:144`.
- **B-5.** Confirmação pela página antiga preservada. `app/core/tests/test_ia_escala_com_sim.py:86`.

**Teto acumulado conferido pelo diff contra o pai da BASE**

| | Base | Acréscimo | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 110 | 5 | 115 | 115 |
| Teste | 230 | 35 | 265 | 270 | [nao verificado]

Contra a BASE, são 6 linhas de produto inseridas e 2 removidas, além de 40 linhas de teste inseridas e 4 removidas. A substituição da trava já integrava a contagem original. [nao verificado]

**Cinco mutantes para o Code plantar**

| Defeito | Teste que deve acusar | [nao verificado]
|---|---|
| Voltar a enviar clique em `pergunta` | `test_smoke_operador_botoes.py:54` |
| Remover a leitura de `confirmacao` | `test_ia_botoes_da_proposta.py:167` |
| Remover o tratamento do HTTP 400 | `test_smoke_operador_botoes.py:52` |
| Restaurar `request.session.model` | `test_e1_v7_catracas.py:387` |
| Remover `select_for_update` | `test_ia_botoes_da_proposta.py:74` |

`git diff --check` passou. Suíte, RED e mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:15 · sessao a937f5833727 · ESPERA-O-ATESTADO · leitura · origem=Code

RESUMO: achado | cabe sim | proximo: RED e conferencia da gaveta em obra | onde: app/chamados/services/tarefa_do_dia.py:839

## 1. Caso de origem

- A resposta Atestado materializa uma ausência pela porta existente. Sem comprovante, ela nasce aguardando documento, com prazo (`app/chamados/services/materializacao.py:1142`, `app/ponto/services/ausencia.py:1112`).
- A carga expande a ausência pelos dias cobertos e entrega o próprio objeto ao juiz (`app/ponto/turnos.py:2906`, `app/ponto/turnos.py:3426`).
- O juiz encontra os marcos vencidos sem batida, escreve `ausencia_aguarda_documento` e oferece `entregar_documento/colaborador` (`tarefa_do_dia.py:328-333`).
- **O dono se perde nas linhas 839-841**, onde somente `RESPONDER` com pergunta pendente no aplicativo dá dono ao colaborador.
- Sem outro dono, sai `fio='nada'`, `rota=None` e a porta publicada é `None` (`tarefa_do_dia.py:862`, `tarefa_do_dia.py:869`, `tarefa_do_dia.py:1234`). [nao verificado]
- A Folha traduz esse fio para `sem_acao_disponivel` (`app/folha/retrato_folha.py:224-234`).

## 2. Regra literal proposta

Em `app/chamados/services/tarefa_do_dia.py:333`, acrescentar ao ramo que já pede o documento:

```python
if aus.prazo_documento:
    linha['prazo_documento'] = aus.prazo_documento
```

Imediatamente antes do último `return tarefa`, na linha 810, depois do Resolver dia e da ação do DP:

```python
prazo = next((i['prazo_documento'] for i in tarefa['instancias']
              if i.get('prazo_documento')), None)
if tarefa['fio'] == 'nada' and prazo:
    from chamados.veredito_lavrado import _hoje
    if prazo >= _hoje(self.agora):
        responde = any(p.pk in self._pendentes_app
                       for p in self._perg.get((cid, dia), ()))
        return dict(tarefa, fio='colab', rota='porta_app',
                    prazo_documento=None if responde else prazo)
```

- `_hoje(self.agora)` usa o dia civil local do instante recebido. O próprio dia do vencimento ainda vale (`app/chamados/veredito_lavrado.py:95-104`, `app/ponto/services/ausencia.py:1455-1457`).
- Em `porta_da_tarefa`, linha 1236, transportar o prazo quando presente. Conservar `acao=None`, fila vazia e os verbos existentes. Assim não nasce botão administrativo (`app/folha/portas_retencao.py:391`).
- A nova exceção é o corte literal do aval. A precedência anterior continua regida pela L-129 e pela escada publicada (`app/docs/LEIS.md:151`, `app/docs/CORTES.md:841`).

## 3. O prazo viaja

| Etapa | Campo e sítio |
|---|---|
| Ausência | `prazo_documento`, DateField opcional. `app/ponto/models.py:792` |
| Juiz | `instancias[].prazo_documento` → `tarefa['prazo_documento']`. `tarefa_do_dia.py:333,810` |
| Porta | `porta['prazo_documento']`. `tarefa_do_dia.py:1236` |
| Publicação | `_acao_publicada` converte para ISO, dentro de `registro['acao']`. `app/folha/portas_retencao.py:149,405` |
| Lote | `tarefas_retencao[].acao.prazo_documento`. `app/folha/fora_da_folha.py:264-293` |
| Foto | `montar_linhas` guarda `tarefas_retencao` no JSON. `app/folha/retrato_folha.py:1448-1470`, `app/folha/models.py:455` |
| Gravação | `update_or_create` da foto. `app/folha/management/commands/lavrar_retrato_folha.py:76` |
| Gaveta | `linha_do_colab`, `portas_e_dias_da_linha`, `o_que_fazer`. `app/colaboradores/views.py:1234-1245` |

Foto antiga sem prazo conserva o dono e os textos que tinha. No caso de origem, continua Sem ação disponível/Sem porta até a nova lavra (`retrato_folha.py:225,240,587-608`).

## 4. Onde entra a frase

Centralizar `Espera o documento ate DD/MM` na função existente `texto_das_portas_gravadas`, lendo o prazo ISO opcional (`app/folha/portas_retencao.py:477-480`).

| Local atual | Alteração proposta |
|---|---|
| Responsável da linha da Folha | `_rotulo_do_dono_publicado` inclui a frase mesmo com dono único. `retrato_folha.py:640-645,1056-1059` |
| Sem porta por dia | A apresentação passa a ler a publicação nova. `retrato_folha.py:603,1209-1214` |
| Responder no app, foto | Usar a frase quando houver prazo publicado. `retrato_folha.py:606` | [nao verificado]
| Responder no app, consulta vigente | Manter Responder no app quando a porta vigente for uma pergunta. `retrato_folha.py:1228-1242` |
| O que destrava, gaveta | Liberar os rótulos diários também para dono único com prazo; reaproveitar a composição existente. `retrato_folha.py:587,1293-1320` |
| O que segura, consulta individual | Usar o texto do prazo antes do `DESTRAVA` genérico. `fora_da_folha.py:358-364` |

Os textos genéricos de `DESTRAVA` continuam atendendo os demais casos (`fora_da_folha.py:47-57`). O HTML já imprime o responsável recebido (`app/templates/folha/_gestao_lista.html:38`).

## 5. Leitores e contadores

| Leitor | Efeito |
|---|---|
| Folha | `dias_por_fio`: nada −6, colab +6 no recorte correspondente. `fora_da_folha.py:264-297` |
| Cartório do Retrato | Passa a gravar o fio colab. `retrato_folha.py:1444-1470` |
| Barra, PDF e Raio-X | Herdam a classificação e o rótulo. Contam pessoas, conforme os demais dias de cada pessoa. `retrato_folha.py:640-682,964-1030` |
| Vigia do fio | Aumenta `fio_vivo`, reduz os baldes anteriores sem porta. `app/chamados/services/vigia_fio.py:391-419` |
| Vigia de alcance | Aumenta `alcance_porta_app`; o alcance do admin permanece. `vigia_fio.py:644-665` |
| Furo sem canal | Aumenta `com_porta_app`, reduz `total` sem canal. `app/chamados/services/furo_sem_canal.py:98-118` |
| Retido calado | Pode reduzir `calados` ou `roteados` por pessoa, depois da foto. `app/folha/vigia_retido_calado.py:73-97` |
| Pauta dos discordantes e beco C11 | Excluem esses dias caso estejam em seus respectivos universos. `app/ponto/services/pautas_dos_discordantes.py:87-96`, `app/escala/services/cadastro_realidade.py:552-559` |
| Gestão de campo | Lê exigências por pergunta e verbo. Sem alteração. `app/core/views_gestao_campo.py:88-105,187-203` |
| Aplicativo | Lê exigências por pergunta. Sem alteração. `app/api/views.py:2511-2526` |
| Calendário | Lê instâncias e ações de validação. Sem alteração. `app/colaboradores/services/calendario.py:150-170,272-275` |
| Fila | Lê perguntas vivas e verbos existentes. Sem alteração. `app/chamados/juizes.py:2870-2886`, `app/chamados/services/verbos.py:30-62` |
| Cartório de ponto e backfill | O primeiro julga a célula; o segundo lê ações por instância. Nenhum ganha ação nova. `app/chamados/management/commands/backfill_fio_morto_e4b.py:86-118` |

As mudanças de classificação são desejadas pelo aval. O total de bloqueados, os dias retidos e as contas permanecem pelo universo existente (`retrato_folha.py:151-159`, `fora_da_folha.py:122-139`). Os números absolutos dos vigias e da barra de pessoas são [nao verificado].

## 6. Cobrar todos

A cobrança parte dos chamados vivos com verbo `cobrar`, dependente de pergunta sem resposta. A confirmação recalcula o verbo e revalida sob trava (`app/chamados/catalogo/natureza.py:43-73`, `app/chamados/views_cobrar.py:67-92,173-183`).

A mudança proposta publica o dono do dia e preserva os créditos, os verbos e as perguntas. Esses seis dias continuam fora de Cobrar todos. A existência de cobrança independente para a mesma pessoa é [nao verificado].

## 7. Nada se perde

- **Resolver dia**, inclusive em competência encerrada quando já oferecido. Continua antes da nova regra (`tarefa_do_dia.py:783-810`).
- **Competência trancada.** Continua saindo antes do exame da ausência (`tarefa_do_dia.py:239-247`).
- **Admin ou outra resposta.** As rotas existentes continuam ganhando antes do último degrau (`tarefa_do_dia.py:839-863,801-809`).
- **Documento enviado.** O envio transfere a ausência para `aguardando_decisao` no mesmo ato, e o juiz oferece decidir ao admin (`app/ponto/services/ausencia.py:1217-1241`, `tarefa_do_dia.py:335-336`).
- **Sem prazo ou vencido.** Permanece como hoje. A rotina das 08:41 encaminha o vencido ao DP (`app/ponto/services/ausencia.py:1452-1471`, `app/config/crons.py:791`).
- **Atestado de vários dias.** A pendência do aplicativo é consultada pela chave do próprio dia. A frase de espera não invade o dia com pergunta aberta (`tarefa_do_dia.py:750,695-709`).
- **Dia sem trabalho.** Não gera a ação de entregar documento (`tarefa_do_dia.py:307-316`).
- A variante `absorcao_aguarda_documento` existe separadamente. A proposta se limita à razão indicada no aval, `ausencia_aguarda_documento` (`tarefa_do_dia.py:201-202,331-333`). Seu alcance com prazo não consta da sonda [nao verificado].

## 8. Sonda de 30/12

Os seis dias abaixo mudam de nada para colab, pela regra proposta em `tarefa_do_dia.py:810`. Fonte: registros D do anexo.

| Pessoa | Dia | Competência | Prazo |
|---|---|---|---|
| col304 | 21/12/2026 | 01/2027 | 05/01 |
| col304 | 22/12/2026 | 01/2027 | 05/01 |
| col304 | 23/12/2026 | 01/2027 | 05/01 |
| col304 | 24/12/2026 | 01/2027 | 05/01 |
| col1012 | 27/12/2026 | 01/2027 | 04/01 |
| col327 | 30/12/2026 | 01/2027 | 06/01 |

**Confere com o aval. 6 dias, 3 pessoas.** Dos sete dias sem responsável enumerados, sobra um, col284 em 29/12/2026, competência 01/2027, cuja razão é `dia_sem_trabalho` (`tarefa_do_dia.py:307-316`).

Os sete dias com dono admin permanecem. A sonda informa 22 aguardando documento, mas enumera 14 colab-dias. O restante do universo é [nao verificado]. A barra da Folha ainda possui o balde Hoje, quando todos os dias sem fio são de hoje em diante (`retrato_folha.py:531-538`).

## 9. Juiz em obra

- E3-MORRE e E3-RESTO-R2 estão fechadas (`app/docs/BACKLOG.md:760,780`).
- ARQUIVO-DO-MES-DEVOLVE-UM-NO-CALENDARIO está aberta e cita precisamente o ramo da tranca do juiz. Espera o arquivo por mês (`app/docs/BACKLOG.md:3029`). Alteração efetiva em sua cópia [nao verificado].
- **Achado de coordenação:** FOLHA-GESTAO-ETAPA-4, fatia 2, vai trocar a gaveta da pessoa pela da Resolver para quem tem acesso (`app/docs/BACKLOG.md:3120`, `app/docs/CORTES.md:3785,4070`).
- Nesta cópia, a Folha ainda abre o painel do colaborador (`app/templates/folha/_gestao_lista.html:34`). Conferir a fatia 2 antes de construir, para que a frase continue aparecendo na gaveta chamada pela Folha, sem criar caso na Resolver. A implementação daquela fatia é [nao verificado].
- A posição de PARCIAL-NAO-E-DIA consta do aval fornecido, mas seu registro nesta cópia é [nao verificado].

## 10. Processo antigo e foto antiga

O risco entre merge e recarga é um leitor novo importar um símbolo ausente no módulo antigo residente. Essa falha já está registrada (`bin/import_tardio_contra_o_ar.py:1-14`, `app/docs/BACKLOG.md:3027`).

Reaproveitar `texto_das_portas_gravadas`, manter assinaturas e ler o campo opcional com `.get`. Mesmo entre versões, o prazo novo pode ser ignorado e a apresentação divergir temporariamente. Relavrar a foto após a recarga (`app/folha/portas_retencao.py:477`, `lavrar_retrato_folha.py:76`). A execução dessa transição é [nao verificado].

## 11. Testes atuais [nao verificado]

Em `app/chamados/tests/test_e3_degrau_dono_e_porta.py`:

- Linha 95, `test_L10_documento_sem_porta_continua_sem_dono`.
- Linha 156, `test_C10_documento_sem_porta_nao_da_colab`.

Ambos testam entrega de documento sem prazo na camada anterior ao novo degrau. Conservam a expectativa `nada`; explicitar **sem prazo** nos nomes. Não encontrei teste atual que afirme `nada` para prazo futuro. [nao verificado]

O selo `test_juiz_nao_consulta_prazo_nem_repete_predicado_app`, linha 382, continua válido porque examina `_portas_da_tarefa`. A matriz E3 não contém `aguarda_documento` (`app/docs/e3_v8_matriz.txt:9-26`).

## 12. Conta contra o teto

Estimativa por arquivo, a confirmar no diff [nao verificado].

| Produto | Linhas | Sítios |
|---|---:|---|
| `app/chamados/services/tarefa_do_dia.py` | 13 | 333,810,1236 |
| `app/folha/portas_retencao.py` | 10 | 149,477 |
| `app/folha/fora_da_folha.py` | 3 | 358 |
| `app/folha/retrato_folha.py` | 23 | 587,606,640,1228 |
| **Total** | **49/60** | |

Testes estimados em **121/130**, reaproveitando as fixtures abaixo. Cabe nesta cópia. Eventual adaptação à gaveta em construção não está incluída [nao verificado]. [nao verificado]

## 13. Arquivos de teste, RED e defeitos [nao verificado]

| Teste proposto | Afirmação | Base para reutilizar | [nao verificado]
|---|---|---|
| `test_RED_espera_documento_so_no_degrau_final` | Prazo, relógio, Resolver, DP, tranca, demais respostas e período de vários dias. | `app/chamados/tests/test_e2_tarefa_do_dia.py:376,1096` |
| `test_RED_atestado_respondido_espera_documento_na_folha` | Caso literal 21/12/2026, comp. 01/2027, linha e gaveta dizendo 05/01. | `app/folha/tests/test_dono_cadastral_do_dia.py:125-188` |
| `test_RED_prazo_publicado_na_foto_unica_e_mista` | Transporte, JSON, foto antiga e textos por data. | `app/folha/tests/test_retrato_porta_pelo_motivo.py:407-420` |
| `test_RED_espera_documento_fica_fora_de_cobrar_todos` | Novo dono colab, zero cobrança por esse dia. | `app/chamados/tests/test_e5b_cobrar_massa.py:58-90` |

Oito defeitos para plantar:

1. Promover antes do Resolver dia (`tarefa_do_dia.py:783`).
2. Promover antes da ação do DP (`tarefa_do_dia.py:808`).
3. Sobrescrever o dono existente de outra resposta (`tarefa_do_dia.py:801`).
4. Aceitar prazo ausente (`tarefa_do_dia.py:810`, sítio proposto).
5. Aceitar prazo vencido (`tarefa_do_dia.py:810`).
6. Usar relógio próprio ou excluir o dia do vencimento (`app/chamados/veredito_lavrado.py:95`).
7. Descartar o prazo na foto ou suprimir a frase com dono único (`portas_retencao.py:149`, `retrato_folha.py:587`).
8. Incluir entrega de documento em Cobrar todos (`app/chamados/views_cobrar.py:173`).

**Rito:** mão única, pois toca `folha/`. Exige leitura final no Opus após verificador Codex, suíte e defeitos plantados (`CLAUDE.md:163-178`). Juízes novos = 0. O teto e a exceção de impacto abaixo de 10 pessoas estão expressamente autorizados no aval anexo. [nao verificado]

**Registro sem construir:** o servidor oferece Anexar comprovante pelo chamado `ausencia_colab`. A ausência materializada da resposta segue outra origem (`app/api/views.py:1046-1066`, `materializacao.py:1170-1178`). A tela nativa é [nao verificado].

Leitura somente. O arquivo `x_1_aval.txt` e os metadados Git não estavam disponíveis na cópia. Usei o anexo e `rg`. Duas janelas de teste de uma subleitura excederam a dieta. Nenhum arquivo foi criado, alterado ou apagado. Nenhum teste foi executado. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:14 · sessao 6d4a1532a544 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | acordadas 2014 | mecanicas entre 0 e 139 | proximo: conferencia | onde: x_2_conta.txt

**AVISO AO RONALD — ESMERIL-DA-FABRICA**

A faixa é uma extrapolação da amostra. Nenhuma das cinco acordadas classificadas como LARGOU satisfez a definição do aval. (x_1_aval.txt:5, x_4_amostra.txt:383,827,1223,1331,1344)

### 1. Por quem

| Origem | Acordadas |
|---|---:|
| Mensagem atribuída ao Ronald | 226 |
| Resultado de trabalho | 192 |
| Espera com resultado | 1.107 |
| Espera vencida | 138 |
| Rotina — gancho de parada | 134 |
| Rotina — despertador | 53 |
| Rotina — retomada depois do clear | 33 |
| Recado de agente | 110 |
| Espera antecipada sem motivo identificado | 14 |
| Espera não medida | 7 |
| **TOTAL** | **2.014** |

Fonte de todas as linhas: x_2_conta.txt:51-60.

Das 12 mensagens examinadas na amostra, nenhuma é comprovadamente automática. A mensagem 1396, «segue», tem origem incerta. Os despertadores 581, 1706, 1923 e 1999 e a retomada 1782 já estão classificados como rotina. As mensagens 1080, 1104 e 1129 são trechos de avais. Assim, há **zero reclassificações comprovadas**, e o número real de mensagens automáticas entre as 226 permanece não medido. (x_4_amostra.txt:581,1080,1104,1129,1396,1706,1782,1923,1999)

### 2. Conferência da regra do script

Examinei as 85 acordadas da amostra pelos comandos e pelas falas disponíveis. A letra do aval exige resultado colhido, próximo passo previamente escrito no PROXIMO.md e ausência de decisão nova. (x_4_amostra.txt, x_1_aval.txt:5)

| Classe do script | Total | Amostra | Mecânica na letra do aval | Não | Indeterminada |
|---|---:|---:|---:|---:|---:|
| Largou | 66 | 5 | 0 | 5 | 0 |
| Só colheu e anotou | 181 | 8 | 0 | 8 | 0 |
| Só leu | 298 | 11 | 0 | 11 | 0 |
| Só voltou a esperar | 87 | 6 | 0 | 6 | 0 |
| Escreveu | 1.056 | 38 | 0 | 33 | 5 |
| Commit ou pouso | 70 | 5 | 0 | 5 | 0 | [nao verificado]
| Abriu agente | 9 | 2 | 0 | 2 | 0 |
| Chegou junto, sem turno próprio | 247 | 10 | — | — | 10 |
| **Total** | **2.014** | **85** | **0** | **70** | **15** |

Fonte: x_2_conta.txt:43-50 e x_4_amostra.txt, pelos números abaixo.

- **a) Possíveis despachos mecânicos:** 578, 799, 987, 1509 e 1547. Falta demonstrar o passo anterior e a ausência de decisão.
- **b) Só anotou, com trabalho já andando:** 162 e 1047. Possíveis: 198, 242, 778, 907, 936, 1547 e 1995.
- **c) Só conferiu estado ou esperou:** 1007, 1043 e 1999. Possíveis: 939 e 1547.
- Os cinco LARGOU recusados são 383, 827, 1223, 1331 e 1344.
- Os demais casos com turno próprio ficaram fora de a), b) e c) pela atividade observada na amostra.

Referências: x_4_amostra.txt, identificadores das acordadas acima.

O próprio juiz distingue resultado sem colher de resultado colhido sem etapa seguinte. Essa distinção não aparece demonstrada pelo classificador da medida. (bin/rc_sem_colher.py:74-75)

### 3. Total corrigido e gasto

A faixa aplica, dentro de cada classe, a proporção de casos confirmados até a proporção que inclui os possíveis. Para turnos e leitura, aplica a mesma proporção aos gastos da classe. A representatividade da amostra e essa distribuição de gastos são hipóteses [nao verificado].

| Grupo | Acordadas (% do total) | Turnos (% do total) | Leitura em milhões (% do total) |
|---|---:|---:|---:|
| a) Mecânica pelo aval | 0–139 (0–6,9%) | 0–1.238 (0–10,7%) | 0–315,6 (0–10,7%) |
| b) Só anotou | 45–193 (2,2–9,6%) | 150–729 (1,3–6,3%) | 38–184,5 (1,3–6,3%) |
| c) Só leu ou esperou | 56–99 (2,8–4,9%) | 121–396 (1,1–3,4%) | 30,4–100 (1–3,4%) |
| Demais, com turno próprio | 1.392–1.666 (69,1–82,7%) | 9.670–11.266 (83,8–97,6%) | 2.469–2.874,4 (83,9–97,7%) |
| Sem turno próprio | 247 (12,3%) | 0 | 0 |
| **Total observado** | **2.014** | **11.537** | **2.942,8** |

Cálculo sobre x_2_conta.txt:3,43-50 e a classificação acima. Os máximos individuais não são somáveis porque o caso 1547 admite mais de uma classificação.

Pela definição estrita do aval, ficam fora de a) aproximadamente **89,3% a 100% dos turnos e da leitura**, incluindo b) e c). A faixa depende das hipóteses acima. (x_2_conta.txt:3,43-50)

### 4. Dez exemplos

**Cinco de atividade mecânica no sentido amplo (b/c).** Não há cinco exemplos comprovados na letra estrita do aval.

| Linha | Hora | O que ocorreu |
|---:|---|---|
| 162 | 28/12 00:52 | Colheu os resultados com as duas vagas ocupadas e rearmou a espera. |
| 1007 | 29/12 10:33 | Conferiu a saída da espera e os arquivos existentes. |
| 1043 | 29/12 11:18 | Cinco minutos sem resultado, nova espera armada. |
| 1047 | 29/12 11:30 | Registrou a suíte verde enquanto a bateria já rodava. | [nao verificado]
| 1999 | 30/12 16:22 | Conferiu o estado da fila após o clear não executado. |

**Cinco que parecem mecânicas pela classificação LARGOU.**

| Linha | Hora | Por que não são |
|---:|---|---|
| 383 | 28/12 09:04 | Corrigiu o lançador que pedia um anexo inexistente. |
| 827 | 29/12 06:17 | Investigou provas e escolheu testar um acerto de desempenho. |
| 1223 | 29/12 16:13 | Investigou fila presa e alterou lançadores. |
| 1331 | 29/12 19:51 | Recebeu um aval novo e preparou seu registro. |
| 1344 | 29/12 20:28 | Encontrou roteiro incompleto e corrigiu a medida. |

Fonte dos dez exemplos: x_4_amostra.txt, respectivos identificadores.

### 5. Não medido

- O conteúdo histórico do PROXIMO.md imediatamente anterior a cada resultado e a correspondência com cada despacho [nao verificado].
- O código do script classificador, seus filtros de escrita, critérios de lançamento, reconhecimento de mensagens automáticas e seleção da amostra [nao verificado].
- A margem estatística da extrapolação. Os cinco LARGOU examinados não permitem excluir despachos mecânicos entre os outros 61 [nao verificado].
- A divisão causal do trabalho entre avisos consecutivos. Há 247 avisos sem turno próprio e o trabalho pode continuar de uma acordada para outra. (x_2_conta.txt:45)
- Tempo efetivamente economizável, leitura única, custo monetário e consumo dos subagentes [nao verificado]. A conta exclui a escrita dos subagentes e três turnos anteriores ao primeiro aviso da janela. (x_2_conta.txt:1)

A conferência usou os anexos reproduzidos na mensagem. Os quatro arquivos avulsos não foram encontrados na cópia local. [nao verificado]

_8890 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
