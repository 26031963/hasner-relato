# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 08:24** · publicado em **30/12/2026 08:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 08:24 · sessao 8d0ec02314c4 · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 2 | proximo: devolver ao dono com a sobra real por apurar | onde: app/ponto/turnos.py:1575

**1. Bloqueios anteriores**

- **B4 fechado.** Às 13:00, o mesmo dia permite separar o bloco. O fechamento posterior recupera 08:49–12:30 e a revisão preserva 13:00–16:46. São 221 + 226 = **447 minutos**. `app/ponto/turnos.py:402,1179,1575`
- **B5 continua bloqueando.** 01:00–22:00 = 1.260 min. A saída provisória das 02:00:30 faz o juiz aceitar a continuidade. Ela vira órfã e 04:00 fecha o segundo bloco. Como ambos já estão fechados antes de `rever_apos`, resultam **1.380/0**, quando deveriam resultar **1.260/120**. A variante 02:30 Si permanece vulnerável. `app/ponto/turnos.py:1339,1547,1562,1575`
- **Conserto B5:** consultar o juiz com a saída efetiva de cada bloco, incluindo os fechados antes das passagens posteriores. `app/ponto/turnos.py:1575-1587`

**2. Sobra zero**

- A recontagem reporta 192 dúvidas, distribuídas em 70 + 74 + 42 + 6, contra 1.822 abertos anteriormente. A sobra real está [nao verificado]. `x_6_medida_e_prova.txt:2-7`
- A sonda possui verificações próprias e consegue retornar `SOBRA`. Entretanto, utiliza as batidas, papéis, dias, início da jornada e recusas produzidos pelo próprio código examinado. Também restringe o histórico a 12 dias anteriores à competência. `x_7_sonda.py:17-21,31-42,90-99,115-117`
- **B7 — Falso zero.** Caso reproduzível por leitura: D 07:00 E, 10:00 S, 18:00 E, D+1 06:00 S. Ata de 18:00–06:00 com luz da saída incerta. O código disputa todas as marcas de D e abre também os 180 minutos claros da manhã. A sonda encontra `borda` na recusa e classifica a manhã como V1. `app/ponto/turnos.py:1748-1749,1589`, `x_7_sonda.py:84-85`
- **Conserto B7:** circunscrever a incerteza às marcas efetivamente afetadas e recontar pelo fato bruto, com o histórico integral da porta. `app/ponto/turnos.py:1743,1749,1778`, `app/ponto/calculador/dia_e_pares.py:74`

**3. Cinco pares de x_8**

| Colaborador | Par que deixou de fechar | Julgamento pela regra |
|---|---|---|
| col302 | 28/09 01:04–06:00 | Herança da véspera depende do bloco anterior [nao verificado]. |
| col382 | 26/09 21:25–23:05 | Dúvida na marca ou na ata [nao verificado]. |
| col788 | 30/09 08:05–21:59 | Dúvida nas pontas [nao verificado]. |
| col788 | 01/10 03:48–04:46 | Vão de 5h49min37s e envelope inferior a 26h favorecem a continuidade em 30/09. Exceções [nao verificado]. |
| col868 | 02/10 19:01–03/10 01:08 | Virada compatível com L-085. Disputa efetiva [nao verificado]. |

Faltam tipos gravados, demais batidas, atas, marcos e vínculos para julgar definitivamente os cinco. `app/docs/LEIS.md:119,121,122,155`

**4. Revisão depois do fecho**

- Uma passada em ordem basta se os pares físicos estiverem definitivos e cada dependência for recalculada. A propagação por `rever_apos` alcança o sucessor, inclusive quando este tinha motivo `continua` ou `separa`. Pode mudar seu dia. A seleção atual deixa escapar B5. `app/ponto/turnos.py:1575-1587`
- **B8 — Perda da incerteza do início.** Sem marcos ou ata, D 01:00 E, 20:00 E, 21:00 S, D+1 02:00 E, 04:00 S. O mesmo dia permite fechar 20:00–21:00, mas o código fixa início às 20:00 e atribui os 120 minutos seguintes a D. Se a saída faltante fosse 19:00, o envelope alcançaria 27h e cortaria. Se fosse 05:00, a jornada das 20:00 seria nova. O dia dos 120 minutos permanece incerto. `app/ponto/turnos.py:398-402,1345-1347,1575`
- **Conserto B8:** preservar a incerteza do início mesmo quando o dia do bloco já está determinado, propagando-a quando puder alterar o julgamento seguinte. `app/ponto/turnos.py:1345-1347`

**5. Leitores atuais e prova**

- Por leitura do patch, as mudanças ficam sob `jornada_v3` ou `separadores_v3`. Os parâmetros padrão preservam as respostas. O juiz do vão tem chamadas somente da porta nova e da bateria. `app/ponto/turnos.py:1193,1313,1562,1569,1735`
- A porta nova consulta e imprime. Gravação em banco por essa porta não foi identificada. `app/ponto/calculador/dia_e_pares.py:69-83`, `app/ponto/management/commands/diff_calculador.py:63-75`
- **B9 — Prova obrigatória incompleta.** O dado registra `cura_par1` com falha em `test_registro_por_sitio`. Há correção na allowlist, mas resultado posterior, suíte inteira, desempenho e igualdade da sombra nas quatro competências estão [nao verificado]. Completar a prova exigida no corte. `x_6_medida_e_prova.txt:15`, `app/ponto/tests/test_contract_no_batida_date.py:365`, `x_3_corte.txt:9,15`

**6. Invariantes**

- Repetições idênticas e embaralhamento são neutralizados por PK e ordenação. Recortar o universo de batidas pode mudar o resultado. `app/ponto/calculador/dia_e_pares.py:16-21,37-39`
- O consumo das pontas e a remoção do turno incorporado protegem contra reutilização da mesma marca. Prova universal [nao verificado]. `app/ponto/turnos.py:801-880,1092-1101`

**7. Casos 11 e 29**

- **11 correto.** A saída das 06:00 e a entrada das 12:00 distam seis horas exatas. Os 180 minutos adicionais pertencem a D, preservada a recusa da segunda ata. `app/ponto/tests/test_o280_bateria_da_lei.py:6498`, `app/docs/CORTES.md:3554`
- **29 correto.** A ata incompleta se abstém diante da saída gravada às 04:00. O par 23:00–04:00 fecha 300 minutos em D. `app/ponto/turnos.py:1805-1811`, `app/ponto/tests/test_o280_bateria_da_lei.py:6523`

**8. Tetos e lista**

- Pelo patch fornecido, entram **59 linhas de produto e 40 de teste** (39 da bateria + 1 da allowlist). Dentro do teto. `x_1_volta.patch:1`, `x_4_aval_da_volta.txt:1` [nao verificado]
- Lista 1 — B6: registro literal do corte no pouso, conforme instrução recebida. `app/docs/CORTES.md:3553`, `app/docs/MAPA-JUIZES.md:45`
- Lista 2 — Ampliar a verificação das pontas exatas nos demais casos da bateria. `app/ponto/tests/test_o280_bateria_da_lei.py:6581-6587`

PERGUNTAS DE LEI: 0

## 30/12 08:22 · sessao 84a23d2a6569 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 3 | reduzir | entram 0 de produto e 0 de teste (saldo) | proximo: separar 3f | onde: app/chamados/services/painel.py:238

**DECIDIDO PELA LEI — PRINCÍPIO e ENTRADA-DE-OBRA (5): reduzir | contestável.** Repetem-se a ausência de fala humana e o Pronto incompleto. `CLAUDE.md:166-171,222-233,277-281`.

### 1. Abertura pela equipe — SEGURA

O POST `para=colaborador` recebe a descrição digitada e passa `request.user` como autor. A abertura grava descrição, `aberto_por_user_id` e `pendente_glpi=False`. É escrita humana abrangida por 3c. `app/chamados/views.py:117,157-161,191-192`, `app/chamados/services/abertura.py:182-195`.

A consulta atual exclui justamente essa autoria. `app/chamados/services/painel.py:504-506`.

**Conserto que cabe no teto.** Em `painel.py:505-506`, saem as duas linhas atuais e entram:

```python
        ).filter(Q(contexto_json__aberto_por_user_id__isnull=True) | Q(contexto_json__aberto_por_user_id__gt=0)).exclude(descricao='').order_by('colaborador_id', '-criado_em', '-pk').distinct('colaborador_id')
        .values('criado_em', 'pk', conteudo=F('descricao'), autor_tipo=Case(When(contexto_json__aberto_por_user_id__isnull=True, then=Value('colaborador')), default=Value('dp_rh')), cid=F('colaborador_id'), fonte=Value(0)))
```

O R6 usa autor nulo para representar abertura da equipe. Trocar `None` por `self.gestor.pk` nessa abertura, na linha 156, e trocar o `None` esperado na posição de b por `('Aberto pela equipe', 'dp_rh')`, na linha 165. Saem duas linhas, entram duas. `app/chamados/tests/test_central_rapida.py:156,165`.

Saldo físico zero. Execução da consulta, RED e numstat dos testes [nao verificado]. Na redução para 3f, esse conserto fica na LISTA. [nao verificado]

### 2. Abertura pelo colaborador no site — SEGURA

A descrição digitada nasce em `ChamadoColaborador.descricao`. O modal a exibe como mensagem, com autor e hora. A pílula consulta exclusivamente followups. `app/chamados/services/abertura.py:47-66`, `app/templates/chamados/partials/modal_fio.html:500-509`, `app/chamados/services/painel.py:238-242`.

**Censo da prova de leitura existente:**

| Campo ou trilha | O que efetivamente prova |
|---|---|
| `lido_dp_em` | Leitura do followup existente. `app/chamados/models.py:1902`, `app/chamados/services/nota.py:131-138` |
| Modal aberto | Carimba somente followups. `app/chamados/views.py:1038-1040` |
| Resolver | Recibo dos IDs dos followups exibidos. `app/chamados/views_resolver.py:608-615` |
| Atribuição | Ato de assumir ou liberar responsabilidade. `app/chamados/views.py:1188-1199` |
| Resposta da equipe | Envio de resposta. `app/chamados/services/acoes_chamado.py:349-359` |
| Situação | Transição de estado. `app/chamados/models.py:330-333` |
| `fio_aberto` | Abertura pelo próprio colaborador. `app/chamados/views.py:626-652` |
| Log de acesso | Registro de requisição, com retenção prevista de sete dias. `app/gunicorn.conf.py:48-56` |

**Não existe carimbo persistente da leitura da descrição demonstrado pelas portas examinadas.** Um chamado web sem followup pode passar pelo modal e conservar exatamente o mesmo estado de leitura. `app/chamados/views.py:1040`, `app/chamados/services/nota.py:131-138`.

Eventuais acessos históricos da equipe no log [nao verificado]. Não há consulta existente capaz de distinguir integralmente as descrições lidas das não lidas.

O aval 3c/3d exige a marca de leitura dessa fala. O número menor que 274 decorre das exclusões autorizadas pelo próprio aval, conforme o recorte implementado em `app/chamados/services/painel.py:239-240`.

**Decisão — LISTA.** É necessária uma marca no contexto da abertura, pela porta canônica `renovar_contexto`, consumida pela mesma consulta que alimenta pílula, recorte e ponto. `app/chamados/services/contexto.py:82-104`, `app/chamados/services/painel.py:242,350,518`. Tratamento histórico correto e encaixe integral no teto [nao verificado].

A sonda citada em x_3 informa 137 pessoas afetadas e 38 sem outra fala viva. Quantas tiveram a descrição efetivamente lida [nao verificado].

### 3. Ensaio descartável — SEGURA pelo Pronto

As três correções de x_1 são necessárias, mas insuficientes. No x_6 fornecido:

- A seta precisa comparar `dois['msg']` com o valor esperado independente.
- O ensaio da abertura web deve consultar `verbo='mensagens'` e exigir `True` para `nao_lido`.
- A fotografia precisa produzir e conferir `alvo_visivel` na captura efetiva. A asserção isolada carece desse produtor.

As seis fotos efetivas, seus conteúdos e os tempos comparáveis anteriores [nao verificado]. O PRINCÍPIO segura entrega obrigatória sem Pronto cumprido. `CLAUDE.md:166-171`.

**Decisão — LISTA para a fatia completa.** Correções no ensaio descartável consomem zero linhas do teste que sobe. Para 3f, aproveitar a conferência browser de abertura explícita e ausência de abertura automática. `app/chamados/tests/test_smoke_central_limpa.py:111-134,161`.

### 4. Números e leitores

- A correção de autoria muda a última mensagem exibida. A leitura da abertura web muda Mensagens, seu recorte e o ponto da linha, todos derivados de `pessoas_nao_lidas`. `app/chamados/services/painel.py:238-242,349-350,518-519`.
- O JSON do placar e a lavra também recebem Mensagens. `app/chamados/views.py:1003-1023`, `app/core/management/commands/lavrar_badge_navbar.py:40-42,93-94`.
- O balão administrativo continua derivado de Validar + Decidir. A Inteligência lê `na_fila`. O aplicativo do titular lê mensagens DP/RH em followups. `app/chamados/services/verbos.py:20-26`, `app/inteligencia/views.py:119-121`, `app/chamados/services/pergunta_no_app.py:134-149`.
- A retirada da abertura automática preserva mensagens ainda não lidas, evitando o carimbo involuntário. `app/chamados/views.py:1038-1040`.

### 5. Menor pouso independente [nao verificado]

| Recorte | O que Ronald perde |
|---|---|
| Sem Última mensagem | Texto, autoria, hora, negrito e ponto. Mensagens continua com o bloqueio 2. `app/chamados/services/painel.py:238-242,519` |
| Sem pílula Mensagens | Contagem e seleção dos colaboradores por ler. O negrito da abertura web continua incorreto. `app/chamados/services/painel.py:518` |
| **Somente 3f** | Adia 3a–3e e 3g. Entrega a proteção contra leitura involuntária. `app/templates/chamados/painel_gestao.html:437-453` |

**Escolho 3f.** Retirar o fallback da primeira linha e preservar os destinos explícitos e a guarda `so_filtro`. Certificação isolada [nao verificado]. `app/templates/chamados/painel_gestao.html:437-453`, `CLAUDE.md:277-281`.

PERGUNTAS DE LEI: 0

## 30/12 08:21 · sessao e1173f1f73d3 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | A | seguram 2 | proximo: reduzir a peça e repetir a prova | onde: app/templates/ponto/bater_ponto_v2.html:370

**1. Julgamento pelo LAÇO**

- x_2: «A página vencida pode absorver um toque verdadeiro». x_1: «O pedido de recarga é descartado». Mesma classe de regressão, com risco à integridade da batida. `app/static/pwa.js:42,431`, `app/api/views.py:554–603`.
- Impacto potencial de 55 colaboradores, 43 exclusivamente pelo site, conforme anexo x_4. Afetados efetivos, dias e minutos por competência [nao verificado]. `app/docs/BACKLOG.md:2835`.
- **DECIDIDO PELA LEI CLAUDE.md:166–174,231–233: REDUZIR (A) | contestavel.** As três primeiras curas são independentes da coordenação da recarga.

**2. Regressões eliminadas pelo corte**

- Desaparece o descarte deliberado da recarga durante o envio, que permitia conservar o tipo vencido após uma recusa. `app/templates/ponto/bater_ponto_v2.html:370–378,427`.
- Desaparece a recarga adiada até `online`, concorrente com a sincronização da fila e capaz de perder a selfie escolhida. `app/static/pwa.js:127–179,320,431`.
- B ainda descartaria eventos durante `_enviando`, conservando o primeiro bloqueio mesmo com rede. C exigiria coordenar fila, foto e atualização do tipo. `app/static/pwa.js:42,431`, `app/api/views.py:554–603`.
- Volta o comportamento anterior de recarga imediata, inclusive o risco de interromper envio ou perder selfie. `app/static/pwa.js:42,431`, `app/templates/ponto/bater_ponto_v2.html:370–374`, lados removidos do anexo x_5. Esse defeito antigo segue para a lista.

**3. Corte literal de produto**

- `app/static/pwa.js:42` restaura `if (_recarregou) return;`.
- `app/static/pwa.js:431` restaura `window.addEventListener('pageshow', function(e){ if(e.persisted){ location.reload(); } });`.
- São as únicas duas alterações desse arquivo no anexo x_5. Identidade byte a byte com produção [nao verificado].
- `app/templates/ponto/bater_ponto_v2.html:147` apaga `window.batidaEmCurso = () => _enviando;`.
- Na linha 370 apaga integralmente `function recarregarComRede(){if(_enviando)return; if(navigator.onLine)location.reload(); else window.addEventListener('online',recarregarComRede,{once:true});}`.
- Na linha 371 restaura `window.addEventListener('pageshow',function(e){if(e.persisted)location.reload();});`.
- Na linha 373 restaura `if(document.visibilityState==='visible'){if(Date.now()-_vistoEm>300000)location.reload();}`.

**4. Corte literal dos testes** — `app/ponto/tests/test_camera_alternativa_previa.py`

- DIRETA: apagar `function volta(){...}` (171–174), `volta(); await new Promise(function (r) { setTimeout(r, 150); });` (187) e o adiantamento de relógio (182).
- Trocar `R.em_curso = [hero.disabled, window.batidaEmCurso()]; soltar();` por `R.em_curso = hero.disabled; soltar();` (188).
- Trocar `R.avisos = avisos; R.livre = [hero.disabled, window.batidaEmCurso()]; guarda(); volta();` por `R.avisos = avisos; R.livre = hero.disabled; fim();` (193).
- Retirar `sessionStorage`, `cargas`, `guarda()` e a condição de segunda carga. Iniciar `R = {envios:[]}` e esperar `'em_curso': True, 'livre': False`, conservando os dois POSTs e avisos (151–152,168,180,293–294).
- VOLTA: apagar a sequência de desconexão/reconexão das linhas 226–227 e concluir com `fim();`. Retirar `sessionStorage`, `cargas`, `guarda()`, `sem_rede` e `so_pwa`. Conservar os dois POSTs com a selfie e o relógio adiantado para vencer o GPS (204–224,296–303).
- Renomear o segundo teste para `test_o_toque_leva_a_selfie_escolhida_e_descarta_o_gps_vencido`. Retirar `FALSO` e usar `renderiza(html, ...)` nos dois testes (233,290,302). O renderizador já desativa o SW real. `app/core/tests/test_smoke_chromium.py:62,128–129`.
- Retirar as menções à recarga das docstrings e os mutantes exclusivos dessa parte, B3–B6 e B14–B15 conforme os laudos. Âncoras individuais dos mutantes [nao verificado].

**5. Independência e L-111**

- **(1) Sem selfie:** o POST segue com foto opcional, a API marca `foto_ausente` e encaminha à disputa de supervisão. `app/templates/ponto/bater_ponto_v2.html:384–393`, `app/api/views.py:462–478,768–779`, `app/chamados/services/disputa_emissao.py:622–647`.
- **(2) Câmera e GPS:** permanecem os limites de 3 s, 1,5 s, 10 s e 12 s. A selfie escolhida conserva prioridade pelo encerramento do vídeo e pelo retorno de `_fotoBlob`. A posição vencida é limpa quando a renovação falha. `app/templates/ponto/bater_ponto_v2.html:267,299–344`.
- **(3) Botão:** permanece a guarda interna `_enviando`, com liberação no `finally` e reabilitação nos erros concluídos. Promessas que nunca resolvem continuam no saldo. `app/templates/ponto/bater_ponto_v2.html:378–427`.
- Botão e foto independem de `window.batidaEmCurso`. Retirados seus consumidores e `recarregarComRede`, nenhum auxiliar de produção desse corte fica órfão. Retirar também o dispensável `return true;` de `garantirRequisitos` (345). `app/docs/LEIS.md:139`.
- Os dois bloqueios perdem seu caminho introduzido pela peça reduzida. Prova do recorte, suíte integral, leitura final e igualdade com o ar [nao verificado]. `CLAUDE.md:175–177`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 08:19 · sessao 4a90c16b011f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | proximo: fechar a trava da mudança de empresa e conferir o teto do servidor | onde: app/colaboradores/services/colaborador.py:126

## (1) LEITORES

O desenho reduzido de x_4 procede, com quatro pontos adicionais de atenção: crédito das perguntas, resgate por ciclo, projeção da Resolver e concorrência com mudança de empresa. `app/chamados/services/raiox.py:160`, `app/chamados/services/arquivo.py:191`, `app/chamados/services/lista_resolver_lavrada.py:367`, `app/colaboradores/services/colaborador.py:126`.

### Censo das fontes que precisam conhecer o arquivo mensal

| Leitor | Ponto de entrada da guarda |
|---|---|
| Nascimento por `abrir` | Instância nascente, antes da inserção. `app/chamados/models.py:1060` |
| Nascimento por `criar` | Mesma guarda sobre a instância nascente. `app/chamados/models.py:1177` |
| Renascimento | Herda a guarda de `reabrir`. `app/chamados/models.py:1121` |
| Reabertura | `recusa_da_reabertura`, inclusive para consultas prévias. `app/chamados/models.py:1419` |
| Nascimento de pergunta | `_nascer`, depois de determinar o dia do turno. `app/chamados/models.py:3555` |
| Pergunta viva avulsa | C20, consultado pelo C6. `app/chamados/juizes.py:1119`, `:1632` |
| Pergunta viva em lote | `tranca_da_consulta` precisa transportar a identidade da pergunta. `app/chamados/juizes.py:1335`, `:1356` |
| C6 com carga | `CargaDaVida.trancada` hoje conhece somente o par colaborador/dia. Precisa distinguir resgate individual. `app/chamados/services/carga_pergunta_viva.py:145` |
| Resposta sem veredito | Herda C20. `app/chamados/models.py:2145` |
| Resposta simultânea | Web e API já reconsultam C6 sob trava. `app/chamados/services/disputa_emissao.py:1733` |
| Tarefa do dia | Precisa receber o silêncio mensal sem perder a exceção individual. `app/chamados/services/tarefa_do_dia.py:239`, `:551` |
| Crédito para Validar/Cobrar/Decidir | Precisa excluir perguntas arquivadas de chamados mistos. `app/chamados/services/raiox.py:72`, `:160` |
| Lista do colaborador | Precisa reconhecer a via de arquivo mensal para mandar o chamado ao histórico. `app/chamados/services/janela_colab.py:77`, `:135` |
| Gaveta Arquivados | Acrescentar a via mensal e a possibilidade de devolução. `app/chamados/views_arquivar.py:184`, `:203` |
| Projeção lavrada da Resolver | Publicar aviso pelo alcance da competência após cada ato mensal. `app/chamados/services/lista_resolver_lavrada.py:367` |

**Achado nas pílulas:** `creditos_perguntas` normalmente lê `q_vivas`, que deliberadamente contém mais perguntas que o C6. Um chamado preservado por pergunta de mês novo pode continuar recebendo crédito de uma resposta do mês arquivado. A correção pertence a essa fonte comum. `app/chamados/models.py:4261`, `app/chamados/services/raiox.py:160`.

### Leitores de x_3 que herdam a correção

- Central, lista detalhada, mensagens e contagens de trabalho. A fonte exclui chamados encerrados pelo estado. `app/chamados/services/painel.py:135`, `:158`, `:235`
- Alertas do colaborador, aplicativo e validação em lote. Consultam C6. `app/chamados/services/pergunta_no_app.py:49`, `app/chamados/services/aviso_pendencia.py:7`, `app/chamados/juizes.py:1998`
- Conversa, cobrança e perguntas do caso da Resolver. Consultam a vitalidade existente. `app/chamados/services/fio.py:465`, `app/chamados/services/cobranca.py:243`, `app/chamados/services/resolver_caso.py:57`
- Gestão de campo, painel operacional, emergências, ficha, mensageria e SLA. Consultam `qs_vivos` ou `qs_na_fila`. `app/core/views_gestao_campo.py:175`, `app/core/services/painel_op.py:110`, `app/core/views.py:212`, `app/colaboradores/services/ficha.py:154`, `app/api/views_mensageria.py:406`, `app/chamados/services/sla.py:62`
- Barra superior e placar lavrado. A próxima lavra herda a partição correta. A atualização imediata precisa passar pelo escritor existente. `app/core/management/commands/lavrar_badge_navbar.py:63`, `:92`
- Calendário e portas financeiras que consultam `acervo=True` precisam conservar a resposta da tranca financeira. `app/colaboradores/services/calendario.py:233`, `app/ponto/services/veredito_celula.py:283`

O fechamento integral dos chamadores indiretos e aliases permanece [nao verificado].

## (2) ESCRITORES

**Tabela proposta:** `CompetenciaArquivada`.

- `empresa` FK, `mes`, `ano`, `arquivado_em` anulável. Unicidade `(empresa, mes, ano)`. Linha ativa quando `arquivado_em` estiver preenchido. Migration vazia quanto aos registros. Desenho proposto a partir de `app/ponto/services/fechamento.py:1785`.
- A autoria e os ciclos anteriores ficam em `LogAuditoria`. Devolver limpa o instante vigente e conserva a linha. `app/core/observ.py:94`, `app/core/models.py:349`
- Escritor único proposto: `operar_arquivo(empresa_id, mes, ano, *, acao, autor, aplicar=False)`, em `competencia_trancada.py`, reutilizando o seletor existente. `app/chamados/services/competencia_trancada.py:66`, `:188`
- `aplicar=False` entrega a prévia, IDs dos chamados, pessoas distintas e pessoas com mensagem não lida. A confirmação repete a seleção sob trava. `app/chamados/services/competencia_trancada.py:101`, `app/chamados/services/painel.py:238`
- Via própria `VIA_COMPETENCIA_ARQUIVO = 'competencia_arquivo'`, registrada em `VIAS_ENCERRAMENTO`. Cabe no campo de 20 caracteres. `app/chamados/catalogo/motor.py:92`, `app/chamados/models.py:68`
- Porta proposta `encerrar_por_competencia_arquivo(self)`, compartilhando o corpo do encerramento da tranca e `_gravar_estado`. `app/chamados/models.py:1848`, `:233`
- Reutilizar a seleção pelo C14, exceções cadastrais, `cartorio.calado`, `transicionar_com_pauta`, nota, trilha e fechamento da disputa sob conferência. `app/chamados/services/competencia_trancada.py:105`, `:112`, `:204`, `:221`
- A disputa precisa reconhecer o motivo mensal na sua porta existente e conferir a autorização correspondente. `app/chamados/models.py:2030`, `:2206`, `:2258`
- A vassoura S128 precisa reconhecer a nova via nos seus dois pontos de exclusão para evitar carimbo de resolução sobre perguntas arquivadas. `app/chamados/services/disputa_emissao.py:2231`, `:2314`
- Trilha obrigatória com `evento(..., estrito=True)`, na transação do ato. O padrão atual de `evento` admite falha da trilha. `app/core/observ.py:94`, `:108`

### Ordem das travas

Proposta para a operação mensal:

1. Serializar a empresa e o estado mensal, inclusive na primeira criação da linha.
2. Travar todos os colaboradores do alcance por PK crescente.
3. Reler cadastro, empresa, competência e seleção.
4. Travar disputas, chamados e perguntas pela porta única, respeitando essa ordem.
5. Gravar estado, encerramentos e trilha, confirmando tudo junto.

Fundamento da ordem Empresa → Colaborador → Disputa → Chamado → Pergunta: `app/folha/export.py:655`, `app/chamados/models.py:3259`, `:3308`.

O conflito com nascimento, resposta e reabertura de colaboradores já selecionados fica coberto pela trava do colaborador. `app/chamados/models.py:997`, `:1560`, `:3521`, `app/chamados/services/disputa_emissao.py:1698`.

**Limite concreto:** há transferência que escreve a empresa do colaborador, e a porta genérica de gravação só exige a trava própria em determinados casos. A serialização completa da entrada e saída do universo mensal ainda precisa ser demonstrada. `app/colaboradores/views.py:1690`, `app/colaboradores/services/colaborador.py:126`.

## (3) A GUARDA ÚNICA

Ampliar C20 com uma leitura mensal em lote que receba `(colaborador, dia_do_turno, chamado)` e permita consulta apenas do dia. O resultado distingue arquivo vigente, toque posterior e resgate individual. `app/chamados/juizes.py:1153`, `:1405`.

- Chamados consultam C14, respeitando cadastro, rescisão e fato mais recente. Para nascente sem PK, C14 precisa evitar consultar perguntas de disputas sem chamado. `app/chamados/catalogo/modulos.py:290`, `app/chamados/juizes.py:2670`, `:2678`
- `abrir`, `criar` e `recusa_da_reabertura` perguntam essa mesma autoridade. Renascimento chega pela última. `app/chamados/models.py:1060`, `:1177`, `:1121`, `:1419`
- `_nascer` pergunta depois de `_dia_fato`, antes de criar ou costurar. Conversa sem dia de turno permanece fora do arquivo mensal. `app/chamados/models.py:3555`, `:3573`
- A guarda de emissão mensal é adicional ao horizonte aprovado. A correção de outubro já existe e protege a emissão automática abaixo de setembro de 2026. `app/chamados/reconciliador.py:1025`, `:1056`, `app/ponto/services/cartorio.py:328`
- Cobrar este dia já grava o toque antes de provocar emissão. Reaproveitar esse fato e exigir que seja posterior ao arquivamento vigente. `app/chamados/services/cobrar_dia.py:31`, `:40`

O aval para limpar os 166 pelo comando existente consta de x_1. O resultado da limpeza permanece [nao verificado].

## (4) DEVOLUÇÕES

| Ato | Efeito proposto |
|---|---|
| Devolver mês | Retirar o silêncio mensal e reabrir pelos gates existentes o que ainda estiver devido. `app/chamados/services/competencia_trancada.py:264`, `app/chamados/models.py:1468` |
| Devolver chamado | Trilha específica por PK e pelo ciclo mensal vigente. Liberar somente as perguntas cujo chamado de destino efetivo seja esse. `app/chamados/services/fio.py:98`, `app/chamados/views_arquivar.py:80` |
| Mexer num dia | Reconhecer toque humano posterior para aquele colaborador e dia. `app/chamados/juizes.py:1443`, `app/chamados/services/cobrar_dia.py:31` |

**Resgate:** o `resgatado_em` existente conserva o primeiro carimbo. O novo ciclo precisa consultar a trilha específica do último resgate mensal. O desarquivamento atual, se reaproveitado literalmente, libera todo o dia. `app/chamados/services/arquivo.py:191`, `app/chamados/juizes.py:1528`.

**Dois silêncios coexistentes:** a reabertura financeira e a devolução mensal precisam compartilhar a seleção de retorno quando ambos os silêncios cessarem. Caso contrário, o chamado pode ficar preso pela via que perdeu sua autoridade primeiro. `app/chamados/services/competencia_trancada.py:281`, `app/ponto/services/fechamento.py:1817`.

A disputa fechada pelo arquivo precisa voltar pela porta existente quando recuperar pergunta viva. A ressuscitação atual só reabre disputa quando efetivamente descarimba perguntas. `app/chamados/models.py:1799`, `:2693`.

## (5) MATRIZ PARA O TESTE VERMELHO [nao verificado]

Resultados esperados de construção [nao verificado].

| Cadastro | Ato | Resposta esperada |
|---|---|---|
| Corte 21, 30/12/26 | Arquivar 01/27 | 0 atos (a). `app/ponto/janelas.py:72` |
| Mesmo cadastro | Arquivar 12/26 | 0 atos (a). `app/ponto/janelas.py:78` |
| Corte 21, 01/01/27 | Arquivar 11/26 | 1 arquivo (a). `app/ponto/janelas.py:36` |
| Em 15/12, cortes 10 e 21 | Arquivar 11/26 | 1 aceita, 1 recusa (a). `app/ponto/janelas.py:48` |
| 3 chamados, 2 pessoas, 1 não lida | Prévia | 3, 2, 1 (c). `app/chamados/services/painel.py:238` |
| Cadastro, rescisão, misto e antigo | Arquivar | 3 ficam, 1 sai (d). `app/chamados/services/competencia_trancada.py:105` |
| Mês já arquivado | Arquivar novamente | 0 novas ações e trilhas efetivas (f). `app/chamados/services/competencia_trancada.py:188` |
| 2 usuários simultâneos | Arquivar | 1 ciclo, 1 trilha (f). `app/chamados/models.py:3259` |
| 1 pergunta pendente | Resposta simultânea | 1 resposta preservada ou 1 recusa; 0 respostas perdidas (f). `app/chamados/services/disputa_emissao.py:1733` |
| Mês arquivado | `abrir`, `criar`, renascer, `_nascer` | 0 novas emissões (d). `app/chamados/models.py:1060`, `:3496` |
| 2 chamados no mesmo dia | Devolver 1 | 1 volta, 1 calado (d). `app/chamados/juizes.py:1528` |
| Mês ativo, dois dias vizinhos | Tocar 1 dia | 1 dia liberado, 1 calado (d). `app/chamados/juizes.py:1405` |
| Arquivado, devolvido, arquivado | Repetir ciclo | 3 trilhas, resgate anterior vencido (f). `app/core/observ.py:94` |
| Mês aprovado | Arquivar e devolver | 0 alterações financeiras (b,e). `app/ponto/services/cartorio.py:122` |
| Mês trancado e arquivado | Devolver arquivo | 0 liberações pela tranca vigente (e). `app/ponto/services/fechamento.py:1849` |
| Mês trancado e arquivado | Reabrir financeiramente, depois devolver arquivo | 0 liberações antes da devolução, 1 retorno elegível depois (e). `app/ponto/services/fechamento.py:1827` |

## (6) MIGRATION

**0065**, dependente de `0064_origem_mensagem_dp`. Apenas criação da tabela, unicidade e acréscimo da escolha de motivo de fechamento da disputa. Sem migração de dados. `app/chamados/migrations/0064_origem_mensagem_dp.py:5`, `app/chamados/models.py:2053`.

## (7) CONTRATOS QUE ENUMERAM

| Selo | Cadastro ou exigência |
|---|---|
| `app/core/tests/test_censo_escritas.py:312`, `:353` | Modelo em `core/portas.py:73`, escritor em `:256`. O teste confere a validade dos registrados. |
| `app/core/tests/test_selo_mapa_contrato.py:41` | Inscrição da nova porta com `@bolha`, `@entra`, `@sai`, `@invariante`. Formato em `app/core/mapa/contrato.py:15`. |
| `bin/tests/test_mapa_juizes.sh:53` | Autoridade registrada precisa constar do mapa. C20 em `app/core/juizes.py:315`, `app/docs/MAPA-JUIZES.md:113`. |
| `app/chamados/tests/test_contract_juiz_chamado.py:43` | Impede segundo juiz respondendo pela mesma pergunta. |
| `app/chamados/tests/test_contract_status_nucleo.py:49` | Nova via em `app/chamados/catalogo/motor.py:93`. |
| `app/chamados/tests/test_selo_status_so_pelas_portas.py:340` | Escrita permanece dentro das portas existentes e do núcleo. |
| `app/chamados/tests/test_o261_veto_na_porta.py:300` | Eventual novo chamador de `reabrir(humano=True)` precisa entrar em `REABRE_HUMANO`, linha 60. |
| `app/core/tests/test_contract_import_local_resolve.py:59` | Todo símbolo importado localmente precisa existir. |
| `bin/tests/test_atomicidade_da_porta.sh:28` | `select_for_update` dentro de `atomic`. |
| `app/chamados/tests/test_e1_v7_catracas.py:387` | Trava das quatro entidades exclusivamente em `trava_na_ordem`. |
| `app/chamados/tests/test_f4_catalogo.py:33` | Se nascer módulo de origem, deve constar de `catalogo/modulos.py`. O desenho reaproveita os módulos atuais. |
| `bin/tests/test_inventario_pessoal_no_commit.sh:46` | Campos pessoais precisam constar de `bin/sombra_regras_pessoais.py:192`. Os quatro campos propostos não casam com o padrão atual. |
| `app/chamados/tests/test_e2_tarefa_do_dia.py:1333` | A tarefa consulta o juiz, sem leitura direta do estado mensal. |
| `app/chamados/tests/test_e4b_classe_e_memoria.py:71` | Atualizar o caso que prende a exclusão da vassoura S128. |

## (8) ARQUIVOS E TETO

Distribuição proposta do orçamento de produto, ainda [nao verificado].

| Arquivo | Linhas |
|---|---:|
| `app/chamados/models.py:1848` | 50 |
| `app/chamados/juizes.py:1153` | 50 |
| `app/chamados/services/competencia_trancada.py:66` | 65 |
| `app/chamados/services/carga_pergunta_viva.py:145` | 8 |
| `app/chamados/services/tarefa_do_dia.py:551` | 14 |
| `app/chamados/services/raiox.py:160` | 8 |
| `app/chamados/services/disputa_emissao.py:2314` | 4 |
| `app/chamados/views_arquivar.py:80` | 10 |
| `app/chamados/services/janela_colab.py:77` | 3 |
| `app/core/portas.py:256` | 2 |
| `app/core/juizes.py:164` | 1 |
| `app/docs/MAPA-JUIZES.md:113` | 1 |
| `app/chamados/migrations/0065_competencia_arquivada.py` | 23 |
| `app/colaboradores/services/colaborador.py:126` | 19 |
| `app/ponto/services/cluster_espurio.py:144` | 2 |
| **Total** | **260** |

Orçamento de testes proposto [nao verificado]. [nao verificado]

| Arquivo | Linhas |
|---|---:|
| `app/chamados/tests/test_arquivo_competencia.py` | 180 |
| `app/chamados/tests/test_arquivo_competencia_corrida.py` | 70 |
| `app/chamados/tests/test_o261_veto_na_porta.py:60` | 4 |
| `app/chamados/tests/test_e4b_classe_e_memoria.py:71` | 6 |
| `app/chamados/tests/test_c7_red_minimos.py:330` | 10 |
| `app/chamados/tests/test_e2_tarefa_do_dia.py:1333` | 20 |
| `app/chamados/tests/test_porta_arquivo_silencio.py:1` | 10 |
| `app/core/tests/test_censo_escritas.py:353` | 10 |
| `app/chamados/tests/test_porta_chamado_e3.py:175` | 10 |
| **Total** | **320** |

Se faltar espaço, cortar primeiro a cura geral da tranca, a reforma da Pauta e as alterações repetidas nos consumidores. Deixar a apresentação da busca para a segunda parte. `app/chamados/reconciliador.py:1056`, `app/chamados/services/competencia_trancada.py:241`, `app/chamados/views_arquivar.py:173`.

A conta é uma alocação de teto. O código disponível ainda não demonstra que a serialização completa do universo cabe nas 19 linhas reservadas. [nao verificado]

## (9) JUIZ NOVO

**Nenhum.** Ampliar C20 para o silêncio do atendimento, utilizando C14 para a competência do chamado e C6 para a vitalidade. A autoridade financeira continua em K4/K7. `app/core/juizes.py:301`, `:309`, `:315`, `:342`, `:354`.

As duas questões de alcance foram resolvidas em x_4. Resta fechar o desenho técnico de concorrência dentro do teto.

PERGUNTAS DE LEI: 0

## 30/12 08:16 · sessao c204479850b6 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 7 | proximo: corrigir a coordenação da recarga e repetir a prova | onde: app/templates/ponto/bater_ponto_v2.html:370

## 1. Segunda leitura

- **B1 — CURADO.** A câmera tardia encerra suas trilhas quando já existe selfie. O `change` também esconde o vídeo e restaura a prévia. `app/templates/ponto/bater_ponto_v2.html:266–269,299–311`
- **B2 — FALTA.** A reconexão recupera a página ociosa, mas continua descartando pedidos de recarga durante o envio. `app/templates/ponto/bater_ponto_v2.html:370,427`, `app/static/pwa.js:42,431`
- **B3 — DIFERE: concordo com a LISTA.** A ativação forçada é comportamento anterior à peça. O PRINCÍPIO permite levar achados fora do marco ao saldo. `app/static/sw.js:14,23`, `CLAUDE.md:166–174`. Pouso fora da troca de turno [nao verificado].
- **B4 — CURADO.** Fracassadas as duas tentativas de renovação, coordenadas, precisão e instante são limpos. `app/templates/ponto/bater_ponto_v2.html:339–344,384–391`

## 2. Bloqueios e consertos

**1 — B2 permanece. Mesma classe sim.** Página vencida, toque iniciado sem rede, conexão recuperada durante a pergunta ou captura. O pedido de recarga é descartado. Após recusa ou erro, o botão volta com o tipo antigo. Outro toque verdadeiro pode cair no dedup anterior à autoridade do tipo. `app/templates/ponto/bater_ponto_v2.html:370–402,427`, `app/api/views.py:554–603`

Conserto literal proposto em `app/templates/ponto/bater_ponto_v2.html:370,427`, integrado ao segundo bloqueio:

```javascript
var _recargaPendente=false;
function pedirRecarga(){_recargaPendente=true; tentarRecarga();}
function tentarRecarga(){
  if(!_recargaPendente || _enviando || !navigator.onLine ||
     window.filaEmCurso?.() || _fotoBlob) return;
  _recargaPendente=false; location.reload();
}
```

Encaminhar as três portas a `pedirRecarga()` e consumir a pendência no `finally`. O toque iniciado com tipo vencido também precisa de prova de atualização do estado antes do POST, preservando a selfie. Cura completa [nao verificado].

**2 — FALTA: recarga concorrente com a fila e perda de selfie.** O evento `online` inicia a sincronização e permite recarga imediatamente. `_enviando` protege somente `v2Confirmar`. A selfie escolhida está em memória e o sincronizador possui POST e remoção do IndexedDB assíncronos. A nova recarga pode descartar a foto ou interromper a sincronização. `app/static/pwa.js:127–179,320,431`, `app/templates/ponto/bater_ponto_v2.html:146–147,301`

Conserto literal proposto em `app/static/pwa.js:127,320,431`:

```javascript
let _sync=null;
window.filaEmCurso=()=>!!_sync;
function sincronizarBatidas(){
  return _sync ||= sincronizarPendentes().finally(()=>{
    _sync=null; window.tentarRecargaBatida?.();
  });
}
```

Renomear o corpo existente para `sincronizarPendentes`, expor `tentarRecargaBatida` e centralizar a retomada após sincronização. A pendência com selfie exige atualização do estado preservando a foto. Cura completa [nao verificado].

Nas demais telas, conservar o `pageshow` anterior. O novo adiamento global pode recarregar depois de o usuário retomar o preenchimento de um formulário. `app/static/pwa.js:431`, `app/templates/base.html:20`, `app/templates/ponto/bater_ponto.html:237`

**Laço de recarga:** não identificado. Os ouvintes de reconexão são `once:true`, `pageshow` exige `persisted` e `_vistoEm` é reinicializado. Navegador físico [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:369–374`, `app/static/pwa.js:431`

## 3. Câmera e GPS

- **CURADO quanto ao cancelamento do seletor.** Sem arquivo, o `change` retorna antes de desligar a câmera. Após escolher uma selfie, é possível refazê-la pelo quadro. Cancelar a substituição conserva a foto anterior. `app/templates/ponto/bater_ponto_v2.html:264,299–305`
- **DIFERE quanto à supervisão.** O servidor aceita GPS vazio, converte-o em `None` e, havendo posto, cria alerta `sem_gps` e chamado para supervisão. `app/api/views.py:461,679–686,791–796`, `app/ponto/registro_batida.py:9–21,186`, `app/ponto/services/geofence.py:269–280,344–380`
- O painel de alertas do supervisor filtra `ponto_fora`. A exibição efetiva do chamado `gps_ausente` está [nao verificado]. `app/core/views.py:422–427`

## 4. Prova x_6 e L-111

- **CURADO no dado fornecido:** os 15 mutantes ficaram vermelhos com `certo=sim` na última execução de cada um. B13 sobreviveu inicialmente e caiu na repetição. `x_6_prova.txt:5–19,23–27`
- B1–B10 correspondem aos controles de POST, botão, recargas, prazo, GPS, trilha tardia e toque. B11–B15 correspondem ao vídeo, trilha, posição vencida e recargas na reconexão. O motivo individual observado em cada falha está [nao verificado]. `app/ponto/tests/test_camera_alternativa_previa.py:159–194,218–227,292–303`
- **FALTA na cobertura:** a sonda redispara `volta()` após o envio. A outra sonda reconecta somente depois dos dois POSTs concluídos. Nenhuma demonstra reconexão concorrente com a fila ou selfie ainda sem envio. `app/ponto/tests/test_camera_alternativa_previa.py:187–194,224–227`
- **L-111 — CURADO quanto às funções órfãs.** `estadoPermissao` saiu. Os auxiliares restantes têm chamadores. Sobrou `return true` dispensável em `garantirRequisitos`, pois seu retorno deixou de ser consultado. `app/templates/ponto/bater_ponto_v2.html:333–345,384`, `app/docs/LEIS.md:139`

**LISTA (7):** B3 e os seis saldos anteriores de x_2, incluindo os defeitos preexistentes da fila. `x_2_leitura_1.md`, `app/static/pwa.js:107–179`. Suíte integral antes do pouso [nao verificado]. `CLAUDE.md:175–177`

PERGUNTAS DE LEI: 0

## 30/12 08:16 · sessao 9a2fa4913eae · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | lista 11 | proximo: separar 3f | onde: app/chamados/services/painel.py:504

**1. Os três pontos de x_2**

- **CURADO — B1, atomicidade.** A abertura web voltou a ter uma única escrita da fala, na descrição. A segunda gravação saiu inteira. `app/chamados/views.py:223-240`, `app/chamados/services/abertura.py:47-66`.
- **CURADO — B2, falsa cobrança.** Essa porta deixou de transformar a descrição livre em nota pesquisável pelos leitores de cobrança. `app/chamados/views.py:240`.
- **FALTA — B3, Pronto.** A composição das páginas foi apertada, mas permanece o problema descrito no item 5. `CLAUDE.md:167-171`.
- **CURADO — L-111 da escrita retirada.** A nota de abertura continua na porta independente do aplicativo. `app/api/views.py:2149`.

**2. União das últimas falas**

- **CURADO — ordem.** Cada ramo escolhe um registro por pessoa, por data decrescente e maior PK. A união ordena crescentemente e o dicionário conserva o último. No empate entre fontes, vence o followup. `app/chamados/services/painel.py:504-513`.
- **CURADO — sistema e aplicativo.** As notas de sistema são excluídas. A abertura pelo aplicativo entra pelo followup, pois não recebe `pendente_glpi`. `app/chamados/services/painel.py:504-512`, `app/api/views.py:2134-2149`.
- **FALTA — bloqueio 1, abertura humana pela equipe.** O texto digitado pela equipe fica integralmente fora da seleção. É escrita humana abrangida por 3c e exibida na conversa. `app/chamados/views.py:117,157-158`, `app/chamados/services/abertura.py:182-195`, `app/chamados/services/painel.py:505`.

Conserto em `app/chamados/services/painel.py:505-506`, incluindo aberturas com autor humano identificado e classificando sua autoria:

```python
.filter(Q(contexto_json__aberto_por_user_id__isnull=True) | Q(contexto_json__aberto_por_user_id__gt=0))
# No values:
autor_tipo=Case(When(contexto_json__aberto_por_user_id__isnull=True,
                    then=Value('colaborador')), default=Value('dp_rh'))
```

Execução desse conserto e cobertura histórica [nao verificado].

**3. Consultas e tempo**

- **CURADO.** Uma consulta de falas para até 25 pessoas, devolvendo até 50 registros. O agrupamento anterior percorre a fila inteira. O trabalho interno da união depende também do histórico dessas pessoas e do plano SQL [nao verificado]. `app/chamados/services/painel.py:475-513`.
- x_6 informa abertura 0,195/0,297 s e Mensagens 0,098/0,149 s, dentro do teto. Medição independente [nao verificado]. O teste de consultas constantes cobre até 600 pessoas. `app/chamados/tests/test_central_rapida.py:82-102`.

**4. Decisão da sessão**

- **FALTA — bloqueio 2.** Cumpre a exibição da abertura web em 3c. Descumpre o indicador de leitura de 3c e a inclusão em Mensagens de 3d. Um chamado recém-aberto pelo site, ainda sem leitura humana, fica fora da pílula. A origem dos 274 não autoriza essa exclusão. `app/chamados/services/abertura.py:52-63`, `app/chamados/services/painel.py:238-242,518-519`, `app/templates/chamados/partials/_lista_resumo.html:60-63`.

Conserto para uma obra revista, aproveitando a porta de contexto existente:

```python
# abertura.py:63
'abertura_pendente_dp': True,
# views.py:1040, na abertura explícita da conversa
renovar_contexto(ch, abertura_pendente_dp=False)
# painel.py:242, antes de contar, sobre os chamados elegíveis
pessoas_nao_lidas.update(aberturas_pendentes.values_list('colaborador_id', flat=True))
```

A identificação das aberturas históricas efetivamente lidas permanece [nao verificado]. A implementação precisa preservar a porta `app/chamados/services/contexto.py:82-104`.

**5. x_7 — bloqueio 3, Pronto incompleto**

- **CURADO.** O ensaio fornecido compara os IDs e a ordem de todas as páginas dos quatro recortes, além das duas páginas abertas por endereço. x_7, execução independente [nao verificado].
- **FALTA.** A seta ainda aceita duas pílulas igualmente erradas. O ensaio da frase aceita expressamente a abertura web invisível em Mensagens. A captura das fotos pode terminar com a tela pretendida ausente. x_7 [nao verificado].

Consertos literais no ensaio, respectivamente:

```python
self.assertEqual(dois['msg'], ['true', str(len(sul & set(pks[:274])))] if nome == 'resumo' else ['false', '1'])
# Para a abertura web recém-criada: consultar verbo='mensagens'
self.assertTrue(grupos[self.ana.pk]['nao_lido'])
# Na sonda das fotos, conferir o painel esperado
self.assertTrue(lido['alvo_visivel'])
```

Faltam as seis fotos efetivas e as medidas de antes na mesma cena [nao verificado]. `CLAUDE.md:167-171`.

**6. Classe.** Mesma classe sim. A fala humana continua ausente de parte da entrega, repetindo B1, e o ensaio ainda aceita tela errada, repetindo B3. `app/chamados/services/painel.py:238-242,505`, `CLAUDE.md:222-226`. B2 está curado.

**7. Tetos e LISTA.** Produto: 350 linhas adicionadas no x_5 fornecido. Testes: 450 projetadas em x_3, com diff integral ausente [nao verificado]. Não existe `x_4_reducao.patch` na cópia. Permanecem os itens 1–8 e 10–12 da LISTA de x_2. Sai o item 9, pela retirada da nota web. `app/chamados/views.py:240`.

**8. Pouso independente — 3f.** Retirar a abertura automática da primeira conversa, preservando os destinos explícitos e a guarda `so_filtro`. `app/templates/chamados/painel_gestao.html:437-451`. Certificação isolada [nao verificado]. O teto encerrado determina reduzir ou encerrar. `CLAUDE.md:277-281`.

PERGUNTAS DE LEI: 0

## 30/12 08:15 · sessao 5ba797e61005 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 3 | lista 2 | proximo: reduzir a fatia ao que está seguro | onde: app/core/intake_operador.py:225

### 1. Fechamento dos quatro bloqueios

- **B1 — FALTA.** A condição prescrita entrou e cobre o RED com «da joana amanhã». Sem a preposição, a pessoa anterior ainda pode vencer. `app/core/intake_operador.py:225-243`.
- **B2 — CURADO.** `ia_perguntar` → `atender` → recusa por perda de visibilidade antes da mensageria e do lembrete. `app/core/views_ia.py:961`; `app/core/intake_operador.py:319-331`.
- **B3 — CURADO.** O sim compara a proposta persistida sob trava, registra o consumo e depois retira a proposta da sessão. `app/core/views_ia.py:925-934`.
- **B4 — CURADO quanto ao truncamento.** Todas as candidatas da busca entram na memória. Somente vinte são apresentadas. `app/core/intake_operador.py:185-188,255`.

### 2. Portões no sim

- **Sim.** A guarda de visibilidade antecede o despacho. Os portões próprios continuam julgando férias, correção de escala, declaração, cobrança, ausência e troca. `app/core/views_ia.py:166,685,716,808,886,1067,1096`.
- O lote é a proposta sem `colab`. Tem o portão da tela e o recorte das referências pela visibilidade corrente. `app/core/views_ia.py:156,190-195`; `app/chamados/views_cobrar.py:446`.

### 3. Teste do portão [nao verificado]

- **Morde pelo motivo certo.** A visão integral permite alcançar `_aplicar_escala`. O usuário continua sem `editar_escalas`. O teste exige `sem_permissao` e escritor sem chamada. `app/core/tests/test_ia_escala_com_sim.py:120-131`; `app/core/views_ia.py:685`.
- O anexo x_6 registra 50 testes verdes e a queda do n19 após retirar o portão. Execução independente [nao verificado]. [nao verificado]

### 4. Bloqueios remanescentes pelo item (9)

**B1 — Pessoa anterior indevida.**

Na cena do RED existente, substituir «da joana amanha» por «joana amanha», mantendo Joana invisível. Se o modelo devolver Ana com trecho «joana», `_quem` aceita a semelhança de 0,75. A guarda seguinte procura nomes visíveis ou nomes precedidos de preposição. Conserva Ana e completa a troca. `app/core/tests/test_ia_operador.py:250-279`; `app/core/intake_operador.py:138,225-243`; `app/core/views_ia.py:505,1045`.

Conserto literal, acrescentar após a guarda da linha 234, antes da escolha dos ativos:

```python
        elif set(busca.palavras_do_nome(trechos.get('colaborador'))) - PRONOMES - set(busca.palavras_do_nome(anterior.get('nome'))):
            candidatos = []
```

**B5 — Data diferente da expressamente pedida.**

«troca joao da silva pra 5x2 dia 30 do mês que vem», em 29/12/2026. Mesmo recebendo o trecho inteiro e 30/01/2027 do modelo, `_ditos` extrai somente 30. `_dia` escolhe 30/12/2026. `_lido` devolve essa data à prévia. `app/core/intake_operador.py:31-49,59-64,87-91,265`; `app/core/views_ia.py:1045-1047`.

Conserto literal em `_dias`, antes da linha 66:

```python
    if m := re.fullmatch(r'(?:dia )?(\d{1,2}) do mes que vem', t):
        mes = (hoje.replace(day=28) + dt.timedelta(days=4)).replace(day=1)
        d = mes + dt.timedelta(days=int(m[1]) - 1)
        return [d] if int(m[1]) and d.month == mes.month else []
```

**B6 — Horários invertidos aceitos como a escala pedida.**

«troca joao da silva pra 5x2 das 21:20 a 11:46 hoje». Com busca pelo ciclo, a escala da fixture das 11:46 às 21:20 passa em `_serve`, que confere a presença dos horários sem conferir sua ordem. Chega à prévia de troca. `app/core/tests/test_ia_operador.py:33`; `app/core/intake_operador.py:142-150,183-188,255`; `app/core/views_ia.py:1038-1047`.

Conserto literal em `_serve`, após a linha 143:

```python
    if len(horas) == 2 and horas != [e['entra'], e['sai']]:
        return False
```

Os três caminhos são contraprovas estáticas com respostas de ferramenta determinísticas. Ocorrência com Haiku real e impacto em produção [nao verificado].

### 5. Classe

**mesma classe sim.** B1 repete «mistura de pessoa» de x_2, pela conservação da pessoa anterior em `app/core/intake_operador.py:241-243`. B5 e B6 são falhas adicionais de conferência dos campos.

### 6. Tetos e L-111

- Pelo diff fornecido em x_5, entram **500 linhas de produto e 650 de teste**. Comparação Git direta com `e5ee05243` [nao verificado], pois a cópia não contém metadados Git.
- **Lista 2.** Contagem Git pendente e cobertura da data de início anterior ao primeiro plantão substituída por outra direção no teste. `app/core/tests/test_ia_operador.py:296`.
- Nenhum órfão identificado. A entrada antiga conserva seus chamadores pelo recuo previsto. `app/core/views_ia.py:971-976,992`; `app/docs/LEIS.md:139`.

### 7. Menor pedaço independente

Botões de confirmação e cancelamento, identidade da proposta, consumo sob trava e guardas do sim sobre o fluxo anterior. A preparação pelo operador permanece fora do pouso. `app/templates/core/_copiloto.html:151-192`; `app/core/views_ia.py:916-934,971-976`. A prova dessa composição isolada [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 08:11 · sessao ab232d560d7c · UNIFORMES · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 3 | proximo: montar os dois pousos | onde: app/colaboradores/services/uniformes.py:34

**(1) Mesma classe? SIM.**

- x_2: «Uma conta da empresa B pode receber um pedido de posto desativado da empresa A». `x_2_leitura_anterior.md:11`
- x_3: «alcance integral confundido com cobertura circunstancial». `x_3_leitura_nova.md:9`

**(2) QUANTO AFETA?** 26 contas cobrem todos os postos ativos, incluindo as cinco de supervisão. As cinco estão **dentro** da frase do aval. Zero contas medidas fora dessa condição. `x_5_alcance.txt:3-6`, `app/colaboradores/mixins.py:215-224`. Quantidade de pedidos e colaboradores afetados [nao verificado].

**(3) DECIDIDO PELA LEI CLAUDE.md:166-174 e 14-16: A | contestavel.**

- PRINCÍPIO: nenhum bug contrário à condição literal foi demonstrado pela medida fornecida. `CLAUDE.md:166-174`, `x_5_alcance.txt:3-6`
- LEI-AKITA 2: `recorte` consulta a autoridade existente, `get_postos_visiveis`. Um filtro próprio por papel acrescentaria outra regra de alcance. `app/colaboradores/services/uniformes.py:31-37`
- Mantém-se x_4 dentro do teto autorizado. `x_1_aval.txt:1`

**(4) Cria porta para alguém que não pode? NÃO**, pela condição literal fornecida. Continuam exigidos o direito de acesso, o recorte aplicável e as permissões de edição para os atos. `app/colaboradores/services/uniformes.py:22-37,74-106`

**LISTA (3)**

- Cobertura circunstancial e universo vazio, apontados em x_3. `app/colaboradores/services/uniformes.py:34`
- Consulta adicional de identificação da conta de campo. `app/colaboradores/mixins.py:340-345`
- Reversão da migration elimina as novas tabelas e trilhas. `app/colaboradores/migrations/0065_uniformes.py:22-54`

PERGUNTAS DE LEI: 0

## 30/12 08:07 · sessao 5dd8a66103e4 · UNIFORMES · verificador · origem=Code

RESUMO: achado | bloqueia 1 | lista 2 | proximo: devolver para conserto | onde: app/colaboradores/services/uniformes.py:34

**(1) Caso de x_3 — parcialmente fechado.**

- O cenário testado protege contra as duas supervisões e preserva o acesso do DP. `app/colaboradores/tests/test_uniformes.py:229-251`
- Lista, PDF e Histórico passam por `ler_pedidos`, que usa `recorte`. `app/colaboradores/views_uniformes.py:42-64`, `app/colaboradores/urls.py:8-11`
- Gaveta, última entrega, pílula, separação, entrega, recusa e pedido repetido respeitam `recorte`. `app/colaboradores/views_uniformes.py:108-113`, `app/colaboradores/services/uniformes.py:57,74-106,134-163`

**(2) BLOQUEIO 1 — alcance integral confundido com cobertura circunstancial.**

- `~Exists(...)` verifica se existe algum posto ativo fora do alcance da conta. Uma supervisão com alcance restrito pode satisfazer essa condição. `app/colaboradores/services/uniformes.py:33-36`, `app/colaboradores/mixins.py:215-234`
- Sem postos ativos, a expressão é verdadeira para qualquer conta. A supervisão por empresa ainda pode enxergar colaboradores. A supervisão por posto fica sem colaboradores visíveis. `app/colaboradores/mixins.py:252-260`
- `NOT IN` com nulo pode produzir resultado SQL desconhecido. Aqui a subconsulta seleciona a chave primária de `Posto`, obrigatoriamente não nula. `app/colaboradores/migrations/0001_initial.py:52`
- A supervisão por empresa possui permissões padrão de leitura e edição. A exceção pode admitir indevidamente uma conta de alcance restrito. `app/colaboradores/mixins.py:395-403`
- O teste novo cobre somente o cenário com outro posto ativo fora do alcance. `app/colaboradores/tests/test_uniformes.py:229-251`

**(3) Mesma empresa — preservado.** O pedido desativado continua visível quando a pessoa pertence ao recorte de colaboradores. `app/colaboradores/services/uniformes.py:35-37`, `app/colaboradores/tests/test_uniformes.py:192-204`

**(4) Regressões — nenhuma adicional identificada.** Pedidos sem posto e de posto ativo preservam o filtro. `Exists` integra a mesma consulta SQL. O teste compara uma e 500 linhas; medição antes/depois e tempo de execução [nao verificado]. `app/colaboradores/services/uniformes.py:33-37`, `app/colaboradores/tests/test_uniformes.py:253-267`

Prova fornecida: 55 testes da obra e 199 da casa verdes, três defeitos plantados detectados. `x_4_prova.txt:1-5` [nao verificado]

**LISTA (2), mantida**

- Consulta adicional de identificação da conta de campo. `app/colaboradores/services/uniformes.py:22-28`
- Reversão da migration elimina as novas tabelas e suas trilhas. `app/colaboradores/migrations/0065_uniformes.py:22-54`

PERGUNTAS DE LEI: 0

## 30/12 08:04 · sessao 316a500be93b · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/tests/test_o280_bateria_da_lei.py:6481

Diff entregue na cópia, sem commit. Numstat contra a BASE: [nao verificado]

```text
59  13  app/ponto/turnos.py
40   2  app/ponto/tests/test_o280_bateria_da_lei.py
```

Sintaxe e `git diff --check` conferidos. Suíte e certificação formal [nao verificado]. [nao verificado]

## Decisões V-1 a V-6

- **V-1.** Ensaio incorporado a partir do texto do anexo, com quatro correções descritas abaixo. `app/ponto/turnos.py:393`
- **V-2.** Separação, herança do início e propagação da dúvida pelo mesmo juiz. `app/ponto/turnos.py:398`, `:1345`
- **V-3.** Disputa localizada por minuto, preservando a recusa e a prioridade da primeira ata. `app/ponto/turnos.py:1736`, `:1779`, `:1931`
- **V-4.** Ata aberta confirma somente entrada também gravada como entrada. `app/ponto/turnos.py:1809`
- **V-5.** Saída recuperada provoca nova consulta ao juiz, em ordem. `app/ponto/turnos.py:1562`
- **V-6.** Caso 11 fecha os 180 minutos adicionais e conserva a pendência. Caso 29 fecha 300 minutos. As demais expectativas existentes foram preservadas. `app/ponto/tests/test_o280_bateria_da_lei.py:6498`, `:6523`

## Correções sobre x_2

| Caso | Achado e cura |
|---|---|
| 42 | A saída física de um bloco com dia ainda incerto podia resolver indevidamente a dúvida do seguinte. A prova agora exige dia resolvido e saída sem disputa. `app/ponto/turnos.py:1593` |
| 45 | O ensaio registrava somente o primeiro minuto duplicado dentro do vão. Agora registra todos. `app/ponto/turnos.py:1870` |
| 47 | Entrada disputada antes da pausa podia fechar indevidamente a manhã e deixar aberta a tarde. A separação física dos pares preserva os 240 minutos da tarde. `app/ponto/turnos.py:1349` |
| 48 | Saída recuperada às 02:00 altera o julgamento da volta às 08:00. O vão de seis horas exatas mantém os 120 minutos no dia 0. `app/ponto/turnos.py:1575` |

## Mutantes a plantar

Trechos e substituições propostos para o RED-CERTO. Resultado formal dos mutantes [nao verificado].

| Arquivo e linha | Trecho literal | Troca | Caso que deve cair |
|---|---|---|---|
| `app/ponto/turnos.py:1809` | `if any(_minuto(b.timestamp) == _m and (b.tipo or '').upper()[:1] == 'E' for b in batidas):` | `if True:` | 37 e 29 |
| `app/ponto/turnos.py:402` | `separa or dia == dia_novo` | `separa` | 38 |
| `app/ponto/turnos.py:1779` | `out.disputadas.update(_m for _m in _luzes if _bats_min.get(_m, 0) > 1)` | `pass` | 39 |
| `app/ponto/turnos.py:1776` | `p.get('borda_externa') and _minuto(p['instante_luz']) not in _bats_min` | `_minuto(p['instante_luz']) not in _bats_min` | 40 |
| `app/ponto/turnos.py:399` | `> ENVELOPE_FECHO_SEGUNDOS` | `> float('inf')` | 41 |
| `app/ponto/turnos.py:1593` | `ant = t if not dia_incerto and t.saida and minutos[t.saida.pk] not in disputadas else None` | Retirar `not dia_incerto and` | 42 |
| `app/ponto/turnos.py:1575` | `if ant and (motivo == 'aberto' or ant.entrada.pk in rever_apos):` | `if False:` | 43 |
| `app/ponto/turnos.py:1589` | `if dia_incerto or any(` | Inserir `dias[minutos[t.entrada.pk]] in papel_por_minuto.atas_recusadas or` antes de `any(` | 44 e 11 |
| `app/ponto/turnos.py:1870` | `out.disputadas.add(_m)` seguido de `continue` | Trocar esse `continue` por `break` | 45 |
| `app/ponto/turnos.py:1748` | `p.get('borda_externa') and estado_da_lampada(p) is None` | `estado_da_lampada(p) is None` | 46 |
| `app/ponto/turnos.py:1349` | `bordas_disputadas.update((b.pk, volta.pk))` | `pass` | 47 |
| `app/ponto/turnos.py:1575` | `if ant and (motivo == 'aberto' or ant.entrada.pk in rever_apos):` | `if ant and motivo == 'aberto':` | 48 |

Os casos 37–48 estão na mesma tabela da bateria. `app/ponto/tests/test_o280_bateria_da_lei.py:6531`

A contagem fornecida para x_2 registra zero sobras e 144 dúvidas. A recontagem após as quatro correções permanece [nao verificado].

LEI-AKITA: origem=app/ponto/turnos.py:393, testemunha=ata do dia e tipo gravado, RED=test_casos_da_lei, quem-mais-le=dia_e_pares_dos_juizes, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 07:48 · sessao cfabb1f10202 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | consertar | entram 500 de produto e 650 de teste | proximo: concluir a entrega da volta 2 | onde: app/core/intake_operador.py:228

## 1. Mesma classe?

| x_1 | Trecho de x_2 | Mesma classe |
|---|---|---|
| B1 — «mistura de pessoa» (`app/core/intake_operador.py:228`) | B1 — «a pessoa anterior ainda pode vencer a pessoa pedida» (`app/core/intake_operador.py:198`, versão anterior) | Sim |
| B2 — «regressão de visibilidade» (`app/core/intake_operador.py:331`) | B3 — «a visibilidade pode mudar durante a preparação» (`app/core/views_ia.py:469`, versão anterior) | Sim |
| B3 — «regressão na confirmação concorrente» (`app/core/views_ia.py:927`) | B7 — «a retirada da proposta pode ser desfeita» (`app/core/views_ia.py:918`, versão anterior) | Sim |
| B4 — «regressão na unicidade da escala» (`app/core/intake_operador.py:258`) | O B4 anterior tratava da escolha da ação pelo modelo (`app/core/intake_operador.py:174`, versão anterior) | Não |

Três classes recorrentes e uma regressão adicional. Dispara o LAÇO pelo critério de classe. `CLAUDE.md:224-227`.

## 2. Quais seguram pelo PRINCÍPIO?

- **B1 — SIM.** Em «da joana amanha», `_quem` pode devolver Ana pela semelhança de 0,75. A guarda W-2 fica inalcançável e a prévia conserva Ana. É precisamente o caso de origem de x_5 e a terceira linha da tabela RED. `app/core/intake_operador.py:141,228,244`; `app/core/tests/test_ia_operador.py:264`.
- **B2 — SIM.** O DP já conhecia o nome. O defeito é a emissão nova, depois da perda de visibilidade, pelo contexto enviado ao modelo e pelo lembrete da consulta. A guarda da prévia não alcança esse leitor novo. `app/core/intake_operador.py:318,331,365,383`; `app/core/intake_conversa.py:70-75`.
- **B3 — SIM, pela dúvida e pela regressão da guarda.** O DP teria visto a prévia antiga, com a data antiga, e confirmado aquele conteúdo. Na mesma página os botões são retirados ao enviar. Resta a disputa entre requisições concorrentes, inclusive de duas abas. Sob trava, a identidade consumida pode já ter sido substituída. `app/templates/core/_copiloto.html:170-206`; `app/core/views_ia.py:917-934`. Ocorrência real [nao verificado].
- **B4 — SIM, pela dúvida.** `candidatas` devolve todas as correspondências, mas somente vinte chegam à memória julgada por `_serve`. Uma compatível omitida permite falsa unicidade. `app/colaboradores/services/troca_pelo_chat.py:18-35`; `app/core/intake_operador.py:188-191,258`.

**Censo B4:** quantidade de escalas da frota com a mesma marca horária [nao verificado]. Contar `TipoEscala` com `is_template=True`, agrupando por `tipo_ciclo`, `hora_inicio`, `hora_fim`. Conferir também buscas amplas de `candidatas` com mais de vinte resultados, pois podem misturar horários diferentes. `app/escala/models.py:106-107,173,182`; `app/colaboradores/services/troca_pelo_chat.py:18-35`.

Impacto em colaboradores e minutos por competência [nao verificado]. O aval x_4 aprova expressamente esta mudança de produto. Os quatro defeitos impedem cumprir suas garantias. `CLAUDE.md:166-171,253-270`.

## 3. Decisão

**DECIDIDO PELA LEI — PARADA 3(c): consertar | contestavel.** Concluir a entrega interrompida da segunda volta, dentro do teto. `CLAUDE.md:228-235`.

As substituições abaixo cabem com saldo líquido zero. A contagem contra a base Git e a preservação dos 97 pedidos informados em x_5 permanecem [nao verificado].

## 4. Consertos literais

**B1 — `app/core/intake_operador.py:228`**

```diff
-    if candidatos is None and de_quem:
+    if de_quem and (candidatos is None or any(p['ref'] == de_quem for p in candidatos)):
```

A guarda existente passa a alcançar também a falsa identificação da pessoa anterior. A comparação com as palavras efetivamente presentes no nome continua em `app/core/intake_operador.py:236`. Nenhum limiar de semelhança novo.

**B2 — `app/core/intake_operador.py:321`**

```diff
     anterior = via._intake_vivo(request)
+    if anterior and anterior.get('colab') and not visiveis.filter(pk=anterior['colab']).exists():
+        request.session.pop(via.INTAKE_NA_SESSAO, None)
+        return JsonResponse({'resposta': 'Pessoa indisponível.', 'motivo': 'intake_recusado'})
     (anterior or {}).pop('ambig', None)
```

Aplica à leitura do contexto a mesma recusa já existente na preparação. `app/core/views_ia.py:474-477`.

**B3 — `app/core/views_ia.py:925-931`**

```diff
-        request.session.pop(PROPOSTA_NA_SESSAO, None)
         with transaction.atomic():
             sessao = request.session.model.objects.select_for_update().filter(session_key=request.session.session_key, expire_date__gt=timezone.now()).first()
-            if not sessao or not identidade or LogAuditoria.objects.filter(acao='ia_sim', usuario=request.user, descricao=identidade).exists():
+            if not sessao or not identidade or sessao.get_decoded().get(PROPOSTA_NA_SESSAO) != proposta or LogAuditoria.objects.filter(acao='ia_sim', usuario=request.user, descricao=identidade).exists():
                 return JsonResponse({'resposta': 'Essa proposta não vale mais. Peça de novo.', 'motivo': 'proposta_vencida'})
             evento('ia_sim', 'IntakeIA', 0, descricao=identidade, ator=request.user, estrito=True)
+        request.session.pop(PROPOSTA_NA_SESSAO, None)
```

A proposta persistida precisa coincidir com a confirmada. O `pop` posterior preserva a nova proposta diante de um sim recusado. `app/config/settings/base.py:144`; `app/core/views_ia.py:925-934`.

**B4 — `app/core/intake_operador.py:188-191`**

```diff
-                      entra=e.hora_inicio.strftime('%H:%M'), sai=e.hora_fim.strftime('%H:%M')) for e in escalas[:20]]
+                      entra=e.hora_inicio.strftime('%H:%M'), sai=e.hora_fim.strftime('%H:%M')) for e in escalas]
         memoria['escalas'].update({str(e['ref']): dict(e, total=len(escalas)) for e in itens})
-        return {'total': len(escalas), 'escalas': itens}
+        return {'total': len(escalas), 'escalas': itens[:20]}
```

O julgamento considera todas as candidatas. A apresentação conserva o limite de vinte. `app/core/intake_operador.py:258,376`.

## 5. RED e defeitos plantados

Todos os testes abaixo pertencem a `app/core/tests/test_ia_operador.py`. As quedas são previstas por inspeção, execução [nao verificado].

**B1 — `test_completa_ou_substitui_acao_aberta`, linha 258.** Já contém o RED literal. Plantar a condição anterior em `intake_operador.py:228`. A linha 264 volta a falhar.

**B2 — `test_visibilidade_perdida_na_previa_e_no_sim`, linhas 406-420.** Acrescentar a consulta de outro assunto à tabela existente.

```diff
-        for fase in ('previa', 'sim'):
+        for fase in ('previa', 'sim', 'lembrete'):
-                if fase == 'previa':
+                if fase != 'sim':
-                    frase, voltas, post = 'hoje', [volta(self.preparar(data_inicio=('2026-12-29', 'hoje')))], {}
+                    frase, voltas, post = ('existe 5x2', [volta(self.escala()), volta(chamada('mostrar_achados'))], {}) if fase == 'lembrete' else ('hoje', [volta(self.preparar(data_inicio=('2026-12-29', 'hoje')))], {})
-                    r, _ = self.pedir(frase, *voltas, **post)
+                    r, serv = self.pedir(frase, *voltas, **post)
+                if fase == 'lembrete':
+                    serv.assert_not_called()
```

Defeito plantado: retirar as três linhas novas de B2. Cai a asserção de ausência da chamada ao modelo.

**B3 — `test_botoes_da_previa_velha_e_viva`, linhas 352 e 366.** Inserir após a obtenção de `velha`:

```python
        proposta_velha = self.client.session['proposta_ia']
```

Inserir imediatamente antes do sim da proposta `nova`:

```python
            with patch('core.views_ia._proposta_viva', return_value=proposta_velha):
                self.assertEqual((self.pedir('sim', proposta=velha)[0]['motivo'], dict(self.client.session.items())), ('proposta_vencida', antes))
            grava.assert_not_called()
```

Defeito plantado: retirar a comparação com `sessao.get_decoded()` em `views_ia.py:928`. Cai a recusa da proposta antiga já carregada.

**B4 — `test_regras_de_data_e_escala`, após linha 505.** Conservar as duas candidatas existentes e acrescentar dezenove intermediárias com outro horário.

```python
        self.pedir('cancela')
        for i in range(19):
            TipoEscala.objects.create(codigo=f'OP-M{i:02}', template_nome=f'Meio {i:02} 12x36 dia', descricao='12x36 dia', tipo_ciclo='12x36', hora_inicio='08:00', hora_fim='20:00', is_template=True)
        r, serv = self.pedir('troca joao da silva para 12 por 36 de dia das 07:00 a 19:00 hoje', volta(self.pessoa(), chamada('procurar_escala', termo='12x36 dia')), volta(self.troca(template_id=(a.pk, '12 por 36 de dia das 07:00 a 19:00'))))
        achados = serv.call_args_list[1].args[1]['resultados'][1]['resultado']
        self.assertEqual((achados['total'], len(achados['escalas']), b.pk in {e['ref'] for e in achados['escalas']}), (21, 20, False))
        self.assertFalta(r, 'template_id')
```

Defeito plantado: recolocar `escalas[:20]` na construção de `itens`. Cai a exigência de perguntar qual escala.

## 6. Fechamento do teto

- **Produto:** três linhas líquidas adicionais em B2. Retirar três linhas vazias de `app/core/intake_operador.py:113,116,124`.
- **Teste:** treze linhas líquidas adicionais. Retirar as linhas vazias de `app/core/tests/test_ia_operador.py:60,76,113,134,143,172,191,219,290,318,348,376,434`.
- **Saldo:** zero linha adicional e nenhuma asserção existente retirada. Total de 500/650 condicionado à contagem inicial fornecida em x_5. Numstat definitivo, suíte e repetição das duas rodadas [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:47 · sessao 76c3c87e45f4 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 3 | reduzir | entram 0 de produto e 0 de teste (saldo) | proximo: retirar a nota web e conferir a leitura pela descrição | onde: app/chamados/views.py:240

## 1. Mesma classe

| Ponto | x_2 | x_1 | Classe |
|---|---|---|---|
| B1 | “fala fica completamente fora da consulta” | “FALTA atomicidade” | **Sim**, a fala pode continuar ausente. `app/chamados/views.py:223-240` |
| B2 | Desaparecimento por coincidência com nota antiga | Texto humano confundido com cobrança realizada | **Não**, nasceu outra regressão. `app/chamados/views_cobrar.py:48-50` |
| B3 | “asserções que aceitam tela errada” | “recortes ainda aceitam subconjuntos incorretos” | **Sim**, Pronto incompleto. `CLAUDE.md:167-171` |

O gatilho do LAÇO também dispara pelo mesmo arquivo e pelo aumento de dois para três bloqueios. `CLAUDE.md:217-226`.

## 2. Julgamento pelo PRINCÍPIO

- **B1 — SEGURA.** O POST de abertura web é o produtor. A criação confirma sua transação antes da escrita adicional. Retirar essa escrita elimina o defeito. `app/chamados/models.py:1156-1196`, `app/chamados/views.py:223-241`.
- **B2 — SEGURA.** Exemplo de descrição digitada: `[COBRANCA] Preciso de ajuda`. A abertura web transforma esse texto em nota. As quatro consultas o reconhecem como cobrança, podendo impedir o envio legítimo à pessoa e alterar os indicadores de enviados, abertos e respondidos. Ocorrência real [nao verificado]. `app/chamados/views_cobrar.py:48-50,95-99`, `app/chamados/services/verbos.py:300-362`, `app/chamados/services/painel.py:372-376`.
- **B3 — SEGURA.** Os produtores são os recortes e a paginação da Central. Falta comprovar a composição exata das páginas exigidas pelo aval. `app/chamados/services/painel.py:330-358`, `CLAUDE.md:168-171`.

## 3. Decisão

**Escolho (i).** A descrição já guarda a fala e sua data de nascimento. A leitura pode aproveitar a consulta existente das últimas mensagens, sem duplicar a escrita. `app/chamados/models.py:56,81`, `app/chamados/services/abertura.py:47-66`.

A sonda informa 242 chamados vivos de 137 pessoas afetadas, incluindo 38 pessoas sem fala em outro chamado vivo. Conferência independente [nao verificado].

- (ii) descumpre o item 3c do aval. A descrição continua invisível na linha. `app/templates/chamados/partials/_lista_resumo.html:62`.
- (iii) resolve B1, conserva B2 e deixa os chamados anteriores sem cobertura. `app/chamados/views.py:240`.
- (i) elimina B1 e o acréscimo de risco de B2, além de alcançar descrições anteriores identificáveis pela origem web. `app/chamados/services/abertura.py:63,118,193-195`.

**Limite da decisão:** a descrição não possui carimbo de leitura pelo DP. O item 3d permanece bloqueado para essas aberturas enquanto não existir prova de leitura aproveitável. `app/chamados/models.py:1902`, `app/chamados/views.py:1041`. Nenhuma das três opções, isoladamente, demonstra o cumprimento integral do aval.

## 4. Troca literal proposta

`app/chamados/views.py:240` — antes:

```python
        _nota.anexar_ocorrencia(local, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=request.user, origem_mensagem_dp='pessoa')
```

Depois: retirar a linha.

`app/chamados/services/painel.py:12` — substituir o import por:

```python
from django.db.models import Case, When, IntegerField, Q, F, Value
```

`app/chamados/services/painel.py:504-513` — substituir o bloco atual de `falas` por:

```python
    aberturas = (ChamadoColaborador.objects.filter(colaborador_id__in=ids, contexto_json__has_key='pendente_glpi',
        contexto_json__aberto_por_user_id__isnull=True).exclude(descricao='').order_by('colaborador_id', '-criado_em', '-pk').distinct('colaborador_id')
        .values('criado_em', 'pk', conteudo=F('descricao'), autor_tipo=Value('colaborador'), cid=F('colaborador_id'), fonte=Value(0)))
    falas = (FollowupChamado.objects.filter(Q(autor_tipo='colaborador') | Q(autor_tipo='dp_rh', origem_mensagem_dp='pessoa'), chamado__colaborador_id__in=ids)
        .exclude(origem_mensagem_dp='sistema').exclude(
        Q(origem_mensagem_dp__isnull=True) | Q(origem_mensagem_dp=''),
        Q(conteudo='Comprovante anexado pelo colaborador.') | Q(conteudo__startswith='✅ Agenda aceita pelo colaborador (') |
        Q(conteudo__startswith='❌ Agenda recusada pelo colaborador (') | Q(conteudo__startswith='Escala confirmada pelo colaborador.') |
        Q(conteudo__startswith='Escala recusada pelo colaborador.') | Q(conteudo__in=[f'[Solicitacao de correcao - {n}/2 usadas]\nColab solicitou reabrir o questionario para corrigir respostas.' for n in (1, 2)]))
        .order_by('chamado__colaborador_id', '-criado_em', '-pk').distinct('chamado__colaborador_id').values('criado_em', 'pk', 'conteudo', 'autor_tipo', cid=F('chamado__colaborador_id'), fonte=Value(1)))
    falas = {fu['cid']: fu for fu in falas.union(aberturas).order_by('criado_em', 'fonte', 'pk')}
```

Cobertura histórica do discriminador e execução da consulta [nao verificado].

`app/chamados/tests/test_origem_mensagem_dp.py:138` — retirar somente a entrada:

```python
, ('abrir', 'chamados', {'assunto': 'Dúvida web', 'descricao': 'Abertura web do titular'})
```

No ensaio x_5, conferir a apresentação da descrição web na lista padrão e conservar a exigência de inclusão em Mensagens como RED enquanto faltar a prova de leitura. `app/chamados/services/painel.py:238-242,518-519`.

Conta física proposta: produto 350 − 1 + 1 = **350**, teste 450 − 1 + 1 = **450**. Numstat [nao verificado]. [nao verificado]

## 5. B3 — ensaio descartável

Em `test_600_pessoas_seis_itens`, preparar os esperados pela cena, sem consultar a partição sob teste: [nao verificado]

```python
pks = [p.pk for p in self.gente]
total = ordem + [pk for pk in pks if pk not in ordem]
esperados = {'validar': pks[:300] + pks[350:], 'cobrar': pks[:350] + pks[425:],
             'decidir': [pk for pk in total if pk not in pks[425:525]],
             'mensagens': [pk for pk in total if pk in pks[:274]]}
for v in esperados:
    self.assertEqual(lido['ids'][v], esperados[v][:25], v)
    self.assertEqual(ids_de_todas_as_paginas[v], esperados[v], v)
```

Capturar todas as páginas pelo navegador antes da abertura da conversa. `app/chamados/services/painel.py:330-358,495-499`.

Em `test_seta_em_pagina_nova`, preparar datas distintas nos chamados da dona para estabelecer uma ordem determinística e acrescentar:

```python
self.assertEqual(dois['ids'], esperados_sul[25:50])  # ramo resumo
self.assertEqual(dois['chamados'], esperados_detalhada[25:50])  # ramo lista
```

`app/chamados/services/painel.py:99-110,495-499`.

As seis fotos e as medidas anteriores comparáveis precisam constar da conferência do Pronto. A sessão informa que possui as fotos no log. Conteúdo visual e medidas anteriores [nao verificado].

**Pouso ainda segurado.** A redução proposta deve voltar à conferência de 3c, 3d e do Pronto. `CLAUDE.md:166-171,231-233`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:47 · sessao 05064adff901 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | recomendo fazer | 74 de produto e 120 de teste | proximo: aval somente do defeito 1 | onde: app/static/pwa.js:158-179

## 1. Como é hoje

- A pessoa toca no botão, responde à pergunta de batida repetida quando cabível e segue mesmo sem selfie ou GPS. `app/templates/ponto/bater_ponto_v2.html:373-388`
- Sem rede, ou se o envio direto lançar exceção, a batida vai para o IndexedDB. A tela mostra “salva no celular” e promete envio automático. `app/templates/ponto/bater_ponto_v2.html:122-128,399-420`
- A fila guarda tipo, horários, diferença do relógio, localização e foto. Nenhum campo identifica o colaborador. `app/static/pwa.js:107-124`
- O envio ocorre ao voltar a internet, ao carregar a página conectada ou por mensagem do service worker. O produtor dessa última mensagem de sincronização em segundo plano está [nao verificado]. `app/static/pwa.js:15-17,320-328; app/static/sw.js:112-129`
- A fila envia em ordem cronológica, usando a sessão vigente. O servidor identifica o colaborador por essa sessão. `app/static/pwa.js:126-157; app/api/views_core.py:390-396`

| Resposta da fila | Apaga? | O que a pessoa vê |
|---|---|---|
| 200 com JSON válido | Sim | Nenhuma confirmação individual. `app/static/pwa.js:158-165` |
| 400 | Sim | Aviso somente no console. `app/static/pwa.js:166-175` |
| 401, 403, 404 | Não | Indicador genérico de sincronização. `app/static/pwa.js:166-201` |
| 409, 422 | Não | Mesmo indicador genérico. `app/static/pwa.js:166-201` |
| 500 | Não | Mesmo indicador genérico. `app/static/pwa.js:177-201` |
| Sem resposta | Não | Aviso no console se houver exceção. `app/static/pwa.js:177-180` |

Na tela v2 sequer existe o elemento que recebe esse indicador. `app/templates/ponto/bater_ponto_v2.html:35-131; app/static/pwa.js:184-186`

**Há uma segunda perda silenciosa.** O servidor devolve HTTP 200 com `ignorada_intervalo` quando a batida colide com outra de tipo oposto. A fila apaga o toque, embora nenhuma batida nova tenha sido gravada. `app/api/views_core.py:677-691; app/ponto/registro_batida.py:219-227; app/static/pwa.js:158-165`

As recusas efetivamente previstas são tipo inválido (400), desligamento, férias, situação cadastral inválida (403), ausência de colaborador vinculado (404) e colisão de tipo oposto (200). `app/api/views_core.py:393-431,677-691`

Exemplo possível é trabalhar no último dia e sincronizar depois do desligamento. O juiz consulta o estado cadastral vigente no envio. `app/colaboradores/services/desligamento.py:29-43`

O anexo x_2 informa 55 pessoas expostas, 43 exclusivamente pelo site, zero chegadas identificadas pela fila e um 500. Quantidade de recusas, perdas efetivas e pessoas atingidas [nao verificado].

## 2. Desenho do defeito 1

- Conservar o item inteiro no IndexedDB, acrescentando somente o motivo da recusa e seu estado. Aproveitar a mesma guarda. `app/static/pwa.js:48-60,107-124`
- Reter definitivamente o 400, os 403 cadastrais, o 404 de colaborador, 409, 422 e `ignorada_intervalo`. Saltar esses itens nas sincronizações seguintes e continuar enviando os demais. `app/static/pwa.js:138-181; app/api/views_core.py:406-431,677-691`
- Sessão vencida, falha de autenticação, 500 e ausência de resposta continuam aguardando os gatilhos existentes. Uma resposta inconclusiva pode esconder uma gravação efetiva. `app/static/pwa.js:177-180,320-328; app/api/views_core.py:662-787`
- Remover mediante `ok` ou `ja_registrada`. JSON válido com estado desconhecido fica guardado para conferência humana. `app/api/views_core.py:539-549,805-816; app/static/pwa.js:158-165`
- Mostrar aviso persistente na tela de bater, inclusive após fechar e reabrir a página, aproveitando o indicador existente. `app/static/pwa.js:184-203; app/templates/ponto/bater_ponto_v2.html:122-131`

**Texto proposto**

> Batida das 08:00 recusada pelo servidor. Ela continua salva neste celular. Procure o DP para acertar seu ponto.

Mostrar tipo, horário local e motivo, sem expor foto ou localização no aviso. Para conta ainda não autenticada, mostrar “Entre na sua conta para conferir o envio”. `app/static/pwa.js:113-119,168-169`

A pessoa pode continuar batendo normalmente, conferir seu espelho e procurar o DP. A retirada da pendência recusada exige confirmação explícita de que o DP tratou o caso. A confirmação humana desse tratamento fica [nao verificado] pelo sistema.

O DP recebe a informação pelo atendimento da pessoa ou chamado existente. A tela administrativa de batidas offline consulta registros já existentes no servidor, portanto não enxerga a guarda do aparelho. `app/chamados/views.py:172-240; app/ponto/views.py:446-458`

## 3. Desenho do defeito 2

- Guardar o identificador do colaborador da página que recebeu o toque, junto do item, sem posteriormente substituí-lo. A autoridade já existe em `request.user.colaborador`, entregue à página pelo servidor. `app/ponto/views.py:262-270; app/static/pwa.js:113-119`
- Exibir claramente o nome da conta na tela v2, como a triagem já faz. `app/templates/ponto/triagem/base_triagem.html:7-12; app/templates/ponto/bater_ponto_v2.html:77-84`
- O aparelho compara o dono guardado com a conta da página. O servidor compara novamente com o colaborador da sessão autenticada antes de registrar. `app/static/pwa.js:128-157; app/api/views_core.py:390-396`
- Conta diferente ou sessão ausente mantém a batida guardada. Aviso “Há uma batida aguardando a conta de quem registrou”. Ao retornar à conta correspondente, os gatilhos existentes podem entregá-la. `app/static/pwa.js:126-138,320-328`
- Batidas antigas sem dono ficam guardadas para o DP identificar individualmente. A próxima conta que entrar não recebe sua autoria. `app/static/pwa.js:113-119`
- A API deverá reconhecer também o protocolo da fila antiga, que já manda a identificação textual de PWA. Recusa por autoria ausente ou diferente deve conservar o item inclusive em clientes antigos. `app/static/pwa.js:147-175`
- A conferência precisa existir nos dois kernels da API. A configuração da cópia encaminha a porta de batida ao core. `app/api/urls.py:67; app/api/urls_core.py:14; Caddyfile:8-10`

**Limite decisivo:** a identidade renderizada demonstra a conta que abriu a página. A pessoa que fisicamente tocou numa página antiga, depois da troca de usuário, permanece [nao verificado]. `app/core/views.py:85-90; app/static/pwa.js:430-431`

## 4. O toque verdadeiro

| Risco introduzido | Como o desenho trata |
|---|---|
| Recusa cadastral que desapareceria amanhã e permitiria o envio automático | Guarda e encaminhamento ao DP. Perde-se essa recuperação automática, conforme o pedido. `app/api/views_core.py:406-416; app/static/pwa.js:176-181` |
| Um 500 após gravação efetiva | Conserva o comportamento existente, sem criar gatilho adicional. `app/api/views_core.py:662-787` |
| Uma recusada impedir o envio das seguintes | Saltar somente aquela pendência. `app/static/pwa.js:138-181` |
| Falha ao consultar a fila impedir uma batida online | Consulta e aviso independentes do botão e do POST direto. `app/templates/ponto/bater_ponto_v2.html:373-423` |
| Uma batida antiga legítima ficar parada por faltar dono | Guarda visível e atendimento pelo DP. A entrega automática desse estoque deixa de existir. `app/static/pwa.js:113-119` |
| Identidade antiga atribuir o toque à pessoa errada | Nome visível e conferência na API reduzem o risco. A autoria física offline permanece [nao verificado]. `app/core/views.py:85-90; app/api/views_core.py:394` |

O defeito 2 ainda apresenta risco relevante de sacrificar uma batida verdadeira que hoje chegaria corretamente. `CLAUDE.md:166-171; app/static/pwa.js:138-165`

## 5. Fora do desenho

- Duas abas — concorrência permanece como hoje. `app/static/pwa.js:126-165`
- Repetição do mesmo toque — permanecem os julgamentos existentes. `app/ponto/registro_batida.py:187-203`
- Relógio do aparelho — permanece o tratamento existente. `app/static/pwa.js:107-117; app/api/views_core.py:501-513`

## 6. Teto proposto

| Arquivo | Defeito 1 | Defeito 2 adicional |
|---|---:|---:|
| `app/static/pwa.js` | 64 | 30 |
| `app/templates/ponto/bater_ponto_v2.html` | 5 | 2 |
| `app/templates/ponto/triagem/base_triagem.html` | 5 | 0 |
| `app/templates/base.html` | 0 | 2 |
| `app/templates/base_app.html` | 0 | 2 |
| `app/api/views_core.py` | 0 | 9 |
| `app/api/views.py` | 0 | 9 |
| **Produto** | **74** | **54** |
| `app/ponto/tests/test_fila_offline_recusa.py` (proposto) | 120 | 50 |
| `app/api/tests/test_api_bater_pwa.py` | 0 | 50 |
| **Teste** | **120** | **100** | [nao verificado]

Contagens propostas [nao verificado]. Entram efetivamente nesta leitura **0 linhas**.

Uma volta de construção e verificação para o defeito 1. Se ultrapassar o teto, regressar a batida direta ou perder uma pendência, encerrar. Antes de eventual pouso, permanece a exigência de suíte verde. `CLAUDE.md:166-177,277-281` [nao verificado]

## 7. Riscos restantes, do pior ao menor

1. **Autoria indevida.** Uma pessoa pode continuar recebendo a batida de outra enquanto o defeito 2 estiver aberto. `app/static/pwa.js:113-157`
2. **Perda do armazenamento.** A pessoa pode perder o celular ou limpar seus dados antes do atendimento. A persistência solicitada ao navegador é limitada. `app/static/pwa.js:433-443`
3. **Atraso no acerto.** Uma pessoa pode trabalhar corretamente, ter a batida recusada e depender do DP para regularizá-la. `app/api/views_core.py:406-416`
4. **Confirmação anterior enganosa.** Uma batida existente pode representar outro toque próximo. Continua valendo o julgamento atual. `app/api/views_core.py:531-549; app/ponto/registro_batida.py:187-203`

## 8. Casos de prova

| Caso | Resultado esperado |
|---|---|
| 1. Fila recebe 400 | Item preservado, motivo visível, nenhum novo envio automático. `app/static/pwa.js:166-175` |
| 2. Recebe 403 cadastral, 404, 409 ou 422 | Retém a recusada e envia as seguintes. `app/static/pwa.js:138-181` |
| 3. Recebe 200 `ignorada_intervalo` | Guarda e encaminha ao DP. `app/api/views_core.py:677-691` |
| 4. Recebe `ok` ou `ja_registrada` | Retira o item confirmado. `app/api/views_core.py:539-549,805-816` |
| 5. Sessão vencida, 500 ou rede ausente | Conserva o item até poder sincronizar pelos gatilhos existentes. `app/static/pwa.js:177-180,320-328` |
| 6. Nova batida online com recusada guardada | Novo toque segue normalmente. `app/templates/ponto/bater_ponto_v2.html:373-398` |
| 7. Batida de A com sessão de B ou com sessão ausente | Fica guardada. Sessão de A pode entregá-la. Prova do defeito 2. `app/api/views_core.py:390-396` |
| 8. Batida anterior à subida, sem dono | Conservada para atendimento humano. Prova do defeito 2. `app/static/pwa.js:113-119` |

Execução dos casos de prova [nao verificado].

## 9. Recomendação ao dono

Fazer somente a primeira cura, com teto de 74 linhas de produto, 120 de teste e uma volta, para nenhuma batida recusada desaparecer calada. Deixar a segunda encerrada, pois ainda existe o risco de atribuir autoria errada ou prender batidas legítimas que hoje chegam. `app/static/pwa.js:107-179; CLAUDE.md:166-171,277-281`

PERGUNTAS DE LEI: 0

## 30/12 07:45 · sessao 539e37023ff0 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 6 | proximo: corrigir os quatro caminhos e repetir a prova | onde: app/templates/ponto/bater_ponto_v2.html:331

## Bloqueios

### B1 — A câmera ao vivo pode substituir a selfie escolhida pela pessoa

O caminho foi aberto pela peça.

1. A pessoa toca na câmera alternativa enquanto `getUserMedia` está pendente. `app/templates/ponto/bater_ponto_v2.html:264`
2. A câmera ao vivo responde antes de o arquivo escolhido chegar ao evento `change`. O vídeo aparece e esconde o quadro da câmera alternativa. `app/templates/ponto/bater_ponto_v2.html:266–269`
3. A selfie do sistema chega e é guardada, mas o quadro permanece escondido. `app/templates/ponto/bater_ponto_v2.html:283–301`
4. No toque de bater, `capturarFrame()` pode substituir a selfie escolhida por outra imagem do vídeo. `app/templates/ponto/bater_ponto_v2.html:306–336`

Ocorrência física [nao verificado].

**Conserto literal** em `app/templates/ponto/bater_ponto_v2.html:301`:

```javascript
_fotoBlob=f;
if(_stream) _stream.getTracks().forEach(t=>t.stop());
$('v2-cam').style.display='none';
$('v2-cam-ph').style.display='';
pintarCameraDoSistema();
```

Em `app/templates/ponto/bater_ponto_v2.html:336`, dar prioridade à selfie escolhida e impedir que uma captura automática malsucedida reutilize o frame de outro toque, mantendo uma variável própria para a foto do sistema.

### B2 — A página vencida pode absorver um toque verdadeiro

Caminho de produção:

- A página sugere Entrada quando é renderizada. O colaborador registra uma entrada por outro aparelho. `app/ponto/services/triagem_batida.py:204–208`
- A página anterior é restaurada sem internet. Ambas as guardas novas impedem a atualização. `app/templates/ponto/bater_ponto_v2.html:367–369`, `app/static/pwa.js:431`
- A internet volta. O evento `online` sincroniza a fila e procura atualização do SW, mas não atualiza necessariamente o documento. `app/static/pwa.js:26,320`
- A pessoa toca para registrar a próxima batida. A página ainda manda Entrada. A API encontra a Entrada anterior dentro de cinco minutos e responde `ja_registrada`, **antes** de consultar a autoridade do tipo. `app/templates/ponto/bater_ponto_v2.html:377–395`, `app/api/views.py:554–603`

O segundo toque pode desaparecer. Para colaborador sujeito à janela de oposição de 60 segundos, existe intervalo entre essa janela e os cinco minutos do dedup. `app/ponto/registro_batida.py:54–62`

A mesma ausência de atualização ocorre quando `controllerchange` é recebido durante o envio e nunca mais acontece. `app/static/pwa.js:41–44`

**Conserto literal proposto** em `app/templates/ponto/bater_ponto_v2.html:366`:

```javascript
var _recargaPendente=false;
function pedirRecarga(){
  _recargaPendente=true;
  tentarRecarga();
}
function tentarRecarga(){
  if(!_recargaPendente || _enviando || !navigator.onLine) return;
  _recargaPendente=false;
  location.reload();
}
window.pedirRecargaBatida=pedirRecarga;
window.addEventListener('online', tentarRecarga);
```

Encaminhar as três portas de recarga a `pedirRecarga()` e consumir a pendência após o desfecho. No sucesso, aproveitar a navegação já programada ao dashboard para preservar a confirmação. `app/templates/ponto/bater_ponto_v2.html:154–184,367–373,423`, `app/static/pwa.js:41–44,431`

### B3 — A publicação pode atualizar o SW enquanto uma página antiga envia

Alterar `pwa.js` muda a identificação da versão governada pelo SW. `app/core/views.py:526–542`

O SW novo executa `skipWaiting()` e `clients.claim()`. Uma página já aberta continua executando o manipulador antigo de `controllerchange`, que pode recarregá-la durante o POST. `app/static/sw.js:9–22`, lado removido de x_4 em `app/static/pwa.js:42`

A peça precisa atravessar essa primeira atualização com segurança.

**Conserto literal proposto**, para publicação sem ativação forçada sobre documentos antigos, retirar:

```javascript
self.skipWaiting();
self.clients.claim();
```

`app/static/sw.js:13,22`

A convivência física das versões e o comportamento da atualização precisam de prova própria. [nao verificado]

### B4 — GPS vencido pode ser gravado como localização atual na nova batida sem selfie

Com posição anterior disponível há mais de 60 segundos, `garantirRequisitos()` tenta renovar o GPS. Se ambas as consultas falharem por seus callbacks normais, conserva as coordenadas anteriores. `app/templates/ponto/bater_ponto_v2.html:337–340`

A peça agora alcança o POST mesmo quando também falta a selfie. Pode gravar a localização vencida e receber classificação de geofence baseada nela. `app/templates/ponto/bater_ponto_v2.html:380–393`, `app/ponto/services/geofence.py:274–324`

O reaproveitamento do GPS vencido já existia com selfie. O caminho adicional sem selfie nasce nesta peça. `app/templates/ponto/bater_ponto_v2.html:331–340`, lado removido de x_4.

**Conserto literal** após `app/templates/ponto/bater_ponto_v2.html:340`:

```javascript
else if(!gpsCapturedAt || Date.now()-gpsCapturedAt>60000){
  gpsLat=gpsLng=gpsAccuracy=gpsCapturedAt=null;
  window._gpsAccuracy=window._gpsCapturedAt=null;
}
```

## 1. Caminho do toque

Tempos abaixo excluem a resposta humana à pergunta de batida repetida, o transporte HTTP e a escrita da fila. `app/templates/ponto/bater_ponto_v2.html:347–362,390–414`

| Estado | Resultado antes do POST | Espera adicional |
|---|---|---|
| Câmera ao vivo | Frame do vídeo, se disponível | Até 1,5 s |
| Câmera negada | Segue sem foto ou com a alternativa escolhida | Até a resolução da câmera ou 3 s |
| Câmera ausente | Segue sem foto | Imediata após detectar a ausência |
| Câmera muda | Segue sem foto e manda parar eventual stream tardio | 3 s |
| Selfie do sistema antes do toque | Segue com o arquivo, ressalvado B1 | Sem espera pela câmera pendente |
| GPS negado | Segue após os callbacks de erro | Até 22 s |
| GPS mudo | Segue após os temporizadores | 10 + 12 s |
| GPS lança erro durante a tentativa | Segue com coordenadas vazias | Até a exceção |
| GPS vencido | Tenta renovar e pode conservar posição vencida, B4 | Até 22 s |

Fontes da tabela: `app/templates/ponto/bater_ponto_v2.html:261–341,379–388`.

O teto nominal acumulado de câmera e GPS é 26,5 segundos. O tempo do POST permanece sem limite próprio. `app/templates/ponto/bater_ponto_v2.html:332–340,390–393`

## 2. Servidor e supervisão

**A ausência de foto deixou de ser barreira na v2.** O formulário envia para `/api/ponto/bater/`. Ambas as implementações da API classificam a ausência da selfie como `foto_ausente`. `app/templates/ponto/bater_ponto_v2.html:388–393`, `app/api/views_core.py:441–457`, `app/api/views.py:462–478`

O canal sem `device_id` é PWA, cujo prazo para a selfie é zero. `app/ponto/registro_batida.py:83–121`

A API passa pelo escritor único, abre ou agrega a disputa e devolve seus motivos na resposta. `app/api/views_core.py:662–675,750–815`, `app/api/views.py:768–821`

A disputa possui chamado na área `supervisao`, com motivo cadastrado e geração de perguntas. `app/chamados/services/disputa_emissao.py:622–646,742–778`, `app/chamados/catalogo/motivos.py:43`

A visualização efetiva na supervisão de uma batida nova produzida por esta peça está [nao verificado].

A porta de upload posterior recusa requisição sem foto, mas essa porta recebe anexos de batidas existentes. `app/api/views_core.py:821–845`

## 3. Foto e segundo toque

- A corrida de 1,5 segundo limita a espera pelo frame. Uma resolução tardia da promessa perdedora não executa novamente a atribuição externa. `app/templates/ponto/bater_ponto_v2.html:306–317,336`
- A câmera que responde depois dos três segundos tem suas trilhas interrompidas. `app/templates/ponto/bater_ponto_v2.html:267,332–334`
- A troca de prioridade entre a câmera ao vivo e a alternativa cria B1. `app/templates/ponto/bater_ponto_v2.html:264–301`
- Uma foto de tentativa recusada permanece em `_fotoBlob`. Se o próximo frame falhar, ela pode seguir no novo toque. Isso já existia, conforme o lado removido de x_4 e `app/templates/ponto/bater_ponto_v2.html:309,336,397–398`.

## 4. Duplo toque e botão

**A guarda funciona nos desfechos concluídos.** `_enviando` é ativado antes do primeiro `await`. A recusa humana, os erros HTTP, as exceções e a guarda local chegam ao `finally`. `app/templates/ponto/bater_ponto_v2.html:373–423`

Nos caminhos de erro, remover `disabled` antecede imediatamente a saída para o `finally`, sem espera intermediária. `app/templates/ponto/bater_ponto_v2.html:379,398,409,420–423`

Após sucesso HTTP, o botão continua desabilitado, existe a cobertura de tela cheia e a navegação ao dashboard ocorre em três segundos. Após guarda local, o botão fica escondido. `app/templates/ponto/bater_ponto_v2.html:154–184,395,406,419`

Não encontrei outro chamador de produção de `v2Confirmar` além do botão. `app/templates/ponto/bater_ponto_v2.html:109,373`

Promessa de rede ou IndexedDB que jamais resolve ainda impede alcançar o `finally`. `app/templates/ponto/bater_ponto_v2.html:390,401,414`, `app/static/pwa.js:46–60,107–124`

## 5. Recarga e convivência

| Porta | Durante `_enviando` | Depois |
|---|---|---|
| `pageshow` da v2 | Protegida | Recarrega se houver novo evento online |
| `pageshow` de PWA | Protegida | Mesma condição |
| `visibilitychange` | Protegida | Depende de novo evento de visibilidade |
| `controllerchange` | Protegida | Evento descartado, sem repetição programada |

`app/templates/ponto/bater_ponto_v2.html:367–371`, `app/static/pwa.js:41–44,431`

- Página antiga com PWA novo: a página antiga não oferece `batidaEmCurso` e conserva seus próprios manipuladores antigos.
- Página nova com PWA antigo: os manipuladores antigos do PWA desconhecem a guarda.

Lados removidos e adicionados de x_4 em `app/templates/ponto/bater_ponto_v2.html:147,367–371` e `app/static/pwa.js:42,431`.

As duas cascas usam armazenamento estático com manifesto em SaaS. O encontro dessas combinações em requisições reais está [nao verificado]. `app/config/settings/saas.py:108–112`, `app/templates/base.html:20`, `app/templates/base_app.html:20`

## 6. Sem internet e outras telas

O tipo sugerido permanece congelado enquanto o documento permanecer aberto. A pergunta usa a última batida conhecida na renderização e deixa de perguntar quando expira seu limite ou a pessoa responde Sim. `app/templates/ponto/bater_ponto_v2.html:106,149–150,347–362`

Isso produz B2 após a reconexão. Uma troca de identidade nesse encontro também merece prova, pois o POST usa a sessão autenticada no momento do pedido. A aceitação de um CSRF de documento anterior está [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:103,390–393`, `app/api/views.py:413–417`

**As outras telas também mudaram.** As duas bases carregam `pwa.js`, e a nova condição `navigator.onLine` suprime a recarga por restauração de memória em todas elas. `app/templates/base.html:20`, `app/templates/base_app.html:20`, `app/static/pwa.js:431`

O conserto de B2 deve restringir o tratamento especial à v2 e conservar o manipulador anterior nas demais telas.

## 7. Texto e guarda da lei

A mensagem sobre selfie ausente corresponde ao servidor. A mensagem sobre localização precisa de ressalva, pois GPS ausente gera alerta quando existe posto, e a classificação fora do raio depende também da precisão e do cadastro. `app/templates/ponto/bater_ponto_v2.html:100`, `app/ponto/services/geofence.py:264–324`

A apresentação da resposta HTTP distingue sucesso, duplicidade reconhecida, toque ignorado e resposta inconclusiva. Erro HTTP aparece como aviso de falha. `app/templates/ponto/bater_ponto_v2.html:173–184,395–398`

A guarda `check_a_lei_batida.py` reconhece o retorno literal de `if(!_fotoBlob)` e a frase antiga da barreira. Ela pode deixar passar uma condição composta ou outro código equivalente. `app/scripts/check_a_lei_batida.py:23–24,34–39`

## 8. Prova

Os dez defeitos plantados correspondem às seguintes asserções do teste novo. [nao verificado]

| Mutante | O que deveria fazê-lo falhar |
|---|---|
| b1 | Ausência de POST sem selfie |
| b2 | Segundo toque impedido |
| b3 | Recarga pelo `pageshow` da v2 |
| b4 | Recarga pelo `pageshow` do PWA |
| b5 | Recarga pelo `controllerchange` |
| b6 | Recarga por visibilidade |
| b7 | Câmera muda ultrapassa o prazo |
| b8 | Exceção de GPS interrompe o POST |
| b9 | Stream tardio não interrompido |
| b10 | Quadro da câmera deixa de abrir a alternativa |

`app/ponto/tests/test_camera_alternativa_previa.py:159–194,247–258`

O dado fornecido registra a cura verde e os dez mutantes vermelhos. As mensagens individuais de falha não foram fornecidas. O motivo efetivamente observado em cada execução está [nao verificado]. [nao verificado]

**Lacunas da prova:**

- O novo teste usa HTTP 400 simulado em ambos os envios. Não demonstra uma batida sem selfie gravada no banco. `app/ponto/tests/test_camera_alternativa_previa.py:165–170`
- A sonda de GPS é inserida depois do script da página. Não testa uma exceção na inicialização de `capturarGPS()`. `app/core/tests/test_smoke_chromium.py:127`, `app/templates/ponto/bater_ponto_v2.html:210–224`
- A sonda dispara novamente `volta()` no final, ocultando a ausência de retomada espontânea do evento de atualização perdido. `app/ponto/tests/test_camera_alternativa_previa.py:187–193`
- B1, B2, B3 e B4 carecem de casos específicos. O teste anterior da selfie alternativa cobre câmera rejeitada, duas fotos sucessivas e o arquivo enviado. `app/ponto/tests/test_camera_alternativa_previa.py:43–134`
- A suíte integral exigida para pouso está [nao verificado]. `CLAUDE.md:175–177` [nao verificado]

## 9. Lista de saldo

| Nº | Achado |
|---|---|
| L1 | Exceção síncrona de GPS na inicialização pode interromper o script antes de instalar `v2Confirmar`. Caminho anterior à peça. Ocorrência em navegador físico [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:210–224,373` |
| L2 | Foto de tentativa recusada pode permanecer para a próxima. O fallback de rede também pode ler foto e metadados GPS alterados após o POST original. Comportamento anterior. `app/templates/ponto/bater_ponto_v2.html:309,336,388,401` |
| L3 | Espera indefinida de rede ou IndexedDB, identidade da fila, descarte de HTTP 400 e repetição concorrente permanecem no saldo da fila anterior. `app/static/pwa.js:46–60,107–179` |
| L4 | Recusas de cadastro e deduplicação já existentes na API permanecem. A porta HTML antiga aceita foto opcional, mas carece da mesma marcação inline de selfie ausente. `app/api/views_core.py:392–431,539–554`, `app/ponto/services/triagem_batida.py:767–785` |
| L5 | As promessas gerais sobre supervisão por GPS e entrega automática da fila excedem as condições efetivamente garantidas pelo código. `app/templates/ponto/bater_ponto_v2.html:100,128`, `app/ponto/services/geofence.py:264–344`, `app/static/pwa.js:166–179` |
| L6 | A guarda da lei tem cobertura textual parcial. Seu chamador efetivo no pre-push está [nao verificado]. `app/scripts/check_a_lei_batida.py:4–6,23–39` |

**L-111:** `estadoPermissao` foi retirado junto com seu antigo chamador. `garantirRequisitos`, `capturarFrame` e `abrirCamera` mantêm chamadores. Sobrou o `return true` de `garantirRequisitos`, cujo valor já não é consultado. Pode ser retirado em `app/templates/ponto/bater_ponto_v2.html:342`. Nenhuma função de produção tornada órfã pela peça foi identificada na leitura. `app/templates/ponto/bater_ponto_v2.html:261–342,380`, `app/docs/LEIS.md:139`

PERGUNTAS DE LEI: 0

## 30/12 07:44 · sessao 3226aa08d345 · UNIFORMES · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suíte e RED | onde: app/colaboradores/services/uniformes.py:35

Cura e teste entregues na cópia. `recorte` reutiliza a consulta de postos visíveis, conforme V-1 e V-2. `app/colaboradores/services/uniformes.py:31-37`

**Numstat**

```text
7   4   app/colaboradores/services/uniformes.py
25  1   app/colaboradores/tests/test_uniformes.py
```

**Três defeitos para o RED**

Trecho literal comum aos três mutantes (`app/colaboradores/services/uniformes.py:35`):

```python
desativado = Q(posto__ativo=False) & (Q(posto__empresa=F('colaborador__empresa')) | Q(todos))
```

- **R1** — trocar por `desativado = Q(posto__ativo=False)`. Deve cair `test_recorte_posto_desativado_outra_empresa`, nas contas de supervisão. `app/colaboradores/tests/test_uniformes.py:229-250`
- **R2** — trocar por `desativado = Q(posto__ativo=False) & Q(posto__empresa=F('colaborador__empresa'))`. Deve cair o mesmo teste, na conta DP. `app/colaboradores/tests/test_uniformes.py:241-244`
- **R3** — trocar por `desativado = Q(posto__ativo=False) & Q(todos)`. Deve cair `test_recorte_gaveta_pdf_e_ato`. `app/colaboradores/tests/test_uniformes.py:200`

Sintaxe e `git diff --check` conferidos. Suíte, RED, mutantes e contagem de consultas [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:42 · sessao f0aa608cb66c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: completar a guarda de reversao e executar o portao | onde: app/chamados/signals.py:158

**1. Conferência do aval**

- Arquivo mensal: contrato reduzido, teto 400/500, censo prévio e ordem compatíveis com as regras vivas. `.claude/skills/fila-e-dossie/SKILL.md:34`
- Rito de construção e pouso compatível. `.claude/skills/cura-e-selos/SKILL.md:50`, `.claude/skills/raias-e-pouso/SKILL.md:45`
- Limpeza: prevalecem as quatro partes do aviso x_5, totalizando 405/820, com as condições da retirada preservadas. `app/docs/CORTES.md:2118`
- Haiku: medir em cópia, mantendo o modelo em produção, respeita a proibição vigente. `app/docs/CORTES.md:2953`

**2. Encerramento dos 166**

- Sem escrita financeira direta. Opera com o cartório calado. A retirada de aprovação pertence à reabertura financeira. `app/chamados/services/competencia_trancada.py:202`, `app/ponto/services/fechamento.py:1835`
- Fecha disputa pela porta própria, após consultar o juiz. `app/chamados/services/competencia_trancada.py:232`
- **A divergência da primeira conferência está resolvida pelo portão proposto**, condicionada à sua execução efetiva. O zero de regularizações informado em x_6 elimina a retomada naquele universo. `app/chamados/services/regularizacao_ext.py:222` — produção [nao verificado].

**3. Observações**

1. O comando mede novamente no apply. O portão precisa assegurar os IDs autorizados e o zero de regularizações até a execução do signal. `app/chamados/services/competencia_trancada.py:190`, `app/chamados/signals.py:158`
2. A lista guardada é insuficiente para reversão exata. Falta **urgencia_original** e, para restauração literal, `atualizado_em`. `app/chamados/models.py:524`, `:264`
3. Guardar também os demais campos de fechamento da disputa e os carimbos das perguntas alcançadas pelo S144. `app/chamados/models.py:2401`, `app/chamados/services/materializacao.py:2624`
4. Guardar a situação anterior da Pauta do DP e identificar eventual Pauta criada pelo comando. `app/chamados/services/competencia_trancada.py:247`
5. Conferir contagens e valores gravados antes e depois, pois contagens iguais podem esconder alterações. `CLAUDE.md:194`
6. Encontrar o aval de 30/12 registrado na cópia, conferir a lista integral e confirmar o resultado do apply permanecem [nao verificado].

## 30/12 07:40 · sessao 23804281f8b1 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | lista 12 | proximo: separar 3f | onde: app/chamados/views.py:240

## 1. B1 — CURADO na abertura bem-sucedida

A rota web grava uma nota com o usuário autenticado, autoria `colaborador`, origem `pessoa` e `lido_dp_em` nulo. Entra em Mensagens quando o chamado pertence à fila padrão. `app/chamados/views.py:223-241`, `app/chamados/models.py:1895-1903`, `app/chamados/services/painel.py:238-242,348-349,504-520`.

A conversa do titular não carimba a leitura pelo DP. `app/chamados/views.py:269-275`.

**Bloqueio 1 — FALTA atomicidade.** O nascimento confirma sua transação antes da gravação da nota. Se esta falhar, permanece o chamado com descrição, possivelmente com push enviado e ticket GLPI criado. O POST termina em erro sem confirmação de sucesso. A apresentação exata do erro está [nao verificado]. `app/chamados/models.py:1156-1196`, `app/chamados/services/abertura.py:47-118`, `app/chamados/services/nota.py:107-108`, `app/chamados/views.py:240-241`.

Conserto literal em `app/chamados/services/abertura.py:19-66`, recebendo `autor_user=request.user` da view e colocando a criação existente dentro de `with transaction.atomic():`. Ainda dentro da transação, antes dos avisos:

```python
        if local is not None and autor_user is not None:
            _nota.anexar_ocorrencia(local, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=autor_user, origem_mensagem_dp='pessoa')
```

Retirar a chamada de `app/chamados/views.py:240`.

## 2. Quem reage à nota

- **CURADO — celular.** Mensagem nova ao titular exige autoria DP/RH. `app/chamados/services/pergunta_no_app.py:134-150`.
- **CURADO — balão do topo.** O administrativo continua dependente dos verbos. `app/chamados/services/verbos.py:20-52`.
- **CURADO — prazo.** A referência continua sendo a última resposta do DP ou o nascimento. `app/chamados/services/sla.py:17-45`.
- **DIFERE — IA.** O histórico passa a receber a fala. Resposta automática decorrente disso [nao verificado]. `app/chamados/services/historico.py:64-85`.
- **CURADO — reabertura automática.** A porta da nota apenas insere o registro. A cura antiga de ausências exige execução explícita com `--apply`. `app/chamados/services/nota.py:107-117`, `app/config/crons.py:1601-1602`.

**Bloqueio 2 — FALTA distinguir texto humano de cobrança.** A descrição livre agora alcança quatro consultas que reconhecem cobrança exclusivamente pelo prefixo do conteúdo. Pode produzir falsa cobrança realizada, impedir cobrança legítima e alterar o placar de aceite, inclusive sua camada de respondidos. Antes, o texto dessa abertura web ficava na descrição. `app/chamados/views.py:240`, `app/chamados/views_cobrar.py:48-50,95-99`, `app/chamados/services/verbos.py:300-362`, `app/chamados/services/painel.py:372-376`.

Conserto literal nas quatro consultas, acompanhando a autoria da nota verdadeira em `app/chamados/views_cobrar.py:123-126`:

```python
autor_tipo='dp_rh', origem_mensagem_dp='sistema',
```

Compatibilidade com todas as cobranças históricas [nao verificado].

## 3. Outras portas

**CURADO.** A busca na cópia encontrou uma única chamada de produção a `abrir_chamado_local`, a própria abertura web. O aplicativo usa `ChamadoColaborador.criar` e grava sua própria nota. `app/chamados/views.py:223-240`, `app/chamados/services/abertura.py:19`, `app/api/views.py:2134-2149`.

## 4. Verbo

**CURADO.** A expressão com `:=` equivale às duas linhas substituídas em x_4, inclusive para chave ausente e valores que provocariam `TypeError`. A diferença relativa a valores vazios não hasháveis da base anterior continua na LISTA. `app/chamados/services/painel.py:475-479`, `app/chamados/catalogo/natureza.py:57-75`.

## 5. B2 — FALTA comprovação integral

O dado x_6 informa 1.068 testes verdes e cinco mutantes reprovados. Execução independente [nao verificado]. [nao verificado]

- **CURADO** — volume, ordem inicial, última fala, hora, negrito, ponto e leitura. Asserções apresentadas em `x_7_ensaio_descartavel.py::test_600_pessoas_seis_itens` [nao verificado].
- **CURADO** — limites de tempo passaram a ser asserções e as três telas passaram a ser solicitadas. `x_7_ensaio_descartavel.py::test_tempo_de_servidor`, `test_ensaio_fotos` [nao verificado].
- **FALTA** — recortes ainda aceitam subconjuntos incorretos com 25 pessoas elegíveis e a mesma quantidade arredondada de páginas. A segunda página aceita IDs diferentes dos esperados desde que não se repitam. `app/chamados/services/painel.py:330-358`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`.
- **FALTA** — fotos efetivas, conteúdo delas e tempos anteriores na mesma cena. x_6 apresenta somente o resultado dos testes [nao verificado]. [nao verificado]

**Bloqueio 3 — Pronto incompleto.** `CLAUDE.md:167-171`. Conserto literal no ensaio, preparando os conjuntos e a ordem esperados independentemente a partir da cena:

```python
self.assertEqual(lido['ids'][v], esperados[v][:25])
self.assertEqual(ids_de_todas_as_paginas[v], esperados[v])
self.assertEqual(dois['chamados'], esperados_detalhada[25:50])
```

Anexar as seis fotografias efetivas e as medidas comparáveis de antes e depois [nao verificado].

## 6. Mesma classe

- **Bloqueio 1 — mesma classe sim.** A fala continua podendo ficar sem nota pelo caminho excepcional. `app/chamados/views.py:240`.
- **Bloqueio 2 — mesma classe não.** A nova escrita alcança um leitor de cobrança por conteúdo. `app/chamados/views_cobrar.py:48-50`.
- **Bloqueio 3 — mesma classe sim.** Asserções ainda permitem tela incorreta. `CLAUDE.md:167-171`.

## 7. Tetos e LISTA

Produto projetado 350/350, testes 450/450 conforme x_3 e x_4. Numstat independente [nao verificado]. [nao verificado]

1. Contagens antigas. `app/chamados/services/painel.py:212-229`.
2. Raio-X em Mensagens. `app/templates/chamados/painel_gestao.html:606-610`.
3. Foco e rolagem. `app/templates/chamados/painel_gestao.html:304-312,647-654`.
4. Coincidências históricas sem origem. `app/chamados/services/painel.py:509-513`.
5. Devolver após recusa concorrente. `app/chamados/views_arquivar.py:90-91`.
6. L-111 — portas antigas `arquivar_chamado` e `arquivar_lote` sem chamador de interface encontrado. Uso externo [nao verificado]. `app/chamados/urls.py:41-43`.
7. Verbo vazio não hashável em memória. `app/chamados/services/painel.py:478`.
8. L-111 — referências residuais `g.chamados` e `g.tem_proposta`. `app/templates/chamados/partials/_lista_resumo.html:49,53`.
9. Descrição duplicada na nota. `app/chamados/views.py:240`.
10. Comentários exclusivamente no GLPI. `app/chamados/views.py:330-364`.
11. Os 789 chamados antigos sem nota, conforme dado fornecido [nao verificado].
12. Avisos automáticos do colaborador contam como não lidos, mesmo com última fala vazia. Comportamento expressamente esperado pelo teste existente. `app/chamados/tests/test_central_rapida.py:165`, `app/chamados/services/painel.py:238-242`.

## 8. Menor pedaço independente

**3f.** Retirar a abertura automática da primeira conversa, preservando os destinos explícitos e a guarda `so_filtro=1`. `app/templates/chamados/painel_gestao.html:437-451`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`. Certificação isolada [nao verificado]. O teto encerrado determina a redução. `CLAUDE.md:277-281`.

PERGUNTAS DE LEI: 0

## 30/12 07:40 · sessao 489818836cf7 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 5 | defeitos 14 | proximo: corrigir e provar os bloqueios | onde: app/core/intake_operador.py:141

Conferência estática. Resultado da suíte, medições com Haiku e hash Git da cópia [nao verificado]. [nao verificado]

## 1. Ponto a ponto

- **W-1 — cumprido.** Regras do protótipo preservadas e busca exata pelo código implementada. `app/core/intake_operador.py:29`, `app/colaboradores/services/troca_pelo_chat.py:29`.
- **W-2 — parcial.** A guarda existe, mas só atua quando `_quem` devolve `None`. Joana pode ser reconhecida como Ana antes de chegar à guarda. `app/core/intake_operador.py:141`, `app/core/intake_operador.py:228`.
- **W-3 — cumprido nos pontos prescritos.** Visibilidade na prévia e no sim, propriedade do período, recorte e juiz do lote. Há regressão no lembrete de outra consulta. `app/core/views_ia.py:166`, `app/core/views_ia.py:190`, `app/core/views_ia.py:475`, `app/core/views_ia.py:564`, `app/core/views_ia.py:719`.
- **W-4 — cumprido.** Remove `ambig` antes de consultar o modelo. `app/core/intake_operador.py:322`.
- **W-5 — cumprido.** Máscara recursiva aplicada ao corpo e conversa opaca preservada. `app/core/intake_operador.py:163`, `app/core/intake_operador.py:329`.
- **W-6 — parcial.** Identidade, trava, consumo estrito e auditoria implementados. A identidade corrente da sessão deixou de ser conferida sob a trava. `app/core/views_ia.py:155`, `app/core/views_ia.py:512`, `app/core/views_ia.py:917`, `app/core/views_ia.py:927`.
- **W-7 — cumprido.** Três linhas para homônimos visíveis. `app/core/views_ia.py:516`.
- **W-8 — cumprido no arquivo novo.** 384 linhas. Numstat contra a base e teto global [nao verificado].

### Diferenças perante x_3

| Linha na cópia | Alteração | Resultado |
|---|---|---|
| `app/core/intake_operador.py:29` | Docstrings e espaços retirados nas funções | Igual |
| `app/core/intake_operador.py:24` | COMUNS | Muda continuidade, W-2 |
| `app/core/intake_operador.py:115` | Horas incorporadas ao retorno | Igual para entradas válidas |
| `app/core/intake_operador.py:203` | Atribuição encadeada dos períodos | Igual |
| `app/core/intake_operador.py:207` | Extração de `_trechos` | Igual |
| `app/core/intake_operador.py:220` | Uso de `_trechos` | Igual |
| `app/core/intake_operador.py:222` | Incorporação condicional do intervalo | Igual |
| `app/core/intake_operador.py:228` | Reconhecimento da pessoa pela sobra | Muda continuidade, W-2 |
| `app/core/intake_operador.py:252` | Atribuição condicional de certeza ou ambiguidade | Igual pela porta, após W-4 |
| `app/core/intake_operador.py:284` | Separação dos campos e trechos | Igual |
| `app/core/intake_operador.py:301` | Tabela de formatos e tipo do nome | Igual para ferramentas válidas |
| `app/core/intake_operador.py:314` | Atribuição conjunta dos relógios | Igual |
| `app/core/intake_operador.py:322` | Retirada de ambiguidade anterior | Muda lembrete, W-4 |
| `app/core/intake_operador.py:361` | Junção das correções | Igual |
| `app/core/intake_operador.py:378` | Junção das frases de períodos | Igual |

Nenhuma alteração de resposta fora de W-2 a W-6 identificada nesse confronto estático. Repetição dos 100 pedidos [nao verificado].

## 2. RED a RED

| RED | Teste em `app/core/tests/test_ia_operador.py` | Cobertura faltante |
|---|---|---|
| 1 | `test_completa_ou_substitui_acao_aberta`:258 | Terceira linha da tabela falha pela semelhança Joana/Ana. |
| 2 | Mesmo teste:265 | Confirmação posterior da nova ação. | [nao verificado]
| 3 | Mesmo teste:266 | Continuidade com quantidade e hora por extenso. | [nao verificado]
| 4 | `test_nomes_e_situacoes`:224 | Identidade explícita concorrendo com outro nome escrito. |
| 5 | `test_visibilidade_perdida_na_previa_e_no_sim`:406 | Consulta de outro assunto após perder visibilidade. |
| 6 | `test_periodo_de_outra_pessoa`:421 | Período alheio com quantidade preenchida pelo sistema. |
| 7 | `test_lote_usa_a_fila_de_hoje_com_o_escopo`:192 | Executor real e lote inteiramente fora da visão. |
| 8 | `test_cpf_mascarado_e_resolvido`:377 | Documento em ação aberta. |
| 9 | `test_confirmacao_retirada_antes_do_escritor`:388 | Escritor falhando depois do consumo e concorrência com substituição da prévia. |
| 10 | `test_botoes_da_previa_velha_e_viva`:349 | Botão antigo durante requisições concorrentes. |
| 11 | `test_dias_declarados_e_tipo_ausencia`:114 | Confirmação posterior do tipo faltante. |
| 12 | `test_datas_soltas_e_ancora`:305 | Escrita posterior das duas datas. |
| 13 | `test_regras_de_data_e_escala`:468 | Ambiguidade além dos primeiros vinte achados. |
| 14 | `test_escala_horarios_e_linha`:331 | Hora inventada coincidente com número de outra natureza. |

## 3. O que se perdeu — LISTA

- **L1.** Recuperação de formato inválido e preservação dos resultados anteriores. O antigo teste foi substituído pela correção semântica, conforme comportamento do protótipo. `app/core/tests/test_ia_operador.py:159`, `app/core/intake_operador.py:337`.
- **L2.** Asserção de ausência da proposta na sessão persistida durante o escritor. Agora se verifica a auditoria durante o escritor e a ausência após a requisição. `app/core/tests/test_ia_operador.py:392`, `app/core/tests/test_ia_operador.py:402`.
- **L3.** As expressões completas de folga passada/futura e os dias intermediários dos intervalos de férias e ausência deixaram de ser diretamente testados. `app/core/tests/test_ia_operador.py:474`.
- **L4.** A confirmação da prévia nova na cena do botão velho passou a usar escritor dublado. `app/core/tests/test_ia_operador.py:358`.
- **L5.** Numstat da peça inteira [nao verificado].

A retirada da asserção que exigia manter o nome visível na lista de ambiguidade corresponde a W-4. `app/core/tests/test_ia_operador.py:247`.

## 4. Defeitos a plantar

Cada troca é independente. Quedas indicadas por inspeção das asserções, execução [nao verificado].

### Pessoa trocada na ação aberta
arquivo: app/core/intake_operador.py:228
antes:
```python
    if candidatos is None and de_quem:
```
depois:
```python
    if candidatos is None and de_quem and campos.get('colaborador') is None:
```
teste: OperadorTests.test_completa_ou_substitui_acao_aberta [nao verificado]

### Visibilidade na prévia
arquivo: app/core/views_ia.py:474
antes:
```python
    colab = visiveis.filter(pk=estado.get('colab')).first()
```
depois:
```python
    colab = visiveis.model.objects.filter(pk=estado.get('colab')).first()
```
teste: OperadorTests.test_visibilidade_perdida_na_previa_e_no_sim [nao verificado]

### Visibilidade no sim
arquivo: app/core/views_ia.py:166
antes:
```python
    if proposta.get('colab') and not get_colaboradores_visiveis(request.user).filter(pk=proposta['colab']).exists():
```
depois:
```python
    if proposta.get('colab') and not get_colaboradores_visiveis(request.user).model.objects.filter(pk=proposta['colab']).exists():
```
teste: OperadorTests.test_visibilidade_perdida_na_previa_e_no_sim [nao verificado]

### Período alheio na prévia
arquivo: app/core/views_ia.py:564
antes:
```python
    periodo = PeriodoAquisitivo.objects.filter(pk=lidos['periodo'], colaborador_id=estado['colab']).first()
```
depois:
```python
    periodo = PeriodoAquisitivo.objects.filter(pk=lidos['periodo']).first()
```
teste: OperadorTests.test_periodo_de_outra_pessoa [nao verificado]

### Período alheio no sim
arquivo: app/core/views_ia.py:719
antes:
```python
    periodo = PeriodoAquisitivo.objects.filter(pk=proposta['periodo'], colaborador_id=proposta['colab']).first()
```
depois:
```python
    periodo = PeriodoAquisitivo.objects.filter(pk=proposta['periodo']).first()
```
teste: OperadorTests.test_periodo_de_outra_pessoa [nao verificado]

### Lote fora da visão
arquivo: app/core/views_ia.py:194
antes:
```python
    refs = [ref for ref in proposta['refs'] if ref in visiveis]
```
depois:
```python
    refs = proposta['refs']
```
teste: OperadorTests.test_lote_usa_a_fila_de_hoje_com_o_escopo [nao verificado]

### Juiz errado do lote
arquivo: app/core/views_ia.py:190
antes:
```python
    if _pode_validar_lote(request):
```
depois:
```python
    if not request.user.is_staff:
```
teste: OperadorTests.test_lote_usa_a_fila_de_hoje_com_o_escopo [nao verificado]

### Documento nos resultados
arquivo: app/core/intake_operador.py:165
antes:
```python
        return {k: _sem_documento(v, cpfs) for k, v in x.items()}
```
depois:
```python
        return {k: v if k == 'resultados' else _sem_documento(v, cpfs) for k, v in x.items()}
```
teste: OperadorTests.test_cpf_mascarado_e_resolvido [nao verificado]

### Consumo repetido
arquivo: app/core/views_ia.py:928
antes:
```python
            if not sessao or not identidade or LogAuditoria.objects.filter(acao='ia_sim', usuario=request.user, descricao=identidade).exists():
```
depois:
```python
            if not sessao or not identidade:
```
teste: OperadorTests.test_confirmacao_retirada_antes_do_escritor [nao verificado]

### Falha na gravação do consumo
arquivo: app/core/views_ia.py:930
antes:
```python
            evento('ia_sim', 'IntakeIA', 0, descricao=identidade, ator=request.user, estrito=True)
```
depois:
```python
            evento('ia_sim', 'IntakeIA', 0, descricao=identidade, ator=request.user, estrito=False)
```
teste: OperadorTests.test_confirmacao_retirada_antes_do_escritor [nao verificado]

### Botão velho
arquivo: app/core/views_ia.py:512
antes:
```python
            request.session[PROPOSTA_NA_SESSAO] = dict(p, intake_id=estado['id'], id=uuid4().hex)
```
depois:
```python
            request.session[PROPOSTA_NA_SESSAO] = dict(p, intake_id=estado['id'], id=estado['id'])
```
teste: OperadorTests.test_botoes_da_previa_velha_e_viva [nao verificado]

### Tipo sem testemunha
arquivo: app/core/intake_operador.py:268
antes:
```python
            certo = _lido(k, v, t, dias[t], a, lidos.get('data') or lidos.get('data_inicio')) if dias.get(t) else None
```
depois:
```python
            certo = _lido(k, v, t, dias[t], a, lidos.get('data') or lidos.get('data_inicio')) if dias.get(t) else v if k == 'tipo' else None
```
teste: OperadorTests.test_dias_declarados_e_tipo_ausencia [nao verificado]

### Nome em dúvida guardado
arquivo: app/core/intake_operador.py:322
antes:
```python
    (anterior or {}).pop('ambig', None)
```
depois:
```python
    pass
```
teste: OperadorTests.test_ambiguidade_perde_nome_invisivel [nao verificado]

### Hora que ninguém disse
arquivo: app/core/intake_operador.py:185
antes:
```python
        entrada = {k: v for k, v in entrada.items() if k == 'termo' or (h := re.match(r'\d+', v)) and {int(h[0]), int(h[0]) % 12} & ditos}
```
depois:
```python
        entrada = dict(entrada)
```
teste: OperadorTests.test_escala_horarios_e_linha [nao verificado]

## 5. BLOQUEIO

Critério aplicado conforme `CLAUDE.md:166`. [nao verificado]

**B1 — mistura de pessoa e RED obrigatório não atendido.** Na terceira linha do RED 1, `SequenceMatcher("joana", "ana").ratio()` vale 0,75. `_quem` aceita Ana, `candidatos` deixa de ser `None`, W-2 é pulado e a ação anterior conserva sua pessoa e escala. O teste exige substituição e ausência de prévia. `app/core/tests/test_ia_operador.py:264`.

Caminho: `/ia/perguntar/` (`app/core/urls.py:19`) → `app/core/views_ia.py:962` → `app/core/intake_operador.py:227` → `app/core/intake_operador.py:141` → `app/core/intake_operador.py:244` → `app/core/views_ia.py:505` → prévia de troca. Havendo confirmação, `app/core/views_ia.py:934` → `app/core/views_ia.py:1102`. Escrita efetiva [nao verificado].

**B2 — regressão de visibilidade.** Uma ação com pessoa definida perde visibilidade. A consulta seguinte de outro assunto pode enviar o nome anterior à mensageria e devolvê-lo no lembrete.

Caminho: `/ia/perguntar/` → `app/core/views_ia.py:962` → `app/core/intake_operador.py:318` → `app/core/intake_operador.py:331` → `app/core/intake_operador.py:365` → `app/core/intake_operador.py:383` → `app/core/intake_conversa.py:70`.

**B3 — regressão na confirmação concorrente.** Requisição com proposta antiga já carregada pode atravessar a trava depois de outra requisição substituir a prévia. A linha persistida existe, a identidade antiga continua inédita na auditoria e seu conteúdo corrente deixou de ser conferido.

Caminho: `/ia/perguntar/` → `app/core/views_ia.py:916` → `app/core/views_ia.py:927` → `app/core/views_ia.py:930` → `app/core/views_ia.py:934`. Interleaving em execução [nao verificado].

**B4 — regressão na unicidade da escala.** A busca conserva somente vinte escalas, mas a autorização da escolha deixou de conferir `total`. Uma candidata compatível além da vigésima pode ficar fora do julgamento.

Caminho: `/ia/perguntar/` → `app/core/intake_operador.py:187` → `app/core/intake_operador.py:188` → `app/core/intake_operador.py:258` → `app/core/views_ia.py:505` → `app/core/views_ia.py:1102`. Existência desse conjunto de escalas em produção [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 07:30 · sessao 785c3eaf5626 · O280 · verificador · origem=Code

RESUMO: sobra 1072 | duvida 750 | cabe não em 60/40 | proximo: completar o corte da sonda | onde: app/ponto/turnos.py:1331

Os números acima são os da classificação original de x_4. A separação definitiva ainda exige informação que x_5 não preserva. [x_4_medida.txt:139; x_5_sonda.py:24-49]

## 1. A REGRA

| Classe | Veredito | Fundamento |
|---|---|---|
| SOBRA | **SOBRA**, quando o par e seu dia estão comprovados | L-085, L-088, L-133 — LEIS.md:119,122,156 |
| V2 | **DÚVIDA DE VERDADE**, quando efetivamente falta a saída | L-088 — LEIS.md:122 |
| V8 | **MISTURADA**. Depende da autoridade que resolveu ou deixou disputado o papel | L-087, L-088 — LEIS.md:121-122 |
| V4 | **MISTURADA**. Depende de haver prova independente do dia | L-085, L-088 — LEIS.md:119,122 |
| V1 | **MISTURADA**. Depende de quais marcas motivaram a recusa | L-087, L-088 — LEIS.md:121-122 |
| V6 | **DÚVIDA DE VERDADE** enquanto a atribuição do par atravessar vínculo | L-132 — LEIS.md:155 |

**a) V8.** Existe autoridade anterior para o caso da ata incompleta. O pareador tradicional recebe a geometria quando a ata não descreve o turno inteiro. Essa cobertura está expressamente registrada na L-087 e implementada em `papel_por_minuto_da_ata`. A fatia 2 passou a publicar a entrada isolada dessa ata. [app/docs/LEIS.md:184; app/ponto/turnos.py:1754-1759]

- O juiz da batida informa o período incompleto e os marcos faltantes. [app/ponto/juiz_batida.py:351-360]
- A L-114 exige certificação pela regra. A L-115 resolve especificamente a saída posterior à pausa fechada, com condições próprias. [app/docs/LEIS.md:158-159; app/ponto/turnos.py:631-698,938-1022]
- No exemplo proposto, se a geometria existente comprova ambos os pares e a ata apenas descrevia parcialmente outro horário, fecham **365 + 305 = 670 min**. No exemplo efetivamente raspado, a volta é 13:57, portanto **669 min**. [x_4_medida.txt:94; app/ponto/turnos.py:1515-1541]
- Se existe disputa efetiva pela saída, permanece com o DP. O corte já existe. [app/docs/CORTES.md:3439; L-088]
- **Frase de separação:** ata incompleta cuja abstenção permite pareamento inequívoco pela autoridade existente é sobra. Papel efetivamente disputado é dúvida.

**b) V4.** A ausência anterior pertence inicialmente ao bloco anterior. Se também impede determinar o dia do segundo, a dúvida alcança ambos. O caso `15 aberto sem prova` exige expressamente essa resposta. [app/ponto/tests/test_o280_bateria_da_lei.py:6501-6502; L-085/L-088]

**c) V1.** A recusa deve alcançar as marcas cuja decisão comprometeu. Uma reivindicação concorrente, uma luz sem batida e uma lâmpada incerta são causas distintas. Havendo par independente comprovado, ele fecha. [app/ponto/turnos.py:1713,1735-1738,1884-1888; L-087/L-133]

**d) V2.** Sim. Entrada realmente nova deixa aberta a primeira. A segunda fecha quando possui saída própria e dia resolvido. [app/ponto/turnos.py:1466-1468; app/docs/LEIS.md:156; L-133]

**e) Ei/S.** Sim. No exemplo 07:00 E, 15:10 Ei, 19:02 S, a manhã fica aberta e a tarde fecha **232 minutos**, confirmados vínculo e dia. [x_4_medida.txt:57; app/docs/LEIS.md:122,156; L-088/L-133]

## 2. OS NÚMEROS

A contagem disponível, antes dos cortes adicionais, é esta. [x_4_medida.txt:4-139]

| Competência | Sobra na sonda | Dúvida na sonda | Total |
|---|---:|---:|---:|
| 10/2026 | 276 | 220 | 496 |
| 11/2026 | 283 | 173 | 456 |
| 12/2026 | 313 | 195 | 508 |
| 01/2027 | 200 | 162 | 362 |
| **Total** | **1.072** | **750** | **1.822** |

Dentro dos 750 estão 396 V2, 191 V8, 102 V4, 60 V1 e 1 V6. Dos V8, 151 são `E, dia alternado completo, recusada False`. São candidatos à sobra, cujo veredito individual está [nao verificado]. [x_4_medida.txt:19-24,42-45,92-105,129-139]

**Cortes que faltam em x_5:**

- `fis = [b for b in t.batidas if b.pk != e.pk]; s = fis[-1] if fis else None` — capturar a saída efetivamente julgada antes de 1561. A última marca pode ser interna. [x_5_sonda.py:25; app/ponto/turnos.py:1548-1561]
- `if (prox.tipo or '').upper()[:1] != 'S':` — distinguir entrada efetiva, eco e marca carimbada pela ata. [x_5_sonda.py:31; app/ponto/turnos.py:1445-1468]
- `do_dia = [b for b in cru if papel.dias.get(minuto(b)) == de]` — registrar todos os papéis, reivindicantes, condição de ata incompleta, resultado geométrico e piso do par. Alternância gravada isoladamente é insuficiente. [x_5_sonda.py:32; L-087]
- `if de in recus: return 'V1 ata recusada no dia', '', s` — registrar motivo da recusa e PKs atingidas. [x_5_sonda.py:34]
- `if da != de and not prova and not longe and papel.vinculos.get(da) == papel.vinculos.get(de):` — distinguir dia civil de dia efetivamente julgado e registrar a saída anterior antes da supressão. [x_5_sonda.py:46]

A tabela definitiva de dúvida verdadeira e sobra está [nao verificado].

## 3. A CAUSA

- Anterior sem saída, mesmo dia (616): retorno antecipado `aberto` em 397, seguido da supressão em 1561. [app/ponto/turnos.py:396-397,1561]
- Anterior sem saída, acima de 26h (96): o retorno em 397 antecede o teto de 399. [app/ponto/turnos.py:396-400]
- Anterior sem saída, outro vínculo (2): o mesmo retorno antecede o corte de vínculo. [app/ponto/turnos.py:396-400]
- Anterior fechado, Ei/S (82): `Ei` perde a distinção de papel interno, `X` pode esconder a ida e `aberto` força borda. [app/ponto/turnos.py:902-904,1321-1337,1422]
- Anterior fechado, None/None (265): `fim_ant` desaparece quando o motivo anterior é `aberto`, mesmo existindo saída. [app/ponto/turnos.py:1331]
- Anterior fechado, dia anterior recusado (11): a interseção em 1331 invalida o fim anterior por inteiro. [app/ponto/turnos.py:1331]
- V8 recuperável: publicação parcial de entrada em ata aberta, que o consumo trata como borda externa. [app/ponto/turnos.py:1754-1759,1315-1319]
- V1 recuperável: a data recusada inteira transforma cada bloco em dúvida. [app/ponto/turnos.py:1558-1561]
- A recuperação posterior de saídas não corrige o motivo já gravado. [app/ponto/turnos.py:1548-1561]

## 4. O DESENHO

Primeiro degrau, restrito à propagação de dúvidas, com estimativa de **44 linhas de produto e 28 de teste** [nao verificado]. [nao verificado]

| Trecho | Alteração | P estimado |
|---|---|---:|
| `vao_da_jornada`, 393-400 | Examinar cortes comprovados de vínculo, entrada nova e envelope mesmo sem fim anterior. Preservar sobreposição e dia indeterminado. | 8 |
| `parear_turnos`, 1321-1337 | Preservar a saída efetiva e distinguir dúvida provisória. Permitir que a autoridade existente reconheça a pausa comprovada durante o consumo. | 12 |
| `parear_turnos`, 1548-1561 | Após os dois fechos existentes, consolidar as ligações com as saídas efetivas, usando `vao_da_jornada`. Preservar a dúvida localizada. | 24 |

O restante envolve autoria e recusa da ata, em `papel_por_minuto_da_ata:1713-1888`. Sua correção dentro das 16 linhas restantes está [nao verificado].

A proteção dos leitores tradicionais cabe nas guardas `jornada_v3` e `separadores_v3`. O único chamador produtivo encontrado de `vao_da_jornada` está dentro do ramo V3. [app/ponto/turnos.py:1316-1334,1553,1755; app/ponto/calculador/dia_e_pares.py:35]

**Casos da bateria em risco:**

- 01–03, 11, 12, 14, 21, 22, 24 — pausas, papéis e virada. [app/ponto/tests/test_o280_bateria_da_lei.py:6485-6516]
- 05–10, 15, 18, 20, 30–32, 34–36 — herança, prova de entrada, vínculo e envelope. [app/ponto/tests/test_o280_bateria_da_lei.py:6489-6528]
- 13, 15 sem prova, 17, 23, 26–29, 33 — dúvidas legítimas, piso e fechos recuperados. [app/ponto/tests/test_o280_bateria_da_lei.py:6499-6525]

## 5. OS CASOS

Minutos dos pares pelas horas raspadas, supondo confirmação do vínculo. Segundos e cadastro integral estão [nao verificado]. Aplicam-se L-085, L-087, L-088 e L-133.

| Cadastro: entrada/saída/pausa | Batidas | Resposta esperada |
|---|---|---|
| 07–19 / 14–15 | 07:00 E, 15:10 Ei, 19:02 S | 232; manhã aberta |
| 07–19 / 12–13 | 06:57 E, 13:35 S(Ei), 18:56 S | 321; manhã aberta |
| 11–23 / 16–17 | 06:58 E, 13:01 S, 13:58 E, 19:00 S | 363 + 302 |
| 10–22 / 16–17 | 09:53 E, 12:51 S(X), 13:52 Ei, 22:07 S | 178 + 495, pausa confirmada |
| 10–22 / 16–17 | 15/12 22:08 S; 16/12 09:56 E, 12:05 S | 129 no dia 16 |
| 10:20–19:29 / 14:40–15:40 | 14/12 07:00 E; 18/12 06:55 E, 13:01 S | 366 no dia 18; anterior aberto |

Fontes dos seis casos e de sua dúvida atual: x_4_medida.txt:54-73. Aprovação após alteração [nao verificado].

**Dois que continuam em dúvida:**

- Sem marcos nem ata: D 23:00 E, D+1 04:00 E, 08:00 S → dois abertos, nenhum minuto fechado até resolver o dia. [app/ponto/tests/test_o280_bateria_da_lei.py:6502]
- Cadastro 18–06, ata com saída incerta: 18:00 E, 06:00 S → zero minutos fechados, uma pendência. [app/ponto/tests/test_o280_bateria_da_lei.py:6499]

## 6. CABE NO TETO?

**Não é possível certificar sobra zero em 60/40 com o dado disponível.** O primeiro degrau ataca a propagação que fundamenta os 1.072 candidatos já classificados como sobra. Seu alcance efetivo permanece [nao verificado]. [app/ponto/turnos.py:1331-1337,1553-1561]

**Recomendação única:** completar a sonda com os cortes acima antes de autorizar a construção. As leis existentes permitem decidir os casos quando os fatos necessários estão disponíveis. [app/docs/LEIS.md:119-122,155-159; app/docs/CORTES.md:3439]

PERGUNTAS DE LEI: 0

## 30/12 07:30 · sessao 7444add69259 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 12 | proximo: leitura final APROVA-DIFF | onde: app/templates/core/partials/_supervisores_script.html:611

**Referências:** S = `app/templates/core/partials/_supervisores_script.html`, T = `app/core/tests/test_smoke_supervisao_campo.py`, Q = `app/templates/core/partials/_supervisores_quadros.html`, D = `app/templates/core/_drawer_generico.html`, V = `app/core/views_supervisao_campo.py`.

### 1. B2 — CURADO

A linha S:611 coincide literalmente com a decisão de x_3 e a aplicação de x_4. A devolução agora exige que o foco esteja no corpo da página ou dentro da gaveta fechada.

### 2. Os três estados do foco

| Foco ao terminar a fila | Resultado |
|---|---|
| Corpo da página | Devolve à seta do supervisor. S:312-318,611. |
| Dentro da gaveta fechada | Devolve à seta, com alternativa no quadro Supervisores. S:312-318,611. |
| Controle externo | Conserva o foco, inclusive durante a releitura. S:269-289,611. |

Escape fecha a gaveta e incrementa sua identidade. A primeira tentativa de devolver o foco encontra a raiz inerte. Ao terminar a fila, S:611 libera a raiz e devolve o foco. D:87-99, S:164,712-718.

Nenhum caminho impeditivo novo identificado na troca. Outra abertura continua protegida pela identidade da gaveta. S:611.

### 3. O teste — PROVA OS DOIS LADOS [nao verificado]

- Casca comum: exige foco na seta depois de Escape. T:1023-1024.
- Casca aplicativo: cria um campo externo, focaliza, escreve e exige a conservação do foco e do texto. T:1023-1024,455-465.
- `y7_rouba` retira precisamente a guarda acrescentada. O dado x_6 registra uma falha no teste correspondente. T:1018-1035. [nao verificado]
- Os dois estados restantes, corpo e interior da gaveta, são cobertos pela condição do código. Sua execução isolada está [nao verificado].

### 4. D4 — PROVADO pelo ensaio fornecido

O `cura_mouse` de x_6 passou nas duas cascas. O ensaio inicia o arrasto pelo mouse do Chromium, comprova a retirada da origem do DOM, verifica o destaque, os pedidos exatos, os números, o cancelamento sem POST e um novo arrasto bem-sucedido. S:491-535, T:400-465. [nao verificado]

A execução manual em produção está [nao verificado].

### 5. Tetos e L-111

- **Produto: 449/450.** Recontagem das entradas de x_5, incluindo S:611. A redução acrescentou zero linhas.
- **Teste: 500/500 informado.** As duas substituições conferem com x_4 em T:1023-1024. Contagem integral contra a base [nao verificado]. [nao verificado]
- A volta direta foi eliminada, inclusive `mostrarVolta` e o terceiro parâmetro. Restam os chamadores válidos em S:460 e `app/templates/colaboradores/partials/_postos_tabela.html`:14.
- Lápide 84 acertada. `app/docs/LAPIDES.md`:1071-1075.
- Permanece na lista o marcador `data-equipe-numero`, com leitores somente de teste localizados. `app/templates/core/partials/_supervisores_moldes_postos.html`:5, `app/core/tests/test_smoke_gaveta_do_posto.py`:107-122.

### 6. Subida

- **Página antiga + servidor novo:** as portas de gravação conservam o contrato. A releitura procura a raiz antiga e a gaveta perdeu elementos esperados pelo script antigo. Pode exigir F5. V:148-201, `app/templates/core/painel_campo.html`:15.
- **Página nova + servidor antigo:** a renderização mista omite controles sem `pode_editar` e sem URL de Habilitar. Uma página nova já aberta pode receber 404 ou falhar na releitura. Q:25-33, S:250,415-416.
- Execução das combinações em produção [nao verificado]. Permanece na lista decidida em x_3.

**Lista:** os dez itens de x_2 mais B1 (aviso concorrente, S:380-382,726) e B2 segundo caminho (Passar com zero postos, S:428,548-551). Sem novo bloqueio demonstrado.

Suíte integral e conferência dos donos em produção [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

_8727 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
