# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 14:20** · publicado em **18/12/2026 14:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 14:20 · sessao 7a5d352f0aaf · - · - · origem=Ronald (tmux)

Matriz RED e referências encaminhadas ao agente principal.

O impedimento estrutural está demonstrado em `app/chamados/tests/test_o317_b1_lavra_unica.py:471-564,1111-1130`. R35 exige que a primeira lavra esteja disponível antes da edição da CCT, enquanto R10/R11 simulam mudança concorrente após uma REGEN síncrona. Reunir pedidos pendentes é possível, assim como estabelecer fronteiras antes de efeitos observáveis. A inexistência de fatos externos silenciosos entre essas fronteiras permanece [nao verificado].

R37 requer testemunha própria. R36 demonstra mudança da ata e duas lavras, mas a conservação dos insumos pelo julgamento adiado ainda está [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.

Os REDs propostos preservam a referência pela regra, as contagens de escrita, a baixa financeira e a separação de atos independentes. `app/docs/LEIS.md:138,159`. Sua execução está [nao verificado].

## 18/12 14:20 · sessao 25dc20242f62 · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal, incluindo entradas do escritor mensal, agendadores, callbacks encadeados, consumidores da cobertura e escritores alternativos.

Achado adicional: o callback de conclusão do Col900 depende da ordem FIFO para registrar hash e pautas após as lavras. Isso exige preservar a entrega financeira antes desse leitor. `app/ponto/management/commands/aplicar_col900.py:94-115,199-203`.

Nenhuma execução financeira ou acesso à produção foi realizado. Uma janela de leitura ultrapassou o limite solicitado, conforme informado ao agente principal.

## 18/12 14:20 · sessao d3fb158840a6 · - · - · origem=Ronald (tmux)

## Diff e L-111

- **B2 volta à main.** Em `app/chamados/reconciliador.py:1635-1664`, restaurar `lavrados or veto == 'competencia_entregue'` e retirar a passagem de contexto e `lavras_completas` desse consumidor independente.
- **B3 volta à main.** Retirar o import e o decorator atomic de `app/colaboradores/management/commands/corrigir_escala_retroativa.py:23,165`, preservando as fronteiras anteriores em `:233-248`.

Retirar de `app/ponto/services/fechamento.py`:

- Fotografia e conferência, inclusive a fotografia estreita da fatia 1/2, em `:627-770`.
- Entrega mediante prova anterior e decorator específico do contexto em `:787-832`.
- Ativação do contexto, supressão e recargas específicas da fotografia em `:935-941,1053-1069,1351-1354`.
- Materialização de sobras para prova em `:1489-1494`, preservando a leitura financeira.
- Publicação da fotografia em `:1785-1796`, preservando o critério de completude de `:1777-1784,1797-1798`.

Em `app/ponto/services/efeito_mensal.py:12-18`, conservar `EfeitoMensalDeUmDia`. Em `:23-154`, substituir o mecanismo de cache da lavra pela composição de pedidos sobreviventes. Saem `_RegistroDaLavra`, `confirmadas`, `prova`, `publicar` e os componentes exclusivamente destinados à prova anterior. Sentinelas, contexto e wrappers têm lugar somente enquanto servirem à composição efetiva da fila.

Manter:

- Plantio, REGEN e pauta no atomic do par. `app/chamados/services/passivo_validado.py:520-552`.
- Dias da jornada entregues pela porta da batida. A remoção do antigo mapa anexado às instâncias fica. `app/ponto/registro_batida.py:254-261`.
- Evento da validação mesmo sem batida criada, com a data do fato. `app/chamados/services/validacao.py:809-827`.
- Pedido durável e baixa financeira independente da entrega da célula. Substituir o gatilho tardio condicionado à prova por participação no grupo vivo. `app/ponto/portas/celula.py:407-420,1517-1553`.
- REGEN síncrona, retrato, hash, régua, trilha, motivo, relógio injetado e chave completa no retorno. `app/ponto/portas/regen_exportada.py:186-211,269-335`.
- Entrega síncrona e pauta do Plano de Folgas, incluindo leitura devida em competência guardada. `app/escala/folgas.py:833-860`.
- Reconhecimento de efeito mensal pela E4B, whitelist, recusa desconhecida, consumo de cauda e sentinela da trava. `app/chamados/services/foto_e4b.py:54-95`.

Ajustar os encaminhamentos dos callbacks em `app/chamados/signals.py:158,269,319,348,379,415`, `app/ponto/signals.py:313,350`, `app/ponto/services/cartorio.py:2437` e `app/ponto/portas/celula.py:626,812`. Preservar o `robust=True` do julgamento adiado. `app/ponto/services/cartorio.py:2437`.

**Órfãos e testes no mesmo commit**, conforme L-111 (`app/docs/LEIS.md:139`):

- Remover a classificação da fotografia em `app/core/tests/test_medida_turno_do_par.py:440`, mantendo a igualdade do censo em `:637`.
- Retirar os testes exclusivos da fotografia D11 e f5 em `app/chamados/tests/test_o317_b1_lavra_unica.py:1457-1561`, substituindo-os por provas financeiras pelas portas.
- Reformular as testemunhas dependentes de `ato.prova` e comparação dos insumos em `:476-560,733-737,922-934,1226-1255,1433-1455`.
- Retirar a promessa adicional de rollback integral de D12 em `:1617-1654`. Preservar a certificação das fronteiras anteriores e da contagem.
- Preservar a prova financeira de alimentação dos dois colaboradores em `:1562-1616`, retirando a exigência de um mecanismo particular de `kwdefaults` se a reatribuição do lote individual sair.
- Adaptar os dublês em `app/chamados/tests/test_e4b_c4v7_memoria.py:207-251`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:35,62`, `app/chamados/tests/test_dia_batida_c1.py:146` e `app/ponto/tests/test_juiz_unico_eventos.py:653`.

## Cruzamento das obras

A ordem viva coloca O317 antes de INTERVALO e MOTOR. `app/docs/BACKLOG.md:9`.

- **INTERVALO:** preservar o escritor da intrajornada e da grade em `app/ponto/services/fechamento.py:1487,1502-1538`. Na prova combinada, exigir uma lavra por chave e os valores das leis L-031/L-032, os 30 minutos de indenização no último período do caso 15 L-131 e o turno de até quatro horas integralmente contado quando não houve pausa batida nem horário cadastrado. `app/docs/LEIS.md:79-82,154` e `app/docs/CORTES.md:708`.
- **MOTOR-LE-O-TURNO:** a alteração do teto previsto mais quatro horas para aviso, preservado o corte de 26 horas, pertence a `app/ponto/turnos.py:1453-1462`, segundo `app/docs/CORTES.md:707,710`. A regra vale nas competências abertas, inclusive 10 e 11, mantendo a guarda da 09. `app/docs/CORTES.md:714`.
- O317 deve preservar o consumo do juiz real em `app/ponto/services/fechamento.py:587-609,1174-1206,1268-1277` e as APIs `app/ponto/turnos.py:1864,3027,3288`. Remover a fotografia também elimina suas consultas paralelas a essas autoridades. `app/ponto/services/fechamento.py:652-684,748-755`.

`turnos.py` e `motor_calculo_v2.py` ficam fora dos arquivos de implementação da O317. Compatibilidade entre as candidatas e execução dos REDs combinados [nao verificado]. Hash Git independente [nao verificado], pois a cópia não dispõe de `.git`.

## 18/12 14:20 · sessao 61699d36fe1a · - · - · origem=Ronald (tmux)

- O universo da aberta pode ser obtido por `passivo_validado.reparar(apply=False, competencias={(10,2026),(11,2026),(12,2026)}, hoje=hoje)` e recortado por competência e colaborador na aplicação real. O R14/R20 demonstra três plantios e uma lavra. `app/chamados/services/passivo_validado.py:316-343,407-447`, `app/chamados/tests/test_o317_b1_lavra_unica.py:755-765`.
- A porta da célula é `cartorio.julgar_celula(colab, dia, agora=agora, forcar=True)`, que chega a `salvar_e_emitir` e agenda o mensal quando grava ata ou veredito. O ensaio pode percorrer todas as células existentes até hoje na janela oficial dos pares elegíveis. `app/ponto/services/cartorio.py:2397-2437`, `app/ponto/portas/celula.py:1566-1586`, `app/ponto/services/fechamento.py:505,2219`.
- O R36/R37 demonstra um caso em que duas lavras são necessárias por alteração da ata entre efeitos. Suprimir toda passagem posterior indiscriminadamente pode alterar dinheiro. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.
- A contagem deve usar rowcount de UPDATE mensal que grava `horas_trabalhadas`, descartando escrituras de savepoints revertidos. A própria fixture observa esse UPDATE. `app/chamados/tests/test_o317_b1_lavra_unica.py:94-111`, `app/ponto/services/fechamento.py:1633-1662,1667-1719`.
- A drenagem deve executar todos os callbacks sobreviventes, destacando a fila na fronteira lógica de commit e preservando referências fortes dos registros. Simular `in_atomic_block=False` exclusivamente para a sentinela e o teste de julgamento adiado, sem alterar a conexão física. `app/ponto/services/efeito_mensal.py:55-65,105-113`, `app/ponto/services/cartorio.py:2431-2437`, `app/chamados/services/trava_do_colaborador.py:55-65`.
- Para comparar os mesmos insumos temporais, congelar o relógio via `freezegun`, disponível nas dependências. O argumento explícito `agora` do escritor desativa a cobertura. `app/requirements.txt:43`, `app/ponto/services/fechamento.py:937-941`.
- Custo histórico de referência: p50 122 ms, p95 243 ms por passagem por colaborador, em 12 amostras da competência 09. Extrapolação para 10–12 [nao verificado]. `app/ponto/registro_batida.py:242`.
- Drivers externos de push precisam de dublês na sombra para evitar envio durante rollback. `app/chamados/push_utils.py:12-60`, `app/chamados/fcm_utils.py:49-85`.

O resultado financeiro e a equivalência integral entre a candidata e a main permanecem [nao verificado]. A cópia permite uma comparação contrafactual da cadeia sem cobertura, sujeita às diferenças de implementação restantes.

## 18/12 14:19 · sessao 1ff54fd9f700 · - · - · origem=Ronald (tmux)

A: a quantidade histórica de lavras repetidas pelo mesmo ato e suas divergências permanece [nao verificado].

- O mensal conserva uma única linha por pessoa e competência, sobrescrita pelo escritor financeiro. `app/ponto/models.py:490-493`, `app/ponto/services/fechamento.py:1612-1668`.
- A diária é substituída integralmente por versão. `app/ponto/services/dia_pago.py:394-395`.
- O pedido guarda autoria, motivo e baixa financeira, inclusive por veto ou cobertura anterior. `app/ponto/portas/celula.py:1517-1522,1534-1553`, `app/chamados/reconciliador.py:1653-1664`.
- A auditoria REGEN conserva antes/depois da porta, com escrita best-effort. `app/ponto/portas/regen_exportada.py:313-326`, `app/core/auditoria.py:8-26`.

Bloco sugerido para A, com custo zero de motor e diagnóstico do universo persistido. Execução [nao verificado].

```python
from collections import Counter
from django.db import connection, transaction
from ponto.models import FechamentoMensal
from core.models import LogAuditoria

assert not connection.in_atomic_block

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")

    meses = (10, 11, 12)
    mensais = Counter()
    derivados = Counter()
    pessoas = set()

    for cid, mes, derivado in (
        FechamentoMensal.objects
        .filter(ano=2026, mes__in=meses)
        .order_by()
        .values_list("colaborador_id", "mes", "derivado_em")
        .iterator()
    ):
        pessoas.add(cid)
        mensais[mes] += 1
        derivados[mes] += int(derivado is not None)

    movimentos_regen = set()
    for cid, antes, depois in (
        LogAuditoria.objects
        .filter(
            modelo="FechamentoMensal",
            acao="regen_em_exportada",
        )
        .order_by()
        .values_list("objeto_id", "valor_antes", "valor_depois")
        .iterator()
    ):
        a = (antes or {}).get("campos")
        d = (depois or {}).get("campos")
        if not isinstance(a, dict) or not isinstance(d, dict):
            continue
        if d.get("ano") != 2026 or d.get("mes") not in meses:
            continue
        if any(a[k] != d[k] for k in a.keys() & d.keys()
               if k not in ("mes", "ano")):
            movimentos_regen.add((cid, d["mes"]))

    for mes in meses:
        print(2026, mes, "mensais", mensais[mes],
              "carimbados", derivados[mes],
              "pares_com_movimento_regen",
              sum(m == mes for _, m in movimentos_regen))
        print(2026, mes, "duplicadas_mesmo_ato", "[nao verificado]",
              "diferentes_entre_lavras", "[nao verificado]")

    print("pessoas_com_mensal", len(pessoas))
    print("pares_com_mensal", sum(mensais.values()))
    print("motor", 0)
```

O contador de movimentos REGEN demonstra alterações entre os retratos da porta, sem identificar multiplicidade de lavras no mesmo ato. `app/ponto/portas/regen_exportada.py:313-326`.

## 18/12 14:19 · sessao fa5708d95622 · ORFAS-VOLTOU · leitura · origem=Code

RESUMO: vermelho | proximo: RED do nascimento com destino e da validacao das quatro respostas pela porta existente | onde: app/chamados/models.py:3674–3685

# Dossiê ORFAS-VOLTOU

## 1. [nome]

### Censo dos criadores

No código de produção da cópia, há seis funções chamadoras, com sete chamadas diretas às portas de nascimento. `abrir` e `abrir_conversa` convergem em `_sob_contrato`, que chama `_nascer`. `app/chamados/models.py:3424–3469`

| Chamador | Quando o destino pode ficar nulo |
|---|---|
| `gerar_perguntas_disputa` | Na emissão de pergunta datada, quando a derivação não encontra destino. A conversa também admite destino omitido. `app/chamados/services/disputa_emissao.py:414–479` |
| `_criar_pergunta_se_couber` | Recebe o chamado explicitamente no repasse. `app/chamados/services/disputa_emissao.py:901–931` |
| `criar_disputa_ancora_de_chamado` | Passa explicitamente o chamado de limbo à conversa. `app/chamados/services/disputa_emissao.py:1527–1534` |
| `declarar_hora_colab` | Passa o chamado explicitamente. `app/chamados/services/declaracao_texto.py:403–404` |
| `aplicar_proposta` | Passa o chamado explicitamente. `app/chamados/services/declaracao_texto.py:709–710` |
| Reabertura administrativa | Chama `abrir_conversa` omitindo o destino. `app/chamados/services/acoes_disputa.py:275–285` |

**Distinção necessária para o construtor.** A conversa grava o dia civil, possui contrato próprio e pode nascer sem chamado de destino. A pergunta de escolha sobre a disputa também possui teste que a exclui da violação I8. A regra nova desta obra deve alcançar as perguntas de fato dos quatro motivos medidos. `app/chamados/models.py:3443–3451`; `app/chamados/tests/test_b2_data_conversa.py:14–33`; `app/chamados/tests/test_selo_i8_fio_solto.py:105–110`

### Censo dos escritores de `chamado_destino`

| Escritor | Comportamento |
|---|---|
| `PerguntaDisputa._nascer` | Valida a resolvedora quando fornecida. No reuso, pode preservar a FK nula. No INSERT, aceita expressamente `None`. Grava `pergunta_emitida`. `app/chamados/models.py:3538–3549,3628–3666,3674–3699` |
| `fio.reapontar_resolvedora` | Costura existente, sob guarda. Aceita também descostura para `None`. `app/chamados/services/fio.py:1114–1125,1223–1261`; `app/chamados/juizes.py:2593–2594` |
| Exclusão do chamado | A FK é `SET_NULL`. O apagador explícito localizado é a porta de ensaio, usada por `zerar_dados_operacionais`. Deleção causadora de órfãs em produção [nao verificado]. `app/chamados/models.py:617–625,4302–4309`; `app/chamados/management/commands/zerar_dados_operacionais.py:84` |

Chamam a costura o gate de fechamento, o reconciliador, o fio, a declaração de texto e o tratamento de limbo de folgas. O comando de reversão do reate ao limbo pode passar `None`. `app/chamados/models.py:489`; `app/chamados/reconciliador.py:1144,2003,2024`; `app/chamados/services/fio.py:2705`; `app/chamados/services/declaracao_texto.py:397`; `app/chamados/services/limbo_folgas.py:245,283`; `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123–137`

O censo acima considera o código ativo de produção, excluídos testes, fixtures e migrações históricas. O contrato de escrita do estado também declara o campo. `app/core/tests/test_contract_escritores_estado.py:61`

### Por que o nascimento termina nulo

`_derivar_chamado_destino` procura chamado vivo, diferente do pai, compatível com o motivo e com a data do fato. Também considera perguntas já associadas ao candidato. Resultado vazio ou ambíguo devolve `None`. `app/chamados/services/disputa_emissao.py:195–248`

A emissão persiste a pergunta e **só depois tenta reatá-la**, dentro de savepoint. Se o reate devolver falso ou levantar exceção, a pergunta pode permanecer gravada sem destino. Esta é a brecha de origem. `app/chamados/services/disputa_emissao.py:466–501`

O reate possui três possibilidades.

- Histórico de chamados encerrados, descartável quando a pergunta permanece viva no alcance C. `app/chamados/reconciliador.py:906–948,1913–1981`
- C1, restrito a `orfao_14h` e `saida_sem_entrada`, sem resposta e mediante as guardas de turno e vitalidade. `app/chamados/reconciliador.py:365–419`
- C2, sujeito a chave do chamado, atividade do colaborador, piso, ausência, protesto cobrador, veto da célula, parcial, régua, alcance e validade da costura. `app/chamados/reconciliador.py:998–1144`

| Dia | Por que pode permanecer órfão |
|---|---|
| `indefinida` | Os protestos que originam esse veredito não pertencem ao conjunto de protestos cobradores do C2. Sem chamado vivo na chave, essa condição impede a reemissão. `app/escala/models.py:1770–1778`; `app/ponto/services/furos_sem_cobranca.py:35`; `app/chamados/reconciliador.py:1059–1060` |
| `furo` | O veredito admite, por exemplo, `FURO_PRE_ADOCAO` e `FURO_COM_REGUA_DEGENERADA`. Mesmo um protesto cobrador ainda enfrenta as demais guardas do C2. `app/chamados/reconciliador.py:998–1100`; `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:54–70` |

A primeira guarda efetivamente responsável pelas 99 respondidas em `furo` e pelas 209 em `indefinida` está [nao verificado]. A sonda não mediu o conjunto de protestos nem os candidatos à resolvedora de cada pergunta.

Há inclusive teste que exige o nascimento de órfã em dia pré-adoção. Ele documenta precisamente o comportamento que o novo corte de nascimento precisa substituir. `app/chamados/tests/test_emissao_reata_orfa.py:102–109`

## 2. CASO DE ORIGEM

### Da resposta à validação

| Etapa | Porta |
|---|---|
| Resposta web do colaborador | `app/chamados/views.py:1266–1320` |
| Resposta pelo app | `api_disputa_responder` em `app/api/views.py:2590–2644` |
| Escritor comum da resposta | `responder_pergunta_disputa_core`, sob trava, com texto, instante, ato `RESPOSTA` e trilha. `app/chamados/services/disputa_emissao.py:1616–1720,1734–1768` |
| Detalhe administrativo | `app/chamados/views.py:583–586` → `app/chamados/services/acoes_chamado.py:351–381` → `app/templates/chamados/detalhe_local.html:287–290` |
| Formulário e validação | `app/templates/chamados/partials/_pergunta_card.html:28–55,105–111` → `app/chamados/views.py:516–535` → `app/chamados/services/validacao.py:705–842` |
| Modal do fio | `app/chamados/views.py:904–924,962–968` → `app/templates/chamados/partials/modal_fio.html:285–322` → `app/chamados/services/fio.py:845–882` |

### Onde as quatro saem do caminho

**A exclusão comprovável é do cartão do chamado do dia.** `chamado_que_lista` devolve o destino e, na ausência dele, o chamado-pai. A carga agrupa as perguntas pela âncora devolvida. As quatro, com destino nulo, não são atribuídas ao cartão do furo do dia. `app/chamados/services/fio.py:98–118,331–347`

Há outros filtros relevantes.

1. O fio elege uma disputa aberta para o container. A eleição efetiva da disputa 8979 perante eventuais outras disputas do pai 45261 está [nao verificado]. `app/chamados/services/fio.py:137–183,260–276`
2. No detalhe, o destino nulo impede a coleta de determinadas evidências físicas. A pergunta pode continuar no container. `app/chamados/services/acoes_chamado.py:351–381`
3. No calendário, perguntas vivas **já respondidas** não entram em `_perg_aberta`. O último recurso também exige que não haja pergunta viva. Se as quatro forem todas as perguntas vivas de 11/12, essa combinação pode retirar a oferta de **Resolver dia**. A existência de outras perguntas nesse dia está [nao verificado]. `app/colaboradores/services/calendario.py:96–103,177–182,608–611,854,892`
4. A opção individual do calendário exige correspondência com a instância da tarefa, ação administrativa e estado permitido. `app/colaboradores/services/calendario.py:106–138,155–164`
5. A fila global lê pergunta viva e respondida com texto. A prévia de validação em lote, porém, apresenta nominalmente apenas a classe A. As outras classes são agrupadas. A classificação das quatro está [nao verificado]. `app/chamados/juizes.py:2009–2014`; `app/chamados/services/validacao.py:1308–1344,1382–1407`; `app/chamados/views_cobrar.py:375–410`; `app/templates/chamados/partials/_lote_preview.html:13–28`

**Importante para o RED de origem.** Já existe validação sob o pai, inclusive validação inline da disputa eleita. Existem testes de pergunta sem destino listada no container e de materialização de hora sem destino após validação. `app/chamados/views_cobrar.py:145–172,205–226`; `app/chamados/tests/test_validar_pergunta_listada.py:61–81`; `app/chamados/tests/test_materializar_sem_destino.py:23–43`

Portanto, os dados provam a orfandade das 72012–72015. A sua invisibilidade em todas as telas administrativas está [nao verificado]. O primeiro RED deve reproduzir a entrada real da tela e verificar se o admin consegue chegar à validação pelo pai 45261.

## 3. NASCE COM DESTINO OU NÃO NASCE

### Sítios que precisam mudar

- `gerar_perguntas_disputa` precisa obter a resolvedora admissível antes do nascimento, usando a autoridade existente. A tentativa posterior ao INSERT explica por que a garantia atual falha. `app/chamados/services/disputa_emissao.py:195–248,466–501`
- `_nascer` precisa impor a garantia sob a mesma trava que protege identidade, reuso e INSERT, para os motivos de fato abrangidos. Uma guarda apenas no chamador deixa as outras entradas disponíveis. `app/chamados/models.py:3424–3469,3538–3666,3674–3685`
- A recusa precisa chegar a `criar_ou_atualizar_disputa`. Hoje existe rollback quando as identidades foram recusadas e nenhuma pergunta ou identidade viva restou. Um `continue` silencioso pode deixar disputa sem filho e alterar a condição do push. `app/chamados/services/disputa_emissao.py:480–483,722–763`
- O reuso e `reapontar_resolvedora` precisam respeitar a distinção entre nascimento regular, passivo e descostura autorizada. `app/chamados/models.py:3628–3666`; `app/chamados/services/fio.py:1223–1261`

### O que acontece com o colaborador

O próprio juiz do fio declara que a cobrança vem da pergunta viva. Quando falta pergunta para um marco exigível, a tarefa publica `sem_pergunta`, com ação de SISTEMA/PERGUNTAR. A porta RESPONDER do colaborador depende de pergunta alcançável no app. `app/chamados/juizes.py:1745–1758`; `app/chamados/services/tarefa_do_dia.py:347–350,790–851`

| Motivo | Instância cobrada | Se a pergunta não nascer |
|---|---|---|
| `saida_sem_entrada` | `hi`, entrada | A batida continua registrada. Pode haver cobrança do dia pela fábrica/cartório, condicionada aos seus vetos. `app/chamados/juizes.py:1034–1039`; `app/ponto/services/triagem_batida.py:715,746–773`; `app/ponto/services/cartorio.py:2054–2112` |
| `orfao_14h` | `hf`, saída | Pode haver chamado de ausência de batida e tarefa do dia. A cobrança pelo app exige pergunta alcançável. `app/chamados/juizes.py:1034–1039`; `app/ponto/management/commands/detectar_ausencias.py:683–725,803–831` |
| `intervalo_saida` | `hii`, saída para pausa | Existe emissão específica por intervalo e tratamento do furo parcial. `app/chamados/services/disputa_emissao.py:1267–1292`; `app/ponto/services/cartorio.py:2132–2156` |
| `intervalo_volta` | `hfi`, retorno da pausa | Mesma porta de intervalo, com instância própria do marco. Pode restar somente a indicação ao admin nos casos de parcial dispensada de cobrança automática. `app/chamados/services/disputa_emissao.py:1267–1292`; `app/ponto/services/cartorio.py:2147–2150` |

A cobertura também depende do veredito e da causa da lavra.

| Veredito | Consequência da supressão |
|---|---|
| `indefinida` | A lista C11 pode receber o dia. Atualmente exige, entre outras condições, pergunta viva sem porta. Retirar a pergunta pode retirar também a elegibilidade à C11. `app/escala/services/cadastro_realidade.py:535–608` |
| `furo` | A emissão por protesto cobrador pode produzir chamado do dia. Pré-adoção, régua degenerada, piso, isenção e parcial possuem condições próprias. Cobertura universal [nao verificado]. `app/ponto/services/cartorio.py:2054–2156`; `app/chamados/reconciliador.py:998–1100` |
| `nunca_bateu` | A fábrica cala a pergunta. A lista C5 oferece tratamento administrativo dentro do seu universo temporal e cadastral. `app/chamados/services/fabrica_da_celula.py:105–106,185–186`; `app/escala/services/cadastro_realidade.py:165–176,206–245` |
| `concorde` | Fora dos vereditos acusadores. A fábrica pode dispensar a cobrança do fato. `app/escala/models.py:1927–1928`; `app/chamados/services/fabrica_da_celula.py:120–121` |
| `discordante` | Acusa, porém o respectivo veredito sozinho não autoriza C2. Depende da causa e do dono na lista. `app/escala/models.py:1770–1778,1927–1928`; `app/escala/services/cadastro_realidade.py:827–841` |
| `fato_sem_previsao` | Fora dos acusadores. Pode haver assinatura de cadastro quando falta vínculo ou previsto sustentável. `app/escala/models.py:1927–1928`; `app/escala/services/cadastro_realidade.py:725–744` |
| `fato_em_ausencia` | Há ação VALIDAR do admin para fato em dia sem trabalho, nas condições próprias da tarefa. `app/chamados/services/tarefa_do_dia.py:376–383` |
| `cobrado` | O veredito sozinho não prova chamado vivo nem porta alcançável. `app/escala/models.py:1927–1928`; `app/chamados/reconciliador.py:998–1100` |
| `sem_celula` | A tarefa devolve falta de leitura. Há registro de cadastro em determinados caminhos do funil. A entrega administrativa de todos esses casos está [nao verificado]. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/ponto/management/commands/detectar_ausencias.py:642–676` |

O veto `FOLGA` tem julgamento independente do rótulo do veredito. `app/ponto/marcos.py:201–210`

**Conclusão do item.** Uma cura que somente recusa nascer com FK nula pode retirar do colaborador a sua ação e retirar o dia da C11. O contrato precisa comprovar qual porta remanesce para o dia exigível, inclusive quando a porta remanescente pertence ao admin. `app/chamados/services/tarefa_do_dia.py:790–861`; `app/escala/services/cadastro_realidade.py:549–599`

A batida de chão nunca deve ser barrada pela recusa da pergunta. L-030 e a ordem atual da triagem dão essa resposta. `app/docs/LEIS.md:78`; `app/ponto/services/triagem_batida.py:715,746–773`

## 4. FIM DAS QUE EXISTEM

### Universo medido

A função usada pela sonda seleciona destino nulo, disputa aberta, materialização nula e os quatro motivos. A vitalidade é medida posteriormente. `app/chamados/reconciliador.py:1839–1863`; anexo `x_3_sonda.py.txt`

| Grupo | Perguntas |
|---|---:|
| Com instante de resposta, vivas | 349 |
| Com instante de resposta, mortas | 4 |
| Sem instante de resposta, vivas | 4.011 |
| Sem instante de resposta, mortas | 394 |
| **Total** | **4.758** |

Fonte dos quatro números, anexo `x_2_medida.txt:7–12`. Pelo juiz L-130, a confirmação da resposta exige também texto. A sonda mediu o instante para agrupar as 353. `app/docs/LEIS.md:153`; `app/chamados/juizes.py:2009–2014`

### Portas existentes de destino terminal

| Porta | Condição | Via e trilha |
|---|---|---|
| Validação humana | Resposta viva apresentada ao admin, observadas as guardas de validação | Ato de validação e materialização regular quando aplicável. `app/chamados/services/validacao.py:705–842` |
| Absolvição pela célula | Pergunta sem resposta, célula julgada que absolve, materialização e validação nulas, guardas satisfeitas | `celula_absolveu`, carimbo, ator e instante. O caminho puro de carimbo atualmente não produz nova linha de `DecisaoPergunta`. `app/chamados/reconciliador.py:748–862`; `app/chamados/models.py:3795–3809,3864,3890–3892` |
| Lâmpada | `orfao_14h` ou `saida_sem_entrada`, sem resposta, marco próprio comprovado, dia passado e encerrado | `fantasma`, evento `pergunta_fantasma_pela_lampada`, fechamento da disputa pelo C7 quando permitido. `app/chamados/reconciliador.py:1243–1257,1287–1309,1371–1396`; `app/chamados/models.py:4119–4127` |
| CSF e retratação | Pergunta sem resposta, ancorada, relativa ao mesmo dia/célula, com a lavra e as guardas pertinentes | Retirada do motivo, `motivo_retratado` e trilha de RETRATAÇÃO. `app/chamados/reconciliador.py:609–644`; `app/chamados/models.py:2495–2508,2546–2553` |
| S128 sem credor | Disputa aberta, pai ausente ou fora dos vivos, nenhum destino vivo, pergunta morta pelo C6 e guardas satisfeitas | Via do fato ou `chamado_encerrado`, trilha `fecho_sem_credor`. Fecha a disputa somente pelo C7. `app/chamados/services/disputa_emissao.py:2369–2436` |
| Encerramento explícito pelo admin | Pergunta muda viva escolhida, motivo obrigatório | `admin_decidiu`, ato `SILENCIO`, evento `pergunta_encerrada_pelo_admin`. Admite pergunta sem destino. `app/chamados/views_disputa_admin.py:38–77`; `app/chamados/models.py:2274–2287,2342–2388,2410–2420` |
| Resolver dia | Decisão explícita do admin sobre o fato, sob guarda e com motivo | Encerramento pela porta do ato. Há consulta à competência entregue e encaminhamento pertinente. `app/ponto/services/veredito_celula.py:161–246,262–315`; `app/docs/CORTES.md:664` |

O consumidor dos eventos da célula já chama as portas de absolvição, CSF e lâmpada. `app/chamados/reconciliador.py:1670–1689`

### Matriz do estoque por veredito

As colunas numéricas são os marginais da medida. O cruzamento **veredito × vitalidade × validação × competência** está [nao verificado].

| Veredito | Respondidas | Sem resposta | Tratamento existente, condicionado às respectivas guardas |
|---|---:|---:|---|
| `indefinida` | 209 | 2.857 | Validação humana das vivas respondidas ou lista cadastral C11. `app/chamados/services/validacao.py:705–842`; `app/escala/services/cadastro_realidade.py:535–608` |
| `furo` | 99 | 794 | Validação das respondidas. Para mudas, lâmpada/CSF se houver testemunha de resolução, ou entrega ao admin. `app/chamados/reconciliador.py:609–644,1247–1309` |
| `nunca_bateu` | 0 | 698 | C5. O veredito pertence aos acusadores e não comprova morte da pergunta. `app/escala/models.py:1927–1928`; `app/escala/services/cadastro_realidade.py:140–245` |
| `concorde` | 37 | 5 | As respondidas vivas seguem à validação. Mudas mortas candidatas à absolvição. `app/chamados/juizes.py:1637–1669`; `app/chamados/reconciliador.py:798–862` |
| `discordante` | 3 | 39 | Validação das respostas e decisão do dado pelo dono. `app/escala/services/cadastro_realidade.py:827–841` |
| `fato_sem_previsao` | 3 | 2 | Validação das vivas respondidas. Mudas mortas candidatas à absolvição, além das possíveis assinaturas de cadastro. `app/chamados/reconciliador.py:798–862`; `app/escala/services/cadastro_realidade.py:725–744` |
| `fato_em_ausencia` | 1 | 2 | Ação administrativa sobre o fato ou validação da resposta. `app/chamados/services/tarefa_do_dia.py:376–383` |
| `cobrado` | 0 | 5 | Juiz de vitalidade e prova do fato resolvido. O rótulo sozinho deixa o fecho [nao verificado]. `app/chamados/services/disputa_emissao.py:2369–2436` |
| `sem_celula` | 1 | 3 | Validação pela identidade do fato, se a porta admitir. Absolvição pela célula e prova de lâmpada indisponíveis enquanto faltar sua fonte. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/chamados/reconciliador.py:798–826,1287–1309` |
| **Total** | **353** | **4.405** | Anexo `x_2_medida.txt:7–9` |

As quatro respondidas mortas precisam ser examinadas pela via efetiva e pela testemunha de sua resolução. A igualdade numérica com as quatro validadas não prova que sejam as mesmas perguntas. [nao verificado]

### Grupos sem porta automática demonstrada

- Mudas vivas sem marco próprio comprovado pela lâmpada e sem as condições do CSF. A lâmpada tem ainda a exclusão específica dos motivos de intervalo. `app/chamados/reconciliador.py:609–644,1247–1309`
- Mudas mortas que não satisfazem absolvição nem S128, inclusive quando o pai permanece vivo. `app/chamados/reconciliador.py:798–862`; `app/chamados/services/disputa_emissao.py:2369–2412`
- Perguntas sem célula e sem outra testemunha válida de resolução. `app/chamados/services/tarefa_do_dia.py:248–259`; `app/chamados/reconciliador.py:1287–1309`
- Respondidas vivas cuja âncora, eleição ou opção de tela não torna a validação alcançável. `app/chamados/services/fio.py:260–276,331–386`; `app/colab

[truncado em 20000 de 41319 caracteres]

## 18/12 14:18 · sessao 7de42ce27ad0 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: vermelho 48 | proximo: abrir a fatia de esmeril_espelho | onde: app/ponto/services/esmeril_espelho.py:181

## 1. Censo da catraca

| Universo | Anexo x_1 | Registro da cópia |
|---|---:|---:|
| Fora do motor | 35 | 34 |
| Dentro do motor | 14 | 14 |
| **Total** | **49** | **48** |

Contagem feita pelos ordinais de classe J do próprio `REGISTRO`, conforme o algoritmo que constrói `DIVIDA_DIA_DA_BATIDA`. A diferença de um sítio em relação ao anexo está constatada. A identidade do sítio baixado desde o levantamento de 49 está [nao verificado]. `app/ponto/tests/test_contract_no_batida_date.py:431-445`

A célula `turno/marcos — um juiz por pergunta` permanece declarada vermelha e tem a dívida entre suas exceções. `app/core/contratos_estruturais.py:225-230`

## 2. Autoridade disponível

| Leitor existente | Pergunta que responde |
|---|---|
| `dia_das_batidas` | Mapa das PKs para o dia julgado, com histórico e bordas. `app/ponto/turnos.py:3027-3054` |
| `dias_das_batidas_identificadas` | Recorte por PK de um lote de batidas, inclusive de vários colaboradores. `app/ponto/turnos.py:3057` |
| `dia_do_turno_da_batida` | Uma batida identificada ou uma tentativa `(timestamp, tipo)` ainda sem PK. `app/ponto/turnos.py:3070` |
| `CargaDaJanela.dia_das_batidas` | Mapa que compartilha a carga histórica de turnos do lote. `app/ponto/turnos.py:3380` |

Batida reclamada pertence ao dia do turno. Batida apurável sem turno reclamante pertence ao dia local do instante. Retratada fica fora do universo, salvo reapresentação expressamente solicitada. A chave é a PK. `app/ponto/turnos.py:3027-3101`

**Risco comum de N+1.** Cada chamada isolada ao juiz pode carregar histórico, células, vínculos e DNA. Os leitores em laço devem aproveitar o lote ou o julgamento disponível no ato. `app/ponto/turnos.py:3140-3232`

## 3. Os 34 sítios fora do motor

Cada item abaixo identifica uma ocorrência J, sua pergunta, a alimentação possível, o consumidor e o caso RED proposto. Os REDs são especificações pela regra, com execução [nao verificado]. Para os caminhos classificados como indiretos, a alteração efetiva de dinheiro ou de exportação em produção está [nao verificado].

### API e chamados

01. `app/api/views.py:632` — `api_bater_ponto` — `agora_local.date()` — Dia provisório da saída sem entrada. Tem tentativa, ainda sem PK. O singular aceita `tentativa=(ts_efetivo, tipo)`, chamada que já ocorre em `:628`. Após gravar, o código substitui a data pelo juiz em `:739-747`, antes de criar a disputa em `:760`. Reaproveitar a resposta ou preencher somente no estágio que já possui a PK. **RED:** saída retroativa após meia-noite recebe o dia julgado, sem depender do relógio da recepção. Efeito direto no resultado final atual [nao verificado].

02. `app/api/views_core.py:620` — `api_bater_ponto` — `agora_local.date()` — Gêmeo do 01. Tentativa disponível em `:616`, batida gravada consultada em `:727-735`, consumidor disputa em `:748`. **RED:** mesma saída retroativa pela rota core, com o mesmo contexto da outra API. Reaproveitar o julgamento evita consulta adicional.

03. `app/chamados/juizes.py:174` — `_dia_do_contexto_fraco` — `_dt.datetime.fromisoformat(bruto).date()` — Dia do fato de chamado legado, extraído de texto. `dia_do_fato` já tenta `batida_id` pelo juiz em `:135`, e o lote usa `dias_das_batidas_identificadas` em `:208-210`. Se houver `ultima_batida.id`, há identidade aproveitável, conforme `app/api/views.py:753-757`. Texto sozinho carece de identidade comprovada. Entra nos leitores singular e em lote em `:143` e `:237`, com repercussão possível na cobrança. **RED:** contexto com PK de saída noturna recebe D, contexto exclusivamente textual permanece fraco para decisão de plantio. Consulta deve ser em lote.

04. `app/chamados/juizes.py:283` — `_plantio_na_hora_do_slot` — `_local.date()` — Âncora física de busca da marca plantada quando falta `p.data_evento`. Recebe `PerguntaDisputa`, instante e queryset de plantadas. A PK da batida aparece depois da seleção em `:294`. Consumidor `_decisao_materializacao_de_fato`, `:853`. A pergunta envolve o estado de materialização. **RED:** slot de madrugada com âncora D procura a marca física em D+1, preservando a janela de ±20 minutos. Evitar chamar o juiz para cada candidata. A projeção física é uma pergunta distinta, conforme registro P em `app/ponto/tests/test_contract_no_batida_date.py:197`.

05. `app/chamados/services/desvio_escala.py:65` — `medir_desvio` — `t.date()` — Dia de agrupamento das marcas para medir desvio dos marcos. A consulta descarta a PK em `:61`. Pode conservar os objetos `Batida` e receber mapa em lote. O recuo próprio de madrugada em `:66-67` interfere também no dia. Consumidor `texto_desvio`, `:103-110`, e explicador em `app/chamados/services/explicador.py:201`. **RED:** turno com retorno de intervalo depois da meia-noite reúne as marcas no dia D, mantendo a coordenada horária correta. N+1 especialmente relevante porque `texto_desvio` examina colegas do template.

06. `app/chamados/services/disputa_emissao.py:790` — `_orfao_resolvido_cross_meianoite` — `_tz.localtime(t.entrada.timestamp).date()` — Dia físico da entrada para detectar travessia de meia-noite e suprimir cobrança. Tem `t.entrada.pk` e `t.data_turno`. Consumidor `motivo_fora_da_fabrica`, `:861`. **RED:** um turno fechado que atravessa a meia-noite resolve seu próprio dia D, enquanto uma entrada aberta distinta permanece cobrável. Preservar a comparação física, usando a resposta do turno para identificar o dia do fato. Turnos já carregados em `:783`.

07. `app/chamados/services/disputa_emissao.py:791` — `_orfao_resolvido_cross_meianoite` — `_tz.localtime(t.saida.timestamp).date()` — Dia físico da saída. Tem PK e turno já julgados. Alimenta o mesmo predicado do 06, inclusive a participação indevida possível de D+1 em `:792`. **RED:** saída de D+1 pertencente a D e órfã independente de D+1 coexistem, sem que o par de D absolva a órfã. A troca cega das duas datas pelo mesmo dia julgado faria desaparecer a condição `de != ds`.

08. `app/chamados/services/limbo_folgas.py:36` — `sugerir_folga` — `_tz.localtime(t).date()` — Dias trabalhados para inferir folga semanal. Hoje recebe timestamps via `values_list`, `:37-38`. Conservar as entradas com PK e consultar em lote. Consumidores `aplicar_sugestao`, `:63-70`, e `app/ponto/management/commands/detectar_ausencias.py:237`. **RED:** volta de intervalo após meia-noite em dia de folga pertence à jornada anterior e não aumenta a frequência de trabalho do dia seguinte. A sugestão pode chegar ao cadastro pela aceitação em `:73`.

09. `app/chamados/services/limbo_folgas.py:158` — `semana_muda` — `timestamp__date__gte=ini` — Borda inferior de sete dias corridos sem marca apurável. Consulta de existência, sem PK materializada. Consumidor `pode_calar`, `:167`, chamada por `app/ponto/management/commands/detectar_ausencias.py:770`. **RED:** marca física na primeira madrugada da janela impede declarar sete dias sem comparecimento, inclusive quando pertence ao turno anterior. A pergunta civil está explícita em `:145-158`. Um mapa de jornadas, sozinho, responde outra pergunta.

10. `app/chamados/services/limbo_folgas.py:158` — `semana_muda` — `timestamp__date__lte=data` — Borda superior da mesma guarda. **RED:** marca que ocorre fisicamente na última data conta como comparecimento, marca no dia seguinte fica fora. A guarda interfere na cobrança, conforme `:161-170`. Evitar transformar o `exists()` em julgamento por marca de toda a semana.

11. `app/chamados/services/materializacao.py:454` — `_plantio_preenche_furo_na_data` — `loc.date()` — Seleção da célula para plantio sem pergunta. Tem apenas instante, sem tipo ou PK. O ramo normal lê a célula dona ou `_dia_do_plantio` em `:455-461`. Os três chamadores encontrados passam `pergunta=p`, em `:236`, `:1032`, `:1607`. **RED:** célula D+1 sem furo e célula D com furo não permitem absolvição genérica pela véspera. O corte preserva expressamente o dia civil do plantio sem pergunta, `app/docs/CORTES.md:599`. A ancoragem de pergunta sem dia forte está protegida pelo corte posterior `app/docs/CORTES.md:690`.

### Escala e folha

12. `app/escala/utils.py:188` — `_eh_abertura` — `dt_local.date()` — Dia cujos marcos decidem se a entrada é abertura ou retorno. O chamador tem a batida em `t.entrada`, `app/ponto/management/commands/reconciliar_fantasmas.py:105`. Pode transmitir `t.data_turno`, já julgado, sem nova consulta. Consumidor `_completude`, chamado em `:192`. **RED:** entrada após 00h reclamada pelo turno D usa os marcos de D, mesmo com configuração diferente em D+1. A presença do comando no cron está em `app/config/crons.py:427`.

13. `app/escala/utils.py:1965` — `montar_grade_prevista_periodo_por_turno` — `locs[_k][0].date()` — Destino da sobra ainda não consumida pela grade. Tem objeto e PK em `locs[_k][3]`, conforme `:1454`. Já dispõe de `_turnos_pre`, `:1604-1607`, e de `CargaDaJanela`, `:1583-1587`. A sobra alimenta órfãs, cobertura de ausência e a ata que será lavrada, `:1966-1998`. **RED:** uma sobra reclamada por turno D aparece em D, e uma sobra genuinamente sem turno aparece no dia físico. Risco de dependência circular se o julgamento for solicitado novamente sobre uma ata que a própria montagem ainda está construindo, `:2011-2038`. Aproveitar o julgamento da montagem.

14. `app/folha/export.py:518` — `dias_ferias_com_batida` — `_tz.localdate(b.timestamp)` — Presença física dentro do período de férias. Tem PK. O código já obtém separadamente os dias de turno em `:525-528`. Consumidor direto do **gate TXT**, `:1000-1009`. **RED:** férias iniciam em D+1, saída física em D+1 pertence a D, e a retenção conserva a evidência de marca dentro das férias junto ao dia de turno correto. A distinção está contemplada em `app/folha/tests/test_os6_fio_unico_sem_banco.py:357-401`. Trocar a data física pela jornada altera o critério da retenção.

### Calculador e comandos

15. `app/ponto/calculador/nucleo.py:141` — `minutos_do_oraculo` — `_e.date()` — Dia do segmento quando o par chega sem terceiro elemento. Recebe instante ou tupla, sem PK. O contrato aceita o dia julgado no terceiro elemento, `:135-141`. Consumidores `app/ponto/calculador/alimentacao.py:518-522` e `app/ponto/calculador/periodo.py:350`. Afeta agrupamento de minutos e rubricas. **RED:** dois segmentos do mesmo turno, segundo iniciado após meia-noite, somam no mesmo D. O núcleo é puro e deve receber a atribuição pronta, conforme `:128-132`.

16. `app/ponto/calculador/nucleo.py:241` — `minutos_do_oraculo` — `tu[0].date()` — Dia do agrupamento contrafactual sem pares fornecidos. Recebe somente instantes. `app/ponto/management/commands/e6_oraculo.py:152-153` fornece essa lista sem PK. **RED:** turno aberto e turno independente após a meia-noite conservam as ocorrências e os minutos conforme a regra, com identidade de jornada fornecida pela origem quando disponível. Há proteção específica da independência do oráculo em `nucleo.py:181-185`. Importar o julgador ORM dentro do núcleo introduziria dependência e consulta incompatíveis com sua pureza.

17. `app/ponto/janelas.py:96` — `competencia_fechada` — `_tz.localtime(timestamp).date()` — Competência física do instante. O código considera também `data_turno`, quando distinta, em `:98-101`. Chamadores `app/ponto/registro_batida.py:208`, `app/ponto/services/flip_batida.py:43` e `app/chamados/services/materializacao.py:948`. **RED:** turno do último dia da competência termina na primeira madrugada da próxima, preservando a guarda das duas competências quando aplicável. A PK ou o dia julgado pode vir do chamador. A conversão civil é necessária à comparação de duas fronteiras.

18. `app/ponto/management/commands/diff_calculador.py:244` — `Command.handle._dia_do` — `_l.date()` — Dia do período comparado no DIFF quando falta atribuição. O resultado já contém mapa por `id(p)` em `:214-225`; o chamador imediato tem `p` em `:247-250`. **RED:** período iniciado depois da meia-noite é comparado no dia do mapa, inclusive quando o horário poderia coincidir com outro registro. Consumidor soma rubricas em `:253-268`. Sem necessidade de consulta ORM ao juiz por período.

19. `app/ponto/management/commands/e6_piso_autopsia.py:91` — `Command.handle` — `tu[0].date()` — Dia dos minutos do instrumento de autópsia. A origem descaracteriza as batidas em timestamps em `:73-76`. Pode conservar PKs e consultar o lote. Consumidor `bat_dia` em `:92-96` e laudo em `:118-126`. **RED:** blocos fechados de D e D+1 saem nos dias julgados, mantendo os minutos calculados pelo instrumento. Efeito direto em dinheiro [nao verificado].

20. `app/ponto/management/commands/emitir_furo_retroativo.py:71` — `Command.handle` — `_tz.localdate(_p.timestamp)` — Piso de adesão. Tem PK da primeira batida. Já consulta o mapa para contar marcas de D na janela em `:52`. Pode aproveitar o mapa quando este abranger a PK da primeira marca. Consumidor `classificar_dia`, `:99-109`, emissão retroativa. **RED:** primeira marca após meia-noite reclamada por D faz o piso corresponder a D. Achado adicional, a seleção em `:70` inclui retratadas, ao contrário da L-025 (`app/docs/LEIS.md:76`). Essa diferença deve ser tratada explicitamente, sem misturá-la silenciosamente à troca do dia.

21. `app/ponto/management/commands/marcar_abandono_provisorio.py:56` — `Command.handle` — `timezone.localtime(ult_e.timestamp).date()` — Dia inicial do turno aberto que ancora as faltas posteriores. Tem PK e o turno `_abertos[-1]`, `:46-50`. Consumidor criação de ausência para D+1 até ontem, `:69-81`. **RED:** entrada física após 00h pertencente a D gera a sequência de datas a partir do dia do turno, conservando o limite de 72 horas baseado no instante real. Pode ler `t.data_turno` sem recarregar.

22. `app/ponto/management/commands/reconciliar_grade.py:90` — `Command.handle` — `timezone.localtime(row['p']).date()` — Piso de adesão obtido por `Min('timestamp')`. A PK se perde na agregação em `:88`. Pode selecionar a primeira marca identificada por colaborador em lote. Consumidor `PRE_ADOCAO`, `:132-135`, reconciliação da grade. **RED:** primeira entrada de madrugada reclamada pela véspera faz a grade considerar o dia julgado. A seleção crua de marcas e o universo apurável precisam de conferência pela L-025, `app/docs/LEIS.md:76`. N+1 de frota se a primeira PK ou o juiz forem buscados individualmente.

23. `app/ponto/management/commands/supra_juiz.py:121` — `Command.handle` — `_tz.localdate(_p.timestamp)` — Piso de adesão. Tem PK, `:118`, e mapa anteriormente consultado, `:100`. Consumidor `classificar_dia` em `:192`. **RED:** a primeira marca atribuída à véspera dá o mesmo piso que a adesão do cartório. A consulta crua, assim como no 20, exige conferir retratadas pela L-025. Aproveitar carga por colaborador.

### Serviços de ponto

24. `app/ponto/propositor.py:364` — `dia_posicional_completo` — `_tzp.localdate(b.timestamp)` — Seleção de marcas pertencentes ao dia examinado para completude posicional. Tem PK e carga de dias vizinhos em `:359-364`. Consumidor `turnos_abertos_de`, `app/chamados/reconciliador.py:113-114`. **RED:** marcas reclamadas por D entram na completude de D mesmo após meia-noite, e marcas de um turno independente ficam fora. Risco de consulta por turno, pois o chamador usa `all(...)` sobre os turnos.

25. `app/ponto/services/cartorio.py:1419` — `_julgar_colab_corpo` — `_tz.localdate(_p.timestamp)` — Piso de adesão da primeira batida viva. Tem PK, `:1417-1418`. Consumidor classificação e lavra da célula em `:1726`. **RED:** primeira marca de madrugada reclamada pela véspera dá o piso D e a ausência de batidas vivas continua levando ao ramo próprio de adesão, `:1425`. Usar a carga histórica do ato, preservando a impressão e os julgamentos do cartório.

26. `app/ponto/services/credito_parcial.py:77` — `dia_do_periodo` — `timezone.localtime(p.entrada).date()` — Dia de débito de atraso para crédito de ausência parcial. Recebe período, sem PK. O chamador dispõe de `resultado.dia_da_jornada`, mas atualmente passa apenas `resultado.periodos`, `app/ponto/services/fechamento.py:1265`. **Dinheiro direto:** crédito utilizado reduz `fechamento.horas_atraso`, `:1267-1268`. **RED:** crédito de D abate atraso do segmento de D iniciado após meia-noite, sem consumir crédito de D+1. Transmitir o mapa existente elimina consultas por período.

27. `app/ponto/services/dia_pago.py:132` — `_dia_de` — `timezone.localtime(p.entrada).date()` — Dia de rubrica do período quando falta o mapa. Recebe período sem PK. Já lê `mapa[id(p)]` em `:127-131`. Consumidores `lavrar`, `:198`, `:250`, `:262`, `:276`, e **gate/testemunha TXT** em `app/folha/porta_export.py:108` e `:346`. **RED:** período após meia-noite atribuído a D conserva todas as rubricas na linha D, inclusive folga e feriado. A origem de um período antigo sem mapa precisa ser demonstrada, e a PK nesses casos está [nao verificado]. Usar o mapa sem query adicional.

28. `app/ponto/services/esmeril_espelho.py:181` — `assinaturas_do_colab` — `timezone.localtime(p.entrada).date()` — Dia de ocorrência A1, atraso ou antecipada maior que 180 minutos. Tem resultado do motor em `:175-176`, com mapa por `id(p)`. Consumidor A1 em `:183-184` e `anomalias_do_colab`, `:206`. **RED:** três períodos iniciados em madrugadas referentes a três jornadas anteriores aparecem nos três dias julgados em A1. Diagnóstico, sem consulta adicional.

29. `app/ponto/services/esmeril_espelho.py:188` — `assinaturas_do_colab` — `timezone.localtime(p.entrada).date()` — Dia de ocorrência A6, repetição de HE. Mesmo resultado e identidade do período. Consumidor A6 em `:189-191`, API em `app/api/views_mensageria.py:1825`. **RED:** três ocorrências de HE aparecem nas jornadas respectivas, inclusive a cauda após meia-noite, conservando os minutos. Sem consulta adicional.

30. `app/ponto/services/fechamento.py:253` — `apurar_por_fatia` — `_data_local(b.timestamp)` — Alimentação física da fatia e seleção por vigência. Tem objetos e PKs. A projeção participa tanto do pad quanto do filtro de dias donos em `:384-397`. Consumidores fechamento em `:991` e espelho em `app/ponto/services/espelho.py:1221`. **Dinheiro e competência. RED:** dois vínculos sucessivos, par de D que fecha em D+1 e par independente de D+1, cada qual apurado uma vez. Preservar carga física para o julgamento, distinguindo-a da atribuição de jornada. Consultar o histórico por batida ou por fatia é risco de N+1 e de respostas diferentes nas fronteiras.

31. `app/ponto/services/fechamento.py:1031` — `recalcular_fechamento_mes` — `timezone.localtime(b.timestamp).date()` — Dia com marca que ficou fora da cobertura de qualquer fatia. Tem PK. Consumidor `_dias_orfaos`, `:1033-1034`, que aciona apuração complementar. **Dinheiro direto. RED:** saída após a meia-noite de turno já coberto por D não cria um falso dia órfão em D+1. Um dia efetivamente sem vínculo continua identificável. Usar mapa em lote antes da seleção.

32. `app/ponto/services/fechamento.py:1077` — `recalcular_fechamento_mes` — `timezone.localtime(_p_orf.entrada).date()` — Dia do período na apuração complementar. Tem período, e o resultado `_r_orfa` disponível em `:1066`. **Dinheiro direto:** alimenta `_orfaos_por_dia` e `_min_orfaos`, `:1078-1081`. **RED:** dois segmentos pertencentes a D somam somente ao dia órfão D, sem duplicar horas de dias vizinhos já cobertos. Ler `_r_orfa.dia_da_jornada[id(_p_orf)]`, evitando consultas adicionais.

33. `app/ponto/services/fechamento.py:1958` — `_so_a_data` — `timezone.localtime(quando).date()` — Normalização civil de datetime aware, usada também em eventos com dias de turno próprios. Recebe instante ou data. `competencias_do_fato` consome em `:1984-1989`; `recalcular_na_revisao` reúne explicitamente o dia físico e os dias do fato em `:2355`. **RED:** saída de madrugada na fronteira da competência conserva as duas competências da revisão. A PK e os dias julgados já chegam pelos chamadores de revisão, `app/ponto/registro_batida.py:413-420`.

34. `app/ponto/servic

[truncado em 20000 de 39096 caracteres]

## 18/12 14:17 · sessao 3d2c850298ab · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Construção c72 entregue, com as decisões D12–D17 implementadas.

O [r.md](</home/ronald/wt-codex-intervalo-pre-assinalado-contrato-135652/app/r.md:1>) contém os sete REDs esperados, os sete mutantes em diff e o saldo de produção contra a main.

A sintaxe dos cinco arquivos e o contexto dos mutantes foram conferidos. Execução dos testes e certificação pelo Code permanecem [nao verificado]. [nao verificado]

Perguntas de lei: 0, conforme o brief.

## 18/12 14:16 · sessao 8397c63791ca · O317 · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: REDESENHAR a composicao dos efeitos na origem | onde: app/ponto/services/fechamento.py:636

O LAÇO está caracterizado. Os dois verificadores apontam `fechamento.py`, e os bloqueios subiram de 2 para 3. A condição da PARADA 3(c) foi satisfeita. `x_2_verif_b11.md:1`, `x_1_verif_f5.md:1`, `CLAUDE.md:211-220`.

## 1. PRONTO da O317

O registro atualizado de 18/12 estabelece literalmente **“uma lavra por pessoa e competencia em todos os caminhos”**. A fatia 1/2, exportada, consta como pousada. A fatia 2/2 abrange a aberta e a lavra da célula, incluindo a recuperação de grade incompleta e as alterações de ausência ou CCT entre callbacks. `x_6_backlog.txt:1`.

O BACKLOG da cópia ainda contém a formulação anterior, centrada no `materializar_passivo_validado --apply`. `app/docs/BACKLOG.md:1809`.

**O que a candidata já entrega pelo código:**

- Publicação da cobertura condicionada à grade completa, à diária motor e ao sucesso do oráculo aplicável. `app/ponto/services/fechamento.py:1777-1798`.
- Identificação da lavra por empresa, colaborador e competência, com tratamento de savepoints revertidos. `app/ponto/services/fechamento.py:1054`, `app/ponto/services/efeito_mensal.py:83-113`.
- Conferência da cobertura depois dos vetos da GUARDA. `app/ponto/services/fechamento.py:1345-1353`.
- Testes específicos para grade incompleta, ausência e CCT alteradas entre efeitos. `app/chamados/tests/test_o317_b1_lavra_unica.py:903-921,1061-1130`.

A execução independente desses testes e o cumprimento universal do PRONTO estão [nao verificado]. [nao verificado]

**O diff excede o PRONTO em dois pontos:** altera o contrato de baixa financeira do consumidor durável entre atos independentes e acrescenta atomicidade integral ao comando de correção retroativa. A exigência adicional de rollback integral está explícita no D12. `app/chamados/reconciliador.py:1652-1663`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165`, `app/chamados/tests/test_o317_b1_lavra_unica.py:1617-1654`.

## 2. A fotografia tem fim demonstrável?

**Duas voltas documentadas encontraram omissões de insumos.**

| Volta | Insumos omitidos |
|---|---|
| b11 | Ausência e CCT. A prova comparava somente janela e feriados. `x_2_verif_b11.md:1` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1061-1130` |
| f5 | Recusas de HE revogadas e certeza histórica da escala, A2/A8. `app/ponto/services/fechamento.py:700,754-755` · `app/ponto/motor_calculo_v2.py:1585-1589` · `app/ponto/calculador/regras.py:398-431` |

A f5 também registra correções da seleção de batidas e do catálogo efetivo. São outras divergências da fotografia em relação aos leitores financeiros, com testemunhas próprias. `app/chamados/tests/test_o317_b1_lavra_unica.py:1508-1561`.

A fotografia mantém uma relação manual de autoridades independente dos carregamentos do motor. O D11 chega a exigir que a fotografia permaneça igual depois da inserção de histórico distante, embora a certeza da escala consulte o histórico completo. `app/ponto/services/fechamento.py:636-717`, `app/chamados/tests/test_o317_b1_lavra_unica.py:1488-1506`, `app/escala/services/escala_certa.py:38-51`, `app/ponto/turnos.py:3158-3225`.

**A completude dessa lista está [nao verificado].**

### Sinais que já existem

| Sinal | Alcance comprovado |
|---|---|
| `EfeitoMensalDeUmDia` | Declara colaborador e dia. O E4B já sabe reconhecer e consumir esse efeito. `app/ponto/services/efeito_mensal.py:12-18`, `app/chamados/services/foto_e4b.py:69-95` |
| Transação | Identifica os registros sobreviventes ao rollback. `app/ponto/services/efeito_mensal.py:43-65,105-113` |
| `EventoCelula` | Identifica o fato da célula e sua baixa financeira. `app/escala/models.py:2006-2030` |
| `derivado_em` | Marca a projeção mensal invalidada em determinadas portas. A invalidação pode falhar e ser absorvida. `app/ponto/services/fechamento.py:2256-2311` |

Esses sinais permitem **agrupar solicitações antes da lavra**, dentro de uma fronteira causal comprovada. O mesmo ato, distribuído entre callbacks e commits, pode alterar a própria ata. O R36/R37 exige duas lavras justamente nessa situação. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`.

Um carimbo existente que certifique universalmente a estabilidade dos insumos entre transações está [nao verificado].

## 3. Classificação dos bloqueios e menor cura

### B1 — PRONTO não cumprido, com risco introduzido pela supressão

A candidata pode dispensar uma lavra necessária porque sua fotografia desconhece autoridades financeiras efetivamente consultadas. Isso mantém o bloqueio pelo PRINCÍPIO, independentemente da reprodução de prejuízo financeiro em produção, que está [nao verificado]. `CLAUDE.md:162-170`, `app/ponto/services/fechamento.py:700,739-755`.

A menor correção pontual seria compartilhar a carga de HE do motor e a resposta efetiva do juiz da escala. `app/ponto/motor_calculo_v2.py:1585-1589`, `app/escala/services/escala_certa.py:38-51`.

A cura estrutural escolhida é reunir as demandas pela chave da competência antes da execução do escritor, aproveitando a declaração de efeitos já existente. A composição precisa respeitar os efeitos síncronos obrigatórios, a REGEN e os fatos posteriores. `app/ponto/services/efeito_mensal.py:12-18`, `app/ponto/services/fechamento.py:2438-2517`, `app/ponto/portas/celula.py:1503-1553`, `app/docs/LEIS.md:59,65`.

### B2 — Regressão criada pela volta

A candidata transforma uma grade incompleta ou uma recusa de procedência do oráculo em motivo para repetir uma lavra cuja escrita financeira já aconteceu. `app/chamados/reconciliador.py:1652-1663`, `app/ponto/services/fechamento.py:1761-1798`.

**Menor cura:** restaurar no consumidor independente a condição `if lavrados or veto == 'competencia_entregue'`. Preservar a comprovação de cobertura dos pedidos originados no mesmo ato. `app/chamados/reconciliador.py:1652-1663`, `app/ponto/portas/celula.py:1540-1553`.

A main volta a baixar o pedido segundo o contrato anterior. A insuficiência antiga desse contrato quanto à grade permanece saldo identificado pela b11. A alteração pode ser retirada sem abandonar o PRONTO da lavra única. `x_3_producao.diff:1-24`, `app/docs/BACKLOG.md:1809`, `x_6_backlog.txt:1`.

### B3 — Regressão criada pela volta

O novo atomic retém a trava do vínculo durante a aquisição posterior de Empresa e Colaborador, invertendo a ordem do Plano de Folgas. Também permite que um push já emitido sobreviva ao rollback da correção. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165,212-248`, `app/ponto/portas/celula.py:269-281`, `app/escala/views_plano_folgas.py:115-124`, `app/ponto/management/commands/detectar_ausencias.py:790-799`.

**Menor cura:** retirar o atomic externo acrescentado ao comando e restaurar as fronteiras transacionais anteriores. Se o agrupamento integral do comando exigir atomicidade, sua entrada deve adquirir as travas na ordem Empresa → Colaborador → Vínculo e condicionar o push ao commit. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165-166`, `app/escala/views_plano_folgas.py:115-124`.

A contagem de uma lavra por competência nesse comando continua sendo obrigação de certificação. Seu cumprimento após retirar o atomic está [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:1617-1654`.

## 4. REDs do redesenho

Pela L-110 e pela L-114, os casos devem certificar a regra financeira e a contagem de escrituras pelas portas operacionais. `app/docs/LEIS.md:138,159`.

| Caso RED | Exigência |
|---|---|
| Passivo aberto e exportado, incluindo competência vizinha | Uma lavra mensal e diária por chave, retrato preservado e pedido vizinho entregue. `app/chamados/tests/test_o317_b1_lavra_unica.py:139-238,755-765` |
| Grade ou diária falha na primeira tentativa | Recuperação efetiva na seguinte, sem supressão prematura. `app/chamados/tests/test_o317_b1_lavra_unica.py:767-784,903-921` |
| HE revogada e histórico altera A2/A8 | Rubrica conforme a autoridade financeira, mesmo com fotografia local igual. `app/ponto/motor_calculo_v2.py:1585-1589,1652`, `app/ponto/calculador/regras.py:398-431` |
| Ausência, CCT ou ata mudam entre efeitos | Lavra posterior incorpora o fato novo. Julgamento adiado que conserva os insumos exige uma única lavra, testemunha R37 ainda faltante. `app/chamados/tests/test_o317_b1_lavra_unica.py:1061-1130,1226-1255` |
| Consumidor durável independente | Baixa anterior preservada diante de grade incompleta ou recusa de procedência. Falha financeira efetiva mantém possibilidade de recuperação. `app/chamados/reconciliador.py:1645-1664` |
| Correção retroativa concorrente com Plano de Folgas | Ausência de inversão de travas, contagem correta das lavras e nenhum push correspondente a alteração revertida. `app/escala/views_plano_folgas.py:115-124`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:240-248` |

Execução dos novos REDs [nao verificado].

### Cruzamento com INTERVALO-PRE-ASSINALADO-CONTRATO

As obras compartilham o escritor que materializa a intrajornada indenizada e a grade. `app/ponto/services/fechamento.py:1487,1502-1538`.

O redesenho da O317 deve permitir que a INTERVALO altere sua regra financeira sem exigir manutenção de uma segunda relação manual de insumos. O RED combinado deve conferir a pré-assinalação pela L-031/L-032 e a lavra única. Também deve incluir o corte do turno de até quatro horas sem pausa batida nem horário cadastrado. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`.

A ORDEM VIVA coloca O317 antes de INTERVALO. O conflito textual entre as candidatas está [nao verificado]. `app/docs/BACKLOG.md:9,2010,2903`.

## 5. Decisão pela lei viva

**REDESENHAR**, retirando as ampliações responsáveis por B2 e B3 e preservando o PRONTO integral da fatia 2/2. A redução apenas à exportada repetiria a fatia já pousada e deixaria a aberta e a célula por entregar. `x_6_backlog.txt:1`, `CLAUDE.md:162-180`.

A medida exigida pelo corte LACO-MEDE-IMPACTO continua pendente. O laço anterior mediu 43 colaboradores expostos e 0,34 minuto de motor em leitura. Colaboradores efetivamente afetados e minutos de folha exportada errados estão [nao verificado]. Portanto, não está demonstrada a condição para reduzir pelo limite de impacto. `x_4_laco_b1.md:7`, `app/docs/CORTES.md:706`.

O rumo técnico está decidido. A medida de impacto deve preceder sua execução, conforme esse corte. A L-001, a L-007 e o PRINCÍPIO já respondem à questão de desenho. `app/docs/LEIS.md:59,65`, `CLAUDE.md:162-180,195-220`.

**DECIDIDO PELA LEI L-001, L-007 e CLAUDE.md PRINCIPIO, PARADA 3(c): REDESENHAR | contestavel**.

## 18/12 14:15 · sessao 3a30bbf4b61b · - · - · origem=Ronald (tmux)

**B1 — Entrega do PRONTO ainda incompleta.** A fotografia enumera os insumos separadamente da carga financeira. Duas voltas documentadas apresentam omissões: b11, com ausência e CCT, e f5, com recusa de HE revogada e certeza histórica da escala. A suficiência dessa enumeração permanece [nao verificado]. `app/ponto/services/fechamento.py:663-717,741-755` · `app/ponto/motor_calculo_v2.py:1585-1589,1637-1654` · `app/ponto/calculador/regras.py:398-431`

A menor correção local seria compartilhar a consulta financeira de HE e a resposta efetiva do juiz da escala. A L-097 já determina expressamente a união das decisões vigentes com as recusas do sistema. `app/docs/LEIS.md:117` · `app/escala/services/escala_certa.py:38-51`

Existem sinais para **redesenhar a composição dos efeitos**:

- `EfeitoMensalDeUmDia` declara colaborador e dia. O E4B já reconhece esse efeito e consegue consumi-lo dentro do ato, validando a competência. `app/ponto/services/efeito_mensal.py:12-18` · `app/chamados/services/foto_e4b.py:69-95` · `app/ponto/services/fechamento.py:2523-2542`
- A fila transacional registra sobrevivência ao rollback. A identidade do ato continua válida mesmo com mutações intermediárias, como demonstra R36/R37, que exige duas lavras quando a ata muda. `app/ponto/services/efeito_mensal.py:43-65,83-113` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1226-1255`
- `derivado_em` já expressa invalidação da projeção, mas sua atualização pode falhar e a edição de CCT grava diretamente o sindicato. Um carimbo universal dos insumos permanece [nao verificado]. `app/ponto/services/fechamento.py:2256-2277,2294-2311` · `app/core/views_config.py:305-324`

**REDESENHAR** o agrupamento das solicitações na origem, antes da lavra definitiva, usando a identidade dos efeitos sobreviventes e a chave da competência. A equivalência entre estados de transações distintas permanece [nao verificado]. `app/ponto/services/fechamento.py:2438-2448,2474-2495`

REDs exigidos pela regra incluem HE revogada com alteração da rubrica financeira, mudança histórica de A2/A8 com foto local conservada, julgamento adiado que mantém a ata, falha transitória de grade e alterações de CCT ou ausência entre efeitos. Execução e ocorrência em produção [nao verificado]. `app/chamados/tests/test_o317_b1_lavra_unica.py:903-921,1061-1130,1167-1185,1226-1255,1488-1506`

## 18/12 14:15 · sessao 91235329b61c · - · - · origem=Ronald (tmux)

**REDESENHAR**, pela L-001, L-007 e MENOS-E-MAIS. O PRONTO exige uma lavra por pessoa e competência em todos os caminhos, conforme o registro atualizado fornecido (`x_6_backlog.txt:1`). A fotografia manual já falhou em sucessivas voltas. A menor cura estrutural é reunir as demandas do ato na origem, antes da lavra, preservando o escritor canônico e as obrigações duráveis. `app/docs/LEIS.md:59,65` · `CLAUDE.md:175-180`.

- O bloqueio por regressão e PRONTO incompleto decorre de `CLAUDE.md:162-170`.
- O laço está caracterizado pela regra de `CLAUDE.md:211-220`.
- A redução por impacto inferior a dez colaboradores exige medição efetiva e ausência de dinheiro exportado errado. Os 43 expostos de x_4 não demonstram quantos foram efetivamente afetados. Impacto atual [nao verificado]. `app/docs/CORTES.md:706`.
- O carimbo `derivado_em` já indica projeção invalidada, porém sua cobertura universal permanece [nao verificado]. `app/ponto/services/fechamento.py:2255-2274,2295-2314,2325`.
- `EventoCelula` possui autoria e baixa financeira, mas representa o fato da célula. O modelo documenta o risco de perder fato novo mediante deduplicação indevida. `app/escala/models.py:2006-2030`.
- INTERVALO cruza o mesmo escritor, que materializa intrajornada e grade. A obra deve respeitar L-031/L-032 e o corte dos turnos de até quatro horas, com RED combinado pela regra e coordenação conforme a ordem vigente. `app/ponto/services/fechamento.py:1487,1502-1538` · `app/docs/LEIS.md:79-82` · `app/docs/CORTES.md:708` · `app/docs/BACKLOG.md:2010,2903`.

A cópia contém o registro anterior da O317 em `app/docs/BACKLOG.md:1809`. A ampliação de 18/12 consta do anexo x_6. A identidade independente da versão Git está [nao verificado].

DECIDIDO PELA LEI L-001, L-007 e CLAUDE.md PRINCIPIO: REDESENHAR | contestavel

## 18/12 14:14 · sessao 0900282e4dab · - · - · origem=Ronald (tmux)

**B2 — regressão da volta.** A grade incompleta e a recusa de procedência do oráculo anteriormente podiam resultar em baixa pelo contador de lavras. Agora exigem uma chave em `lavras_completas`, gerando novas tentativas em atos independentes. Restaurar a condição anterior no consumidor durável, preservando a comprovação de cobertura para pedidos do mesmo ato. A insuficiência anterior da grade permanece saldo. `app/chamados/reconciliador.py:1645-1664` · `app/ponto/services/fechamento.py:1577-1588,1761-1798` · `x_2_verif_b11.md:1` (FILA 2).

RED pela fila real com grade indisponível ou recusa de procedência persistente, verificando baixa e ausência de novas lavras. Controles de veto definitivo, transitório, falha da diária motor e falha técnica do oráculo. O R12 já exercita esta última, que continuaria propagando exceção mesmo restaurando a condição anterior. `app/chamados/tests/test_o317_b1_lavra_unica.py:565-608` · `app/ponto/services/fechamento.py:1715-1719,1772-1774,1799-1800`

**B3 — regressão da volta.** O atomic externo retém a trava do vínculo durante a aquisição posterior de Empresa e Colaborador, invertendo a ordem do Plano de Folgas. Também amplia a janela de rollback depois de envio de push irreversível. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165-166,212-245` · `app/colaboradores/services/vinculo.py:1012-1019` · `app/ponto/portas/celula.py:269-281` · `app/escala/views_plano_folgas.py:115-124` · `app/ponto/management/commands/detectar_ausencias.py:790-799`

Retirar o atomic acrescentado restaura as fronteiras anteriores. O rollback integral exigido pelo D12 excede o PRONTO escrito. A contagem de lavras do comando precisa continuar certificada, sobretudo se a definição de ato abranger commits sucessivos. `x_6_backlog.txt:1` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1617-1654`

Se a atomicidade integral for indispensável ao desenho, a cura exige aquisição na ordem Empresa–Colaborador–Vínculo antes das escritas e envio de push após commit. RED concorrente pelo comando e POST do Plano, com exceção injetada entre julgamento e regeneração futura. Ocorrência em produção [nao verificado]. [nao verificado]

**DECIDIDO PELA LEI CLAUDE.md LEI-AKITA 1, 7, 9 e PRINCIPIO, PARADA 3(c): REDESENHAR | contestavel.** Reduzir os deltas B2/B3 restaura contratos anteriores, mas a obrigação da aberta, inclusive mudança dos insumos entre callbacks, permanece. `CLAUDE.md:11-12,26-29,162-179,212-220` · `app/docs/LEIS.md:115-116,159` · `x_6_backlog.txt:1`.

## 18/12 14:14 · sessao 93cc90c16ff0 · - · - · origem=Ronald (tmux)

**5. Pai e disputa**

O fechamento de `DisputaSupervisao.fechada_em` tem uma única porta persistente, `DisputaSupervisao.fechar`. As portas `reabrir_admin` e `reabrir_sistema` devolvem o campo a `None`. O status do chamado tem outro escritor, `_gravar_estado`. O selo estrutural cobre atribuição direta, ORM, `bulk_update`, `setattr` e SQL cru. Nenhuma escrita externa foi encontrada na busca. Execução dos selos [nao verificado]. `app/chamados/models.py:233–261,2389–2407,2655–2689`, `app/chamados/tests/test_selo_status_so_pelas_portas.py:1–54,340–368,411–464`

Existem dois juízes. C7 exige ausência de viva C6 e ausência de resposta sem veredito. O chamado consulta o motor, a premissa, a conversa e as perguntas ancoradas. As duas transições são sincronizadas por signals best-effort. Disputa fechada pode deixar o pai aberto se `reconciliar` recusar ou falhar. Pai encerrado pode deixar disputa aberta se S128 encontrar pergunta viva ou C7 recusar. `app/chamados/models.py:695–751,2137–2146`, `app/chamados/signals.py:20–55,91–128`, `app/chamados/services/disputa_emissao.py:2360–2436`

**Ressalva dos 44:** `chamado_pai_da_defesa_1` devolve `None` para pai inexistente e também para pai já encerrado. A sonda agrupou ambos em `sem_pai`. Número efetivo de pais resolvidos e causa histórica do desacoplamento [nao verificado]. `app/chamados/services/disputa_emissao.py:2223–2228`, dado x_2/x_3.

**6. Leitores e dinheiro**

- O fio ancora a pergunta no destino e usa o pai quando falta destino. O app entrega o FK nulo no item e admite fallback para o pai no cabeçalho. A ampliação da janela de chamados do colaborador considera destinos existentes. `app/chamados/services/fio.py:98–118,298–350`, `app/api/views.py:2535,2564–2578`, `app/chamados/services/janela_colab.py:53–73`.
- Disputa aberta alimenta contador do fio, LED, relatórios e banner do espelho web/app. O motor do espelho continua calculando. PDF e determinadas ações POST consultam a disputa e podem recusar. `app/chamados/views.py:937–947`, `app/colaboradores/painel_cell.py:31–32,68`, `app/chamados/relatorios_disputa.py:48–50`, `app/ponto/views.py:142–162,196–223`, `app/api/views.py:1317–1344,1651–1653`, `app/relatorios/pdf_espelho.py:820–830,851`, `app/colaboradores/mixins.py:292–315`.
- O vigia soma o universo `perguntas_orfas_reatavies` e imprime a medida a cada 15 minutos. O número não entra na soma que dispara `ALARME`. Nenhum leitor posterior desse número foi encontrado no código de `bin` ou da aplicação. Consumidores externos [nao verificado]. `app/chamados/reconciliador.py:1842–1864`, `app/chamados/management/commands/reconciliar_chamados.py:113–114,132–142`, `app/config/crons.py:430`.
- I8/I8o têm outro universo, definido por C6, situação ativa e motivos atendíveis. I7 cobre pai ausente/cancelado. I21 cobre resposta invisível sem destino nem pai vivos. F2 cobre pergunta viva em disputa fechada. `app/chamados/management/commands/auditar_invariantes_chamados.py:814–875,1612–1618,1799–1804`.
- A folha decide retenção pela célula, vínculo e protestos. A prévia lê respostas e a lista Fora da Folha lê o dono e a porta do dia para orientar a ação. O efeito financeiro decorre da validação humana, materialização da batida e recálculo por evento. `app/folha/export.py:1096–1102,1356–1394,1422–1492`, `app/folha/previa.py:66–95,148–156`, `app/folha/fora_da_folha.py:60–127`, `app/chamados/services/validacao.py:777–842`, `app/chamados/services/materializacao.py:1703–1713`, `app/ponto/registro_batida.py:210–240,267–278`, `app/ponto/services/fechamento.py:2210–2289`.
- O universo medido admite competência entregue. Sua quantidade efetiva está [nao verificado], pois a sonda não cruza empresa, janela da competência e TXT vigente. O alcance C do reconciliador exclui entregue/trancada. A validação consulta K6 para as metades do intervalo. O fechamento tem guarda expressa para 09/2026 nas empresas exportadas. `app/chamados/services/vigia_fio.py:839–863`, `app/chamados/reconciliador.py:906–947`, `app/chamados/services/materializacao.py:876–956`, `app/ponto/services/fechamento.py:30–53,773–805,854–857,1932–1943`.

A L-051 atualmente tem a implementação que faltava na auditoria documental de outubro. A tranca retira a pergunta por leitura do C6, encerra chamado e disputa pelas suas portas e envia resposta sem veredito à Pauta DP. O próprio serviço declara vazia a coleção de perguntas a carimbar. `app/docs/LEIS.md:94`, `app/chamados/services/competencia_trancada.py:119–184,188–261`, `app/chamados/juizes.py:1130–1152`

## 18/12 14:14 · sessao 350219bf464d · - · - · origem=Ronald (tmux)

**Item 2.** A ausência de destino exclui as quatro perguntas do cartão do dia, mas o fio admite a âncora no pai. O código e os testes demonstram que uma pergunta respondida sem destino pode receber validação e materialização. A exclusão efetiva das quatro de toda a interface administrativa permanece [nao verificado]. `app/chamados/services/fio.py:98–118,344–347`; `app/chamados/tests/test_validar_pergunta_listada.py:79–81`; `app/chamados/tests/test_materializar_sem_destino.py:36–43`.

**Item 4.** Identifiquei as portas existentes de validação humana, encerramento por silêncio, decisão do dia, absolvição pela célula, lâmpada do marco, retratação CSF e S128 sem credor. A distribuição dos casos por essas portas exige cruzamentos ausentes da sonda. A lista L-099 recebe dias por assinaturas próprias, especialmente C5 e C11, cuja elegibilidade também não foi medida individualmente. `app/chamados/models.py:2410–2420`; `app/ponto/services/veredito_celula.py:174–246`; `app/chamados/reconciliador.py:748–781,609–644,1247–1309`; `app/chamados/services/disputa_emissao.py:2369–2412`; `app/escala/services/cadastro_realidade.py:140–176,537–599,1278–1300`.

Enviei as matrizes, referências e testes ao agente principal. Nenhum arquivo foi alterado. [nao verificado]

## 18/12 14:13 · sessao 5549dab471c3 · - · - · origem=Ronald (tmux)

### Emissão, guarda e cobertura

- Seis funções possuem sete chamadas diretas a `abrir`/`abrir_conversa`. As duas portas convergem em `_sob_contrato` e `_nascer`. `app/chamados/services/disputa_emissao.py:466–479,918–924,1527–1534`; `app/chamados/services/declaracao_texto.py:403–404,709–710`; `app/chamados/services/acoes_disputa.py:278–283`; `app/chamados/models.py:3424–3469`.
- O nascimento persiste `None`, tenta reatar depois do INSERT e conserva a órfã se a tentativa falhar. `app/chamados/models.py:3674–3685`; `app/chamados/services/disputa_emissao.py:490–501`.
- Há dois escritores do campo, `_nascer` e `reapontar_resolvedora`, além de `SET_NULL` por exclusão do chamado. A reversão do reate ao limbo pode descosturar. `app/chamados/services/fio.py:1114–1125,1251–1261`; `app/chamados/models.py:4302–4309`; `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123–137`.
- Conversa é exceção legítima sem identidade de turno, grava o dia civil e admite destino omitido. `app/chamados/models.py:3443–3451`; `app/chamados/tests/test_b2_data_conversa.py:14–33`.
- A guarda de nascimento deve comunicar a recusa à emissão que cria o pai e envia push. Hoje o rollback exige recusas registradas e ausência de perguntas ou identidades vivas. `app/chamados/services/disputa_emissao.py:728–763`.
- Sem pergunta viva, chamado vivo sozinho não prova cobrança. A tarefa de marco exigível sem pergunta publica ação do sistema, e a porta de calendário depende da oferta do juiz. `app/chamados/juizes.py:1745–1758`; `app/chamados/services/tarefa_do_dia.py:347–350,814–861`.
- O dia em `indefinida` não possui os protestos necessários ao c2. Dia em `furo` pode possuir protesto não cobrável, como pré-adoção ou régua degenerada, além das demais guardas. A primeira recusa efetiva no caso de origem está [nao verificado]. `app/escala/models.py:1770–1778`; `app/ponto/services/furos_sem_cobranca.py:35`; `app/chamados/reconciliador.py:998–1100`.
- A lista C11 exige pergunta viva, inexistência de rota, folga não definida e âncora terminal ou todas as vivas respondidas sem âncora. Suprimir perguntas sem endereçar a causa pode retirar o dia dessa lista. `app/escala/services/cadastro_realidade.py:535–560,579–608`.

Resultados completos e referências dos vereditos, guardas e testes foram encaminhados ao agente principal. [nao verificado]

## 18/12 14:12 · sessao 46a94e1ccb3c · O317 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: fechar a prova dos insumos, a baixa duravel e a ordem de travas | onde: app/ponto/services/fechamento.py:700

## BLOQUEIO

### B1 — A fotografia ainda omite insumos financeiros

Há duas divergências comprovadas entre a fotografia e os leitores da lavra.

- **HE revogada.** A fotografia registra somente decisões vigentes. O motor também carrega recusas do sistema revogadas e usa a presença de `estado='nao'` para decidir o pagamento da folga em feriado. Uma recusa revogada pode, portanto, distinguir dois estados financeiros que possuem a mesma fotografia. Produtores de produção em `recusar_ponta_pequena` e `revogar_recusa_do_sistema`. `app/ponto/services/fechamento.py:700` · `app/ponto/motor_calculo_v2.py:1585–1589,1652` · `app/ponto/portas/he.py:410,542`
- **D11 — certeza da escala.** A partição financeira da folga consulta A2/A8, calculadas pelo pareamento histórico completo. A fotografia recorta batidas, células e vínculos. A conferência posterior compara furos e sobras, mas deixa de conferir a certeza da escala utilizada na partição financeira. Os produtores de alterações desse universo incluem anotação, retratação e restauração de batidas. `app/ponto/calculador/regras.py:398–429` · `app/escala/services/escala_certa.py:38–45` · `app/ponto/services/esmeril_espelho.py:66–75,104–111` · `app/ponto/turnos.py:3158–3225` · `app/ponto/services/fechamento.py:744–755` · `app/ponto/registro_batida.py:315,377,389`

A omissão dos leitores está demonstrada pelo código. Uma reprodução com perda financeira no mesmo ato, pelas entradas de produção, permanece **[nao verificado]**.

### B2 — O consumidor durável mudou de comportamento entre atos independentes

Na main apresentada no x_1, o consumidor baixava o pedido quando havia `lavrados` ou veto definitivo. A candidata exige uma entrada em `lavras_completas`, cuja publicação agora depende também de grade completa e sucesso do oráculo aplicável. `x_1_diff.patch` · `app/chamados/reconciliador.py:1652–1663` · `app/ponto/services/fechamento.py:1777–1798`

Uma grade indisponível pode deixar o mensal e a diária motor gravados. Uma recusa de procedência do oráculo também permite esse resultado. Em ambos os casos, o pedido fica disponível para nova tentativa, inclusive quando a deficiência é permanente. O consumidor admite cinco tentativas. Isso abre caminho para lavras adicionais entre atos independentes, inclusive em exportadas fora da GUARDA_COMPETENCIA. `app/ponto/services/fechamento.py:1577–1588,1761–1798` · `app/chamados/reconciliador.py:1433,1473,1617,1663`

Ocorrência e quantidade em produção **[nao verificado]**.

### B3 — A correção retroativa introduz inversão de travas

O novo atomic externo prolonga a trava decorrente do `UPDATE` de EscalaColaborador. A regeneração subsequente pode adquirir Empresa e Colaborador enquanto conserva essa trava. A correção pelo Plano de Folgas adquire Empresa, Colaborador e EscalaColaborador nessa ordem. Existe, portanto, um ciclo possível de espera entre as duas entradas de produção. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165,212–245` · `app/colaboradores/services/vinculo.py:1012–1019` · `app/ponto/portas/celula.py:269–281` · `app/escala/views_plano_folgas.py:115–124`

O atomic também abrange julgamentos capazes de enviar push real à supervisão. Uma exceção posterior na regeneração futura pode reverter a correção depois do envio. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:240–248` · `app/colaboradores/services/pos_vinculo.py:80` · `app/ponto/services/cartorio.py:2110,2154` · `app/ponto/management/commands/detectar_ausencias.py:790–799` · `app/chamados/push_utils.py:40,110`

Deadlock e notificações sobre correções revertidas em produção **[nao verificado]**.

## FILA

- **F1 — Fronteiras anteriores de autocommit.** O `aplicar_col900 --reverter` continua percorrendo dias individualmente, sem atomic externo. Dois dias alterados da mesma competência podem produzir duas lavras. Os julgamentos avulsos de cartório, vigia e correções por dia também permanecem sujeitos às respectivas fronteiras transacionais. Essa multiplicidade antecede a O317. `app/ponto/management/commands/aplicar_col900.py:174–189` · `app/ponto/portas/celula.py:1395` · `app/ponto/management/commands/processar_cartorio.py:68` · `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78` · `app/ponto/services/vigia_de_hora.py:183`
- **F2 — Empresa desatualizada nos despachos sem serialização.** A determinação da competência pode usar a instância capturada no agendamento. Isso já ocorria na main fornecida. A chave da cobertura contém a empresa, porém o problema anterior de escolha da competência permanece possível após transferência. `app/ponto/services/fechamento.py:2480–2488` · `app/chamados/services/validacao.py:817` · `app/ponto/portas/he.py:250`

## 1. Lavra perdida

| Situação | Verificação |
|---|---|
| Savepoint revertido | A publicação provisória pertence à fila transacional. A confirmação usa referências fracas aos registros sobreviventes. `app/ponto/services/efeito_mensal.py:55–65,83–92,105–113` |
| Falha da diária motor | O atomic financeiro é revertido e a cobertura fica indisponível. `app/ponto/services/fechamento.py:1715–1719,1777` |
| Falha do oráculo ou da grade | Impede a publicação da prova completa. `app/ponto/services/fechamento.py:1761–1784` |
| Dia futuro e passagem do tempo | A fotografia inclui hoje, marcas até agora, fim previsto, expiração, furos e sobras. A suficiência para todos os turnos históricos permanece [nao verificado]. `app/ponto/services/fechamento.py:679–717,739–755` |
| Troca de empresa | Chave composta e conferência da empresa sob a GUARDA. Ressalva F2. `app/ponto/services/fechamento.py:1054,1345–1353` |
| Ausência entre callbacks | A fotografia inclui ausências que intersectam a janela ampliada, inclusive pendentes. As aprovadas consumidas pelo mensal pertencem a esse universo. `app/ponto/services/fechamento.py:698,1088` · `app/ponto/turnos.py:2599–2623` |
| Cadastro e CCT | A fotografia inclui colaborador, empresa, vínculos, tipos, postos, parâmetros, convenções e sindicatos. `app/ponto/services/fechamento.py:691–713` |
| HE entre callbacks | A omissão das recusas revogadas constitui B1. `app/ponto/services/fechamento.py:700` |

Há ainda uma janela de falha acrescentada pelo diff. O contador `processados` aumenta antes da leitura do gravado, baixa dos pedidos e publicação. Uma falha nessas operações pode atingir o tratamento genérico de exceção depois do incremento. O retorno e o rollback efetivos nesse cenário permanecem **[nao verificado]**. `app/ponto/services/fechamento.py:1777–1810`

## 2. Censo dos produtores

| Família do x_6 | Cobertura observada |
|---|---|
| Batida, anotação, retratação e exclusão | Despacho comum capturado. `app/ponto/registro_batida.py:261,372,431` |
| Restauração | Contexto ativado na revisão síncrona. `app/ponto/services/fechamento.py:2594–2595` |
| Validação, aceite de folga e HE | Despacho comum, inclusive revogação síncrona. `app/chamados/services/validacao.py:636,817` · `app/ponto/portas/he.py:250,549` |
| Célula, troca, permuta, precedência e veredito | Despacho comum e captura dos rabos pós-commit. `app/ponto/portas/celula.py:626,812,1411,1586` |
| Vigência, âncora, ajuste automático, trabalho em feriado, município e cadastro futuro | Herdam a porta regeneradora. `app/escala/signals.py:73,125` · `app/escala/services/escala_auto_executor.py:101–107,144–147` · `app/colaboradores/services/vinculo.py:943,992,996` · `app/ponto/services/cadastro_futuro.py:65` |
| Gerador, passivo, REGEN e Plano de Folgas | Atomic do produtor ou passagem explícita do contexto. `app/ponto/management/commands/gerar_celulas.py:345–349` · `app/chamados/services/passivo_validado.py:431–447` · `app/ponto/portas/regen_exportada.py:284–286` · `app/escala/folgas.py:841–844` |
| E4B, ausência, geofence e julgamento adiado | Integração do contexto nas respectivas entradas. `app/chamados/services/foto_e4b.py:74–93` · `app/ponto/signals.py:313,350` · `app/ponto/services/cartorio.py:2437` |
| Pedido durável | Participa da cobertura, com a ressalva B2. `app/chamados/reconciliador.py:1653–1659` |

Ficam fora da cobertura as lavras explícitas de frota, chamadas diretas sem contexto, leituras, backfills exclusivamente diários e chamadas com relógio explícito. Essa exclusão está programada em `app/ponto/services/fechamento.py:808–811,937–941`.

A entrada `celula_veredito_velho --aplicar` desliga o recálculo explícito de frota. O teste R32 exercita os despachos do julgamento. `app/ponto/management/commands/celula_veredito_velho.py:119–122,164–177` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1321`

O aval integral de uma única lavra em todos os caminhos ainda fica impedido por B1, B2 e F1.

## 3. ContextVar e rollback

O token é restaurado em `finally`. A descoberta do contexto usa a fila da conexão, incluindo os efeitos mensais capturados. A confirmação ocorre quando a sentinela encontra os registros que sobreviveram à transação. `app/ponto/services/efeito_mensal.py:55–65,76–81,116–153`

Os caminhos síncronos examinados preservam esse ciclo de vida. Há testes de atos consecutivos, savepoint revertido, callbacks encadeados, autocommit e concorrência em duas threads. `app/chamados/tests/test_o317_b1_lavra_unica.py:797,922,939,962,1258`

Não encontrei vazamento entre atos nesses caminhos. Propagação para tarefas assíncronas externas e todas as configurações de request **[nao verificado]**.

## 4. Exportada

- **GUARDA_COMPETENCIA.** A prova é localizada antes do portão, mas a conferência que autoriza a supressão ocorre depois dos vetos, da ordem Empresa–Colaborador e da releitura da empresa. `app/ponto/services/fechamento.py:1050–1061,1317–1354`
- **REGEN.** Conserva o retrato posterior à lavra e a baixa pela chave confirmada. O retorno passa a trazer `chave_lavrada` incondicionalmente. `app/ponto/portas/regen_exportada.py:284–305,335`
- **`apos_lavra`.** A cobertura válida passa a satisfazer a obrigação síncrona e a diferida. `app/ponto/services/fechamento.py:2462–2467,2496–2504`
- **`pautas_dp`.** A cobertura reaproveita a pauta gravada na prova. O coletor passa a eliminar IDs repetidos. Consequência observável entre atos independentes **[nao verificado]**. `app/ponto/services/fechamento.py:787–793,2501`
- **Baixa durável.** A mudança entre atos independentes constitui B2. `app/chamados/reconciliador.py:1652–1663`

Igualdade financeira com a main e ausência de escrituras adicionais nas exportadas em produção **[nao verificado]**.

## 5. Atomic da correção retroativa

Além de B3, a promessa de rollback integral é condicionada à propagação da exceção. O pós-vínculo captura falhas individuais de julgamento e de apuração de furos. A própria correção registra dias barrados e prossegue. `app/colaboradores/services/pos_vinculo.py:83–98` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:233–245`

O D12 verifica rollback quando a reconciliação lança uma exceção. Não demonstra rollback diante das falhas absorvidas internamente. `app/chamados/tests/test_o317_b1_lavra_unica.py:1617–1655`

## 6. Custo

| Caminho | Custo adicional estático |
|---|---|
| Sem contexto | Zero consultas de fotografia e conferência. `app/ponto/services/fechamento.py:937–941,1055–1069` |
| Primeira lavra com contexto | Aproximadamente 28–30 consultas previstas na fotografia, mais três recargas, duas leituras do gravado, savepoints e eventuais travas e baixas. `app/ponto/services/fechamento.py:658–730,766,1063–1069,1792–1796` |
| Efeito coberto | Nova fotografia, leitura do gravado e nova conferência de furos e sobras. O custo depende também da história do colaborador. `app/ponto/services/fechamento.py:739–755` |

A frota direta permanece fora da fotografia individual. Um lote de despachos operacionais por pessoa paga esse custo por chave e novamente por solicitação coberta. A conferência de furos pode consultar o histórico por dia de falta. `app/ponto/services/fechamento.py:937–941,490–503,754`

O D11 fixa teto adicional de 60 consultas numa fixture de primeira lavra e testa a inserção de histórico antigo. O custo da conferência e o p95 da frota **[nao verificado]**. `app/chamados/tests/test_o317_b1_lavra_unica.py:1457–1506`

## 7. Testes antigos e RED [nao verificado]

Pelo diff fornecido, os quatro testes antigos nomeados conservam suas asserções essenciais. [nao verificado]

- `test_dia_batida_c1` adapta a condição de entrada e o dublê do pedido, conservando as recusas e a exigência do instante da baixa. `app/chamados/tests/test_dia_batida_c1.py:109–160`
- `test_e4b_c5_sem_banco` acrescenta PK ao evento simulado. `app/ponto/tests/test_e4b_c5_sem_banco.py:975`
- `test_juiz_unico_eventos` conserva a chamada única e o efeito posterior, aceitando o novo argumento `ato` com `ANY`. `app/ponto/tests/test_juiz_unico_eventos.py:650–656`
- `test_feriado_previa_da_marca` acrescenta teste passando pela porta real e pela diária real. `app/colaboradores/tests/test_feriado_previa_da_marca.py:210–228`

A classe O317 usa relógio congelado, transações reais e observação do UPDATE mensal e da porta de diária. `app/chamados/tests/test_o317_b1_lavra_unica.py:42–43,94–111`

A pendência R37 continua sem testemunha específica. O teste denominado R36/R37 exige alteração de ata, recusa da prova e duas lavras. Falta demonstrar o julgamento efetivamente adiado com insumos conservados e dois despachos reduzidos a uma lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:1226–1255`

## 8. Volta f4

O pedido tardio dispara quando existe prova para a chave completa. A regeneração ordinária já recorria ao outbox quando havia cobrança e `mensal_no_outbox`. A ausência de despacho tardio para uma chave ainda sem prova conserva esse encaminhamento. `app/ponto/services/efeito_mensal.py:95–99` · `app/ponto/portas/celula.py:281,407–420,1545–1553`

Pedido que antes recebia baixa no próprio ato e agora passou a esperar exclusivamente a reconciliação **[nao verificado]**, ressalvada a mudança comprovada no consumidor, B2. [nao verificado]

As duas fixtures modificadas exercitam os caminhos pretendidos.

- Cerca do posto: edição real, chamado resolvido, ata restaurada para 540 minutos, dois despachos e uma lavra. O zero inicial e a impressão nula forçam a releitura. `app/chamados/tests/test_o317_b1_lavra_unica.py:1702–1731`
- Dublê E4B: executa o contexto real na fila simulada, exige identidade do ato entregue ao escritor e conserva a ordem das travas. A transação do dublê é simulada. `app/chamados/tests/test_e4b_c4v7_memoria.py:207–215,233,245–251`

## 9. Volta f5

| Causa | Verificação |
|---|---|
| Batida crua | Corrigida no universo local. Fotografia e escritor chamam `batidas_apuraveis` com os mesmos limites. Persiste a lacuna histórica B1. `app/ponto/services/fechamento.py:671–672,1080–1082` |
| Catálogo cru | A fotografia usa `vigente()`. Os leitores financeiros examinados usam efeitos e conjuntos desse catálogo. As outras consultas diretas encontradas pertencem ao cadastro e ao vigia. `app/ponto/catalogo/ausencias.py:249–279,293–336` · `app/ponto/models.py:855–857` · `app/folha/export.py:140` · `app/ponto/services/credito_parcial.py:23–31` · `app/ponto/services/vigia_ausencia.py:143` |
| B023 | `_cels_lote` preso pelo default keyword-only, com carga individual no ato e carga comum na frota. `_motor_orfa` recebe o lote corrente. `app/ponto/services/fechamento.py:1035,1067–1069,1177,1199–1204,1275` |
| CLASSIFICAR | Acrescentada a entrada `_insumos_da_lavra`. A igualdade do censo permanece exigida. `app/core/tests/test_medida_turno_do_par.py:440,637` |
| 72 → 73 | Uma asserção nova de tipo do contexto e ampliação dos argumentos da chamada única, conforme o diff apresentado. `app/chamados/tests/test_e4b_c4v7_memoria.py:249–251` · `app/chamados/tests/test_e4c_f5_duble_conforme.py:35,62` |

Os três casos f5 verificam a exclusão das retratadas, o catálogo efetivo e a identidade do lote por colaborador. `app/chamados/tests/test_o317_b1_lavra_unica.py:1508,1542,1562`

O x_9 informa **1.008 testes verdes e seis falhas no RED agregado**, incluindo as três testemunhas f5. Suíte inteira, morte individual dos cinco mutantes, igualdade financeira e hash Git independente **[nao verificado]**. [nao verificado]

**Aval da fatia 2/2 retido pelos três bloqueios acima.**

## 18/12 14:04 · sessao 6c8d79f03583 · FERIADO-BOTAO-FAIXA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: certificar interação no feriado sem ação | onde: app/colaboradores/tests/test_feriado_botao_cortado.py:196

## 1. Contrato do badge

**Confirmado nos três caminhos de produção.** O serviço inicializa `badges`, acrescenta primeiro `Feriado` e depois os demais badges. O campo `feriado` usa exatamente a mesma condição de pertencimento. `app/colaboradores/services/calendario.py:795-806,864-865`

- Ficha e aba Espelho do drawer — `app/colaboradores/views.py:2096,2116`.
- Drawer de diagnóstico — `app/colaboradores/services/drawer.py:126,157`.
- Relatório de furos — `app/relatorios/furos.py:184-188`.

Não encontrei produtor divergente. Se o contrato fosse violado, a faixa exibiria o primeiro badge disponível, mesmo sendo outro rótulo. Com a lista vazia, desapareceria. `app/templates/colaboradores/partials/_calendario_grade.html:99-104,164-166`

## 2. Fita e furos

**Identidade confirmada por inspeção do diff.** Fora do layout mês, as novas condicionais produzem os mesmos elementos, estilos e espaços literais da base. A comparação byte a byte por execução permanece [nao verificado]. `app/templates/colaboradores/partials/_calendario_grade.html:69,97-105,164-166`

O selo `UiGradeCalendarioTest` lê diretamente o texto do parcial. As verificações de quantidade de clamps e do `title` continuam satisfeitas pelo laço original. A nova faixa tem cobertura própria no teste de renderização. `app/colaboradores/tests/test_ui_grade_calendario.py:68-76,112-116` e `app/colaboradores/tests/test_feriado_botao_cortado.py:111-118`

## 3. Foco, popovers e corte

- A região sem ação recebe `tabindex="0"` e rolagem vertical. As marcações e seus gatilhos continuam presentes. `app/templates/colaboradores/partials/_calendario_grade.html:105,136-148`
- O componente de popover continua transferindo o painel para o `body`, posicionando-o pela geometria do gatilho e devolvendo o foco ao fechar. A interação efetiva no feriado sem ação permanece [nao verificado]. `app/static/js/popover-acao.js:110-168`
- O único rótulo produzido atualmente é `Feriado`. Um rótulo hipotético suficientemente longo poderia consumir a altura disponível e cortar a faixa ou reduzir a região rolável a zero, pois a faixa tem `flex:none`, quebra livre e nenhum limite de altura. `app/colaboradores/services/calendario.py:797` e `app/templates/colaboradores/partials/_calendario_grade.html:69,102-105`

## 4. Testes e RED [nao verificado]

Os testes usam o parcial real via `render_to_string`. A geometria usa Chromium, CSS do projeto, datas fixas e falha na ausência do navegador. `app/colaboradores/tests/test_feriado_botao_cortado.py:14-17,99-103,225-244`

O RED estrutural morde pela posição da faixa e pela existência da região rolável. O geométrico mede a faixa dentro da célula, acima da região e a possibilidade de atingir o botão antes e depois da rolagem. `app/colaboradores/tests/test_feriado_botao_cortado.py:203-214,37-57`

O anexo registra 103 testes verdes na candidata e sete falhas sem a cura, distribuídas pelos dois testes esperados. A linha exata de cada falha e a morte isolada dos dois mutantes permanecem [nao verificado]. `x_9_red.txt:1-9` [nao verificado]

Nenhuma asserção antiga foi retirada ou afrouxada no diff fornecido. `app/colaboradores/tests/test_feriado_botao_cortado.py:120-194`

## BLOQUEIO — 0

Nenhum bloqueio demonstrado pelo código e pelos anexos examinados.

## FILA — 1

Certificar foco, rolagem até as batidas e abertura do menu no feriado sem ação. O teste novo cobre sua estrutura, mas a sonda geométrica usa a ação oferecida e o smoke anterior exige essa oferta. `app/colaboradores/tests/test_feriado_botao_cortado.py:196-232` e `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:629-637`

**Limite da verificação:** hash e base Git [nao verificado]. A leitura foi realizada na cópia fornecida e nos anexos.

## 18/12 13:59 · sessao f1bb17fe6320 · MOTOR-LE-O-TURNO · construtor · origem=Code

**RESUMO: bloqueia 1** — construção seletiva entregue, com os casos N1–N9 e mutantes descritos no [r.md](r.md:1).

O bloqueio é o teto absoluto. Uma jornada prevista de 23 h produz teto de 27 h, e o O68b pode recuperar um par de 1.561 minutos. Corrigir esse caso exige resolver a incompatibilidade com a preservação do pós-passe (`app/ponto/turnos.py:89,1070-1083`).

Sintaxe dos oito arquivos Python conferida. Django, suíte, mutantes e DIFF de frota [nao verificado]. [nao verificado]

**Próximo:** certificação pelo Code e resolução do RED suplementar (`app/ponto/tests/test_teto_vira_aviso.py:121`).

## 18/12 13:50 · sessao f102ca76f3e8 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: redesenhar | onde: app/ponto/motor_calculo_v2.py:1739

## 0. Decisão do LAÇO (c)

**DECIDIDO PELA LEI L-001, L-002, L-084 e CLAUDE.md:164-180: REDESENHAR | contestavel.**

O disparo procede. Os dois verificadores apontam `motor_calculo_v2.py` e a contagem passou de dois para quatro bloqueios. Entre eles, x_5 restringiu expressamente o comportamento autorizado nos dias L-084 à conservação do resultado da main. `x_2_laudo_c64.md:1`, `x_1_laudo_c71.md:1`, `x_5_aval_l084.txt:2`, `CLAUDE.md:212-225`. [nao verificado]

O redesenho deve concentrar a classificação da jornada na origem, conservar as fórmulas anteriores para a jornada recusada pela L-084 e retirar as alterações de precedência da ata que excedem o aval. A cura atual espalhou a exceção pelos consumidores e introduziu divergências entre o dia geométrico e o dia pago. `app/ponto/motor_calculo_v2.py:1688,1739,2118,2412,2954-2986`, `app/ponto/turnos.py:1811-1819`.

**QUANTO AFETA:** o dado entregue contém a medida anterior de 15 dias/814 minutos de pausa parcial e o caso de origem de col1023. A partição desses minutos pela L-084, a incidência individual dos novos bloqueios e a medida por competência permanecem [nao verificado]. A decisão de desenho é contestável até a medida exigida pelo corte do LAÇO. `x_5_aval_l084.txt:2-3`, `app/docs/CORTES.md:706`.

### Conferência individual dos bloqueios

| Bloqueio | Verdade no código | Origem | Alcance produtivo | Dinheiro | Destino |
|---|---|---|---|---|---|
| B1 — releitura v3 | Sim | Novo | Releitura em memória, sem chamador produtivo identificado | +30 trabalhados no controle | Saldo O280 |
| B1 — pontualidade | Sim | Novo | Porta de fechamento existente | Pode pagar a mais | Bloqueia |
| B1 — mínimo nominal | Sim | Novo | Cadastro e fechamento existentes | Pode indenizar a mais e reduzir HE | Bloqueia |
| B2 | Sim, parcialmente | Repetições antigas, integração nova incompleta | Motor produtivo | Repetição idêntica sem efeito monetário próprio | Bloqueia a entrega |
| B3 | Sim | Nova guarda sobre herança antiga | Porta produtiva sem ata | Pode pagar HE a mais | Bloqueia |
| B4 | Sim | Nova precedência, perda por `or None` preexistente | Porta da ata e fechamento | Pode pagar a menos ou alterar a atribuição | Bloqueia enquanto permanecer o delta |

Fundamentação e ressalvas de cada classificação a seguir.

### B1a — Releitura v3

- **(a)** Procede. A main media os segmentos internos novamente. A candidata pula essa medição quando `intra_devida` contém zero. No controle de 330 minutos brutos com 30 de pausa interna, a main v3 obtém 300 trabalhados; a c71 conserva 330 do v2. `app/ponto/calculador/periodo.py:307-358,747-763`, `app/ponto/tests/test_intervalo_pre_assinalado.py:744-758`, x_3, lado removido de `app/ponto/calculador/periodo.py:747`.
- **(b)** A divergência nasceu da guarda introduzida pela obra. `app/ponto/calculador/periodo.py:747`.
- **(c)** A busca estática de chamadores de `reler` encontrou a bateria de testes. A porta de lavra do calculador usa `rubricas_por_dia`. `app/ponto/tests/test_o280_bateria_da_lei.py:3629`, `app/ponto/services/fechamento.py:1513-1517`. Chamador produtivo dinâmico [nao verificado].
- **(d)** Há diferença de +30 minutos trabalhados em memória. Gravação financeira por essa releitura [nao verificado].
- **(e)** Segue para a O280, com seu esmeril O287. Retirar da candidata a alteração específica que quebra a equivalência com a main nesse controle. `app/docs/BACKLOG.md:1762,1770`, `CLAUDE.md:166-174`.

### B1b — Pontualidade

- **(a)** Procede. A Zona 5 escolhe os períodos correspondentes aos marcos de cada bloco. A guarda diária retorna zero antes de avaliar esses marcos. `app/ponto/motor_calculo_v2.py:2412-2416,3518-3573`.
- **(b)** A guarda diária é nova. A main julgava as duas pontas do período pelos marcos recebidos. x_3, lado removido de `app/ponto/motor_calculo_v2.py:2238,3366`.
- **(c)** Alcança a produção pelo fechamento e pelo motor Partido. `app/ponto/services/fechamento.py:397-418`, `app/ponto/motor_calculo_v2.py:3463,3570`. Execução da geometria adversarial com ata real [nao verificado].
- **(d)** Paga a mais quando elimina atraso ou saída antecipada que sobreviveriam ao teto L-093. Esses descontos alimentam o mensal. `app/ponto/motor_calculo_v2.py:1320-1342`, `app/ponto/services/fechamento.py:1268-1269`.
- **(e)** Bloqueia. A obra deve conservar a pontualidade da main no recorte autorizado. A revisão geral do marco L-084 permanece na fila da MOTOR. `x_5_aval_l084.txt:2`, `x_4_aval_1135.txt:1`, `app/docs/BACKLOG.md:2538`.

### B1c — Mínimo nominal

- **(a)** Procede. A leitura antiga sem data consultava `pausas_do_dia(date.today())`, somava as pausas quando havia mais de uma e, nos demais casos, lia o primeiro par escalar. A candidata soma todas as pausas nominais. `app/ponto/juiz_batida.py:136-161`, x_3, lado removido de `app/ponto/juiz_batida.py:134`.
- **(b)** A mudança nasceu nesta obra. O `minimo_main` recebe o nominal já alterado. `app/ponto/motor_calculo_v2.py:939-943,2123-2145`.
- **(c)** O override diário pode excluir a segunda pausa nominal, e o cadastro passa pelo `save()` com `full_clean()`. `app/escala/models.py:290-317,335-354,676-703,920-934`. Ocorrência concreta na frota [nao verificado].
- **(d)** Pode indenizar a mais. A indenização maior também pode elevar o limite de HE e reduzir a HE paga. `app/ponto/motor_calculo_v2.py:1975-2013,2142-2145`, `app/ponto/services/fechamento.py:1271`.
- **(e)** Bloqueia. Restaurar a leitura sem dia da main para o contrato legado e conservar a leitura explícita da jornada para a regra nova. A mudança geral do nominal já tem registro próprio. `app/docs/BACKLOG.md:2953`.

### B2 — Julgamento único incompleto

- **(a)** Procede quanto à mesma pergunta repetida. A alimentação grava somente a resposta positiva. A janela e a tolerância podem perguntar novamente. O CE volta à janela sem entregar as bordas já julgadas. `app/ponto/motor_calculo_v2.py:1688-1692,1761-1769,2412-2416,4019`.
- **(b)** A main já continha julgamentos por par e por dia, além da segunda leitura da entrada no CE. A novidade é a classificação antecipada que conserva apenas os positivos. x_3, lado removido de `app/ponto/motor_calculo_v2.py:1732,3848`.
- **(c)** Alcançável pelo CE e Comercial usados no fechamento. `app/ponto/motor_calculo_v2.py:3765,4019-4024`, `app/ponto/services/fechamento.py:397-418`.
- **(d)** Repetir uma comparação idêntica e pura conserva seu resultado monetário. A segunda passagem pelo clipador pode republicar a acusação acima do teto. `app/ponto/motor_calculo_v2.py:2357-2373,1845-1855,4020`.
- **(e)** Bloqueia pelo contrato de integração do juiz único. Comparações de blocos com marcos efetivamente diferentes devem continuar existindo. `app/docs/LEIS.md:60,118`, `CLAUDE.md:164-180`.

### B3 — Herança libera a janela de outro dia

- **(a)** Procede. `_dia_do_turno_do_par` entrega o dia geométrico, mas o retorno antecipado da janela consulta `dia_jornada`, que pode ter sido herdado. `app/ponto/motor_calculo_v2.py:1033-1048,1737-1741,2891-2897`.
- **(b)** A herança existia na main. A guarda que cruza as duas respostas é nova. x_3, lado removido de `app/ponto/motor_calculo_v2.py:1717,2685`.
- **(c)** Existe caminho produtivo sem célula e sem ata aceita. O fechamento apura a fatia e o vínculo entrega os marcos por dia. Com ata aceita, a guarda da linha 2891 impede o contraexemplo específico. `app/ponto/services/fechamento.py:285-333,397-418`, `app/escala/models.py:1245-1275`, `app/ponto/motor_calculo_v2.py:2890-2897`.
- **(d)** No contraexemplo de x_1, a dispensa indevida pode conservar 60 minutos anteriores ao marco do segundo dia. Na agregação comercial proposta no RED abaixo, são 60 minutos adicionais de HE. `app/ponto/motor_calculo_v2.py:1739,1840-1855,3864-3874`. Execução e incidência na frota [nao verificado].
- **(e)** Bloqueia pela L-097 e por regressão da volta. A revisão estrutural da herança pertence à MOTOR-LE-O-TURNO. `app/docs/LEIS.md:117`, `app/docs/BACKLOG.md:2538`.

### B4 — Precedência da ata

- **(a)** Procede. A c71 reserva as batidas antes de verificar a L-084. A ata recusada pela L-084 pode impedir a reivindicação seguinte. `app/ponto/turnos.py:1811-1823`.
- **(b)** Na main, o descarte L-084 ocorria antes de `_dias` receber a ata. O `or None` já existia, mas agora pode receber um dicionário vazio contendo recusas. x_3, lado removido de `app/ponto/turnos.py:1708`, `app/ponto/motor_calculo_v2.py:555`.
- **(c)** A porta real do fechamento fornece os papéis ao pareador e conserva as recusas no contexto do ato. A perda no pareador existe, mas a leitura direta de `periodos_do_dia` ainda pode recuperar a recusa nesse contexto. `app/ponto/services/fechamento.py:398-418`, `app/ponto/juiz_batida.py:254-261,397-400`, `app/ponto/turnos.py:1510-1511`. Geração efetiva da ordem inversa das atas na frota [nao verificado].
- **(d)** Pode perder o par da segunda ata, pagando a menos. O efeito depende dos papéis gravados, da geometria remanescente e da atribuição de jornada. `app/ponto/motor_calculo_v2.py:677-755`, `app/ponto/adaptador_motor.py:54-79`. Valor financeiro efetivo [nao verificado].
- **(e)** Bloqueia enquanto permanecer a alteração. Restaurar a precedência da main. A classe ata versus pausa em L-084 deve ser registrada em ATA-X-TURNO-PAUSA, conforme o item 3 do aval. `x_5_aval_l084.txt:4`, `app/docs/BACKLOG.md:1930`.

## 1. Os 90 minutos de HE do quesito 4

**São consequência da regra já decidida.**

O aval x_6 item 2 manda descontar a parte alcançada da pausa e apurar o excedente pela regra normal da HE. O aval x_4 restringe a obra MOTOR. O x_5 protege os dias L-084, cuja condição exige as duas pontas a mais de 180 minutos. `x_6_aval_0900.txt:1`, `x_4_aval_1135.txt:1`, `x_5_aval_l084.txt:2`, `app/docs/LEIS.md:118`.

| Medida | Main | Regra decidida |
|---|---:|---:|
| Minutos dentro da janela | 480 | 480 |
| Pausa descontada | 0 | 30 |
| Trabalhado | 480 | 450 |
| Indenização | 120 | 0 |
| Limite de HE | 480 | 360 |
| HE paga | 0 | 90 |
| Fora da janela | 60 | 60 |

Fontes da conta: `app/ponto/tests/test_intervalo_pre_assinalado.py:780-791`, `app/ponto/motor_calculo_v2.py:1975-2013,2176-2201,3864-3874`, x_3, lado removido de `app/ponto/motor_calculo_v2.py:3506`.

A HE de 90 está dentro da janela. Os 60 minutos de ponta permanecem fora dela. `app/ponto/motor_calculo_v2.py:3711-3720,3864-3874`.

**Cadastro:** a pausa além do fim deve ser recusada na origem pela MENOS-E-MAIS. A validação dos horários escalares já impõe a geometria interna da pausa. O caminho de `horarios_por_dia` verifica presença e piso, mas permite a classe de geometria examinada. `app/escala/models.py:625-670,676-703,762-770`, `CLAUDE.md:175-180`.

Para esta fatia, o aval manda medir os cadastros existentes e entregar a lista ao admin. Uma futura correção da validação deve aproveitar `TipoEscala.clean` e sua guarda de geometria. `x_6_aval_0900.txt:1`, `app/docs/LEIS.md:124`. Quantidade desses cadastros nos 45 colaboradores [nao verificado].

## 2. Forma da cura

A L-084 participa dos seis sítios indicados.

| Sítio | Referência |
|---|---|
| Alimentação das bordas | `app/ponto/motor_calculo_v2.py:1671-1698` |
| Janela | `app/ponto/motor_calculo_v2.py:1737-1769` |
| Tolerância | `app/ponto/motor_calculo_v2.py:2412-2416` |
| Segunda leitura do CE | `app/ponto/motor_calculo_v2.py:4019` |
| Calculador, pela mesma régua e pela releitura | `app/ponto/calculador/regras.py:113,274`, `app/ponto/calculador/periodo.py:747` |
| Ata | `app/ponto/turnos.py:1818-1819` |

Além deles, a grade consulta o predicado e o fechamento do turno contém a comparação antiga. `app/escala/utils.py:641`, `app/ponto/turnos.py:1450`.

### Ponto de origem

`app/ponto/motor_calculo_v2.py::MotorBase.calcular_mes`, na preparação das bordas cruas, depois da atribuição e antes da janela e da pausa. `app/ponto/motor_calculo_v2.py:2954-2986`.

Ali já existem as bordas ordenadas e a saída posicional fornecida pelo juiz. A rotina `_alimentar_l084_do_dia` pode publicar a resposta completa, inclusive **False** e a ausência de elementos para julgar. `app/ponto/motor_calculo_v2.py:1671-1698,2971-2982`.

O desenho deve distinguir a pergunta diária das perguntas legítimas sobre marcos próprios de um período. Um booleano diário usado indiscriminadamente voltaria a eliminar a pontualidade da Zona 5. `app/ponto/motor_calculo_v2.py:3518-3573`.

### O que sai

1. A guarda da janela pelo dia pago. A janela consome a resposta relativa às bordas e aos marcos da sua origem geométrica. `app/ponto/motor_calculo_v2.py:1737-1739`.
2. O retorno diário indiscriminado da tolerância. As comparações idênticas reutilizam a resposta, inclusive negativa. Os blocos com marcos próprios conservam o julgamento legado. `app/ponto/motor_calculo_v2.py:2412-2416,3570`.
3. A nova leitura da janela no CE. A entrada efetiva já foi carimbada no cálculo anterior, e a publicação da chegada acima do teto pertence ao clipador. `app/ponto/motor_calculo_v2.py:1845-1855,3346-3351,4019-4024`.
4. A reserva tardia da ata, o conjunto `reivindicadas` introduzido para ela e o sexto elemento de `_dias`. Restaurar a ordem antiga usando o mesmo `_cadastro_nao_descreve`. `app/ponto/turnos.py:1710-1720,1741-1744,1811-1823`.
5. A substituição do mínimo nominal legado e a alteração da releitura v3 no dia recusado. `app/ponto/juiz_batida.py:154-161`, `app/ponto/motor_calculo_v2.py:2123-2130`, `app/ponto/calculador/periodo.py:747`.

Esse desenho resolve a causa de B2/B3 e permite retirar as regressões de B1/B4. A quantidade final de linhas e a equivalência integral com a main dependem do diff e dos REDs da c72 [nao verificado].

**Limite do escopo:** preservar D1, a publicação do dia já reconhecido necessária à pausa, conforme x_7. A reforma geral da precedência, do pareamento e da herança é matéria das obras existentes ATA-X-TURNO-PAUSA e MOTOR-LE-O-TURNO, respeitando a fatia 1/N de x_4. `x_7_clausulas.md:11-13`, `x_4_aval_1135.txt:1`, `x_5_aval_l084.txt:4`, `app/docs/BACKLOG.md:1930,2132,2538`.

## 3. Sonda somente leitura

A sonda abaixo usa a porta real de fechamento, o universo oficial e as janelas por empresa. Compara a c71 com quatro alterações isoladas em memória e uma variante específica da recusa vazia. Mede B2 pela repetição da pergunta negativa idêntica.

Os deltas são **c71 menos contrafactual**, em minutos. Cada rubrica é apresentada separadamente. Os contrafactuais isolam os defeitos examinados, conforme os hunks removidos de x_3. A incidência financeira integral contra a main exige o DIFF oficial. `app/ponto/services/fechamento.py:505-568,648-676,1383-1389`, `app/docs/LEIS.md:159`.

Execução da sonda [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import datetime
import inspect
import logging
from collections import Counter, defaultdict
from textwrap import dedent
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction

import ponto.motor_calculo_v2 as m
import ponto.turnos as t
from ponto.janelas import janela_fechamento
from ponto.services import dia_pago
from ponto.services.fechamento import (
    universo_da_competencia,
    recalcular_fechamento_mes,
)

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('exige transacao propria')

ANO = 2026
COMPS = (10, 11, 12)
MB = m.MotorBase
loc = m.localizar

real_mes = MB.calcular_mes
real_f = recalcular_fechamento_mes
real_p = m._periodos_pelo_marco
real_juiz = MB._cadastro_nao_descreve
real_alimenta = MB._alimentar_l084_do_dia
real_janela = MB._janela_do_dia
real_tolerancia = MB.aplicar_tolerancia
real_intervalo = MB._intervalos_da_jornada
real_ata = t.papel_por_minuto_da_ata
real_g = m.turnos_via_autoridade

# x_3, leitura nominal removida da main.
hoje = datetime.date.today()

def nominal_main(te):
    if te is None:
        return 0
    try:
        pausas = te.pausas_do_dia(hoje) or ()
    except Exception:
        pausas = ()
    def duracao(a, z):
        return ((z.hour * 60 + z.minute)
                - (a.hour * 60 + a.minute)) % 1440
    if len(pausas) > 1:
        total = sum(duracao(a, z) for a, z in pausas)
        if total:
            return total
    a = getattr(te, 'hora_inicio_intervalo', None)
    z = getattr(te, 'hora_fim_intervalo', None)
    if a and z:
        total = duracao(a, z)
        if total:
            return total
    return int(getattr(te, 'intervalo_duracao_min', None) or 0)

# Recompilação somente em memória. Recusa fonte diferente da c71.
def editar(funcao, substituicoes, adicionais=None):
    fonte = dedent(inspect.getsource(funcao))
    for antigo, novo in substituicoes:
        if fonte.count(antigo) != 1:
            raise RuntimeError('fonte divergente: ' + funcao.__name__)
        fonte = fonte.replace(antigo, novo, 1)
    globais = dict(funcao.__globals__)
    globais.update(adicionais or {})
    namespace = {}
    exec(compile(fonte, '<sonda-c71>', 'exec'), globais, namespace)
    return namespace[funcao.__name__]

guarda_pont = (
    "    if dia_jornada in getattr(self, "
    "'_l084_do_dia_acusado', ()):\n"
    "        return 0.0, 0.0\n"
)

pont_main = editar(real_tolerancia, [(guarda_pont, '')])

nom_main = editar(real_intervalo, [(
    'return max(self.intrajornada_cadastrada, '
    'piso_intervalo_art71(previsto))',
    'return max(nominal_main(self.escala), '
    'piso_intervalo_art71(previsto))',
)], {'nominal_main': nominal_main})

# B3: muda exclusivamente a chave da guarda antecipada.
jan_origem = editar(real_janela, [(
    "    if dia_jornada in getattr(self, "
    "'_l084_do_dia_acusado', ()):",
    "    if dia in getattr(self, "
    "'_l084_do_dia_acusado', ()):",
)])

# B4: recoloca o descarte antes da publicação em _dias.
guarda_ata = (
    "        if len(_dd) == 2 and "
    "_MB._cadastro_nao_descreve(_MB, *_dd):\n"
    "            continue\n"
)
ata_main = editar(real_ata, [
    (guarda_ata, ''),
    ('        _dias[_d] = ', guarda_ata + '        _dias[_d] = '),
])

# B4, efeito isolado da perda da recusa no pareador.
g_sem_perda = editar(real_g, [(
    'intra_max_s=motor.AUT_INTRA_MAX_S) or None',
    'intra_max_s=motor.AUT_INTRA_MAX_S)',
)])

MODOS = {
    'c71': None,
    'B1_pont': (MB, 'aplicar_tolerancia', pont_main),
    'B1_nominal': (MB, '_intervalos_da_jornada', nom_main),
    'B3': (MB, '_janela_do_dia', jan_origem),
    'B4': (t, 'papel_por_minuto_da_ata', ata_main),
    'B4_recusa_vazia': (m, 'turnos_via_autoridade', g_sem_perda),
}

# Rubricas independentes. As HE noturnas e de feriado
# são subconjuntos, portanto ficam fora da soma de HE.
CAMPOS = (
    'minutos_trabalhados',
    'minutos_atraso',
    'minutos_saida_antecipada',
    'minutos_intrajornada_indenizada',
    'minutos_extra_50',
    'minutos_extra_100',
    'minutos_fora_janela',
    'minutos_noturnos_legais',
    'intra_devida',
)

universo = set()
vistos = {modo: set() for modo in MODOS}
valores = {modo: {} for modo in MODOS}
exposicao = defaultdict(dict)
falhas = set()

def quadro(f, codigo):
    while f is not None and f.f_code is not codigo:
        f = f.f_back
    return f

def minutos(e, s):
    if e is None or s is None:
        return 0.0
    return max(0.0, (loc(s) - loc(e)).total_seconds() / 60)

def negar_lavra(*args, **kwargs):
    raise RuntimeError('tentativa de lavra')

def conferir_sitio(funcao, numero, trecho):
    linhas, inicio = inspect.getsourcelines(funcao)
    if trecho not in linhas[numero - inicio]:
        raise RuntimeError('sitio mudou: ' + funcao.__name__)

conferir_sitio(real_f, 1389, 'leitura[colab.pk]')
conferir_sitio(real_p, 677, 'periodos_do_dia')
conferir_sitio(real_ata, 1812, 'atas_recusadas.add')
conferir_sitio(real_janela, 1739, '_l084_do_dia_acusado')
conferir_sitio(real_tolerancia, 2412, '_l084_do_dia_acusado')

def rodar(me

[truncado em 20000 de 39968 caracteres]

## 18/12 13:46 · sessao 44b23ef5f640 · - · - · origem=Ronald (tmux)

**B1: três divergências procedentes, duas com alcance financeiro pela porta de produção.**

- **Releitura v3:** main recalculava a pausa interna; c71 pula quando `intra_devida=0` (x_3, `app/ponto/calculador/periodo.py:747-763`). O caso `14:40–23:00`, E08/S10:30/E11/S13:30, dá 330 trabalhados no v2 e 300 na releitura antiga, com indenização zero (`app/ponto/tests/test_intervalo_pre_assinalado.py:744-758`, `app/ponto/calculador/periodo.py:307-358`). Censo estático encontra `reler` somente na bateria, enquanto a lavra do oráculo usa `rubricas_por_dia` (`app/ponto/services/fechamento.py:1513-1517`). Sem alcance financeiro da releitura demonstrado, saldo para O280/O287 (`app/docs/BACKLOG.md:1762,1770`), conforme `CLAUDE.md:161-174`.
- **Pontualidade:** c71 introduziu retorno diário zero antes do julgamento do período (`app/ponto/motor_calculo_v2.py:2412-2416`). A Zona 5 fornece os marcos específicos de cada par (`app/ponto/motor_calculo_v2.py:3518-3573`). Se o teto L-093 permitir desconto, a candidata paga a mais por desconto omitido (`app/ponto/motor_calculo_v2.py:1320-1342`, `app/ponto/services/fechamento.py:1268-1269`). Bloqueia. O alcance preciso do contraexemplo abaixo pela ata real [nao verificado].
- **Mínimo nominal:** main consultava `pausas_do_dia(date.today())` e somava somente quando havia duas pausas (x_3, lado removido). C71 soma as nominais (`app/ponto/juiz_batida.py:154-161`, `app/ponto/motor_calculo_v2.py:939-943,2123-2145`). O override não herda a segunda pausa (`app/escala/models.py:290-317`). Cadastro real passa pelo `save/full_clean` (`app/escala/models.py:920-934`). Pode indenizar a mais, ou reduzir HE pelo limite acrescido (`app/ponto/motor_calculo_v2.py:1975-2013`). Bloqueia, impacto real [nao verificado].

**REDs**

- V3, reproduzir o caso c69 e chamar `reler`, exigindo 300 trabalhados, 30 desconto e I0. Mutante recoloca a guarda de `intra_devida` no dia L-084 (`app/ponto/calculador/periodo.py:747-763`).
- Partido, cadastro 08–12 +14–18, previsto 480, janela desligada. E03/S04/E09/S10/E14:30/S16/E20/S21:20. Bordas L-084, trabalho 290, Zona 5 main compara E09 e E14:30 com os marcos P1/P2, atraso bruto 90 e antecipada 240. Teto 190, rateio esperado atraso 51,82 e antecipada 138,18. Mutante reinstala guarda diária. Provar cadastro, ata e batidas pela porta real antes de afirmar o RED (`app/escala/utils.py:217-252,633-689`, `app/ponto/motor_calculo_v2.py:3518-3573,1320-1342`).
- Comercial, cadastro 14–23, pausas escalares 16–16:30 e 19–20, override para weekday do relógio de execução com pausa 16–17. E06/S13, previsto ≥420. Main I60 por piso e campo nominal de 30; candidata I90. HE0 em ambos. Mutante soma nominal no leitor sem data. Restaurar a semântica antiga de consulta sem data em `app/ponto/juiz_batida.py::intervalo_cadastrado`, preservando consulta diária explícita (`app/ponto/juiz_batida.py:136-161`, `app/ponto/motor_calculo_v2.py:2130-2145`). Execução [nao verificado].

**HE de 90 minutos:** decidida por x_6 item 2. O trecho de 30 minutos alcançado sai dos 480 da janela, previsto 360, HE50 de 90 e pendência de 60 (`app/ponto/tests/test_intervalo_pre_assinalado.py:780-791`). X_5 só exclui a pausa cadastrada em L-084, que exige ambas as pontas acima de 180 (`app/docs/LEIS.md:118`). O cadastro escalar já recusa pausa fora do turno (`app/escala/models.py:625-670`). HPD valida presença e piso, mas não geometria das pontas (`app/escala/models.py:594-623,676-703,762-770`). MENOS-E-MAIS manda trava na origem e aviso (`CLAUDE.md:175-180`), e x_6 manda lista do admin sem mecanismo novo.

Nenhuma pergunta de lei.

_4257 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
