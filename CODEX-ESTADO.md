# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 16:26** · publicado em **23/12/2026 16:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 16:26 · sessao 98f54b85b39c · - · - · origem=Ronald (tmux)

### Leis e convivência

- **Origem da cura:** ampliação da foto dentro da porta existente, conforme LEI-AKITA 1, 2 e 8 (`CLAUDE.md:11,14,29`, `app/docs/LEIS.md:59-61`). A foto lê os valores persistidos por cada escritor.
- **Padrão:** `CQRS com projecoes reconstruiveis`, que nomeia expressamente `DiaPago` e `FechamentoMensal` (`app/docs/GLOSSARIO.md:25`, `app/docs/LEIS.md:144,146`).
- **Guarda:** L-113 prevalece fora da `GUARDA_COMPETENCIA`. A competência 09 permanece protegida. As competências 10 e 11 seguem as autorizações vigentes, inclusive a emenda da regravação da 11 (`app/docs/LEIS.md:127,160-161`, `app/docs/CORTES.md:817,1126,1293-1299`).
- **Script órfão:** L-111 exige remoção no ato após migração do último chamador. Mudança de instrumento tem pouso próprio conforme L-105 (`app/docs/LEIS.md:133,139`, `app/docs/CORTES.md:519,956`).
- **Teto:** duas voltas, reduzindo ou encerrando se esgotadas. Se a obra dependesse de juiz ainda em unificação, seria fatia da dona (`app/docs/CORTES.md:920,979`).

### Arquivos e obras vivas

| Obra | Convivência |
|---|---|
| ORDEM-CADASTRO-CELULA | Fatias 1 e 2 encerradas sem pouso. K1 viva, fechamento/publicador em saldo (`app/docs/BACKLOG.md:2232`, `app/docs/RELATO.md:1435`). |
| DIA-DA-BATIDA-JUIZ-UNICO | Consome a lavra e possui intervenções em `dia_pago.py` e `fechamento.py`. Concentrar O196 na fotografia (`app/docs/RELATO.md:1748,1753`). |
| O121 | Fatias 2 e 3 pendentes. Fatia 4 encerrada, desenho C em saldo (`app/docs/BACKLOG.md:1414-1417`). |
| V3-BATERIA | Casos de cálculo pela regra, fora do RED específico da fotografia (`app/docs/BACKLOG.md:1779`, `app/docs/LEIS.md:138,159`). |
| PIRAMIDE | Guarda e mapa em obra. Leitura direta da autoridade permitida quando responde à pergunta inteira sem recalcular (`app/docs/BACKLOG.md:2421`, `app/docs/CORTES.md:928`). |

PAR e FOLHA-ONLINE encerradas sem pouso (`app/docs/BACKLOG.md:2195,2654`), liberando a disputa histórica por `recalcular_fechamento.py` (`app/docs/RELATO.md:6326,6370`). Conflitos concretos com diffs das cópias de obras vivas [nao verificado].

O teste existente `app/ponto/tests/test_o208_contador_do_recalculo.py:25,60,71,84` importa `RUBRICAS` e `foto`. O teste de escopo já cobre seleção todo/nominal/vazia/empresa (`app/ponto/tests/test_fechamento_escopo_colabs.py:54-70`).

**Perguntas de lei: 0.** As leis vigentes respondem ao recorte de fotografia, sem criação de autoridade. Qualquer apply protegido conserva a exigência de aval literal (`app/docs/LEIS.md:59-62,69,140,160-161`).

## 23/12 16:25 · sessao ca89abd577cc · - · - · origem=Ronald (tmux)

Leitura concluída. O contrato deve reaproveitar `CAMPOS_DIA` e `CAMPOS_AJUSTE`, comparar as chaves naturais de ambas as versões e manter as unidades originais. `rubricas_do_dia` oferece um recorte de apresentação e deixa campos lavrados de fora. (`app/ponto/services/dia_pago.py:33-46,354-382,994-1021`).

A fotografia precisa distinguir colaboradores processados, linhas mensais e linhas diárias, inclusive as recusas da lavra e os vetos da guarda. (`app/ponto/services/fechamento.py:1124-1156,1507-1594,1631-1634`).

As citações e o contrato detalhado foram enviados ao agente principal. Nenhuma alteração de arquivo foi realizada.

## 23/12 16:25 · sessao 3dd2b53a5fe1 · O121 · leitura · origem=Code

RESUMO: achado | proximo: rodar sonda no tenant | onde: app/docs/CORTES.md:548

**x_1:** 11 pessoas na competência 11 e 16 na 12. O critério `valores_do_gravado != None` comprova existência do mensal, inclusive se todos os valores estiverem zerados. (Anexo `x_1_medida.txt:2-3`, `app/ponto/portas/regen_exportada.py:77-84`.)

### 1. Saída do universo

| Caminho | Resultado |
|---|---|
| Desligamento anterior à janela | Exclusão legítima. `app/ponto/services/fechamento.py:557-573` |
| Desligado com demissão nula | Exclusão legada. Legitimidade do cadastro [nao verificado]. `app/ponto/services/fechamento.py:540` |
| Vínculo encerrado | Isoladamente, permanece no universo. `app/colaboradores/services/vinculo.py:917-942` |
| Empresa trocada ou corte alterado | Pode alterar a elegibilidade do desligado pela janela da empresa atual. `app/ponto/services/fechamento.py:561-572` |
| Cadastro apagado | O mensal protege o colaborador contra exclusão (`PROTECT`). `app/ponto/models.py:410-412` |

Demissão dentro ou depois da janela mantém a pessoa no universo. Motivo histórico de cada ID [nao verificado]. `app/ponto/services/fechamento.py:561-573`.

### 2. TXT

**Quem permanece fora do universo fica fora do TXT efetivamente gerado.**

- Tela → prévia → `dias_que_seguram` → `classificar_export` sobre o gravado. `app/templates/folha/exportar.html:30`, `app/folha/views.py:339-376`, `app/folha/fora_da_folha.py:151`.
- POST → `gerar_dominio_txt` → `recalcular_fechamento_mes(somente_leitura=True)` → `classificar_export` → `montar_linhas_export` → `validar_layout_dominio` → `conteudo_do_txt` → `ExportacaoDominio.registrar` → download. `app/folha/urls.py:21`, `app/folha/views.py:201-319`.
- Existem guardas de autorização, integração, prontidão da porta, existência de mensal, linhas emitíveis e layout. Há aviso de reexportação e retenções. Guarda específica para x_1 [nao verificado]. `app/folha/views.py:127-196,262-319`.
- A prévia pode identificar demissões anteriores ou dentro da janela como `rescisao_modulo_proprio`. `app/folha/export.py:54-61,987-992`.

### 3. Relavratura e consumidores

O valor fica parado enquanto a pessoa estiver fora. O escritor restringe inclusive chamadas individuais pelo universo. Batidas e alterações de células podem disparar relavratura. Justificativas também podem invalidar o carimbo. `app/ponto/services/fechamento.py:758-762,2357-2365`, `app/ponto/registro_batida.py:276-285`, `app/ponto/portas/celula.py:596-606`, `app/ponto/services/justificativa.py:452-456`.

O escritor canônico é `recalcular_fechamento_mes`. Existem também restauração e operações de carimbo. `app/ponto/services/fechamento.py:1423,1646-1698,1765-1776`.

Leitores adicionais encontrados incluem:

- Saldo de rescisão. `app/folha/services/rescisao.py:71-86`.
- Relatórios de horas e inconsistências. `app/relatorios/views.py:76,147`.
- Detalhe 360, inteligência e ranking HE. `app/colaboradores/services/detalhe.py:115`, `app/inteligencia/resumo.py:36`, `app/folha/services/ranking_he.py:111`.
- Comparação do cartão e retrato de dias pagos. `app/relatorios/cartao_pela_celula.py:241`, `app/ponto/services/dia_pago.py:532`.

### 4. Lei viva

**Existe corte expresso:** desligado com demissão anterior à janela deve ter a linha aposentada, com `status=encerrado` e `derivado_em=NULL`. `app/docs/CORTES.md:548`.

A implementação ainda apresenta somente os status aberto, aprovado e exportado. `app/ponto/models.py:403-415`.

Para outras causas de exclusão, **lei falta** [nao verificado]. Candidatas lidas: L-113 (`app/docs/LEIS.md:160-161`), O50 (`app/docs/CORTES.md:939-944`) e O121 (`app/docs/CORTES.md:996-1005`).

### 5. Saídas existentes

- **Pago × devido:** comando avulso para competência entregue. Ausência de cálculo cai em `sem_devido`, imprime o motivo e fica sem pauta gravada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:111-141,163-172`.
- **Tela de fechamento:** omite x_1 pelo próprio universo. `app/ponto/views.py:1141-1165`.
- **Vigia de projeções vencidas:** alcança o resíduo se `derivado_em=NULL`. `app/ponto/services/fechamento.py:2188-2241`.
- **Porta pré-TXT:** mede gravado/lavratura inclusive de pessoas excluídas do TXT, mas essas divergências ficam fora do contador bloqueante. `app/folha/porta_export.py:719-752`.

Cobertura dos IDs pelas listas ao DP e execução efetiva dessas verificações [nao verificado].

### 6. Sonda

Executar no shell já posicionado no tenant. `None` representa ausência de apuração. Os minutos usam o mapeamento vigente das rubricas, com a falta integral convertida de `horas_falta`, pois o TXT a emite em dias. `app/folha/export.py:388-475,825-859,1156-1163`, `app/ponto/models.py:432`.

Tempo efetivo [nao verificado]. A sonda tem limite de execução de 150 segundos e timeout SQL.

```python
import signal
import traceback
from django.db import connection, transaction

from colaboradores.models import Colaborador
from colaboradores.services.desligamento import esta_desligado
from ponto.models import FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto.services.fechamento import (
    universo_da_competencia,
    recalcular_fechamento_mes,
)
from folha.export import (
    competencia_entregue,
    classificar_export,
    montar_linhas_export,
    eventos_do_fechamento_da_competencia,
    _rubricas_map,
)

IDS = {
    11: [41, 510, 667, 746, 832, 929, 939, 946, 951, 963, 997],
    12: [270, 292, 518, 569, 638, 723, 746, 909, 921, 946,
         951, 963, 967, 1022, 1023, 1033],
}
ANO = 2026


class PrazoSonda(BaseException):
    pass


def timeout(*_):
    raise PrazoSonda()


def minutos(fechamento, rubricas):
    if fechamento is None:
        return None
    eventos = eventos_do_fechamento_da_competencia(fechamento)
    eventos = list(eventos) + [('falta_diurna', fechamento.horas_falta)]
    totais = {}
    for evento, horas in eventos:
        rubrica = rubricas.get(evento)
        codigo = rubrica.codigo_fopag.zfill(4) if rubrica else (
            'sem_rubrica/' + evento
        )
        totais[codigo] = totais.get(codigo, 0) + float(horas or 0) * 60
    return {k: round(v, 2) for k, v in totais.items()}


def sonda():
    if connection.schema_name == 'public' or connection.in_atomic_block:
        raise RuntimeError('Exige schema tenant e transacao propria')

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '12s'")

        for mes, ids in IDS.items():
            pessoas = Colaborador.objects.filter(
                pk__in=ids
            ).select_related('empresa').in_bulk()

            gravados = {
                f.colaborador_id: f
                for f in FechamentoMensal.objects.filter(
                    mes=mes, ano=ANO, colaborador_id__in=ids
                ).select_related('colaborador__empresa')
            }

            dentro = set(universo_da_competencia(mes, ANO).filter(
                pk__in=ids
            ).values_list('pk', flat=True))

            opcoes = dict(
                colaborador_ids=ids, somente_leitura=True,
                retornar_objeto=True, propagar_falha=True,
            )

            devido = recalcular_fechamento_mes(
                mes, ANO, calcular_devido=True, **opcoes
            )
            lido_txt = recalcular_fechamento_mes(mes, ANO, **opcoes)

            for cid in ids:
                c = pessoas[cid]
                emp = c.empresa
                g = gravados.get(cid)
                inicio, _ = janela_fechamento(mes, ANO, emp)

                if cid in dentro:
                    motivo = 'no_universo_hoje'
                elif esta_desligado(c) and c.data_demissao is None:
                    motivo = 'desligado:data_demissao_nula'
                elif esta_desligado(c) and c.data_demissao < inicio:
                    motivo = 'desligado:data_demissao_antes_inicio'
                else:
                    motivo = '[nao verificado]'

                f = lido_txt.get(cid)
                fechs = [f] if f is not None else []
                abertos = {}
                if g is not None and g.status in ('aberto', 'aprovado'):
                    abertos[cid] = g.turnos_abertos

                itens = classificar_export(
                    emp, mes, ANO, fechamentos=fechs,
                    abertos_gravados=abertos,
                )
                linhas, entra = montar_linhas_export(
                    emp, mes, ANO, itens=itens, fechamentos=fechs,
                )
                rubricas = _rubricas_map(emp)

                print(dict(
                    comp=mes,
                    id=cid,
                    motivo=motivo,
                    empresa_exportada='sim' if competencia_entregue(
                        emp.pk, mes, ANO
                    ) else 'nao',
                    minutos_gravados=minutos(g, rubricas),
                    minutos_hoje=minutos(devido.get(cid), rubricas),
                    elegivel_txt=cid in entra,
                    incluido_txt=bool(linhas),
                ), flush=True)

        transaction.set_rollback(True)


anterior = signal.signal(signal.SIGALRM, timeout)
signal.alarm(150)

try:
    sonda()
except BaseException as erro:
    atual = erro
    while atual is not None:
        for quadro in traceback.extract_tb(atual.__traceback__):
            print('ERRO', type(atual).__name__,
                  quadro.filename, quadro.lineno, flush=True)
        atual = atual.__cause__
    raise SystemExit(1) from None
finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, anterior)

print("FIM OK")
```

Limitação da função real: existem capturas internas na montagem da grade que convertem exceções em campos nulos, mesmo com `propagar_falha=True`. Para os IDs que continuarem fora do universo, esse laço sequer executa. `app/ponto/services/fechamento.py:758-762,1359-1378`.

## 23/12 16:23 · sessao 4c1bb9fbc46a · ENTRADA-LOTE4-2312 · leitura · origem=Code

RESUMO: achado | proximo: O196 — completar a foto da porta de relavratura | onde: app/ponto/management/commands/recalcular_fechamento.py:57

## Critério de entrada

A ordem vigente exige medida pela função real, saída existente antes de obra nova, absorção pela dona do juiz e teto de voltas. Abaixo de 10 colaboradores, sem dinheiro errado já exportado, a saída é cadastro ou DP. `CLAUDE.md:255-283`

Os tetos abaixo são propostas de escopo. Nenhuma execução em banco foi realizada. Os números atuais de produção ficam [nao verificado].

## 1. O200 — PINO-GEO-LE-O-JUIZ

- **(0) Fechada.** Pousou em 08/10, commit `6c53bc46`, incluindo o complemento raio-zero. Baixa registrada em 07/12. `app/docs/BACKLOG.md:1667`
- **(1) Já faz.** `_geo_do_pino` consome `classificar_posicao`, a mesma autoridade usada pelo geofence. O cadastro recusa raio não positivo e o vigia conta raios inválidos. `app/colaboradores/views.py:2667-2700`, `:884-891`, `app/ponto/services/geofence.py:95-123`, `:169-206`, `app/colaboradores/services/geofence_raios.py:35-75`
- **(2) Medida.** Em 08/10, 320 de 25.539 batidas retiradas do vermelho, contador de 54 para 48 e zero postos inválidos de 226. Colabs, dias e minutos por competência [nao medido]. Sonda mínima: executar o classificador puro sobre as batidas, confrontar com `_geo_do_pino` e agrupar divergências por competência, colab e dia. Cruzar com as rubricas de `DiaPago` para verificar eventual efeito financeiro. `app/docs/BACKLOG.md:1667`, `app/ponto/services/dia_pago.py:994`
- **(3-4) Saída.** Cadastro e vigia já existentes. Lei do leitor único satisfeita. Dependência de outra obra viva [nao verificado]. `app/docs/LEIS.md:59-60`, `app/docs/CORTES.md:560`
- **(5) Apetite.** Zero voltas. Os testes já cobrem o caso original, raio inválido e vermelho legítimo. `app/colaboradores/tests/test_o200_pino_geo_le_o_juiz.py:128`, `:181`, `:204`, `:246`, `:303`

## 2. O196 — FOTO DA RELAVRATURA

- **(0) Viva.** A ENTRADA de 13/12 confirmou expressamente que é obra. Em 17/12 ainda aguardava a PAR liberar `dia_pago.py`. A PAR encerrou sem pouso posteriormente. `app/docs/RELATO.md:8996`, `:13501`, `app/docs/BACKLOG.md:2195`
- **(1) Defeito permanece.** `foto()` lê somente `FechamentoMensal`. O mesmo comando chama a relavratura que escreve também `DiaPago` motor e oráculo. Uma alteração exclusivamente diária fica invisível na foto. `app/ponto/management/commands/recalcular_fechamento.py:57-71`, `:117-135`, `app/ponto/services/fechamento.py:1460-1472`, `:1536-1554`, `app/ponto/services/dia_pago.py:359-382`
- **(2) Medida.** Em 05/10, competência 10, motor 10.720 → 10.759 linhas, oráculo 7.703 → 9.221 linhas e 387 → 463 colabs. O universo mensal tinha 572 fechamentos para 568 elegíveis, com zero elegíveis perdidos. Em 13/12, na sombra, 597 colabs com linha diária, 625 na mensal e 22.288 linhas de dia fora da foto. Dias efetivamente modificados e minutos [nao medido]. `app/docs/BACKLOG.md:1663`, `app/docs/RELATO.md:8996`
- **Sonda mínima.** Ler `universo_da_competencia`, `foto()` e as duas versões de `DiaPago`. Comparar fotos históricas disponíveis por colab, data, tipo e versão, contando inclusões, exclusões e diferenças de minutos por rubrica. Ajustes mensais ficam identificados separadamente. `app/ponto/services/fechamento.py:511`, `:548-573`, `app/ponto/services/dia_pago.py:33-43`
- **(3-4) Saída.** A cura cabe dentro da própria porta existente. O O121 e a DIA-DA-BATIDA consomem o resultado da lavra. A ampliação da foto pode ser feita sem alterar essa lavra. `bin/snapshot_relavratura_10_2026.py:5-8`, `app/docs/BACKLOG.md:1414`, `:1943`
- **(5) Apetite.** Duas voltas propostas. Primeira para fotografia, unidades dos contadores e RED de mudança exclusivamente diária. Segunda para migrar o consumidor do snapshot e conferir. Arquivos `recalcular_fechamento.py`, `bin/snapshot_relavratura_10_2026.py` e teste da porta. A mudança dispensa alteração do motor e do gravado. Apply que toque exportada exige o `!` aplicável. `CLAUDE.md:193-196`, `:277-281`

## 3. O136 — DISPATCH DO TURNO PARTIDO

- **(0-1) Viva, com defeito presente.** `get_motor` consulta `eh_turno_partido` quando o rótulo já indica partido. O sentido inverso permanece sujeito a `MOTOR_POR_BASE`. A geometria deveria mandar nos dois sentidos pela L-091. `app/docs/BACKLOG.md:1601`, `app/ponto/motor_calculo_v2.py:4089-4143`, `app/escala/servico_jornada.py:130-164`, `app/docs/LEIS.md:126`
- **(2) Medida.** Em 03/10, 341 templates examinados. Sentido A corrigido em 37 templates, com 26 vínculos ativos. Sentido B, dois templates e dois colabs ativos. Dias e minutos desse sentido B, inclusive erro no TXT vigente [nao medido]. `app/docs/BACKLOG.md:1601`
- **Sonda mínima.** Comparar `_eh_partido_do_tipo` e a classe devolvida por `get_motor` em todos os templates. Para os divergentes, localizar `vinculo_do_dia` por competência e apurar o contrafactual em memória, com diferença por rubrica contra o gravado. `app/escala/alimentacao.py:240`, `app/ponto/services/fechamento.py:654-700`
- **(3-4) Saída.** Lista ao DP e caso na V3 pelo alcance conhecido. Se a nova medida justificar construção, cabe na PIRAMIDE-DOS-JUIZES, camada dos consumidores da autoridade existente. `CLAUDE.md:268-275`, `app/core/juizes.py:230`, `app/docs/BACKLOG.md:2421`
- **(5) Apetite.** Uma volta de sonda. Eventual cura estrutural em duas voltas propostas, alterando `motor_calculo_v2.py` e testes do dispatch. Exige `!` do Ronald. `CLAUDE.md:123`, `:193-196` [nao verificado]

## 4. O178 — PAUTA DO DP SEM PRAZO

- **(0) Não abre.** Decisão de 13/12 registrou dois colaboradores sem pauta e zero pautas sem prazo na cópia de ensaio. A O143 pousou em 14/12 com lista do admin e prazo para cadastro sem vínculo. `app/docs/BACKLOG.md:1645`, `:1611`, `app/docs/RELATO.md:10602`
- **(1) Parcial.** Existe o encaminhamento de divergências, mas a porta geral ainda admite criação de pauta sem prazo. A correção específica da O143 não prova cobertura universal. `app/ponto/services/pautas_dos_discordantes.py:147-214`, `app/pautas/services.py:176-177`
- **(2) Medida.** Em 04/10, sete pautas do col882 sem leitura, conclusão ou prazo, dentro de 759 abertas de 957. Em 13/12, dois colabs sem pauta. Minutos por competência [nao medido]. `app/docs/BACKLOG.md:1645`
- **Sonda mínima.** Usar `dono_da_divergencia` e `sincronizar(apply=False)` para confrontar BATIDA e CADASTRO com as pautas vivas, prazo, leitura e dias alcançados. Cruzar esses dias com `DiaPago` e TXT vigente. `app/ponto/management/commands/e6_oraculo.py:54`, `app/ponto/services/pautas_dos_discordantes.py:56-134`, `:147-214`, `app/pautas/models.py:76-93`
- **(3-4) Saída.** Lista ao DP, aproveitando O143 e a lista única da DIA-DA-BATIDA. A L-099 já determina o dono. A L-062 trata do silêncio de emissores, mas não fixa prazo geral de toda pauta. **Lei falta** para impor um prazo universal, caso se queira ampliar esse escopo. `app/docs/LEIS.md:98`, `:124`, `app/docs/CORTES.md:1502-1512`
- **(5) Apetite.** Zero voltas de construção agora. Uma sonda. Eventual ampliação alcançaria o escritor existente `pautas_dos_discordantes.py`, `pautas/services.py` e testes. `CLAUDE.md:263-275`

## 5. O79 — SELO DE FALTA × FURO

- **(0) Viva.** O selo permanece parcial. `app/docs/BACKLOG.md:1578`, `app/docs/LEIS.md:122`
- **(1) Parcial.** O motor distingue faltas injustificadas, enquanto a lavra usa `datas_falta` para transportar furos. O desconto efetivo tem catálogo próprio. Existe caso AUS-05 com perda de furo apurado, marcado como skip. `app/ponto/motor_calculo_v2.py:3000-3047`, `app/ponto/services/fechamento.py:1159-1163`, `app/folha/export.py:125-143`, `app/ponto/tests/test_inventario_ausencia.py:105-144`, `app/docs/FILA.md:25`
- **(2) Medida.** O RED sintético está documentado. Colabs, dias e minutos de produção [nao medido]. `app/docs/RELATO.md:12745`
- **Sonda mínima.** Censo AST de consumidores de `dias_falta`, `datas_falta` e `furo_apurado`. Por competência, confrontar `coletar_furos`, `datas_em_aberto_de`, falta decidida e rubricas de `DiaPago` e TXT, agrupando divergências por dia e pessoa. `app/ponto/services/fechamento.py:654-700`, `app/ponto/services/dia_decidido.py:276-354`, `app/folha/export.py:169-184`
- **(3-4) Saída.** FATIA DE V3-BATERIA para o selo do conceito. Leitor paralelo confirmado pertence à PIRAMIDE. A DIA-DA-BATIDA participa quando a divergência depende da atribuição do turno aberto ao dia. L-039 e L-088 já respondem a regra. `app/docs/BACKLOG.md:1779`, `:2421`, `app/docs/LEIS.md:89`, `:122`, `app/ponto/services/dia_decidido.py:347-354`
- **(5) Apetite.** Uma volta proposta de testes e censo. Arquivos `test_inventario_ausencia.py`, bateria V3 e selo AST. Eventual cura de motor ou gravado exportado exige `!`. `CLAUDE.md:193-196` [nao verificado]

## 6. O235 — BO-WIZARD-DIZ-O-QUE-GRAVA

- **(0) Fechada.** No ar em 13/12 às 15:39, `59562219b`. Inteira de 20.101 testes, RC zero, com smoke de leitura nas duas cascas. `app/docs/BACKLOG.md:1685`, `app/docs/RELATO.md:9663`, `:9667`
- **(1) Já faz.** O wizard explica vazio na criação, preservação na edição, zero sujeito à validação e o comportamento dos horários próprios. A porta `salvar_tipo` preserva essa semântica. `app/templates/escala/wizard_tipo_escala.html:99`, `:112`, `:443-460`, `app/escala/services/cadastro_tipo.py:240-248`, `:265-270`
- **(2) Medida.** Em 10/10, 355 tipos, 333 com 60 minutos, 22 digitados e zero com valor zero. Em 13/12, 169 colabs no censo da sombra. Dias e minutos de folha [nao medido]. A intenção histórica de quem deixou o campo vazio é [nao verificado]. `app/docs/BACKLOG.md:1685`, `app/docs/RELATO.md:8569`
- **Sonda mínima.** Ler vínculos e jornadas efetivas dos tipos alcançados por competência e as rubricas diárias correspondentes. Isso mede exposição ao cadastro, preservando a limitação sobre a intenção histórica. `app/escala/alimentacao.py:240`, `app/ponto/services/dia_pago.py:994`
- **(3-5) Saída.** Aviso já entregue. Zero voltas. Dependência de juiz em unificação [nao verificado]. Testes existentes pela porta de cadastro. `app/docs/RELATO.md:8579`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:29`, `:45`, `:57`

## 7. ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA

- **(0) Viva, registrada.** `app/docs/BACKLOG.md:1385`
- **(1) Defeito estrutural permanece.** `EmpresaAdmin` permite editar os campos de HE. O escritor `atualizar_empresa` existe e é usado pelos comandos de produção. A tela ordinária de Empresa não oferece esses oito campos. `app/colaboradores/admin.py:7-20`, `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/views.py:625-628`, `app/ponto/management/commands/aplicar_janela_he_total.py:119-125`
- **(2) Medida.** Em 10/10, 15 campos expostos, oito de HE. Alterações efetivamente feitas pela porta paralela, colabs, dias e minutos por competência [nao medido]. `app/docs/BACKLOG.md:1385`
- **Sonda mínima.** Censo do formulário efetivo `EmpresaAdmin.get_form`, histórico das alterações do admin e `LogAuditoria`. Onde houver antes/depois, confrontar o efeito das configurações na apuração real por competência e no TXT. `app/core/models.py:285-306`, `app/core/configuracao_efeito.py:219-237`, `app/ponto/services/fechamento.py:654-686`
- **(3-4) Saída.** Cabe na porta de cadastro e no escritor existente. A L-007 decide a unicidade do escritor. **Lei falta** para estender a restrição a toda a entidade, incluindo inclusão e exclusão. As candidatas L-004 e L-007 estabelecem escopo e escritor, enquanto `SoLeitura` abrange todos esses atos. `app/docs/LEIS.md:62`, `:65`, `app/core/admin.py:53-75`, `app/docs/BACKLOG.md:1385`. Alteração da classificação estrutural precisa ser coordenada com a PIRAMIDE. `app/docs/BACKLOG.md:2421`
- **(5) Apetite.** Uma volta de censo e uma de proteção dos oito campos pela porta, propostas. `app/colaboradores/admin.py` e teste. A restrição geral espera `!` pelo escopo de negócio registrado. A proteção da porta dispensa alterar motor ou dados de escala e vínculo. `CLAUDE.md:193-196`

## 8. LOTE-ATRASO-ADMITIDO

- **(0) Viva, estacionada em `!`.** A tela antecedente foi fechada em 09/10. A ordem do lote continua registrada para depois da S5b. `app/docs/BACKLOG.md:1475-1476`
- **(1) O sistema tem validação individual.** O lote atual limita-se à classe A. `classe_do_lote` manda para B a resposta fora do envelope folhista. `app/chamados/services/validacao.py:708`, `:1196-1280`, `:1361-1403`
- **(2) Medida.** Em 01/10, 757 respostas examinadas, incluindo 153 atrasos, 178 antecipações e 426 fora do marco. Elegíveis pelo futuro teto, pessoas, dias e minutos efetivamente descontados [nao medido]. `app/chamados/juizes.py:2175-2178`
- **Sonda mínima.** Consumir `fila_validar_classificada`, `delta_da_resposta` e `folha_julga_pontualidade`, identificando atrasos admitidos pelo sinal e pelo tipo de marco. Agrupar por competência e medir DIFF das rubricas em memória, sem chamar o escritor. `app/chamados/services/validacao.py:1442-1468`, `app/chamados/juizes.py:2138-2243`
- **(3-4) Saída.** A validação individual já oferece saída ao admin. O lote depende das entradas de marco e dia usadas pela RESOLVER-F1 e DIA-DA-BATIDA. **Lei falta** para o valor do teto cadastral e as condições da ampliação. L-084, L-093 e o envelope atual não concedem esse lote adicional. `app/docs/LEIS.md:118`, `:113`, `app/docs/PROMPTS.md:314-316`, `app/chamados/services/validacao.py:1387-1401`
- **(5) Apetite.** Zero voltas agora. Duas propostas após censo e `!`, usando cadastro, validação existente, view, template e testes. O ato que move dinheiro permanece sujeito à autorização literal. `app/docs/BACKLOG.md:1476`, `CLAUDE.md:193-196`

## 9. O10 — TROCA-DE-PLANTÃO

- **(0) Absorvida.** A construção seguiu como O10-TROCA-DE-PLANTAO-ENTRA. A porta documental da permuta recíproca pousou em 17/12, com saldo de tela. `app/docs/BACKLOG.md:2825`, `:2829`, `:2877`
- **(1) Parcial.** `trocar_plantao` já valida o par, os documentos e escreve as células com trilha e recálculo. A oferta atual de Resolver dia ainda não oferece a troca simples pelo caminho examinado. `app/ponto/portas/celula.py:895-981`, `app/colaboradores/services/calendario.py:96-139`
- **(2) Medida.** O censo de 01/10 corrigiu o anterior para 16 lançamentos, 12 aprovados, dois rejeitados e dois aguardando. Colabs, dias e minutos efetivos no TXT [nao medido]. `app/docs/BACKLOG.md:1455`
- **Sonda mínima.** Cruzar `Ausencia` do tipo `troca_de_plantao`, trilha do escritor, cedente, substituto e rubricas de falta, HE100, AN e intra no `DiaPago` e TXT vigente. Agrupar pela competência de apuração. `app/ponto/portas/celula.py:895-981`, `app/ponto/services/fechamento.py:1975`, `app/folha/export.py:460-462`, `:804`, `:881`
- **(3-4) Saída.** SOLO vai à lista do admin para obtenção do par. A tela é fatia da O10-TROCA-DE-PLANTAO-ENTRA e cruza RESOLVER-F1 e FOLGA-TRABALHADA-RESOLVE no botão, ORDEM-CADASTRO-CELULA na escrita e O121 nas guardas de competência. `app/docs/PROMPTS.md:1898-1907`, `app/docs/BACKLOG.md:1165`, `:1414`, `:2232`, `:2586`
- **(5) Apetite.** Uma volta de sonda/lista. A UI fica na dona. Arquivos de calendário, Resolver e escritor de células. A conversão dos legados exige DRY e `!` quando toca escala ou gravado exportado. `app/docs/CORTES.md:465`, `CLAUDE.md:193-196`

## 10. O95 — PAUSA DECLARADA ABSORVE QUEM NÃO VOLTOU

- **(0) Baixada.** Baixa de 07/12 e destinação à lista do DP em 11/12. `app/docs/BACKLOG.md:1583`
- **(1) Existe resgate.** A absorção pelo marco continua, mas `_fechar_aberto_na_pausa_sem_volta` recupera a saída quando há fato posterior que permite fechar o turno. A cobertura de todos os casos residuais é [nao verificado]. `app/ponto/turnos.py:1091-1175`, `:1363-1383`, `:1505-1510`
- **(2) Medida.** Em 27/09, col727 com perda de 38,02 h em sete dias. A candidata medida recuperava de 135,47 para 159,49 h, mas produzia efeitos em outros colabs. Em 15/11, desligar o resgate na sombra afetou 66 colabs da emp2, com redução de 44,75 h trabalhadas. Passivo atual [nao medido]. `app/docs/BACKLOG.md:1583`, `app/docs/RELATO-ARQUIVO.md:45639`
- **Sonda mínima.** Executar `turnos_do_colab` e `realizado_dos_turnos`, contar saídas absorvidas sem retorno, identificar quais o resgate corrigiu e comparar o restante com as rubricas pagas, por competência. `app/ponto/turnos.py:690`, `:1864`, `app/ponto/services/dia_pago.py:917`
- **(3-4) Saída.** Lista ao DP para resíduos de BATIDA. Caso estrutural pela regra vai à V3 e à dona DIA-DA-BATIDA, que absorveu MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:2574`, `app/docs/LEIS.md:124`, `app/docs/CORTES.md:1506-1509`
- **(5) Apetite.** Zero voltas de construção independente. Uma sonda. Eventual nova cura no pareamento pertence à dona, com `!` se alcançar o motor ou o gravado exportado. `CLAUDE.md:193-196`, `:273-281`

## 11. O68 — APOSENTAR O PLANO B NO DINHEIRO

- **(0) Viva como saldo.** O registro permanece aberto e o caminho alternativo continua declarado no código. `app/docs/BACKLOG.md:1566`, `app/docs/RELATO.md:15367`
- **(1) Parcial.** O motor já alimenta o pareamento com papéis vindos das células e da ata. Sem essa resposta, ainda existe recurso ao tipo gravado. `app/ponto/motor_calculo_v2.py:509-564`, `:674-732`, `app/ponto/turnos.py:1387-1389`
- **(2) Medida.** Em 26/09, 758 dias-colab em 199 colabs, 614 órfãos na ata. Em 27/09, classe B de 27 colabs e 733,7 h. Saldo atual e minutos de erro efetivamente exportados [nao medido]. `app/docs/BACKLOG.md:1566`, `:1593`
- **Sonda mínima.** Instrumentar em memória as decisões do pareador e do motor para distinguir ata explicada, órfã e fallback. Medir rubricas por competência, colabs e dias, incluindo o universo que deixaria de ser exportável. `app/ponto/services/fechamento.py:167`, `:2271-2280`, `app/folha/export.py:881`
- **(3-4) Saída.** FATIA DE DIA-DA-BATIDA-JUIZ-UNICO, com censo da PIRAMIDE e casos da V3. Os resíduos de BATIDA encaminham-se à lista única do DP. A parte de aposentadoria de relatórios requer censo próprio de rotas. `app/docs/BACKLOG.md:1566`, `:2574`, `app/docs/CORTES.md:1502-1512`
- **(5) Apetite.** Uma sonda e, se autorizada, uma fatia da dona com teto próprio. Toca `motor_calculo_v2.py`, `turnos.py`, `juiz_batida.py` e leitores de exportação. O aval de critério da parte (a) possui condições expressas. A parte (b) exige parada com a tabela e `!`. `app/docs/BACKLOG.md:1566`, `app/docs/LEIS.md:111`, `CLAUDE.md:193-196`

## 12. INTERVALO-DECLARADO

- **(0) Viva no registro.** A ENTRADA de 11/12 ainda a classificava como obra pelo alcance então conhecido. `app/docs/BACKLOG.md:1716`, `app/docs/RELATO.md:6842`
- **(1) O fluxo principal já existe.** O cartório emite furo parcial a partir das lâmpadas. A emissão complementa os marcos faltantes com dedup, e a validação materializa e recalcula. O vigia antigo de intervalo ausente foi aposentado como emissor. Falta comprovar a cobertura específica de saída ausente com retorno registrado e a redação integral solicitada no corte. `app/ponto/services/cartorio.py:2158-2196`, `:2287-2353`, `app/chamados/services/disputa_emissao.py:921-989`, `:1320-1343`, `app/chamados/services/validacao.py:850-870`, `app/ponto/management/commands/detectar_intervalo_ausente.py:98-164`
- **(2) Medida.** Em 23/10, competência 10, 132 dias, 84 colabs e 7.884 minutos de intra indenizada. Em 18/11, havia 152 dias com intra indenizada entre 636 dias ímpares da comp 11. Quantos tinham a causa específica e quantos minutos foram indevidamente pagos [nao medido]. `app/docs/BACKLOG.md:1716`
- **Sonda mínima.** Consumir `furos_intervalo` e `estado_da_lampada`, selecionando retorno aceso e saída apagada no DNA. Excluir pausa livre, confrontar a identidade do fato com perguntas vivas, validadas e materializadas. Ler a intra devida pela apuração em memória e a gravada via `rubricas_do_dia`. Agrupar por competência, colab, dia e minutos. `app/ponto/management/commands/detectar_intervalo_ausente.py:29-89`, `app/chamados/services/disputa_emissao.py:921-989`, `app/ponto/services/fechamento.py:167`, `app/ponto/servi

[truncado em 20000 de 22808 caracteres]

## 23/12 16:22 · sessao 25d49315edc2 · - · - · origem=Ronald (tmux)

- A prévia da tela de exportação lê **o mensal gravado**, via `dias_que_seguram` e `classificar_export` sem lista injetada. O botão aparece quando há elegíveis. `app/templates/folha/exportar.html:30`, `app/folha/views.py:339-473`, `app/folha/fora_da_folha.py:151`, `app/folha/export.py:903-908`.
- O POST efetivo usa **a apuração atual**, via `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True)`, passando os objetos retornados ao classificador e montador. Quem permanece fora do universo não entra no TXT. `app/folha/urls.py:21`, `app/folha/views.py:203-210,260`, `app/ponto/services/fechamento.py:758-762`.
- As guardas anteriores verificam carimbo verde, integração e existência de algum fechamento aberto/aprovado da empresa. As posteriores verificam linhas e layout. O arquivo é registrado com hash, conteúdo e trilha. `app/folha/views.py:127-319`, `app/folha/models.py:174-187`. A guarda de leitura do gravado contempla somente 09/2026. `app/ponto/services/fechamento.py:39-54,801-818`.
- A pauta pago × devido, para empresas entregues, classifica ausência de cálculo como `sem_devido`, imprime o ID e pula a escrita de pauta. A escrita se restringe a `com_diferenca`, em comando avulso. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:96-142,163-218`, `app/config/crons.py:916-921`.
- Na sonda, `classificar_export(..., fechamentos=lista, abertos_gravados=mapa)` retorna itens com ID, status e motivo. `montar_linhas_export(..., itens=itens, fechamentos=lista)` retorna `(linhas, entra_set)`. Elegibilidade e emissão efetiva podem divergir quando não há eventos emitíveis. Eventos horários vêm de `eventos_do_fechamento_da_competencia`. Faltas no TXT são dias decididos, enquanto o mensal guarda `horas_falta`. `app/folha/export.py:388-475,825-859,956-969,1156-1163,184-185,215-221`, `app/ponto/models.py:432`.

## 23/12 16:22 · sessao 651b3c0951ae · - · - · origem=Ronald (tmux)

**4. Regra:** para desligamento anterior à janela, o corte manda aposentar a linha gravada (`app/docs/CORTES.md:548`). Para outras causas de exclusão, **lei falta** [nao verificado]. Candidatas lidas: L-113 (`app/docs/LEIS.md:160-161`), contrato O121 (`app/docs/CORTES.md:996-1005`), regra de regravação (`app/docs/CORTES.md:1293-1301`), O50 (`app/docs/CORTES.md:939-945`).

**5. Saídas existentes:**

- O comando manual `pauta_pago_x_devido_exportada` examina lista fechada de pessoas em competência entregue. Ausência de apuração resulta em `sem_devido`, com motivo impresso. Somente `com_diferenca` produz pauta (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:67-96,111-141,163-172`). Portanto, não representa guarda anterior à exportação.
- A tela de fechamento e seus lotes filtram gravados pelo universo da competência, omitindo x_1 (`app/ponto/views.py:1104-1110,1140-1165`).
- O vigia de projeções vencidas pode identificar o resíduo quando `derivado_em` é nulo. Lista até 40 IDs (`app/ponto/services/fechamento.py:2188-2241`, `app/ponto/management/commands/projecoes_vencidas.py:39-68`). Presença dos IDs do anexo nessa lista [nao verificado].
- A lista DP de homologação da 11 e a lista da O50 são ações específicas (`app/docs/CORTES.md:1014,1298,1386`). Cobertura de x_1 e execução anterior ao TXT [nao verificado].

## 23/12 16:21 · sessao 3a00afc95293 · - · - · origem=Ronald (tmux)

- Fora do universo global significa `situacao='desligado'` e demissão anterior ao início da janela atual da empresa ou nula. Demissão dentro ou depois da janela continua no universo. A exclusão anterior à janela é explicitamente testada como legítima. A data nula preserva comportamento legado. `app/ponto/services/fechamento.py:530-573`, `app/colaboradores/services/desligamento.py:27-48`, `app/ponto/tests/test_fechamento_tela_escopo.py:135-148`.
- Encerramento isolado de vínculo altera `ativa` e `data_fim`, sem excluir pelo predicado. `app/colaboradores/services/vinculo.py:917-942`.
- Empresa trocada ou mudança do corte pode excluir desligado antes incluído, pela janela atual. Cadastro com mensal existente tem proteção de exclusão. `app/colaboradores/views.py:1481,623-628`, `app/ponto/services/fechamento.py:561-572`, `app/ponto/models.py:410-412`.
- A leitura do devido também passa pelo universo. Para excluído, devolve ausência de resultado. `app/ponto/services/fechamento.py:754-762,2271-2279`.
- `valores_do_gravado != None` comprova existência do mensal. Rubricas não zeradas e causas históricas individuais permanecem [nao verificado]. `app/ponto/portas/regen_exportada.py:77-84`.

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

_6873 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
