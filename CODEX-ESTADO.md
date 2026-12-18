# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 17:41** · publicado em **18/12/2026 17:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 17:41 · sessao 5fc7c726f0ac · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir contrato do wizard e explicitar espera da auditoria | onde: app/escala/services/cadastro_tipo.py:173

**A. Conferência**

- **REMEDE:** encerramento confirmado. **ACORDA:** x_2 corrige corretamente a premissa de x_1. Reprovada na c4, pousada na c8 em `4f68724a8`. `app/docs/RELATO.md:817,1032,1332`. Cron atualmente ativo [nao verificado].
- **EV:** os 36/242 tipos e 41 colaboradores conferem com os registros, mas a medição de produção é [nao verificado]. Isso não altera o destino. PAR encerrada e dona escolhida compatível. `app/docs/RELATO.md:4767`, `app/docs/BACKLOG.md:834,2165,2950`.
- **Wizard:** conferem a porta POST, o apagamento da pausa e os consumidores diretos. **Divergência:** na personalizada sob pai, a base vem de `tipo_base_ref` do POST. A herança citada por x_2 ocorre no outro ramo. Corrigir o contrato e acrescentar esse caso ao RED. `app/escala/services/cadastro_tipo.py:166-175,231`, `app/escala/views_wizard.py:98-108`, `app/escala/tests/test_jm_derivado.py:77`, `app/chamados/services/limbo_folgas.py:92`.
- **CUSTO:** manter aberta procede. O efeito registrado pertence à ACORDA-NA-PORTA-USO. Zero ocorrências em 885 agentes [nao verificado], portanto falta prova para encerrar. `bin/disjuntor.py:589,692`, `app/docs/RELATO.md:8926,8976`.
- **PREVISTO:** a classificação de INTERVALO como ordem e O317 como arquivo comum é sustentada pelo código. `app/ponto/services/fechamento.py:994,1106,2019`, `app/ponto/portas/celula.py:118,617`. Medida 697/653/602 pares, zero alterações e censo em voo [nao verificado]. Não impedem a decisão de sequência, condicionada ao censo atualizado.
- **LIMPEZA:** 886/490 e execução do seco4 [nao verificado]. O inventário precisa confirmar a lista. `app/docs/BACKLOG.md:2967`.

**B. Escopo**

O aviso cabe no aval, preservadas as validações existentes inclusive após confirmação. `app/escala/services/cadastro_tipo.py:302-309`. A abertura do construtor PREVISTO deve esperar o resumo da auditoria, conforme a proibição literal de x_6. A cronologia do commit `5f5967071` está [nao verificado].

**C. Leis**

MENOS-E-MAIS, L-001, L-002, L-004 e RAIA-NAO-FICA-PARADA sustentam o encaminhamento, observadas as correções acima. `CLAUDE.md:175-192`, `app/docs/LEIS.md:59-62`, `app/docs/PISTA.md:48`. O fechamento da O317 segue seu rito próprio. `app/docs/CORTES.md:706`.

**D. PRONTO**

Verificável por RAIAS atualizada, destinos registrados, inventário nominal no RELATO e PREVISTO reapontada. `app/docs/BACKLOG.md:9,1533,2010`. A execução posterior do aviso exige os REDs de x_2 corrigidos. CUSTO exige primeiro efeito real registrado.

perguntas de lei: 0

## 18/12 17:37 · sessao 4601edf40308 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 37 dívidas persistentes, 18 com efeito em dinheiro | feita 25 | absorvida 24 | divida 37 (dinheiro 18) | morta 8 | sem prova 5 | proximo: priorizar as 18 dívidas de dinheiro e medir os 5 casos sem prova | onde: app/docs/BACKLOG.md:2180–2356.

### Classificação das 99 obras

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2180 | RETRATO-PDF-CORTA-POR-QUE | FEITA | Motivo, ordenação, quebra de linha e attachment implementados em app/folha/views_retrato.py:406–490. Pouso b82a5ef08. | — | não |
| 2183 | CDV-D2-ROTULO-MENSAGERIA | ABSORVIDA | BO-TRI-R6-6-CDV-D2-ROTULO, BACKLOG.md:1357. Sonda de 18/12 registrou fechamento sem obra, conforme anexo. | — | sim |
| 2184 | CDV-D3-SAVE-INTEGRAL | DIVIDA | Instância carregada anteriormente sofre gravação integral em app/colaboradores/views.py:348–367 e services/colaborador.py:152–160. | sim | não |
| 2190 | OS6-CSF-UNIVERSO-B2b | ABSORVIDA | E4C-F1-B2b, BACKLOG.md:839,2190. Transferência registrada em acd0e673c, 02/12. | — | sim |
| 2191 | OS6-RELOGIO-DO-ATO-E4C | ABSORVIDA | E4C no modelo da F8, BACKLOG.md:2191,2480. Transferência em acd0e673c, 02/12. | — | sim |
| 2193 | [nome]-PRECEDENCIA-FERIADO-EDITADA | DIVIDA | app/ponto/precedencia.py:358–383 ainda usa a condição do vínculo para inserir feriado. | sim | não |
| 2194 | [nome]-FILA-OPUS | DIVIDA | Aviso de posto fechado ausente em app/templates/ponto/partials/_feriado_vira_trabalho.html:11 e calendário em app/colaboradores/services/calendario.py:871–873. | não | não |
| 2195 | [nome]-VIEW-EMPRESAS-VISIVEIS | DIVIDA | app/ponto/views.py:3702–3736 altera o dia sem conferir empresa visível. | sim | não |
| 2196 | [nome]-BOTAO-EM-FOLGA-DA-ESCALA | DIVIDA | app/colaboradores/services/calendario.py:871–873 oferece botão em qualquer célula falsa no feriado. app/ponto/portas/celula.py:728–758 permite a edição. | sim | não |
| 2197 | FERIADO-VINCULO-CHAVE-PELA-TELA | DIVIDA | app/colaboradores/views.py:428–480 não oferece a chave. Escritor existente em services/vinculo.py:897–951. | sim | não |
| 2198 | FERIADO-MARCA-DO-POSTO-NO-POST | DIVIDA | app/colaboradores/views.py:898–930 não recebe a marca no POST. Porta existente em services/feriado_do_posto.py:325–375. | sim | não |
| 2200 | P4-SYNC-FERIADO | DIVIDA | app/colaboradores/management/commands/sincronizar_feriado_admin.py:45–73 grava a partir de snapshot sem a sequência de travas requerida. | sim | não |
| 2201 | MAPA-TRAVAS | DIVIDA | Ordens de trava diferentes em app/colaboradores/services/vinculo.py:1054–1074 e app/ponto/portas/celula.py:728–737. | não | não |
| 2202 | WATCHDOG-NOS-LANCADORES | DIVIDA | bin/regua.sh:165–169 e bin/pre-push.sh:142–146 conservam lançadores próprios sem watchdog. | não | não |
| 2203 | FERIADO-P4-MINIMO-2211-1016 | ABSORVIDA | FERIADO-P4-MINIMO-V2-2211-1105, BACKLOG.md:2117. P4 residual em BACKLOG.md:2200. | — | não |
| 2204 | SUITE-OOM-ESTADOS-ANTES-2211-1025 | FEITA | Especificação entregue, conforme RELATO.md:10881 e BACKLOG.md:2204. Reverificação das três lacunas [nao verificado]. | — | não | [nao verificado]
| 2205 | SIMPLIFICA-2211-1040 | ABSORVIDA | SIMPLIFICA-V2-2211-1202, BACKLOG.md:2206. | — | não |
| 2206 | SIMPLIFICA-V2-2211-1202 | ABSORVIDA | SIMPLIFICA-V3-2211-1726, BACKLOG.md:2207 e CORTES.md:663. | — | não |
| 2208 | SIMPLIFICA-FILA-OPUS | DIVIDA | B3 ainda julga operações por caminhos limitados em bin/disjuntor.py:2472–2478,2573–2577. | não | não |
| 2209 | PODA-7B | ABSORVIDA | CLAUDE-MD-ENXUTO-2, BACKLOG.md:3383. Redução registrada em RELATO.md:9837,9932, com pouso em 02/12. | — | sim | [nao verificado]
| 2210 | QUARENTENA-VENCIDA | DIVIDA | As três entradas continuam em app/core/testes_em_quarentena.txt:6–8. | não | não |
| 2212 | UMA-OBRA-FERIADO-2211-0107 | MORTA | Despacho pontual de paralelização P2/P3 superado pela execução e encerramento daquele foco, RELATO.md:10925–10927 e BACKLOG.md:2119. | — | não |
| 2213 | UMA-OBRA-FERIADO-2211-0109 | FEITA | Trava em app/colaboradores/services/feriado_do_posto.py:321–326 e teste concorrente em app/colaboradores/tests/test_feriado_matriz_p3_trava.py:65–131. | — | não |
| 2214 | FERIADO-A5-PREVIA | FEITA | Guarda de sombra e rollback em app/colaboradores/services/feriado_do_posto.py:390–427. Teste em test_feriado_previa_da_marca.py:158–163. | — | não |
| 2216 | REABERTURA-QUE-A-PORTA-RECUSA | DIVIDA | app/chamados/services/fio.py:510–514 e app/templates/chamados/partials/modal_fio.html:424–425 ainda permitem formulário sem alvo reabrível. | não | não |
| 2217 | EXPLICADOR-EM-LOTE | DIVIDA | app/chamados/services/fio.py:571–572 passa carga ausente e services/explicador.py:164–166 recarrega por disputa. | não | não |
| 2218 | E4C-F5-SILENCIO-ADMIN | DIVIDA | CORTES.md:623 exige dono admin para ressuscitada na aberta. app/chamados/services/tarefa_do_dia.py:193–194,411–413 conserva silêncio sem essa ação. | não | não |
| 2219 | ATO-EM-ESCRITOR-UNICO | FEITA | Porta HLC em app/chamados/models.py:5237–5263,5295–5334. Delegações em services/disputa_emissao.py:1716–1720 e services/validacao.py:177–180. | — | não |
| 2220 | MEDIDA-FOLHA11-2111 | SEM PROVA | Anexos ausentes, BACKLOG.md:2220. Sonda de leitura dos casos nominais e competência 11 basta. Resultado [nao verificado]. | — | não |
| 2222 | E4C-F5-A1C-E-SILENCIO-V1 | ABSORVIDA | E4C-F5-CONSTROI, BACKLOG.md:2421, E4C-F5-SILENCIO-ADMIN, BACKLOG.md:2218, e E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414. | — | não |
| 2223 | CADERNO-DE-CORTES-2011 | FEITA | Entrega e publicação integral registradas em RELATO.md:11421,11607–11608. | — | não |
| 2224 | CORTES-DO-CADERNO-2011-1330 | FEITA | Cinco cortes registrados em CORTES.md:646–650. | — | não |
| 2225 | FORCA-NA-F5-E-CADEIA-2011-1340 | MORTA | Despacho pontual sucedido pela resposta 1355 em RELATO.md:11296–11297. CADEIA com baixa de 11/12 em BACKLOG.md:2115. | — | sim |
| 2227 | CRUZA-O-PRE-MAPA | FEITA | Entrega da leitura registrada em RELATO.md:11304 e BACKLOG.md:2227. | — | não |
| 2228 | RAIZ-DA-DISPUTA-F1-RASCUNHO | ABSORVIDA | CORTE-1450-RAIZ-F1-REABRE-A-MAIS-RECENTE, CORTES.md:651. RAIZ-DA-DISPUTA, BACKLOG.md:2605. | — | não |
| 2230 | BRIEF-ABRE-COM-MAPAS-CONSULTADOS | FEITA | Conduta registrada em BACKLOG.md:2230 e aplicada no brief CADEIA-20-PASSO-1, RELATO.md:11165. Aplicação universal [nao verificado]. | — | não | [nao verificado]
| 2231 | O176-DECISAO-1330 | FEITA | Decisão pelo título em app/core/esteira_vigia.py:306–318. Retirada posterior do fabricante em CORTES.md:696. | — | não |
| 2232 | COL515-DECISAO-1330 | ABSORVIDA | VINCULO-LINHA-DO-TEMPO, BACKLOG.md:1286, e VIGENCIA-SOBREPOSTA-COL515, BACKLOG.md:1261. | — | não |
| 2233 | E4D-F5-LINHA-FISICA-VALIDACAO | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2233,2414. Escrita de validação em app/chamados/services/validacao.py:172–180. | — | não |
| 2235 | REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO | DIVIDA | app/ponto/portas/celula.py:343–357 troca escala geradora de célula existente sem julgamento do dono do dia. | sim | não |
| 2236 | FERIADO-PREVISTO-EM-SEM-RECORTE | DIVIDA | app/escala/signals.py:137–146 e app/ponto/services/fechamento.py:2019–2025 invalidam por colaborador sem recorte de competência exportada. | sim | não |
| 2237 | GRADE-ATUALIZA-PELO-GIT | ABSORVIDA | GRADE-FONTE-EM-DADOS, BACKLOG.md:2395, e INVENTARIO-PELA-REGRA, BACKLOG.md:2366. | — | não |
| 2238 | CODEX-FECHA-A-VOLTA-V1 | MORTA | V1 ficou como estudo em RELATO.md:11424. V2 aprovado em BACKLOG.md:2238. | — | não |
| 2239 | FERIADO-NASCER-ACHADOS-V1 | DIVIDA | app/colaboradores/services/feriado_do_posto.py:209–224 ainda exclui vínculos futuros. Critérios da marca divergem em app/escala/models.py:1055–1063. | sim | não |
| 2240 | FERIADO-NASCER-ACHADOS-V2 | DIVIDA | app/colaboradores/services/vinculo.py:1163–1177 reabre vínculo antigo sem atualizar chave. app/escala/services/vigencia_sem_trilha.py:43–47 mantém alcance amplo. | sim | não |
| 2241 | PONTA-ACHADOS-OPUS-V4 | DIVIDA | app/ponto/services/ponta_pequena.py:83–107 aplica limite atual a evento antigo. Docstring residual em :12. | sim | não |
| 2242 | CADEIA20-V2M-ACHADOS | MORTA | Relógio corrigido em app/ponto/services/cartorio.py:2405. Script apontado retirado pela LIMPEZA-1-1212-0850, RELATO.md:4496. | — | sim |
| 2243 | TIPO-ITEM3-NAOBLOQ-V5C | ABSORVIDA | TIPO-NA-FONTE item 3, BACKLOG.md:2114. Resíduos da ata ainda presentes em app/escala/utils.py:2038–2047. | — | não |
| 2245 | RAZAO-CASO-COL306 | ABSORVIDA | RAZAO-DA-SOBRA, BACKLOG.md:2244. Classe em app/escala/orfa_classe.py:63–100 e teste nominal em app/ponto/tests/test_razao_sobra_lavra.py:194–232. | — | não |
| 2246 | CASO-LITERAL-14 | FEITA | Homologação registrada em BACKLOG.md:2246 e commits 3e765506b, aff4260b2. | — | não |
| 2247 | ORFAS-VOLTOU | SEM PROVA | Porta em app/chamados/reconciliador.py:1890. Anexo demonstra recorte verde em 18/12, 6f9362074. Sonda de leitura das 16 perguntas, quatro células e trilha basta. Resultado nominal [nao verificado]. | — | sim |
| 2248 | TIPO-ITEM1-DIMENSAO | FEITA | bin/leitores_de_chave.py:3–40 e bin/tests/test_leitores_de_chave.sh:154–188,303–308 cobrem as lacunas e mutantes. | — | não |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | DIVIDA | app/ponto/precedencia.py:52–79 mantém fallback literal `atestado` para tipo desconhecido. Dossiê colhido em 12/12, conforme anexo. | sim | sim |
| 2256 | TRIAGEM-FILA-OPUS-V6 | DIVIDA | app/templates/ponto/triagem/apto.html:124,244 conserva selfie obrigatória. app/scripts/check_a_lei_batida.py:15,21 mantém regex do gate. | não | não |
| 2259 | C20-FIO-MUDO-FILA-CODEX | DIVIDA | app/chamados/models.py:3658–3666 ainda reaponta diretamente, existindo porta em services/fio.py:1114. | não | não |
| 2260 | C20-FIO-MUDO-FILA-OPUS | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:130–150 ainda lê relógio próprio sem `--agora`. | não | não |
| 2261 | LEI-FIO-MUDO-B | ABSORVIDA | FIO-E0-V4-E4A-2, BACKLOG.md:2593. Varredura sem apply em app/config/crons.py:1662,2186. Fechamento registrado em 17/12. | — | sim |
| 2264 | SAIDA-MADRUGADA-VESPERA-DSTL1-7 | ABSORVIDA | MOTOR-LE-O-TURNO, BACKLOG.md:2538, cobre dia do par, motor e DiaPago. | — | não |
| 2265 | DIAPAGO-REALIZADO-FOLGA-FERIADO | FEITA | Pedido era medir. Medida registrada em BACKLOG.md:2265. Soma correspondente em app/ponto/services/dia_pago.py:583–600. | — | não |
| 2266 | FOLHA-JULGA-DIA-ORFAO-COL741 | DIVIDA | app/ponto/services/fechamento.py:1045–1084 apura órfãos e services/espelho.py:1220–1226 apura fatias cobertas. Caso nominal atual [nao verificado]. | sim | não |
| 2269 | ESPURIA-TELA-DECLARADA-X-LANCADA | DIVIDA | app/templates/ponto/espelho.html:206–210 exibe tipo, período e decisor, faltando distinção de origem e número da disputa. | não | não |
| 2271 | ESPURIA-TELA-FERIADO-CARD | DIVIDA | app/templates/ponto/espelho.html:181 omite `dia.feriado` na condição do card, embora services/espelho.py:895 publique o campo. | não | não |
| 2276 | CLASSE-D-FILA-OPUS-2411 | DIVIDA | app/chamados/management/commands/vigiar_fio_morto.py:81 ainda importa `_em_operacao` privado. | não | não |
| 2283 | SELO-SEM-RELOGIO-JULGA-ARQUIVO | DIVIDA | app/core/tests/test_selo_teste_sem_relogio.py:32–35 aceita arquivo inteiro quando encontra qualquer `freeze_time`. | não | não |
| 2286 | ESMERIL-SEM-DIA-DO-TURNO | ABSORVIDA | DIA-DA-BATIDA-JUIZ-UNICO, BACKLOG.md:1925, e MOTOR-LE-O-TURNO, BACKLOG.md:2538. Passos de dezembro registrados nessas linhas. | — | sim |
| 2289 | PUSH-PRESO-14 | MORTA | Despacho pontual para push daquele marco, BACKLOG.md:2289. Estado remoto [nao verificado]. | — | não | [nao verificado]
| 2292 | ESMERIL-V2-PLACAR-DADO-GERADO | DIVIDA | app/core/espelho_verdade.py:61,94,181 conserva medidas literais no código. | não | não |
| 2293 | ESMERIL-SEM-POLITICA (SILENCIADO-ATE-E-PRAZO) | DIVIDA | Relógio duplicado em app/chamados/services/verbos.py:48–51 e services/painel.py:190. Parâmetros sem consumo em services/juizes_do_dia.py:75–100. | não | não |
| 2296 | BO-[nome]-0611 | ABSORVIDA | BO-[nome]-0611-V2, BACKLOG.md:2297, substitui o quadro anterior. | — | não |
| 2306 | LEI-AKITA-POR-COMMIT | DIVIDA | bin/tests/test_lei_akita.sh:442–448 aceita commit sem linha LEI-AKITA. bin/commit_msg.sh:43 usa esse juiz. | não | não |
| 2307 | COTA-JSON-VOLTA | FEITA | Escrita atômica em bin/statusline_cota.py:49–54. Chamador em .claude/settings.json:74–76. | — | não |
| 2308 | COL451-VIGIA-X-ATO-DO-DIA | SEM PROVA | Sonda dos três dias pelas funções de app/chamados/management/commands/backfill_fio_morto_e4b.py:85–123 e app/chamados/services/vigia_fio.py:524–534 basta. Divergência atual [nao verificado]. | — | não |
| 2310 | FURO-COM-ABONO-NO-MESMO-DIA | SEM PROVA | Sonda de leitura de 31/10 com cobertura integral/parcial e `datas_falta` do motor basta. Sítios app/ponto/services/fechamento.py:1141–1145 e app/ponto/supra_juiz.py:330. Causa nominal [nao verificado]. | — | não |
| 2311 | ABONO-LE-O-CATALOGO | DIVIDA | app/escala/utils.py:1337–1345 e app/ponto/services/dia_pago.py:423–431 somam ausência como abono. Catálogo manda SUPRIME em app/ponto/catalogo/ausencias.py:92–93. | sim | não |
| 2317 | R1-NOTURNO-DOIS-CASOS | ABSORVIDA | ORACULO-E6-43-DEFEITOS recebeu dono propagado em BACKLOG.md:2004, com aposentadoria em :2904–2905. MOTOR-LE-O-TURNO-DIA-DO-PAR recebe `_vespera`, BACKLOG.md:2132. | — | sim |
| 2318 | VIGIA-DISCO | FEITA | Commits c335fc504 e 2bdf699ce. Implementação em bin/disco_estado.py:44–46, bin/relato.sh:48–50 e bin/gerar_estado.py:302. | — | não |
| 2319 | FAXINA-E-N4 | FEITA | Teto quatro em bin/codex_admissao.py:51–55, bin/codex_vagas.conf:1 e selo bin/tests/test_teto_construtores_fonte_unica.sh:63–65. Faxina registrada em RELATO.md:10333. Rajada real [nao verificado]. | — | não |
| 2320 | PORTAO-MEDE-A-PRODUCAO | ABSORVIDA | N4-CONTRATO-V2, BACKLOG.md:1997, que redefine o portão pela saúde do cliente. bin/codex_pergunta.sh:712–732. | — | não |
| 2321 | COMBOIO-INSTRUMENTO | MORTA | Comboio pontual de 26/11, com prazo às 23h, BACKLOG.md:2321. Ordem posterior em :1997,2001. | — | não |
| 2323 | CODEX-PUXA-PAR-E-RED-E4D | ABSORVIDA | E4D-CONTRATO-ROTA-B, BACKLOG.md:841 e RELATO.md:10516. PAR-PELO-TURNO posteriormente encerrada em BACKLOG.md:2165. | — | não |
| 2324 | CODEX-3-JA | FEITA | Commit f69a1cebf implementou três vagas. Configuração posteriormente ampliada em bin/codex_vagas.conf:1. | — | não |
| 2325 | VAGA-NUNCA-OCIOSA | DIVIDA | Conduta em CLAUDE.md:260. bin/codex_vagas_estado.py:22–64 publica aberturas, faltando minutos ociosos. Despacho posterior em RELATO.md:7371. | não | sim |
| 2326 | B4-CODEX-VIRA-AVISO | ABSORVIDA | CUSTO-DE-COORDENACAO, BACKLOG.md:2447. Orçamento continua medido em bin/disjuntor.py:4802–4809. | — | não |
| 2328 | PAUSA-INTERNA-NO-PARTIDO | DIVIDA | app/ponto/motor_calculo_v2.py:3199–3205 recorta intervalos, mas grava duração integral. BACKLOG.md:2328 registra exposição zero na comp 11 medida. | sim | não |
| 2330 | PAR-RELAMPAGO-ACHADOS-OPUS-2611 | DIVIDA | Comentário residual em app/ponto/motor_calculo_v2.py:1241–1247. app/ponto/turnos.py:3170–3184 reapresenta uma batida por vez. Trava permanece em app/folha/export.py:599–618 e views.py:135,183. | sim | não |
| 2333 | FERIADO-UM-JUIZ | FEITA | Juízo em app/ponto/motor_calculo_v2.py:1017–1037, partição em app/ponto/calculador/regras.py:397–455 e folha em services/fechamento.py:1223–1245. | — | não |
| 2336 | CCM-AUTO-REVERT-ABORT | FEITA | app/core/esteira_vigia.py:1331–1334 executa `git revert --abort` quando o revert falha. | — | não |
| 2337 | PISTA3-NA-ESTEIRA | FEITA | Pouso d7c36fda1, 03/12. Seleção por host e vaga em bin/suite.sh:552–607. | — | sim |
| 2338 | ROTA-PISTA-PRIMEIRO | FEITA | Pouso e4dc3c948, 04/12. Rota e certificação em bin/suite.sh:552–607,790–797. Medida posterior em 535c444d3. | — | sim |
| 2339 | ACORDA-LIGA | FEITA | bin/acorda.py:215–245 dispara e registra cadeia. bin/rc_sem_colher.py:406–411,630–677 reconhece consumido e trava satisfeita. Efeito posterior registrado em BACKLOG.md:2546. | — | sim |
| 2340 | ROTA-E-COLHEITA | MORTA | Despacho pontual de 03/12, BACKLOG.md:2340. Rota posteriormente pousada em e4dc3c948. | — | sim |
| 2341 | PISTA2-JA | MORTA | Conduta temporária até a rota, BACKLOG.md:2341. Fechada em 8b07c8ea2, 03/12. | — | sim |
| 2342 | DESENHO-SEIS | FEITA | Decisões escritas em PROMPTS.md:3435. Item 3 sucedido pelo corte de CORTES.md:688. | — | sim |
| 2343 | ESPELHO-ONLINE | FEITA | Corte registrado e aplicações publicadas em CORTES.md:688, commits 54f9b267e, c45e9d33a, 315a4a194. | — | sim |
| 2344 | ACORDA-NO-CRON | SEM PROVA | Registro de conferência em BACKLOG.md:2344 e RELATO.md:6411. Crontab vigente [nao verificado]. Sonda de leitura do agendamento basta. | — | sim |
| 2346 | SELOS-VERMELHOS-DA-BASE | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:1195, e SELOS-DE-HOST-SALDO-M10, BACKLOG.md:3336. | — | sim |
| 2347 | CODEX-4-VAGAS | ABSORVIDA | FAXINA-E-N4, BACKLOG.md:2319. Teto e configuração atuais em bin/codex_admissao.py:54 e bin/codex_vagas.conf:1. | — | não |
| 2350 | E1C-LIMITE-COMERCIAL | DIVIDA | app/ponto/motor_calculo_v2.py:3676–3699 ainda calcula limite pelos marcos com fallback de 480 minutos. | sim | não |
| 2356 | FOLGA-TRAB-COMERCIAL-PREVISTO-0 | FEITA | Pagamento da FT soma o trabalhado integral em app/ponto/motor_calculo_v2.py:320–321 e services/fechamento.py:1243–1245. Caso comercial coberto na bateria em app/ponto/tests/test_o280_bateria_da_lei.py:4624–4651. | — | não |

### Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 25 |
| ABSORVIDA | 24 |
| DIVIDA — dinheiro | 18 |
| DIVIDA — demais | 19 |
| MORTA | 8 |
| SEM PROVA | 5 |
| **TOTAL** | **99** |

Contagem das 99 linhas classificadas acima, correspondentes ao recorte de BACKLOG.md:2180–2356.

### Dívidas — dinheiro primeiro

**18 dívidas de dinheiro**

1. **CDV-D3-SAVE-INTEGRAL** — restringir campos gravados ou recarregar a instância sob trava. app/colaboradores/services/colaborador.py:152.
2. **[nome]-PRECEDENCIA-FERIADO-EDITADA** — fazer a precedência respeitar o dia editado. app/ponto/precedencia.py:358.
3. **[nome]-VIEW-EMPRESAS-VISIVEIS** — conferir a empresa autorizada antes de editar o feriado. app/ponto/views.py:3702.
4. **[nome]-BOTAO-EM-FOLGA-DA-ESCALA** — distinguir feriado de folga própria antes de permitir conversão. app/colaboradores/services/calendario.py:871.
5. **FERIADO-VINCULO-CHAVE-PELA-TELA** — ligar a tela ao escritor da chave, mediante corte previsto. app/colaboradores/views.py:428.
6. **FERIADO-MARCA-DO-POSTO-NO-POST** — integrar marca e trilha ao formulário do posto. app/colaboradores/views.py:898.
7. **P4-SYNC-FERIADO** — serializar sincronização com a ordem de travas definida. app/colaboradores/management/commands/sincronizar_feriado_admin.py:45.
8. **REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO** — consultar o dono do dia antes de trocar vínculo gerador. app/ponto/portas/celula.py:343.
9. **FERIADO-PREVISTO-EM-SEM-RECORTE** — limitar invalidação às competências elegíveis. app/ponto/services/fechamento.py:2019.
10. **FERIADO-NASCER-ACHADOS-V1** — alinhar alcance temporal e critérios da marca. app/colaboradores/services/feriado_do_posto.py:209.
11. **FERIADO-NASCER-ACHADOS-V2** — respeitar a marca na reativação e restringir a busca de trilha. app/colaboradores/services/vinculo.py:1163.
12. **PONTA-ACHADOS-OPUS-V4** — resolver aplicação retroativa do limite de cadastro. app/ponto/services/ponta_pequena.py:83.
13. **LASTRO-FAIXA-SEM-DEFAULT** — dar faixa explícita aos tipos ativos e recusar tipo desconhecido. app/ponto/precedencia.py:52.
14. **FOLHA-JULGA-DIA-ORFAO-COL741** — unificar o julgamento de dias órfãos entre folha e espelho. app/ponto/services/fechamento.py:1045.
15. **ABONO-LE-O-CATALOGO** — consultar o efeito do catálogo antes de somar abonos. app/ponto/services/dia_pago.py:423.
16. **PAUSA-INTERNA-NO-PARTIDO** — descontar pausa interna do realizado. app/ponto/motor_calculo_v2.py:3205.
17. **PAR-RELAMPAGO-ACHADOS-OPUS-2611** — permitir julgar conjuntamente as duas 

[truncado em 20000 de 22753 caracteres]

## 18/12 17:37 · sessao eec5da284ee2 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: achado | feita 28 | absorvida 12 | divida 39 (dinheiro 12) | morta 8 | sem prova 10 | proximo: priorizar as 12 dividas de dinheiro | onde: app/docs/BACKLOG.md:2735–2964.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2735 | FIO-E0-V4-VIGIA-FABRICA-POR-EVENTO-CRESCE | FEITA | C5 respondeu a causa de 129 dos 139 itens. RELATO-ARQUIVO.md:47058 e app/chamados/services/fabrica_da_celula.py:87,105,185. Estoque dos 10 restantes [nao verificado]. | — | nao |
| 2737 | E4A1-C6-X-PASSADO-SEM-TURNO | DIVIDA | app/chamados/services/fabrica_da_celula.py:203-211 retorna antes de desfazer. app/chamados/juizes.py:1688-1691 ainda considera viva a pergunta. | nao | nao |
| 2738 | E4A2-RELOGIO-FIO-VIVO | DIVIDA | app/chamados/juizes.py:663-666 relê o relógio. app/chamados/services/disputa_emissao.py:1581 chama sem injetar o corte temporal. | nao | nao |
| 2740 | O169-JUIZES-760 | ABSORVIDA | F5-CONTRATO-V2, BACKLOG.md:2124. Guarda implementada em app/chamados/juizes.py:894-906. Alcance do fallback histórico [nao verificado]. | — | nao |
| 2744 | REVERTER-IDA-TRILHA-FRACA | DIVIDA | app/ponto/management/commands/aplicar_col900.py:207-213,236-254 mantém trilha sem hash por ato, exceção automática à lavra e recálculo repetido. | sim | nao |
| 2745 | REVERTER-ANTES-LOG-ANTES-DO-JSON | DIVIDA | app/ponto/management/commands/aplicar_col900.py:78-89 registra auditoria antes de gravar a reversão. | nao | nao |
| 2746 | O169-NAO-MEDIDO-ESCAPA | DIVIDA | app/ponto/services/cluster_espurio.py:116-128,150-152 exclui casos não mensuráveis sem contador próprio. | nao | nao |
| 2747 | O169-RC2-ENGOLIDO | DIVIDA | app/core/services/crons_quebrados.py:16,46 e app/core/management/commands/pipeline_placar.py:144-150 deixam o alarme do cluster fora da falha agregada. | nao | nao |
| 2748 | O169-TESTE-ORM-RC2 | DIVIDA | app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:388-396 usa dublê. test_varredura_cluster_evento.py:64-84 cobre outro desfecho. | nao | nao |
| 2749 | O169-DONO-VOCABULARIO | DIVIDA | app/ponto/services/cluster_espurio.py:150 devolve PONTO, fora do vocabulário de LEIS.md:124. | nao | nao |
| 2750 | O169-CRONS-MD-ALARME | FEITA | app/docs/CRONS.md:49 já declara `--alarme`. app/ponto/tests/test_varredura_cluster_evento.py:90-95 confere. | — | nao |
| 2752 | O169-V5-SEM-TESTE-CONCORRENTE | DIVIDA | app/ponto/tests/test_o169_legado_encerrado_por_idade.py:122-124,149-157,195-216 testa aplicação sequencial. | nao | nao |
| 2753 | PERGUNTA-VIVA-COM-CELULA-ABSOLVEU | SEM PROVA | Caso histórico específico. app/chamados/reconciliador.py:805-818 e services/relavra_via.py:181-185 restringem o alcance. Medir ato, C6 e rota da pergunta 54831. Sonda de leitura basta. [nao verificado] | — | nao |
| 2754 | PLACAR-A5-RC2-SEM-ALARME | DIVIDA | app/core/management/commands/pipeline_placar.py:132-145,171-176 permite ALARME individual e A5 OK. | nao | nao |
| 2755 | PLACAR-FABRICA-UNIDADE | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:186-216 soma perguntas e pautas. bin/placar_code.sh:382-384 rotula perguntas. | nao | nao |
| 2757 | E4A2-LIMBO-EXPORTADO-COMO-ALVO | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:117-126 conta ESTRUTURA. services/fabrica_da_celula.py:216-233 encaminha à Pauta DP. | nao | nao |
| 2758 | E4A2-SELO-6G-SUBSTRING | DIVIDA | app/chamados/tests/test_selo_emissor_fio_mudo.py:272 continua aceitando substring numérica. | nao | nao |
| 2761 | PAUTA-SEM-TURNO-PREFIXO-RESERVADO | DIVIDA | app/pautas/views.py:76-82 e services.py:176-208 aceitam texto livre. app/chamados/services/fabrica_da_celula.py:327-330 identifica pelo prefixo. | nao | nao |
| 2763 | PASSADO-SEM-TURNO-SEM-PAUTA-NAO-CONTADO | DIVIDA | app/chamados/services/fabrica_da_celula.py:48,58-61,244-247,355-367 mantém a saída sem contador de pauta faltante. | nao | nao |
| 2769 | SONDA-SEM-GRANT | DIVIDA | bin/sonda_leitura.sh:140-143,153-164,191-193 contém alteração de role e concessão de privilégios na sonda. | nao | nao |
| 2770 | SONDA-MATRIZ-DE-TRANSICOES | FEITA | RELATO-ARQUIVO.md:47157 registra matriz de 50 células, rc 0 e triagem T1–T7. Construção derivada permanece em SONDA-SEM-GRANT. | — | nao |
| 2774 | SOMBRA-HOJE-NA-BORDA | DIVIDA | bin/sombra.sh:83 lê antes da trava de :573,586 e relê em :427. app/core/sombra_cobertura.py:34 mantém fallback temporal. | nao | nao |
| 2775 | PLACAR-RETIDO-DO-LASTRO | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:793,1195. Prova da fatia em RELATO.md:4068,4072 e pouso 13/12 em :4540. | — | sim | [nao verificado]
| 2778 | CODEX-ALIVIA-3-ESMERIL | ABSORVIDA | ESMERIL-V2, BACKLOG.md:1932, contém as ferramentas e propriedades pedidas, com triagem em dezembro. | — | sim |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | DIVIDA | app/chamados/services/disputa_emissao.py:453-457 descarta motivo de horário sem dia com logger. | sim | nao |
| 2782 | PWA-FILA-OFFLINE-400 | DIVIDA | app/static/pwa.js:166-173 remove batida HTTP 400. app/templates/ponto/bater_ponto_v2.html:366-381 encerra falha 5xx sem enfileirar. | sim | nao |
| 2783 | CXR-NA-FILA | FEITA | Tabela de cobertura entregue em RELATO-ARQUIVO.md:47721. | — | nao |
| 2786 | DIA-CONVOCADO-GERADA-T-EM-FERIADO | FEITA | BACKLOG.md:2786 contém o registro solicitado dos 19 dias. Dono [nao verificado]. | — | nao |
| 2787 | TRABALHA-EM-FERIADO-SEM-TELA | ABSORVIDA | FERIADO-POR-POSTO, BACKLOG.md:2117. app/colaboradores/services/feriado_do_posto.py:367-371 propaga a configuração pela porta. | — | nao |
| 2788 | O10-B-FILA | DIVIDA | app/ponto/portas/celula.py:710-727 ainda consulta a lavra antes da transação e trava. | sim | nao |
| 2794 | BO-0511-G2-TRIAGEM | FEITA | Tabela dos 46 entregue em RELATO-ARQUIVO.md:47703. | — | nao |
| 2798 | G1-PORTA | FEITA | RELATO-ARQUIVO.md:47692-47694 registra cinco casos, 12 retentoras com porta e zero bug provado. | — | nao |
| 2799 | H12H06-B-FILA-OPUS | DIVIDA | Predicado repetido em app/ponto/services/efeito_ausencia.py:48,55, credito_parcial.py:30 e fechamento.py:931. | sim | nao |
| 2801 | C20-O168 | FEITA | app/ponto/supra_juiz.py:777 e app/ponto/services/cartorio.py:1341 usam a guarda. Fecho de 11/12 em BACKLOG.md:1618. | — | sim |
| 2807 | CODEX-FUNIL-28 | FEITA | Entrega documentada em RELATO-ARQUIVO.md:55325. | — | nao |
| 2809 | G3G4-DONO-MEDIDO | FEITA | BACKLOG.md:2809 registra tabela dos 19, amostra 9/9 e destino do residual ESTRUTURA. | — | nao |
| 2810 | CODEX-RED-POR-EXEMPLO | FEITA | Entregas do piloto registradas em RELATO-ARQUIVO.md:55451-55453. | — | nao |
| 2811 | F-346-FILA-OPUS | DIVIDA | app/ferias/services.py:743-748 mantém remarcação sem registro de log próprio e conserva confirmação. | nao | nao |
| 2812 | CODEX-PRE-CODIGO-DUPLO | FEITA | Comparações PC entregues em RELATO-ARQUIVO.md:55338-55344,55353-55354. | — | nao |
| 2815 | TOAST-B-SELO-FINO | DIVIDA | app/templates/core/_dialogo.html:69-72 aceita JSON curto cru. app/core/tests/test_toast_le_o_motivo.py:25-34 carece dos casos 200 caracteres, HTTP 401 e 502. | nao | nao |
| 2817 | SELOS-HOST-VERMELHOS-NO-MAIN | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:793,1195. Comboio de dezembro registrado em RELATO.md:4540. | — | sim |
| 2818 | E4-8-FORA-VINCULO | DIVIDA | app/relatorios/furos.py:140-148 consulta a janela sem excluir célula irregular fora do vínculo. Quantidade na frota [nao verificado]. | nao | nao |
| 2819 | E4-8-COMP-ANTIGA | SEM PROVA | app/ponto/status_dia.py:294,316 prevê `sem_certidao` sem lavra. Medir cobertura das competências 06–09. Sonda de leitura basta. [nao verificado] | — | nao |
| 2820 | E4-8-FORMA | DIVIDA | Homônimos em app/relatorios/furos.py:39-42 e app/ponto/services/lastro.py:120. Estados inline em app/inteligencia/calculadores.py:65-72. | nao | nao |
| 2821 | E4-8-ROTULO-OK | DIVIDA | app/ponto/status_dia.py:31 descreve batidas registradas. app/relatorios/furos.py:127-128 usa ausência de cobrança. | nao | nao |
| 2825 | OTIMIZA-2-WRAPPER-CODEX | MORTA | Comboio original OTIMIZA-DUPLA encerrado na conciliação de 11/12, BACKLOG.md:2824. Novo contrato do wrapper em :2045. | — | sim |
| 2826 | O261-E-F3-DORMENTE | ABSORVIDA | BACKFILL-UNICO recebe expressamente os dormentes, BACKLOG.md:1101. Becos com linhas próprias em :2802-2803. Revisão do BACKFILL em 11/12. | — | sim |
| 2828 | CONGELA-O-20 | MORTA | Premissa do MAPA-20-DERIVADO substituída pela GRADE-MESTRA, BACKLOG.md:2650,2712. Corte histórico em CORTES.md:546. | — | nao |
| 2830 | FAIXA-NO-CADASTRO | DIVIDA | app/ponto/precedencia.py:52-79 ainda mantém mapa fixo. app/ponto/models.py:567-615 mantém cadastro sem faixa. | sim | nao |
| 2832 | LASTRO-FILA-PREVERIF-C11 | DIVIDA | app/escala/services/semana_do_posto.py:177-179 trata exceção como trabalho. app/ponto/management/commands/reconciliar_grade.py:120 registra GRADE_FAIL. | sim | nao |
| 2835 | O261-PAI-TERMINAL | MORTA | Desenho de religar pai vivo vedado em app/chamados/models.py:432. Residual com obra própria em BACKLOG.md:1033. | — | nao |
| 2836 | V3-E1 | SEM PROVA | Arnês da raia interrompida fora da cópia, BACKLOG.md:2836. RELATO-ARQUIVO.md:48356 registra validação sem casos. Conferir ref, lei e execução dos testes. Sonda de banco não basta. [nao verificado] | — | nao | [nao verificado]
| 2837 | O10-C | DIVIDA | app/ponto/portas/celula.py:813-842 contém porta de troca, sem chamador UI direto identificado. RELATO-ARQUIVO.md:47629 registra censo. | sim | nao |
| 2838 | OTIMIZA-1 | ABSORVIDA | SUITE-POR-IMPACTO incorporou expressamente a métrica, BACKLOG.md:1193. bin/gerar_estado.py:304-305,379 contém leitor. Falta de recibos operacionais documentada em RELATO.md:6768-6769. | — | sim |
| 2840 | RELOGIO-NA-BORDA | DIVIDA | app/escala/signals.py:67,119 e app/colaboradores/services/pos_vinculo.py:62 relêem o dia no caminho de regeneração. | sim | nao |
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | DIVIDA | app/escala/management/commands/corrigir_vinculo_vigencia.py:86 chama sem hoje. app/colaboradores/services/vinculo.py:768,780 relê o relógio. | sim | nao |
| 2842 | VIGIA-PAREADOR-DIA-CIVIL | DIVIDA | app/ponto/services/vigia_pareador_celula.py:111 procura pelo dia civil. app/escala/utils.py:2115-2123 atribui pelo turno. | nao | nao |
| 2844 | TIPO-ATA-12-CHAVES-B | DIVIDA | app/ponto/services/cartorio.py:744-756,780 ainda grava horas de fatos sem instante com fuso. | sim | nao |
| 2845 | TIPO-DNA-9-CHAVES | DIVIDA | app/ponto/management/commands/gerar_celulas.py:68-69 grava instante sem fuso. services/lastro.py:170-173 lê DNA cru. | sim | nao |
| 2849 | E3-PENDENTE-NAO-BOOL | ABSORVIDA | TIPO-ATA-12-CHAVES-A, BACKLOG.md:2843,2849. Divergência ainda visível em app/ponto/services/lastro.py:162 e app/chamados/models.py:4267. | — | nao |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Leitura tolerante em app/ponto/services/lastro.py:135-138. Censo de estados ausente do tripwire em app/ponto/management/commands/tripwire_celulas.py:361-399. Medir o portão de zero legado. Sonda de leitura basta para a condição. [nao verificado] | — | nao |
| 2854 | TIPO-V5-NAO-BLOQUEANTES | DIVIDA | app/ponto/management/commands/tripwire_celulas.py:85,249 lê relógio internamente. Divergência do vigia em app/ponto/services/vigia_pareador_celula.py:111. | nao | nao |
| 2857 | ESPINHA-NA-FRENTE | MORTA | Ordem pontual de vagas substituída por ordens posteriores, BACKLOG.md:1986,2010,2054. | — | nao |
| 2858 | PRODUCAO-MAXIMA | MORTA | Regime de vagas de 15/11 substituído, BACKLOG.md:2874,2010. | — | nao |
| 2859 | ESPELHO-VERDADE-FECHO-V0 | ABSORVIDA | EV-NA-BRECHA-1611 e R1-SEM-DONO-2611, BACKLOG.md:834,846. Medidas posteriores em RELATO.md:6774,5380. | — | sim |
| 2860 | ESPELHO-VERDADE-FECHO-V1 | FEITA | Quatro cortes registrados em PROMPTS.md:2411,2412,2415,2416 e RELATO-ARQUIVO.md:45464,45473,45475,45476. | — | nao |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | SEM PROVA | Caso encaminhado à V2 em 06/12, RELATO.md:1053. Medir zero ESTRUTURA nas classes E1 e E3. Sonda de leitura basta. [nao verificado] | — | sim |
| 2863 | PRIORIDADE-ESPELHO-VERDADE-E-TRES-CORTES | FEITA | RELATO-ARQUIVO.md:45486-45495 registra entregas. Commit ac92221af. | — | nao |
| 2864 | LATERAIS-SEGUNDA-LEVA-1611 | FEITA | Leituras e registros em RELATO-ARQUIVO.md:45480-45485. Commit ac92221af. | — | nao |
| 2865 | RESPOSTAS-MAPA-V0-1611 | FEITA | Commit d45c06bd7 e cortes registrados em PROMPTS.md:2411,2412,2415,2416. | — | nao |
| 2866 | ESPELHO-VERDADE-FECHO-V3 | ABSORVIDA | O48, O252, O254 e O257, BACKLOG.md:1506,1680,1682,1683. | — | nao |
| 2867 | ESPELHO-VERDADE-FECHO-V4 | ABSORVIDA | L-120, LEIS.md:143, e PORTAO-FATURAMENTO-RESTO, BACKLOG.md:1735, com triagem de 11/12. | — | sim |
| 2869 | RESPOSTAS-BO-1611-C1 | FEITA | Quadro e pedidos concluídos, RELATO-ARQUIVO.md:45601. | — | nao |
| 2870 | MIUDOS-NA-FILA-DE-LOTES | ABSORVIDA | MIUDOS-REABRE-O-ITEM-3 substitui o item de construção, BACKLOG.md:2871. | — | nao |
| 2871 | MIUDOS-REABRE-O-ITEM-3 | FEITA | Quadro revisto, elegíveis zero, RELATO-ARQUIVO.md:45503. | — | nao |
| 2873 | ESPURIAS-VAGA-2 | FEITA | Commit 335650292. RELATO.md:10838 confirma C8, O62 e DSTL1 no ar. | — | nao |
| 2874 | LATERAIS-EM-PARALELO | MORTA | Ordem substituída, BACKLOG.md:2010. PAR encerrou em 17/12, :2165. Pista 2 em :2678. | — | sim |
| 2878 | HE-MAPA-DE-VIGENTES-NA-JANELA | FEITA | app/ponto/services/he_pendente_lavrado.py:205-235 recarrega vigentes e reconfere antes da publicação. app/ponto/management/commands/recusar_ponta_pequena.py:99-112 usa a porta por dia em dry-run. | — | nao |
| 2879 | LAUDO-[nome]-1811-1340 | FEITA | Quatro laudos e ressalvas registrados em RELATO-ARQUIVO.md:48543-48549. | — | nao |
| 2884 | SELO-CORTE-CITADO-EXISTE | DIVIDA | bin/tests/test_leis_indice.sh:39-58 compara CORTES com LEIS. bin/tests/test_cortes_registrados.sh:15-35 confere registro, sem cruzar citações dos testes Python. | nao | nao |
| 2885 | POUSOS-COMBOIO-1811-1332 | FEITA | Pousos 8ae23ad62, b9ba42282 e 94bb5c8f4. ESCALA no comboio posterior 335650292. BACKLOG.md:2885,2873. | — | nao |
| 2886 | RAIA-ESPURIAS-1811-1410 | MORTA | Ordem substituída expressamente por SANDUICHE-DO-20, BACKLOG.md:2886. Medida DST-L2 entregue no commit e5f2b2c4b. | — | nao |
| 2887 | SONDA-ESPURIAS-TXT11 | FEITA | Teto do TXT medido por empresa, com reversão conferida, RELATO-ARQUIVO.md:56254-56256. | — | nao |
| 2888 | F6F7-LEI3-PELA-LEITURA | FEITA | app/chamados/services/tarefa_do_dia.py:150-179,450-451 usa leitura do ato. Teste em app/chamados/tests/test_e4c_f6f7_c14_lei3_pela_leitura.py:40-81. Pouso registrado em BACKLOG.md:2497. | — | nao |
| 2902 | PISTA3-CHROMIUM-SAI | SEM PROVA | c15 aprovada em 04/12, RELATO.md:7345,7352, e obra ainda viva em :6181. Falta comprovar smoke estável na pista3 ou exclusão formal da inteira de pouso. Sonda de banco não basta. [nao verificado] | — | sim | [nao verificado]
| 2909 | JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA | SEM PROVA | Sonda28 constatou concordância grade/ata nos 28 dias, RELATO-ARQUIVO.md:44823. Falta definir o destino dos casos após :44758. Sonda de leitura ajuda, mas depende de decisão do desenho. [nao verificado] | — | nao |
| 2912 | PRONTO-CHEGA-A-FROTA | FEITA | Condição de pronto registrada em BACKLOG.md:2912 e PROMPTS.md:2578. | — | nao |
| 2913 | SONDA-CHEGA-A-FROTA | SEM PROVA | Parte (a) medida, parte (b) inválida pela foto anterior à cura, RELATO-ARQUIVO.md:44802-44803. Falta rodar a v3 em base posterior. Sonda de leitura basta. [nao verificado] | — | nao |
| 2914 | DECLARADO-X-GRAVADO | FEITA | 14 pares de 13 colaboradores medidos, todos fora da guarda de 60 min, RELATO-ARQUIVO.md:44769. | — | nao |
| 2915 | BATIDA-DEDUP | FEITA | Medida dos pares opostos nas três faixas concluída em RELATO-ARQUIVO.md:44752. | — | nao |
| 2916 | AUDITORIA-ESPURIAS-FECHA | SEM PROVA | Entregas parciais em RELATO-ARQUIVO.md:44743-44747,44752,44769. Item 6 depende da recuperação do predicado dos 73 turnos e base posterior à cura. Sonda isolada não basta. [nao verificado] | — | nao |
| 2917 | ORDEM-VIVA-1811-MANHA | MORTA | Ordem pontual de 18/11 substituída pelas raias posteriores, BACKLOG.md:2886,2010. | — | nao |
| 2918 | RESPOSTAS-DE-LEI-1811-1010 | SEM PROVA | Cortes procedentes e devoluções em CORTES.md:638,642 e RELATO-ARQUIVO.md:44956-44961. Falta conferir encerramento de todos os itens do aval. Sonda de leitura sozinha não basta. [nao verificado] | — | nao |
| 2920 | C6-PROJECAO-X-QVIVAS-ATO | FEITA | app/chamados/juizes.py:1633-1641 usa leitura composta. app/chamados/models.py:4275-4276,5149-5161 usa a validação do ato nos dois leitores. | — | nao |
| 2925 | CURA-DE-FASE-REVERSAO-POR-MINUTO | DIVIDA | app/ponto/management/commands/censo_fase_12x36.py:398-399 abre em `w` arquivo com precisão de minuto antes do NO_OP. | nao | nao |
| 2926 | DISJUNTOR-CENSO-SO-BRIEF-VIVO | DIVIDA | bin/disjuntor.py:3196-3219 seleciona decisões do vivo, porém lê todos os briefs e nega por erro de leitura de um antigo. :3253 coleta toda a pasta. Complemento posterior em BACKLOG.md:2934. | nao | sim |
| 2964 | CRON-FILA-DO-LAUDO-C26 | DIVIDA | bin/sombra.sh:529-542 pode retornar zero após falha no carimbo. bin/trava.sh:25-37 mantém janela fixa. Margem em app/config/crons.py:801-803. Marco do cron em BACKLOG.md:879, 12/12. | nao | sim |

## Contagem

| Balde | Obras |
|---|---:|
| FEITA | 28 |
| ABSORVIDA | 12 |
| DIVIDA | 39 |
| MORTA | 8 |
| SEM PROVA | 10 |
| **Total** | **97** |

## Dívidas — dinheiro SIM (12)

- **2744 REVERTER-IDA-TRILHA-FRACA** — completar a reversibilidade por ato e eliminar recálculo duplicado. BACKLOG.md:2744.
- **2780 PLANTIO-SILENCIO-SEM-DIA** — dar destino mensurável ao motivo que pode gerar plantio de horário. BACKLOG.md:2780.
- **2782 PWA-FILA-OFFLINE-400** — preservar o desfecho da batida recusada e tratar falhas 5xx. BACKLOG.md:2782.
- **2788 O10-B-FILA** — fechar a corrida da guarda da lavra na porta de edição. BACKLOG.md:2788.
- **2799 H12H06-B-FILA-OPUS** — unificar o predicado de ausência parcial paga. BACKLOG.md:2799.
- **2830 FAIXA-NO-CADASTRO** — levar a precedência ao cadastro de tipos de ausência. BACKLOG.md:2830.
- **2832 LASTRO-FILA-PREVERIF-C11** — eliminar fallbacks silenciosos que podem alterar a leitura da jornada. BACKLOG.md:2832.
- **2837 O10-C** — permitir troca histórica pela porta existente, acessível ao administrador. BACKLOG.md:2837.
- **2840 RELOGIO-NA-BORDA** — injetar uma única referência temporal nos caminhos de cadastro. BACKLOG.md:2840.
- **2841 RELOGIO-NA-BORDA-OPUS-C5E** — propagar o dia pelas portas e correções de vigência. BACKLOG.md:2841.
- **2844 TIPO-ATA-12-CHAVES-B** — gravar instantes com fuso nos fatos horários da ata. BACKLOG.md:2844.
- **2845 TIPO-DNA-9-CHAVES** — tipar o DNA e preservar o instante completo das lâmpadas. BACKLOG.md:2845.

## Dívidas — dinheiro NAO (27)

- **2737 E4A1-C6-X-PASSADO-SEM-TURNO** — desfazer o carimbo sem lastro também no passado sem turno. BACKLOG.md:2737.
- **2738 E4A2-RELOGIO-FIO-VIVO** — injetar a referência temporal nos leitores do fio. BACKLOG.md:2738.
- **2745 REVERTER-ANTES-LOG-ANTES-DO-JSON** — garantir a existência da reversão antes da referência de auditoria. BACKLOG.md:2745.
- **2746 O169-NAO-MEDIDO-ESCAPA** — contar os casos não mensuráveis. BACKLOG.md:2746.
- **2747 O169-RC2-ENGOLIDO** — propagar o alarme ao placar. BACKLOG.md:2747.
- **2748 O169-TESTE-ORM-RC2** — provar o rc 2 mediante ORM real. BACKLOG.md:2748. [nao verificado]
- **2749 O169-DONO-VOCABULARIO** — adequar o dono à L-099. BACKLOG.md:2749.
- **2752 O169-V5-SEM-TESTE-CONCORRENTE** — testar dois aplicadores concorrentes. BACKLOG.md:2752. [nao verificado]
- **2754 PLACAR-A5-RC2-SEM-ALARME** — incluir o rc 2 no alarme agregado. BACKLOG.md:2754.
- **2755 PLACAR-FABRICA-UNIDADE** — corrigir a unidade anunciada pelo placar. BACKLOG.md:2755.
- **2757 E4A2-LIMBO-EXPORTADO-COMO-ALVO** — alinhar o contador ao destino efetivo da Pauta DP. BACKLOG.md:2757.
- **2758 E4A2-SELO-6G-SUBSTRING** — conferir o contador inteiro no s

[truncado em 20000 de 21913 caracteres]

## 18/12 17:37 · sessao a55c4d94f2da · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar o contrato do wizard e a sequência dos registros | onde: app/escala/services/cadastro_tipo.py:110

**A — Conferência**

1. REMEDE encerrada e ACORDA pousada em `4f68724a8`. x_2 corrige a premissa antiga. O orquestrador corresponde especificamente à fatia **3b** da ESMERIL. O cron está declarado no código, sua execução atual é [nao verificado]. `app/docs/RELATO.md:817`, `:1332`, `app/docs/BACKLOG.md:2965`, `app/config/crons.py:346`.
2. Os 36/242 tipos e 41 colaboradores conferem com o registro. PAR encerrada e dona escolhida existente. `app/docs/BACKLOG.md:834`, `:2165`, `:2950`.
3. CUSTO deve permanecer aberta. O efeito de 13:13 pertence à ACORDA-NA-PORTA-USO. `app/docs/RELATO.md:8926`, `:8976`, `:8986`.
4. A guarda da PREVISTO independe do cálculo do intervalo. A O317 compartilha escritores, justificando construção em série. `app/ponto/services/fechamento.py:1106`, `:1932`, `app/ponto/portas/celula.py:118`, `:617`, `app/docs/PISTA.md:48`.
5. LIMPEZA mantém inventário e ato sujeitos às guardas existentes. `app/docs/BACKLOG.md:2967`.

**B — Divergências restantes**

- O contrato do wizard precisa tratar o cadastro resultante. `descreve_turno_partido` recupera a pausa antiga quando recebe campos vazios, mas `salvar_tipo` apaga esses campos. O RED de edição precisa cobrir essa situação e a base efetiva herdada. `app/escala/services/cadastro_tipo.py:110`, `:173`, `:231`.
- x_2 reconhece uma proibição de escrever no BACKLOG, mas prevê alterar RAIAS e ESMERIL. Aguardar a liberação também para esses registros. O aval AUDITA íntegro está [nao verificado].

**C — Leis**

MENOS-E-MAIS, L-001, L-002 e o corte de 27/09 comportam a confirmação no wizard, preservadas as validações existentes e a escolha real do motor. `CLAUDE.md:175`, `app/docs/LEIS.md:59`, `:60`, `:126`, `app/escala/tests/test_jm_derivado.py:77`, `app/chamados/services/limbo_folgas.py:92`.

**D — PRONTO verificável**

Conferir RAIAS pelo leitor existente, destino e inventário no RELATO, reapontamento da c12 e, posteriormente, os REDs do wizard, incluindo a edição acima. `bin/rc_sem_colher.py:679`, `app/docs/BACKLOG.md:1533`, `app/escala/tests/test_wizard_views.py:29`.

**Medidas de produção:** 36/242, 41 colaboradores, 0/885 ocorrências, 697/653/602 pares com zero alteração, 886/490 cópias e estado dos construtores [nao verificado]. Os números fornecidos sustentam as decisões condicionais, sem liberar exclusões nem comprovar o primeiro efeito do CUSTO.

perguntas de lei: 0

## 18/12 17:35 · sessao 18087bad7555 · - · - · origem=Ronald (tmux)

Faixa 2778–2838, 31 obras. Recomendo 9 FEITAS, 6 ABSORVIDAS, 11 DIVIDAS (7 dinheiro), 3 MORTAS, 2 SEM PROVA.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2778 | CODEX-ALIVIA-3-ESMERIL | ABSORVIDA | ESMERIL-V2, BACKLOG.md:1932, plano revisto em 04/12 | — | sim |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | DIVIDA | chamados/services/disputa_emissao.py:452-457, api/views.py:742-747, api/views_core.py:730-735 descartam motivo sem dia, sem contador | sim | não |
| 2782 | PWA-FILA-OFFLINE-400 | DIVIDA | static/pwa.js:166-173 apaga rejeitada e bater_ponto_v2.html:366-381 devolve 5xx sem enfileirar | sim | não |
| 2783 | CXR-NA-FILA | FEITA | RELATO-ARQUIVO.md:47721, tabela devolvida | — | não |
| 2786 | DIA-CONVOCADO-GERADA-T-EM-FERIADO | FEITA | BACKLOG.md:2786 registra medida dos 19 dias, tarefa de registro | — | não |
| 2787 | TRABALHA-EM-FERIADO-SEM-TELA | ABSORVIDA | FERIADO-POR-POSTO, BACKLOG.md:2117, colaboradores/services/feriado_do_posto.py:367-371 | — | não |
| 2788 | O10-B-FILA | DIVIDA | ponto/portas/celula.py:710-727, guarda da lavra antes da transação e trava | sim | não |
| 2794 | BO-0511-G2-TRIAGEM | FEITA | RELATO-ARQUIVO.md:47703, tabela dos 46 | — | não |
| 2798 | G1-PORTA | FEITA | RELATO-ARQUIVO.md:47692-47694, cinco casos e portas medidas | — | não |
| 2799 | H12H06-B-FILA-OPUS | DIVIDA | ponto/services/efeito_ausencia.py:48,55, credito_parcial.py:30 e fechamento.py:931 replicam predicado; curador já delega a ausência.py:1929-1943 | sim | não |
| 2801 | C20-O168 | FEITA | ponto/supra_juiz.py:777, ponto/services/cartorio.py:1341, BACKLOG.md:1618 registra fecho em 11/12 | — | sim |
| 2807 | CODEX-FUNIL-28 | FEITA | RELATO-ARQUIVO.md:55325, entrega do funil | — | não |
| 2809 | G3G4-DONO-MEDIDO | FEITA | BACKLOG.md:2809, tabela dos 19 | — | não |
| 2810 | CODEX-RED-POR-EXEMPLO | FEITA | RELATO-ARQUIVO.md:55451-55453, cinco respostas devolvidas | — | não |
| 2811 | F-346-FILA-OPUS | DIVIDA | ferias/views.py:744-754 sem trilha de remarcação; ferias/services.py:743-748 preserva confirmação anterior; corrida e ValidationError tratados | não | não |
| 2812 | CODEX-PRE-CODIGO-DUPLO | FEITA | RELATO-ARQUIVO.md:55338-55344,55353-55354, três comparações | — | não |
| 2815 | TOAST-B-SELO-FINO | ABSORVIDA | fila expressa de ESMERIL-V2, BACKLOG.md:1932,2815; residual em templates/core/_dialogo.html:69-72 e core/tests/test_toast_le_o_motivo.py:25-34 | — | não |
| 2817 | SELOS-HOST-VERMELHOS-NO-MAIN | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD, BACKLOG.md:793, explicitamente os dois selos, e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:1195, comboio 13/12 | — | sim |
| 2818 | E4-8-FORA-VINCULO | DIVIDA | relatorios/furos.py:140-148 cobre todos os dias irregulares, sem filtro de vida do vínculo; alcance [nao verificado] | não | não |
| 2819 | E4-8-COMP-ANTIGA | SEM PROVA | ponto/status_dia.py:294,316 fornece sem_certidao quando falta lavra. Sonda de leitura das competências 06–09 basta | — | não |
| 2820 | E4-8-FORMA | DIVIDA | relatorios/furos.py:39-42 e ponto/services/lastro.py:120 têm homônimos; inteligencia/calculadores.py:65-72 conta categorias inline | não | não |
| 2821 | E4-8-ROTULO-OK | DIVIDA | ponto/status_dia.py:31 ainda imprime todas as batidas previstas registradas; relatorios/furos.py:8 usa ok como nada a cobrar | não | não |
| 2825 | OTIMIZA-2-WRAPPER-CODEX | MORTA | comboio original OTIMIZA-DUPLA encerrado em BACKLOG.md:2824, wrapper sob contrato posterior em BACKLOG.md:2045 | — | sim |
| 2826 | O261-E-F3-DORMENTE | ABSORVIDA | BACKFILL-UNICO, BACKLOG.md:1101, F3-BECO-1-VOLTA-3 em :2802 e residual F3-BECO-2 em :2803 | — | sim |
| 2828 | CONGELA-O-20 | MORTA | selo pedido para MAPA-20-DERIVADO, substituído por GRADE-MESTRA, BACKLOG.md:2712,2650 | — | não |
| 2830 | FAIXA-NO-CADASTRO | DIVIDA | ponto/precedencia.py:52-79 mapa fixo; ponto/models.py:567-615 cadastro sem faixa | sim | não |
| 2832 | LASTRO-FILA-PREVERIF-C11 | DIVIDA | escala/services/semana_do_posto.py:177-179 engole exceção retornando trabalho; ponto/management/commands/reconciliar_grade.py:117-121 pula grade falha | sim | não |
| 2835 | O261-PAI-TERMINAL | MORTA | desenho explicitamente vedado chamados/models.py:432; residual BACKLOG.md:1033 | — | não |
| 2836 | V3-E1 | SEM PROVA | RELATO-ARQUIVO.md:48356 registra arnês em raia externa e zero casos validados. Conferir ref, leis e testes; sonda de leitura do banco insuficiente | — | não | [nao verificado]
| 2837 | O10-C | DIVIDA | ponto/portas/celula.py:813-842 porta sem chamada da UI, RELATO-ARQUIVO.md:47629 comprova lacuna e BACKLOG.md:2789 confirma permuta posterior ainda sem chamador | sim | não |
| 2838 | OTIMIZA-1 | ABSORVIDA | SUITE-POR-IMPACTO, BACKLOG.md:1193, assume a mesma métrica, reaberta 04/12 pelo recibo ausente; bin/gerar_estado.py:304-305,379 publica leitor, bin/suite_impacto_estado.py:28-34 depende de recibos cujo produtor não aparece na cópia | — | sim |

**Dívida dinheiro sim**

- 2780: falta contabilizar e dar destino à pergunta de hora descartada sem dia de turno.
- 2782: falta destino persistente para o 400 e retenção da batida online rejeitada por 5xx.
- 2788: falta conferir a lavra sob a trava da escrita.
- 2799: falta centralizar o predicado de crédito parcial pago.
- 2830: falta cadastrar faixa de precedência e fazer leitor consumir cadastro.
- 2832: falta tratamento explícito da falha de leitura de grade, sem fabricar trabalho nem abandonar a análise.
- 2837: falta alcançar a porta de troca pela UI e tratar o lote histórico.

**Dívida dinheiro não**

- 2811: falta trilha da remarcação e revisão da confirmação preservada.
- 2818: falta filtrar a cobrança de auditoria pela vida do vínculo.
- 2820: falta eliminar a duplicidade nominal e a classificação inline.
- 2821: falta ajustar o rótulo do estado ok e tratar a relavra.

## 18/12 17:34 · sessao e9c434c16c64 · - · - · origem=Ronald (tmux)

33 obras julgadas e tabela enviada ao agente principal.

- FEITA: 7
- ABSORVIDA: 8
- DÍVIDA: 15, das quais 7 tocam dinheiro
- MORTA: 2
- SEM PROVA: 1

Total: 33 obras, nas linhas 2180–2225 do `app/docs/BACKLOG.md`, conforme o recorte do anexo.

## 18/12 17:34 · sessao 5f860b37fd86 · - · - · origem=Ronald (tmux)

22 obras classificadas.

- FEITA: 4
- ABSORVIDA: 5
- DIVIDA: 9, sendo 2 com dinheiro
- MORTA: 2
- SEM PROVA: 2

Tabela e referências entregues ao agente principal. A execução permaneceu em leitura.

## 18/12 17:33 · sessao 98dacee0e8f3 · - · - · origem=Ronald (tmux)

Entreguei ao agente principal as 24 classificações, com as respectivas evidências.

- FEITA: 5
- ABSORVIDA: 7
- DIVIDA: 9, sendo 6 de dinheiro
- MORTA: 2
- SEM PROVA: 1

Total: 24 obras. Nenhum arquivo foi alterado.

## 18/12 17:33 · sessao 39d2ccf60b0b · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2840 | RELOGIO-NA-BORDA | DIVIDA | `app/escala/signals.py:67,119` e `app/colaboradores/services/pos_vinculo.py:62` ainda leem o dia durante regeneração e rejulgamento. | sim | nao |
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | DIVIDA | `app/escala/management/commands/corrigir_vinculo_vigencia.py:86` chama sem hoje; `app/colaboradores/services/vinculo.py:768,780` relê o relógio. | sim | nao |
| 2842 | VIGIA-PAREADOR-DIA-CIVIL | DIVIDA | `app/ponto/services/vigia_pareador_celula.py:111` procura pela data civil; `app/escala/utils.py:2115,2123` usa data do turno e cruzamento declarado pelo juiz. | nao | nao |
| 2844 | TIPO-ATA-12-CHAVES-B | DIVIDA | `app/ponto/services/cartorio.py:744,755,780` grava luz e horas órfãs sem instante com fuso. | sim | nao |
| 2845 | TIPO-DNA-9-CHAVES | DIVIDA | `app/ponto/management/commands/gerar_celulas.py:69` grava instante naive; `app/ponto/services/lastro.py:170` lê DNA cru. | sim | nao |
| 2849 | E3-PENDENTE-NAO-BOOL | ABSORVIDA | TIPO-ATA-12-CHAVES-A, BACKLOG.md:2843, conforme encaminhamento de BACKLOG.md:2849. Divergência persiste em `app/ponto/services/lastro.py:162` e `app/chamados/models.py:4267`. | — | nao |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Portão de zero legado na frota não verificado. Leitura tolerante em `app/ponto/services/lastro.py:135–138`; censo canônico ausente do `app/ponto/management/commands/tripwire_celulas.py:361–399`. Sonda de leitura dos estados da ata bastaria para verificar o portão. | — | nao |
| 2854 | TIPO-V5-NAO-BLOQUEANTES | DIVIDA | `app/ponto/management/commands/tripwire_celulas.py:85,249` lê relógio nos helpers; divergência do vigia permanece em `app/ponto/services/vigia_pareador_celula.py:111`. | nao | nao |
| 2857 | ESPINHA-NA-FRENTE | MORTA | Ordem pontual de vagas substituída por ordens posteriores, BACKLOG.md:2054,1986,2010. | — | nao |
| 2858 | PRODUCAO-MAXIMA | MORTA | Regime de vagas de 15/11 substituído por teto de três construtores e ordens posteriores, BACKLOG.md:2874,2010. | — | nao |
| 2859 | ESPELHO-VERDADE-FECHO-V0 | ABSORVIDA | EV-NA-BRECHA-1611 e R1-SEM-DONO-2611, BACKLOG.md:834,846. RELATO.md:6774 documenta atribuição de 65 dias em 04/12 e :5380 medida integral de soma/desenho em 13/12. | — | sim |
| 2860 | ESPELHO-VERDADE-FECHO-V1 | FEITA | Quatro cortes registrados em PROMPTS.md:2411,2412,2415,2416; RELATO-ARQUIVO.md:45464,45473,45475,45476. | — | nao |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | SEM PROVA | Falta medir zero ESTRUTURA em E1 e E3; RELATO.md:1053 encaminha caso nominal à V2 em 06/12. Sonda de leitura por classe e dono bastaria. | — | sim |
| 2863 | PRIORIDADE-ESPELHO-VERDADE-E-TRES-CORTES | FEITA | RELATO-ARQUIVO.md:45486–45495; commit ac92221af. | — | nao |
| 2864 | LATERAIS-SEGUNDA-LEVA-1611 | FEITA | RELATO-ARQUIVO.md:45480–45485; commit ac92221af. | — | nao |
| 2865 | RESPOSTAS-MAPA-V0-1611 | FEITA | Commit d45c06bd7; cortes E3, E5, E1 e R4 em PROMPTS.md:2411,2412,2415,2416. | — | nao |
| 2866 | ESPELHO-VERDADE-FECHO-V3 | ABSORVIDA | O48, O252, O254 e O257, BACKLOG.md:1506,1680,1682,1683. | — | nao |
| 2867 | ESPELHO-VERDADE-FECHO-V4 | ABSORVIDA | L-120, LEIS.md:143; PORTAO-FATURAMENTO-RESTO, BACKLOG.md:1735, triagem de 11/12. | — | sim |
| 2869 | RESPOSTAS-BO-1611-C1 | FEITA | Quadro e pedidos concluídos, RELATO-ARQUIVO.md:45601. | — | nao |
| 2870 | MIUDOS-NA-FILA-DE-LOTES | ABSORVIDA | MIUDOS-REABRE-O-ITEM-3, BACKLOG.md:2871, substitui o item de construção. | — | nao |
| 2871 | MIUDOS-REABRE-O-ITEM-3 | FEITA | Quadro revisto e elegíveis zero, RELATO-ARQUIVO.md:45503. | — | nao |
| 2873 | ESPURIAS-VAGA-2 | FEITA | Commit 335650292, RELATO.md:10838 confirma C8, O62 e DSTL1 no ar. | — | nao |
| 2874 | LATERAIS-EM-PARALELO | MORTA | Ordem substituída, BACKLOG.md:2010; PAR encerrada em 17/12, BACKLOG.md:2165; pista 2 executada, BACKLOG.md:2678. | — | sim |

**Contagem** — 7 feitas, 5 absorvidas, 6 dívidas (4 dinheiro), 3 mortas, 2 sem prova. Total 23.

**Dívidas dinheiro sim**

- 2840 — Injetar dia único nos caminhos internos de cadastro e regeneração (`signals.py:67,119`, `pos_vinculo.py:62`).
- 2841 — Propagar hoje pela correção de vigência e seus efeitos (`corrigir_vinculo_vigencia.py:86`, `vinculo.py:768,780`).
- 2844 — Gravar fatos horários da ata com instante e fuso (`cartorio.py:744,755,780`).
- 2845 — Tipar DNA e gravar instante de lâmpada com fuso (`gerar_celulas.py:69`, `lastro.py:170`).

**Dívidas dinheiro nao**

- 2842 — Fazer o vigia ler a atribuição da data pelo juiz do turno (`vigia_pareador_celula.py:111`, `escala/utils.py:2115,2123`).
- 2854 — Retirar leituras internas do relógio do tripwire e alinhar o vigia à atribuição do turno (`tripwire_celulas.py:85,249`, `vigia_pareador_celula.py:111`).

## 18/12 17:33 · sessao c5932e73e616 · - · - · origem=Ronald (tmux)

Faixa 2735–2775 auditada, 23 obras.

- FEITA: 3
- ABSORVIDA: 2
- DÍVIDA: 17, sendo 1 de dinheiro
- MORTA: 0
- SEM PROVA: 1

Resultados e referências entregues ao agente principal. A dívida de dinheiro está em `app/ponto/management/commands/aplicar_col900.py:236-254`. A única obra com passo posterior a 30/11 comprovado nesta faixa é PLACAR-RETIDO-DO-LASTRO (`app/docs/RELATO.md:4072`, `4540`).

## 18/12 17:31 · sessao 6a12f2103616 · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: acertar o contrato da trava e seus REDs | onde: app/escala/tests/test_jm_derivado.py:77

### A. Conferência

- **REMEDE e ACORDA:** encerramento da primeira confirmado. A segunda teve a c4 reprovada, mas pousou em `4f68724a8`. x_2 corrige a premissa de x_1. `app/docs/RELATO.md:817,1032,1332`. Estado atual do cron e PROXIMOs [nao verificado].
- **EV:** os 36 de 242 tipos e 41 colaboradores conferem com o registro histórico, medição original [nao verificado]. PAR encerrada. `app/docs/RELATO.md:4767`, `app/docs/BACKLOG.md:2165`.
- **CUSTO:** aberto corretamente. `_filho_vivo` existe e impede o disparo. O efeito registrado às 13:13 pertence à ACORDA. `bin/disjuntor.py:589,692`, `app/docs/RELATO.md:8926,8976,8986`. Zero ocorrências em 885 agentes [nao verificado].
- **PREVISTO:** a guarda e o escritor necessários já existem, sustentando a independência técnica da INTERVALO. `app/ponto/services/fechamento.py:994,1106,1932,2019`. Para O317, existe cruzamento de arquivos. `app/ponto/portas/celula.py:118,617`. Os 697/653/602 pares, deltas zero e estado das cópias [nao verificado]. Nenhum desses números prova sozinho o encerramento da O317.
- **LIMPEZA:** 886 cópias, 490 antigas e execução do inventário seco [nao verificado]. O inventário anterior e suas guardas estão registrados. `app/docs/RELATO.md:4802,4808,5171`.

### B. Escopo literal

**Bloqueio no item 2.** O RED (a) exige impedir a gravação divergente sem confirmação. O RED (d) preserva um teste que chama diretamente `salvar_tipo`, com divergência e sem confirmação. É preciso explicitar como ambos coexistem na porta proposta. `app/escala/tests/test_jm_derivado.py:77-85`, `app/escala/services/cadastro_tipo.py:143,309`.

O destino escolhido existe, mas precisa receber o item na fila efetiva. `app/docs/BACKLOG.md:2950,9`. Os demais itens cabem no corte, inclusive inventário sem ato e transferência do saldo ao orquestrador. `app/docs/BACKLOG.md:2965,2967`.

### C. Leis vivas

- A confirmação permite conciliar MENOS-E-MAIS com a condição de cadastrar o noturno contínuo. Deve preservar as validações existentes. `CLAUDE.md:175-177`, `app/docs/PROMPTS.md:166`, `app/escala/services/cadastro_tipo.py:146-171`.
- O aviso precisa ser verdadeiro nos dois sentidos da divergência. L-091 está parcialmente implementada e o motor ainda escolhe pelo rótulo em outros ramos. `app/docs/LEIS.md:187`, `app/ponto/motor_calculo_v2.py:3961,3994`.
- A série por arquivos comuns e a exigência do primeiro efeito real continuam vigentes. `app/docs/PISTA.md:48-52`, `.claude/skills/raias-e-pouso/SKILL.md:68-72`.

### D. PRONTO

Verificável documentalmente pela linha RAIAS, destino no BACKLOG, lista elegível no RELATO e reapontamento da PREVISTO. Para a futura trava, exigir RED de criação e edição sem confirmação, confirmação com gravação e controle sem divergência. `app/docs/BACKLOG.md:9,1533,2950,2967`, `CLAUDE.md:23-24`. Execução desses testes e registros finais [nao verificado].

**perguntas de lei: 0** — o bloqueio é de contrato técnico, solucionável pela lei escrita. `CLAUDE.md:195-203`.

## 18/12 17:29 · sessao c204e3fe4010 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 99 obras julgadas | feita 24 | absorvida 20 | divida 36 (dinheiro 12) | morta 2 | sem prova 17 | proximo: priorizar as 12 dividas de dinheiro e sondar as 17 sem prova | onde: app/docs/BACKLOG.md:1905

Os commits são os registrados nos anexos ou nos documentos da cópia. A confirmação independente do histórico Git e dos resultados em produção permanece [nao verificado]. [nao verificado]

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 1905 | RAIA-DO-CONTRATO-20-NOITE | FEITA | Três pousos: 15e3031d5, 87b42b45e e 83c9e1c60. `detectar_vinculo_divergente.py:48`, `detectar_par_relampago.py:240`, `ponto/models.py:60`. | — | nao |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | `config/crons_duracao.json:21,127` declara 30 s, mas `bin/crons_duracao.py:114` conserva amostra antiga. Remedição específica [nao verificado]. Sonda das durações posteriores ao pouso basta. | — | nao |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SEM PROVA | `ponto/services/cartorio.py:2295-2315` encadeia marcos noturnos, ainda pelas lâmpadas da ata. Persistência dos casos [nao verificado]. Sonda comparando ata, turno e cobrança basta. | — | nao |
| 1915 | PAR-COMPLETO-ROTA-A | FEITA | `ponto/turnos.py:2163-2177` exige ambas as PKs no mesmo turno. Caso de dois turnos no mesmo dia em `test_revisar_par_relampago.py:688`. | — | nao |
| 1917 | ESMERIL-7-ACHADOS | DIVIDA | Permanecem os sete sítios sem chamador de produção: `vigia_ausencia.py:246`, `ausencia.py:1290`, `catalogo/ausencias.py:208`, `folha/export.py:201`, `porta_export.py:873`, `fechamento.py:1927`, `retrato_folha.py:1512`. | nao | nao |
| 1921 | SELFIE-RETRO-SEM-ULTIMA-BATIDA | FEITA | `marcar_foto_ausente_retro.py:98-103` grava `ultima_batida`; `api/foto_recebida.py:44` casa pela FK `batida_origem`. | — | nao |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SEM PROVA | `BACKLOG.md:1923` pede remedição. Estoque atual [nao verificado]. Sonda DiaPago contra minutos previstos da ata, comp. 10, com dono por caso, basta. | — | nao |
| 1930 | ATA-X-TURNO-PAUSA | DIVIDA | `escala/utils.py:599-605` ainda permite desalojar batida com papel atribuído pelo juiz do par. Caso literal atual [nao verificado]. | sim | nao |
| 1939 | DESCARTADAS-SEM-LEITOR | DIVIDA | `api/hora_do_aparelho.py:156` mantém contador sem leitor, identificado também em `bin/esmeril_batida_censo_de_hoje.txt:15`. | nao | nao |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | DIVIDA | `ponto/services/espelho.py:46,213`, `faltas_de_hoje.py:35` e `ponto/turnos.py:2552,2571` escolhem ativo diretamente. O último pode alterar o tipo gravado em `api/views.py:577,661`. | sim | nao |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | SEM PROVA | `bin/tests/test_import_tardio_contra_o_ar.sh:23` e `bin/import_tardio_contra_o_ar.py:45` dependem do deploy.stamp. Instabilidade atual [nao verificado]. Sonda de host comparando laço e execução isolada basta. | — | nao |
| 1951 | EMPRESA-ID-ISDIGIT | FEITA | `relatorios/views.py:1592` exige `isdecimal()` e `isascii()` antes de converter para inteiro. | — | nao |
| 1954 | FICHA-LE-O-CARIMBO | DIVIDA | `colaboradores/services/ficha.py:126-129` ainda chama o juiz sem fornecer a célula. | nao | nao |
| 1957 | DOIS-DESTINOS-NA-LINHA | DIVIDA | `escala/services/regua_na_lista.py:38` e `ponto/services/esmeril_espelho.py:243` consultam juízes distintos, apresentados em `cadastro_realidade.py:1083`. | nao | nao |
| 1958 | BUG-LASTRO-VAI-E-VOLTA | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA absorve o caso em `BACKLOG.md:1884`, commit bdfad18f. | — | nao |
| 1959 | BUG-LASTRO-CLASSE-2 | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA, absorção expressa em `BACKLOG.md:1884`. | — | nao |
| 1962 | GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA | DIVIDA | `bin/gerar_diagrama.py:15-16` usa saas_core fixo; `core/tests/test_selo_diagrama_do_codigo.py:47` manda executar o atalho. | nao | nao |
| 1964 | DEPLOY-AGENDADO-LISTAR-OCTAL | FEITA | `bin/deploy_agendado.sh:92` força base decimal. | — | nao |
| 1968 | CARIMBO-DA-CONVENCAO | FEITA | `fechamento.py:346`, `espelho.py:1392`, `templates/ponto/espelho.html:28` e `pdf_espelho.py:425` publicam fonte por fatia. | — | nao |
| 1969 | REGUA-VOLTA-VIGILANTES | FEITA | `core/services/aplicacao_convencao.py:76-96,126-132` exige motivo novo e grava trilha. Ato registrado em `PROMPTS.md:1457`. | — | nao |
| 1973 | V-FASE-FILA-DONO-DEPENDE-DA-JANELA | ABSORVIDA | V-FASE-DONO-AS-OF, `BACKLOG.md:1976`. | — | nao |
| 1975 | V-FASE-FILA-MIUDOS | DIVIDA | `chamados/services/proposta_no_fio.py:70` seleciona somente a primeira proposta; `cadastro_realidade.py:480-484` lê aplicabilidade da última lavra. | nao | nao |
| 1976 | V-FASE-DONO-AS-OF | FEITA | `e6_oraculo.py:174-179` consulta cobertura histórica; `fase_12x36.py:151-195` contempla relavra por mudança. | — | nao |
| 1979 | AUDIT-[nome]-0311 | FEITA | O pedido de registro, incluindo as duas lacunas, está cumprido em `BACKLOG.md:1979`. | — | nao |
| 1981 | F3-RECORTE-E-CAUDA | FEITA | Medida A publicada em `BACKLOG.md:1981`; leitor B consulta D4 em `relatorios/furos.py:62-68,122-138`. | — | nao |
| 1983 | NOITE-0411 | ABSORVIDA | Ordem substituída por MANHA-0511, `BACKLOG.md:1984`. | — | nao |
| 1986 | ORDEM-VIVA-2811-1200 | ABSORVIDA | ORDEM-VIVA-2811-1310, `BACKLOG.md:1987`. | — | nao |
| 1987 | ORDEM-VIVA-2811-1310 | ABSORVIDA | ORDEM-VIVA-2811-1320, `BACKLOG.md:1988`. | — | nao |
| 1988 | ORDEM-VIVA-2811-1320 | ABSORVIDA | ORDEM-VIVA-2811-1350, `BACKLOG.md:1989`. | — | nao |
| 1989 | ORDEM-VIVA-2811-1350 | ABSORVIDA | ORDEM-VIVA-2811-1355, `BACKLOG.md:1990`. | — | nao |
| 1990 | ORDEM-VIVA-2811-1355 | ABSORVIDA | ORDEM-VIVA-2811-1400, `BACKLOG.md:1991`. | — | nao |
| 1991 | ORDEM-VIVA-2811-1400 | ABSORVIDA | ORDEM-VIVA-2811-1405, `BACKLOG.md:1992`. | — | nao |
| 1992 | ORDEM-VIVA-2811-1405 | ABSORVIDA | ORDEM-VIVA-2811-1450, `BACKLOG.md:2052`. | — | nao |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | `reparar_passivo_desligamento.py:19-26` mantém somente dry. Necessidade de aplicar o passivo [nao verificado]. Sonda de estoque basta para medir; decisão de aplicação resolve a condição. Merge b4ba47a7c, 18/12. | — | sim |
| 2049 | OS6-B53B-O222-COMPOR | FEITA | `BACKLOG.md:2187` registra merge a062568df, 04/12. `cartorio.py:2228-2240` integra CSF à releitura; `:1144-1148,1199-1214` mantém B5.3b e O222. | — | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | SEM PROVA | `PROMPTS.md:3234` prescreve a conduta. Adesão e frequência dos compacts [nao verificado]. Sonda dos registros de sessão basta. | — | nao |
| 2053 | PUXA-JA-2811-1405 | FEITA | A abertura dos dois trabalhos está registrada em `BACKLOG.md:2053` e bb3c2d285. | — | nao |
| 2055 | TRAVAS-SEM-MEMORIA | DIVIDA | `bin/suite.sh:330-345` aceita motivo pre-opus sem conferir PRONTO da obra. O recorte de T2 está em `BACKLOG.md:2060`. | nao | nao |
| 2057 | CODEX-N-VAGAS-SIMPLES-2211-1724 | ABSORVIDA | FAXINA-E-N4, `BACKLOG.md:2319`. Fonte versionada `bin/codex_vagas.conf:1` declara quatro vagas. | — | nao |
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | `BACKLOG.md:2058` registra devoluções e aprovação de rascunho. Adoção final [nao verificado]. Conferência documental do texto aprovado com a porta basta. | — | nao |
| 2060 | TRAVAS-T2-AVAL-LE-A-COPIA | FEITA | O registro solicitado, com as exclusões de escopo, está em `BACKLOG.md:2060`. | — | nao |
| 2063 | ORDEM-VIVA-0811 | ABSORVIDA | ORDEM-POS-E4A2 substitui a sequência de construção, `BACKLOG.md:1985`. | — | nao |
| 2064 | F3-PORTA-E-CRON-PRAZO | FEITA | `reatar_beco_folga_ao_limbo.py:28,74-91,118`, pouso registrado em `BACKLOG.md:2802`; `crons.py:908-924`; feriado injetado em `motor_calculo_v2.py:1077-1085`. Prazo pelo commit e80fafcfb. | — | nao |
| 2074 | R1-E6PLACAR-2O-NUMERO | DIVIDA | `bin/gerar_estado.py:146,165-175` continua publicando `e6_placar.json` abaixo do R1. | nao | nao |
| 2075 | R1-ROTULOS-FILA | DIVIDA | `bin/gerar_estado.py:44-57` usa máximo das datas da glob; `core/placar_estrutural.py:120-122,133` mantém rótulo PRODUCAO para medida SOMBRA. | nao | nao |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | `BACKLOG.md:2077` registra cobertura False. Cobertura integral [nao verificado]. Sonda da sombra com DIFF 10/11 por rubrica, dono e exportadas basta. | — | nao |
| 2079 | V3-ALIMENTACAO-VAZIA | DIVIDA | `alimentacao.py:530-549` limita universo; `dia_pago.py:344-353` recusa campos vazios; `fechamento.py:1545-1555` registra e prossegue. | sim | nao |
| 2083 | H12-DEMISSAO-NA-JANELA | FEITA | `folha/export.py:54-60,983-987` condiciona a rescisão à data-limite da janela. | — | nao |
| 2084 | H06-FALTA-PELA-GRADE | FEITA | `chamados/services/materializacao.py:1107-1113,1146-1153` usa derivação pela grade, retirando o 720 fixo. | — | nao |
| 2087 | BATERIA-DINHEIRO | DIVIDA | `core/placar_estrutural.py:74-101` mantém bateria PARCIAL, declarada para uma família. | nao | nao |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | DIVIDA | `core/constants.py:13-18` lê flag atual sem data; `cartorio.py:1392-1393` reutiliza o resultado na janela. | sim | nao |
| 2092 | BO-[nome]-0511-CENSO | SEM PROVA | Fonte G1–G6 indicada em `BACKLOG.md:2092`, conteúdo [nao verificado]. Com o relatório privado disponível, sonda de leitura do banco basta. | — | nao |
| 2097 | MEDE-CLEAR-X-COMPACT | SEM PROVA | `bin/orcamento_contexto.py:391` mede pisos; comparação de sete dias de `BACKLOG.md:2097` [nao verificado]. Sonda dos registros de sessão basta. | — | nao |
| 2100 | O169-ATA-VAZIA-FOLGA | DIVIDA | `cluster_espurio.py:27` já consulta juiz primeiro, mas `test_o169_cluster_nao_fecha_por_idade.py:107-111` fornece ata com insumos. Falta o caso combinado solicitado. | nao | nao |
| 2102 | O169-LIMIAR-15-DUPLO | DIVIDA | `escala/orfa_classe.py:16-22` e `ponto/services/cluster_espurio.py:37` ainda mantêm o limiar duplicado. | nao | nao |
| 2107 | H12H06-B-COMPLEMENTO | ABSORVIDA | LEI-H12H06-B-A, `BACKLOG.md:2108`. Leitores migrados em `fechamento.py:925-931`, `efeito_ausencia.py:48,55`, `credito_parcial.py:30`. | — | nao |
| 2109 | H12H06-B-PAUTA-08 | FEITA | `pauta_pago_x_devido_exportada.py:28-32,198-226` implementa a porta. Commit 967d48211; execução dos seis casos [nao verificado]. | — | nao |
| 2110 | PAUTA-08-FILA-OPUS | DIVIDA | `pauta_pago_x_devido_exportada.py:283-293` pula pauta feita individualmente, podendo cancelar filha de cabeça feita; usuário sistema fora do atomic em `:197-198`. | nao | nao |
| 2118 | CL14-FERIADO | SEM PROVA | Casos de frota em `BACKLOG.md:2118`. Resultado dos quatro dias após FERIADO-UM-JUIZ [nao verificado]. Sonda da célula, feriado e rubrica basta. | — | nao |
| 2120 | RESPOSTA-P4-TRAVA-N-2211-0845 | ABSORVIDA | P4-SYNC-FERIADO e MAPA-TRAVAS, `BACKLOG.md:2200-2201`. | — | nao |
| 2121 | SUITE-OOM-FAIL-FAST-2211-0852 | ABSORVIDA | SUITE-OOM-ESTADOS-ANTES-2211-1025 e WATCHDOG-NOS-LANCADORES, `BACKLOG.md:2202,2204`. | — | nao | [nao verificado]
| 2122 | HOOK-COBRA-OBRA-CONGELADA | ABSORVIDA | SIMPLIFICA-V3-2211-1726, `BACKLOG.md:2206-2207`; pendência virou aviso em `bin/hook_stop_fila1.py:1925-1931,1971`. | — | nao |
| 2123 | MAPA-F5-2211-0906 | FEITA | Entrega dos sete artefatos e conferência amostral registradas em `RELATO.md:10893-10894`. Conteúdo integral dos artefatos [nao verificado]. | — | nao |
| 2125 | PORTA-CONFERE-TRAVA | FEITA | `chamados/models.py:5321-5328` confere donos; `chamados/juizes.py:1194-1206` usa instância no C20. Merge eb76e7be7. | — | nao |
| 2126 | PORTA-CONFERE-TRAVA-C3 | DIVIDA | `chamados/models.py:2274-2286` lança RecusaDaPorta; `competencia_trancada.py:227-237` chama o fecho antes da pauta, sujeito à interrupção do laço. | nao | nao |
| 2128 | A-TELA-V18-FILA | DIVIDA | `ponto/services/cartorio.py:1223-1224` mantém contagem de protestos em objetos de memória, sem resolver o achado de concorrência. | nao | nao |
| 2131 | REGUA-TICKETS-SO-PADRAO-DE-FATIA | FEITA | `bin/regua_tickets.sh:81-85` exige padrão de fatia e dígito. Merge 0f9029406. | — | nao |
| 2133 | RAIZ-DA-DISPUTA-REAGE-A-REGEN | DIVIDA | `chamados/reconciliador.py:805-819` seleciona células sem acusação; `chamados/juizes.py:1688-1691` conserva pergunta por acusação do dia inteiro. Nova medida registrada em 03/12, `BACKLOG.md:2896`. | nao | sim |
| 2134 | FIO-E0-V4-CARTAO-DIZ-O-FATO | DIVIDA | `chamados/models.py:3020-3049` mantém motivo e FKs sem o acervo completo solicitado; `chamados/juizes.py:2317-2323` recalcula marco esperado. | nao | nao |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | DIVIDA | `regularizacao_ext.py:67-72` omite `fato_de_chao`; `registro_batida.py:202-210` infere True. Falta explicitar a porta e o tratamento da diferença conforme a guarda e a L-113, `LEIS.md:161`. | sim | nao |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | DIVIDA | `core/juizes.py:367-371` ainda descreve data civil da entrada; `motor_calculo_v2.py:2663` mantém fallback civil no dia da jornada. | sim | nao |
| 2138 | SEGREDO-ARGV-VIGIA | DIVIDA | `core/esteira_vigia.py:750-756` injeta DB_PASSWORD no argv do reteste. | nao | nao |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | DIVIDA | `motor_calculo_v2.py:3190-3208` recorta sem mudar saída bruta; `:1138-1143` usa a saída bruta quando base é None. | sim | nao |
| 2140 | VIGIA-IDS-EM-SH | DIVIDA | `core/esteira_vigia.py:740,760-762` lê IDs do log e interpola em `sh -c`. | nao | nao |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | DIVIDA | `motor_calculo_v2.py:3072-3092` mede intra dentro de cada par. `test_o280_bateria_da_lei.py:1655-1677` conserva caso de 60 contra lei 0 em expectedFailure. | sim | nao |
| 2144 | A4-FILA-DO-OPUS | DIVIDA | `dia_decidido.py:479` indexa ESPERA diretamente; `api/views.py:1035` oferece anexo que `ausencia.py:1164` recusa para férias. | nao | nao |
| 2146 | A4-FILA-TEXTO | DIVIDA | A fonte centralizada `dia_decidido.py:148` ainda contém `aguardando decisao do DP`. | nao | nao |
| 2147 | PASTA-HOST-9-RED | SEM PROVA | Os nove vermelhos estão registrados em `RELATO.md:10448`. Estado atual [nao verificado]. Reexecução dos selos no host resolve; sonda somente de banco não basta. | — | nao |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | `LEIS.md:161` e `fechamento.py:39-51` permitem recálculo da 08. Materialização, DIFF e aviso do caso [nao verificado]. Sonda dos itens, FM, trilha e aviso resolve. | — | nao |
| 2151 | E1-PREVISAO-24H | DIVIDA | `escala/models.py:645-669` confere intervalo do template; `:1911-1919` carece de veredito de previsão inválida. Falta juiz completo da célula e contador. | sim | nao |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Porta disponível em `pauta_pago_x_devido_exportada.py:23-26`; a 10 saiu da guarda em `fechamento.py:46-51`. Pauta da 09 e hash [nao verificado]. Sonda de pautas e comparação com hash anterior basta. | — | nao |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | Guarda inerte retirada em `BACKLOG.md:2159` e `fechamento.py:46-51`. Resultado v11k e rollback do lote [nao verificado]. Sonda mostra estado final; prova do rollback exige registro do dry. | — | nao |
| 2154 | E1-PREVISAO-LEIS-2511 | ABSORVIDA | E1-PREVISAO-24H reúne o mesmo juiz, porta, lavra retida e contador, `BACKLOG.md:2151`. | — | nao |
| 2155 | E1-INTERMITENTE-PAR-LONGO | DIVIDA | `motor_calculo_v2.py:3868-3882` herda pareamento; `turnos.py:1440-1453` aplica envelope de 26 h sem marcos. A faixa entre 24 e 26 h permanece sem o limite solicitado. | sim | nao |
| 2156 | FILA-DA-TRAVA-2511 | MORTA | Instrumento pontual da sequência de pousos e execução de suite de 25/11, com redv2 superada, `BACKLOG.md:2156`. | — | nao | [nao verificado]
| 2157 | WRAPPER-MODELO-DE-AMEACA-2511 | FEITA | `bin/codex_pergunta.sh:51-59` contém modelo de falha honesta e drenagem. Merge a8623781e. Medida histórica de N=2 [nao verificado]. | — | nao |
| 2160 | QUEIMA-ATE-1800 | MORTA | Ordem pontual de despacho até 18h de 25/11, com execução dos despachos registrada na própria linha, `BACKLOG.md:2160`. | — | nao |
| 2161 | MEDE-PRE-EXPORT-2511 | SEM PROVA | `BACKLOG.md:2161-2163` contém achados da mesa. Universo e entrega integral [nao verificado]. Sonda de leitura do universo e relatório da mesa resolve. | — | nao |
| 2162 | MESA-BOTOES-CEGOS-SEM-TRATADOR | DIVIDA | `modal_fio.html:193,200` envia ações ausentes do despacho `fio.py:745-1019`. O teste `test_corrigir_pergunta_cega.py:55-68` só simula a alteração e a exclusão diretamente. | nao | nao | [nao verificado]
| 2163 | MESA-VALIDA-SEM-BATIDA | DIVIDA | `validacao.py:862-886,912-913` pode anunciar espelho gravado sem verificar existência da batida; `materializacao.py:993-994` aceita carimbo. Casos literais atuais [nao verificado]. | sim | nao |
| 2167 | GUARDA-LE-O-JUIZ | ABSORVIDA | L-113 x DINHEIRO 2 fixa a guarda como cadastro manual, `LEIS.md:161`. `fechamento.py:1932-1944` consulta o juiz da exportação dentro desse escopo. | — | nao |
| 2170 | PORTA-DO-RESOLVER-CONFERE-OFERTA | DIVIDA | `ponto/views.py:3651-3659` encaminha POST ao veredito; `veredito_celula.py:372-385` verifica tranca e perguntas, sem exigir o predicado de oferta `calendario.py:96`. | sim | nao |
| 2171 | MATERIALIZACAO-HORA-FALTOU-APLICADA | DIVIDA | `materializacao.py:978-994` trata recusas, mas retorna aplicada pelo carimbo `materializada_em` no ramo hora sem conferir fato ou veredito. | nao | nao | [nao verificado]
| 2173 | VIGIA-DO-TMUX | DIVIDA | `bin/keepalive.sh:4-8` mantém empurrão por frase fixa. Falta o vigia de estados, PID e deduplicação descrito em `CORTES.md:665`; construção congelada em `:673`. | nao | nao |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Alvo externo `~/despertador/acorda_code.sh`, indicado em `BACKLOG.md:2174`. Estado atual [nao verificado]. Sonda de leitura do script e heartbeat externos basta. | — | nao |
| 2176 | FERIADO-BOTAO-CORTADO | FEITA | `_calendario_grade.html:96-104,137` separa ação das marcações roláveis. Merge 627303c71. | — | nao |
| 2177 | FERIADO-BOTAO-FAIXA | FEITA | `_calendario_grade.html:98-105` reserva espaço para faixa; testes em `test_feriado_botao_cortado.py:196,225`. Merge 4f401acdf, 18/12. | — | sim |
| 2178 | FERIADO-NAO-PREVISTO-L086 | ABSORVIDA | FERIADO-UM-JUIZ, `BACKLOG.md:2333`, e L-086, `LEIS.md:120`; juiz do motor em `motor_calculo_v2.py:1017-1037`. Resultado do caso literal [nao verificado]. | — | nao |
| 2179 | RAIZ-DA-DISPUTA-17-SEM-PORTA | FEITA | Merge 7313080f5, 29/11; `fio.py:1240-1251` implementa religação da FK pela porta da costura. Estoque aplicado [nao verificado]. | — | nao |

## Contagem por balde

| Balde | Obras |
|---|---:|
| FEITA | 24 |
| ABSORVIDA | 20 |
| DIVIDA | 36 |
| MORTA | 2 |
| SEM PROVA | 17 |
| **TOTAL** | **99** |

Das 36 dívidas, 12 são de dinheiro e 24 são dos demais escopos, conforme as provas da tabela.

## Lista da DIVIDA

### Dinheiro = sim — 12 obras

| BACKLOG linha | Obra | O que falta |
|---:|---|---|
| 1930 | ATA-X-TURNO-PAUSA | Preservar na ata a pausa reconhecida pelo juiz do par. `escala/utils.py:599`. |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | Migrar leitores diretos de vínculo ativo, inclusive a decisão do tipo da batida. `ponto/turnos.py:2571`. |
| 2079 | V3-ALIMENTACAO-VAZIA | Declarar os dias sem par na alimentação, preservando a recusa de campos sem dono. `alimentacao.py:530`, `dia_pago.py:344`. |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | Ler a isenção vigente na data do fato. `core/constants.py:13`. |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | Explicitar o fato de chão e tratar a diferença da exportada conforme a guarda vigente. `regularizacao_ext.py:67`, `LEIS.md:161`. |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | Eliminar divergências residuais de atribuição do dia da jornada. `motor_calculo_v2.py:2663`. |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | Ancorar a HE noturna na saída efetivamente apurada. `motor_calculo_v2.py:1138`. |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | Computar a pausa gozada entre pares antes de declarar intra suprimida. `motor_calculo_v2.py:3072`. |
| 2151 | E1-PREVISAO-24H | Completar a validação da previsão, o veredito da célula e seu contador. `escala/models.py:645,1911`. |
| 2155 | E1-INTERMITENTE-PAR-LONGO | Resolver o enquadramento dos p

[truncado em 20000 de 23378 caracteres]

## 18/12 17:29 · sessao f56ce76223da · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suite | onde: app/ponto/services/vigia_ausencia.py:50

### Cura

- Retirados o carregamento do usuário, o username da frase e a chave `registrado_por` das ocorrências. Preservados número, datas, janela e link (`app/ponto/services/vigia_ausencia.py:50-75`).
- Os quatro consumidores dispensam a chave removida (`app/pautas/semanal.py:163`, `app/api/views_mensageria.py:1442` e `:2245`, `app/ponto/management/commands/vigiar_familia_ausencia.py:29`).

### RED-CERTO

O novo teste envia o atestado pela API, aprova pelo administrador e verifica a presença da linha antes de testar a ausência do CPF nas seis saídas exigidas (`app/ponto/tests/test_a6_vigia_familia_ausencia.py:238-309`).

**Mutante:** restaurar a leitura do username, o trecho `por <registrador>` e a chave `registrado_por`. Deve cair em `assertNotIn(cpf, texto)`, na linha 308. Execução [nao verificado].

### Ajustes dos selos

- Atualizadas as duas expectativas do A6. Preservada a asserção de ausência de recarga por chave (`app/ponto/tests/test_a6_vigia_familia_ausencia.py:225-230` e `:326-333`).
- Ajustado um terceiro arquivo além dos indicados, pois o selo do Haiku também exigia a chave removida (`app/core/tests/test_haiku_cirurgico.py:142-144`).

Sintaxe Python e `git diff --check` conferidos. Suíte, RED e mutante [nao verificado]. Certificação pendente com Code e opus verificador. [nao verificado]

## 18/12 17:29 · sessao 954195e84d4a · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 41 dívidas reais, 15 com efeito em dinheiro | feita 31 | absorvida 12 | divida 41 (dinheiro 15) | morta 4 | sem prova 11 | proximo: tratar as dívidas de dinheiro e medir os passivos | onde: app/docs/BACKLOG.md:2562–2734

## Cemitério — lote 5 de 6

`passo-depois=sim` indica avanço comprovado após 30/11. Nos demais casos, avanço posterior [nao verificado].

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2562 | E1-FILA-V2-3-A-6 | DIVIDA | `app/chamados/juizes.py:921` mantém leitura direta de disputa.colaborador. O relógio do backfill já usa a borda, `backfill_veredito_lavrado.py:94`. | sim | não |
| 2563 | E1-FILA-OPUS6-FILA | SEM PROVA | `declaracao_texto.py:294` e `disputa_emissao.py:1030` mostram as travas. Sonda de leitura mede acervo, custo SQL e contador. Reprodução do deadlock exige ensaio de concorrência. [nao verificado] | — | não |
| 2565 | E1-FILA-V2-2-OUTRAS-PORTAS | DIVIDA | `app/chamados/models.py:324` e `services/materializacao.py:2367` ainda travam universos locais sem o fecho transitivo comum. | sim | não |
| 2566 | E1-FILA-V2-2-RESIDUOS | DIVIDA | `app/chamados/services/disputa_emissao.py:1133` promete retorno None sem conversão, mas escreve em :1192. Custo SQL [nao verificado]. | não | não |
| 2567 | DEPLOY-PORTAO-RESTOS-V6 | DIVIDA | `bin/deploy.sh:182` aconselha restart em situação que :207 recusa. | não | não |
| 2568 | DEPLOY-EXCLUSAO-ENVELOPE | DIVIDA | `bin/deploy.sh:291` declara proteção por amostragem, com janela de concorrência entre cron e deploy. | não | não |
| 2571 | E3-MATRIZ-DA-RESPOSTA | FEITA | `app/core/portas.py:243` declara Q1/Q2. `test_e3_porta_A_escritor_do_par.py:244` e :261 selam os escritores e mutante. `chamados/models.py:4075` contém o tripwire. | — | não |
| 2572 | E4B-D2-ANCORA-RAIOX | DIVIDA | `app/chamados/services/raiox.py:167` prefere destino vivo. `fio.py:117` devolve destino independentemente desse estado. | não | não |
| 2573 | E4B-D3-ARQUIVAR-PRESCRITOS | SEM PROVA | `app/config/crons.py:1566` mantém cron desligado. Sonda de leitura dos prescritos por dono basta para decidir o alcance. [nao verificado] | — | não |
| 2575 | E3-V15-A-S | FEITA | `app/chamados/services/tarefa_do_dia.py:371` publica ação do admin para fato em ausência sem pergunta viva. | — | não |
| 2577 | E3-X2-NUNCA-JULGADAS | SEM PROVA | `BACKLOG.md:2577` registra o universo antigo. Sonda de leitura dos mesmos dias e vereditos basta. Estoque atual [nao verificado]. | — | não |
| 2578 | E3-COL962-C6-X-LAMPADA | SEM PROVA | `BACKLOG.md:2578`. Sonda de leitura comparando C6 e lâmpada da colaboradora sob o mesmo corte basta. [nao verificado] | — | não |
| 2581 | ORDEM-ATE-O-ZERO | SEM PROVA | `BACKLOG.md:2581` exige três medições em dias distintos e alarme zero. Sondas de leitura nesses cortes resolvem. [nao verificado] | — | não |
| 2582 | INTERMITENTE-SEM-CONVOCACAO | ABSORVIDA | INTERMITENTE-CONVOCACAO-CADASTRO, `BACKLOG.md:1725`, e O10-TROCA-DE-PLANTAO-ENTRA, :2785. Complemento de 04/12 na própria linha :2582. | — | sim |
| 2586 | FIO-E0-V4-E4-RETIRADA-FISICA | MORTA | Rota B, `BACKLOG.md:841`, substituiu a retirada física pela manutenção das colunas como projeção. Campos preservados em `app/chamados/models.py:3050`. | — | não |
| 2587 | FIO-E0-V4-FATO-A03 | DIVIDA | `app/chamados/models.py:2655` executa reabrir_admin sem gravar DP próprio da reabertura. | não | não |
| 2588 | FIO-E0-V4-FATO-A05 | FEITA | `app/chamados/models.py:3886` grava ato físico de validação assinada no instante da assinatura. | — | não |
| 2589 | FIO-E0-V4-FATO-A06 | DIVIDA | `app/chamados/models.py:3949` permite carimbo de identidade sem decisão própria em hipóteses de duplicata. | não | não |
| 2590 | FIO-E0-V4-FATO-A17 | DIVIDA | `app/chamados/services/materializacao.py:992` deriva pendência pelos insumos e :2211 mantém falha pendente sem fato técnico próprio. | não | não |
| 2591 | FIO-E0-V4-FATO-A18 | DIVIDA | `app/chamados/services/materializacao.py:1937` grava motivo e nota da recusa técnica sem ato próprio. | não | não |
| 2594 | FIO-E0-V4-E4B | FEITA | Commit `087fe758a`. `backfill_fio_morto_e4b.py:365` oferece DRY, lista e apply. `fecho_runtime.py:146` contém a porta de fechamento. | — | não |
| 2595 | E4B-C12-DIFF-DE-PAUTA | FEITA | `app/docs/RELATO-ARQUIVO.md:46660` registra DIFF v3, zero Pauta DP e zero fechamento perdido. | — | não |
| 2596 | E4B-FILA-OPUS-C14 | DIVIDA | `backfill_fio_morto_e4b.py:266` lê data_evento cru. `disputa_emissao.py:2132` inclui limbo sem exportada. `e4b_c12_ast.py:255` mantém lacuna no selo. | sim | não |
| 2600 | BO-DISPUTA-MATRIZ-ANTES-DO-OPUS | FEITA | `app/docs/RELATO-ARQUIVO.md:47020` registra matriz entregue, 15 itens e cinco estados que violavam a lei. | — | não |
| 2601 | MAPA-DA-FILA-BO | FEITA | `app/docs/RELATO-ARQUIVO.md:55550` registra censo 9/9 e :55565 registra entrega do lote 4. | — | não |
| 2602 | BO-0611-05-COMPLEMENTO-POUSO | FEITA | `app/docs/RELATO-ARQUIVO.md:46996` registra roteiro, bateria de 32 testes e decisão do PAREI. Achados encaminhados em :55565. | — | não |
| 2603 | BO-0611-05-DESLIGADO-FERIAS | SEM PROVA | `app/api/views_core.py:392` e `app/api/views.py:409` preservam recusas. Falta decisão do DP sobre pagamento e abono, `BACKLOG.md:2603`. Sonda isolada não decide a lei. | — | não |
| 2606 | REGULARIZAR-TRAVA-PELO-DIA | DIVIDA | `app/chamados/services/regularizacao_ext.py:118` barra a regularização por disputa aberta do colaborador antes de examinar o dia do item. | sim | não |
| 2607 | EM-DISPUTA-TRES-DERIVACOES | DIVIDA | `app/api/views_core.py:750` e `app/api/views.py:762`, :1320, :2576 conservam critérios distintos. Smoke nativo [nao verificado]. | não | não |
| 2613 | DECLARADO-X-GRAVADO-PASSIVO-11 | SEM PROVA | `BACKLOG.md:2613` e `RELATO.md:10658` registram a parada. `app/ponto/registro_batida.py:297` hoje admite timestamp. Sonda das divergências remanescentes e trilha do apply basta. [nao verificado] | — | não |
| 2615 | COMP11-RELAVRA-FROTA | FEITA | `BACKLOG.md:2615` registra aplicação de 349/610, hash 09/10 igual, zero nascimentos e pushes. | — | não | [nao verificado]
| 2616 | DXG-DONOS-ESTRUTURA-390-920-941 | SEM PROVA | `BACKLOG.md:2616` registra os donos e :2905 aposenta o critério E6. Sonda do gravado contra a autoridade atual dos três colaboradores basta. [nao verificado] | — | não |
| 2617 | DXG-DONOS-CADASTRO-55-502-569 | ABSORVIDA | L-099, `app/docs/LEIS.md:124`, destina os problemas de cadastro à lista do admin. Entrega nominal [nao verificado]. | — | não |
| 2626 | QUEIMA-UTIL-A-MATRIZES | FEITA | `app/docs/CORTES.md:598` registra entrega das oito matrizes F2–F9 e respectivos degraus. | — | não |
| 2627 | QUEIMA-UTIL-B-CENSO-PAREADOR | MORTA | `BACKLOG.md:754` substitui PAR-CONFIRMADO-PELO-SUPERVISOR por PAR-PELO-TURNO, cuja proposta foi encerrada em 17/12 em :3340. O censo perdeu sua finalidade original. | — | sim |
| 2630 | TELA-DIZ-TIPO-DO-TOQUE | FEITA | Commit `af62b1756`, 13/12. `app/templates/ponto/bater_ponto_v2.html:172` lê resposta do servidor, :371 exibe seu erro. `app/api/views_core.py:793` devolve tipo e hora. | — | sim |
| 2631 | TELA-DIZ-NAO-ALCANCA-O-ANDROID | SEM PROVA | `app/ponto/registro_batida.py:83` distingue canal nativo e `ponto/views.py:375` serve a web. Inspeção do APK ou smoke dos três retornos resolve. Sonda de servidor insuficiente. [nao verificado] | — | não |
| 2633 | R3-DIFF-SOMBRA-SEM-ACAO | DIVIDA | `app/chamados/management/commands/diff_e3_sombra.py:56` projeta os estados sem incluir a ação no DIFF. | não | não |
| 2634 | R3-RETRATOS-DESATUALIZADOS-ORFAO | DIVIDA | `app/folha/retrato_folha.py:1512` conserva o contador órfão, ainda referenciado em `test_frescor_do_retrato.py:122`. L-111, `LEIS.md:139`. | não | não |
| 2635 | R3-BACKFILL-E4B-RELOGIO | MORTA | `backfill_fio_morto_e4b.py:380` captura o relógio inicial. :581 declara a segunda medição posterior aos atos, necessária para observar o recém-gravado. | — | não |
| 2636 | RELOGIO-FORA-DA-BORDA | DIVIDA | `app/folha/retrato_folha.py:1330` e `app/folha/export.py:1439` admitem relógio interno. Falta catraca transversal regressiva. | não | não |
| 2640 | ALCANCE-X-RETRATO | SEM PROVA | `app/chamados/services/vigia_fio.py:581` usa competências a lavrar. `app/folha/retrato_folha.py:1432` inclui a anterior. Sonda mede o delta. A decisão de escopo depende do corte. | — | não |
| 2641 | E3-R3-C17-PREDESENHO | FEITA | Commit `988df8bfb`. `BACKLOG.md:2641` registra entrega 7/7 e :781 registra c17 no ar. | — | não |
| 2642 | E3-RESTO-R3-MATRIZ | FEITA | `BACKLOG.md:2642` registra entrega dos 14 degraus e contrato C1–C7. | — | não |
| 2643 | PRE-DESENHO-BUG-PAR-VOLTA | FEITA | `BACKLOG.md:2643` registra entrega, 163 casos, 247 metades e duas perguntas de lei. | — | não |
| 2645 | CENSO-DA-JANELA-VISUAL | FEITA | `BACKLOG.md:2645` registra censo entregue N=0, quatro DIFFs e uma sonda. | — | não |
| 2646 | PERIODO-NA-COMPETENCIA-TRES-LEITURAS | FEITA | `app/folha/porta_export.py:100` usa dia_pago._dia_de e dia_da_jornada. :319 lê essa autoridade no teto. | — | não |
| 2648 | BUG-PAR-PREPARA-VOLTA | ABSORVIDA | BUG-PAR-DO-INTERVALO-EM-DOIS-ATOS, `BACKLOG.md:2767`, e cortes K6 em `CORTES.md:597`, :599 e :607. | — | não |
| 2650 | GRADE-MESTRA | FEITA | `app/docs/GRADE-MESTRA.md:2`, `bin/placar_grade.py:2` e `bin/relato.sh:93`. Merge `3564c24e1` de 05/12 converte a fonte para JSON. | — | sim |
| 2651 | POLITICA-DAS-LATERAIS | DIVIDA | `bin/placar_grade.py:35` mantém esquema sem a coluna cruza espinha. `GRADE-MESTRA.md:9` contém somente a política textual. | não | não |
| 2652 | E3-10-CURA-NO-ESCRITOR | ABSORVIDA | L-130, `app/docs/LEIS.md:153`, redefine o destino do passivo. A cura simétrica existe em `app/chamados/services/fio.py:2065`. | — | não |
| 2653 | E3-MATRIZ-TRANSICOES | ABSORVIDA | E3-RESTO-R3-MATRIZ, `BACKLOG.md:2642`, entrega os 14 degraus. `CORTES.md:566` registra a matriz das classes. | — | não |
| 2654 | E4C-D04-D05 | DIVIDA | D05 existe em `app/api/views.py:2532`. D04 ainda conta perguntas pelo carimbo de validação em `app/chamados/services/painel.py:261`. | não | não |
| 2657 | E3-FORMA-SQL-DO-JUIZ | FEITA | `app/chamados/juizes.py:1795` implementa faces SQL. `models.py:4275` utiliza o juiz. `test_e3_forma_sql_do_juiz.py:84` cobre propriedade e mutante. | — | não |
| 2658 | E3-FIO-PELA-ESCADA-DO-C17 | ABSORVIDA | E3-RESTO-R2, `CORTES.md:560`, e L-129, `LEIS.md:151`, estabelecem fio único e precedência do colaborador. | — | não |
| 2659 | E3-IMPACTO-E-CONTRATOS-DE-ENTRADA | SEM PROVA | `BACKLOG.md:751` e :911 registram A3/N1. Resultados históricos A1/A2 [nao verificado]. Exige recuperar os relatórios daquele marco. Sonda atual não basta. | — | não |
| 2661 | ESPERADOR-PGREP-CASA-A-SI | FEITA | `bin/selo_espera_por_processo.sh:39` veda pgrep na esteira, chamado por `bin/regua.sh:70`. | — | não |
| 2662 | PISTA-2 | FEITA | `BACKLOG.md:2662` registra primeiro uso com rc 0 e paridade de 15.875 testes. `bin/pista_certifica.sh:15` consome recibo da pista. | — | não |
| 2663 | PISTA-2-TRABALHA | ABSORVIDA | PISTA2-JA, `BACKLOG.md:2341`, registra execução em 03/12. ROTA-PISTA-PRIMEIRO, :2338, e PISTA-CERTIFICA-POUSO, :2666, cobrem a conduta. Paralelismo 16 no GLPI [nao verificado]. | — | sim | [nao verificado]
| 2664 | PISTA-2-EM-AVALIACAO | FEITA | `BACKLOG.md:2664` registra rodada comparada com 47 vermelhos em cada pista. | — | não |
| 2668 | PISTA-ESCOLHE-SOZINHA-PREPUSH | DIVIDA | `bin/pre-push.sh:65` aceita somente árvore idêntica. :184 roda suite local, sem equivalência por diferenças restritas a docs. | não | não |
| 2669 | PISTA-2-SO-CONDUTA | FEITA | `app/docs/RELATO.md:10668` registra PRONTO e as respostas de CLASSE-D e RESOLVER. | — | não |
| 2670 | PROGRAMA-ATESTADOS-O30 | ABSORVIDA | UI-ANEXO-AUSENCIA, `BACKLOG.md:1308`, O30, :1488, O30-F3-CONSTRUIR, :2671, e HJ-058, :3437, cobrem as fases. | — | não |
| 2672 | O30-F3-ACHADO-D | DIVIDA | `app/ponto/services/ausencia.py:278` apaga pelo nome sem conferir referência viva. :664 limpa nas falhas internas, deixando possível anexo órfão após rollback externo. | não | não |
| 2676 | PARCIAL-BORDA-FILA-OPUS | DIVIDA | `app/escala/utils.py:1355` conserva comentário impreciso. `app/chamados/juizes.py:501` e `JUIZES.md:77` citam o juiz antigo. | não | não |
| 2677 | RECONCILIADOR-PORTA-UNICA-DE-TRAVA | DIVIDA | `app/chamados/reconciliador.py:732` e :1347 compõem aquisições separadamente. `veredito_celula.py:193` repete a composição. | não | não |
| 2679 | AMBIENTE-ROTULOS | DIVIDA | `app/core/tests/test_ambiente_do_run.py:30` grava argv cru. `bin/pista_certifica.sh:80` mantém parser próprio. | não | não |
| 2680 | MAPAS-DOS-RIOS | FEITA | `app/docs/RELATO-ARQUIVO.md:45965` registra 14/14 mapas, rc 0 e classificação L1/L2/L3. | — | não |
| 2681 | LEITURAS-QUE-FALTAM | FEITA | `app/docs/RELATO-ARQUIVO.md:45964`, :45963 e :45946 registram publicação, soma 2.381 e quadro dos 67 donos. | — | não |
| 2682 | F4-PAR-PELA-CELULA | ABSORVIDA | RAIZ-DA-DISPUTA, `BACKLOG.md:2605`, incorpora F3/F4 e explicita o escopo parcial de F4. | — | não |
| 2684 | MAPA-ATE-O-20 | ABSORVIDA | MAPA-20-DERIVADO, `BACKLOG.md:2712`, foi substituído por GRADE-MESTRA, :2650. | — | não |
| 2685 | GABARITO-FABLE-VERIFICADOR | ABSORVIDA | GABARITO-FABLE-VIRA-SOMBRA, `BACKLOG.md:2705`. Substituição explícita em `RELATO-ARQUIVO.md:46787`. | — | não |
| 2691 | BO-0611-05-RESTO-DA-CLASSE | DIVIDA | `app/api/views_core.py:669` responde 200 para ignorada_intervalo. `app/static/pwa.js:158` remove da fila por resp.ok. Há barreira de selfie em `bater_ponto_v2.html:330`. | sim | não |
| 2692 | TRIAGEM-OFFLINE-SEM-CAMERA | DIVIDA | `app/templates/ponto/triagem/apto.html:161` libera online sem câmera, enquanto :253 esconde botão offline. | sim | não |
| 2693 | APP-MENSAGENS-MSG-0 | DIVIDA | `app/api/views.py:1946` e `app/ponto/views.py:1679` mantêm escritores distintos da justificativa. Anexo PROXIMO de 18/12 registra c1 construída na cópia e c2 em curso. | sim | sim |
| 2695 | APP-MENSAGENS-BECO-ACEITE-AGENDA | DIVIDA | `app/colaboradores/views.py:2525` cria proposta de aceite. `app/chamados/views.py:495` recebe ação específica, oferecida em `templates/chamados/detalhe_local.html:180`. A ação muda AgendaDia em `escala/services/agenda.py:39`. Sintoma iOS [nao verificado]. | sim | não |
| 2698 | VIGILANTE-DO-CODEX-2811-2235 | MORTA | Conduta temporária vinculada ao trabalho até 02/12, conforme `BACKLOG.md:2697` e :2698, superada pelos pousos das obras nomeadas. | — | não |
| 2699 | B5-F4-DONA-DO-PROTESTO | DIVIDA | `app/ponto/services/cartorio.py:500` inclui estado da cobertura sem sua identidade. `app/ponto/portas/celula.py:1865` permite trocar a FK sem nova lavra. | sim | não |
| 2700 | GUARDA-09-TODO-ESCRITOR | DIVIDA | `app/ponto/services/dia_pago.py:481` já guarda retratar_exportada, mas :684–713 ainda grava furo_apurado por outra porta, sem consulta K6. | sim | não |
| 2701 | FDS-FILA-OPUS-FINAL | DIVIDA | `app/colaboradores/views.py:999` já verifica permissão de ausência. `app/folha/portas_retencao.py:401` ainda substitui id do destino de ausência pelo id do colaborador. | não | não |
| 2702 | FERIADO-L097-FILA-OPUS-FINAL | DIVIDA | `app/ponto/motor_calculo_v2.py:1585` mantém predicado adicional. `app/ponto/services/he_pendente_lavrado.py:175` lança RuntimeError e :211 repete sem teto. Fatia medida em 02/12 em `BACKLOG.md:1350`. | sim | sim |
| 2703 | WRAPPER-FILA-POS-POUSO | DIVIDA | `bin/codex_pergunta.sh:283` protege models/ com regex sensível à caixa. A lista em :297 não contempla `app/core/hooks/`. | não | não |
| 2704 | CODEX-SONDA-SELO-VERMELHO | FEITA | `app/docs/RELATO.md:3882` registra cura verde, commit `17b46462e`. :4539 registra pouso do comboio `9a9ce8eb9` em 13/12. Selo atual em `bin/tests/test_codex_sonda.sh:291`. | — | sim |
| 2705 | GABARITO-FABLE-VIRA-SOMBRA | FEITA | `app/docs/RELATO-ARQUIVO.md:55644` registra 5/5, três bloqueantes perdidos, sete divergências e decisão de manter Opus. | — | não |
| 2706 | GABARITO-FABLE-SOMBRA-AJUSTE | FEITA | `app/docs/RELATO-ARQUIVO.md:46760` registra placar separado por perda e divergência de gravidade, conferência cega e custo. | — | não |
| 2708 | DATA-EVENTO-CRU | DIVIDA | Catraca reprovada sem pouso em `app/docs/RELATO-ARQUIVO.md:46701`. `app/chamados/services/validacao.py:820` ainda encaminha data_evento cru ao recálculo. | sim | não |
| 2711 | BATIDA-DEDUP-RESIDUOS | DIVIDA | `app/api/views.py:742` conserva ramo `_dia_sse is None`. `app/ponto/registro_batida.py:198` consulta antes de criar em :219, sem tratamento local de corrida sobre a chave única de `models.py:111`. | sim | não |
| 2712 | MAPA-20-DERIVADO | ABSORVIDA | Substituição expressa por GRADE-MESTRA, `BACKLOG.md:2650` e :2712. | — | não |
| 2718 | TRIAGEM-OFFLINE-FILA | DIVIDA | `app/templates/ponto/triagem/apto.html:124` declara selfie obrigatória. `app/static/pwa.js:117` guarda precisão e instante, mas :145–158 não os envia na sincronização. | sim | não |
| 2719 | PRONTO-AUSENTE-RASCUNHO | FEITA | `app/docs/RELATO-ARQUIVO.md:46780` registra rascunho entregue, 14 obras, 134 itens e dois divergentes declarados. | — | não |
| 2720 | BO-0611-05-TEM-GPS-LEITORES | DIVIDA | `app/ponto/services/geofence.py:126` define tem_gps. `vinculo_na_lista.py:48` e `app/chamados/views.py:727` mantêm filtros próprios que aceitam coordenada zero. | não | não |
| 2721 | GPS-ESTADO-NA-TELA | DIVIDA | `app/templates/ponto/bater_ponto_v2.html:201` usa Date.now() no lugar de pos.timestamp. `app/static/pwa.js:145` omite precisão e instante na transmissão. | não | não |
| 2724 | BUG-PLANTIO-NOTURNO-MAIS-1 | FEITA | Commits `51ea1e37b` e `b7ba2839a`. `app/api/views.py:739` usa juiz do turno. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:445` migra pela porta única. | — | não |
| 2725 | ABSOLVIDA-PELA-FOLGA | DIVIDA | `migrar_data_evento_dia_do_turno.py:169` exclui orfao_14h materializada. `app/chamados/juizes.py:351` lê o dia persistido. Os 66 casos foram medidos em `BACKLOG.md:2725`. Estoque remanescente [nao verificado]. | sim | não |
| 2726 | LOTE-VALIDAR-REGRESSAO-0311 | FEITA | `app/docs/RELATO-ARQUIVO.md:46810` entrega medida da causa, custo estável por referência e crescimento do universo. | — | não |
| 2727 | PREVIEW-REOFERECE-RECUSADA | DIVIDA | `app/chamados/services/validacao.py:1382` reconstrói a prévia pela classe A. :1223 devolve recusados sem registrar exclusão para a próxima prévia. | não | não |
| 2732 | PLACAR-FABRICA-MTIME | DIVIDA | `bin/placar_code.sh:382` lê última linha FABRICA e :383 julga frescor pelo mtime do arquivo. | não | não |
| 2733 | FIO-ESTADO-CARIMBO-VELHO | DIVIDA | `bin/fio_estado.py:121` compara somente chaves esperadas presentes no carimbo. Não exige os campos novos publicados em `vigiar_fio_morto.py:295`. | não | não |
| 2734 | CARIMBO-DIA-CIVIL-X-TURNO | FEITA | `vigiar_fio_morto.py:183` usa data civil local. `app/core/management/commands/pipeline_placar.py:88` e :97 leem explicitamente a fotografia do dia civil. | — | não |

## Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 31 |
| ABSORVIDA | 12 |
| DIVIDA | 41 |
| MORTA | 4 |
| SEM PROVA | 11 |
| **TOTAL** | **99** |

Das 41 dívidas classificadas na tabela, **15 tocam dinheiro** e 26 não.

## Dívidas — dinheiro primeiro

### Dinheiro = sim (15)

- **2562 — E1-FILA-V2-3-A-6:** levar os leitores residuais à autoridade protegida do colaborador (`app/chamados/juizes.py:921`).
- **2565 — E1-FILA-V2-2-OUTRAS-PORTAS:** reunir as portas na ordem global de trava e fecho (`app/chamados/services/materializacao.py:2367`).
- **2596 — E4B-FILA-OPUS-C14:** alinhar competência, alvo de Pauta DP e selo do mesmo chamado (`backfill_fio_morto_e4b.py:266`, `disputa_emissao.py:2132`).
- **2606 — REGULARIZAR-TRAVA-PELO-DIA:** decidir a trava pela pergunta viva do dia regularizado (`regularizacao_ext.py:118`).
- **2691 — BO-0611-05-RESTO-DA-CLASSE:** curar as barreiras residuais da batida e distinguir conflito de registro efetivo (`app/api/views_core.py:669`, `app/static/pwa.js:158`)

[truncado em 20000 de 24899 caracteres]

## 18/12 17:27 · sessao f65b677270cb · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar o alcance literal do item 2 | onde: CLAUDE.md:176

**A. Conferência**

- **REMEDE e ACORDA:** REMEDE encerrada em 06/12. ACORDA pousada na c8, merge `4f68724a8`. Divergência histórica corrigida por x_2. O cron permanece definido. `app/docs/RELATO.md:817`, `:1332`, `app/config/crons.py:346`.
- **EV:** 36/242 tipos e 41 colaboradores conferem com a medida registrada. Produção [nao verificado]. PAR encerrada. O cadastro possui juiz reutilizável e ainda permite salvar o noturno contínuo. `app/docs/RELATO.md:4767`, `app/docs/BACKLOG.md:2165`, `app/escala/services/cadastro_tipo.py:88`, `:302`.
- **CUSTO:** `_filho_vivo` existe e impede o disparo. O efeito das 13:13 pertence à ACORDA. Zero ocorrências em 885 agentes [nao verificado]. Manter aberta é correto. `bin/disjuntor.py:589`, `:692`, `app/docs/BACKLOG.md:2546`.
- **PREVISTO:** x_3 sustenta INTERVALO como ordem e O317 como arquivo comum. As interfaces necessárias existem. Censo em voo e medida O317 de 697/653/602 pares, com delta zero, [nao verificado]. A liberação depende da validade do censo. `app/ponto/services/fechamento.py:1106`, `:2019`, `app/folha/export.py:599`, `app/ponto/portas/celula.py:118`.
- **LIMPEZA:** 886 cópias, 490 antigas e execução dos scripts [nao verificado]. Isso altera o tamanho da lista, cuja publicação continua autorizada. `app/docs/RELATO.md:4808`, `app/docs/BACKLOG.md:2967`.

**B/C. Escopo e lei**

O item 2 encolhe o aval. x_1 exige trava na origem com aviso. x_2 prevê somente aviso não impeditivo. MENOS-E-MAIS define trava como validação de cadastro, enquanto o corte anterior protege o cadastro do noturno contínuo. É necessário reconciliar expressamente esses requisitos, preservando o teste existente. `CLAUDE.md:175–177`, `app/docs/LEIS.md:62`, `:126`, `app/escala/tests/test_jm_derivado.py:77`.

Os demais itens cabem no aval, condicionados à construção em série nos arquivos comuns, à preservação do gravado exportado e ao `!` para remoção de cópias. `app/docs/PISTA.md:48–52`, `app/docs/LEIS.md:127`, `CLAUDE.md:190–192`.

**D. PRONTO verificável**

- RAIAS atualizadas e saldos registrados na ESMERIL. `app/docs/BACKLOG.md:9`, `:2965`.
- Destino do aviso definido, com RED da divergência e teste positivo de salvamento. `app/escala/tests/test_jm_derivado.py:77`.
- C12 reapontada, com RED, mutante e hash da 09 estável. `app/docs/BACKLOG.md:1533`.
- Lista seca das cópias elegíveis publicada no RELATO, respeitando os vetos existentes. `app/docs/RELATO.md:4808`.

PRONTO executado [nao verificado].

perguntas de lei: 0

## 18/12 17:26 · sessao c51c6cbaabd1 · - · - · origem=Ronald (tmux)

Bloco 2100–2147, 25 obras conferidas e consolidadas para o agente principal.

- FEITA 4
- ABSORVIDA 4
- DIVIDA 15, das quais 4 de dinheiro
- MORTA 0
- SEM PROVA 2

Passo posterior a 30/11 comprovado para RAIZ-DA-DISPUTA-REAGE-A-REGEN, BACKLOG.md:2896. Nenhum arquivo alterado.

## 18/12 17:25 · sessao d219f9e702be · MOTOR-LE-O-TURNO · construtor · origem=Code

**RESUMO: achado.** Cura do bloqueio 1 entregue em [turnos.py](/home/ronald/wt-codex-motor-le-o-turno-171459/app/ponto/turnos.py:1457), com REDs de pertença e N7 ajustado.

- Os 14 pares conservam a elegibilidade ao aviso pela conferência aritmética. [r.md:25](/home/ronald/wt-codex-motor-le-o-turno-171459/app/r.md:25)
- `n1e_sem_excesso` retira a guarda nova e restaura a regressão nos dois subcasos.
- `n1e_borda_inclusiva` troca `>` por `>=`. A igualdade é inalcançável nas geometrias contratadas, portanto não há morte prevista desse mutante. [r.md:72](/home/ronald/wt-codex-motor-le-o-turno-171459/app/r.md:72)

Sintaxe e aplicabilidade dos dois patches conferidas. Django, execução dos REDs, suíte e DIFF de frota [nao verificado]. [nao verificado]

[Relatório completo r.md](/home/ronald/wt-codex-motor-le-o-turno-171459/app/r.md) entregue para certificação do Code.

## 18/12 17:25 · sessao 49fef4977be6 · - · - · origem=Ronald (tmux)

Bloco 1981–2097, 29 obras.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---|---|---|---|---|---|
| 1981 | F3-RECORTE-E-CAUDA | FEITA | BACKLOG.md:1981 publica A; app/relatorios/furos.py:62-68,122-138 lê D4, catraca 3→2. | não | não |
| 1983 | NOITE-0411 | ABSORVIDA | MANHA-0511 substitui a ordem, BACKLOG.md:1984. | — | não |
| 1986 | ORDEM-VIVA-2811-1200 | ABSORVIDA | ORDEM-VIVA-2811-1310, BACKLOG.md:1987. | — | não |
| 1987 | ORDEM-VIVA-2811-1310 | ABSORVIDA | ORDEM-VIVA-2811-1320, BACKLOG.md:1988. | — | não |
| 1988 | ORDEM-VIVA-2811-1320 | ABSORVIDA | ORDEM-VIVA-2811-1350, BACKLOG.md:1989. | — | não |
| 1989 | ORDEM-VIVA-2811-1350 | ABSORVIDA | ORDEM-VIVA-2811-1355, BACKLOG.md:1990. | — | não |
| 1990 | ORDEM-VIVA-2811-1355 | ABSORVIDA | ORDEM-VIVA-2811-1400, BACKLOG.md:1991. | — | não |
| 1991 | ORDEM-VIVA-2811-1400 | ABSORVIDA | ORDEM-VIVA-2811-1405, BACKLOG.md:1992. | — | não |
| 1992 | ORDEM-VIVA-2811-1405 | ABSORVIDA | ORDEM-VIVA-2811-1450, BACKLOG.md:2052. | — | não |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | app/chamados/management/commands/reparar_passivo_desligamento.py:19-26 bloqueia apply. Necessidade de aplicar passivo [nao verificado]. Sonda dry do estoque e decisão resolvem. Pouso b4ba47a7c de 18/12. | — | sim |
| 2049 | OS6-B53B-O222-COMPOR | FEITA | BACKLOG.md:2187 registra pouso 04/12 a062568df; app/ponto/services/cartorio.py:2228-2240 integra CSF antes da releitura, :1144-1148 mantém B5.3b e :1199-1214 O222. | não | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | SEM PROVA | PROMPTS.md:3234 prescreve conduta. Adesão e frequência de compact [nao verificado]; sonda dos transcripts/RELATO basta. | — | não |
| 2053 | PUXA-JA-2811-1405 | FEITA | BACKLOG.md:2053 registra cópias/agentes lançados; bb3c2d285. | não | não |
| 2055 | TRAVAS-SEM-MEMORIA | DIVIDA | .claude/settings.json:62-68 chama disjuntor pretool; bin/suite.sh:330-345 aceita pre-opus sem conferir PRONTO; T2 recortado em BACKLOG.md:2060. | não | não |
| 2057 | CODEX-N-VAGAS-SIMPLES-2211-1724 | ABSORVIDA | FAXINA-E-N4, BACKLOG.md:2319; bin/codex_vagas.conf:1 tem N=4. | — | não |
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | BACKLOG.md:2058 registra devoluções e aprovação de rascunho. Adoção [nao verificado]; obter texto final e confrontar a porta. Sonda documental basta. | — | não |
| 2060 | TRAVAS-T2-AVAL-LE-A-COPIA | FEITA | BACKLOG.md:2060 contém o registro solicitado. | não | não |
| 2063 | ORDEM-VIVA-0811 | ABSORVIDA | ORDEM-POS-E4A2, BACKLOG.md:1985. | — | não |
| 2064 | F3-PORTA-E-CRON-PRAZO | FEITA | app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:28,74-91,118; BACKLOG.md:2802 registra pouso 3b8d4a3e; app/config/crons.py:908-924 contém pauta DP; app/ponto/motor_calculo_v2.py:1077-1085 lê feriado injetado; e80fafcfb ajustou prazo. | sim | não |
| 2074 | R1-E6PLACAR-2O-NUMERO | DIVIDA | bin/gerar_estado.py:146,165-175 ainda publica e6_placar.json sob R1. | não | não |
| 2075 | R1-ROTULOS-FILA | DIVIDA | bin/gerar_estado.py:44-57 usa max da glob; app/core/placar_estrutural.py:120-122,133 mantém meta PRODUCAO e prova SOMBRA. | não | não |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | BACKLOG.md:2077 registra cobertura False. Cobertura integral [nao verificado]; DIFF 10/11 por rubrica/dono e lista exportadas, sonda de sombra basta. | — | não |
| 2079 | V3-ALIMENTACAO-VAZIA | DIVIDA | app/ponto/calculador/alimentacao.py:530-549 limita universo; app/ponto/services/dia_pago.py:344-353 recusa campos sem dono; app/ponto/tests/test_feriado_um_juiz.py:532-540,689-701 caracteriza recusa; app/ponto/services/fechamento.py:1545-1555 segue a apuração. | sim | não |
| 2083 | H12-DEMISSAO-NA-JANELA | FEITA | app/folha/export.py:54-60,983-987 aplica data_demissao <= fim_janela. | sim | não |
| 2084 | H06-FALTA-PELA-GRADE | FEITA | app/chamados/services/materializacao.py:1107-1113,1146-1153 deriva pela grade, retirado 720 fixo. | sim | não |
| 2087 | BATERIA-DINHEIRO | DIVIDA | app/core/placar_estrutural.py:74-101 declara PARCIAL e somente uma família com bateria. | não | não |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | DIVIDA | app/core/constants.py:13-18 lê flag atual sem data; app/ponto/services/cartorio.py:1392-1393 reaproveita resultado na janela. | sim | não |
| 2092 | BO-[nome]-0511-CENSO | SEM PROVA | BACKLOG.md:2092 indica fonte privada [nao verificado]. Com relatório G1–G6, sonda do banco basta. | — | não |
| 2097 | MEDE-CLEAR-X-COMPACT | SEM PROVA | BACKLOG.md:2097; bin/orcamento_contexto.py:391 mede pisos, comparação de sete dias [nao verificado]. Sonda dos transcripts basta. | — | não |

Contagem de 29 obras: FEITA 7, ABSORVIDA 10, DIVIDA 6 (dinheiro 2), MORTA 0, SEM PROVA 6.

## 18/12 17:25 · sessao 716114acc877 · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---|---|---|---|---|---|
| 1905 | RAIA-DO-CONTRATO-20-NOITE | FEITA | Commits 15e3031d5, 87b42b45e e 83c9e1c60. `detectar_vinculo_divergente.py:48`, `detectar_par_relampago.py:240`, `ponto/models.py:60`. | — | não |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | `config/crons_duracao.json:21,127` registra 30 s e geração em 12/12, mas o medidor conserva amostras antigas (`bin/crons_duracao.py:114`). Sonda das corridas posteriores ao pouso basta. | — | não |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SEM PROVA | `ponto/services/cartorio.py:2295` encadeia marcos noturnos, mas ainda usa as lâmpadas da ata. Sonda dos dois casos comparando ata e turno basta. | — | não |
| 1915 | PAR-COMPLETO-ROTA-A | FEITA | `ponto/turnos.py:2163` exige as duas PKs no mesmo turno. `ponto/tests/test_revisar_par_relampago.py:688` cobre dois turnos no mesmo dia. | — | não |
| 1917 | ESMERIL-7-ACHADOS | DIVIDA | Os sete sítios continuam definidos, inclusive `vigia_ausencia.py:246`, `ausencia.py:1290`, `catalogo/ausencias.py:208`, `folha/export.py:201`, `porta_export.py:873`, `fechamento.py:1927`, `retrato_folha.py:1512`. L-111 em `LEIS.md:139`. | não | não |
| 1921 | SELFIE-RETRO-SEM-ULTIMA-BATIDA | FEITA | `marcar_foto_ausente_retro.py:98` grava ultima_batida e `api/foto_recebida.py:44` seleciona pela FK batida_origem. | — | não |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SEM PROVA | Medição pendente em `BACKLOG.md:1923`. Sonda de DiaPago contra ata por dia na comp. 10, com atribuição de dono, basta. | — | não |
| 1930 | ATA-X-TURNO-PAUSA | DIVIDA | `escala/utils.py:599` ainda permite desalojar batida que recebeu papel pelo juiz do par. A reprodução nominal depende da frota. | sim | não |
| 1939 | DESCARTADAS-SEM-LEITOR | DIVIDA | `api/hora_do_aparelho.py:156` permanece sem leitor de produção, registrado em `bin/esmeril_batida_censo_de_hoje.txt:15`. | não | não |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | DIVIDA | `ponto/services/espelho.py:46,213`, `faltas_de_hoje.py:35`, `ponto/turnos.py:2552,2571` ainda escolhem ativo diretamente. `api/views.py:577,661` grava o tipo decidido por esse último juiz. | sim | não |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | SEM PROVA | `bin/tests/test_import_tardio_contra_o_ar.sh:23` e `bin/import_tardio_contra_o_ar.py:45` dependem do deploy.stamp. Sonda de host comparando laço e execução isolada, com commit capturado, basta. | — | não |
| 1951 | EMPRESA-ID-ISDIGIT | FEITA | `relatorios/views.py:1592` exige isdecimal e isascii antes de int. | — | não |
| 1954 | FICHA-LE-O-CARIMBO | DIVIDA | `colaboradores/services/ficha.py:126` declara a omissão da célula e chama o juiz sem ela. | não | não |
| 1957 | DOIS-DESTINOS-NA-LINHA | DIVIDA | `escala/services/regua_na_lista.py:38` e `ponto/services/esmeril_espelho.py:243` consultam juízes distintos, apresentados em `cadastro_realidade.py:1083`. | não | não |
| 1958 | BUG-LASTRO-VAI-E-VOLTA | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA, `BACKLOG.md:1884`, commit bdfad18f. | — | não |
| 1959 | BUG-LASTRO-CLASSE-2 | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA, `BACKLOG.md:1884`, absorção explícita. | — | não |
| 1962 | GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA | DIVIDA | `bin/gerar_diagrama.py:15` usa saas_core fixo. `test_selo_diagrama_do_codigo.py:47` manda executar esse atalho. | não | não |
| 1964 | DEPLOY-AGENDADO-LISTAR-OCTAL | FEITA | `bin/deploy_agendado.sh:92` força base decimal. | — | não |
| 1968 | CARIMBO-DA-CONVENCAO | FEITA | `fechamento.py:346`, `espelho.py:1392`, `templates/ponto/espelho.html:28`, `pdf_espelho.py:425` publicam fonte por fatia. | — | não |
| 1969 | REGUA-VOLTA-VIGILANTES | FEITA | `core/services/aplicacao_convencao.py:76,94,129` exige motivo novo e grava trilha. Ato de seis trilhas registrado em `PROMPTS.md:1457`. | — | não |
| 1973 | V-FASE-FILA-DONO-DEPENDE-DA-JANELA | ABSORVIDA | V-FASE-DONO-AS-OF, `BACKLOG.md:1976`. | — | não |
| 1975 | V-FASE-FILA-MIUDOS | DIVIDA | `chamados/services/proposta_no_fio.py:70` seleciona apenas a primeira proposta. `cadastro_realidade.py:480` lê aplicabilidade da última lavra. | não | não |
| 1976 | V-FASE-DONO-AS-OF | FEITA | `e6_oraculo.py:174`, `fase_12x36.py:117,151` consultam cobertura histórica e relavram quando necessário. | — | não |
| 1979 | AUDIT-[nome]-0311 | FEITA | Pedido de registro cumprido, incluindo lacunas, em `BACKLOG.md:1979`. | — | não |

**Contagem:** 9 feitas, 3 absorvidas, 8 dívidas (2 dinheiro), 0 mortas, 4 sem prova = 24.

**Dívidas, dinheiro primeiro**

- 1930 — impedir que a grade invalide a pausa reconhecida pelo juiz do par (`escala/utils.py:599`).
- 1941 — migrar os leitores diretos de vínculo ativo, inclusive o juiz de tipo de batida (`ponto/turnos.py:2571`).
- 1917 — retirar os sete sítios sem chamador pela L-111 (`LEIS.md:139`).
- 1939 — dar leitor ao contador ou retirá-lo (`api/hora_do_aparelho.py:156`).
- 1954 — fornecer a célula à ficha do colaborador (`colaboradores/services/ficha.py:129`).
- 1957 — unificar os destinos sugeridos (`cadastro_realidade.py:1083`).
- 1962 — permitir geração do diagrama na cópia (`bin/gerar_diagrama.py:15`).
- 1975 — tratar as propostas sequenciais e a aplicabilidade desatualizada (`proposta_no_fio.py:70`, `cadastro_realidade.py:480`).

## 18/12 17:25 · sessao 9c2dcd4465ca · BO-ROTULO-TERCEIRO-VOCABULARIO · leitura · origem=Code

RESUMO: achado | proximo: devolver ao construtor com escopo reduzido, preservar o C19 e datar a A11 | onde: app/folha/portas_retencao.py:364

## 1. Decidido pela lei L-129 e L-099

**Não há lacuna de lei.** As duas leis respondem a perguntas distintas sobre o mesmo dia.

- **L-129:** quem tem a próxima ação exigível no fio do dia. Colaborador com pergunta devida e alcançável no app tem precedência sobre o admin. `app/docs/LEIS.md:151`
- **L-099:** quem responde pela divergência entre cadastro e realidade. Folga não definida é CADASTRO, inclusive com batidas ímpares, e vai à lista do admin. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:77-110`

A sequência dos cortes confirma essa leitura.

| Corte | Consequência vigente |
|---|---|
| CONCORDE-CLASSE-B | Folga indefinida é CADASTRO antes da paridade. `app/docs/BACKLOG.md:1713` |
| FIO-LE-O-JUIZ-EFEITOS, OS-19 e FIO-EXPORTADA-X-O44 | O agrupamento sob LIMBO deixou de decidir o dono. A mudança geral de encaminhamento das perguntas ficou para JUIZ-DE-DONO-DO-DIA. `app/docs/CORTES.md:498-503` |
| BO-[nome] | Exige oferecer a correção cadastral pelo juiz existente. `app/docs/PROMPTS.md:1662`, `app/docs/BACKLOG.md:1157` |
| F3-MES-MANDA-E-REATA-NA-FILA | O defeito é julgado por vínculo e mês, pela autoridade existente. O reatamento tem universo próprio. `app/docs/PROMPTS.md:1864` |
| E3-FIO-PELA-ESCADA-DO-C17 | Proíbe transformar em admin o dia com pergunta devida pelo colaborador. `app/docs/BACKLOG.md:2658`, `app/docs/CORTES.md:560` |
| E3-V10-QUAL-MAIN e DEGRAU-DONO-E-PORTA | Consolidam a precedência dentro da tarefa do dia. Colab com porta precede admin com porta, seguido de sem porta. `app/docs/CORTES.md:565-567` |
| CORTE-CADERNO-1330-3-DONO-DO-DIA | Mantém a classificação L-099 pelo cadastro e pelas batidas do próprio dia. `app/docs/CORTES.md:648` |

A L-129 substitui a precedência anterior do fio, enquanto a L-099 continua determinando o encaminhamento da divergência cadastral. O corte de 20/11 preserva essa classificação sem revogar a L-129. `app/docs/LEIS.md:124,151`, `app/docs/CORTES.md:648`

### Os dois dias do pedido

| Data | Folha — resumo | Folha — detalhe | Lista do admin |
|---|---|---|---|
| 13/12 | Admin | Admin · Validar no fio | CADASTRO · 13/12 · Plano de Folgas |
| 16/12 | Colab | Colab · Responder no app | CADASTRO · 16/12 · Plano de Folgas |

Fundamento: fios publicados informados em `x_4_medida.txt:1-5` e autoridades de `app/chamados/services/tarefa_do_dia.py:815-846`, `app/docs/LEIS.md:124,151`.

O PRONTO significa que cada data tem o mesmo dono operacional no resumo e no detalhe. Ambas carregam também o aviso cadastral. Essa interpretação cumpre o pedido literal de `x_3_aval.txt:1-3` e a L-129.

**Bloqueio 1 procedente.** O diff fabrica uma porta administrativa depois da resposta do C19 e o teste exige expressamente a divergência entre os dois leitores. `app/folha/portas_retencao.py:364-376`, `app/folha/tests/test_dono_cadastral_do_dia.py:151-164`

## 2. Menor desenho

O fio mora em **`tarefa_do_dia`**, com sua precedência interna em `_portas_da_tarefa` e sua saída publicada por `porta_da_tarefa`. `app/chamados/services/tarefa_do_dia.py:790-846,1198-1222,1264`

A próxima volta precisa de três operações de leitura.

1. **Folha:** `publicacao_da_retencao` conserva o fio, dono e ação recebidos do C19. Acrescenta o aviso cadastral datado pela L-099, usando o defeito do vínculo histórico no mês civil do dia. `app/folha/portas_retencao.py:353-400`, `app/escala/models.py:1388-1397`
2. **Resumo e detalhe:** leem os mesmos registros de `tarefas_retencao`. Para o caso medido, o resumo pode apresentar Admin (1) e Colab (1), com as respectivas ações, e o detalhe identifica o dono de cada data junto ao aviso de cadastro. `app/folha/retrato_folha.py:1074-1127,1173-1197`
3. **Lista admin:** incorpora as datas cadastrais à assinatura de folga existente, com o vínculo, posto e mês civil corretos. O desempate continua em `um_dono_por_dia`, pela L-099. `app/escala/services/cadastro_realidade.py:859-861,1246-1309`

A ação cadastral pode coexistir com a ação exigível do fio. A origem da oferta operacional de Plano de Folgas já existe no C19. `app/chamados/services/tarefa_do_dia.py:775-785,945-950`

## 3. Triagem dos bloqueios 2 a 7

O PRINCÍPIO 7b julga cada achado pela regressão, pelo bug provado no caminho da fatia e pelo cumprimento da entrega obrigatória. `CLAUDE.md:158-170`

| Bloqueio | Procedência e origem | Pouso | [nao verificado]
|---|---|---|
| **2 — Data escondida** | Procedente. A ausência de data já existe na A11 da main. O diff cria C15 com data interna, mas deixa a apresentação sem data e falha no PRONTO. `app/escala/services/cadastro_realidade.py:676-679,1189-1192,1402-1405`, `app/templates/escala/cadastro_x_realidade.html:31` | **Bloqueia.** |
| **3 — C14 + C15** | Procedente. Regressão criada pelo ramo `if publicado`, que pode chegar à remoção da C14 com `dia` ausente ou pertencente à iteração anterior. Há produtor real da C14 e selo de remoção seletiva. `app/escala/services/cadastro_realidade.py:1285-1307`, `app/escala/services/previsto_cego.py:149-156`, `app/escala/tests/test_o143_batida_sem_vinculo.py:485-508` | **Bloqueia.** |
| **4 — Foto antiga vence juiz atual** | Procedente. Regressão do diff. A F6 manda resolver discordâncias temporais consultando o juiz atual. O novo ramo dá preferência à C15 antiga. `app/escala/services/cadastro_realidade.py:1250-1258,1285-1304`, `app/docs/PROMPTS.md:1858` | **Bloqueia.** |
| **5 — Relavra de entregue** | Improcedente como violação do gravado financeiro. A relavra periódica do Retrato já existe na main. `app/config/crons.py:1774-1776`, `app/folha/management/commands/lavrar_retrato_folha.py:60-79` | **Não bloqueia por L-092.** |
| **6 — Substituição de outra causa** | Procedente. O predicado amplo de `espelho_indefinida` já existia no aviso da main. A regressão nova é substituir a ação causal, inclusive a conferência de ausência parcial. `x_2_diff.patch` [anexo], `app/folha/portas_retencao.py:14-30,339-376`, `app/ponto/supra_juiz.py:437-441` | **Bloqueia.** |
| **7 — Ausência de publicação** | Procedente em parte. A falta de encaminhamento datado é preexistente e está medida. O consumidor novo também ignora fotografias antigas que já contêm `avisos_cadastrais`. `x_4_medida.txt:1-5`, `app/escala/services/cadastro_realidade.py:666-683` | **Bloqueia pelo PRONTO** nos dias abrangidos pela entrega. A ocorrência de fotografia inexistente em produção está [nao verificado]. |

### O que a lei protege no bloqueio 5

`RetratoFolha` é uma projeção persistida para permitir a leitura da tela sem recalcular a frota. Seu escritor substitui periodicamente `linhas` e `lavrado_em`, abrangendo as competências anterior e atual. `app/folha/models.py:283-302`, `app/folha/retrato_folha.py:1464-1479`, `app/folha/management/commands/lavrar_retrato_folha.py:77-79`

O gravado financeiro tem disciplina própria. A L-113 altera a L-092, e a regra consolidada protege o `FechamentoMensal` da competência guardada e preserva o conteúdo e hash dos TXT anteriores. `app/docs/LEIS.md:127,160`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:23-45`

A cura pode alterar a apresentação na relavra normal. A igualdade monetária e de hashes após a implantação está [nao verificado].

**Triagem final do diff apresentado: seis bloqueios mantidos, um descartado como bloqueio.** `CLAUDE.md:163-170`

## 4. Contrato da próxima volta

### Sítios

| Sítio | Entrega |
|---|---|
| `app/chamados/services/tarefa_do_dia.py:790-846` | Preservar a precedência L-129 e as ações alcançáveis. |
| `app/folha/portas_retencao.py:316-400` | Publicar a porta recebida e o aviso cadastral correspondente à causa efetiva. |
| `app/folha/retrato_folha.py:580-604,1013-1024,1074-1197` | Resumo, detalhe e união coerentes pelas publicações datadas. |
| `app/escala/services/cadastro_realidade.py:859-861,1188-1192,1246-1350` | A11 datada, cobertura dos dias pertinentes e preservação da F6. |
| `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1402-1405` | Data legível na tela e no PDF. |

### Casos RED pela regra

- **Pergunta pendente no app:** C19, Folha e detalhe dizem Colab. Lista datada diz CADASTRO. Pergunta continua exigível. `app/docs/LEIS.md:124,151`
- **Resposta aguardando validação:** Admin / Validar no fio, com aviso cadastral separado e Plano de Folgas na lista. `app/docs/CORTES.md:567`
- **Terminal, sem âncora ou sem porta:** conservar a resposta publicada pelo C19, inclusive Sem porta ou Sem leitura. `app/chamados/services/tarefa_do_dia.py:775-785,1198-1222`
- **Ímpar com defeito de folga:** CADASTRO na lista. Folga regularizada no mês do vínculo encerra o aviso. `app/ponto/management/commands/e6_oraculo.py:77-110`, `app/escala/models.py:1388-1397`
- **Parcial sem período:** preservar a ação de conferência da ausência. `app/folha/portas_retencao.py:14-18`
- **Vínculo histórico e competência atravessando meses:** datas visíveis no HTML e PDF, com o Plano de Folgas do vínculo e mês corretos. `app/chamados/services/tarefa_do_dia.py:945-950`, `app/escala/views_plano_folgas.py:41-45`
- **C14 corrigida e lavras discordantes:** remoção seletiva da C14 e desempate F6 pelo juiz atual. `app/escala/services/cadastro_realidade.py:1246-1309`
- **Retrato anterior, união e usuário sem edição:** leitura coerente dos campos já publicados e indicação da indisponibilidade da ação. Executar também o lavrador para comprovar a relavra sem alteração dos TXT arquivados e do gravado protegido. `app/folha/retrato_folha.py:1013-1024,1085-1127`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-45`
- **C11:** os candidatos de reatamento continuam obedecendo ao predicado específico do beco. `app/escala/services/cadastro_realidade.py:538-609`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`

Os casos devem passar pelas portas reais de produção no banco de teste. O selo atual precisa deixar de certificar dois donos operacionais para o mesmo dia. `CLAUDE.md:165-167`, `app/folha/tests/test_dono_cadastral_do_dia.py:151-164`

### Destino do saldo

| Achado da fila de x_1 | Destino |
|---|---|
| F1 — Endereço ausente | O leitor C15 pode sair nesta redução. Produtor de publicação singular incompleta [nao verificado]. `app/escala/services/cadastro_realidade.py:671-679` |
| F2 — C11 + C15 | A retirada da C15 elimina a duplicação introduzida. Preservar o universo próprio da C11. `app/escala/services/cadastro_realidade.py:538-609,1076-1082` |
| F3 — Contagens | Contagens novas do dono devem fechar com o universo declarado nesta fatia. Saldo anterior de união de `dias` e `saldo` vai ao ESMERIL, dono ESTRUTURA. `app/folha/retrato_folha.py:1013-1024,1392-1440` |
| F4 — Permissões | Guarda da oferta nova entra no RED. A divergência preexistente entre permissões da lista e do Plano de Folgas fica no ESMERIL, dono ESTRUTURA. `app/escala/views.py:747-767`, `app/escala/views_plano_folgas.py:133-135,180-182` |
| F5 — Entrega parcial | Defeito de folga permanece CADASTRO, com destino administrativo. Efeito financeiro segue K6 e a porta existente da L-113. O saldo de encaminhamento dos retidos fora do TXT fica para medição, dono ESTRUTURA. `app/folha/export.py:668-705`, `app/docs/CORTES.md:686-688` |

A questão geral de encaminhamento de perguntas pela classificação L-099 continua com **JUIZ-DE-DONO-DO-DIA**, obra já registrada. `app/docs/BACKLOG.md:1239`

## 5. MENOS-E-MAIS — A11 basta?

**Sim, ampliada para representar os dias da pendência.** A classe já descreve a escala sem folga cadastrada e oferece o Plano de Folgas. `app/ponto/services/esmeril_espelho.py:26,96-100`, `app/escala/services/cadastro_realidade.py:859-861`

| Competência | Dias com aviso | Dias cuja pessoa já tem A11 | Saldo de cobertura |
|---|---:|---:|---:|
| 12 | 290 | 251 | 39 |
| 11 | 210 | 150 | 60 |
| Total | 500 | 401 | 99 |

Dados e diferenças aritméticas de `x_4_medida.txt:1-5`.

Acrescentar datas apenas às A11 já presentes deixaria 99 dias descobertos. O produtor atual verifica o vínculo do fim da janela e a lavra conserva somente a quantidade de ocorrências. Para representar esses dias, a A11 precisa consumir também os avisos cadastrais datados pertinentes, inclusive de vínculo histórico, e fornecer `data` e `dono_do_dia` à lista existente. `app/ponto/services/esmeril_espelho.py:96-101,234-257`, `app/escala/services/cadastro_realidade.py:1327-1350`

A C15 é dispensável pela MENOS-E-MAIS. O saldo é uma deficiência de encaminhamento e apresentação da classe de cadastro existente. `CLAUDE.md:175-180`

**Próxima volta:** reduzir o diff a esse contrato dentro de BO-ROTULO-TERCEIRO-VOCABULARIO, com zero juiz novo e revisão pelos casos acima. `x_3_aval.txt:1-3`, `CLAUDE.md:169-174`

Leitura estática, sem alteração de arquivos. Execução dos RED, cobertura efetiva depois do deploy e situação de entrega das competências do caso permanecem [nao verificado]. [nao verificado]

_4406 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
