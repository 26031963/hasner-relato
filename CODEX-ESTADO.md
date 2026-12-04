# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 21:21** · publicado em **03/12/2026 21:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 21:21 · sessao f4be31492320 · RAMO2-HERANCA-VAO · sonda · origem=Code

Reprodução integral do dado raspado fornecido. A sonda está documentada em [app/docs/RELATO.md:386](/home/ronald/codex_ws/5dcde9b1a28e403b73e39f2b9ea05c5fae38a05c/app/docs/RELATO.md:386). Nova execução em produção [nao verificado].

```text
446 11/2026 janela=2026-10-21..2026-11-20 contador=5 dias_marcados=['2026-07-21', '2026-07-23', '2026-07-28', '2026-07-31', '2026-08-09', '2026-08-14', '2026-08-15', '2026-08-20', '2026-08-24', '2026-08-30', '2026-09-02', '2026-09-04', '2026-09-09', '2026-09-14', '2026-09-19', '2026-09-20', '2026-09-25', '2026-10-02', '2026-10-04', '2026-10-05', '2026-10-08', '2026-10-19', '2026-10-21', '2026-10-23', '2026-10-25', '2026-10-27', '2026-11-01', '2026-11-02', '2026-11-11', '2026-11-15', '2026-11-17', '2026-11-19', '2026-11-20', '2026-11-27', '2026-12-02', '2026-12-03'] dias_das_anomalias=['2026-10-25', '2026-10-27', '2026-11-01', '2026-11-19', '2026-11-20']
446 12/2026 janela=2026-11-21..2026-12-20 contador=2 dias_marcados=['2026-07-21', '2026-07-23', '2026-07-28', '2026-07-31', '2026-08-09', '2026-08-14', '2026-08-15', '2026-08-20', '2026-08-24', '2026-08-30', '2026-09-02', '2026-09-04', '2026-09-09', '2026-09-14', '2026-09-19', '2026-09-20', '2026-09-25', '2026-10-02', '2026-10-04', '2026-10-05', '2026-10-08', '2026-10-19', '2026-10-21', '2026-10-23', '2026-10-25', '2026-10-27', '2026-11-01', '2026-11-02', '2026-11-11', '2026-11-15', '2026-11-17', '2026-11-19', '2026-11-20', '2026-11-27', '2026-12-02', '2026-12-03'] dias_das_anomalias=['2026-12-02', '2026-12-03']
COL446: comp11=5 comp12=2 dias12=['2026-07-21', '2026-07-23', '2026-07-28', '2026-07-31', '2026-08-09', '2026-08-14', '2026-08-15', '2026-08-20', '2026-08-24', '2026-08-30', '2026-09-02', '2026-09-04', '2026-09-09', '2026-09-14', '2026-09-19', '2026-09-20', '2026-09-25', '2026-10-02', '2026-10-04', '2026-10-05', '2026-10-08', '2026-10-19', '2026-10-21', '2026-10-23', '2026-10-25', '2026-10-27', '2026-11-01', '2026-11-02', '2026-11-11', '2026-11-15', '2026-11-17', '2026-11-19', '2026-11-20', '2026-11-27', '2026-12-02', '2026-12-03']
```

## 03/12 21:19 · sessao a082b47dcb1c · RAMO2-HERANCA-VAO · leitura · origem=Code

Na cópia fornecida, o badge **Inconsistências** exibe `resumo["dias_inconsistentes"]` de `espelho_do_colab`. O ponto que define qual valor chega à tela é a chamada a `folha_manda`. [app/templates/ponto/espelho.html:67](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/templates/ponto/espelho.html:67) · [app/ponto/views.py:162](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/views.py:162) · [app/ponto/services/espelho.py:1294](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/services/espelho.py:1294)

- **Quando a folha online responde**, o badge recebe `fechamento_lido(...).inconsistencias`. O registro mensal existente habilita a consulta. A contagem online usa `len(resultado.anomalias)` e acrescenta 1 no caso `sem_movimento`. A apuração por fatia conserva as anomalias pelo `dia_turno` publicado pelo pareador. [app/relatorios/cartao_pela_celula.py:69](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/relatorios/cartao_pela_celula.py:69) · [app/relatorios/cartao_pela_celula.py:111](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/relatorios/cartao_pela_celula.py:111) · [app/ponto/services/fechamento.py:408](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/services/fechamento.py:408) · [app/ponto/services/fechamento.py:1264](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/services/fechamento.py:1264)
- **Quando a folha online não fornece o total**, vale a contagem de `montar_dias`, uma vez por dia inconsistente dentro da competência. Ela usa `AnomaliaDeTurno.dia_turno`, além de considerar turnos abertos e alertas. A mensagem da anomalia já traz o dia e a hora civil da batida formatados por `timezone.localtime`. [app/ponto/services/espelho.py:241](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/services/espelho.py:241) · [app/ponto/services/espelho.py:628](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/services/espelho.py:628) · [app/ponto/services/espelho.py:643](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/services/espelho.py:643) · [app/ponto/adaptador_motor.py:42](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/adaptador_motor.py:42)

A sonda é parcial. `fechamento_lido` chama `recalcular_fechamento_mes(somente_leitura=True)`. Para respeitar **nenhum recalcular**, a sonda marca `[nao verificado]` quando existe fechamento que habilita esse caminho. Nos demais casos, lê o contador real da tela e imprime as anomalias associadas aos dias marcados. [app/ponto/services/fechamento.py:1939](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/services/fechamento.py:1939) · [app/relatorios/cartao_pela_celula.py:69](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/relatorios/cartao_pela_celula.py:69) · [app/ponto/services/espelho.py:738](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/services/espelho.py:738)

A confirmação independente do SHA, os valores de produção de 11/2026 e 12/2026 e a hipótese `1 → 2` atribuída a 20/11 ficam [nao verificado].

```python
from colaboradores.models import Colaborador
from django.db import connection, transaction
from django.utils import timezone
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services.espelho import datas_anomalia_janela, espelho_do_colab
from relatorios.cartao_pela_celula import competencia_do_periodo

leitor = espelho_do_colab
ano = 2026
agora = timezone.now()
hoje = timezone.localtime(agora).date()
contadores = {}
dias = {}
nao_verificado = "[nao verificado]"

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    colab = Colaborador.objects.select_related("empresa").get(pk=446)
    for mes in (11, 12):
        inicio, fim = janela_fechamento(mes, ano, colab.empresa)
        comp = competencia_do_periodo(colab, inicio, fim)
        if comp and FechamentoMensal.objects.filter(
            colaborador_id=colab.pk, mes=comp[0], ano=comp[1]
        ).exists():
            contadores[mes] = dias[mes] = nao_verificado
            print(f"{colab.pk} {mes:02d}/{ano} contador={nao_verificado} "
                  f"inconsistencias={nao_verificado}")
            continue

        espelho = leitor(colab, hoje, inicio, fim, ano=ano, agora=agora)
        contadores[mes] = espelho["resumo"]["dias_inconsistentes"]
        dias_marcados = {dia["data"] for dia in espelho["dias"] if dia["inconsistente"]}
        anomalias = espelho["resultado"].anomalias
        dias_das_anomalias = datas_anomalia_janela(anomalias, inicio, fim)
        dias_publicados = dias_das_anomalias & dias_marcados
        linhas = [
            {"batida_local": str(anomalia), "dia_turno": anomalia.dia_turno.isoformat()}
            for anomalia in anomalias
            if anomalia.dia_turno in dias_publicados
        ]
        dias[mes] = [linha["dia_turno"] for linha in linhas]
        print(f"{colab.pk} {mes:02d}/{ano} contador={contadores[mes]} "
              f"inconsistencias={linhas}")

print(f"COL446: comp11={contadores[11]} comp12={contadores[12]} dias12={dias[12]}")
```

COL446-SITIO: app/ponto/services/espelho.py:1294 sonda=nao

## 03/12 21:17 · sessao 9d3e55e8f582 · RAMO2-HERANCA-VAO · leitura · origem=Code

Cada `antes` ocorreu exatamente uma vez na cópia local. Cada arquivo com a troca isolada compilou em memória. Alvos conferidos em [app/ponto/motor_calculo_v2.py:2603](/home/ronald/codex_ws/baa545c4f08c95e9c9fb771dbf58960367fc3fdf/app/ponto/motor_calculo_v2.py:2603) (2613, 2624, 2626, 2628, 2630, 2645, 2651, 2701, 2706, 2860, 2939, 3385, 3389, 3641, 3659, 3684), `app/ponto/calculador/regras.py:376`, `app/ponto/calculador/regras.py:406`, `app/api/views.py:1471`, `app/ponto/services/espelho.py:84`, `app/ponto/services/espelho.py:418`, `app/ponto/services/espelho.py:1162`, `app/ponto/janelas.py:16`, `app/ponto/services/fechamento.py:408`, `app/ponto/services/fechamento.py:410`, `app/ponto/adaptador_motor.py:48`, `app/relatorios/pdf_espelho.py:241`, `app/relatorios/pdf_espelho.py:282` e `app/core/medida_turno_do_par.py:324`.

HEAD pelo Git e resultado dos testes em banco real [nao verificado]. [nao verificado]

```json
{
  "mutantes": [
    {
      "nome": "MUT_H01_distincao_feriado",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                        and (self._feriado_dobra_no_dia(data_jornada) or self._feriado_dobra_no_dia(_prev_dj))\n",
      "depois": "                        and False\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_tela_pdf_e_lavras_leem_o_feriado_do_par_publicado_na_origem" [nao verificado]
    },
    {
      "nome": "MUT_H02_ft_rejulga_dia",
      "arquivo": "app/ponto/calculador/regras.py",
      "antes": "        dia_jornada = resultado.dia_da_jornada[id(p)]\n",
      "depois": "        dia_jornada = motor._dia_do_turno_do_par(p.entrada)[0]\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_ft_sem_resposta_geometrica_consulta_a_jornada_publicada ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_feriado_da_virada_preserva_a_cauda_e_o_dia_da_folga_trabalhada ponto.tests.test_feriado_um_juiz.FeriadoUmJuizParticaoTest.test_RED_particao_le_o_dia_herdado_publicado_pelo_motor ponto.tests.test_feriado_um_juiz.FeriadoUmJuizParticaoTest.test_RED_c4_rubrica_e_total_usam_o_mesmo_dia_publicado" [nao verificado]
    },
    {
      "nome": "MUT_H03_ft_aceita_chave_ausente",
      "arquivo": "app/ponto/calculador/regras.py",
      "antes": "        dia_jornada = resultado.dia_da_jornada[id(p)]\n",
      "depois": "        dia_jornada = resultado.dia_da_jornada.get(id(p), motor._dia_do_turno_do_par(p.entrada)[0])\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_ft_atual_exige_a_chave_da_jornada_publicada" [nao verificado]
    },
    {
      "nome": "MUT_H04_app_dia_civil",
      "arquivo": "app/api/views.py",
      "antes": "        _dia_p = resultado.dia_da_jornada[id(p)]\n",
      "depois": "        _dia_p = timezone.localtime(p.entrada).date()\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_app_soma_os_dois_periodos_no_dia_publicado" [nao verificado]
    },
    {
      "nome": "MUT_H05_sem_heranca",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                    elif not (cobertura or turno_distinto_no_feriado):\n",
      "depois": "                    elif False:\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_A_vinculo_unico_preserva_a_heranca_na_abertura_da_janela ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_B_cada_par_conta_uma_vez_nas_duas_competencias_e_na_janela_conjunta ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_troca_de_noturno_para_diurno_nao_duplica_o_segundo_par ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_troca_de_diurno_para_noturno_nao_perde_o_segundo_par ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_comercial_e_partido_publicam_o_dia_do_corte ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_comercial_e_partido_leem_o_dia_herdado_sem_virada_de_vinculo ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_troca_na_volta_da_pausa_nao_duplica_a_cauda_do_plantao ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_D_pergunta_1_sem_as_duas_pontas_do_juiz_preserva_as_bordas_legadas" [nao verificado]
    },
    {
      "nome": "MUT_H06_volta_dia_civil",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "            _prev_dj = data_jornada\n",
      "depois": "            data_jornada = entrada_local.date()\n            _prev_dj = data_jornada\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_C_volta_da_pausa_conta_no_turno_noturno" [nao verificado]
    },
    {
      "nome": "MUT_H07_sem_virada",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                    if dia_da_virada is not None:\n",
      "depois": "                    if False:\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_D_jornadas_distintas_nas_bordas_do_vao_e_da_fatia ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_virada_quando_os_dois_pares_caem_no_mesmo_dia_civil" [nao verificado]
    },
    {
      "nome": "MUT_H08_rotulo_folga_a",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                    motivo.append(f\"dia de folga semanal ({dias_sem[_dia_jornada_por_periodo[id(periodo)].weekday()]})\")\n                elif folga_do_vinculo:\n",
      "depois": "                    motivo.append(f\"dia de folga semanal ({dias_sem[entrada_local.weekday()]})\")\n                elif folga_do_vinculo:\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_alerta_de_folga_semanal_nomeia_o_dia_herdado" [nao verificado]
    },
    {
      "nome": "MUT_H08_rotulo_folga_b",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                if folga_pelo_dia:\n                    dias_sem = [\"Segunda\",\"Terca\",\"Quarta\",\"Quinta\",\"Sexta\",\"Sabado\",\"Domingo\"]\n                    motivo.append(f\"dia de folga semanal ({dias_sem[_dia_jornada_por_periodo[id(periodo)].weekday()]})\")\n",
      "depois": "                if folga_pelo_dia:\n                    dias_sem = [\"Segunda\",\"Terca\",\"Quarta\",\"Quinta\",\"Sexta\",\"Sabado\",\"Domingo\"]\n                    motivo.append(f\"dia de folga semanal ({dias_sem[entrada_local.weekday()]})\")\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_alerta_de_folga_semanal_nomeia_o_dia_herdado" [nao verificado]
    },
    {
      "nome": "MUT_H09_extras_base",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                        for p in resultado.periodos\n                        if _dia_jornada_por_periodo[id(p)] in dias_semana\n                    ) / 60\n",
      "depois": "                        for p in resultado.periodos\n                        if localizar(p.entrada).date() in dias_semana\n                    ) / 60\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_base_reflete_as_extras_e_os_dias_de_trabalho_da_jornada" [nao verificado]
    },
    {
      "nome": "MUT_H10_extras_banco",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                (p.minutos_extra_50 + p.minutos_extra_100)\n                for p in resultado.periodos\n                if dia_da_jornada[id(p)] in dias_semana\n            ) + sum(_fora_da_he_na_dobra.get(d, 0.0) for d in dias_semana)\n",
      "depois": "                (p.minutos_extra_50 + p.minutos_extra_100)\n                for p in resultado.periodos\n                if localizar(p.entrada).date() in dias_semana\n            ) + sum(_fora_da_he_na_dobra.get(d, 0.0) for d in dias_semana)\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_banco_comercial_desconta_extras_na_semana_do_dia_publicado" [nao verificado]
    },
    {
      "nome": "MUT_H11_extras_reflexo",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                        for p in resultado.periodos\n                        if dia_da_jornada[id(p)] in dias_semana\n                    ) / 60\n",
      "depois": "                        for p in resultado.periodos\n                        if localizar(p.entrada).date() in dias_semana\n                    ) / 60\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_reflexo_dsr_comercial_usa_o_corte_nas_extras_e_no_divisor" [nao verificado]
    },
    {
      "nome": "MUT_H12_presenca_dsr",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "            datas_trabalho = {dia_da_jornada[id(p)] for p in resultado.periodos}\n",
      "depois": "            datas_trabalho = {localizar(p.entrada).date() for p in resultado.periodos}\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_presenca_dsr_comercial_le_o_dia_publicado" [nao verificado]
    },
    {
      "nome": "MUT_H13_geometria_sem_vespera",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "                                competencia=competencia, celulas_da_geometria=_celulas_da_geometria,\n",
      "depois": "                                competencia=competencia, celulas_da_geometria=_celulas,\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_espelho_entrega_dna_e_vinculo_da_vespera_no_pad ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera" [nao verificado]
    },
    {
      "nome": "MUT_H14_janela_sem_vespera",
      "arquivo": "app/ponto/janelas.py",
      "antes": "        timezone.make_aware(datetime.datetime.combine(ini - um_dia, datetime.time.min)),\n",
      "depois": "        timezone.make_aware(datetime.datetime.combine(ini, datetime.time.min)),\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira" [nao verificado]
    },
    {
      "nome": "MUT_H15_resumo_dia_civil",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "            _d = resultado.dia_da_jornada[id(p)]\n",
      "depois": "            _d = p.entrada.date()\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_resumo_recorta_a_cauda_pelo_dia_publicado ponto.tests.test_espelho_tela_le_o_juiz_do_dia.TelaNaoDerivaDiaTest.test_MORDE_o_recorte_da_soma_le_o_dia_da_jornada" [nao verificado]
    },
    {
      "nome": "MUT_H16_cards_dia_civil",
      "arquivo": "app/ponto/services/espelho.py",
      "antes": "        dia_jornada = resultado_v2.dia_da_jornada[id(p)]\n",
      "depois": "        dia_jornada = p.entrada.date()\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_espelho_le_o_dia_da_jornada_sem_virada_de_vinculo ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_cards_conservam_periodos_com_a_mesma_entrada" [nao verificado]
    },
    {
      "nome": "MUT_H17_virada_juizo_parcial",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                        if len(_pares) == 2 and all(_anterior) and all(_atual):\n",
      "depois": "                        if len(_pares) == 2 and any(_anterior) and any(_atual):\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_virada_exige_a_mesma_saida_nos_dois_juizos" [nao verificado]
    },
    {
      "nome": "MUT_H18_aberto_com_fim",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "            _prev_fim = localizar(saida) if saida else None\n",
      "depois": "            _prev_fim = localizar(saida) if saida else entrada_local\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_E_periodo_aberto_nao_fornece_saida_para_a_heranca" [nao verificado]
    },
    {
      "nome": "MUT_H19_sem_limite_inicial",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "            if data_ini and data_jornada < data_ini:\n",
      "depois": "            if False:\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_F_plantao_unico_na_borda_conta_so_na_competencia_11" [nao verificado]
    },
    {
      "nome": "MUT_H20_anomalia_sem_recorte",
      "arquivo": "app/ponto/services/fechamento.py",
      "antes": "            if _campo == 'anomalias':\n                # O pad dá contexto ao pareamento. Cada fatia conta os dias que ela cobre.\n                _valores = (a for a in _valores if a.dia_turno in _dias_da_fatia)\n",
      "depois": "",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_contador_de_anomalias_recorta_pelo_dia_julgado" [nao verificado]
    },
    {
      "nome": "MUT_H21_anomalia_janela_inteira",
      "arquivo": "app/ponto/services/fechamento.py",
      "antes": "                _valores = (a for a in _valores if a.dia_turno in _dias_da_fatia)\n",
      "depois": "                _valores = (a for a in _valores if ini <= a.dia_turno <= fim)\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_contador_de_anomalias_recorta_pelo_dia_julgado" [nao verificado]
    },
    {
      "nome": "MUT_H22_anomalia_saida_dia_civil",
      "arquivo": "app/ponto/adaptador_motor.py",
      "antes": "                    % _tz.localtime(_b.timestamp).strftime(\"%d/%m %H:%M\"),\n                    t.data_turno,\n",
      "depois": "                    % _tz.localtime(_b.timestamp).strftime(\"%d/%m %H:%M\"),\n                    _tz.localtime(_b.timestamp).date(),\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_RED_contador_de_anomalias_recorta_pelo_dia_julgado" [nao verificado]
    },
    {
      "nome": "MUT_H23_rubrica_incerta",
      "arquivo": "app/ponto/calculador/regras.py",
      "antes": "    return 'horas_extras_100_feriado' if dobra_feriado else 'horas_trabalhadas'\n",
      "depois": "    return 'horas_trabalhadas'\n",
      "teste": "ponto.tests.test_ramo2_heranca_vao.HerancaDoVaoTest.test_H_feriado_conserva_240_minutos_com_escala_certa_e_incerta" [nao verificado]
    },
    {
      "nome": "MUT_H24_ft_dia_civil",
      "arquivo": "app/ponto/calculador/regras.py",
      "antes": "        dia_jornada = resultado.dia_da_jornada[id(p)]\n",
      "depois": "        dia_jornada = p.entrada.date()\n",
      "teste": "ponto.tests.test_noturno_v8_ft_no_dia_da_lavra.FolgaJulgadaNoDiaDaLavraTest.test_MORDE_escala_certa_da_folga_le_o_dia_da_lavra ponto.tests.test_noturno_v8_ft_no_dia_da_lavra.FolgaJulgadaNoDiaDaLavraTest.test_MORDE_feriado_vira_folga_le_o_dia_da_lavra" [nao verificado]
    },
    {
      "nome": "MUT_H25_sem_publicar_mapa",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "        resultado.dia_da_jornada = _dia_jornada_por_periodo\n",
      "depois": "",
      "teste": "ponto.tests.test_dia_da_jornada_e_legivel.DiaDaJornadaLegivelTest.test_MORDE_o_motor_publica_o_mapa_uma_vez" [nao verificado]
    },
    {
      "nome": "MUT_H26_pdf_sem_totais",
      "arquivo": "app/relatorios/pdf_espelho.py",
      "antes": "    resumo.update({k: _tela['resumo'][k] for k in resumo.keys() & _tela['resumo'].keys()})\n",
      "depois": "",
      "teste": "relatorios.tests.test_ramo2_c15_pdf.ProjecaoDoEspelhoTest.test_RED_pdf_reaproveita_a_soma_do_espelho" [nao verificado]
    },
    {
      "nome": "MUT_H27_pdf_conta_fechado",
      "arquivo": "app/relatorios/pdf_espelho.py",
      "antes": "        if (p.turno_aberto and data_ini <= resultado.dia_da_jornada[id(p)] <= data_fim\n",
      "depois": "        if (data_ini <= resultado.dia_da_jornada[id(p)] <= data_fim\n",
      "teste": "relatorios.tests.test_ramo2_c15_pdf.ProjecaoDoEspelhoTest.test_RED_pdf_marca_aberto_pela_identidade_do_periodo" [nao verificado]
    },
    {
      "nome": "MUT_H28_ast_sem_posicao_da_tupla",
      "arquivo": "app/core/medida_turno_do_par.py",
      "antes": "                    recognized.update((n, target, value) for target, value in assignments[n]\n",
      "depois": "                    recognized.update((n, target, value) for target, value in [(n.targets[0], n.value)]\n",
      "teste": "core.tests.test_medida_turno_do_par.HerancaEmTuplaTest.test_RED_gap_reconhece_heranca_direta_na_posicao_do_dia" [nao verificado]
    },
    {
      "nome": "MUT_H29_sem_cobertura_partido",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                        and (_prev_fim, _prev_dj) in fechamentos_do_partido\n",
      "depois": "                        and False\n",
      "teste": "ponto.tests.test_motor_partido_dia_do_turno.CoberturaDoPartidoTest.test_HE_diaria_da_cobertura_conta_uma_vez ponto.tests.test_motor_partido_dia_do_turno.CoberturaDoPartidoTest.test_cobertura_feriado_paga_HE100_uma_vez_e_sai_da_semanal ponto.tests.test_motor_partido_dia_do_turno.CoberturaDoPartidoTest.test_cobertura_conta_uma_vez_na_semana_do_dia_da_geometria" [nao verificado]
    },
    {
      "nome": "MUT_H30_partido_sem_he_noturna",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                    % (extra, seg.strftime('%d/%m')))\n                self._aplicar_he_noturna(ultimo)\n",
      "depois": "                    % (extra, seg.strftime('%d/%m')))\n",
      "teste": "ponto.tests.test_motor_partido_dia_do_turno.CoberturaDoPartidoTest.test_parcela_noturna_da_HE_semanal_em_14_de_junho" [nao verificado]
    },
    {
      "nome": "MUT_H31_partido_sem_he50",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "                ultimo.minutos_extra_50 = extra\n",
      "depois": "                ultimo.minutos_extra_50 = 0\n",
      "teste": "ponto.tests.test_motor_partido_dia_do_turno.CoberturaDoPartidoTest.test_semanal_preserva_demais_rubricas_campos_do_motor_e_insumos" [nao verificado]
    }
  ]
}
```

NAO_MAPEADOS: []

MODULOS: ponto.tests.test_ramo2_heranca_vao ponto.tests.test_feriado_um_juiz ponto.tests.test_espelho_tela_le_o_juiz_do_dia ponto.tests.test_noturno_v8_ft_no_dia_da_lavra ponto.tests.test_dia_da_jornada_e_legivel relatorios.tests.test_ramo2_c15_pdf core.tests.test_medida_turno_do_par ponto.tests.test_motor_partido_dia_do_turno

MATRIZ-HERANCA: mutantes=32 nao_mapeados=0

## 03/12 21:13 · sessao ca3b373b3bda · RAMO2-HERANCA-VAO · sonda · origem=Code

As sete linhas vêm do dado raspado. A contagem considera `d41d8cd98f00` o MD5 truncado da entrada vazia. A execução da sonda e o critério usado por ela ficam [nao verificado].

```text
1 eb1f07c6f69e
2 074370a06688
3 bf7a22509bc7
4 e396fbee4b26
20 d41d8cd98f00
21 d41d8cd98f00
29 d41d8cd98f00
PROVA09-ANTES: empresas=7 hashes_vazios=3
```

## 03/12 21:12 · sessao 9fdb3061ed19 · RAZAO-DA-SOBRA · construtor · origem=Code

O fechamento agora grava `turnos_abertos` pelo juiz `dia_aberto_descontada_a_sobra`, usando as sobras lavradas da competência. Os leitores indicados já consumiam o campo do fechamento. A trava de aprovação usa esse número, e a retenção do TXT consulta o veredito da célula. [fechamento.py:1151](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/fechamento.py:1151) · [export.py:941](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/export.py:941) · [export.py:1438](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/export.py:1438)

Na base, o teste de gravação recebeu `2` em vez de `1`, e o selo AST acusou a atribuição sem o juiz. Ambos passaram com a cura e voltaram a falhar ao restaurar o contador bruto. O funcional também falhou com sobras vazias e sem os períodos de folga. O selo também reprovou o leitor com contagem própria ou com chamada ao juiz por apelido de import. [RED e mutantes](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:30) [nao verificado]

Passaram 30 testes locais. Dois testes de HTML pararam no import de `django.template`. A suíte completa, o efeito em produção para dias sem foto e a certificação pelo Code e pelo Opus ficam [nao verificado]. O censo e a linha LEI-AKITA proposta estão no [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:11). [nao verificado]

`C3-RAZAO: escritor=app/ponto/services/fechamento.py:1151 leitores_migrados=0 selo=app/ponto/tests/test_selo_turnos_abertos_gravados.py red=test_grava_so_o_turno_que_a_sobra_nao_cobre`

## 03/12 21:12 · sessao 90720493edf0 · RAMO2-HERANCA-VAO · construtor · origem=Code

O espelho e o PDF agora leem `AnomaliaDeTurno.dia_turno`. A anomalia “Entrada sem saída em 21/11 03:00” marca 20/11 na tela e entra no PDF da competência 11. [ponto/services/espelho.py:241] [relatorios/pdf_espelho.py:335]

**RED-CERTO** em memória, na base `be50baa2b` e com a cura:

- **Tela.** Na base, marcou 21/11. Com a cura, marcou 20/11. O mutante que esvazia o conjunto de dias fez o teste falhar por falta da marca em 20/11. [relatorios/tests/test_ramo2_c15_pdf.py:151] [nao verificado]
- **PDF.** Na base, a anomalia também entrou na competência 12. Com a cura, apareceu só na 11. O mutante que devolve a lista inteira da apuração fez o teste falhar na competência 12. [relatorios/tests/test_ramo2_c15_pdf.py:160] [nao verificado]

**Censo.** A busca por `dd/mm`, `strptime`, regex e consumidores da lista encontrou os dois leitores migrados e zero leitores restantes que derivem o dia de `AnomaliaDeTurno` pelo texto ou pela data civil. O fechamento já recortava por `dia_turno`. Os parsers de `pendentes` leem o contexto de chamados. [ponto/services/espelho.py:241] [relatorios/pdf_espelho.py:335] [ponto/services/fechamento.py:408] [chamados/data_evento.py:27] [ponto/management/commands/reconciliar_fantasmas.py:58]

Passaram 21 testes em memória, com dependências simuladas. A execução nativa parou na importação de `django.core`. Suite Django, renderização do PDF e banco real [nao verificado]. [manage.py:9] [relatorios/tests/test_ramo2_c15_pdf.py:120] [ponto/tests/test_ramo2_heranca_vao.py:855] [nao verificado]

C4-HERANCA: leitores_migrados=2 red=AnomaliaNaBordaDaCompetenciaTest censo_restante=0

## 03/12 21:10 · sessao 84ff6f6da21a · FIO-DUP · construtor · origem=Code

Encontrei um caso descoberto no materializador. Para um destino comum, a resposta de uma irmã sem veredito bloqueia a tentativa de fechamento e gera `destino_retido_irma_orfa`. O teste anterior exercitava a passagem pelo pai. [materializacao.py:1378](/home/ronald/wt-codex-fio-dup-143112/app/chamados/services/materializacao.py:1378) · [test_laco_hx_x_bug31.py:142](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_laco_hx_x_bug31.py:142) [nao verificado]

Acrescentei um teste que exige a trilha com o ID da irmã pendente e verifica que o destino segue vivo. No ensaio isolado sem banco, passou na c11 e falhou na asserção da trilha quando substituí, em memória, `else irmas_respondidas_sem_consumo(alvo)` por `else []`. Essa variante é **não equivalente** porque passa a tentar o fechamento sem registrar a retenção. [test_laco_hx_x_bug31.py:170](/home/ronald/wt-codex-fio-dup-143112/app/chamados/tests/test_laco_hx_x_bug31.py:170) · [materializacao.py:1387](/home/ronald/wt-codex-fio-dup-143112/app/chamados/services/materializacao.py:1387) [nao verificado]

O rodapé se refere à variante local. A definição oficial em `mut.json`, o roteiro `roda.sh` e o resultado na suíte do Code ficam [nao verificado]. Os anexos estavam ausentes da cópia. [nao verificado]

C12-FIODUP: mutante=morto_por_teste teste=chamados/tests/test_laco_hx_x_bug31.py::test_RED_materializacao_retem_destino_com_irma_sem_veredito [nao verificado]

## 03/12 21:09 · sessao 96b5a86bb41d · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Apliquei as cinco curas em cinco arquivos de teste. Os 20 registros das classes A–D passaram na cópia, e os mutantes reproduziram as falhas esperadas. A classe E passou na sonda de captura em Python. O `B023` no Ruff ficou [nao verificado] porque o executável não estava disponível. [r.md](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/r.md:7) [nao verificado]

- **A:** omitir `_link_da_tarefa` do apoio reproduziu 2 `NameError`. O M6 passou a usar o apoio compartilhado. [Log](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/c13-validacao.txt:1323) [nao verificado]
- **B:** restaurar o dublê que só expunha `portas_da_linha` reproduziu 14 `ImportError` no import de `DONO_DO_FIO`. [Log](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/c13-validacao.txt:1400)
- **C:** omitir `_com_porta_do_tipo` reproduziu 3 `NameError`. [Log](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/c13-validacao.txt:1355)
- **D:** apagar `_cels={}` da carga sintética reproduziu o `AttributeError`. [Log](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/c13-validacao.txt:1680)
- **E:** retirar `item=item` fez as duas funções lerem o último item do laço. [Log](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/c13-validacao.txt:1699)

As asserções ficaram como na c12. O drawer já esperava `Vínculo da escala` onde antes esperava `[]`. No OS6, alinhei o import da tabela ao da retenção para que ambos os caminhos lessem a mesma substituição de teste. [r.md](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/r.md:17) [nao verificado]

Dos oito módulos, quatro passaram completos e quatro tiveram erros de importação do Django. A matriz isolada passou seus 16 testes. A entrega soma cinco arquivos de teste, o relatório com os comandos e o log. [r.md](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/r.md:7) · [Comandos](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-192108/app/r.md:19) [nao verificado]

C13-FIM: arquivos=7 classes_curadas=5/5 modulos_verdes=4/8 ruff=n

## 03/12 21:01 · sessao 30a1b19537c4 · CUSTO-DE-COORDENACAO-B3-POR-EFEITO · censo · origem=Code

O pouso c9 do Resolver foi recusado porque o B3 seguia armado por `DESENHO`. Há marcas escritas de lei nova, `!` e lei existente, mas nenhuma classifica de forma inequívoca cada pergunta de um B3 com achados mistos. `app/docs/RELATO.md:20` `app/docs/RELATO.md:27` `app/docs/RELATO.md:28` `bin/disjuntor.py:1491` `bin/disjuntor.py:1902`

## CENSO
leitores:
- **Decisão de soltura.** `decide_b3` avalia cada obra armada. `_aprovacao_que_solta` é um nome que ficou nos comentários. O caminho executado é `_candidata_solta` → `_prova_solta` → `_solta_vale`. A candidatura exige reprovações ativas classificadas como `ACHADO` de opus e um verificador final opus independente da mesma obra, aberto depois da última reprovação, com aprovação posterior e `ERRO-BOBO` no handback. `bin/disjuntor.py:1397` `bin/disjuntor.py:1424` `bin/disjuntor.py:1461` `bin/disjuntor.py:1481` `bin/disjuntor.py:1502` `bin/disjuntor.py:1520`
- **Handback.** `_reprovacoes_finais` lê os transcripts e o papel do agente. `_veredito_e_obra` confirma a abertura de leitura final e lê `APROVADO` ou `REPROVADO` no `SubagentHandback`. `_selo_do_handback` tira modelo e horário do registro e extrai o OID inteiro da árvore aprovada de `ERRO-BOBO <obra>: <motivo> arvore=...`, reconhecido por `linhas_libera_b3`. Na reprovação, só a forma válida de `ACHADO` fornece árvore ao selo. O campo `lei=` de `DESENHO` fica sem interpretação. `bin/disjuntor.py:674` `bin/disjuntor.py:681` `bin/disjuntor.py:702` `bin/disjuntor.py:723` `bin/disjuntor.py:934` `bin/disjuntor.py:1299`
- **Topo do RELATO e rearme.** `_topo_consistente` usa os bytes da leitura estável e delega o recorte a `_bloco_do_topo` → `_topo`, que devolve duas linhas úteis além da faixa de censo. Na soltura pelo topo, `decide_b3` usa `linhas_libera_b3` e aceita `DESENHO <obra>` com lei da lista, pergunta com texto e referência válida, fora da fotografia do disparo, com mtime suficiente e ainda sem consumo. Para o turno, o Stop lê `PAREI: !` pela primeira linha útil. `RESPONDIDA por REARMA B3` é terminal para o alarme e deixa de iniciar por `PAREI:` para o Stop. A decisão do B3 consulta `rearmado` no estado persistido. `bin/disjuntor.py:797` `bin/disjuntor.py:833` `bin/disjuntor.py:1368` `bin/disjuntor.py:1378` `bin/disjuntor.py:1422` `bin/hook_stop_fila1.py:462` `bin/hook_stop_fila1.py:500` `bin/hook_stop_fila1.py:516` `bin/hook_stop_fila1.py:1680` `bin/alarme_sessao_ociosa.py:138`
- **Árvore do pouso.** `_difere_da_solta` compara árvores fora de `app/docs/`. `_reprovada_veta` usa a comparação na prova da soltura. `merge_obra` usa a mesma função sobre a árvore do índice, devolve `3` se houver diferença e `4` se a comparação ficar indeterminada. Depois revalida o vínculo e o estado. `bin/disjuntor.py:1010` `bin/disjuntor.py:1079` `bin/disjuntor.py:1909` `bin/disjuntor.py:1930`
- **Chamadores e recados.** `bin/hooks.sh` instala o `commit-msg` que delega a `bin/commit_msg.sh`. Este passa o `git write-tree` a `--merge-obra` → `merge_obra` → `estado_b3` → `julga_b3` → `decide_b3`. O `PreToolUse` chama `julga_b3` antes de commit, na abertura de verificador final com obra e na de verificador Codex com obra. O Stop chama `julga_b3` e publica o aviso. `_B3_COMO_SOLTA` é o texto usado por `guarda_chave`, pelo aviso de disparo e por `mensagem_b3`, chamada no Stop e nas recusas por obra parada. `bin/hooks.sh:75` `bin/commit_msg.sh:20` `bin/commit_msg.sh:39` `bin/disjuntor.py:3657` `bin/disjuntor.py:1587` `bin/disjuntor.py:1551` `.claude/settings.json:9` `.claude/settings.json:68` `bin/disjuntor.py:3081` `bin/disjuntor.py:3095` `bin/disjuntor.py:3112` `bin/hook_stop_fila1.py:1625` `bin/hook_stop_fila1.py:1857` `bin/disjuntor.py:244` `bin/disjuntor.py:1392` `bin/disjuntor.py:1902` `bin/disjuntor.py:2072`
- **Selos existentes.** `test_disjuntor.sh` cobre disparo, aviso no Stop, rejeição de linha inválida ou fora da janela, consumo único, aprovação após `ACHADO` e recusa da árvore reprovada. `test_b3_solta_sozinho.sh` cobre `DESENHO` ainda armado, identidade e independência do verificador, recado, comparação pela árvore do índice e rearme que marca `RESPONDIDA`. Os vizinhos cobrem aviso de borda, `lei:` versus `!` no Stop e o recibo `APROVA-DIFF`. Resultado de execução [nao verificado]. `bin/tests/test_disjuntor.sh:357` `bin/tests/test_disjuntor.sh:374` `bin/tests/test_disjuntor.sh:397` `bin/tests/test_disjuntor.sh:422` `bin/tests/test_disjuntor.sh:755` `bin/tests/test_b3_solta_sozinho.sh:143` `bin/tests/test_b3_solta_sozinho.sh:163` `bin/tests/test_b3_solta_sozinho.sh:179` `bin/tests/test_b3_solta_sozinho.sh:249` `bin/tests/test_b3_solta_sozinho.sh:292` `bin/tests/test_b3_solta_sozinho.sh:396` `bin/tests/test_hook_stop_borda.sh:244` `bin/tests/test_hook_parei_so_lei.sh:54` `bin/tests/test_wrapper2_lista_fechada.sh:118`
escritores:
- A sessão registra a `PERGUNTA DE DESENHO` com números e, quando chega a resposta, registra `RESPONDIDA por <aval/hora>`. A autoria da linha de liberação `DESENHO <obra>` é regra de conduta. No Resolver, o aval de 19:05 mandou gravar a linha literal, presente no topo da cópia. `.claude/skills/paradas-e-avais/SKILL.md:20` `.claude/skills/paradas-e-avais/SKILL.md:42` `app/docs/RELATO.md:27` `app/docs/PROMPTS.md:3438` `app/docs/RELATO.md:4`
- O verificador final escreve `APROVADO` ou `REPROVADO` e, nos casos de desenho, `CLASSE-REPROVACAO: DESENHO lei=...`. O opus final independente escreve `ERRO-BOBO ... arvore=...` ao aprovar a volta curada de um `ACHADO`. O recibo de outra guarda, `APROVA-DIFF ... guardado=...`, é gravado pelo opus final em `logs/<OBRA>/final/` para merge de `bin/` ou migrations. `.claude/agents/verificador.md:18` `.claude/agents/verificador.md:20` `.claude/agents/verificador.md:21` `.claude/skills/codex-e-agentes/SKILL.md:29` `bin/disjuntor.py:2029`
- `decide_b3` grava disparo, fotografia, consumo e soltura em `disjuntor_estado.json` via `_com_estado`. Na soltura automática grava `arvore_solta` e `reps_solta`. A linha manual de `DESENHO` limpa esses campos. O rearme grava `rearmado`, desarma e limpa o vínculo. Depois de persistir, `_responde_parei_b3` grava `RESPONDIDA por REARMA B3` no `PAREI` correspondente e o rearme deixa trilha. `bin/disjuntor.py:129` `bin/disjuntor.py:351` `bin/disjuntor.py:901` `bin/disjuntor.py:1386` `bin/disjuntor.py:1406` `bin/disjuntor.py:1433` `bin/disjuntor.py:1461` `bin/disjuntor.py:1635` `bin/disjuntor.py:1675` `bin/disjuntor.py:1683` `app/core/esteira_vigia.py:915`
decisoes:
- **1. Marcas escritas.** `lei:` indica lei faltante, predicado novo ou candidatas em conflito, como o juiz novo de RAZAO-DA-SOBRA. `PAREI: !` registra uma parada excepcional, como o pedido explícito de `!` do FERIADO-L097. `DECIDIDO PELA LEI` registra aplicação de lei escrita, como V2/O44 nos achados do Resolver. `lei=` só referencia a lei ou o conflito. As marcas coexistem em registros mistos. O Resolver tem uma pergunta de desenho e uma pergunta de lei sob o mesmo aval, além de um `PAREI: ! B3` que registra a recusa do pouso. Há também `RESPONDIDA por ver2`, de modo que o prefixo sozinho não prova aval. Nenhuma dessas marcas, por si, classifica a pergunta exata que armou o B3. `CLAUDE.md:170` `CLAUDE.md:176` `CLAUDE.md:182` `.claude/agents/verificador.md:20` `app/docs/RELATO.md:20` `app/docs/RELATO.md:27` `app/docs/RELATO.md:28` `app/docs/RELATO.md:947` `app/docs/RELATO.md:962` `app/docs/RELATO.md:1078` `app/docs/PROMPTS.md:3421`
- **2. Recusa do pouso c9.** O RELATO registra o despacho às 19:01, a recusa às 19:02 e o arquivamento do `rc 3` da tentativa das 19:01. A guarda foi `B3_PARADA` em `merge_obra`. A c2 reprovou por `DESENHO`, o `final_c9` aprovou sem `ERRO-BOBO` e faltava `DESENHO RESOLVER-PASSA-NA-FRENTE` na janela aceita. O hook imprimiu o `rc 3` do juiz e saiu com `1`. O anexo das 19:05:23 mostra o relançamento com aviso sobre a árvore certificada, `B3-MERGE livre` e merge `a103bd362`. O RELATO registra árvore lida pelo final `8f87ad80c` e árvore certificada `8d8d0571d`. A equivalência fora de `app/docs/` entre a árvore aprovada e a que pousou, e o log bruto da recusa inicial, ficam [nao verificado]. `app/docs/RELATO.md:20` `app/docs/RELATO.md:213` `app/docs/RELATO.md:251` `app/docs/RELATO.md:254` `app/docs/RELATO.md:258` `bin/commit_msg.sh:39` `bin/commit_msg.sh:41` `bin/disjuntor.py:1491` `bin/disjuntor.py:1900` `bin/disjuntor.py:1946`
- **3. Encaixe proposto.** Na mesma observação de `_topo_consistente`, ampliar o recorte de `_topo` para expor a resposta vinculada à pergunta e ao aval. A resposta do Resolver está na linha 27, fora da janela atual, que pega as linhas 3 e 4. No mesmo `_selo_do_handback`, ler a árvore explicitamente atestada pelo opus final para aprovação após `DESENHO`. Hoje a árvore aprovada só é extraída do `ERRO-BOBO`. Juntar os dois sinais em `decide_b3`/`_candidata_solta`, reutilizar a prova Git e a revalidação no merge com o alcance de `DESENHO` explícito, pois `_solta_vale` hoje exige árvores de `ACHADO` ativo. A linha manual validada por `linhas_libera_b3` entra como requisito adicional para lei nova ou `!`. Os três selos pedidos são resposta com aprovação que solta, falta de aprovação que segura e lei nova que exige a linha. Primeiro efeito real da cura [nao verificado]. `bin/hook_stop_fila1.py:516` `bin/disjuntor.py:833` `bin/disjuntor.py:690` `bin/disjuntor.py:1398` `bin/disjuntor.py:1422` `bin/disjuntor.py:1461` `bin/disjuntor.py:1481` `bin/disjuntor.py:1093` `bin/disjuntor.py:1912` `app/docs/RELATO.md:3` `app/docs/RELATO.md:4` `app/docs/RELATO.md:27` `app/docs/BACKLOG.md:2345`
perguntas de lei:
- Qual marca vinculada à pergunta e ao aval deve decidir se a linha `DESENHO` continua obrigatória quando a mesma reprovação reúne achados decididos por lei existente e um achado que pede lei nova ou `!`? `app/docs/RELATO.md:27` `app/docs/RELATO.md:28` `app/docs/RELATO.md:14506`

## 03/12 21:00 · sessao a79b661617a7 · - · - · origem=Ronald (tmux)

O B3 atual lê `DESENHO <obra>` no RELATO ou uma aprovação independente da cura de `ACHADO` no handback. `RESPONDIDA por` ainda não autoriza soltura. O rc 3 de RESOLVER foi registrado como B3 armado por DESENHO. `bin/disjuntor.py:1398`, `bin/disjuntor.py:1422`, `bin/disjuntor.py:1900`, `app/docs/RELATO.md:20`.

## CENSO
leitores:
- `_aprovacao_que_solta` é uma referência antiga. Os executáveis são `_candidata_solta` e `_prova_solta`, chamados por `decide_b3`. A candidatura exige todas as reprovações ativas `ACHADO`, mais outro opus final da mesma obra, aberto depois da última reprovação, sem reprovação própria e com `APROVADO` mais `ERRO-BOBO ... arvore=`. A prova roda entre duas transações e compartilha `_solta_vale` com o merge. `bin/disjuntor.py:20`, `bin/disjuntor.py:1424`, `bin/disjuntor.py:1481`, `bin/disjuntor.py:1520`, `bin/disjuntor.py:1461`, `bin/disjuntor.py:1930`.
- `_reprovacoes_finais` chama `_veredito_e_obra`, que lê o `SubagentHandback` e chama `_selo_do_handback`. O selo usa modelo e relógio do registro. Para `APROVADO`, extrai árvore quando encontra `ERRO-BOBO` válido. `linhas_libera_b3` reconhece também `DESENHO` com lei do catálogo e pergunta com referência válida. No topo, `decide_b3` aceita apenas `DESENHO` posterior ao disparo e ainda não consumido. `bin/disjuntor.py:934`, `bin/disjuntor.py:702`, `bin/disjuntor.py:723`, `bin/disjuntor.py:674`, `bin/disjuntor.py:797`, `bin/disjuntor.py:1422`.
- `_topo_consistente` usa uma fotografia estável dos bytes do RELATO e delega o recorte de duas linhas úteis a `hook_stop_fila1._bloco_do_topo` e `_topo`. Para o Stop, `_linha_do_topo` fornece a primeira linha a `_parei_do_em_curso`, que exige `PAREI:` com `!`. O alarme usa `_ESTADO_TERMINAL` para ignorar o PAREI citado numa `RESPONDIDA`. A decisão do B3 lê o campo de estado `rearmado`. `bin/disjuntor.py:833`, `bin/hook_stop_fila1.py:500`, `bin/hook_stop_fila1.py:516`, `bin/hook_stop_fila1.py:462`, `bin/hook_stop_fila1.py:1680`, `bin/hook_stop_fila1.py:65`, `bin/alarme_sessao_ociosa.py:141`, `bin/disjuntor.py:1368`.
- `_difere_da_solta` compara árvores fora de `app/docs/`. Seus chamadores são `_reprovada_veta`, na prova, e `merge_obra`, na comparação com `git write-tree` do commit. `_B3_COMO_SOLTA` compõe recados de guarda, disparo e `mensagem_b3`. `bin/disjuntor.py:1010`, `bin/disjuntor.py:1082`, `bin/disjuntor.py:1912`, `bin/commit_msg.sh:20`, `bin/disjuntor.py:2072`, `bin/disjuntor.py:244`, `bin/disjuntor.py:1392`, `bin/disjuntor.py:2084`.
- `hooks.sh` instala o wrapper de `commit-msg`, que delega a `commit_msg.sh`. `--merge-obra` encaminha a árvore do índice e consulta `estado_b3` e `estados_b3`, que passam por `julga_b3` e `decide_b3`. `PreToolUse` varre antes de commit, de abertura de Codex verificador e de Agent verificador final. O Stop chama `julga_b3` e coleta o recado como aviso. `bin/hooks.sh:75`, `bin/commit_msg.sh:39`, `bin/disjuntor.py:3657`, `bin/disjuntor.py:1900`, `bin/disjuntor.py:1937`, `bin/disjuntor.py:1551`, `.claude/settings.json:68`, `bin/disjuntor.py:3081`, `bin/disjuntor.py:3095`, `bin/disjuntor.py:3112`, `.claude/settings.json:9`, `bin/hook_stop_fila1.py:1625`, `bin/hook_stop_fila1.py:1857`.
- Selos conferidos por leitura. `test_disjuntor.sh` cobre a transição, sintaxe e fotografia do topo. `test_b3_solta_sozinho.sh` cobre `ACHADO`, `DESENHO`, independência, árvore do índice e `REARMA`. Os vizinhos cobrem aviso no Stop, distinção entre `lei:` e `!` para o turno e porta do merge de mão única. `bin/tests/test_disjuntor.sh:338`, `bin/tests/test_disjuntor.sh:755`, `bin/tests/test_disjuntor.sh:1031`, `bin/tests/test_b3_solta_sozinho.sh:131`, `bin/tests/test_b3_solta_sozinho.sh:143`, `bin/tests/test_b3_solta_sozinho.sh:179`, `bin/tests/test_b3_solta_sozinho.sh:292`, `bin/tests/test_b3_solta_sozinho.sh:396`, `bin/tests/test_hook_stop_borda.sh:244`, `bin/tests/test_hook_parei_so_lei.sh:54`, `bin/tests/test_mao_unica.sh:153`.
escritores:
- A sessão leva a pergunta ao RELATO e registra `RESPONDIDA por <aval/hora>`, baixando a respondida no histórico. A linha `DESENHO <obra>` é reservada ao autor do aval por conduta. `_responde_parei_b3` também grava `RESPONDIDA por REARMA B3`, após `_rearma_sob` persistir o rearme, e registra `REARMA` na trilha. `.claude/skills/paradas-e-avais/SKILL.md:20`, `.claude/skills/paradas-e-avais/SKILL.md:41`, `app/docs/RELATO.md:27`, `bin/disjuntor.py:1635`, `bin/disjuntor.py:1675`, `bin/disjuntor.py:1687`.
- O verificador final escreve `CLASSE-REPROVACAO: DESENHO lei=` no laudo e entrega seu veredito por handback. O opus final independente escreve `ERRO-BOBO ... arvore=` ao aprovar cura de ACHADO. `APROVA-DIFF` para caminho guardado é um recibo separado escrito pelo opus final em `logs/<OBRA>/final/`. `.claude/agents/verificador.md:18`, `.claude/agents/verificador.md:19`, `bin/disjuntor.py:723`, `bin/disjuntor.py:1955`.
decisoes:
- A convenção escrita é `lei:` para falta de lei, predicado novo ou leis candidatas, `PAREI: !` para trava que exige aval, e `DECIDIDO PELA LEI` quando uma lei existente responde. Há exemplos nas linhas de RAZAO, ABONO e RESOLVER. O `lei=` de `CLASSE-REPROVACAO: DESENHO` cobre tanto falta de lei quanto disputa ou mudança de desenho pela lei citada. A presença das marcas explícitas distingue casos, mas `RESPONDIDA` sozinha não faz a classificação. `CLAUDE.md:170`, `CLAUDE.md:176`, `CLAUDE.md:182`, `app/docs/RELATO.md:5`, `app/docs/RELATO.md:1325`, `app/docs/RELATO.md:27`, `app/docs/RELATO.md:1309`, `.claude/agents/verificador.md:20`.
- Em RESOLVER, o RELATO registra despacho às 19:01, recusa B3 rc 3 com a obra armada por DESENHO e final c9 `APROVADO` sem `ERRO-BOBO`, e novo pouso após o aval. Isso corresponde à guarda `B3_PARADA` de `merge_obra`, cujo rc 3 é reportado por `commit_msg.sh`, que sai 1. O anexo das 19:05 mostra `B3-MERGE livre`, produzido pela saída rc 0. O conteúdo do log arquivado do primeiro pouso é [nao verificado]. `app/docs/RELATO.md:20`, `app/docs/RELATO.md:251`, `app/docs/RELATO.md:254`, `app/docs/RELATO.md:258`, `bin/disjuntor.py:1900`, `bin/disjuntor.py:1946`, `bin/commit_msg.sh:41`.
- Encaixe proposto no `decide_b3`, entre a fotografia e as candidaturas já existentes. É preciso ler a resposta na mesma fotografia e no mesmo reconhecedor de topo, pois as respostas reais de RESOLVER e OS6 já desceram além das duas linhas úteis. `_selo_do_handback` deve transportar a árvore da aprovação DESENHO pelo mesmo handback, pois hoje `APROVADO` sem `ERRO-BOBO` deixa a árvore vazia. A candidatura e a prova precisam acomodar DESENHO, porque hoje a prova exige árvores de reprovações ativas `ACHADO`. A soltura pode então persistir o vínculo da aprovação no mesmo mecanismo de duas transações e deixar a comparação final com `_difere_da_solta`. `app/docs/RELATO.md:3`, `app/docs/RELATO.md:27`, `app/docs/RELATO.md:29`, `bin/disjuntor.py:857`, `bin/disjuntor.py:690`, `bin/disjuntor.py:1093`, `bin/disjuntor.py:1321`, `bin/disjuntor.py:1398`, `bin/disjuntor.py:1409`, `bin/disjuntor.py:1461`, `bin/disjuntor.py:1912`.
perguntas de lei:
- nenhuma

## 03/12 21:00 · sessao c5b8fb2e648f · - · - · origem=Ronald (tmux)

A cópia registra `lei:`, `PAREI: !` e `DECIDIDO PELA LEI`, mas o texto do B3 não vincula essas marcas inequivocamente à pergunta inteira. `CLASSE-REPROVACAO: DESENHO lei=` cobre mudança de padrão, falta de lei e disputa de autoridade. `RESPONDIDA por` também aparece em respostas do verificador e em rearmes administrativos. CLAUDE.md:170, CLAUDE.md:176, CLAUDE.md:179, .claude/agents/verificador.md:20, app/docs/RELATO.md:27, app/docs/RELATO.md:28, app/docs/RELATO.md:962, app/docs/RELATO.md:1078, app/docs/RELATO.md:14504, app/docs/RELATO.md:14506, bin/disjuntor.py:1635.

- A sessão publica a pergunta com números e registra `RESPONDIDA por <aval/hora>`. A linha `DESENHO <obra>` exige autorização pela conduta. O comando de liberação do RESOLVER manda registrar a linha literal que consta no topo. .claude/skills/paradas-e-avais/SKILL.md:20, .claude/skills/paradas-e-avais/SKILL.md:42, app/docs/PROMPTS.md:3438, app/docs/RELATO.md:4.
- `rearma_b3` e `_rearma_sob` alteram o estado, e `_responde_parei_b3` marca o `PAREI: ! <obra> B3` como `RESPONDIDA por REARMA B3` após a gravação do estado. bin/disjuntor.py:1623, bin/disjuntor.py:1635, bin/disjuntor.py:1655, bin/disjuntor.py:1675, bin/disjuntor.py:1683.
- O verificador final escreve o veredito e `CLASSE-REPROVACAO: DESENHO lei=`. Só o opus final independente que aprova a cura de ACHADO escreve `ERRO-BOBO <obra>` com `arvore=`. A primeira linha `APROVADO` sozinha não fornece árvore ao leitor. .claude/agents/verificador.md:18, .claude/agents/verificador.md:20, .claude/agents/verificador.md:21, bin/disjuntor.py:690, bin/disjuntor.py:723.
- O rc 3 das 19:01 consta no RELATO; a recusa do B3 com a obra armada está em `merge_obra`, comunicada por `commit_msg.sh`. O histórico distingue árvore lida pelo opus `8f87ad80c` e árvore certificada `8d8d0571d`. O anexo só mostra o relançamento após a linha `DESENHO`; APROVA na árvore efetiva e equivalência fora de `app/docs/` ficam [nao verificado]. app/docs/RELATO.md:20, app/docs/RELATO.md:213, app/docs/RELATO.md:254, bin/commit_msg.sh:39, bin/commit_msg.sh:41, bin/disjuntor.py:1900.
- Proposta: usar a mesma observação consistente do RELATO, ampliando nela o recorte tipado para captar a resposta por obra sem alterar a janela de duas linhas do Stop. Na mesma leitura de handback, obter a árvore aprovada do verificador final e alimentar a prova em duas transações. A prova atual exige ocorrência ACHADO ativa e não aceita a classe DESENHO como entrada sem mudança de contrato. bin/disjuntor.py:833, bin/hook_stop_fila1.py:500, bin/disjuntor.py:674, bin/disjuntor.py:1085, bin/disjuntor.py:1398, bin/disjuntor.py:1461, bin/disjuntor.py:1481, bin/disjuntor.py:1912.

Pergunta de lei: qual marca escrita e vinculada à pergunta inteira autoriza tratar uma `RESPONDIDA por` como solução por lei existente, quando `PAREI: ! B3` registra só a trava ou quando a mesma pergunta contém itens de lei nova ou `!`? app/docs/RELATO.md:20, app/docs/RELATO.md:27, app/docs/RELATO.md:28, app/docs/RELATO.md:14504, app/docs/RELATO.md:14506.

## 03/12 21:00 · sessao c4f6be224ff9 · - · - · origem=Ronald (tmux)

- O `rc 3` das 19:01 veio de `merge_obra` ao encontrar `B3_PARADA`. O `commit_msg.sh` imprime esse código e retorna `1`. O censo do ocorrido registra reprovação DESENHO na c2, aprovação na c9 sem `ERRO-BOBO` e ausência da linha `DESENHO` na tentativa inicial. O trecho raspado de 19:05:23 mostra o relançamento liberado. O log bruto da recusa está [nao verificado]. `bin/disjuntor.py:1897`, `bin/disjuntor.py:1902`, `bin/commit_msg.sh:39`, `bin/commit_msg.sh:41`, `app/docs/RELATO.md:20`, `app/docs/RELATO.md:254`, `app/docs/RELATO.md:258`.
- Os selos cobrem disparo e aviso no Stop, aceitação e consumo do `DESENHO` no topo, soltura por aprovação após `ACHADO`, e veto à árvore errada. Os vizinhos cobrem independência do opus, exigência atual de `DESENHO`, árvore do índice, `REARMA`/`RESPONDIDA`, aviso de borda e mão dupla. `bin/tests/test_disjuntor.sh:354`, `bin/tests/test_disjuntor.sh:374`, `bin/tests/test_disjuntor.sh:387`, `bin/tests/test_disjuntor.sh:422`, `bin/tests/test_b3_solta_sozinho.sh:142`, `bin/tests/test_b3_solta_sozinho.sh:162`, `bin/tests/test_b3_solta_sozinho.sh:248`, `bin/tests/test_b3_solta_sozinho.sh:291`, `bin/tests/test_b3_solta_sozinho.sh:395`, `bin/tests/test_hook_stop_borda.sh:244`, `bin/tests/test_mao_unica.sh:153`.
- As marcas escritas são `lei:` para pergunta de lei e `PAREI: !` para pedido de `!`. `DECIDIDO PELA LEI` identifica a aplicação de regra escrita. O próprio RESOLVER tem uma pergunta de desenho decidida por lei e uma pergunta de lei separada para o achado 3, sob o mesmo aval. A classificação `lei=` cobre situações distintas e o parser atual descarta esse campo. `CLAUDE.md:170`, `CLAUDE.md:176`, `CLAUDE.md:179`, `app/docs/RELATO.md:5`, `app/docs/RELATO.md:27`, `app/docs/RELATO.md:28`, `app/docs/RELATO.md:962`, `app/docs/PROMPTS.md:3421`, `.claude/agents/verificador.md:20`, `bin/disjuntor.py:685`.
- Reusar o recorte e a fotografia do topo, ampliando a saída para a resposta associada, pois a janela atual de duas linhas úteis fica antes da marca do RESOLVER. Reusar o parser de handback e a transição de `decide_b3`, ampliando a leitura para o OID da aprovação DESENHO. `_aprovacao_que_solta` só figura em comentários. A implementação usa `_candidata_solta`, `_prova_solta` e `_solta_vale`. A prova atual exige árvores de reprovações ACHADO, então o alcance DESENHO precisa de tratamento no mesmo predicado, com a árvore final conferida via `_difere_da_solta`. `bin/hook_stop_fila1.py:500`, `bin/disjuntor.py:833`, `app/docs/RELATO.md:3`, `app/docs/RELATO.md:4`, `app/docs/RELATO.md:27`, `bin/disjuntor.py:690`, `bin/disjuntor.py:1398`, `bin/disjuntor.py:1424`, `bin/disjuntor.py:1481`, `bin/disjuntor.py:1520`, `bin/disjuntor.py:1085`, `bin/disjuntor.py:1912`.

## 03/12 20:55 · sessao 5624916980e3 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

**Cinco classes da obra.** A c12 introduziu quatro classes, que somam 20 ocorrências. A quinta veio da c6 e reapareceu na árvore recomposta da c11. A comparação estática usa a base `a4ec1e447` e a ref local `main` em `01ce3611a`. Resultado dos mesmos testes na main viva [nao verificado]. `app/folha/retrato_folha.py:1087` · `app/folha/retrato_folha.py:1120` · `app/folha/portas_retencao.py:97` · `app/chamados/services/tarefa_do_dia.py:780` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:175`

### 1. Classes dos 21 registros

| Classe | Testes e ocorrências | Exceção e origem | [nao verificado]
|---|---|---|
| A — 2 | `test_M6_ausencia_publica_acao_e_folha_da_link` e `test_RED_drawer_da_folha_nao_publica_validar_para_residual_decidir`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:597` · `app/chamados/tests/test_e3_r3_c14_sem_banco.py:114` | `NameError: _link_da_tarefa`. `app/folha/retrato_folha.py:1120` |
| B — 14 | `test_acoes_da_porta_chegam_a_folha_com_link` (`validar`, `decidir_ausencia`, `resolver_dia`), `test_o_que_segura_tambem_transporta_o_dia_ao_link` e `MatrizV8Test`: R1, R4, R5, R9, R12 (3 subtestes), R13 (2 subtestes) e R14. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:882` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:33` · `app/chamados/tests/test_e3_portas_tarefa.py:519,558,570,617,660,682,714` | `ImportError: cannot import name 'DONO_DO_FIO'`. `app/folha/portas_retencao.py:97` |
| C — 3 | `test_retrato_grava_as_acoes_da_folha_e_reabre_suas_telas`, `test_link_de_ausencia_da_folha_pede_so_decisao` e `test_dia_do_turno_atravessa_porta_folha_e_href`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:935` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:325` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:56` | `NameError: _com_porta_do_tipo`. `app/folha/retrato_folha.py:1087` |
| D — 1 | `test_pedido_da_competencia_corrente_le_c6_e_d4_em_um_lote_sem_calendario`. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:326` | `AttributeError: 'types.SimpleNamespace' object has no attribute '_cels'`. `app/chamados/services/tarefa_do_dia.py:780` |
| E — 1 | `test_ruff_zero`. `app/core/tests/test_contract_esmeril.py:24` | `AssertionError: 1 != 0`, causado pelo Ruff `B023` na captura de `item`. `app/folha/tests/test_os6_fio_unico_sem_banco.py:175` |

### 2. Origem no diff e sítio da cura

- **A — c12.** O diff troca a montagem do link dentro de `portas_da_linha` por `+ link = _link_da_tarefa(nome, chave, dia_do_turno=dia)`. A função existe no módulo real. O carregador por AST compila uma função por vez e deixou a auxiliar fora tanto de `portas_retrato()` quanto da montagem própria do M6. Carregar as auxiliares reais no mesmo namespace e fazer o M6 usar o apoio compartilhado. Preservar `?somente_decisao=1` e o rótulo `Decidir no fio`. `app/folha/retrato_folha.py:1026` · `app/folha/retrato_folha.py:1120` · `app/chamados/tests/e4_apoio.py:15` · `app/chamados/tests/e3_portas_apoio.py:111` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:590` · `app/chamados/tests/test_e3_r3_c14_sem_banco.py:115`
- **B — c12.** Em `publicacao_da_retencao`, o diff troca o mapa local `{'admin': 'admin', 'colab': 'colaborador', 'chamado': 'admin'}` por `+ from folha.retrato_folha import DONO_DO_FIO, FIO_GRAVADO_DO_CARTORIO, PORTA_DA_ACAO`. O módulo substituto em `leitores()` só expõe `portas_da_linha`. Usar o módulo real nesse ponto ou expor nele os símbolos reais, incluindo `_link_da_tarefa`, que `_destinos_publicados` também passou a importar. A assinatura de `publicacao_da_retencao` é a mesma. O anexo registra a quebra antes das asserções de fio, rota, data e `nao_sei`. `app/folha/portas_retencao.py:94` · `app/folha/portas_retencao.py:187` · `app/chamados/tests/e3_v8_apoio.py:74` · `app/folha/fora_da_folha.py:283`
- **C — c12.** No ramo `tarefas_retencao`, o diff troca o retorno direto dos links filtrados por um retorno condicional e acrescenta `+ return _com_porta_do_tipo(linha, botoes, {porta['href'] for _, porta in portas})`. É outro `NameError` do mesmo carregador de A. Carregar `_com_porta_do_tipo` junto de `_link_da_tarefa` em `portas_retrato()`. As três caracterizações continuam cobrando a reabertura das telas, `somente_decisao=1` e as datas do turno. `app/folha/retrato_folha.py:1050` · `app/folha/retrato_folha.py:1087` · `app/chamados/tests/e3_portas_apoio.py:120` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:936` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:57` · `app/chamados/tests/test_e3_r3_c11_sem_banco.py:326`
- **D — c6 (`1dc8144de`), presente no diff da base para a c11.** `a4ec1e447..e59edfec3` troca `- return self._tarefas[cid][dia]` pelo bloco que acrescenta `+ celula = self._cels.get(cid, {}).get(dia)`. A `main` local ainda tem o retorno direto em `01ce3611a:app/chamados/services/tarefa_do_dia.py:774`. A carga real inicializa `_cels` na classe-base. A cura é acrescentar `_cels={}` ao `SimpleNamespace` desse teste, como no teste vizinho. Preservar a expectativa dos três pares fio/ação e as verificações de lote sem calendário. `app/chamados/services/tarefa_do_dia.py:544` · `app/chamados/services/tarefa_do_dia.py:780` · `app/ponto/turnos.py:3071` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:307` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:328` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:356`
- **E — c12.** O diff acrescenta, dentro do `for`, `+ fonte = modulo('folha.fora_da_folha', fora_da_folha=lambda *a, **kw: {'itens': [item]}, ...)`. O defeito está na função do dublê. Vincular o valor da iteração com `lambda *a, item=item, **kw: {'itens': [item]}`. O contrato do Ruff continua exigindo retorno zero. `app/folha/tests/test_os6_fio_unico_sem_banco.py:171` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:175` · `app/core/tests/test_contract_esmeril.py:22`

**Asserção que mudou com o contrato.** A c12 já atualizou a caracterização do drawer de `por_cid[3] == []` para um botão `Vínculo da escala` com `reverse('colaboradores:painel_vinculo', args=[3])`, para `dono='ninguem'` e `tipo='escala'`. Esse teste está fora dos 21 registros. Entre os 21, as curas indicadas são nos apoios, nos dublês e no código do teste que disparou o Ruff. Falhas adicionais de asserção depois dessas curas [nao verificado]. `app/folha/tests/test_retrato_folha_drawer.py:64` · `app/folha/tests/test_retrato_folha_drawer.py:137` · `app/folha/retrato_folha.py:1089` · `app/chamados/tests/e3_portas_apoio.py:120` · `app/chamados/tests/e3_v8_apoio.py:74` · `app/chamados/tests/test_e3_r3_c5_sem_banco.py:307` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:175`

TRI-C12: classes=5 obra=5 pre_existente=0 cura=app/chamados/tests/e3_portas_apoio.py:111;app/chamados/tests/test_e3_degrau_dono_e_porta.py:590;app/chamados/tests/e3_v8_apoio.py:74;app/chamados/tests/test_e3_r3_c5_sem_banco.py:307;app/folha/tests/test_os6_fio_unico_sem_banco.py:175

## 03/12 20:49 · sessao b79e3af0ebf4 · ESCALA-NAO-DESCREVE · construtor · origem=Code

Apliquei as sete curas da c4 na cópia. Os sete casos da triagem passaram em memória. Ao todo, passaram **127 testes distintos**: 64 selos e vizinhos, 60 de cadastro futuro e 3 da troca à meia-noite. O Ruff 0.17.4 passou com o `ruff.toml` da cópia. [core/tests/test_medida_turno_do_par.py:568] [ponto/tests/test_cadastro_futuro_c5b.py:148] [colaboradores/tests/test_feriado_matriz_p1.py:195] [ruff.toml:1] [nao verificado]

| Cura | Contraexemplo | Quem mais lê |
|---|---|---|
| **Âncora P1** | A âncora agora encontra `hoje=hoje`. O mutante troca o despacho por `timezone.localdate()` e cai na asserção `MORDE` quando o relógio vira entre as duas edições. [colaboradores/tests/test_feriado_matriz_p1.py:67] [colaboradores/tests/test_feriado_matriz_p1.py:176] | O mesmo despacho recebe regeneração e reversão. [colaboradores/tests/test_feriado_matriz_p1.py:60] [ponto/portas/celula.py:405] |
| **Lista do relógio** | Retirei as duas entradas. Repor qualquer uma faz o selo acusar um teste já congelado. [core/tests/test_selo_teste_sem_relogio.py:72] [escala/tests/test_bug136_plano_em_lote_relavra.py:69] [escala/tests/test_torneira_folgas.py:37] | O placar conta as entradas da mesma lista. [../bin/placar_code.sh:458] | [nao verificado]
| **Vigência canônica** | O Plano usa `q_vinculo_cobre_a_data` com janela inclusiva e devolve um `QuerySet`. O teste novo dá RED na c3, que rejeita `fim`. Com o mutante que usa o primeiro dia no limite de `data_inicio`, a asserção cai porque o vínculo que começa no último dia deixa de entrar. [escala/alimentacao.py:219] [escala/views_plano_folgas.py:61] [escala/tests/test_contract_juiz_escala.py:355] | O seletor de postos e a grade leem a consulta mensal. A fase na tela e a consulta de colaboradores em operação usam a forma de um dia. [escala/views_plano_folgas.py:54] [escala/views_plano_folgas.py:72] [escala/services/fase_na_tela.py:161] [colaboradores/queries.py:64] | [nao verificado]
| **Linhas B1** | Registrei `1716` para `_so_a_data` e `762, 764, 770, 790, 861, 900, 946, 958` para `recalcular_fechamento_mes`. Repor os números da c3 derruba a igualdade exata. [core/tests/test_medida_turno_do_par.py:333] [core/tests/test_medida_turno_do_par.py:568] | O painel de estado também lê os sítios medidos. [../bin/turno_do_par_estado.py:54] |
| **CLASSIFICAR** | Registrei `plano_folgas_aplicar` e `plano_folgas_toggle` em `B2_menos_B1`. Omitir um deles derruba a igualdade com a publicação do censo. [core/tests/test_medida_turno_do_par.py:418] [core/tests/test_medida_turno_do_par.py:574] | O painel de estado publica a classificação do mesmo censo. [../bin/turno_do_par_estado.py:66] |
| **Prévia sem instanciar modelo** | A prévia passa `escala_geradora_id`, `trabalha` e `dna` ao juiz de minutos. Repor `CelulaDia(...)` faz o selo acusar uma construção fora da porta. Em memória, o dia com duas pausas deu 465 minutos e a folga deu zero. [escala/folgas.py:768] [escala/utils.py:2284] [ponto/tests/test_chokepoint_celula_gate.py:50] | A edição individual e o lote leem a mesma prévia. [escala/views_plano_folgas.py:156] [escala/views_plano_folgas.py:224] |
| **Registro D2** | A correção de folga declara `substitui_dono=False` para preservar o dono de uma futura sobreposta. O censo exige 14 chamadores e a declaração literal da folga. Remover o argumento matou o mutante pela asserção D2. [escala/folgas.py:447] [ponto/services/cadastro_futuro.py:28] [ponto/tests/test_cadastro_futuro_c5b.py:171] | Alterações de calendário e feriado usam o mesmo suplemento. [escala/folgas.py:719] [ponto/services/cadastro_futuro.py:88] |

O P1 rodou com dublês de relógio e persistência. O teste novo de vigência usou um dublê de `Q`. A suíte inteira e a integração Django com banco, incluindo BUG136, torneira e os casos do Plano de Folgas, ficaram [nao verificado]. A certificação cabe ao Code e ao opus verificador. [docs/LEIS.md:147] [escala/tests/test_bug136_plano_em_lote_relavra.py:70] [escala/tests/test_torneira_folgas.py:38] [escala/tests/test_folga_alcanca_o_dia.py:37] [nao verificado]

O brief também proíbe `git commit`. Mantive o diff na cópia e deixei a mensagem preparada. [docs/LEIS.md:147] [../CLAUDE.md:58] [nao verificado]

```text
ESCALA-NAO-DESCREVE c4: corrigir as sete falhas da triagem c3

Leis aplicadas: L-128 (docs/LEIS.md:150), vigência Q1 (docs/CORTES.md:435),
escritor único da folga (docs/CORTES.md:658) e D2 (ponto/services/cadastro_futuro.py:28).

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
LEI-AKITA: origem=escala/alimentacao.py:219 e escala/folgas.py:447 e :768, testemunha=ponto/portas/celula.py:698 e docs/CORTES.md:435 e :658, RED=colaboradores/tests/test_feriado_matriz_p1.py:202 + escala/tests/test_contract_juiz_escala.py:355 + ponto/tests/test_cadastro_futuro_c5b.py:148, quem-mais-le=escala/views_plano_folgas.py:54 e :72 e :156 e :224, juizes novos=0, padrao=escritor unico
```

C4-ESCALA: commit=nao-gerado curas=7 testes_rodados=127 [nao verificado]

## 03/12 20:47 · sessao e8d435c2b8eb · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

Resolvi o único conflito em [test_medida_turno_do_par.py:325](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/core/tests/test_medida_turno_do_par.py:325). Os 35 métodos de teste e suas asserções são idênticos aos dos dois pais. O conflito estava nos valores esperados pela comparação exata: a árvore recomposta tem as ocorrências do cartório nas linhas **1250 e 1407** e a do crédito parcial na linha **132**. [Asserção:571](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/core/tests/test_medida_turno_do_par.py:571) · [Cartório:1250](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1250) · [Cartório:1407](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1407) · [Crédito parcial:132](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/credito_parcial.py:132) [nao verificado]

**RED observado.** Recoloquei em memória os valores de cada pai. Com os da main, `[1236, 1393]` e `[77]`, e com os da obra, `[1249, 1406]` e `[132]`, a asserção falhou com `linhas mudaram: registrar no MESMO commit`. Com os valores recompostos, passou. A resolução preserva os testes existentes. [test_medida_turno_do_par.py:571](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/core/tests/test_medida_turno_do_par.py:571) [nao verificado]

- **`chamados/juizes.py`** preserva a cobertura parcial em dias de `trabalho` e `ausencia`, além da consulta do Resolver ao acervo trancado. A cobertura lê `tipo_dia` e `cobertura_parcial` da grade ou da ata. O Resolver lê a tranca pelo par colaborador e dia. São entradas independentes. [juizes.py:482](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/chamados/juizes.py:482) · [juizes.py:1044](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/chamados/juizes.py:1044) · [juizes.py:1136](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/chamados/juizes.py:1136)
- **`ponto/services/cartorio.py`** preserva a relavra recortada pelo abono da grade, os campos da parcial na impressão e na ata, e o uso de `esta_desligado(c)` nos dois portões de cobrança. A ata alimenta `dia_sem_trabalho` durante o julgamento. A guarda de desligamento lê `c.situacao`, independentemente da ata. [cartorio.py:475](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:475) · [cartorio.py:785](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:785) · [cartorio.py:1216](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1216) · [cartorio.py:1511](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1511) · [cartorio.py:1817](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1817) · [cartorio.py:1883](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/services/cartorio.py:1883) · [desligamento.py:34](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/colaboradores/services/desligamento.py:34)

**Checagens.** Passaram 54 testes distintos em memória: 35 da catraca, 4 de relavra e 15 casos puros ou estruturais. O Ruff passou em todo `app/` com o `ruff.toml` da raiz, e `git diff --check` passou. A edição ficou no arquivo do conflito. [Catraca:28](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/core/tests/test_medida_turno_do_par.py:28) · [Relavra:149](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/tests/test_relavra_abono_parcial.py:149) · [Cobertura:94](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/tests/test_cobparc_marco_no_periodo.py:94) · [Selo do cartório:150](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/tests/test_dst_l2_cartorio_pergunta_ao_juiz.py:150) · [Selo da grade:42](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ponto/tests/test_aus_celula_pelo_juiz.py:42) · [ruff.toml:4](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/ruff.toml:4) [nao verificado]

**Pendente.** A suíte Django, incluindo os demais casos de madrugada, grade e integração com ORM, ficou sem execução. O ambiente não importa `django.test` e o escopo veda acesso ao banco. [requirements.txt:13](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/requirements.txt:13) · [config/settings_test.py:4](/home/ronald/wt-codex-abono-x-saida-antecipada-204203/app/config/settings_test.py:4) · [nao verificado] [nao verificado]

C23-ABONO: resolvido=1 conflitos=0 testes_rodados=54

## 03/12 20:45 · sessao cabecf872d59 · RAZAO-DA-SOBRA · leitura · origem=Code

O laudo confirma a divergência do **contador de turnos abertos**. A consequência no export é mais estreita: esse contador pode barrar o **carimbo de aprovação**. A retenção de um colaborador no **TXT** vem do veredito da célula. Trocar apenas `FechamentoMensal.turnos_abertos` pode liberar aprovações, mas, pelo fluxo do código, libera **zero dias e zero colaboradores da retenção do TXT**. O tamanho da mudança nas aprovações está [nao verificado]. `app/ponto/services/fechamento.py:1126`, `app/folha/export.py:941`, `app/folha/export.py:1086`, `app/folha/export.py:1438`, `app/folha/views.py:223`, `app/folha/views.py:252`, `app/folha/views.py:276`.

## (a) e (b) Censo e efeito

A unidade de contagem é o ponto de leitura. Agrupei as referências repetidas dentro de um mesmo template ou ramo e contei à parte o HTML e o CSV quando têm leituras próprias. A soma é **24 pontos no fluxo da aplicação + 15 em ferramentas de diagnóstico**. `dinheiro` significa que **esse campo** fornece valor pago ou conteúdo de linha do TXT. Até quando o objeto também contém rubricas, o contador é usado para trava, aviso, contagem, score, transporte ou auditoria. A cadeia de emissão usa `status == 'entra'` e os eventos de folha. `app/folha/export.py:819`, `app/folha/export.py:831`, `app/folha/export.py:941`, `app/folha/export.py:1086`, `app/folha/export.py:1438`.

| Pontos | Leitor e uso do campo | Competência guardada |
|---:|---|---|
| 1 | **Fechamento** lê `resultado.turnos_abertos` para formar o contador. O motor conta `resultado.periodos` com `turno_aberto`. `app/ponto/motor_calculo_v2.py:373`, `app/ponto/services/fechamento.py:1126` | A guarda pula a derivação para a empresa protegida e entrega o gravado na leitura. `app/ponto/services/fechamento.py:659`, `app/ponto/services/fechamento.py:721` |
| 2 | **Chamadas de compatibilidade** no fechamento e em `classificar_export` passam o contador a `motivos_retencao_espelho`. A função ignora esse argumento e julga pela célula. `app/ponto/services/fechamento.py:1189`, `app/folha/export.py:1086`, `app/folha/export.py:1438` | O export pode ler o gravado de uma guardada e consultar a célula. A chamada do fechamento fica depois da guarda. `app/folha/export.py:889`, `app/folha/export.py:1443`, `app/ponto/services/fechamento.py:659` |
| 1 | **Persistência do fechamento** copia o contador no `update()` de linha já aprovada. A linha aberta é salva pelo `save()` do mesmo escritor. `app/ponto/services/fechamento.py:1244`, `app/ponto/services/fechamento.py:1276` | A escrita do contador é barrada para a empresa protegida. `app/ponto/services/fechamento.py:640`, `app/ponto/services/fechamento.py:721`, `app/ponto/services/fechamento.py:971` |
| 2 | **Transporte do fechamento** inclui o campo tanto na cópia destacada quanto na projeção em dicionário. `app/ponto/services/fechamento.py:1880`, `app/ponto/services/fechamento.py:1889`, `app/ponto/management/commands/aplicar_09_corte_b.py:71` | Ambos podem devolver o valor gravado pela saída da guarda. `app/ponto/services/fechamento.py:668` |
| 4 | **Lista de fechamento** forma `r.turnos`; a view conta colaboradores em `n_turno_aberto`; o template da página mostra a pílula; o template da linha usa o valor para filtro, célula e badge. `app/ponto/services/fechamento_lista.py:114`, `app/ponto/views.py:1242`, `app/templates/ponto/fechamento.html:62`, `app/templates/ponto/fechamento.html:111`, `app/templates/ponto/_fech_linha.html:2`, `app/templates/ponto/_fech_linha.html:47`, `app/templates/ponto/_fech_linha.html:63` | Exibem o gravado do mês selecionado, inclusive quando guardado. `app/ponto/views.py:1166` |
| 1 | **Painel individual** mostra estado, contagem e aviso e desabilita o botão de aprovar pelo contador. `app/templates/ponto/partials/painel_fechamento.html:10`, `app/templates/ponto/partials/painel_fechamento.html:40`, `app/templates/ponto/partials/painel_fechamento.html:83`, `app/templates/ponto/partials/painel_fechamento.html:102` | Usa `fechamento_lido` e recebe o gravado na guardada. `app/ponto/views.py:1025`, `app/ponto/services/fechamento.py:1896` |
| 1 | **`classificar_export`** produz `travas_aprovacao += ('turno_aberto',)` quando o contador é positivo. É a decisão de aprovação usada pela lista, pelo lote, pela aprovação individual e pelo carimbo automático ao gerar o TXT. `app/folha/export.py:938`, `app/ponto/services/fechamento_lista.py:106`, `app/ponto/views.py:1202`, `app/ponto/views.py:1340`, `app/ponto/views.py:1540`, `app/folha/views.py:252` | O lote lê o gravado. A aprovação individual e o gerador usam a leitura que devolve o gravado na guardada. `app/ponto/views.py:1322`, `app/ponto/views.py:1512`, `app/folha/views.py:215`, `app/ponto/services/fechamento.py:659` |
| 1 | **Dashboard do supervisor** mostra o badge do fechamento corrente. `app/core/views.py:426`, `app/templates/core/dashboard_supervisor.html:115` | Lê o gravado da janela corrente de cada empresa. `app/ponto/janelas.py:92` |
| 3 | **Inteligência** soma o contador no painel, devolve a coluna no detalhamento de inconsistências e filtra, ordena e devolve a coluna no detalhamento de turnos abertos. `app/inteligencia/views.py:117`, `app/inteligencia/views.py:365`, `app/inteligencia/views.py:373` | Lê o gravado da janela corrente de cada empresa. `app/ponto/janelas.py:92` |
| 1 | **Score de escala** desconta cinco pontos por turno aberto e grava o score. `app/inteligencia/management/commands/calcular_scores.py:30`, `app/inteligencia/management/commands/calcular_scores.py:95`, `app/inteligencia/management/commands/calcular_scores.py:104` | Usa `fechamento_lido` na janela corrente, com leitura do gravado se guardada. A escrita é em `ScoreColaborador`. `app/inteligencia/management/commands/calcular_scores.py:72`, `app/inteligencia/management/commands/calcular_scores.py:88`, `app/ponto/services/fechamento.py:1896` |
| 4 | **Relatórios** mostram a coluna de turnos abertos em Horas do Mês e em Inconsistências, cada qual em HTML e CSV. `app/relatorios/views.py:99`, `app/templates/relatorios/horas_mes.html:70`, `app/relatorios/views.py:164`, `app/templates/relatorios/inconsistencias.html:43` | Leem o gravado do mês selecionado. `app/relatorios/views.py:72`, `app/relatorios/views.py:143` |
| 1 | **Cartão pela célula** copia o contador no mapa de totais. `folha_manda` descarta essa chave antes de aplicar os totais. A comparação por rubrica também lê o mapa, mas compara outras chaves. `app/relatorios/cartao_pela_celula.py:112`, `app/relatorios/cartao_pela_celula.py:254`, `app/relatorios/cartao_pela_celula.py:266`, `app/relatorios/cartao_pela_celula.py:354` | Pode ler o gravado da guardada pelo fechamento lido ou diretamente no comparador. `app/relatorios/cartao_pela_celula.py:69`, `app/relatorios/cartao_pela_celula.py:250`, `app/ponto/services/fechamento.py:1896` |
| 2 | **REGEN-EM-EXPORTADA** inclui o campo no hash e nos valores de antes/depois da trilha. Uma mudança só no contador pode aparecer como campo alterado na auditoria. `app/ponto/portas/regen_exportada.py:56`, `app/ponto/portas/regen_exportada.py:62`, `app/ponto/portas/regen_exportada.py:77`, `app/ponto/portas/regen_exportada.py:194` | Lê o registro protegido. A derivação que poderia alterar o contador passa pela guarda do fechamento. `app/ponto/portas/regen_exportada.py:121`, `app/ponto/portas/regen_exportada.py:194`, `app/ponto/services/fechamento.py:640` |

**15 leituras de diagnóstico.** Todas tratam esse campo como contagem de acompanhamento, comparação ou trilha. Comandos parametrizáveis podem ler o gravado da guardada quando ela está no escopo. Na comparação que usa `somente_leitura`, a guardada devolve o próprio gravado. `app/ponto/services/fechamento.py:659`.

- **6** — `simular_folha` lista o contador dos retidos, `e6_piso_autopsia` o imprime, `aplicar_09_corte_b`, `aplicar_09_he_intra` e `celula_veredito_velho` o fotografam, e `diff_reclassificar_partido` o compara. `app/folha/management/commands/simular_folha.py:58`, `app/folha/management/commands/simular_folha.py:84`, `app/ponto/management/commands/e6_piso_autopsia.py:125`, `app/ponto/management/commands/aplicar_09_corte_b.py:204`, `app/ponto/management/commands/aplicar_09_he_intra.py:125`, `app/ponto/management/commands/celula_veredito_velho.py:91`, `app/ponto/management/commands/celula_veredito_velho.py:104`, `app/ponto/management/commands/diff_reclassificar_partido.py:90`, `app/ponto/management/commands/diff_reclassificar_partido.py:178`.
- **5** — `recalcular_fechamento` inclui o campo na foto, três DIFFs incluem a chave pelo `CAMPOS` canônico, e a Pauta pago × devido compara essa mesma chave no pacote da exportada. O efeito do contador na Pauta é marcar diferença entre campos. `app/ponto/management/commands/recalcular_fechamento.py:54`, `app/ponto/management/commands/recalcular_fechamento.py:67`, `app/ponto/management/commands/diff_col900.py:45`, `app/ponto/management/commands/diff_janela_he_total.py:101`, `app/ponto/management/commands/diff_passivo_s84.py:50`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:139`.
- **4** — `r5_idempotencia_frota` inclui o campo na impressão digital do fechamento na competência configurada. `diff_o118_col221` e os dois snapshots de relavratura leem **10/2026**, que está fora da tabela da guarda deste HEAD. `bin/r5_idempotencia_frota.py:71`, `bin/diff_o118_col221.py:15`, `bin/diff_o118_col221.py:23`, `bin/snapshot_o263_comp10.py:40`, `bin/snapshot_o263_comp10.py:54`, `bin/snapshot_relavratura_10_2026.py:25`, `bin/snapshot_relavratura_10_2026.py:29`, `app/ponto/services/fechamento.py:37`.

**Quem decide no export.** `classificar_export` retém a pessoa como `furo_espelho` quando `motivos_retencao_celula` retorna motivos. A célula pode continuar retendo um dia cujo turno desapareça do contador, por exemplo por outro protesto ou por falta de célula julgada. Há também uma trava do **arquivo inteiro** na porta de exportação: divergência da contagem entre tela e PDF entra nas falhas da medição. Esse comparador já recebe os dois resumos que chamam o juiz da sobra. `app/folha/export.py:1086`, `app/folha/export.py:1336`, `app/folha/export.py:1403`, `app/folha/export.py:1430`, `app/folha/porta_export.py:483`, `app/folha/porta_export.py:503`, `app/folha/porta_export.py:702`, `app/folha/porta_export.py:826`, `app/ponto/services/espelho.py:602`, `app/relatorios/pdf_espelho.py:551`.

## (c) Sítio-fonte

**Um sítio de decisão, `recalcular_fechamento_mes`, na atribuição de `turnos_abertos`.** Contar os períodos que `dia_aberto_descontada_a_sobra` devolve, com as sobras vinculadas à batida, faz a leitura em memória e a persistência saírem da mesma conta. Para esse desenho, são **dois pontos de integração** se for extraída a alimentação já usada pelo espelho: a preparação reutilizável das sobras e a atribuição do fechamento. A alimentação precisa ser acessível sem chamar `espelho_do_colab` inteiro, pois ele volta ao fechamento por `folha_manda`. O gravado da empresa guardada sai antes da atribuição. `app/ponto/juiz_dia_aberto.py:12`, `app/ponto/services/espelho.py:595`, `app/ponto/services/espelho.py:1346`, `app/relatorios/cartao_pela_celula.py:73`, `app/ponto/services/fechamento.py:659`, `app/ponto/services/fechamento.py:1126`, `app/ponto/services/fechamento.py:1231`.

**Juiz em cada leitor: 14 pontos efetivos**, contando a trava de aprovação e os leitores operacionais que usam o número antigo para lista, badge, filtro, relatório ou score. A conta exclui transporte do gravado, diagnóstico, descarte e argumentos ignorados. Se o objetivo for **só a trava de aprovação**, um ponto basta, `app/folha/export.py:941`; os demais consumidores continuam com o contador antigo. Para alinhar a publicação, o fechamento deve receber as sobras já vinculadas e declarar o universo: hoje o contador mensal conta `periodos`, enquanto o espelho também recebe `periodos_ft`. `app/folha/export.py:941`, `app/folha/export.py:1438`, `app/ponto/motor_calculo_v2.py:373`, `app/ponto/services/espelho.py:445`, `app/ponto/services/espelho.py:683`.

## (d) Comando para a SOMBRA

```bash
docker run --rm -i --read-only --network saas-hasner_default \
  --env-file "${SOMBRA_ENV:?informe o arquivo de ambiente usado pela sombra}" \
  -e DJANGO_SETTINGS_MODULE=config.settings.sombra \
  -e 'PGOPTIONS=-c default_transaction_read_only=on' \
  -v /home/ronald/wt-codex-razao-da-sobra-181451/app:/app:ro \
  -w /app --entrypoint python saas-hasner-core:latest -B - <<'PY'
from collections import Counter
from unittest.mock import patch

import django
from django.conf import settings

settings.LOGGING_CONFIG = None
django.setup()

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from colaboradores.models import Empresa
from folha.export import (
    TRAVAS_FORA_DO_CARIMBO_DO_TXT, classificar_export, motivos_retencao_celula,
)
from ponto.janelas import janela_atual
from ponto.juiz_dia_aberto import dia_aberto_descontada_a_sobra
from ponto.models import FechamentoMensal
from ponto.services import fechamento
from ponto.services.espelho import espelho_do_colab
from ponto.turnos import dia_das_batidas

if not settings.HASNER_SOMBRA or connection.settings_dict["HOST"] != "sombra_db":
    raise SystemExit("Conexão fora da sombra")

agora = timezone.now()
hoje = timezone.localtime(agora).date()
total = Counter()
apurar = fechamento.apurar_por_fatia

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SELECT current_database(), current_setting('transaction_read_only')")
        if cursor.fetchone() != ("sombra", "on"):
            raise SystemExit("Banco ou modo de transação incorreto")

    with schema_context("juliani"):
        for empresa in Empresa.objects.filter(ativa=True).order_by("pk"):
            ini, fim = janela_atual(hoje, empresa)
            mes, ano = fim.month, fim.year
            # Janela aberta para a sonda inclui aprovação parcial.
            marcos = fechamento.marcos_da_competencia(empresa.pk, mes, ano)
            if any(marcos[chave] for chave in ("exportada", "trancada", "paga")):
                continue

            periodos_abertos = {}

            def observar(colab, *args, **kwargs):
                apuracao = apurar(colab, *args, **kwargs)
                periodos_abertos[colab.pk] = [
                    p for p in apuracao.resultado.periodos if p.turno_aberto
                ]
                return apuracao

            with patch.object(fechamento, "apurar_por_fatia", observar):
                fechs = list(fechamento.recalcular_fechamento_mes(
                    mes, ano, empresa_id=empresa.pk, somente_leitura=True,
                    retornar_objeto=True,
                ).values())

            colabs = {f.colaborador_id: f.colaborador for f in fechs}
            abertos_gravados = set(FechamentoMensal.objects.filter(
                colaborador__empresa=empresa, mes=mes, ano=ano, status="aberto",
            ).values_list("colaborador_id", flat=True))

            def foto():
                itens = classificar_export(empresa, mes, ano, fechamentos=fechs)
                trava = {i["colaborador_id"] for i in itens
                         if "turno_aberto" in i["travas_aprovacao"]}
                carimbo = {i["colaborador_id"] for i in itens
                           if i["status"] == "entra"
                           and i["colaborador_id"] in abertos_gravados
                           and not (set(i["travas_aprovacao"])
                                    - set(TRAVAS_FORA_DO_CARIMBO_DO_TXT))}
                retidos = {i["colaborador_id"] for i in itens
                           if i["status"] == "fora" and i["motivo"] == "furo_espelho"}
                dias = {(cid, d["data"]) for cid in retidos
                        for d in motivos_retencao_celula(
                            colabs[cid], ini, fim, hoje=hoje, com_dias=True,
                        )[1]}
                return trava, carimbo, retidos, dias

            trava_antes, carimbo_antes, txt_antes, dias_txt_antes = foto()
            dias_sem_aberto = set()
            periodos_sem_dia = 0

            for f in fechs:
                brutos = periodos_abertos[f.colaborador_id]
                if len(brutos) != f.turnos_abertos:
                    raise SystemExit("Contador bruto divergiu do fechamento lido")
                if not brutos:
                    continue

                esp = espelho_do_colab(f.colaborador, hoje, ini, fim, agora=agora)
                elegiveis = dia_aberto_descontada_a_sobra(
                    brutos, (s for d in esp["dias"] for s in d["sobras_da_linha"]),
                )
                f.turnos_abertos = len(elegiveis)

                dia_por_pk = dia_das_batidas(f.colaborador, esp["data_ini"], esp["data_fim"])
                dia_por_instante = {}
                for batida in esp["batidas"]:
                    dia_por_instante.setdefault(batida.timestamp, dia_por_pk.get(batida.pk))
                dias_brutos = {dia_por_instante.get(p.entrada) for p in brutos}
                dias_elegiveis = {dia_por_instante.get(p.entrada) for p in elegiveis}
                periodos_sem_dia += sum(
                    dia_por_instante.get(p.entrada) is None for p in brutos
                )
                dias_sem_aberto.update(
                    (f.colaborador_id, d) for d in dias_brutos - dias_elegiveis
                    if d is not None and ini <= d <= fim
                )

            trava_depois, carimbo_depois, txt_depois, dias_txt_depois = foto()
            contagem = Counter(
                empresas_medidas=1,
                dia_colab_sem_turno_aberto=len(dias_sem_aberto),
                colabs_sem_trava_turno=len(trava_antes - trava_depois),
                colabs_liberados_para_carimbo=len(carimbo_depois - carimbo_antes),
                dia_colab_liberados_da_retencao_txt=len(dias_txt_antes - dias_txt_depois),
                colabs_liberados_da_retencao_txt=len(txt_antes - txt_depois),
                periodos_brutos_sem_dia_mapeado=periodos_sem_dia,
            )
            total.update(contagem)
            print(empresa.pk, f"{mes:02d}/{ano}", dict(contagem))

print("TOTAL", dict(total))
PY
```

IMPACTO-RETENCAO: leitores=39 dinheiro=0 so_retencao=39 | fonte: app/ponto/services/fechamento.py:1126

## 03/12 20:41 · sessao 77c18066ec8b · TELA-VOLTA-AO-CONTEXTO · construtor · origem=Code

A c4 tem três curas na cópia de trabalho. A entrega ficou sem commit porque o brief também proíbe `git commit` e `.git` está em modo somente leitura. [nao verificado]

1. **Templates.** O `rg -n` em `templates/` encontrou seis ocorrências de `request.GET.voltar` ou `request.GET.next` na c3, em quatro arquivos. Fechamento e Folha usavam o valor no `href`, inclusive com `javascript:void(0)`. Ausências e Vínculos liam o valor para decidir se exibiam o botão. Os quatro agora usam `{% voltar %}` para resolver o destino. A Folha continua enviando `voltar=/folha/` ao Fechamento. O selo ficou vermelho na c3, passou na c4 e voltou a falhar ao restaurar, um por vez, os quatro leitores antigos. [Fechamento:6](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/ponto/fechamento.html:6) · [Folha:5](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/folha/index.html:5) · [Folha:35](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/folha/index.html:35) · [Ausências:32](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/ponto/ausencias.html:32) · [Vínculos:22](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/colaboradores/vincular.html:22) · [Selo:172](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_selo_volta_ao_contexto.py:172) [nao verificado]
2. **Comunicados.** Ciência, confirmação, console e salvamento do sininho usam `destino_volta`. Os testes cobrem `javascript:void(0)`, `//externo.invalid/rota/`, o marcador legado `chamados` e um destino local com filtros e âncora. Na c3, a regra paralela descartava uma URL absoluta do próprio host e o console repassava os candidatos crus. Os três testes ficaram vermelhos na c3. Na c4, falharam com os mutantes que devolveram `next` cru na ciência ou na confirmação, repassaram `voltar` cru ao formulário ou recolocaram `voltar` cru na query do sininho. Os outros leitores são os formulários de Ciência e do Console. [Views:43](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/comunicados/views.py:43) · [Views:62](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/comunicados/views.py:62) · [Views:94](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/comunicados/views.py:94) · [Views:222](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/comunicados/views.py:222) · [Ciência:10](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/comunicados/ciencia.html:10) · [Console:17](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/templates/comunicados/console.html:17) · [Testes:19](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_volta_comunicados.py:19) [nao verificado]
3. **Terminologia.** As duas docstrings agora dizem “padrão” e o teste termina em `_no_padrao`. Os templates que passam o argumento público `fallback=` continuam usando essa assinatura. [respostas.py:58](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/respostas.py:58) · [nav_extras.py:11](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/templatetags/nav_extras.py:11) · [nav_extras.py:39](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/templatetags/nav_extras.py:39) · [Teste renomeado:99](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_volta_ao_contexto.py:99) [nao verificado]

**Verificação local.** Passaram dois testes do selo no `unittest` e três testes de Comunicados em execução isolada com adaptadores de teste. O Ruff 0.17.4 disponível localmente passou nos seis arquivos Python tocados com o `ruff.toml` da raiz. O ambiente carece de `django.test` e `django.conf`. A execução integral dos testes de volta, o censo de rotas pelo Django e o smoke do sininho ficaram [nao verificado]. A certificação fica com o Code e o Opus. [Selo:172](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_selo_volta_ao_contexto.py:172) · [Testes de Comunicados:5](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/core/tests/test_volta_comunicados.py:5) · [ruff.toml:4](/home/ronald/wt-codex-tela-volta-ao-contexto-184835/app/ruff.toml:4) [nao verificado]

C4-TELA: commit=sem_commit curas=3 testes_rodados=5 [nao verificado]

## 03/12 20:37 · sessao 1dd5ccc6c0a5 · ESCALA-NAO-DESCREVE · leitura · origem=Code

**Os sete caídos são OBRA.** Rodei os seis testes estáticos isoladamente, com os arquivos de cada revisão em memória. Todos passaram na base `6df340d414d699f4266f81defb8aa9669fff7614` e reproduziram as falhas no HEAD `2834a9100`. Para o mutante, executei a montagem real nas duas revisões. O alvo encaixou na base e a montagem falhou no HEAD. O cenário completo da troca à meia-noite ficou [nao verificado]. [app/colaboradores/tests/test_feriado_matriz_p1.py:80](/home/ronald/wt-codex-escala-nao-descreve-144940/app/colaboradores/tests/test_feriado_matriz_p1.py:80)

1. **`test_MUTANTE_editar_perde_o_dia_morre` — OBRA.** A obra passou a calcular `hoje` em `editar_dia` e a despachá-lo como `hoje=hoje`. O mutante ainda procura o trecho literal com `hoje=timezone.localdate(agora)` e falha na montagem. **Cura:** atualizar a âncora para `hoje=hoje` e manter a substituição por `hoje=timezone.localdate()` no despacho, preservando a exigência de que o cenário mate o mutante. [app/ponto/portas/celula.py:666](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/portas/celula.py:666) [app/ponto/portas/celula.py:698](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/portas/celula.py:698) [app/colaboradores/tests/test_feriado_matriz_p1.py:67](/home/ronald/wt-codex-escala-nao-descreve-144940/app/colaboradores/tests/test_feriado_matriz_p1.py:67) [app/colaboradores/tests/test_feriado_matriz_p1.py:199](/home/ronald/wt-codex-escala-nao-descreve-144940/app/colaboradores/tests/test_feriado_matriz_p1.py:199) [nao verificado]

2. **`test_a_lista_so_encolhe` — OBRA.** A obra congelou o relógio em `test_bug136_plano_em_lote_relavra.py` e `test_torneira_folgas.py`. Os dois arquivos saíram do censo de relógio solto e ficaram na lista. **Cura:** remover as duas entradas de `testes_sem_relogio.txt`. [app/escala/tests/test_bug136_plano_em_lote_relavra.py:69](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/tests/test_bug136_plano_em_lote_relavra.py:69) [app/escala/tests/test_torneira_folgas.py:37](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/tests/test_torneira_folgas.py:37) [app/core/tests/testes_sem_relogio.txt:267](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/testes_sem_relogio.txt:267) [app/core/tests/testes_sem_relogio.txt:292](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/testes_sem_relogio.txt:292) [app/core/tests/test_selo_teste_sem_relogio.py:72](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_selo_teste_sem_relogio.py:72)

3. **`test_o_censo_e_a_lista_congelada_nos_dois_sentidos` — OBRA.** `_vinculos_do_mes` reescreve em SQL os limites da vigência. O selo exige zero cópias. **Cura:** estender `q_vinculo_cobre_a_data` para aceitar o fim da janela e usá-la na view, preservando o `QuerySet` e `COPIAS` vazio. [app/escala/views_plano_folgas.py:61](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/views_plano_folgas.py:61) [app/escala/alimentacao.py:219](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/alimentacao.py:219) [app/escala/tests/test_contract_juiz_escala.py:354](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/tests/test_contract_juiz_escala.py:354)

4. **`test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` — OBRA.** A documentação de `calcular_devido` deslocou em duas linhas os sítios B1 de `_so_a_data` e `recalcular_fechamento_mes`. **Cura:** registrar no mesmo commit as duas entradas de `LINHAS_REGISTRADAS`: `[1716]` e `[762, 764, 770, 790, 861, 900, 946, 958]`, respectivamente. [app/ponto/services/fechamento.py:550](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/services/fechamento.py:550) [app/ponto/services/fechamento.py:1716](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/services/fechamento.py:1716) [app/core/tests/test_medida_turno_do_par.py:333](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_medida_turno_do_par.py:333) [app/core/tests/test_medida_turno_do_par.py:566](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_medida_turno_do_par.py:566) [nao verificado]

5. **`test_a_classificar_publicado_sem_entrar_como_criterio_amplo` — OBRA.** `localdate(agora)` acrescentou `plano_folgas_aplicar` e `plano_folgas_toggle` ao censo `B2_menos_B1`. **Cura:** registrar os dois nomes em `CLASSIFICAR['B2_menos_B1']` no mesmo commit, mantendo os critérios e os contadores. [app/escala/views_plano_folgas.py:166](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/views_plano_folgas.py:166) [app/escala/views_plano_folgas.py:238](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/views_plano_folgas.py:238) [app/core/tests/test_medida_turno_do_par.py:364](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_medida_turno_do_par.py:364) [app/core/tests/test_medida_turno_do_par.py:572](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/tests/test_medida_turno_do_par.py:572) [nao verificado]

6. **`test_MORDE_nenhuma_escrita_de_celula_fora_da_porta` — OBRA.** A prévia instancia `CelulaDia(...)` em memória, e o censo conta o próprio construtor como operação `nova`. **Cura:** passar a `minutos_previstos_do_dia` um `SimpleNamespace` com `escala_geradora_id=ec.pk`, `trabalha` e `dna`. A allowlist fica vazia. [app/escala/folgas.py:766](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/folgas.py:766) [app/core/censo_escritas.py:536](/home/ronald/wt-codex-escala-nao-descreve-144940/app/core/censo_escritas.py:536) [app/escala/alimentacao.py:269](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/alimentacao.py:269) [app/escala/utils.py:2314](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/utils.py:2314) [app/ponto/tests/test_chokepoint_celula_gate.py:22](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/tests/test_chokepoint_celula_gate.py:22)

7. **`test_d2_ato_de_linha_do_tempo_declara_que_substitui` — OBRA.** `_relavrar_folgas_corrigidas` acrescenta o 14º chamador de `regenerar_futuras_do_cadastro`. O teste isolado passou com 13 na base e caiu com `14 != 13` no HEAD. **Cura:** declarar `substitui_dono=False` no novo chamador e registrá-lo nominalmente no D2 como evento de atributo, atualizando a igualdade exata para 14 e preservando a checagem dos atos de linha do tempo. [app/escala/folgas.py:447](/home/ronald/wt-codex-escala-nao-descreve-144940/app/escala/folgas.py:447) [app/ponto/services/cadastro_futuro.py:28](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/services/cadastro_futuro.py:28) [app/ponto/tests/test_cadastro_futuro_c5b.py:148](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/tests/test_cadastro_futuro_c5b.py:148) [app/ponto/tests/test_cadastro_futuro_c5b.py:171](/home/ronald/wt-codex-escala-nao-descreve-144940/app/ponto/tests/test_cadastro_futuro_c5b.py:171) [nao verificado]

TRI-C3: obra=7 base=0 flake=0 | cura: âncora P1, lista do relógio, vigência canônica, linhas B1, CLASSIFICAR, prévia sem ORM, registro D2

## 03/12 20:33 · sessao 94e0baf8195a · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

Os sete pares são **OBRA_PELA_LEI** no campo `minutos_abonados` da grade. São seis reduções a zero e um aumento de 0 para 185 minutos, no colab 288. `dias.txt:16`, `dias.txt:17`, `dias.txt:22`, `dias.txt:23`, `dias.txt:31`, `dias.txt:41`, `dias.txt:42` · [app/escala/utils.py:1299](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:1299) · [app/escala/utils.py:2161](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:2161) [nao verificado]

### Lei escrita

- **JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO** manda pagar, mediante justificativa aprovada, o que falta para o trabalhado chegar ao previsto, contando inclusive os pares fechados anteriores. O teto da parcial na grade é o período cadastrado. O corte está em `d50207bfa:app/docs/CORTES.md:558` e na linha 563 da árvore do DIFF. [app/docs/CORTES.md:563](/home/ronald/wt-codex-abono-pouso-144436/app/docs/CORTES.md:563) · [app/docs/PROMPTS.md:3086](/home/ronald/wt-codex-abono-pouso-144436/app/docs/PROMPTS.md:3086)
- **ABONO-FECHA-0312-1025 (1)(b)** manda que a saída do recorte seja a de `realizado_dos_turnos`. O mesmo aval aprova o escopo C1–C6. C2 cobre expressamente a parcial paga com uma única entrada em aberto e zero realizado. **ABONO-AMPLIA-0312-2005** exige que cada mudança decorra da regra. [app/docs/PROMPTS.md:3411](/home/ronald/wt-codex-abono-pouso-144436/app/docs/PROMPTS.md:3411) · [app/escala/tests/test_abono_parcial_sem_par_fechado.py:53](/home/ronald/wt-codex-abono-pouso-144436/app/escala/tests/test_abono_parcial_sem_par_fechado.py:53) · [app/docs/PROMPTS.md:3442](/home/ronald/codex_ws/d47924c9c9310f71ab16ab797856f4c8e34012d4/app/docs/PROMPTS.md:3442)

### De onde saem os minutos

Nos sete registros, `saida_real=null`. A entrada solta deixa o turno aberto. `realizado_dos_turnos` ainda pode entregar em `bordas` a saída do último par fechado que contou. Com apenas uma entrada, o realizado é zero e a lista de bordas fica vazia. A grade pede essa lista quando há parcial paga com período e, se houver trabalho contado, recorta pelo primeiro e pelo último timestamp entregues. [app/ponto/turnos.py:609](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/turnos.py:609) · [app/ponto/turnos.py:737](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/turnos.py:737) · [app/ponto/turnos.py:778](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/turnos.py:778) · [app/escala/utils.py:2126](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:2126) · [app/escala/utils.py:2145](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:2145) [nao verificado]

O antes rotulava a parcial como `ausencia` e, por esse rótulo, `dia_pago.py` abonava `previsto − min(realizado, previsto)`. Essa conta reproduz os seis valores positivos do anexo e dispensa qualquer saída posicional ou fabricada. Na obra, a parcial sem período gera zero no campo de abono da grade. O crédito por minutos declarados tem caminho próprio. A parcial de efeito `desconta` fica fora do universo pago. `dia_pago.py` lê o valor explícito da grade e reserva a conta do saldo para ausência integral. [app/escala/utils.py antes:1262](/home/ronald/codex_ws/d47924c9c9310f71ab16ab797856f4c8e34012d4/app/escala/utils.py:1262) · [app/ponto/services/dia_pago.py antes:428](/home/ronald/codex_ws/d47924c9c9310f71ab16ab797856f4c8e34012d4/app/ponto/services/dia_pago.py:428) · [app/escala/utils.py:1259](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:1259) · [app/escala/utils.py:1299](/home/ronald/wt-codex-abono-pouso-144436/app/escala/utils.py:1299) · [app/ponto/services/credito_parcial.py:35](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/credito_parcial.py:35) · [app/ponto/services/credito_parcial.py:41](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/credito_parcial.py:41) · [app/ponto/services/dia_pago.py:431](/home/ronald/wt-codex-abono-pouso-144436/app/ponto/services/dia_pago.py:431)

### Veredito por dia

| Colab e data | Saída que o realizado conta | Antes → obra, em minutos | Veredito e prova |
|---|---|---|---|
| 349 · 2026-10-07 | S **12:59:18.183** do par fechado. E 13:53 fica aberta. | **440 − 357 = 83 → 0**. A parcial tem efeito `desconta`. | **OBRA_PELA_LEI** `app/docs/CORTES.md:350` · `dias.txt:16` |
| 354 · 2026-10-19 | Nenhuma. Só E 14:16. | **480 − 0 = 480 → 0**. Declaração sem período. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3086` · `dias.txt:17` |
| 905 · 2026-10-16 | Nenhuma. Só E 13:00. | **660 − 0 = 660 → 0**. Atestado do dia sem período. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3086` · `dias.txt:22` |
| 42 · 2026-10-22 | S **11:00:14.660** do par fechado. As batidas de 12:12 e 13:29 são entradas. | **528 − 221 = 307 → 0**. Declaração sem período. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3086` · `dias.txt:23` |
| 288 · 2026-10-30 | Nenhuma. Só E 18:22. | **0 → 185**. Com zero realizado, o atestado **18:56–22:01** cabe inteiro no trecho previsto **17:00–23:00**. São 185 minutos, abaixo do saldo de 660. O anexo mostra `antes_chave=false`. A linha de grade consumida pelo antes está [nao verificado]. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3411` · `app/docs/CORTES.md:563` · `app/escala/utils.py:2145` · `dias.txt:31` |
| 892 · 2026-11-09 | S **12:02:29.876** do par fechado. E 12:59 fica aberta. | **660 − 317 = 343 → 0**. A parcial tem efeito `desconta`. | **OBRA_PELA_LEI** `app/docs/CORTES.md:350` · `dias.txt:41` |
| 936 · 2026-11-04 | Última S contada **13:19:04.273**. E 19:00 fica aberta. | **720 − 244 = 476 → 0**. Declaração sem período. | **OBRA_PELA_LEI** `app/docs/PROMPTS.md:3086` · `dias.txt:42` |

DIA-C21: obra_pela_lei=7 antes_pela_lei=0 lei_nova=0 | prova: app/docs/PROMPTS.md:3411

## 03/12 20:24 · sessao 75d5326404de · ABONO-X-SAIDA-ANTECIPADA · sonda · origem=Code

### 1. Stdout raspado fornecido

A transcrição abaixo vai das duas linhas `sonda_leitura` até `ADJUDICA-C19`. A reexecução ficou pendente. O arquivo executável `sonda.py` não foi localizado nas cópias disponíveis [nao verificado], e o wrapper grava um arquivo de credenciais e cria uma cópia temporária da sonda. [bin/sonda_leitura.sh:126](/home/ronald/wt-codex-abono-pouso-144436/bin/sonda_leitura.sh:126) · [bin/sonda_leitura.sh:216](/home/ronald/wt-codex-abono-pouso-144436/bin/sonda_leitura.sh:216) [nao verificado]

```text
sonda_leitura: sonda.py [26b6c19d2d6704ff] no cpuset 4-7, lendo sombra como leitor (LEITURA)
sonda_leitura: arvore=/home/ronald/wt-codex-abono-pouso-144436/app (copia), banco segue sombra como leitor [nao verificado]

EVIDENCIA classe=A colab=42 data=2026-10-01 fonte=dias.txt:2 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4673,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:27:17.458365-03:00","periodo":{"data_inicio":"2026-10-01","hora_inicio":"13:00:00","data_fim":"2026-10-01","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[780,1020],"minutos_declarados":240}],"parciais_atribuidas":[4673],"ausencia_id_grade":4673,"cobertura_parcial":true,"ata":{"ausencia_id":4673,"minutos_abonados":217,"chave_abono":true,"julgada_em":"2026-12-03T15:07:08.284473-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-01T07:00:00-03:00","2026-10-01T11:00:00-03:00"],["2026-10-01T12:12:00-03:00","2026-10-01T17:00:00-03:00"]]},"batidas":[["E","2026-10-01T06:59:33.876000-03:00",false],["S","2026-10-01T11:00:18.164000-03:00",false],["E","2026-10-01T12:12:03.831000-03:00",false],["S","2026-10-01T13:22:50.766000-03:00",false]],"tipo_dia":"trabalho","realizado_min":311,"turno_aberto":false,"saida_real":"2026-10-01T13:22:50.766000-03:00","saida_antecipada_min":217.15,"saldo_jornada_min":217,"abono_grade_min":217,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=42 data=2026-10-01 antes_min=0.00 obra_min=217.00 devido_min=217.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-08 fonte=dias.txt:3 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4803,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:10:03.857761-03:00","periodo":{"data_inicio":"2026-10-08","hora_inicio":null,"data_fim":"2026-10-08","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4816,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:26:23.526958-03:00","periodo":{"data_inicio":"2026-10-09","hora_inicio":"13:30:00","data_fim":"2026-10-09","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[810,1020],"minutos_declarados":240}],"parciais_atribuidas":[],"ausencia_id_grade":4803,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-12T14:14:51.279306-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-08T07:00:00-03:00","2026-10-08T11:00:00-03:00"],["2026-10-08T12:12:00-03:00","2026-10-08T17:00:00-03:00"]]},"batidas":[["E","2026-10-08T06:58:49.088000-03:00",false],["S","2026-10-08T11:00:41.646000-03:00",false],["E","2026-10-08T12:12:17.937000-03:00",false],["S","2026-10-08T12:58:16.353000-03:00",false]],"tipo_dia":"trabalho","realizado_min":288,"turno_aberto":false,"saida_real":"2026-10-08T12:58:16.353000-03:00","saida_antecipada_min":241.73,"saldo_jornada_min":240,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=42 data=2026-10-08 antes_min=240.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-09 fonte=dias.txt:4 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4803,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:10:03.857761-03:00","periodo":{"data_inicio":"2026-10-08","hora_inicio":null,"data_fim":"2026-10-08","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4816,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-28T08:26:23.526958-03:00","periodo":{"data_inicio":"2026-10-09","hora_inicio":"13:30:00","data_fim":"2026-10-09","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[810,1020],"minutos_declarados":240}],"parciais_atribuidas":[4816],"ausencia_id_grade":4816,"cobertura_parcial":true,"ata":{"ausencia_id":4816,"minutos_abonados":210.0,"chave_abono":true,"julgada_em":"2026-12-03T15:07:08.284473-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-09T07:00:00-03:00","2026-10-09T11:00:00-03:00"],["2026-10-09T12:12:00-03:00","2026-10-09T17:00:00-03:00"]]},"batidas":[["E","2026-10-09T06:59:46.649000-03:00",false],["S","2026-10-09T11:00:23.145000-03:00",false],["E","2026-10-09T12:12:30.860000-03:00",false],["S","2026-10-09T13:25:15.132000-03:00",false]],"tipo_dia":"trabalho","realizado_min":314,"turno_aberto":false,"saida_real":"2026-10-09T13:25:15.132000-03:00","saida_antecipada_min":214.75,"saldo_jornada_min":214,"abono_grade_min":210.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=42 data=2026-10-09 antes_min=0.00 obra_min=210.00 devido_min=210.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=42 data=2026-10-15 fonte=dias.txt:5 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4867,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:35:58.310715-03:00","periodo":{"data_inicio":"2026-10-15","hora_inicio":null,"data_fim":"2026-10-15","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":240},{"id":4883,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-26T12:50:30.646331-03:00","periodo":{"data_inicio":"2026-10-16","hora_inicio":null,"data_fim":"2026-10-16","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":0}],"parciais_atribuidas":[],"ausencia_id_grade":4867,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-12T14:14:50.230332-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","11:00"],["E","hfi","12:12"],["S","hf","17:00"]],"minutos_grade":528,"minutos_lavrados":528,"trechos_grade":[["2026-10-15T07:00:00-03:00","2026-10-15T11:00:00-03:00"],["2026-10-15T12:12:00-03:00","2026-10-15T17:00:00-03:00"]]},"batidas":[["E","2026-10-15T07:01:36.652000-03:00",false],["S","2026-10-15T11:00:13.530000-03:00",false],["E","2026-10-15T12:12:14.542000-03:00",false],["S","2026-10-15T13:27:36.425000-03:00",false]],"tipo_dia":"trabalho","realizado_min":314,"turno_aberto":false,"saida_real":"2026-10-15T13:27:36.425000-03:00","saida_antecipada_min":212.39,"saldo_jornada_min":214,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=42 data=2026-10-15 antes_min=214.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=205 data=2026-09-21 fonte=dias.txt:6 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4359,"tipo":"abon_hr","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-23T10:49:06.312929-03:00","periodo":{"data_inicio":"2026-09-21","hora_inicio":null,"data_fim":"2026-09-21","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":60}],"parciais_atribuidas":[],"ausencia_id_grade":4359,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","13:00"],["E","hfi","14:00"],["S","hf","15:20"]],"minutos_grade":440,"minutos_lavrados":440,"trechos_grade":[["2026-09-21T07:00:00-03:00","2026-09-21T13:00:00-03:00"],["2026-09-21T14:00:00-03:00","2026-09-21T15:20:00-03:00"]]},"batidas":[["E","2026-09-21T08:17:02.351000-03:00",false],["S","2026-09-21T13:02:33.773000-03:00",false],["E","2026-09-21T13:56:29.563000-03:00",false],["S","2026-09-21T15:20:16.531000-03:00",false]],"tipo_dia":"trabalho","realizado_min":369,"turno_aberto":false,"saida_real":"2026-09-21T15:20:16.531000-03:00","saida_antecipada_min":0.0,"saldo_jornada_min":71,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=205 data=2026-09-21 antes_min=71.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-09-28 fonte=dias.txt:7 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4548,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-23T13:16:17.414224-03:00","periodo":{"data_inicio":"2026-09-28","hora_inicio":null,"data_fim":"2026-09-28","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150}],"parciais_atribuidas":[],"ausencia_id_grade":4548,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-09-28T07:00:00-03:00","2026-09-28T12:00:00-03:00"],["2026-09-28T13:00:00-03:00","2026-09-28T16:00:00-03:00"]]},"batidas":[["E","2026-09-28T06:58:52.546000-03:00",false],["S","2026-09-28T12:01:24.601000-03:00",false],["E","2026-09-28T13:00:03.664000-03:00",false],["S","2026-09-28T14:31:45.245000-03:00",false]],"tipo_dia":"trabalho","realizado_min":394,"turno_aberto":false,"saida_real":"2026-09-28T14:31:45.245000-03:00","saida_antecipada_min":88.25,"saldo_jornada_min":86,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-09-28 antes_min=86.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-02 fonte=dias.txt:8 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4702,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-05T08:22:33.606747-03:00","periodo":{"data_inicio":"2026-10-02","hora_inicio":null,"data_fim":"2026-10-02","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":180}],"parciais_atribuidas":[],"ausencia_id_grade":4702,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-02T07:00:00-03:00","2026-10-02T12:00:00-03:00"],["2026-10-02T13:00:00-03:00","2026-10-02T16:00:00-03:00"]]},"batidas":[["E","2026-10-02T06:58:23.608000-03:00",false],["S","2026-10-02T12:00:10.309000-03:00",false],["E","2026-10-02T13:00:06.479000-03:00",false],["S","2026-10-02T13:59:39.432000-03:00",false]],"tipo_dia":"trabalho","realizado_min":361,"turno_aberto":false,"saida_real":"2026-10-02T13:59:39.432000-03:00","saida_antecipada_min":120.34,"saldo_jornada_min":119,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-10-02 antes_min=119.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-05 fonte=dias.txt:9 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4775,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-06T10:04:45.518564-03:00","periodo":{"data_inicio":"2026-10-05","hora_inicio":"14:30:00","data_fim":"2026-10-05","hora_fim":"16:00:00","data_fim_cadastro":null},"limites_min":[870,960],"minutos_declarados":180}],"parciais_atribuidas":[4775],"ausencia_id_grade":4775,"cobertura_parcial":true,"ata":{"ausencia_id":4775,"minutos_abonados":84,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-05T07:00:00-03:00","2026-10-05T12:00:00-03:00"],["2026-10-05T13:00:00-03:00","2026-10-05T16:00:00-03:00"]]},"batidas":[["E","2026-10-05T06:59:35.811000-03:00",false],["S","2026-10-05T12:00:09.289000-03:00",false],["E","2026-10-05T13:00:15.009486-03:00",false],["S","2026-10-05T14:35:14.918000-03:00",false]],"tipo_dia":"trabalho","realizado_min":396,"turno_aberto":false,"saida_real":"2026-10-05T14:35:14.918000-03:00","saida_antecipada_min":84.75,"saldo_jornada_min":84,"abono_grade_min":84,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=258 data=2026-10-05 antes_min=0.00 obra_min=84.00 devido_min=84.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-16 fonte=dias.txt:10 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4902,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:20:18.091451-03:00","periodo":{"data_inicio":"2026-10-16","hora_inicio":"15:00:00","data_fim":"2026-10-16","hora_fim":"17:00:00","data_fim_cadastro":null},"limites_min":[900,1020],"minutos_declarados":120}],"parciais_atribuidas":[4902],"ausencia_id_grade":4902,"cobertura_parcial":true,"ata":{"ausencia_id":4902,"minutos_abonados":60.0,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-16T07:00:00-03:00","2026-10-16T12:00:00-03:00"],["2026-10-16T13:00:00-03:00","2026-10-16T16:00:00-03:00"]]},"batidas":[["E","2026-10-16T06:59:52.503000-03:00",false],["S","2026-10-16T12:00:26.984000-03:00",false],["E","2026-10-16T13:00:01.151000-03:00",false],["S","2026-10-16T14:47:22.645000-03:00",false]],"tipo_dia":"trabalho","realizado_min":408,"turno_aberto":false,"saida_real":"2026-10-16T14:47:22.645000-03:00","saida_antecipada_min":72.62,"saldo_jornada_min":72,"abono_grade_min":60.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=258 data=2026-10-16 antes_min=0.00 obra_min=60.00 devido_min=60.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=258 data=2026-10-19 fonte=dias.txt:11 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4910,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T14:09:00.803578-03:00","periodo":{"data_inicio":"2026-10-19","hora_inicio":null,"data_fim":"2026-10-19","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150}],"parciais_atribuidas":[],"ausencia_id_grade":4910,"cobertura_parcial":true,"ata":{"ausencia_id":null,"minutos_abonados":null,"chave_abono":false,"julgada_em":"2026-11-02T04:25:34.015313-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","07:00"],["S","hii","12:00"],["E","hfi","13:00"],["S","hf","16:00"]],"minutos_grade":480,"minutos_lavrados":480,"trechos_grade":[["2026-10-19T07:00:00-03:00","2026-10-19T12:00:00-03:00"],["2026-10-19T13:00:00-03:00","2026-10-19T16:00:00-03:00"]]},"batidas":[["E","2026-10-19T09:23:08.153000-03:00",false],["S","2026-10-19T12:00:58.549000-03:00",false],["E","2026-10-19T13:00:09.336000-03:00",false],["S","2026-10-19T16:00:12.616000-03:00",false]],"tipo_dia":"trabalho","realizado_min":337,"turno_aberto":false,"saida_real":"2026-10-19T16:00:12.616000-03:00","saida_antecipada_min":0.0,"saldo_jornada_min":143,"abono_grade_min":0,"chave_abono_grade":true,"antes_chave":true,"obra_chave":false}
DIA classe=A colab=258 data=2026-10-19 antes_min=143.00 obra_min=0.00 devido_min=0.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=259 data=2026-09-30 fonte=dias.txt:12 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4603,"tipo":"atestado","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-12-03T10:15:30.187574-03:00","periodo":{"data_inicio":"2026-09-30","hora_inicio":"14:00:00","data_fim":"2026-09-30","hora_fim":"15:15:00","data_fim_cadastro":null},"limites_min":[840,915],"minutos_declarados":75}],"parciais_atribuidas":[4603],"ausencia_id_grade":4603,"cobertura_parcial":true,"ata":{"ausencia_id":4603,"minutos_abonados":75.0,"chave_abono":true,"julgada_em":"2026-12-03T15:05:41.982047-03:00"},"previsto":{"trabalha":true,"marcos_dna":[["E","hi","14:00"],["S","hii","18:00"],["E","hfi","19:00"],["S","hf","22:00"]],"minutos_grade":420,"minutos_lavrados":420,"trechos_grade":[["2026-09-30T14:00:00-03:00","2026-09-30T18:00:00-03:00"],["2026-09-30T19:00:00-03:00","2026-09-30T22:00:00-03:00"]]},"batidas":[["E","2026-09-30T15:44:58.331000-03:00",false],["S","2026-09-30T18:03:33.786000-03:00",false],["E","2026-09-30T19:05:04.596000-03:00",false],["S","2026-09-30T21:57:16.690000-03:00",false]],"tipo_dia":"trabalho","realizado_min":311,"turno_aberto":false,"saida_real":"2026-09-30T21:57:16.690000-03:00","saida_antecipada_min":2.72,"saldo_jornada_min":109,"abono_grade_min":75.0,"chave_abono_grade":true,"antes_chave":false,"obra_chave":true}
DIA classe=A colab=259 data=2026-09-30 antes_min=0.00 obra_min=75.00 devido_min=75.00 veredito=DEVIDO_OBRA motivo=grade_confere_obra
EVIDENCIA classe=A colab=259 data=2026-10-14 fonte=dias.txt:13 dados={"fonte_regra":"app/escala/utils.py:1342","ausencias":[{"id":4859,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:27:36.658520-03:00","periodo":{"data_inicio":"2026-10-14","hora_inicio":null,"data_fim":"2026-10-14","hora_fim":null,"data_fim_cadastro":null},"limites_min":null,"minutos_declarados":150},{"id":4884,"tipo":"declaracao","efeito":"abona","tipo_ativo":true,"tipo_aceita_parcial":true,"status":"aprovada","aprovada":true,"tem_aprovador":true,"aprovada_em":"2026-10-19T08:18:52.579461-03:00","periodo":{"data_inicio":"2026-10-15","hora_inicio":null,"data_fim":"2026-10-15","hora_fim":null,"data_fim_cadastro":null},"limites_min

[truncado em 20000 de 77973 caracteres]

_10071 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
