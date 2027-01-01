# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 18:45** · publicado em **01/01/2027 18:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 18:45 · sessao 37704fc1b2a0 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir concorrência e REDs | onde: app/ponto/livro_marcacao.py:52

Troca literal aplicada aos quatro arquivos autorizados, sem commit. Os quatro hashes conferem com `x_1_troca.patch`. Sintaxe e `git diff --check` conferidos. [nao verificado]

**Decisões**

| Decisão | Conferência |
|---|---|
| M-1 | Idade pelo relógio monotônico. `app/ponto/livro_marcacao.py:63` |
| M-2 | Segundo pedido sequencial zera a marca. `app/ponto/livro_marcacao.py:52` |
| M-3 | Passe de cinco minutos, consumido por DELETE. `app/ponto/livro_marcacao.py:56,67` |
| M-4 | Marca zerada antes da tentativa. `app/ponto/livro_marcacao.py:64` |
| M-5 | Demora integral descontada. `app/ponto/livro_marcacao.py:61,70` |
| M-6 | Casos acrescentados e nomes do teste antigo fornecidos. `app/ponto/tests/test_livro_da_marcacao.py:197-223`, `app/ponto/tests/test_dia_batida_c1.py:107` |

Conferi pelo `git diff` a expectativa corrigida para `['E', 'S']`. `app/ponto/tests/test_livro_da_marcacao.py:195`.

**Discordâncias**

Ainda identifico dois caminhos concorrentes capazes de deixar uma confirmação sem linha:

- Dois pedidos simultâneos podem encontrar a sessão sem marca e criar passes distintos. `app/ponto/livro_marcacao.py:52-56`.
- Duas confirmações podem carregar a mesma marca antes de uma delas falhar ao apagar o passe. A segunda ainda pode consumir o passe sobrevivente. `app/ponto/livro_marcacao.py:61-69`.

Os testes `pedidos juntos` e `passe quebrado` exercitam esses casos sequencialmente. `app/ponto/tests/test_livro_da_marcacao.py:201-221`. Reprodução concorrente [nao verificado].

**RED-CERTO — mutantes para a sessão conferir**

- B1 — permitir substituir a marca do primeiro pedido. `app/ponto/livro_marcacao.py:52`.
- B2 — aceitar DELETE com zero linhas removidas. `app/ponto/livro_marcacao.py:67`.
- B3 — restaurar a idade pelo relógio civil. `app/ponto/livro_marcacao.py:29,63`.
- B4 — devolver somente a demora do INSERT. `app/ponto/livro_marcacao.py:70`.
- Passe quebrado — retirar o zeramento anterior ao consumo. `app/ponto/livro_marcacao.py:64`.
- Teste C1 — retirar `context` ou `datetime` do quadro de nomes. `app/ponto/tests/test_dia_batida_c1.py:107`.

Na BASE, `relogio voltou` e `passe quebrado` referenciam símbolos introduzidos pela cura. O motivo semântico desses REDs precisa de conferência. `app/ponto/tests/test_livro_da_marcacao.py:216-218`.

**Teto medido por `git diff --numstat HEAD~1`**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto, incluindo migration | 227 | 240 |
| Testes | 370 | 370 | [nao verificado]

Maior linha acrescentada: 224 colunas.

Suíte, mutantes, banco e latência [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/livro_marcacao.py:27, testemunha=passe e linha do livro, RED=app/ponto/tests/test_livro_da_marcacao.py:197, quem-mais-le=três portas e contagem do vigia, juizes novos=0, padrao=Single Source of Truth.

## 01/01 18:44 · sessao 5d5af94f2b70 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: suíte do comboio com confirmação nominal da A16 | onde: app/core/tests/test_contract_direcao_a16.py:112

1. **Sim.** Os cinco hashes de blob conferem com x_1. A reversão do deslocamento do import reproduz exatamente `bb94b22615`, hash anterior de x_2. `x_2_so_a_volta.patch:1-20`
2. **Sim.** O único uso de `janela_atual` está imediatamente depois do import local, sob a mesma condição. Nos demais caminhos, `fim` permanece `None`. `app/chamados/services/acoes_chamado.py:564-576`
3. **Sim na cópia.** A função já existe e possui consumidores anteriores à peça. `app/ponto/janelas.py:72-75`, `app/chamados/views.py:1089-1090`. Versão efetivamente implantada [nao verificado].
4. **Nenhum teste encontrado** substituindo `acoes_chamado.janela_atual`. As substituições encontradas apontam para o módulo de origem. `app/chamados/tests/test_e4b_c6_memoria.py:140,273`
5. **Os 14 defeitos foram detectados.** Cura verde com 7.294 testes e dois pulados. `x_5_placar.txt:1-16` [nao verificado]
6. **A16 respeitada pelo código.** O detector exclui imports internos às funções. `app/core/tests/test_contract_direcao_a16.py:85-121`. Resultado nominal da A16 e RED do import no topo [nao verificado].

Fila anterior de dois itens mantida. `x_6_leitura_anterior.md:1`

## 01/01 18:43 · sessao 1a0293f5fd2f · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 10 | proximo: suíte do comboio e leitura final APROVA-DIFF | onde: app/docs/CORTES.md:5041

**1. O ponto que segurava fechou**

- Clicar no nome focaliza `button.pos-nome`. O clique chega à linha e abre o posto, preservando o botão como origem do foco. `app/templates/colaboradores/partials/_postos_tabela.html:14-17`, `app/templates/core/_drawer_generico.html:18`.
- Na gaveta do posto, o foco permanece no botão de origem até clicar em Abrir. Nesse momento, o botão da pessoa recebe foco, mas a guarda preserva a origem externa. `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/core/_drawer_generico.html:18`.
- A ficha recebe foco em `[data-colab-painel]`. Esc fecha a gaveta e devolve o foco ao botão do posto. A prova cobra exatamente isso. `app/templates/core/_drawer_generico.html:40-45,100-120`, `app/colaboradores/tests/test_gaveta_da_ficha.py:39,83-87`.
- Pelo teclado, Enter no botão percorre o mesmo caminho. Pela célula comum, falta uma origem focalizável e a volta pode cair no `body`. Fila, pois essa limitação já existia. Percurso completo pelo teclado [nao verificado]. `app/colaboradores/tests/test_postos_no_modelo.py:23-28,53`.

**2. Convivência das peças**

- Os hashes dos cinco arquivos de produto coincidem com os índices de `x_1_peca.patch`. A volta altera somente testes. `x_2_so_a_volta.patch:1-27`. [nao verificado]
- Classes `pos-*` e `colab-*` distintas. O posto usa abas `posto-*`. A moldura depende do painel vigente e o título é decidido centralmente. Nenhum atropelo encontrado. `app/templates/colaboradores/postos.html:5-20`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:5,31-36`, `app/static/css/hasner-ponto.css:413-452`, `app/templates/core/_drawer_generico.html:15-22`.
- Após uma gravação no posto, a atualização das células pode substituir o botão guardado. Cai na pendência já registrada de origem desaparecida. `app/templates/colaboradores/partials/_gaveta_posto_script.html:261-265,273-280`.

**3. Testes** [nao verificado]

- Nenhuma conferência removida. Saiu o `tabIndex` artificial e entrou a conferência do botão verdadeiro. `app/colaboradores/tests/test_gaveta_da_ficha.py:83-87`.
- O `contains` simulado apenas permite executar a cena antiga. A conferência dos três caminhos de retorno permanece. `app/colaboradores/tests/test_volta_calendario_drawer.py:31,74-76`.

**4. Placar**

- Cinco curas verdes, 64 testes contabilizados nas corridas, possivelmente repetidos. Os 23 defeitos caíram com `certo=sim`, inclusive v2 e v5. `x_5_placar.txt:1-28`. [nao verificado]
- Correspondência de cada cura com seu módulo e mensagem exata de cada falha [nao verificado]. O placar fornece contagens e nomes de testes, sem os erros completos. `x_5_placar.txt:1-28`. [nao verificado]

**5. Demais portas**

- Colaboradores, Folha, Benefícios e GPS preservam as conferências anteriores, inclusive os 30 dias da Folha e as respostas atrasadas. `app/colaboradores/tests/test_gaveta_da_ficha.py:30-81,85-86,119`.

**Fila:** nove pendências anteriores (`x_6_leitura_anterior.md`) mais a volta pela célula comum de Postos e sua prova completa pelo teclado. `app/templates/colaboradores/partials/_postos_tabela.html:14-17`. Fotografias e execução independente [nao verificado].

## 01/01 18:42 · sessao af0a00fc9101 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir contraexemplos e REDs | onde: app/ponto/livro_marcacao.py:52

Troca literal aplicada aos quatro arquivos autorizados, sem commit. Sintaxe conferida. [nao verificado]

**Decisões**

| Decisão | Conferência por leitura |
|---|---|
| M-1 | Relógio monotônico adotado. `app/ponto/livro_marcacao.py:29,63` |
| M-2 | Segundo pedido sequencial zera a marca. Concorrência ainda descoberta. `app/ponto/livro_marcacao.py:52` |
| M-3 | Passe criado e consumido por DELETE. `app/ponto/livro_marcacao.py:56,67` |
| M-4 | Marca zerada antes da tentativa de consumo. Ressalva concorrente. `app/ponto/livro_marcacao.py:64-69` |
| M-5 | Demora integral medida na porta. `app/ponto/livro_marcacao.py:61,70` |
| M-6 | Casos acrescentados e nomes do teste antigo fornecidos. `app/ponto/tests/test_livro_da_marcacao.py:197-223`, `app/ponto/tests/test_dia_batida_c1.py:107` |

**Discordâncias**

Ainda existem caminhos capazes de deixar confirmação sem linha.

- Dois pedidos simultâneos podem ler a sessão sem marca e criar passes distintos. A confirmação do segundo pode consumir seu passe. `app/ponto/livro_marcacao.py:52-56`.
- Se duas confirmações carregarem a mesma sessão e a primeira falhar no DELETE, a segunda poderá consumir o passe sobrevivente. `app/ponto/livro_marcacao.py:61-69`.
- O teste antigo de saída com pendência exige `['E', 'S', 'E']`. A saída conserva a marca e a confirmação seguinte pode consumir o passe, produzindo `['E', 'S']`. `app/ponto/tests/test_livro_da_marcacao.py:182-195`, `app/ponto/livro_marcacao.py:61-69`.

Reprodução executada [nao verificado]. Mantive a troca literal conforme determinado.

**RED-CERTO**

Mutantes para a sessão conferir:

- B1: permitir substituir o primeiro pedido. `app/ponto/livro_marcacao.py:52`.
- B2: aceitar DELETE com zero linhas removidas. `app/ponto/livro_marcacao.py:67`.
- B3: restaurar a idade pelo relógio civil. `app/ponto/livro_marcacao.py:29,63`.
- B4: devolver apenas a duração do INSERT. `app/ponto/livro_marcacao.py:69-70`.
- Passe quebrado: retirar o zeramento antes da tentativa. `app/ponto/livro_marcacao.py:64`.

Na BASE, os casos `relogio voltou` e `passe quebrado` referenciam símbolos ausentes. O motivo semântico do RED requer conferência. `app/ponto/tests/test_livro_da_marcacao.py:216-218`.

**Teto medido por `git diff --numstat HEAD~1`**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto, incluindo migration | 227 | 240 |
| Testes | 370 | 370 | [nao verificado]

Maior linha acrescentada: 224 colunas.

Três hashes conferem com o anexo. O teste do livro resultou em `3ec3497ea1`, enquanto o anexo informa `91df005d00`. A troca textual contém uma substituição por linha idêntica em `app/ponto/tests/test_livro_da_marcacao.py:195`. Origem da divergência [nao verificado].

Suíte, mutantes e banco [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/livro_marcacao.py:27, testemunha=passe e linha do livro, RED=app/ponto/tests/test_livro_da_marcacao.py:197, quem-mais-le=três portas e contagem do livro, juizes novos=0, padrao=Single Source of Truth.

## 01/01 18:40 · sessao 1f52f6856ea7 · ENTRADA-LOTE55-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/api/views.py:1585

O arquivo x_1_linhas.md não estava na cópia. As 18 linhas fornecidas correspondem ao BACKLOG atual. Hash sem confirmação independente [nao verificado].

**Regra de entrada.** Menos de 10 pessoas afetadas, sem dinheiro errado já exportado, encerra a obra independente. Motor, escala e vínculo exigem aval próprio. Teto das entradas encerradas ou estacionadas: zero voltas de construção. CLAUDE.md:123,194,263,270-283.

### Leitura e consultas propostas

**Base das consultas B.** Para `(m,a)` em `[(12,2026),(1,2027)]`, percorrer `Empresa.objects.all()`, obter `i,f=janela_fechamento(m,a,e)` e `C=Colaborador.objects.filter(empresa=e)`. Para cada conjunto S de pares distintos, contar `N(S)=(len({c for c,d in S}),len(S))`, pessoas e dias-pessoa. Nenhuma consulta foi executada. app/ponto/janelas.py:66, app/colaboradores/models.py:323.
**Abreviações.** `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f))`; `DP=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador__empresa=e)`; `D(c)` são os dias da janela retornados por `espelho_do_colab(c,hoje,i,f,agora=agora)`; fixar `agora=timezone.now()`. app/chamados/models.py:3038-3061, app/ponto/models.py:320-356, app/ponto/services/espelho.py:1293.
As medidas históricas abaixo constam dos registros da cópia. Impacto efetivo nas competências 12/2026 e 01/2027 [nao medido]. Para instrumentos e corridas sem registro persistido, a consulta mede exposição quando possível.

- **2292 — CASO-LITERAL-14.** Fechada e homologada. Em 27/11, 14 pessoas, 43 dias, 99 batidas, classes a/b/c/d com 3/1/25/14 dias. Col1036, 19/11, 18:04:22, batida 159844 retratada, quatro marcações, 440 minutos, TXT idêntico. Porta já existe. B: `N({(x.colaborador_id,x.data) for x in CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f)) if sobras_da_ata(x.ata)})`. Classificação literal depende da prova humana. Cruza livro em app/ponto/views.py:3545. RELATO-ARQUIVO.md:56518-56523, ponto/services/retratar_humano.py:159, escala/services/leitor_celula.py:254.
- **2295 — TIPO-ITEM1-DIMENSAO.** Fechada 18/12. Cota inferior, laço, reatribuição, RETURNS e mutantes tratados. A/B de pessoas e dias não aplicáveis ao instrumento. bin/leitores_de_chave.py:24-41, bin/tests/test_leitores_de_chave.sh:150,303,346.
- **2296 — FIO-DUP.** C14 pousou 03/12 23:57. Guarda do pai na origem, recusa com trilha, cartório consulta juiz. Sombra de 17/11 registrou 15 chamados e 113 perguntas a menos. B: contar pares de `DisputaSupervisao.sem_veredito_entre(P,ignorar_tranca=True)` com destino ou chamado pai. RELATO.md:14159, chamados/models.py:754-787,2119-2150, ponto/services/cartorio.py:1876-1905.
- **2297 — BUG31-PAI.** Pousado 04/12. Col331, chamado 16262, 30/08 19:06–19:07, três respostas invisíveis no caso antigo. Hoje pai vai ao O168; demais passam pelo BUG31. B: contar pares das perguntas devolvidas por `perguntas_que_seguram_csf(ch)` e `irmas_respondidas_sem_consumo(ch)`, nos respectivos universos. chamados/reconciliador.py:442-459, chamados/juizes.py:2315-2358, ponto/supra_juiz.py:785.
- **2301 — LASTRO-FAIXA-SEM-DEFAULT.** Pousada 19/12. Tipo desconhecido recebe recusa nomeada. Cadastro pela porta existente. B: `TipoAusencia.objects.filter(ativo=True).exclude(codigo__in=_FAIXA_DE_TIPO).count()` e `N(set(recusas_de_faixa(CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f)).values_list('colaborador_id','data'))))`. ponto/precedencia.py:50-109,309-333, ponto/models.py:583,613.
- **2303.1 — RED v6 sem log.** Evidência da execução [nao verificado]. B inaplicável ao instrumento. BACKLOG.md:2303.
- **2303.2 — Juiz selfie.** Foto ausente já tem juiz registrado, prazo PWA zero e APK 90 minutos. Cruza Pirâmide em core/juizes.py:1231-1234. B: contar pares das `Batida` com `canal='pwa',foto_batida__isnull=True` e `Q(foto='')|Q(foto__isnull=True)`, por `timestamp__date__range=(i,f)` e empresa. ponto/registro_batida.py:95-120, ponto/models.py:27-83,1077.
- **2303.3 — Câmera após 3 segundos.** Stream tardio já é encerrado. B de duração da câmera impossível pelos campos persistidos. templates/ponto/bater_ponto_v2.html:268,335-339.
- **2303.4 — Teto 1500 ms.** Literal permanece. Medição de duração [nao medido]. B impossível pelo modelo Batida. templates/ponto/bater_ponto_v2.html:319,339, ponto/models.py:27-83.
- **2303.5 — abrirDB.** `onerror` rejeita. Existência do mutante específico [nao verificado]. B inaplicável. Arquivo comum ao escopo de aparência app/static/pwa.js:48-59.
- **2303.6 — Rótulo do instante.** Pode divergir do registro guardado. Exemplo sintético, 01/01, hora corrigida 07:59, aviso 08:00; certo 07:59. B de exposição: batidas PWA com `timestamp_dispositivo__isnull=False`, excluindo `timestamp_gap_ms=0`; aplicar N sobre pessoa/data. Rótulo exibido não é persistido. templates/ponto/bater_ponto_v2.html:404-419, app/static/pwa.js:107-119.
- **2303.7 — Apto.** Defeito permanece. Exemplo sintético, 01/01 às 08:00, câmera negada, um toque produz zero registros na fila; certo um. Em 01/01, BACKLOG registra zero aberturas da tela antiga em oito dias, 50 contas na nova. B igual à exposição PWA sem foto de 2303.2; toque perdido não chega ao banco. templates/ponto/triagem/apto.html:244-280, LEIS.md:173, BACKLOG.md:2743.
- **2303.8 — Regex.** Guarda estreita permanece; existe selo de forma das duas telas. Dano [nao medido]. B inaplicável. app/scripts/check_a_lei_batida.py:14-25, ponto/tests/test_l030_forma_js.py:138-150.
- **2303.9 — Pendências v5.** Conteúdo integral e dano [nao verificado]. BACKLOG.md:2303. O corte ESMERIL-NA-RUA, 29/12, soltou medida e contrato. A cura reduzida pousou 30/12; saldos ficaram aguardando palavra, sem prazo final. Pergunta: autoriza corrigir a hora exibida para a do registro guardado? CORTES.md:3796, BACKLOG.md:2838-2839. [nao verificado]
- **2304 — C20-JUIZ-3.** Já faz atomicamente. Caso antigo col712, 03/09, 10:01–23:56, turno fechado com cobrança ainda viva. B: `N(set(EventoCelula.objects.filter(data__range=(i,f),processado_em__isnull=True,colaborador_id__in=C.values('pk')).values_list('colaborador_id','data')))`. Mede fila atual; perda histórica de evento não é recuperável. chamados/models.py:1157-1204, ponto/nucleo.py:40-97, chamados/reconciliador.py:246-289,1772-1792, escala/models.py:2157.
- **2306.1 — Reapontamento.** Segundo ponto de atribuição existe, mas ambos persistem pela costura comum. B: `N({(p.colaborador_id,p.data_evento) for p in P if p.chamado_destino_id and pergunta_viva(p,agora=agora) and not resolvedora_valida(p.chamado_destino,p)[0]})`. Dano atual [nao medido]. chamados/models.py:3682, chamados/services/fio.py:1443-1492, chamados/juizes.py:963,2556.
- **2306.2 — Reabrir.** Hoje atômico e relê sob trava. B de corrida passada impossível; a sonda de 2306.1 detecta costura inválida remanescente. chamados/models.py:1471-1473,1565-1572.
- **2307.1 — Corrida.** Guarda e trava presentes. B residual: `N({(p.colaborador_id,p.data_evento) for p in P if pergunta_viva(p,agora=agora) and sum(pergunta_viva(q,agora=agora) for q in universo_da_linha(p))>1})`. chamados/models.py:697-729,789-809, chamados/services/fio.py:2796.
- **2307.2 — Laço de migração.** Laço único, universo revisto sob trava. B residual igual a 2307.1; ordem histórica [nao verificado]. chamados/services/fio.py:2932-3055.
- **2307.3 — Adoção S160.** Emissão e reatamento compartilham derivador. B: pares de `P` vivos, sem `chamado_destino_id`, com `_derivar_chamado_destino(p.disputa,p.motivo,p.data_evento)[0] is not None`. Mede candidatos retidos. chamados/services/disputa_emissao.py:171-259, chamados/reconciliador.py:2003-2028.
- **2307.4 — Trava.** Ordem global presente. B residual igual a 2307.1; interleaving antigo [nao verificado]. chamados/models.py:3264-3367.
- **2307.5 — Relógio.** Vigia captura instante único; falta opção `--agora`. B: `N({(c.pk,d) for c,d,_ in contador_fio_mudo(hoje=hoje,agora=agora,ini=i,fim=f,empresas=[e.pk])['alvos']})`. Cruza livro em chamados/management/commands/vigiar_fio_morto.py:160-206, disparar_perguntas_competencia.py:77-129.
- **2308 — LEI-FIO-MUDO-B.** Absorvida por E4A-2, fechada 17/12. Corte vigente: 284 perguntas vivas em disputas fechadas podem ser validadas, sem reabrir ou enviar push. Em 06/11, alcance registrado do evento 0/494. B: pares de `P.filter(PerguntaDisputa.q_vivas(),disputa__fechada_em__isnull=False)` confirmados por `pergunta_viva`. BACKLOG.md:2644, CORTES.md:834, RELATO-ARQUIVO.md:47752, chamados/tests/test_fio_le_o_juiz.py:276-306.
- **2310(i) — Porta HE.** No ar 23/11. Espelho oferece decisão pela porta da HE; Central já tem gestão por competência. B: `itens_sem_decisao(e,m,a,limite=e.limite_decisao_he_min,so_acima=True)` retorna `colab:data:minutos`; contar pares e somar minutos. Cruza livro em ponto/views.py:173-187, ponto/portas/he.py:187-247, ponto/services/gestao_he.py:410-465, BACKLOG.md:3089.
- **2310(ii) — Três dias sem pendência.** Medidos 18/11: col741 15/11, 718 min; col944 02/11, 275 min; col899 01/11, 122 min. Horários [nao verificado]. B: pares de `D(c)` com célula existente julgada por `dia_sem_trabalho(cel)`, `minutos_realizados>0` e `not he_fora_da_janela`. L-097 ressalva feriados. RELATO-ARQUIVO.md:44906, chamados/juizes.py:529, LEIS.md:117.
- **2311 — Saída de madrugada.** 13 dias registrados; sete com realizado zero por turno aberto, inclusive col130 30/10. B: pares de turnos de `turnos_do_colab(c,i,f,ate=agora)` com `cross_meianoite`, saída presente e `DP.filter(colaborador=c,data=t.data_turno,minutos_realizados=0).exists()`. Motor terminou sem pouso, casos foram à lista DP. Retomar motor antes do v3 exige palavra e !. BACKLOG.md:2589, RELATO-ARQUIVO.md:60181-60185, ponto/turnos.py:1993, CORTES.md:3695-3701,3750.
- **2312 — DiaPago folga/feriado.** Medido 18/11, 54/54 somas coincidentes e zero dias com o campo como causa. B: pares de `D(c)` com folga ou feriado, realizado positivo e `DP.filter(colaborador=c,data=d['data'],minutos_realizados=0).exists()`. Conferir contra `soma_da_competencia`. RELATO-ARQUIVO.md:60192, ponto/services/dia_pago.py:401-421,621-640.
- **2313 — Col741.** 15/11, vínculo terminado 30/10, espelho sem julgamento, folha 718 min. Hoje folha conserva trabalhado cru quando existe vínculo parcial na competência, e espelho lê pago lavrado. B: `N({(p.colaborador_id,p.data) for p in DP.filter(detalhe__o85_dia_sem_vinculo_min__gt=0) if vinculo_do_dia_carregado(p.colaborador_id,p.data) is None})`. Lista C14 existente. Dinheiro exportado errado [nao verificado]. escala/services/cadastro_realidade.py:771-800, ponto/services/fechamento.py:1027-1098, espelho.py:826-880.
- **2313 — Corte.** VESPERA-1800 reteve pousos de folha até 19/11; prazo vencido. Novo corte de 29/12 congelou as peças restantes até outra palavra, levando fechamento ao pacote O280/v3. Pergunta: autoriza retomar a divergência estrutural do dia sem vínculo antes do v3? CORTES.md:964,3695,3701,3750.
- **2317 — Declarada x lançada.** Tela mostra tipo e decisão. Falta autoridade para origem e número da disputa. B: `N({(c.pk,d['data']) for c in C for d in D(c) if d['ausencia'] is not None})`. Separar por `registrado_por_id` e `chamado_origem_id` mede candidatos, sem provar origem literal. Pergunta pendente: autoriza declarar a origem no produtor e apresentar o ID da disputa? Corte integral [nao verificado]. ponto/models.py:796-830, templates/ponto/espelho.html:206-210, RELATO-ARQUIVO.md:44996.
- **2319 — Card feriado.** A opção (a), manter como estava, foi deliberada. B: executar `montar_semanas(D(c),hoje,colaborador=c,agora=agora)` e contar pares com `feriado` e `not tem_card` nos mesmos dias. Incidência [nao medido]. ponto/services/espelho.py:158-190, templates/ponto/espelho.html:181, RELATO-ARQUIVO.md:44981.
- **2321 — Retratada um jeito.** Duas fatias pousadas em 14 e 17/12. Calendário, espelho, PDF e API mostram marcação retratada. Em 17/12, universo de 16 marcas, nove pessoas, sem dano monetário registrado. B: `N({(c.pk,d) for c in C for d,bs in retratadas_por_dia(c,i,f).items() if bs})`. Cruza aparência no calendário de colaboradores e livro/ESMERIL em API. BACKLOG.md:2321,3455, ponto/services/marcacao_exibida.py:4-27, app/api/views.py:1632-1644, relatorios/pdf_espelho.py:599-600.
- **2322(1) — Duas consultas.** Risco permanece. Exemplo sintético, GET de 01/01 às 07:00, marca 1 retratada entre consultas pode aparecer duas vezes; certo uma. B de exposição igual a 2321. Interleaving real não é recuperável pelos modelos. app/api/views.py:1460-1485,1585,1633-1642.
- **2322(2) — Futuro.** Risco permanece. Exemplo sintético, GET de 01/01 às 08:00, marca retratada de 02/01 às 07:00 aparece; certo zero até o dia. B: pares de `retratradas_por_dia` **pela função real `retratadas_por_dia(c,i,f)`**, com `d>hoje`, restringindo batidas aos `batida_alvo_id` de `RegularizacaoItemBatida.objects.filter(acao='corrigir',aplicada_em__isnull=False)`. Confirmar mudança de data na trilha `LogAuditoria` da ação `corrigir_batida`. chamados/models.py:5556-5588, core/models.py:349-371, app/api/views.py:1585-1645.

**Cruzamentos e limites.** 2322 divide app/api/views.py com livro dos toques e ESMERIL-V2. AEJ aguarda nova palavra após dossiê; ESMERIL soltou somente sua leitura. Teto eventual de apresentação, uma volta, sujeito à autorização. Nenhum novo escritor, migration ou alteração monetária autorizado. Outros cruzamentos diretos com obras guardadas [nao verificado]. CORTES.md:3751,4966-4969.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2292 | Caso literal | FECHAR | Homologado, retratação comprovada | BACKLOG.md:2292 |
| 2295 | Dimensão | FECHAR | Instrumento encerrado | bin/leitores_de_chave.py:24 |
| 2296 | Fio DUP | FECHAR | C14 pousou | RELATO.md:14159 | [nao verificado]
| 2297 | BUG31 pai | JA FAZ | Pai delegado ao O168 | chamados/reconciliador.py:442 |
| 2301 | Faixa | JA FAZ | Recusa nomeada vigente | ponto/precedencia.py:104 |
| 2303 | RED v6 | FECHAR | Sem prova adicional | BACKLOG.md:2303 |
| 2303 | Juiz selfie | JA FAZ | Juiz registrado | core/juizes.py:1234 |
| 2303 | Stream tardio | JA FAZ | Câmera encerrada | bater_ponto_v2.html:336 |
| 2303 | Teto 1500 | FECHAR | Dano sem medida | bater_ponto_v2.html:319 |
| 2303 | abrirDB | FECHAR | Erro tratado | app/static/pwa.js:48 |
| 2303 | Instante | ESPERA PALAVRA | Saldo guardado do PWA | BACKLOG.md:2839 |
| 2303 | Apto | FECHAR | Zero uso da tela antiga | BACKLOG.md:2743 |
| 2303 | Regex | FECHAR | Sem dano demonstrado | test_l030_forma_js.py:138 |
| 2303 | V5 | FECHAR | Pendências sem prova disponível | BACKLOG.md:2303 |
| 2304 | Outbox | JA FAZ | Evento transacional presente | ponto/nucleo.py:40 |
| 2306 | 1 | FECHAR | Costura comum, dano sem medida | chamados/services/fio.py:1443 |
| 2306 | 2 | JA FAZ | Reabertura atômica | chamados/models.py:1471 |
| 2307 | 1 | JA FAZ | Releitura sob trava | chamados/models.py:789 |
| 2307 | 2 | JA FAZ | Migração única | chamados/services/fio.py:2932 |
| 2307 | 3 | FECHAR | S160 compartilhado | disputa_emissao.py:171 |
| 2307 | 4 | JA FAZ | Ordem global de travas | chamados/models.py:3264 |
| 2307 | 5 | FECHAR | Instante capturado uma vez | vigiar_fio_morto.py:160 |
| 2308 | Lei B | FECHAR | Absorvida pela E4A-2 | BACKLOG.md:2644 |
| 2310 | i | JA FAZ | Porta HE disponível | ponto/portas/he.py:187 |
| 2310 | ii | FECHAR | Medição concluída | RELATO-ARQUIVO.md:44906 |
| 2311 | Madrugada | LISTA AO DP | Destino determinado pelo corte | CORTES.md:3698 |
| 2312 | DiaPago | FECHAR | Zero divergências atribuídas ao campo | RELATO-ARQUIVO.md:60192 |
| 2313 | Col741 | LISTA AO DP | Cadastro sem vínculo, dano exportado sem prova | cadastro_realidade.py:771 |
| 2317 | Ausência | ESPERA PALAVRA | Pergunta de desenho pendente | RELATO-ARQUIVO.md:44996 |
| 2319 | Feriado | JA FAZ | Opção vigente respeitada | RELATO-ARQUIVO.md:44981 |
| 2321 | Retratada | JA FAZ | Quatro leitores atendidos | marcacao_exibida.py:4 |
| 2322 | 1 | FECHAR | Corrida possível sem caso comprovado | app/api/views.py:1585 |
| 2322 | 2 | FECHAR | Exposição futura sem caso comprovado | app/api/views.py:1632 |

**Nenhuma obra independente abre.** Não há pedido de construtor habilitado nesta entrada. CLAUDE.md:263-283.

## 01/01 18:38 · sessao 93b24536a0ba · ENTRADA-LOTE54-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/core/tests/test_selo_teste_sem_relogio.py:33

**ENTRADA-LOTE54-0101 — 01/01/2027**

O anexo está reproduzido no pedido e corresponde às linhas de `app/docs/BACKLOG.md:2324–2359`. O arquivo avulso não existe na cópia e o HEAD informado não pôde ser confirmado [nao verificado]. Uma janela de leitura do CLAUDE.md excedeu o limite pedido em 14 linhas.

Regra geral: abaixo de 10 pessoas e sem dinheiro errado exportado, lista ao DP ou aviso. Dependência de juiz em obra vira fatia da dona. Teto das entradas encerradas: zero voltas. Motor v2, gravado exportado, escala, vínculo e migrations ficam reservados ao Ronald. CLAUDE.md:123,176,193,259–283; app/docs/LEIS.md:124,127.

**Conferência e sondas de somente leitura**

Nas sondas abaixo, repetir para `(mes,ano)=(12,2026),(1,2027)`. Contar pares distintos pessoa/dia e pessoas distintas. `competencia_do_fato(colaborador,dia)` determina a competência da empresa. Resultados atuais [nao medido]. Os exemplos hipotéticos demonstram o código. Ocorrência em produção [nao verificado]. app/ponto/services/fechamento.py:2015–2023.

- **2324 — Classe D.** Dona encerrada em 18/12. O recorte por empresa já funciona. O teste do carimbo ainda compara com `censo()` sem recorte; com uma célula dentro e outra fora, espera 2, alarme correto 1. Exemplo congelado em 13/11 às 12h. Importação privada e universos distintos permanecem. app/docs/BACKLOG.md:2560; app/chamados/tests/test_o261_vigia_fio.py:204–241,950; app/chamados/management/commands/vigiar_fio_morto.py:81,193–207.
- C11/C12 ainda absorvem exceções com registro. `um_dono_por_dia` ainda não corta a carga em ontem. Dano, tempo de parede e exemplo real [nao verificado]. app/escala/services/cadastro_realidade.py:1105–1129,1350–1388. Cruzamento com livro dos toques pelo `vigiar_fio_morto.py`.
- Sonda Classe D: com o mesmo `agora`, comparar `censo(None,agora=agora,limite=CelulaDia.objects.count())` e `censo(_em_operacao(None),agora=agora,limite=CelulaDia.objects.count())`. Consultar `CelulaDia.objects.filter(pk__in=ids_da_diferenca).values_list('colaborador_id','data')`. Medir também o tempo de `lista(agora=agora)` e comparar suas assinaturas C11/C12 com os respectivos leitores. app/chamados/services/vigia_fio.py:282–304,442–447; app/escala/models.py:1978–1986; app/escala/services/cadastro_realidade.py:1015,1105–1120.
- Corte CORTE-LU2-07-EMPRESA-1: autoriza o vigia a ler o cadastro, registra os demais sítios sem construção. `EMPRESAS=(2,3,4)` permanece. Sem prazo final escrito. **Autoriza migrar os leitores restantes para `Empresa.em_rollout`?** app/docs/CORTES.md:941; app/docs/BACKLOG.md:2580; app/config/crons.py:17.
- **2325 — absorvida.** Os 886 dias de 22/11 motivaram o atalho anterior. Desde 25/12 a Central soma as competências abertas numa pílula. Medida registrada: 1.686 pendências, 581 pessoas, em 25/12. Corte HE-NA-CENTRAL-UMA-PILULA, uma volta, até 26/12 às 18:58. Smoke pessoal pendente. app/docs/BACKLOG.md:2325; app/docs/CORTES.md:2101–2112; app/ponto/services/gestao_he.py:515–565.
- **2326.1–4.** Hoje, `ano=2101` recebe default 2027; carga às 10h com 2 pendências e decisão às 10h01 pode deixar o número antigo, mas a gaveta às 10h02 relê 1; staff sem ambas as permissões alternativas recebe zero atalhos; data do mapa passa pela função canônica. app/core/sanitiza.py:33; app/ponto/views.py:923–944; app/chamados/views.py:921–944; app/ponto/services/gestao_he.py:98–109,528.
- **2326.5–8.** Travessão e revogação têm provas; reemissão específica [nao verificado]. Duas empresas com zero geram uma linha representativa conforme corte. Relatórios anuncia 12/2026 e abre 12/2026. Os 930 dias da comp. 10 continuam destinados ao DP. app/chamados/tests/test_atalho_he_na_central.py:366–394,493–498; app/ponto/services/gestao_he.py:536–553; app/templates/relatorios/index.html:115,128; app/docs/BACKLOG.md:2326.
- Sonda HE: para cada empresa visível, `foto,_=he_pendente_lavrado.ler(e,mes,ano)`; excluir `competencia_entregue(e.pk,mes,ano)`; montar `V=estado_por_dia([c['colab'] for c in foto['colabs']],date.fromisoformat(foto['data_ini']),date.fromisoformat(foto['data_ref']))`; contar `{(c['colab'],d['data']) for c in foto['colabs'] for d in c['dias'] if estado_do_dia(V,c['colab'],d['data'])=='sem_decisao'}`. Somar `d['minutos']` desses mesmos dias. Repetir para comp. 10. app/inteligencia/models.py:81–96; app/ponto/models.py:1327–1374; app/ponto/services/he_pendente_lavrado.py:99–117,313–346.
- **2327.1–4.** `sem_retrato` voltou a ter leitor; recortes alimentam a soma. Exemplo hipotético 01/01 às 10h: selo A=1/B=2 mostra 3, título abre A=1, links individuais resolvem. Foto com um erro e zero linhas mostra 0; Gestão HE já avisa. Área menor de toque permanece; dano [nao verificado]. Medida 20/12: 16 retratos, zero com erros. app/templates/chamados/partials/_he_da_central.html:3; app/ponto/services/gestao_he.py:522–565; app/templates/relatorios/index.html:115–130; app/templates/ponto/gestao_he.html:58; app/docs/BACKLOG.md:2327.
- Para erros da foto, contar `f['erros']` em `he_pendente_lavrado.ler(e,mes,ano)` quando positivo; JSON não identifica os dias dos erros. Histórico de cliques, permissões durante o clique e tamanho da área tocada [nao verificado]. Saldo do cartão aguarda próxima mexida; corte atual exclui o cartão. Central cruza PILULA-UMA-MEDIDA pelo `painel_gestao.html`. app/ponto/services/he_pendente_lavrado.py:146–183; app/docs/CORTES.md:2114,4404.
- **2328 — itens 1 e 2 pousados.** Carga e atualização de 45 segundos usam o mesmo montador; plataforma conta o recorte inteiro. Exemplo 01/01 09h, batida 29/12 09h: linha mantém estado ativo. Medida 25/12: 551/551 iguais, APP 499, iOS 40. Corte cumprido, teto duas voltas; falta smoke do Ronald. app/colaboradores/painel_cell.py:16–28; app/colaboradores/services/situacional.py:50–84; app/docs/BACKLOG.md:2328; app/docs/CORTES.md:2031–2043.
- Sonda 2328: `montar_situacional(colaboradores_em_operacao(),corte_do_periodo('7d',agora),agora)` e `plataformas_do_recorte` no mesmo recorte; comparar montagem integral e individual. Contar batidas por `Batida.objects.filter(colaborador__in=colaboradores_em_operacao(),timestamp__year=ano,timestamp__month=mes)` com `TruncDate('timestamp')`. Estados pretéritos dos aparelhos [nao verificado]. app/colaboradores/services/situacional.py:70–84,126; app/ponto/models.py:26–28.
- **2330 — ainda possível.** Hipótese 01/01 às 08h, motivo sem pergunta, cria zero perguntas e envia um push; correto seria zero push. Medida 13/12: zero casos em três aberturas. Sonda `DisputaSupervisao.objects.filter(aberta_em__date__range=(ini,fim),perguntas__isnull=True).values_list('colaborador_id','aberta_em')`; identifica aberturas candidatas, envio efetivo [nao verificado]. app/chamados/services/disputa_emissao.py:334–388,768–783; app/chamados/models.py:1988–2006,3040–3054; app/docs/BACKLOG.md:2330.
- **2331 — permanece.** Batida hipotética criada 01/11 07h e reaplicada 01/01 08h: vigia dos últimos 45 dias vê zero em vez de uma candidata. Medida 13/12: cinco batidas, cinco pessoas, sem dinheiro. Sonda `Batida.objects.filter(origem='disputa_s84_retro',aprovada=True,retratada_em__isnull=True,pergunta_origem__materializada_em__date__range=(ini,fim),criado_em__lt=F('pergunta_origem__materializada_em'))`; recortar as criadas fora da janela do vigia. Cruzamento livro dos toques deve ser conferido antes de qualquer cura. app/ponto/models.py:84; app/chamados/services/materializacao.py:1815–1819; app/ponto/management/commands/vigia_plantio_overnight.py:74–95; app/docs/BACKLOG.md:2331.
- **2332 — defeito de selo vivo.** Um método congelado às 00h de 01/01 esconde outro método com relógio solto: zero achados em vez de um. Medida 28/12: 72/800 arquivos, mais dois registrados. Não há população de pessoas/dias em produção para esse teste. ESMERIL-V2 só abriu leitura em 29/12; construção depende de outra palavra, sem data final. Teto proposto: uma volta. **Autoriza conferir relógio por método no selo?** app/core/tests/test_selo_teste_sem_relogio.py:32–45; app/docs/BACKLOG.md:2332; app/docs/CORTES.md:3751.
- **2333 — quadro publicado**, cinco classes e aproximadamente 33 campos. Construir tipos e propriedades cruza motor novo (`app/ponto/calculador`) e PIRAMIDE-DOS-JUIZES (`app/core/juizes.py`). Consulta única sem predicado por família [nao verificado]. Corte ESMERIL-V2-PROPRIEDADES registrou Hypothesis em 28/10; 29/12 soltou somente leitura. Teto de construção [nao verificado]. **Autoriza construir os tipos e propriedades após conferir o quadro?** app/docs/BACKLOG.md:2333; app/docs/CORTES.md:840,3751.
- **2335 — absorvida** por DIA-DA-BATIDA-JUIZ-UNICO e MOTOR-LE-O-TURNO. L-085 já determina dia do início. Em 29/12 os 14 lugares do v2 foram destinados à troca pelo v3 e três do fechamento ao pacote correspondente; outros seis aguardam palavra. app/docs/BACKLOG.md:2335; app/docs/LEIS.md:119; app/docs/CORTES.md:3749.
- **2336 — divergência ainda existe.** Hipóteses: 31/12 às 23:59:59.500, `dia_do_colab` inclui zero batidas em vez de uma; 01/01 às 00h, `abriu_nao_bateu` inclui uma no dia anterior em vez de zero. Ausências e férias já têm borda inclusiva. Ordem de substituição tem divergência na igualdade do instante. app/ponto/services/dia_do_colab.py:57–62; app/ponto/services/abriu_nao_bateu.py:169–174; app/ponto/turnos.py:3031–3072,3151–3155; app/ferias/services.py:49–70; app/ponto/models.py:1202–1208.
- Sonda borda: para cada dia `d`, `z` é meia-noite local seguinte. `batidas_apuraveis(None).filter(timestamp__gt=z-timedelta(seconds=1),timestamp__lt=z)` e `.filter(timestamp=z)`; contar pessoa/dia e comparar com os leitores. Para ordens, procurar `Exists` de outra ordem ativa do mesmo `substituto_id` com `data_inicio=OuterRef('data_fim')`, excluindo o próprio PK. Dano [nao medido]. Cruza livro/ESMERIL-V2 pelos leitores `app/api/views.py:582` e `app/api/views_core.py:560`. app/ponto/models.py:26–27,1102–1119; app/ponto/utils.py:223–227.
- **2337 — erro de contador vivo.** Hipótese 01/01, folga com ausência abonadora de zero minutos: soma um dia previsto em vez de zero. `_diferente` ainda equipara zero e `None`. Medida 17/12: 507/1.712 mensais divergentes; zero TXT simulado diferente registrado. app/ponto/services/dia_pago.py:400–419; app/ponto/services/fechamento.py:1363; app/ponto/portas/regen_exportada.py:368–372; app/docs/RELATO.md:1247.
- Sonda O155: `FechamentoMensal.objects.filter(ano=ano,mes=mes).select_related('colaborador__empresa')`; para cada fechamento, `(ini,fim)=janela_fechamento(mes,ano,f.colaborador.empresa)` e `CelulaDia.objects.filter(colaborador_id=f.colaborador_id,data__range=(ini,fim),trabalha=True).count()`; comparar com `f.dias_previstos`, distinguir `None` de zero. Contar pessoas e soma das diferenças em dias; identificação de datas individuais pelo mensal agregado [nao verificado]. app/ponto/models.py:451; app/escala/models.py:1978–1986.
- O155 estacionada pelo O155-B-1712-1120, literal em CORTES [nao verificado]. Em 23/12 a O50 encerrou com 214 células de quatro pessoas em lista ao DP antes do fechamento da 12. Limpeza efetiva [nao verificado]. Teto pendente. **A lista foi limpa e autoriza retomar o contador do O155?** Tocar exportada ou escala exige `!`. app/docs/BACKLOG.md:1627; app/docs/CORTES.md:1615; CLAUDE.md:193.
- **2345/2346 — BO.** Original absorvido em 18/12. V2 registrou zero itens fechados em 06/11. Item 02 sem caso suficientemente identificado; 03 tinha lote síncrono e a obra do job foi encerrada; 05 GPS ausente já permite gravar, preservadas as recusas legais. Dia, hora e resultado individual atuais [nao verificado]. app/docs/BACKLOG.md:2343,2345–2346; app/docs/RELATO-ARQUIVO.md:47532; app/chamados/views_cobrar.py:343–377; app/api/views_core.py:406–426,662–669.
- Sondas BO 03/05: `LogAuditoria.objects.filter(acao='validou_lote_tela',criado_em__date__range=(ini,fim))` conta atos, sem pessoa/dia individualizável; para GPS, `Batida.objects.filter(origem='app').select_related('colaborador__empresa')`, selecionar `not tem_gps(b.latitude,b.longitude)` e agrupar dia local/competência. Recusa sem batida gravada [nao verificado]. Cruza livro dos toques e ESMERIL-V2 em `app/api/views_core.py`. app/core/models.py:349–373; app/ponto/models.py:26–61; app/ponto/geofence.py:126–140.
- **BO 07/09:** continuam na conferência O261/E4B, pela porta existente; 08 teve atestado aprovado sem divergência provada. Sonda 07/09 `censo_alcance(competencia=(mes,ano),limite=10**9,agora=agora)['alcance_dias']`, comparar com `ato_do_dia`; 08 `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao='motor',minutos_previstos__gt=0,minutos_abonados=0)` com `ausencias_do_periodo(p.colaborador,p.data,p.data,para='folha').filter(tipo='atestado').exists()`. Candidatos, não dano confirmado. app/chamados/services/vigia_fio.py:524–541; app/chamados/management/commands/backfill_fio_morto_e4b.py:85–119; app/ponto/models.py:317–357; app/ponto/turnos.py:2733–2759.
- **BO 10/11/12.** Troca recíproca já tem tela, porta e serviço desde 24/12; tipo da troca original [nao verificado]. Cadastro tem lista existente. Sondas `CartaPermuta.objects.filter(status='aprovada')`, conferir `permuta_viva_do_dia(colaborador_id,data)`; `dias_na_lista(lista(agora=agora,falha_da_c5_sobe=True))`, selecionar dono `CADASTRO`. Corte específico de O10-C/LOTE-VALIDAR em CORTES [nao verificado]. app/ponto/urls.py:60–63; app/ponto/portas/celula.py:1247–1285; app/ponto/models.py:930–958; app/escala/services/cadastro_realidade.py:1417–1440; app/docs/CORTES.md:1920–1933.
- **2348/2349.** Censo encerrado em 06/11, 44 grupos/pares. Duas curas registradas. Férias: exemplo sintético 02/12 às 09h e 09h01, saldo concedido 30; primeira chamada reduz para zero, segunda recusa e mantém zero. Antes reduziria para −30. Sonda `com_soma_agendada(PeriodoAquisitivo.objects.all()).exclude(soma_agendada=F('dias_concedidos'))`, cruzar `AgendamentoFerias` por `periodo_aquisitivo_id`, `data_inicio__lte=fim,data_fim__gte=ini`, contar interseção pessoa/dia. Resíduo não prova duplicação. app/docs/BACKLOG.md:2348–2349,2602; app/ferias/services.py:100–127,636–706; app/ferias/models.py:120–133,310–321.
- **2357 — fechado sem prova nova.** Três dias de outubro de col451, horas [nao verificado]. Vigia e E4B leem o juiz da tarefa; E4B seleciona dias sem porta. Sonda `censo_alcance` acima, selecionar rota `porta_fila` e confrontar `ato_do_dia(...,pela_guarda=True)` com `registrar_decisao`. Cruzamento direto com livro dos toques em `vigiar_fio_morto.py`. app/docs/BACKLOG.md:2357; app/chamados/management/commands/backfill_fio_morto_e4b.py:80–119.
- **2359 — fechado sem prova.** col298 em 31/10 tinha furo e abono positivo no registro. Horário e dano [nao verificado]. Geometria do furo pode coexistir com abono. Sonda `DiaPago.objects.filter(ano=ano,mes=mes,tipo='dia',versao='motor',furo_apurado=True,minutos_abonados__gt=0).values_list('colaborador_id','data').distinct()`; conferir declaração pela cobertura oficial. Cura de dinheiro exportado ou motor exigiria `!`. app/docs/BACKLOG.md:2359; app/ponto/models.py:363–376; app/docs/LEIS.md:89,127.

**Fecho**

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 2324 | Oráculo | FECHAR | Falha de prova, alarme já recorta corretamente | app/chamados/tests/test_o261_vigia_fio.py:950 |
| 2324 | Cadastro/privado | ESPERA PALAVRA | Corte registra leitores restantes | app/docs/CORTES.md:941 |
| 2324 | Carimbo | FECHAR | Universos têm finalidade declarada, dano sem prova | app/chamados/services/vigia_fio.py:282 |
| 2324 | C11/C12 | FECHAR | Falhas registradas, impacto não medido | app/escala/services/cadastro_realidade.py:1109 |
| 2324 | Tempo | FECHAR | Sem tempo medido correspondente | app/docs/BACKLOG.md:2324 |
| 2324 | Dono/dia | FECHAR | Borda suspeita, erro de produção sem prova | app/escala/services/cadastro_realidade.py:1382 |
| 2325 | Competência | JA FAZ | Pílula única soma competências abertas | app/ponto/services/gestao_he.py:515 |
| 2326 | 1 | JA FAZ | Ano higienizado | app/ponto/views.py:944 |
| 2326 | 2 | FECHAR | Gaveta lê situação atual | app/chamados/views.py:937 |
| 2326 | 3 | JA FAZ | Pílula e porta têm guarda | app/chamados/views.py:930 |
| 2326 | 4 | JA FAZ | Chave consultada pela função oficial | app/ponto/services/gestao_he.py:530 |
| 2326 | 5 | FECHAR | Saldo de teste sem dano demonstrado | app/chamados/tests/test_atalho_he_na_central.py:493 |
| 2326 | 6 | JA FAZ | Zero representativo previsto | app/ponto/services/gestao_he.py:536 |
| 2326 | 7 | JA FAZ | Atalho abre competência anunciada | app/templates/relatorios/index.html:128 |
| 2326 | 8 | LISTA AO DP | Competência antiga fora do recorte | app/docs/BACKLOG.md:2326 |
| 2327 | 1 | JA FAZ | Retrato e recorte têm leitores | app/ponto/services/gestao_he.py:556 |
| 2327 | 2 | FECHAR | Links separados disponíveis, próxima mexida prevista | app/docs/BACKLOG.md:2327 |
| 2327 | 3 | FECHAR | Zero retratos com erro na medida | app/docs/BACKLOG.md:2327 |
| 2327 | 4 | FECHAR | Área de toque sem dano medido | app/docs/CORTES.md:2114 |
| 2328 | 1 | JA FAZ | Montador compartilhado | app/colaboradores/painel_cell.py:16 |
| 2328 | 2 | JA FAZ | Contagem integral do recorte | app/colaboradores/services/situacional.py:70 |
| 2330 | Push | FECHAR | Zero ocorrências nas três aberturas medidas | app/docs/BACKLOG.md:2330 |
| 2331 | Reaplicação | FECHAR | Cinco pessoas, sem dinheiro | app/docs/BACKLOG.md:2331 |
| 2332 | Selo | ESPERA PALAVRA | Corte libera leitura do ESMERIL-V2 | app/docs/CORTES.md:3751 |
| 2333 | Semântica | ESPERA PALAVRA | Quadro registrado, ferramenta aguarda autorização | app/docs/CORTES.md:840 |
| 2335 | Dia do turno | FECHAR | Absorvida pela DIA e motor | app/docs/BACKLOG.md:2335 |
| 2336 | Borda | FECHAR | Divergência de código sem dano medido | app/ponto/services/dia_do_colab.py:57 |
| 2337 | Previsto | ESPERA PALAVRA | O155 estacionada, condição pendente | app/docs/BACKLOG.md:1627 |
| 2345 | BO original | FECHAR | Substituída pela V2 | app/docs/BACKLOG.md:2345 |
| 2346 | 02 | FECHAR | Queixa sem caso identificável | app/docs/RELATO-ARQUIVO.md:47532 |
| 2346 | 03 | FECHAR | Obra de lote encerrada | app/docs/BACKLOG.md:2343 |
| 2346 | 05 | JA FAZ | GPS ausente permite gravar | app/api/views_core.py:662 |
| 2346 | 07 | FATIA DE O261 | Conferência E4B permanece na dona | app/docs/BACKLOG.md:2784 |
| 2346 | 08 | FECHAR | Atestado aprovado, divergência não provada | app/docs/RELATO-ARQUIVO.md:47532 |
| 2346 | 09 | FATIA DE O261 | Mesma régua de alcance | app/docs/BACKLOG.md:2346 |
| 2346 | 10 | JA FAZ | Porta de permuta já disponível | app/ponto/urls.py:60 |
| 2346 | 11 | LISTA AO DP | Cadastro tem saída própria | app/escala/services/cadastro_realidade.py:1417 |
| 2346 | 12 | LISTA AO DP | Cadastro tem saída própria | app/escala/services/cadastro_realidade.py:1417 |
| 2348 | Censo | FECHAR | Censo cumprido, achados encaminhados | app/docs/BACKLOG.md:2348 |
| 2349 | Férias 2x | JA FAZ | Segundo cancelamento recusado sob trava | app/ferias/services.py:636 |
| 2357 | Vigia/ato | FECHAR | Arquivado, sem caso atual provado | app/docs/BACKLOG.md:2357 |
| 2359 | Furo/abono | FECHAR | Sem dano atual demonstrado | app/docs/BACKLOG.md:2359 |

**Nenhuma OBRA independente abre.** As duas fatias de O261 aguardam a dona, sem novo teto concedido, e eventual escrita em exportada exige `!`. CLAUDE.md:193,271–283; app/docs/BACKLOG.md:2346,2645.

## 01/01 18:38 · sessao c036fbf962bf · - · - · origem=Ronald (tmux)

- **2312 — FECHAR.** Medida encerrada 18/11, 54/54 somas coincidentes e zero dias com o campo realizado como causa. Código conserva a limitação ao previsto. `app/docs/RELATO-ARQUIVO.md:60192`, `app/ponto/services/dia_pago.py:401-421`.
- **2313 — LISTA AO DP.** col741, 15/11, 718 min, vínculo terminado 30/10. A folha preserva horas trabalhadas fora da vigência parcial e o espelho lê o pago lavrado. O cadastro sem vínculo tem lista C14 existente. Incidência atual [nao verificado]. `app/ponto/services/fechamento.py:1027-1098`, `app/ponto/services/espelho.py:826-880`, `app/escala/services/cadastro_realidade.py:771-800`. Eventual cura estrutural do fechamento espera a palavra, vinculada à O280/v3. `app/docs/CORTES.md:3695,3701,3750`.
- **2317 — ESPERA PALAVRA.** A tela mostra tipo e decisão, sem autoridade para origem ou disputa. A pergunta registrada segue sem resposta localizada. `app/docs/RELATO-ARQUIVO.md:44996`, `app/templates/ponto/espelho.html:206-210`. Ronald autoriza explicitar a origem no produtor e apresentar o ID da disputa?
- **2319 — JA FAZ.** Feriado sem outro fato permanece sem card, opção deliberada. `app/docs/RELATO-ARQUIVO.md:44981`, `app/templates/ponto/espelho.html:181`.
- **2321 — JA FAZ.** Calendário, espelho, PDF e API usam a origem comum das retratadas. 16 marcas/9 pessoas em 17/12 representam exposição, sem dano demonstrado. `app/ponto/services/marcacao_exibida.py:1-27`, `app/templates/colaboradores/partials/_calendario_grade.html:144-148`, `app/templates/ponto/espelho.html:269-271`, `app/relatorios/pdf_espelho.py:599-600`, `app/api/views.py:1632-1642`, `app/docs/BACKLOG.md:3455`.
- **2322 (1–2) — FECHAR como entradas independentes.** Risco de leitura concorrente e exposição futura existem pelo código. Casos reais [nao verificado], impacto [nao medido]. Integração eventual com ESMERIL-V2 depende de nova palavra. `app/api/views.py:1380-1381,1460-1485,1585-1645`, `app/chamados/services/regularizacao_ext.py:127-168`, `app/docs/CORTES.md:3751`.

Consultas, referências dos modelos e distinção entre correção externa e origem da batida encaminhadas ao consolidador. Nenhum arquivo gravado.

## 01/01 18:38 · sessao f4e49679ba93 · - · - · origem=Ronald (tmux)

- **2304 — JA FAZ.** Evento transacional na criação e recomposição de turnos, consumido pelo O-OUTBOX. Pouso registrado em 05/11. `app/docs/BACKLOG.md:2304`, `app/chamados/models.py:1157`, `app/ponto/nucleo.py:40`, `app/chamados/reconciliador.py:1792`.
- **2306.1 — FECHAR.** Segundo ponto de atribuição ainda existe, mas compartilha o escritor e os juízes da costura. Dano recente [nao medido]. `app/chamados/models.py:3682`, `app/chamados/services/fio.py:1443`.
- **2306.2 — JA FAZ.** Reabertura atômica com releitura sob trava. `app/chamados/models.py:1471`, `app/chamados/models.py:1565`.
- **2307.1–2 — JA FAZ.** Fechamento protegido por trava, migração com laço único e universo conferido sob trava. `app/chamados/models.py:697`, `app/chamados/models.py:789`, `app/chamados/services/fio.py:2932`.
- **2307.3 — FECHAR.** Emissão e reatamento compartilham S160. Dano atual [nao verificado]. `app/chamados/services/disputa_emissao.py:171`, `app/chamados/reconciliador.py:2003`.
- **2307.4 — JA FAZ.** Ordem global de travas. `app/chamados/models.py:3264`.
- **2307.5 — FECHAR.** Falta opção `--agora`, mas o vigia captura o instante uma vez e o contador aceita instante explícito. `app/chamados/management/commands/vigiar_fio_morto.py:160`, `app/chamados/management/commands/disparar_perguntas_competencia.py:77`.
- **2308 — FECHAR.** Absorvida por E4A-2. Administrador valida pergunta viva de disputa fechada sem reabrir nem enviar push. `app/docs/BACKLOG.md:2308`, `app/docs/CORTES.md:834`, `app/chamados/tests/test_fio_le_o_juiz.py:276`.
- **2310.1 — JA FAZ.** Espelho leva administrador à decisão HE quando devida. `app/ponto/views.py:173`, `app/templates/ponto/espelho.html:204`, `app/ponto/portas/he.py:187`.
- **2310.2 — FECHAR.** Medição de 18/11 concluída, com os três dias classificados e encaminhados às respectivas causas. `app/docs/RELATO-ARQUIVO.md:44906`.
- **2311 — LISTA AO DP.** Absorvida pela MOTOR-LE-O-TURNO, encerrada sem pouso. Ronald incluiu esses casos na lista ao DP e suspendeu novas construções do motor v2. `app/docs/BACKLOG.md:2311`, `app/docs/BACKLOG.md:2589`, `app/docs/CORTES.md:3692`, `app/docs/CORTES.md:3750`.

Consultas propostas, referências dos modelos e exemplos históricos enviados ao agente principal. Nenhuma consulta de produção executada.

## 01/01 18:36 · sessao e81f8e1b70b6 · - · - · origem=Ronald (tmux)

- **2292 CASO-LITERAL-14 — FECHAR.** Arquivada e homologada 28/11 às 13:55. Em 27/11 foram 14 pessoas, 43 dias, 99 batidas. Col1036, 19/11, E #159843 às 18:04:21 e S #159844 às 18:04:22. Retratada a S, ficaram quatro marcações, 440 minutos, TXT idêntico. Porta humana exige motivo e grava retratação pela autoridade; toca `ponto/views.py`, arquivo guardado, e competência exportada exigiria !. `app/docs/BACKLOG.md:2292`, `app/docs/RELATO-ARQUIVO.md:56518`, `:56521`, `:57347`, `app/ponto/views.py:3545`, `app/ponto/services/retratar_humano.py:159`, `app/docs/LEIS.md:188`.
- **2295 TIPO-ITEM1-DIMENSAO — FECHAR.** Arquivada 18/12. Dimensão é cota inferior, laço limitado ao corpo, reatribuição vira lacuna, RETURNS inválido deixa de semear; mutantes existem. Instrumento de código sem universo pessoa/dia. `app/docs/BACKLOG.md:2295`, `bin/leitores_de_chave.py:24`, `bin/tests/test_leitores_de_chave.sh:150`, `:303`, `:346`.
- **2296 FIO-DUP — FECHAR.** C14 no ar 03/12 23:57, be537f593. Gate do pai limitado a disputa_supervisao, recusa originária com trilha; cartório lê o juiz antes do fecho. `app/docs/RELATO.md:14159`, `app/chamados/models.py:754`, `:765`, `:775`, `app/ponto/services/cartorio.py:1876`, `:1905`, `app/docs/CORTES.md:880`. Medida histórica 17/11 de 15 chamados e 113 perguntas a menos em sombra, não confirma impacto atual (`app/chamados/juizes.py:2342`).
- **2297 BUG31-PAI — JA FAZ.** Pousou 04/12 04:34. Reconciliador delega o pai ao O168, demais casos consultam BUG31. Caso histórico col331 #16262, três respostas perdidas em 30/08 19:06–19:07. 23 casos históricos, 93 voltas em 37 pais em 30 dias conforme 23/10. `app/docs/BACKLOG.md:2297`, `app/chamados/reconciliador.py:442`, `:455`, `app/chamados/juizes.py:2326`, `:2339`.
- **2301 LASTRO-FAIXA-SEM-DEFAULT — JA FAZ.** No ar 19/12, 69f261a02. Faixa desconhecida levanta recusa nomeada. Vigia conta tipos ativos sem faixa. Cadastro corrigível pelo admin. `app/docs/BACKLOG.md:2301`, `app/ponto/precedencia.py:50`, `:96`, `:104`, `:304`, `app/ponto/services/vigia_ausencia.py:135`, `:217`.
- **2303 TRIAGEM:** RED v6 e pendências v5 [nao verificado], FECHAR por ausência de prova. Juiz selfie ausente já registrado, `app/core/juizes.py:1234`, `app/ponto/registro_batida.py:103` (PWA 0 min/APK 90 min); em comum com PIRAMIDE. Stream tardio corrigido em `app/templates/ponto/bater_ponto_v2.html:268`, `:336`. Teto 1500ms sem medida em `:319`, `:339`; abrirDB rejeita onerror, mutante específico não confirmado, `app/static/pwa.js:48`; instrumentos FECHAR sem dano provado. Regex estreita continua `app/scripts/check_a_lei_batida.py:14`, `:25`; há selo de forma `app/ponto/tests/test_l030_forma_js.py:138`, `:150`. Apto continua escondendo botão sem câmera offline (`app/templates/ponto/triagem/apto.html:244`, `:255`), violação L-030 (`app/docs/LEIS.md:173`), mas FECHAR pela medida de 01/01: zero abertura da tela antiga em oito dias, 50 contas na nova (`app/docs/BACKLOG.md:2743`). Instante local v2 usa `new Date` depois do await, fila usa relógio corrigido (`app/templates/ponto/bater_ponto_v2.html:404`, `:418`, `app/static/pwa.js:107`); ESPERA PALAVRA dos saldos PWA, sem construir, pergunta: Autoriza corrigir o rótulo para mostrar a hora do registro guardado? `app/docs/BACKLOG.md:2838`, `:2839`, `app/docs/CORTES.md:3796`. A autorização original de 29/12 era somente medir e contratar, retornando a Ronald com teto, e 30/12 soltou contrato reduzido.

Consultas B enviadas ao coordenador, com os campos conferidos nos modelos. Contagem exata de toques jamais recebidos, duração da câmera e rótulos do aparelho não é recuperável pelo banco [nao verificado]. Nenhuma abertura independente indicada nas seis linhas.

## 01/01 18:36 · sessao 195ab4ca52fd · - · - · origem=Ronald (tmux)

Nenhuma obra independente abre nas linhas 2345–2359. Os casos sem prova ficam fechados pelo corte REGISTRO-LIMPO (app/docs/CORTES.md:1094).

| Linha | Item | Saída | Motivo e prova |
|---|---|---|---|
| 2345 | BO original | FECHAR | Absorvida em 18/12 pela V2. BACKLOG:2345 |
| 2346 | 02 | FECHAR | Queixa sem identificação suficiente. RELATO-ARQUIVO:47532 |
| 2346 | 03 | FECHAR | Obra morta em 11/12. BACKLOG:2343. POST permanece síncrono, views_cobrar.py:372 |
| 2346 | 05 | JA FAZ | GPS ausente grava; permanecem recusas legais. views_core.py:406–426,662–669; LEIS:78 |
| 2346 | 07 | FATIA DE O261 | Conferência E4B, passivo exportado exige !. BACKLOG:2645,2784 |
| 2346 | 08 | FECHAR | Atestado aprovado, divergência atual sem prova. RELATO-ARQUIVO:47532 |
| 2346 | 09 | FATIA DE O261 | Mesma régua de alcance. BACKLOG:2346 |
| 2346 | 10 | JA FAZ | Permuta recíproca tem porta na tela desde 24/12. CORTES:1920–1933; caso antigo [nao verificado] |
| 2346 | 11/12 | LISTA AO DP | Cadastro tem destino existente. cadastro_realidade.py:1417–1440 |
| 2348 | Censo | FECHAR | 44 grupos, duas obras resultantes. BACKLOG:2348,2349,2602 |
| 2349 | Cancelamento 2x | JA FAZ | Segunda chamada recusada sob trava. ferias/services.py:636–675 |
| 2357 | Vigia x ato | FECHAR | Caso arquivado sem prova nova. BACKLOG:2357; censo e ato compartilham juiz, backfill_fio_morto_e4b.py:80–119 |
| 2359 | Furo com abono | FECHAR | Geometria e abono podem coexistir; dano não provado. ponto/models.py:363–376; LEIS:89 |

Sondas e referências complementares foram encaminhadas ao agente principal. Nenhuma foi executada. Impacto dezembro/janeiro [nao medido].

## 01/01 18:36 · sessao 055fd46c4a58 · - · - · origem=Ronald (tmux)

- **2330 — FECHAR.** Ainda é possível emitir push sem pergunta quando o catálogo ou a grade não fornece pergunta e não registra identidade recusada. Caso hipotético 01/01 08h, 0 perguntas, 1 push em vez de 0. Medida 13/12, 0 de 3 aberturas sem pergunta. `app/chamados/services/disputa_emissao.py:334–388,768–783`; `app/docs/BACKLOG.md:2330`.
- **2331 — FECHAR.** Reaplicação continua fora da janela do vigia quando a batida antiga recebe nova pergunta. Caso hipotético criado 01/11 07h, reaplicado 01/01 08h, 0 candidatos em vez de 1. Medida 13/12, 5 batidas/5 pessoas sem dinheiro. `app/ponto/management/commands/vigia_plantio_overnight.py:74–76`; `app/chamados/services/materializacao.py:1815–1819`; `app/docs/BACKLOG.md:2331`.
- **2332 — ESPERA PALAVRA.** Congelamento de um método oculta relógio solto de outro. 72/800 arquivos em 28/12, mais dois indicados. Autoriza uma volta no selo por método? `app/core/tests/test_selo_teste_sem_relogio.py:32–45`; `app/docs/BACKLOG.md:2332`; `app/docs/CORTES.md:3751`.
- **2333 — ESPERA PALAVRA.** Quadro registrado, 5 classes/~33 campos. Autoriza construção dos tipos e propriedades após a conferência? `app/docs/BACKLOG.md:2333`; `app/docs/CORTES.md:840,3751`.
- **2335 — FECHAR.** Absorvida pela DIA/MOTOR, dívida do motor destinada ao v3. `app/docs/BACKLOG.md:2335`; `app/docs/RELATO-ARQUIVO.md:60195`; `app/docs/CORTES.md:3749`.
- **2336 — FECHAR.** Bordas ainda divergem. Dia 31/12, 23:59:59.500 excluído de `dia_do_colab`; 01/01 00:00 incluído por `abriu_nao_bateu` no dia anterior. Ausência e férias já inclusivas. Sem casos/dano medidos [não medido]. `app/ponto/services/dia_do_colab.py:57–62`; `app/ponto/services/abriu_nao_bateu.py:165–174`; `app/ponto/turnos.py:3031–3072,3151–3155`; `app/ferias/services.py:49–70`.
- **2337 — ESPERA PALAVRA.** Ausência abonadora de 0 minutos em folga pode incrementar `dias_previstos` em 1. `None` e 0 também são equiparados na comparação. 507/1712 mensais divergiam em 17/12. O155 permanece estacionada até limpar células pós-demissão, O50 encerrou com 214 células de quatro pessoas encaminhadas ao DP. A lista foi limpa e Ronald autoriza retomar o O155? `app/escala/utils.py:1330–1350`; `app/ponto/services/dia_pago.py:400–419`; `app/ponto/services/fechamento.py:1363`; `app/ponto/portas/regen_exportada.py:368–372`; `app/docs/BACKLOG.md:1627`; `app/docs/CORTES.md:1615`; corte O155-B em `app/docs/PROMPTS.md:3959`, literal em CORTES [nao verificado].

Sondas e referências de modelos entregues ao agente principal. Nenhuma consulta de produção executada.

## 01/01 18:35 · sessao a45d79b39d37 · - · - · origem=Ronald (tmux)

2325–2328 conferidas e encaminhadas ao agente principal, incluindo sondas somente leitura, referências aos modelos e cortes aplicáveis. Nenhuma dessas linhas justifica obra independente com os dados disponíveis (CLAUDE.md:259–283).

## 01/01 18:33 · sessao a6cd5f655f41 · ENTRADA-LOTE53-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma comprovada | onde: [nao verificado]

Não consegui concluir a leitura da cópia. O anexo fornecido registra pousos, fechamentos e saldos históricos em BACKLOG.md:2292–2322, mas a situação atual, os modelos e os cortes permanecem [nao verificado].

A classificação definitiva, as consultas de produção e o pedido do construtor ficam pendentes de verificação no código.

## 01/01 18:30 · sessao cdd495a533b2 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir os contraexemplos e REDs | onde: app/ponto/livro_marcacao.py:52

Troca aplicada integralmente na cópia. Os quatro hashes resultantes coincidem com o anexo `x_1_troca.patch`. A sintaxe foi conferida, sem execução de suíte ou banco. [nao verificado]

**Conferência das decisões**

| Decisão | Resultado por leitura | Referência |
|---|---|---|
| M-1 | Idade medida por relógio monotônico. | `app/ponto/livro_marcacao.py:64` |
| M-2 | Preserva o primeiro pedido, com ressalva abaixo. | `app/ponto/livro_marcacao.py:52` |
| M-3 | Passe de cinco minutos, consumido mediante DELETE. | `app/ponto/livro_marcacao.py:57,67` |
| M-4 | Falha no consumo encaminha a confirmação para gravação. | `app/ponto/livro_marcacao.py:65-70` |
| M-5 | Mede a demora integral da porta. | `app/ponto/livro_marcacao.py:62,70` |
| M-6 | Casos acrescentados e nomes fornecidos ao teste antigo. | `app/ponto/tests/test_livro_da_marcacao.py:197-223`, `app/ponto/tests/test_dia_batida_c1.py:107` |

**Discordâncias**

Existem dois caminhos residuais em que uma confirmação pode ficar sem linha indevidamente.

- Pedido A às 18:50, pedido B às 18:52, confirmação de B às 18:53. O passe de A continua disponível e pode cobrir B. `app/ponto/livro_marcacao.py:52-67`, `app/templates/ponto/triagem/turno_confirmar.html:8-11`.
- Se a primeira confirmação falhar ao apagar o passe, ela ganha linha. Uma segunda confirmação, dentro dos cinco minutos, pode consumir o passe sobrevivente. `app/ponto/livro_marcacao.py:64-70`.

Reprodução executada desses caminhos [nao verificado].

**RED-CERTO e mutantes**

- B1: permitir substituir o primeiro pedido.
- B2: aceitar a confirmação mesmo quando o DELETE retorna zero.
- B3: restaurar a idade pelo relógio civil.
- B4: devolver somente a demora do INSERT após falha no passe.

Esses mutantes correspondem aos casos em `app/ponto/tests/test_livro_da_marcacao.py:200-221`. Ressalva: na BASE, os casos `relogio voltou` e `passe quebrado` referenciam símbolos ainda inexistentes. O motivo correto do RED exige conferência pela sessão. Resultados executados [nao verificado].

**Teto medido por `git diff --numstat HEAD~1`**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto, incluindo migration | 227 | 240 |
| Testes | 370 | 370 | [nao verificado]

Maior linha acrescentada na peça: **224 colunas**.

LEI-AKITA: origem=app/ponto/livro_marcacao.py:27, testemunha=passe e linha do livro, RED=app/ponto/tests/test_livro_da_marcacao.py:197, quem-mais-le=três portas da batida e contagens do livro, juizes novos=0, padrao=Single Source of Truth.

## 01/01 18:27 · sessao c81d9949798d · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão executar suíte e mutantes | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:83

Troca aplicada exatamente como no anexo. Nenhuma discordância. [nao verificado]

- O clique e a devolução do foco usam o botão real do posto. `app/colaboradores/tests/test_gaveta_da_ficha.py:83,87`.
- O quadro simulado implementa `contains` conforme a cena. `app/colaboradores/tests/test_volta_calendario_drawer.py:31`.

**Teto conferido pelo diff:** produto 0/0, testes 3/5. Nenhuma conferência removida. [nao verificado]

**Mutantes propostos:**

- Remover a guarda que preserva a origem do foco. Deve falhar em `foco volta ao posto`. `app/templates/core/_drawer_generico.html:18`.
- Remover `contains` do quadro simulado. Deve reproduzir o erro original. `app/colaboradores/tests/test_volta_calendario_drawer.py:31`.

RED, suíte e morte dos mutantes [nao verificado]. Diff entregue na cópia, sem commit. [nao verificado]

## 01/01 18:25 · sessao 3aefdc55fc8e · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar suíte | onde: app/chamados/services/acoes_chamado.py:567

Concordo com o anexo. Diff aplicado integralmente, com hash de blob idêntico. [nao verificado]

- Produto: +1/−1 linha.
- Testes: nenhuma alteração. [nao verificado]
- Mutante descrito: devolver o import ao topo, violando `app/core/tests/test_contract_direcao_a16.py:112`.

RED e verde em execução: [nao verificado]. [nao verificado]

## 01/01 18:25 · sessao dd71149f540d · ENTRADA-LOTE52-0101 · leitura · origem=Code

RESUMO: achado | proximo: QUARENTENA-VENCIDA, curar os três testes excluídos | onde: app/core/testes_em_quarentena.txt:6

O anexo fornecido substituiu `x_1_linhas.md`, ausente na cópia. Hash Git [nao verificado]. Nenhuma sonda de produção executada. Os resultados históricos abaixo vêm dos registros fornecidos.
**Critério:** abaixo de dez pessoas, sem dinheiro errado exportado, cabe saída simples. Fechamentos abaixo têm teto zero. Alterações protegidas exigem `!`. CLAUDE.md:123,255-283.

### Leitura das 18 linhas

- **2242 — MAPA-TRAVAS:** entrada encerrada em 20/12, 18:31. F1, 15 pessoas/106 dias contrafactuais, ainda tem ordem conflitante em `app/ponto/services/cadastro_futuro.py:49` e `app/ponto/portas/celula.py:762`. Duas fatias encerradas sem pouso, 0 de 17 travamentos medidos. F2/F3/F5/F6 viraram avisos, F6 DIFF 0/0. F4 segue na 2247. Censo universal [nao verificado]. Corte de 20/12 liberou somente leitura até a conferência. app/docs/BACKLOG.md:2242-2243, app/docs/CORTES.md:1192-1195.
- **2244(2):** individual e massa já consultam competência paga. Cron, cobrança por pessoa e recobrança conservam caminhos anteriores. Cobrar este dia é autorizado. Exemplo sintético, 15/12 09h, uma disputa ressuscitada de competência paga pode gerar um push, quando deveria gerar zero e entrar na lista DP. Pílula pertence à Central. Impacto desse saldo [nao medido]. app/chamados/services/cobranca_folha.py:39, app/ponto/management/commands/alertar_disputas_pendentes.py:33, app/chamados/services/cobranca.py:140, app/chamados/services/disputa_emissao.py:1999, app/docs/CORTES.md:955,3069,3582.
- **2244(10):** lista textual ao DP expressamente autorizada em 17/11, sem escrita. O cadastro de pagamento externo guarda marca e competência, sem valores pagos. Diferença monetária [nao medido]. app/docs/CORTES.md:955, app/folha/models.py:78.
- **2245:** sem data continua excluído da massa e cobravel individualmente. Exemplo sintético, 15/12 09h, massa exclui um, individual admite um. Trata-se de triagem, conforme corte anterior. Em 28/09 eram 113 chamados sem data, 102 de disputa. app/chamados/views_cobrar.py:84, app/docs/BACKLOG.md:1306,2245.
- **2246:** erro possível permanece. Exemplo sintético, 31/12 19h, 12x36 sem célula, fotos de 27/12 e 01/01: leitor de dezembro responde folga, distância quatro dias. A foto mais próxima responde trabalho, distância um dia. O280 já carrega margem de 31 dias. O121 encerrada definitivamente em 24/12, medida 0/14.025 dias. Fechar pelo impacto. app/escala/models.py:1639, app/escala/alimentacao.py:87, app/ponto/calculador/cadastro.py:36, app/docs/LEIS.md:73, app/docs/CORTES.md:1789,1855.
- **2247:** reset individual já atômico, Colaborador antes de User. Restam atomicidade da troca pelo dono e ordem do lote. Medida histórica de 20/12 de 220 desligados alcançáveis, 702 dia-colab. Dano efetivo [nao verificado]. Cruza livro dos toques e ESMERIL em `app/api/views.py` e livro em `app/api/views_core.py`. Teto sugerido de uma volta após autorização, com portão de autenticação. Ronald autoriza colocar o saldo da ORDEM-CREDENCIAL na ordem viva? app/core/credenciais.py:99,515, app/colaboradores/management/commands/regerar_senhas_iniciais.py:65, app/api/views.py:2940, app/api/views_core.py:1245, app/docs/BACKLOG.md:2247, app/docs/CORTES.md:685,691.
- **2248:** régua e pre-push continuam com lançadores próprios. A moratória de ferramenta de 13/12 permanece, com exceção específica para a receita da prova em 01/01. Falhas atuais [nao medido]. Ronald autoriza o watchdog desses dois lançadores? bin/regua.sh:165, bin/pre-push.sh:142, app/docs/BACKLOG.md:3445, app/docs/CORTES.md:5157.
- **2254(5–7):** identificação HASNER_JOB já escrita e conferida, ambiente com imagem e árvore já registrado. Cópia medida antes da fila e sob trava, conferência posterior [nao verificado]. bin/pista_roda.sh:87, bin/pista_certifica.sh:73, app/core/tests/test_ambiente_do_run.py:50, bin/suite.sh:143,877.
- **2254(8–11):** B3 restrito ao merge pelo corte de 22/11. Certificador lê labels da régua, parser próprio sem divergência demonstrada. Comentários atualizados; resíduos vazios já excluídos da medida, corrigindo a classe da recusa rc3 registrada em 22/11 22:35. app/docs/CORTES.md:993-995, app/docs/LEIS.md:104, bin/pista_certifica.sh:86, bin/hook_stop_fila1.py:3, bin/suite.sh:118,155.
- **2255:** absorvida pela CLAUDE-MD-ENXUTO-2 em 18/12. Redução em bytes [nao verificado]. app/docs/BACKLOG.md:2255, app/docs/RELATO-ARQUIVO.md:60013.
- **2256:** ainda viva e autorizada como obra própria. Em 01/01, três testes com prazo vencido desde setembro continuam excluídos pelo runner. O correto é zero exclusões vencidas. Resultado isolado atual [nao verificado]. Perda de cobertura comprovada no instrumento. app/core/testes_em_quarentena.txt:6-8, app/core/runner_quarentena.py:115, app/docs/PROMPTS.md:2802, app/docs/CORTES.md:715.
- **2257:** ensaio concluído 22/11 21:36, contador 31.948→0, segunda passada zero, 47 absorvidas preservadas, ato futuro zero, reversão registrada. Duas perguntas movidas pelo consumidor ficaram com E4D-PROJECAO-UM-ESCRITOR. app/docs/BACKLOG.md:2257,2464.
- **2260:** prévia já recusa fora da sombra antes de aplicar e desfaz a transação. Arquivada em 18/12, condição histórica sombra_c2b=0. app/colaboradores/services/feriado_do_posto.py:390, app/colaboradores/tests/test_feriado_previa_da_marca.py:159, app/docs/BACKLOG.md:2260.
- **2261:** A3 cartão misto, A4 revalidação D1 sob trava, A5 carga em lote, A6/R4 teste de queries, A8 ordenação comum, R3 desempate por PK e eleitor API já corrigidos. Registro de 03/12 21:16, oito RED e 12/12 mutantes; prova individual dos mutantes [nao verificado]. Arquivo comum API com livro e ESMERIL, item já fechado. app/docs/BACKLOG.md:2261, app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:146,361,515,596,661, app/chamados/models.py:2796, app/api/views.py:1021.
- **2262:** pousada 23/12 08:44. Dos 119 cartões inicialmente medidos, 117 de 68 pessoas perderam formulário indevido. Hoje cabeçalho e formulário elegem alvo próprio. app/docs/BACKLOG.md:2262, app/chamados/services/fio.py:679, app/templates/chamados/partials/modal_fio.html:429.
- **2263:** já inclui disputas externas na carga e passa perguntas, decisões e batidas ao explicador. Medida de desempenho atual [nao medido]. app/chamados/services/fio.py:443,737, app/chamados/services/explicador.py:160.
- **2264:** permanece saldo. Exemplo sintético, 15/12 09h, uma pergunta ressuscitada em silêncio, competência aberta: tarefa responde `silencio_decidido`, zero ações; regra exige um caso ao admin. Corte de 17/11 registra e libera construção na fatia leitora da tarefa, após medida do estoque. Cruza PIRAMIDE pelo juiz registrado em `app/core/juizes.py:368`. Teto proposto uma volta, condicionado à medida. Literal do corte de 20/11 e quatro perguntas [nao verificado]. app/chamados/services/tarefa_do_dia.py:196,411, app/docs/CORTES.md:955.
- **2265:** escritor HLC centralizado em `registrar`, I23 mantido. Arquivada 18/12. app/chamados/models.py:5263,5368, app/chamados/services/validacao.py:181,315,394, app/chamados/management/commands/auditar_invariantes_chamados.py:1125.
- **2231:** absorvida pela B2b, E2 coleta e carimba pelo juiz sob trava. **2232:** absorvida pela F8, relógio injetado na borda e propagado ao CSF. Ambas arquivadas em 18/12. app/chamados/reconciliador.py:730,1782, app/ponto/services/cartorio.py:1361,2423, app/docs/BACKLOG.md:2231-2232.

### Sondas de leitura

- Para cada competência `(mes,ano)=(12,2026),(1,2027)`, usar `i,f=janela_fechamento(mes,ano,c.empresa)`; contar, em cada conjunto `R` de pares pessoa-dia, `len({cid for cid,d in R})` e `len(R)`. Limitar pelos dias inclusivos `i<=d<=f`. Dia/hora real e resultados destas sondas [nao medido]. app/ponto/janelas.py:66, app/colaboradores/models.py:323.
- **2242:** `CelulaDia.objects.filter(origem='gerada',data__range=(i,f)).values('colaborador_id','data').distinct()`, por empresa. Mede alcance, deadlocks efetivos [nao verificado]. app/escala/models.py:1975.
- **2247:** `LogAuditoria.objects.filter(modelo='User',acao='reset_senha_adm',criado_em__date__range=(i,f),valor_depois__has_key='colaborador_id').values('valor_depois__colaborador_id','criado_em__date').distinct()`. Mede atos registrados, dano concorrente [nao verificado]. app/core/models.py:349, app/core/credenciais.py:136.
- **2244(2)/2245:** `C=ChamadoColaborador.objects.filter(status_local__in=VIVOS).select_related('colaborador__empresa')`; selecionar `particionar_verbos(C)['mapa'][ch.pk]=='cobrar'`. Separar recusas de `muda_a_folha(ch,excluidos=lista)` por `exportada`, `paga_fora`, `sem_data`. Sem data, contar chamados e pessoas pelo mês de `criado_em`, dias do fato desconhecidos. app/chamados/models.py:50,80, app/chamados/services/verbos.py:30, app/chamados/services/cobranca_folha.py:39.
- **2244 cron/recobrança:** `DisputaSupervisao.objects.filter(fechada_em__isnull=True).prefetch_related('perguntas')`; para cron, todas as perguntas; para recobrança, `pendentes_do_questionario(d)[1]`; para cobrança por pessoa, `checar_cobranca(colaborador=c)['ok']` e `consulta_do_app(c)['pendentes']`. Filtrar pelo dia do turno da pergunta e `competencia_ja_paga`. app/chamados/models.py:1988,3038, app/chamados/juizes.py:373, app/chamados/services/disputa_vista.py:45, app/chamados/services/cobranca.py:75, app/folha/services/competencia_paga.py:23.
- **2246:** para cada colaborador, carregar todas as escalas e `celulas_do_periodo([c.pk],i,f)`. Por dia `d`, `ec=vinculo_do_dia(c.pk,d,escalas,celulas=celulas)`; para 12x36 comparar `ec.eh_dia_trabalho(d,celulas=celulas,folgas=folgas_do_periodo([ec.pk],d,d))` com `ec.eh_dia_trabalho(d,celulas=celulas)`. Contar divergentes. app/escala/alimentacao.py:54,87,248, app/escala/models.py:1130,1339,1879.
- **2257:** `linhas_a_criar()` retorna baldes por empresa/mês/ano. Unir PKs dos baldes `resposta` e `validacao`; consultar `PerguntaDisputa.objects.filter(pk__in=pks).values('colaborador_id','data_evento').distinct()`. app/chamados/management/commands/backfill_decisoes_pergunta.py:44, app/chamados/models.py:3051.
- **2261/2262/2263:** `montar_chamados_fio(c,com_explicacao=True)`; comparar aberta eleita com `_disputa_do_chamado(ch)`, alvo admin com `disputa_da_reabertura_no_chamado(ch,confirmar=True)` e ordem com `chave_ordem_pergunta`. Contar dias das perguntas divergentes. Medir N+1 por `CaptureQueriesContext`, um versus quatro cartões externos. Corrida GET→POST exige RED concorrente, fotografia atual insuficiente. app/chamados/services/fio.py:123,635,679, app/chamados/services/disputa_vista.py:33, app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:661.
- **2244(10)/2264:** `DecisaoPergunta.objects.filter(ato='reabertura',da_ressuscitacao=True).select_related('pergunta__colaborador__empresa').prefetch_related('pergunta__decisoes')`; por pergunta, selecionar último ato marcado e último ato anterior não marcado igual a `silencio`; consultar `pergunta_viva`, dia do turno, K10 e `tarefa_do_dia`. Separar lista DP e casos abertos sem ação ADMIN. app/chamados/models.py:4886, app/chamados/juizes.py:963, app/chamados/services/tarefa_do_dia.py:1317.
- **2265/2232:** usar exatamente `_atos_i23` de `app/chamados/management/commands/auditar_invariantes_chamados.py:1131`, buscar `PerguntaDisputa.objects.filter(pk__in=_atos_i23.values('pergunta_id'))`, agrupar por pessoa e data_evento. Relógio histórico da borda [nao verificado].
- **2231:** `{(p.colaborador_id,p.data_evento) for c in Colaborador.objects.all() for p in perguntas_absolvidas_pela_celula(c,agora=agora) if p.data_evento and i<=p.data_evento<=f}`. Mede candidatas E2 atuais. app/chamados/reconciliador.py:829.
- Instrumentos **2248/2254/2255/2256** têm unidade run/teste, sem equivalência em colab-dia. Sonda da quarentena `len(quarentena_vencida(ler_quarentena(),agora.timestamp()))`; demais, registros dos runs [nao medido]. **2260** tem prova somente na sombra. app/core/esteira_vigia.py:1127, app/core/quarentena_lista.py:27, app/colaboradores/services/feriado_do_posto.py:390.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2242 | F1 | FECHAR | Dona registrada, duas fatias encerradas sem impacto | app/docs/BACKLOG.md:2243 |
| 2242 | F2 | FECHAR | Aviso de regularização | app/docs/BACKLOG.md:2242 |
| 2242 | F3 | FECHAR | Aviso de matrícula | app/docs/BACKLOG.md:2242 |
| 2242 | F4 | FATIA DE ORDEM-CREDENCIAL | Dona existente | app/docs/BACKLOG.md:2247 |
| 2242 | F5 | FECHAR | Aviso de lote | app/docs/BACKLOG.md:2242 |
| 2242 | F6 | FECHAR | DIFF zero | app/docs/BACKLOG.md:2242 |
| 2244 | 2 | FATIA DE CENTRAL-DE-ACAO | Pílula na dona, restante sem impacto medido | app/docs/CORTES.md:3069 |
| 2244 | 10 | LISTA AO DP | Saída textual ordenada | app/docs/CORTES.md:955 |
| 2245 | 3 | LISTA AO DP | Triagem de data | app/chamados/services/cobranca_folha.py:67 |
| 2246 | Margem | FECHAR | Zero divergências medidas | app/docs/BACKLOG.md:2246 |
| 2247 | F4 | ESPERA PALAVRA | Fora da ordem viva | app/docs/BACKLOG.md:2247 |
| 2248 | 1 | ESPERA PALAVRA | Moratória vigente | app/docs/CORTES.md:5157 |
| 2254 | 5 | JA FAZ | Identidade do run escrita | bin/pista_roda.sh:87 |
| 2254 | 6 | JA FAZ | Ambiente registrado | bin/suite.sh:877 |
| 2254 | 7 | FECHAR | Dano atual sem medida | bin/suite.sh:165 |
| 2254 | 8 | FECHAR | Corte limita B3 ao merge | app/docs/CORTES.md:993 |
| 2254 | 9 | FECHAR | Divergência sem prova | bin/pista_certifica.sh:86 |
| 2254 | 10 | JA FAZ | Comentários contextualizados | bin/hook_stop_fila1.py:3 |
| 2254 | 11 | JA FAZ | Resíduos tratados na medição | bin/suite.sh:118 |
| 2255 | Poda | FECHAR | Absorvida | app/docs/BACKLOG.md:2255 |
| 2256 | Três testes | OBRA | Três exclusões vencidas ainda ativas | app/core/testes_em_quarentena.txt:6 |
| 2257 | Ensaio | FECHAR | Ensaio concluído | app/docs/BACKLOG.md:2257 |
| 2260 | Prévia | JA FAZ | Guarda na origem | app/colaboradores/services/feriado_do_posto.py:390 |
| 2261 | A3 | FECHAR | Cartão misto coberto | app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:146 |
| 2261 | A4 | FECHAR | Revalidação sob trava | app/chamados/models.py:2796 |
| 2261 | A5 | JA FAZ | Carga em lote | app/chamados/services/fio.py:443 |
| 2261 | A6 | FECHAR | Teste de inclinação das queries | app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:661 |
| 2261 | A8 | JA FAZ | Ordem comum | app/chamados/services/ordem_perguntas.py:1 |
| 2261 | R3/R4 | FECHAR | Selos presentes, pouso registrado | app/docs/BACKLOG.md:2261 |
| 2261 | API | FECHAR | Eleição compartilhada | app/api/views.py:1021 |
| 2262 | A9 | FECHAR | 117 cartões corrigidos | app/docs/BACKLOG.md:2262 |
| 2263 | N+1 | JA FAZ | Externas incluídas na carga | app/chamados/services/fio.py:443 |
| 2264 | Silêncio | FATIA DE PIRAMIDE-DOS-JUIZES | Leitor depende do juiz, falta medida | app/core/juizes.py:368 |
| 2265 | HLC | FECHAR | Escritor único existente | app/chamados/models.py:5368 |
| 2231 | CSF | FECHAR | Absorvida pela B2b | app/docs/BACKLOG.md:2231 |
| 2232 | Relógio | FECHAR | Absorvida pela F8 | app/docs/BACKLOG.md:2232 |

### Pedido do construtor — QUARENTENA-VENCIDA

**CASO-DE-ORIGEM**  
Em 01/01/2027, três testes ainda podados da suíte por prazos vencidos em setembro. app/core/testes_em_quarentena.txt:6-8.
**ARQUIVOS**  
`app/pautas/tests/test_pauta_do_dia.py:47`, `app/ponto/tests/test_esmeril_espelho.py:48,57`, `app/core/testes_em_quarentena.txt:6`. Lápide somente se demonstrada obsolescência, conforme app/docs/BACKLOG.md:2256.
**decisoes**  
Curar fixtures e relógio na origem. Remover as três exclusões depois da prova isolada. app/core/testes_em_quarentena.txt:4.
**RED**  
Conferir `len(ler_quarentena())==0`: hoje dá três pela lista versionada. Executar isoladamente os três testes para localizar as falhas antes da cura. app/core/quarentena_lista.py:27.
**leitores**  
Runner e vigia da árvore. app/core/runner_quarentena.py:115, app/core/quarentena_lista.py:1.
**escritores**  
Somente testes e lista de quarentena. app/core/testes_em_quarentena.txt:5.
**perguntas de lei (número)**  
Zero. Autorização registrada em app/docs/PROMPTS.md:2802.
**PROIBIDO**  
Produto, motor, escalas, migrations, competência exportada, enfraquecer asserções ou tocar tela guardada. CLAUDE.md:123,255-283.
**TETO**  
Uma volta proposta. Arquivo comum com as obras guardadas [nao verificado]. Se exigir cura de produto, devolver à dona correspondente.

## 01/01 18:25 · sessao b4747da3f619 · ENTRADA-LOTE51-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2184

**ENTRADA-LOTE51-0101 — 01/01/2027.** Usei o anexo transcrito no pedido. A identidade Git da cópia e os logs originais estão [nao verificado].

Critério aplicado a todos os itens, incluindo o teto de zero voltas para entradas encerradas. Abaixo de dez pessoas, sem dinheiro errado exportado, cabe saída simples. Motor, competência exportada e alterações de escala ou vínculo exigem `!`. CLAUDE.md:193-195,255-283, app/docs/LEIS.md:124,140, app/docs/CORTES.md:1208.

### Resultado por entrada

- **2182:** pousada em 29/11. O motor desconta o intra indenizado da dobra. No teste de 20/11, 15h–23h, antes HE100=480 min, correto=420 min e intra=60 min. Medida original: duas pessoas, dois dias, 16,3 e 60 minutos de intra. Cruza O280 e o motor antigo. app/docs/BACKLOG.md:2182, app/ponto/motor_calculo_v2.py:789-828, app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:172-186.
- **2183:** pousada em 25/11. Espelho, PDF e API reconhecem ausência aberta pelos estados oficiais. Erro atual [nao verificado]. Cruza livro dos toques e ESMERIL-V2 em `app/api/views.py`. app/ponto/services/espelho.py:616, app/relatorios/pdf_espelho.py:641, app/api/views.py:1579, app/docs/BACKLOG.md:2183.
- **2184 (1):** os dois conjuntos coincidem hoje. Estado futuro sem palavra poderia quebrar o leitor. Nenhum caso atual provado. app/ponto/services/dia_decidido.py:147-150,480, app/ponto/services/ausencia.py:1098.
- **2184 (2):** comentário desatualizado, pois a implementação consulta `ESPERA`. Sem efeito comprovado no produto. app/ponto/services/dia_decidido.py:145-150,480.
- **2184 (3) e 2185:** pousada em 17/12. Eram 21 lançamentos de 12 pessoas com duas esperas na frase. Histórico atualmente usa a palavra do veredito. app/docs/BACKLOG.md:2185, app/ponto/services/dia_decidido.py:674-681.
- **2184 (4):** ainda existe oferta de anexo para férias abertas, cuja porta recusa o anexo. Correto seria omitir a oferta. Dia, horário e pessoa reais [nao verificado]. O registro de 19/12 informa zero férias abertas. Cruza livro e ESMERIL-V2. app/api/views.py:1050-1067, app/ponto/services/ausencia.py:173-179, app/docs/RELATO.md:7063.
- **2186 (1):** o badge usa `get_status_display`, enquanto o veredito usa `ESPERA`. Duas fontes, mesma espera. **(2):** falta acento. Exemplos registrados em 25/11 e 04/06, smoke aprovado, horários [nao verificado]. Acabamento de tela. Aval registrado sem construção, prazo de liberação [nao verificado]. app/templates/ponto/espelho.html:206, app/ponto/models.py:711, app/ponto/services/dia_decidido.py:149, app/docs/BACKLOG.md:2186, app/docs/PROMPTS.md:2993.
- **2187:** absorvida em 18/12 pelas quatro donas registradas. Nove selos em 25/11 às 21h40, zero no lote empurrado. Instrumento, sem medida de pessoas ou dias aplicável. app/docs/BACKLOG.md:2187, app/docs/RELATO-ARQUIVO.md:59866-59871.
- **2215:** pousada em 22/11. A tela oferece o ato para um dia, `editar_dia` grava célula e trilha, Resolver dia permite lançar a falta. Teste de 02/11 demonstra a troca `False→True`. Horário real [nao verificado]. Cruza livro e aparência. app/ponto/views.py:3770-3783, app/ponto/portas/celula.py:792-826, app/ponto/tests/test_kaua_feriado_pela_tela.py:149-180.
- **2218 (1):** col1036, 20/11, 7,29 h trabalhadas e HE100=0 no dado original. Autópsia individual completa [nao verificado]. **(2):** medida posterior registrada de 42 pessoas, 75 dias, 533,95 h na comp. 11. **(3):** absorvida pela FERIADO-UM-JUIZ. A regra atual classifica pelo ciclo, escala certa e causa da folga. Cruza O280 em `app/ponto/calculador/regras.py`. app/docs/BACKLOG.md:2218,2381-2382, app/docs/LEIS.md:117,120, app/ponto/calculador/regras.py:390-450.
- **2222 (1):** col1041, em 28/11, ficou fora do TXT pelo motivo próprio. **(2):** formulário recusa `VIGIA`. Ambas pousadas, erros de layout=0 na comp. 11 emp2. **(3):** conta teste registrada, dano [nao verificado]. app/docs/BACKLOG.md:2222, app/folha/export.py:1066-1075, app/colaboradores/views.py:1360-1364.
- **2224:** chave crua ainda aparece na mensageria. Correto seria “Código Domínio inválido”. Cinco ocorrências entre outubro e dezembro, três colaboradores da comp. 11 encaminhados ao DP. Fechada em 18/12, reabre com dez pessoas. app/docs/BACKLOG.md:2224,1371, mensageria/nucleo/ferramentas.py:1198-1203, app/folha/views.py:23.
- **2236:** a consulta da porta de feriado continua sem aplicar o filtro das empresas visíveis. O drawer já consulta colaboradores autorizados. Registro de 19/12 indica zero expostos, 26 usuários autorizados e 571 ativos visíveis. Caso real indevido [nao verificado]. Cruza livro em `app/ponto/views.py`. app/ponto/views.py:3759, app/colaboradores/views.py:3295-3303, app/docs/RELATO.md:6999.
- **2237:** o botão continua disponível em feriado que coincide com folga do ciclo. A edição humana transforma efetivamente a célula em dia trabalhável. Regra proibindo esse ato [nao verificado]. Cabe aviso caso se prove confusão. Cruza aparência e livro. app/colaboradores/services/calendario.py:990-1034, app/ponto/portas/celula.py:792-809.
- **2238:** chave sem edição direta pela tela. Já existe escritor com trilha e regeneração. Corte CANCELA-UI-TRABALHA-EM-FERIADO-1911-1130, de 19/11, determinou registro sem construir. Texto literal em CORTES [nao verificado]. O corte semanal limita o efeito da chave. **Ronald, autoriza transformar a chave do vínculo em decisão humana pela tela?** Exige `!`, cruza aparência e P4. app/docs/BACKLOG.md:2238,2844, app/docs/CORTES.md:981, app/escala/models.py:1155-1188, app/colaboradores/services/vinculo.py:977-1032.
- **2239:** formulário comum não grava a marca. A porta `aplicar_marca` já oferece trilha e propagação aos vínculos pertinentes. Proibição sem aval registrada em 22/11, liberação [nao verificado]. **Ronald, autoriza ligar o formulário do posto à porta existente da marca?** Exige `!`, cruza aparência. app/docs/BACKLOG.md:2239, app/colaboradores/views.py:1035-1066, app/colaboradores/services/estrutura.py:157-163, app/colaboradores/services/feriado_do_posto.py:298-375.
- **2240:** O198 já recusa falta em dia sem jornada. Col945 e col911 em 02/11 recusados. Restaram dois dias de cadastro, col741 e col474. Alterar ausência aprovada exige autorização. app/docs/BACKLOG.md:2240, app/ponto/precedencia.py:611-635, app/docs/CORTES.md:752.
- **2241:** MAPA-TRAVAS cumpriu a entrada e K1 pousou em 23/12, liberando a dependência. P4 ainda calcula a chave antes da trava necessária. C2 também guarda decisão antes da transação. Corrida real, pessoas e dias [nao medido]. Teto proposto de uma volta, condicionado a prova e `!`. app/docs/BACKLOG.md:2241-2243, app/docs/CORTES.md:1192-1194, app/colaboradores/management/commands/sincronizar_feriado_admin.py:40-73, app/chamados/services/acoes_chamado.py:154-175.
- **2233:** produtor carimba o total, mas falta a projeção no Estado e Relato. Medida original de 3.735 perguntas reatáveis às 11h, data [nao verificado]. Resto já pertence à ORFAS-VOLTOU. Teto proposto de uma volta de instrumento. app/docs/BACKLOG.md:2233,2293, app/chamados/management/commands/reconciliar_chamados.py:113-133, bin/gerar_estado.py:302-305, bin/relato.sh:43-53.
- **2229 (1):** OS6 pousou em 04/12. O teste de 42148 cobre 30/11, E07h, S19h e reconciliação às 19h45. O legado 36403 ainda tem pergunta de lei. **Ronald, a saída comprovada pode encerrar chamado legado sem marco nomeado quando existe outro marco faltante?** app/docs/BACKLOG.md:2228-2229, app/chamados/tests/test_os6_turno_aberto_saida.py:554-582, app/docs/RELATO.md:17801-17805.
- **2229 (2):** 160 casos com saída não retratada, número de pessoas distintas [nao verificado]. A homologação de 11/12 já passou. Apply continua condicionado à reversão prévia, SO_FOTO, prova de frota e `!` na competência entregue. **(3):** amostra de dez registrada, resultado bruto [nao verificado]. app/docs/BACKLOG.md:2229, app/docs/PROMPTS.md:3397,3650, app/docs/LEIS.md:160.

### Sondas somente leitura

Para cada consulta, repetir `(m,y)` em `[(12,2026),(1,2027)]`. Para cada empresa `e`, usar `ini,fim=janela_fechamento(m,y,e)`. Contar o conjunto `P` de pares `(colaborador_id,data)` por `len({c for c,d in P}),len(P)`. Resultados atuais de todas as sondas [nao medido]. app/ponto/janelas.py:66-69, app/escala/models.py:1978-1988.

- **2182:** `R=medir(e,m,y)['minuto_em_duas_rubricas']`. `P={(x['colab'],date.fromisoformat(x['dia'])) for x in R if feriados_do_colab(x['colab'],date.fromisoformat(x['dia']),date.fromisoformat(x['dia']))}`. Separar os casos que o medidor declara sem medida. app/folha/porta_export.py:378,591-599,727-728, app/core/feriados.py:135-166.
- **2183, 2184(1), 2186:** para cada `c` da empresa, `A=cobertura_ausencia_periodo(c,ini,fim,para='cobranca')`. `P={(c.pk,d) for d,a in A.items() if a.esta_aberta}`. Para 2184(1), acrescentar `a.status not in ESPERA`. Para 2186, `a.status=='aguardando_decisao'`. Comentário do item 2 não tem universo de produção. app/ponto/turnos.py:3001-3030, app/ponto/models.py:721-730.
- **2184(3), 2185:** para cada `c`, `H=linha_do_tempo(c)`. Selecionar `h` em que `sum(s in h['rotulo'].lower() for s in ESPERA.values())>1`. `P={(c.pk,d) for h in H selecionado for d in decididos_do_periodo(c,ini,fim,ausencias=[h['ausencia']])}`. app/ponto/services/dia_decidido.py:595-629,654-691.
- **2184(4):** para cada `c`, obter `ids={ch.contexto_json.get('ausencia_id') for ch in chamados_visiveis_colab(c,hoje=fim,fotografia={}) if ch.modulo_origem=='ausencia_colab'}`. `q=Ausencia.objects.filter(colaborador=c,pk__in=ids,tipo='ferias',status__in=ABERTAS).filter(Q(documento='')|Q(documento__isnull=True))`. Contar pares de `decididos_do_periodo(c,ini,fim,ausencias=q)`. app/chamados/models.py:52-67, app/ponto/models.py:754-824, app/api/views.py:1018-1067.
- **2215, 2236:** `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),pk__in=LogAuditoria.objects.filter(acao='editar_dia',modelo='CelulaDia',valor_depois__motivo__startswith='feriado vira dia de trabalho:').values('objeto_id')).values_list('colaborador_id','data').distinct()`. Para 2236, acrescentar `.exclude(colaborador__empresa__in=empresas_visiveis())`; mede atos gravados segundo visibilidade atual, histórico [nao verificado]. app/core/models.py:349-371, app/ponto/portas/celula.py:811-821, app/colaboradores/queries.py:83-93.
- **2218:** candidatos `DiaPago.objects.filter(colaborador__empresa=e,mes=m,ano=y,tipo='dia',versao='motor',minutos_realizados__gt=0,horas_extras_100_feriado=0)`. Manter feriado real, célula `trabalha=False` e veredito HE100 de `rubrica_da_folga` usando `escala_certa_no_dia`, `feriado_em_dobra_do_ciclo` e vínculo de `escala_vigente`. Contar `(x.colaborador_id,x.data)`. DIFF exato em minutos exige excluir supressão total e dias sem par. app/ponto/models.py:320-356, app/ponto/calculador/regras.py:333-450.
- **2222, 2224:** `ids={i['colaborador_id'] for i in classificar_export(e,m,y) if i['motivo']=='codigo_dominio_invalido'}`. Pessoas=`len(ids)`. Dias de exposição=`CelulaDia.objects.filter(colaborador_id__in=ids,data__range=(ini,fim)).values_list('colaborador_id','data').distinct()`. Cadastro retido não possui dia próprio de retenção. Uso do copiloto e conta teste [nao verificado]. app/folha/export.py:960-968,1066-1075, app/folha/fora_da_folha.py:190-196, app/colaboradores/models.py:313-327.
- **2237:** `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),trabalha=False)`; para cada célula `x`, obter `v=escala_vigente(x.colaborador,x.data)`. Manter feriado da pessoa, ciclo `6x1`, `v.tipo_escala.eh_dia_trabalho(x.data) is False` e ausência de veto em `motivo_que_barra_ato_humano`. Contar os pares. app/colaboradores/services/calendario.py:990-1034, app/ponto/services/fechamento.py:2048-2101.
- **2238, 2239:** para cada `c` da empresa e `d in feriados_do_colab(c,ini,fim)`, obter `v=vinculo_do_dia_carregado(c.pk,d)`. Para 2238, comparar `v.trabalha_em_feriado` com `v.padrao_trabalha_em_feriado(v.tipo_escala,v.posto,cargo=c.cargo)` quando houver vínculo. Para 2239, filtrar `segue_a_marca(v.tipo_escala,c.cargo)` e `v.posto.opera_em_feriado is not None` e chave divergente da marca. Contam divergências cadastrais, demanda pela tela [nao verificado]. app/escala/models.py:1130-1188, app/escala/alimentacao.py:309, app/colaboradores/services/feriado_do_posto.py:209-239.
- **2240:** para cada `c`, `P={(c.pk,d) for a in ausencias_na_janela(c,'falta',ini,fim) for d in datas_no_periodo(a,ini,fim) if (v:=escala_vigente(c,d)) is not None and v.eh_dia_trabalho(d) is False}`. Limbo e ausência de vínculo em estratos separados. app/folha/export.py:67-95, app/escala/models.py:1339-1365.
- **2241:** a corrida histórica não pode ser contada pelo cadastro atual. Sonda mínima de exposição é comparar a chave desejada pelo predicado de `sincronizar_feriado_admin` com a chave gravada nos vínculos vigentes, recortando os dias gerados da competência. A concorrência e o C2 permanecem [nao medido]. app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-65, app/escala/models.py:1932-1995.
- **2233:** para cada `c`, `P.update((c.pk,d) for d in perguntas_orfas_reatavies(c).filter(data_evento__range=(ini,fim)).values_list('data_evento',flat=True))`. Contar perguntas sem data separadamente. app/chamados/reconciliador.py:1955-1975, app/chamados/models.py:4337-4348.
- **2229:** `ChamadoColaborador.objects.filter(status_local__in=VIVOS,modulo_origem__in=MODULOS_DE_TURNO)`; selecionar `d=dia_do_fato(ch,estruturado=True)` na janela. `ts=[t for t in turnos_do_colab(ch.colaborador,d,d) if t.entrada and (not chave_do_turno(ch) or chave_do_turno(entrada_timestamp=t.entrada.timestamp)==chave_do_turno(ch))]`. Contar `(ch.colaborador_id,d)` quando `len(ts)==1`, saída presente, `tipo=='S'`, `retratada_em is None` e `not ts[0].aberto`. Separar ambiguidades. O filtro histórico dos 160 permanece [nao verificado]. app/chamados/models.py:52-69, app/chamados/juizes.py:92-142,2484-2491, app/ponto/turnos.py:1993-2017,3126-3159.

### Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2182 | Dobra | JA FAZ | Intra descontado da dobra | app/ponto/motor_calculo_v2.py:789 |
| 2183 | Espelho | JA FAZ | Espera lida pelo estado | app/ponto/services/espelho.py:616 |
| 2184 | 1 | FECHAR | Conjuntos coincidem | app/ponto/services/dia_decidido.py:147 |
| 2184 | 2 | FECHAR | Comentário sem efeito | app/ponto/services/dia_decidido.py:145 |
| 2184 | 3 | JA FAZ | Histórico já corrigido | app/docs/BACKLOG.md:2185 |
| 2184 | 4 | FECHAR | Oferta indevida, zero caso registrado | app/docs/RELATO.md:7063 |
| 2185 | Histórico | JA FAZ | Uma espera por lançamento | app/ponto/services/dia_decidido.py:674 |
| 2186 | 1 | FECHAR | Duas fontes concordam | app/templates/ponto/espelho.html:206 |
| 2186 | 2 | FECHAR | Acento, sem dano provado | app/ponto/services/dia_decidido.py:149 |
| 2187 | Selos | FECHAR | Absorvida pelas donas | app/docs/BACKLOG.md:2187 |
| 2215 | Tela | JA FAZ | Edição individual com trilha | app/ponto/views.py:3778 |
| 2218 | 1 | FECHAR | Absorvida pelo juiz único | app/docs/BACKLOG.md:2218 |
| 2218 | 2 | FECHAR | Medida histórica registrada | app/docs/BACKLOG.md:2381 |
| 2218 | 3 | FECHAR | Dona já pousada | app/docs/BACKLOG.md:2382 |
| 2222 | 1 | JA FAZ | Retenção com motivo próprio | app/folha/export.py:1070 |
| 2222 | 2 | JA FAZ | Cadastro recusa código inválido | app/colaboradores/views.py:1361 |
| 2222 | 3 | FECHAR | Só registro da conta teste | app/docs/BACKLOG.md:2222 |
| 2224 | Rótulo | FECHAR | Cinco ocorrências, saída ao DP | app/docs/BACKLOG.md:2224 |
| 2236 | Visibilidade | FECHAR | Zero exposto na medida registrada | app/docs/RELATO.md:6999 |
| 2237 | Botão | FECHAR | Dano da oferta não provado | app/ponto/portas/celula.py:792 |
| 2238 | Vínculo | ESPERA PALAVRA | Decisão humana pede corte | app/docs/BACKLOG.md:2844 |
| 2239 | Posto | ESPERA PALAVRA | Porta geral exige aval | app/docs/BACKLOG.md:2239 |
| 2240 | Falta | LISTA AO DP | Dois dias de cadastro | app/docs/BACKLOG.md:2240 |
| 2241 | P4 e C2 | ESPERA ! | Travas e escrita de vínculo | app/docs/BACKLOG.md:2243 |
| 2233 | Vigia | FATIA DE ORFAS-VOLTOU | Leitor pendente na dona | app/docs/BACKLOG.md:2293 |
| 2229 | 1, 42148 | JA FAZ | RED incorporado à OS6 | app/docs/RELATO.md:17805 |
| 2229 | 1, 36403 | ESPERA PALAVRA | Marco legado exige regra | app/docs/RELATO.md:17801 |
| 2229 | 2 | ESPERA ! | Apply em competência entregue | app/docs/BACKLOG.md:2229 |
| 2229 | 3 | FECHAR | Amostra registrada | app/docs/RELATO.md:17694 |

**Nenhuma obra independente abre.** As entradas restantes têm dona, dependem de autorização ou carecem de impacto provado pela ENTRADA-DE-OBRA. CLAUDE.md:259-283.

## 01/01 18:23 · sessao 6733704ca6b3 · - · - · origem=Ronald (tmux)

- **2187 — FECHAR.** Absorvida em 18/12 pelas quatro donas registradas. Nove selos vermelhos em 25/11 21h40, nenhum do lote. A contagem atual é [nao verificado]. Consulta de pessoas e dias inaplicável a selos de host. Teto zero. `app/docs/BACKLOG.md:2187,1552,2725`, `app/docs/CORTES.md:1094`.
- **2233 — FATIA DE ORFAS-VOLTOU.** Produtor carimba UTC e publica 3735 órfãs às 11h, segundo a medida antiga. Falta projeção no ESTADO/RELATO, entrega explicitamente incluída no saldo da dona. Cruza PUBLICADOR-NUMA-PASSADA em `bin/relato.sh`. Proposta de uma volta de instrumento, pouso próprio pela L-105. `app/docs/BACKLOG.md:2233,2293,3472`, `app/chamados/management/commands/reconciliar_chamados.py:113,131`, `bin/gerar_estado.py:302`, `bin/relato.sh:50`, `app/docs/LEIS.md:133`.
- **2241 — ESPERA !.** MAPA-TRAVAS concluída em 20/12 e ORDEM-CADASTRO-CELULA pousada em 23/12, desbloqueando P4. A origem ainda seleciona e decide antes da trava e grava vínculo/regenera. C2 ainda consulta encerramento antes da transação. Impacto de concorrência [nao medido]. Exige vínculo e pode recalcular dinheiro. Teto proposto uma volta, subordinada à medida. `app/docs/BACKLOG.md:2241-2243`, `app/docs/CORTES.md:1192`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73`, `app/colaboradores/services/vinculo.py:977,1004-1027`, `app/chamados/services/acoes_chamado.py:154-174`.
- **2229(1) — ESPERA PALAVRA pelo legado.** 42148 tem RED na árvore, fixture 30/11, E 07h, S 19h, emissão 19h20, sincronização 19h45. 36403 legado sem marco nomeado saiu da OS6. A geometria da entrada fechada basta para encerrar a cobrança legada mesmo com outro marco real faltante no dia? O caso de múltiplos turnos sem entrada declarada também espera decisão. `app/ponto/tests/test_os6_turno_aberto_saida.py:104,131,554`, `app/docs/RELATO.md:17801-17805`, `app/ponto/services/cartorio.py:1819`.
- **2229(2) — ESPERA !.** Os 160 registros com S não retratada são medida antiga, número de pessoas distintas desconhecido. DESTRAVA exige reversão, SO_FOTO e prova de frota. ORDEM-RESTAURA registrou sem vez até homologação de 11/12. Apply posterior [nao verificado]. Teto zero voltas de código. `app/docs/BACKLOG.md:2229`, `app/docs/PROMPTS.md:3397,3650`, `app/docs/LEIS.md:160`. Literal desses dois cortes em CORTES [nao verificado].
- **2229(3) — FECHAR.** Amostra de dez consta como realizada em `app/docs/RELATO.md:17694`, sem log bruto, resultado atual [nao verificado]. Sondas de exposição, classificação pelos juízes reais e campos dos modelos foram encaminhadas ao agente principal.

## 01/01 18:23 · sessao a09cb3eedb73 · O280 · leitura · origem=Code

RESUMO: script pronto | embrulha lavratura_dos_julgados e ajustes_semanais | onde: app/ponto/management/commands/diff_calculador.py:102,113

```python
import json
import logging
from collections import Counter
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.db import connection, transaction
from colaboradores.models import Colaborador
from ponto.management.commands import diff_calculador as diff


CAMPOS_DIA = (
    "atraso", "antecipada", "abono", "extra",
    "tolerado", "descoberto", "trabalho", "falta",
)
CAMPOS_SEMANA = (
    "excedente", "ja_pago", "pendente", "autorizada",
)


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass

    def isatty(self):
        return False


def medir(mes, ano, acumulado):
    comp = f"{mes:02d}/{ano}"
    totais = Counter(dict.fromkeys((
        "pessoas_alvo", "pessoas", "pessoas_completas",
        "dias", "semanas", "trechos", "trechos_suspeitos",
        "trechos_duracao_zero", "trechos_duracao_subsegundo",
        "dias_subsegundo", "semanas_subsegundo",
        "erros", "erros_lote", "erros_ocorrencias",
        "pessoas_retentadas",
        "pessoas_dia_individual", "pessoas_semana_individual",
    ), 0))

    campos_dia = Counter(dict.fromkeys(CAMPOS_DIA, 0))
    campos_semana = Counter(
        dict.fromkeys((*CAMPOS_SEMANA, "ja_pago_conhecido"), 0)
    )
    erros_tipos = Counter()
    erros_pessoas = set()
    linhas = Counter()
    omitidas = Counter()

    diarios = {}
    semanais = {}
    atual = None
    silencio = Silencio()

    def emitir(tipo, cid, dia, campo, segundos):
        if linhas[tipo] < 60:
            print(
                f"FAM1 {comp} {tipo} col{cid} "
                f"{dia} {campo} {segundos:.9f}",
                flush=True,
            )
            linhas[tipo] += 1
        else:
            omitidas[tipo] += 1

    def registrar_erro(cid, nome):
        erros_tipos[nome] += 1
        totais["erros_ocorrencias"] += 1
        if cid is None:
            totais["erros_lote"] += 1
            emitir("ERRO_LOTE", 0, "-", nome, 0)
        else:
            erros_pessoas.add(cid)
            emitir("ERRO", cid, "-", nome, 0)

    original_dia = diff.lavratura_dos_julgados
    original_semana = diff.ajustes_semanais

    # diff_calculador.py:102-104
    def capturar_dia(colab, *args, **kwargs):
        nonlocal atual
        atual = colab.pk
        resposta = original_dia(colab, *args, **kwargs)
        diarios.setdefault(atual, resposta)
        return resposta

    # diff_calculador.py:105-115
    def capturar_semana(*args, **kwargs):
        resposta = original_semana(*args, **kwargs)
        semanais.setdefault(atual, resposta)
        return resposta

    def executar(selecao=""):
        nonlocal atual
        atual = None
        # Savepoint para permitir continuar após erro de consulta.
        with transaction.atomic():
            with redirect_stdout(silencio), redirect_stderr(silencio):
                comando = diff.Command(
                    stdout=silencio, stderr=silencio
                )
                # Porta real: diff_calculador.py:117-119.
                comando.handle(
                    dia_e_pares_v3=True,
                    mes=mes,
                    ano=ano,
                    colab=selecao,
                    limite_colabs=0,
                )

    def pessoa_do_erro(exc):
        # Identifica o cid quando a exceção saiu do laço individual.
        # diff_calculador.py:94-115.
        tb = exc.__traceback__
        while tb is not None:
            if (
                tb.tb_frame.f_code
                is diff.Command._dia_e_pares_v3.__code__
                and 94 <= tb.tb_lineno <= 115
            ):
                return tb.tb_frame.f_locals.get("cid")
            tb = tb.tb_next
        return None

    # Mesmo universo de diff_calculador.py:78-83.
    try:
        with transaction.atomic():
            ids = list(
                Colaborador.objects.filter(empresa__ativa=True)
                .order_by("empresa_id", "pk")
                .values_list("pk", flat=True)
            )
        totais["pessoas_alvo"] = len(ids)
    except Exception as exc:
        ids = []
        totais["pessoas_alvo"] = None
        registrar_erro(None, type(exc).__name__)

    if ids:
        with patch.object(
            diff, "lavratura_dos_julgados", capturar_dia
        ), patch.object(
            diff, "ajustes_semanais", capturar_semana
        ):
            # Primeira passagem: carga integral original por empresa.
            # diff_calculador.py:78-115.
            try:
                executar()
            except Exception as exc:
                registrar_erro(
                    pessoa_do_erro(exc), type(exc).__name__
                )

            # Retoma pessoas cuja resposta ficou incompleta.
            # Usa a seleção individual do próprio comando (80-81).
            for cid in ids:
                faltou_dia = cid not in diarios
                faltou_semana = cid not in semanais

                if not faltou_dia and not faltou_semana:
                    continue

                totais["pessoas_retentadas"] += 1

                try:
                    executar(str(cid))
                    if cid not in diarios or cid not in semanais:
                        registrar_erro(cid, "RespostaAusente")
                except Exception as exc:
                    registrar_erro(cid, type(exc).__name__)

                if faltou_dia and cid in diarios:
                    totais["pessoas_dia_individual"] += 1
                if faltou_semana and cid in semanais:
                    totais["pessoas_semana_individual"] += 1

    totais["pessoas"] = len(diarios.keys() | semanais.keys())
    totais["pessoas_completas"] = len(
        diarios.keys() & semanais.keys()
    )

    for cid in ids:
        # Campos em minutos: lavratura_dia.py:106-113.
        try:
            for dia, linha in diarios.get(cid, {}).items():
                totais["dias"] += 1
                suspeito = False

                for campo in CAMPOS_DIA:
                    valor = linha[campo]
                    if valor is None:
                        continue

                    segundos = valor * 60
                    if 0 < abs(segundos) < 1:
                        suspeito = True
                        campos_dia[campo] += 1
                        emitir("DIA", cid, dia, campo, segundos)

                if suspeito:
                    totais["dias_subsegundo"] += 1

        except Exception as exc:
            registrar_erro(cid, type(exc).__name__)

        # Semana e Trecho: ajustes_semanais.py:12-14,95-106.
        try:
            for semana in semanais.get(cid, ()):
                totais["semanas"] += 1
                suspeita = False
                campos = CAMPOS_SEMANA

                if semana.ja_pago is None:
                    campos += ("ja_pago_conhecido",)

                for campo in campos:
                    valor = getattr(semana, campo)
                    if valor is None:
                        continue

                    segundos = valor * 60
                    if 0 < segundos < 1:
                        suspeita = True
                        campos_semana[campo] += 1
                        emitir(
                            "SEMANA", cid, semana.domingo,
                            campo, segundos,
                        )

                if suspeita:
                    totais["semanas_subsegundo"] += 1

                for trecho in semana.trechos:
                    totais["trechos"] += 1
                    duracao = (
                        trecho.fim - trecho.inicio
                    ).total_seconds()

                    if trecho.minutos > 0 and 0 <= duracao < 1:
                        totais["trechos_suspeitos"] += 1

                        if duracao == 0:
                            campo = "minutos_duracao_zero"
                            totais["trechos_duracao_zero"] += 1
                        else:
                            campo = "minutos_duracao_subsegundo"
                            totais["trechos_duracao_subsegundo"] += 1

                        emitir(
                            "TRECHO", cid, trecho.dia,
                            campo, trecho.minutos * 60,
                        )

        except Exception as exc:
            registrar_erro(cid, type(exc).__name__)

    totais["erros"] = len(erros_pessoas)
    acumulado += totais["trechos"]

    resultado = dict(totais)
    resultado["campos_dia"] = dict(campos_dia)
    resultado["campos_semana"] = dict(campos_semana)
    resultado["erros_tipos"] = dict(erros_tipos)
    resultado["linhas_omitidas"] = dict(omitidas)
    resultado["trechos_acumulados"] = acumulado

    print(
        f"FAM1 {comp} TOTAL "
        f"{json.dumps(resultado, sort_keys=True)}",
        flush=True,
    )

    return acumulado


def sonda():
    acumulado = 0
    nivel_logging = logging.root.manager.disable
    logging.disable(logging.CRITICAL)

    try:
        with transaction.atomic():
            try:
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION READ ONLY")

                for mes, ano in ((11, 2026), (12, 2026), (1, 2027)):
                    acumulado = medir(mes, ano, acumulado)
            finally:
                transaction.set_rollback(True)
    finally:
        logging.disable(nivel_logging)

    print("FAM1 FIM", flush=True)


sonda()
```

- Os dois embrulhos devolvem o próprio objeto recebido do motor, conforme os pontos de chamada em `diff_calculador.py:102,113`.
- `TRECHO` mostra os segundos creditados e distingue duração física zero de duração inferior a um segundo. `ajustes_semanais.py:95`.
- `SEMANA` usa o domingo como data de referência. `ajustes_semanais.py:41-42`.
- Valores indeterminados (`None`) e semanas sem trechos limitam a observação. `ajustes_semanais.py:84-86`.
- A retentativa individual pode ter uma janela de carga diferente da integral. `dia_e_pares.py:83-90`.
- `col0` identifica erro de lote sem pessoa identificada.
- Ocorrências reais, cobertura efetiva e execução na sombra [nao verificado].

_3099 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
