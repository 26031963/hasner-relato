# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 09:12** · publicado em **10/12/2026 09:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 09:12 · sessao 2a78dddd0fc6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os REDs e rodar os módulos ORM, depois opus verificador | onde: app/r.md:32

A cura c10 está no diff da cópia. No censo AST dos caminhos mensais e consumidores pedidos, os vetos paralelos passaram de **4 para 0**. O censo amplo também registra os três gates de admissão A07. [Censo e referências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:12)

**135 testes sem banco passaram.** Os mutantes observados retiraram a GUARDA, restauraram o veto por K6 ou status, apagaram o DIFF prévio, retiraram a classificação ou o filtro de status da Pauta, suprimiram a Pauta mensal nas folgas, recolocaram a invalidação incondicional ou os dois disparos de férias e retiraram o filtro de empresa da foto E4B. O selo E4B ficou em **77 asserts**. [REDs e mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:18) · [Comandos e resultados](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:30) [nao verificado]

A execução de integração parou na importação do Django. ORM, suíte inteira, DIFF de impacto em sombra e produção [nao verificado]. O commit ficou pendente pela proibição expressa no brief. O corpo com `OBRA` e `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:69). [nao verificado]

## 10/12 09:09 · sessao 5f6064467f8b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde 0 | proximo: executar a sonda na sombra | onde: app/config/settings/sombra.py:49

```python
import json

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

if (connection.settings_dict["NAME"], connection.settings_dict["HOST"]) != (
    "sombra", "sombra_db"
):
    raise SystemExit(2)

with schema_context("juliani"), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    from colaboradores.models import Empresa
    from escala.alimentacao import (
        escalas_do_periodo_por_colab,
        q_vinculo_cobre_a_data,
        vinculo_do_dia,
    )
    from escala.models import CelulaDia, EscalaColaborador, TipoEscala
    from ponto.janelas import janela_atual
    from ponto.juiz_batida import intervalo_cadastrado

    hoje = timezone.localdate()
    vinculos_hoje = EscalaColaborador.objects.filter(q_vinculo_cobre_a_data(hoje))
    tipos_em_uso = TipoEscala.objects.filter(
        pk__in=vinculos_hoje.order_by().values("tipo_escala_id"),
        intervalo_duracao_min__gt=0,
    )
    duracao_por_tipo = {
        tipo.pk: tipo.intervalo_duracao_min
        for tipo in tipos_em_uso
        if not tipo.pausas_cadastradas() and not tipo._hpd_declara_intervalo()
    }
    vinculos_alvo = vinculos_hoje.filter(tipo_escala_id__in=duracao_por_tipo)

    por_empresa = []
    colabs_total = set()
    for empresa in Empresa.objects.only("dia_inicio_competencia").order_by("pk"):
        inicio, fim = janela_atual(hoje, empresa)
        colabs = set(
            vinculos_alvo.filter(colaborador__empresa=empresa)
            .order_by()
            .values_list("colaborador_id", flat=True)
            .distinct()
        )
        colabs_total.update(colabs)

        celulas = {
            (celula.colaborador_id, celula.data): celula
            for celula in CelulaDia.objects.filter(
                colaborador_id__in=colabs, data__range=(inicio, fim), trabalha=True
            ).only("colaborador", "data", "escala_geradora", "dna").order_by()
        }
        vinculos = escalas_do_periodo_por_colab(
            colabs, inicio, fim,
            mais={celula.escala_geradora_id for celula in celulas.values()},
        )

        dias_previstos = minutos_mes = minutos_mes_com_60 = 0
        for (colab, dia), celula in celulas.items():
            vinculo = vinculo_do_dia(colab, dia, vinculos.get(colab, ()), celulas=celulas)
            if vinculo is None or vinculo.tipo_escala_id not in duracao_por_tipo:
                continue
            pausas = tuple(
                (inicio_pausa, fim_pausa)
                for inicio_pausa, fim_pausa in vinculo.pausas_do_dia(dia, celulas=celulas)
                if inicio_pausa != fim_pausa
            )
            minutos, fonte = intervalo_cadastrado(
                vinculo.tipo_escala, dna=celula.dna or {}, pausas=pausas
            )
            if fonte == "duracao declarada":
                dias_previstos += 1
                minutos_mes += minutos
                if minutos == 60:
                    minutos_mes_com_60 += minutos

        por_empresa.append({
            "colabs_vigentes": len(colabs),
            "dias_previstos": dias_previstos,
            "minutos_mes": minutos_mes,
            "minutos_mes_com_60": minutos_mes_com_60,
        })

resultado = {
    "total": {
        "tipos_vivos": len(duracao_por_tipo),
        "tipos_com_60": sum(minutos == 60 for minutos in duracao_por_tipo.values()),
        "colabs_vigentes": len(colabs_total),
        "dias_previstos": sum(linha["dias_previstos"] for linha in por_empresa),
        "minutos_mes": sum(linha["minutos_mes"] for linha in por_empresa),
        "minutos_mes_com_60": sum(linha["minutos_mes_com_60"] for linha in por_empresa),
    },
    "por_empresa": por_empresa,
}
print(json.dumps(resultado, indent=2))
```

- `tipos_vivos` conta tipos com duração positiva, sem par fixo completo nos campos do modelo ou em `horarios_por_dia`, e com pelo menos um vínculo que cobre a data da coleta. `app/escala/models.py:110`, `app/escala/models.py:233`, `app/escala/models.py:262`, `app/escala/models.py:871`, `app/escala/alimentacao.py:227`.
- `tipos_com_60` conta, desse conjunto, os tipos com 60 gravado. O default e o preenchimento explícito com 60 produzem o mesmo valor. `app/escala/models.py:110`, `app/escala/services/cadastro_tipo.py:240`.
- `colabs_vigentes` conta pessoas distintas com vínculo que cobre hoje e aponta para um desses tipos. Cada posição em `por_empresa` representa uma empresa, agrupada pelo vínculo do colaborador com a empresa. `app/escala/alimentacao.py:227`, `app/colaboradores/models.py:321`.
- `dias_previstos` conta células gravadas com `trabalha=True` desses colaboradores na janela corrente de cada empresa, quando o vínculo do dia aponta para um tipo do conjunto e o leitor escolhe a duração. `app/ponto/janelas.py:72`, `app/escala/models.py:1696`, `app/escala/alimentacao.py:281`, `app/ponto/juiz_batida.py:127`.
- `minutos_mes` soma um intervalo cadastrado por dia contado. `minutos_mes_com_60` soma a parcela dos dias em que o leitor devolve 60 por duração. O motor consulta esse leitor com o DNA e as pausas do dia. Valores da sonda [nao verificado]. `app/ponto/juiz_batida.py:144`, `app/ponto/motor_calculo_v2.py:2134`.

## 10/12 08:46 · sessao 4ea0c0c81f38 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 7 | proximo: unificar os vetos e proteger os carimbos nas portas de escrita | onde: app/ponto/services/fechamento.py:2362

| Ponto | Veredito | Prova |
|---|---|---|
| C6.1 — Save de escala alterava carimbos da guardada | **Curado na origem para esse caminho.** | `invalidar_previsto` filtra pelo horizonte e consulta a guarda antes do `UPDATE`. O RED compara os dois carimbos e inclui outubro guardado na fixture, de modo que o piso sozinho não esconda a perda do veto. Retirei o veto em memória e o teste falhou. `app/escala/signals.py:137-146`, `app/ponto/services/fechamento.py:1942-1959`, `app/ponto/tests/test_folha_online_defasagem_c7.py:39-83` |
| C6.2 — Vetos fora do juiz | **Não curado. Bloqueio 1.** | O ajuste de batida e o E4B DRY/apply migraram. A revisão do par ainda pula o mensal pelo K6, mesmo fora da guarda. O teste existente entrega 07/2026 e exige recálculo só em 08/2026. A restauração usa só a chave do mês e veta 09 até para empresa sem TXT. O diagnóstico de passivo também aceita `status='exportado'` como prova de exportação. `app/ponto/janelas.py:87-98`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:386-402`, `app/ponto/services/fechamento.py:2354-2365`, `app/ponto/tests/test_revisar_par_relampago.py:820-829`, `app/ponto/services/fechamento.py:1663-1664`, `app/ponto/tests/test_feriado_guarda_c11n.py:197-206`, `app/chamados/management/commands/medir_passivo_slot_celula.py:125-157` |
| C6.3 — DIFF prévio da frota | **Não curado. Bloqueio 2.** | Regime, régua, convenção, feriado e template partem da escrita do cadastro para a propagação, sem etapa de publicação prévia nesses caminhos. A Pauta do mensal sai depois da lavra. A L-113 mantém a publicação antes do ato de frota. Publicação externa para esta árvore [nao verificado]. `app/docs/LEIS.md:155-156`, `app/colaboradores/services/estrutura.py:19-31`, `app/core/views_config.py:325-332`, `app/core/services/aplicacao_convencao.py:123-141,164-167`, `app/core/signals.py:29-58`, `app/escala/services/cadastro_tipo.py:308-330`, `app/ponto/services/fechamento.py:1510-1515` |
| C6.4 — Primeiro número da Pauta | **Curado na origem no escritor mensal. Contrato ainda incompleto. Bloqueio 3.** | O primeiro número agora vem do TXT vigente. Reverter a origem em memória fez o RED receber `10 → 12` onde exigia `8 → 12`. Para o segundo número, a Pauta compartilha as rubricas, mas pula a classificação e o filtro de status da montagem. Com as duas funções reais e dublês, obtive `0150: pago 8 → devido 12` e zero linhas no TXT para um mensal `exportado`. A porta de folgas ainda suprime a Pauta mensal e publica seus próprios valores do gravado. `app/folha/export.py:808-842,869-890`, `app/ponto/tests/test_razao_sobra_fechamento.py:168-183`, `app/escala/folgas.py:834-849` |
| C6.5 — Duas lavras iguais | **Não curado nas entradas por evento. Bloqueio 4.** | A lavra direta passou a conservar a linha mensal e os IDs de `DiaPago`, com testes por estado. No caminho `invalidar=True`, o evento zera `derivado_em` e adianta `atualizado_em`. A relavratura então grava porque encontrou `derivado_em=None`, mesmo com os mesmos valores. A rotina de férias pode agendar a remoção e a criação separadamente para a mesma competência. `app/ponto/services/fechamento.py:1394-1404,2003-2009,2205-2212`, `app/ponto/services/dia_pago.py:393-403`, `app/ponto/services/ausencia.py:1409-1413`, `app/ponto/tests/test_razao_sobra_fechamento.py:185-200`, `app/ponto/tests/test_folha_online_defasagem_c7.py:134-142` |
| C4p.1 — Veto genérico da exportada sem guarda | **Curado na origem do escritor genérico.** | O veto pede chave na guarda e TXT vigente. O teste de regime exige mudança de `8` para `10,29` em 11/2026 entregue e igualdade da linha inteira em 09/2026 guardada. Os vetos residuais estão no bloqueio 1. `app/ponto/services/fechamento.py:780-782,862-864,1855-1867`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157-176` |
| C4p.2 — ContextVar contaminava os escritores e o E4B | **Curado na origem dos caminhos denunciados.** | O efeito de um dia volta tipado à cerca e delega ao escritor mensal. O teste exercita setembro aberto, novembro entregue e setembro guardado, com comparação do valor e dos carimbos da guardada no dublê. `app/ponto/services/fechamento.py:2234-2238,2302-2313`, `app/chamados/services/foto_e4b.py:77-83`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:175-202,228-243` |
| C4p.3 — Cadastro da empresa reabria qualquer ano | **Curado na origem para regime, régua e convenção.** | O helper usa `versao_para` no fim da janela e exige a versão de cobertura parcial, cujo horizonte é 10/2026. O teste conserva 09/2025, 08/2026 e 09/2026 e move 10/2026. O feriado tem outro caminho, detalhado abaixo. `app/ponto/services/fechamento.py:2244-2265`, `app/ponto/services/cartorio.py:159-165`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:270-280` |
| C4p.4 — Avisos de custo | **Curado na instrumentação.** | Os números históricos voltaram ao código e há medição de duração na invalidação, regeneração e lavra por evento. O callback continua em `on_commit`. Latência desta árvore em produção [nao verificado]. `app/ponto/services/fechamento.py:1968-1974,2012-2015,2218-2238`, `app/escala/services/cadastro_tipo.py:352-364` |
| C4p.5 — LEI-AKITA do commit | **Não curado na evidência entregue.** | A conformidade do selo dos 77 asserts é verificável na cópia. O objeto Git, a mensagem e o preenchimento dos campos do commit [nao verificado]. `app/chamados/tests/test_e4c_f5_duble_conforme.py:35-47,89-100`, `CLAUDE.md:58-64` |
| C4p.6 — DIFF publicado antes do ato | **Não curado. Mesmo bloqueio 2.** | O medidor de ensaio existe em separado. As portas de cadastro acima entram na escrita sem passar por ele ou publicar o resultado previamente. `app/docs/LEIS.md:155-156`, `app/ponto/services/diff_frota.py:58-96`, `app/core/views_config.py:325-332`, `app/core/signals.py:37-58` |
| Novo — Escritas genéricas nos carimbos da guardada | **Bloqueio 5.** | Reabrir colaborador ou reavaliar vazios limpa aprovação. Reabrir período trancado também muda `atualizado_em`. Gerar TXT pode aprovar uma linha ainda aberta em empresa já guardada. Esses caminhos selecionam por status ou tranca e chegam à escrita sem consultar a guarda. `app/ponto/views.py:1443-1455,1473-1484,1570-1575`, `app/ponto/services/fechamento.py:1578-1609,1743-1746`, `app/folha/views.py:215-221` |
| Novo — Prontidão confunde foto com frescor | **Bloqueio 6.** | Confirmado o desalinhamento apontado no c9b. Um save pode conservar o carimbo pelo horizonte e `prontidao` continua aceitando sua presença como prova de frescor. A L-124 permite conservar a foto histórica. Em memória, a função real deu **50% e 8 h** com o carimbo e **100% e 4 h** com a grade viva. Na guardada com carimbo nulo ela também consulta a grade viva. O RED c7 verifica o escritor dos carimbos e deixa esse leitor fora. `app/docs/LEIS.md:145`, `app/ponto/services/fechamento.py:1942-1959`, `app/folha/export.py:1208-1213,1238-1276`, `app/ponto/services/fechamento_lista.py:83-90`, `app/ponto/tests/test_folha_online_defasagem_c7.py:39-83` |
| Novo — RED da foto E4B deixa passar perda de isolamento | **Bloqueio 7.** | Removi em memória só o filtro de empresa da Pauta na foto. O RED passou. A fixture tem outro colaborador, mas todas as pautas têm a mesma empresa. `app/chamados/services/foto_e4b.py:305-314`, `app/chamados/tests/test_e4b_c4v7_memoria.py:460-464,516-525` |

LEI-AKITA: origem=escritores do mensal e dos carimbos (`app/ponto/services/fechamento.py:1394-1404,1942-1959,2362`), testemunha=guarda consultando K6 (`app/ponto/services/fechamento.py:1855-1867`), RED=veto E4B morde e retirada do filtro de empresa sobrevive (`app/chamados/tests/test_e4_backfill_guarda_competencia.py:177-181`, `app/chamados/tests/test_e4b_c4v7_memoria.py:516-525`), quem-mais-le=revisão, prontidão, porta TXT e foto E4B (`app/ponto/services/fechamento.py:2362`, `app/folha/export.py:1208`, `app/folha/porta_export.py:400-406`, `app/chamados/services/foto_e4b.py:157-174`), juizes novos=0 registrados no patch (`app/core/juizes.py:80-81,323`), padrao=juiz unico e CQRS com projecoes reconstruiveis (`app/docs/GLOSSARIO.md:12,25`).

### Guarda e TXT

- A proteção do escritor genérico tem prova de estado. O ORM compara a foto de `FechamentoMensal` e `DiaPago` após o atestado. O teste de frota conserva a entregue e altera a aberta no mesmo mês. O teste do consumidor de relavratura conserva o gravado e cobra a trilha do veto. O cron `gerar_celulas` chega ao mesmo escritor por evento. Execução integral desse cron com foto antes/depois [nao verificado]. `app/ponto/tests/test_folha_online_defasagem.py:395-421`, `app/ponto/tests/test_feriado_guarda_c11n.py:110-135`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:99`, `app/config/crons.py:394,426`, `app/ponto/portas/celula.py:976-985,1067`, `app/chamados/reconciliador.py:1641-1654`
- No E4B, DRY e apply consultam a guarda na entrada, sob a trava, na cerca e antes do commit. A foto lê o mensal e o diário. A escrita do efeito passa pelo escritor mensal. Ao retirar em memória o veto sob a trava, o teste c9 viu setembro entrar no replanejamento e falhou na lista esperada vazia. `app/chamados/management/commands/backfill_fio_morto_e4b.py:386-402,503-516,539-546,576-586`, `app/chamados/services/foto_e4b.py:77-83,302-303`, `app/ponto/services/fechamento.py:2302-2313`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177-181`
- **Há uma REGEN nominal autorizada para 09/2026.** A porta consulta a guarda e o escritor altera `previsto_em` e `atualizado_em` no universo literal do aval. O teste ORM exige exatamente a troca desses dois campos. As escritas genéricas de aprovação e reabertura do bloqueio 5 têm outra origem. `app/docs/PROMPTS.md:3562`, `app/ponto/portas/regen_exportada.py:140-177`, `app/ponto/services/fechamento.py:1613-1630`, `app/ponto/tests/test_regen_previsto_exato_orm.py:59-81`
- K6 responde pelo TXT vigente. A porta de export ainda usa essa resposta como proteção do gravado de **toda** entregue. Ela suprime o vigia de furo e manda divergência mensal para `dif_dp_congelada` até fora da guarda. Esse é outro consumidor do bloqueio 1. A substituição do TXT ocorre na reemissão. O registro novo assume a vigência e o comando pode vincular o anterior ao sucessor, preservando conteúdo e hash. A relavratura mensal por evento publica a Pauta. `app/folha/export.py:663-700`, `app/folha/porta_export.py:400-406,483-493,511-526`, `app/folha/views.py:264-269`, `app/folha/models.py:134-149,158-162,174-188`, `app/folha/management/commands/regerar_txt_dominio.py:118-129`, `app/ponto/services/fechamento.py:1510-1515`

### Horizonte e carimbos

`prontidao` lê `previsto_em`. `projecoes_vencidas` lê `derivado_em` nulo. O vigia do retrato compara `atualizado_em` com a hora da lavra. A invalidação do mensal zera `derivado_em` e adianta `atualizado_em`, deixando `previsto_em` para a relavratura. O save de escala zera `previsto_em` e adianta `atualizado_em`, mantendo `derivado_em`. `app/folha/export.py:1208-1213`, `app/ponto/services/fechamento.py:1942-1959,2003-2009,2047-2055,1360-1404`, `app/folha/retrato_folha.py:1432-1445`

| Sítio | Corte L-124 e efeito |
|---|---|
| Regime, régua sindical e criar/reativar/desativar aplicação de convenção | **Sim.** Entram no mesmo helper de cadastro. Invalidam `derivado_em` antes da relavra. `app/colaboradores/services/estrutura.py:31`, `app/core/views_config.py:332`, `app/core/services/aplicacao_convencao.py:102,129,141,167`, `app/ponto/services/fechamento.py:2244-2265` |
| Save/delete de vínculo de escala | **Sim**, na invalidação de `previsto_em`. A regeneração de células do vínculo tem recorte próprio. `app/escala/signals.py:73,125,137-146`, `app/ponto/services/fechamento.py:1942-1959` |
| Feriado criado, editado ou excluído | **Não.** O helper seleciona hoje/passado, margem da janela e local do vínculo, e invalida `derivado_em`. Executei o corpo real com dublês e ele agendou 08/2025. As datas futuras usam a regeneração de células. A L-124 autoriza fato novo em qualquer competência, e o código usa a mesma rota para edição e exclusão de cadastro pretérito. Aval que equipare todas essas retificações a fato novo [nao verificado]. `app/core/signals.py:29-58`, `app/ponto/services/fechamento.py:2268-2299`, `app/ponto/services/cadastro_futuro.py:63-89`, `app/docs/LEIS.md:145` |
| Wizard de template, regeneração de futuras, reparo de vínculo e sonda de custo | **Não.** O wizard usa da janela anterior até hoje e as futuras geradas. O reparo usa seu intervalo. O contexto agrupa os dias tocados e invalida `derivado_em`. O admin do template usa a regeneração futura sem essa invalidação explícita. A sonda só conta. `app/escala/services/cadastro_tipo.py:325-330,349-389`, `app/ponto/portas/celula.py:115-135,595-612`, `app/scripts/medir_custo_frota_razao.py:55-59` |
| Ausências e férias, decisão/saída/lote de justificativas, desfazer retratação | **Não.** Usam os dias/trechos do fato e invalidam `derivado_em`. Decisão de ausência invalida no ato e relavra depois. Desfazer retratação relavra no ato. `app/ponto/services/ausencia.py:155-197,600,672,997,1129,1382,1411-1413,1473,1518,1751,1766`, `app/ponto/services/justificativa.py:212,503`, `app/ponto/views.py:1864`, `app/ponto/registro_batida.py:243-252,358-376`, `app/ponto/services/fechamento.py:2227-2238` |
| Batidas ordinárias e exclusão, HE, folga/validação, lavra e regen de célula, cron, fila da regen e E4B | **Não.** Recalculam pelo dia do fato, sem zerar previamente os carimbos. A revisão do par também usa o dia, com o veto paralelo já apontado. `app/ponto/registro_batida.py:251,407,434`, `app/ponto/portas/he.py:250,549`, `app/chamados/services/validacao.py:642,823`, `app/ponto/portas/celula.py:558,985,1067,1135`, `app/colaboradores/services/vinculo.py:1048,1151`, `app/chamados/reconciliador.py:1648`, `app/ponto/services/fechamento.py:2310-2313,2360-2365` |
| Recálculo explícito por competência, incluindo comandos de ensaio | **Não.** O botão, o comando de recálculo e os chamadores abaixo entregam a competência ao mensal sem invalidação prévia. `app/ponto/views.py:1284`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/management/commands/aplicar_janela_he_total.py:145`, `app/folha/management/commands/simular_folha.py:123`, `app/ponto/management/commands/folga_que_sumiu.py:70`, `app/ponto/management/commands/desvio_o68b.py:94`, `app/ponto/management/commands/plano_b_no_dinheiro.py:110`, `app/ponto/management/commands/diff_reclassificar_partido.py:194,256`, `app/ponto/management/commands/aplicar_09_corte_b.py:230`, `app/ponto/management/commands/celula_veredito_velho.py:176`, `app/ponto/management/commands/medir_p95_juiz_unico.py:62`, `app/ponto/services/fechamento.py:569-584` |
| Folgas corrigidas, REGEN, DIFF e backfills de `DiaPago` | **Sem piso geral da L-124.** Folgas/REGEN entregam a competência alvo. DIFF lê em memória. Os comandos de `DiaPago` podem lavrar o diário sem zerar carimbos do mensal, sujeitos à guarda do escritor. `app/escala/folgas.py:789,834-844`, `app/ponto/portas/regen_exportada.py:269-276`, `app/ponto/services/diff_frota.py:84-89`, `app/ponto/management/commands/diff_calculador.py:141`, `app/ponto/management/commands/lavrar_dias_pagos.py:104-125`, `app/ponto/management/commands/apurar_furo_da_exportada.py:111`, `app/ponto/services/fechamento.py:752-753,780-782,862-864` |

### REDs e integridade da evidência

- Rodei **54 testes sem banco**, verdes. As mutações em memória derrubaram o veto da escala por carimbo, o pago por valor, a lavra direta por `atualizado_em` e o E4B por replanejamento indevido. O teste de `DiaPago` cobra IDs, foto inteira e mudança de valor quando a entrada muda. O selo de 77 conta AST, e o teste do memo entre cartões cobra identidade de objeto. Esses dois selos cobrem forma e reaproveitamento, respectivamente. `app/ponto/tests/test_folha_online_defasagem_c7.py:39-83,134-142`, `app/ponto/tests/test_razao_sobra_fechamento.py:168-200`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177-181`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:40-47,89-100`, `app/chamados/tests/test_e4c_f8_competencia_guardada_do_dia.py:89-100`
- No patch de produção fornecido, `core/juizes.py` muda o comentário de F6 e mantém o registro. O patch não lista o motor nem acrescenta `fallback` ou `por enquanto`. Há ocorrências dessas palavras no código da cópia, incluindo a prontidão. Achei um `expectedFailure` nos testes listados. Sua antiguidade, a ausência de novos skips no diff completo dos testes e a identidade Git da cópia [nao verificado]. `app/core/juizes.py:80-81,323`, `app/ponto/services/fechamento.py:142`, `app/folha/export.py:1255`, `app/ponto/tests/test_h12h06b_rederivar_minutos.py:388-395`
- A inteira de 19.785 com `Fatia2RegistroTest` como única falha é o resultado informado. Execução integral, efeito em produção, publicação externa do DIFF e importação no Domínio [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246`

## 10/12 08:45 · sessao c50f9c7a22f2 · - · - · origem=Ronald (tmux)

**Reprova o juiz único.** A revisão da batida remove a retratação e chama `recalcular_na_revisao`, que exclui a competência usando apenas K6. O teste existente fixa esse veto em 07/2026, fora da guarda. O painel de certificação da folha também trata qualquer entrega como congelada e retira divergências monetárias da comparação principal. Já a sonda C10 rotula `exportada` pelo TXT **ou** pelo status mensal. `app/ponto/registro_batida.py:403-408`, `app/ponto/services/fechamento.py:2342-2365`, `app/ponto/tests/test_revisar_par_relampago.py:820-829`, `app/folha/porta_export.py:400-406,483-526`, `app/chamados/management/commands/medir_passivo_slot_celula.py:134,155-157,170-174`

- **F6 e E4B curados na origem.** O chokepoint chama a guarda pelo dia, e dry/apply usam a mesma decisão para entrada, replanejamento e cerca. O retrato E4B capta o mensal e seus carimbos. O efeito mensal chama o escritor central. `app/ponto/janelas.py:87-96`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:386-402,503-516,538-546,576-590`, `app/chamados/services/foto_e4b.py:77-83,157-174,302-303`, `app/ponto/services/fechamento.py:2301-2311`
- **Restauração deriva veto pela chave.** A porta recusa setembro mesmo quando a empresa não tem TXT. O teste existente afirma esse resultado. `app/ponto/services/fechamento.py:1663-1664,1855-1867`, `app/ponto/tests/test_feriado_guarda_c11n.py:197-206`
- **Guardada ainda tem escritores de carimbo.** Reabrir colaborador limpa aprovação pelo status, reabrir período limpa aprovação e renova `atualizado_em`, e a exportação pode aprovar um mensal ainda aberto. Esses caminhos não consultam a guarda. A REGEN nominal muda `previsto_em` e `atualizado_em` como exceção autorizada e testada. Ocorrência dos caminhos genéricos em produção [nao verificado]. `app/ponto/views.py:1473-1484,1570-1575`, `app/ponto/services/fechamento.py:1604-1609,1743-1746`, `app/folha/views.py:215-221`, `app/ponto/services/fechamento.py:1578-1587,1617-1630`, `app/docs/PROMPTS.md:3562`, `app/ponto/tests/test_regen_previsto_exato_orm.py:59-81`
- **Os recálculos genéricos examinados protegem setembro.** O escritor verifica a guarda antes de escrever e reconfirma sob a trava quando necessário. O atestado conserva a foto mensal e diária inteira, a relavratura de vínculo conserva o gravado em duas passagens, e a alteração de regime conserva a linha inteira de setembro. O cron `gerar_celulas` converge ao escritor canônico. Execução integral do cron com antes/depois da guardada [nao verificado]. `app/ponto/services/fechamento.py:1112-1144`, `app/ponto/tests/test_folha_online_defasagem.py:114-118,395-421`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:99-123`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157-177`, `app/config/crons.py:426`, `app/ponto/portas/celula.py:976-985,1066-1067`
- **Prontidão usa carimbo histórico como sinal de frescor.** A função real retornou 50% e 8h numa simulação de 08/2026 com carimbo preservado e grade atual de 4h. Com carimbo nulo, retornou 100% e 4h. Para uma guardada com carimbo nulo, o mesmo ramo lê grade viva sem consultar a guarda. `app/ponto/services/fechamento.py:1942-1959`, `app/folha/export.py:1208-1243,1258-1276`, `app/ponto/services/fechamento_lista.py:83-90`
- **RED c9 confirmado e lacuna na foto confirmada.** Desligar em memória o veto antes do replanejamento fez `[]` divergir de `[(7, 03/09/2026)]`. Retirar o filtro de empresa da Pauta deixou passar o RED da foto, cuja fixture usa a mesma empresa para todas as pautas. Rodei 39 casos sem banco das quatro suítes de c7, E4B e razão da sobra, todos verdes. `app/chamados/management/commands/backfill_fio_morto_e4b.py:505`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177-181`, `app/chamados/services/foto_e4b.py:309`, `app/chamados/tests/test_e4b_c4v7_memoria.py:460-464,516-525`, `app/ponto/tests/test_folha_online_defasagem_c7.py:17`, `app/ponto/tests/test_razao_sobra_fechamento.py:167`
- **Idempotência parcial.** A prova de duas lavras diretas idênticas conserva o mensal, mas o evento com `invalidar=True` zera `derivado_em` antes da relavra e força nova gravação do carimbo, mesmo com valores iguais. `app/ponto/tests/test_razao_sobra_fechamento.py:185-200`, `app/ponto/services/fechamento.py:1394-1404,2003-2009,2199-2209`

## 10/12 08:44 · sessao 748391bf3c51 · - · - · origem=Ronald (tmux)

Os REDs de comportamento selecionados passaram em 41 execuções sem banco. As mutações em memória derrubaram as asserções de carimbo, veto, valor da Pauta, identidade de `DiaPago` e decisão do E4B. O teste da foto continuou verde depois de remover o filtro de empresa, pois todas as Pautas da fixture usam a empresa 2. `app/ponto/tests/test_folha_online_defasagem_c7.py:39`, `app/ponto/tests/test_razao_sobra_fechamento.py:168`, `app/chamados/tests/test_e4_backfill_porta_c3.py:258`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177`, `app/chamados/tests/test_e4b_c4v7_memoria.py:460`, `app/chamados/tests/test_e4b_c4v7_memoria.py:516`, `app/chamados/services/foto_e4b.py:309`

- **Idempotência parcial.** O teste chama o escritor direto. As portas com `invalidar=True` zeram `derivado_em` e avançam `atualizado_em` antes de chamar o mesmo escritor, que grava quando encontra `derivado_em=None`, mesmo com os valores iguais. `app/ponto/tests/test_razao_sobra_fechamento.py:158`, `app/ponto/tests/test_razao_sobra_fechamento.py:185`, `app/ponto/services/fechamento.py:2003`, `app/ponto/services/fechamento.py:2205`, `app/ponto/services/fechamento.py:1394`
- **Prontidão aceita o carimbo preservado.** O sinal chama a invalidação, que deixa carimbos fora do horizonte. O leitor aceita `previsto_em` preenchido e usa o denominador gravado. O teste novo para no carimbo e os testes de prontidão criam o mensal sem ele. `app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1942`, `app/folha/export.py:1208`, `app/folha/export.py:1241`, `app/ponto/tests/test_folha_online_defasagem_c7.py:80`, `app/folha/tests/test_prontidao.py:40`
- **Pauta lê o pago do TXT, mas diverge da reemissão no devido.** Com as duas funções reais e dublês de dados, um mensal `exportado` ou um `aprovado` classificado `fora` gera Pauta com `8 → 12` e nenhuma linha no TXT. O controle `aprovado`/`entra` emite 12. Ocorrência em produção [nao verificado]. `app/folha/export.py:794`, `app/folha/export.py:813`, `app/folha/export.py:869`, `app/ponto/tests/test_razao_sobra_fechamento.py:168`
- **Selo estrutural.** A função real contou 77 asserts no c4v7 e 89 no porta_c3. Adicionar `assert True` deu 78 e retirar `self.assertGreater(corte, 0)` deu 76. O teste movido cobre a lista de replanejamento. A origem Git e a execução integral em Django ficam [nao verificado]. `app/chamados/tests/test_e4c_f5_duble_conforme.py:32`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:41`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:89`, `app/chamados/tests/test_e4b_c4v7_memoria.py:391`, `app/chamados/tests/test_e4_backfill_guarda_competencia.py:177`
- **Itens de higiene.** O trecho fornecido de `core/juizes.py` altera comentário. O diff de produção não lista `motor_calculo_v2.py` nem acréscimo de `fallback` ou `por enquanto`. Nos 44 caminhos de testes listados, a busca encontrou `@unittest.expectedFailure` na reversão da falta. A antiguidade da anotação fica [nao verificado]. `app/core/juizes.py:80`, `app/ponto/services/fechamento.py:142`, `app/folha/export.py:1255`, `app/ponto/tests/test_h12h06b_rederivar_minutos.py:388`

## 10/12 08:44 · sessao 468dc98b4b93 · - · - · origem=Ronald (tmux)

O feriado não corta pelo horizonte da L-124. Usei o corpo real com dublês sem banco. Com hoje em 07/12/2026, ele agendou 08/2025 e 10/2026 com `invalidar=True` e deixou 01/2027 fora. A criação, edição e exclusão entram pelo mesmo caminho. A L-124 permite rejulgar fato novo no passado, e o código aplica esse alcance também a retificações e exclusões do cadastro. `app/ponto/services/fechamento.py:2268-2299`, `app/core/signals.py:29-58`, `app/docs/LEIS.md:145`

`invalidar_previsto` aplica o horizonte de 10/2026 e consulta a guarda. O leitor de prontidão continua tomando `previsto_em` preenchido como prova de frescor. Com a função real e dublês, um mensal de agosto com 480 minutos previstos e 240 realizados informou 50% e 8h, sem consultar a grade que indicava 240/240. Com carimbo nulo, a função consultou a grade e informou 100% e 4h, inclusive para setembro. O teste c7 verifica os carimbos escritos, sem exercer a prontidão. `app/escala/signals.py:137-146`, `app/ponto/services/fechamento.py:1942-1959`, `app/folha/export.py:1188-1276`, `app/ponto/services/fechamento_lista.py:83-90`, `app/ponto/tests/test_folha_online_defasagem_c7.py:39-83`

Regime, régua, convenção e invalidação por save de escala aplicam o piso. O template, o feriado, o cron, a fila de relavratura, os atos de dia e o recálculo explícito usam seus recortes de datas e competências. Os detalhes de cada chamador foram enviados ao agente principal. A invalidação de `derivado_em` alimenta `projecoes_vencidas`. Os avanços de `atualizado_em` afetam o vigia do retrato. O leitor de prontidão consulta `previsto_em`. `app/ponto/services/fechamento.py:1993-2009`, `app/ponto/services/fechamento.py:2024-2055`, `app/ponto/services/fechamento.py:2244-2299`, `app/folha/retrato_folha.py:1433-1445`, `app/folha/export.py:1208`

Há veto residual em `recalcular_na_revisao`. Ele pula o escritor pela entrega K6 para qualquer competência. `app/ponto/services/fechamento.py:2354-2365`, `app/ponto/services/par_relampago_na_lista.py:190-203`, `app/ponto/registro_batida.py:407`

O primeiro número da Pauta agora vem do TXT vigente e o RED verifica 8 → 10 → 12. O devido ainda pode divergir do TXT que seria emitido, pois o comparador não aplica a elegibilidade da mesma montagem. As lavras diretas repetidas preservam carimbos e IDs nos testes, e uma repetição que entre por `invalidar=True` ainda zera `derivado_em`, forçando a renovação do carimbo na relavratura. `app/folha/export.py:808-842`, `app/folha/export.py:869-886`, `app/ponto/tests/test_razao_sobra_fechamento.py:168-200`, `app/ponto/tests/test_folha_online_defasagem_c7.py:134-142`, `app/ponto/services/fechamento.py:1394-1404`, `app/ponto/services/fechamento.py:2205-2212`

Os quatro módulos sem banco executados passaram, 26 casos. Suíte inteira, produção e identidade Git da cópia [nao verificado]. [nao verificado]

## 10/12 08:34 · sessao fb4470f3b2c1 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code roda a matriz 10/12, 13/12 e 21/12 com recibos RELOGIO | onde: app/ponto/tests/test_a2_precedencia.py:46

LEI-AKITA: origem=anexo_tri.md item 4.1, testemunha=app/ponto/tests/test_a2_precedencia.py:60, RED=n/a (instrumento com zero testes novos), quem-mais-le=Code e Opus verificador, juizes novos=0, padrao=n/a (instrumento) [nao verificado]

**Arquivo mudado** — somente [app/ponto/tests/test_a2_precedencia.py:37](/home/ronald/wt-codex-vermelho-de-base-0612-2210-050807/app/ponto/tests/test_a2_precedencia.py:37). O conteúdo do `r.md` segue nesta resposta.

- `grep -c '_INSTANTE_MEDIDA = ' ponto/tests/test_a2_precedencia.py` retornou `1`. A string completa `2026-12-10 12:00:00` também aparece uma vez. [test_a2_precedencia.py:46](/home/ronald/wt-codex-vermelho-de-base-0612-2210-050807/app/ponto/tests/test_a2_precedencia.py:46)
- `git diff --check` passou. A comparação por AST com `63d60c953` confirmou que, retiradas as sondas, os 40 testes têm os mesmos corpos, docstrings, asserções e congelamentos. A sonda ocupa a primeira instrução executável de cada teste. [test_a2_precedencia.py:134](/home/ronald/wt-codex-vermelho-de-base-0612-2210-050807/app/ponto/tests/test_a2_precedencia.py:134)
- A suite e os horários observados nas três datas estão [nao verificado]. O Python disponível na cópia não encontrou `freezegun`, declarado nas dependências. [requirements.txt:43](/home/ronald/wt-codex-vermelho-de-base-0612-2210-050807/app/requirements.txt:43) [nao verificado]
- **Mutante de medição descrito** — retirar `_relogio_medida.start()` e `_relogio_medida.stop()` e manter as sondas e os congelamentos próprios do Bug86. O efeito esperado é que os registros fora do Bug86 deixem de acompanhar as datas trocadas em `_INSTANTE_MEDIDA`. A execução do mutante fica [nao verificado]. [test_a2_precedencia.py:46](/home/ronald/wt-codex-vermelho-de-base-0612-2210-050807/app/ponto/tests/test_a2_precedencia.py:46)

### Chamadas de `_registra_relogio`

A contagem é estática. As chamadas previstas incluem o setup compartilhado de `_Base`. No Bug86 são um `.setup`, três entradas de teste, três `.gravacao` e três `.leitura`. [test_a2_precedencia.py:69](/home/ronald/wt-codex-vermelho-de-base-0612-2210-050807/app/ponto/tests/test_a2_precedencia.py:69) · [test_a2_precedencia.py:232](/home/ronald/wt-codex-vermelho-de-base-0612-2210-050807/app/ponto/tests/test_a2_precedencia.py:232) [nao verificado]

| Classe | Pontos no código da classe | Chamadas previstas | Onde |
|---|---:|---:|---|
| `_Base` | 1 | Compartilhada | `test_a2_precedencia.py:69` |
| `FatosDoDiaTest` | 7 | 8 | `test_a2_precedencia.py:134` |
| `FeriadoNaPrecedenciaTest` | 3 | 4 | `test_a2_precedencia.py:196` |
| `Bug86FolgaNaoPintaDeOkTest` | 7 | 10 | `test_a2_precedencia.py:233` |
| `FeriadoTrabalhadoPelaEscalaTest` | 4 | 5 | `test_a2_precedencia.py:320` |
| `FolgaCompensatoria12x36Test` | 3 | 3 | `test_a2_precedencia.py:388` |
| `MatrizDeSobreposicaoTest` | 6 | 7 | `test_a2_precedencia.py:469` |
| `FolgaDeTemplateSuprimidaTest` | 4 | 5 | `test_a2_precedencia.py:527` |
| `MaterializadorDeFeriasTest` | 2 | 3 | `test_a2_precedencia.py:635` |
| `ContratoUmJuizSoTest` | 5 | 5 | `test_a2_precedencia.py:673` |
| `Bug118FeriasSobreFolgaTest` | 6 | 6 | `test_a2_precedencia.py:779` |
| **Total** | **48** | **56** | |

### `git diff` inteiro

```diff
diff --git a/app/ponto/tests/test_a2_precedencia.py b/app/ponto/tests/test_a2_precedencia.py
index a0d82aeff..459b49230 100644
--- a/app/ponto/tests/test_a2_precedencia.py
+++ b/app/ponto/tests/test_a2_precedencia.py
@@ -35,17 +35,39 @@ inteiro antes do GREEN -- primeiro veto que toca o cartorio, o Ronald e eu
 lemos"). Cada teste aqui e' uma frase da lei que a casa ainda nao cumpre. [nao verificado]
 """
 import datetime
+import sys
 
 from django.contrib.auth.models import User
 from django.test import TestCase
+from django.utils import timezone
 from freezegun import freeze_time
 
 
+_INSTANTE_MEDIDA = "2026-12-10 12:00:00"
+_relogio_medida = None
+
+
+def setUpModule():
+    global _relogio_medida
+    _relogio_medida = freeze_time(_INSTANTE_MEDIDA, tick=False)
+    _relogio_medida.start()
+
+
+def tearDownModule():
+    _relogio_medida.stop()
+
+
+def _registra_relogio(onde):
+    print(f'RELOGIO {onde} utc={timezone.now().isoformat()} '
+          f'local={timezone.localdate().isoformat()}', file=sys.stderr)
+
+
 class _Base(TestCase):
     """Um colaborador 5x2 em Londrina, com feriado municipal cadastrado."""
 
     @classmethod
     def setUpTestData(cls):
+        _registra_relogio(f'{cls.__name__}.setup')
         from colaboradores.models import (Colaborador, Empresa, Municipio,
                                           Posto, Praca)
         from core.models import Feriado
@@ -118,9 +140,11 @@ class FatosDoDiaTest(_Base):
     """
 
     def test_a_porta_existe(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia   # noqa: F401
 
     def test_dia_de_trabalho_simples(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         f = fatos_do_dia(self.colab, self.TRABALHO)
         self.assertEqual(f['tipo_do_dia'], 'trabalho')
@@ -128,12 +152,14 @@ class FatosDoDiaTest(_Base):
 
     def test_MORDE_a_tabela_de_precedencia_e_UMA(self):
         """A ordem em que os fatos se anulam, declarada em um lugar so."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import PRECEDENCIA
         self.assertEqual(
             list(PRECEDENCIA),
             ['ferias', 'afastamento', 'atestado', 'feriado', 'folga', 'trabalho'])
 
     def test_MORDE_ferias_vencem_o_feriado(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         self._ausencia('ferias', self.FERIADO)
         f = fatos_do_dia(self.colab, self.FERIADO)
@@ -141,6 +167,7 @@ class FatosDoDiaTest(_Base):
         self.assertIn('feriado', f['suprimidos'])
 
     def test_MORDE_atestado_vence_o_feriado(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         self._ausencia('atestado', self.FERIADO)
         self.assertEqual(fatos_do_dia(self.colab, self.FERIADO)['tipo_do_dia'], 'atestado')
@@ -148,6 +175,7 @@ class FatosDoDiaTest(_Base):
     def test_MORDE_feriado_vence_a_folga_do_template(self):
         """O dia ja nao era de trabalho -- mas o MOTIVO muda o pagamento, e por
         isso o feriado tem de aparecer, nao a folga."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         from core.models import Feriado
         Feriado.objects.create(nome='Teste no sabado', data=self.FOLGA, [nao verificado]
@@ -157,6 +185,7 @@ class FatosDoDiaTest(_Base):
         self.assertIn('folga', f['suprimidos'])
 
     def test_MORDE_folga_vence_a_jornada_prevista(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         self.assertEqual(fatos_do_dia(self.colab, self.FOLGA)['tipo_do_dia'], 'folga')
 
@@ -169,10 +198,12 @@ class FeriadoNaPrecedenciaTest(_Base):
     def test_MORDE_o_feriado_e_lido_pelo_MUNICIPIO_do_posto(self):
         """A praca diz 'Londrina' aqui, mas o que vale e a FK Municipio. Este
         selo existe porque a casa ja leu texto livre e errou em 30 pessoas."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         self.assertEqual(fatos_do_dia(self.colab, self.FERIADO)['tipo_do_dia'], 'feriado')
 
     def test_MORDE_feriado_de_OUTRO_municipio_nao_alcanca(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from core.models import Feriado
         from ponto.precedencia import fatos_do_dia
         outro = datetime.date(2026, 12, 11)    # sexta, dia de trabalho
@@ -184,6 +215,7 @@ class FeriadoNaPrecedenciaTest(_Base):
     def test_MORDE_a_precedencia_chama_eh_feriado_e_nao_reimplementa(self):
         """Selo de CLASSE: a casa ja teve SETE copias da pergunta 'e feriado?',
         duas delas erradas em direcoes opostas (BUG 80)."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         import inspect
 
         from ponto import precedencia
@@ -210,6 +242,10 @@ class Bug86FolgaNaoPintaDeOkTest(_Base):
     do encerramento desses dias.
     """
 
+    def setUp(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}.gravacao')
+        super().setUp()
+
     def _celula(self, data, trabalha, veredito):
         from escala.models import CelulaDia
         return CelulaDia.objects.create(
@@ -218,11 +254,13 @@ class Bug86FolgaNaoPintaDeOkTest(_Base):
             dna={'dna_versao': 0, 'marcos': None})
 
     def test_MORDE_folga_com_veredito_concorde_sai_como_FOLGA(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         # E4-CALENDARIO-L1 (L-111): `calendario.py::status_do_dia` morreu; o juiz do dia e o D4
         # (`ponto/status_dia.py::status_do_dia_lavrado`). Sem lavra, a natureza A2 diz folga.
         from ponto.status_dia import status_do_dia_lavrado
         self._celula(self.FOLGA, False, 'concorde')
         with freeze_time('2026-12-20 12:00'):
+            _registra_relogio(f'{type(self).__name__}.{self._testMethodName}.leitura')
             self.assertEqual(status_do_dia_lavrado(self.colab, self.FOLGA)['status'], 'folga')
 
     def _bateu(self, data):
@@ -239,11 +277,13 @@ class Bug86FolgaNaoPintaDeOkTest(_Base):
         E4-CALENDARIO-L1 (ADR 0002 D4): a voz do veredito agora chega pela COLUNA que o cartorio lavra junto dele
         (`status_dia`); o leitor nao re-deriva 'ok' do veredito. Lavrado 'ok' -> 'ok'; o mesmo dia SEM lavra e
         'sem_certidao' (fila do cartorio, D5) -- a troca e' do desenho, dono L-099 = ESTRUTURA (fila D5)."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from escala.models import CelulaDia
         from ponto.status_dia import status_do_dia_lavrado
         cel = self._celula(self.TRABALHO, True, 'concorde')
         self._bateu(self.TRABALHO)
         with freeze_time('2026-12-20 12:00'):
+            _registra_relogio(f'{type(self).__name__}.{self._testMethodName}.leitura')
             self.assertEqual(status_do_dia_lavrado(self.colab, self.TRABALHO)['status'], 'sem_certidao')
             CelulaDia.objects.filter(pk=cel.pk).update(status_dia='ok')
             self.assertEqual(status_do_dia_lavrado(self.colab, self.TRABALHO)['status'], 'ok')
@@ -251,6 +291,7 @@ class Bug86FolgaNaoPintaDeOkTest(_Base):
     def test_MORDE_o_rodape_conta_as_folgas_que_a_tela_mostra(self):
         """L1: o rodape conta o que a tela mostra. Com o bug, folga concorde
         entrava em 'dias cumpridos' e a contagem FOLGAS dava zero."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         # E4-CALENDARIO-L1 (L-111): `contar_por_status` morreu; o rodape e o `resumo` do proprio
         # `contexto_calendario`, que conta o status que o D4 devolveu para cada dia da tela.
         from escala.models import CelulaDia
@@ -266,6 +307,7 @@ class Bug86FolgaNaoPintaDeOkTest(_Base):
         # errada -- eu e' que tinha esquecido o feriado da propria fixture.
         self._bateu(self.TRABALHO)
         with freeze_time('2026-12-20 12:00'):
+            _registra_relogio(f'{type(self).__name__}.{self._testMethodName}.leitura')
             c = contexto_calendario(self.colab, {'modo': 'custom', 'data_ini': self.TRABALHO.isoformat(),
                                                  'data_fim': self.FOLGA.isoformat()})['resumo']
         self.assertEqual(c['folgas'], 2, 'a contagem FOLGAS nao ve a folga da tela')
@@ -302,6 +344,7 @@ class FeriadoTrabalhadoPelaEscalaTest(_Base):
                                abrangencia='municipal', uf='PR', municipio='Londrina', fonte='teste') [nao verificado]
 
     def test_MORDE_12x36_que_trabalha_em_feriado_segue_previsto(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         f = fatos_do_dia(self.vig, self.FERIADO)
         self.assertEqual((f['faixa'], f['era_dia_previsto']), ('trabalho', True))
@@ -310,6 +353,7 @@ class FeriadoTrabalhadoPelaEscalaTest(_Base):
         self.assertTrue(f['fatos']['feriado_so_no_pagamento'])
 
     def test_na_folga_dessa_escala_o_feriado_segue_vencendo(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         f = fatos_do_dia(self.vig, self.FERIADO_NA_FOLGA)
         self.assertEqual(f['faixa'], 'feriado')
@@ -319,6 +363,7 @@ class FeriadoTrabalhadoPelaEscalaTest(_Base):
         """JV1 volta 4 (aval MANHA-0511 item 3, resposta (B)): o 12x36 nao esta em `CICLOS_FERIADO_VIRA_FOLGA`, entao
         sem a clausula o plantao segue previsto e o feriado fica so no pagamento (L-086 intacta). O par que suprime
         e o 5x2 sem a clausula (`FeriadoSuprimeOTrabalho` acima e `chamados/tests/test_jv1_volta4_posto_do_dia.py`)."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         self.ec12.trabalha_em_feriado = False
         self.ec12.save(update_fields=['trabalha_em_feriado'])
@@ -328,6 +373,7 @@ class FeriadoTrabalhadoPelaEscalaTest(_Base):
         self.assertTrue(f['fatos']['feriado_so_no_pagamento'])
 
     def test_ferias_seguem_vencendo_o_dia_trabalhado(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.models import Ausencia
         from ponto.precedencia import fatos_do_dia
         # HJ-091: ferias so nascem do agendamento (a porta recusa a avulsa); o fato do dia e o que se testa aqui
@@ -348,6 +394,7 @@ class FolgaCompensatoria12x36Test(TestCase):
 
     @classmethod
     def setUpTestData(cls):
+        _registra_relogio(f'{cls.__name__}.setup')
         from colaboradores.models import Colaborador, Empresa, Posto, Praca
         from escala.models import EscalaColaborador, TipoEscala
         cls.emp = Empresa.objects.create(razao_social='A2C', cnpj='11222333000350', ativa=True)
@@ -381,6 +428,7 @@ class FolgaCompensatoria12x36Test(TestCase):
         medindo o EFEITO -- o abono em dia previsto nao vira folga --, e este mede EXISTENCIA.
         Juiz paralelo nao precisa de chamador para competir: precisa de existir.
         """
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         import ast
         import inspect
 
@@ -401,6 +449,7 @@ class FolgaCompensatoria12x36Test(TestCase):
     def test_MORDE_abono_em_dia_previsto_continua_em_dia_previsto(self):
         """O que NAO pode acontecer: a virada de fase mover o abono para uma
         folga e o dia deixar de ser abonado."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         from ponto.services.ausencia import criar_ausencia
         from django.contrib.auth.models import User
@@ -422,6 +471,7 @@ class MatrizDeSobreposicaoTest(_Base):
     esta la. Silenciar deixa o admin achar que gravou."""
 
     def test_MORDE_folga_avulsa_em_dia_de_ferias_recusa(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import VetoDePrecedencia, veto_de_lancamento
         self._ausencia('ferias', self.TRABALHO)
         with self.assertRaises(VetoDePrecedencia) as e:
@@ -432,6 +482,7 @@ class MatrizDeSobreposicaoTest(_Base):
         self.assertIn('rias', str(e.exception).lower())
 
     def test_MORDE_atestado_sobre_folga_avulsa_recusa(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import VetoDePrecedencia, veto_de_lancamento
         self._folga_avulsa(self.TRABALHO)
         with self.assertRaises(VetoDePrecedencia) as e:
@@ -439,12 +490,14 @@ class MatrizDeSobreposicaoTest(_Base):
         self.assertIn('folga', str(e.exception).lower())
 
     def test_MORDE_ferias_sobre_ferias_recusa(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import VetoDePrecedencia, veto_de_lancamento
         self._ausencia('ferias', self.TRABALHO)
         with self.assertRaises(VetoDePrecedencia):
             veto_de_lancamento(self.colab, 'ferias', self.TRABALHO)
 
     def test_MORDE_ausencia_sobre_afastamento_recusa(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import VetoDePrecedencia, veto_de_lancamento
         self._ausencia('afastamento_inss', self.TRABALHO)
         with self.assertRaises(VetoDePrecedencia):
@@ -453,6 +506,7 @@ class MatrizDeSobreposicaoTest(_Base):
 
     def test_MORDE_a_recusa_nomeia_o_fato_E_a_data(self):
         """Mensagem que so diz 'conflito' obriga o admin a caçar."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import VetoDePrecedencia, veto_de_lancamento
         self._ausencia('ferias', self.TRABALHO)
         with self.assertRaises(VetoDePrecedencia) as e:
@@ -462,6 +516,7 @@ class MatrizDeSobreposicaoTest(_Base):
 
     def test_dia_livre_NAO_recusa(self):
         """Guarda que barra tudo e cadeado, nao guarda."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import veto_de_lancamento
         self.assertIsNone(veto_de_lancamento(self.colab, 'atestado', self.TRABALHO))
 
@@ -474,10 +529,12 @@ class FolgaDeTemplateSuprimidaTest(_Base):
     def test_MORDE_ferias_sobre_folga_do_TEMPLATE_nao_recusa(self):
         """Recusar ferias porque 'aquele dia era folga da escala dele' seria
         absurdo. A folga automatica simplesmente nao acontece."""
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import veto_de_lancamento
         self.assertIsNone(veto_de_lancamento(self.colab, 'ferias', self.FOLGA))
 
     def test_MORDE_a_ata_da_celula_diz_que_a_folga_foi_suprimida(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from escala.models import CelulaDia
         from ponto.services.cartorio import aplicar_precedencia_na_celula
         self._ausencia('ferias', self.FOLGA)
@@ -508,6 +565,7 @@ class FolgaDeTemplateSuprimidaTest(_Base):
         trazia a chave, a comparacao dava SEMPRE diferente: a lavra reescrevia e o
         `julgada_em` andava, contra o contrato 2 da familia.
         """
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from escala.models import CelulaDia
         from ponto.services.cartorio import (aplicar_precedencia_na_celula,
                                              contadores, julgar_colab)
@@ -562,6 +620,7 @@ class FolgaDeTemplateSuprimidaTest(_Base):
         self.assertEqual(cel.veredito_em, veredito_em_1)
 
     def test_MORDE_o_espelho_mostra_X_e_nunca_a_folga(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         from ponto.precedencia import fatos_do_dia
         self._ausencia('ferias', self.FOLGA)
         f = fatos_do_dia(self.colab, self.FOLGA)
@@ -576,6 +635,7 @@ class FolgaDeTemplateSuprimidaTest(_Base):
 class MaterializadorDeFeriasTest(_Base):
 
     def test_MORDE_o_materializador_consulta_o_veto(self):
+        _registra_relogio(f'{type(self).__name__}.{self._testMethodName}')
         import inspect
 
         from ferias.models impor

[truncado em 20000 de 25197 caracteres]

## 10/12 08:28 · sessao dd4b335afd36 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: rodar OrdemBatidaF4e em PostgreSQL e identificar o SQL da espera | onde: app/ponto/tests/test_f4e_ordem_batida.py:296

LEI-AKITA: origem=app/chamados/services/passivo_validado.py:105 + app/api/views.py:1969 + app/chamados/services/regularizacao_ext.py:104, testemunha=app/ponto/turnos.py:2985 + app/chamados/juizes.py:90 + app/chamados/models.py:3190, RED=app/core/tests/test_medida_turno_do_par.py:908 + app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:107 + app/ponto/tests/test_f4e_ordem_batida.py:296, quem-mais-le=app/chamados/services/passivo_validado.py:373 e :497 + app/ponto/views.py:1666 + app/chamados/tests/test_e3_c8c_sem_banco.py:153, juizes novos=0, padrao=n/a (instrumento)

- **Catraca.** O censo real do pai da c17 e da cópia mediu **56 → 55 derivações, 53 → 52 B1 e 110 → 109 ocorrências**. Registrei a única baixa, em `_dia_admitido_no_lote`, e retirei sua entrada `P`. Passaram os cinco casos apontados da catraca, o contrato por sítio e o selo C8c. O `MORDE_dia_novo_sobe_contador_2` injetou `copia.date()`, levou o total a 56 e recebeu `SUBIU`. Apagar a asserção do teto em memória fez o MORDE falhar pela ausência de `SUBIU`. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:908`, `app/ponto/tests/test_contract_no_batida_date.py:472`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`.
- **POST.** Vinculei as duas variáveis do laço por argumentos padrão e apliquei `patch.object` ao atributo `vinculos` do pacote pai. Os três testes do módulo passaram, inclusive com o vínculo real pré-carregado. Voltar o mock para `sys.modules` reproduziu os dois `AttributeError`. Apagar a recusa da segunda cobrança fez o subcaso ambíguo retornar HTTP 200 em vez de 400. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:107`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:144`, `app/ponto/services/justificativa.py:32`.
- **F4e.** A falha agora exibe o SQL observado, os PIDs do observador, do dono, da sessão em espera e dos bloqueadores, além dos comandos e parâmetros iniciados pela correção. O ensaio com observador simulado mostrou esses dados na asserção. Apagar a captura dos comandos em memória fez o ensaio perder o SQL iniciado. A trava explícita do colaborador usa `FOR NO KEY UPDATE`, que `_operacao` já reconhece. Mantive o classificador e as asserções de ordem. O SQL que produziu `None` e a ordem efetiva da espera estão **[nao verificado]**. `app/chamados/models.py:3190`, `app/ponto/tests/test_f4e_ordem_batida.py:88`, `app/ponto/tests/test_f4e_ordem_batida.py:233`, `app/ponto/tests/test_f4e_ordem_batida.py:296`.

**Execução local.** Passaram 65 testes sem banco. A catraca e o contrato por sítio rodaram com `unittest.TestCase` em memória. O Ruff 0.17.4 passou em `app/` com `app/ruff.toml`. A versão fixada 0.16.4, os seis testes de `OrdemBatidaF4e` que exigem PostgreSQL e a suíte inteira ficaram **[nao verificado]**. `app/core/tests/test_medida_turno_do_par.py:44`, `app/ponto/tests/test_contract_no_batida_date.py:471`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:24`, `app/ruff.toml:4`, `app/requirements.txt:34`, `app/ponto/tests/test_f4e_ordem_batida.py:152`.

**Arquivos mudados**

- [app/core/tests/test_medida_turno_do_par.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/core/tests/test_medida_turno_do_par.py:130)
- [app/ponto/tests/test_contract_no_batida_date.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/tests/test_contract_no_batida_date.py:197)
- [app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:140)
- [app/ponto/tests/test_f4e_ordem_batida.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/tests/test_f4e_ordem_batida.py:233)

## 10/12 08:26 · sessao aed0b0310e35 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code roda RED_base, GREEN e mutantes antes do opus verificador | onde: app/escala/services/cadastro_tipo.py:430

LEI-AKITA: origem=app/escala/services/cadastro_tipo.py:430, testemunha=app/escala/models.py:108 e app/escala/models.py:1524, RED=app/escala/tests/test_cadastro_tipo_service.py:128 e app/escala/tests/test_cadastro_tipo_service.py:162, quem-mais-le=app/escala/views.py:144 e app/escala/services/escala_auto_executor.py:61, juizes novos=0, padrao=escritor unico (app/docs/GLOSSARIO.md:12)

`copiar_tipo` e `derivar_tipo` usam a mesma função para reler o registro inteiro e gravar a nova escala e seus blocos em uma transação. A cópia recebe código e nome próprios, mantém o mesmo pai e nasce editável, com apelido vazio e data-âncora nula. A derivação continua aplicando seus ajustes, inclusive o deslocamento dos blocos. `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/services/cadastro_tipo.py:430`

**RED-CERTO**

- O teste de regras recarrega a cópia persistida e confere `True`, `False` e os demais campos omitidos. No HEAD, o RED esperado é `False` para a origem `True`, além dos valores padrão nos campos omitidos. O caso `False` também detecta uma implementação que force `True`. `app/escala/tests/test_cadastro_tipo_service.py:128`, `app/escala/models.py:66`, `app/escala/models.py:108`
- O teste de ciclo espera 12 dias e três blocos com chaves distintas das originais. No HEAD, o RED esperado é ciclo de 7 dias e lista de blocos vazia. `app/escala/tests/test_cadastro_tipo_service.py:162`, `app/escala/models.py:125`
- **Mutantes para o Code.** Restaurar a lista antiga só em `copiar_tipo` deve derrubar os dois testes. Isoladamente, forçar `intervalo_indenizavel=False` na cópia deve derrubar o caso `True`, e remover o laço de clonagem deve derrubar a asserção dos três blocos. `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:439`, `app/escala/tests/test_cadastro_tipo_service.py:155`, `app/escala/tests/test_cadastro_tipo_service.py:181`

**Quem mais clona.** A busca na cópia encontrou a rota manual e o executor de ajuste automático, ambos atendidos pela função comum. O wizard cria pelo cadastro, a prévia só instancia em memória, o admin salva o objeto do formulário e o importador AEJ desativado criava pelo código importado. `app/escala/views.py:144`, `app/escala/services/escala_auto_executor.py:61`, `app/escala/services/cadastro_tipo.py:177`, `app/escala/services/cadastro_tipo.py:410`, `app/escala/admin.py:11`, `app/ponto/legacy/aej_importer.py.disabled:94`, `app/ponto/views.py:58`

**Arquivos mudados**

- `app/escala/services/cadastro_tipo.py:391`
- `app/escala/tests/test_cadastro_tipo_service.py:128`

Conferi a sintaxe dos dois arquivos e o `git diff --check`. Suite Django, RED na base e execução dos mutantes: [nao verificado]. [nao verificado]

## 10/12 08:24 · sessao 0f93f5463244 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os dois testes ORM em 828717693, na c23 e nos mutantes | onde: app/ponto/tests/test_atela_pergunta_sem_par_orm.py:43

LEI-AKITA: origem=app/ponto/services/cartorio.py:1656 e :1743, testemunha=contadores de `julgar_colab` e chamadas ao `classificar_dia` real em app/ponto/tests/test_atela_pergunta_sem_par_orm.py:43 e :85, RED=`test_RED_pulo_nominal_em_dia_acontece_antes_do_supra` e `test_RED_pulo_apos_o_supra_compara_o_marco_da_ata`, quem-mais-le=`processar_cartorio` (app/ponto/management/commands/processar_cartorio.py:68), `julgar_celula` (app/ponto/services/cartorio.py:2481), `regua_defesa` (app/escala/regua_defesa.py:695), `celula_veredito_velho` (app/ponto/management/commands/celula_veredito_velho.py:172), `lavrar_status_competencia` (app/ponto/management/commands/lavrar_status_competencia.py:56) e o teste vizinho `test_razao_sobra_lavra` (app/ponto/tests/test_razao_sobra_lavra.py:83), juizes novos=0, padrao=n/a (instrumento)

**Arquivo modificado**

- Retirei `reler_lote=True` do helper e mantive `apply_=False`. Conferi em memória que a chamada cabe nas duas assinaturas. Os testes observam os pulos com `apply_=False`, pois a releitura só roda com `apply_ and reler_lote`. A execução ORM fica [nao verificado]. [Teste ORM:43](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:43) · `828717693:app/ponto/services/cartorio.py:992` · [Cartório:1075](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1075)

**Primeira asserção esperada na base `828717693`**

- `pulo_nominal` — `classificar.assert_called_once()` na linha 101. Preservei os controles de impressão igual e de batida alterada. Na terceira passagem, o teste restaura a saída original e acrescenta `batida_sem_par` apenas à ata antiga. A base pula pela impressão igual e faz zero chamadas. A cura consulta o supra uma vez e rejulga porque o marco desapareceu da ata nova. [Teste ORM:96](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:96) · `828717693:app/ponto/services/cartorio.py:1560` · [Cartório:1656](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1656) · [Cartório:1743](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1743)
- `pulo_apos` — `classificar.assert_called_once()` na linha 110. Com só a entrada e a impressão igual, a base faz zero chamadas. A cura consulta o supra uma vez com `ponta_sem_par='S'` e então pula, pois as duas atas têm o mesmo valor para o marco. [Teste ORM:110](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:110) · `828717693:app/ponto/services/cartorio.py:1560` · [Cartório:1730](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1730)

**Mutantes para o Code rodar na c23** [nao verificado]

- `m1656` — trocar a guarda anterior ao supra por `if False`. O nominal deve falhar na linha 88 por uma chamada indevida. Para isolar o caso novo, remover só a condição que exige ata anterior sem `batida_sem_par` deve derrubar a linha 101 por zero chamadas. [Cartório:1656](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1656) · [Teste ORM:88](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:88) · [Teste ORM:101](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:101) [nao verificado]
- `m1743` — trocar a guarda posterior ao supra por `if False`. `pulo_apos` deve falhar na linha 112 com `(0, 1)` em vez de `(1, 0)`. [Cartório:1743](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1743) · [Teste ORM:112](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:112) [nao verificado]
- `migual` — trocar só a igualdade de `batida_sem_par` por `True`. Deve produzir `(1, 0)` onde se espera `(0, 1)` na linha 120 de `pulo_apos` e na linha 102 do nominal. [Cartório:1744](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/cartorio.py:1744) · [Teste ORM:120](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:120) · [Teste ORM:102](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:102) [nao verificado]

## 10/12 08:19 · sessao 0bf970bc5022 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 11 | proximo: registrar a baixa da catraca, corrigir o teste do POST e capturar a consulta bloqueada na F4e | onde: app/core/tests/test_medida_turno_do_par.py:494

Pelo placar fornecido, a `inteira_c17` fez 19.827 testes e teve 10 FAIL e 2 ERROR, dos quais só `Fatia2RegistroTest` é vermelho permitido. O anexo transcreve 9 FAIL e 2 ERROR. O traceback da pista para o C8c está [nao verificado], mas reproduzi a falha na cópia. A comparação Git com o pai de `2aac09d98` e com `ca8c1116b` está [nao verificado] porque a cópia veio sem histórico Git. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:257`, `app/chamados/tests/test_e3_c8c_sem_banco.py:162`.

### Dia do passivo e registros da catraca — 7 FAIL

A causa comum é a retirada da projeção civil de `_dia_admitido_no_lote`. Sem `data_evento`, a função agora consulta `dia_do_turno_da_batida` pelo slot ou pela batida de origem e recusa quando o juiz não devolve dia. O censo da cópia mediu **56 → 55 derivações**, **53 → 52 B1** e **110 → 109 ocorrências**, com uma única baixa em `_dia_admitido_no_lote`. O `timezone.localdate(ts)` em `reparar` já tem entrada própria e mede divergência de competência. A atribuição à c17 é inferida desse encaixe com os tracebacks e da c16b informada. `app/chamados/services/passivo_validado.py:105`, `app/chamados/services/passivo_validado.py:381`, `app/core/tests/test_medida_turno_do_par.py:128`, `app/core/tests/test_medida_turno_do_par.py:270`.

| Falha | Causa |
|---|---|
| `CATRACA_linhas_reais_congeladas` | O dicionário congelado ainda exige uma ocorrência no sítio retirado. `app/core/tests/test_medida_turno_do_par.py:270`, `app/core/tests/test_medida_turno_do_par.py:554` |
| `CATRACA_numeros_exatos` | A medição 55 cai na asserção `DESCEU` contra o registro 56. `app/core/tests/test_medida_turno_do_par.py:494`, `app/core/tests/test_medida_turno_do_par.py:528` |
| `MORDE_candidato_amplo_novo` | O mutante deve entrar só na lista de candidatos. A chamada à catraca cai em 55 contra 56 antes de conferir a lista. `app/core/tests/test_medida_turno_do_par.py:777`, `app/core/tests/test_medida_turno_do_par.py:781` |
| `MORDE_chamada_morta_no_juiz` | A mesma baixa derruba a catraca antes da asserção sobre a composição. `app/core/tests/test_medida_turno_do_par.py:634`, `app/core/tests/test_medida_turno_do_par.py:637` |
| `MORDE_dia_novo_sobe_contador_2` | O mutante soma uma derivação, chega a 56 e empata com o registro velho. Por isso `SUBIU` não dispara. `app/core/tests/test_medida_turno_do_par.py:908`, `app/core/tests/test_medida_turno_do_par.py:492` |
| `test_registro_por_sitio` | O detector encontra zero sítios novos e uma entrada obsoleta, a projeção civil de `_dia_admitido_no_lote`. `app/ponto/tests/test_contract_no_batida_date.py:198`, `app/ponto/tests/test_contract_no_batida_date.py:478` |
| `C8cSemBanco.test_selo_turno_sem_derivacao_nova` | O teste carrega a mesma catraca. Na cópia, cai em `55 < 56` antes de checar a ausência da derivação em `CargaDaVida`. `app/chamados/tests/test_e3_c8c_sem_banco.py:153`, `app/chamados/tests/test_e3_c8c_sem_banco.py:162` |

**Cura mínima.** Registrar no mesmo commit `derivacoes_de_dia=55` e `B1=52`, retirar só a chave de `_dia_admitido_no_lote` de `REGISTRO` e `CONTAGENS_REGISTRADAS` e excluir a entrada `P` obsoleta do contrato por sítio. Com essas mudanças só em memória, os sete casos acima e os controles de composição e candidatos passaram. `app/core/tests/test_medida_turno_do_par.py:128`, `app/core/tests/test_medida_turno_do_par.py:203`, `app/core/tests/test_medida_turno_do_par.py:270`, `app/ponto/tests/test_contract_no_batida_date.py:198`.

### Teste do POST de justificativa — 1 FAIL e 2 ERROR [nao verificado]

- **`test_ruff_zero`.** Os dois `B023` vêm do mesmo `lambda`, que captura `busca_legada` e `candidatas` do laço. Vincular os dois valores como argumentos padrão na criação do callback cura na origem. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:145`, `app/core/tests/test_contract_esmeril.py:24`.
- **Subcasos “dia da célula” e “dia declarado sem célula”.** O teste troca a entrada em `sys.modules`, mas a view lê `vinculos` no pacote pai `chamados.services`. Com esse atributo já carregado, a view chama a função real, que encontra um `SimpleNamespace` sem `justificativa_relacionada_id`. Reproduzi os dois erros com o pacote pai pré-carregado. A cura mínima é aplicar `patch.object` ao atributo `vinculos` do pacote pai no teste. Com essa troca e a captura do laço em memória, passaram os dois subcasos e o controle que exige HTTP 400 para cobrança ambígua. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:129`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:146`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:152`, `app/api/views.py:1969`, `app/chamados/services/vinculos.py:84`.

Os três bloqueios são atribuíveis, por inferência, à cobertura do POST na c17, dada a c16b informada. A introdução exata de cada linha pelo diff está [nao verificado]. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:106`, `app/api/views.py:1925`.

### F4e — 1 FAIL

`test_flip_automatico_e_correcao` recebeu `None` onde exigia `('trava', 'colaboradores_colaborador')`. Nesse cenário, o observador só retorna depois de encontrar o PID do flip entre os bloqueadores da correção. O `None` vem de `_operacao`, que não classificou a consulta observada. A F4e já fazia parte da obra. O SQL efetivo e a atribuição da falha à c17, à base ou a outra obra estão [nao verificado]. `app/ponto/tests/test_f4e_ordem_batida.py:88`, `app/ponto/tests/test_f4e_ordem_batida.py:230`, `app/ponto/tests/test_f4e_ordem_batida.py:283`, `app/docs/RELATO.md:3275`.

**Cura mínima condicionada à evidência.** Expor no erro o SQL observado, os PIDs e os comandos iniciados pela correção. Se o SQL confirmar a trava do colaborador, ajustar só `_operacao` para reconhecer a forma observada. Se revelar uma espera fora de ordem, corrigir a porta responsável, preservando Colaborador antes de Batida e as asserções da F4e. A execução em PostgreSQL e a inteira após as curas estão [nao verificado]. `app/ponto/tests/test_f4e_ordem_batida.py:126`, `app/ponto/tests/test_f4e_ordem_batida.py:237`, `app/ponto/tests/test_f4e_ordem_batida.py:283`, `app/ponto/services/flip_batida.py:20`, `app/chamados/services/regularizacao_ext.py:104`.

### Vermelho permitido — Fatia2

O teste falha porque o `RELATO.md` lido na pista perdeu a menção a `url_autorizar_marcados`. É o vermelho de base permitido no pedido. Fica fora da cura da c17. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:60`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`.

## 10/12 08:16 · sessao 84276d768709 · VERMELHO-DE-BASE-0612-2210 · leitura · origem=Code

RESUMO: achado 1 | proximo: repetir a matriz na pista com prova do relogio no setup e conferir quais classes justificam a c10 | onde: logs/VERMELHO-DE-BASE-0612-2210/final_c11/handback_verificador.md:2

### 1. O relógio do `red_c12`

**Sim, as cópias deslocavam o relógio Python das classes medidas.** Comparei os arquivos das três cópias com `63d60c953`. O único arquivo diferente era `test_a2_precedencia.py`. Cada cópia acrescentava nove decoradores `@freeze_time`, incluindo as seis classes da c10, com `2026-12-10 12:00`, `2026-12-13 12:00` e `2026-12-21 12:00`, respectivamente. `Bug86` manteve o próprio congelamento de 06/12 e as leituras de 20/12. O lançador escolhia a cópia por `--dir`, sem configurar variável de relógio ou chamar `faketime`. [d1012:112](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/d1012/app/ponto/tests/test_a2_precedencia.py:112) · [d1312:112](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/d1312/app/ponto/tests/test_a2_precedencia.py:112) · [d2112:112](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/d2112/app/ponto/tests/test_a2_precedencia.py:112) · [Bug86 na cópia:202](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/d1012/app/ponto/tests/test_a2_precedencia.py:202) · [lanca.sh:3](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/lanca.sh:3)

Cada log identifica a cópia e a queda para `ROTA VM`. Nessa rota, `suite.sh` monta o `app/` do `--dir` em `/app`. Os três logs registram `Ran 40` e `OK`. Isso dá evidência indireta do deslocamento, pelo código montado e executado. Os valores efetivos de `timezone.now()` e `timezone.localdate()` durante o setup ficaram **[nao verificado]**. O `rc=0` do arquivo `r.rc` é literal no lançador. Os retornos individuais estão em `parcial.txt`. [d1012.log:1](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/d1012.log:1) · [d1312.log:1](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/d1312.log:1) · [d2112.log:1](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/d2112.log:1) · [suite.sh:845](/home/ronald/saas-hasner/bin/suite.sh:845) · [suite.sh:890](/home/ronald/saas-hasner/bin/suite.sh:890) · [parcial.txt:1](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/parcial.txt:1) · [lanca.sh:6](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c12/lanca.sh:6)

### 2. A árvore do RED da c10

**`63d60c953` já é a c8 e é a base certa para testar a c10.** Ela congela o Bug86. O filho `25af67f83` acrescenta o congelamento das outras seis classes. O RED pedido é em `63d60c953`, com o relógio de medição em **10/12, 13/12 e 21/12 de 2026, às 12h**, mantendo a c8. O `red_c12` devolveu três verdes nessa base instrumentada. Até aqui, há zero classes com RED demonstrado para justificar a c10. [inteira_c8/suite.log:3](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/inteira_c8/suite.log:3) · [diff_c8.patch:17](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/inteira_c8/diff_c8.patch:17) · [diff da c10:208](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/final_c11/diff.patch:208) · [handback_verificador.md:2](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/final_c11/handback_verificador.md:2) · [PROXIMO.md:15](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/PROXIMO.md:15)

### 3. Por que a ATELA caiu em Bug86

**A cópia que falhou era `3f999cba7` mais `test_atela_pergunta_sem_par_orm.py`.** Comparei o conteúdo de todos os arquivos. Já `828717693` e `63d60c953` têm `test_a2_precedencia.py` idêntico, com blob `a0d82aeff`. A cópia da ATELA tinha o blob anterior à c8, `4c8dcebcf`. O `FAIL` prova o vermelho nessa cópia antiga. A execução do mesmo label em `828717693` está **[nao verificado]**. [diff_c8.patch:2](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/inteira_c8/diff_c8.patch:2) · [fixture da ATELA:199](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/tests/test_a2_precedencia.py:199) · [teste acrescentado:16](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:16) · [fixture de `828717693`:200](/home/ronald/codex_ws/828717693b083b0b1f704c939abe72c933d94138/app/ponto/tests/test_a2_precedencia.py:200) · [base.log:2660](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2660)

Na fixture antiga, as batidas de 09/12 são gravadas antes de entrar no `freeze_time` da leitura de 20/12. Em 10/12 o dia já passou, e o `post_save` da batida chama o cartório, que pode lavrar `ok` antes da primeira asserção. É o caminho apontado pela sonda da c8 e coerente com o log, que registrou `'ok' != 'sem_certidao'`. Com a c8, a gravação ocorre em 06/12, quando o cartório retorna para dia futuro. Em 20/12, o teste então verifica `sem_certidao`, grava `ok` explicitamente e verifica `ok`. [fixture antiga:238](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/tests/test_a2_precedencia.py:238) · [signals.py:158](/home/ronald/saas-hasner/app/ponto/signals.py:158) · [cartorio.py:2239](/home/ronald/saas-hasner/app/ponto/services/cartorio.py:2239) · [sonda c8:3](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c8/r.md:3) · [base.log:2684](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2684) · [fixture c8:244](/home/ronald/codex_ws/828717693b083b0b1f704c939abe72c933d94138/app/ponto/tests/test_a2_precedencia.py:244)

### 4. Roteiro para o Code

1. **BASE_1012, BASE_1312, BASE_2112.** Use três worktrees de `63d60c953` do mesmo repositório, com a c8 intacta. Nas cópias de medição, aplique um `freeze_time` externo às classes via `setUpModule`, com limpeza de módulo, nas três datas às `12:00`. Registre o instante UTC e a data local dentro do processo, antes da primeira gravação do setup e no corpo do teste. Confirme que Bug86 continua em 06/12 na gravação e 20/12 na leitura. Rode `bin/suite.sh --dir <copia> --parallel 1 --only ponto.tests.test_a2_precedencia --espera 3600`. Guarde SHA da foto, recibo, relógio, `Ran` e veredito de cada rodada. [handback_verificador.md:2](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/final_c11/handback_verificador.md:2) · [suite.sh:559](/home/ronald/saas-hasner/bin/suite.sh:559) · [suite.sh:607](/home/ronald/saas-hasner/bin/suite.sh:607) · [suite.sh:665](/home/ronald/saas-hasner/bin/suite.sh:665)

2. **Placar por classe.** Use `ponto.tests.test_a2_precedencia.<Classe>` para isolar cada ocorrência. O esperado é **OK nas três datas** para cada classe abaixo, pela evidência dos três `OK` do c12. A confirmação com relógio registrado segue **[nao verificado]**. As datas em destaque são as hipóteses do construtor a conferir primeiro. [PROXIMO.md:15](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/PROXIMO.md:15) · [construtor_c10/r.md:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c10/r.md:5)

   | Classe | Esperado em 10/12, 13/12 e 21/12 | Hipótese a conferir |
   |---|---|---|
   | `FatosDoDiaTest` | OK / OK / OK | **10/12**, férias e atestado no feriado. [r.md:9](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c10/r.md:9) |
   | `FeriadoNaPrecedenciaTest` | OK / OK / OK | **13/12**, feriado de outro município em 11/12. [r.md:10](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c10/r.md:10) |
   | `FeriadoTrabalhadoPelaEscalaTest` | OK / OK / OK | **13/12**, férias no feriado trabalhado. [r.md:11](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c10/r.md:11) |
   | `MatrizDeSobreposicaoTest` | OK / OK / OK | **10/12**, veto sobre fatos de 09/12. [r.md:12](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c10/r.md:12) |
   | `FolgaDeTemplateSuprimidaTest` | OK / OK / OK | **13/12 e 21/12**, férias de 12/12 e as duas lavras do lote. [r.md:13](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c10/r.md:13) |
   | `MaterializadorDeFeriasTest` | OK / OK / OK | **10/12**, recusa do agendamento sobre afastamento. [r.md:14](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c10/r.md:14) |
   | `Bug86FolgaNaoPintaDeOkTest` | OK / OK / OK | Controle com a c8. [fixture c8:200](/home/ronald/codex_ws/828717693b083b0b1f704c939abe72c933d94138/app/ponto/tests/test_a2_precedencia.py:200) |

3. **Controle Bug86 às 12h de 10/12.** Rode `ponto.tests.test_a2_precedencia.Bug86FolgaNaoPintaDeOkTest.test_MORDE_trabalho_com_veredito_concorde_continua_OK` em `3f999cba7` e em `828717693`. Esperado `FAIL` com `'ok' != 'sem_certidao'` na primeira e `OK` na segunda **[nao verificado]** nesse par isolado. [base.log:2684](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2684) · [fixture de `828717693`:244](/home/ronald/codex_ws/828717693b083b0b1f704c939abe72c933d94138/app/ponto/tests/test_a2_precedencia.py:244)

4. **Feche a c10 pelo placar.** Para cada falha de teste atribuída ao relógio na BASE, rode o mesmo label e instante em `25af67f83` para provar o GREEN. Retire a cura daquela classe em uma cópia mutante e exija a volta da mesma falha. Se as seis classes passarem nas três datas com a sonda confirmada, retire os seis congelamentos do diff da c10. Feche com o campo `RED=` apoiado nos logs, nova inteira e novo verificador. [construtor_c9/q.md:6](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c9/q.md:6) · [handback_verificador.md:2](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/final_c11/handback_verificador.md:2)

## 10/12 08:16 · sessao d7f32b76680c · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: repetir o RED ORM na base identificada com chamada compativel | onde: logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2634

### 1. Os dois `ERROR` da base

**Motivo errado para o RED dos pulos.** Tanto `pulo_apos` quanto `pulo_nominal` param ao preparar a ata. O helper chama `julgar_colab` com `reler_lote=True`, mas a assinatura da base rejeita esse argumento. É uma incompatibilidade de API no preparo, antes de o cartório executar os pulos ou de o teste chegar às asserções. A cura aceita o argumento e só o usa com `apply_=True`. O teste passa `apply_=False`. [base.log:2634](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2634) · [base.log:2657](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2657) · [teste ORM:45](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:45) · [cartório da base:992](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/services/cartorio.py:992) · [cartório da cura:1075](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743/app/ponto/services/cartorio.py:1075)

### 2. Os três mutantes morrem pelo motivo certo

A comparação das cópias com `c4f6c8293` encontrou uma única alteração de conteúdo em cada uma, na guarda de `cartorio.py` indicada abaixo. [m1656:1656](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1656/app/ponto/services/cartorio.py:1656) · [m1743:1743](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743/app/ponto/services/cartorio.py:1743) · [migual:1744](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/migual/app/ponto/services/cartorio.py:1744)

| Mutante | Mudança e asserção que o mata |
|---|---|
| `m1656` | Troca a guarda do pulo **antes** do supra por `if False`. O pulo posterior ainda produz `(1, 0)`, mas `pulo_nominal` detecta uma chamada a `classificar_dia` quando esperava zero. [m1656.log:2627](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1656.log:2627) · [m1656.log:2633](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1656.log:2633) |
| `m1743` | Troca a guarda do pulo **depois** do supra por `if False`. `pulo_apos` obtém `(0, 1)` onde os marcos iguais deveriam produzir `(1, 0)`. [m1743.log:2627](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743.log:2627) · [m1743.log:2642](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743.log:2642) |
| `migual` | Preserva `_em_dia` e `not forcar`, mas troca por `True` a igualdade de `batida_sem_par`. `pulo_apos` obtém `(1, 0)` quando a ata antiga tem o marco e a nova já não tem. O esperado era rejulgar, `(0, 1)`. [teste ORM:105](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:105) · [migual.log:2642](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/migual.log:2642) |

Nenhum verde indevido entre os dois REDs. `pulo_apos` ainda tem sua guarda em `m1656`. Nos outros dois mutantes, o caso nominal ainda sai pela guarda anterior ao supra. [m1656/cartorio.py:1742](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1656/app/ponto/services/cartorio.py:1742) · [m1743/cartorio.py:1656](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743/app/ponto/services/cartorio.py:1656) · [migual/cartorio.py:1656](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/migual/app/ponto/services/cartorio.py:1656)

### 3. `razao_sobra_lavra` em `m1743`

**Efeito esperado no vizinho que usa a mesma guarda.** O teste retira `razoes_orfas` de atas já carimbadas e espera que elas permaneçam puladas e sejam contadas no horizonte. Sem o segundo pulo, o lote com `apply_=True` relavra as atas antes de medir o horizonte. O log mostra contagem `0` onde esperava `1` e `2`, e confirma que as atas legadas mudaram. Na `inteira_c22`, a única falha foi Fatia2. [teste V2:83](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743/app/ponto/tests/test_razao_sobra_lavra.py:83) · [teste V2:123](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743/app/ponto/tests/test_razao_sobra_lavra.py:123) · [m1743.log:2671](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743.log:2671) · [m1743.log:2693](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743.log:2693) · [m1743.log:2720](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/m1743.log:2720) · [inteira_c22/suite.log:8210](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/inteira_c22/suite.log:8210)

### 4. Bug86

**É o mesmo vermelho de relógio da VERMELHO-DE-BASE, fora da ATELA.** O traceback cai no mesmo método, na linha 241, com `'ok' != 'sem_certidao'`. A cópia cria a célula e as batidas de 09/12 antes de congelar a leitura. A sonda da VERMELHO-DE-BASE registrou que o `post_save` já tinha lavrado `ok` ao criar a saída com o relógio em 10/12. [base.log:2672](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2672) · [base.log:2684](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2684) · [teste da cópia:238](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/tests/test_a2_precedencia.py:238) · [sonda VERMELHO-DE-BASE:7](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/construtor_c8/sobra_wt_bin_r.md:7)

**A cópia é anterior à reaplicação da cura do Bug86.** Comparei os 4.964 arquivos rastreados de `red_c9/base`. O conteúdo coincide com a árvore de `eb3ef00c7`, mais o teste ORM. O hash pedido, `828717693`, já tem o congelamento da fixture em 06/12. O `lanca.sh` só roda as cópias existentes. [RELATO.md:1188](/home/ronald/saas-hasner/app/docs/RELATO.md:1188) · [RELATO.md:1175](/home/ronald/saas-hasner/app/docs/RELATO.md:1175) · [teste no hash pedido:200](/home/ronald/codex_ws/828717693b083b0b1f704c939abe72c933d94138/app/ponto/tests/test_a2_precedencia.py:200) · [lanca.sh:2](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/lanca.sh:2)

### 5. O que falta para devolver

1. **Fechar o RED na base.** Usar uma base com hash registrado e rodar os dois métodos com a chamada compatível, retirando `reler_lote=True` do helper. Registrar a primeira asserção atingida por cada método. Pela leitura, a base já pula antes do supra com impressão igual. Isso pode manter o nominal verde e derrubar `pulo_apos` na contagem de chamadas. O resultado dessa execução está [nao verificado]. As três mortes por asserção já estão demonstradas. [teste ORM:45](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:45) · [cartório da base:1560](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/services/cartorio.py:1560) · [teste ORM:101](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:101) · [handback:7](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/final_c5/handback_verificador.md:7)
2. **Para fechar o handback inteiro**, a medida de dinheiro da `sonda_d3` segue pendente no registro e seu relance espera o aval indicado ali. [handback:6](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/final_c5/handback_verificador.md:6)

## 10/12 08:11 · sessao 50cac87677ea · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: testar a cópia persistida com True, False e o mutante sem a flag | onde: app/escala/services/cadastro_tipo.py:391

## 1. Campos que `copiar_tipo` não preserva

São **32 campos concretos** contando o `id` implícito. A cópia transfere 13 valores da origem, substitui cinco e deixa 14 fora da chamada. `template_pai` é copiado, portanto a cópia fica sob o mesmo pai. `noturno` também é copiado. `TipoEscala` não declara timestamps próprios. `app/escala/models.py:24`, `app/escala/models.py:47`, `app/escala/models.py:203`, `app/escala/models.py:871`, `app/escala/migrations/0001_initial.py:19`, `app/escala/services/cadastro_tipo.py:393`, `app/escala/services/cadastro_tipo.py:402`, `app/escala/services/cadastro_tipo.py:408`.

| Campo | Classificação e resultado na cópia |
|---|---|
| `id` | Proposital. Novo registro com chave própria. `app/escala/migrations/0001_initial.py:19`, `app/escala/services/cadastro_tipo.py:393`. |
| `codigo` | Proposital. Recebe `AUTO` e o `save()` gera o código hierárquico. `app/escala/services/cadastro_tipo.py:411`, `app/escala/models.py:761`. |
| `descricao` | Proposital. Recebe `nome_novo`. `app/escala/services/cadastro_tipo.py:395`. |
| `template_nome` | Proposital. Recebe `nome_novo`. `app/escala/services/cadastro_tipo.py:394`. |
| `is_template` | Proposital. Forçado para `True`. `app/escala/services/cadastro_tipo.py:409`. |
| `editavel` | Proposital. Forçado para `True`. `app/escala/services/cadastro_tipo.py:410`. |
| `nivel` | Derivado de propósito. O `save()` recalcula pela filiação. `app/escala/models.py:155`, `app/escala/models.py:771`. |
| `intervalo_modo` | Derivado de propósito. O `save()` recalcula pelos horários fixos e por `horarios_por_dia`. A perda desse mapa pode mudar o modo na cópia. `app/escala/models.py:103`, `app/escala/models.py:790`. |
| `apelido` | Omissão nominal. Fica vazio pelo default. Intenção de limpar o apelido [nao verificado]. `app/escala/models.py:111`, `app/escala/models.py:114`. |
| `data_ancora` | Omissão de campo legado. Fica nula. A fase cíclica vem da âncora do vínculo. Intenção de omitir [nao verificado]. `app/escala/models.py:135`, `app/escala/models.py:824`. |
| `permite_hora_extra` | Omissão de configuração de alertas. Volta a `False`. `app/escala/models.py:58`, `app/escala/models.py:66`. |
| `he_extra_antes_min` | Omissão de regra de HE fixa. Volta a `0`. `app/escala/models.py:78`. |
| `he_extra_depois_min` | Omissão de regra de HE fixa. Volta a `0`. `app/escala/models.py:83`. |
| `folga_calendario_padrao` | Omissão de configuração de folga. A FK fica nula e o novo tipo perde o calendário oferecido aos novos vínculos. `app/escala/models.py:89`, `app/colaboradores/services/vinculo.py:158`. |
| `intervalo_indenizavel` | Omissão de regra de intervalo. Volta a `False` mesmo com origem `True`. `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:393`. |
| `intervalo_duracao_min` | Omissão de regra de intervalo. Volta a `60`. `app/escala/models.py:110`. |
| `ciclo_dias` | Omissão de regra de jornada. Volta a `7`. `app/escala/models.py:122`, `app/escala/models.py:125`. |
| `perfil_apuracao` | Omissão da referência de apuração. A FK fica nula. `app/escala/models.py:185`. |
| `horarios_por_dia` | Omissão de regra de jornada e intervalo. O mapa fica nulo e a cópia perde os horários específicos por dia. `app/escala/models.py:198`, `app/escala/models.py:224`. |

`blocos_ciclo` fica fora dos 32 por ser uma relação reversa. A cópia também perde esses blocos. `derivar_tipo` tem uma etapa explícita para cloná-los. O dossiê O148 já registrava as perdas do calendário padrão, dos horários por dia e da duração do intervalo. `app/escala/models.py:1524`, `app/escala/services/cadastro_tipo.py:393`, `app/escala/services/cadastro_tipo.py:441`, `app/docs/O148-COMPLEMENTO.md:22`.

## 2. Escritores fora de testes [nao verificado]

**Sim. O wizard é a outra criação ativa que deixa `False` sem perguntar**, inclusive ao criar sob pai `True`. Ele recebe horários e duração, usa ciclo e base do pai e grava o novo objeto com o default da flag. A ajuda do formulário ainda diz que deixar o horário vazio significa intrajornada indenizada. `app/escala/views_wizard.py:18`, `app/escala/views_wizard.py:108`, `app/escala/services/cadastro_tipo.py:154`, `app/escala/services/cadastro_tipo.py:177`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/models.py:108`, `app/templates/escala/wizard_tipo_escala.html:89`.

| Caminho | Operação e efeito na flag |
|---|---|
| View de cópia | Delega ao único `TipoEscala.objects.create` ativo encontrado. O argumento da flag está ausente. `app/escala/views.py:144`, `app/escala/services/cadastro_tipo.py:393`. |
| Wizard e chamado de folga fixa | `salvar_tipo` instancia na criação e chama `tipo.save()`. A edição pelo wizard e a aceitação da folga fixa gravam a instância existente e preservam a flag. `app/escala/views_wizard.py:102`, `app/escala/services/cadastro_tipo.py:177`, `app/escala/services/cadastro_tipo.py:309`, `app/chamados/services/limbo_folgas.py:87`, `app/chamados/services/limbo_folgas.py:92`. |
| Django admin | O `ModelAdmin` padrão expõe o booleano. O formulário permite marcar `True` e aceita a caixa desmarcada como `False`, sem exigir uma escolha explícita. O serviço salva o objeto do formulário. Renderização em execução [nao verificado]. `app/escala/admin.py:7`, `app/core/contratos_estruturais.py:344`, `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:376`. |
| Derivação automática | Carrega a origem inteira, limpa `pk` e `id`, aplica os ajustes e chama `novo.save()`. O chamador atual ajusta horários, duração ou folga e preserva a flag. `app/escala/services/cadastro_tipo.py:429`, `app/escala/services/cadastro_tipo.py:440`, `app/escala/services/escala_auto_executor.py:61`. |
| Reclassificação de base | O `save(update_fields=...)` grava apenas `tipo_base` na linha existente. `app/escala/services/cadastro_tipo.py:136`, `app/ponto/management/commands/diff_reclassificar_partido.py:255`. |
| Prévia do wizard | Segundo `TipoEscala(...)` literal encontrado. Uso em memória, sem `save()`. `app/escala/services/cadastro_tipo.py:420`, `app/escala/views_wizard.py:226`. |
| Migration | A `0018` adicionou a flag com `default=False` às linhas existentes. O levantamento estático encontrou essa alteração de esquema e nenhum `RunPython` de dados para `TipoEscala`. `app/escala/migrations/0018_escala_universal_intervalo.py:18`, `app/core/censo_escritas.py:720`. |
| Importação AEJ | O `get_or_create` legado omitia a flag. A rota atual responde HTTP 410. A sincronização externa via banco é documentada e sua escrita da flag fica [nao verificado]. `app/ponto/legacy/aej_importer.py.disabled:94`, `app/ponto/views.py:58`, `app/ponto/views.py:71`, `app/ponto/legacy/README.md:15`. |

## 3. Quem lê `INT` e quem decide a indenização

- **Tela.** `_estado_intervalo_canonico()` alimenta `nome_canonico_dropdown()` e o helper das tags `rotulo_escala` e `rotulo_escala_texto`. O helper aceita o retorno preenchido do model e reaplica a regra quando recebe `''` ou quando o objeto não tem o método. O HTML mostra o tooltip na lista de tipos, wizard e prévia, Minha Escala, ficha, agenda, vínculo e coluna Escala da tela de fechamento. Busca e seleção também leem o texto do dropdown. `app/escala/models.py:537`, `app/core/templatetags/hasner_filters.py:118`, `app/core/templatetags/hasner_filters.py:181`, `app/core/templatetags/hasner_filters.py:222`, `app/templates/escala/tipos_lista.html:49`, `app/templates/escala/wizard_tipo_escala.html:55`, `app/templates/escala/_wizard_preview.html:4`, `app/templates/escala/minha_escala.html:24`, `app/templates/colaboradores/partials/painel_colaborador.html:73`, `app/templates/colaboradores/partials/agenda_modal.html:25`, `app/templates/colaboradores/partials/painel_vinculo.html:44`, `app/templates/colaboradores/partials/_opcoes_escala.html:3`, `app/templates/ponto/_fech_linha.html:36`, `app/escala/views.py:231`.
- **Motor, PDF e folha.** O motor desta árvore calcula o suprimido pelo mínimo, pela pausa gozada e pela tolerância, sem consultar `INT` nem a flag. Plantão chama o cálculo do 12x36. `periodos_do_dia` repassa a flag como dado. O PDF lê o resumo do espelho e os valores de `INTRAJ` das rubricas diárias. O fechamento grava o total do motor e o TXT emite `intrajornada_diurna` a partir desse total. O oráculo tem conta própria em sombra. `app/ponto/motor_calculo_v2.py:925`, `app/ponto/motor_calculo_v2.py:3074`, `app/ponto/motor_calculo_v2.py:3286`, `app/ponto/motor_calculo_v2.py:3540`, `app/ponto/motor_calculo_v2.py:3831`, `app/ponto/juiz_batida.py:410`, `app/relatorios/pdf_espelho.py:237`, `app/relatorios/pdf_espelho.py:523`, `app/ponto/services/fechamento.py:1243`, `app/folha/export.py:462`, `app/folha/export.py:836`, `app/ponto/calculador/regras.py:862`, `app/ponto/services/fechamento.py:1467`.
- **Confronto com a c16.** Sim, o rótulo contradiz a c16 documentada. Um tipo `False`, das 07h às 19h e sem par fixo válido, recebe `INT` por passar de 240 minutos. A tela afirma “Intrajornada indenizada (turno direto)”, enquanto a c16 registrada no `RELATO` dá zero de indenização com `False` no ramo antigo. O inverso também mostra a diferença de critérios. Um primeiro par fixo válido produz `PAUSA` antes de consultar a flag, inclusive com `True`. O `RELATO` registra os três REDs da c18. Código da worktree c16 e laudo integral da `sonda_frota_c18` [nao verificado]. `app/escala/models.py:560`, `app/escala/models.py:574`, `app/core/templatetags/hasner_filters.py:120`, `app/docs/RELATO.md:1147`, `app/docs/RELATO.md:1149`, `app/docs/RELATO.md:1156`.
- **Juiz único.** Para **“este tipo indeniza o intervalo não batido?”**, a L-031 dá a decisão a `TipoEscala.intervalo_indenizavel`. `True` habilita apenas o suprimido e `False` significa pré-assinalado, sem indenização. Para **“quanto vale este par?”**, a autoridade registrada é `MotorBase.calcular_periodo`. Nesta árvore, a decisão da L-031 ainda carece de leitor financeiro. No confronto com a c16, há dois critérios que dão respostas diferentes ao usuário, o cadastro na apuração e a heurística na tela. A heurística tem efeito de apresentação. `app/docs/LEIS.md:79`, `app/core/juizes.py:1221`, `app/ponto/motor_calculo_v2.py:925`, `app/docs/RELATO.md:1149`, `app/core/templatetags/hasner_filters.py:118`.

## 4. REDs da cópia

Use dois originais persistidos com a mesma jornada válida, por exemplo 12x36 das 07h às 19h, duração de 60 minutos e sem par fixo. Declare a flag explicitamente em cada origem. Chame `copiar_tipo`, confirme que nasceu outro `id` e recarregue a cópia do banco para ler o booleano. O teste atual da rota verifica a criação e a filiação, sem verificar o booleano. `app/escala/tests/test_cadastro_tipo_service.py:31`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/tests/test_ui_editar_raiz.py:124`.

| Caso | Base atual | Com a cura | Mutante que remove só a passagem da flag |
|---|---|---|---|
| Origem `True`, cópia deve persistir `True`. | **RED**, persiste `False`. | Verde. | **RED**, volta a persistir `False`. `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:393`. |
| Origem `False`, cópia deve persistir `False`. | Verde. | Verde. | Verde. Este controle derruba a implementação que fixa `True`. `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:393`. |

Resultados esperados por leitura estática. Execução dos REDs e do mutante [nao verificado].

## 10/12 08:10 · sessao d25aa3ea726d · - · - · origem=Ronald (tmux)

O censo encontrou 32 campos concretos, contando o `id` implícito. `copiar_tipo` transfere 13 valores da origem, substitui cinco e deixa 14 fora da chamada. [app/escala/models.py:24,47–211] [app/escala/migrations/0001_initial.py:19] [app/escala/services/cadastro_tipo.py:391–412]

| Campo | Classificação |
|---|---|
| `id` | Identidade nova, atribuída ao inserir. `id` é `BigAutoField`. [app/escala/migrations/0001_initial.py:19] [app/escala/services/cadastro_tipo.py:393] |
| `template_nome`, `descricao` | Renomeação explícita. Ambos recebem `nome_novo`. [app/escala/models.py:48,130] [app/escala/services/cadastro_tipo.py:394–395] |
| `codigo` | Identidade nova por desenho. Recebe `AUTO` e o modelo gera o código hierárquico. [app/escala/models.py:47,761–770] [app/escala/services/cadastro_tipo.py:411] |
| `is_template`, `editavel` | Metadados definidos explicitamente como `True`. [app/escala/models.py:126,177] [app/escala/services/cadastro_tipo.py:409–410] |
| `nivel` | Metadado hierárquico recalculado com base no pai. [app/escala/models.py:155,771–775] |
| `apelido` | Rótulo nominal, fica vazio. Intenção da omissão [nao verificado]. [app/escala/models.py:111–114] [app/escala/services/cadastro_tipo.py:393–412] |
| `data_ancora` | Campo legado omitido, fica nulo. A fase do ciclo vem do vínculo. Intenção da omissão [nao verificado]. [app/escala/models.py:135–139,824–829] [app/ponto/motor_calculo_v2.py:2563–2574] |
| `intervalo_modo` | Derivação deliberada dos horários escalares e `horarios_por_dia`. Pode mudar na cópia se a pausa só existia em `horarios_por_dia`. [app/escala/models.py:103,233–241,776–794] [app/escala/services/cadastro_tipo.py:393–412] |
| `permite_hora_extra` | Omissão de configuração. Cai para `False`, reativando a sinalização de batida tardia quando a origem a dispensava. [app/escala/models.py:58–66] [app/ponto/management/commands/processar_alertas_turno.py:135] [app/escala/services/cadastro_tipo.py:393–412] |
| `he_extra_antes_min`, `he_extra_depois_min` | Omissões de jornada. Cada autorização de extra fixa volta a zero. [app/escala/models.py:78–86,324] [app/escala/services/cadastro_tipo.py:393–412] |
| `folga_calendario_padrao` | Omissão de folga. A FK fica nula e deixa de fornecer o calendário padrão para novos vínculos. [app/escala/models.py:87–93] [app/colaboradores/services/vinculo.py:152–163] [app/docs/O148-COMPLEMENTO.md:22–24] |
| `intervalo_indenizavel` | Omissão de intervalo. A autorização `True` cai para `False`. [app/escala/models.py:106–108] [app/escala/services/cadastro_tipo.py:393–412] |
| `intervalo_duracao_min` | Omissão de intervalo. A duração volta a 60. [app/escala/models.py:109–110] [app/docs/O148-COMPLEMENTO.md:22–24] |
| `ciclo_dias` | Omissão de configuração do ciclo personalizado. O tamanho volta a sete. [app/escala/models.py:122–125,503,515–519] [app/escala/services/cadastro_tipo.py:393–412] |
| `perfil_apuracao` | Omissão de configuração de apuração. A FK volta a nulo, que indica o perfil padrão no cadastro. [app/escala/models.py:185–192] [app/escala/services/cadastro_tipo.py:393–412] |
| `horarios_por_dia` | Omissão de jornada. A cópia perde os horários e pausas específicos e, na personalizada, também perde a definição dos dias de trabalho. [app/escala/models.py:198–211,326–345,862–867] [app/docs/O148-COMPLEMENTO.md:22–24] |

`template_pai` e `noturno` passam da origem para a cópia. A classe termina em `app/escala/models.py:868` e seus campos não incluem timestamps ou M2M. `blocos_ciclo` pertence à relação reversa de `TipoEscalaBloco`. `copiar_tipo` deixa esses registros na origem, enquanto `derivar_tipo` os duplica. [app/escala/services/cadastro_tipo.py:402,408,425–448] [app/escala/models.py:24,47–211,868,1515–1526]

Para o RED, usar dois tipos 12x36 válidos e persistidos com 07h–19h e flag explicitamente `True` em um e `False` no outro. Em cada caso, chamar `copiar_tipo`, recarregar a nova linha e conferir sua PK distinta e sua flag persistida. A base e o mutante que remove a passagem do campo falham somente no `True`; a cura passa nos dois casos; o controle `False` também detecta uma cura que fixe `True`. A leitura da flag evita que `INT` mascare o defeito. O teste de rota existente cobre duplicação e redirecionamento. [app/escala/models.py:108,574,608–618] [app/escala/services/cadastro_tipo.py:391–412] [app/escala/views.py:144–152] [app/escala/tests/test_ui_editar_raiz.py:124–132] [nao verificado]

O checkout lido ainda calcula indenização sem consumir a flag, no v2 e na releitura v3. Os registros da c16 descrevem a mudança no ramo antigo e a regra `False` sem indenização. O modelo e o rótulo HTML, inclusive no fechamento visual do ponto, seguem emitindo `INT` com `False` e turno direto acima de quatro horas. O PDF e a exportação consomem a rubrica calculada. [app/ponto/motor_calculo_v2.py:925–930,3068–3092,3831–3834] [app/ponto/calculador/periodo.py:307–331,768–771] [app/docs/RELATO.md:1149,1156] [app/docs/LEIS.md:79] [app/escala/models.py:554–576] [app/core/templatetags/hasner_filters.py:118–124,181–205] [app/templates/ponto/_fech_linha.html:36] [app/relatorios/pdf_espelho.py:453,533] [app/folha/porta_export.py:351] [app/folha/export.py:462]

## 10/12 08:09 · sessao 60389c659c2d · - · - · origem=Ronald (tmux)

**Outro nascimento silencioso ativo:** o wizard cria `TipoEscala` com `intervalo_indenizavel=False`, inclusive sob um pai `True`. O formulário pede horários e duração, o payload omite a flag e a porta só usa ciclo/base do pai no construtor. Na edição, a instância existente conserva a flag. O texto do wizard ainda promete “intrajornada indenizada” ao deixar o horário vazio. `app/templates/escala/wizard_tipo_escala.html:88-99`, `app/escala/views_wizard.py:18-60`, `app/escala/views_wizard.py:98-109`, `app/escala/services/cadastro_tipo.py:143-180`, `app/escala/services/cadastro_tipo.py:231-269`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/models.py:108`.

| Sítio | Operação e efeito na flag |
|---|---|
| Cópia da lista | Único `TipoEscala.objects.create` ativo encontrado. A view fornece origem e novo nome. A lista de argumentos omite a flag, o que aplica `False`. `app/escala/views.py:144-151`, `app/escala/services/cadastro_tipo.py:391-412`, `app/escala/models.py:108`. |
| Wizard | Único construtor ativo encontrado com gravação pelo próprio serviço. Usa `TipoEscala(...)` na criação e `tipo.save()` na criação/edição. `app/escala/services/cadastro_tipo.py:177-180`, `app/escala/services/cadastro_tipo.py:308-309`. |
| Django admin | `TipoEscalaAdmin` é `ModelAdmin` padrão, sem restrição da lista de campos. O booleano fica disponível no ModelForm como checkbox com valor inicial `False`, e a porta salva o objeto do formulário. Portanto permite `True`, mas aceita desmarcado sem escolha afirmativa. Renderização/POST em execução [nao verificado]. `app/escala/admin.py:7-15`, `app/escala/models.py:108`, `app/escala/services/cadastro_tipo.py:376-379`. |
| Derivação automática | Carrega uma linha existente, limpa `pk`/`id`, aplica ajustes, grava e copia blocos. O chamador passa ajustes A7/A4/folga, preservando a flag. `app/escala/services/cadastro_tipo.py:425-449`, `app/escala/services/escala_auto_executor.py:61-84`, `app/escala/services/escala_auto_executor.py:101-103`. |
| Reclassificação | `save(update_fields=['tipo_base'])` na linha existente. O comando pode simular com rollback ou aplicar com commit. `app/escala/services/cadastro_tipo.py:118-139`, `app/ponto/management/commands/diff_reclassificar_partido.py:253-255`, `app/ponto/management/commands/diff_reclassificar_partido.py:274-294`. |
| Chamado de folga fixa | A view do chamado leva a `salvar_tipo` com uma instância carregada e payload da folga. Mantém a flag. `app/chamados/views.py:432`, `app/chamados/services/limbo_folgas.py:87-95`, `app/escala/services/cadastro_tipo.py:309`. |
| Prévia do wizard | Segundo construtor literal encontrado, `TipoEscala(**campos)` em memória. A view retorna o fragmento sem gravação. `app/escala/services/cadastro_tipo.py:420-422`, `app/escala/views_wizard.py:226-266`. |
| Importação AEJ | O `get_or_create` histórico omite a flag. O arquivo está desativado e a rota responde 410. Dump/psql externo é mencionado, comportamento externo [nao verificado]. `app/ponto/legacy/aej_importer.py.disabled:83-103`, `app/ponto/urls.py:9`, `app/ponto/views.py:55-72`, `app/ponto/legacy/README.md:13-17`. |
| Migration | `0018` adiciona o booleano com `default=False`, preenchendo as linhas anteriores durante a alteração de esquema. Nenhum `RunPython` de `TipoEscala`, fixture ou escritor ativo de import encontrado no recorte local. `app/escala/migrations/0018_escala_universal_intervalo.py:12-27`, `app/core/portas.py:467-478`, `app/core/censo_escritas.py:720-743`. |

O scanner AST da árvore produtiva apontou `cadastro_tipo.py:136,177,393,422,440`. A conferência manual acrescentou os `save()` de wizard e admin em `:309` e `:379`, que o scanner não atribuiu ao modelo. `app/core/censo_escritas.py:720-743`, `app/escala/services/cadastro_tipo.py:136`, `app/escala/services/cadastro_tipo.py:177`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:379`, `app/escala/services/cadastro_tipo.py:393`, `app/escala/services/cadastro_tipo.py:422`, `app/escala/services/cadastro_tipo.py:440`.

O teste existente da cópia pela rota verifica redirect, mesma filiação e incremento de registros. A flag fica sem asserção. `app/escala/tests/test_ui_editar_raiz.py:124-132`.

## 10/12 08:09 · sessao 52be2bcbdd60 · - · - · origem=Ronald (tmux)

**O estado `INT` é um rótulo de tela e pode afirmar indenização para um tipo `False`.** Um primeiro par de pausa válido retorna `PAUSA` antes da leitura da flag. Sem esse par, a duração bruta superior a 240 minutos basta para retornar `INT`, inclusive com `intervalo_indenizavel=False`. A tag HTML traduz `INT` no tooltip “Intrajornada indenizada (turno direto)”. Isso diverge da c16 nos casos de intervalo não batido em que `False` implica zero indenização. O RELATO registra a decisão e a alteração na worktree da c16. [`app/escala/models.py:554`]( /home/ronald/codex_ws/010f4dc4bf61c7c1df3f7ed953d62af00eacf614/app/escala/models.py:554), `app/core/templatetags/hasner_filters.py:118`, `app/docs/RELATO.md:1149`, `app/docs/RELATO.md:1156`.

- **Tela:** o estado chega às tags `rotulo_escala` e `rotulo_escala_texto` e ao texto de busca e seleção de escala. O helper da tag aceita o resultado do model quando é preenchido e reaplica a fórmula quando ele é vazio ou quando o objeto não tem o método. São consumidores a lista de tipos, wizard e prévia, Minha Escala, ficha, agenda, vínculo e a coluna Escala da tela de fechamento. `app/core/templatetags/hasner_filters.py:98`, `app/core/templatetags/hasner_filters.py:181`, `app/core/templatetags/hasner_filters.py:222`, `app/escala/models.py:537`, `app/escala/views.py:231`, `app/templates/escala/tipos_lista.html:49`, `app/templates/escala/wizard_tipo_escala.html:55`, `app/templates/escala/_wizard_preview.html:4`, `app/templates/escala/_wizard_preview.html:12`, `app/templates/escala/minha_escala.html:24`, `app/templates/colaboradores/partials/vinculo_row.html:28`, `app/templates/colaboradores/partials/agenda_modal.html:25`, `app/templates/colaboradores/partials/painel_colaborador.html:73`, `app/templates/colaboradores/partials/painel_vinculo.html:44`, `app/templates/colaboradores/partials/_opcoes_escala.html:3`, `app/templates/ponto/_fech_linha.html:36`.
- **PDF e folha:** o cartão usa o resumo do espelho e os valores das rubricas diárias para a coluna `INTRAJ`. A folha mapeia `FechamentoMensal.horas_intra_indenizada` para `intrajornada_diurna` e emite o TXT a partir desse evento. A coluna Escala no fechamento usa o rótulo visual e as rubricas usam o valor apurado. `app/relatorios/pdf_espelho.py:237`, `app/relatorios/pdf_espelho.py:453`, `app/relatorios/pdf_espelho.py:523`, `app/ponto/services/espelho.py:1342`, `app/folha/export.py:462`, `app/folha/export.py:836`, `app/ponto/services/fechamento.py:1243`, `app/templates/ponto/_fech_linha.html:34`.
- **Juiz:** a L-031 dá ao campo `TipoEscala.intervalo_indenizavel` a autoridade sobre a elegibilidade por tipo quando falta a batida. `periodos_do_dia` apenas repassa a flag. A autoridade declarada do valor é `MotorBase.calcular_periodo`. Nesta árvore o motor calcula o suprimido sem consultar a flag. A c16, registrada em outra worktree, aplica `False` como zero nos ramos citados pelo pedido, com os três REDs da c18 apontados no RELATO. Há dois critérios expostos, o rótulo visual e a elegibilidade da c16, e um juiz oficial do valor. O oráculo também calcula a rubrica, em lavratura separada da usada para pagamento. `app/docs/LEIS.md:79`, `app/ponto/juiz_batida.py:374`, `app/ponto/juiz_batida.py:410`, `app/core/juizes.py:1212`, `app/core/juizes.py:1221`, `app/ponto/motor_calculo_v2.py:925`, `app/ponto/motor_calculo_v2.py:3074`, `app/docs/RELATO.md:1147`, `app/docs/RELATO.md:1149`, `app/docs/RELATO.md:1156`, `app/ponto/calculador/regras.py:856`, `app/ponto/services/fechamento.py:1467`.

## 10/12 08:03 · sessao 4095fc02d183 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: achado 2 | proximo: medir a c16 na sombra por competência e conferir a origem dos False | onde: app/escala/models.py:574, app/escala/services/cadastro_tipo.py:393

As contagens vêm do raspado fornecido. A reexecução de `sonda_frota_c18.py` está [nao verificado]. Na cópia, `motor_calculo_v2.py:2124–2132` comenta o recorte de intervalos à janela efetiva. A leitura da flag pela c16 foi analisada conforme a descrição da tarefa. [app/ponto/motor_calculo_v2.py:2124](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/ponto/motor_calculo_v2.py:2124)

### (a) Vínculos vivos em `False`

| Empresa | Vínculos | Fonte |
|---|---:|---|
| 1 | 2 | Raspado (2) [nao verificado] |
| 2 | 324 | Raspado (2) [nao verificado] |
| 3 | 62 | Raspado (2) [nao verificado] |
| 4 | 17 | Raspado (2) [nao verificado] |
| **Total** | **405** | Soma do raspado (2) [nao verificado] |

O raspado (2b) informa **405 colaboradores só `False`** e **0 com ambas as flags** [nao verificado].

### (b) Teto de intrajornada indenizada gravada para colaboradores só `False`

| Recorte | Dias | Colaboradores | Horas | Fonte |
|---|---:|---:|---:|---|
| 10/2026 | [nao verificado] | 158 | 582,30 | `FechamentoMensal`, raspado (4) [nao verificado] |
| 11/2026 | [nao verificado] | 191 | 702,22 | `FechamentoMensal`, raspado (4) [nao verificado] |
| 12/2026 | [nao verificado] | 165 | 438,66 | `FechamentoMensal`, raspado (4) [nao verificado] |
| Janela de 60 dias | 3.100 | 251 | 2.612,97 | `DiaPago`, raspado (3) [nao verificado] |

As três competências somam **1.723,18 h**. Os dias por competência, o total de colaboradores distintos no trimestre, a quitação em folha e a parcela que a c16 efetivamente zeraria estão [nao verificado].

### (c) Outro leitor da flag

**Sim.** Sem pausa fixa válida, `_estado_intervalo_canonico()` pode devolver `INT` com `False` se a jornada passar de 240 minutos. O filtro de interface repete a condição e exibe “Intrajornada indenizada (turno direto)”. Com a c16 descrita, o rótulo pode indicar indenização para uma escala cujo `False` zera a indenização nos ramos afetados. A incidência em produção está [nao verificado]. [app/escala/models.py:554](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/models.py:554), [app/core/templatetags/hasner_filters.py:203](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/core/templatetags/hasner_filters.py:203), [app/core/templatetags/hasner_filters.py:120](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/core/templatetags/hasner_filters.py:120)

### (d) Indício de `False` por default

**Sim.** A migração adiciona a flag com default `False`, e `copiar_tipo()` cria a cópia sem passar a flag da origem. Assim, até uma cópia de um tipo `True` nasce `False` por esse caminho. Quantos vínculos vivos receberam o valor assim está [nao verificado]. [app/escala/migrations/0018_escala_universal_intervalo.py:18](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/migrations/0018_escala_universal_intervalo.py:18), [app/escala/models.py:108](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/models.py:108), [app/escala/services/cadastro_tipo.py:391](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/services/cadastro_tipo.py:391)

O raspado (1) traz **344 `False` e 63 `True`**. O ciclo `12x36` tem **103 `False` e 35 `True`**, `24x48` tem **2 e 2**, e `intermitente` tem **11 e 0** [nao verificado]. O recorte por `tipo_base='plantao'`, o cruzamento por ciclo com vínculos vivos e a origem de cada `False` em uso estão [nao verificado]. [app/escala/models.py:159](/home/ronald/codex_ws/8679cbf73b919a35463a4b31e80a338f5cbaec79/app/escala/models.py:159)

## 10/12 07:55 · sessao cfd78d220183 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar o RED-CERTO e a suíte, depois encaminhar ao opus verificador | onde: ponto/tests/test_feriado_sem_limite_do_suprimido.py:327

A cura declara `intervalo_indenizavel=True` no `TipoEscala` real de cada cenário pedido. F7e e F10h também recebem `True` nas fixtures compartilhadas com os pinos. Os docstrings dos medidos pressupõem um cadastro que indeniza a supressão. Os pinos continuam cobrando o reconhecimento da pausa gozada, com os `expectedFailure` preservados. `docs/LEIS.md:79`, `ponto/tests/test_o280_bateria_da_lei.py:1632`, `:1652`, `:1673`, `:1687`, `:3868`, `:3883`, `:3895`.

### Fixtures e controles com `False`

| Caso | Fixture mudada | Controle com `False` |
|---|---|---|
| C8 comp. 10 e 11, dois pares | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:529` | Folga-feriado em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` e dois turnos em `ponto/tests/test_he_intra_dobrada.py:464` |
| C8 comp. 10 e 11, par de 7 h | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:537` | Folga-feriado com par acima de 6 h, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| C8 comp. 10 e 11, par de 18 h | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:544` | Folga-feriado com par acima de 6 h, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| PR1 | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:311` | Mesmas batidas na via LIMBO, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327`, e via regular com declarado zero, `:342` |
| PR2 | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:316` | Mesmas batidas e mesma via LIMBO, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| PR3 | `FSLS-6X1`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:323` | Folga-feriado em `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` e dois turnos em `ponto/tests/test_he_intra_dobrada.py:464` |
| B-O272 e B-O272b | `D12`, `ponto/tests/test_o280_bateria_da_lei.py:2631`, `:2679` | Veto geométrico e dois turnos, `ponto/tests/test_he_intra_dobrada.py:464` |
| B-SOBRA | `D12`, `ponto/tests/test_o280_bateria_da_lei.py:2860` | Par 12x36 sem pausa, `ponto/tests/test_he_intra_dobrada.py:78` |
| F11c | `COM`, `ponto/tests/test_o280_bateria_da_lei.py:1815` | Folga-feriado promovida com par acima de 6 h, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| F7e e F10h | `COM` e `N12`, `ponto/tests/test_o280_bateria_da_lei.py:3870`, `:1634` | Dois turnos em Comercial e 12x36, `ponto/tests/test_he_intra_dobrada.py:464` |
| Noturno da primeira fatia 6x1 | Tipo da fatia 6x1, `ponto/tests/test_feriado_um_juiz_porta.py:359` | Folga-feriado promovida com par acima de 6 h, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:327` |
| Plantões de 26 h, inclusive C4 | Tipo 24x48, `ponto/tests/test_feriado_um_juiz_porta.py:1100`, `:1109`, `:1115` | Plantão de 26 h com as batidas do C4, `ponto/tests/test_feriado_um_juiz_porta.py:1122` |
| BUG100 sem gozo | `B100-12x36`, `ponto/tests/test_bug100_intra_da_autoridade.py:132` | Pausa por duração sem batida, `ponto/tests/test_he_intra_dobrada.py:139`, e par noturno 19h–07h, `ponto/tests/test_noturno_desconta_intervalo.py:66` |
| RAMO2-B `piso_sem_previsto` | `SEM_PREVISTO_3605`, `ponto/tests/test_ramo2b_c2_base_da_he.py:351` | Mesma célula com `trabalha=None`, mesmas batidas e base de 360,5 min, `ponto/tests/test_ramo2b_c2_base_da_he.py:364` |

### RED-CERTO

Mutante para os três testes novos: em `ponto/motor_calculo_v2.py:2128`, substituir a atribuição por `sem_desconto = apurar_suprimido`. A saída de `:2132` volta a abrir a apuração do suprimido para esses cadastros `False`. A sonda em memória, com as entradas dos três casos e dependências substituídas, devolveu `(0, (), 0)` na c16 e `(None, (), 0)` no mutante. `ponto/motor_calculo_v2.py:2083`, `:2124`, `:2128`, `:2132`.

| RED novo | Motivo esperado da falha com o mutante |
|---|---|
| Folga-feriado LIMBO | O par de 540 min volta a gerar intra na apuração comercial. A asserção cobra zero no mensal e no DiaPago. `ponto/motor_calculo_v2.py:3627`, `:3640`, `ponto/tests/test_feriado_sem_limite_do_suprimido.py:333` |
| Plantão de 26 h | O plantão volta a apurar a intra do par pelo motor 12x36. A primeira rubrica cobrada é intra zero. `ponto/motor_calculo_v2.py:3162`, `:3186`, `:3933`, `ponto/tests/test_feriado_um_juiz_porta.py:1125` |
| Previsto indeterminado | A base de 360,5 min volta a abrir a apuração. O teste cobra intra zero no par e no oráculo. `ponto/motor_calculo_v2.py:3169`, `:3186`, `ponto/calculador/regras.py:858`, `ponto/tests/test_ramo2b_c2_base_da_he.py:375` |

A checagem estática compilou os cinco módulos e comparou as asserções, os docstrings e os decoradores existentes com a base. A execução integrada dos testes e do mutante pelo Django está [nao verificado]. A certificação fica com o Code e o opus verificador. `docs/PROMPTS.md:3225`, `docs/LEIS.md:147`.

LEI-AKITA: origem=ponto/motor_calculo_v2.py:2083 e :2128, testemunha=escala/servico_jornada.py:15 e escala/alimentacao.py:240 selecionam o vínculo cujo TipoEscala.intervalo_indenizavel está em escala/models.py:108, RED=ponto/tests/test_feriado_sem_limite_do_suprimido.py:327; ponto/tests/test_feriado_um_juiz_porta.py:1122; ponto/tests/test_ramo2b_c2_base_da_he.py:364; ponto/tests/test_he_intra_dobrada.py:464, quem-mais-le=ponto/motor_calculo_v2.py:3146 e :3618; ponto/calculador/alimentacao.py:173 e :522; ponto/calculador/regras.py:714 e :858; ponto/services/dia_pago.py:154; ponto/services/fechamento.py:1243; folha/porta_export.py:353, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (docs/GLOSSARIO.md:11)

### Arquivos mudados e labels exatos

**`ponto/tests/test_feriado_sem_limite_do_suprimido.py`**

- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp10Test.test_C8_RED_dois_pares_S60_os_diurnos_do_outro_par_saem_e_a_noturna_cheia_fica` (`:526`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp10Test.test_C8_RED_um_par_S60_o_insumo_e_a_noturna_cheia` (`:533`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp10Test.test_C8_RED_par_longo_com_prorrogacao_S60` (`:540`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp11Test.test_C8_RED_dois_pares_S60_os_diurnos_do_outro_par_saem_e_a_noturna_cheia_fica` (`:526`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp11Test.test_C8_RED_um_par_S60_o_insumo_e_a_noturna_cheia` (`:533`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.MesmaGeometriaComp11Test.test_C8_RED_par_longo_com_prorrogacao_S60` (`:540`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.PromocaoDaFolgaFeriadoTest.test_PR1_escala_certa_folga_feriado_sem_o_suprimido` (`:309`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.PromocaoDaFolgaFeriadoTest.test_PR2_escala_errada_LIMBO_promovida_sem_o_suprimido` (`:315`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.PromocaoDaFolgaFeriadoTest.test_PR3_noturna_os_diurnos_de_outro_par_saem_primeiro` (`:320`)
- `ponto.tests.test_feriado_sem_limite_do_suprimido.PromocaoDaFolgaFeriadoTest.test_RED_L031_folga_feriado_LIMBO_com_flag_false_nao_indeniza` (`:327`)

**`ponto/tests/test_o280_bateria_da_lei.py`**

- `ponto.tests.test_o280_bateria_da_lei.BugsTest.test_B_O272_intervalo_fora_da_janela_nao_desconta_duas_vezes` (`:2597`)
- `ponto.tests.test_o280_bateria_da_lei.BugsTest.test_B_O272b_com_a_janela_LIGADA_o_recorte_nao_desconta_duas_vezes` (`:2638`)
- `ponto.tests.test_o280_bateria_da_lei.BugsTest.test_B_SOBRA_batida_no_raio_da_ponta_nao_vira_marco_de_intervalo` (`:2848`)
- `ponto.tests.test_o280_bateria_da_lei.FronteiraTest.test_F11c_promocao_ft_feriado_leva_a_parte_noturna_para_a_folha` (`:1790`)
- `ponto.tests.test_o280_bateria_da_lei.FronteiraTest.test_F10h_GEMEO_MEDIDO_a_cauda_do_feriado_conta_sozinha_hoje` (`:1642`)
- `ponto.tests.test_o280_bateria_da_lei.FronteiraTest.test_F10h_INTERVALO_a_pausa_entre_pares_nao_e_suprimida` (`:1674`)
- `ponto.tests.test_o280_bateria_da_lei.FronteiraTest.test_F10h_PINADO_a_cauda_do_feriado_leva_a_prorrogacao_da_jornada` (`:1688`)
- `ponto.tests.test_o280_bateria_da_lei.V3Familia2Test.test_v3_F7e_GEMEO_MEDIDO_a_pausa_na_borda_vira_DOIS_turnos` (`:3874`)
- `ponto.tests.test_o280_bateria_da_lei.V3Familia2Test.test_v3_F7e_PINADO_o_descanso_que_HOUVE_nao_se_indeniza` (`:3896`)

**`ponto/tests/test_feriado_um_juiz_porta.py`**

- `ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_noturno_legal_da_fatia_6x1_e_lido_nas_duas_lavras` (`:355`)
- `ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_split_do_plantao_de_26h_e_subconjunto` (`:1109`)
- `ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_c4_plantao_de_21h_a_23h_tem_25h_noturnas_no_mensal_e_nas_lavras` (`:1115`)
- `ponto.tests.test_feriado_um_juiz_porta.FeriadoUmJuizPortaTest.test_RED_L031_plantao_na_folga_feriado_com_flag_false_nao_indeniza` (`:1122`)

**`ponto/tests/test_bug100_intra_da_autoridade.py`**

- `ponto.tests.test_bug100_intra_da_autoridade.ConservacaoTest.test_MORDE_quem_nao_gozou_intervalo_NENHUM_segue_indenizado` (`:128`)

**`ponto/tests/test_ramo2b_c2_base_da_he.py`**

- `ponto.tests.test_ramo2b_c2_base_da_he.Ramo2bC2BaseDaHeTest.test_RED_piso_sem_previsto_le_a_base_bruta_da_he` (`:343`)
- `ponto.tests.test_ramo2b_c2_base_da_he.Ramo2bC2BaseDaHeTest.test_RED_L031_previsto_indeterminado_com_flag_false_nao_indeniza` (`:364`)

## 10/12 07:48 · sessao 576d2b5b6a5a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code confere suite, RED e mutantes e encaminha ao opus | onde: app/api/views.py:1927

LEI-AKITA: origem=app/api/views.py:1927, app/ponto/views.py:1666, app/chamados/services/passivo_validado.py:118 e :386, testemunha=dia_do_fato app/chamados/juizes.py:90, _k6_que_barra app/chamados/services/materializacao.py:895, dia_do_turno_da_batida app/ponto/turnos.py:2985, RED=app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:106 e app/chamados/tests/test_dia_batida_c1.py:146 e :164, quem-mais-le=censo abaixo, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11)

**RED-CERTO.** Os três testes novos passaram na cópia. Na base `ca8c1116b813ba7f51a029ef8f667b0f933adbb4`, deram quatro `FAIL`, dois deles no teste da PWA. Cada mutante foi aplicado isoladamente em memória e reproduziu as falhas do seu item.

| Item | `FAIL` na base e no mutante | Trecho restaurado pelo mutante |
|---|---|---|
| 1 | A PWA vinculou o chamado avulso `#3` em vez da cobrança `#1` e respondeu `200` quando havia duas cobranças, com `400` esperado. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:106` | Busca por `contexto_json__data_turno` ou `criado_em__date`, módulos fixos e `.first()`. `app/api/views.py:1927` |
| 2 | `erros` veio vazio para a metade de intervalo sem `data_evento`. O juiz devolveu `bloqueada_sem_dia_do_fato` e o motivo da recusa. `app/chamados/tests/test_dia_batida_c1.py:146` | Guarda `exportada and p.data_evento is not None and k6_consulta_a_pergunta(p)`. `app/chamados/services/passivo_validado.py:386` |
| 4 | O lote agrupou a saída da madrugada em `21/11`. O juiz atribuiu a saída ao turno de `20/11`. `app/chamados/tests/test_dia_batida_c1.py:164` | `timezone.localdate(ts)` no ramo sem batida de origem. `app/chamados/services/passivo_validado.py:118` |

A PWA usa o serviço extraído do web e aceita uma cobrança única sem célula quando `dia_do_fato` responde. O formulário web sem PK exige célula. No passivo, o lote reapresenta o instante e o tipo vindos do classificador. Se o juiz devolver `None`, a pergunta recebe `DATA_EM_DISPUTA`. `app/ponto/services/justificativa.py:16`, `app/ponto/views.py:1666`, `app/chamados/services/vigia_carimbo.py:65`, `app/chamados/services/passivo_validado.py:105`

**Censo quem-mais-le**

- `processar_alertas_turno` usa a chave de data no cria-ou-pega e entrega o chamado à justificativa automática. O mesmo comando busca por data para resolver chamados de turno. São o emissor e o fechamento automático, fora dos POSTs. `app/ponto/management/commands/processar_alertas_turno.py:153`, `:316`, `:335`, `:392`
- `_cascata_do_turno` consulta `data_turno` e `criado_em__date` para fechar chamados na materialização retroativa do DP. `processar_alertas_avancados` e `emitir_turno_aberto_retroativo` também buscam chamados por data para escalonamento ou emissão. Esses atos ficaram fora da cura. `app/ponto/services/justificativa.py:71`, `:547`, `app/ponto/management/commands/processar_alertas_avancados.py:100`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:120`
- A busca `cobranca_viva_do_dia` já lê `dia_do_fato` para o ciclo do chamado. A validação e a materialização já chamam `_k6_que_barra`. Os leitores de BUG-PAR-103 e de estoque leem `competencia_do_fato` para a devolução, o veto de estoque ou a listagem. A montagem paralela da guarda de plantio encontrada foi a de `reparar`. `app/chamados/juizes.py:2445`, `app/chamados/services/validacao.py:235`, `:377`, `:440`, `app/chamados/services/materializacao.py:351`, `:938`, `app/chamados/management/commands/bug_par_103.py:59`, `:76`, `:122`, `app/chamados/management/commands/estoque_ato_x_coluna.py:37`, `app/chamados/models.py:5272`

**Arquivos mudados.** `app/api/views.py:1927`, `app/ponto/views.py:1666`, `app/ponto/services/justificativa.py:16`, `app/chamados/services/passivo_validado.py:105`, `app/chamados/services/vigia_carimbo.py:65`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:106`, `app/chamados/tests/test_dia_batida_c1.py:44`, `app/ponto/tests/test_cadastro_futuro_c5e.py:213`, `app/ponto/tests/test_dia_batida_leitores_c10.py:49`, `app/ponto/tests/test_justificativa_celula_c14.py:27`, `app/ponto/tests/test_justificativa_entrada_c13.py:102`.

**Execução local.** 77 testes nos módulos tocados e 29 regressões adicionais passaram sem banco. Suite inteira, integração com banco e incidência em produção `[nao verificado]`. A certificação segue com Code e opus. `app/docs/LEIS.md:147`

_11313 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
