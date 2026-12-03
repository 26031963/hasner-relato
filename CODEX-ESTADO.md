# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 09:17** · publicado em **03/12/2026 09:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 09:17 · sessao 060175cf84e7 · RESOLVER-PASSA-NA-FRENTE · censo · origem=Code

RESUMO: achado 3 | proximo: c1 construtor | onde: app/ponto/services/veredito_celula.py:216

## CENSO

leitores:

- Oferta do Resolver. `resolver_dia_oferecido` lê último recurso, data passada e status do dia. O cálculo de último recurso exclui dia com pergunta viva. A grade lê a oferta para exibir o botão avulso e o checkbox do lote. app/colaboradores/services/calendario.py:97 app/colaboradores/services/calendario.py:117 app/colaboradores/services/calendario.py:779 app/templates/colaboradores/partials/_calendario_grade.html:138
- Perguntas do dia. `fechar_o_fio_do_dia` lê as candidatas por colaborador e dia do turno, exclui conversas e confirma a vitalidade pelo C6 sob a trava. O app identifica pendência pela leitura composta, pelo juiz `pergunta_respondida` e pela disputa aberta. app/ponto/services/veredito_celula.py:176 app/ponto/services/veredito_celula.py:180 app/ponto/services/veredito_celula.py:193 app/chamados/services/pergunta_no_app.py:88
- `ato_motivo`. O modal do fio exibe esse campo nas linhas que recebe de `respostas_anteriores`. Essa seleção inclui respostas superadas, reaberturas e recusas. O `SILENCIO` gravado pelo Resolver fica fora dessa seleção. app/templates/chamados/partials/modal_fio.html:207 app/templates/chamados/partials/modal_fio.html:214 app/chamados/models.py:4197 app/chamados/models.py:4585
- Nota do chamado. O modal administrativo mostra `FollowupChamado.conteudo` e o histórico do chamado lê o mesmo conteúdo. A API de chamados também lê os followups, mas o filtro do colaborador só deixa passar nota de sistema que contenha `justificativa`. app/templates/chamados/partials/modal_fio.html:501 app/templates/chamados/partials/modal_fio.html:513 app/chamados/services/historico.py:80 app/api/views.py:1118 app/api/views.py:62
- `LogAuditoria` do Resolver. A tela de auditoria consulta as linhas e exibe `descricao`. O leitor `decisao_do_dia` busca a ação `veredito_celula` para obter autor e hora. app/core/views.py:709 app/templates/core/log_auditoria.html:73 app/ponto/services/veredito_celula.py:74 app/ponto/services/veredito_celula.py:115
- HISTÓRICO do app. `GET disputa/perguntas/` serializa `consulta_do_app()['historico']` com `DecisaoPergunta.composta`. Hoje a partição começa pelo universo vivo do C6, portanto o histórico atual não retém as perguntas encerradas pelo Resolver. app/api/urls.py:92 app/api/views.py:2553 app/api/views.py:2585 app/chamados/services/pergunta_no_app.py:65 app/chamados/services/pergunta_no_app.py:77
- Célula decidida pelo admin. `decisao_do_dia` lê `CelulaDia.veredito`, `veredito_via` e `veredito_em`, seleciona a via `admin` e já alimenta o calendário. `janela_atual(data, empresa)` dá o fim da competência que contém o dia. app/ponto/services/veredito_celula.py:76 app/ponto/services/veredito_celula.py:85 app/ponto/services/veredito_celula.py:107 app/colaboradores/services/calendario.py:445 app/ponto/janelas.py:60
- Trava e exportação. `competencia_trancada` lê a linha viva de `PeriodoFechado`. `competencia_entregue` lê o TXT vigente. A guarda de batida e flip consulta `ponto.janelas.competencia_fechada`, que lê `FechamentoMensal` aprovado ou exportado. O POST do Resolver segue direto ao serviço sem recusa geral de competência, e o C6 só consulta a tranca no fechamento das perguntas. app/ponto/services/fechamento.py:1600 app/folha/export.py:661 app/ponto/janelas.py:75 app/ponto/registro_batida.py:156 app/ponto/services/flip_batida.py:37 app/ponto/views.py:3546 app/ponto/services/veredito_celula.py:189 app/chamados/juizes.py:1515
- `VIAS_QUE_VENCEM_A_RESPOSTA` mora em `PerguntaDisputa`. Leem a tupla o C6 em `_pergunta_viva_calc` e a face SQL `q_vivas`. app/chamados/models.py:2981 app/chamados/juizes.py:1522 app/chamados/models.py:4004

escritores:

- Porta do Resolver. `POST celula/veredito/` recebe `data` no avulso ou `datas` no lote, exige `regularizar_batida` e despacha uma vez por dia distinto. Hoje o despacho segue sem ler ou passar motivo. app/ponto/urls.py:58 app/ponto/views.py:3524 app/ponto/views.py:3528 app/ponto/views.py:3548
- Fechamento de sempre do Resolver. `veredito_celula` chama `fechar_o_fio_do_dia`, que monta o `SILENCIO` com `ato_motivo` hoje fixado em `dia_decidido_pelo_admin: <data>`. `PerguntaDisputa.fechar_por_admin` carimba `admin_decidiu` por `carimbar_identidade`, que entrega projeção e ato ao mesmo `DecisaoPergunta.registrar`. app/ponto/services/veredito_celula.py:352 app/ponto/services/veredito_celula.py:200 app/chamados/models.py:3524 app/chamados/models.py:3752 app/chamados/models.py:5068
- Encerramento da C7. `encerrar_disputa_admin` lê o motivo e as perguntas escolhidas, chama `DisputaSupervisao.admin_encerra` e chega a `DisputaSupervisao.fechar`. A C7 monta seu `SILENCIO` e chama o mesmo `fechar_por_admin`. A view grava auditoria própria quando o ato fecha a disputa. app/chamados/views_disputa_admin.py:74 app/chamados/models.py:2350 app/chamados/models.py:2304 app/chamados/views_disputa_admin.py:88
- Chamado e nota. O fechamento do dia chama `transicionar_com_pauta` com `ChamadoColaborador.reconciliar`, que passa por `_gravar_estado`. Quando a transição ocorre, o fechamento chama `nota.anexar_ocorrencia` para gravar o `FollowupChamado`. O sinal da disputa fechada também passa por `reconciliar` para o chamado-pai e usa a mesma porta de nota. app/ponto/services/veredito_celula.py:207 app/chamados/models.py:682 app/chamados/models.py:213 app/chamados/services/nota.py:75 app/chamados/signals.py:44
- Célula e auditoria. O Resolver pede `lavrar_veredito(via='admin')` à porta da célula e registra o ato via `registrar_log`, que delega a `core.observ.evento`. A lavra também emite `veredito_celula` para a célula. app/ponto/services/veredito_celula.py:357 app/ponto/services/veredito_celula.py:361 app/ponto/portas/celula.py:1137 app/core/auditoria.py:19 app/core/observ.py:152

decisoes:

- Contrato V2 (1). Exigir motivo no avulso e no lote quando o dia tem pergunta aberta. Conferir a abertura antes das escritas do Resolver. app/ponto/views.py:3528 app/ponto/views.py:3548 app/ponto/services/veredito_celula.py:229 app/docs/RELATO.md:1059
- Contrato V2 (2). Com motivo, gravar `resolvido pelo supervisor antes da resposta` no `LogAuditoria`, na nota do chamado e no `ato_motivo` das perguntas encerradas pelo ato. app/ponto/services/veredito_celula.py:200 app/ponto/services/veredito_celula.py:210 app/ponto/services/veredito_celula.py:361 app/docs/BACKLOG.md:2107
- Contrato V2 (3). Mostrar `resolvido pelo supervisor` no HISTÓRICO do app até o fim da competência do dia, lendo a célula decidida pelo admin. app/api/views.py:2585 app/ponto/services/veredito_celula.py:85 app/ponto/janelas.py:60
- Contrato V2 (4). Recusar o dia trancado na porta, antes da primeira escrita, pela competência do dia. No lote, a reconciliação final hoje recebe o intervalo de todas as datas pedidas quando alguma tem sucesso. Esse caminho também precisa respeitar a recusa. app/ponto/services/veredito_celula.py:229 app/ponto/services/fechamento.py:1600 app/folha/export.py:661 app/ponto/views.py:3558 app/colaboradores/services/pos_vinculo.py:64
- Fechar pelo escritor de sempre deixado pela C7, sem fechamento novo. Manter `fechar_o_fio_do_dia` no Resolver e a cadeia comum `fechar_por_admin` → `carimbar_identidade` → `DecisaoPergunta.registrar`. Usar os escritores atuais de estado e de nota do chamado. app/ponto/services/veredito_celula.py:200 app/ponto/services/veredito_celula.py:208 app/chamados/models.py:2304 app/chamados/models.py:3541 app/chamados/models.py:3752
- Motivo só com pergunta aberta. Dia sem pergunta aberta segue pelo Resolver sem exigência de motivo e sem a frase reservada ao encerramento antes da resposta. app/ponto/views.py:3548 app/ponto/services/veredito_celula.py:180 app/docs/RELATO.md:1059
- Zero juiz novo. Reusar o C6, a leitura da célula e os juízes de competência existentes. app/chamados/juizes.py:919 app/ponto/services/veredito_celula.py:85 app/ponto/services/fechamento.py:1600 app/folha/export.py:661
- Zero migration. Usar os campos existentes de `DecisaoPergunta`, `FollowupChamado`, `LogAuditoria` e `CelulaDia`. app/chamados/models.py:4596 app/chamados/models.py:1834 app/core/models.py:285 app/escala/models.py:1783
- Sem tocar `VIAS_QUE_VENCEM_A_RESPOSTA` nem a oferta. A conferência da oferta no POST está registrada sem vez. app/chamados/models.py:2981 app/colaboradores/services/calendario.py:97 app/docs/BACKLOG.md:2108
- RED primeiro pela matriz C1-C7, cobrindo as portas e leitores do contrato V2. O requisito da matriz consta na cópia. O conteúdo de cada caso está [nao verificado]. app/docs/BACKLOG.md:2107 app/docs/RELATO.md:1059

Perguntas de lei: 0

## NOTAS

Há **um escritor de encerramento da pergunta e dois caminhos que o chamam**. O Resolver fecha o fio do dia por `fechar_o_fio_do_dia`. A C7 encerra as perguntas selecionadas por `DisputaSupervisao.fechar`, que também grava o estado da disputa quando ela pode fechar. Ambos chegam a `fechar_por_admin` e `DecisaoPergunta.registrar`. app/ponto/services/veredito_celula.py:160 app/ponto/services/veredito_celula.py:200 app/chamados/models.py:2304 app/chamados/models.py:2327 app/chamados/models.py:2340 app/chamados/models.py:3752

Censo por leitura estática da cópia entregue. Hash Git e execução dos fluxos [nao verificado].

## 03/12 09:17 · sessao 69cfb681f295 · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO — Quatro módulos caem no RED_base em memória. Os casos #1 e #2 falham pelas asserções esperadas. Cada `antes` ocorre uma vez em `ea98b6dc9` e cada troca compila isoladamente. A propriedade HTML × PDF reutiliza o mutante #2 e sua execução com banco fica [nao verificado]. O mutante da folha derrubou a sonda em memória e seu módulo dotted fica [nao verificado]. O censo S3 passou nas duas versões, sem mutante de código para a edição de comentários. O teste vizinho do calendário ainda exige o título antigo e sua execução fica [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:128`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:145`, `app/colaboradores/tests/test_calendario_le_dia_pago.py:276`, `app/escala/tests/test_contract_juiz_escala.py:162`, `app/ponto/tests/test_impar_em_aberto.py:94`, `app/ponto/tests/test_razao_sobra_leitores.py:127`, `app/ponto/tests/test_razao_sobra_leitores.py:177`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:88`, `app/ponto/tests/test_contract_juiz_turno.py:24`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:25`, `app/ponto/tests/test_impar_tela.py:61`, `app/colaboradores/tests/test_espuria_tela_retratar_orfa.py:39`, `app/relatorios/tests/test_cartao_pela_celula.py:63`, `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:331`, `app/relatorios/tests/test_palavra_do_dia.py:228`, `app/relatorios/tests/test_r3_em_aberto_alcanca_turno_aberto.py:247`. O RED_base remove o juiz novo. `app/ponto/juiz_dia_aberto.py:4`. Sítios das trocas e do diff em `app/core/juizes.py:221`, `app/core/juizes.py:1337`, `app/ponto/juiz_dia_aberto.py:14`, `app/ponto/services/espelho.py:677`, `app/ponto/services/espelho.py:797`, `app/ponto/services/espelho.py:830`, `app/colaboradores/services/calendario.py:600`, `app/ponto/services/dia_decidido.py:324`, `app/relatorios/cartao_pela_celula.py:353`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:85`, `app/relatorios/pdf_espelho.py:551`, `app/relatorios/pdf_espelho.py:630`, `app/templates/colaboradores/partials/_calendario_grade.html:132` e `app/templates/ponto/espelho.html:209`.

```json
{
  "fs": [
    "app/colaboradores/services/calendario.py",
    "app/core/juizes.py",
    "app/ponto/juiz_dia_aberto.py",
    "app/ponto/services/dia_decidido.py",
    "app/ponto/services/espelho.py",
    "app/relatorios/cartao_pela_celula.py",
    "app/relatorios/management/commands/pdf_x_espelho_divergentes.py",
    "app/relatorios/pdf_espelho.py",
    "app/templates/colaboradores/partials/_calendario_grade.html",
    "app/templates/ponto/espelho.html"
  ],
  "novos": [
    "app/ponto/juiz_dia_aberto.py"
  ],
  "modulos": [
    "colaboradores.tests.test_calendario_le_dia_pago",
    "colaboradores.tests.test_espuria_tela_retratar_orfa",
    "escala.tests.test_contract_juiz_escala",
    "ponto.tests.test_c7_razao_sobra_sem_banco",
    "ponto.tests.test_contract_juiz_turno",
    "ponto.tests.test_impar_em_aberto",
    "ponto.tests.test_impar_tela",
    "ponto.tests.test_razao_sobra_c11_sem_banco",
    "ponto.tests.test_razao_sobra_leitores",
    "ponto.tests.test_s3_leitor_nao_chama_motor",
    "relatorios.tests.test_cartao_pela_celula",
    "relatorios.tests.test_o197_futuro_nao_e_em_aberto",
    "relatorios.tests.test_palavra_do_dia",
    "relatorios.tests.test_r3_em_aberto_alcanca_turno_aberto"
  ],
  "red_base_deve_cair": [
    "colaboradores.tests.test_calendario_le_dia_pago",
    "escala.tests.test_contract_juiz_escala",
    "ponto.tests.test_impar_em_aberto",
    "ponto.tests.test_razao_sobra_c11_sem_banco"
  ],
  "mutantes": [
    {
      "nome": "MUT_REGISTRO_RAZAO",
      "arquivo": "app/core/juizes.py",
      "antes": "                    _E2: 'escala/alimentacao.py::vinculo_cobre_a_data',\n                    # ORDEM-ACERTO-0303-0850-RAZAO-1, item 4.\n                    'qual a razao desta ocorrencia que sobrou na grade?': 'escala/orfa_classe.py::razao_da_sobra'}",
      "depois": "                    _E2: 'escala/alimentacao.py::vinculo_cobre_a_data'}",
      "deve_cair": "escala.tests.test_contract_juiz_escala"
    },
    {
      "nome": "MUT_REGISTRO_DIA_ABERTO",
      "arquivo": "app/core/juizes.py",
      "antes": "        'este dia tem turno aberto descontada a sobra?': 'ponto/juiz_dia_aberto.py::dia_aberto_descontada_a_sobra',",
      "depois": "        'este dia tem turno aberto descontada a sobra?': 'ponto/juiz_dia_aberto.py::turno_aberto_de',",
      "deve_cair": "ponto.tests.test_contract_juiz_turno"
    },
    {
      "nome": "MUT_PK31_SEM_PROJECAO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        if any(not marco.get('missing') and marco['hora'] in horas_de_sobras_vinculadas\n               for marco in _real_grade):",
      "depois": "        if False:",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_ABERTO_BRUTO_NO_ESPELHO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        n_abertos = sum(p.entrada in entradas_abertas for p in turnos_dia)",
      "depois": "        n_abertos = sum(p.turno_aberto for p in turnos_dia)",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_HTML_PDF_ABERTO_BRUTO_NO_ESPELHO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        n_abertos = sum(p.entrada in entradas_abertas for p in turnos_dia)",
      "depois": "        n_abertos = sum(p.turno_aberto for p in turnos_dia)",
      "deve_cair": "ponto.tests.test_razao_sobra_leitores"
    },
    {
      "nome": "MUT_JUIZ_ACEITA_ENTRADA_VINCULADA",
      "arquivo": "app/ponto/juiz_dia_aberto.py",
      "antes": "    return [periodo for periodo in periodos\n            if periodo.turno_aberto and periodo.entrada not in entradas_vetadas]",
      "depois": "    return [periodo for periodo in periodos if periodo.turno_aberto]",
      "deve_cair": "ponto.tests.test_razao_sobra_c11_sem_banco"
    },
    {
      "nome": "MUT_CALENDARIO_SEM_JUIZ",
      "arquivo": "app/colaboradores/services/calendario.py",
      "antes": "            abertos = dia_aberto_descontada_a_sobra(\n                _aut.resultado.periodos + _aut.resultado.periodos_ft,\n                (vinculo for sobras in sobras_por_data.values() for vinculo in sobras),\n            )",
      "depois": "            abertos = [periodo for periodo in _aut.resultado.periodos + _aut.resultado.periodos_ft\n                       if periodo.turno_aberto]",
      "deve_cair": "colaboradores.tests.test_calendario_le_dia_pago"
    },
    {
      "nome": "MUT_PUBLICA_ABERTO_BRUTO",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "            'realizado_aberto': dia_aberto,",
      "depois": "            'realizado_aberto': _real_dia.aberto,",
      "deve_cair": "ponto.tests.test_impar_em_aberto"
    },
    {
      "nome": "MUT_PDF_IGNORA_PLACAR",
      "arquivo": "app/relatorios/pdf_espelho.py",
      "antes": "            if periodo.entrada not in entradas_abertas:\n                continue\n            yield 'turno aberto'",
      "depois": "            yield 'turno aberto'",
      "deve_cair": "ponto.tests.test_c7_razao_sobra_sem_banco"
    },
    {
      "nome": "MUT_FOLHA_SOBRESCREVE_ABERTOS",
      "arquivo": "app/relatorios/cartao_pela_celula.py",
      "antes": "        if _tot:\n            _tot = {chave: valor for chave, valor in _tot.items() if chave != 'turnos_abertos'}\n        aplicar_nos_totais(resumo, _tot)",
      "depois": "        aplicar_nos_totais(resumo, _tot)",
      "deve_cair": "[nao verificado]"
    }
  ]
}
```

## 03/12 09:15 · sessao d092438498a2 · ABONO-X-SAIDA-ANTECIPADA · verificador · origem=Code

RESUMO — `RED_base` derrubou os dois módulos em memória, com substitutos para Django e ORM (`app/escala/tests/test_abono_parcial_sem_par_fechado.py:173`, `app/escala/tests/test_abono_parcial_sem_par_fechado.py:181`, `app/core/tests/test_medida_turno_do_par.py:567`). O diff tem um arquivo de produção e zero novos. Os cinco trechos são únicos no SHA e cada troca compila e derruba o teste indicado (`app/escala/utils.py:1298`, `app/escala/utils.py:1299`, `app/escala/utils.py:2157`, `app/escala/utils.py:2167`, `app/ponto/services/credito_parcial.py:122`). Suíte oficial [nao verificado].

```json
{
  "fs": ["app/escala/utils.py"],
  "novos": [],
  "modulos": [
    "core.tests.test_medida_turno_do_par",
    "escala.tests.test_abono_parcial_sem_par_fechado"
  ],
  "red_base_deve_cair": [
    "core.tests.test_medida_turno_do_par",
    "escala.tests.test_abono_parcial_sem_par_fechado"
  ],
  "mutantes": [
    {
      "nome": "MUT_C4_ZERA_ABONO_TURNO_ABERTO",
      "arquivo": "app/escala/utils.py",
      "antes": "            _dia['minutos_abonados'] = round(min(saldo, coberto), 2)",
      "depois": "            _dia['minutos_abonados'] = 0 if trabalhado and _real.aberto else round(min(saldo, coberto), 2)",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_C5_REMOVE_DESLOCAMENTO_MADRUGADA",
      "arquivo": "app/ponto/services/credito_parcial.py",
      "antes": "            deslocamento = (data - dia).days * 1440",
      "depois": "            deslocamento = 0",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_C6_ESTENDE_ULTIMA_PONTA_ATE_MEIA_NOITE",
      "arquivo": "app/escala/utils.py",
      "antes": "                trechos = ([(ini, min(fim, entrada)) for ini, fim in trechos]\n                           + [(max(ini, saida), fim) for ini, fim in trechos])",
      "depois": "                trechos = ([(ini, min(fim, entrada)) for ini, fim in trechos]\n                           + [(max(ini, saida), (fim + datetime.timedelta(days=1)).replace(hour=0, minute=0, second=0, microsecond=0)\n                               if fim == trechos[-1][1] else fim) for ini, fim in trechos])",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_OVERLAY_RESTAURA_ZERO_INCONDICIONAL",
      "arquivo": "app/escala/utils.py",
      "antes": "                if turnos is None or d not in pontas_abonadas or dia.get('tipo_dia') != 'trabalho':",
      "depois": "                if True:",
      "deve_cair": "escala.tests.test_abono_parcial_sem_par_fechado"
    },
    {
      "nome": "MUT_CATRACA_DESLOCA_LINHAS_DA_GRADE",
      "arquivo": "app/escala/utils.py",
      "antes": "                # Na grade por turno, o abono da ponta paga sai depois do realizado.\n",
      "depois": "",
      "deve_cair": "core.tests.test_medida_turno_do_par"
    }
  ]
}
```

## 03/12 09:11 · sessao 9ebbd91132d8 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO | PISTA3-CHROMIUM-SAI c10 construída sobre a c9. Sucesso exige medição concluída, falhas CDP passam pelo tratamento comum e o feriado usa `pedeAcao` na ponte. [Lançador:165](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:165) · [CDP:12](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:12) · [Ponte:237](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:237)

A coluna **rc** mostra o resultado das asserções em simulação, na ordem **c9 → c10 → mutante**. Os sete testes novos falharam por asserção na c9 e nos mutantes. Os 28 testes anteriores exercitados com CDP simulado passaram. A suíte com Node e Chromium reais fica [nao verificado]. [Testes novos:158](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:158) · [Regressões:340](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:340) [nao verificado]

| item | sitio | RED | mutante | rc |
|---|---|---|---|---|
| 1 | [Publicação:182](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:182) | A c9 sai 0 com sinal terminal sem etapa final ou com motivo de erro. [Teste:158](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:158) | Remover a validação da etapa final e do motivo. | 1 → 0 → 1 | [nao verificado]
| 1 | [Prazo:318](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:318) | A c9 sai 0 quando o prazo vence com payload ausente ou parcial. [Teste:171](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:171) | No vencimento, emitir `fim` com o diagnóstico sem chamar `falha`. | 1 → 0 → 1 | [nao verificado]
| 1 | [Sessão CDP:104](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:104) | A página fecha com o Chromium vivo e a c9 chega ao prazo sem diagnosticar o fechamento da sessão. [Teste:184](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:184) | Remover o encaminhamento do fechamento da sessão para `falha`. | 1 → 0 → 1 | [nao verificado]
| 2 | [Leitura CDP:27](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:27) | JSON inválido na c9 estoura sem diagnóstico estruturado do fd 4. [Teste:220](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:220) | Voltar à leitura síncrona sem encaminhar a falha de decodificação. | 1 → 0 → 1 | [nao verificado]
| 2 | [Resposta CDP:58](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:58) | A c9 preserva o sinal e sai 0 com `Runtime.evaluate` contendo `exceptionDetails.text` vazio. [Teste:238](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:238) | Aceitar `exceptionDetails` quando texto e descrição estiverem vazios. | 1 → 0 → 1 | [nao verificado]
| 2 | [Pipes do simulador:290](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:290) | Erros nos fds 3 e 4 da c9 chegam sem canal e motivo estruturados. [Teste:263](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:263) | Retirar os dois listeners de erro do canal comum. | 1 → 0 → 1 | [nao verificado]
| 3 | [Transformação do feriado:237](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:237) | `feriado` e `batida` lançam `acao is not a function` antes do primeiro pedido à ponte. [Teste:293](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:293) | Restaurar o nome `acao` na ponte e nas chamadas geradas. | 1 → 0 → 1 | [nao verificado]

```text
Exige medição concluída para aprovar o smoke do Chromium

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: padrao=n/a (instrumento)
```

**FILA** — Code certifica a suíte, os RED e os mutantes com Node e Chromium. Depois, Opus verifica a c10. A execução real segue [nao verificado]. O smoke de clique exige saída 0 antes de conferir motivos esperados dos controles negativos. Essa expectativa precisa ser conferida na suíte com o novo contrato de saída 1 para medição incompleta. [Smoke de clique:611](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:611) · [Controles:796](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:796) [nao verificado]

## 03/12 09:09 · sessao a31b0efdaf3b · PERGUNTA-DUPLICATA-1110 · leitura · origem=Code

RESUMO: A D8 já determina que a pergunta COM episódio fica, mas o HEAD ainda protege as duas. A E4d pousou em `bd8973793`. A obra espera a FIO-DUP, tem sobreposição em `fio.py` com a E4C e deixa uma pergunta de lei sobre mérito administrativo. `app/docs/BACKLOG.md:831`, `app/docs/BACKLOG.md:1962`, `app/docs/BACKLOG.md:2555`, `app/chamados/services/fio.py:1515–1524`, `app/docs/RELATO.md:24`

# PERGUNTA-DUPLICATA-1110 — Dossiê antes do construtor

**Base** `3f8f5dfd1fc6e9f52a003543192bb40add720e07`. Leitura entregue aqui, sem criar `r.md`. A ordem põe a obra na ESPINHA depois de FIO-DUP e manda pular obra com arquivo em comum com outra em voo. `app/docs/BACKLOG.md:1962`, `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:3`, `.claude/skills/fila-e-dossie/SKILL.md:28–32`

## 1. Mapa do HEAD

| Ponto | Comportamento atual |
|---|---|
| `grupos_de_colisao` | BATIDA agrupa por `(batida_origem_id, motivo)`. Uma linha COM episódio no horizonte também vira candidata se houver uma SEM episódio pela chave gravada de colaborador, dia e motivo. O grupo devolvido passa pelo fecho do fato. A chave gravada encontra vizinhos e o juiz do dia do turno delimita quem entra. `app/chamados/services/fio.py:1769–1772`, `app/chamados/services/fio.py:1866–1895`, `app/chamados/services/fio.py:2342–2412` |
| `canonica_do_grupo` | Elege a primeira por PK entre as respondidas, ou a de menor PK se nenhuma respondeu. Resposta é instante e texto pela leitura composta. A SEM pode ser eleita mesmo com a COM presente. `app/chamados/services/fio.py:1448–1459`, `app/chamados/models.py:4753–4766`, `app/chamados/juizes.py:1652–1661` |
| `plano_de_retratacao` | Examina primeiro o veto de mérito e depois o de episódios distintos no fecho. Se qualquer lado for BATIDA sem episódio, põe a perdedora em `sem_episodio_intocada`. Logo, mesmo quando a COM ganha a eleição, a SEM do mesmo fato continua no fato. Esse ramo ainda cita como aberta a pergunta que o corte de 13/11 respondeu. `app/chamados/services/fio.py:1486–1525`, `logs/AVAIS-1313/sexta_noite_1311.txt:1` |
| `retratar_para_canonica` | Recusa conversa, trava colaborador → disputa → pergunta e escreve apenas a lista `retrata`, em uma transação. `retratar_duplicata` chama `carimbar_identidade` com `VIA_DUPLICATA`, registra o PK da canônica em `recusa_motivo` e conserva instante e autor de carimbo já existente. `app/chamados/services/fio.py:1716–1760`, `app/chamados/models.py:3583–3617` |
| `VIAS_FORA_DO_FATO` | É a lista `('duplicata', 'motivo_retratado')`. A porta de saída é `carimbar_identidade`. A via tira a linha do domínio e dos índices parciais, e o carimbo terminal a tira do C6 antes da resposta. A resposta permanece na própria linha e na sua trilha. `app/chamados/models.py:2714–2718`, `app/chamados/models.py:3050–3058`, `app/chamados/models.py:3583–3591`, `app/chamados/models.py:4037–4049`, `app/chamados/juizes.py:1517–1529` |

**D8 no HEAD:** falta aplicar a preferência pela COM na eleição e permitir a saída da SEM quando há prova positiva de mesmo fato. O fecho existente dá a base para a prova. O teste atual de haver no máximo um episódio no fecho, isoladamente, é insuficiente, pois também admite zero episódios. `app/docs/BACKLOG.md:2555`, `app/chamados/services/fio.py:1457–1459`, `app/chamados/services/fio.py:1511–1524`, `app/chamados/services/fio.py:2155–2199`

### Sonda

```bash
cd app && python3 -B manage.py shell -c '
from django.db import connection, transaction
from chamados.models import PerguntaDisputa
from chamados.services.fio import grupos_de_colisao

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")
    grupos = grupos_de_colisao()
    abertas = set(PerguntaDisputa.objects.filter(
        disputa__fechada_em__isnull=True
    ).values_list("pk", flat=True))
    tamanhos = [len(pks) for _, _, pks in grupos]
    tamanhos_abertos = [sum(pk in abertas for pk in pks) for _, _, pks in grupos]
    for recorte, ns in (("universo_real", tamanhos), ("disputas_abertas", tamanhos_abertos)):
        colisoes = [n for n in ns if n > 1]
        print(recorte, "grupos=", len(colisoes), "excedentes=", sum(n - 1 for n in colisoes))
'
```

## 2. Censo fechado

A unidade do censo de decisão é o sítio de chamada dos cinco símbolos do mapa anterior. No HEAD seguem **23 sítios, 19 leituras e 4 delegações de escrita**, incluindo o alias `_canonica`. O censo de estado abaixo cobre as portas e os consumidores de `duplicata`, `motivo_retratado` e sua trilha. `logs/MAPA-FILA-BO/mapa.r:946–956`, `app/chamados/models.py:3243–3259`, `app/chamados/tests/test_e1_v7_catracas.py:309–348`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:555–575`

| Sítio | Chamadas |
|---|---|
| `app/chamados/services/fio.py` | 6 leituras em `:1180`, `:1191`, `:1737`, `:2250`, `:2574`, `:2577`. 3 delegações em `:1127`, `:1738`, `:2599`. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py` | 7 leituras em `:306`, `:320`, `:427`, `:430`, `:519`, `:542`, `:546`. 1 delegação em `:365`. |
| `app/chamados/management/commands/dedup_perguntas_fato.py` | 3 leituras em `:59`, `:77`, `:82`. O apply passa pelo backfill em `:105–106`. |
| `app/chamados/services/declaracao_texto.py` e `app/chamados/models.py` | 2 leituras na declaração em `declaracao_texto.py:255` e `declaracao_texto.py:277`. 1 no nascimento em `models.py:3259`. |

**Escritores do estado e da trilha**

- `duplicata` tem um escritor funcional, `retratar_duplicata`. Chegam à porta a datação em `reapontar_resolvedora`, a migração de resolvedoras e o apply de acervo. O apply acrescenta evento com via anterior e PK canônico. A persistência comum grava via, instante, autor e motivo. O lote vazio salva a projeção sem criar `DecisaoPergunta` própria. `app/chamados/services/fio.py:1127`, `app/chamados/services/fio.py:1737–1759`, `app/chamados/services/fio.py:2599`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–377`, `app/chamados/models.py:3448–3452`, `app/chamados/models.py:3607–3617`, `app/chamados/models.py:4887–4901`
- `motivo_retratado` tem um escritor funcional, `DisputaSupervisao.remover_motivo`, chamado pela reativação de posto e pela calibração de âncora. Grava também `DecisaoPergunta.RETRATACAO`, com a resposta e a via anterior. As portas de carimbo, descarimbo e encerramento por fato no espelho protegem a saída terminal. `app/chamados/models.py:2338–2346`, `app/colaboradores/signals.py:77`, `app/escala/signals.py:174`, `app/chamados/models.py:3483–3487`, `app/chamados/models.py:3600–3606`, `app/chamados/models.py:3629–3638`, `app/chamados/models.py:3708–3727`
- A coluna `recusa_motivo` também recebe recusa humana, pendência de materialização, recusa de materialização e resposta de escape. `app/chamados/services/validacao.py:980–986`, `app/chamados/services/validacao.py:1016–1017`, `app/chamados/services/materializacao.py:1482–1483`, `app/chamados/services/materializacao.py:1816–1820`, `app/chamados/services/disputa_emissao.py:1561–1563`

**Leitores do estado e da trilha**

| Uso | Sítios |
|---|---|
| Domínio, índice, fecho e contadores | `app/chamados/models.py:3057`, `app/chamados/models.py:3088`, `app/chamados/models.py:4041`, `app/chamados/models.py:4047`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:27–43`, `app/chamados/services/fio.py:1323`, `app/chamados/services/fio.py:1390`, `app/chamados/services/fio.py:1747`, `app/chamados/services/fio.py:1830`, `app/chamados/services/fio.py:2271`, `app/chamados/services/fio.py:2307`, `app/chamados/services/fio.py:2329`, `app/chamados/services/fio.py:2375` |
| Reuso, emissão e correção | `app/chamados/services/declaracao_texto.py:252–277`, `app/chamados/services/declaracao_texto.py:302`, `app/chamados/services/declaracao_texto.py:502`, `app/chamados/services/declaracao_texto.py:615`, `app/chamados/services/declaracao_texto.py:662`, `app/chamados/services/disputa_emissao.py:337`, `app/chamados/services/disputa_emissao.py:409`, `app/chamados/services/disputa_emissao.py:428`, `app/chamados/services/disputa_emissao.py:446`, `app/chamados/services/disputa_emissao.py:1693`, `app/chamados/services/disputa_emissao.py:1714`, `app/chamados/services/fabrica_da_celula.py:145–149`, `app/chamados/services/pergunta_no_app.py:186` |
| Lastro, vitalidade, reabertura e efeito no pai | `app/chamados/juizes.py:737–749`, `app/chamados/juizes.py:1484–1551`, `app/chamados/models.py:1562`, `app/chamados/models.py:1686`, `app/chamados/models.py:1731`, `app/chamados/models.py:2044–2052`, `app/chamados/models.py:3858–3882`, `app/ponto/supra_juiz.py:561–589`, `app/chamados/services/relavra_via.py:241–247` |
| Validação, materialização, tarefa, foto e cartório | `app/chamados/services/validacao.py:436–437`, `app/chamados/services/validacao.py:980–986`, `app/chamados/services/acoes_disputa.py:100`, `app/chamados/services/materializacao.py:154`, `app/chamados/services/tarefa_do_dia.py:257–275`, `app/chamados/services/tarefa_do_dia.py:396–413`, `app/api/foto_recebida.py:39–45`, `app/ponto/services/cartorio.py:1690–1706`. No corte passado, `motivo_retratado` pode ceder pelo instante do ato. A duplicata é lida pela via atual. `app/chamados/services/tarefa_do_dia.py:261–275` |
| Exibição, auditoria e evento | `app/chamados/services/explicador.py:120–125`, `app/templates/chamados/partials/modal_fio.html:233`, `app/chamados/management/commands/auditar_invariantes_chamados.py:47–48`, `app/chamados/management/commands/auditar_invariantes_chamados.py:539–546`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1085`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1136`, `app/chamados/management/commands/bug_par_103.py:67–70`, `app/chamados/signals.py:250–269` |

## 3. Leis herdadas

| Lei | Consequência para a obra |
|---|---|
| L-001, L-002, L-003, L-007 | Curar na origem, compartilhar a autoridade entre leitores, medir chamando a função real e escrever pela porta com trilha. `app/docs/LEIS.md:59–65` |
| D8 — SEXTA-NOITE-1311 (3) | Com prova do mesmo fato pelo juiz de batida, dia e motivo, fica a COM e sai a SEM com trilha. Sem prova, ficam as duas. O corte responde à pergunta aberta no mapa de 10/11. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/docs/BACKLOG.md:2555`, `logs/MAPA-FILA-BO/mapa.r:964–966` |
| O168 | A guarda de conversa vale no evento e na varredura. Resposta ainda sem veredito impede fechamento automático pelo juiz comum, que lê origem e destino. `app/docs/BACKLOG.md:1582`, `app/chamados/models.py:726–753`, `app/ponto/supra_juiz.py:561–589` |
| O326 | `PerguntaDisputa` nasce sem carimbo próprio de criação. Data do fato, abertura da disputa e carimbos de resposta, validação ou materialização medem outros eventos. Idade exata da pergunta com esses dados [nao verificado]. `app/docs/BACKLOG.md:1822`, `app/chamados/models.py:2741–2750`, `app/chamados/models.py:2772–2784` |
| FIO-E0-V4 E1 | Núcleo pousado em `a8a692f55`. Herda a chave por família, o fecho inteiro para eleição, a saída terminal com histórico e o veto de mérito da porta única. Horizonte e competência limitam a escrita do acervo. `app/docs/BACKLOG.md:2431`, `logs/fio_e0_v4/aval_desenho_v5_e1.txt:1`, `logs/fio_e0_v4/aval_e1_v9_veto_unico.txt:1`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:145`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:276–327` |
| FIO-E0-V4 E4 e E4d | A sequência é E4a EXPAND → E4b BACKFILL → E4c LEITORES → E4d CONTRACT. **E4d pousou** no re-pouso `bd8973793`, que restaura a árvore do merge `a6b4feb71`, com deploy registrado. O commit é ancestral do HEAD pedido e a ordem de 03/12 trata a dependência como satisfeita. `app/docs/BACKLOG.md:2458`, `app/docs/RELATO.md:5535`, `app/docs/BACKLOG.md:831`, `app/docs/RELATO.md:16691`, `app/docs/RELATO.md:16698`, `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:3` |
| FATO-A06 | O fato próprio de duplicata/identidade está registrado em obra separada. Até ele existir, a projeção continua como fonte lida para essa via. A trilha disponível hoje é o carimbo com `recusa_motivo` e, no apply, o evento adicional de acervo. `app/docs/BACKLOG.md:2464`, `app/chamados/services/fio.py:1754–1759`, `app/chamados/models.py:4894–4901`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–370` |

## 4. Contrato de entrada

- **Fonte e unidade.** `PerguntaDisputa` persistida, sua disputa, o motivo catalogado, `batida_origem` e o dia do turno pelo juiz existente. Unidade de decisão: grupo do mesmo fato inteiro. Unidade de escrita: PK da SEM que sai. Unidade de medida: grupo com pelo menos duas linhas e número de excedentes, `n−1`. `app/chamados/models.py:2731–2766`, `app/chamados/services/fio.py:1769–1772`, `app/chamados/services/fio.py:1866–1895`, `app/chamados/services/fio.py:2323–2349`, `app/docs/BACKLOG.md:2555`
- **Universo e exclusões.** A D8 se aplica à dupla BATIDA COM/SEM com prova da mesma identidade pelo fecho. Conversa, linha já fora do fato, motivo diferente, dia de turno distinto, origem sem dia válido e ponte ambígua ficam fora da autorização de retratar. O agrupador lê o fato inteiro, exige membro da chave no horizonte e a escrita do acervo recorta perdedoras a partir de **21/09/2026**, mantendo fora o grupo com competência exportada. `app/chamados/services/fio.py:1826–1833`, `app/chamados/services/fio.py:2009–2023`, `app/chamados/services/fio.py:2173–2199`, `app/chamados/services/fio.py:2351–2399`, `app/chamados/models.py:2720–2728`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:276–313`
- **Escala.** **486 grupos / 848 excedentes** veio da leitura de 10/11 em disputa aberta. O script original agrupava por `(disputa_id, data_evento, motivo)`, incluindo todas as perguntas do recorte. A cifra pelo agrupador atual e o efeito sobre os contadores do app estão [nao verificado]. O app passa por C6 e classifica como pendente a viva sem resposta em disputa aberta. `logs/aval_medida_disputas_1110.txt:1`, `/tmp/par2.py:4–8`, `/tmp/par2.py:17`, `app/chamados/services/pergunta_no_app.py:45–91`

## 5. Matriz de transições — REDs especificados

| RED | Entrada | Resposta da regra |
|---|---|---|
| 1 | Uma BATIDA COM e uma SEM, com prova de mesmo fato, elegíveis para escrita | Fica a COM. A SEM recebe `duplicata`, sai do fato e deixa trilha com o PK da COM. Repetir o ato produz zero nova retratação. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/chamados/services/fio.py:1716–1759` |
| 2 | Duas BATIDA SEM episódio | Ficam as duas por D8. A chave de dia sozinha não fornece o episódio que prova a duplicata. `app/chamados/services/fio.py:1474–1483`, `app/chamados/services/fio.py:1514–1524`, `app/docs/BACKLOG.md:2555` |
| 3 | Duas BATIDA COM episódios distintos, ainda que do mesmo dia e motivo | Ficam as duas. Uma SEM de acervo como ponte também não autoriza retratar um episódio em favor do outro. `app/chamados/services/fio.py:1496–1502`, `app/chamados/services/fio.py:1514–1522`, `app/chamados/services/fio.py:1769–1772` |
| 4 | Mesmo dia, motivos diferentes | Fatos separados. A porta não grava retratação entre elas. `app/chamados/models.py:3053–3057`, `app/chamados/models.py:3086–3088`, `app/chamados/services/fio.py:2181–2195` |
| 5 | COM e SEM com chave gravada parecida, mas sem prova pelo juiz, por exemplo origem sem dia válido ou SEM que liga turnos distintos | Ficam as duas. A recusa de origem ou a ambiguidade impede a retratação. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/chamados/services/fio.py:1898–1941`, `app/chamados/services/fio.py:2146–2154` |
| 6 | Mesmo fato provado, SEM respondeu e COM está sem resposta | A COM fica. A SEM sai com a própria resposta preservada na trilha. O RED deve verificar também que, havendo resposta sem veredito protegida por O168, o carimbo de duplicata não é tomado como decisão humana para soltar o pai. Hoje `sem_veredito_entre` deixa de contar a pergunta quando há `materializada_em`. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/chamados/models.py:3583–3591`, `app/chamados/models.py:2044–2052`, `app/ponto/supra_juiz.py:579–589` |

## 6. Padrão nomeado

**Idempotência pela chave do fato.** É o termo do glossário e do mapa anterior. Nascimento, reuso e dedup leem a mesma identidade. O ato de saída repetido é idempotente. `app/docs/GLOSSARIO.md:30`, `logs/MAPA-FILA-BO/mapa.r:960`, `app/chamados/models.py:3243–3259`, `app/chamados/services/fio.py:1742–1748`, `app/chamados/services/fio.py:2323–2331`

## 7. Arquivos candidatos × obras em voo

Núcleo candidato em `app/chamados/services/fio.py` e `app/chamados/models.py`. Os dois commands de acervo são consumidores da eleição e do plano e precisam entrar na conferência da mudança. Comparei `git -C <wt> diff --stat`, `--cached` e o delta versionado `<hash>...HEAD` nas worktrees listadas pelo Git. `app/chamados/services/fio.py:1448–1525`, `app/chamados/models.py:3243–3259`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:306–327`, `app/chamados/management/commands/dedup_perguntas_fato.py:74–94`, `app/docs/RELATO.md:3–10`

| Obra / worktree | Diff e encontro |
|---|---|
| FIO-DUP · `wt-codex-fio-dup-084834` · `b41a8cc78` | Local `models.py` +19/−9 em `_gate_conversa_do_pai`. Delta versionado de 2 arquivos, incluindo `models.py`. Arquivo comum e precedência expressa. `app/chamados/models.py:726`, `logs/FIO-DUP/c3/q.md:2`, `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:3` |
| E4C-F5-82-FALTA · `wt-codex-e4c-f5-82-falta-042408` · `dfb96e003` | Local vazio, delta de 27 arquivos. `fio.py` tem 229 linhas de diff no eleitor/cartão, nos hunks anteriores ao dedup. É arquivo comum para a regra da fila. `app/docs/RELATO.md:24`, `app/docs/RELATO.md:65`, `app/chamados/services/fio.py:1448`, `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:3` |
| ABONO-X-SAIDA-ANTECIPADA · `wt-codex-abono-x-saida-antecipada-045441` · `0fd313130` | 3 arquivos locais, 22 no delta versionado. O delta inclui `chamados/juizes.py`. Sem encontro com os dois arquivos candidatos. `logs/ABONO-X-SAIDA-ANTECIPADA/volta19/q.md:2`, `app/docs/RELATO.md:57`, `app/docs/RELATO.md:73` |
| FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · `wt-codex-fim-de-semana-ja-os-6-do-retrato-080355` · `7a6449c79` | 8 arquivos locais, 20 no delta versionado. Toca `tarefa_do_dia.py`, `vigia_fio.py` e `fora_da_folha.py`. Sem encontro com `fio.py` ou `models.py`. `app/docs/RELATO.md:51`, `app/docs/RELATO.md:60`, `app/chamados/services/tarefa_do_dia.py:899` |
| RAZAO-DA-SOBRA · `wt-codex-razao-da-sobra-121013` · `02e4a6339` | 16 arquivos locais, 26 no delta versionado. Encontro em `models.py` no comentário de `HORIZONTE_DO_FATO`. `logs/RAZAO-DA-SOBRA/c15/q.md:2`, `app/chamados/models.py:2720–2728`, `app/docs/RELATO.md:17325` |
| RAMO2-B-EM-TURNO-QUE-CRUZA · `wt-codex-ramo2-b-em-turno-que-cruza-084712` · `f4ac27a9c` | Local vazio, delta de 32 arquivos. A cópia-base da ordem, `wt-ramo2b-c2y-022237` em `039c869f3`, tem delta de 29. Nenhuma das duas cruza `fio.py` ou `models.py`. `logs/AVAIS-0303/ordem_acerto_0303_0850.txt:4`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/c2y/q.md:2` |
| SITUACAO-LEITOR-CRU · `wt-codex-situacao-leitor-cru-050637` · `90e4e083a` | Local vazio, delta de 39 arquivos, incluindo API e desligamento. Sem encontro com os dois arquivos candidatos. `app/docs/RELATO.md:53`, `app/docs/RELATO.md:84` |
| DESLIGADOS-RETIDOS-UNIVERSO · `wt-codex-desligados-retidos-universo-044647` · `a1835862a` | Local vazio, delta de `folha/fora_da_folha.py` e dois testes. O encontro é com OS6 em `fora_da_folha.py`. `app/docs/RELATO.md:60`, `app/docs/RELATO.md:66`, `app/docs/BACKLOG.md:1962` |

## 8. Mão única ou dupla

**Mão dupla no escopo conferido.** `bin/mao_unica.py` retornou `0` para `fio.py`, `models.py` e os dois commands de acervo. Vale a classificação do diff efetivo. Incluir `ponto/`, `folha/` ou migrations muda o resultado para mão única. `bin/mao_unica.py:22–34`, `bin/mao_unica.py:199–237`, `bin/mao_unica.py:281–285`

## 9. Perguntas de lei

**Zero para a eleição D8 e os seis REDs. Uma para o universo integral**, pois a entrada pedida não exclui a SEM com decisão 

[truncado em 20000 de 21894 caracteres]

## 03/12 09:07 · sessao 9217a70c6d7d · RAMO2-B-EM-TURNO-QUE-CRUZA · verificador · origem=Code

RESUMO — Quatro trocas únicas compilam e fazem os testes indicados falhar em memória. A L-111 detecta o campo órfão, a entrada efetiva perde a pausa nos dois recortes, o gozo no marco cai de 20 para 0 min e o censo acusa a chamada movida de 550 para 551 (`app/ponto/motor_calculo_v2.py:241`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:746`, `app/ponto/calculador/periodo.py:296`, `app/ponto/calculador/periodo.py:299`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:43`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:51`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:77`, `app/ponto/motor_calculo_v2.py:550`, `app/core/tests/test_medida_turno_do_par.py:262`, `app/core/tests/test_medida_turno_do_par.py:570`). Aridade — sem mutante de codigo: o `TypeError` volta ao retirar `parciais_por_dia={}` da chamada no teste, que passa nos dois commits com o argumento (`app/ponto/tests/test_feriado_um_juiz.py:814`, `app/ponto/calculador/periodo.py:537`, `039c869f3:app/ponto/calculador/periodo.py:542`). Hash do Partido — sem mutante de codigo: os corpos têm os mesmos hashes nos dois commits e o selo de `MotorTurnoPartido` já falha em ambos, com `1f7ea603…` medido e `7970b507…` esperado (`039c869f3:app/ponto/motor_calculo_v2.py:3193`, `039c869f3:app/ponto/motor_calculo_v2.py:3902`, `app/ponto/motor_calculo_v2.py:3164`, `app/ponto/motor_calculo_v2.py:3873`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:79`). Em `RED_base`, quatro módulos param porque o escritor antigo exige `ganho_noturno` (`039c869f3:app/ponto/motor_calculo_v2.py:2014`, `app/ponto/tests/test_ramo2b_c2h_saida.py:205`, `app/ponto/tests/test_ramo2b_c2l_red_motor.py:92`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:31`, `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:52`). A lista inclui o controle de janela e os quatro executores de mutantes tocados (`app/ponto/tests/test_ramo2b_c2x_janela.py:50`, `app/ponto/tests/ramo2b_c2h_mutantes.py:57`, `app/ponto/tests/ramo2b_c2l_mutantes.py:52`, `app/ponto/tests/ramo2b_c2n_mutantes.py:43`, `app/ponto/tests/ramo2b_c2t_mutantes.py:21`). Execução integral com Django [nao verificado].

```json
{
  "modulos": [
    "core.tests.test_medida_turno_do_par",
    "ponto.tests.ramo2b_c2h_mutantes",
    "ponto.tests.ramo2b_c2l_mutantes",
    "ponto.tests.ramo2b_c2n_mutantes",
    "ponto.tests.ramo2b_c2t_mutantes",
    "ponto.tests.test_feriado_um_juiz",
    "ponto.tests.test_ramo2b_c2_base_da_he",
    "ponto.tests.test_ramo2b_c2h_saida",
    "ponto.tests.test_ramo2b_c2l_red_motor",
    "ponto.tests.test_ramo2b_c2t_escopo",
    "ponto.tests.test_ramo2b_c2u_escopo",
    "ponto.tests.test_ramo2b_c2x_janela",
    "ponto.tests.test_ramo2b_porta_7a_testemunha"
  ],
  "red_base_deve_cair": [
    "core.tests.test_medida_turno_do_par",
    "ponto.tests.test_ramo2b_c2_base_da_he",
    "ponto.tests.test_ramo2b_c2h_saida",
    "ponto.tests.test_ramo2b_c2l_red_motor",
    "ponto.tests.test_ramo2b_c2t_escopo",
    "ponto.tests.test_ramo2b_c2u_escopo",
    "ponto.tests.test_ramo2b_porta_7a_testemunha"
  ],
  "mutantes": [
    {
      "nome": "MUT_ARIDADE",
      "arquivo": null,
      "antes": null,
      "depois": null,
      "deve_cair": "ponto.tests.test_feriado_um_juiz"
    },
    {
      "nome": "MUT_L111",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "    # Historia da retirada do ganho noturno: docs/LAPIDES.md#lap-74 (L-111).\n    minutos_base_da_he: Optional[float] = None\n    saida_da_base_da_he: Optional[datetime.datetime] = None",
      "depois": "    minutos_base_da_he: Optional[float] = None\n    saida_da_base_da_he: Optional[datetime.datetime] = None\n    ganho_noturno_da_base_da_he: Optional[float] = None",
      "deve_cair": "ponto.tests.test_ramo2b_c2_base_da_he"
    },
    {
      "nome": "MUT_ENTRADA_EFETIVA",
      "arquivo": "app/ponto/calculador/periodo.py",
      "antes": "        if ini <= a < z <= saida:",
      "depois": "        if ini < a < z <= saida:",
      "deve_cair": "ponto.tests.test_ramo2b_c2t_escopo"
    },
    {
      "nome": "MUT_MARCO_DA_BASE",
      "arquivo": "app/ponto/calculador/periodo.py",
      "antes": "            if ini == a or z == saida:",
      "depois": "            if ini == a:",
      "deve_cair": "ponto.tests.test_ramo2b_c2t_escopo"
    },
    {
      "nome": "MUT_HASH_DO_PARTIDO",
      "arquivo": null,
      "antes": null,
      "depois": null,
      "deve_cair": "ponto.tests.test_ramo2b_c2u_escopo"
    },
    {
      "nome": "MUT_CENSO_AST",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "    return parear_turnos(batidas, marcos_intervalo=_mi, marcos_borda=_mb, marcos_por_dia=_mpd,\n                         intra_max_s=motor.AUT_INTRA_MAX_S,\n                         cont_max_s=motor.AUT_CONT_MAX_S,\n                         papel_por_minuto=_papel)",
      "depois": "    return (\n        parear_turnos(batidas, marcos_intervalo=_mi, marcos_borda=_mb, marcos_por_dia=_mpd,\n                      intra_max_s=motor.AUT_INTRA_MAX_S, cont_max_s=motor.AUT_CONT_MAX_S,\n                      papel_por_minuto=_papel))",
      "deve_cair": "core.tests.test_medida_turno_do_par"
    }
  ]
}
```

## 03/12 09:07 · sessao 5bc8dfe43895 · - · - · origem=Ronald (tmux)

- **L-001, L-002, L-003 e L-007** exigem cura na origem, leitores da mesma autoridade, medida pela função real e escritor canônico com trilha. `app/docs/LEIS.md:59`, `:60`, `:61`, `:65`.
- **D8** resolveu a pergunta aberta no mapa de 10/11. No par BATIDA com e sem episódio, com prova de identidade pelo mesmo juiz, a COM fica e a SEM sai pela via de identidade com trilha. Sem prova, ambas ficam. O comentário de lei aberta e o veto bilateral no código ainda refletem a regra anterior. `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `app/docs/BACKLOG.md:2555`, `logs/MAPA-FILA-BO/mapa.r:964`, `app/chamados/services/fio.py:1501`, `:1521`.
- **O168** exige a mesma guarda de resposta sem veredito no evento e na varredura ao fechar cobrança sem furo. O gate do pai lê a lista do mesmo juiz. **O326** registra que idade de nascimento da pergunta medida por carimbo do vizinho é PISO. **FATO-A06** reserva para outra obra o fato próprio da duplicata, cuja via continua na projeção atual. `app/docs/BACKLOG.md:1582`, `:1822`, `:2464`, `app/ponto/supra_juiz.py:561`, `app/chamados/models.py:726`, `:3616`, `:4896`.
- **E1** pousou em `a8a692f55` e fixa eleição única sobre o grupo inteiro, limites da identidade, veto de mérito e terminalidade da duplicata. O horizonte restringe escrita do lote, sem recortar a eleição. **E4** adota EXPAND → BACKFILL → LEITORES → CONTRACT. **E4d** consta no ar desde 29/11 06:03 em `bd8973793aafff6b2b7494781c3ddbdf09c876cc`, ancestral confirmado de `3f8f5dfd1fc6e9f52a003543192bb40add720e07`, com marco publicado em `b4d598f24`. `app/docs/BACKLOG.md:2431`, `:2458`, `:831`, `:1981`, `app/docs/RELATO.md:16691`, `:16698`, `app/chamados/services/fio.py:2351`, `logs/fio_e0_v4/aval_desenho_v5_e1.txt:1`, `logs/fio_e0_v4/aval_e1_v9_veto_unico.txt:1`.
- **Padrão**: idempotência pela chave do fato. `app/docs/GLOSSARIO.md:30`, `logs/MAPA-FILA-BO/mapa.r:960`.
- **Perguntas para os seis REDs: 0.** D8 já ordena a prioridade no caso de resposta comum na SEM. L-130 determina como reconhecer resposta, e o carimbo terminal deixa a resposta existente na trilha. A decisão ADMIN de mérito COM resposta é um caso adicional protegido por veto literal anterior e distinto. Se a construção precisar resolver a coexistência de D8 com esse veto, a pergunta específica é qual efeito o mérito conserva após a saída da SEM. D8 não responde porque ordena saída com trilha sem dar destino ao efeito de mérito. E1-V9 não responde porque protege a permanência do mérito antes de D8, sem especificar efeito fora do fato. `CLAUDE.md:182`, `app/docs/LEIS.md:151`, `logs/AVAIS-1313/sexta_noite_1311.txt:1`, `logs/fio_e0_v4/aval_e1_v9_veto_unico.txt:1`, `app/chamados/models.py:3583`, `app/chamados/services/fio.py:1462`.
- **Escala histórica recuperada.** O aval remete a `/tmp/par2.py`, cuja consulta considera todas as perguntas de disputas abertas, agrupadas por `(disputa_id, data_evento, motivo)`, com contagem dos grupos acima de um e soma de `n−1`. A chave diverge do agrupador vivo e os 486/848 não são números confirmados da função real. `logs/aval_medida_disputas_1110.txt:1`, `/tmp/par2.py:4`, `:8`, `:17`, `app/chamados/services/fio.py:2342`.

## 03/12 09:06 · sessao ab829b01b013 · - · - · origem=Ronald (tmux)

Censo fechado das portas que escrevem `duplicata` e `motivo_retratado`, e dos leitores que interpretam essas vias no código disponível. A catraca AST identifica os escritores por via. `app/chamados/tests/test_o261e_f2_porta_carimbo.py:555–575`, `app/chamados/tests/test_e1_v7_catracas.py:309–348`.

- **Duplicata.** `retratar_duplicata` é o único escritor. Grava `VIA_DUPLICATA` com `recusa_motivo` apontando à canônica, mantém carimbo anterior quando presente e usa `carimbar_identidade`. `retratar_para_canonica` é a única chamadora. Entradas pela datação em `reapontar_resolvedora`, pela migração de resolvedoras e pelo apply de acervo, compartilhado com `dedup_perguntas_fato`. O acervo grava log por pergunta com a via anterior e o ID da canônica. `app/chamados/services/fio.py:1127,1728–1760,2528–2535,2574–2599`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–377`, `app/chamados/management/commands/dedup_perguntas_fato.py:100–106`.
- **Motivo retratado.** `DisputaSupervisao.remover_motivo` grava `VIA_MOTIVO_RETRATADO` e a decisão `RETRATACAO`, com a resposta e a via anterior. Os dois gatilhos são reativação de posto e calibração de âncora. `app/chamados/models.py:2305–2346`, `app/colaboradores/signals.py:77`, `app/escala/signals.py:174`.
- **Persistência e proteção dos terminais.** `carimbar_identidade` escreve o trio via/instante/autor e opcionalmente `recusa_motivo`. O lote vazio da duplicata salva a projeção sem criar uma decisão própria. `carimbar`, `descarimbar`, `descarimbar_em_lote` e `encerrar_por_fato_no_espelho` protegem as vias terminais. `app/chamados/models.py:3448–3452,3483–3487,3583–3638,3708–3727,4887–4901`.
- **Demais escritores da coluna da trilha.** Recusa humana, pendência e recusa da materialização, resposta de escape. A recusa humana tem guarda explícita de fora do fato. `app/chamados/services/validacao.py:980–986,1016–1017`, `app/chamados/services/materializacao.py:1482–1483,1816–1820`, `app/chamados/services/disputa_emissao.py:1561–1563`.
- **Identidade, índice e medição.** `do_fato`, `q_dos_fatos`, os índices parciais e a migração 0053 excluem as vias. O FIO lê a via na guarda idempotente, no universo, na vizinhança e nos contadores. Declaração, pergunta no app e fábrica leem o domínio pelas APIs de identidade. `app/chamados/models.py:3057,3088,4041,4047`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:27–43,55–66`, `app/chamados/services/fio.py:1323,1390,1747,1830,2271,2307,2329,2375`, `app/chamados/services/declaracao_texto.py:252–255,272–277,302,502,615,662`, `app/chamados/services/pergunta_no_app.py:186`, `app/chamados/services/fabrica_da_celula.py:145,149`.
- **Vitalidade e efeitos.** Leitores incluem juiz de lastro, C6 e sua face SQL, reabertura e ressuscitação, emissão/correção, validação, materialização, tarefa, foto e cartório. Na tarefa, uma retratação de motivo posterior ao corte pode ceder. A duplicata é lida na via atual. Um carimbo pode acordar o outbox da célula. `app/chamados/juizes.py:737,749,1494–1523,1549–1551`, `app/chamados/models.py:1562,1686,1731,3646–3648,3858–3882`, `app/chamados/services/disputa_emissao.py:337,409,428,446,1693,1714`, `app/chamados/services/validacao.py:436,980`, `app/chamados/services/materializacao.py:154`, `app/chamados/services/tarefa_do_dia.py:257–275,396–413`, `app/api/foto_recebida.py:39–45`, `app/ponto/services/cartorio.py:1690–1706`, `app/chamados/signals.py:250–269`.
- **Trilha e auditoria.** Explicador, modal, auditoria, backfill e ferramenta de inspeção BUG-PAR leem via ou motivo. `app/chamados/services/explicador.py:120–125`, `app/templates/chamados/partials/modal_fio.html:233`, `app/chamados/management/commands/auditar_invariantes_chamados.py:47–48,204–208,435,539–546,1085,1136`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:364–370,432–438`, `app/chamados/management/commands/bug_par_103.py:67–70`.

Para a sonda, chamar `grupos_de_colisao()` diretamente. O DRY do backfill chama `aplicar()` dentro de uma transação revertida. O DRY de `dedup_perguntas_fato` usa `--ate 2026-08-24` e conta apenas o plano retratável. O recorte histórico da cifra é disputa aberta e a correspondência com o estoque atual está [não verificado]. `app/chamados/management/commands/backfill_decisoes_pergunta.py:614–620`, `app/chamados/management/commands/dedup_perguntas_fato.py:43–59,78–94`, `app/docs/BACKLOG.md:2555`, `app/docs/RELATO.md:5259–5260`.

`bin/mao_unica.py` devolveu `mão dupla`, rc 0, para `fio.py`, `models.py` e os dois comandos de acervo. Classificação condicionada aos caminhos do diff real. `bin/mao_unica.py:23–24,199–220`.

## 03/12 09:06 · sessao bbaf06c7e2f2 · - · - · origem=Ronald (tmux)

`git worktree list` confirmou o HEAD `3f8f5dfd1fc6e9f52a003543192bb40add720e07` no Git associado ao recorte. Os resultados abaixo combinam `git diff --stat`, `git diff --stat --cached` e `git diff --stat <hash>...HEAD` nas worktrees. O índice estava vazio nas oito. A ordem das obras consta em `app/docs/BACKLOG.md:1962`.

| Obra | Worktree e evidência |
|---|---|
| FIO-DUP | `wt-codex-fio-dup-084834` em `b41a8cc78`. O diff local muda `_gate_conversa_do_pai`, 19 inserções e 9 exclusões em `models.py`. O delta versionado toca o mesmo arquivo e um teste em `ponto/`. Precede PERGUNTA-DUPLICATA-1110. `app/chamados/models.py:726`, `logs/FIO-DUP/c3/q.md:2`, `app/docs/RELATO.md:51`. |
| E4C-F5-82-FALTA | `wt-codex-e4c-f5-82-falta-042408` em `dfb96e003`. Diff local vazio. Delta versionado de 27 arquivos, 229 linhas de diff em `fio.py`, nos hunks do HEAD entre `:136` e `:498`. Compartilha arquivo, com hunks do eleitor e do cartão, antes do bloco de dedup. `app/docs/RELATO.md:24`, `app/docs/RELATO.md:65`, `app/chamados/services/fio.py:1448`. |
| ABONO-X-SAIDA-ANTECIPADA | `wt-codex-abono-x-saida-antecipada-045441` em `0fd313130`. Três arquivos locais, `escala/utils.py` e testes. Delta versionado de 22 arquivos inclui `chamados/juizes.py`, sem `models.py` e `fio.py`. `logs/ABONO-X-SAIDA-ANTECIPADA/volta19/q.md:2`, `logs/ABONO-X-SAIDA-ANTECIPADA/volta19/r.md:1`, `app/docs/RELATO.md:57`. |
| FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | `wt-codex-fim-de-semana-ja-os-6-do-retrato-080355` em `7a6449c79`. Oito arquivos locais, 20 versionados. Inclui `tarefa_do_dia.py`, `vigia_fio.py` e `fora_da_folha.py`. Sem hunks em `fio.py` e `models.py`. `app/docs/RELATO.md:51`, `app/docs/RELATO.md:60`, `app/chamados/services/tarefa_do_dia.py:899`. |
| RAZAO-DA-SOBRA | `wt-codex-razao-da-sobra-121013` em `02e4a6339`. 16 arquivos locais, 26 versionados. Há sobreposição versionada em `models.py` no comentário do `HORIZONTE_DO_FATO`, sem hunks em `fio.py`. `logs/RAZAO-DA-SOBRA/c15/q.md:2`, `app/chamados/models.py:2720`, `app/docs/RELATO.md:17325`. |
| RAMO2-B-EM-TURNO-QUE-CRUZA | `wt-codex-ramo2-b-em-turno-que-cruza-084712` em `f4ac27a9c`. Diff local vazio, 32 arquivos versionados, inclui motor. Sem `chamados/models.py` e `fio.py`. `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/c2y/q.md:2`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/c2y/r.md:1`. |
| SITUACAO-LEITOR-CRU | `wt-codex-situacao-leitor-cru-050637` em `90e4e083a`. Diff local vazio, 39 arquivos versionados, inclui API, desligamento e adesão. Sem `chamados/models.py` e `fio.py`. `app/docs/RELATO.md:53`, `app/docs/RELATO.md:84`. |
| DESLIGADOS-RETIDOS-UNIVERSO | `wt-codex-desligados-retidos-universo-044647` em `a1835862a`. Diff local vazio, delta versionado de `folha/fora_da_folha.py` e dois testes. Compartilha `fora_da_folha.py` com a OS6. `app/docs/BACKLOG.md:1962`, `app/docs/RELATO.md:66`. |

**Mão dupla** para o conjunto candidato `app/chamados/services/fio.py` e `app/chamados/models.py`, confirmado pela CLI com `python3 -B bin/mao_unica.py` e rc 0. O juiz reclassifica pelo diff efetivo e trata diff ou registro ilegível como mão única. `bin/mao_unica.py:22`, `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `bin/mao_unica.py:281`.

A sonda histórica original usa `(disputa_id, data_evento, motivo)` em todas as perguntas de disputas abertas, conta grupos com `n > 1` e excedentes com `sum(n-1)`. Os 486/848 não são uma previsão do contador de identidade atual. `/tmp/par2.py:4`, `/tmp/par2.py:8`, `/tmp/par2.py:17`, `logs/aval_medida_disputas_1110.txt:1`, `app/chamados/services/fio.py:2342`.

## 03/12 09:03 · sessao e1e1b0d01eb8 · RAZAO-DA-SOBRA · construtor · origem=Code

**RESUMO — c15 implementada na cópia.** Os dois cenários falharam na c14, passaram na c15 e voltaram a falhar com os mutantes em memória. A propriedade HTML × PDF com banco ficou [nao verificado]. (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:128`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:145`, `app/ponto/tests/test_razao_sobra_leitores.py:127`)

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Dois juízes | `app/core/juizes.py:221`, `app/core/juizes.py:1339` | `razao_da_sobra` aponta para a função da c14, chamada em `app/escala/utils.py:1036`. O novo juiz devolve os períodos abertos elegíveis em `app/ponto/juiz_dia_aberto.py:4`. | — | Registro e mapa `0` (`app/docs/MAPA-JUIZES.md:36`, `app/docs/MAPA-JUIZES.md:70`) |
| #1 — PK 31 corrigido | `app/ponto/services/espelho.py:793`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:128` | A c14 conserva a sobra às `21:15` e ainda publica `21:16` como marca regular. | Suprimir a projeção das marcações já vinculadas. `21:16` reaparece como marca regular. | c14 `1`, c15 `0`, mutante `1` |
| #2 — entrada aberta vinculada | `app/ponto/services/espelho.py:596`, `app/ponto/services/espelho.py:677`, `app/relatorios/pdf_espelho.py:551`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:145` | A c14 entrega `[D]` pelo espelho e `[]` pelo PDF. | Voltar a contar `p.turno_aberto` bruto em `montar_dias`. O espelho volta a entregar `[D]`. | c14 `1`, c15 `0`, mutante `1` |
| Propriedade HTML × PDF com banco | `app/ponto/tests/test_razao_sobra_leitores.py:127` | Compara hora e razão da sobra no HTML e no PDF, presença do selo de aberto e listas entregues à folha. | O mutante #2 é o alvo da comparação. Execução com banco [nao verificado]. | Inicialização Django `1` em `app/manage.py:11`. RED, verde e mutante da propriedade [nao verificado]. |
| Vizinhos | `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:34`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:24`, `app/colaboradores/tests/test_calendario_le_dia_pago.py:239`, `app/relatorios/cartao_pela_celula.py:302` | 23 testes selecionados passaram em memória. Passaram também o contrato do calendário por AST e o exercício de `folha_manda` com bordas em memória. | — | Seleção em memória `0`. A rodada ampla parou por falta de módulos Django, `1` (`app/manage.py:11`). |

**Quem mais lê, pelo censo15**

- **Espelho, calendário, drawer e relatório de furos.** O espelho publica o vínculo da sobra para a faixa e a lista. O calendário usa o mesmo vínculo por PK, com a compatibilidade para atas legadas, e consulta o juiz de abertos com os períodos já apurados. Drawer e relatório de furos reutilizam o calendário. O status D4 continua sendo o veredito usado para cor e placar. (`app/escala/services/leitor_celula.py:222`, `app/ponto/services/espelho.py:591`, `app/templates/ponto/espelho.html:155`, `app/colaboradores/services/calendario.py:366`, `app/colaboradores/services/calendario.py:600`, `app/colaboradores/services/drawer.py:123`, `app/relatorios/furos.py:164`, `app/colaboradores/services/calendario.py:829`)
- **PDF mensal, avulso, informacional e lote.** O coletor aplica o juiz aos períodos das linhas do espelho. O desenho usa as sobras publicadas e o conjunto de entradas elegíveis. `folha_manda` preserva o escalar publicado e repassa as datas ao derivador, que também considera furo, saída órfã, decisões e turno em curso. (`app/relatorios/pdf_espelho.py:533`, `app/relatorios/pdf_espelho.py:551`, `app/relatorios/pdf_espelho.py:834`, `app/relatorios/pdf_espelho.py:921`, `app/relatorios/services.py:237`, `app/relatorios/cartao_pela_celula.py:353`, `app/ponto/services/dia_decidido.py:351`)
- **API, ficha, pauta e comparadores.** A API v2 e a ficha herdam o resumo do espelho. O booleano diário da API descreve a geometria do pareador. A pauta do DP herda `datas_em_aberto` do cartão. A porta do TXT, o selo e `cartao_x_txt_divergentes` consomem os resumos, `diff_pdf_x_espelho` compara as listas e `pdf_x_espelho_divergentes` passou a ler `realizado_aberto`. (`app/api/views.py:1433`, `app/api/views.py:1512`, `app/colaboradores/services/ficha.py:206`, `app/ponto/services/dias_em_aberto.py:104`, `app/folha/porta_export.py:503`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:108`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:63`, `app/relatorios/management/commands/diff_pdf_x_espelho.py:36`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:85`)
- **TXT, prévia, fechamento e retrato.** A aprovação usa o escalar mensal. A retenção usa veredito e protestos. A causa e o retrato usam a presença de sobras na ata. Fechamento, painel lateral, Horas do Mês, Inconsistências, quadro do supervisor, Inteligência e diagnósticos do fechamento consomem o artefato mensal. (`app/folha/export.py:941`, `app/folha/export.py:1300`, `app/folha/causas.py:43`, `app/folha/retrato_folha.py:1186`, `app/ponto/services/fechamento.py:1126`, `app/ponto/views.py:1238`, `app/relatorios/views.py:72`, `app/core/views.py:422`, `app/inteligencia/views.py:117`)
- **Furos diários, Pendências, Esmeril, Cadastro × Realidade e `supra_juiz`.** Os primeiros recontam ocorrências lavradas ou leem seu agregado. O `supra_juiz` narra a razão que veio da ata. Cluster, tripwire, vigia e par-relâmpago consultam rajadas, pontas, pares fechados ou o efeito de retirar um par da grade viva. (`app/escala/services/furos_diarios.py:22`, `app/relatorios/pendencias.py:135`, `app/ponto/services/esmeril_espelho.py:130`, `app/escala/services/cadastro_realidade.py:1063`, `app/ponto/supra_juiz.py:538`, `app/ponto/services/cluster_espurio.py:25`, `app/ponto/management/commands/tripwire_celulas.py:264`, `app/ponto/services/vigia_pareador_celula.py:97`, `app/ponto/management/commands/detectar_par_relampago.py:82`)
- **Turnos Abertos, justificativas, extrato, diagnóstico e propostas.** Leem pendência operacional por idade, paridade ou geometria. Dashboards, TV, `me`, situacional e mensageria consultam presença no instante. Alertas, reconciliação e comandos retroativos consultam o núcleo, a geometria e os prazos de emissão. (`app/ponto/views.py:396`, `app/ponto/views.py:1611`, `app/api/views.py:2056`, `app/relatorios/views.py:574`, `app/ponto/services/diagnostico_escala.py:161`, `app/escala/detector_proposta.py:69`, `app/ponto/turnos.py:2320`, `app/core/services/painel_op.py:179`, `app/colaboradores/services/situacional.py:169`, `app/ponto/management/commands/processar_alertas_turno.py:88`, `app/chamados/reconciliador.py:97`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:92`)

Nos dias em que uma hora de sobra vinculada coincide com a grade, o HTML usa as batidas regulares identificadas pelo vínculo e preserva os marcos faltantes. Nessa linha, as marcas regulares usam tipo e hora da batida, sem a decoração do marco. (`app/ponto/services/espelho.py:793`)

**Corte na cópia.** Os dois IDs informados no brief estão ausentes de `CORTES.json`, assim como as frases de nascimento em `CORTES.md`. O registro referencia o aval do brief. A trava exige as frases em `CORTES.md`. Certificação pelo Code e pelo opus [nao verificado]. (`app/docs/CORTES.json:1`, `app/docs/CORTES.md:1`, `app/core/juizes.py:220`, `app/core/juizes.py:1338`, `bin/tests/test_juiz_novo_tem_corte.sh:27`)

```text
OBRA: RAZAO-DA-SOBRA

LEI-AKITA (origem=ORDEM-ACERTO-0303-0850 item 4 e laudo c14 #1/#2,
testemunha=espelho HTML e cartão PDF em app/ponto/tests/test_razao_sobra_leitores.py:127,
RED=app/ponto/tests/test_razao_sobra_c11_sem_banco.py:128 e :145, c14 rc 1, c15 rc 0, mutantes rc 1, propriedade com banco [nao verificado],
quem-mais-le=calendário e drawer via app/colaboradores/services/calendario.py:600, folha via app/relatorios/cartao_pela_celula.py:428, pauta e comparadores via resumo do cartão,
juizes novos=razao_da_sobra e dia_aberto_descontada_a_sobra (corte ORDEM-ACERTO-0303-0850 item 4),
padrao=juiz unico)
```

## 03/12 09:01 · sessao f87dcc99b315 · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

RESUMO — Corrigi a chamada de `reler`, retirei o ganho noturno órfão da base da HE e preservei a pausa descontada nas bordas. O censo registrou 9 pareadores e 80 derivações de dia. `app/ponto/tests/test_feriado_um_juiz.py:814`, `app/ponto/motor_calculo_v2.py:2000`, `app/ponto/calculador/periodo.py:287`, `app/core/tests/test_medida_turno_do_par.py:113`

| Item | Sítio | RED | Mutante | rc RED / cura / mutante |
|---|---|---|---|---|
| 1. Aridade | `app/ponto/tests/test_feriado_um_juiz.py:814` | `TypeError` por falta de `parciais_por_dia` | Retirar `parciais_por_dia={}` da chamada | `2 / 0 / 2` |
| 2. L-111 | `app/ponto/motor_calculo_v2.py:2000`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:740`, `app/docs/LAPIDES.md:802` | O campo órfão ainda existe na base | Restaurar o campo, restaurar o leitor ou desativar a guarda que exige os dois campos juntos. Cada variante falhou separadamente | `1 / 0 / 1, 1, 1` |
| 3. Entrada efetiva | `app/ponto/tests/test_ramo2b_c2t_escopo.py:37`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:46` | No dia sem cauda, ambos os recortes contam 120 min de trabalho onde devem contar 100 | Repor `<` no recorte comum. Na releitura, aceitar qualquer desconto positivo também falhou ao incluir indevidamente a pausa de entrada na segunda passada | `1 / 0 / 1` em cada recorte. Segunda passada `0 / 1` com o mutante |
| 3. Marco da base | `app/ponto/calculador/nucleo.py:148`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:63` | Um segmento de duração zero sustenta a medida do gozo | Suprimir a pausa explícita no fim do recorte. O gozo cai de 20 para 0 min | `1 / 0 / 1` |
| 4. Hash do Partido | `app/ponto/motor_calculo_v2.py:3164`, `app/ponto/motor_calculo_v2.py:3873`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:72` | O selo do Partido já diverge em `039c869f3`. Ambos os corpos conservam o SHA-256 da base, portanto mantive os hashes registrados | A condição do item 4 ficou inativa | Base `1`, atual `1` |
| 5. Censo AST | `app/core/tests/test_medida_turno_do_par.py:255`, `app/core/tests/test_medida_turno_do_par.py:570` | As linhas da base divergem após a cura | Repor `564` no registro de `porta_parear_turnos`, medido em `550` | `1 / 0 / 1` |

**Execução local.** Rodei 37 provas focadas e os 35 testes do censo AST com suporte de teste em memória, ambos com `rc 0`. A tentativa padrão dos módulos solicitados retornou `rc 1` por falta de `django.test` ou `django.core`. A execução integral com Django, a certificação pelo Code e pelo opus e o efeito na competência 11 ficam [nao verificado]. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:26`, `app/ponto/tests/test_feriado_um_juiz.py:14`, `app/core/tests/test_medida_turno_do_par.py:108`

```text
RAMO2-B c2y: preservar a pausa descontada nas bordas da base da HE

OBRA: RAMO2-B-EM-TURNO-QUE-CRUZA
LEI-AKITA (origem=ORDEM-ACERTO-0303-0850 item 3 e L-111 app/docs/LEIS.md:137, testemunha=app/ponto/tests/test_feriado_um_juiz.py:802 e app/ponto/tests/test_ramo2b_c2_base_da_he.py:740 e app/ponto/tests/test_ramo2b_c2t_escopo.py:36 e app/core/tests/test_medida_turno_do_par.py:570, RED=TypeError de aridade e ganho órfão e pausa de borda e linhas AST antigas, quem-mais-le=app/ponto/calculador/alimentacao.py:175 e app/ponto/calculador/periodo.py:769 e app/folha/porta_export.py:353, juizes novos=0, padrao=Single Writer Principle)
```

## 03/12 09:00 · sessao 20fda4154d2f · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

RESUMO: C4 passa a abonar 180 min e a grade publica um único valor para a parcial paga | proximo: commit pelo Code, suíte oficial e revisão Opus | onde: app/escala/utils.py:2150

O abono usa a mesma saída de par fechado que o realizado usa, inclusive no turno aberto. A grade calcula o valor depois do realizado e a ata recebe o mesmo número. [Bordas](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/utils.py:2028) · [Abono](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/utils.py:2167) · [Teste da ata](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/tests/test_abono_parcial_sem_par_fechado.py:179) [nao verificado]

| Caso | Sítio | rc sem cura | rc com cura |
|---|---|---|---|
| C4 | `escala/utils.py:2030` e `:2150` | 1 — devolvia 0 | 0 — 180 min |
| C5 | `escala/utils.py:1299` e `ponto/services/credito_parcial.py:121` | 1 — escrevia 0 provisório antes dos 240 | 0 — 240 min no dia da entrada e 0 no seguinte |
| C6 | `escala/utils.py:1299` e `:2157` | 1 — escrevia 0 provisório antes dos 120 | 0 — 120 min, restritos a 15h–17h |

Os mutantes em memória deram `rc 1`: zerar o abono do turno aberto com trabalho derrubou C4, retirar o deslocamento da madrugada derrubou C5, estender a última ponta até meia-noite derrubou C6 e restaurar o zero incondicional no overlay derrubou os três. [Descrição dos mutantes](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/docs/ABONO-X-SAIDA-ANTECIPADA.commit.txt:17) [nao verificado]

Passaram 64 testes em memória com substitutos para Django e ORM. O runner oficial parou ao importar `django.core`. Suíte integral e certificação [não verificado]. [Registro do ensaio](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/docs/ABONO-X-SAIDA-ANTECIPADA.commit.txt:28) · [Ponto da falha](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/manage.py:11) [nao verificado]

A mensagem `LEI-AKITA` e o censo dos leitores estão na cópia. O commit ficou pendente pela regra explícita que proíbe `git commit`. O risco do item (c) segue declarado: uma falha na leitura do estado anterior pode deixar dias da parcial antiga sem rejulgamento. [Mensagem de commit](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/docs/ABONO-X-SAIDA-ANTECIPADA.commit.txt:1) · [Leitura do estado anterior](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/signals.py:165) [nao verificado]

## 03/12 08:56 · sessao 75522eb6a3a5 · FIO-DUP · construtor · origem=Code

RESUMO: FIO-DUP c3 aplica o O168 na origem de `reconciliar()` em qualquer categoria. Os sete casos estão escritos em `TestCase`. RED-CERTO com banco [nao verificado]. `app/chamados/models.py:713`, `app/chamados/models.py:735`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:436`

O gate consulta o juiz existente sobre as disputas de origem e as perguntas que resolvem o chamado. Quando segura o fecho, grava `conversa_exige_decisao_humana` na auditoria e nomeia as perguntas na nota do fio, pelos escritores existentes. `app/ponto/supra_juiz.py:561`, `app/chamados/models.py:423`, `app/chamados/models.py:739`, `app/chamados/models.py:751`

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1. Fecho direto | `app/ponto/tests/test_fechar3_troca_escala_gate.py:436` | Exige o marcador FIO-DUP na passagem de controle. Com resposta só na origem, exige chamado vivo, zero fecho contado e uma só passada. | Restaurar o filtro `categoria != 'disputa_supervisao'` em `app/chamados/models.py:733`. A falha esperada é um fecho contado. | [nao verificado] |
| 2. Irmão C8 | `app/ponto/tests/test_fechar3_troca_escala_gate.py:468` | Exige que o irmão apareça em `fecham` na passagem de controle. Com resposta só na origem, exige que o irmão e a conversa sejam preservados. A fixture vincula uma justificativa aprovada do dia anterior para liberar a premissa do irmão e manter o furo do dia do C8. | Mesmo filtro do item 1. A falha esperada é o irmão voltar a entrar em `fecham`. | [nao verificado] |
| 3. Só duplicatas | `app/ponto/tests/test_fechar3_troca_escala_gate.py:501` | Controle das duas ordens de criação, do desempate por PK e da trilha do sobrevivente. | Controle do mutante O168. | [nao verificado] |
| 4. Pergunta viva | `app/ponto/tests/test_fechar3_troca_escala_gate.py:521` | Controle da reata legítima e da recusa com trilha quando falta destino. | Controle do mutante O168. | [nao verificado] |
| 5. Resposta e veredito | `app/ponto/tests/test_fechar3_troca_escala_gate.py:549` | Controle de isenção local, validação, materialização, devolução, texto isolado e instante isolado. | Controle do mutante O168. | [nao verificado] |
| 6. Ressuscitação | `app/ponto/tests/test_fechar3_troca_escala_gate.py:589` | Controle de conjunto vazio, fio vivo, fio morto, marco aceso e recusa pelo C6. | Controle do mutante O168. | [nao verificado] |
| 7. Repetição e cerca | `app/ponto/tests/test_fechar3_troca_escala_gate.py:631` | Controle de instância velha, contador, trilha, competência entregue e justificativa pendente no FIO-DUP. | Controle do mutante O168. | [nao verificado] |

| Fechadores irmãos | Percurso |
|---|---|
| FIO-DUP e FIO-DUP-C8 | Ambos entregam `ato=…reconciliar` à porta com Pauta. `app/ponto/services/cartorio.py:1706`, `app/ponto/services/cartorio.py:1721`, `app/chamados/services/fecho_runtime.py:160` |
| Quatro fechos anteriores do cartório | A reconciliação por marco imediata e adiada, a de marco inexistente e a de cobrança sem furo também passam por `reconciliar()`. `app/ponto/services/cartorio.py:1034`, `app/ponto/services/cartorio.py:1587`, `app/ponto/services/cartorio.py:1605`, `app/ponto/services/cartorio.py:1626` |
| Portas fora de `reconciliar()` | O censo estático bateu com 23 chamadas. As 11 entradas nominais registram desligamento, cascata de aprovação e ajuste do DP, regularização externa, aceite de vínculo, competência trancada, smoke e três comandos avulsos. As outras 10 entradas são ações assinadas, incluindo uma ida a `em_analise`. `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:26`, `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:54`, `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:133` |

**RCs do rito:** HEAD `[nao verificado]`, cura `[nao verificado]`, mutante `[nao verificado]`. A execução com banco ficou pendente pela restrição do brief. A checagem local de importação de `django.test` retornou `1`. Os vizinhos de cartório e chamados e o teto de consultas também ficam [nao verificado]. `app/config/settings/ci.py:6`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:16`, `app/chamados/tests/test_reconciliar_le_o_banco.py:29`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:142`, `app/ponto/tests/test_selo_chokepoint_escrita.py:450`

`git diff --check`, compilação em memória e censo estático retornaram `0`. Ruff retornou `127`, executável ausente [nao verificado quanto ao lint]. Diff de 2 arquivos, `+291/-19`. `app/chamados/models.py:726`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:392`, `app/ruff.toml:4`

```text
OBRA: FIO-DUP

Aplicar a guarda O168 em reconciliar() a todas as categorias

LEI-AKITA (origem=app/chamados/models.py:735, testemunha=juiz O168 em app/ponto/supra_juiz.py:561, RED=casos 1 e 2 em app/ponto/tests/test_fechar3_troca_escala_gate.py:436 e :468 [nao verificado], quem-mais-le=FIO-DUP, FIO-DUP-C8 e os quatro fechos irmãos do cartório em app/ponto/services/cartorio.py:1034, :1587, :1605, :1626, :1706 e :1721, juizes novos=0, padrao=Policy Enforcement Point)
```

## 03/12 08:48 · sessao 2324288a5eb2 · SITUACAO-LEITOR-CRU · construtor · origem=Code

RESUMO — As oito ocorrências do anexo surgiram na c3, persistiram na c4 e passaram nas verificações locais da c5. A integração Django da escala e do red4 ficou [nao verificado]. [Catraca](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:566) · [Matriz](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:173) · [Escala](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:134)

Comparei a merge-base `dc4b9867` com a c3 `57529e0d`, o topo c4 `831a835a1` e a cópia c5. As oito ocorrências deram `rc=1` na c3 e na c4. Na tabela, os RCs da escala são do teste citado, executado com a C5 real e as bordas de ORM e lavra dubladas. Os RCs da matriz cobrem os seis casos do anexo. [Catraca sem Django](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:28) · [Leitor da C5](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/services/cadastro_realidade.py:168) · [Executor dos mutantes da matriz](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:370)

| Teste | Causa | Sítio | rc base | rc c5 | [nao verificado]
|---|---|---|---:|---:|
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A c3 deslocou sete entradas B1 do registro | [Registro B1](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:263) | 0 | 0 |
| `test_RED_encerrado_pela_tranca_fora_dos_contadores` | O juiz extraído por AST ficou sem `Mapping` | [Matriz:279](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:279) | 0 | 0 |
| `test_RED_pergunta_materializada_viva_nao_conta` | Mesma dependência ausente | [Matriz:270](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:270) | 0 | 0 |
| `test_RED_retido_fora_da_c5_diverge_sem_escrever` | Mesma dependência ausente | [Matriz:253](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:253) | 0 | 0 |
| Subteste `contador_nao_compara_c5` | `NameError` no controle anterior à mutação | [Matriz:30](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:30) | 0 | 0 |
| Subteste `pergunta_viva_vira_alvo` | `NameError` no controle anterior à mutação | [Matriz:47](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:47) | 0 | 0 |
| Subteste `chamado_encerrado_vira_alvo` | `NameError` no controle anterior à mutação | [Matriz:50](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:50) | 0 | 0 |
| `test_MORDE_mutante_juiz_respondendo_false_poe_de_volta` | O mock devolvia `False` para uma consulta em lote, causando `TypeError` na checagem de pertinência | [Escala:134](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:134) · [Leitor:171](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/services/cadastro_realidade.py:171) | 0 | 0 |

| Sítio corrigido | c4 | c5 |
|---|---|---|
| `api_bater_ponto`, público e core | `721`, `715` | `724`, `718`. [Registro:263](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:263) |
| `_julgar_colab_corpo` | `1235, 1392` | `1236, 1393`. [Registro:324](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:324) |
| `_so_a_data` e `recalcular_fechamento_mes` | `1714` e `760, 762, 768, 788, 859, 898, 944, 956` | `1712` e `758, 760, 766, 786, 857, 896, 942, 954`. [Registro:333](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:333) |
| `regularizar_retorno` e `extrato_parcial` | `3415` e `552, 659` | `3417` e `553, 660`. [Registro:346](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:346) |
| Fixture da matriz e mock da escala | `Mapping` ausente e retorno `False` | `Mapping` disponível no ambiente AST e retorno `set()` para o lote vazio. [Matriz:173](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:173) · [Escala:137](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:137) |

**Verificação local e mutantes**

- **Catraca:** 35 testes verdes. Repor `721` no registro do kernel público derrubou a asserção de linhas com `rc=1`. [Registro:263](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/core/tests/test_medida_turno_do_par.py:263) [nao verificado]
- **Matriz:** 20 testes verdes com as bordas do vigia dubladas no comando. Retirar `Mapping` do ambiente AST trouxe de volta os seis `NameError`, `rc=1`. Sem as dublagens adicionais, o módulo deu `rc=1` na base e na c5 pelos mesmos dois erros de importação no caminho de `placar_ignora_fio_mudo`. Esses casos ficaram fora da cura. [Fixture do vigia:139](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_c5_memoria.py:139) · [Importação:170](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/management/commands/vigiar_fio_morto.py:170) · [Matriz:175](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/chamados/tests/test_e4a2_matriz_memoria.py:175) [nao verificado]
- **Escala:** o teste afetado e os cinco selos AST passaram na sonda. Repor `False` no mock trouxe de volta o `TypeError`, `rc=1`. A execução direta do módulo parou na importação de `django.core`. Módulo Django completo [nao verificado]. [Importação:15](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:15) · [Mutante:134](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:134) [nao verificado]
- **Red4:** `api.tests.test_l030_selo_porta` passou com 6 testes. A sonda sobre os dois corpos reais da batida passou com 8 casos. Voltar à tupla `('ativo', 'afastado')` devolveu `403` onde o juiz `False` deveria deixar chegar ao `400` de tipo inválido. Remover a guarda `if esta_desligado(colab)` perdeu a consulta e devolveu `colab_ferias` quando o juiz respondeu `True`. Ambos os mutantes deram `rc=1`. A execução direta de `api.tests.test_situacao_leitor_cru_pelo_juiz` parou na importação de `django.contrib`. Módulo Django completo [nao verificado]. [Selo L030:159](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_l030_selo_porta.py:159) · [Red4:89](/home/ronald/wt-codex-situacao-leitor-cru-050637/app/api/tests/test_situacao_leitor_cru_pelo_juiz.py:89) [nao verificado]

```text
SITUACAO-LEITOR-CRU c5: registrar linhas B1 e alinhar fixtures ao juiz de desligamento

Atualiza os sete registros B1 deslocados na c3.
Fornece Mapping à extração AST do juiz e usa um conjunto vazio no mock em lote da C5.

OBRA: SITUACAO-LEITOR-CRU
LEI-AKITA: origem=app/colaboradores/services/desligamento.py:25 + app/core/tests/test_medida_turno_do_par.py:263, testemunha=esta_desligado e censo B1, RED=app/chamados/tests/test_e4a2_matriz_memoria.py:253 + app/escala/tests/test_esemvivab_desligado_nunca_bateu.py:134 + app/core/tests/test_medida_turno_do_par.py:566, quem-mais-le=contador de chamados e C5 da escala, juizes novos=0, padrao=juiz unico
```

## 03/12 08:47 · sessao 01591d8f9909 · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: BLOQUEIA 3 | proximo: exigir medição concluída para publicar sucesso, fechar os caminhos de erro do CDP e corrigir a chamada de ações do feriado | onde: [smoke_feriado_chromium.js:144](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:144), [smoke_feriado_chromium_controlado.js:220](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:220), [smoke_feriado_chromium_sonda.js:113](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:113)

### 1–2. Bloqueio 1 da c8 e origem do veredito

**A c9 cura a chamada direta ao binding que o laudo apontou.** Na c8, o JavaScript servido compartilhava o contexto padrão com `smokeRegistra`. Uma chamada imediata ou em `load` passava pelos filtros de sessão, contexto e documento porque vinha do próprio documento esperado. Na c9, os dois lançadores registram o binding pelo nome do mundo isolado e exigem um contexto não padrão no frame principal. O lançador principal também confere a identidade do documento. Atributos DOM, valores em `window.*` e `postMessage` não alimentam o caminho que aceita o payload. `r.md` anexo, item 1. [smoke_feriado_chromium.js:109](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:109) · [smoke_feriado_chromium.js:173](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:173) · [smoke_feriado_chromium.js:331](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:331) · [smoke_feriado_chromium_controlado.js:232](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:232) · [smoke_feriado_chromium_controlado.js:275](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:275) · [smoke_feriado_chromium_sonda.js:8](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:8)

**Ainda há um caminho para `pronto: true` e saída `0` sem o corpo da medição.** No modo feriado, o lançador encaminha `console.error` e exceções do contexto padrão a `smokeErroConsole`. O coletor isolado fica disponível antes da checagem do marcador em `DOMContentLoaded` e publica `pronto: true` com `motivo` preenchido. O lançador aceita esse sinal terminal. Executei o coletor em memória sem o marcador e ele publicou exatamente esse tipo de sinal. O teste de clique rejeita esse resultado pelas medidas ausentes, pelo motivo ou pelos erros de console. Execução ponta a ponta no Chromium e caminho da página para `pronto: true` **com `motivo: null`** sem rodar a medição ficam [nao verificado]. [smoke_feriado_chromium.js:144](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:144) · [smoke_feriado_chromium.js:204](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:204) · [smoke_feriado_chromium.js:273](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:273) · [smoke_feriado_chromium_sonda.js:51](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:51) · [test_smoke_clique_feriado_vira_trabalho.py:42](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:42) · [test_smoke_clique_feriado_vira_trabalho.py:527](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527)

### 3. Bloqueio 2 da c8 e erros restantes

**A c9 corrige os casos específicos do laudo.** Na c8, o contexto destruído resolvia `Runtime.evaluate` como `undefined`, `Page.navigate.errorText` escapava do diagnóstico por método, a saída `2` do filho após `pronto` preservava a saída `0` e faltava o listener de erro do fd 4. O auxiliar também podia manter o sinal após erro na limpeza. Na c9, esses casos registram método ou canal e motivo, marcam saída `1` e, no auxiliar, o erro da limpeza invalida o sinal. `r.md` anexo, itens 2 e 4. [smoke_feriado_chromium.js:58](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:58) · [smoke_feriado_chromium.js:77](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:77) · [smoke_feriado_chromium.js:95](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:95) · [smoke_feriado_chromium_sonda.js:12](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:12) · [smoke_feriado_chromium_controlado.js:199](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:199) · [smoke_feriado_chromium_controlado.js:288](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:288)

**O tratamento ainda tem lacunas.**

- **Saída `0` com erro.** Simulei `exceptionDetails` com `text: ''` no auxiliar após o sinal. O ramo aceita a resposta e preserva `pronto: true` e saída `0`. Também simulei navegação sem medição e sem erro de transporte. O prazo expirou, o lançador escreveu o motivo e saiu `0`. A ocorrência da resposta com texto vazio em Chromium real fica [nao verificado]. [smoke_feriado_chromium_controlado.js:221](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:221) · [smoke_feriado_chromium.js:345](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:345)
- **Erro sem diagnóstico estruturado.** JSON inválido terminado por NUL lança `SyntaxError` fora de `falha` e `interrompe`. O lado simulado do auxiliar também lê o fd 3 sem listener de `error` e escreve no fd 4 com `writeSync` sem tratamento próprio. Esses caminhos escapam do contrato de registrar método ou canal mais motivo. [smoke_feriado_chromium.js:90](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:90) · [smoke_feriado_chromium_controlado.js:42](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:42) · [smoke_feriado_chromium_controlado.js:216](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:216) · [smoke_feriado_chromium_controlado.js:307](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:307)

### 4. Testes e regressão [nao verificado]

As asserções abaixo distinguem a c9 da versão com a respectiva correção retirada na simulação em memória, com CDP e pipes simulados. A execução da suíte em Node e Chromium fica [nao verificado]. Os casos de HTML criam perfil temporário e o teste da limpeza também grava um prelúdio. [test_smoke_feriado_chromium.py:39](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:39)

| Caso | Asserção que falha sem a correção |
|---|---|
| Binding da página imediato e em `load`, direto e controlado | `assertFalse(pronto)` falha quando se restaura o aceite do contexto padrão. [teste:138](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:138) |
| Contexto destruído em `Runtime.evaluate` | A c8 já registrava o erro. O teste morde em `pronto` falso e saída `1`. [teste:220](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:220) · [asserções:383](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:383) |
| `Page.navigate.errorText`, saída `2` do filho, erro no fd 4 e fechamento prematuro dos fds 3 e 4 | Em cada caso, falta o par `(method, motivo)` exigido na primeira asserção do auxiliar. O erro emitido no fd 4 pode lançar mesmo sem o diagnóstico. [teste:261](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:261) · [teste:294](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:294) · [asserção:376](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:376) |
| Erro na limpeza do Chromium do auxiliar, nos dois fds | Sem a propagação após `await fechamento`, o sinal sobrevive e falha `assertFalse(pronto)`. O teste também exige diagnóstico do fd e saída `1`. [teste:348](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:348) |
| Caso positivo reescrito, direto e controlado | Sem injetar a fonte, a asserção de saída `0` com JSON exato e largura `1365` deixa de ser satisfeita. [teste:76](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:76) |

**Terceiro bloqueio.** A transformação do feriado injeta chamadas `acao(...)` dentro de uma função que já declara `acao` a partir do JSON. O valor local é a string `feriado` ou `batida` e encobre a função da ponte. Executei a fonte gerada em memória e confirmei `Exceção na sonda: acao is not a function` ao abrir o drawer, sem pedido à ponte. O teste positivo reescrito injeta uma sonda mínima que não passa por `preparaSonda`. [smoke_feriado_chromium_sonda.js:61](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:61) · [smoke_feriado_chromium_sonda.js:108](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_sonda.js:108) · [test_smoke_clique_feriado_vira_trabalho.py:133](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:133) · [test_smoke_clique_feriado_vira_trabalho.py:257](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:257) · [test_smoke_feriado_chromium.py:76](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/test_smoke_feriado_chromium.py:76)

### 5. Capturas e escopo

O delta altera um `.catch()` existente. A nova guarda `if (!erroFatal)` silencia também uma rejeição **distinta** que chegue após a primeira falha. O novo tratador de rejeição do auxiliar encaminha o erro como resposta de `Fetch.fulfillRequest`. [smoke_feriado_chromium.js:160](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium.js:160) · [smoke_feriado_chromium_controlado.js:334](/home/ronald/codex_ws/00b499b1bbb5ee35040c65583ed7ed33b1ebdbc7/app/core/tests/smoke_feriado_chromium_controlado.js:334)

Os quatro arquivos do `delta.diff` anexo estão no escopo autorizado e os quatro hashes de blob da cópia conferem com o anexo. O `HEAD~1..HEAD` completo e a ausência de diferenças fora do anexo ficam [nao verificado], pois a cópia não tem metadados Git.

## 03/12 08:47 · sessao dec8e9517c89 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

RESUMO — As cinco trocas têm uma ocorrência cada, compilam em memória e derrubam as asserções esperadas com dublês (`app/chamados/services/tarefa_do_dia.py:922`, `app/chamados/services/tarefa_do_dia.py:931`, `app/chamados/services/tarefa_do_dia.py:936`, `app/chamados/services/tarefa_do_dia.py:948`, `app/folha/retrato_folha.py:1036`, `app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:36`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:212`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:359`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:384`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:429`). `RED_base` tem sete módulos com falha por asserção ao usar o código da cópia de `8cca5719b` (`app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:33`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:212`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:378`, `app/chamados/tests/test_e3_r3_c6_sem_banco.py:407`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:88`, `app/folha/tests/test_raiz_disputa_col476.py:140`, `app/folha/tests/test_retrato_folha_drawer.py:141`). Na cópia alvo, o selo de `test_retrato_por_que_por_dia` acusa a gravação do lastro (`app/folha/tests/test_retrato_por_que_por_dia.py:1107`, `app/folha/export.py:1400`). Execução Django integral [nao verificado].

```json
{
  "modulos": [
    "chamados.tests.test_e3_degrau_dono_e_porta",
    "chamados.tests.test_e3_r3_c6_sem_banco",
    "folha.tests.test_e4c_f5_instante_destinos_da_retencao",
    "folha.tests.test_l129_fora_da_folha_so_le_a_tarefa",
    "folha.tests.test_raiz_disputa_col476",
    "folha.tests.test_retrato_folha_drawer",
    "folha.tests.test_retrato_porta_pelo_motivo"
  ],
  "mutantes": [
    {
      "nome": "MUT_chamado",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "        acusadores = set(retido.get('chamados_acusadores', ()))\n        if dono:\n            enderecos = [('chamado', pk) for pk in fila if pk in acusadores]",
      "depois": "        if dono:\n            enderecos = [('chamado', pk) for pk in fila]",
      "deve_cair": "folha.tests.test_e4c_f5_instante_destinos_da_retencao"
    },
    {
      "nome": "MUT_ausencia_parcial",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "            acao_dp = 'conferir_ausencia'",
      "depois": "            acao_dp = 'conferir_ausencia' if motivo != 'espelho_indefinida' else None",
      "deve_cair": "folha.tests.test_retrato_porta_pelo_motivo"
    },
    {
      "nome": "MUT_folga_indefinida",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "                acao_dp = escala[0]",
      "depois": "                acao_dp = escala[0] if escala[0] != 'plano_folgas' else None",
      "deve_cair": "folha.tests.test_retrato_porta_pelo_motivo"
    },
    {
      "nome": "MUT_passivo_e_linha_mista",
      "arquivo": "app/chamados/services/tarefa_do_dia.py",
      "antes": "        elif nome_acao in (VALIDAR, 'decidir') or (nome_acao == 'resolver_dia' and turno):",
      "depois": "        elif nome_acao == 'decidir' or (nome_acao == 'resolver_dia' and turno):",
      "deve_cair": "folha.tests.test_retrato_porta_pelo_motivo"
    },
    {
      "nome": "MUT_botao_implica_dono",
      "arquivo": "app/folha/retrato_folha.py",
      "antes": "    if not _cid or DONO_DO_FIO.get(fio_da_linha(linha)) not in ('admin', 'colab'):",
      "depois": "    if not _cid:",
      "deve_cair": "folha.tests.test_retrato_porta_pelo_motivo"
    }
  ]
}
```

## 03/12 08:40 · sessao 28f0962f278b · E4C-F5-82-FALTA · construtor · origem=Code

**RESUMO — c16 entregue na cópia 5b3135424.** O web, a API v2 e o POST de correção leem o botão pelo cartão inteiro. A disputa é eleita pelo chamado antes do filtro de titularidade. As contraprovas em memória deram verde na c16. [fio.py:136](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:136) · [fio.py:254](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:254) · [api/views.py:1098](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1098)

| Item | Sítio | RED | Mutante | rc em memória |
|---|---|---|---|---|
| c12 · Eleição | [cartão misto:333](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:333) | Em `dc4b9867d`, o montador faz zero chamadas ao eleitor compartilhado. Na c15, a externa vence no fio e a API devolve a própria que perdeu. | M1 restringe as candidatas à titularidade antes de eleger. [fio.py:148](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:148) | Base `1` · c15 `1` · c16 `0` · M1 `1` |
| c16 · Botão web e API | [cartão misto:408](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:408) · [destino:94](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:94) | Na c15, web/API dão `False/True` com pendência na outra disputa e `True/False` com a pergunta respondida no cartão. | M2 volta a passar ao leitor do botão só as perguntas da eleita. [api/views.py:1166](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:1166) | c15 `1` · c16 `0` · M2 `1` |
| c16 · Guarda do POST | [cartão misto:422](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:422) | Na c15, o POST chama o escritor com pergunta pendente no cartão. A c16 devolve `400` antes da chamada. | M3 suprime o ramo `if not permitido`. [api/views.py:2729](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2729) | c15 `1` · c16 `0` · M3 `1` |
| c12 · 200 refs | [lote:196](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_fila_validar_lote.py:196) | Em `dc4b9867d`, a ordem da mensageria diverge. Isolado, o chat histórico também diverge nas refs e perde a confirmação quando a sugestão vem vazia. A c15 já passa. | M4 troca `fila['refs_lote']` por `p.get('refs', [])`. [core/views_ia.py:141](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/core/views_ia.py:141) | Base `1` · c15 `0` · c16 `0` · M4 `1` |

**Quem mais lê.** A carga do fio atende Meu Atendimento, fio administrativo, modal e seu re-render. A eleição também abastece a API de perguntas, a guarda de encerramento, a tarefa do dia e o escalonamento. [chamados/views.py:577](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:577) · [chamados/views.py:685](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:685) · [chamados/views.py:897](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/views.py:897) · [fio.py:632](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/fio.py:632) · [api/views.py:2587](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2587) · [chamados/juizes.py:2597](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/juizes.py:2597) · [tarefa_do_dia.py:476](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/services/tarefa_do_dia.py:476) · [escalonar_chamados_supervisao.py:149](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/ponto/management/commands/escalonar_chamados_supervisao.py:149)

**Decisões na cópia.** O POST aceita `chamado_id` opcional. Com apenas `disputa_pk`, procura um cartão vinculado que eleja a disputa e libere o botão. Para disputas legadas sem vínculo com cartão, aplica o mesmo leitor às perguntas da disputa. No GET, o destino terminal passa a informar a eleita, com a pergunta ainda exibida no pai. A fixture da correção de resposta validada agora tem cartão. [api/views.py:2708](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/views.py:2708) · [destino:64](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/api/tests/test_chamados_v2_destino.py:64) · [test_wedge_correcao_assimetrica.py:26](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/test_wedge_correcao_assimetrica.py:26)

```text
E4C-F5-82-FALTA c16: ler a correção pelo cartão inteiro e eleger pelo chamado

OBRA: E4C-F5-82-FALTA
LEI-AKITA: origem=app/chamados/services/fio.py:136 e :254, testemunha=aguarda_o_colaborador e disputas_do_chamado_em_lote, RED=app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:333 e :408 mais app/api/tests/test_chamados_v2_destino.py:94 e app/chamados/tests/test_fila_validar_lote.py:196, quem-mais-le=Meu Atendimento e fio/modal admin e API de perguntas e guarda e tarefa do dia e escalonamento, juizes novos=0, padrao=single source of truth / um juiz por pergunta
```

**FILA —** Code certifica a suíte ORM, os motivos dos RED e os mutantes, seguido do opus verificador. Os rc da tabela vêm de execução em memória com fontes da cópia e bordas dubladas. Suíte ORM e produção [nao verificado]. [chamados/tests/e4_apoio.py:8](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/chamados/tests/e4_apoio.py:8) · [config/settings_test.py:4](/home/ronald/wt-codex-e4c-f5-82-falta-042408/app/config/settings_test.py:4) [nao verificado]

## 03/12 08:38 · sessao 85d950705203 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO: Cura c9 aplicada aos dois bloqueios. Os lançadores aceitam o veredito da sonda apenas no mundo isolado, e falhas de CDP ou dos pipes registram a causa e saem com `rc 1`. `app/core/tests/smoke_feriado_chromium.js:58`, `:182`, `:331`; `app/core/tests/smoke_feriado_chromium_controlado.js:199`, `:244`, `:275`

| Item | Sítio | RED | Mutante | rc c8 / c9 / mutante em memória |
|---|---|---|---|---|
| 1. Veredito forjado nos dois lançadores | `smoke_feriado_chromium.js:182`, `:331`; `smoke_feriado_chromium_controlado.js:236`, `:275` | HTML chama `window.smokeRegistra` com `pronto: true` e largura `999`, imediatamente e no `load`. `test_smoke_feriado_chromium.py:129` | Expor o binding no mundo principal e voltar a aceitar o contexto padrão do frame. | `0 / 1 / 0` |
| 2. `Runtime.evaluate` com contexto destruído | `smoke_feriado_chromium.js:98` | Exige diagnóstico `Runtime.evaluate: uniqueContextId not found` e saída `1`. `test_smoke_feriado_chromium.py:220` | Resolver a avaliação como `undefined` e preservar apenas o diagnóstico. | `0 / 1 / 0` |
| 2. `Page.navigate` com `errorText` | `smoke_feriado_chromium.js:102` | Envia `errorText` sozinho e exige método, motivo e saída `1`. `test_smoke_feriado_chromium.py:261` | Rejeitar a navegação sem passar pela rotina que diagnostica e fixa a saída. | `0 / 1 / 0` |
| 2. Filho sai com `2` após `pronto` | `smoke_feriado_chromium.js:85` | Exige diagnóstico do Chromium e saída `1` mesmo após publicar a medição. `test_smoke_feriado_chromium.py:267` | Ignorar o código do filho durante o encerramento. | `0 / 1 / 0` |
| 2. Erro no fd 4 durante o encerramento | `smoke_feriado_chromium_sonda.js:23` | Injeta erro no recebimento e exige diagnóstico com `CDP fd 4` e motivo. `test_smoke_feriado_chromium.py:294` | Remover o tratador `error` do fd 4. | `1 / 1 / 1`, diagnóstico estruturado só na c9 |
| 2. Fechamento prematuro dos fd 3 e 4 | `smoke_feriado_chromium_sonda.js:16`, `:24`, `:30` | Fecha cada pipe durante o encerramento e exige canal, motivo e saída `1`. `test_smoke_feriado_chromium.py:309` | Dispensar a verificação de escrita concluída no fd 3 ou remover o tratador `close` do fd 4. | `0 / 1 / 0` |
| 2. Erro de pipe na limpeza do auxiliar | `smoke_feriado_chromium_controlado.js:199`, `:288` | Injeta erro em cada fd após a medição e exige diagnóstico do canal, invalidação do sinal e saída `1`. `test_smoke_feriado_chromium.py:331` | Retirar a marcação de saída `1` do auxiliar e deixar a limpeza devolver o sinal mesmo com falha registrada. | `0 / 1 / 0` |

Os 27 cenários de CDP simulado concluíram com os resultados esperados. A suíte local coletou 34 testes e parou por falta de Node e Chromium. A execução real dos RED c4–c9, dos mutantes e dos chamadores de feriado e ausência fica [nao verificado]. `app/core/tests/test_smoke_feriado_chromium.py:31`, `:129`

Para preservar os chamadores atuais, a c9 carrega as sondas dos fontes de teste da cópia e encaminha ao mundo principal apenas ações das APIs da aplicação. Em `file://`, o lançador usa uma cópia temporária do HTML sem os blocos de sonda embutidos. `app/core/tests/smoke_feriado_chromium_sonda.js:33`, `:96`; `app/core/tests/smoke_feriado_chromium.js:13`, `:261`

```text
PISTA3-CHROMIUM-SAI c9: isola a sonda e propaga falhas de CDP e dos pipes

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:58 e app/core/tests/smoke_feriado_chromium_controlado.js:199, testemunha=diagnóstico e rc dos lançadores, RED=app/core/tests/test_smoke_feriado_chromium.py:129, quem-mais-le=app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:598 e app/core/tests/test_smoke_clique_ausencia_efeito.py:161, juizes novos=0, padrao=n/a (instrumento)
```

**FILA:** Code para suíte, motivo dos RED e mutantes, seguido do opus verificador. [nao verificado] [nao verificado]

## 03/12 08:37 · sessao 47fc1d313381 · DESLIGADOS-RETIDOS-UNIVERSO · construtor · origem=Code

RESUMO: `desligados_retidos` agora conta apenas quem `esta_desligado` identifica como desligado e tem dias já calculados em `_por_colab[cid][1]`. O teste da c4 deu `rc=1` na base e `rc=0` com a cura. [app/folha/fora_da_folha.py:181](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/folha/fora_da_folha.py:181) [app/chamados/tests/test_desligados_retidos.py:59](/home/ronald/wt-codex-desligados-retidos-universo-044647/app/chamados/tests/test_desligados_retidos.py:59) [nao verificado]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Teste da c4 | `app/chamados/tests/test_desligados_retidos.py:59` | Na base `a7348b443`, `[41, 42] != [41]`. Só o nome e o docstring do teste foram ajustados, nas linhas 1 e 15. | Remover o filtro de dias inclui o desligado 42. Remover `esta_desligado` inclui o ativo 43. Ambos falham na mesma asserção. `app/folha/fora_da_folha.py:181` | Base `1`, cura `0`, mutantes `1/1` |
| Fixture de folha | `app/folha/tests/test_lei_desligado_nao_trava.py:179` | A expectativa passou de `[self.d.pk]` para `[]` quando só o rótulo `furo_espelho` é forçado. | Sem o filtro de dias, o corpo do teste com I/O simulado falha com `[41] != []`. `app/folha/fora_da_folha.py:181` | Cura `0`, mutante `1` em memória |
| Censo e carimbo | `app/chamados/services/vigia_fio.py:580`, `app/chamados/management/commands/vigiar_fio_morto.py:251` e `:296` | — | — | `0` em memória. O censo somou `1` e o vigia publicou `1` na saída e no carimbo. |
| Testes vizinhos | `app/chamados/tests/test_e3_volta7_sem_banco.py:18`, `app/chamados/tests/test_e3_r3_c15_sem_banco.py:256`, `app/chamados/management/commands/vigiar_fio_morto.py:170`, `app/folha/tests/test_lei_desligado_nao_trava.py:18` | O recorte ampliado repetiu os mesmos 14 erros de importação em 27 testes na base e na cópia. | — | Recorte sem banco com a c4 `0` (22 testes), ampliado `1` em ambos |

Suíte completa, produção e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

```text
DESLIGADOS-RETIDOS-UNIVERSO c5: conta desligados com dias retidos pelo juiz

OBRA: DESLIGADOS-RETIDOS-UNIVERSO
Reaproveita os dias de _dias_que_retem já guardados em _por_colab.
Ajusta a expectativa do fixture de folha em app/folha/tests/test_lei_desligado_nao_trava.py:179.
LEI-AKITA: origem=app/folha/fora_da_folha.py:181, testemunha=_por_colab[cid][1], RED=app/chamados/tests/test_desligados_retidos.py:59, quem-mais-le=censo_alcance+vigiar_fio_morto, juizes novos=0, padrao=juiz unico
```

## 03/12 08:31 · sessao 2d2bd2efe5e8 · DESLIGADOS-RETIDOS-UNIVERSO · construtor · origem=Code

RESUMO: `desligados_retidos` restaurado no produtor, no censo e no carimbo. O RED reproduziu a divergência `[41, 42] != [41]` e derrubou três mutantes. [app/folha/fora_da_folha.py:183] [app/chamados/services/vigia_fio.py:580] [app/chamados/management/commands/vigiar_fio_morto.py:296] [app/chamados/tests/test_desligados_retidos.py:59]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Contador igual ao universo do juiz | `app/chamados/tests/test_desligados_retidos.py:30` | A c3, com a chave restaurada em memória, e a cópia falham na comparação dos IDs. O contador inclui o desligado 42, que tem zero dias no juiz. `app/chamados/tests/test_desligados_retidos.py:59` | Contar pelo rótulo `furo_espelho` inclui o 42. Contar todos com dias inclui o ativo 43. Publicar `[]` perde o desligado 41. `app/folha/fora_da_folha.py:181` | RED `1`, controle em memória `0`, mutantes `1/1/1` |
| Opus 2 | `app/docs/BACKLOG.md:740` | Registrado `padrao=n/a (medida)` | — | — |
| Opus 3 | `a49ee1fce:app/docs/DESLIGADOS-RETIDOS-UNIVERSO/c1/r.md:1` | Relatório removido de `app/docs` | — | — |

O delta sobre `dc4b9867d`, anterior à C1, contém o teste e a linha do BACKLOG. A regra que filtra pelos dias foi exercitada só em memória. O RED segue falhando na cópia entregue. [app/docs/BACKLOG.md:740] [app/folha/fora_da_folha.py:181] [app/chamados/tests/test_desligados_retidos.py:59]

O recorte sem banco passou 12 testes. O recorte ampliado teve os mesmos 9 erros de importação na c3 e na cópia, em 39 testes. Suíte inteira, produção e certificação pelo Code e pelo opus [nao verificado]. [app/chamados/tests/test_e3_volta7_sem_banco.py:18] [app/folha/retrato_folha.py:1030] [app/chamados/management/commands/vigiar_fio_morto.py:170] [nao verificado]

```text
DESLIGADOS-RETIDOS-UNIVERSO c4: restaura a chave e mede a divergência com o juiz

OBRA: DESLIGADOS-RETIDOS-UNIVERSO
Restaura desligados_retidos no produtor, leitores e testes da C1. [nao verificado]
Registra padrao=n/a (medida) no BACKLOG e remove o relato c1 de app/docs.
LEI-AKITA: origem=app/folha/fora_da_folha.py:124, testemunha=dias_que_seguram, RED=app/chamados/tests/test_desligados_retidos.py:59, quem-mais-le=censo_alcance+vigiar_fio_morto, juizes novos=0, padrao=n/a (medida)
FILA: Code confere RED, mutantes e suíte. Opus faz a verificação final. [nao verificado]
```

_9822 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
