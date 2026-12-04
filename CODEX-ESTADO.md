# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 10:07** · publicado em **04/12/2026 10:10** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 10:07 · sessao a2b3b194bec1 · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir a comp 11 com a sonda | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:302

O `--aplicar` da E4b recusa a competência 11/2026 em 04/12, antes do censo e da reversão. O dia 29/10 cai na comp 11 para qualquer corte permitido. Em 04/12, a competência corrente é 12/2026 ou 01/2027, conforme o corte da empresa. `--hoje` só altera LISTA e DRY. (`app/ponto/janelas.py:10–33`, `app/ponto/janelas.py:50–63`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:297–316`)

O BACKLOG registra a fatia e o pouso da F8. O RELATO identifica col407 como `passivo_sem_linha` e registra a #51727 como respondida sem validação ou materialização. A cópia de `PROMPTS.md` termina no aval das 09:55. A linha do aval `F8-PASSIVO-0412-1000`, o laudo de 04/12 com os três bloqueios e o estado atual da #51727 no banco ficam [nao verificado]. (`app/docs/BACKLOG.md:1334`, `app/docs/BACKLOG.md:2385`, `app/docs/RELATO.md:4754`, `app/docs/RELATO.md:6169`, `app/docs/PROMPTS.md:3482`)

### 1. Quem classifica e quem diz se o dia segura a folha

- **Passivo.** `tarefa_do_dia()` publica a razão por instância. `_fatos_das_perguntas()` inclui a pergunta no conjunto `passivo` quando `DecisaoPergunta.linhas_da_projecao_sem_linha()` encontra `respondida_em` ou `validada_em` na projeção sem linha correspondente ao mesmo ato e instante, com `ato_em <= agora`. `_pela_decisao()` retorna `('passivo_sem_linha', None)` para esse conjunto, salvo quando a leitura do fio oferece validação administrativa sem validação vigente. Nessa exceção sai `aguarda_validacao`. A sequência vazia é suficiente para faltar a linha de uma resposta carimbada, mas o juiz também reconhece lacunas em sequências que já têm outros atos. (`app/chamados/services/tarefa_do_dia.py:147–166`, `app/chamados/services/tarefa_do_dia.py:443–486`, `app/chamados/services/tarefa_do_dia.py:934–944`, `app/chamados/models.py:4738–4770`)
- **C6.** A autoridade é `chamados.juizes.pergunta_viva()`. Na tarefa, `expor_admin()` exige `viva_c6` para expor a pergunta. O ramo do marco normal chama `_pela_decisao()` diretamente para a pergunta escolhida. Assim, `C6=True` descreve o caso informado e participa da exposição administrativa, enquanto a razão `passivo_sem_linha` vem da lacuna apontada pela E1. (`app/chamados/juizes.py:919–951`, `app/chamados/services/tarefa_do_dia.py:283–298`, `app/chamados/services/tarefa_do_dia.py:336–368`, `app/chamados/services/tarefa_do_dia.py:668–685`)
- **Folha.** `folha.fora_da_folha.dias_que_seguram()` responde pela retenção diária por `furo_espelho`. Ela usa `classificar_export()` para identificar quem ficou fora do TXT por esse motivo e `motivos_retencao_celula(..., com_dias=True)` para identificar os dias. O vigia da E4b consome esse mesmo mapa; o retrato da folha também chega a ele por `fora_da_folha()`. A chamada usada na auditoria de 04/12 fica [nao verificado]. (`app/folha/fora_da_folha.py:115–174`, `app/folha/fora_da_folha.py:200–206`, `app/folha/retrato_folha.py:1270–1275`, `app/chamados/services/vigia_fio.py:569–583`)

### 2. Porta existente, reversão e alcance

- **Porta e modos.** `backfill_fio_morto_e4b` lê `passivo_sem_linha` nas instâncias da tarefa e planeja `registrar_decisao`. Sob a trava, chama `DecisaoPergunta.registrar(linhas_da_projecao_sem_linha(...))`. Sem `--competencia` roda em LISTA. Com `--competencia` e sem `--aplicar`, roda em DRY e desfaz a transação. A flag de escrita é `--aplicar`. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:85–103`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:270–314`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:434–455`)
- **Reversão e trilha.** Com lote executável, grava e relê a fotografia anterior em `logs/FIO-E0-V4-E4B/reversao_e4b_*.json` por padrão, sob a trava e antes do primeiro ato. A reversão da decisão imutável é por ato compensatório. O stdout traz `DIA` e `DIFF` por colaborador, com ato, resultado, campos alterados e valores da apuração antes/depois. A linha `RESPOSTA` guarda o motivo da cópia e tem `ato_por_id=NULL`. O JSON identifica obra, instante e colaboradores, sem campo de operador. O usuário `sistema` é passado ao ramo de materialização. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:59–68`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:161–169`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:352–375`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:464–492`, `app/chamados/services/foto_e4b.py:187–206`, `app/chamados/models.py:4623–4628`, `app/chamados/models.py:4760–4769`)
- **Alcance da #51727.** O escritor cobre a forma do passivo. A execução em 04/12 é barrada pela competência corrente. Para entrar no plano ordinário, o dia ainda precisa aparecer como `sem_porta` no `censo_alcance`, a tarefa precisa devolver a razão para aquele PK, e a competência do dia precisa estar aberta, com entrega revalidada sob a trava. O estado atual desses filtros para a #51727 fica [nao verificado]. O `backfill_decisoes_pergunta` só mede as linhas de resposta/validação faltantes, e `estoque_ato_x_coluna` é de leitura. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:79–103`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:302–343`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:382–404`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:1–13`, `app/chamados/management/commands/estoque_ato_x_coluna.py:1–19`)

### 3. Sonda para a competência 11/2026

A sonda conta a razão publicada por `tarefa_do_dia`, uma vez por pergunta, e cruza o par colaborador/dia com o mapa de retenção. `timezone.localtime()` fornece o relógio e o dia civil da consulta. O dia impresso é `data_evento`, que já é um `DateField` com a data do turno. Sintaxe conferida em memória. Execução Django e totais reais [nao verificado]. O Python usa uma transação `READ ONLY` e imprime em stdout. O próprio `bin/sonda_leitura.sh` atualiza arquivos em `logs/`, razão pela qual o wrapper ficou sem execução nesta leitura. (`app/chamados/services/tarefa_do_dia.py:259–262`, `app/chamados/services/tarefa_do_dia.py:934–944`, `app/chamados/models.py:2910–2915`, `app/folha/fora_da_folha.py:125–174`, `bin/sonda_leitura.sh:121–135`, `bin/sonda_leitura.sh:235–250`)

```python
from django.db import connection, transaction
from django.utils import timezone

from chamados.models import PerguntaDisputa
from chamados.services.tarefa_do_dia import carga_da_tarefa, tarefa_do_dia
from colaboradores.models import Colaborador, Empresa
from folha.fora_da_folha import dias_que_seguram
from ponto.janelas import janela_fechamento

EMPRESAS = (2, 3, 4)
MES, ANO = 11, 2026


def imprimir_empresa(empresa, agora):
    # Janela por empresa: app/ponto/janelas.py:54.
    ini, fim = janela_fechamento(MES, ANO, empresa)
    perguntas = {
        pk: (cid, dia, motivo, tipo)
        for pk, cid, dia, motivo, tipo in PerguntaDisputa.objects.filter(
            colaborador__empresa_id=empresa.pk,
            data_evento__range=(ini, fim),
        ).values_list('pk', 'colaborador_id', 'data_evento', 'motivo', 'tipo_resposta')
    }
    pares = sorted({(cid, dia) for cid, dia, _, _ in perguntas.values()})
    total = 0
    if pares:
        colabs = Colaborador.objects.select_related('empresa').in_bulk(
            {cid for cid, _ in pares}
        )
        carga = carga_da_tarefa(list(colabs.values()), ini, fim, agora)
        # Retenção diária do TXT: app/folha/fora_da_folha.py:125.
        retencoes = dias_que_seguram(empresa, MES, ANO, hoje=agora.date())['dias']
        dias_retidos = {
            (cid, item['data'])
            for cid, (_, dias) in retencoes.items()
            for item in dias
        }
        for cid, dia in pares:
            # Classificação oficial: app/chamados/services/tarefa_do_dia.py:934.
            tarefa = tarefa_do_dia(colabs[cid], dia, agora, carga=carga)
            pks = {
                linha['pergunta_id']
                for linha in tarefa['instancias']
                if linha['razao'] == 'passivo_sem_linha'
            }
            segura = 'sim' if (cid, dia) in dias_retidos else 'nao'
            for pk in sorted(pks):
                _, _, motivo, tipo = perguntas[pk]
                print(
                    f'empresa={empresa.pk} colab={cid} dia={dia.isoformat()} '
                    f'pergunta={pk} tipo_resposta={tipo} motivo={motivo} segura_folha={segura}'
                )
                total += 1
    print(f'TOTAL empresa={empresa.pk} passivo_sem_linha={total}')


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    agora = timezone.localtime()
    empresas = Empresa.objects.in_bulk(EMPRESAS)
    for empresa_id in EMPRESAS:
        imprimir_empresa(empresas[empresa_id], agora)
```

### 4. Efeito sobre a #51727

- **Em 04/12, zero alterações pelo comando.** A recusa de `--aplicar` acontece antes de montar o lote. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:297–316`)
- **Se o ramo `registrar_decisao` fosse alcançado com o estado informado**, acrescentaria uma `DecisaoPergunta` com `pergunta_id=51727`, `ato=RESPOSTA`, `ato_em=respondida_em` original, `ato_texto=resposta_colab` já existente, `ato_por_id=NULL`, `resposta_mantem_validacao=True` e o motivo `projecao sem linha na sequencia (anterior a E1 ou carimbo sem ato)`. Com `validada_em` vazio, o ramo geraria só essa decisão. Neste chamador a linha usa `entrada_origem='ato'` e `entrada_em` do banco. Se encontrar a célula, o escritor também insere um `EventoCelula` de outbox. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/models.py:4623–4628`, `app/chamados/models.py:4668–4671`, `app/chamados/models.py:4734–4769`, `app/chamados/models.py:5098–5136`, `app/chamados/models.py:3824–3843`, `app/ponto/portas/celula.py:998–1008`)
- **A resposta original fica preservada.** O ramo chama `registrar()` sem gravar a projeção da `PerguntaDisputa`, preservando texto, instante, validação e materialização. Com texto legível, a razão passa a `aguarda_validacao`, com ação do admin se houver porta alcançável. O teste de âncora terminal registra a decisão e ainda retorna `segue_sem_porta`. Para a #51727, liberação efetiva e delta na apuração ficam [nao verificado]. (`app/chamados/management/commands/backfill_fio_morto_e4b.py:161–164`, `app/chamados/models.py:5066–5072`, `app/chamados/models.py:5098–5121`, `app/chamados/services/tarefa_do_dia.py:174–177`, `app/chamados/services/tarefa_do_dia.py:818–823`, `app/chamados/tests/test_e4_passivo.py:57–72`, `app/docs/BACKLOG.md:1334`)

## 04/12 10:00 · sessao d62f0354459e · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a bateria com Django e conferir RED e mutantes antes do Opus final | onde: app/ponto/tests/test_juiz_unico_eventos.py:453

### Casos e cura

- **Exclusão.** Competência vira no dia 21. Escala 08h–17h até 20/11 e 19h–07h com pausa 22h–23h a partir de 21/11. Com E às 22h de 20/11 e S às 21h de 21/11, os dois turnos reivindicam a S. A leitura sob trava usa a mesma união da correção e guarda os dois dias antes do delete. Mesmo com falha injetada apenas no julgamento pós-delete, a exclusão relavra novembro e dezembro. [Caso e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:416) · `app/ponto/turnos.py:3082`, `app/ponto/registro_batida.py:373`.
- **Painel e D4.** Na escala 19h–07h, com E às 05h e S às 12h de 24/10, o painel consultado às 11h59 mostra **23/10, encerrado, sem certidão**. Na escala 08h–17h, com única E às 18h, o D4 às 16h mostra **previsto, sem batida**. O painel passa a fornecer a mesma carga ao mapa, ao encerramento e ao D4, com corte inclusivo em `agora`. [Casos e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:1058) · `app/core/services/painel_op.py:327`, `app/ponto/status_dia.py:273`, `app/ponto/turnos.py:3190`.
- **Retratação.** Na escala 08h–17h, com E às 08h, S às 11h e motivo ativo cadastrado, retratar às 12h tira a S da apuração, desfazer às 13h recompõe o par e retratar às 14h com a cópia antiga tira a S de novo. Repetir às 15h preserva o carimbo das 14h e a trilha. A ação humana e os dois comandos S84 chegam à linha relida sob trava. A resposta humana e o contador do apply leem o resultado da gravação. Se a linha sumiu antes da releitura, a ação humana informa que a marcação não foi encontrada. [Casos e asserções](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/test_juiz_unico_eventos.py:848) · `app/ponto/registro_batida.py:287`, `app/ponto/services/retratar_humano.py:172`, `app/ponto/management/commands/passivo_disputa_retro.py:161`, `app/ponto/management/commands/diff_passivo_s84.py:79`.

### RED e mutantes

Na base `e28a87753`, os cinco testes novos produziram **6 falhas de asserção e 0 erros**. Na ponta, passaram os cinco. Cada um dos sete mutantes abaixo produziu **1 falha de asserção, 0 erros e rc 1**. [Executor e mutantes](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/ponto/tests/juiz_unico_eventos_mutantes.py:166).

| Mutação aplicada em memória | Asserção que falhou | [nao verificado]
|---|---|
| Voltar a devolver só o dia do mapa para a marca viva | Novembro ficou fora da relavra. `app/ponto/tests/test_juiz_unico_eventos.py:436` |
| Tirar `ate=agora` do mapa do painel | A entrada apareceu em 24/10. `app/ponto/tests/test_juiz_unico_eventos.py:1074` |
| Deixar o painel chamar o D4 sem passar a carga | O histórico foi carregado duas vezes. `app/ponto/tests/test_juiz_unico_eventos.py:1076` |
| Tirar `ate=agora` da leitura de turnos do D4 | O dia apareceu como `aberto` antes da primeira marca. `app/ponto/tests/test_juiz_unico_eventos.py:1089` |
| Repor o retorno pela cópia na ação humana | A S continuou viva depois do terceiro ato. `app/ponto/tests/test_juiz_unico_eventos.py:877` |
| Repor a guarda pela cópia no apply S84 | A marca ficou viva no apply. `app/ponto/tests/test_juiz_unico_eventos.py:928` |
| Repor a guarda pela cópia no diff S84 | A marca ficou viva no ensaio. `app/ponto/tests/test_juiz_unico_eventos.py:928` |

### Vereditos da bateria

| Bateria | Resultado |
|---|---|
| `ponto.tests.test_juiz_unico_eventos` | **45 passaram, 1 erro de ambiente** no teste que importa `django.db` real. O recorte em memória passou **45/45**. `app/ponto/tests/test_juiz_unico_eventos.py:453` |
| `core.tests.test_medida_turno_do_par` e `ponto.tests.test_contract_no_batida_date` | **35/35 e 10/10** com `SimpleTestCase` substituído por `unittest.TestCase` em memória. O registro B1 aponta para a mesma expressão, agora na linha 3104. `app/core/tests/test_medida_turno_do_par.py:343`, `app/ponto/turnos.py:3104`, `app/ponto/tests/test_contract_no_batida_date.py:533` |
| `ponto.tests.test_feriado_um_juiz`, `ponto.tests.test_porta_batida`, suítes Django do painel e da retratação | Execuções tentadas e bloqueadas pelos imports do Django. Os casos reais do painel, D4 e retratação com fronteiras em memória passaram acima. `app/requirements.txt:13`, `app/ponto/tests/test_feriado_um_juiz.py:750`, `app/ponto/tests/test_porta_batida.py:14`, `app/core/tests/test_e4_7iii_lote_d4.py:20`, `app/ponto/tests/test_porta_retratar_batida.py:17` |
| Ruff e diff | **Ruff 0.17.4 verde** em `app/` com o `ruff.toml` da raia. `git diff --check` verde. `app/ruff.toml:1` |

### Quem mais lê

| Função | Chamadores e efeito |
|---|---|
| `julgar_evento_da_batida` | `apagar` usa os dias vivos na relavra. Núcleo e cartório leem o antes/depois pelos sinais e pelo save. A revisão C13 lê a união para proteger a faixa. `app/ponto/registro_batida.py:373`, `app/ponto/signals.py:24`, `app/ponto/signals.py:124`, `app/ponto/turnos.py:3119`, `app/ponto/services/par_relampago_na_lista.py:336` |
| `CargaDaJanela.dia_das_batidas` e `_d4_em_lote` | O painel é o leitor do método com corte. `montar_painel_operacional` usa o resultado nas linhas, consumidas pelas duas views do painel. `app/core/services/painel_op.py:330`, `app/core/services/painel_op.py:236`, `app/core/views.py:611`, `app/core/views.py:636` |
| `status_dos_dias_lavrados` | Leem o D4 singular, o painel, os dois pontos do calendário, o espelho, o relatório de furos e a API. `app/ponto/status_dia.py:218`, `app/core/services/painel_op.py:336`, `app/colaboradores/services/calendario.py:151`, `app/colaboradores/services/calendario.py:684`, `app/ponto/services/espelho.py:170`, `app/relatorios/furos.py:129`, `app/api/views.py:1484` |
| `anotar` | Retratação lê o resultado opcional. Restauração, foto, desfazer, flip, aprovação, justificativas, vínculo de pergunta, regularização externa e medição usam a porta com o retorno padrão. `app/ponto/registro_batida.py:331`, `app/ponto/registro_batida.py:350`, `app/ponto/registro_batida.py:395`, `app/ponto/services/retratar_humano.py:204`, `app/ponto/services/flip_batida.py:47`, `app/ponto/views.py:491`, `app/ponto/views.py:1867`, `app/ponto/services/justificativa.py:202`, `app/ponto/services/justificativa.py:497`, `app/chamados/services/acoes_chamado.py:54`, `app/chamados/services/materializacao.py:1663`, `app/chamados/services/regularizacao_ext.py:157`, `app/ponto/management/commands/medir_p95_juiz_unico.py:96` |
| `retratar_batida`, `retratar` e os dois `Command.handle` S84 | A porta atende ação humana, geofence, apply e diff. A view usa a resposta de `retratar`. No apply, o resumo lê o resultado da porta. No diff, `diff_frota.medir` chama a mutação que usa a mesma porta. `app/ponto/services/retratar_humano.py:172`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/views.py:3464`, `app/ponto/management/commands/passivo_disputa_retro.py:161`, `app/ponto/management/commands/passivo_disputa_retro.py:175`, `app/ponto/management/commands/diff_passivo_s84.py:82`, `app/ponto/management/commands/diff_passivo_s84.py:87` |

Concorrência com banco real, custo em produção e impacto financeiro efetivo [nao verificado]. A certificação fica com Code e Opus. `../.claude/skills/cura-e-selos/SKILL.md:35`.

LEI-AKITA: origem=`app/ponto/turnos.py:3082`, `app/ponto/status_dia.py:273`, `app/ponto/registro_batida.py:287`, testemunha=`app/ponto/registro_batida.py:373`, `app/core/services/painel_op.py:330`, `app/ponto/services/retratar_humano.py:172`, RED=`app/ponto/tests/juiz_unico_eventos_mutantes.py:166`, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico / escritor unico (`app/docs/GLOSSARIO.md:12`).

## 04/12 09:55 · sessao f836c2fae861 · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: alinhar o aberto diário da API e o recorte do cabeçalho do PDF com a publicação do espelho | onde: app/api/views.py:1512, app/relatorios/pdf_espelho.py:502

**1. Quem deriva o aberto diário?** O espelho julga os períodos normais e de FT juntos e publica as entradas abertas por dia. O calendário lê `datas_em_aberto` para a palavra do dia. O rodapé **Abertos** conta dias com `status='aberto'` do D4, inclusive dias em andamento com todas as saídas registradas. É outra pergunta. `app/ponto/services/espelho.py:426,573,654,808` · `app/colaboradores/services/calendario.py:583,714,796` · `app/ponto/status_dia.py:280` · `app/templates/colaboradores/partials/_calendario_grade.html:191`

**2. Os quatro RED mordem?** Os quatro passaram na cópia atual e falharam por asserção ao executar, em memória, as funções originais do pai com os testes atuais. Os dez mutantes ensaiados para essas regras também falharam por asserção. `app/chamados/tests/e4_catracas.py:4` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:202,227,249` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:14`

| RED | Falha observada no pai |
|---|---|
| FT no espelho e no PDF | A FT já aparecia. O teste acusou duas chamadas ao juiz, com uma esperada. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:219,225` |
| Zero gravado, online indisponível | Com gravado `0`, a linha do espelho, a observação do PDF e o contador de dias ainda acusavam aberto. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:233,246` |
| Calendário lê a FT publicada | O dia já saía aberto pelo caminho antigo. A chamada ao espelho ficou em zero. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:259,270,271` |
| Trava do TXT | A trava seguiu o online nos dois sentidos e também foi atribuída ao colaborador sem registro. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:17,21,59` |

**3. TXT e zero gravado.** Com gravado `0` × online `1`, a trava de turno aberto sai e o registro pode receber o carimbo. Com gravado `3` × online `0`, a trava barra o carimbo. Sem registro, o online fica fora dessa trava e o ID fica fora da seleção do carimbo. A inclusão no TXT segue o `status` do item. O teste confirma os três vereditos e a seleção do primeiro ID. `app/folha/export.py:934,939,947` · `app/folha/views.py:220,225,250,271` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:59`

**4. Quem mais lê?** Na mesma competência, tela, ficha e resumo mensal da API leem `turnos_abertos` do espelho. O zero gravado limpa a lista e os avisos por turno na competência. Furos e saídas órfãs ainda podem compor `datas_em_aberto`. `app/ponto/views.py:162` · `app/templates/ponto/espelho.html:90,199` · `app/colaboradores/services/ficha.py:200,206` · `app/api/views.py:1433,1665` · `app/relatorios/cartao_pela_celula.py:345` · `app/ponto/services/espelho.py:1323` · `app/ponto/services/dia_decidido.py:351`

- **Bloqueio 1 — API diária.** A API calcula `dias[].turno_aberto` pela geometria. A execução isolada das expressões devolveu total mensal `0` e `turno_aberto=True` no dia, enquanto o espelho publica `realizado_aberto=False` para a competência. `app/api/views.py:1443,1512,1561` · `app/ponto/services/espelho.py:1323`
- **Bloqueio 2 — PDF.** A observação lê as entradas publicadas, mas as linhas terminam ontem e o cabeçalho copia a lista da janela pedida. Reproduzi em memória um turno de hoje já fora de curso. A c6 contou **1 dia em aberto** no cabeçalho com a linha de hoje ausente. O pai contou **0** nesse caso. A pauta do DP também lê essa lista do PDF. `app/relatorios/pdf_espelho.py:255,502,522,697,869` · `app/ponto/services/dias_em_aberto.py:112`

**5. Diff c6.** **0** `try` novos, **0** `except` novos e **0** ocorrências adicionadas de termos de remendo como `remendo`, `gambiarra`, `fallback`, `workaround` ou `por enquanto`. Saiu **1** ocorrência de `por enquanto`. O `try/except` do calendário já estava no pai. `app/colaboradores/services/calendario.py:579,584` · `app/folha/export.py:935` no pai.

Incidência em produção, gravação real do carimbo e renderização no app **[nao verificado]**.

## 04/12 09:51 · sessao b7660d68e021 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar o RED-CERTO e opus verificar a volta | onde: bin/tests/test_suite_impacto.py:237, bin/tests/test_suite_impacto.py:467

LEI-AKITA: origem=bin/suite_impacto_mapa.py:79, bin/suite_impacto.py:122, bin/suite.sh:284 | testemunha=app/chamados/tests/test_contract_texto_com_carimbo.py:35, bin/tests/test_suite_impacto.py:467 | RED=bin/tests/test_suite_impacto.py:237, :242, :274, :287, :363, :467 | quem-mais-le=bin/vizinhos_da_volta.py:27, bin/volta_intermediaria.sh:41 | juizes novos=0, regras nos instrumentos existentes | padrao=n/a (instrumento)

- O mapa `impacto-v3` propaga `F` pelo fecho estático de imports locais, incluindo `__init__.py`, imports relativos, imports dentro de funções e ciclos. Os 13 leitores apontados no anexo receberam `F *` na varredura estática da cópia. Mapas v2 devolvem `INTEIRA`. `bin/suite_impacto_mapa.py:58`, `bin/suite_impacto_mapa.py:79`, `bin/suite_impacto.py:18`, `bin/suite_impacto.py:34`
- O seletor devolve `INTEIRA` para memoização por atribuição e consulta `F` exato e `F *` para Python em `app/docs/` antes da dispensa. `bin/suite_impacto.py:122`, `bin/suite_impacto.py:215`
- Escolhi derivar `volta-inteira <base>` no próprio `suite.sh`. Com `--dir`, `--volta` e motivo vazio, o script declara o motivo após o seletor devolver `INTEIRA` e os selos passarem. Assim, a mesma chamada entrega todas as labels ao executor e a guarda segue recusando uma inteira avulsa sem motivo ou com motivo `volta-inteira` fornecido pelo chamador. `bin/suite.sh:256`, `bin/suite.sh:284`, `bin/suite.sh:336`, `bin/tests/test_suite_impacto.py:467`

**RED local.** Na base `6639b41b1`, os seis métodos novos produziram 13 falhas de asserção e zero erros. Na cura, os 33 casos de host executados passaram. Cada mutante abaixo produziu a falha esperada. `bin/tests/test_suite_impacto.py:237`, `bin/tests/test_suite_impacto.py:274`, `bin/tests/test_suite_impacto.py:363`, `bin/tests/test_suite_impacto.py:467`

- **Mapa.** Cortar a propagação perde o `F` do contrato de carimbo e dos helpers. Excluir `__init__.py`, ignorar imports relativos ou olhar só o topo da AST derruba o subcaso correspondente. `bin/tests/test_suite_impacto.py:237`, `bin/tests/test_suite_impacto.py:242`
- **Seletor.** Voltar a reconhecer cache só em decoradores devolve recorte nos três casos de atribuição. Dispensar `docs/` antes de consultar `F` omite o leitor. Apagar só a consulta pelo caminho derruba o caso sem `F *`. Aceitar o mapa v2 devolve recorte. `bin/tests/test_suite_impacto.py:274`, `bin/tests/test_suite_impacto.py:287`, `bin/tests/test_suite_impacto.py:363`
- **Volta.** Apagar o motivo interno restaura o rc 2. Apagar a entrada da inteira da volta na rota derruba a asserção de passagem pela rota simulada. `bin/tests/test_suite_impacto.py:467`

Bateria de host completa, execução real da inteira e certificação por Code e opus **[nao verificado]**.

## 04/12 09:50 · sessao 0bfc4248621b · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho bloqueia 3 | proximo: curar os três caminhos e repetir RED e mutantes antes do Opus final | onde: app/ponto/turnos.py:3090, app/ponto/status_dia.py:273, app/ponto/services/retratar_humano.py:169

### Bloqueios de comportamento

1. **PK múltipla — cura a classe no julgamento antes/depois, mas a exclusão ainda pode perder uma competência.** A união percorre todos os turnos das duas versões e reúne seus dias, inclusive quando a correção muda só a hora e preserva a assinatura dos turnos. Já a leitura da marca viva feita por `apagar` ainda retorna um único dia. Reproduzi com a fixture de dupla reivindicação de 20–21/11 e uma falha injetada só no julgamento pós-exclusão. A marca foi excluída e o callback chamou a lavra de dezembro, omitindo novembro. O caminho normal dessa fixture lava os dois. A leitura viva precisa guardar todos os dias reivindicantes antes do delete. `app/ponto/turnos.py:3088–3112`, `app/ponto/registro_batida.py:367–374`, `app/ponto/signals.py:19–33`, `app/ponto/tests/test_juiz_unico_eventos.py:379–400`

2. **Corte inclusivo — cura a carga das três portas de encerramento, mas o D4 mistura dois históricos.** O filtro `timestamp__lte=ate` roda antes do pareamento. No painel, o mapa por PK vem da carga inteira e o encerramento vem da carga cortada. Reproduzi com escala 19h–07h, E em 24/10 às 05h e S às 12h. Às 11h59, o juiz com corte atribui a E a 23/10, já encerrado naquele instante, mas o painel grava 24/10 e deixa `dia=None`. No D4 direto, com escala 08h–17h e apenas uma E às 18h, a consulta às 16h devolveu `aberto` com rótulo de batidas com saída, embora a carga cortada estivesse vazia. O golden substitui o leitor D4 real por um dublê. As duas decisões precisam consumir o mesmo histórico cortado. `app/ponto/turnos.py:3002–3004`, `app/ponto/turnos.py:3166–3191`, `app/core/services/painel_op.py:327–338`, `app/ponto/status_dia.py:270–284`, `app/ponto/tests/test_juiz_unico_eventos.py:919–924`

3. **Retratação — cura a classe dentro da porta de escrita, mas a ação humana pode sair antes da trava.** `anotar` decide pela linha relida sob trava, preserva o primeiro carimbo e só agenda a relavra quando grava. Pela ação humana, reproduzi a sequência retratar → desfazer → retratar com a cópia obtida antes de desfazer. O terceiro ato respondeu “já estava retratada”, com a linha viva, zero chamadas à trava e zero trilhas. O retorno antecipado também existe nos dois comandos S84. A decisão de idempotência precisa chegar à porta sob trava. `app/ponto/registro_batida.py:285–319`, `app/ponto/registro_batida.py:323–330`, `app/ponto/services/retratar_humano.py:169–182`, `app/ponto/services/retratar_humano.py:193–206`, `app/ponto/management/commands/passivo_disputa_retro.py:158–173`, `app/ponto/management/commands/diff_passivo_s84.py:78–85`

### Quem mais lê

| Ponto tocado | Leitores e efeito |
|---|---|
| `turnos.py:2058` | O reconciliador usa o motivo para encerrar ou adiar órfãs. Pelo booleano, o corte afeta a cobrança de entrada, a ponta pequena, o flip automático, as faltas afirmáveis e os dois usos históricos do vigia. O vigia consulta explicitamente o instante deslocado pelo teto e o instante do último evento. `app/chamados/reconciliador.py:1235–1249`, `app/ponto/management/commands/detectar_ausencias.py:461–474`, `app/ponto/services/ponta_pequena.py:58–62`, `app/ponto/services/flip_auto.py:282–283`, `app/ponto/services/fechamento.py:427–441`, `app/ponto/services/vigia_de_hora.py:60–67`, `app/ponto/services/vigia_de_hora.py:119–125` |
| `turnos.py:2116` | Cartório, emissor retroativo e supra-juiz passam a julgar os turnos até o instante da consulta. Os chamadores que fornecem turnos, feriado do posto e par completo, já os carregam com o corte. `app/ponto/services/cartorio.py:1183–1187`, `app/ponto/management/commands/emitir_furo_retroativo.py:62–63`, `app/ponto/management/commands/supra_juiz.py:120–121`, `app/colaboradores/services/feriado_do_posto.py:473–480`, `app/ponto/turnos.py:2147–2150`, `app/ponto/turnos.py:2186–2193` |
| `turnos.py:3097` | Núcleo e cartório recebem os dias ampliados pelos sinais. Fechamento por evento e restauração usam esses dias na lavra. A revisão C13 pode ampliar a faixa protegida e oferecer só ratificação. A leitura viva de `apagar` continua no ramo de um dia do bloqueio 1. `app/ponto/signals.py:19–30`, `app/ponto/signals.py:120–129`, `app/ponto/registro_batida.py:211–218`, `app/ponto/registro_batida.py:341–374`, `app/ponto/services/par_relampago_na_lista.py:335–340` |
| `turnos.py:3186` | Painel e leitor D4 passam a julgar o encerramento com corte. O D4 também alimenta calendário, espelho, relatório de furos e API. Painel e D4 passaram a pedir duas cargas históricas quando consultam a mesma janela com e sem corte. Confirmei as duas cargas no painel em memória. `app/core/services/painel_op.py:327–336`, `app/ponto/status_dia.py:270–274`, `app/ponto/turnos.py:3166–3175`, `app/colaboradores/services/calendario.py:684`, `app/ponto/services/espelho.py:170`, `app/relatorios/furos.py:129`, `app/api/views.py:1484` |
| `registro_batida.py:290` | A sentinela é exclusiva de `retratar_batida`. Recusa de geofence, ação humana e os dois comandos S84 recebem a guarda quando chegam à porta. Aprovação, foto, justificativa, vínculo de pergunta, flip, correção e restauração seguem a comparação normal de campos. A correção externa também recebe a união ampliada na lavra. `app/ponto/registro_batida.py:290–319`, `app/ponto/registro_batida.py:328–347`, `app/ponto/registro_batida.py:391`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/views.py:491`, `app/ponto/services/justificativa.py:202`, `app/chamados/services/materializacao.py:1663`, `app/ponto/services/flip_batida.py:47`, `app/chamados/services/regularizacao_ext.py:157–160` |

### RED, catracas e texto

- **RED e mutantes mordem.** Rodei os testes em memória, lendo a fonte da base pela cópia `a7c1b5b46` no lugar de `git show`. A base deu **6 falhas de asserção e 0 erros**. Perde outubro na correção, encerra cedo nas três portas e no painel, e troca o carimbo de 12h por 13h. Os cinco mutantes morreram pelos respectivos motivos, com **1, 1, 1, 2 e 1** falhas e zero erros. Na ponta, passaram **40 testes** desse módulo. O 41º requer `django.db` real, indisponível na cópia. `app/ponto/tests/juiz_unico_eventos_mutantes.py:91–98`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:151–169`, `app/ponto/tests/test_juiz_unico_eventos.py:328`, `app/ponto/tests/test_juiz_unico_eventos.py:424`, `app/ponto/tests/test_juiz_unico_eventos.py:812`, `app/ponto/tests/test_juiz_unico_eventos.py:906–924`
- **Explicador e catraca corretos.** O explicador é idêntico à base. Repor a entrada E fez o selo acusar exatamente `_tz.localtime(ts).date()` como registro obsoleto. Na catraca, B1 continua no mesmo `data_local(anterior.timestamp)`, agora na linha 3102. Repor 3099 fez falhar o selo de linhas. Passaram **45 testes** das duas catracas em memória, com `SimpleTestCase` substituído por `unittest.TestCase`. Os valores vigentes são **9 pareadores, 77 derivações e 74 B1**. **ERRO-BOBO textual preexistente:** a docstring ainda diz 78 derivações e 75 B1. `app/chamados/services/explicador.py:71–88`, `app/ponto/tests/test_contract_no_batida_date.py:534–540`, `app/ponto/turnos.py:3102`, `app/core/tests/test_medida_turno_do_par.py:18`, `app/core/tests/test_medida_turno_do_par.py:114–115`, `app/core/tests/test_medida_turno_do_par.py:343`, `app/core/tests/test_medida_turno_do_par.py:569–573`
- **Delta de seis arquivos:** `try` novos **0**, `except` novos **0**, palavras de remendo da LEI-AKITA **0**. A entrega foi só leitura. Os dois `r.md` solicitados estavam ausentes na cópia. Concorrência com banco real, custo em produção e impacto financeiro efetivo ficam [nao verificado]. `CLAUDE.md:11–13`, `app/ponto/turnos.py:2058`, `app/ponto/turnos.py:2116`, `app/ponto/turnos.py:3097`, `app/ponto/turnos.py:3186`, `app/ponto/registro_batida.py:290`

## 04/12 09:42 · sessao b671f69cb0d2 · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code reproduzir o selo e os mutantes e encaminhar ao opus verificador | onde: bin/placar_grade.py:94

O parser compartilhado reconhece o cabeçalho de obra pelas colunas da grade e acompanha o corpo da tabela auxiliar. Um separador inválido após um cabeçalho de obra fora desse corpo encerra a leitura com rc 75. [bin/placar_grade.py:83] [bin/placar_grade.py:94] [bin/gerar_inventario.py:337]

- **RED-CERTO.** Na c6d, `| id | balde | dado |` fez grade, foto e PLACAR saírem 75, apontando a linha seguinte da auxiliar. Na c6c e na c7, os três saíram 0. O teste compara bytes e mtimes da rodada e o conteúdo do PLACAR, exceto o carimbo de medição. Também cobre uma linha auxiliar que repete as dez colunas do cabeçalho de obra. [bin/tests/test_inventario_gerador.sh:494] [nao verificado]
- **Recusa preservada.** Com delimitador inválido no cabeçalho de obra, grade, foto e PLACAR saíram 75, com stdout vazio e `sem fonte: <fonte>:6` no stderr. A rodada ficou intacta mesmo com uma segunda tabela válida. [bin/tests/test_inventario_gerador.sh:530]
- **Mutantes mortos.** Restaurar a decisão pelo prefixo `id | balde` fez o caso de três colunas voltar a 75. Remover apenas a guarda do corpo auxiliar fez o caso de dez colunas voltar a 75. Remover o bloco de recusa fez o caso do delimitador inválido sair 0 e falhar no selo. [bin/placar_grade.py:94] [bin/tests/test_inventario_gerador.sh:527] [bin/tests/test_inventario_gerador.sh:560]
- **Selo inteiro na cópia.** `bash bin/tests/test_inventario_gerador.sh` saiu 0 com **37 casos verdes**. O `--conferir` da GRADE-MESTRA contou 469 obras e zero linhas não lidas. O delta final contém o parser e o selo, com zero `try` ou `except` novos. [bin/tests/test_inventario_gerador.sh:944] [bin/placar_grade.py:239] [bin/placar_grade.py:75]

O RELATO chama o PLACAR e registra a retenção quando o gerador falha. O BACKLOG-TOPO tem leitor próprio. Produção, foto oficial de 17/11 e certificação pelo Code e pelo opus ficam [nao verificado]. [bin/relato.sh:112] [bin/relato.sh:161] [bin/gerar_backlog_topo.py:11]

LEI-AKITA: origem=bin/placar_grade.py:94, testemunha=bin/tests/test_inventario_gerador.sh:494 e bin/tests/test_inventario_gerador.sh:530, RED=linha de dados de tabela auxiliar provoca rc 75 na c6d, quem-mais-le=bin/relato.sh:112 e bin/relato.sh:161, bin/gerar_backlog_topo.py:11 (leitor próprio), juizes novos=0, padrao=Architectural Invariants + Fitness Functions [app/docs/GLOSSARIO.md:14]

## 04/12 09:42 · sessao fbf1fd9724fd · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suite com Django e certificar os REDs | onde: app/ponto/tests/test_juiz_unico_eventos.py:424

### Curas e REDs

Os três testes novos passaram na cópia. Na base, produziram seis falhas de asserção e zero erros. Os cinco mutantes F4p também caíram por asserção. A certificação fica com o Code e o opus verificador. `app/ponto/tests/juiz_unico_eventos_mutantes.py:73`, `:151`, `:321`.

| Caso | Cura e mutante |
|---|---|
| A saída de 24/10 passa de 21h para 21h01. A PK continua nos turnos de 23 e 24/10. | O evento reúne os dias de todos os turnos que reivindicam a PK, antes e depois. O teste exige a lavra de outubro e novembro. O mutante remove essa união e sobra apenas novembro. `app/ponto/turnos.py:3095`, `app/ponto/tests/test_juiz_unico_eventos.py:305`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:154`. |
| Previsto 08h–17h, entrada 08h, saída 18h. O dia está aberto às 17h59 e encerra às 18h. | Singular, janela e `CargaDaJanela` passam `ate=agora` à carga histórica, que inclui a marca no instante exato. Três mutantes retiram o corte, um por caminho. O da carga também antecipa a publicação do D4 no painel. `app/ponto/turnos.py:2058`, `:2116`, `:3002`, `:3186`, `app/ponto/tests/test_juiz_unico_eventos.py:901`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:158`. |
| Duas cópias vivas da saída são usadas às 12h e às 13h. | A guarda usa a linha relida sob a trava de `anotar`. A segunda chamada preserva o carimbo das 12h, a trilha única e um único agendamento de lavra. O mutante volta a consultar a cópia do chamador e grava 13h. `app/ponto/registro_batida.py:285`, `:328`, `app/ponto/tests/test_juiz_unico_eventos.py:796`, `app/ponto/tests/juiz_unico_eventos_mutantes.py:167`. |

A entrada `E` obsoleta do explicador saiu do registro. Restaurá-la em memória faz `test_registro_por_sitio` falhar com zero sítios novos e uma entrada obsoleta. A catraca de medidas atualizou apenas a linha congelada de `julgar_evento_da_batida`. `app/chamados/services/explicador.py:76`, `app/ponto/tests/test_contract_no_batida_date.py:534`, `app/core/tests/test_medida_turno_do_par.py:343`.

### Vereditos locais

- **Ruff** passou na árvore `app/` com o `ruff.toml` da raia. `app/ruff.toml:3`.
- **`test_juiz_unico_eventos`** teve 40 de 41 casos aprovados. O caso restante parou ao importar `django.db`. `app/ponto/tests/test_juiz_unico_eventos.py:424`.
- **`test_medida_turno_do_par` e `test_contract_no_batida_date`** passaram, 35 e 10 testes respectivamente, com `SimpleTestCase` substituído por `unittest.TestCase` apenas em memória. A execução com Django fica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:109`, `app/ponto/tests/test_contract_no_batida_date.py:6`.
- **`test_feriado_um_juiz`, `test_porta_batida` e os testes Django do painel** foram invocados e ficaram bloqueados por dependências Django ausentes. O D4 real foi exercitado em memória no RED de encerramento. `app/ponto/tests/test_feriado_um_juiz.py:15`, `app/ponto/tests/test_porta_batida.py:14`, `app/core/tests/test_painel_op_turno_aberto_ancora.py:11`, `app/core/tests/test_painel_op_turno_pelo_juiz.py:17`, `app/core/tests/test_e4_7iii_lote_d4.py:20`, `app/core/tests/test_e4_7iii_painel_e_presenca.py:27`, `app/ponto/tests/test_juiz_unico_eventos.py:920`.

### Quem mais lê

| Função tocada | Chamadores diretos de produção |
|---|---|
| `julgar_evento_da_batida` | Julgamento do save, signals de exclusão, porta `apagar` e guarda de reapresentação. `app/ponto/turnos.py:3117`, `app/ponto/signals.py:24`, `:124`, `app/ponto/registro_batida.py:369`, `app/ponto/services/par_relampago_na_lista.py:336`. |
| `dia_encerrado_motivo` | `dia_encerrado` e reconciliador de chamados. `app/ponto/turnos.py:2037`, `app/chamados/reconciliador.py:1235`. |
| `dias_encerrados` | Par completo, prévia de feriado, cartório, emissão retroativa e supra-juiz. Os dois chamadores que fornecem turnos já os carregam com `ate=agora`. `app/ponto/turnos.py:2148`, `app/colaboradores/services/feriado_do_posto.py:473`, `:479`, `app/ponto/services/cartorio.py:1186`, `app/ponto/management/commands/emitir_furo_retroativo.py:63`, `app/ponto/management/commands/supra_juiz.py:121`. |
| `CargaDaJanela.dias_encerrados` | D4 do painel e leitor do status lavrado. `app/core/services/painel_op.py:334`, `app/ponto/status_dia.py:274`. |
| `retratar_batida` | Retratação humana, recusa fora do posto e comandos de passivo. `app/ponto/services/retratar_humano.py:175`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/management/commands/passivo_disputa_retro.py:164`, `app/ponto/management/commands/diff_passivo_s84.py:82`. |
| `anotar` | Retratação, restauração, foto, aprovação, justificativas, flip, ações de chamado, vínculo de pergunta, regularização externa e comando de medição. `app/ponto/registro_batida.py:328`, `:346`, `:391`, `app/ponto/views.py:491`, `:1867`, `app/ponto/services/justificativa.py:202`, `:497`, `app/ponto/services/retratar_humano.py:203`, `app/ponto/services/flip_batida.py:47`, `app/chamados/services/acoes_chamado.py:54`, `app/chamados/services/materializacao.py:1663`, `app/chamados/services/regularizacao_ext.py:157`, `app/ponto/management/commands/medir_p95_juiz_unico.py:96`. |

Impacto e p95 ficam para a sessão [nao verificado].

LEI-AKITA origem=app/ponto/turnos.py:2058,:2116,:3097,:3186 e app/ponto/registro_batida.py:290 | testemunha=app/ponto/tests/test_juiz_unico_eventos.py:305,:796,:901 | RED=app/ponto/tests/juiz_unico_eventos_mutantes.py:151 | quem-mais-le=censo acima | juizes novos=0 | padrao=juiz único

## 04/12 09:40 · sessao aa0ee3232147 · RAMO2-HERANCA-VAO · sonda · origem=Code

RESUMO: achado 1 | proximo: sem vez | onde: app/ponto/motor_calculo_v2.py:2607

### Contagem da sonda

As referências a `q.md` contam as linhas do texto enviado a partir do primeiro `OBRA:`.

| Métrica | Resultado | Fonte |
|---|---:|---|
| Colaboradores | 640 | `q.md:70` |
| Pares | 44.935 | `q.md:71` |
| Vãos não negativos | 44.297 | `q.md:74`, `q.md:50–54` |
| Vãos de 0 a 6 h, inclusive | 18.081 | `q.md:72` |
| Vãos em `[21.540, 21.600)` s | 1 | `q.md:73` |
| Vãos de exatamente 21.600 s | 0, inferido pela ausência da chave | `q.md:55–56`, `q.md:64–75` |
| Vãos em `[21.600, 21.660)` s | 0, inferido pela ausência da chave | `q.md:58–59`, `q.md:64–75` |
| `colab_21600s:<pk>` | Nenhuma linha | `q.md:55–57`, `q.md:64–75` |

Os zeros pressupõem que o bloco raspado preserva todas as linhas de contagem. O script só cria essas chaves quando incrementa o contador e imprime todas as chaves criadas. A integralidade da saída original e o hash Git da cópia ficam [nao verificado]. `q.md:55–65`

### Comparação com o MotorBase

**A subtração coincide quando usa os mesmos dois instantes. A sequência de pares pode divergir.** A sonda subtrai a saída do par anterior da entrada do seguinte em segundos. O motor faz a mesma subtração entre seus períodos, divide por 3.600 e inclui 6 h exatas na herança de `data_jornada`. A RAMO2-LEI-A registra o limite estrito de menos de 6 h. `q.md:50–63`, `app/ponto/motor_calculo_v2.py:2600–2623`, `app/docs/CORTES.md:657`

- **Bordas dos períodos.** A sonda ordena as batidas de cada turno fechado e as toma duas a duas, inclusive dentro do turno. O adaptador gera um período pelas bordas `t.entrada` e `t.saida` e entrega as pausas em separado. O motor também filtra tipos e duplicatas, usa parâmetros próprios no pareamento e pode substituir períodos da geometria por um período definido pela ata. Se a entrada desse período estiver ausente do mapa do juiz de turno, o laço ainda a processa e usa a data civil como ponto de partida. `q.md:42–50`, `app/ponto/adaptador_motor.py:29–45`, `app/ponto/motor_calculo_v2.py:494–533`, `app/ponto/motor_calculo_v2.py:712–718`, `app/ponto/motor_calculo_v2.py:974–989`, `app/ponto/motor_calculo_v2.py:2546–2554`, `app/ponto/motor_calculo_v2.py:2600–2608`
- **Abertos e janela.** A sonda descarta turnos abertos e compara os pares restantes na sequência do colaborador, na janela de 21/08 a 03/12/2026 por `data_turno`. Um período aberto pode receber a herança no motor, mas deixa `_prev_fim = None` para o seguinte. O estado reinicia a cada `calcular_mes`, e a checagem do vão ocorre antes do filtro por competência. `q.md:36–50`, `app/ponto/turnos.py:2005–2009`, `app/ponto/adaptador_motor.py:37–43`, `app/ponto/motor_calculo_v2.py:2581–2582`, `app/ponto/motor_calculo_v2.py:2600–2632`
- **Segundos e fuso.** A sonda subtrai os `timestamp` diretamente. O motor chama `localizar` nas duas pontas, convertendo valores com fuso e interpretando valores sem fuso como hora local. A configuração da cópia usa `America/Sao_Paulo` com `USE_TZ=True`. A busca da batida correspondente à ata usa uma chave por minuto, mas as bordas aceitas recuperam o timestamp da batida com os segundos e microssegundos. `q.md:45–51`, `app/config/settings/base.py:94–96`, `app/ponto/motor_calculo_v2.py:28`, `app/ponto/motor_calculo_v2.py:73–79`, `app/ponto/motor_calculo_v2.py:620–636`, `app/ponto/motor_calculo_v2.py:663–672`, `app/ponto/motor_calculo_v2.py:2606`, `app/ponto/motor_calculo_v2.py:2623`

Quantidade de vãos de 6 h exatas efetivamente avaliados pelo MotorBase em produção, colaboradores envolvidos e efeito na apuração: [nao verificado].

## 04/12 09:39 · sessao db106e200a31 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code roda RED-CERTO e GREEN dos tres modulos | onde: app/core/tests/smoke_processo.py:10

Os quatro pontos de lançamento usam um helper que abre sessão própria, envia `SIGKILL` ao grupo no prazo e falha com o nome do cenário e o limite. O teste novo usa prazo de 2 s e um alarme independente de 6 s no neto para que o RED também termine. [Helper](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_processo.py:10) · [Teste do neto](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_feriado_chromium_encerramento.py:19) [nao verificado]

- `MUT_SEM_KILL` troca o callback de `fim` por um callback vazio. O RED exige falha do módulo de encerramento em menos de 900 s. [Caso A](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:16)
- `MUT_KILL_SO_FILHO` troca `os.killpg(...)` por `processo.kill()`. O RED exige que o teste falhe na asserção de duração, pois o neto mantém o pipe aberto até seu próprio alarme. [Caso B](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:17) [nao verificado]

A sintaxe dos cinco arquivos Python passou na checagem estática. A causa exata da trava do c8, os dois REDs e o GREEN dos três módulos seguem [nao verificado]. O censo e a LEI-AKITA estão no [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/r.md:5). [nao verificado]

## 04/12 09:28 · sessao 77b0006eb0c9 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir leitores indiretos e provar a execução da INTEIRA pela volta | onde: bin/suite_impacto_mapa.py:73, bin/suite.sh:330

**1. A c6 inclui os três exemplos, mas ainda pode omitir contratos.** Rodei o gerador v2 sobre a cópia e confirmei `F *` para `test_pdf_nao_calcula`, B5-j e `test_s5b_porta_unica`. Cada um passa a entrar no recorte quando seu módulo consta no inventário e o Python tocado chega à consulta de fontes. A cura de todos os itens do parecer final c5 fica **[nao verificado]**, pois o parecer integral não veio no dado fornecido. `app/relatorios/tests/test_pdf_nao_calcula.py:82`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:167`, `app/ponto/tests/test_s5b_porta_unica.py:33`, `bin/suite_impacto.py:219`

Reproduzi uma omissão com código da cópia. `test_contract_texto_com_carimbo` varre `.py` por `core.censo_fonte.codigo_de`, que abre o arquivo em outro módulo. O gerador emite **zero `F`** para o contrato. Em memória, uma escrita sem carimbo inserida num ramo inalcançável de `furo_sem_canal.medir` fez o verificador do contrato acusar a linha 106. Com um registro `L` simulado para o teste que chama `medir`, o seletor devolveu o recorte com esse teste e omitiu o contrato. `app/chamados/tests/test_contract_texto_com_carimbo.py:148`, `app/core/censo_fonte.py:110`, `app/chamados/services/furo_sem_canal.py:105`, `app/chamados/tests/test_o66_furo_sem_canal.py:109`, `bin/suite_impacto_mapa.py:66`, `bin/suite_impacto.py:230`

A guarda de memoização reconhece os decoradores importados diretamente e os qualificados por `functools`, inclusive aliases de importação. Em memória, `memo = lru_cache(maxsize=64)` seguido de `@memo` escapou, assim como `f = cache(f)`. A consulta de `F` também vem depois do descarte de `app/docs/`, portanto um `.py` modificado ali passa sem consultar os leitores. `bin/suite_impacto.py:124`, `bin/suite_impacto.py:219`

**2. Censo estático por módulo.** Inventariei **2.583 módulos Python com definições `test*`**, dos quais **2.513** estão sob as `LABELS` da régua. A triagem encontrou **614 módulos com sinais de leitura de fonte**. Ao rodar o gerador v2 sobre esses módulos elegíveis, **585** receberam algum `F`, sendo **544** com `F *` e **41** só com vínculo por caminho. Os outros **29** se dividem em **7 dentro da régua sem `F`** e **22 fora das `LABELS`**. Um vínculo por caminho pode cobrir só parte do que o módulo lê. O total semântico de testes individuais que leem fonte e o total de vínculos do mapa noturno efetivo ficam **[nao verificado]**. O mapa real depende da descoberta do runner após a quarentena. `bin/regua.sh:23`, `bin/suite_impacto_mapa.py:56`, `bin/suite_impacto_mapa.py:145`, `bin/suite_impacto_runner.py:8`, `app/core/runner_quarentena.py:75`

| Sinal estático, com sobreposição | Módulos | Com algum `F` |
|---|---:|---:|
| `ast.parse`, descontados os casos identificados de fonte sintética entre os candidatos sem vínculo | 374 | 370 |
| `getsource`, `getsourcelines` ou `get_source` | 214 | 194 |
| `glob` ou `rglob` de `.py` | 33 | 33 |
| `open`, `read_text` ou `read_bytes` com indício de fonte Python | 357 | 355 |
| Chamadas a `codigo_de` ou `linhas_de_codigo` | 32 | 25 |

O filtro de leitura é uma triagem. Por exemplo, `ast.parse` também recebe strings de teste. Os números da coluna `F` vêm da regra efetiva do gerador. `app/chamados/tests/test_e4c_f5_item1_devolucao_ato_ou_coluna.py:32`, `bin/suite_impacto_mapa.py:56`, `app/core/censo_fonte.py:110`

**Dentro da régua, sem `F`, na triagem:**

- `app/chamados/tests/test_contract_autor_muda.py:40`, `app/chamados/tests/test_contract_pergunta_fato.py:21`, `app/chamados/tests/test_contract_texto_com_carimbo.py:161`
- `app/chamados/tests/test_contract_via_muda.py:22`, `app/chamados/tests/test_contract_via_sem_declaracao.py:67`
- `app/core/tests/test_contract_import_local_resolve.py:72`, `app/core/tests/test_contract_reciclagem.py:46`

**Mais seis leitores indiretos confirmados fora dessa triagem, todos sem `F`:**

- `app/chamados/tests/test_e1_v15g.py:141` e `app/chamados/tests/test_e3_item1b.py:224` leem pelo helper de `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:333`.
- `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:216` chega a `inspect.getsource` por `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:45` e `app/chamados/tests/cortes_f2_f9_apoio.py:109`.
- `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54` chama a varredura de `app/chamados/tests/e4b_c12_ast.py:32`.
- `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:29` e `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:25` delegam a leitura a `app/chamados/tests/test_e4c_f5_selo_chamada.py:152`.

**Fora das `LABELS`, os 22 da triagem ficam em `mensageria/nucleo/tests/`:**

- `test_contract_host_do_tenant.py:74`, `test_eixo_dia.py:69`, `test_esmeril_haiku.py:36`, `test_estrategia_da_fila.py:195`, `test_fabrica_ligada.py:79`
- `test_ferramenta_certificacao.py:41`, `test_ferramenta_chamados_em_competencia_trancada.py:34`, `test_ferramenta_contratos_estruturais.py:45`, `test_ferramenta_devices_por_plataforma.py:34`, `test_ferramenta_dia_da_frota.py:41`, `test_ferramenta_em_turno_agora.py:42`
- `test_ferramenta_erro.py:7`, `test_ferramenta_ficha.py:39`, `test_ferramenta_legenda.py:27`, `test_ferramenta_pessoa.py:98`, `test_ferramenta_resolver_dia_recusado.py:33`, `test_ferramenta_senhas_provisorias.py:33`, `test_ferramenta_turno_invariante.py:47`
- `test_haiku_argumenta.py:44`, `test_jornada_de_onde.py:77`, `test_pedido_de_lote.py:47`, `test_procedimentos_no_prompt.py:117`

Os selos shell também ficam fora do mapa e têm execução própria na bateria de host. Dois exemplos que leem Python são `bin/tests/test_mapa_juizes.sh:21` e `bin/tests/test_ia_mapa_ferramentas.sh:12`. O censo semântico dos selos shell fica **[nao verificado]**. `bin/suite_impacto_host.sh:5`, `bin/suite_impacto_mapa.py:145`

**3. Os REDs falham pelo motivo certo.** Executei os dois métodos em memória, com Git e E/S simulados. Os blobs dos instrumentos da c5 reconstruídos do delta conferiram com os do anexo. Na **c5**, os três subcasos AST falharam porque faltou `test_estrutura`, e o de memoização falhou porque saiu um recorte em vez de `INTEIRA`. Foram **4 falhas e 0 erros**. Na **c6**, os dois métodos passaram. Remover toda a inclusão `F` matou os três subcasos AST. Remover **só a inclusão por caminho** deixou todos verdes, pois o caso literal usa `read_text`, ganha `F *` também e ainda entra. Falta um caso em que a seleção dependa exclusivamente de `F <caminho>`. `bin/tests/test_suite_impacto.py:183`, `bin/tests/test_suite_impacto.py:217`, `bin/tests/test_suite_impacto.py:230`, `bin/suite_impacto_mapa.py:68`, `bin/suite_impacto.py:230`

**4. A volta intermediária reconhece `INTEIRA`, mas a porta comum recusa sem `--motivo`.** `vizinhos_da_volta.py` delega ao seletor e o par gerador/leitor concorda em v2. Um v1 devolve `cabeçalho do mapa inválido`, que o seletor converte em `INTEIRA`. O mesmo caminho vale para a nova guarda de cache. A chamada intermediária envia `--volta` sem motivo. Executei a guarda real de `suite.sh` em memória com `_decisao=INTEIRA` e confirmei **rc 2** antes de rodar a suíte. O wrapper registra a volta como vermelha. A guarda já existia e o próprio selo de template espera rc 2, embora o contrato da obra diga que a volta sem mapa cai na inteira. A rota final com motivo tem passagem própria. `bin/vizinhos_da_volta.py:27`, `bin/suite_impacto.py:36`, `bin/suite_impacto.py:227`, `bin/suite_impacto.py:264`, `bin/volta_intermediaria.sh:39`, `bin/volta_intermediaria.sh:59`, `bin/suite.sh:266`, `bin/suite.sh:330`, `bin/tests/test_suite_impacto.py:395`, `app/docs/RELATO.md:652`

O **ESTADO** lê recibos, marcos de janela e merges. A mudança de versão do mapa fica fora dessa interface. A medição real de inteiras por pouso fica **[nao verificado]**. `bin/gerar_estado.py:323`, `bin/suite_impacto_estado.py:9`, `bin/suite_impacto_estado.py:26`

**5. Remendos e JUIZ-FECHADA.** No delta, **0 `try`, 0 `except` e 0 ocorrências** de `remendo`, `paliativo`, `contorno`, `fallback`, `gambiarra`, `workaround`, `hack`, `quebra-galho`, `tapa-buraco`, `hotfix` ou `shim`. **0 de 3 arquivos** tocam a JUIZ-FECHADA. Executei a função do wrapper sobre os três caminhos e conferi o texto do selo na base e na c6. `bin/suite_impacto.py:124`, `bin/suite_impacto_mapa.py:56`, `bin/tests/test_suite_impacto.py:133`, `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`

## 04/12 09:28 · sessao 1928706d0b66 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir os tres caminhos funcionais e comprovar impacto e p95 na arvore recomposta | onde: app/ponto/turnos.py:3095

O diff está **vermelho**. Dos seis bloqueios do `ver_f4m`, três estão curados no recorte original, um está parcialmente curado e dois seguem sem comprovação. A leitura da cópia revelou mais dois defeitos de comportamento. O relato enumera os seis bloqueios originais em `app/docs/RELATO.md:647`.

## Recomposição

Conferi os 18 blobs de destino do `delta.diff`. Todos coincidem com a cópia, inclusive `ponto/turnos.py` (`fd0ee75d2`). No trecho em conflito, a cópia mantém a célula fornecida como autoridade dentro da janela declarada, inclui a escala geradora entre as candidatas, segmenta pelo vínculo do dia e reaproveita o DNA congelado. A carga histórica, o limite inclusivo `ate` e a reapresentação C13 também estão presentes. A preservação **integral** do que entrou entre a base antiga e `34be83b7b`, e do que estava em `a54efa4bb`, fica **[nao verificado]**. A cópia veio sem os objetos Git necessários à comparação. `app/ponto/turnos.py:1850`, `:1915`, `:1942`, `:3002`, `:3041`, `:3059`.

O `ARQUITETURA.mmd` bateu com a renderização em memória. A comparação integral do `MAPA.md` exige o resolvedor de URLs do Django e fica **[nao verificado]**. `app/core/management/commands/gerar_diagrama.py:911`, `:921`, `:799`; `app/core/portas_da_tela.py:130`.

## Os seis bloqueios do `ver_f4m`

| Item | Veredito na cópia |
|---|---|
| 1. Impacto | **Aberto [nao verificado].** O relato registra a colheita de `impacto2`. O DIFF pareado, o resultado por competência e a vinculação ao hash recomposto não vieram no dado. `app/docs/RELATO.md:647`, `:665`, `:18221`. |
| 2. p95 | **Aberto [nao verificado].** O comando existe e tem guarda de ensaio. O p95 comparativo não veio no dado. O tempo de `registrar_batida` é medido dentro de uma transação revertida, portanto exclui a lavra agendada em `on_commit`. Painel e fechamento da frota têm amostras próprias. `app/ponto/management/commands/medir_p95_juiz_unico.py:30`, `:54`, `:60`, `:89`, `:99`; `app/ponto/services/fechamento.py:1992`. |
| 3. `anotar` julga o antes obsoleto | **Parcial.** O cenário original usa a linha relida sob trava e o save seguinte captura seu próprio antes. A guarda de `retratar_batida` ainda consulta a instância do chamador antes da trava. Em memória, duas cópias vivas da mesma marca produziram duas trilhas e a segunda trocou o carimbo de 12h por 13h. O RED existente altera o `tipo` da cópia, e o teste de idempotência relê a linha antes de repetir. `app/ponto/registro_batida.py:284`, `:302`, `:315`; `app/ponto/signals.py:36`; `app/ponto/tests/test_juiz_unico_eventos.py:759`, `:769`; `app/ponto/tests/test_porta_batida.py:66`. |
| 4. Regularização como segundo escritor | **Curado no escopo auditado.** O lote chama `registrar_batida`, `anotar` e `apagar`. A trava dos donos antecede a verificação de disputa aberta. Os mutantes que devolvem o `save` e o `delete` diretos falharam por asserção. `app/chamados/services/regularizacao_ext.py:67`, `:104`, `:139`, `:157`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:114`; `app/ponto/tests/test_juiz_unico_eventos.py:792`, `:805`. |
| 5. C6 em lote sem corte | **Curado no C6.** O singular e o lote passam `ate=agora`. A carga filtra por `timestamp <= ate`, e o C6 recorta o resultado por `data_turno`. O RED distingue um segundo antes da saída do instante exato. `app/chamados/juizes.py:451`; `app/chamados/services/carga_pergunta_viva.py:161`; `app/ponto/turnos.py:3002`, `:3163`; `app/ponto/tests/test_juiz_unico_eventos.py:815`. |
| 6. `par_completo` por recorte civil | **Curado no singular e na janela.** O singular encontra os dias pelos turnos que contêm as duas PKs. Ambos respeitam o instante informado. Os mutantes de recorte civil e de remoção do corte falharam por asserção. `app/ponto/turnos.py:2139`, `:2187`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:129`; `app/ponto/tests/test_juiz_unico_eventos.py:831`, `:841`. |

## Dois defeitos de comportamento na árvore recomposta

- **Uma correção pode deixar uma competência sem lavra.** Reusei em memória o caso de dupla reivindicação do teste e movi a saída de 21h para 21h01. A PK continuou nos turnos de 23 e 24/10, que pertenciam a competências distintas. A porta entregou somente 24/10 e chamou somente a lavra de novembro. O mapa por PK sobrescreve o primeiro dia, e a assinatura empregada para detectar mudanças compara PKs e estado aberto. Mudar só o instante preserva essa assinatura. `app/ponto/tests/test_juiz_unico_eventos.py:282`; `app/ponto/turnos.py:2981`, `:3095`, `:3104`; `app/ponto/registro_batida.py:310`; `app/ponto/services/fechamento.py:1968`.
- **O encerramento direto e em lote leem batida posterior ao corte.** Em memória, com turno previsto 08h–17h, entrada às 08h e saída às 18h, às 17h59 tanto `dia_encerrado` como `dias_encerrados` responderam encerrado. Com a geometria cortada às 17h59, o veredito foi aberto. A variante de `CargaDaJanela` também carrega os turnos sem `ate`, e o painel consome essa resposta. `app/ponto/tests/test_juiz_unico_eventos.py:841`; `app/ponto/turnos.py:2052`, `:2115`, `:3179`; `app/core/services/painel_op.py:327`.

## Escritores, leitores e derivações

| Dado | Escritor → leitores |
|---|---|
| `Batida.colaborador`, `timestamp`, `tipo`, `origem`, `canal` e demais campos de criação | `registrar_batida` cria. `anotar` altera os campos autorizados, incluindo `timestamp`, `tipo`, aprovação, retratação, foto, justificativa e pergunta de origem. `apagar` exclui. A carga histórica lê o universo apurável pelo colaborador, instante e `retratada_em`. O censo AST de `app/` encontrou as escritas atribuídas a `Batida` na porta. `app/ponto/registro_batida.py:119`, `:174`, `:238`, `:304`, `:353`, `:415`, `:425`; `app/ponto/turnos.py:2896`, `:3002`; `app/core/censo_escritas.py:701`. |
| Versão anterior, dias afetados e projeções | `anotar` fornece `_batida_anterior_travada`, e o `pre_save` captura `_batida_anterior` quando necessário. O juiz escreve `_dias_salvamento`; o receiver de exclusão escreve `_dias_exclusao`. Núcleo, cartório e fechamento consomem os dias. O núcleo escreve `TurnoMaterializado`; o fechamento escreve o mensal e delega a lavra a `dia_pago`. `app/ponto/registro_batida.py:284`, `:369`; `app/ponto/signals.py:19`, `:36`, `:120`; `app/ponto/turnos.py:3112`; `app/ponto/nucleo.py:40`, `:61`; `app/ponto/services/fechamento.py:1051`, `:1245`, `:1300`; `app/ponto/services/dia_pago.py:394`. |
| `data_turno`, mapa por PK e estado da regularização | O pareador produz `data_turno`; a mesma carga produz o mapa para espelho, painel e adesão. A regularização lê ação, alvo e horário, chama a porta da batida e grava `batida_alvo`, `aplicada_em`, referências de entrada/saída e o estado do lote. `app/ponto/turnos.py:1951`, `:2981`, `:3060`; `app/ponto/services/espelho.py:471`; `app/core/services/painel_op.py:330`; `app/colaboradores/services/pos_vinculo.py:37`; `app/chamados/services/regularizacao_ext.py:127`, `:166`, `:192`, `:201`. |

O parecer por turno converge no mesmo pareador nesses caminhos. A dívida de juiz paralelo continua registrada em **102 sítios J, 65 escopos**, incluindo o degrau que deriva o dia civil de uma PK em `chamados/juizes.py`, no singular e no lote. O placar conserva a célula vermelha. Há ainda relógio fora da borda no `flip`, quando falta `TurnoMaterializado`, e no cartório acionado pelo signal, que lê o relógio novamente. `app/chamados/juizes.py:52`, `:202`; `app/ponto/tests/test_contract_no_batida_date.py:169`, `:497`, `:516`; `app/core/contratos_estruturais.py:225`; `app/ponto/services/flip_batida.py:54`; `app/ponto/signals.py:97`; `app/ponto/services/cartorio.py:2082`, `:2108`, `:2117`.

## REDs, exceções e catracas

- **`test_feriado_um_juiz.py:130/:138`.** O primeiro verifica a propagação das duas falhas de lavra e o rollback por meio da transação simulada. O segundo verifica que a marca restaura e que o mensal fica sem escrita fora do universo. Ambos substituem a carga histórica por `{}`, então nenhum detecta a perda de um dia julgado no save. O relógio do fechamento está fixado nos dois. Execução desses dois testes com Django **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz.py:130`, `:138`, `:163`, `:178`, `:221`, `:230`, `:243`, `:336`.
- **`test_porta_batida.py:85/:90`.** O primeiro exige a recusa de `canal`. O segundo exige que `timestamp` mude no banco, mas passa sem pedir ou verificar a lavra prometida no comentário. Os dois usam `_batida()`, que lê `timezone.now()` real. O selo estático passou porque o arquivo já consta da dívida de relógio. `app/ponto/tests/test_porta_batida.py:44`, `:85`, `:90`; `app/ponto/registro_batida.py:310`; `app/core/tests/testes_sem_relogio.txt:411`.
- **`test_contract_crons.py:227`.** O endereço correto é `app/chamados/tests/test_contract_crons.py:227`. Rodei a asserção em memória. Passou com a declaração e falhou citando `medir_p95_juiz_unico` ao retirar só essa chave. O teste cobre a declaração do comando. `app/config/crons.py:770`; `app/chamados/tests/test_contract_crons.py:214`, `:227`.
- **Exceções e mutantes.** O `except Exception` de registro foi movido para `_proteger_fechamento_por_evento`, que agora também protege o agendamento após exclusão. No fechamento, a captura existente passou a operar por dia. O `IntegrityError` da correção externa já existia no trecho antigo do anexo. Os nove mutantes F4n acessíveis em memória falharam por asserção. Os antigos `m2`, `m4` e `m5` pararam no `git show` antes do teste, portanto a mordida deles nesta cópia fica **[nao verificado]**. `app/ponto/registro_batida.py:200`, `:371`; `app/ponto/services/fechamento.py:1971`, `:1986`; `app/chamados/services/regularizacao_ext.py:156`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:61`, `:83`, `:155`, `:162`, `:165`.
- **77/74 bate.** Rodei o censo do próprio teste sobre **788 arquivos**, sem ilegíveis. Deu **9 pareadores, 77 derivações, A1=6 e B1=74**. Os **35 testes** da catraca passaram em memória, incluindo identidades, composição e linhas. **ERRO-BOBO na outra catraca:** `test_registro_por_sitio` falhou por uma entrada `E` obsoleta em `_explicar_validada`. O registro espera `_tz.localtime(ts).date()` e o código atual usa limites por instante. O teste apontou zero sítios novos. `app/core/tests/test_medida_turno_do_par.py:31`, `:114`, `:513`, `:553`, `:569`; `app/ponto/tests/test_contract_no_batida_date.py:199`, `:536`; `app/chamados/services/explicador.py:76`.

## 04/12 09:25 · sessao d11c4d88dd6b · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: vermelho 1 | proximo: distinguir cabeçalho de obra de dado em tabela auxiliar e ampliar o selo para três colunas | onde: bin/placar_grade.py:93

1. **A c6d cura o vermelho original e introduz uma recusa indevida.** Na grade ou na foto da fixture, o delimitador inválido agora dá rc 75, stdout vazio e `sem fonte: <fonte>:6` no stderr. As saídas da rodada ficam intactas e a segunda tabela válida não encobre o erro. Os casos existentes de tabela interrompida e de auxiliar com duas colunas passaram em memória. A regressão aparece numa tabela auxiliar válida de três colunas com a linha de dados `| id | balde | dado |`. O gerador e o PLACAR saíram 0 na base e 75 na c6d, que apontou a linha seguinte como separador inválido. [bin/placar_grade.py:90](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:90) [bin/gerar_inventario.py:577](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:577) [bin/tests/test_inventario_gerador.sh:471](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:471) [bin/tests/test_inventario_gerador.sh:527](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:527)

2. **O caso novo falha pela regra certa na base e mata o mutante.** Executei a função do selo em memória, com armazenamento e trava simulados. A base reconstruída pelo delta, com os três hashes de blob conferidos, e o mutante que só remove o bloco de recusa falharam no mesmo `assert`. Grade e foto saíram 0 e alteraram a rodada. O PLACAR saiu 0 e gerou saída com duas obras lidas. A c6d passou nas três verificações. O selo de ponta a ponta em disco ficou [nao verificado]. [bin/placar_grade.py:93](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:93) [bin/tests/test_inventario_gerador.sh:494](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:494) [bin/tests/test_inventario_gerador.sh:524](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:524)

3. **Leitores.** Na GRADE-MESTRA da cópia, os sete cabeçalhos de obra têm delimitador válido. O `--conferir` saiu 0 com 469 obras e zero linhas não lidas. Em memória, `--placar` gerou a saída, `--cabecalho` reproduziu os mesmos bytes e a leitura atual da ESPINHA-E retornou 77 obras. O BACKLOG da cópia não tem linha com o prefixo `id | balde`. O gerador o indexa por ID fora do parser da grade, e o leitor próprio do BACKLOG-TOPO saiu 0 em memória. [app/docs/GRADE-MESTRA.md:35](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/app/docs/GRADE-MESTRA.md:35) [bin/placar_grade.py:222](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:222) [bin/gerar_inventario.py:336](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:336) [bin/gerar_inventario.py:386](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:386) [bin/gerar_backlog_topo.py:11](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_backlog_topo.py:11)

   No `relato.sh`, o rc 75 do PLACAR sobre a grade atual vira rc 1 e interrompe o fluxo antes do gerador e da publicação. Com grade válida e foto inválida, o rc 75 vem do gerador e cai no ramo que registra `inventário retido` e segue. O selo de RELATO simula sucesso do PLACAR e, portanto, não cobre o primeiro caminho. Produção, a foto oficial de 17/11 e a publicação completa ficaram [nao verificado]. [bin/relato.sh:112](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/relato.sh:112) [bin/relato.sh:161](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/relato.sh:161) [bin/gerar_inventario.py:444](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:444) [bin/tests/test_inventario_gerador.sh:719](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:719)

4. **Contagem no delta.** Zero `try` novos e zero `except` novos. Zero palavras de remendo nas adições, na busca por `remendo`, `gambiarra`, `paliativo`, `provisório`, `contorno`, `hack`, `workaround`, `fallback`, `bypass`, `shim`, `TODO` e `FIXME`. [bin/placar_grade.py:70](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:70) [bin/gerar_inventario.py:337](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:337) [bin/tests/test_inventario_gerador.sh:494](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:494)

5. **JUIZ-FECHADA.** A função `fechada()` devolveu `False` para os três caminhos do delta. O selo tem zero correspondências com os 12 nomes protegidos, tanto na base reconstruída quanto na c6d. [bin/codex_pergunta.sh:278](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/codex_pergunta.sh:278) [bin/codex_pergunta.sh:332](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/codex_pergunta.sh:332)

## 04/12 09:20 · sessao 2c9dbdc32b66 · RAZAO-DA-SOBRA · construtor · origem=Code

C6 construída na cópia. O PDF e o calendário leem os abertos publicados pelo espelho. O zero gravado retira o aviso de turno aberto das linhas da competência e governa o carimbo automático do TXT, mesmo com um turno aberto na apuração online. O rodapé `Abertos` do calendário agrega o status D4, que também inclui dias em andamento. [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:4) [nao verificado]

Os **4 REDs** falharam no HEAD por asserção e passaram na cura. Caíram os **7 mutantes locais** que retiravam a FT da tela/PDF ou do calendário, descartavam o gravado quando o online devolvia `None`, restauravam a derivação própria no PDF ou no calendário, ou faziam o carimbo do TXT voltar ao valor online no classificador ou na view. [Resultados por mutante](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:19)

**Passaram 50 de 52 testes locais.** Os dois testes HTML da c5 pararam no import de `django.template`. A suíte integral e a certificação ficam com Code e opus. Produção e custo do calendário na frota **[nao verificado]**. [Pendências](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:29) [nao verificado]

## 04/12 09:18 · sessao 05d55aafdfe2 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code conferir os REDs e registrar a c6 | onde: bin/tests/test_suite_impacto.py:183

A volta agora inclui contratos que citam o caminho do Python tocado. O mesmo gerador da cobertura registra esses vínculos no mapa v2. Leitores cujo alcance o texto não resolve entram conservadoramente para qualquer Python tocado, o que pode ampliar o recorte. Conferi os vínculos do PDF, do B5-j e da S5b. [bin/suite_impacto_mapa.py:56](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto_mapa.py:56) · [bin/suite_impacto.py:230](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:230) [nao verificado]

- **RED de contratos AST.** Na base `3d8f885e4`, o seletor omitiu o leitor nos três casos, por caminho literal, varredura e `inspect.getsource`. O mutante que remove a inclusão dos vínculos de fonte reproduziu as três omissões. [bin/tests/test_suite_impacto.py:217](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:217) · [bin/suite_impacto.py:230](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:230)
- **RED de memoização.** Um arquivo com `functools.lru_cache` ou `functools.cache` declarado em qualquer das versões passa a exigir `INTEIRA`. Na base e no mutante que apaga essa guarda, o teste voltou a receber um recorte. [bin/tests/test_suite_impacto.py:221](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:221) · [bin/suite_impacto.py:228](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:228) [nao verificado]

Passaram 25 testes locais do seletor e da porta direta. A suíte inteira e a certificação seguem com Code e opus. [bin/tests/test_suite_impacto.py:183](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:183) · [bin/tests/test_suite_impacto.py:389](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:389) [nao verificado]

**Commit pendente.** O diff ficou na cópia de trabalho. A regra da volta veda `git commit` e a sandbox protege os metadados do Git. [nao verificado]

Corpo preparado para o registro da c6:

```text
A c6 cobre a seleção por impacto introduzida na c4 b0062d69c.
LEI-AKITA: origem=bin/suite_impacto_mapa.py:56, testemunha=app/relatorios/tests/test_pdf_nao_calcula.py:138, RED=bin/tests/test_suite_impacto.py:183, quem-mais-le=bin/vizinhos_da_volta.py:33 e bin/volta_intermediaria.sh:42, juizes novos=0, padrao=fitness function
```

## 04/12 09:13 · sessao 9a9969c0cb3e · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: registrar o commit com a linha LEI-AKITA | onde: bin/placar_grade.py:93

- **Cura.** O leitor comum do PLACAR e da ESPINHA-E encerra com `rc 75` ao encontrar um separador inválido em tabela de obras. O diagnóstico aponta arquivo e linha, e a rodada fica retida. [bin/placar_grade.py:93](/home/ronald/wt-codex-inventario-gerador-005059/bin/placar_grade.py:93) [bin/gerar_inventario.py:337](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:337)
- **RED e mutante.** Na base `e10fbd962`, o novo selo falhou porque grade, foto e PLACAR aceitaram a segunda tabela com `rc 0`. Com a cura, os três devolveram `rc 75` e preservaram as saídas. O mutante removeu apenas o bloco de recusa em `bin/placar_grade.py:93` e reproduziu a aceitação parcial nas três entradas. [bin/tests/test_inventario_gerador.sh:494](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:494)
- **Execução local.** Os selos do inventário e do PLACAR passaram, incluindo as quatro combinações da tabela auxiliar. A grade da cópia conferiu 469 obras e zero não lidas. Certificação pelo Code e pelo Opus [nao verificado]. [bin/tests/test_inventario_gerador.sh:471](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:471) [bin/tests/test_placar_grade.sh:208](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_placar_grade.sh:208)

O commit ficou pendente pela proibição de `git commit` no brief e pela restrição de escrita no diretório Git. A linha usa `fonte unica` do glossário. [app/docs/GLOSSARIO.md:11](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/GLOSSARIO.md:11) [nao verificado]

`LEI-AKITA: origem=bin/placar_grade.py:93, testemunha=bin/tests/test_inventario_gerador.sh:498, RED=bin/tests/test_inventario_gerador.sh:524, quem-mais-le=bin/gerar_inventario.py:337 / bin/relato.sh:112, juizes novos=0, padrao=fonte unica`

## 04/12 09:10 · sessao 484557234736 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: achado 1 | proximo: levar ao opus a divergência da c21 em 21.600 s | onde: app/docs/CORTES.md:657

**DECIDIDO PELA LEI RAMO2-LEI-A-0303-0755: `< 6 h` para a herança entre pares no feriado.** Com 21.600 s, o vão por si só não transfere o segundo par para o feriado anterior. O aval de 04/12 às 08:30 reafirma o limite exclusivo. Na sonda da c21, a atribuição do dia permaneceu igual à do pai, mas a guarda converteu os 300 min pendentes em 300 min de HE100 feriado. (`app/docs/CORTES.md:657`, `app/docs/PROMPTS.md:3474`, `logs/RAMO2-HERANCA-VAO/prever_c21/r.md:9`)

### 1. Lei, cortes e avais

| Data | Texto literal e alcance |
|---|---|
| 25/11, 01:1x | **NOTURNO-A-DUAS-RESPOSTAS (2)** registra “heranca 0-6h e derivador paralelo pre-existente”. Descreve o comportamento encontrado e manda ler o juiz do turno. A expressão deixa a igualdade em aberto. `app/docs/PROMPTS.md:2928` |
| 27/11, 08:1x e 16:10 | **LEIS-MADRUGADA-2711-0825 (1)** manda corrigir “o motor sobrescrevendo o dia do juiz”. **RAMO2-HERANCA-VAO-2711-1610** libera o motor “para a heranca do vao de 6 h”. Os avais tratam da autoridade do dia e do escopo da obra. A igualdade fica sem operador explícito. `logs/AVAIS-1515/LEIS-MADRUGADA-2711-0825.txt:2`, `logs/AVAIS-1515/RAMO2-HERANCA-VAO-2711-1610.txt:1` |
| 27/11, 23:45 | **FERIADO-L097-HERANCA-D1 v2** diz “o par do dia D+1 que e FERIADO e que o vao de 6 h herda para o turno de D paga como feriado trabalhado”. Substitui o aval das 23:44 e determina o pagamento de um par já herdado. A expressão “vao de 6 h” é a candidata anterior mais próxima, mas deixa a condição de herança sem comparação explícita. `app/docs/PROMPTS.md:3186`, `app/docs/PROMPTS.md:3187`, `app/docs/RELATO.md:16949` |
| 03/12, 07:55 | **RAMO2-LEI-A-0303-0755** diz “intervalo menor que 6 h entre pares = mesma jornada”. Substitui expressamente o item (1) de **RESPOSTAS-0303-0640**. O exemplo de 240 + 300 min tem vão de **4 h**, das 02:00 às 06:00. `app/docs/CORTES.md:657` (`:656` na c21), `app/docs/CORTES.json:2475`, `logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1`, `logs/RAMO2-HERANCA-VAO/portoes22/r.md:5` |
| 04/12, 05:45 e 08:30 | **CINCO-0412-0545 (1)** reafirma “vao < 6 h no feriado = mesma jornada no dia do inicio”. **RAMO2-1621-0412-0830**, o aval mais novo sobre o ponto, estende o escopo à guarda e repete “vao < 6 h no feriado = mesma jornada”. `logs/AVAIS-0303/cinco_0412_0545.txt:1`, `app/docs/PROMPTS.md:3462`, `app/docs/PROMPTS.md:3474` |

A **L-085** atribui ao dia de início a jornada já reconhecida. A **L-097** emendada manda pagar o feriado trabalhado pelo ciclo. O **PAR-PELO-TURNO-V2** substitui os dois cortes anteriores de 23/11 e trata de ancoragem, teto cadastral e separação com vão de 11 h ou mais. Essas regras deixam a igualdade em 6 h para o corte específico do feriado. A lápide da L-084 trata de pontualidade, e o glossário identifica quem responde pela decisão. (`app/docs/LEIS.md:115`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:640`, `app/docs/CORTES.md:641`, `app/docs/CORTES.md:644`, `app/docs/LAPIDES.md:183`, `app/docs/GLOSSARIO.md:11`)

### 2. Origem do `<= 6` e juiz de turno

- **MotorBase.** Ronald introduziu `0 <= _gap_h <= 6` em `14295177c`, em 29/07/2026 às 16:28, com a mensagem `regua semanal_44 ponta-a-ponta + fix FT por dia-jornada`. O commit cita a correção da cauda de sábado que caía como folga trabalhada no domingo. Aval específico de julho para a igualdade: **[nao verificado]**. O aval posterior **O93**, de 27/09, exige saída real do par anterior e registra a regra de julho como “periodo que comeca ate 6 h DEPOIS DA SAIDA do anterior herda o dia dele”. (`14295177c:app/ponto/motor_calculo_v2.py:375`, `14295177c:app/ponto/motor_calculo_v2.py:387`, `app/ponto/motor_calculo_v2.py:2610`, `app/docs/RELATO-ARQUIVO.md:6269`)
- **MotorTurnoPartido.** `git log -S '<= 6'` também encontra `789c2948e`, de 02/06/2026, cuja regra era `0 < gap_min <= 360`. O aval de 13/09, sob condição de DIFF zero, autorizou a troca pelo `data_turno` no commit `1296cfd43`, de 14/09. O comentário em `:3120` descreve a regra própria que saiu desse leitor. (`789c2948e:app/ponto/motor_calculo_v2.py:667`, `app/docs/TICKETS.md:1204`, `app/ponto/motor_calculo_v2.py:3120`)
- **Juiz de turno.** As buscas `-S '<= 6'` e `-S '_gap_h'` vieram vazias em `turnos.py`. `_data_do_turno` usa a data local e, quando cabe atribuir à véspera, usa os marcos e o envelope dela. O `<=` desse envelope compara a saída com um instante. Para pausa inferida por duração, o teto padrão é de **3 h** inclusivas. O juiz decide sem um limiar de vão de 6 h. (`app/ponto/turnos.py:229`, `app/ponto/turnos.py:285`, `app/ponto/turnos.py:301`, `app/ponto/turnos.py:382`, `app/ponto/turnos.py:413`, `app/ponto/turnos.py:1295`)

### 3. O que os testes afirmam [nao verificado]

- **`:346`** espera que o segundo par fique em **20/11 a 21.600 s** sem troca de vínculo, embora o juiz da fixture dê **21/11**. Com a troca de vínculo da fixture, o teste espera dois dias distintos. (`ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:343`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:350`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:364`)
- **`:827`** espera **20/11 a 21.600 s** e **21/11 a 21.601 s** quando se remove a saída de um dos pares no juízo. Os dois métodos testam o **dia atribuído** e não citam lei no corpo. O cabeçalho do arquivo cita a **L-085** para a virada de vínculo. O teste de pagamento com janela ativa cita a RAMO2-LEI-A e cobre **5 h e 7 h**. (`ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:827`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:1`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:103`, `logs/RAMO2-HERANCA-VAO/prever_c21/r.md:9`)

## 04/12 09:08 · sessao a1259aa43f8c · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: vermelho 1 | proximo: rejeitar separador inválido em tabela de obras e selar a retenção | onde: bin/placar_grade.py:92

1. **Guardas.** A c6b corrige a reabertura de `lista.md` e `nascentes.md`. A injeção de EIO devolveu rc 75, diagnóstico `sem fonte: <arquivo> (ilegivel)` e stdout vazio tanto em `--check` quanto em `--se-novo-deploy` com carimbo novo. As fontes obrigatórias ausentes têm diagnóstico próprio. Suíte e DIFF DP ausentes aparecem como `sem suite` e `sem DP`. A suíte inválida é rejeitada mesmo com carimbo repetido. [bin/gerar_inventario.py:107](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:107), [bin/gerar_inventario.py:573](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:573), [bin/tests/test_inventario_gerador.sh:239](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:239), [bin/tests/test_inventario_gerador.sh:290](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:290), [bin/tests/test_inventario_gerador.sh:344](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:344)

   **Bloqueio.** Em memória, troquei o primeiro `---` do separador de uma tabela ESPINHA-E por `x` e deixei uma segunda tabela ESPINHA-E válida. O leitor anterior devolveu rc 75. O atual descartou a primeira tabela inteira e aceitou a segunda, com zero `nao_lidas`. A entrada inválida pode, assim, produzir uma ESPINHA-E incompleta. [bin/placar_grade.py:89](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/placar_grade.py:89), [bin/placar_grade.py:104](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/placar_grade.py:104), [bin/gerar_inventario.py:336](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:336)

2. **Selos e mutantes.** Nas quatro combinações de modo e acervo, a reversão da leitura guardada e o mutante que deixa EIO escapar falharam com `OSError(EIO)`. O caso da tabela auxiliar passou nas quatro combinações de grade ou foto, com ou sem linha em branco. A reversão e o mutante sem a exigência de separador falharam nas quatro com rc 75 em `linhas: colunas=2`. Na cópia, `MODULOS` fornece 12 casos `AUS-*` ao censo de 64. Remover `AUSENCIA` do censo baixou o total a 52. O mutante `cadastro-como-lei` caiu pela divergência de categoria de `AUS-11`. O delta mostra as duas remoções do import `AUSENCIA`. A atribuição da inclusão em `MODULOS` à c6c fica [nao verificado]. [bin/tests/test_inventario_gerador.sh:455](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:455), [bin/tests/test_inventario_gerador.sh:471](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:471), [app/folha/tests/_inventario_bateria.py:7](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/app/folha/tests/_inventario_bateria.py:7), [app/folha/tests/_inventario_c3_mutantes.py:14](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/app/folha/tests/_inventario_c3_mutantes.py:14), [app/folha/tests/_inventario_c3_mutantes.py:149](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/app/folha/tests/_inventario_c3_mutantes.py:149)

3. **Leitores.** Na grade da cópia, o PLACAR conferiu 469 obras e zero `nao_lidas`, com leitura idêntica à do leitor anterior. A regressão afeta PLACAR e ESPINHA-E pelo leitor comum. `relato.sh` retém o inventário se o gerador falhar. Quando o gerador aceita uma leitura parcial, a conferência MD/JSON do RELATO pode passar porque compara duas saídas da mesma leitura. [app/docs/GRADE-MESTRA.md:29](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/app/docs/GRADE-MESTRA.md:29), [bin/placar_grade.py:234](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/placar_grade.py:234), [bin/gerar_inventario.py:443](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:443), [bin/relato.sh:132](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/relato.sh:132), [bin/relato.sh:160](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/relato.sh:160)

4. **Contagem no delta.** Zero `try` novos, zero `except` novos, zero ocorrências dos termos de remendo da LEI-AKITA. [CLAUDE.md:11](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/CLAUDE.md:11), [bin/gerar_inventario.py:100](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:100), [bin/placar_grade.py:89](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/placar_grade.py:89), [bin/tests/test_inventario_gerador.sh:415](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:415)

5. **JUIZ-FECHADA.** Zero arquivos fechados entre os caminhos dos anexos. Executei `fechada()` também sobre as duas versões do selo. O texto reconstruído do pai bateu com o blob `4e18a592b` do anexo. [bin/codex_pergunta.sh:278](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/codex_pergunta.sh:278), [bin/codex_pergunta.sh:332](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/codex_pergunta.sh:332)

As sondas foram em memória e em leitura da cópia. O selo de ponta a ponta cria arquivos temporários. Sua reexecução, a foto oficial e a confirmação independente de `rc 0` e `cert 0` da pista 2 ficam [nao verificado]. [bin/tests/test_inventario_gerador.sh:5](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:5), [bin/gerar_inventario.py:353](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:353)

## 04/12 09:04 · sessao ba878d96ca0d · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: unificar a leitura dos abertos e selar FT nos leitores antes do opus | onde: app/relatorios/pdf_espelho.py:550

1. **Sobras centralizadas, decisão da linha ainda repetida.** O montador está em `app/escala/services/leitor_celula.py:258`. Fechamento, espelho e calendário chamam essa porta em `app/ponto/services/fechamento.py:550`, `app/ponto/services/espelho.py:513` e `app/colaboradores/services/calendario.py:357`. O PDF recebe os dias da tela, chama de novo o juiz, reescreve `realizado_aberto` e conta os abertos quando falta total gravado. O calendário também chama o juiz e remapeia os períodos para dias. Em memória, com gravado **0** e um aberto vivo, os dois resumos deram **0**, mas o PDF desenhou **“turno aberto”**. `app/relatorios/pdf_espelho.py:531`, `app/relatorios/pdf_espelho.py:550`, `app/relatorios/pdf_espelho.py:568`, `app/relatorios/pdf_espelho.py:921`, `app/colaboradores/services/calendario.py:584`.

2. **O ato do TXT usa outra leitura para o carimbo.** Tela, coletor do PDF, API e ficha recebem o total mensal gravado, inclusive zero. A geração do TXT passa fechamentos apurados em memória ao classificador, cujo `turnos_abertos > 0` pode impedir o carimbo automático. Assim, gravado **0** e online **1** produzem resumo **0** e trava `turno_aberto` no ato do TXT. O arquivo em si emite rubricas. O cabeçalho do PDF imprime `dias_em_aberto`. `app/relatorios/cartao_pela_celula.py:50`, `app/relatorios/cartao_pela_celula.py:339`, `app/templates/ponto/espelho.html:90`, `app/api/views.py:1433`, `app/colaboradores/services/ficha.py:201`, `app/folha/views.py:215`, `app/folha/views.py:251`, `app/folha/export.py:941`, `app/folha/export.py:836`, `app/relatorios/pdf_espelho.py:749`.

3. **Os quatro REDs falham pela regra certa.** Reverti em memória os seis arquivos de produção e conferi os hashes dos blobs contra o anexo. Com os testes c5, foram **4 testes falhos, 14 falhas de asserção, zero erros**. O gravado esperado `0/3` virou `1`, o caso sem foto deu `(1, 0, 0, 0)` em vez de `(0, 0, 0, 0)`, e os dois selos AST acusaram as chamadas antigas e as escritas antecipadas. Na c5, **33 testes sem banco passaram** e dois testes HTML da bateria inicial pararam por falta de `django.template`. Dos 12 mutantes locais, 9 falharam e 3 sobreviveram aos quatro REDs mais o teste do escritor: excluir FT da tela/PDF, excluir FT do calendário e perder o gravado quando o online retorna `None`. M1–M8 oficiais **[nao verificado]**. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:229`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:280`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:476`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:56`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:68`, `app/ponto/tests/test_razao_sobra_fechamento.py:83`.

**Censo das primitivas antigas.** Fora do montador, `sobras_da_ata` ainda aparece no leitor de grade, no cartório, no suprajuiz e em `orfas_e_isencao_da_ata`, que reduz as sobras a um conjunto de horas e só apareceu chamado em teste. `sobras_sem_ata`, `sobras_por_batida` e `tem_foto_de_sobras` ficam internas ao leitor. O PDF também soma seus próprios períodos com `somar_periodos` e formata a hora da sobra com `hora_da_sobra`. `app/escala/services/leitor_celula.py:195`, `app/escala/services/leitor_celula.py:258`, `app/escala/services/leitor_celula.py:499`, `app/ponto/services/cartorio.py:799`, `app/ponto/supra_juiz.py:536`, `app/relatorios/cartao_pela_celula.py:267`, `app/relatorios/tests/test_cartao_pela_celula.py:166`, `app/relatorios/pdf_espelho.py:489`, `app/relatorios/pdf_espelho.py:842`.

**Partes e FT.** Em memória, no mesmo dia, **8 h normais + 1 h de FT aberta = 9 h**, com a parcela FT de **1 h**. Escritor, tela e PDF contaram **1** aberto com o normal fechado e **2** com ambos abertos. O total de relógio soma os mesmos minutos publicados nas linhas. O total mensal de abertos pode divergir da soma das linhas quando prevalece o gravado, como no caso acima. `app/ponto/services/espelho.py:79`, `app/ponto/services/espelho.py:824`, `app/ponto/services/espelho.py:939`, `app/ponto/services/espelho.py:1337`, `app/ponto/services/fechamento.py:1153`, `app/relatorios/pdf_espelho.py:568`.

**Diff c5.** **0** `try` novos, **0** `except` novos, **0** ocorrências adicionadas de `fallback`, `por enquanto`, `caso comum` ou `trocar arriscaria`. O `try` histórico aparece como contexto do diff. Produção **[nao verificado]**. `.claude/agents/verificador.md:14`, `app/ponto/services/espelho.py:515`.

## 04/12 09:02 · sessao 023d95e4aa29 · RAMO2-HERANCA-VAO · verificador · origem=Code

RESUMO: achado 1 | proximo: decidir no opus o pagamento no vão de 6 h exatas com janela ativa | onde: app/ponto/motor_calculo_v2.py:2590

1. **Dia da guarda.** O único chamador passa `data_jornada` depois de resolver a herança e a virada de vínculo. A guarda consulta feriado, escala certa e decisão de HE por esse dia. Se a jornada ficou no feriado, a cauda pode ser liberada. Se ficou na véspera, a batida depois da meia-noite não a libera por feriado. Sem resposta do juiz para a entrada, o laço ainda começa pela data civil. [`motor_calculo_v2.py:2583`](/home/ronald/codex_ws/ce555608bf09b1ea3598e9d6c485c9014f9a5f88/app/ponto/motor_calculo_v2.py:2583), [`motor_calculo_v2.py:2668`](/home/ronald/codex_ws/ce555608bf09b1ea3598e9d6c485c9014f9a5f88/app/ponto/motor_calculo_v2.py:2668), [`motor_calculo_v2.py:1607`](/home/ronald/codex_ws/ce555608bf09b1ea3598e9d6c485c9014f9a5f88/app/ponto/motor_calculo_v2.py:1607)

2. **Inversão única na porta.** A fixture 6x1 põe dois pares de 4 h a 5 h de distância. A nova asserção exige 8 h de HE100 feriado e zero pendências, contra 4 h e uma pendência no pai. Ela expressa a regra da jornada herdada. O teste de 5 h no outro arquivo ganhou janela ativa no cenário de feriado em D e manteve as expectativas de dia e rubrica. `app/ponto/tests/test_feriado_um_juiz_porta.py:1213`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1240`, `app/ponto/tests/test_ramo2_heranca_vao.py:75`

3. **O RED novo falha pelo motivo certo.** Executei em memória com dependências de Django simuladas e o motor do pai reconstituído com o blob `c2dc5ba29`. Só o subcaso `03:00` falhou, na asserção de pendências. O pai publicou **300 min pendentes em 20/11** porque o juiz isolado dava 21/11 para a cauda e a guarda exigia igualdade com o dia herdado. Na c21, o par conserva os 300 min de HE100 feriado. O controle das `05:00`, com vão de 7 h, passou nas duas versões. Execução da porta com banco: [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:103`, `app/ponto/tests/test_ramo2_heranca_vao.py:118`, `app/ponto/motor_calculo_v2.py:1621`

4. **6 h exatas.** O `<= 6` já estava no main `8cca5719b` e a c21 deixou o limiar intacto. **A c21 mudou o efeito na guarda:** na sonda 6x1 com saída às `22:00`, cauda `04:00–09:00` e feriado em D, a cauda herdou D nas duas versões. No pai, ficou com 300 min pendentes. Na c21, virou 300 min de HE100 feriado. A RAMO2-LEI-A diz `< 6`. Os testes em `:346` e `:827` cobrem 21.600 s no **dia atribuído**. O primeiro cobre com e sem troca de vínculo, e o segundo cobre a falta de uma das pontas no juízo. O RED da janela cobre 5 h e 7 h. `8cca5719b/app/ponto/motor_calculo_v2.py:2607`, `app/ponto/motor_calculo_v2.py:2590`, `app/ponto/motor_calculo_v2.py:1621`, `app/docs/CORTES.md:656`, `app/ponto/tests/test_ramo2_heranca_vao.py:346`, `app/ponto/tests/test_ramo2_heranca_vao.py:827`, `app/ponto/tests/test_ramo2_heranca_vao.py:103`

5. **12x36 e intermitente.** Na c21, a guarda continua excluindo o **ciclo** 12x36 mesmo com dobra por CCT. O `MotorIntermitente` injeta feriados vazios. A sonda pai × c21 deu os mesmos minutos e pendências nos dois ciclos. Já na **obra inteira** contra `8cca5719b`, a sonda sintética de troca de vínculo deslocou minutos entre competências nos dois ciclos, de `(480, 0)` para `(240, 240)`, com 480 min na janela conjunta. Impacto em produção: [nao verificado]. `app/ponto/motor_calculo_v2.py:1058`, `app/ponto/motor_calculo_v2.py:1623`, `app/ponto/motor_calculo_v2.py:3762`, `app/ponto/tests/test_feriado_um_juiz_porta.py:652`, `app/ponto/tests/test_ramo2_heranca_vao.py:393`

6. **Contagem da c21.** **0 `try/except` novos, 0 juízes novos.** A mudança de produção retira a segunda consulta ao dia do par. O helper novo prepara a fixture da janela no teste. `app/ponto/motor_calculo_v2.py:1621`, `app/ponto/tests/test_ramo2_heranca_vao.py:65`

## 04/12 09:00 · sessao 0cbf5a0ebb80 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

RESUMO: achado 1 | proximo: conferir o delta contra o pai da c3g e validar o alcance no caso 6 | onde: bin/tests/test_acorda.sh:276

1. **O caso 21 testa a regra.** Depois de `red` disparar `inteira`, o selo exige que o juiz retorne `0` com stdout vazio. Quando `inteira` publica `rc=0` e o próximo passo é `pouso`, o contador fica em dois, a trilha conserva os mesmos dois pares e o juiz retorna `3` com `RC SEM COLHER` para `inteira/r.rc`. Assim, o RC consumido fica calado e o RC que chega à barreira do pouso volta à sessão. `bin/tests/test_acorda.sh:720–740`, `bin/tests/test_acorda.sh:265–269`, `bin/acorda.py:73–94`.

2. **O ajuste alcança o caso 6, com asserções preservadas.** O caso 6 prepara um repositório e usa `_orfao` com o mesmo Git de teste. Continua exigindo `rc=3`, a linha exata do órfão e a mesma saída após a passagem sem disparo. O Git de teste aceita a consulta específica na raiz da fixture, delega ao Git real e mantém a recusa `98` para comandos inesperados. `bin/tests/test_acorda.sh:237–259`, `bin/tests/test_acorda.sh:265–303`.

3. **Os juízes têm comportamento novo no diff da obra contra o `main`.** `acorda` decide quais passos encadear. `rc_sem_colher` filtra RCs consumidos ou a consumir, consulta o histórico de pousos e considera encerramento e jobs vivos nas listas aplicáveis. Atribuição dessas mudanças à c3g isolada: [nao verificado]. `bin/acorda.py:52–94`, `bin/rc_sem_colher.py:222–227`, `bin/rc_sem_colher.py:281–363`, `bin/rc_sem_colher.py:687–709`.

4. **A cura visível está em `bin/tests/test_acorda.sh`.** A adaptação à consulta já exigida por `pousos` aparece no Git de teste e na preparação do caso 6. A exclusividade por arquivo no delta c3g contra o pai está [nao verificado]: a cópia veio sem histórico Git e o anexo é contra o `main`. `bin/tests/test_acorda.sh:232–244`, `bin/tests/test_acorda.sh:273–277`, `bin/rc_sem_colher.py:310–315`.

5. **Novos `try/except`: 0 no diff anexado.** O `try/finally` de `_lease_viva` libera a trava. A consulta de pousos propaga falha do Git com `check=True`. `bin/rc_sem_colher.py:314–315`, `bin/rc_sem_colher.py:550–557`.

A sintaxe do selo passou em `bash -n`. A execução integral do caso 21 está [nao verificado]: o selo cria e remove arquivos temporários. `bin/tests/test_acorda.sh:10–11`, `bin/tests/test_acorda.sh:703–735`.

_10197 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
