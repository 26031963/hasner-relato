# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 16:20** · publicado em **23/12/2026 16:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 16:20 · sessao 97c9e1476360 · - · - · origem=Ronald (tmux)

**O200 — FECHAR.** Pousada em 08/10, `6c53bc46` (anexo `BACKLOG.md:1669`; cópia `app/docs/BACKLOG.md:1667`).

- PINO e juiz leem `classificar_posicao` e `raio_do_posto`. O primeiro traduz a classe em cor, enquanto o escritor grava o alerta. O cadastro recusa raio ≤ 0, e o vigia conta inválidos. `app/colaboradores/views.py:2667-2700,884-891`, `app/ponto/services/geofence.py:95-123,169-206,254-302`, `app/colaboradores/services/geofence_raios.py:35-75`.
- Medido em 08/10: 320/25.539 batidas retiradas do vermelho, contador 54→48, zero postos inválidos de 226, zero alertas nesses postos de 5.289. Anexo `BACKLOG.md:1669`, `app/ponto/services/geofence.py:186-188`. Colabs/dias/minutos por competência [nao medido]. Sonda proposta: classificador puro sobre batidas e postos do universo, confronto de classe com `_geo_do_pino`, agrupamento por competência; `raios_fora_do_padrao()` para cadastro. O teste cobre o caso original, paridade e persistência do vermelho confiante. `app/colaboradores/tests/test_o200_pino_geo_le_o_juiz.py:128,181,204,246,303`.
- Saída de cadastro/vigia já disponível. L-001/L-002, `app/docs/LEIS.md:59-60`; corte JUIZ-CLASSIFICAR-POSICAO-NASCE `app/docs/CORTES.md:93,560`. Zero volta. Dependência de outra obra viva para confirmar a cura [nao verificado].

**O196 — OBRA, viva.** Anexo `BACKLOG.md:1665`, cópia `app/docs/BACKLOG.md:1663`; decisão expressa da ENTRADA em `app/docs/RELATO.md:8996`, espera PAR reiterada em `:13501`. A PAR encerrou sem pouso em 17/12 14:35 (`app/docs/BACKLOG.md:2195`), liberando a espera antiga.

- `foto()` fotografa somente FechamentoMensal e RUBRICAS. O apply chama a função real, que também lavra DiaPago motor e oráculo. `app/ponto/management/commands/recalcular_fechamento.py:57-71,117-135,155-164`, `app/ponto/services/fechamento.py:1460-1472,1536-1554`, `app/ponto/services/dia_pago.py:359-382`. A foto continua incompleta.
- Medidas de 05/10 no anexo: motor 10.720→10.759 linhas, oráculo 7.703→9.221 linhas e 387→463 colabs; 568 elegíveis, 572 mensais, nenhum elegível perdido. 13/12 na sombra: 597 colabs com linha diária, 625 na mensal, 22.288 linhas de dia (`app/docs/BACKLOG.md:1663`, `app/docs/RELATO.md:8996`). Minutos [nao medido]. Sonda: ler `universo_da_competencia` (`app/ponto/services/fechamento.py:511,548-573`), `foto()` e DiaPago nas duas versões; comparar snapshots existentes por `(colab,versao,tipo,data)` e rubricas, converter horas em minutos, separar ajuste sem data. Sem snapshots anteriores não se determina delta diário.
- Cabe na própria porta de relavratura, com foto das duas tabelas e rótulos de unidades; o script paralelo `bin/snapshot_relavratura_10_2026.py:5-8,26,34` passa a lê-la. L-001/L-002/L-003 (`app/docs/LEIS.md:59-61`) e L-095 (`:115`). Proposta de teto: duas voltas, uma para foto/selo e outra para migrar o consumidor e conferir. Arquivos `recalcular_fechamento.py`, `bin/snapshot_relavratura_10_2026.py` e selo existente da porta. Campos de DiaPago derivados da autoridade `app/ponto/services/dia_pago.py:33-43`; a cura de foto não requer modificar a lavra, motor, escala, vínculo ou gravado exportado. Apply real em exportada exige `!` (`CLAUDE.md:193-196`). O121 lê calendário e TXT, DIA consome a lavra, portanto alinhar com essas donas caso ampliem escopo para escrita (`app/docs/BACKLOG.md:1414,1943`). Nenhum dinheiro errado provado pela fotografia incompleta.

**O235 — FECHAR.** Pouso em 13/12 15:39, hash `59562219b`, inteira 20.101 rc0, smoke de leitura nas duas cascas, sem abertura pelo navegador (`app/docs/RELATO.md:9663,9667`). Anexo `BACKLOG.md:1687`, cópia `app/docs/BACKLOG.md:1685`.

- Wizard atual declara vazio→60 na criação, vazio conserva na edição, zero sujeito à validação; HPD sem par de pausa segue modo da escala e conferência mínima acima de seis horas (`app/templates/escala/wizard_tipo_escala.html:99,112,443-460`). Porta `wizard_salvar` → `salvar_tipo` (`app/escala/views_wizard.py:98-108`, `app/escala/services/cadastro_tipo.py:240-248,265-270`); modelo default 60 (`app/escala/models.py:109`); provas da porta em `app/escala/tests/test_o235_ajuda_do_intervalo.py:29,45,57`.
- Medido antes da cura em 10/10: 355 tipos, 333 em 60, 22 digitados, zero em zero; 169 colabs na sombra de 13/12 (`app/docs/RELATO.md:8569`; anexo `BACKLOG.md:1687`). Dias/minutos [nao medido]. Sonda de exposição atual: vincular tipos e HPD sem par aos dias da competência, usando a jornada efetiva; medir rubricas Diapago existentes nesses dias. Intenção histórica sobre digitação do vazio [nao verificado] por ausência de trilha descrita no backlog.
- Aviso simples já entregue. L-002/L-003, `app/docs/LEIS.md:60-61`; ENTRADA já decidiu aviso em `app/docs/RELATO.md:8549,8579`. Zero volta. Não depende de mexer em juiz em curso.

**ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA — viva, CADASTRO/ESPERA ! conforme escopo.** Registrada em 10/10 e confirmada estruturalmente na cópia (`app/docs/BACKLOG.md:1385`).

- EmpresaAdmin tem somente `regime_trabalhista` readonly, sem `SoLeitura` ou lista de campos. Os oito campos HE seguem expostos (`app/colaboradores/admin.py:7-20`, `app/colaboradores/models.py:58-117`). A porta de produção `atualizar_empresa()` grava pelo modelo (`app/colaboradores/services/estrutura.py:18-22`), os commands passam por ela (`app/ponto/management/commands/diff_janela_he.py:101-103`, `aplicar_janela_he_total.py:119,125`). A tela ordinária de empresa escreve sete chaves via essa porta, sem os oito campos HE (`app/colaboradores/views.py:625-628`).
- Impacto potencial provado pelos consumidores (`app/core/configuracao_efeito.py:219-237`, `app/ponto/motor_calculo_v2.py:1615,1633,1748`, `app/folha/export.py:1111`). O censo O223 mediu 15 campos expostos, oito HE, em 10/10 (`app/docs/BACKLOG.md:1385`, `app/docs/LEIS.md:64`). Ocorrência real por acesso, dias, colabs e minutos [nao medido]. Sonda: lista efetiva de campos do `EmpresaAdmin.get_form`, histórico das alterações de Empresa no admin e `LogAuditoria` (`app/core/models.py:285-306`), confronto com o escritor e fotos existentes do antes/depois e TXT por competência. Para devido atual, `recalcular_fechamento_mes(somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True)` (`app/ponto/services/fechamento.py:654-686`). Histórico sem valores anteriores não permite medir contrafactual.
- L-007 já decide escritor único e trilha (`app/docs/LEIS.md:65`). Fechar especificamente o bypass desses oito campos cabe na porta existente. Trancar toda Empresa muda também add/change/delete e campos fora do achado (`app/core/admin.py:53-75`), excedendo aval circunscrito da O211 (`app/colaboradores/admin.py:13-20`). Lei falta para ampliar esse escopo, candidatas L-004 e L-007 (`app/docs/LEIS.md:62,65`), precedente literal O167 (`app/docs/PROMPTS.md:825-827`, `app/colaboradores/admin.py:66-75`), e `CLAUDE.md:193-196`. ENTRADA `CLAUDE.md:266-273` pede a medida antes de abrir obra independente.
- Proposta de teto: uma volta de censo e uma para proteção dos oito campos com teste no admin, mantendo o comando de produção. Arquivos `app/colaboradores/admin.py` e teste de porta. Tranca da entidade ou mudança da classificação na matriz deve passar pelo escopo explicitamente deliberado (`app/docs/BACKLOG.md:1385`), em coordenação com PIRAMIDE (`:2421`). Sem necessidade de editar motor ou dados de escala/vínculo/exportada nessa proteção.

## 23/12 16:20 · sessao 11eb55519520 · - · - · origem=Ronald (tmux)

- **O10 — não independente, FATIA DE O10-TROCA-DE-PLANTAO-ENTRA.** Escritor já existe, falta utilização pela interface e tratamento dos legados SOLO pelo admin. Medidos 16 lançamentos em 01/10, 12 aprovados. Impacto financeiro [nao medido]. `app/docs/BACKLOG.md:2825`, `:2877`; `app/ponto/portas/celula.py:895-981`.
- **O95 — FECHAR/LISTA AO DP.** Baixa em 07/12, curada pelo resgate após fato encerrado. Sombra de 15/11 demonstra efeito da remoção do resgate, sem medir passivo atual. `app/docs/BACKLOG.md:1583`; `app/docs/RELATO-ARQUIVO.md:45639`; `app/ponto/turnos.py:1091-1175`, `:1508`.
- **O68 — FATIA DE DIA-DA-BATIDA-JUIZ-UNICO, ESPERA !.** Alimentação pela ata existe, mas o pareamento pelo tipo gravado subsiste. Medição histórica de 758 dias, 199 colaboradores. Saldo atual [nao medido]. `app/docs/BACKLOG.md:1566`, `:2574`; `app/ponto/motor_calculo_v2.py:509-564`, `:674-732`; `app/ponto/turnos.py:1387-1389`.
- **INTERVALO-DECLARADO — FATIA DE RESOLVER-F1 condicionada à sonda.** O fluxo genérico da lâmpada apagada já emite pergunta e admite validação com materialização e recálculo. Falta verificar os casos efetivamente descobertos e a redação. 84 colaboradores, 132 dias, 7.884 minutos indenizados na competência 10, irregularidade financeira [nao medido]. `app/docs/CORTES.md:551`; `app/ponto/services/cartorio.py:2158-2196`; `app/chamados/services/disputa_emissao.py:921-989`, `:1320-1343`; `app/chamados/services/validacao.py:850-870`.

## 23/12 16:20 · sessao e79513acba57 · - · - · origem=Ronald (tmux)

**O136** — Viva. `get_motor` ainda consulta o juiz somente no ramo de rótulo partido. O sentido inverso cai em `MOTOR_POR_BASE`. Medidos em 03/10 dois colaboradores, dias e minutos [nao medido]. Lei L-091. Lista ao DP e cenário da V3 agora. Se o DIFF justificar alteração estrutural, fatia da PIRAMIDE-DOS-JUIZES, duas voltas propostas, com `!` para o motor. `app/docs/BACKLOG.md:1601`, `app/ponto/motor_calculo_v2.py:4111-4143`, `app/docs/LEIS.md:126`, `CLAUDE.md:192-196`.

**O178** — Não abre pelo censo de 13/12, dois colaboradores sem pauta e nenhuma pauta sem prazo. O143 pousou em 14/12. A porta geral ainda permite pauta sem prazo. Lista ao DP, medir novamente pelo juiz de dono e sincronização dry. Minutos [nao medido]. `app/docs/BACKLOG.md:1645`, `app/docs/BACKLOG.md:1611`, `app/docs/RELATO.md:10602`, `app/ponto/services/pautas_dos_discordantes.py:168-214`, `app/pautas/services.py:176`.

**O79** — Viva. Falta decidida tem autoridade separada, mas AUS-05 comprova perda de furo lavrado no caso sintético. Fatia da V3-BATERIA, com censo de consumidores AST e comparação entre furos apurados, faltas decididas, DiaPago e TXT. Impacto produtivo [nao medido]. Uma volta de testes e censo, eventual cura da origem em outra fatia. `app/docs/BACKLOG.md:1578`, `app/docs/FILA.md:25`, `app/ponto/tests/test_inventario_ausencia.py:105-144`, `app/folha/export.py:125-143`, `app/docs/LEIS.md:89`, `app/docs/LEIS.md:122`.

**LOTE-ATRASO-ADMITIDO** — Viva, registrada, espera `!`. A tela antecedente está fechada e a validação individual existe. O lote atual aceita somente classe A, recusando delta fora da tolerância. Sonda pela fila classificada, delta sinalizado e regime de pontualidade, agrupados por competência, pessoa e dia. Teto do novo lote e efeito monetário [nao medido]. Lei falta para definir o teto e condições da validação ampliada. Zero voltas agora, duas propostas após aval. `app/docs/BACKLOG.md:1475-1476`, `app/chamados/services/validacao.py:1196-1280`, `app/chamados/services/validacao.py:1361-1403`, `app/chamados/juizes.py:2138-2243`, `app/docs/PROMPTS.md:314-316`.

## 23/12 16:10 · sessao 12182187b730 · IA-RESPONDE-INDISPONIVEL · leitura · origem=Code

RESUMO: vermelho | proximo: encerrar a volta sem pouso | onde: CLAUDE.md:169-171 [nao verificado]

**1. A janela máxima ainda tem furos.**

- O diário grava antes de terminar a requisição e admite falha de gravação. A ocupação pode ultrapassar o instante registrado. `mensageria/nucleo/diario.py:140-147`, `mensageria/nucleo/views.py:147-159`.
- O script fixa a chegada da morta em `t−31`. Admitindo somente a duração máxima informada, o extremo final conservador seria `t+76`, contra `t+45` calculado. `x_7_conta.py:34-35`.
- Toda morte dentro de rodada é atribuída ao exame. Uma pergunta humana com texto igual ao do exame também desaparece da contagem. `x_7_conta.py:15-18,36`.
- Existe produtor de diário fora do Gunicorn. `eval/investigador.py:23-26,83-84`.
- **A tela permite perguntas concorrentes pelo Enter**, que chama `enviar()` mesmo com o botão desabilitado. `app/templates/core/_copiloto.html:170-172,271-272`.

O máximo corrigido está [nao verificado].

**2. B1 permanece aberto.** A saturação por três perguntas em produção está [nao verificado]. A ausência de produtor tampouco foi demonstrada, inclusive pela própria tela. A dúvida bloqueante é se a carga real pode ocupar os três trabalhadores por tempo suficiente para esgotar o prazo da navbar. `CLAUDE.md:169-171`, `app/core/views_ia.py:24-40`.

**3. Comparação.** Nas janelas calculadas, o pico permanece três incluindo o exame. O terceiro trabalhador melhora a capacidade. `x_8_saida.txt:10-11`. Sob três perguntas longas, porém, o status pode esperar nominalmente 75 s contra aproximadamente 30 s hoje. A ocorrência real dessa regressão está [nao verificado]. `x_1_diff.patch:5-14`, `mensageria/config/urls.py:7-15`.

**4. (c) Manter a decisão anterior.** A opção (a) perderia a garantia exigida pelo PRINCÍPIO. A opção (b) exigiria dimensionamento cuja suficiência está [nao verificado]. O custo de (c) é conservar temporariamente o bug comprovado. `CLAUDE.md:166-171`, `x_4_aval.txt:2-4`.

**5. Frase sustentada:** “A reconstrução dos registros de 30 dias calculou pico de duas perguntas fora das rodadas e três incluindo o exame, para ambos os prazos, sob as hipóteses do método.” `x_8_saida.txt:10-11`.

## 23/12 16:05 · sessao 30eb4f68faf4 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: palavra do Ronald | onde: CLAUDE.md:193

1. **Teto esgotado.** Só restam “reduzir ao que cabe no teto ou encerrar”. O erro do contrato da sessão concede volta adicional [nao verificado]. As duas voltas foram entregues. (CLAUDE.md:277-281, x_4_fatos.txt:2-5)

2. **Encerramento automático:** o desenho diz “Encerra sem nova pergunta se um verificador achar qualquer verde falso, ou se passar do tamanho”. Nenhuma dessas condições foi demonstrada. (x_2_redesenho.md:234, x_4_fatos.txt:2-4) [nao verificado]

3. **Precedentes da casa:**
   - `bin/tests/test_codex_estado_evento.sh:99-113` pula explicitamente o bloco 7 sem systemd.
   - `bin/tests/test_smoke_lancadores.sh:30-65` usa mocks.
   - `bin/suite_impacto_host.sh:392-448` coleta fatos externos e monta `/run/selos-mundo` somente para leitura.
   - O aviso do bloco pulado fica oculto no agregado verde. (bin/suite_impacto_host.sh:54-84)

4. **Nesta obra, reduzir a execução exige `!`.** O precedente admite a dispensa naquele selo. O contrato desta obra diz expressamente “sem barramento de usuario: sai vermelho com a frase, nunca pula”. (x_3_contrato.md:31, CLAUDE.md:193-196)

5. **Decisão (c) — falta a palavra do Ronald.** (CLAUDE.md:193-196, 280-281)

   - **A — Autorizar redução:** somente `bin/tests/test_tentativa.sh:245-249`. C10/C12/C14/C15 na bateria, os demais executados fora, com dispensa explícita na caixa. Custo: 11 casos deixam de ter cobertura recorrente pela bateria.
   - **B — Encerrar sem pouso:** preservar a cópia e as provas dos 15 casos e 12 mutantes. Custo: entregar o registro fica pendente. (x_4_fatos.txt:2-6) [nao verificado]

## 23/12 16:05 · sessao 7a458ecb6b02 · - · - · origem=Ronald (tmux)

A bateria exige o selo inteiro e interrompe no primeiro vermelho (`bin/suite_impacto_host.sh:20-26,54-84`). Isola `/run` (`:235-237`) e dispõe de coleta externa por comandos fixos, com montagem somente leitura e julgamento pelo selo (`:4-13,87-104,392-448`). Adicionar a coleta de tentativas exigiria alterar arquivo existente.

O precedente `bin/tests/test_codex_estado_evento.sh:101-113` declara expressamente o bloco real pulado quando falta systemd. `bin/tests/test_smoke_lancadores.sh:30-48` usa mocks. O primeiro demonstra o encaixe técnico, mas a dispensa literal pelo Ronald está [nao verificado]. `CLAUDE.md:193-196,280-281` exige a palavra dele para pular teste, inclusive na redução.

Minha decisão é **(c)**, pedir `!` para reduzir a bateria a C10/C12/C14/C15 (`bin/tests/test_tentativa.sh:102-149,244-250`), mantendo os 11 casos reais em ensaio fora da caixa, com indicação explícita. Custo: perde-se a prova automática desses 11 nas próximas baterias. Alternativa: encerrar, conservar cópia e provas raspadas, sem pouso nem adoção pelo orquestrador.

## 23/12 16:05 · sessao 75306881633a · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: provar a excecao do corte real | onde: app/core/views_ia.py:935

1. **BLOQUEIO — duvida no caso de origem.** `ReadTimeout` e `RemoteProtocolError` recebem a frase nova se ativo. Erros de conexao, escrita, pool, HTTP 503/504 e JSON invalido seguem na antiga. Um corte com reset pode produzir `ReadError`, fora da guarda. A excecao efetivamente recebida pelo core permanece [nao verificado]. O teste injeta a classe, sem reproduzir o corte. `app/core/views_ia.py:935`, `app/core/tests/test_ia_demora_nao_e_indisponivel.py:44`.

2. **Espera.** 60 + 5 = 65 s nominais. O HTTPX aplica prazos por operacao, sem teto absoluto demonstrado. O envio fica desabilitado durante a consulta. O `saas_ui` tem 20 threads e timeout de trabalhador de 30 s. `app/core/views_ia.py:26`, `app/core/views_ia.py:938`, `app/templates/core/_copiloto.html:172`, `app/gunicorn.conf.py:18`.

3. **Chamadores.** `_chamar_servico`: pergunta e estado. `estado_do_modulo`: navbar e tratamento novo. O default permanece 60 s. Nenhum duble com assinatura incompatível encontrado. `app/core/views_ia.py:37`, `app/core/views_ia.py:57`, `app/core/views_ia.py:931`, `app/core/context_processors_ia.py:26`, `app/core/tests/test_ia_painel.py:62`.

4. **Leitores.** A tela exibe e guarda o texto no historico. O motivo novo retorna antes das guardas de proposta e da trilha. Nenhum consumidor decisorio encontrado. `app/templates/core/_copiloto.html:145`, `app/templates/core/_copiloto.html:187`, `app/core/views_ia.py:136`, `app/core/views_ia.py:899`.

5. **Frase e log.** Um corte imediato tambem pode ser chamado de demora. O estado confirma disponibilidade declarada. O warning grava somente classe e segundos. `mensageria/nucleo/views.py:175`, `app/core/views_ia.py:935`.

**Fila**

- Status com JSON valido nao objeto escaparia com erro 500. O produtor atual devolve objeto. `app/core/views_ia.py:60`, `mensageria/nucleo/views.py:174`.
- Timeout interno do modelo continua podendo retornar `erro_transitorio`, fora do tratamento novo. `mensageria/nucleo/ia.py:20`, `mensageria/nucleo/copiloto.py:664`.

Verde final, ruff e comportamento em producao [nao verificado]. [nao verificado]

## 23/12 16:05 · sessao dd477a411d9e · - · - · origem=Ronald (tmux)

- `test_codex_estado_evento.sh:99-113` pula o bloco 7 sem barramento, anuncia expressamente o caso pulado e permite verde pelos demais. A bateria descarta essa mensagem dos selos verdes (`bin/suite_impacto_host.sh:54-84`).
- `test_smoke_lancadores.sh:30-48` usa mocks de subprocesso e cgroup, sem pular casos.
- `bin/suite_impacto_host.sh:392-448` coleta fatos externos e monta `/run/selos-mundo` somente para leitura. Medição ausente ou falha fica a cargo do selo (`:4-13`). Há selos que exigem medição para passar (`bin/tests/test_inventario_pessoal_no_commit.sh:32-39`).
- O precedente do bloco 7 admite execução parcial naquele selo. O contrato x_3 exige expressamente os 15 casos e proíbe pulá-los. Aplicar a mesma dispensa nesta obra exige a palavra de Ronald (`CLAUDE.md:193-196`).

## 23/12 16:01 · sessao 067b85df4a33 · IA-RESPONDE-INDISPONIVEL · leitura · origem=Code

RESUMO: vermelho | proximo: encerrar a volta sem pouso | onde: docker-compose.mensageria.yml:24 [nao verificado]

1. **Mesma classe? Sim.** Laudo 1: “regressão de disponibilidade” (`x_2_laudo_1.md:22`). Laudo 2: “B1 permanece parcialmente aberto” (`x_3_laudo_2.md:3`).

2. **Quanto afeta?** 101 mortes em 30 dias, sete diurnas, cinco perguntas de duas pessoas pela tela. Pico reconstruído de duas perguntas simultâneas. PostgreSQL com 6/100 conexões e 12 GB livres na VM (`x_5_medidas.txt:2-10`). Colabs e minutos por competência [nao verificado].

3. **B1 residual.** A saturação por três perguntas permanece hipótese. A frase decisiva exige “ausencia de produtor nas portas de producao pertinentes demonstrada” (`CLAUDE.md:170`). O diário registra o momento da gravação (`mensageria/nucleo/models.py:217`). Subtrair 30 segundos de todos os términos pode distorcer os intervalos entre chegadas (`x_5_medidas.txt:8`). Portanto, **“Duvida bloqueia” ainda se aplica** (`CLAUDE.md:171`).

4. **DECIDIDO PELA LEI 7b — (c), encerrar esta volta sem pouso**, deixando a cura pendente. A opção (a) perderia a garantia exigida pelo PRINCIPIO. A opção (b) exigiria uma alteração cuja suficiência permanece [nao verificado]. O custo de (c) é manter o bug confirmado (`x_4_aval.txt:2,4`). [nao verificado]

5. **Não.** A frase sustentada é “pico estimado de duas perguntas simultâneas nos 30 dias analisados” (`x_5_medidas.txt:7-11`). O máximo efetivamente observado nas chegadas está [nao verificado].

Nota de leitura: uma janela excedeu a dieta solicitada, com 141 linhas (`CLAUDE.md:150`).

## 23/12 16:01 · sessao aa83907f0b79 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: VM rodar selo e mutantes | onde: bin/tests/test_tentativa.sh:127

- **C15:** usa `/usr/bin/grep`, com extensões e exclusões exatas. Erro 2 é vermelho (`bin/tests/test_tentativa.sh:131-148`).
- **C14:** corrigidos três verdes indevidos, fechamento órfão, abertura tardia e chave JSON duplicada (`bin/tentativa.py:25-29,52,68`).

### Classes da D-2

| Classe | Prova |
|---|---|
| Verde sem prova | C14, `bin/tentativa.py:68` |
| Concorrência | C13, `bin/tentativa.py:35-40` |
| Linha cortada | C14, `bin/tentativa.py:52-66` |
| Tentativa repetida | C14, `bin/tentativa.py:70-74` |
| Segundo juiz | `bin/tentativa.py:72,105,148` |
| Relógio | `bin/tentativa.py:31-33` |
| Campo ambíguo | C14, `bin/tentativa.py:25-29` |
| Segredos | C1/C11, `bin/tentativa.py:82-86,140-145`. Diário do ambiente [nao verificado]. |

### Mutantes

M2 e M3 produziram os vermelhos esperados. Os novos mutantes retiram a guarda da ordem, das chaves únicas, da duplicidade, das extensões, das exclusões exatas ou do erro do grep. Todos produziram o RED correspondente (`bin/tests/test_tentativa.sh:116-149`).

**C10, C12, C14 e C15 imprimiram VERDE.** AST, `bash -n` e `git diff --check` passaram. C1–C9, C11, C13, os demais mutantes e Ruff nesta volta [nao verificado]. [nao verificado]

Teto respeitado, `bin/tentativa.py:200` e `bin/tests/test_tentativa.sh:250`.

[Relatório completo, RED e patches dos mutantes](</tmp/tmp.BiLEdlTNAv/r.md>).

## 23/12 15:58 · sessao a88965a403cc · O121 · leitura · origem=Code

RESUMO: achado | proximo: medir na sombra | onde: app/docs/BACKLOG.md:1415

### Entrada da O121

| Item | HEAD e condição de incidência pela função real | Saída existente e dependência | Risco do item 5 |
|---|---|---|---|
| 1. F3 — calendário misto | **Sim.** Havendo dias protegidos e abertos na mesma intenção, recusa tudo. `alcance_calendarios_de_folga(ec, projecoes, *, hoje)` (`app/escala/folgas.py:102-166`). | Porta do admin. Interseção com ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2232`). | **Não.** Recusa antes de salvar (`app/colaboradores/services/vinculo.py:510-518`). |
| 2. Central e aceite de folga | **Sim.** Resposta pendente barrada pelo TXT. `estado_aplicacao_pergunta(disputa,p,*,ato_humano=False)` e `checar_declaracao(*,colaborador,dias,tipo,ato_humano=False)` (`app/chamados/services/materializacao.py:983`, `app/ponto/services/declarar_dia.py:135`). | Central. O199-DEVOLVE encerrada sem pouso. Aceite entregue em medida pela ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2956,2232`). | **Não** na recusa. Aceite já lançado tem o risco do item 7. |
| 3. Demais mudanças de vínculo | **Sim.** Regeneração legada barrada por TXT, mesmo sem veto individual. `competencia_fechada_para_celula(empresa_id,mes,ano,colaborador_id=None,fontes=False)` (`app/folha/export.py:711`, `app/colaboradores/services/vinculo.py:358-375`). | Validação de cadastro/lista DP. ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2232`). | **Sim**, potencial divergência entre cadastro e projeção gravada (`app/colaboradores/services/pos_vinculo.py:72-105`). Dinheiro efetivo [nao verificado]. |
| 4. Cobrança humana | **Sim**, conserva a cerca do TXT durante o julgamento. `julgar_celula(colaborador,data,*,agora=None,apply_=True,write=None,forcar=False,teto_de_hoje=False,toque=False,ato_humano=False)` (`app/ponto/services/cartorio.py:1426,1677,2423`). | Porta Cobrar este dia. K1 da ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2232`). | **Não** quanto ao pulo da lavra. Resposta final após emissão [nao verificado]. |
| 5. Faltou/Justificado | **Sim.** Consulta tranca, porém omite veto do holerite/guarda. `motivo_que_barra_ato_humano(colaborador,dia,*,lavrada=None,outro_dia=None,outros_dias=(),conferir_f6=False,memo=None)` e `veto_de_lancamento(colab,tipo,data,data_fim=None,excluir_pk=None,excluir_ausencias=())` (`app/ponto/services/fechamento.py:2037`, `app/ponto/precedencia.py:514`). | Resolver/admin. RESOLVER-F1 viva (`app/docs/BACKLOG.md:2586`). | **Sim.** Cria ausência aprovada e altera insumo da célula (`app/ponto/views.py:3633-3636`, `app/ponto/services/veredito_celula.py:619-655`). |
| 6. B3 — publicação/tranca concorrente | **Sim**, possibilidade estrutural. Ato trava empresa, publicação trava lote e tranca grava diretamente. `trancar_periodo(empresa_id,mes,ano,*,por)` (`app/ponto/services/fechamento.py:1784-1814`, `app/holerite/management/commands/processar_lote_holerite.py:125-146`). | Porta administrativa. O199 encerrada (`app/docs/BACKLOG.md:2956`). Outro dono específico [nao verificado]. | **Sim**, exposição a alteração concorrente de proteção. Relavra reconfirma veto (`app/ponto/services/fechamento.py:2343-2346`). Corrupção efetiva [nao verificado]. |
| 7. B4 — aceite em férias com folga lançada | **Sim.** `o_dia_ja_e_folga(colaborador,data)` responde verdadeiro enquanto `fatos_do_dia(colab,data,*,diagnosticar=False)` responde férias. O atalho carimba o aceite (`app/ponto/services/declarar_dia.py:78`, `app/ponto/precedencia.py:274`, `app/chamados/services/validacao.py:557-579`). | Lista DP/admin. O199 encerrada (`app/docs/BACKLOG.md:2956`). | **Sim.** Carimbo e fechamento do fio indevidos (`app/chamados/services/validacao.py:565-579`). Efeito monetário [nao verificado]. |
| 8. Corrida entre grades | **Sim**, possibilidade no ensaio. `simular_trabalhou(colaborador,data,marcos,pausas,*,agora,batidas=None)` chama grades que releem vínculo/célula (`app/ponto/services/veredito_celula.py:388-484`, `app/escala/utils.py:1438-1445`). | Aviso/bateria. **RESOLVER-F1** é dona do ensaio (`app/docs/BACKLOG.md:2586`). | **Não** pelo GET. POST refaz ensaio sob trava (`app/ponto/services/veredito_celula.py:512-552`). |
| 9. `_abs_marcos` | **Sim.** Dia imperfeito com marcos chega a `_abs_marcos(data,marcos,pausas=None)`, duplicando `encadear_marcos(dia,seq)` (`app/ponto/services/veredito_celula.py:57-79,411-419`, `app/escala/utils.py:331-364`). | Bateria v3. RESOLVER-F1 e DIA-DA-BATIDA-JUIZ-UNICO (`app/docs/BACKLOG.md:2586,1943`). | Dinheiro errado [nao verificado]. Os marcos alimentam novas batidas (`app/ponto/services/veredito_celula.py:455-468`). |
| 10. F1 — erro da relavra | **Parcialmente curado** na 1/3, materialização de saída devolve motivo (`app/ponto/services/justificativa.py:820-824`). Outros atos de `resolver_horario(colaborador,data,acao,alvo,request)` ainda propagam exceção (`app/ponto/services/veredito_celula.py:287-299`, `app/ponto/views.py:3619-3622`). | Envelope existente, RESOLVER-F1 (`app/docs/BACKLOG.md:2586`). | **Não** para a falha revertida no atomic. Frequência de 500 [nao verificado]. |
| 11. F5 — reconciliação no atomic | **Sim.** Resolver bem-sucedido aciona `reconciliar_apos_vinculo(colaborador,desde,ate=None,autor=None,motivo='',ja_julgados=())` sob trava da empresa (`app/ponto/views.py:3644-3659`, `app/colaboradores/services/pos_vinculo.py:56-116`). | Aviso. Interseção ORDEM-CADASTRO-CELULA (`app/docs/BACKLOG.md:2232`). | **Não** quanto a dinheiro errado pelo alargamento da trava. Pode conter a entrega (`app/folha/export.py:601-620`). |
| 12. F6 — mensal fora do universo | **Sim.** Mensal existente de pessoa excluída por `universo_da_competencia(mes,ano,empresa_id=None)`. Relavra retorna sem lavrar (`app/ponto/services/fechamento.py:511,2355-2368`). | Lista DP, classe `sem_devido` (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`). Dono vivo específico [nao verificado]. | **Sim.** Conserva gravado potencialmente errado consumido pela exportação (`app/folha/export.py:881-910`). |
| 13. Trabalhou já completo | **Sim.** F6 recusa mensal aprovado sem TXT antes do ensaio que responderia `([], [], '')`. `competencia_fechada(colaborador,timestamp,*,data_turno=...)` e `simular_trabalhou(...)` (`app/ponto/janelas.py:87`, `app/ponto/services/veredito_celula.py:414-420,529-551`). | Porta Resolver. RESOLVER-F1 (`app/docs/BACKLOG.md:2586`). | **Não.** Veto anterior à escrita (`app/ponto/services/veredito_celula.py:529-551`). |

### Sonda única

Shell já no schema do tenant. Universo da competência e vínculo do dia pelas autoridades existentes (`app/ponto/services/fechamento.py:511`, `app/escala/alimentacao.py:346`, `app/ponto/janelas.py:65`). Saída numérica no formato `ano, mês, item, pessoas, dias, IDs`.

```python
from collections import defaultdict
from datetime import date, timedelta
from calendar import monthrange
from unittest.mock import patch
import logging

from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Colaborador
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from escala.models import FolgaCalendario
from escala.alimentacao import vinculos_dos_dias
from escala.folgas import (
    alcance_calendarios_de_folga, meses_da_foto_do_calendario,
    datas_que_o_calendario_manda,
)
from folha.export import competencia_fechada_para_celula
from ponto.models import FechamentoMensal
from ponto.janelas import janela_fechamento, competencia_fechada
from ponto.services.fechamento import (
    universo_da_competencia, competencia_do_fato,
    motivo_que_barra_ato_humano,
)
from ponto.services.cadastro_futuro import alcance_celulas_geradas
from ponto.services.cartorio import julgar_celula
from ponto.services.declarar_dia import checar_declaracao, o_dia_ja_e_folga
from ponto.precedencia import fatos_do_dia, veto_de_lancamento, VetoDePrecedencia
from ponto.catalogo.ausencias import choices_vigentes
from ponto.portas.regen_exportada import valores_do_gravado
from ponto.services import veredito_celula as vc, simular_dia as sd
from chamados.juizes import perguntas_respondidas_a_validar, dia_da_pergunta_trancado
from chamados.services.materializacao import estado_aplicacao_pergunta
from chamados.services.validacao import _e_aceite_de_folga

logging.disable(logging.CRITICAL)

def sondar():
    assert connection.schema_name != "public"
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )

        agora = timezone.now()
        hoje = timezone.localdate(agora)
        colabs = {c.pk: c for c in Colaborador.objects.select_related("empresa")}
        perguntas = perguntas_respondidas_a_validar()
        calendarios = list(FolgaCalendario.objects.prefetch_related("tamanhos"))
        futuras = set(alcance_celulas_geradas(hoje=hoje).values_list(
            "colaborador_id", "data"
        ))
        resultado = []

        for mes in (11, 12):
            hits = defaultdict(set)
            incertos = set()
            universo = universo_da_competencia(mes, 2026)
            pares = []

            for cid, c in colabs.items():
                ini, fim = janela_fechamento(mes, 2026, c.empresa)
                pares.extend((cid, ini + timedelta(days=n))
                             for n in range((fim - ini).days + 1))

            vinculos = {p: v for p, v in vinculos_dos_dias(pares).items()
                       if v is not None}
            por_colab = defaultdict(list)
            for cid, d in vinculos:
                por_colab[cid].append(d)

            memo = {}
            for cid, dias in por_colab.items():
                c = colabs[cid]
                fontes = competencia_fechada_para_celula(
                    c.empresa_id, mes, 2026, cid, fontes=True
                )
                txt = "exportacao" in fontes
                ofertas = resolver_dia_oferecido_nas_datas(c, dias, agora=agora)

                for d in dias:
                    par = (cid, d)
                    veto = motivo_que_barra_ato_humano(c, d, memo=memo)
                    if txt and not veto and (d <= hoje or par in futuras):
                        hits[3].add(par)

                    if d >= hoje:
                        continue

                    if txt:
                        a = julgar_celula(c, d, agora=agora, apply_=False,
                                         forcar=True, toque=True)
                        b = julgar_celula(c, d, agora=agora, apply_=False,
                                         forcar=True, toque=True, ato_humano=True)
                        if a and b and a["pulados"] > b["pulados"]:
                            hits[4].add(par)

                    tranca = dia_da_pergunta_trancado(colaborador=c, dia=d)
                    if tranca:
                        continue

                    if veto:
                        tipos = ["falta"] + [
                            t for t, _ in choices_vigentes()
                            if t not in ("falta", "ferias")
                        ]
                        for tipo in tipos:
                            try:
                                veto_de_lancamento(c, tipo, d)
                            except VetoDePrecedencia:
                                continue
                            hits[5].add(par)
                            break

                    oferecido = ofertas.get(d)
                    if oferecido is None:
                        incertos.add(par)

                    veto6 = motivo_que_barra_ato_humano(
                        c, d, conferir_f6=True, memo=memo
                    )
                    if oferecido:
                        hits[11].add(par)
                        if txt and not veto6:
                            hits[6].add(par)
                            hits[10].add(par)

                    aprovado = (
                        not fontes and " aprovado " in competencia_fechada(c, d)
                    )
                    if (oferecido and not veto6) or aprovado:
                        _, marcos, pausas = vc._marcos_do_dia(c, d)
                        with patch.object(sd, "grade_dia", wraps=sd.grade_dia) as g:
                            with patch.object(vc, "_abs_marcos",
                                              wraps=vc._abs_marcos) as am:
                                r = vc.simular_trabalhou(
                                    c, d, marcos, pausas, agora=agora
                                )
                        if oferecido and not veto6:
                            if g.call_count > 1:
                                hits[8].add(par)
                            if am.called:
                                hits[9].add(par)
                        if aprovado and r == ([], [], ""):
                            hits[13].add(par)

            for p in perguntas:
                if not p.disputa_id or not p.data_evento:
                    continue
                c = p.disputa.colaborador
                d = p.data_evento
                par = (c.pk, d)
                if par not in vinculos:
                    continue

                if _e_aceite_de_folga(p):
                    if o_dia_ja_e_folga(c, d):
                        if fatos_do_dia(c, d)["faixa"] == "ferias":
                            hits[7].add(par)
                    else:
                        a = checar_declaracao(colaborador=c, dias=[d], tipo="folga")
                        b = checar_declaracao(colaborador=c, dias=[d], tipo="folga",
                                              ato_humano=True)
                        if not a["aceitos"] and b["aceitos"]:
                            hits[2].add(par)
                else:
                    a = estado_aplicacao_pergunta(p.disputa, p) or {}
                    b = estado_aplicacao_pergunta(
                        p.disputa, p, ato_humano=True
                    ) or {}
                    if (a.get("estado") in (
                        "bloqueada_competencia", "bloqueada_competencia_entregue"
                    ) and b.get("estado") == "aplicavel"):
                        hits[2].add(par)

            # F3: intenções hipotéticas sobre os dados atuais.
            ecs = {ec.pk: ec for ec in vinculos.values()}
            meses_civis = {(d.year, d.month) for _, d in vinculos}
            for ano, m in meses_civis:
                ref = min(hoje, date(ano, m, monthrange(ano, m)[1]))
                projecoes = [
                    (cal, [(x, datas_que_o_calendario_manda(cal, x.year, x.month))
                           for x in meses_da_foto_do_calendario(ref)])
                    for cal in calendarios
                ] + [(None, [])]
                for ec in ecs.values():
                    for plano in alcance_calendarios_de_folga(
                        ec, projecoes, hoje=ref
                    ).values():
                        bloqueados = {b["de"] for b in plano["barrados"]}
                        comps = {competencia_do_fato(ec.colaborador, d)
                                 for d in bloqueados}
                        if bloqueados and plano["competencias"] - comps:
                            dias = bloqueados | (plano["dias"] & plano["datas_foto"])
                            hits[1].update((ec.colaborador_id, d) for d in dias
                                           if (ec.colaborador_id, d) in vinculos)

            fora = FechamentoMensal.objects.filter(mes=mes, ano=2026).exclude(
                colaborador_id__in=universo.values("pk")
            ).select_related("colaborador__empresa")
            ids_fora = {
                f.colaborador_id for f in fora
                if valores_do_gravado(f.colaborador, mes, 2026) is not None
            }

            for item in range(1, 14):
                ids = {cid for cid, _ in hits[item]}
                ndias = len(hits[item])
                if item == 12:
                    ids, ndias = ids_fora, -1
                resultado.append((2026, mes, item, len(ids), ndias, *sorted(ids)))
            resultado.append((2026, mes, 0, len(incertos)))

        transaction.set_rollback(True)

    for linha in resultado:
        print(*linha)

try:
    sondar()
except Exception:
    print(0, -1)
```

**Limites da sonda [nao verificado].**

- F3 mede propostas sobre o cadastro atual e os dias explicitados pelo plano. Alterações exclusivamente na foto aberta podem escapar (`app/escala/folgas.py:157-166`).
- Itens 3, 5, 6, 8, 10 e 11 medem exposição. Atos realizados, corridas, exceções efetivas, minutos e dinheiro errado permanecem [nao verificado].
- Central e B4 medem perguntas atualmente vivas respondidas. Aprovação individual de exceções e aceites históricos [nao verificado].
- F6 conta pessoas com mensal fora do universo. Dias atribuíveis permanecem desconhecidos, representados por `-1` (`app/ponto/services/fechamento.py:2355-2368`).

**Conferência [nao verificado].** Sonda não executada. Hash não confirmável por ausência de `.git` na cópia. Houve um desvio da dieta na leitura delegada de 146 linhas de `app/pautas/management/commands/pauta_pago_x_devido_exportada.py`. Nenhum arquivo foi alterado.

## 23/12 15:58 · sessao 0f724790a543 · IA-RESPONDE-INDISPONIVEL · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO com dependencias reais | onde: app/core/tests/test_ia_demora_nao_e_indisponivel.py:40

### Cura

Implementada a frase aprovada quando ocorre `ReadTimeout` ou `RemoteProtocolError` e `estado_do_modulo()` confirma serviço ativo. A consulta recebe prazo de 5 segundos. (`app/core/views_ia.py:929`)

O prazo padrão segue em 60 segundos. O log registra o tipo da exceção e o tempo decorrido. (`app/core/views_ia.py:26`, `app/core/views_ia.py:936`)

### RED e controles

Criado `SimpleTestCase` dedicado, com dublê de `_chamar_servico`. (`app/core/tests/test_ia_demora_nao_e_indisponivel.py:11`)

| Caso | Base | Cópia |
|---|---|---|
| Leitura estourada, ativo | RED | Verde | [nao verificado]
| Conexão cortada, ativo | RED | Verde | [nao verificado]
| Leitura estourada, indisponível | Verde | Verde | [nao verificado]
| ConnectError e demais falhas | Verde | Verde | [nao verificado]
| Resposta normal | Verde | Verde | [nao verificado]

Resultados do ensaio substitutivo com Django e httpx simulados (`ensaio_base.txt:43`, `ensaio_copia.txt:14`). Execução com dependências reais **[nao verificado]**, pois o ambiente local carece delas.

Ruff 0.17.4 passou em todo `app/` (`ruff_ia.txt:1`). Versão fixada 0.16.4 [nao verificado]. [nao verificado]

### Censo de leitores

- O copiloto exibe `d.resposta`. A introdução de `demorou` dispensa alteração de JavaScript. (`app/templates/core/_copiloto.html:187`)
- A trilha consome o motivo da aplicação de propostas confirmadas. (`app/core/views_ia.py:899`, `app/core/intake_conversa.py:79`)
- O teste existente de indisponibilidade continua coberto pela mensagem anterior. (`app/core/tests/test_ia_painel.py:48`)
- A navbar continua consultando a autoridade existente com prazo padrão. (`app/core/context_processors_ia.py:26`)

### Mutantes

Os três patches passaram em `git apply --check`. A morte de cada mutante foi observada no ensaio substitutivo.

**M1 — omitir consulta de estado.** Morto pelo controle de serviço indisponível e pela exigência da consulta nos REDs. (`app/core/tests/test_ia_demora_nao_e_indisponivel.py:31`, `:46`; `ensaio_M1.txt:79`)

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -936,6 +936,5 @@
             logger.warning('IA /api/perguntar/ falhou com %s apos %.2fs',
                            type(exc).__name__, time.monotonic() - inicio)
-            if estado_do_modulo(timeout=5.0) == ATIVO:
-                return JsonResponse({'resposta': DEMOROU, 'motivo': 'demorou'})
+            return JsonResponse({'resposta': DEMOROU, 'motivo': 'demorou'})
         # servico fora do ar nao pode virar erro na cara do admin
         return JsonResponse({'resposta': FORA_DO_AR, 'motivo': 'servico_fora'})
```

**M2 — tratar qualquer exceção como demora.** Morto pelo controle `ConnectError` e demais falhas. (`app/core/tests/test_ia_demora_nao_e_indisponivel.py:54`; `ensaio_M2.txt:110`)

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -933,5 +933,5 @@
                                  'historico': _fio_do_pedido(request)})
     except Exception as exc:
-        if isinstance(exc, (httpx.ReadTimeout, httpx.RemoteProtocolError)):
+        if isinstance(exc, Exception):
             logger.warning('IA /api/perguntar/ falhou com %s apos %.2fs',
                            type(exc).__name__, time.monotonic() - inicio)
```

**M3 — retirar RemoteProtocolError.** Morto pelo RED de conexão cortada. (`app/core/tests/test_ia_demora_nao_e_indisponivel.py:43`; `ensaio_M3.txt:30`)

```diff
--- a/app/core/views_ia.py
+++ b/app/core/views_ia.py
@@ -933,5 +933,5 @@
                                  'historico': _fio_do_pedido(request)})
     except Exception as exc:
-        if isinstance(exc, (httpx.ReadTimeout, httpx.RemoteProtocolError)):
+        if isinstance(exc, httpx.ReadTimeout):
             logger.warning('IA /api/perguntar/ falhou com %s apos %.2fs',
                            type(exc).__name__, time.monotonic() - inicio)
```

CASO-DE-ORIGEM: admin, 23/12 15:00:35 → mensagem de demora e convite para tentar novamente, condicionado ao serviço ativo (`app/core/views_ia.py:938`). Reprodução em produção [nao verificado].

LEI-AKITA: origem=app/core/views_ia.py:934, testemunha=app/core/views_ia.py:50, RED=app/core/tests/test_ia_demora_nao_e_indisponivel.py:40, quem-mais-le=app/templates/core/_copiloto.html:187 e app/core/context_processors_ia.py:26, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

Certificação pendente pelo Code e pelo opus verificador.

## 23/12 15:58 · sessao ef9606d6bb37 · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: medir concorrencia real e carga no core | onde: docker-compose.mensageria.yml:24

**1. B1 permanece parcialmente aberto.** Espera nominal das rotas `/api/status/` e `/health/` do mensageria sob saturação:

| Perguntas simultâneas | Hoje | Diff |
|---|---|---|
| 1 | Livre | Livre |
| 2 | ~30 s | Livre |
| 3 | ~30 s | ~75 s |
| 4 | ~30–60 s | ~75 s |

`docker-compose.mensageria.yml:24`, `mensageria/config/urls.py:7-15`.

Com cache vencido, a navbar pode esperar 60 s, desabilitar o botão e guardar a indisponibilidade por outros 60 s. `app/core/views_ia.py:24-54`, `app/core/context_processors_ia.py:22-34`.

O x_6 registra zero pares na amostra da tela e um par de mortes em 30 dias. Falta o censo das chegadas simultâneas. Saturação por três ou quatro perguntas em produção [nao verificado]. A dúvida mantém B1. `x_6_medidas.txt:2-3`, `CLAUDE.md:166-171`.

**2. O terceiro trabalhador aumenta:**

- Cópias independentes dos quatro caches locais, com novas consultas ao core quando vencem. `mensageria/nucleo/ferramentas.py:255-262,1235-1270,1319-1326,1465-1469`.
- Capacidade nominal de conexões simultâneas ao PostgreSQL de duas para três. Folga do banco [nao verificado]. `mensageria/config/settings.py:30-36`.
- Concorrência das leituras pesadas em até 50%. O consumo efetivo do core [nao verificado]. `mensageria/nucleo/ferramentas.py:372-431`.

O teto de geração é por chamada. O diário grava no banco e sua detecção de repetição já admite corrida concorrente. `mensageria/nucleo/copiloto.py:24,661-676`, `mensageria/nucleo/diario.py:89-102,128-144`.

**3. Aval.** Cabe como mitigação técnica do item (2), dentro do limite literal “tocar em qualquer coisa fora do mensageria e da frase do item (3)”. O prazo de 75 s cumpre o item. `x_5_aval.txt:4,7`, `docker-compose.mensageria.yml:24`.

**4. Fila 1 — corrigir a documentação.** O máximo simultâneo de duas perguntas carece de prova. Os 101 timeouts e sete diurnos conferem com x_6, mas atribuir todos à experiência do admin é incorreto. Registro no BACKLOG [nao verificado]. `docker-compose.mensageria.yml:23`, `x_3_mensagem.txt:3-10`, `x_6_medidas.txt:2-3`.

**5. Fila 2 — exame noturno.** O veredito já estava interrompido hoje. Os seis tiros mortos em 23/12 poderiam consumir até 270 s adicionais, reduzindo a cobertura parcial, embora possam produzir respostas válidas. Piora efetiva [nao verificado]. `x_6_medidas.txt:5`, `eval/harness.py:73-86`, `eval/noturno.py:36-44`.

## 23/12 15:56 · sessao 5ff7b8f872cc · - · - · origem=Ronald (tmux)

- **F3:** continua a recusa integral de calendário misto. `alcance_calendarios_de_folga(ec, projecoes, *, hoje)` retorna os vetos e dias atingidos. Cabe na própria porta administrativa. A recusa ocorre antes da gravação, conservando o calendário e a foto. `app/escala/folgas.py:102-166`, `app/colaboradores/services/vinculo.py:510-518`.
- **Central:** validação legada conserva K6/F6. A sonda deve comparar `estado_aplicacao_pergunta(disputa,p,*,ato_humano=False)` com a modalidade avulsa. Para aceite de folga, usar `checar_declaracao(*,colaborador,dias,tipo,ato_humano=False)`. As recusas precedem a escrita. `app/chamados/services/acoes_disputa.py:27`, `app/chamados/services/materializacao.py:893-963,983-1010`, `app/ponto/services/declarar_dia.py:135-161`.
- **Vínculos:** regeneração passada e futura ainda conservam a guarda do TXT. A exposição pode ser medida por `competencia_fechada_para_celula` e `motivo_que_barra_ato_humano`; a ocorrência efetiva depende da intenção de alterar cadastro. O pós-vínculo ainda grava projeção de furos. `app/colaboradores/services/vinculo.py:358-375`, `app/ponto/portas/celula.py:254,355-370`, `app/colaboradores/services/pos_vinculo.py:72-105`.
- **Cobrança humana:** `julgar_celula(...,apply_=False,forcar=True,toque=True)` permite medir candidatos ao pulo por competência entregue, comparando com `ato_humano=True`. A resposta efetiva após emissão continua [nao verificado]. `app/chamados/services/cobrar_dia.py:41-69`, `app/ponto/services/cartorio.py:1426-1434,1677-1681,2423-2541`.
- **B4:** o aceite carimba pergunta quando existe folga lançada, mesmo se férias vencem pela precedência. Medir `o_dia_ja_e_folga(c,d) and fatos_do_dia(c,d)['faixa']=='ferias'`, e cruzar com perguntas de aceite. Há risco de carimbo incorreto, consequência monetária [nao verificado]. `app/chamados/services/validacao.py:545-582`, `app/ponto/services/declarar_dia.py:78-96`, `app/ponto/precedencia.py:274-289,468-496`.

Nenhum teste ou escritor executado. O hash não pôde ser confirmado pela ausência de `.git` na cópia [nao verificado]. [nao verificado]

## 23/12 15:55 · sessao 326517baeb33 · - · - · origem=Ronald (tmux)

| Item | HEAD e condição | Saída e risco |
|---|---|---|
| Corrida entre grades | Ainda possível. `simular_trabalhou(colaborador,data,marcos,pausas,*,agora,batidas=None)` usa grades que releem vínculos e células. `app/ponto/services/veredito_celula.py:388-419,471-484`, `app/escala/utils.py:1438-1445` | Aviso ou bateria v3. Não há escrita pelo GET. POST refaz ensaio sob trava. `app/ponto/services/veredito_celula.py:512-552` |
| `_abs_marcos` | Duplicação permanece. Trabalho imperfeito com marcos cadastrados chega a `_abs_marcos(data,marcos,pausas=None)`; autoridade existente `cadeia_do_dia(dia,marcos,pausas)`. `app/ponto/services/veredito_celula.py:57-79,411-419`, `app/escala/utils.py:331-364` | Bateria v3. Divergência de dinheiro [nao verificado]. |
| F5 | Pós-vínculo permanece no atomic sob trava Empresa, após qualquer Resolver bem-sucedido. `reconciliar_apos_vinculo(colaborador,desde,ate=None,autor=None,motivo='',ja_julgados=())`. `app/ponto/views.py:3644-3659`, `app/colaboradores/services/pos_vinculo.py:56-116` | Bateria v3. Contenção da entrega pela trava é possível. `app/folha/export.py:601-620`. Dinheiro incorreto [nao verificado]. |
| F6 | `recalcular_por_evento` retorna sem relavra se a pessoa está fora de `universo_da_competencia(mes,ano,empresa_id=None)`. `app/ponto/services/fechamento.py:511-572,2355-2368` | Sim, mantém gravado antigo potencialmente incorreto. O leitor de exportação consulta gravados. `app/folha/export.py:881-910`. Saída existente `sem_devido`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`. |

Sonda F6 pode chamar `valores_do_gravado(colaborador,mes,ano)` (`app/ponto/portas/regen_exportada.py:77-84`) no complemento da queryset real do universo, contando pessoas e IDs de mensais. Dias atribuíveis, ocorrência de corrida, atos bem-sucedidos e sua contenção [nao verificado].

Espias com `wraps` das funções reais `grade_dia` e `_abs_marcos`, durante o simulador, contam exposição a múltiplas grades e à função duplicada. Ocorrência concreta da corrida [nao verificado].

Desvio de dieta informado ao coordenador. Uma janela de 146 linhas do comando de pauta foi lida sem justificativa prévia. Nenhum arquivo alterado.

## 23/12 15:55 · sessao 69b7b5ae93e0 · - · - · origem=Ronald (tmux)

- **Faltou/Justificado:** permanece. A view ativa `ato_humano` exclusivamente para Trabalhou avulso, e os outros vereditos gravam ausência aprovada após consultar somente a tranca. `app/ponto/views.py:3633-3636`, `app/ponto/services/veredito_celula.py:529-535,619-630`. A exposição é o veto de `motivo_que_barra_ato_humano(colaborador,dia)` sem tranca e com `veto_de_lancamento(colab,tipo,data,data_fim=None,excluir_pk=None,excluir_ausencias=())` favorável. `app/ponto/services/fechamento.py:2037-2106`, `app/ponto/precedencia.py:514-639`. Pode alterar célula e insumo de competência protegida. `app/ponto/services/veredito_celula.py:245-248`, `app/ponto/services/ausencia.py:232-275,768-770`.
- **B3:** permanece a possibilidade de corrida. O ato avulso trava Empresa, porém a tranca grava diretamente e a publicação trava apenas o lote. `app/ponto/services/veredito_celula.py:515-535`, `app/ponto/services/fechamento.py:1784-1814`, `app/holerite/management/commands/processar_lote_holerite.py:125-146`. A relavra reconfirma veto. Consequência financeira efetiva [nao verificado]. `app/ponto/services/fechamento.py:2343-2346`.
- **Trabalhou perfeito:** permanece. A F6 recusa antes do ensaio que reconhece o dia completo. `app/ponto/services/veredito_celula.py:529-551`. Sonda chama `competencia_fechada(colaborador,timestamp,*,data_turno=...)`, `_marcos_do_dia(colaborador,data,*,carga=None)` e `simular_trabalhou(colaborador,data,marcos,pausas,*,agora,batidas=None)` para identificar mensal aprovado e retorno `([], [], '')`. `app/ponto/janelas.py:87-114`, `app/ponto/services/veredito_celula.py:27-54,388-493`. Veto impede escrita.
- **F1:** materialização da saída curada no HEAD, com rollback e motivo no envelope. `app/ponto/services/justificativa.py:820-824`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1186-1224`. Outros atos de horário ainda propagam falha de relavra na confirmação. `app/ponto/services/veredito_celula.py:287-299`, `app/ponto/views.py:3619-3622`. Uma sonda estática não identifica falhas transacionais reais [nao verificado].

`resolver_dia_oferecido_nas_datas(colaborador,datas,*,agora=None,carga=None)` permite restringir a medida à oferta-base, com `None` indicando desconhecimento. `app/colaboradores/services/calendario.py:293-339`.

## 23/12 15:53 · sessao 0fc6acc51fdf · IA-RESPONDE-INDISPONIVEL · leitura · origem=Code

RESUMO: achado | proximo: sonda SQL x cálculo nas duas rotas | onde: app/chamados/services/fila.py:134 e app/chamados/services/fila_por_causa.py:208

## 1. Onde o tempo é gasto

### `/api/mensageria/fila-idade/`

A rota executa `idade_e_vazao()` integralmente a cada chamada. Calcula:

- Estoque por cinco faixas de idade.
- Chamados criados e resolvidos em 7 e 30 dias.
- Abertos, arquivados, registrados, categorias e partição por verbo.
- Chamados sem dia do fato.

`app/api/views_mensageria.py:669-686`, `app/chamados/services/fila.py:88-142`.

**Achado principal:** a descrição da rota promete um COUNT barato, mas `_sem_dia()` percorre todos os chamados vivos e executa `dias_do_fato()`. A consulta inicial carrega somente quatro campos. O juiz acessa `chamado.celula.data` individualmente e pode carregar o histórico de batidas quando precisa recuperar o dia. `app/chamados/services/juizes_do_dia.py:92-96`, `app/chamados/juizes.py:104-105,177-232`.

Além disso, `por_verbo()` percorre novamente os vivos e as perguntas associadas. Essa parte já utiliza o veredito lavrado e consultas em lote. `app/chamados/services/fila.py:53-67`, `app/chamados/services/raiox.py:65-172`.

**Hipótese de maior custo:** `_sem_dia()`, pelas consultas individuais e pelo julgamento do histórico. A participação de cada trecho nos segundos medidos está [nao verificado].

O contexto do copiloto sequer aproveita o campo `sem_dia_do_fato` devolvido pela rota. `mensageria/nucleo/ferramentas.py:1166-1195`.

### `/api/mensageria/fila-por-causa/`

Calcula 14 gavetas de diagnóstico, respectivos donos, ações, colaboradores, chamados, toques humanos e chamados resolvíveis por toque. `app/chamados/services/fila_por_causa.py:68-112,278-333`, `app/api/views_mensageria.py:1612-1632`.

O custo cresce em três dimensões:

- **Por chamado:** resolve o dia do fato e classifica a causa.
- **Por colaborador da fila:** carrega batidas e células desde o chamado mais antigo, recuando 60 dias, e executa o pareador.
- **Por disputa:** consulta perguntas, decisões e tranca da competência.

`app/chamados/services/fila_por_causa.py:60,160-209,214-275`.

Dois pontos concretos de repetição:

1. `_gaveta_de()` chama `_disputa_do_chamado()` individualmente. Este chama um carregador em lote com apenas um chamado, fazendo até duas consultas por item. Havendo disputa, `respostas_sem_veredito()` acrescenta leituras e julgamento das perguntas. `app/chamados/services/fila_por_causa.py:221-226`, `app/chamados/services/fio.py:121-193`, `app/chamados/models.py:2082-2133`.
2. `particionar()` já devolve o mapa `dias`. `toques()` recebe essa mesma partição e executa `dias_do_fato()` novamente sobre todos os chamados. `app/chamados/services/fila_por_causa.py:208-209,318-319`.

**Hipótese de maior custo:** a soma das consultas por disputa, da recuperação repetida dos dias e do pareamento por colaborador. A divisão do tempo está [nao verificado].

### Universo percorrido

| Rota | Universo |
|---|---|
| Idade | Todos os vivos na partição por verbo e no contador sem dia. Referência histórica de 2.346 chamados em 08/09. `app/chamados/services/painel.py:135-155` |
| Causa | Todos os chamados em cobrança e seus colaboradores distintos. Referência histórica de 1.400 chamados, com 10 segundos de processamento. `app/chamados/services/fila_por_causa.py:160-209`, `mensageria/nucleo/ferramentas.py:1460-1463` |

Quantidade atual de chamados, pessoas, perguntas, batidas e células percorridas em 23/12: [nao verificado].

O código chama `fila-idade` no contexto padrão e `fila-por-causa` quando reconhece pergunta de estratégia. Os limites respectivos são 30 e 45 segundos. `mensageria/nucleo/ferramentas.py:372-390,1558-1566`, `mensageria/nucleo/core_client.py:249,397`.

## 2. Conta pronta e outros consumidores

**Já existe uma lavra parcial das duas contas**, a cada cinco minutos, em `PlacarNavbar.payload_placar`. `app/config/crons.py:411-412`, `app/core/management/commands/lavrar_badge_navbar.py:39-93`.

| Conta gravada | Consumidor |
|---|---|
| Verbo, cobrança e arquivados | Placar da Central sem filtros. `app/chamados/views.py:865-900` |
| Validar + Decidir e total da fila | Navbar. `app/core/context_processors.py:70-112,140-150` |
| Fila aberta por empresa | Inteligência. `app/inteligencia/views.py:101-105` |
| Total de toques e bloqueios de fechamento | `app/core/management/commands/lavrar_badge_navbar.py:63-78` |

A resposta completa de causa tem também cache de 300 segundos por cliente na mensageria. `mensageria/nucleo/ferramentas.py:1459-1469`.

A existência de lavra integral das faixas de idade, vazão e gavetas detalhadas por causa está [nao verificado].

**Quem repete o custo hoje pelo código:**

- A abertura da Central e seu placar filtrado repetem a partição por verbo. `app/chamados/views.py:757-775,891-900`, `app/chamados/services/painel.py:229-232`.
- A revisão semanal da supervisão repete a partição por causa, inclusive pela rota `/api/mensageria/revisao-semanal/`. `app/api/views_mensageria.py:2231-2237`, `app/escala/services/fase_12x36.py:267-278`.
- O cron da navbar também paga uma partição por causa a cada ciclo. `app/core/management/commands/lavrar_badge_navbar.py:58-65`.

Tempo atual desses consumidores: [nao verificado].

## 3. Obras vivas relacionadas

| Obra | Relação encontrada |
|---|---|
| O121 | Fatia 2/3 trata da lentidão do calendário e da gaveta, com teto de duas voltas. O mesmo gargalo das rotas está [nao verificado]. `app/docs/BACKLOG.md:1414-1415` |
| PIRAMIDE-DOS-JUIZES | Programa de unificação por camada, com migração de violações comprovadas após P3. A repetição de juízes nestas rotas é candidata à conferência do censo. `app/docs/BACKLOG.md:2421`, `app/docs/CORTES.md:970` |
| ORDEM-CADASTRO-CELULA | Trabalha na origem do vínculo e da célula. A K1 está reduzida à cobrança e ao marco. Sobreposição direta com a lentidão [nao verificado]. `app/docs/BACKLOG.md:2232` |
| DIA-DA-BATIDA-JUIZ-UNICO | Trabalha na entrada única do juiz de turno e marcos, autoridade consumida na recuperação dos dias do fato. É a dependência mais direta a conferir. `app/docs/CORTES.md:907`, `app/ponto/turnos.py:3071-3110` |

O item específico **FILA-POR-CAUSA-AS-OF** foi encerrado em 11/12 por falta de movimentação e dono. Tratava da data de referência da fase. `app/docs/BACKLOG.md:1081`.

As ocorrências de copiloto nos CORTES tratam também de RBAC e contadores estruturais. Corte específico que autorize a cura desta lentidão [nao verificado]. `app/docs/CORTES.md:511,570`.

## 4. Sonda mínima — até 55 segundos

Proposta de sonda, ainda [nao verificado] em produção.

Executar duas leituras em paralelo, na sessão que possui acesso ao banco, em transações somente leitura, com teto externo de 50 segundos.

| Leitura | Trechos instrumentados |
|---|---|
| Idade | `idade_e_vazao()`, `_sem_dia()`, `por_verbo()`. `app/chamados/services/fila.py:78-142` |
| Causa | `quadro(top=3)`, `particionar()`, `_gaveta_de()`, `dias_do_fato()` e `toques(p=q.pop('_particao'))`. `app/api/views_mensageria.py:1612-1616`, `app/chamados/services/fila_por_causa.py:139-333` |

Usar `connection.execute_wrapper` e relógio monotônico, em memória, emitindo por etapa:

- Número de consultas SQL e tempo acumulado.
- Tempo total e tempo restante fora da execução SQL.
- Consultas repetidas por formato, sem valores pessoais.
- Quantidade de chamados e colaboradores distintos.

O tempo restante inclui cálculo Python, transferência de resultados e materialização ORM. O perfil por função permite distinguir esses componentes. Se o teto chegar antes da conclusão, recolher etapa corrente e contadores parciais.

Nenhum resultado dessa sonda foi medido nesta leitura. [nao verificado].

## 5. ENTRADA-DE-OBRA

Conforme `CLAUDE.md:255-281`:

1. **Já faz ou é produção?** As contas existem. A indisponibilidade das rotas está medida, com 75 dos 100 timeouts ocorrendo durante leituras do sistema. `x_1_fatos.txt:2-6` (anexo fornecido).
2. **Quanto afeta?** Há medida da indisponibilidade. Pessoas distintas, dias e eventual efeito por competência ainda estão [nao verificado].
3. **Cabe em saída que já existe?** Existe lavra parcial utilizável para conferir o reaproveitamento na origem. `app/core/management/commands/lavrar_badge_navbar.py:39-93`.
4. **Depende de juiz em obra?** Conferir primeiro a dependência da DIA-DA-BATIDA-JUIZ-UNICO e da PIRAMIDE-DOS-JUIZES. O enquadramento como fatia depende da sonda. `CLAUDE.md:273-276`.
5. **Apetite.** Proposta de teto de duas voltas, uma de medição e outra de validação do enquadramento na origem existente. Esgotado o teto, reduzir ou encerrar conforme `CLAUDE.md:277-281`.

**Próximo passo:** executar a sonda do item 4 antes de decidir a abertura ou absorção da obra.

Leitura concluída sem alterações de arquivos. O hash por Git está [nao verificado], pois a cópia disponibilizada não contém histórico Git acessível.

## 23/12 15:53 · sessao 3bbe3e49d2ee · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: verde | proximo: devolver o aval conferido ao Code, com a origem da lentidao registrada em fila | onde: docker-compose.mensageria.yml:20 [nao verificado]

### 1. Conformidade com os cortes e leis vivas

**Itens (2) e (3) válidos.**

- A LEI-AKITA 1 determina literalmente: `Cura vai no sitio que e' a FONTE.` O comando do compose é a fonte da configuração que encerra prematuramente o trabalhador. A confirmação exigida pelo item (1) consta de `x_2_fatos.txt:2`. (`CLAUDE.md:11-13`, `app/docs/LEIS.md:59`, `docker-compose.mensageria.yml:20`)
- A lentidão das rotas do sistema fica como saldo de origem, respeitando o escopo literal do aval. A regra vigente estabelece `Achado fora do marco segue o ESMERIL.` (`x_1_aval.txt:7`, `x_2_fatos.txt:3-6`, `CLAUDE.md:31`, `CLAUDE.md:172`)
- O item (3) é compatível com o contrato existente. O caso de indisponibilidade real continua cobrado por `self.assertIn('indispon', r.json()['resposta'].lower())`. (`app/core/tests/test_ia_painel.py:48-52`)
- O corte HAIKU-OPERADOR permanece respeitado: `REGISTRAR, nao construir`. (`app/docs/CORTES.md:862`)

### 2. Publicação sem reiniciar o saas_core

**Cabe pelo HUP gracioso.** O comando literal é:

```sh
docker kill -s HUP saas_core saas_ui mensageria
```

`bin/deploy.sh:338`.

O próprio deploy declara `o master nao cai, cada worker termina a requisicao em voo e e' substituido por um novo`. O restart está restrito ao ramo `--restart`, que seria proibido pelo aval. (`bin/deploy.sh:303-321`)

O modo `--sem-migrate` recusa migrations pendentes do core. A situação desse portão no momento da publicação é [nao verificado]. (`bin/deploy.sh:197-200`)

Alteração do `command:` do mensageria exige recriação pelo compose, conforme `bin/deploy.sh:20-22`.

### 3. Leitores do compose e de `--max-requests 0`

| Leitor | Expressão literal | Efeito de acrescentar `--timeout N` |
|---|---|---|
| Selo de host | `*gunicorn*--max-requests\ 0*)` (`bin/selo_reciclagem.sh:55`) | Compatível |
| Selo do compose | `grep -q -- '--max-requests 0' docker-compose.mensageria.yml` (`bin/selo_reciclagem.sh:64`) | Compatível |
| Deploy | `bash "$RAIZ/bin/selo_reciclagem.sh"` (`bin/deploy.sh:284`, `bin/deploy.sh:404`) | Compatível |
| Teste de contrato | `CONFS = ('gunicorn.conf.py', 'gunicorn.core.conf.py')` e `valor_de(fonte, 'max_requests')` (`app/core/tests/test_contract_reciclagem.py:26`, `app/core/tests/test_contract_reciclagem.py:49-55`) | Compatível |

Outros consumidores externos à cópia: [nao verificado].

### 4. Construtor e classificação

- **`docker-compose.mensageria.yml` — Code, sessão principal**, como ato de infra. O wrapper proíbe expressamente `(r"(^|/)docker-compose", "docker-compose*")`. O subagente opus construtor também está restrito às hipóteses de `bin/disjuntor.py:4219-4223`. (`bin/codex_pergunta.sh:333`, `bin/deploy.sh:22`)
- **`app/core/views_ia.py` — Codex construtor.** A regra diz `PADRAO para todo app/ e bin/ que bin/codex_pergunta.sh permite`. (`CLAUDE.md:329-332`)

**Mão dupla**, considerando exclusivamente a alteração dos dois arquivos nomeados. Ambos passam pelos critérios de caminho e da pétrea, chegando ao retorno `return False, ('mao dupla: ...')`. (`bin/mao_unica.py:233-251`, `bin/mao_unica.py:280-293`, `bin/codex_pergunta.sh:345-358`)

### 5. Chamadores e prazos

- Admin: `TIMEOUT = 60.0`. (`app/core/views_ia.py:24`, `app/core/views_ia.py:39-40`)
- Exame noturno: `urllib.request.urlopen(req, timeout=90)`, com subprocesso de 120 s. (`eval/harness.py:24`, `eval/harness.py:53-56`)
- O cron chama `noturno.py`, às 05:02 segundo a documentação, que executa `harness.py`. (`app/config/crons.py:639-640`, `app/docs/CRONS.md:40`, `eval/noturno.py:36-37`)
- `gerar_haiku_dentes.py` lê fontes por `ast.parse(caminho.read_text(...))`. A ocorrência de `/api/perguntar/` é texto da tabela gerada. (`bin/gerar_haiku_dentes.py:27-28`, `bin/gerar_haiku_dentes.py:187-191`)

**75 s pode encerrar o trabalhador enquanto o exame ainda aguarda**, pois este espera 90 s. A existência de perguntas que efetivamente completariam entre 75 e 90 s é [nao verificado]. (`eval/harness.py:24`)

### Fila

- Corrigir no relato a origem do incidente. O trabalhador morreu lendo rotas do sistema. O modelo sequer foi chamado naquela pergunta. (`x_2_fatos.txt:3-4`)
- Registrar os 100 timeouts dos últimos 30 dias, sendo 75 nas leituras do sistema e 25 nas do modelo. Dos 100, 94 pertenciam ao exame noturno. (`x_2_fatos.txt:5`, `x_2_fatos.txt:8`)
- Considerar na conta do prazo os 57,8 s medidos de contexto e os 20 s configurados para o modelo. A soma ilustrativa chega a 77,8 s. (`x_2_fatos.txt:6`, `mensageria/nucleo/ia.py:20`)

O aceite da pergunta longa após a alteração permanece [nao verificado].

## 23/12 15:52 · sessao a6dc10f9b13f · IA-RESPONDE-INDISPONIVEL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: resolver a regressao de disponibilidade antes do pouso | onde: docker-compose.mensageria.yml:23 [nao verificado]

## 1. A conta dos 75 s

A conta fecha como margem para o proxy do core, mas não como orçamento completo da pergunta.

- O core configura 60 s para a chamada HTTP. `app/core/views_ia.py:24,32-40`.
- As ferramentas fazem consultas sucessivas, com prazos individuais de 30, 45 e até 60 s. `mensageria/nucleo/ferramentas.py:372-430`, `mensageria/nucleo/core_client.py:249,282,316,397`.
- O modelo tem prazo de 20 s por chamada e admite uma segunda tentativa de reescrita. `mensageria/nucleo/ia.py:20,79-90`, `mensageria/nucleo/copiloto.py:661-676`.

Com os contextos medidos no anexo:

| Pergunta | Contexto | Uma chamada ao modelo | Duas chamadas |
|---|---:|---:|---:|
| Simples | 33,3 s | 53,3 s | 73,3 s |
| Escala | 57,8 s | 77,8 s | 97,8 s |

Valores calculados usando os prazos nominais, sem despesas adicionais de processamento. `x_2_fatos.txt:6`, `mensageria/nucleo/copiloto.py:661-676`.

O exame noturno também chama `/api/perguntar/` e espera 90 s. A rota `/chat/` usa o mesmo motor. Portanto, existe consumidor interessado na resposta depois dos 75 s. `eval/harness.py:18-24`, `mensageria/nucleo/views.py:84-108`.

## 2. BLOQUEIO B1 — regressão de disponibilidade

Os dois trabalhadores síncronos são compartilhados pelas rotas do mensageria. O diff aumenta de 30 para 75 s o prazo nominal de ocupação de cada trabalhador. `docker-compose.mensageria.yml:23`, `mensageria/config/urls.py:10-18`, `x_1_diff.patch`.

Com duas perguntas simultâneas suficientemente longas:

| Consumidor | Antes | Depois |
|---|---|---|
| `/api/status/` | Espera pela liberação por volta de 30 s | Pode esperar até 75 s |
| `/health/` do mensageria | Mesma fila | Até 45 s adicionais de ocupação dos trabalhadores |
| Navbar com cache vencido | Pode obter status após a liberação dos trabalhadores | Pode esgotar seus próprios 60 s |

Comparação dos prazos nominais, sujeita ao tempo de reposição dos trabalhadores e à fila de pedidos. `docker-compose.mensageria.yml:23`, `mensageria/config/urls.py:7-15`, `app/core/views_ia.py:24-54`.

**A navbar amplia o efeito para outras páginas do sistema.** O processador de contexto consulta o serviço sincronamente quando falta cache. Se a consulta expira, grava `indisponivel` por outros 60 s e o botão aparece desabilitado. Consultas concorrentes durante a falta de cache podem acumular espera na UI. `app/config/settings/base.py:77-85`, `app/core/context_processors_ia.py:12-32`, `app/templates/base.html:301-303`.

O `/health/` público pertence ao saas_core, com trabalhadores próprios. Seu impacto indireto por carga concorrente está [nao verificado]. `Caddyfile:8-10`, `app/gunicorn.core.conf.py:1-6`.

A prova de saúde do `deploy.sh` usa o cliente de testes do Django dentro do contêiner e pode passar durante a saturação do Gunicorn. `bin/deploy.sh:373-396`.

A janela de saturação adicional decorre diretamente deste diff. Sua frequência em produção está [nao verificado].

## 3. Leitores da configuração

- `bin/selo_reciclagem.sh:53-68` aceita argumentos adicionais depois de `--max-requests 0` e verifica sua presença no compose.
- `bin/deploy.sh:284,404` invoca esse selo antes e depois da publicação.
- `bin/recursos.sh:191-197` verifica o cpuset vivo e o compose principal.

Nenhuma incompatibilidade encontrada nesses leitores. A configuração efetiva do PID 1 após a recriação está [nao verificado].

## 4. Recriação

O novo contêiner executará novamente `migrate --noinput` e importará o código presente na montagem `./mensageria:/srv`. Também carregará o ambiente declarado e a configuração de recursos e exposição de porta. `docker-compose.mensageria.yml:2-26`.

O anexo informa imagem idêntica, ambiente igual, migrações pendentes zero e log antigo copiado. `x_2_fatos.txt:7`.

Perdas possíveis:

- Requisições em andamento e processos iniciados por `docker exec`.
- Memória e caches locais dos trabalhadores, incluindo o cache da fila por causa.
- Log associado ao contêiner removido.

`eval/harness.py:45-56`, `mensageria/bin/sentinela_diario.sh:16`, `mensageria/nucleo/ferramentas.py:1465-1469`, `x_2_fatos.txt:7`.

Os registros persistentes do diário utilizam PostgreSQL no serviço `db`. `mensageria/nucleo/diario.py:140-143`, `mensageria/config/settings.py:30-37`.

Igualdade do código em disco com o código carregado pelos trabalhadores atuais, configuração efetiva da rede, duração da interrupção e existência de pedidos durante a recriação estão [nao verificado]. O compose principal não pôde ser conferido.

## 5. Fila

**F1 — Corrigir o comentário e a mensagem.** A afirmação de que ninguém espera além dos 75 s é falsa para o exame noturno. A aplicação dos 60 s como teto absoluto de duração também carece de demonstração. `eval/harness.py:18-24`, `app/core/views_ia.py:32-40`, `docker-compose.mensageria.yml:22`.

**F2 — Corrigir o diagnóstico da origem da demora.** Os fatos mostram mortes em `propostas_escala` e 25 mortes durante leitura do modelo. As médias de 15–18 s e a afirmação de que a causa se restringe a duas rotas não estão sustentadas pelo anexo. Registro no BACKLOG [nao verificado]. `x_2_fatos.txt:3-6`, `x_3_mensagem.txt:7-8`.

**F3 — Conferir o orçamento do exame noturno.** O harness executa perguntas sequencialmente e tem prazo global de 1.200 s no processo pai. Permitir mais 45 s por tiro pode aumentar o risco de interrupção da rodada. Impacto real [nao verificado]. `eval/harness.py:73-86`, `eval/noturno.py:36-37`.

O diff declara os 75 s conforme o item (2) descrito no pedido. O bloqueio é exclusivamente B1, pela regressão introduzida nas rotas compartilhadas e na renderização da UI. `docker-compose.mensageria.yml:23`, `app/core/context_processors_ia.py:22-28`.

Nota de leitura — uma chamada de leitura excedeu a janela solicitada em `mensageria/nucleo/views.py:1`, com saída truncada. Nenhum arquivo foi alterado.

## 23/12 15:18 · sessao ce796473e94d · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code roda selo, mutantes pendentes e ruff na VM | onde: bin/tests/test_tentativa.sh:246

## Entrega

- `bin/tentativa.py` — **200 linhas**.
- `bin/tests/test_tentativa.sh` — **248 linhas**.

Ambos dentro do teto da obra. (`bin/tentativa.py:200`, `bin/tests/test_tentativa.sh:248`)

**CASO-DE-ORIGEM:** TERM com `resultado=success`, `forma=killed`, `codigo=TERM` deve produzir estado vermelho e rc 90, conforme a regra implementada e o C2. A execução desta contraprova na VM permanece [nao verificado]. (`x_3_prova_gancho.txt:7`, `bin/tentativa.py:69`, `bin/tentativa.py:90`, `bin/tests/test_tentativa.sh:169`)

## Execuções locais

| Prova | Resultado | Onde |
|---|---|---|
| RED sem supervisor | rc 1, `VERMELHO RED: bin/tentativa.py ausente` | `bin/tests/test_tentativa.sh:14` |
| C10 | Guarda local exercitada, rc 90 e diagnóstico | `bin/tests/test_tentativa.sh:107` |
| C12 | `VERDE C12` | `bin/tests/test_tentativa.sh:114` |
| C14 | `VERDE C14` | `bin/tests/test_tentativa.sh:121` |
| C15 | `VERDE C15` | `bin/tests/test_tentativa.sh:131` |
| C15 com leitor plantado | rc 1, `VERMELHO C15: leitor antes da etapa: app/leitor.py` | `bin/tests/test_tentativa.sh:140` |
| `bash -n` | rc 0 | `bin/tests/test_tentativa.sh:1` |
| AST Python | Sem erro | `bin/tentativa.py:1` |
| `ruff` | Executável ausente, rc 127 | [nao verificado] |

**O selo completo saiu vermelho**, rc 1, com a frase:

```text
VERMELHO BARRAMENTO: sem barramento de usuario: Failed to connect to bus: Operation not permitted
```

C1–C9, C11 e C13 aguardam execução. A contraprova de C10 com barramento disponível também permanece [nao verificado]. (`bin/tests/test_tentativa.sh:243`)

## Mutantes

Os nove patches abaixo passaram em `git apply --check --no-index` sobre uma cópia temporária do supervisor. A certificação cabe ao Code.

O selo aceita o número do caso como argumento para executar a contraprova individual. (`bin/tests/test_tentativa.sh:11`, `bin/tests/test_tentativa.sh:240`)

### M1 — regra sem resultado

C9, frase esperada `VERMELHO C9: rc esperado 90, veio 0` [nao verificado]. C14 também produziu rc 1 e `VERMELHO C14: resultado deu verde` na execução local. (`bin/tests/test_tentativa.sh:45`, `:121`, `:204`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -68,5 +68,5 @@
 
 def verde(fechou, integro): [nao verificado]
-    return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
+    return (integro and len(fechou) == 1
             and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
 
```

### M2 — regra sem forma

C14 produziu rc 1 e `VERMELHO C14: forma deu verde`. (`bin/tests/test_tentativa.sh:128`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -69,5 +69,5 @@
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
 
 
```

### M3 — regra sem código

C14 produziu rc 1 e `VERMELHO C14: codigo deu verde`. (`bin/tests/test_tentativa.sh:128`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -69,5 +69,5 @@
 def verde(fechou, integro): [nao verificado]
     return (integro and len(fechou) == 1 and fechou[0]['resultado'] == 'success'
-            and fechou[0]['forma'] == 'exited' and type(fechou[0]['codigo']) is int and fechou[0]['codigo'] == 0)
+            and fechou[0]['forma'] == 'exited')
 
 
```

### M4 — not-found como verde [nao verificado]

C4, frase esperada `VERMELHO C4: estado esperado sem fim`. [nao verificado] (`bin/tests/test_tentativa.sh:175`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -115,5 +115,5 @@
         palavra = 'rodando'
     else:
-        palavra = 'sem fim'
+        palavra = 'verde' if bruto.get('LoadState') == 'not-found' else 'sem fim' [nao verificado]
     print(palavra)
     print(json.dumps(dict(abriu=abriu, fechou=fechamentos, **bruto)))
```

### M5 — falha do abriu ignorada

C10, frase esperada `VERMELHO C10: porta rodou sem abriu gravado`. [nao verificado] (`bin/tests/test_tentativa.sh:111`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -131,5 +131,5 @@
     except OSError as erro:
         print(f'registro: nao gravou abriu: {erro}', file=sys.stderr)
-        return 90
+        pass
     (RAIZ / evidencia).parent.mkdir(parents=True, exist_ok=True)
     pasta = Path(args.pasta).resolve()
```

### M6 — código do cliente decide

C2, frase esperada `VERMELHO C2: lanca apos TERM esperava rc 90, veio 0`. [nao verificado] (`bin/tests/test_tentativa.sh:169`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -136,5 +136,5 @@
     gancho = f':/usr/bin/python3 -B {json.dumps(str(SCRIPT).replace("%", "%%"))} fechou {tentativa}'
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
-    subprocess.run([
+    cliente = subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
@@ -145,10 +145,5 @@
         f'--setenv=PATH={caminho}', '--', '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
-    _, fechamentos, integro = le(tentativa)
-    if verde(fechamentos, integro): [nao verificado]
-        return 0
-    codigo = codigo_saida(fechamentos, integro)
-    print(f'{tentativa}: fim sem verde (rc {codigo})', file=sys.stderr) [nao verificado]
-    return codigo
+    return cliente.returncode
 
 
```

### M7 — 75 como vermelho

C7, frase esperada `VERMELHO C7: estado esperado sem vez`. [nao verificado] (`bin/tests/test_tentativa.sh:192`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -108,5 +108,5 @@
         palavra = 'sem fim'
     elif fechamentos:
-        palavra = 'sem vez' if codigo_saida(fechamentos, integro) == 75 else 'vermelho'
+        palavra = 'vermelho'
     elif not abriu:
         palavra = 'desconhecida'
```

### M8 — fechou escrito por quem espera, sem gancho

C8, frase esperada `VERMELHO C8: estado verde nao chegou no teto`. [nao verificado] (`bin/tests/test_tentativa.sh:197`, `:73`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -134,7 +134,6 @@
     (RAIZ / evidencia).parent.mkdir(parents=True, exist_ok=True)
     pasta = Path(args.pasta).resolve()
-    gancho = f':/usr/bin/python3 -B {json.dumps(str(SCRIPT).replace("%", "%%"))} fechou {tentativa}'
     caminho = f'{Path.home()}/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin'
-    subprocess.run([
+    cliente = subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
@@ -142,7 +141,9 @@
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
-        '-p', f'ExecStopPost={gancho}', *[f'--setenv={nome}' for nome in args.env],
+        *[f'--setenv={nome}' for nome in args.env],
         f'--setenv=PATH={caminho}', '--', '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
+    grava('fechou', tentativa, invocacao='mutante', resultado='success' if cliente.returncode == 0 else 'exit-code',
+          forma='exited', codigo=cliente.returncode)
     _, fechamentos, integro = le(tentativa)
     if verde(fechamentos, integro): [nao verificado]
```

### M9 — argumento na descrição

C11, frase esperada `VERMELHO C11: argumento no diario`. [nao verificado] (`bin/tests/test_tentativa.sh:222`)

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -138,5 +138,5 @@
     subprocess.run([
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
-        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
+        '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo} ' + ' '.join(args.argumentos[1:]),
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60',
```

### M10 — ordem da consulta

Se o leitor abrir primeiro o registro, pode encontrar apenas `abriu`. Entre essa leitura e a consulta ao systemd, o gancho grava `fechou` e a unidade desaparece. O leitor classificaria uma tentativa concluída como `sem fim`. Consultar o systemd primeiro e ler o registro depois permite observar o encerramento já gravado. (`bin/tentativa.py:98`, `:105`, `:116`)

## Conduta

O registro tem caminho derivado do script real, abertura anterior ao lançamento, escrita em `O_APPEND` com um único `os.write` e fechamento pelo `ExecStopPost`. A regra do verde é compartilhada por `estado` e `lanca`. (`bin/tentativa.py:13`, `:29`, `:69`, `:82`, `:123`)

O selo tem teto de 53 segundos, com limite adicional de 3 segundos para encerramento, e limpeza por nomes das unidades do próprio ensaio. O tempo efetivo com barramento disponível permanece [nao verificado]. (`bin/tests/test_tentativa.sh:5`, `:18`)

Houve uma janela de leitura de 144 linhas do selo novo, acima da dieta de aproximadamente 120 linhas. (`bin/tests/test_tentativa.sh:107`, antes dos ajustes finais)

LEI-AKITA: origem=bin/tentativa.py:69, testemunha=x_3_prova_gancho.txt:7, RED=bin/tests/test_tentativa.sh:14, quem-mais-le=bin/tests/test_tentativa.sh:131 e bin/suite_impacto_host.sh:392, juizes novos=regra do verde (aval ESMERIL-REGISTRO-NOVO-2312-1458), padrao=n/a (instrumento).

**Pronto pendente da execução do Code na VM e do verificador.**

_6866 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
