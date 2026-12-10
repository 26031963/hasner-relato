# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 12:36** · publicado em **10/12/2026 12:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 12:36 · sessao 287572eba1ac · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Entreguei a c13 com as quatro correções do laudo e a revalidação da guarda antes de gravar a foto de folgas. O `r.md` reúne a linha LEI-AKITA, o censo de leitores, os arquivos alterados e os comandos. [Relatório da c13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:10)

**Verificação local:** 283 testes sem banco passaram. Os 13 testes novos falharam na base pelos motivos esperados, e os 18 mutantes foram rejeitados. [REDs e rodapés](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:22) [nao verificado]

A execução ampliada encontrou um erro de ambiente por falta de `django.db`. ORM, PostgreSQL e produção [nao verificado]. A certificação segue com Code e opus. [Limites da execução](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:112)

## 10/12 12:35 · sessao 6680ff11da0b · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 6 | proximo: alinhar grade e HE ao desconto do motor, corrigir o noturno e cobrir o dia sem janela no partido | onde: app/escala/utils.py:1756

A c24 corrige o leitor compartilhado da ata e do motor no caso central. Na sonda em memória, o DNA antigo com bordas passou de **0 para 60**, o DNA de duração com grade passou de **90 para 60 na ata**, e o zero explícito permaneceu em **0**. A c24 remove a consulta paralela ao template pela ata. A íntegra do `verif_c23` está [nao verificado]. A correspondência dos quatro pontos abaixo segue o anexo do construtor. `app/ponto/juiz_batida.py:128`, `app/ponto/juiz_batida.py:372`, `app/ponto/motor_calculo_v2.py:2136`.

1. **Célula, espelho e folha ainda divergem.** Para 19h–07h com 60 por duração, o motor elegível apura 660. A grade soma os segmentos entre marcos e entrega 720 de previsto. Também calcula o realizado sem passar o desconto por par. O cartório grava esses números, o leitor da célula os prefere e o fechamento os usa em `minutos_previstos` e `minutos_realizados`. Isso alcança atas novas. O realizado do espelho recebe o carimbo por duração, mas exclui os carimbos com janelas e pode subtrair só a primeira pausa fixa. Há também desconto duplo na interseção de janelas sobrepostas, caso cheguem ao motor. Duas janelas de 60 com 30 de sobreposição somam 120 no trabalhado, embora cubram 90. Ocorrência em produção [nao verificado]. `app/escala/utils.py:1756`, `app/escala/utils.py:2182`, `app/ponto/services/cartorio.py:768`, `app/escala/services/leitor_celula.py:527`, `app/ponto/services/fechamento.py:1293`, `app/ponto/services/fechamento.py:1306`, `app/ponto/services/espelho.py:276`, `app/escala/models.py:1174`, `app/ponto/motor_calculo_v2.py:2158`, `app/ponto/motor_calculo_v2.py:2257`.

   O **PDF** exibe `pago_h` e rubricas de `DiaPago`. O **TXT** novo usa a apuração do fechamento e converte `horas_noturnas` em adicional. Essas duas portas propagam os valores apurados sem uma segunda subtração da pausa. O pago lavrado soma os minutos do motor, enquanto os campos de grade do mensal seguem o caminho acima. `app/relatorios/pdf_espelho.py:598`, `app/relatorios/pdf_espelho.py:606`, `app/ponto/services/espelho.py:832`, `app/ponto/services/dia_pago.py:202`, `app/folha/views.py:182`, `app/folha/views.py:237`, `app/folha/export.py:461`.

2. **Previsto e HE ainda têm leitores que ignoram a duração.** Sem célula, a sonda de 19h–07h devolveu **720 de previsto e 0 de desconto embutido**, embora o leitor usado pelo motor devolva 60 para o tipo em modo duração. Mesmo com célula, o comercial mensal recompõe o limite pelos marcos e só tira pausa com `hii/hfi`. Com recorte de HE desativado, horário 08h–17h, batidas 08h–18h e pausa de 60, a leitura do código dá **540 trabalhados, limite 540 e HE zero** no comercial. O previsto líquido é 480 e o oráculo calcula 60 de HE. `app/escala/utils.py:2371`, `app/escala/utils.py:2378`, `app/ponto/motor_calculo_v2.py:2136`, `app/ponto/motor_calculo_v2.py:3740`, `app/ponto/motor_calculo_v2.py:3810`, `app/ponto/calculador/alimentacao.py:609`, `app/ponto/calculador/regras.py:873`.

3. **A correção do noturno é parcial.** Nos dois motores, `_fim_da_medida_noturna` altera apenas a saída passada ao escritor do adicional. Trabalhado e base da HE já estão gravados, e o split da HE usa a saída do período ou seu marco próprio. Em memória, 22h–05h com desconto de 60 deu **360** noturnos. O par curto 22h–02h deu **180**, zero declarado manteve **420** em 22h–05h e a janela fixa 01h–02h em 19h–07h deu **360**, tanto pré-assinalada quanto com `intervalos_do_motor` de pausa batida. `app/ponto/motor_calculo_v2.py:1120`, `app/ponto/motor_calculo_v2.py:1135`, `app/ponto/motor_calculo_v2.py:2169`, `app/ponto/motor_calculo_v2.py:3200`, `app/ponto/motor_calculo_v2.py:3666`.

   No par misto 21h45–05h, restam **375 trabalhados**, mas o motor conserva **420 noturnos**. A posição da pausa pode ser desconhecida, porém pelo menos 45 min têm de sair do noturno. A igualdade exata também falhou em memória para 22h00min01s–04h59min59s, um par inteiramente noturno. E `reler(..., cct=...)` volta a medir o par bruto com janelas vazias, recolocando os **420** no caso inteiro que o motor havia baixado para **360**. A porta `rubricas_por_dia` conserva o carimbo, portanto a falha é específica da outra releitura. `app/ponto/motor_calculo_v2.py:2173`, `app/ponto/calculador/periodo.py:776`, `app/ponto/calculador/alimentacao.py:173`, `app/ponto/calculador/regras.py:713`.

4. **Turno partido bloqueia quando o dia cai na regra de duração.** O vão fixo cadastrado acima de 2 h, enquanto janela efetiva do dia, fica em fila para o item específico de duração sem janela. A lacuna desta obra aparece quando o **template** tem esse vão e define o roteamento, mas o **DNA do dia** tem só as bordas e declara 60 por duração. Exemplo de código: template 08h–18h com janela 11h–14h, DNA antigo só com 08h/18h e par único. O leitor declara 60 e o partido mantém **600**, em vez de **540**. Incidência na frota [nao verificado]. `app/ponto/juiz_batida.py:135`, `app/escala/servico_jornada.py:159`, `app/ponto/motor_calculo_v2.py:4077`, `app/ponto/motor_calculo_v2.py:4110`, `app/ponto/motor_calculo_v2.py:3304`.

5. **RED-CERTO e inteira pendentes.** Para `:119`, a sonda do leitor confirmou o RED da regra na c22. Para `:162`, a c22 mede 420 noturnos onde se cobram 360. Na main, pelo diff fornecido, a asserção de **360 trabalhados e 60 descontados** vem antes da asserção de noturno e já deve cair pela ausência da pré-assinalação. RED executado na main e GREEN Django na c24 [nao verificado]. O I26-A2 ainda cobra 640/60 com pontualidade zero e é idêntico na c22 e na c24. Há uma contradição concreta na inteira: outro teste exige **720 previstos** para o mesmo formato de DNA antigo, mas o leitor c24 devolve **660**, antes de o teste chamar o motor. A hipótese de um único vermelho herdado fica [nao verificado]. `app/ponto/tests/test_noturno_desconta_intervalo.py:153`, `app/ponto/tests/test_noturno_desconta_intervalo.py:179`, `app/ponto/tests/test_noturno_desconta_intervalo.py:181`, `app/ponto/tests/test_o280_bateria_da_lei.py:5669`, `app/ponto/tests/test_he_intra_dobrada.py:126`, `app/ponto/tests/test_he_intra_dobrada.py:131`, `app/escala/utils.py:2371`.

6. **Exportada protegida no código, igualdade de dados [nao verificado].** O download histórico serve `ExportacaoDominio.conteudo`. Para empresas com 09/2026 guardada, a leitura padrão devolve o mensal gravado e o recálculo barra a escrita. As portas de fechamento e TXT são idênticas entre c22 e c24. O anexo traz a sonda, sem as linhas `C24_EXPORT` que comprovariam a igualdade do TXT vigente e remontado, de `FechamentoMensal` e de `DiaPago`. `app/folha/views.py:536`, `app/folha/views.py:549`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:766`, `app/ponto/services/fechamento.py:1085`.

## 10/12 12:27 · sessao a14788380a71 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

A c24 alinhou motor e ata. Na sonda em memória, o DNA antigo passou de **0/0 para 60/60** minutos de desconto. Com duração congelada e grade por dia no template, passou de **60/90 para 60/60**. Previsto e realizado do espelho deram **660 minutos** no caso de 19h–07h. [Leitor da pausa](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/juiz_batida.py:109) · [Censo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:12) [nao verificado]

No par 22h–05h, a sonda deu **360 trabalhados e 360 noturnos de relógio**. O primeiro mutante volta a zerar a pausa no DNA antigo. O segundo volta a medir até a saída bruta e devolve **420 noturnos**, mantendo 360 trabalhados. [Testes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_noturno_desconta_intervalo.py:119) · [RED-CERTO](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:24) [nao verificado]

O turno partido segue com **`PEDE !`** no corpo do motor. Os minutos históricos da grade seguem a ata lavrada. A suíte com Django real, o RED do I26-A2 e a igualdade da competência exportada ficam **[nao verificado]**. Os comandos estão no [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1). [nao verificado]

## 10/12 12:19 · sessao 037651aae5dd · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: achado 3 | proximo: usar a clausula de 04/12, preservar a espera unica e conferir a selecao no diff do item 3 | onde: CLAUDE.md:239

**A. Confirmado.** `CODE-CHAMA-CODEX-LIMITE` manda seguir pelo caminho anterior, via Sonnet, sem esperar a janela abrir e sem repetir a chamada. O wrapper emite a mesma instrução ao sair com `motivo=LIMITE`. No construtor, o número `75` também serve para outros motivos, como `SEM_VAGA` e `PAUSADO`. `bin/codex_pergunta.sh:28–32`, `bin/codex_pergunta.sh:462–466`, `bin/codex_pergunta.sh:1151–1156`

1. **B. A data citada é histórica.** O corte de **28/11 às 17:35** foi registrado como “opus so bin/ hooks kernel migration e verifica”. A lápide preserva a formulação antiga “bin/ e kernel so opus” e registra sua substituição. O WRAPPER-2 foi contratado em **29/11 às 00:25** e pousou em **29/11**. A redação vigente é de **04/12 às 00:45**. Ela reserva ao Opus a construção e o carimbo final completo do diff que toca a pétrea. Entrada correspondente em `app/docs/CORTES.md`: [nao verificado]. `app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3282`, `app/docs/BACKLOG.md:2030`, `app/docs/LAPIDES.md:922–942`, `CLAUDE.md:239–249`

   **O destino do selo está correto.** `fechada()` abrange os 12 caminhos e qualquer selo em `bin/tests/` cujo conteúdo na cópia **ou** na base case com o nome de um deles. Para arquivos Python, o nome do módulo sem `.py` também conta. Manter `codex_pergunta.sh` inteiro no selo e encaminhá-lo ao Opus aplica a cláusula vigente. `bin/codex_pergunta.sh:293–302`, `bin/codex_pergunta.sh:347–357`, `CLAUDE.md:242–248`

2. **C. Dois arquivos existem no archive e um está ausente.** O executor está em `bin/suite_impacto_host.sh:1`. O selo está em `bin/tests/test_suite_impacto.sh:1` e chama `bin/tests/test_suite_impacto.py` na linha 4. `suite_impacto_selos.py` está ausente da árvore entregue e é citado na reprovação da candidata, que não pousou. O conteúdo desse arquivo na candidata e a confirmação do SHA via Git ficam [nao verificado]. `bin/tests/test_suite_impacto.sh:4`, `app/docs/RELATO.md:2`, `app/docs/RELATO.md:1170`

3. **D. A chamada direta é compatível. Um laço com teto, por si só, é insuficiente.** A opção (b) está registrada na pergunta do opus final. A sessão continua sendo a chamadora, como prevê o contrato herdado, e o wrapper já é um script em `bin/`. A chamada direta fica visível ao `ANEXO-ENXUTO`, que julga a invocação no texto do comando. `app/docs/RELATO.md:1`, `app/docs/BACKLOG.md:2892`, `app/docs/RELATO.md:1407`, `app/docs/RELATO.md:1416`, `bin/disjuntor.py:2729–2744`, `bin/disjuntor.py:3591–3603`

   A execução sem alterar o disjuntor exige preservar a espera única de até cinco minutos pelo veredito de `bin/rc_sem_colher.py` e a regra de polling. `espera_nega` e `polling_nega` examinam o comando recebido pelo hook. Se `rito.py estado` encapsular consultas repetidas, o detector não as enxerga. O contrato também exige preservar o `rc` e o motivo da falha na saída curta. `CLAUDE.md:196–213`, `bin/disjuntor.py:3459–3527`, `bin/disjuntor.py:3567–3578`, `app/docs/RELATO.md:1416`, `app/docs/PROMPTS.md:3640`

**E. A cobertura dos três caminhos é requisito da próxima volta.** No archive, `suite_impacto_host.sh` percorre a bateria `test_*.sh` sem receber o diff. Se o selo pétreo for novo, ele sozinho não abre um `Agent` Opus enquanto estiver ausente da raiz que o hook lê. Há precedente escrito para a própria sessão Opus construir em cópia. Isso permite executar a divisão do aval pela porta vigente. `bin/suite_impacto.py:275–279`, `bin/suite_impacto_host.sh:5–23`, `CLAUDE.md:191–193`, `bin/disjuntor.py:3434–3455`, `app/docs/RELATO.md:7693`

## 10/12 12:18 · sessao d53c342ebf79 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: achado 2 | proximo: rodar o lançador corrigido e conferir D3_OK | onde: medida_d3_v2.py:39-40

- O detector original procura `protesto_da_ponta_sem_par`. Na cópia c4, o trecho correspondente usa a variável local `protesto_da_ponta`. A ausência de um símbolo alternativo na `main` ficou [nao verificado]. O lançador abaixo associa `D3_ARVORE=main` à chamada de `0c47e98b6` e `D3_ARVORE=c4` à de `09785e07d`. Ele inclui a atribuição no início de cada cópia do Python. O `sombra.sh` executa essa cópia dentro do container, onde a variável é definida antes da leitura pelo script. `medida_d3_v2.py:39`, `app/ponto/supra_juiz.py:342-365`, `lanca_v2.sh:5-8`, `lanca_v2.sh:16-19`, `bin/sombra.sh:615-624`
- O rótulo `sombra/medida_d3v2_main` gera `logs/sombra/medida_d3v2_main.out` no host. Como `logs/sombra` é montado em `/sombra`, o Python lê `/sombra/medida_d3v2_main.out`. `lanca_v2.sh:16-17`, `bin/sombra.sh:81`, `bin/sombra.sh:190`, `bin/sombra.sh:618-624`
- Resultado da rodada corrigida, incluindo `D3_OK` [nao verificado].

### `medida_d3.py`

```python
# medida_d3.py — conteúdo para bin/sombra.sh --rodar.
import ast
import io
import logging
import os
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from pathlib import Path

from django.db import DatabaseError, connection, transaction
from django.db.models.signals import post_save, pre_save
from django.utils import timezone
from freezegun import freeze_time

from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import (
    ChamadoColaborador, DecisaoPergunta, DisputaSupervisao,
    FollowupChamado, PerguntaDisputa,
)
from chamados.services.fio import UniversoMudouSobATrava
from colaboradores.models import Empresa
from colaboradores.services.calendario import (
    STATUS_QUE_PEDEM_DECISAO, contexto_calendario,
)
from escala.models import CelulaDia, EventoCelula
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio
from inteligencia.models import MetricaSnapshot
from ponto.janelas import janela_atual, janela_fechamento
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.management.commands.lavrar_dias_pagos import Command as LavraPagos
from ponto.models import Batida, DiaPago, FechamentoMensal
from ponto.services.cartorio import contadores, julgar_colab
from ponto.services.dia_decidido import EM_ABERTO, PALAVRA
from ponto.services.esmeril_espelho import CHAVE_LAVRA_DE_PROD

AGORA = datetime.fromisoformat("2026-12-06T16:14:00-03:00")
SAIDA_MAIN = Path("/sombra/medida_d3v2_main.out")
MARCADOR = "D3_AMOSTRA "
ERRO_EXPORTADA = "D3_ESCRITA_EXPORTADA"


class ReverterMedida(Exception):
    pass


class MedidaIncompleta(Exception):
    pass


def proteger_exportadas(janelas, exportada):
    ids = defaultdict(set)
    for pk, cid, dia in CelulaDia.objects.values_list("pk", "colaborador_id", "data").iterator():
        if exportada(cid, dia):
            ids["celula"].add(pk)

    perguntas = PerguntaDisputa.objects.values_list(
        "pk", "colaborador_id", "data_evento", "celula_id", "chamado_destino_id",
    )
    for pk, cid, dia, celula_id, chamado_id in perguntas.iterator():
        if celula_id in ids["celula"] or exportada(cid, dia):
            ids["pergunta"].add(pk)
            if chamado_id is not None:
                ids["chamado"].add(chamado_id)

    for chamado in ChamadoColaborador.objects.select_related("celula").iterator():
        if exportada(chamado.colaborador_id, dia_do_fato(chamado, fortes=True)):
            ids["chamado"].add(chamado.pk)

    with connection.cursor() as cur:
        cur.execute("""
            CREATE TEMP TABLE d3_janela (
                colaborador_id bigint, inicio date, fim date
            ) ON COMMIT DROP [nao verificado]
        """)
        cur.executemany("INSERT INTO d3_janela VALUES (%s, %s, %s)", janelas)
        cur.execute("CREATE INDEX ON d3_janela (colaborador_id)")
        cur.execute("""
            CREATE TEMP TABLE d3_id (
                tipo text, pk bigint, PRIMARY KEY (tipo, pk)
            ) ON COMMIT DROP [nao verificado]
        """)
        cur.executemany(
            "INSERT INTO d3_id VALUES (%s, %s)",
            [(tipo, pk) for tipo, pks in ids.items() for pk in pks],
        )
        cur.execute("""
            CREATE FUNCTION pg_temp.d3_guardar() RETURNS trigger
            LANGUAGE plpgsql AS $$
            DECLARE
                linhas jsonb[] := ARRAY[]::jsonb[];
                linha jsonb;
            BEGIN
                IF TG_NARGS = 0 THEN
                    RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                END IF;
                IF TG_OP <> 'INSERT' THEN
                    linhas := array_append(linhas, to_jsonb(OLD));
                END IF;
                IF TG_OP <> 'DELETE' THEN
                    linhas := array_append(linhas, to_jsonb(NEW));
                END IF;
                FOREACH linha IN ARRAY linhas LOOP
                    IF EXISTS (
                        SELECT 1 FROM pg_temp.d3_janela j
                        WHERE j.colaborador_id = (linha->>'colaborador_id')::bigint
                          AND (linha->>TG_ARGV[0])::date BETWEEN j.inicio AND j.fim
                    ) OR EXISTS (
                        SELECT 1
                        FROM unnest(TG_ARGV) AS campo(nome)
                        JOIN pg_temp.d3_id i
                          ON i.tipo = split_part(campo.nome, ':', 1)
                         AND i.pk = (linha->>split_part(campo.nome, ':', 2))::bigint
                        WHERE strpos(campo.nome, ':') > 0
                    ) THEN
                        RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                    END IF;
                END LOOP;
                IF TG_OP = 'DELETE' THEN
                    RETURN OLD;
                END IF;
                RETURN NEW;
            END
            $$
        """)
        # TRES-1745-0612 item 2 (L-113 + DINHEIRO 2): guarda estreita ao GRAVADO --
        # ExportacaoDominio, DiaPago, FechamentoMensal so das competencias da GUARDA_COMPETENCIA
        # (lida da autoridade) e CelulaDia/EventoCelula da janela exportada.
        from ponto.services.fechamento import GUARDA_COMPETENCIA
        cur.execute("CREATE TEMP TABLE d3_comp (mes int, ano int) ON COMMIT DROP") [nao verificado]
        cur.executemany("INSERT INTO d3_comp VALUES (%s, %s)", sorted(GUARDA_COMPETENCIA))
        if not GUARDA_COMPETENCIA:
            raise MedidaIncompleta("GUARDA_COMPETENCIA vazia")
        cur.execute("""
            CREATE FUNCTION pg_temp.d3_guardar_comp() RETURNS trigger
            LANGUAGE plpgsql AS $$
            BEGIN
                IF (TG_OP <> 'INSERT' AND EXISTS (
                        SELECT 1 FROM pg_temp.d3_comp c WHERE c.mes = OLD.mes AND c.ano = OLD.ano))
                   OR (TG_OP <> 'DELETE' AND EXISTS (
                        SELECT 1 FROM pg_temp.d3_comp c WHERE c.mes = NEW.mes AND c.ano = NEW.ano)) THEN
                    RAISE EXCEPTION 'D3_ESCRITA_EXPORTADA';
                END IF;
                IF TG_OP = 'DELETE' THEN
                    RETURN OLD;
                END IF;
                RETURN NEW;
            END
            $$
        """)
        cur.execute(
            "CREATE TRIGGER d3_guardar_comp BEFORE INSERT OR UPDATE OR DELETE ON "
            + connection.ops.quote_name(FechamentoMensal._meta.db_table)
            + " FOR EACH ROW EXECUTE FUNCTION pg_temp.d3_guardar_comp()"
        )
        guardas = (
            (ExportacaoDominio, ()),
            (DiaPago, ()),
            (CelulaDia, ("data", "celula:id")),
            (EventoCelula, ("data", "celula:celula_id")),
        )
        for modelo, campos in guardas:
            tabela = connection.ops.quote_name(modelo._meta.db_table)
            nivel = "ROW" if campos else "STATEMENT"
            argumentos = ", ".join(repr(campo) for campo in campos)
            cur.execute(
                f"CREATE TRIGGER d3_guardar BEFORE INSERT OR UPDATE OR DELETE "
                f"ON {tabela} FOR EACH {nivel} "
                f"EXECUTE FUNCTION pg_temp.d3_guardar({argumentos})"
            )


def medir():
    with connection.cursor() as cur:
        cur.execute("SELECT current_database(), current_schema()")
        if cur.fetchone() != ("sombra", "juliani"):
            raise MedidaIncompleta("banco ou schema divergente")

    hoje = timezone.localdate(AGORA)
    empresas = Empresa.objects.in_bulk()
    entregues = {
        (eid, ano, mes)
        for eid, ano, mes in ExportacaoDominio.objects.order_by().values_list(
            "empresa_id", "ano", "mes"
        ).distinct()
        if competencia_entregue(eid, mes, ano)
    }
    comando = LavraPagos()

    def hashes():
        return {
            (eid, ano, mes): comando._hash_dos_fechamentos(empresas[eid], mes, ano)
            for eid, ano, mes in sorted(entregues)
        }

    hash_antes = hashes()
    lavra = (
        MetricaSnapshot.objects.filter(chave=CHAVE_LAVRA_DE_PROD, escopo="frota")
        .order_by("-data_ref", "-pk").values_list("detalhe", flat=True).first()
    )
    lavra_md5 = (lavra or {}).get("md5")
    if not lavra_md5:
        raise MedidaIncompleta("marcador de lavra ausente")

    cels_por_colab = defaultdict(list)
    grupos = defaultdict(set)
    destino_da_celula = {}
    colabs = {}
    cels = CelulaDia.objects.filter(
        data__lt=hoje, colaborador__empresa_id__in=empresas,
    ).select_related("colaborador__empresa").order_by("colaborador_id", "data")
    for cel in cels.iterator():
        colab = cel.colaborador
        _, fim = janela_atual(cel.data, colab.empresa)
        grupo = (colab.empresa_id, fim.year, fim.month)
        if grupo in entregues:
            continue
        colabs[colab.pk] = colab
        cels_por_colab[colab.pk].append(cel)
        grupos[grupo].add(colab.pk)
        destino_da_celula[cel.pk] = grupo

    janelas_empresa = defaultdict(list)
    for eid, ano, mes in sorted(entregues):
        janelas_empresa[eid].append(janela_fechamento(mes, ano, empresas[eid]))
    from colaboradores.models import Colaborador

    janelas_colab = {
        cid: janelas_empresa[eid]
        for cid, eid in Colaborador.objects.values_list("pk", "empresa_id").iterator()
        if eid in janelas_empresa
    }

    def exportada(cid, dia):
        return dia is not None and any(
            inicio <= dia <= fim for inicio, fim in janelas_colab.get(cid, ())
        )

    proteger_exportadas(
        [(cid, ini, fim) for cid, janelas in janelas_colab.items() for ini, fim in janelas],
        exportada,
    )

    nascidas = set()
    vetos_exportada = []
    recusas_repasse = 0

    def registrar_nascimento(sender, instance, created, **kwargs):
        if created and not instance.conversa:
            nascidas.add(instance.pk)

    def guardar_chamado(sender, instance, **kwargs):
        if exportada(instance.colaborador_id, dia_do_fato(instance, fortes=True)):
            vetos_exportada.append(1)
            raise MedidaIncompleta(ERRO_EXPORTADA)

    def detectar_veto(execute, sql, params, many, context):
        try:
            return execute(sql, params, many, context)
        except DatabaseError as exc:
            if ERRO_EXPORTADA in str(exc):
                vetos_exportada.append(1)
            raise

    post_save.connect(registrar_nascimento, sender=PerguntaDisputa, weak=False)
    pre_save.connect(guardar_chamado, sender=ChamadoColaborador, weak=False)
    try:
        with connection.execute_wrapper(detectar_veto):
            for cid, fila in cels_por_colab.items():
                try:
                    with transaction.atomic():
                        julgar_colab(
                            colabs[cid], fila, hoje=hoje, agora=AGORA, apply_=True,
                            emissor=Emissor(), out=contadores(), forcar=False,
                        )
                except UniversoMudouSobATrava:
                    if not C4:
                        raise
                    recusas_repasse += 1

            d = Counter()
            for (eid, ano, mes), cids in sorted(grupos.items()):
                for cid in sorted(cids):
                    tela = contexto_calendario(
                        colabs[cid], {"modo": "competencia", "mes": mes, "ano": ano},
                        agora=AGORA,
                    )
                    for dia in tela["dias"]:
                        if dia["data"] >= hoje:
                            continue
                        if not dia["em_aberto_perguntado"]:
                            raise MedidaIncompleta("texto do calendario sem resposta")
                        mostra = PALAVRA[EM_ABERTO] in dia["palavra_dia"]
                        pede = dia["status"] in STATUS_QUE_PEDEM_DECISAO
                        if mostra != pede:
                            classe = (dia["status"], dia["veredito_dia"])
                            d[(eid, ano, mes, "D1" if mostra else "D2", *classe)] += 1

            estoque = defaultdict(set)
            # A consulta descarta IDs de perguntas desfeitas por savepoint.
            perguntas = PerguntaDisputa.objects.filter(pk__in=nascidas).select_related("celula")
            for pergunta in perguntas.iterator():
                cel = pergunta.celula
                if cel is None or cel.pk not in destino_da_celula:
                    continue
                if (pergunta.colaborador_id, pergunta.data_evento) != (cel.colaborador_id, cel.data):
                    continue
                marco = (cel.ata or {}).get("batida_sem_par")
                if (
                    marco and marco["motivo"] == pergunta.motivo
                    and "FURO_PARCIAL" in (cel.protestos or ())
                    and pergunta_viva(pergunta, agora=AGORA)
                ):
                    estoque[destino_da_celula[cel.pk]].add(cel.pk)
    finally:
        pre_save.disconnect(guardar_chamado, sender=ChamadoColaborador)
        post_save.disconnect(registrar_nascimento, sender=PerguntaDisputa)

    hash_depois = hashes()
    if vetos_exportada or hash_antes != hash_depois:
        raise MedidaIncompleta(ERRO_EXPORTADA)

    return {
        "arvore": "c4" if C4 else "main",
        "agora": AGORA.isoformat(),
        "lavra_md5": lavra_md5,
        "universo": {k: len(v) for k, v in sorted(grupos.items())},
        "d": dict(d),
        "estoque": {k: sorted(v) for k, v in estoque.items()},
        "hash": hash_depois,
        "recusas_repasse": recusas_repasse,
    }


def comparar(antes, depois):
    if antes["arvore"] != "main":
        raise MedidaIncompleta("referencia de main ausente")
    for campo in ("agora", "lavra_md5", "universo", "hash"):
        if antes[campo] != depois[campo]:
            raise MedidaIncompleta(f"main x c4 divergem em {campo}")

    print("D1_D2 empresa ano mes medida status veredito ante depois")
    for k in sorted(antes["d"].keys() | depois["d"].keys(), key=repr):
        print("D1_D2", *k, antes["d"].get(k, 0), depois["d"].get(k, 0))

    print("ESTOQUE empresa ano mes main c4 passaram_a_ter deixaram_de_ter")
    for k in depois["universo"]:
        a = set(antes["estoque"].get(k, ()))
        b = set(depois["estoque"].get(k, ()))
        print("ESTOQUE", *k, len(a), len(b), len(b - a), len(a - b))

    print("HASH_EXPORTADAS_N", len(depois["hash"]))
    for k, hash_c4 in depois["hash"].items():
        print("HASH_EXPORTADA", *k, antes["hash"][k], hash_c4)
    print("RECUSAS_REPASSE", antes["recusas_repasse"], depois["recusas_repasse"])
    print("D3_OK")


try:
    arvore = os.environ.get("D3_ARVORE")
    if arvore not in ("main", "c4"):
        raise MedidaIncompleta("D3_ARVORE deve ser main ou c4")
    C4 = arvore == "c4"

    logging.disable(logging.CRITICAL)
    try:
        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            with freeze_time(AGORA), transaction.atomic():
                # schema da sombra atrasado (escala 0045 de 06/12 12:33): migra DENTRO do atomic revertido, sombra intacta
                from django.db.migrations.executor import MigrationExecutor
                _ex = MigrationExecutor(connection)
                _plano = _ex.migration_plan(_ex.loader.graph.leaf_nodes())
                MIGRADAS_NO_ATOMIC = [f"{m.app_label}.{m.name}" for m, _ in _plano]
                if _plano:
                    _ex.migrate(_ex.loader.graph.leaf_nodes())
                resultado = medir()
                raise ReverterMedida
    except ReverterMedida:
        pass
    print("MIGRADAS_NO_ATOMIC", len(MIGRADAS_NO_ATOMIC), " ".join(MIGRADAS_NO_ATOMIC))

    if C4:
        [linha_main] = [
            linha[len(MARCADOR):]
            for linha in SAIDA_MAIN.read_text(encoding="utf-8").splitlines()
            if linha.startswith(MARCADOR)
        ]
        comparar(ast.literal_eval(linha_main), resultado)
    else:
        print(MARCADOR + repr(resultado))
except MedidaIncompleta as exc:
    print("D3_FALHA", str(exc))
    raise SystemExit(1) from None
except Exception as exc:
    import traceback; traceback.print_exc()
    print("D3_FALHA", type(exc).__name__, str(exc)[:600].replace("\n"," | "))
    raise SystemExit(1) from None
```

### `lanca.sh`

```bash
#!/usr/bin/env bash
# sonda_d3 ATELA: medida D1/D2/estoque/hash exportada, main x c4, na sombra, sob UMA trava
cd /home/ronald/saas-hasner || exit 9
D=logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/sonda_d3_v2
AM=/home/ronald/wt-sonda-d3v2-main; AC=/home/ronald/wt-sonda-d3v2-c24
fim() { echo "rc=$1 $2 $(date +%H:%M:%S)" > $D/r.rc; exit $1; }
for a in "$AM:0c47e98b6" "$AC:09785e07d"; do
  p=${a%%:*}; h=${a##*:}
  [ -e "$p" ] && rm -rf "${p:?}"
  mkdir -p "$p" && git archive "$h" | tar -x -C "$p" || fim 2 "arvore $h"
  mkdir -p "$p/app/logs" "$p/app/media"
done
preparar_script() {
  printf 'import os\nos.environ["D3_ARVORE"] = "%s"\n' "$1" &&
    cat "$D/medida_d3.py"
}
preparar_script main > logs/sombra/medida_d3v2_main.py || fim 2 copia_script_main
preparar_script c4 > logs/sombra/medida_d3v2_c4.py || fim 2 copia_script_c4
rm -f logs/sombra/medida_d3v2_main.out
( . bin/sombra_trava.sh; trancar_sombra "ATELA sonda_d3_v2" || exit 3
  SOMBRA_ARVORE="$AM/app" bin/sombra.sh --rodar medida_d3v2_main.py sombra/medida_d3v2_main > $D/main.log 2>&1
  /bin/grep -q '^D3_AMOSTRA ' logs/sombra/medida_d3v2_main.out || exit 4
  SOMBRA_ARVORE="$AC/app" bin/sombra.sh --rodar medida_d3v2_c4.py ATELA-PERGUNTA-PROPRIA-SEM-PAR/sonda_d3_v2/c4 > $D/c4.log 2>&1
  /bin/grep -q '^D3_OK$' $D/c4.out || exit 5 )
r=$?
/bin/grep -e '^D1_D2' -e '^ESTOQUE' -e '^HASH_EXPORTADA' -e '^RECUSAS_REPASSE' -e '^D3_' $D/c4.out > $D/resumo.txt 2>/dev/null
/bin/grep -c '^D3_AMOSTRA ' logs/sombra/medida_d3v2_main.out >> $D/resumo.txt 2>/dev/null
fim $r "3=trava 4=main_sem_amostra 5=c4_sem_D3_OK"
```

## 10/12 12:16 · sessao 08f8a5f6e5c3 · - · - · origem=Ronald (tmux)

- A edição do template passa pelo wizard e pelo Django Admin. Ambos precisam medir antes do `save`, simulando o cadastro e a regeneração no mesmo savepoint. O wizard propaga histórico e futuro. O admin propaga apenas futuras existentes. REDs distintos devem falhar ao retirar a medição de cada entrada. `escala/views_wizard.py:101-109`, `escala/admin.py:14-15`, `escala/services/cadastro_tipo.py:309-330`, `escala/services/cadastro_tipo.py:382-389`.
- O feriado futuro precisa compartilhar o seletor da regeneração com a medição e consultar `alcanca` pelo vínculo do dia. A simulação precisa regenerar a célula, pois o previsto lê a grade materializada. O medidor atual ignora competências abertas, inclusive a do cenário descrito no laudo. REDs devem morder o corte pelo relógio, a perda do filtro municipal e a ausência de regeneração simulada. `core/signals.py:36-37`, `core/feriados.py:57-67`, `ponto/services/cadastro_futuro.py:63-90`, `ponto/services/diff_frota.py:119-126`, `escala/services/leitor_celula.py:478-493`.
- O contrato de falha do feriado pode usar `engolir` por fora de um savepoint que abranja a medição inteira. Assim a falha fica registrada e os receptores posteriores continuam entregando o evento. O RED deve injetar a falha dentro do medidor real e conferir registro, persistência e entrega ao evento. `core/observ.py:75-91`, `core/signals.py:14-20`, `core/signals.py:78-108`.
- `lavrar_foto_folgas --apply` precisa consultar novamente a guarda e a divergência sob as travas do TXT e do vínculo. O RED deve inserir uma entrega entre a seleção e a aplicação e verificar que o escritor ficou sem chamada. `escala/management/commands/lavrar_foto_folgas.py:125-129`, `escala/management/commands/lavrar_foto_folgas.py:162-171`, `ponto/services/fechamento.py:2381-2404`, `escala/folgas.py:173-176`.

Edição de código e execução dos REDs neste recorte [nao verificado].

## 10/12 12:15 · sessao 29f76a2b3117 · - · - · origem=Ronald (tmux)

Reproduzi os dois defeitos de prontidão na base com a função e o juiz reais, dublês de TXT e grade, e execução sem banco. Em 09/2026 guardada, retirar `previsto_em` levou o resultado de 50% e 8 h para 100% e 4 h. Em 11/2026 liberada, `derivado_em=None` ainda permitiu apresentar 50% e 8 h como válidos. `folha/export.py:1215`, `folha/export.py:1265`, `ponto/services/fechamento.py:1891`, `ponto/services/fechamento.py:2033`.

A foto guardada pode ser lida independentemente dos carimbos. Na liberada, o leitor precisa considerar a validade da lavra, inclusive ao receber a derivação destacada de `simular_folha --lido`. O ramo histórico da grade pode consumir a soma por dia que o escritor já usa. Os consumidores e as propostas de RED e mutante foram enviados ao construtor. `ponto/services/fechamento.py:1337`, `ponto/services/fechamento.py:1387`, `ponto/services/dia_pago.py:406`, `ponto/services/fechamento_lista.py:89`, `folha/management/commands/simular_folha.py:87`.

## 10/12 12:15 · sessao b95a6c63db10 · - · - · origem=Ronald (tmux)

C6.2 tem uma autoridade comum em `ponto/services/fechamento.py:1891`. Nos três comandos, a consulta precisa receber as empresas efetivamente selecionadas. Na reclassificação, a checagem sob trava precisa ocorrer também quando a consulta inicial liberar a competência. O teste de entrega concorrente já existe em `ponto/tests/test_feriado_guarda_c11n.py:151`.

A lista e o POST do par compartilham `verbos_do_sinal`, em `ponto/services/par_relampago_na_lista.py:301`. O RED deve exigir que uma restauração com TXT vigente fora da guarda apareça na lista, conclua o POST e alcance a revisão mensal. A `competencia_exportada` também serve à classificação de sinais novos em `ponto/services/par_relampago_na_lista.py:220`, uma entrada distinta da restauração.

A foto aditiva deve consultar F6 novamente sob `travar_entrega`, antes de chamar o escritor em `escala/management/commands/lavrar_foto_folgas.py:162`. O admin de TipoEscala tem uma segunda entrada de edição do template em `escala/services/cadastro_tipo.py:382`.

Execução e mutantes [nao verificado].

## 10/12 12:03 · sessao 7ab2f33d38a2 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: bloqueia 16 | proximo: fechar PA1–PA16 e confirmar pouso de PAR+INTERVALO antes de construir | onde: app/docs/PROMPTS.md:3652

# Dossiê v2 · EC141-JORNADA-42H-1012-1110

O C1 fecha a referência geral da semana de 14–20/12 em **42h34min17,143s**, por dias corridos. O ordinário apura HE diária e semanal, com média mensal informativa. O especial apura HE diária e saldo mensal, com semana informativa. O C3 corrige a classificação das **15 h do exemplo noturno de 12×36 para HE diária**, com **zero HE mensal residual** no mês de 30 dias da fase de 42 h. `04_Hasner_WK_adendo_parecer_complementar_EC141.md` C1 §3 pp. 2–3 e C3 §5 pp. 4–5 · `app/ponto/motor_calculo_v2.py:3141–3167,3405–3476,3676–3749`

O aval manda construir depois do pouso de **PAR+INTERVALO**, antes do fechamento da 12, com vigência resolvida na entrada do motor e competência exportada fora de intervenção. O dossiê foi entregue em texto, sem criação, edição ou exclusão de arquivos. O identificador da cópia informado é `823b8c32cdf10e8b36258d4715643a5923b94812`. HEAD, PDFs originais, produção e homologação [nao verificado]. `app/docs/PROMPTS.md:3650–3652`

Nas citações abaixo, **03** é `03_Hasner_WK_encaminhamento_EC141.md` e **04** é `04_Hasner_WK_adendo_parecer_complementar_EC141.md`. As páginas de **04** são as do PDF complementar indicadas no próprio anexo. Os casos e valores são sintéticos. `03 §1` · `04 §§1,5,13`

## 1. Bloqueios · PA1–PA16

Cada memória abaixo é condicional. **PA** identifica uma decisão ainda necessária. Quando a fonte oferece um padrão prudencial, ele aparece como tal. `04 §1` · `app/docs/PROMPTS.md:3652`

| PA | Decisão pendente e memórias de cálculo |
|---|---|
| **PA1 · Piso especial em vínculo parcial na fase de 42 h** | Oito plantões diurnos de 12 h em 15 dias, **96 h**. **A.** Aplicar o exemplo específico de C2. `42×15/7 = 90 h` e `96−90 = 6 h` de HE mensal. **B.** Aplicar a condição geral do piso, se a projeção regular de 15 plantões em 30 dias for a pertinente. `15×12 = 180 h` e `42×30/7 = 180 h`, logo o piso cobre as **96 h** do vínculo e a HE é **0 h**. Na fase de 40 h o próprio exemplo dá `96−40×15/7 = 10h17min08,571s`. `04 C2 §4 pp. 3–4` · `app/ponto/services/fechamento.py:505–566,1288–1294` |
| **PA2 · Segundo repouso em contrato público abrangido** | Contrato com marco de redução em 14/04/2027, semana integral de 21–27/12/2026, seis dias trabalhados e um repouso fruído. **A.** Padrão prudencial de C8. Exigir dois desde 16/12, `2−1 = 1` repouso faltante. **B.** Estender a transição contratual ao segundo repouso, leitura de risco médio. Até o marco, `1−1 = 0`. Nas duas leituras o teto semanal dessa semana permanece **44 h** pela premissa do contrato. `04 C8 §§10,12 pp. 9–10` · `app/colaboradores/models.py:219–260` · `app/ponto/motor_calculo_v2.py:2875–2915` |
| **PA3 · Um vínculo em dois postos com vigências diferentes no mesmo dia** | Metade do dia em posto ainda a 44 h, metade em posto a 42 h, limites diários hipotéticos e válidos de 528 e 504 min, **516 min** de trabalho apurável. **A.** Usar o menor limite diário, sugestão prudencial de C8. `516−504 = 12 min` de HE diária. **B.** Atribuir limite proporcional aos trechos, caso o enquadramento documentado admita essa leitura. `528/2+504/2 = 516 min`, HE diária **0**. O vínculo soma **516 min** nas duas leituras. `04 C8 §§10,12 pp. 9–10` · `03 Q13 §2, parecer p. 9` · `app/escala/alimentacao.py:240–298` · `app/ponto/services/fechamento.py:413–435,935–952` |
| **PA4 · Atribuição do excedente às horas concretas** | Ordinário com **60 min** de saldo semanal já líquido das HE diárias e duas pontas elegíveis de 60 min, uma diurna a 50% e uma noturna a 75% pelas premissas do caso. **A.** Atribuir ao último trecho elegível. **60 min a 75%**, com a incidência noturna própria do trecho. **B.** Atribuir ao primeiro trecho que constituiu o excedente, se for a ponta diurna. **60 min a 50%**, com o adicional noturno das horas noturnas apurado separadamente. Onde a **mesma hora** estiver sob os dois percentuais e a norma for omissa, C7 já resolve **60 min uma vez, a 75%**. Controle de repouso com **480 min** de trabalho e **60 min** de HE diária dentro deles. Se a hora diária for destacada do dobro, `420 em dobro + 60 HE`. Se a faixa sobreposta ficar no dobro, `480 em dobro + 0 HE repetida`; eventual HE fora da faixa segue autônoma. A atribuição exata e a recepção em folha pedem validação. `04 C1 §3, C5 §7 p. 7, C7 §9 pp. 8–9` · `app/ponto/motor_calculo_v2.py:3466–3476,3711–3715` · `app/folha/export.py:419–475` |
| **PA5 · Referência do saldo do banco na semana mista** | 5×2 com grade válida de **2.568 min**, **2.550 min** apurados após tolerância, zero HE paga e instrumento de banco ativo. **A.** Referência legal proporcional de C1, se o instrumento usar esse teto. `2.550−2.554 2/7 = −4min17,143s`. **B.** Carga de compensação declarada na grade, se for a referência do instrumento. `2.550−2.568 = −18 min`. C1 resolve a comparação de HE semanal. O título do débito do banco e sua referência exigem lastro próprio. `04 C1 §3 e C7 §9` · `03 Q10 e T3 §2` · `app/ponto/motor_calculo_v2.py:3717–3749` |
| **PA6 · 12×36 prorrogada, enquadramento e pós-05h** | Quatro plantões diurnos de **12, 12, 12 e 13 h**, com a hora final comprovadamente trabalhada e sem saldo mensal adicional no cenário. **A.** Acordo preservado, padrão prudencial de C3. `49−48 = 1 h` de HE diária por prorrogação, semana a título de alerta. **B.** Cenário informativo se houver descaracterização formal e limite ordinário diário de 8 h. `4+4+4+5 = 17 h` diárias, com residual semanal `max(0,49−42−17) = 0`. No controle noturno 05h–07h, a 12×36 válida sob C3 conta **120 min de relógio** no limite e **zero** de adicional nessa faixa pelo piso descrito. Uma norma válida que estenda redução **e** adicional à faixa daria `120×8/7 = 137min08,571s` computados, com **120 min de relógio** sujeitos ao adicional. Alcance dos Temas 92/296, origem do precedente citado e eventual cláusula concreta [nao verificado]. `03 Q2 §2, parecer pp. 4–5` · `04 C3 §§5,12 pp. 4–5` · `app/core/regua_cct.py:127–168,467–479` · `app/ponto/motor_calculo_v2.py:3093–3167` |
| **PA7 · Alcance pós-Reforma do banco na 12×36** | **4 h** de excesso estrutural mensal e **2 h** de prorrogação real já classificadas, sem sobreposição. **A.** Padrão prudencial C7 com cláusula expressa. Compensar **4 h** por folga adicional no prazo e pagar **2 h**. Vencimento sem compensação eleva o total a pagar a **6 h**. **B.** Se a incompatibilidade for reconhecida para o instrumento do caso, compensar **0 h** e pagar **6 h**. Um banco que receba também prorrogação produziria **6 h creditadas e 0 h pagas de imediato**, caminho que C7 classifica como de alto risco. Inteiro teor e alcance atual do E-RR citado [nao verificado]. `04 C7 §§9,12 pp. 8–9` · `app/ponto/models.py:342,471` · `app/ponto/motor_calculo_v2.py:3141–3167,3717–3749` |
| **PA8 · Ampliação coletiva da tolerância** | Duas pontas de trabalho efetivo e admitido de **6 min** cada, com cláusula hipotética de 7 min por marcação e 14 no dia. **A.** Cláusula válida e aplicável ao fato. `6≤7` e `6+6≤14`, HE atribuível às variações **0**. **B.** Cláusula inválida ou inaplicável. `6>5` e `12>10`, considerar os **12 min** efetivos. C4 fecha a régua geral e registra risco médio para ampliação coletiva. `04 C4 §6 pp. 5–6` · `app/ponto/motor_calculo_v2.py:47–69,2204–2263` · `app/ponto/calculador/regras.py:177,872` |
| **PA9 · Divisor e precisão no contrato do Domínio** | Salário-base sintético **R$ 2.200**, uma HE50 de 60 min em cada fase, com datas de origem conhecidas. **A.** Liaquidação por origem: `2.200/220×1,5 + 2.200/210×1,5 = R$ 30,714285…`, ou **R$ 30,71**. **B.** Se a importação só aceitar um divisor por competência, a título de controle `2 h×2.200/220×1,5 = R$ 30,00`, com **R$ 0,71** a encaminhar por ajuste homologado para atingir o devido. O caminho efetivo da folha [nao verificado]. Na precisão, a parcela de `96/7 min` da semana mista pode sair, conforme contrato aceito, como **14 min** ou **0,2286 h**. A linha atual de **0,23 h** representa **13min48s** e é uma terceira quantidade de controle. `03 Q5 §2, parecer p. 6` · `04 C4 §6 e C8 §10` · `app/core/views_config.py:458–466,496–507` · `app/ponto/services/fechamento.py:1189` · `app/folha/export.py:34–45,825–843` |
| **PA10 · Liquidação do saldo que fica conhecido depois do corte da folha** | Empresa com corte 21, 12 aberta até 20/12, regime especial com **200 h computadas em dezembro civil**, zero HE diária já classificada. `200−(44×15/7+42×16/7) = 9h42min51,429s`, saldo conhecido ao encerrar dezembro. **A.** Levar o saldo identificado de dezembro **uma vez na 01**, com origem dezembro. **B.** Liquidar por fluxo próprio de diferença aprovado pelo DP. **0 h** no TXT ordinário da 01 e **9h42min51,429s** nessa via. A 12 recebe os fatos de 16–20/12 que já puderem ser fechados no seu corte. Caso de borda para homologar: plantão 20→21 de 19h–07h, sem pausa, dá **12 h na comp. 12** pela identidade do turno, ou **5 h na 12 e 7 h na 01** se a integração exigir segmentação do corte de folha. O calendário legal e a soma de **12 h** são comuns. `03 Q7 e T1 §2, Q7 p. 8` · `04 C1 §3 pp. 2–3 e C3 §5, exemplo de C1 p. 3` · `app/ponto/janelas.py:22–45,66–69` · `app/ponto/services/fechamento.py:120–124,413–435` |
| **PA11 · Base, unidade e rubricas de DSR** | Horista admitido no sábado, **240 min** trabalhados e um repouso elegível. **A.** Divisor de seis dias úteis da escala. `240/6 = 40 min`. **B.** Divisor de um útil no vínculo. `240/1 = 240 min`. Reflexo separado com **60 min de HE**, cinco dias trabalhados e dois repousos. A referência `1/6` registrada como decisão técnica no 03 dá **10 min**. A fórmula atual dá `60/5×2 = 24 min`. Com falta injustificada, C6 determina consequência remuneratória e preservação de extras autônomas, e os **dois direitos físicos** seguem identificados. A quantidade monetizável de DSR devido/descontado, o arredondamento e sua rubrica/unidade no Domínio [nao verificado]. `03 Q11 e T1 §2` · `04 C5 §7 p. 7 e C6 §8` · `app/docs/FILA.md:34–36,53,57` · `app/ponto/motor_calculo_v2.py:2886–2949,3770–3798` · `app/folha/export.py:453–475` |
| **PA12 · Diferimento fora do mês e sétimo dia em ciclo especial** | Fora dos regimes enumerados, um segundo repouso de **1 dia**, referência hipotética de **8 h**, fica para o mês seguinte. **A.** Cláusula expressa apoiada na cautelar aceita, dentro do prazo. **1 dia pendente** na virada, **0 dias em dobro** se fruído no prazo. **B.** Cláusula inaplicável ou leitura que encerra o diferimento no mês. **1 dia vencido** no fechamento, com referência de **8 h em dobro** pela premissa. Controle de categoria especial com ciclo documentado de 14 dias, **8 dias seguidos de 8 h** e **6 repousos no retorno**. Pela leitura por ciclo, `6≥ceil(2×14/7)=4` e `64/2=32 h/sem` de média, com **zero ocorrência de sétimo dia** se cumpridos os demais limites. Se o Tema 265/OJ 410 incidir autonomamente, há **uma ocorrência de 8 h** no sétimo dia, mesmo com folga posterior. `03 Q6 §2, parecer pp. 6–8` · `04 C5 §§7,12 pp. 6–7` · `app/ponto/motor_calculo_v2.py:2859–2949` · `app/folha/export.py:419–475` |
| **PA13 · Falta já decidida antes da mudança dos marcos** | Em 12 aberta, falta de 16/12 com **528 min** positivos já gravados, previsto vigente de **504 min**. **A.** Preservar a decisão. **528 min** na lavra, **1 dia** na 8792. **B.** Se a origem automática estiver comprovada e a revisão for autorizada, rederivar pelo fato. **504 min**, **1 dia** na 8792. Uma revisão formal do DP pode chegar a qualquer dos resultados conforme a origem da decisão. Em faixa com total decidido de **1.032 min** sobre dois dias de 528 e 504, as leituras de rateio e previsto diário dão **516/516** e **528/504 min**, respectivamente. `04 C6 §8 e C8 §10` · `app/docs/LEIS.md:87,120,145` · `app/ponto/models.py:881–900` · `app/folha/export.py:95–143,169–185,215–221` |
| **PA14 · Gala/nojo e efeito no limite** | Regime especial, mês de 30 dias na fase de 42 h, um dia isolado legitimamente abonado, **176 h** de trabalho computado, zero diária. **A.** Tratar como abono isolado com teto cheio. `42×30/7 = 180 h`, HE mensal **0**. **B.** Aplicar a proporcionalização sugerida como prudencial por C6. `42×29/7 = 174 h`, HE mensal **2 h**. Em ambas, o abono da ausência existe por seu título e o trabalho computado é **176 h**. `03 Q3 §2, parecer p. 5` · `04 C6 §8 pp. 7–8` · `app/ponto/models.py:663–707` · `app/ponto/services/fechamento.py:1123–1138,1288–1294` |
| **PA15 · Dobra convencional no Natal** | Vigilante 12×36 previsto, 24/12 19h → 25/12 07h, pausa 21h–22h. **A.** L-085/L-086 e regra geral do plantão válido, sem cláusula de dobra demonstrada. **0 min** de dobra. **B.** Se comprovada cláusula que cubra as horas civis de 25/12, `00h–07h = 420 min` de dobra, dos quais **300 min** coincidem com a janela da 0025. Controle de plantão diurno previsto iniciado no Natal, **660 min** líquidos. **0 min** pela regra geral ou a quantidade expressamente coberta pela cláusula. Cláusula de dobra e base convencional concreta [nao verificado]. `03 Q3 §2, parecer p. 5` · `04 C3 §5, C5 §7 e C7 §9` · `app/docs/LEIS.md:117–118` · `app/docs/FILA.md:31–33` · `app/core/regua_cct.py:127–150` · `app/folha/export.py:363–397,419–475` |
| **PA16 · Prévia à DP para a 12 já exportada** | Exemplo sintético de **0 min de HE no TXT entregue** e **14 min de HE devida** pela regra nova. **A.** Preservar a foto e produzir **zero comunicação** pela obra. **B.** Preservar a foto e exibir, em porta informativa autorizada, **0 entregue × 14 devido**, **+14 min**; usar “pago” somente se a liquidação tiver evidência. Ambos os caminhos dão **zero alteração do gravado, zero reemissão e zero TXT novo**. C8 trata do fluxo geral de reapuração aprovada. FOL-14 trata do aviso após uma reemissão em outro cenário. A autorização específica de prévia na EC141 segue aberta. `04 C8 §10 pp. 9–10` · `app/docs/PROMPTS.md:3650–3652` · `app/docs/LEIS.md:62,125,155–156` · `app/docs/FILA.md:22` · `app/ponto/services/fechamento.py:627–651,734–779` |

## 2. P1–P10 refeitos · leis da obra

| Bloqueio v1 | Lei da obra aplicável ao código | Resíduo |
|---|---|---|
| **P1 · Alcance e dia da virada** `r.md:312` | Resolver por vínculo, regime jurídico, instrumento válido, contrato/posto e vigência. Calendário geral **44 h até 15/12/2026**, **42 h de 16/12/2026 a 15/12/2027**, **40 h a partir de 16/12/2027**, sem redução salarial. Conservar o espelho no dia de início e segmentar a apuração legal à meia-noite local de mudança de mês ou vigência, preservando marcações, pausas e adicionais do trecho. A L-085 continua sendo a referência da identidade interna do turno. **Fontes:** `03 §§1–2, Q7 p. 8, Q12 e T2` · `04 C1 §3, C3 §5 e C8 §10` · **Onde:** `app/docs/LEIS.md:117,145` · `app/escala/models.py:871–877,1646–1654` · `app/ponto/turnos.py:2997` · `app/ponto/services/fechamento.py:935–952` · `app/ponto/services/espelho.py:1137–1148` | PA2, PA3, PA10 |
| **P2 · Referência única da semana mista** `r.md:314` | Semana geral seg–dom, com **um** teto `44×2/7+42×5/7` na semana 14–20/12. Fechar no domingo e mostrar prévia antes, orientação recomendada em C1. Em admissão/desligamento no ordinário vale o teto semanal integral do período; a proporção normativa da semana mista continua a mesma. Outro início de semana para limite semanal exige fundamento registrado e vigente conforme T1. DSR segue seg–dom. **Fontes:** `03 Q1 §2 pp. 3–4, Q4 pp. 5–6 e T1 p. 10` · `04 C1 §§2–3 pp. 2–3 e C2 §4 pp. 3–4` · **Onde:** `app/ponto/motor_calculo_v2.py:3446–3476,3722–3749` · `app/ponto/services/fechamento.py:120–124,413–435` | A referência geral está fechada. PA5 é sobre banco e PA10 é sobre liquidação. |
| **P3 · Distribuição diária das duas horas** `r.md:316` | Ler os marcos e pausas do cadastro vigente. **8h24×5** cabe sob fundamento válido, inclusive na hipótese da cautelar descrita em Q14. A redução uniforme e a concentrada são configurações a provar pelo instrumento e pelos repousos. Um contrato de 40 h mantém sua carga. A regra pode apontar excedente sem reescrever o contrato. A 6×1 do exemplo matemático de C1 exige verificação própria dos dois repousos. **Fontes:** `03 Q14 §2 pp. 2,8,10–11` · `04 C1 §3 e C5 §7` · **Onde:** `app/escala/models.py:46–55,198–211,871–877` · `app/escala/utils.py:2371–2461` · `app/ponto/motor_calculo_v2.py:3410–3445,3676–3715` | Marcos, instrumentos e condições da cautelar por vínculo [nao verificado]. |
| **P4 · HE versus banco** `r.md:318` | Aplicar tolerância diária antes de apurar. Ordinário **diário → semanal residual**, média mensal informativa. Especial **diário → mensal residual**, semana como alerta. Deduzir as HE já classificadas que façam parte do mesmo conjunto de horas, preservar seus fundamentos e destinar cada hora uma vez. Banco é destinação autorizada. Com norma omissa e percentuais concorrentes na mesma hora, vale o maior efetivamente incidente. **Fontes:** `03 Q5 e Q10 §2, parecer pp. 6,8–9` · `04 C1 §3, C4 §6 e C7 §9` · **Onde:** `app/ponto/motor_calculo_v2.py:3405–3476,3676–3749` · `app/ponto/services/fechamento.py:413–435` | PA4, PA5, PA7, PA8 |
| **P5 · 12×36 e limites** `r.md:320` | Usar o limite diário aplicável ao plantão e o mensal civil ao regime especial. A semana de quatro plantões pode indicar **48 h brutas**, com **zero HE semanal autônoma**. Em 12×36 válida, 22h–05h urbanas computam em **52min30s**, salvo cláusula válida em contrário. Após 05h, usar relógio como regra de C3, ressalvada norma aplicável. Intervalo gozado sai da duração. Trabalho efetivamente prestado no intervalo entra na duração e a indenização cabível tem rubrica própria. **Fontes:** `03 Q2 e Q12 §2` · `04 C1 §3 e C3 §5 pp. 4–5` · **Onde:** `app/core/regua_cct.py:127–168,467–479` · `app/ponto/motor_calculo_v2.py:3093–3167` · `app/ponto/services/fechamento.py:1288–1294` | PA1, PA6, PA7 |
| **P6 · Divisor monetário** `r.md:322` | Divisores gerais **220/210/200** seguem a jornada geral aplicável e servem ao salário-hora. Cargas inferiores e condições específicas têm seu próprio enquadramento. Manter o teto de trabalho em unidade de tempo e transportar à folha a origem temporal e a quantidade exata necessárias à liquidação. **Fontes:** `03 §§1–2, Q5 p. 6 e T4` · `04 C4 §6 e C8 §10 pp. 9–10` · **Onde:** `app/core/views_config.py:458–466,496–507` · `app/colaboradores/models.py:478–498` · `app/ponto/services/fechamento.py:1189` · `app/folha/export.py:34–45,453–475,825–843` | PA9 |
| **P7 · Repousos e DSR** `r.md:324` | Registrar dois repousos na semana 14–20, admissíveis de 16 a 20. No compensatório mensal negociado, o mínimo referente a 16–31 é `ceil(2×16/7)=5`. A regra geral limita a seis dias seguidos. Preservar semana única, direito físico, fruição e efeito remuneratório. Exportar ocorrências próprias de repouso trabalhado sem compensação, sétimo dia irregular e saldo diferido vencido/rescisão. Folga posterior fica registrada e a ocorrência do sétimo dia continua devida. **Fontes:** `03 Q6, Q11 e T1 §2` · `04 C1 §3 e C5 §7 pp. 6–7` · **Onde:** `app/ponto/motor_calculo_v2.py:2859–2949,3751–3798` · `app/ponto/services/fechamento.py:120–124,431–435,1346–1349` · `app/folha/export.py:419–475` | PA2, PA4, PA11, PA12 |
| **P8 · Ausências e falta decidida** `r.md:326` | Usar a data do fato e o título jurídico. Falta injustificada mantém o teto, afeta a remuneração de DSR e preserva HE autônoma. Atestado nos primeiros 15 dias abona as horas previstas cobertas, com **zero trabalho fictício** e teto cheio como regra geral. Previdência, férias e licenças contínuas proporcionalizam conforme o título. Tratar recorrência, pedido pendente, indeferimento e retorno nos estados próprios, com decisão do DP na reclassificação. Declaração simples depende de direito ou aceite. **Fontes:** `03 Q3 §2, parecer p. 5` · `04 C6 §8 pp. 7–8 e C8 §10` · **Onde:** `app/ponto/models.py:663–707,881–900` · `app/ponto/services/fechamento.py:1123–1138` · `app/folha/export.py:95

[truncado em 20000 de 50121 caracteres]

## 10/12 12:02 · sessao 6c349caffba6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**Volta c12 descartada, rc 3.** Gravei a saída temporária do RED em `c12-red.log`, coberto pela regra `*.log` do Git. Removi o log e o teste provisório. [.gitignore](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/.gitignore:10) [nao verificado]

O único arquivo entregue é [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:1). Os quatro bloqueios seguem abertos. Verde e mutantes [nao verificado]. [nao verificado]

## 10/12 12:01 · sessao 942c95926a88 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: alinhar os leitores da pausa, corrigir o noturno e provar RED e exportada | onde: app/ponto/juiz_batida.py:369

1. **O desconto ainda depende do leitor.** O 12x36 e o comercial descontam os 60 min quando o dia é elegível. Uma célula antiga sem `intervalo_livre` e sem marcos de pausa ainda produz zero, mesmo com duração 60 no tipo. No sentido inverso, com DNA em modo duração e template com grade por dia, a ata pode voltar às janelas do template. Na leitura em memória, o mesmo cadastro deu **60 min no caminho do motor e 90 min no caminho da ata**, diferença que o diagnóstico Cadastro × Realidade subtrai. O turno partido com vão maior que 2 h também tem caminho próprio, que conserva a duração integral de um par fechado sem batidas de pausa. `app/ponto/motor_calculo_v2.py:2134`, `app/ponto/motor_calculo_v2.py:3280`, `app/ponto/motor_calculo_v2.py:4063`, `app/ponto/juiz_batida.py:127`, `app/ponto/juiz_batida.py:369`, `app/escala/services/cadastro_realidade.py:300`.

   **Censo dos leitores.** O previsto fica bruto e o seu leitor de intervalo devolve zero quando faltam `hii` e `hfi`. O realizado usado no espelho também fica bruto nesse caso. Já o **pago** diário do espelho e do PDF vem de `DiaPago`. O fechamento usa os totais do motor e a geração do TXT usa as rubricas do fechamento lido. Assim, o mesmo dia pode ter previsto e realizado brutos e trabalhado pago líquido. `app/escala/utils.py:2359`, `app/escala/utils.py:2371`, `app/ponto/turnos.py:739`, `app/ponto/services/espelho.py:808`, `app/ponto/services/espelho.py:829`, `app/relatorios/pdf_espelho.py:598`, `app/ponto/services/fechamento.py:1219`, `app/folha/views.py:182`, `app/folha/views.py:237`.

2. **O noturno sem janela ainda remunera a pausa.** Para um par elegível de **22h a 05h**, com 60 min declarados e `intervalo_indenizavel=False`, o ramo deixa **360 min trabalhados**, mas passa janelas vazias ao adicional. A função do noturno, exercitada em memória com esse insumo, devolveu **420 min de relógio**. Como o par inteiro está na faixa noturna, os 60 min necessariamente saem dela. A folha e o TXT propagam o adicional apurado. `app/ponto/motor_calculo_v2.py:2167`, `app/ponto/motor_calculo_v2.py:3158`, `app/ponto/motor_calculo_v2.py:3192`, `app/ponto/motor_calculo_v2.py:1100`, `app/ponto/services/fechamento.py:1211`, `app/folha/export.py:444`.

   **Controles.** Em jornada curta elegível, o selo de 240 min exige **180 trabalhados** com pausa de 60. F2 declara zero na célula e exige **360 trabalhados**. Com janela fixa de 01h a 02h no 12x36 de 19h a 07h, o teste exige **660 trabalhados e 360 noturnos de relógio**. `app/ponto/tests/test_he_intra_dobrada.py:406`, `app/ponto/tests/test_o280_bateria_da_lei.py:1260`, `app/ponto/tests/test_o280_bateria_da_lei.py:1393`, `app/ponto/tests/test_noturno_desconta_intervalo.py:89`.

3. **O I26-A2 tem a asserção certa. RED/GREEN com Django real segue [nao verificado].** O teste original da `main` cobra só pontualidade. Com a asserção da c22 aplicada à `main`, a leitura do código prevê **700 trabalhados e zero descontado**, contra **640 e 60** exigidos na árvore. F2 é o controle de pausa zero. O RED com dublês do anexo mede outro teste, o de **420 contra 480 min**. A execução pareada e a atribuição da única falha da inteira à base seguem [nao verificado]. `main:app/ponto/tests/test_o280_bateria_da_lei.py:5689`, `main:app/ponto/calculador/periodo.py:755`, `app/ponto/tests/test_o280_bateria_da_lei.py:5669`, `app/ponto/tests/test_he_intra_dobrada.py:538`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:246`, `x_c22_r.md:4`.

4. **Competência exportada intocada [nao verificado].** O download histórico entrega o conteúdo gravado. A guarda de escrita protege **09/2026 nas empresas que exportaram**. Fora da guarda, gerar outro TXT lê a apuração corrente e pode registrar uma nova versão. A igualdade antes/depois do TXT vigente e do gravado da competência exportada segue [nao verificado]. `app/folha/views.py:536`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1079`, `app/folha/views.py:182`, `app/folha/models.py:174`.

**Escopo do motor.** O diff concentra as mudanças executáveis no carimbo de `PeriodoCalculo`, no helper de pré-assinalação e nos corpos de `calcular_periodo` do 12x36 e do comercial. Plantão e intermitente também alcançam o corpo alterado por delegação ou herança. O aval literal desses efeitos indiretos segue [nao verificado]. `app/ponto/motor_calculo_v2.py:264`, `app/ponto/motor_calculo_v2.py:2083`, `app/ponto/motor_calculo_v2.py:3142`, `app/ponto/motor_calculo_v2.py:3614`, `app/ponto/motor_calculo_v2.py:3933`, `app/ponto/motor_calculo_v2.py:3970`.

## 10/12 11:57 · sessao a8df2fcd3a22 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A falha era **preexistente à obra**. O driver e o smoke de ausência são idênticos entre `5aae4ee0c`, base da C.1, e `9760cc493`. A sequência CDP que invalidou o ID na c20 segue [nao verificado]. [Comparação da base](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:3)

Corrigi o driver compartilhado. Ele descarta `Invalid InterceptionId.` de pedidos acessórios sem resposta configurada e continua exigindo o aceite do GET pós-clique e a medição no novo documento. A asserção da ausência segue na linha 168. O censo registrou três smokes de tela e três módulos com dublês. [Driver](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/core/tests/smoke_feriado_chromium.js:61) · [Asserção](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/core/tests/test_smoke_clique_ausencia_efeito.py:168) · [Censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:7)

**RED e mutante.** Antes da cura, o dublê CDP reproduziu o erro em `motivo`. Com a cura, os sete métodos passaram usando 25 saídas do dublê em V8. O mutante restaurou apenas o driver de `9760cc493`, repondo a publicação imediata do erro sem recarga e a espera por loader e cancelamento com recarga. Os sete subcasos voltaram a falhar em `assertIsNone(motivo)`. [Evidência](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:12)

O runner nativo parou por falta de Node. Chromium real, inteira e certificação seguem [nao verificado]. A entrega ficou sem commit pelo veto do brief. A mensagem com `OBRA` e `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:18). [nao verificado]

## 10/12 11:46 · sessao b26793cba2ad · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir os vetos residuais, completar o DIFF de frota e fechar o contrato de prontidão e de falha do feriado | onde: app/ponto/management/commands/celula_veredito_velho.py:62, app/escala/services/cadastro_tipo.py:309, app/folha/export.py:1215, app/core/signals.py:53

### Sete bloqueios da c9

| Bloqueio | Veredito | Prova |
|---|---|---|
| 1. C6.2 — Vetos fora do juiz | **Não curado.** | A revisão mensal e a restauração agora consultam a guarda da empresa. O passivo classifica a entrega pelo TXT vigente, e o medidor da porta usa a guarda para classificar divergência congelada. Sobram vetos por mês/ano nos comandos `celula_veredito_velho`, `diff_reclassificar_partido` e `aplicar_09_corte_b`. Os três recusam `--aplicar` em 09 mesmo no cenário sem TXT vigente. A entrada do restauro do par também continua recusando pelo K6 antes de chamar o mensal, inclusive se a entrega estiver fora da guarda. `app/ponto/services/fechamento.py:1699-1706,2423-2432`, `app/chamados/management/commands/medir_passivo_slot_celula.py:126-131,150-167`, `app/folha/porta_export.py:400-401,508-517`, `app/ponto/management/commands/celula_veredito_velho.py:59-68`, `app/ponto/management/commands/diff_reclassificar_partido.py:69-80`, `app/ponto/management/commands/aplicar_09_corte_b.py:183-192`, `app/ponto/services/par_relampago_na_lista.py:321-340,417-430,482-499` |
| 2. C6.3 / C4p.6 — DIFF antes do ato de frota | **Não curado.** | Regime, régua, convenção e feriado de hoje/passado ganharam medição prévia com simulação revertida e resumo em `logger.warning`. O template compartilhado ainda chama `tipo.save()` antes de propagar e segue sem DIFF nessa entrada. Feriado exclusivamente futuro também pode chegar ao mensal pela célula após o save, fora do universo medido no `pre_save`. Publicação externa do DIFF [nao verificado]. `app/colaboradores/services/estrutura.py:19-36`, `app/core/views_config.py:327-342`, `app/core/services/aplicacao_convencao.py:105-108,127-146,167-173`, `app/core/signals.py:32-53,88-96`, `app/ponto/services/diff_frota.py:74-102,115-134`, `app/escala/services/cadastro_tipo.py:308-330`, `app/ponto/portas/celula.py:595-612`, `app/docs/LEIS.md:155-156` |
| 3. C6.4 — Pago × devido da Pauta | **Curado na origem.** | O pago vem do TXT vigente. O devido compartilha classificação, filtro de status e geração de rubricas com a montagem do TXT. Folga corrigida em entregue liberada usa a Pauta mensal para os valores. Na guardada, usa o mesmo comparador com o mensal calculado em memória. Retirei em memória o filtro de status do ramo injetado e o RED recebeu `0150: 8 → 12` onde exigia `8 → 0`. `app/folha/export.py:797-859,885-891`, `app/ponto/services/fechamento.py:1192-1204,1510-1515`, `app/escala/folgas.py:834-854`, `app/ponto/tests/test_folha_online_defasagem_c10.py:156-187` |
| 4. C6.5 — Duas lavras iguais | **Curado na origem.** | No caminho ordinário com `invalidar=True`, a lavra vem primeiro e o carimbo vence se ela retornar zero ou falhar. A decisão de ausência que pede invalidação no ato mantém essa sequência explícita. Férias entrega os insumos removidos e criados em uma chamada. Reintroduzi a invalidação anterior à lavra em memória e a comparação dos carimbos falhou. `app/ponto/services/fechamento.py:1394-1404,2233-2260,2270-2281`, `app/ponto/services/ausencia.py:1128-1130,1408-1413`, `app/ponto/tests/test_folha_online_defasagem_c10.py:189-242` |
| 5. Escritas genéricas nos carimbos da guardada | **Curado na origem nas portas denunciadas.** | Aprovar, reabrir, reavaliar vazios, reabrir período e aprovar na geração do TXT passam pelo escritor protegido. O lote trava a entrega nas chaves da guarda e consulta a empresa antes do `UPDATE`. A prova de estado em dublê cobre aprovação e reabertura individuais, em lote e por período. Ao retirar o veto do lote em memória, foram atualizadas duas linhas onde o RED exigia uma. `app/ponto/services/fechamento.py:1578-1636,1777-1782`, `app/ponto/views.py:1390-1395,1453-1459,1488-1491,1553-1556`, `app/folha/views.py:215-224`, `app/ponto/tests/test_folha_online_defasagem_c10.py:123-152` |
| 6. Prontidão confunde foto com frescor | **Não curado.** | O save de escala agora limpa `previsto_em` em toda liberada, inclusive abaixo do horizonte. O leitor ainda usa grade viva na guardada com carimbo nulo. E, se um evento ficar sem lavra, a invalidação vence `derivado_em` e deixa `previsto_em` preenchido, que a prontidão aceita. Na função real com dublês, a mesma linha de setembro passou de **50% e 8 h** com carimbo a **100% e 4 h** pela grade viva quando o carimbo ficou nulo. `app/ponto/services/fechamento.py:1978-1983,2027-2033,2252-2253`, `app/folha/export.py:1215-1220,1245-1251,1265-1283`, `app/ponto/services/fechamento_lista.py:83-90` |
| 7. RED da foto E4B não isolava a empresa | **Curado só em teste.** | O filtro de empresa já existia no escritor da foto. A fixture agora inclui uma Pauta do mesmo colaborador, na mesma competência, de outra empresa. Retirei em memória apenas o filtro de empresa e o RED falhou pelo item extra. `app/chamados/services/foto_e4b.py:305-314`, `app/chamados/tests/test_e4b_c4v7_memoria.py:460-468`, `app/chamados/tests/test_e4b_foto_empresa.py:8-12` |

### Leitores afetados pela c10/c11

| Sítio | Verificação |
|---|---|
| `invalidar_previsto` e `recalcular_por_evento` | A invalidação do previsto agora alcança agosto e as demais liberadas, preserva os carimbos da guardada e deixa o horizonte no seletor de relavra por cadastro. O evento conserva os carimbos quando a lavra é idêntica. Se ficar sem lavra, o vigia enxerga `derivado_em` nulo. A prontidão ainda tem o problema do bloqueio 6. `app/ponto/services/fechamento.py:1978-1983,2071-2079,2238-2260,2287-2323`, `app/ponto/tests/test_folha_online_defasagem_c7.py:41-110` |
| Feriado e `empresa_do_fato_id` | O filtro está no lugar certo para o evento histórico. A seleção usa a praça do vínculo do dia e o callback confere a empresa atual sob trava antes de calcular a competência. Ao retirar essa conferência em memória, apareceram duas apurações indevidas na empresa de destino. `app/ponto/services/fechamento.py:2221-2232,2326-2364,2382-2404`, `app/ponto/tests/test_folha_online_defasagem_c7.py:112-172` |
| F6 — `registro_batida.py` | **Certo para o ajuste.** O registro institucional consulta a guarda pelo instante local e devolve o conflito se houver veto. A batida de chão segue para o registro. A matriz ORM cobre TXT ausente, invalidado e vigente, com e sem chave na guarda. `app/ponto/janelas.py:87-96`, `app/ponto/registro_batida.py:179-195`, `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:34-69,84-100` |
| F6 — `flip_batida.py` | **Certo para o flip.** Relê a batida sob trava e aplica o retorno do F6 antes de chamar `anotar`. O teste cobra a recusa da inversão na guardada. `app/ponto/services/flip_batida.py:17-26,34-50`, `app/ponto/tests/test_flip_auto.py:46-56` |
| F6 — `materializacao.py` | **Certo como leitor do F6.** O F6 julga o instante de plantio com memo por empresa e competência. Para metades de intervalo, o K6 do dia do fato vem antes e mantém o veto próprio da materialização. O teste cruza a borda de madrugada e exige a precedência entre os dois. `app/chamados/services/materializacao.py:830-846,866-886,2043-2048`, `app/ponto/services/fechamento.py:1962-1975`, `app/chamados/tests/test_bug_par_sem_banco.py:145-184` |
| F6 — `lavrar_foto_folgas.py` | **Certo na seleção.** Consulta as duas pontas do mês civil e tira o vínculo-mês dos alvos se uma estiver guardada. No `--apply`, a revalidação cobre somente a divergência do calendário. Uma entrega entre a seleção e a escrita pode deixar passar a foto de `FolgaDia`. O selo existente verifica a seleção, e a corrida ORM [nao verificado]. `app/escala/management/commands/lavrar_foto_folgas.py:90-98,123-129,162-171`, `app/escala/tests/test_foto_folga_continua.py:200-213` |

### Guarda de 09/2026, feriado e evidência

| Ponto | Resultado |
|---|---|
| **09/2026 — existe escrita?** | **Sim, pela REGEN nominal autorizada.** Para a empresa e os dois colaboradores do aval, a porta confirma a guarda e chama o escritor que altera `previsto_em` e `atualizado_em`. O teste ORM exige igualdade de toda a linha após o recálculo genérico e no dry, e exatamente esses dois campos alterados após o apply. Há também um reset que apaga todos os mensais, restrito a banco de ensaio. Para o caminho ordinário, o selo ORM do atestado compara a linha mensal inteira e todos os `DiaPago` antes e depois. Execução desses selos ORM [nao verificado]. `app/docs/PROMPTS.md:3562`, `app/ponto/portas/regen_exportada.py:140-177`, `app/ponto/services/fechamento.py:1639-1656,2142-2146`, `app/ponto/tests/test_regen_previsto_exato_orm.py:59-81`, `app/ponto/management/commands/zerar_dados_operacionais.py:92-94`, `app/ponto/registro_batida.py:461-473`, `app/ponto/tests/test_folha_online_defasagem.py:114-118,395-421` |
| **Feriado — uma falha derruba o save?** | **Sim. Quarto bloqueio.** Para um alvo em competência entregue e liberada, o `pre_save` chama a medição síncrona, que usa `propagar_falha=True`. O savepoint reverte a simulação e a exceção sobe até a tela. Injetei uma falha de um colaborador nos corpos reais do signal e do medidor, com dublê do motor. O save seguinte ficou sem execução. O `pre_delete` compartilha a mesma propagação. O RED c10 substitui o medidor por um mock e, por isso, deixa essa falha passar. `app/core/signals.py:14-24,46-53,64-75`, `app/core/views_config.py:39-41,64-86`, `app/ponto/services/diff_frota.py:67-94,119-126`, `app/ponto/services/fechamento.py:1518-1521`, `app/ponto/tests/test_folha_online_defasagem_c10.py:278-295` |
| **Feriado futuro — alcança o previsto corrente?** | **Sim, pela célula, quando a regeneração reescreve um dia da janela.** `_alvos_por_feriado` exclui datas futuras, mas o `post_save` entrega essas datas à regeneração. Mesmo com `recalculo=False`, o callback da célula agenda o mensal para os dias tocados. Em memória, com hoje em 10/12 e uma célula reescrita em 11/12, observei o pedido de relavra de dezembro. O mensal soma o previsto da grade da janela. Valor efetivamente alterado em ORM ou produção [nao verificado]. `app/core/signals.py:88-96`, `app/ponto/services/fechamento.py:2326-2346,1320-1326,1360-1363`, `app/ponto/services/cadastro_futuro.py:63-90`, `app/ponto/portas/celula.py:453-458,595-612,976-985`, `app/folha/export.py:331-340` |
| **REDs, skips, catálogo e motor** | Rodei **71 testes sem banco**, verdes. Os cinco mutantes que executei falharam em asserções de rubrica, estado da lavra, universo do feriado, contagem do lote ou isolamento da Pauta. Os testes de DIFF com mock demonstram ordem e parâmetros. A tentativa adicional do recorte C7 que importa Django parou por falta de `django.db`. No patch fornecido, nenhum acréscimo de juiz em `core/juizes.py`, alteração de `motor_calculo_v2.py` ou termo de remendo adicionado. O registro de F6 segue na mesma entrada. A varredura dos testes listados encontrou zero marcadores de `skip`, `xfail` ou `expectedFailure`. Diff Git integral, identidade do SHA, inteira, execução em produção e importação no Domínio [nao verificado]. `app/ponto/tests/test_folha_online_defasagem_c10.py:142-218,245-326`, `app/ponto/tests/test_folha_online_defasagem_c7.py:112-188`, `app/chamados/tests/test_e4b_foto_empresa.py:8-12`, `app/chamados/tests/test_e4b_c4v14_memoria.py:51`, `app/core/juizes.py:80-81,319-325`, `app/ponto/services/fechamento.py:1101`, `app/folha/export.py:1262` |

## 10/12 11:44 · sessao bff65eb6d2de · PAR-PELO-TURNO · construtor · origem=Code

**A restaurado. B bloqueado por aval.** A entrega e a linha LEI-AKITA estão em [app/r.md:1](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1).

- **A — Contadores da ata.** Restaurei os dois incrementos da base antes da guarda C9. O RED devolveu `(0, 0)` com tipo divergente. Após o restauro, o teste passou com `(1, 1)` e preservou o par C9 do ensaio. Apagar cada incremento separadamente fez o teste falhar com `(0, 1)` e `(1, 0)`, respectivamente. Rodei o teste isolado, com resposta da ata simulada e configuração mínima do Django. [Motor:728](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:728) · [Teste:11](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_selo_par_pelo_turno_escopo_e_camada.py:11) [nao verificado]
- **B — Dependência de camada.** O selo AST segue vermelho nas quatro importações do motor. No controle sintético em memória, reinserir `from ponto.motor_calculo_v2 import MotorBase as _MB` fez o selo falhar pelo import com apelido. A extração da regra única exige editar a definição e o limiar da L-084, fora dos trechos liberados no brief. O censo registra os chamadores diretos, o empréstimo pelo calculador e os leitores do limiar. [Selo:43](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_selo_par_pelo_turno_escopo_e_camada.py:43) · [Motor:2196](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:2196) · [Censo em r.md:11](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:11)

A cópia ficou sem commit, conforme a proibição expressa no brief. Suite Django completa e efeito em produção [nao verificado]. [r.md:13](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:13) [nao verificado]

## 10/12 11:40 · sessao adef88b67091 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 1 | proximo: tirar o favicon da rede do smoke e reexecutar | onde: app/core/tests/test_smoke_clique_ausencia_efeito.py:168

**1. Asserção que falhou.** `self.assertIsNone(medidas.get('motivo'))` esperava `None` e recebeu uma mensagem do CDP. O comando `Fetch.fulfillRequest` para `interception-job-13.0`, do tipo `Other`, em `http://smoke.invalid/ponto/ausencias/static/favicon.ico`, retornou `Invalid InterceptionId.`. A sonda ainda marcava `pronto=False`, na etapa `aguardando o GET após o clique`. O `ABONA` e os chips `[1, 0, 0]` eram da página inicial. O `tipoNoPainel='falta'` já vinha da seleção feita pela própria sonda antes do clique. `anexo_falha.log:8208–8220` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:35–47` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:83–89`

**2. Mudança da obra e caminho da falha.** A atribuição a um commit da obra fica **[nao verificado]**. A cópia veio sem `.git`, e `git log` não conseguiu abrir o histórico. No código disponível, o escritor do erro é o driver do smoke, que envia `Fetch.fulfillRequest` e publica a última medição junto com `motivo` quando a interceptação falha. O leitor que fica vermelho é a asserção Python da linha 168. A sequência exata de eventos CDP que invalidou esse ID fica **[nao verificado]**. `app/core/tests/smoke_feriado_chromium.js:53–55` · `app/core/tests/smoke_feriado_chromium.js:88–109` · `app/core/tests/smoke_feriado_chromium.js:206–211` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:167–168`

**3. A regra do teste está certa.** O traceback chegou à linha 168 depois de passar pelo POST Django com `204`, pelo gatilho de sucesso e pela releitura do registro como `('falta', 'aprovada')`. O escritor grava o novo tipo. A coluna e os chips consultam o mesmo veredito por tipo e status, e o catálogo define `atestado` como `ABONA` e `falta` como `DESCONTA`. O painel relê o registro e seleciona `a.tipo`. Isso sustenta `['descontado', 'DESCONTA']`, chips `[0, 1, 0]` e painel reaberto em `falta`. As asserções desses valores ficaram sem executar nessa rodada. A quebra observada foi na medição do Chromium. `app/core/tests/test_smoke_clique_ausencia_efeito.py:138–146` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:175–182` · `app/ponto/services/ausencia.py:646–659` · `app/ponto/views.py:2267–2270` · `app/ponto/views.py:2377–2385` · `app/ponto/views.py:2418–2419` · `app/ponto/catalogo/ausencias.py:88–95` · `app/ponto/services/dia_decidido.py:80–83` · `app/ponto/services/dia_decidido.py:515–536` · `app/ponto/views.py:2167–2175` · `app/templates/ponto/ausencias.html:203–217` · `app/templates/ponto/partials/painel_ausencia.html:148–152`

**4. Cura mínima proposta.** Em `_pagina()`, trocar o `href` do favicon por um ícone embutido em `data:` nos HTMLs do smoke. A política do smoke já admite imagens `data:`. Isso retira a requisição auxiliar da interceptação e mantém o clique, a recarga e todas as asserções, inclusive `assertIsNone(motivo)`. Rodar primeiro o módulo isolado e depois a inteira. Resultado da cura **[nao verificado]**. `app/templates/base.html:9` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:35–40` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:119–125` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:132–160` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:168–192`

## 10/12 11:33 · sessao 78a796781005 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

A c22 está em [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/INTERVALO-PRE-ASSINALADO-CONTRATO/r.md:1), com a linha LEI-AKITA, os comandos reproduzíveis, o censo e a lista de arquivos mudados.

- **F2 mantém 360 min.** O tipo B6 herda 60 min, mas a célula da fixture declara pausa zero. I26-A2 usa a duração efetiva de 60 min e agora exige `700 − 60 = 640` min trabalhados. `app/ponto/tests/test_o280_bateria_da_lei.py:1260`, `:1379`, `:5669`.
- **RED local.** `rodar_red original` passou com 420 min trabalhados, rc 0. `rodar_red mutante` falhou com 480 min, rc 1. O mutante trocou somente o retorno do desconto por duração sem janela por `return 0, (), 0`, em memória. A execução usou dublês de Django. Suíte Django e certificação pelo Code e pelo opus **[nao verificado]**. `app/ponto/tests/test_he_intra_dobrada.py:538`, `app/ponto/motor_calculo_v2.py:2167`.
- **Três achados no censo.** Tela e PDF leem o pago lavrado. O TXT lê rubricas do fechamento. O realizado bruto, o previsto e o diagnóstico de cadastro x realidade têm regras próprias, detalhadas no [censo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/INTERVALO-PRE-ASSINALADO-CONTRATO/r.md:94).

## 10/12 11:32 · sessao 95132fa758cc · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · leitura · origem=Code

RESUMO: vermelho | proximo: sincronizar a trava da vaga 4 e cobrir #V:enc_limpa com mutante | onde: bin/tests/test_codex_n_vagas.sh:317, bin/codex_pergunta.sh:638

1. **A única falha adicional na contagem** é `FALHA: guarda #V:enc_limpa sem mutante no selo`. O selo salva `F_BASE` depois dos casos com o wrapper intacto e só então verifica se cada guarda `#V:` tem mutante cadastrado. `ORIGINAL` é o wrapper da própria árvore testada, antes das mutações. A guarda já existia em `6714d7139`, pai da primeira fatia. `bin/tests/test_codex_n_vagas.sh:44`, `bin/tests/test_codex_n_vagas.sh:1144–1146`, `bin/tests/test_codex_n_vagas.sh:1237–1239`, `bin/codex_pergunta.sh:638`.

2. **As duas fatias preservam o fluxo.** `dc6248683` altera a mensagem de `#G:censo` e mantém o comando, o teste de `_CRC` e `_recusa2`. O selo continua buscando `CENSO da obra`. O diff `dc6248683..e7388309a` acrescenta a definição e a emissão de `SAIDA_CURTA`. A guarda órfã e o selo N-vagas já estavam assim na base das duas fatias. `bin/codex_pergunta.sh:671`, `bin/codex_pergunta.sh:893`, `bin/codex_pergunta.sh:909`, `bin/tests/test_codex_n_vagas.sh:487–490`, `bin/tests/test_codex_n_vagas.sh:1235–1239`.

3. **As seis de base apontam para uma corrida na montagem do selo.** O processo de fundo tenta `flock -n` na vaga 4 ao mesmo tempo que `_presa1` tenta adquirir a mesma trava para sondá-la. Se a sonda ganhar, o processo que deveria segurar a vaga sai. O teste registra `n_mais_1_u4_cenario: a vaga 4 nao ficou presa` e segue para D mesmo assim. Daí vêm as cinco falhas em cascata do anexo: `rc=0`, ausência de `SEM_VAGA`, Codex chamado, marcador `rc=0 motivo=OK` e um `abriu`. Qual processo ganhou a trava naquela rodada e qual foi o efeito da carga ficam **[nao verificado]**. `bin/tests/test_codex_n_vagas.sh:255`, `bin/tests/test_codex_n_vagas.sh:316–322`, `bin/tests/test_codex_n_vagas.sh:257–274`.

4. **Cura mínima para o Opus.** Fazer o processo de fundo sinalizar prontidão *depois* de adquirir a trava da vaga 4, com espera limitada e falha explícita se a montagem falhar. Preservar as asserções de `75/SEM_VAGA`, Codex não chamado e zero `abriu`. Para `enc_limpa`, manter a guarda e cadastrar um mutante que neutralize só a checagem de limpeza pós-commit. O caso deve deixar um arquivo extra após o commit e verificar que `PROXIMO` continua `construindo` com a guarda e arma com o mutante. Rodar o selo inteiro para validar as duas correções. `bin/tests/test_codex_n_vagas.sh:313–323`, `bin/tests/test_codex_n_vagas.sh:1237–1276`, `bin/codex_pergunta.sh:633–638`, `bin/codex_pergunta.sh:1191–1198`.

## 10/12 11:29 · sessao ea2633c08322 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: bloqueia 10 | proximo: obter o texto aplicável e o parecer C8, fechar P1–P10 antes do construtor | onde: app/docs/PROMPTS.md:3650

# EC141-JORNADA-42H-1012-1110

Dossiê de leitura, mão única. O aval de 10/12 fixa 44 → 42 h semanais em 16/12/2026, inclui 16–20/12 na competência 12 e veda `if` de data no motor e tocar competência exportada. O conteúdo de `r.md` segue abaixo. Nenhum arquivo foi criado, editado ou apagado, e a sonda ficou em texto. A cópia não expôs metadados Git para confirmar o `HEAD` `0c47e98b6e277a4109d4bb47da9e35b9a19fe2e0`. `app/docs/PROMPTS.md:3650` `app/docs/BACKLOG.md:1997` [nao verificado para o HEAD]

## 1. Mapa dos usos de 44 h e derivados

O grep por `EC 141`, `EC141`, `42 h`, `2520` e `42\*60`, também com espaços em torno do `*`, localizou o aval, seus registros e falsos positivos como `44,42 h` e referências à linha `2520`. O inteiro teor da EC não apareceu na árvore textual pesquisada. O único enunciado sobre a mudança usado neste dossiê é o aval. `app/docs/PROMPTS.md:3650` `app/docs/BACKLOG.md:1996-1997` `app/docs/RELATO.md:1153,1160` `app/ponto/calculador/periodo.py:165`

| Sítio | O que decide ou mostra | Fonte atual |
|---|---|---|
| `app/ponto/motor_calculo_v2.py:841-847,3405-3409,3446-3476` | **HE semanal do turno partido**, incluindo o noturno por herança. `semanal_44` desvia da HE diária. Soma minutos de relógio, exclui datas reconhecidas como feriado, subtrai **2.640**, aplica a tolerância e lança o excedente integral em HE50 no último período da última jornada computada. O alerta também fixa `44h`. | **Constante** `2640.0` e texto fixo. O modo é argumento da fábrica. `app/ponto/motor_calculo_v2.py:3859-3866,3928,4003` |
| `app/ponto/motor_calculo_v2.py:3493,3717-3749` | **Banco comercial.** O saldo usa trabalhado − extras pagos − referência proporcional. Em dobra, o trecho já pago também é retirado do banco. | **Constante** `44 * 60`. O **cadastro** decide apenas quais dias entram na proporção, via `EscalaColaborador.eh_dia_trabalho`, célula, fase, folga e feriado. `app/escala/models.py:1080-1107,1378-1406` |
| `app/ponto/motor_calculo_v2.py:3494,3576-3585,3676-3715` | **HE diária comercial.** `528 min` ou `8h48` é o exemplo de compensação de sábado em 5×2. O mensal obtém o limite pelos marcos e pelo primeiro intervalo. O cálculo avulso e a falta de marcos no mensal têm referência de **480 min**. | **Cadastro** `EscalaColaborador.marcos_do_dia` / `TipoEscala.marcos_do_dia`, ou **constante** diária de 480 no caminho indicado. A docstring menciona HE acima de 44 h, mas o bloco de HE da classe é diário. `app/ponto/motor_calculo_v2.py:3484-3494,3676-3715` |
| `app/ponto/motor_calculo_v2.py:3410-3445` | **HE diária do partido** em `relogio` ou `legais`. Em `legais`, usa até 480 min e acrescenta à base o ganho da hora noturna reduzida. | **Cadastro** do previsto do dia e da régua, com **constante** diária de 480 em `legais`. `app/ponto/motor_calculo_v2.py:1434-1449` `app/core/regua_cct.py:374-379` |
| `app/escala/models.py:46-55,135-144,198-211,1080-1107` `app/escala/utils.py:2371-2415,2432-2461` | **Previsto diário** líquido, por fase, folga, marcos e pausas. `7h20` = `440 min` e `8h48` = `528 min` podem resultar dos marcos. A busca por `7.333` não localizou regra de apuração. Os `440` de `rederivar_minutos_h06_comp11` pertencem a uma correção nominal da 11. | **Cadastro** do tipo, vínculo e `CelulaDia`; o juiz diário desconta todas as pausas declaradas. Exemplos de teste de 440 e 528. `app/ponto/tests/test_motor_partido_dia_do_turno.py:88` `app/ponto/tests/test_comercial_he_marcos.py:22,40` `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:73-77` |
| `app/ponto/motor_calculo_v2.py:1434-1477,2886-2915,3141-3167` `app/ponto/services/fechamento.py:1288-1294,1328-1331` | **HE por plantão 12×36, falta/abono e previsto mensal.** O limite de HE e o custo de falta/abono do motor leem o dia. O previsto mensal soma os minutos da grade dos dias `trabalho`/`ausencia`. | **Cadastro** dos marcos/pausas e da grade. `TipoEscala.minutos_jornada` é diário e entra no motor quando falta o juiz, como no avulso. A soma mensal não contém referência fixa de 220 h. `app/folha/export.py:1147-1173,1203-1234` |
| `app/ponto/motor_calculo_v2.py:2859-2949,3751-3798` | **DSR preservado/perdido e reflexo de HE.** O comercial faz nova passada após a HE diária. | **Cadastro** dos dias obrigatórios e justificativas injetadas, **fato** da jornada apurada e contagem dos dias no recorte. A fórmula não usa `44`, `2640` ou `220`. `app/ponto/services/fechamento.py:935-952,1346-1349` |
| `app/ponto/models.py:881-900` `app/folha/export.py:95-143,169-185,215-221` `app/ponto/services/fechamento.py:1123-1138,1242` | **Falta decidida no mensal e no TXT.** Preenche `Ausencia.minutos` ao salvar falta aprovada com zero a partir do previsto diário, preserva valor positivo, expande/rateia o intervalo cadastrado para a lavra. A 8792 leva quantidade de dias e datas. | **Cadastro/decisão** de ausência aprovada e tipo que desconta. O previsto diário é fonte da derivação inicial. |
| `app/core/regua_cct.py:39-54,374-379,396-425,428-479` | **Escolha e carimbo da régua.** Piso `relogio`, CCT vigente `legais`, `semanal_44` aceito pelo motor e mencionado no formato do carimbo. O grep dos chamadores explícitos encontrou `semanal_44` em testes, sem produtor produtivo localizado. | **Cadastro** `Empresa.regime_trabalhista`, `AplicacaoConvencao`, `Sindicato`, switch `ParametroSistema.regua_cct_ativa`. Os valores de modo acima são **constantes** da fábrica. `app/docs/RELATO-ARQUIVO.md:32159` `app/ponto/tests/test_regua_excedente.py:75-105` |
| `app/ponto/calculador/regras.py:533-544,680-707` `app/ponto/calculador/nucleo.py:285-321` `app/ponto/services/dia_pago.py:381-387,532-553` | **Calculador diário e lavra.** O diário lê previsto/CCT. DSR e banco chegam pelo ajuste mensal do `DiaPago`. | **Cadastro** diário e **resultado** do fechamento. A régua de excedente do v2 não ganha um cálculo semanal paralelo no calculador diário. `app/core/regua_cct.py:92-107` |
| `app/core/views_config.py:458-466,483-507` `app/templates/core/config/parametros.html:29` | **Divisor de HE 220 e divisor de falta 30**, exibidos na configuração arquivada. A tela recusa POST. | **Cadastro legado** `ParametroSistema.valor` para exibição, com **defaults** `220` e `30`. Nenhum leitor de apuração para as duas chaves. `app/core/configuracao_efeito.py:41-61` |
| `app/folha/export.py:383-397,419-475,1136-1141` | **TXT** lê quantidades de HE, adicional noturno, dobra, intra e falta parcial. A 8069 soma atraso e saída antecipada. O reflexo de DSR de HE e de adicional fica no Domínio. | **Resultado** `FechamentoMensal` e cadastro de rubrica. O divisor monetário efetivo do Domínio ficou [nao verificado]. `app/core/views_config.py:463-466` |
| `app/core/juizes.py:193,978,982,1039` `app/relatorios/views.py:63-79,112-129` | Inventário de leitores e relatório `horas_mes`. Agrega horas trabalhadas já gravadas. | **Resultado** do fechamento. Nenhum teto mensal em `horas_mes`. |
| `app/templates/core/manual.html:127,131,356-357` `app/templates/core/glossario.html:28-29,95,107,129` | **Texto fixo** de comercial 44 h/sem, banco, DSR, divisor 220/180 e referência de 220 h mensais. | **Constante de documentação**. |
| `app/templates/ponto/_fech_linha.html:46` `app/templates/ponto/partials/painel_fechamento.html:35` `app/templates/colaboradores/detalhe.html:58-59` `app/templates/inteligencia/index.html:194-196` | **Exibição** do reflexo ou de semanas DSR perdidas. | **Resultado** do fechamento, consumido também na inteligência. `app/inteligencia/views.py:120-125,401-413,538` |

Nas linhas atuais, `3405` abre o desvio `semanal_44`, `3463` subtrai 2.640, `3493` declara `JORNADA_SEMANAL_MINUTOS` e `2859` abre o DSR base. A busca de `JORNADA_SEMANAL`, `jornada_semanal` e `carga_semanal` localizou o par escritor/leitor da constante comercial, além dos comentários. O modelo de perfil tem `gerar_dsr` legado sem consumidor e sem campo semanal. `app/ponto/motor_calculo_v2.py:2859,3405,3463,3493,3745` `app/ponto/models.py:958-989` `app/ponto/views.py:3096-3101`

## 2. Censo de escritores, leitores e vigência

| Dado | Escritores e leitores | Vigência disponível |
|---|---|---|
| Referência semanal que decide banco e HE | Escritores em código: `JORNADA_SEMANAL_MINUTOS` e literal `2640.0`. Leitores: banco comercial e HE do partido. Nenhuma tela ou campo com escrita dessa referência foi localizado. `app/ponto/motor_calculo_v2.py:3463,3493,3745` | Nenhuma nesses dois sítios. `app/ponto/motor_calculo_v2.py:3446-3476,3717-3749` |
| Jornada **do dia** | Wizard, formulário admin, cópia e geração de tipo escrevem `TipoEscala`, seus marcos e `minutos_jornada`. Autoridades do dia, HE, falta e grade leem marcos e pausas. `app/escala/views_wizard.py:98-109` `app/escala/services/cadastro_tipo.py:271-309,376-412,425-448` `app/escala/utils.py:2371-2461` | `TipoEscala.data_ancora` estabelece fase. `EscalaColaborador.data_inicio/data_fim` versiona a atribuição do tipo ao colaborador. `app/escala/models.py:135-144,871-877` |
| Vínculo e foto diária | Porta de vínculo cria, encerra ou ajusta a vigência. A geração/edição da célula materializa o dia e seus marcos. O leitor de vínculo prioriza a geradora dentro da vigência e resolve a cobertura pelas vigências quando a célula não nomeia geradora. Fechamento e espelho montam o motor pela fatia. `app/colaboradores/services/vinculo.py:261-301,824-849,972-989,1110-1124` `app/escala/models.py:1646-1654` `app/escala/alimentacao.py:240-298` `app/ponto/services/fechamento.py:278-315,935-952` `app/ponto/services/espelho.py:1137-1148` | `data_inicio/data_fim` vale para o vínculo. A `CelulaDia` guarda a foto de cada dia. `app/escala/models.py:871-877,1646-1654` |
| Regime da empresa e CCT | A edição de empresa escreve `regime_trabalhista`. Os formulários de sindicato/aplicação e a semeadura escrevem o cadastro convencional. `regua_para` e `_aplicacao_vigente` leem regime, abrangência e vigência da CCT. `app/colaboradores/views.py:526-541` `app/core/views_config.py:261-328,390-445` `app/core/regua_cct.py:231-275,328-380` | `Sindicato.cct_vigencia_inicio/fim` existe. `AplicacaoConvencao` tem `ativo` e trilha, sem início/fim próprios na cópia. `Empresa.janela_he_desde` é precedente de vigência de **outra** política. `app/core/models.py:34-74,143-163` `app/colaboradores/models.py:117-122,150-157` |

Donos naturais candidatos, sem decisão de implementação: cadastro de política trabalhista com vigência para o teto geral por regime, vínculo vigente para carga contratual individual e aplicação da CCT vigente para exceção convencional comprovada. O tipo de escala conserva os marcos que tornam a jornada aplicável em cada dia. O horizonte `AAAA-MM` do cartório é um precedente de versionamento, com granularidade de competência. Sozinho, ele atribui a mesma versão aos dias 15 e 16 quando ambos caem na 12. `CLAUDE.md:37-44` `app/escala/models.py:46-55,871-877` `app/core/regua_cct.py:231-275` `app/ponto/services/cartorio.py:284-303` `app/docs/RELATO.md:3865`

## 3. Semana mista de 14–20/12

**Segunda a domingo.** Banco e DSR voltam até `weekday() == 0`. HE semanal usa `dia - timedelta(days=dia.weekday())`. A L-085 atribui a jornada ao dia de início resolvido pelo juiz. Assim, pelo regime interno atual, um turno iniciado em 15/12 e terminado em 16/12 integra o dia 15. Uma eventual exceção da EC para hora civil atravessando a vigência fica em P1. `app/ponto/motor_calculo_v2.py:2875-2882,3454-3464,3728-3733,3761-3766` `app/docs/LEIS.md:117`

| Sítio | Como apura hoje a semana mista |
|---|---|
| Banco comercial | Em uma fatia com os cinco dias de trabalho, continua referenciando 2.640 min. A proporção existente é de **dias previstos dentro da fatia / dias previstos da semana inteira**, multiplicada pelo mesmo teto antigo. Numa troca de vínculo, cada instância consulta os sete dias, inclusive datas fora da própria fatia. `app/ponto/motor_calculo_v2.py:3725-3749` `app/escala/models.py:1080-1107` |
| HE semanal do partido | Com `semanal_44` explicitamente injetado, compara a soma da semana com 2.640 min. Se houver duas instâncias por causa de duas fatias, cada uma tem sua própria soma e comparação com 2.640. Na fábrica produtiva encontrada, o partido recebe o modo diário `relogio` ou `legais`. `app/ponto/motor_calculo_v2.py:3405-3476` `app/core/regua_cct.py:39-54,374-379,428-459` `app/ponto/services/fechamento.py:413-433,935-952` |
| HE diária, falta e previsto | Cada data usa os marcos declarados para ela. Se os marcos continuam em 528 min, o previsto continua 528 mesmo depois de 16/12. Se o cadastro vigente passa para 504 min, a grade passa a somar 504 nos dias alcançados pela mudança. A falta decidida pode carregar minutos gravados anteriormente. `app/escala/utils.py:2371-2461` `app/ponto/motor_calculo_v2.py:3141-3167,3676-3715` `app/ponto/models.py:881-900` |
| DSR e 12×36 | DSR conta dias obrigatórios, trabalho e HE no recorte. A soma dos contadores de duas fatias pode contar a mesma semana duas vezes e produzir dois denominadores. No 12×36, o previsto mensal soma os plantões da grade e a HE lê o limite diário. `app/ponto/motor_calculo_v2.py:2859-2949,3141-3167,3751-3798` `app/ponto/services/fechamento.py:120-124,413-433,1288-1294` |
| Divisor, telas e TXT | O 220 arquivado e os textos fixos ficam iguais na árvore atual. Telas de resultados leem o fechamento. O TXT lê quantidades apuradas, sem uma divisão monetária semanal interna. `app/core/views_config.py:458-466,496-507` `app/templates/core/glossario.html:95,107,129` `app/folha/export.py:453-475` |

Candidatas de P2, sem escolha. Para 5×2 com cinco dias úteis iguais dentro de cada regra, a proporção por dia previsto dá `2×528 + 3×504 = 2.568 min`. Usar a regra do início da semana dá **2.640 min**. Usar a do fim dá **2.520 min**. Para 6×1 com duas jornadas antigas e quatro novas iguais dentro de cada regra, a proporção dá `2×440 + 4×420 = 2.560 min`. Uma proporção pelos sete dias corridos daria `2.554,2857… min`, com arredondamento a definir. O banco atual demonstra uma proporção pelos dias previstos para recorte de período. Ele não escolhe o critério de transição legal entre dois tetos. `app/docs/PROMPTS.md:3650` `app/ponto/motor_calculo_v2.py:3717-3749` [nao verificado como regra da EC]

## 4. 12×36 em dezembro e CCT de Londrina

O previsto mensal soma os plantões de trabalho e ausência da grade, com os minutos líquidos definidos pelos marcos e pausas. Com corte 21, a competência 12 cobre **21/11–20/12**. Uma alternância integral de 30 dias, sem exceções e com plantões de 720 min brutos e pausa de 60, dá **15 plantões, 10.800 min brutos e 9.900 min líquidos**. Em dezembro civil, a mesma hipótese dá **15 ou 16 plantões**, pela fase, com **165 ou 176 h líquidas**. O valor monetário do divisor é uma pergunta distinta, P6. `app/ponto/janelas.py:22-33,48-69` `app/escala/models.py:1282-1306` `app/escala/utils.py:2397-2461` `app/ponto/services/fechamento.py:1288-1294,1328-1331`

Em duas semanas alternadas, 7 plantões de 12 h dão média de **42 h brutas por semana**. Com a pausa do exemplo, a média é **38h30 líquidas**. Em semanas seg–dom isoladas, são **48/36 h brutas** ou **44/33 h líquidas**. Hoje, cumprir cada plantão previsto pode dar HE zero. Um teto semanal rígido de 42 h criaria, na semana de quatro plantões, **6 h brutas** ou **2 h líquidas** de excedente antes de tolerância, conforme a base escolhida. Se a EC preservar a escala e seus marcos, a soma da grade permanece a mesma. A aplicação de teto por semana ou média de ciclo depende de P5. `app/escala/models.py:1282-1306` `app/ponto/motor_calculo_v2.py:3141-3167` `app/docs/PROMPTS.md:3650` [nao verificado como regra da EC]

O lastro local da **PR000251/2026**, vigente de 01/02/2026 a 31/01/2028, traz a cl. 38-d com hora noturna de **60 min** no 12×36 e adicional de **20%**, a cl. 3 com piso para a **jornada legal** e a cl. 10 com janela 22h–05h aplicada por interpretação. A régua depende de empresa, aplicação e praça do vínculo. Os excertos não demonstram jornada semanal ou divisor salarial convencional próprio, nem precedência sobre a EC. O PDF integral e eventual cláusula prevalente ficam [nao verificado]. `app/core/regua_cct.py:127-150,231-275,467-479` `app/docs/LEIS.md:84` `.claude/skills/cct-vigilantes-londrina/SKILL.md:11-37`

## 5. Repousos e DSR

- **Reflexo de HE.** Em semana elegível, o v2 soma HE50 + HE100 − dobra de feriado, divide pelos dias com trabalho apurado e multiplica pelos demais dias do recorte. Com 60 min de HE, cinco dias trabalhados e dois restantes, a fórmula vigente dá **24 min** de reflexo. A mudança de 44 para 42 pode mover a base de HE e os dias de descanso se a escala mudar. O cálculo não divide por 44 nem 220. `app/ponto/motor_calculo_v2.py:2922-2946,3779-3795`
- **Desconto por falta.** Com previsão injetada, um dia obrigatório sem trabalho nem justificativa derruba o DSR da semana. O motor acumula `semanas_dsr_perdido`; o desconto da falta decidida segue `Ausencia` e a 8792. O repo mantém abertas as perguntas de lavra, rubrica e unidade de DSR devido/descontado. `app/ponto/motor_calculo_v2.py:2886-2915,2947-2949,3770-3798` `app/ponto/services/fechamento.py:1123-1138,1346-1349` `app/folha/export.py:169-185,215-221` `app/docs/FILA.md:53,57`
- **Ordem de cálculo.** O comercial refaz DSR depois de gravar HE. O partido chama o DSR da base antes de registrar a HE diária/semanal e retorna sem segunda passada. Um RED do partido precisa observar o reflexo efetivo, inclusive na semana mista. `app/ponto/motor_calculo_v2.py:3189-3220,3438-3481,3751-3798`
- **Folha externa.** O TXT entrega HE e adicional noturno, e o Domínio calcula seus reflexos. A alteração de divisor salarial e os critérios do primeiro DSR do horista no corte permanecem em P6 e P7. `app/folha/export.py:453-475` `app/core/views_config.py:463-466` `app/docs/FILA.md:34-36`

## 6. Leis herdadas e a competência 12

| Lei ou registro | Alcance nesta obra |
|---|---|
| **L-113, L-092 e guarda** | A regra geral permite recalcular exportada sem guarda, com trilha e preservação da versão anterior do TXT. A única linha nominal de guarda nesta cópia é `(9, 2026)`. O corte `ESPELHO-ONLINE` disciplina a lista ao DP gerada no ato e a ausência de TXT de reposição nos atos ali descritos. `app/docs/LEIS.md:125,155-156` `app/docs/CORTES.md:663` `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-44` `app/ponto/services/fechamento.py:39-53,734-779` |
| **C8** | O registro verificável da **volta C8 do Inventário pela Regra**, FOL-14, exige avisar o DP quando a reemissão corrige **30 → 0 min de atraso**, preservar **60 min de HE50** e guardar o TXT anterior. Isso soma trilha à L-113 no cenário de reemissão. A identificação dessa volta como o *parecer C8* nomeado no aval, e a íntegra do parecer, ficam [nao verificado]. `app/docs/FILA.md:11-22` `app/docs/RELATO.md:7868-7873` `app/docs/PROMPTS.md:3650` |
| **L-124** | Horizonte para frente, foto do passado até fato novo, backfill único em obra própria. O precedente `versao_para` resolve por competência e não representa por si só a virada de 16/12 dentro da 12. O aval de 10/12 para FOLHA confirma fato novo de feriado no seu próprio universo. `app/docs/LEIS.md:145` `app/docs/CORTES.md:513` `app/ponto/services/cartorio.py:284-303` `app/docs/RELATO.md:6` |
| **L-004** | Vale o escopo literal. A permissão geral da L-113 não amplia o aval desta obra. Empresa com comp. 12 exportada fica fora de qualquer escrita desta cura. O estado real de 12 por empresa ficou [nao verificado]. `app/docs/LEIS.md:62,155-156` `CLAUDE.md:31-32` `app/docs/PROMPTS.md:3650` |
| **L-031 e L-032** | Pausa declarada é cadastro e sai da jornada. Batida dentro do envelope continua sendo pausa. As hipóteses da matriz usam pausas explícitas. A obra INTERVALO responde pelo contrato de preassinalação em voo. `app/docs/LEIS.md:79-80` `app/docs/RELATO.md:7` `app/docs/PROMPTS.md:3651` |
| **L-114** | A b

[truncado em 20000 de 43728 caracteres]

## 10/12 11:25 · sessao 5351bfd4060c · - · - · origem=Ronald (tmux)

O mapa verificou dois usos diretos de 44 h no motor. O `MotorComercial` usa 2.640 minutos no banco semanal, com proporção baseada nos dias de trabalho do vínculo. Seu limite de HE é diário e vem dos marcos. O `MotorTurnoPartido` usa 2.640 minutos quando recebe `semanal_44`. A fábrica usada pelo fechamento resolve `relogio` ou `legais`, e o censo textual só achou quem passa `semanal_44` explicitamente nos testes. `app/ponto/motor_calculo_v2.py:3405-3476,3493,3676-3749`, `app/core/regua_cct.py:39-54,374-379,428-459`, `app/docs/RELATO-ARQUIVO.md:32159`.

Banco, HE semanal e DSR usam seg–dom. O fechamento monta um motor por fatia de vigência, resolve a régua pelo primeiro dia da fatia e soma os DSRs e bancos parciais. Cortar o vínculo no dia 16 pode contar a mesma semana duas vezes para DSR e comparar cada trecho contra 2.640 no ramo de HE semanal. A instância que calcula banco também pode consultar dias fora da sua vigência. `app/ponto/motor_calculo_v2.py:2875-2949,3446-3476,3725-3749,3758-3798`, `app/ponto/services/fechamento.py:120-124,278-284,413-433,935-952`, `app/escala/models.py:1080-1107`.

O previsto mensal do 12x36 soma os minutos previstos na grade, incluindo dias de trabalho e de ausência. O previsto diário vem dos marcos e das pausas do vínculo. A HE é calculada pelo previsto do plantão. Quinze plantões de 12 h com uma hora de pausa somam 165 h líquidas, enquanto dezesseis somam 176 h. A alternância dá média semanal bruta de 42 h em duas semanas, mas 48 h e 36 h por semana seg–dom. A cl. 38-d de Londrina só comprova a duração da hora noturna do 12x36. A cl. 3 citada fixa pisos para a jornada legal. Um divisor salarial próprio [nao verificado]. `app/ponto/services/fechamento.py:1253-1265,1288-1309,1328-1331`, `app/escala/utils.py:2397-2415,2432,2446-2461`, `app/escala/models.py:1282-1306`, `app/ponto/motor_calculo_v2.py:3134-3167`, `app/core/regua_cct.py:127-149`.

O DSR usa faltas nos dias obrigatórios e, nas semanas elegíveis, divide HE sem dobra de feriado pelos dias trabalhados e multiplica pelos dias restantes no recorte. Comercial recalcula o reflexo depois de apurar HE. Partido fecha o DSR no `super()` antes de gravar HE e retorna sem nova passada. O TXT importa HE e adicional e deixa o reflexo para o Domínio. A falta decidida no fechamento vem de `Ausencia.minutos`, preenchido a partir do previsto quando a falta aprovada ainda tem zero. A exportação rateia o total registrado igualmente pelos dias do registro para a lavra e envia contagem e datas na 8792. `app/ponto/motor_calculo_v2.py:2859-2949,3189-3220,3438-3481,3751-3798`, `app/folha/export.py:113-143,215-220,467-474`, `app/ponto/models.py:881-900`, `app/ponto/services/fechamento.py:1123-1138,1242`.

O divisor 220 é texto e padrão de configuração arquivada, com leitura de exibição e recusa do POST. A ocorrência 440 em teste é o resultado de marcos cadastrados com 500 minutos brutos e 60 de pausa. `app/core/views_config.py:458-466,482-507`, `app/core/configuracao_efeito.py:39-51`, `app/templates/core/manual.html:127,131,356`, `app/templates/core/glossario.html:95,107,129`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:61-76,242-244`.

O Natal pertence à competência 01/2027 com corte dia 21. Seu dia é o início resolvido do plantão, o 12x36 simples admite HE normal do próprio plantão, e a dobra convencional depende do campo cadastrado. No ramo `semanal_44`, a soma exclui a data sempre que `eh_feriado` responde verdadeiro. O corte sobre tolerância semanal já foi registrado por dia antes da reconciliação e o código ainda usa `10×dias`. `app/ponto/janelas.py:22-45,48-75`, `app/core/views_config.py:122`, `app/ponto/motor_calculo_v2.py:1017-1037,3134-3167,3454-3465`, `app/core/regua_cct.py:473-479`, `app/docs/RELATO.md:1128-1130`.

## 10/12 11:24 · sessao a4681836119e · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: achado | proximo: encaminhar o tipo 471 para revisão cadastral pelo admin [nao verificado] | onde: app/docs/PROMPTS.md:3651

Tabela **TIPOS** da saída raspada fornecida para 10/12/2026. Reexecução na sombra [nao verificado].

| tipo_pk | codigo | descricao | inicio_fim | span_min | trabalho_com_60_min | horarios_por_dia_preenchido | colabs_vigentes |
|---:|---|---|---|---:|---:|---|---:|
| 471 | `72` | busines2 | 07:30-13:30 | 360 | 300 | `false` | 1 |

**Totais da saída fornecida:** `n_tipos = 1`, `n_colabs = 1` [nao verificado].

Universo solicitado: tipos com vínculo vigente em 10/12/2026 e `intervalo_duracao_min = 60`. Campos em `app/escala/models.py:875` e `app/escala/models.py:110`.  
Recorte solicitado: sem janela fixa nem intervalo declarado em `horarios_por_dia`, com `span_min − 60 ≤ 360 min` [nao verificado].  
Limite: `horarios_por_dia_preenchido` só marca se o campo está preenchido. O conteúdo de cada dia fica sem leitura [nao verificado].

_11345 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
