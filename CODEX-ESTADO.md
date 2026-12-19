# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 18:33** · publicado em **19/12/2026 18:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 18:33 · sessao 7edee6fb3b11 · - · - · origem=Ronald (tmux)

### Corrida de remarcação

- **Mesmo agendamento ou mesmo PA:** há serialização. `_travar_agendamento` relê AG e PA via `select_for_update` dentro da transação. `_trocar_janela` calcula o saldo sobre as linhas travadas. A classe de saldo perdido foi absorvida por HJ-090. `app/ferias/services.py:638-658,723-749`; `app/docs/BACKLOG.md:2316-2317`.
- Se dois POSTs válidos alterarem o mesmo AG sucessivamente de 10 para 14 e depois 20 dias, o resultado é 20 dias, com `dias_concedidos` acrescido de 10 sobre o original. A janela anterior é limpa pela origem. Se o primeiro ato tornar as férias iniciadas, o segundo será recusado. `app/ferias/services.py:725-748`.
- A tela admite duas edições sucessivas porque envia somente início e dias, sem versão. A regra para rejeitar um segundo POST baseado numa tela antiga não foi encontrada [nao verificado]. `app/templates/ferias/_secao_colab.html:127-137`.
- **Residual cross-PA:** AGs distintos em PAs distintos do mesmo colaborador podem passar pelo veto antes de qualquer nova ausência estar visível. A constraint impede duas ausências vivas de férias para o mesmo dia, mas o AG concorrente pode permanecer gravado sem parte do espelho, com a recusa encaminhada à pauta. `app/ferias/models.py:396-449,456-459`; `app/ponto/models.py:831-846`; `app/ponto/services/ausencia.py:475-486,705-724,1610-1632`. Reprodução e ocorrência produtiva [nao verificado].

### Caminho e trilha

Gestão de Férias, clique no colaborador, drawer e botão Editar. `app/templates/base.html:254`; `app/templates/ferias/_tabela_ferias.html:24,36`; `app/templates/ferias/lista.html:78-82`; `app/ferias/views.py:852-862`; `app/templates/ferias/_secao_colab.html:127-137`; `app/ferias/urls.py:22`.

A remarcação comum ainda não grava a trilha do AG. `app/ferias/views.py:744-757`; `app/ferias/services.py:758-762`. O autor real da operação é `request.user`. Ausências derivadas e respectivas trilhas de criação usam o autor original `agendado_por`. `app/ferias/views.py:711`; `app/ferias/models.py:320-322`; `app/ponto/services/ausencia.py:1615-1620,726-740`.

Cancelamento admin e correção de concluídas chamam `registrar_log`. A correção de datas já possui a alternativa obrigatória `_trilha`, que chama `core.observ.evento` dentro da transação e desfaz a escrita se retornar `None`. `app/ferias/views.py:410-417,459-465,534-550`; `app/ferias/services.py:460-468`; `app/core/observ.py:94-153`.

### Desenho

1. Trilha da remarcação no escritor comum, com ator real, motivo, datas/dias/status e concedidos antes/depois sob a mesma trava. Aproveitar `_trilha`. Traduzir falha para mensagem usando `_resp`. `app/ferias/services.py:460-468,711-762`; `app/ferias/views.py:534-550,718-722`.
2. Para o residual cross-PA, reaproveitar a chave advisory de colaborador existente antes de AG→PA→Ausência. Tomar a chave também nas entradas criadoras de janela, inclusive composição gozo/abono e aprovação. `app/ferias/services.py:297-300,471-487,526-527,574-575,723-724,772-783`. Não adquirir a chave indiscriminadamente em `_travar_periodo`, pois a reversão de realinhamento já entra com PAs travados e inverteria a ordem. `app/ferias/management/commands/realinhar_concedidos_ferias.py:125-132`; `app/ferias/services.py:228-230`.
3. Provar por `TransactionTestCase`, duas conexões independentes, barreira determinística. Casos mesmo AG, cross-PA sobreposto, remarcação versus criação e falha na trilha. Mutantes removendo advisory, relendo foto, alterando autor, omitindo `_trilha` ou deslocando-a para depois do commit. Testes existentes de foto velha e SQL de uma conexão não demonstram concorrência real. `app/ferias/test_cancelar_2x.py:227-250`; `app/ferias/test_hj090_volta7.py:150-194,260-272`; `app/ferias/tests/test_atomicidade_da_porta.py:28-45`; `app/docs/BACKLOG.md:2550`.

### Medição

`ferias_concedidos_x_soma()` e `ferias_espelho_x_agendamento()` já são consultas de leitura. `app/ferias/services.py:116-165`.

Consultar pares de AGs não cancelados com colaborador igual, PA diferente, e `a.data_inicio <= b.data_fim` e `a.data_fim >= b.data_inicio`. Contar colabs distintos e dias da interseção. Campos existentes em `app/ferias/models.py:119-132,309-329`. Mede anomalias presentes.

Consultar `LogAuditoria.objects.filter(modelo='AgendamentoFerias',acao='editar').values('objeto_id','usuario_id','descricao','valor_antes','valor_depois','criado_em')`, campos `app/core/models.py:295-307`. Mede trilhas existentes. Remarcações sem trilha não são reconstituíveis com exatidão, pois AG tem `criado_em` e não possui timestamp de edição. `app/ferias/models.py:309-329`. Quantidade em produção [nao verificado].

Lei suficiente para integridade e trilha é L-007 e LEI-AKITA 7. `app/docs/LEIS.md:65`; `CLAUDE.md:26-30`. A decisão sobre rejeitar POST antigo, caso se queira alterar o comportamento atual de última remarcação válida, carece de resposta escrita identificada [nao verificado]. A decisão de abrir obra depende das medidas da ENTRADA-DE-OBRA. `CLAUDE.md:233-238`.

## 19/12 18:33 · sessao 31fc52d8eeff · - · - · origem=Ronald (tmux)

**Item 1 continua aberto.** `app/api/views.py:1112-1116` retorna `status` cru e `status_display` por mapa legado. O GET autenticado pertence ao titular (`:952-960`), lista todos os estados visíveis na janela ou com pergunta viva, excluindo módulos internos e chamados silenciados (`app/chamados/services/janela_colab.py:49-74`).

A fonte adequada da espera é `app/chamados/services/verbos.py:114-123,162-167`. Alterar `status_display` para essa fonte preserva os códigos e a regra de `pode_responder` (`app/api/views.py:1122`). Dependências do texto literal no APK [nao verificado].

A mensageria transmite três campos crus:

- `status_local` em pendências (`app/api/views_mensageria.py:430`). O consumidor usa `verbo == 'cobrar'` (`mensageria/nucleo/management/commands/cobrar.py:50-85`).
- `situacao` na consulta da pessoa (`app/api/views_mensageria.py:1101`).
- `estado` no histórico do chamado (`app/chamados/services/historico.py:158`, `app/api/views_mensageria.py:2189`).

Os últimos dois passam ao contexto da IA (`mensageria/nucleo/ferramentas.py:698-704,1005-1008`, `mensageria/nucleo/copiloto.py:379`). O texto efetivamente recebido pela pessoa [nao verificado]. Preservar esses campos e acrescentar o rótulo derivado mantém as comparações conhecidas.

**Leitores adicionais do censo**

- Calendário do colaborador. O título do link imprime `ticket_falta.status` cru (`app/colaboradores/services/calendario.py:556,559`; `app/templates/colaboradores/partials/_calendario_grade.html:120`). A mesma grade integra calendário, drawer e relatório de furos.
- Auditoria e cronologia. O escritor registra `status %s -> %s via %s` (`app/chamados/models.py:330-333`). A descrição aparece na auditoria (`app/templates/core/log_auditoria.html:73`) e nos eventos enviados à mensageria (`app/chamados/services/historico.py:92,197-214`).

**Teste proposto:** GET para os sete estados, conferindo código cru, `status_display == rotulo_para_pessoa(st)[0]` e `pode_responder` inalterado. Um patch da função de rótulo com resultado sentinela prova delegação. Cobriria mapa legado, substituição acidental do código, mapa copiado e alteração indevida da regra de resposta. Base em `app/api/tests/test_chamados_v2_destino.py:18-58`. A classe de erro de mapa de exibição já teve cura equivalente para Ausencia (`app/api/tests/test_a4_ausencia_aberta_api.py:92-101`).

Leis aplicáveis L-002 (`app/docs/LEIS.md:60`), L-007 (`:65`) e L7 (`app/docs/LEIS-UI.md:78`). Quantidade afetada em produção [nao verificado].

## 19/12 18:32 · sessao ea0773e7404b · - · - · origem=Ronald (tmux)

### Acervo órfão sem contador — curado por HJ-091

- Existe `ferias_espelho_x_agendamento()`, que identifica ausência de férias viva sem origem válida e dia de agendamento vivo sem ausência própria aprovada. `app/ferias/services.py:131-165`.
- O comando `python manage.py tripwire_status_ferias` imprime os dois números, deixa de apresentar OK quando existe passivo e encaminha o problema ao DP. `app/ferias/management/commands/tripwire_status_ferias.py:41-67`. O `vigiar_fio_morto` também registra ambos, com esperado zero. `app/chamados/management/commands/vigiar_fio_morto.py:107-115,281-305`.
- A origem é identificada pela FK, usada tanto na materialização quanto na limpeza. `app/ponto/models.py:799-805`, `app/ponto/services/ausencia.py:1585-1629,1677-1691`.
- A classe consta como fechada sem obra em `app/docs/BACKLOG.md:762`. O passivo atual é [nao verificado].
- Consulta de leitura para medir o passivo, pela função real:

```python
from ferias.services import ferias_espelho_x_agendamento
print({k: len(v) for k, v in ferias_espelho_x_agendamento().items()})
```

- A ausência órfã aprovada pode continuar produzindo cobertura pela folha. O juiz lê colaborador, status e datas, independentemente da FK de origem. `app/ponto/turnos.py:2599-2608,2626-2647`.
- Há uma lacuna adicional no contador. A linha com colaborador incorreto é acusada no primeiro sentido, mas pode mascarar o dia faltante no segundo, pois `cobertos` usa apenas o par FK e data. `app/ferias/services.py:150-163`. Se tratada, incluir `colaborador_id` nessa chave e testar os dois sentidos com uma linha de origem errada.
- Os testes existentes cobrem acervo limpo, origem nula, fora da janela, cancelamento e publicação do contador. `app/ponto/tests/test_hj091_ferias_derivadas.py:309-342`. Lei aplicável L-099, `app/docs/LEIS.md:124`.

### Buracos do selo AST — ainda existem

`app/ferias/test_remarcar_limpa_janela_f346.py:135-139,163-193,203-224` verifica exclusivamente `ferias/services.py`. Também há fugas sintáticas reproduzíveis pela leitura:

- Escritor adicional em `views.py` ou outro módulo.
- `AgendamentoFerias.objects.update_or_create(..., defaults={'data_inicio': i})`.
- Atribuição a objeto de agendamento nomeado `periodo` ou `self`.
- Função assíncrona e escrita no nível de módulo.
- `chamadas()` aceita referência ao escritor ou à limpeza mesmo num ramo que nunca executa.

O selo HJ-091 percorre a árvore de produção, mas protege `Ausencia`, seu tipo e sua FK. `app/ponto/tests/selo_hj091.py:1-34,109-125`. A classe de datas de `AgendamentoFerias` permanece descoberta [nao verificado quanto a outros selos].

Proposta de fatia técnica no próprio `app/ferias/test_remarcar_limpa_janela_f346.py`. Ampliar o universo à árvore de produção, identificar o objeto pela origem e incluir as formas ORM ausentes. Permitir `_trocar_janela`, distinguir criação e período aquisitivo, testar os mutantes acima. Os mutantes atuais já cobrem `setattr`, `update`, `bulk_update` e anotação. `app/ferias/test_remarcar_limpa_janela_f346.py:226-242`. Padrões Single Writer Principle e Fitness Function em `app/docs/GLOSSARIO.md:12,14`. Nenhuma consulta de produção mede a eficácia do AST.

### Complemento sobre concorrência

A mesma linha de agendamento e o mesmo período têm trava `select_for_update`. `app/ferias/services.py:636-658`. Porém, agendamentos distintos do mesmo colaborador em períodos distintos podem adquirir travas independentes. A trava advisory do colaborador existe para edição/criação dos ciclos, `app/ferias/services.py:471-487`, e `_trocar_janela` não a toma, `app/ferias/services.py:723-748`.

A constraint protege as ausências não rejeitadas por colaborador, tipo e dia. `app/ponto/models.py:842-846`. Sua colisão é convertida em `AusenciaInvalida`, `app/ponto/services/ausencia.py:704-724`, capturada durante a materialização, que cria Pauta por recusa e conserva a gravação do agendamento. `app/ponto/services/ausencia.py:1614-1632`. Consequentemente, dois agendamentos de períodos distintos podem ter janelas sobrepostas e apenas um espelho vivo por dia, por inferência de código. Ocorrência real [nao verificado].

A obra `FERIAS-SALDO-SEM-TRAVA` foi absorvida pela HJ-090, `app/docs/BACKLOG.md:2315-2317`. A concorrência do espelho com permuta aparece em outra obra aberta, `O10-D-FERIAS-NO-MEIO-DA-PERMUTA`, `app/docs/BACKLOG.md:2806`.

## 19/12 18:32 · sessao edb593f2e7d2 · - · - · origem=Ronald (tmux)

### Itens 2, 4, 5 e 6

| Item | Situação na cópia | Evidência |
|---|---|---|
| 2 | Existe. Uma decisão, relavra ou entrega ocorrida entre os dois GETs pode invalidar o número apresentado. O destino relê os dados atuais sem comparar com o número anunciado. | `app/ponto/services/gestao_he.py:475-497`, `app/templates/chamados/painel_gestao.html:108-112`, `app/ponto/views.py:942,961-976` |
| 4 | Existe. A Central ainda reconstrói manualmente a chave do mapa da decisão viva. A função canônica já existe. | `app/ponto/services/gestao_he.py:92-107,492-494` |
| 5 | Parcialmente curado. Testes verificam travessão renderizado e href, mas não seguem esse href. A invalidação de TXT é testada quanto ao número de consultas, sem testar o percurso de reemissão pela Central. | `app/chamados/tests/test_atalho_he_na_central.py:298-305,329-351,372-399` |
| 6 | Existe. Quando todas as empresas de uma competência têm zero, somente a primeira empresa aparece no link. Os testes exigem esse zero único. | `app/ponto/services/gestao_he.py:502-521`, `app/templates/chamados/painel_gestao.html:109-112`, `app/chamados/tests/test_atalho_he_na_central.py:204-215,397-399` |

O item 6 tem uma complicação adicional. A corrente é registrada num conjunto global de competências. Com A na competência 12 e B na 11, ambas zeradas, a competência 11 pode aparecer como zero da empresa A, embora tenha sido a corrente de B que justificou sua publicação. O href corresponde à empresa e competência escritas. `app/ponto/services/gestao_he.py:470-497,502-512`.

### Censo

**Mapa de decisão viva**

- Escritor único do mapa em memória: `estado_por_dia`, consultando `DecisaoHE.objects.vigentes()`. `app/ponto/services/gestao_he.py:87-95`.
- Acessor canônico: `estado_do_dia`. `app/ponto/services/gestao_he.py:98-107`.
- Leitores: enriquecimento da Gestão (`gestao_he.py:272,302`), contador da Central (`gestao_he.py:492-494`), espelho (`app/ponto/services/espelho.py:961-966`), porta de exportação (`app/folha/porta_export.py:205-242,708-712`), retenção individual na exportação (`app/folha/export.py:1113-1137`).

**Mapa de saída das pílulas**

- Escritor único de `por_competencia`, `correntes`, `atalhos`, `recortes`, `pendentes`, `sem_retrato`, `tem_retrato`, `todas_entregues`, `mostrar_empresa`: `pendentes_na_central`. `app/ponto/services/gestao_he.py:470-522`.
- Chamadores de produção: `app/chamados/views.py:796-801`, `app/relatorios/views.py:43-49`.
- Central lê os campos individuais do atalho e `mostrar_empresa`. `app/templates/chamados/painel_gestao.html:108-117`.
- Relatórios lê agregados, recortes e estados de ausência/entrega. `app/templates/relatorios/index.html:117-132`.
- Testes consumidores: `app/chamados/tests/test_atalho_he_na_central.py:66-215,263-420`, `app/relatorios/tests/test_index_enxuto.py:97-118`.

**Total da tela de Gestão**

- Escritores `app/ponto/services/gestao_he.py:263-266,305,369,389`.
- Leitores HTML `app/templates/ponto/gestao_he.html:57,61,83,347`. PDF `app/ponto/views.py:854,858`. Contraprovas da Central `app/chamados/tests/test_atalho_he_na_central.py:326,389,419`.

### Desenho proposto

- Item 4: usar `estado_do_dia(vivo, c['colab'], dia.get('data')) == 'sem_decisao'` na contagem. Alterar `gestao_he.py:493-494`. Testar ausência, autorização, recusa e revogação com igualdade entre pílula e destino. Mutantes: chave invertida, leitura do estado lavrado, ignorar vigência.
- Itens 2 e 5: levar no href o triestado anunciado e validar no GET de destino. Avisar mudança de contagem, ausência/chegada de foto ou entrega interveniente. Alterar `painel_gestao.html:109`, `ponto/views.py:942-976`, `gestao_he.html:42-59`. Testar decisão posterior ao GET da Central, relavra individual, seguimento do travessão e TXT vigente → invalidado → reemitido. Mutantes: omitir comparação, tratar ausente como zero, reler somente o carimbo do lote, ignorar K6. A relavra individual atualiza `relavrado_em`, conservando `calculado_em`. `app/ponto/services/he_pendente_lavrado.py:238-258,287-310`.
- Item 6: decidir o universo que o zero representa. Links individualizados preservam igualdade com o destino. Manter um zero agregado exige explicitar sua abrangência e seu destino. Testar dois zeros de empresas com cortes distintos. Mutante: `itens[:1]`. Alterações em `gestao_he.py:502-522`, `painel_gestao.html:108-112` e testes que hoje exigem zero único. [nao verificado]

Quantidade de ocorrências em produção e de páginas antigas ainda abertas [nao verificado].

### Trechos iniciais

`app/ponto/services/gestao_he.py:92-107`

```python
return {(r['colaborador_id'], str(r['data'])): r['estado']
        for r in DecisaoHE.objects.vigentes()
        .filter(colaborador_id__in=list(ids), data__gte=ini, data__lte=fim)
        .values('colaborador_id', 'data', 'estado')}

# estado_do_dia:
return vivo.get((colab_id, str(data)), 'sem_decisao')
```

`app/ponto/services/gestao_he.py:492-497`

```python
vivo = estado_por_dia([c['colab'] for c in colabs], ini, fim)
pendentes = sum(1 for c in colabs for dia in (c.get('dias') or [])
                if vivo.get((c['colab'], str(dia.get('data')))) is None)
por_competencia.setdefault(chave, []).append({
    'empresa': empresa.pk, 'nome': nome, 'pendentes': pendentes,
})
```

`app/ponto/services/gestao_he.py:504-512`

```python
destaques = [item for item in itens if item['pendentes'] != 0]
if not destaques and (ano, mes) not in correntes:
    continue
rotulo = f'{mes:02d}/{ano:04d}'
pendentes = sum(item['pendentes'] or 0 for item in destaques)
recortes.append({'rotulo': rotulo, 'pendentes': pendentes})
sem_retrato.extend(item['nome'] for item in destaques if item['pendentes'] is None)
atalhos.extend(dict(item, mes=mes, ano=ano, rotulo=rotulo)
               for item in destaques or itens[:1])
```

`app/templates/chamados/painel_gestao.html:109`

```django
<a href="{% url 'ponto:gestao_he' %}?empresa={{ atalho.empresa }}&amp;mes={{ atalho.mes }}&amp;ano={{ atalho.ano }}" class="card-filtro hx-stat hx-stat-fx"
```

`app/ponto/services/he_pendente_lavrado.py:313-319`

```python
def ler(empresa, mes, ano):
    """Retorna (detalhe, hora da gravação do lote completo) ou (None, None)."""
    from ponto import janelas

    ini, fim = janelas.janela_fechamento(mes, ano, empresa)
    x = _snapshots_da_janela(empresa, ini, fim).order_by('-calculado_em').first()
    return (x.detalhe, x.calculado_em) if x else (None, None)
```

Nenhum arquivo alterado e testes não executados. Análise restrita à leitura da cópia. [nao verificado]

## 19/12 18:31 · sessao 40283d0f22dd · - · - · origem=Ronald (tmux)

**1 — Ano inválido:** ainda há troca silenciosa quando o ano explícito fora de 2000–2100 difere do ano corrente da empresa. O mês permanece o solicitado. A pílula produz um endereço correto pelo calendário, mas a entrada pode reinterpretá-lo. Caso natural de fronteira, anterior 12/2101 pendente, corrente 01/2102, abre 12/2102. Na competência corrente 2101, o default também é 2101, logo não há necessariamente divergência. Em 2026, uma URL natural da Central com ano fora da faixa não foi demonstrada. `app/core/sanitiza.py:11-35`, `app/ponto/views.py:936-942`, `app/ponto/services/he_pendente_lavrado.py:330-345`.

**3 — Permissões:** confirmado. Staff passa pela Central sem as permissões específicas de HE, recebe a pílula e encontra 404. Relatórios apresenta vulnerabilidade de navegação equivalente para quem possui apenas `ver_relatorios`. A classe de acesso do decisor foi curada, mas a visibilidade do atalho permanece. Existe precedente de filtragem pelo mesmo juiz em Tarefa do Dia. `app/chamados/views.py:38-41,754-802`, `app/ponto/views.py:918-924`, `app/colaboradores/mixins.py:322-331`, `app/relatorios/views.py:21-57`, `app/chamados/services/tarefa_do_dia.py:1150-1161`.

**7 — Card de Relatórios:** confirmado. O texto discrimina competências, mas o href abre a competência corrente da primeira empresa visível. Pode conduzir a uma decisão sobre outro dia ou empresa, pois a ação posterior usa os dados da tela efetivamente aberta. `app/templates/relatorios/index.html:113-135`, `app/ponto/views.py:925-942,533-540`, `app/colaboradores/queries.py:78-87`, `app/ponto/portas/he.py:226-251`.

Propostas, casos, mutantes, referências de testes e trechos literais foram encaminhados ao agente principal. Incidências em produção [nao verificado]. [nao verificado]

## 19/12 18:31 · sessao cd03c6e029d8 · - · - · origem=Ronald (tmux)

**Itens 2 e 3 continuam presentes.**

- PDF imprime o código cru em dois lugares, nos filtros aplicados e na linha do chamado. O HTML já consome o rótulo canônico. `app/relatorios/pdf_chamados.py:82-90,113-125`, `app/templates/relatorios/historico_chamados.html:122-130`.
- HTML e PDF duplicam os filtros cumulativos. Aceitam qualquer `status` por igualdade, embora o seletor ofereça somente `aberto`, `em_analise`, `resolvido`, `fechado`. `app/relatorios/views.py:790-818,967-991`, `app/chamados/templatetags/chamados_tags.py:89-94`, `app/chamados/catalogo/motor.py:29-31`.
- Gestão possui contrato distinto, com `historico`, `cancelados` e igualdade para outros valores. O chip genérico exibe «Encerrados» para qualquer outro valor. `app/chamados/services/painel.py:300-324`, `app/templates/chamados/painel_gestao.html:156-163`.
- A verificação pública ainda apresenta `filtros_json` integralmente, inclusive seu eventual código de status, como metadado auditável. `app/chamados/views.py:1223-1228,1247-1260`, `app/templates/chamados/verificar_pdf.html:35,50,59-60`.

**Desenho proposto:** unir consulta e leitura dos filtros dos dois endpoints, preservar a representação selecionada de qualquer estado válido e recusar valor desconhecido explicitamente, inclusive no PDF. Consumir `rotulo_de_registro` nas duas apresentações do PDF, mantendo o snapshot e os IDs auditáveis. Gestão preserva seus recortes específicos. `app/relatorios/views.py:758-815,938-1003`, `app/relatorios/pdf_chamados.py:165-177`, `app/chamados/services/verbos.py:170-176`, `app/docs/LEIS-UI.md:68-85`, `app/docs/LEIS.md:60`.

A ampliação permanente das quatro opções do seletor é decisão de desenho. O teste existente fixa explicitamente quatro opções, podendo ser preservado com opção adicional apenas para recorte válido recebido pela URL. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:196-228`.

**Impacto:** [nao verificado]. Consultas somente leitura propostas:

```python
ChamadoColaborador.objects.values(
    'status_local', 'criado_em__date'
).annotate(
    n=Count('id'),
    pessoas=Count('colaborador_id', distinct=True),
)

RegistroPDFAuditavel.objects.filter(
    tipo='historico_chamados', filtros_json__has_key='status'
).values(
    'gerado_em__date', 'filtros_json__status'
).annotate(
    n=Count('id'),
    pessoas=Count('colaborador_id', distinct=True),
    linhas=Sum('total_registros'),
)
```

Campos comprovados em `app/chamados/models.py:52,66,81`, `app/relatorios/models.py:40,48-63`. O segundo levantamento mede emissões auditáveis, enquanto a incidência em visitas HTML permanece [nao verificado].

Classe registrada e aberta em `app/docs/BACKLOG.md:2731`. Os casos de teste e mutantes, referências de entrada e demais detalhes foram enviados ao agente principal.

## 19/12 18:31 · sessao 1f8f00d301e5 · - · - · origem=Ronald (tmux)

**Confirmação herdada continua presente e protegida por teste.** [nao verificado]

- A tela DP exibe a confirmação e permite edital de férias ainda não iniciadas. O botão Editar envia novas datas/dias para `editar_agendamento`, que chama `remarcar_agendamento` e `_trocar_janela`. A nova janela mantém `confirmacao` e `confirmado_em`. O badge continua Confirmado e o botão Enviar permanece indisponível. `app/templates/ferias/_secao_colab.html:117-136`, `app/ferias/urls.py:22`, `app/ferias/views.py:708-757`, `app/ferias/services.py:723-748,758-762`.
- O teste R07 exige que a confirmação e o instante gravados depois da leitura inicial sobrevivam à remarcação. `app/ferias/test_remarcar_limpa_janela_f346.py:107-118`.
- Enviar solicita confirmação e limpa o carimbo. O colaborador vê as datas no Meu Atendimento e confirma ou recusa. O formulário envia somente a ação e o identificador. A porta bloqueia cancelamento, mas não verifica se a janela apresentada ao colaborador continua sendo a mesma. `app/ferias/views.py:938-975,983-1019`, `app/ferias/services.py:897-931`, `app/chamados/views.py:661-664`, `app/templates/ferias/_meu_atendimento_ferias.html:4-14`, `app/ferias/models.py:302-329`.

**Impacto.** Quantidade efetiva em produção [nao verificado]. Consulta somente leitura para o universo atual exposto, com `hoje` da borda:

```python
AgendamentoFerias.objects.filter(
    status='agendado',
    data_inicio__gt=hoje,
    confirmacao__in=['aguardando', 'confirmado', 'recusado'],
).values('confirmacao').annotate(n=Count('pk'))
```

Campos em `app/ferias/models.py:312-329`. O model não registra a janela confirmada. Para o subconjunto de correções administrativas auditadas, procurar `LogAuditoria` com `modelo='AgendamentoFerias'`, `objeto_id=ag.pk`, `criado_em__gt=ag.confirmado_em`, e diferenças de datas/dias entre `valor_antes` e `valor_depois`. `app/core/models.py:295-307`, `app/ferias/views.py:535-550`.

**Lei pendente.** Decidir se mudança efetiva da janela exige nova confirmação, incluindo o alcance da correção administrativa. Resposta de lei específica [nao verificado]. O teste R07 protege a preservação atual. L-130 trata apenas de `PerguntaDisputa`. `app/docs/LEIS.md:153`.

Se a lei exigir confirmação da nova janela, desenho proposto [nao verificado]:

- Resetar somente quando datas/dias mudarem, no escritor único sob a trava, preservando `obs`.
- Validar sob a mesma trava a janela/versão apresentada no formulário e o estado `aguardando`. Reset isolado permite que uma resposta velha seja aceita após reenvio.
- Testar mudança de janela confirmada/aguardando/recusada, edição sem alteração, novo envio e confirmação, resposta antiga após reenvio e preservação de `obs`. Mutantes correspondentes são omissão de cada campo do reset, reset indevido no no-op, aceitação de POST antigo e `save()` completo.
- Arquivos `app/ferias/services.py`, `app/ferias/views.py`, `app/templates/ferias/_secao_colab.html`, `app/templates/ferias/_meu_atendimento_ferias.html`, `app/ferias/test_remarcar_limpa_janela_f346.py` e `app/ferias/test_confirmacao_agendamento.py`. Model/migration se adotada versão durável.

**Obras e leis relacionadas.** FERIAS-CANCELAR-2X está pousada, FERIAS-SALDO-SEM-TRAVA foi absorvida pela HJ-090, HJ-091-FILA-3 registra contadores existentes e FERIAS-2X-FILA mantém itens de concorrência, trilha e relógio. `app/docs/BACKLOG.md:2315-2317,762,2550`. Aplicam-se L-001 origem, L-002 leitores, L-003 medição, L-007 escritor e trilha, L-060 vigia, L-070 mutantes, L-099 dado/estrutura, L-110 regra, L-123 padrão e L-128 Clock Injection. `app/docs/LEIS.md:59-61,65,96,99,124,138,146,152`.

**Trechos para começar**

`app/ferias/services.py:733-746`

```python
vivo.data_inicio, vivo.data_fim, vivo.dias = nova_ini, nova_fim, novos_dias
vivo.aviso_emitido = (nova_ini - hoje).days >= DIAS_AVISO_PREVIO
# ...
vivo.status = status_por_data(nova_ini, nova_fim, hoje)
# ...
vivo.save(update_fields=['data_inicio', 'data_fim', 'dias', 'aviso_emitido', 'status'])
```

`app/ferias/services.py:921-929`

```python
with _tx.atomic():
    vivo, _periodo = _travar_agendamento(ag, AgendamentoFerias.RECUSA_ESCRITA, AgendamentoNaoConfirmavel)
    if acao == 'recusar':
        vivo.confirmacao = 'recusado'
        vivo.save(update_fields=['confirmacao'])
    else:
        vivo.confirmacao = 'confirmado'
        vivo.confirmado_em = timezone.now()
        vivo.save(update_fields=['confirmacao', 'confirmado_em'])
```

`app/ferias/test_remarcar_limpa_janela_f346.py:113-118`

```python
AgendamentoFerias.objects.filter(pk=self.ag.pk).update(
    confirmacao='confirmado', confirmado_em=quando, obs='carimbo F346')
remarcar_agendamento(ag, self.ini + D(days=30), self.ini + D(days=39), 10, hoje=HOJE)
self.ag.refresh_from_db()
self.assertEqual((self.ag.confirmacao, self.ag.confirmado_em, self.ag.obs),
                 ('confirmado', quando, 'carimbo F346'))
```

## 19/12 18:30 · sessao 3be34230bb5e · - · - · origem=Ronald (tmux)

**ENTRADA-DE-OBRA.** CLAUDE.md:233-238 exige confirmar o que já funciona, medir colaboradores e dias afetados e demonstrar que a cura cabe na origem. CORTES.md:736,743 acrescenta medição pela função real e estratificação das causas. A abertura depende da medida, ainda [nao verificado].

**Classe e destino.** app/docs/BACKLOG.md:2292 registra a classe original como entregue. A linha 2293 registra expressamente os oito saldos. O item 3 também herda a classe BO-GESTAO-HE-ACESSO, cujo contrato é `ver_folha OU autorizar_he` (app/docs/BACKLOG.md:1978). O item 8 pertence à lista do DP pelo próprio registro.

**Leis aplicáveis**

- Contador, lista e ação compartilham universo e autoridade. app/docs/LEIS-UI.md:12-29.
- Quem não pode realizar a ação não vê seu botão. app/docs/LEIS-UI.md:39-54.
- Contrato único de filtros e texto originado do mapa do juiz. app/docs/LEIS-UI.md:68-85.
- Competência pela janela da empresa. app/docs/LEIS.md:77,125.
- Competência entregue pelo TXT vigente, não invalidado. app/docs/JUIZES.md:45-47.
- Permissão de tela por `tem_acao`. app/docs/JUIZES.md:56.
- Coerência de píllulas e contadores. app/docs/LEIS.md:124,143.
- Cura na fonte, testemunha pela autoridade única, RED adversarial, medição pela função real e prova pela regra. CLAUDE.md:11-43.
- Padrão Single Source of Truth. app/docs/LEIS.md:146 e app/docs/GLOSSARIO.md:11-12.
- Validação ou aviso simples se suficiente. CLAUDE.md:175-179,233-238.
- Abertura como fatia da obra dona somente após a medida. app/docs/CORTES.md:792.

**Perguntas de lei: 0.** A escrita da chave, preservação de identidade entre href e destino, atualização do aviso e formato de exibição são decisões técnicas subordinadas às leis existentes. CLAUDE.md:199-203,216-222.

## 19/12 18:26 · sessao 921959bd16d7 · PERGUNTA-DUPLA · leitura · origem=Code

RESUMO: achado | proximo: provar a emissao D/D+1 pela porta real e medir colisoes do acervo | onde: app/chamados/services/fio.py:2160

## 1. PERGUNTA-DUPLA — diagnóstico

A cura original do plantio noturno está incorporada à FIO-E0-V4-E1-ENTRADAS. Entretanto, a unicidade das perguntas de marco ainda depende de o emissor fornecer o dia correto. Uma segunda pergunta com D+1 constitui outra identidade perante o índice. `app/docs/BACKLOG.md:2295`, `app/chamados/models.py:4435-4446`.

### Emissores atuais

| Origem | Dia fornecido | Referência |
|---|---|---|
| Detector de anomalias, entrada sem saída | Dia do turno, pelo juiz da batida de entrada | `app/chamados/detector_anomalias.py:29-53` |
| API de batida e sua implementação gêmea | Dia do turno resolvido pelo juiz, depois do registro | `app/api/views.py:627-650,736-758`, `app/api/views_core.py:616-639,725-747` |
| Triagem PWA | Dia do turno da saída sem entrada | `app/ponto/services/triagem_batida.py:659-670,739-755` |
| Fábrica da célula e cartório | Data da célula julgada | `app/chamados/services/fabrica_da_celula.py:160-176,221,303`, `app/ponto/services/cartorio.py:1171` |
| Entradas pendentes | Dia do turno da batida, seguido da classificação da falta | `app/chamados/services/disputa_emissao.py:275-304` |
| Questionário da disputa | GRADE, contexto ou juiz da batida, conforme a origem | `app/chamados/services/disputa_emissao.py:355-478` |
| Repasse de chamados órfãos | Dia do turno da entrada aberta, com caminho residual pelo contexto | `app/chamados/services/disputa_emissao.py:1356-1415` |
| Alertas avançados e alertas de turno | `TurnoMaterializado.data_turno` | `app/ponto/management/commands/processar_alertas_avancados.py:56-65,135,192`, `app/ponto/management/commands/processar_alertas_turno.py:316-321,349,385` |
| Detecção de ausências | Dia julgado | `app/ponto/management/commands/detectar_ausencias.py:718,818,830` |
| Declaração de horário pelo colaborador ou admin | Data do marco da ata, considerando também o turno da véspera | `app/chamados/services/declaracao_texto.py:96-151,323-404,630-710` |

**Ponto residual:** `data_evento_do_contexto` aceita `data_batida` e `entrada_timestamp` quando falta `data_turno`. Esses valores podem representar o dia civil. O repasse ainda consome esse contexto, embora consulte a classificação da falta e a ata antes de emitir. `app/chamados/data_evento.py:16-38`, `app/chamados/services/disputa_emissao.py:1393-1415`.

### Escritores de `data_evento`

O campo é um `DateField`. Pergunta de fato armazena o dia do turno. Conversa possui semântica própria e armazena o dia civil de nascimento. `app/chamados/models.py:3026,3424-3450`.

Existe **um escritor físico**, com quatro caminhos de utilização:

| Caminho | Referência |
|---|---|
| `gravar_dia_do_fato` | `app/chamados/services/fio.py:1072-1083` |
| Nascimento de pergunta de fato | `app/chamados/models.py:3673-3676` |
| Nascimento de conversa | `app/chamados/models.py:3445-3450,3676` |
| Costura de pergunta sem dia | `app/chamados/services/fio.py:1190-1228` |
| Rechaveamento do acervo | `app/chamados/services/fio.py:1313-1384` |

O selo P13 possui allowlist com apenas `gravar_dia_do_fato` e cobra a inexistência de escritores externos. `app/chamados/tests/test_selo_p13_data_evento_porta_unica.py:34-40,139-176`.

### Leitores decisivos

- Leitura do dia pelo juiz de vitalidade C6, tranca e cobertura do marco. `app/chamados/juizes.py:346-350,449,783,861,996-1039,1114,1666`.
- Identidade, deduplicação, fecho do fato e contrato de saída. `app/chamados/models.py:3345-3403,3468-3474`, `app/chamados/services/fio.py:1881-1884,1956-2007,2160-2170,2285-2363`.
- Plantio da resposta, incluindo o ajuste noturno. `app/chamados/services/materializacao.py:615-643,689-768`, `app/chamados/juizes.py:308-338`.
- Vencimento da pergunta. `app/chamados/veredito_lavrado.py:119-145,286`.
- Reconciliação e encerramento pela célula. `app/chamados/reconciliador.py:375,622,1396-1404,1642-1646,2022-2033`.
- Competência, tarefa do dia e filas. `app/chamados/services/competencia_trancada.py:120-155`, `app/chamados/services/tarefa_do_dia.py:280,579-585,666`, `app/chamados/services/pergunta_no_app.py:95-100,149,192`.
- Exposição ao colaborador e admin. `app/api/views.py:1135-1136`, `app/api/views_mensageria.py:584`, `app/chamados/templatetags/chamados_extras.py:15-58`.

**Censo complementar das referências explícitas ao campo**, abrangendo consultas, apresentação e instrumentos:

```text
app/chamados/models.py:416,442-443,3601,3617,3623,4014,4030
app/chamados/juizes.py:83-84,215-216,268,425,721,927,2096,2643-2647
app/chamados/services/fio.py:1058,1190,1205,1242,1267-1268,1287,1348,
  1403,1444,1468,1690,1921,1928,1969,2004,2330,2384,2486,2516,2536,2555
app/chamados/services/disputa_emissao.py:422,443,1202,1594,1731,1760,2358,2420
app/chamados/services/materializacao.py:145,301,562-566,653,864-868,
  1000,1075-1078,1122,1137,1178,1292,2228,2318
app/chamados/services/validacao.py:385,492,544,820,888,901,1107
app/chamados/services/carga_pergunta_viva.py:132,144
app/chamados/services/relavra_via.py:103,154
app/chamados/services/declaracao_texto.py:619
app/chamados/services/fabrica_da_celula.py:148,172
app/chamados/services/passivo_validado.py:111,405,505,636-637
app/chamados/services/aviso_pendencia.py:16
app/chamados/services/historico.py:109
app/chamados/services/cobranca.py:83
app/chamados/services/explicador.py:98,171
app/chamados/services/limbo_folgas.py:196
app/chamados/services/vigia_fio.py:833
app/chamados/services/ordem_perguntas.py:3
app/chamados/rejuncao.py:132,143
app/chamados/canal.py:67,74,81
app/chamados/views_cobrar.py:189
app/ponto/services/veredito_celula.py:170,270
app/ponto/services/dia_do_colab.py:67
app/colaboradores/services/desligamento.py:239
app/colaboradores/services/calendario.py:211,593,602-614
app/folha/previa.py:67-69
mensageria/nucleo/ferramentas.py:127
```

Instrumentos e leitores do acervo:

```text
app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:98,145-164,
  206-212,325,415,439,489,497,537-543
app/chamados/management/commands/backfill_decisoes_pergunta.py:61,70,132,
  145-150,312-313,405,539
app/chamados/management/commands/backfill_fio_morto_e4b.py:92,267-283
app/chamados/management/commands/backfill_veredito_lavrado.py:111
app/chamados/management/commands/dedup_perguntas_fato.py:86-87
app/chamados/management/commands/medir_ramo_slot_celula.py:193,215
app/chamados/management/commands/medir_passivo_slot_celula.py:34,46-47,117,151,154,227
app/chamados/management/commands/encerrar_perguntas_com_fato.py:75
app/chamados/management/commands/estoque_l130_instante_sem_texto.py:57
app/chamados/management/commands/bug_par_103.py:65
app/chamados/management/commands/auditar_invariantes_chamados.py:66-77,151-165,
  286,302,329-377,901-968,1700,1743,1813-1839
app/ponto/management/commands/vigia_plantio_overnight.py:75,86,90
app/ponto/management/commands/mapa_divergencia.py:272-273
```

Templates com leitura direta ou pelo filtro:

```text
app/templates/chamados/partials/modal_fio.html:165-166
app/templates/chamados/partials/_card_atendimento.html:89-92,175
app/templates/chamados/partials/_lote_preview.html:25
app/templates/chamados/meu_atendimento.html:19
app/templates/chamados/disputa_admin.html:26
```

Exaustividade das chamadas indiretas e dinâmicas [nao verificado].

## 2. Ainda pode nascer a pergunta dupla?

**Sim, estruturalmente. A reprodução pelos emissores atuais em produção permanece [nao verificado].**

A distinção decisiva é entre famílias de identidade:

| Família | Chave | Guarda |
|---|---|---|
| MARCO | Colaborador, `data_evento`, motivo, instância | Índice único por marco |
| BATIDA | `batida_origem`, motivo | Índice único por episódio, dentro do horizonte |

`orfao_14h`, `saida_sem_entrada` e faltas de intervalo pertencem à família MARCO. `app/chamados/catalogo/motivos.py:34-49`, `app/chamados/models.py:4403-4446`.

Para MARCO, o caminho é:

1. O emissor entrega D ou D+1. `app/chamados/models.py:3424-3438`.
2. `dia_do_turno_da_linha` aceita o dia pedido, convertido pelo `dia_do_turno_da_celula`. Essa conversão apenas aplica o tipo `DiaDoTurno`. `app/chamados/services/fio.py:2160-2170`, `app/ponto/turnos.py:3099-3104`.
3. A busca pelo fato utiliza o dia recebido. `app/chamados/models.py:3366-3403,3565-3568`.
4. D e D+1 satisfazem chaves diferentes. A trava serializa os atos e o índice permite as duas identidades. `app/chamados/models.py:3499-3504,4435-4440`.
5. O contrato de saída confere a igualdade com o dia recebido pela porta. `app/chamados/models.py:3468-3474`.

A própria validação da resolvedora admite certas diferenças de um dia para costuras de turno noturno. `app/chamados/juizes.py:2599-2611`.

Portanto, **a guarda impede duplicidade da chave e a origem correta impede a duplicação do turno**. Falta comprovar uma guarda que rejeite a origem MARCO datada incorretamente.

## 3. Passivo e resposta de uma das perguntas

### Encerramento existente

A porta é `retratar_para_canonica`, que usa `retratar_duplicata` e `carimbar_identidade`.

- Canônica eleita pela existência de resposta válida, com desempate pelo menor PK. `app/chamados/services/fio.py:1560-1571`.
- Decisões de mérito, episódios distintos e certos registros sem episódio são protegidos. `app/chamados/services/fio.py:1574-1637`.
- Execução sob transação e travas ordenadas. `app/chamados/services/fio.py:1828-1851`.
- A perdedora recebe `via_resolucao='duplicata'` e indicação da canônica em `recusa_motivo`. `app/chamados/services/fio.py:1854-1872`.
- O executor de backfill registra a auditoria da perdedora e do grupo. `app/chamados/management/commands/backfill_decisoes_pergunta.py:363-379`.

### Lacuna específica do passivo D/D+1

A migração do dia do turno detecta outra pergunta no dia correto, declara `FORA colisao` e conserva o registro antigo. Existe teste exigindo esse comportamento. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:168-176`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:183-198`.

O deduplicador atual agrupa pela identidade do fato e limita o fecho ao dia correspondente. Portanto, o agrupamento automático por MARCO pode deixar de reunir as duas datas. `app/chamados/services/fio.py:1881-1884,2285-2307,2454-2523`.

### Quando uma delas é respondida

- A resposta grava texto, instante e ato `RESPOSTA` naquela pergunta. `app/chamados/services/disputa_emissao.py:1700-1740`.
- A validação da hora pode materializar a batida. `app/chamados/services/validacao.py:705-708,759-848`.
- O evento subsequente pode encerrar uma irmã ainda muda, mediante confirmação do próprio marco pela célula e encerramento do dia. Uma irmã já respondida fica protegida dessa passagem. `app/chamados/reconciliador.py:1396-1418,1477-1505`.
- A irmã datada em D+1 pode consultar a célula errada. A resposta dada em D, por si só, não garante seu encerramento. `app/chamados/juizes.py:996-1039`.
- Uma pergunta efetivamente retratada como duplicata fica terminal inclusive quando respondida. `app/chamados/models.py:3950-3984`, `app/chamados/juizes.py:1612-1613`.

Há também absorção por resposta de ausência, cujo universo são as irmãs do mesmo dia. `app/chamados/services/materializacao.py:1110-1138`.

## 4. Respostas da entrada — PERGUNTA-DUPLA

| Pergunta | Resposta |
|---|---|
| Já faz? | Parcialmente. Emissão centralizada, semântica do turno e unicidade por família existem. A colisão entre dois dias permanece possível na porta MARCO. `app/chamados/services/fio.py:1072-1083,2160-2170`, `app/chamados/models.py:4435-4446`. |
| Quanto afeta? | O dado histórico identifica dois pares, 47199/47210 e 53458/53628, além da batida 147824 no passivo. Quantidade atual [nao verificado]. `app/docs/BACKLOG.md:3449`, `app/docs/RELATO-ARQUIVO.md:46706`. |
| Cabe na origem? | Sim, para nascimento. Validar o dia pelo testemunho da batida ou da célula na entrada da porta existente. O passivo exige reconciliação com trilha. `app/chamados/services/fio.py:2160-2170,1313-1384,1828-1872`. |
| Classe já curada ou outra obra? | A emissão original está fechada pela E1. A deduplicação de mesma identidade consta fechada em PERGUNTA-DUPLICATA-1110. A absolvição pela data errada permanece registrada em ABSOLVIDA-PELA-FOLGA. `app/docs/BACKLOG.md:2295,2571,2704,2740-2741`. |

O RELATO histórico registra o ensaio verde da pergunta dupla e o mutante `dia+1` vermelho. A presença daquele teste nominal na cópia atual [nao verificado]. Há testes disponíveis do plantio noturno e de dois turnos distintos. `app/docs/RELATO-ARQUIVO.md:46688`, `app/chamados/tests/test_plantio_noturno_mais1.py:78-144`.

### Consulta somente leitura em produção

Medir primeiro colisões identificáveis pela fonte inequívoca do turno, usando o classificador existente.

```python
from chamados.models import PerguntaDisputa
from chamados.management.commands.migrar_data_evento_dia_do_turno import (
    classificar,
)

qs = PerguntaDisputa.objects.filter(
    motivo="orfao_14h",
    tipo_resposta="hora",
    conversa=False,
    data_evento__isnull=False,
).exclude(
    via_resolucao__in=PerguntaDisputa.VIAS_FORA_DO_FATO,
).select_related("disputa__colaborador", "celula").prefetch_related("decisoes")

colisoes = [
    linha for linha in classificar(list(qs))
    if linha.get("fora", "").startswith("colisao")
]
```

Campos e classificação conferidos em `app/chamados/models.py:3012-3052,3102-3105,4311`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95-177`.

Para ampliar a sonda ao acervo, agrupar as linhas por `colaborador_id`, `motivo`, `instancia_marco` e procurar datas consecutivas. São **candidatas**, pois dois plantões distintos podem legitimamente produzir duas perguntas. Confirmar pelo juiz do turno e contar vitalidade pelo C6. `app/chamados/models.py:3036-3038`, `app/ponto/turnos.py:3070-3096`, `app/chamados/juizes.py:1595-1666`.

A batida passiva pode ser consultada separadamente:

```python
from ponto.models import Batida

Batida.objects.filter(pk=147824).values(
    "pk", "colaborador_id", "timestamp", "tipo", "origem",
    "aprovada", "retratada_em",
    "pergunta_origem_id", "pergunta_origem__data_evento",
)
```

`app/ponto/models.py:27-29,45-50,68-84`.

O classificador isolado faz leitura. O comando completo de migração em modo dry simula escritas com rollback, portanto fica fora desta sonda exclusivamente de leitura. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:5-6,130-177`.

Resultado das consultas [nao verificado].

## 5. COMP11-EVENTO-SEM-DESDE

**Verde quanto à regra temporal.** As 12 células de 19–20/11, considerando o ato em 18/11, pertencem ao futuro daquele ato. O registro descreve movimento idêntico na base anterior à cura. `app/docs/BACKLOG.md:3434`, `app/docs/RELATO-ARQUIVO.md:44954`.

O suplemento de cadastro futuro seleciona células:

- De origem `gerada`.
- Estritamente posteriores a `hoje`.
- A partir de `desde`, quando informado.
- Limitadas às células já existentes.

`app/ponto/services/cadastro_futuro.py:8-34`.

Os chamadores de template e troca de município podem omitir `desde`. O evento de atributo respeita o vínculo dono do dia e utiliza a porta existente. `app/escala/services/cadastro_tipo.py:363-373`, `app/colaboradores/services/vinculo.py:986-999`, `app/ponto/services/cadastro_futuro.py:37-67`.

A vigência do vínculo continua obrigatória. `app/escala/models.py:1007-1013`, `app/escala/alimentacao.py:213-225`.

Pode haver alteração do previsto de competência aberta, porque a própria porta encaminha o efeito mensal. A célula futura fica fora do julgamento corrente pelo cartório. Impacto financeiro das 12 células [nao verificado]. `app/ponto/portas/celula.py:531-549,567-581,611-627`.

A guarda da competência entregue lê o TXT vigente ou holerite publicado. `app/folha/export.py:709-740`, `app/ponto/portas/celula.py:248-251,337-364`.

| Pergunta da entrada | Resposta |
|---|---|
| Já faz? | Sim. Alcance futuro com guarda de origem, vigência e dono. `app/ponto/services/cadastro_futuro.py:23-67`. |
| Quanto afeta? | 12 células, seis colaboradores no registro histórico. Atual [nao verificado]. `app/docs/BACKLOG.md:3434`. |
| Cabe em aviso ou validação? | A guarda temporal existente já responde ao caso. O vigia existente mede divergência de cadastro futuro. `app/ponto/services/vigia_cadastro_futuro.py:24-99`. |
| Classe curada ou outra obra? | A obra responsável é BUG-CADASTRO-NAO-ALCANCA-O-FUTURO e seu RESIDUO. `app/docs/BACKLOG.md:3431-3434`. |

Consulta de leitura para medir universo exposto e divergências atuais:

```python
from datetime import timedelta
from ponto.services.cadastro_futuro import alcance_celulas_geradas
from ponto.services.vigia_cadastro_futuro import medir

qs = alcance_celulas_geradas(hoje=hoje)
qs.count()
qs.order_by().values("colaborador_id").distinct().count()

medir(hoje + timedelta(days=1), None, hoje=hoje)
```

`app/ponto/services/cadastro_futuro.py:8-34`, `app/ponto/services/vigia_cadastro_futuro.py:24-99`.

Para procurar reescritas históricas candidatas, consultar `CelulaDia` com `origem='gerada'`, `data` entre 19–20/11 e `regenerada_em__date=18/11`, cruzando a auditoria `acao='regenerar_celulas_vinculo'`. A reprodução exata daquele DRY requer a foto histórica da base. `app/escala/models.py:1840-1880`, `app/core/models.py:285-310`, `app/ponto/portas/celula.py:439-457`.

## 6. Desenho mínimo para o construtor

### Emissão

1. Construir primeiro o RED de dois emissores, alternando a ordem. Instrumentar o dia entregue às portas de emissão. `app/chamados/services/disputa_emissao.py:355-478,1356-1415`.
2. Caso reproduzido, validar a origem do dia MARCO pelo juiz da batida ou pela célula da ata. O sítio comum de validação é `dia_do_turno_da_linha`, aproveitando os testemunhos existentes. `app/chamados/services/fio.py:2138-2170`, `app/escala/servico_jornada.py:495-510`.
3. Data sem testemunho suficiente deve produzir recusa identificável e trilha. A fila PLANTIO-SILENCIO-SEM-DIA já registra a necessidade de aviso. `app/docs/BACKLOG.md:2796`, `CLAUDE.md:26-28`.

### Passivo

Quando houver prova de que D e D+1 representam o mesmo marco, tratar a colisão pelo mecanismo de retratação e rechaveamento existente, sob um ato transacional.

Se a canônica eleita estiver em D+1, a sequência proposta é retratar a perdedora, rechavear a canônica para D e reverter o ato inteiro caso haja recusa. Preservar mérito, horizonte e entrega. A integração dessa sequência para MARCO em dias distintos ainda exige prova pelo RED. `app/chamados/services/fio.py:1313-1384,1560-1655,1828-1872`.

Campos envolvidos:

| Campo | Escritor | Leitores principais |
|---|---|---|
| `data_evento` | `fio.gravar_dia_do_fato` | Censo da seção 1 |
| `via_resolucao`, `materializada_em`, `materializada_por`, `recusa_motivo` | `carimbar_identidade` | C6, identidade e critérios do backfill. `app/chamados/models.py:3950-4006,4265`, `app/chamados/juizes.py:1595-1631` |
| `celula` no rechaveamento | `fio.rechavear_data_evento` | Fecho, reconhecimento do marco e reconciliação. `app/chamados/services/fio.py:1348-1384`, `app/chamados/juizes.py:996-1039`, `app/chamados/reconciliador.py:622` |

A proposta reutiliza os campos e portas existentes. A batida 147824 segue a classificação de passivo BATIDA para tratamento administrativo. `app/docs/RELATO-ARQUIVO.md:46688`, `app/docs/LEIS.md:124`.

### Testes pela regra e mutantes propostos [nao verificado]

| Caso | Resposta da regra | Mutante que deve morrer |
|---|---|---|
| E às 19h de D, saída faltante, detector e cartório em ordens alternadas | Uma pergunta `orfao_14h`, data D | Emissor usa D+1 |
| Resposta 07h ao marco do turno noturno | Saída plantada em D+1 | Soma +1 novamente |
| Dois turnos realmente distintos com saída faltante | Duas perguntas | Dedup apenas por colaborador e motivo |
| Duas emissões concorrentes do mesmo marco | Um fato | Retirar trava ou unicidade |
| Passivo D/D+1, ambas mudas, fonte inequívoca | Uma canônica, uma retratada, trilha 

[truncado em 20000 de 26708 caracteres]

## 19/12 18:26 · sessao 274386b583a9 · GPS-ESTADO-NA-TELA · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e corrigir a captura na origem | onde: app/templates/ponto/bater_ponto_v2.html:197-220

## 1. Os três fatos do registro continuam presentes?

| Fato de 10/11 | Situação na cópia atual | Evidência |
|---|---|---|
| Selo verde após falha de GPS | **Sim.** Depois de uma leitura bem-sucedida, a falha retorna sem atualizar selo ou coordenadas. | `app/templates/ponto/bater_ponto_v2.html:212-218` |
| Hora do aparelho usada como hora da captura | **Sim.** Tanto a captura inicial quanto a renovação usam `Date.now()`. | `app/templates/ponto/bater_ponto_v2.html:201,320,339` |
| Precisão e hora da captura perdidas na sincronização | **Sim.** Ambos os campos entram no IndexedDB, mas ficam fora do POST de sincronização. | `app/static/pwa.js:113-119,143-157` |

**Achado adicional:** a hora da captura sequer possui campo correspondente no modelo `Batida`. Acrescentá-la somente ao POST deixaria a persistência incompleta. `app/ponto/models.py:28,63-85`

O vínculo criptográfico entre a cópia fornecida e o hash informado não pôde ser conferido por Git. [nao verificado]

## 2. Telas que servem a batida hoje

| Caminho | Tela e responsável |
|---|---|
| Dashboard principal do colaborador | `dashboard_colaborador_v2.html`, cujo botão abre `/ponto/bater-v2/`. `app/core/views.py:269-270`, `app/templates/core/dashboard_colaborador_v2.html:31` |
| `/ponto/bater-v2/` | `bater_ponto_v2.html`, com JavaScript inline, Leaflet local e `pwa.js`. `app/ponto/urls.py:12`, `app/ponto/views.py:374-375`, `app/templates/ponto/bater_ponto_v2.html:136-145` |
| `/ponto/bater/` | Triagem `apto`, `turno_regularizar`, `fora_horario` ou `turno_confirmar`, segundo o contexto. A v2 encaminha pendências para essa rota. `app/ponto/views.py:244-254,376`, `app/templates/ponto/bater_ponto_v2.html:64-74` |
| Template antigo | `bater_ponto.html` permanece na árvore, com implementação própria de GPS. Seu uso por uma rota atual está [nao verificado]. `app/templates/ponto/bater_ponto.html:286-310` |

### As duas cascas

- `base.html` e `base_app.html` carregam `pwa.js`. `app/templates/base.html:20`, `app/templates/base_app.html:20`
- A v2 e a base da triagem herdam literalmente `base.html`. Existe um seletor geral `base_tpl`, mas esses templates utilizam herança fixa. `app/templates/ponto/bater_ponto_v2.html:1`, `app/templates/ponto/triagem/base_triagem.html:1`, `app/core/context_processors.py:194-210`
- O teste das duas cascas substitui deliberadamente a base pelo loader de teste. Isso prova a composição pretendida sob ambas as bases. `app/ponto/tests/test_l030_templates_renderizados.py:14-37`
- O service worker inclui `/ponto/bater/` no tratamento de navegação offline e delega a sincronização à página. `app/static/sw.js:67-85,112-131`

**Quem efetivamente usa cada caminho em produção:** [nao verificado]. O dado raspado fornecido contém o registro da obra, sem eventos, usuários ou contagens de utilização.

## 3. O que o colaborador vê atualmente

| Estado | V2 | Triagem apta |
|---|---|---|
| Obtendo | “aguardando GPS” na abertura. | Captura silenciosa inicialmente. No clique online, “Obtendo localizacao...”. |
| Atual | “dentro do posto”, “fora do raio”, “localização obtida” ou “GPS fraco” acima de 200 m. | “Localizacao obtida”, verde, quando latitude e longitude são verdadeiras. | [nao verificado]
| Negado | Primeira falha mostra orientação sobre permissão e selo “sem GPS”. | Erro silencioso na captura inicial e aviso genérico durante o envio. |
| Indisponível | “GPS indisponível”. Se a API de geolocalização inexiste, permanece aguardando. | “Sem GPS - registrando para revisao”. Offline, aviso apresentado uma vez. |
| Desatualizado | Mantém a leitura anterior e pode conservar o selo verde. | Pode exibir verde com coordenadas antigas após falhar a renovação. | [nao verificado]

Fontes da tabela: `app/templates/ponto/bater_ponto_v2.html:95,197-254,315-342`, `app/templates/ponto/triagem/base_triagem.html:53-73`, `app/templates/ponto/triagem/apto.html:198-238,275-282`.

A v2 ainda apresenta dois problemas de coerência:

- Uma renovação bem-sucedida no clique atualiza as coordenadas sem redesenhar o mapa e o selo. `app/templates/ponto/bater_ponto_v2.html:339`
- Entre o POST e uma falha de rede, uma captura em segundo plano pode alterar a precisão e a hora globais. A fila então recebe coordenadas locais combinadas com metadados de outra leitura. `app/templates/ponto/bater_ponto_v2.html:357-377`

A falta de GPS permite seguir ao POST ou à fila, conforme a regra vigente. `app/templates/ponto/bater_ponto_v2.html:336-342,377,390`, `app/templates/ponto/triagem/apto.html:225-235,275-282`, `app/docs/LEIS.md:78`

## 4. Escritores e leitores dos campos

### Da captura ao banco

| Campo | Escritores e transporte | Persistência e significado |
|---|---|---|
| `latitude`, `longitude` | Capturas v2 e triagem, formulário web, POST API e fila PWA. | Decimal com sete casas, nullable. Coordenadas em graus. |
| `gps_accuracy` | `pos.coords.accuracy`. V2 arredonda no POST online. Triagem online omite. Fila recebe o valor, mas sincronizador omite. | Float nullable, incerteza em metros. |
| `gps_captured_at` | As telas guardam `Date.now()` em milissegundos. O helper público PWA retorna a hora do callback em ISO. A fila armazena `capturedAt`. | Campo ausente em `Batida`. |
| `timestamp` | Servidor web ou decisão de `hora_do_aparelho` na API. | Instante efetivo da batida. |
| `timestamp_dispositivo` | Fila PWA gera ISO da hora do aparelho. A API interpreta e preserva o instante recebido. | Hora bruta da batida informada pelo aparelho. |
| `timestamp_gap_ms`, `sincronizado_em` | A fila calcula e guarda o gap localmente. O sincronizador atual não envia esses campos ao escritor. | Campos nullable existentes, respectivamente diferença em ms e recepção no servidor. |

Fontes: `app/templates/ponto/bater_ponto_v2.html:200-203,222-224,339,363-390`, `app/templates/ponto/triagem/base_triagem.html:59-66`, `app/templates/ponto/triagem/apto.html:86-92,203-235,282`, `app/static/pwa.js:107-157,289-303`, `app/ponto/models.py:28,63-85`, `app/api/hora_do_aparelho.py:124-153`.

### Portas de escrita

1. **Web:** `ponto/views.py` lê o formulário e chama `ramo_registrar_es`. A confirmação de turno guarda apenas latitude e longitude na sessão e recupera cada coordenada separadamente. Outra perda possível de precisão e associação entre campos. `app/ponto/views.py:287-292,334-370`, `app/ponto/services/triagem_batida.py:503-523,715-728`
2. **API UI:** `api/views.py` lê latitude, longitude e `gps_accuracy` ou `accuracy`. `app/api/urls.py:67`, `app/api/views.py:427-429,659-673`
3. **API core:** implementação correspondente de `views_core.py`, com os mesmos campos. `app/api/urls_core.py:5,14`, `app/api/views_core.py:411-413,648-662`

As três convergem em `registrar_batida`. O escritor transforma vazio e não numérico em `None`, preserva zero, faz deduplicação e cria a batida. A lista de campos modificáveis posteriormente não inclui GPS. `app/ponto/registro_batida.py:5-24,171-224,297-300`

Plantios por materialização e regularização também utilizam o escritor, omitindo os campos GPS. `app/chamados/services/materializacao.py:1685-1695,1809-1821`, `app/chamados/services/regularizacao_ext.py:67-73`

### Do banco aos consumidores

| Leitor | O que lê e faz |
|---|---|
| Geofence | Coordenadas, precisão e posto efetivo. Classifica posição e cria alertas. `app/ponto/services/geofence.py:254-353` |
| Chamados | Recebem coordenadas, distância, raio e referência à batida no `contexto_json`. `app/ponto/services/geofence.py:344-401` |
| Feeds e contador offline | Perguntam ao juiz `tem_gps`. `app/templates/core/_d2_feed.html:16-19`, `app/templates/ponto/batidas_offline_pendentes.html:95-100`, `app/ponto/views.py:495` |
| Modal e relatório geográfico | Leem o par do contexto pelo filtro `par_tem_gps`. `app/templates/chamados/partials/modal_fio.html:523`, `app/templates/chamados/partials/_relatorio_geo.html:31-33` |
| Dashboard e detalhes | JSON da batida fornece coordenadas e hora da batida. O mapa JS testa o par diretamente. `app/core/views.py:994-1023`, `app/templates/core/dashboard2.html:250-253,295-296` |
| Fio do colaborador | Exibe coordenadas e hora da batida. `app/chamados/views.py:727-738`, `app/templates/chamados/fio_colaborador.html:120-130` |
| Painel situacional | Lê coordenadas e precisão e utiliza a classificação de posição. `app/colaboradores/painel_cell.py:37,54-57`, `app/colaboradores/services/situacional.py:135-142`, `app/colaboradores/views.py:2633-2651` |
| Drawer, histórico e vínculo | Ainda existem predicados próprios sobre presença de coordenadas. `app/colaboradores/services/drawer.py:68`, `app/colaboradores/services/detalhe.py:22,53,82-83`, `app/ponto/services/vinculo_na_lista.py:50-57` |

### Unidade, hora e significado coincidem?

**Parcialmente.**

- A precisão é expressa em metros. O front usa limiar de GPS fraco de 200 m, enquanto o juiz do servidor usa 100 m e considera também `distancia - accuracy`. Portanto, selo visual de localização e classificação do geofence representam perguntas diferentes. `app/templates/ponto/bater_ponto_v2.html:197,240-253`, `app/ponto/services/geofence.py:23,95-123`
- O juiz `tem_gps` considera uma coordenada zero, nula ou um par parcial como ausência de GPS. A v2 verifica principalmente nulidade. `app/ponto/services/geofence.py:126-145`, `app/templates/ponto/bater_ponto_v2.html:212,336`
- As horas apresentadas nos relatórios e na lista offline correspondem à batida, ao dispositivo ou à sincronização. A hora específica da posição inexiste na persistência atual. `app/templates/ponto/batidas_offline_pendentes.html:66-90`, `app/ponto/models.py:63-85`
- O acompanhamento periódico por `PingGeo` constitui entidade própria. Possui precisão e campos temporais próprios. `app/static/pwa.js:392-423`, `app/ponto/models.py:1041-1063`

## 5. Quatro perguntas da entrada

| Pergunta | Resposta |
|---|---|
| Já faz? | **Não integralmente.** Os três defeitos continuam provados pela leitura. `app/templates/ponto/bater_ponto_v2.html:201,212,339`, `app/static/pwa.js:143-157` |
| Quanto afeta? | Colaboradores, dias e batidas em produção [nao verificado]. |
| Cabe na origem? | Sim. Estado e leitura indivisível na captura, aviso derivado desse estado, transporte completo e validação no escritor existente. `app/templates/ponto/bater_ponto_v2.html:197-220`, `app/static/pwa.js:107-157`, `app/ponto/registro_batida.py:10-24` |
| A classe já foi curada? | Parcialmente. O juiz de presença de GPS já nasceu. Os leitores divergentes restantes pertencem à BO-0611-05-TEM-GPS-LEITORES. GPS-ESTADO-NA-TELA segue registrada como complemento. `app/docs/JUIZES.md:58-62`, `app/docs/BACKLOG.md:2736-2737` |

A ENTRADA-DE-OBRA exige colaboradores e dias medidos. Abaixo de dez colaboradores, sem dinheiro incorreto exportado, prevê saída simples. O dado recebido não permite concluir essa classificação. `CLAUDE.md:233-238`

### Consulta somente leitura para produção

Proposta de sonda de 30 dias por canal, usando `tem_gps` real e somente campos existentes em `Batida`. `app/ponto/models.py:28,50-85`, `app/ponto/services/geofence.py:126-145`, `app/docs/LEIS.md:61`

```python
from collections import defaultdict
from datetime import timedelta
from django.utils import timezone
from ponto.models import Batida
from ponto.services.geofence import tem_gps

fim = timezone.now()
ini = fim - timedelta(days=30)

linhas = Batida.objects.filter(
    origem="app", criado_em__gte=ini, criado_em__lt=fim
).values_list(
    "canal", "colaborador_id", "timestamp",
    "timestamp_dispositivo", "criado_em",
    "latitude", "longitude", "gps_accuracy",
)

medida = defaultdict(lambda: [0, set(), set()])

for canal, colab, ts, dispositivo, criado, lat, lon, acc in linhas.iterator():
    dia = timezone.localtime(ts).date()
    gps = tem_gps(lat, lon)
    atraso = (
        dispositivo is not None
        and criado - dispositivo > timedelta(minutes=5)
    )

    grupos = ["total"]
    if not gps:
        grupos.append("sem_gps")
    if gps and acc is None:
        grupos.append("gps_sem_precisao")
    if atraso:
        grupos.append("possivel_offline")
    if atraso and gps and acc is None:
        grupos.append("possivel_offline_sem_precisao")

    for grupo in grupos:
        r = medida[(canal, grupo)]
        r[0] += 1
        r[1].add(colab)
        r[2].add((colab, dia))

for chave, (n, colabs, colabs_dias) in medida.items():
    print(chave, n, len(colabs),
          len({dia for _, dia in colabs_dias}),
          len(colabs_dias))
```

O atraso de cinco minutos é aproximação para selecionar possíveis sincronizações tardias. A API grava tanto a batida PWA online quanto a sincronizada com `origem='app'` e canal `pwa`. `app/static/pwa.js:140-158`, `app/api/views.py:659-672`, `app/ponto/registro_batida.py:83-92`

A quantidade de selos verdes indevidos, capturas antigas, sincronizações rápidas e leituras efetivamente perdidas permanece [nao verificado]. Faltam estado da captura, instante original e identificador do fluxo offline no registro persistido.

## 6. Desenho mínimo para o construtor

**Padrão: Single Source of Truth.** `app/docs/BACKLOG.md:2736-2737`, `app/docs/GLOSSARIO.md:11`

| Alteração proposta | Arquivos e pontos de partida |
|---|---|
| Uma autoridade cliente para a leitura, contendo estado, latitude, longitude, precisão e instante da posição. | `app/static/pwa.js:289-303`, `app/templates/ponto/bater_ponto_v2.html:197-220`, `app/templates/ponto/triagem/base_triagem.html:53-73` |
| Selo e mapa consumirem a mesma leitura, incluindo falhas e envelhecimento. Utilizar os 60 segundos já empregados para solicitar renovação. | `app/templates/ponto/bater_ponto_v2.html:226-254,315-342`, `app/templates/ponto/triagem/apto.html:216-227` |
| Congelar os quatro campos juntos por toque. Usar essa mesma leitura no POST, na falha de rede e na fila offline. | `app/templates/ponto/bater_ponto_v2.html:357-390`, `app/templates/ponto/triagem/apto.html:216-235,282` |
| Transportar precisão e captura no multipart, preservando a precisão numérica e arredondando apenas sua apresentação. | `app/static/pwa.js:107-157` |
| Preservar o conjunto completo no formulário e na confirmação de turno. | `app/templates/ponto/triagem/turno_confirmar.html:11-13`, `app/ponto/views.py:287-292,337-347`, `app/ponto/services/triagem_batida.py:503-523` |
| Receber os metadados nas três portas, sanitizá-los no escritor e persistir a captura em um `DateTimeField` nullable com migração. | `app/api/views.py:427-429,659-673`, `app/api/views_core.py:411-413,648-662`, `app/ponto/services/triagem_batida.py:715-728`, `app/ponto/registro_batida.py:10-24`, `app/ponto/models.py:63-65` |

**Decisões técnicas propostas:**

- Usar `pos.timestamp` e serialização ISO UTC para o instante da posição. Os demais relógios conservam seus significados atuais. `app/templates/ponto/bater_ponto_v2.html:201,339`, `app/api/hora_do_aparelho.py:124-153`
- Expor o estado desatualizado e identificar a última leitura disponível. Preservar seu transporte conforme a semântica vigente da batida. `app/templates/ponto/bater_ponto_v2.html:336-342`, `app/docs/CORTES.md:572`
- Identificar novas entradas da fila com origem comprovada do timestamp. Entradas antigas carregam horas de callback e podem ter metadados misturados. Para elas, preservar a sincronização anterior, com captura desconhecida. `app/static/pwa.js:113-119`, `app/templates/ponto/bater_ponto_v2.html:201,357-377`

O efeito esperado de recuperar a precisão é que o juiz volte a dispor da incerteza real para classificar posições. A regra **sem GPS grava** permanece aplicável. `app/ponto/services/geofence.py:95-145`, `app/docs/LEIS.md:78`

## 7. Casos e mutantes necessários

Proposta de RED antes da alteração. Execução neste hash [nao verificado].

| Caso | Resposta esperada pela regra | Mutante que deve reprovar |
|---|---|---|
| API GPS inexistente | Indisponível. Batida segue. | Retorno silencioso mantendo “aguardando”. |
| Permissão negada inicialmente | Negado. Batida segue sem coordenadas. | Erro vira sucesso ou impede envio. |
| Timeout sem leitura | Indisponível. POST ou fila segue. | Exigir confirmação de GPS. |
| Sucesso, envelhecimento e nova falha | Desatualizado, com aviso sobre a leitura anterior. | `if(gpsLat!=null)return` conserva verde. | [nao verificado]
| Leitura em cache de 25 segundos | Captura conserva o instante original. | Substituir `pos.timestamp` por `Date.now()`. |
| Renovação bem-sucedida no toque | Mapa, selo e payload correspondem à renovação. | Atualizar somente coordenadas. |
| Nova captura durante POST que falha | Fila conserva os quatro campos congelados no toque. | Ler novamente `_gpsAccuracy` e `_gpsCapturedAt`. |
| Precisão zero ou decimal | Preservação do valor válido nas portas. | `or None` descarta zero numérico ou arredondamento no transporte. |
| Offline, depois reconexão | Precisão e captura chegam ao banco. | Omitir um dos campos do multipart ou do escritor. |
| Fila antiga | Sincroniza sem fabricar hora de captura. | Converter hora antiga do callback em captura certificada. |
| Confirmação de turno | Coordenadas e metadados pertencem à mesma leitura. | Recuperar latitude e longitude isoladamente. |

Arquivos-alvo dos casos: `app/templates/ponto/bater_ponto_v2.html:197-220,315-397`, `app/templates/ponto/triagem/apto.html:198-282`, `app/static/pwa.js:107-157`, `app/ponto/services/triagem_batida.py:503-523`, `app/api/views.py:429`, `app/api/views_core.py:413`.

## 8. Selos, smokes e clique antes de subir

| Selo existente | Cobertura |
|---|---|
| `app/ponto/tests/test_l030_forma_js.py:31-112` | Impede barreira GPS antes do POST e dos dois caminhos de fila. Tem mutantes com `return` e `hxConfirmar`. |
| `app/ponto/tests/test_l030_templates_renderizados.py:14-37` | Renderiza v2 e triagem apta nas duas cascas e repete a prova de ausência de barreira. |
| `app/api/tests/test_gps_obrigatorio.py:19-41` | Batida sem GPS retorna sucesso, grava nulos e fica sem log de recusa GPS. |
| `app/api/tests/test_l030_batida_pela_porta.py:31-96` | Exercita os dois kernels, incluindo ausência, zero e par parcial. |
| `app/ponto/tests/test_bo061105_tem_gps_juiz_unico.py:149-178,223-255,281-289` | Presença de geolocalização nos leitores curados, com mutantes de nulidade e do juiz. |
| `app/ponto/tests/test_geofence_sinal_ruim.py:41-50` | Classificações com precisão boa, ruim e posição dentro. |
| `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:30-33,141-170` | Chromium nas duas cascas, confirmação visual da resposta do servidor. |
| `app/ponto/tests/test_camera_alternativa_previa.py:51-55,178` | Câmera alternativa e prévia. |
| `app/core/tests/test_pwa_endpoints.py:42-66` | Existência das URLs chamadas pelo PWA. |
| `app/core/tests/test_sw_casca_versao.py:35-126` | Versionamento do service worker, incluindo `pwa.js`. |
| `app/core/tests/test_smoke_chromium.py:151-208`, `bin/node_check.sh:11-20,33-47` | Piso mecânico Chromium e sintaxe de JS estático. |

Os stubs de câmera e confirmação atuais simulam GPS bem-sucedido sem `pos.timestamp`. Precisam fornecer o instante explícito para a nova prova. `app/ponto/tests/test_camera_alternativa_previa.py:51-55`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:30-33`

**Pouso exige clique do Ronald.** O registro determina smoke nas duas cascas e iPhone/PWA. A alteração toca arquivos nominalmente classificados como A e o caminho `ponto/`, sujeito ao rito atual de mão única. Censo, mutantes, Codex, opus final, suite verde e deploy pela porta prevista. `app/docs/BACKLOG.md:2737`, `app/docs/LEIS.md:100-101`, `app/docs/CORTES.md:575-577`, `CLAUDE.md:158-174`

Roteiro de clique proposto: permitir GPS, negar permissão, perder sinal após sucesso, tirar selfie, bater sem GPS, perder rede durante envio, reabrir conexão e conferir a fila. Cobertura motivada por `app/templates/ponto/bater_ponto_v2.html:197-220,315-397` e `app/static/pwa.js:107-181`.

## 9. Lei

[truncado em 20000 de 23352 caracteres]

## 19/12 18:24 · sessao 0b411792ce8b · PRE-VETO-DA-TELA-DO-COLAB-NAO-LE-A-ABSOLVICAO-DO-BUG-107 · leitura · origem=Code

RESUMO: achado | proximo: medir os POSTs web e as recusas do pre-veto, depois RED pela porta web | onde: app/ponto/views.py:2672

## 1. Onde está o defeito

O achado de 20/10 continua presente na cópia.

- **View:** `submeter_ausencia`, em `app/ponto/views.py:2614`.
- **Pré-veto:** chamada de `ausencia_sobrepoe`, em `app/ponto/views.py:2672`.
- **Rota:** `/ponto/ausencias/submeter/`, registrada em `app/ponto/urls.py:66` e `app/config/urls.py:29`.
- **Autorização:** usuário autenticado com colaborador vinculado. A view obtém o colaborador da sessão e recusa usuário sem vínculo. `app/ponto/views.py:2613-2619`.
- O middleware também aplica o portão de plataforma, incluindo restrições ao navegador Android e exceções para sessões do aplicativo. `app/core/middleware.py:240-295`.

**Existe caminho pela interface.** O dashboard do colaborador renderiza `dashboard_colaborador_v2.html`, que oferece o botão **Ausência**, na seção Solicitações. O formulário possui POST próprio, com CSRF e upload. `app/core/views.py:269-270`, `app/templates/core/dashboard_colaborador_v2.html:75-91`, `app/templates/ponto/submeter_ausencia.html:16-17`.

O endpoint do aplicativo é `/api/ausencias/`, e chama diretamente `criar_ausencia`. `app/api/urls.py:82`, `app/api/views.py:1791-1800`.

## 2. As duas decisões

### Pré-veto web

`ausencia_sobrepoe` devolve a última ausência não rejeitada que intersecta o intervalo solicitado, ordenada por data e PK. Considera intervalos fechados, dias únicos e ausências existentes em aberto. `app/ponto/turnos.py:2941-2988`.

A view recusa se houver qualquer resultado, independentemente do tipo solicitado. `app/ponto/views.py:2671-2675`.

### Porta de gravação

`criar_ausencia` valida o cadastro, deriva o intervalo e abre a transação com trava do colaborador. `app/ponto/services/ausencia.py:418-486`.

A decisão sobre sobreposição é feita por `linha_que_veta`, que consulta todas as linhas do intervalo. A absolvição do BUG 107 permite um tipo que abona sobre uma `falta`. Basta uma linha não absolvida para recusar o lançamento. `app/ponto/precedencia.py:136-180`, `app/ponto/services/ausencia.py:590-615`.

| Caso | Pré-veto web | Porta de gravação |
|---|---|---|
| Atestado abonável sobre falta aprovada | Recusa | Aceita |
| Atestado sobre várias faltas | Recusa | Aceita |
| Atestado sobre falta e outro atestado | Recusa, podendo nomear a falta | Recusa, nomeando a linha que efetivamente veta |
| Falta sobre falta | Recusa | Recusa |
| Somente ausência rejeitada | Passa | Pode reabrir a rejeitada do mesmo fato |
| Folga lançada, sem ausência sobreposta | Passa | Recusa |
| Falta em dia declarado sem jornada | Passa | Recusa |

Fundamentos da tabela em `app/ponto/precedencia.py:158-180`, `app/ponto/precedencia.py:546-629`, `app/ponto/services/ausencia.py:518-577`.

O pedido aceito nasce em `aguardando_documento` quando falta documento exigido, ou `aguardando_decisao` nos demais casos. A aprovação continua sendo decisão do DP. `app/ponto/services/ausencia.py:1085-1103`.

## 3. Pode retirar o pré-veto?

**Sim para a sobreposição comum de intervalo fechado. A cobertura integral exige dois casos adicionais de RED.**

A porta já possui:

- Veto sobre todas as ausências sobrepostas não absolvidas. `app/ponto/services/ausencia.py:595-615`.
- Veto de precedência sobre folga lançada e falta em dia sem jornada. `app/ponto/precedencia.py:591-629`.
- Validação de modelo e tradução da violação da constraint de unicidade em `AusenciaInvalida`. `app/ponto/services/ausencia.py:674-726`.
- Tratamento de `AusenciaInvalida` pela própria view, com `str(e)` enviado à tela. `app/ponto/views.py:2690-2692`.

A mensagem chega ao formulário por Django messages ou pelo envelope HTMX. `app/core/respostas.py:168-178`, `app/templates/ponto/submeter_ausencia.html:12-14`.

**Duas diferenças de cobertura que precisam de teste antes da retirada:** [nao verificado]

1. Tipo em aberto com data final informada. O pré-veto consulta o intervalo do formulário, enquanto a porta pode derivar `data_fim=None` e consultar somente a data inicial. `app/ponto/views.py:2660-2672`, `app/ponto/services/ausencia.py:245-258`, `app/ponto/services/ausencia.py:502`.
2. Reabertura de rejeitada. Esse ramo consulta sobreposições e retorna por `_reabrir` antes do veto completo de lançamento. A reabertura conserva o intervalo antigo da linha. `app/ponto/services/ausencia.py:540-577`, `app/ponto/services/ausencia.py:664-672`, `app/ponto/services/ausencia.py:1525-1556`.

Ocorrência desses dois casos em produção: [nao verificado].

## 4. Medida em produção, somente leitura

### Trilha e origem

| Fonte | O que permite medir |
|---|---|
| `LogAuditoria` | Criações, autoria, tipo, intervalo e estado. `app/core/models.py:285-307`, `app/ponto/services/ausencia.py:732-740` |
| `Ausencia.registrado_por` | Registro cujo autor é o próprio colaborador. `app/ponto/models.py:819-833`, `app/colaboradores/models.py:351` |
| `Ausencia.chamado_origem` | Chamado que gerou a ausência, quando existente. `app/ponto/models.py:791-795` |
| `ChamadoColaborador.modulo_origem='ausencia_colab'` | Aviso persistente emitido pelos caminhos web e API. `app/ponto/services/ausencia.py:942-989`, `app/ponto/views.py:2693-2694`, `app/api/views.py:1825-1827` |

O model `Ausencia` não possui campo de canal web/app. Ambos os caminhos passam `registrado_por=request.user`, e a trilha de criação não grava a rota. `app/ponto/models.py:752-833`, `app/ponto/views.py:2683-2689`, `app/api/views.py:1791-1800`, `app/ponto/services/ausencia.py:732-740`.

### Log de acesso persistido

O arquivo pertinente é `/app/logs/access-ui.log` e seus rotados `access-ui.log.AAAA-MM-DD`. A retenção configurada é de sete dias. `Caddyfile:8-10`, `app/gunicorn.conf.py:98`, `app/core/management/commands/rotacionar_access_log.py:31-32`, `app/core/management/commands/rotacionar_access_log.py:47-82`.

Padrão para contar acessos e tentativas:

```regex
colab=(u?[0-9]+) cli=\S+ (GET|POST) /ponto/ausencias/submeter/ -> ([0-9]+)
```

Formato definido em `app/gunicorn.conf.py:48-49`. O identificador pode ser o PK do colaborador ou `u<id>` do usuário, conforme `app/core/middleware.py:132-162`.

**Atenção ao censo existente.** O documento registra uso zero em 18/09, porém seu leitor atual filtra `colab=u(\d+)`, enquanto colaboradores também recebem identificador numérico sem `u`. Esse zero não prova ausência de uso por colaboradores. `app/docs/CENSO_PORTAS.md:4-5`, `app/docs/CENSO_PORTAS.md:47`, `app/core/portas_da_tela.py:109-125`, `app/core/middleware.py:157-162`.

### Log que identifica a recusa específica

Há uma fonte mais precisa para esta obra. `/app/logs/ponto.log` e os rotados `.1`, `.2`, `.3` recebem dois eventos pertinentes:

```text
ponto.ausencia_upload upload_ausencia origem=pwa user=...
```

`app/ponto/views.py:2650-2654`.

```text
ponto.recusa_critica RECUSA-ACAO-CRITICA porta=ponto:submeter_ausencia usuario=... colab=- dia=- objeto=- tipo=erro motivo=Voce ja tem ...
```

`app/ponto/views.py:2675`, `app/core/respostas.py:158-161`, `app/core/recusa_critica.py:58-85`.

Persistência configurada em `app/config/settings/saas.py:160-181`.

A sonda deve contar:

1. POSTs web e colaboradores distintos pelo access log.
2. Recusas com o texto específico do pré-veto.
3. Recusas que nomeiam falta, correlacionadas com o tipo enviado pelo evento de upload.
4. Pedidos cujo intervalo e demais condições possam ser reconstruídos com evidência suficiente para consultar `linha_que_veta` e `veto_de_lancamento`.

As linhas de upload não levam o intervalo solicitado, e a recusa atual não preenche `dia` nem `colab`. Portanto, a correlação pode produzir candidatos sem comprovar o defeito individual ou todos os dias afetados. `app/ponto/views.py:2651-2654`, `app/core/recusa_critica.py:70-85`.

### Consulta ORM proposta

Leitura do universo registrado pelo próprio colaborador, usando somente campos existentes.

```python
from django.db.models import Count, F
from ponto.models import Ausencia
from core.models import LogAuditoria

q = Ausencia.objects.filter(
    criado_em__gte=inicio,
    criado_em__lt=fim,
    registrado_por_id=F("colaborador__usuario_id"),
)

q.aggregate(
    registros=Count("pk"),
    colabs=Count("colaborador_id", distinct=True),
)

q.values(
    "pk", "colaborador_id", "tipo",
    "data", "data_fim", "status", "criado_em",
)

LogAuditoria.objects.filter(
    modelo="Ausencia",
    acao="criar",
    objeto_id__in=q.values("pk"),
).values(
    "objeto_id", "usuario_id",
    "criado_em", "valor_depois",
)
```

Campos em `app/ponto/models.py:752-833`, `app/colaboradores/models.py:351`, `app/core/models.py:294-307`.

Para medir exposição potencial dos colaboradores encontrados nos POSTs web:

```python
from ponto.turnos import dias_da_ausencia

faltas = Ausencia.objects.filter(
    colaborador_id__in=colabs_web,
    tipo="falta",
).exclude(status="rejeitada")

dias = {
    (a.colaborador_id, dia)
    for a in faltas
    for dia in dias_da_ausencia(
        a.tipo, a.data, a.data_fim, dia_ini, dia_fim
    )
}
```

Autoridade da expansão do intervalo em `app/ponto/turnos.py:2922-2938`.

Essa consulta mede exposição potencial. A quantidade de pedidos indevidamente recusados exige os eventos da porta e a reconstrução do pedido.

**Resultado de produção:** colaboradores afetados, dias afetados, POSTs e dinheiro errado exportado [nao verificado]. O registro fornecido confirma que a triagem de 17/12 ainda precisava distinguir universo de defeito. `app/docs/BACKLOG.md:3335`.

## 5. As quatro perguntas de entrada

| Pergunta | Resposta |
|---|---|
| Já faz? | A porta de gravação e a API já aplicam o BUG 107. A entrada web ainda o impede. `app/ponto/services/ausencia.py:608`, `app/api/views.py:1791`, `app/ponto/views.py:2672` |
| Quanto afeta? | [nao verificado]. Medir pela sonda acima, antes de abrir construção. `app/docs/BACKLOG.md:3335` |
| Cabe na origem? | Sim. Retirada de decisão redundante da view, com validação na porta existente e mensagem já disponível. `app/ponto/views.py:2671-2692` |
| A classe já foi curada ou está em outra obra? | A absolvição excessiva do range e o problema de reenvio da API já receberam cura. O pré-veto web permanece registrado nesta obra; há também o censo PORT-34. `app/docs/BACKLOG.md:1253`, `app/docs/BACKLOG.md:1701`, `app/docs/BACKLOG.md:3159`, `app/docs/BACKLOG.md:3335` |

A edição administrativa ainda possui consulta singular de sobreposição, em `app/ponto/services/ausencia.py:793`. Aplicabilidade da absolvição à edição administrativa e eventual obra que cubra esse ramo [nao verificado].

## 6. Desenho mínimo para o construtor

Após a medida e o RED:

1. Retirar o bloco `ausencia_sobrepoe` da view. `app/ponto/views.py:2670-2675`.
2. Preservar o encaminhamento a `criar_ausencia` e o tratamento da exceção. `app/ponto/views.py:2680-2692`.
3. Se os REDs de intervalo aberto ou reabertura demonstrarem perda de veto legítimo, completar a validação na origem usando `veto_de_lancamento` e o intervalo efetivamente julgado, nos ramos pertinentes de `app/ponto/services/ausencia.py:502-577`, `app/ponto/services/ausencia.py:664-672`.

**Campos novos ou migrações necessárias: zero.** O desenho reutiliza os campos e a autoridade já existentes em `app/ponto/services/ausencia.py:625-642`.

| Campos relevantes | Escritor | Leitor |
|---|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos` | `criar_ausencia`, edição e derivação do model | `ausencias_sobrepostas`, `linha_que_veta` |
| `status`, `prazo_documento` | Nascimento e `mudar_estado` | Sobreposição, feedback web |
| `registrado_por` | Porta de criação | Trilha, identificação do autor |
| `documento` | Criação, reabertura, anexação | `estado_inicial`, chamado do DP |

Referências dos escritores e leitores em `app/ponto/services/ausencia.py:625-642`, `app/ponto/services/ausencia.py:767-825`, `app/ponto/services/ausencia.py:1132-1190`, `app/ponto/services/ausencia.py:1525-1556`, `app/ponto/models.py:884-920`, `app/ponto/turnos.py:2963-2973`, `app/ponto/views.py:2703-2705`.

### Casos RED e mutantes

Proposta de bateria pela regra, sem execução nesta leitura.

| Caso | Resposta esperada | Mutante que pega |
|---|---|---|
| Atestado sobre falta aprovada, sem anexo | Cria `aguardando_documento`, com prazo | Pré-veto cru preservado |
| Mesmo caso, com anexo | Cria `aguardando_decisao` | Aprovação automática ou recusa indevida |
| Range com duas faltas | Cria uma ausência | Exceção restrita a um dia |
| Atestado existente na primeira ponta, falta na última | Recusa, nomeia atestado | Absolvição da última linha aplicada ao range | [nao verificado]
| Falta sobre falta | Recusa, sem duplicação | Remoção indiscriminada da proteção |
| Rejeitada do mesmo fato, sem outro impedimento | Reabre a linha | Rejeitada ocupando o dia ou segunda linha |
| Folga lançada | Recusa com mensagem | Retirada do veto de precedência |
| Falta em dia sem jornada declarada | Recusa com explicação | Retirada do veto O198 |
| Intervalo informado maior que um dia, tipo em aberto e colisão posterior | Testar preservação do veto legítimo no intervalo informado | Perda da consulta da parte final |
| Reabertura sobre intervalo com folga lançada | Testar aplicação da precedência à reabertura | Retorno antecipado sem veto completo |

Regra dos casos em `app/ponto/precedencia.py:149-180`, `app/ponto/precedencia.py:546-629`, `app/ponto/services/ausencia.py:540-577`, `app/ponto/services/ausencia.py:1085-1103`.

Arquivos de teste a utilizar: [nao verificado]

- `app/ponto/tests/test_submeter_casca.py:34` — RED pelo POST web real.
- `app/ponto/tests/test_p2_sobreposicao_colab.py:33` — proteção contra sobreposição.
- `app/ponto/tests/test_bug107_justificar_falta.py:64` — regra de absolvição.
- `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:106` — range misto, constraint e reabertura.
- `app/ponto/tests/test_aus_f1_documento_na_porta.py:30` — estado com documento faltante.
- `app/ponto/tests/test_porta_web_corpo_cortado.py:73` — preservação da guarda de upload.

## 7. Leis

- **L-001 e L-002:** cura na fonte e testemunha lendo a mesma autoridade. `app/docs/LEIS.md:59-60`.
- **L-007:** escritor único e trilha. `app/docs/LEIS.md:65`.
- **L-070:** teste que distingue resultados pela regra. `app/docs/LEIS.md:99`.
- **L-077:** nenhuma tentativa de POST em produção como teste. `app/docs/LEIS.md:106`.
- **L-089:** efeito da ausência em dia previsto. `app/docs/LEIS.md:123`.
- **L-110:** referência pela regra. `app/docs/LEIS.md:138`.
- **L-111:** retirada de decisão redundante. `app/docs/LEIS.md:139`.
- **LEI-AKITA 5 e 8:** RED primeiro e medida na autoridade real. `CLAUDE.md:20-29`.
- **ENTRADA-DE-OBRA:** medida de colaboradores e dias, avaliação de solução simples. `CLAUDE.md:233-238`.

**Perguntas de lei sem resposta escrita para o BUG 107: 0.** A absolvição está expressamente definida em `app/ponto/precedencia.py:149-156`.

Para eventual extensão ao horizonte futuro de uma ausência nova em aberto, o horizonte de validação a adotar além do intervalo informado [nao verificado].

## 8. Trechos para o construtor

**`app/ponto/views.py:2671-2675` — origem do defeito**

```python
from ponto.turnos import ausencia_sobrepoe
_conflito = ausencia_sobrepoe(colab, data_inicio, data_fim)
if _conflito:
    from django.urls import reverse
    return resposta_acao(request, ok=False, msg=f'Voce ja tem {_conflito.get_tipo_display()} registrado em {_conflito.data.strftime("%d/%m/%Y")}. Procure o DP para ajustes.', redirect_url=reverse('ponto:submeter_ausencia'))
```

**`app/ponto/views.py:2680-2692` — encaminhamento existente**

```python
from ponto.services.ausencia import criar_ausencia, AusenciaInvalida
_dias = (data_fim - data_inicio).days + 1
try:
    _aus = criar_ausencia(
        colaborador=colab, tipo=tipo, data=data_inicio,
        dias_corridos=_dias, descricao=descricao, documento=documento,
        minutos=_min,  # HX-MINUTOS-COLAB
        # A4 (09/09): status sai de `estado_inicial`, nao do sitio.
        registrado_por=request.user,
    )
except AusenciaInvalida as e:
    from django.urls import reverse
    return resposta_acao(request, ok=False, msg=str(e), redirect_url=reverse('ponto:submeter_ausencia'))
```

**`app/ponto/precedencia.py:158-164` — absolvição existente**

```python
if getattr(ausencia_existente, 'tipo', None) != 'falta':
    return False
try:
    from ponto.catalogo import ausencias as _cat
    return tipo_novo in _cat.abonam_vigentes()
except Exception:
    return False
```

**`app/ponto/precedencia.py:176-180` — decisão por linha**

```python
for a in sobrepostas or ():
    if not abona_sobre_falta(tipo_novo, a):
        return a
return None
```

**`app/ponto/services/ausencia.py:607-615` — recusa da porta**

```python
from ponto.precedencia import linha_que_veta
_veta = linha_que_veta(tipo, _sobrepostas)
if _veta is not None:
    _ate = (' ate ' + _veta.data_fim.strftime('%d/%m/%Y')) if _veta.data_fim else ''
    raise AusenciaInvalida(
        f'Ja existe {_veta.get_tipo_display()} em '
        f'{_veta.data.strftime("%d/%m/%Y")}{_ate}. '
        f'Procure o DP para corrigir.', codigo='sobreposicao')
```

**Conclusão:** manter em FALTA MEDIR. O defeito está provado por leitura, e a medida de produção permanece pendente. `app/ponto/views.py:2672`, `app/docs/BACKLOG.md:3335`.

Leitura concluída sem criar, editar ou apagar arquivos. Testes, banco e logs de produção não executados. Confirmação independente do hash por Git [nao verificado], pois a cópia não contém metadados Git acessíveis. [nao verificado]

## 19/12 18:23 · sessao e79df8c56d2f · - · - · origem=Ronald (tmux)

### Encerramento e passivo

**O passivo em D/D+1 continua sendo um achado no código.** A migração detecta uma pergunta já aberta no dia correto e conserva a pergunta antiga, registrando `FORA colisao`. Há teste que exige precisamente esse comportamento. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:168-176`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:183-198`.

O encerramento de duplicatas da mesma identidade já existe:

- `canonica_do_grupo` prioriza resposta válida e, no empate, o menor PK. `app/chamados/services/fio.py:1560-1571`.
- `plano_de_retratacao` protege decisões de mérito e episódios diferentes. `app/chamados/services/fio.py:1574-1637`.
- `retratar_para_canonica` executa sob transação e trava ordenada. `app/chamados/services/fio.py:1828-1851`.
- `retratar_duplicata` carimba `duplicata`, preserva carimbo original quando existente e aponta a canônica em `recusa_motivo`. `app/chamados/services/fio.py:1854-1872`.
- O executor do passivo registra auditoria individual e do grupo. `app/chamados/management/commands/backfill_decisoes_pergunta.py:363-379`.

Essa porta atualmente recebe grupos de mesma chave e o fecho recusa outro dia do turno. `app/chamados/services/fio.py:1881-1884`, `2285-2307`, `2475-2481`.

### Efeito da resposta

Responder uma pergunta registra a resposta e o ato naquela pergunta. A resposta de horário depende de validação e materialização. `app/chamados/services/disputa_emissao.py:1700-1740`, `app/chamados/services/validacao.py:835-848`.

Uma irmã muda pode ser encerrada pelo evento quando a luz do próprio marco acender e o dia estiver encerrado. Uma respondida fica protegida dessa passagem. `app/chamados/reconciliador.py:1396-1418`, `1477-1505`. Uma irmã ligada à célula errada D+1 não tem automaticamente o lastro do turno D, pois o juiz lê sua própria célula. `app/chamados/juizes.py:996-1039`.

Depois de carimbada como duplicata, fica terminal inclusive se já respondida. `app/chamados/models.py:3950-3984`, `app/chamados/juizes.py:1612-1613`.

### Medida em produção

Consultar `PerguntaDisputa` com `motivo='orfao_14h'`, `tipo_resposta='hora'`, `conversa=False`, `data_evento__isnull=False`, excluindo `VIAS_FORA_DO_FATO`. Contar colisões do `classificar` da migração e pares adjacentes candidatos do mesmo colaborador, motivo e instância de marco. A classificação examina fonte inequívoca do turno, mas exclui `orfao_14h` materializada antes do teste de colisão. `app/chamados/models.py:3012-3052`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95-177`.

`classificar` faz leitura e julgamento em memória. `app/ponto/turnos.py:1864-1879`, `3070-3096`, `3140-3233`. O próprio comando de migração, mesmo em dry, executa escritas com rollback. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:5-6`. O volume atual é [nao verificado].

A batida 147824 pertence ao passivo registrado. Seu estado atual é [nao verificado]. A lei L-099 atribui o dado de batida à intervenção administrativa. `app/docs/LEIS.md:124`.

### Desenho proposto

Aproveitar a classificação existente para colocar colisões comprovadas em uma porta de reconciliação, preservando o veto de exportada, horizonte e mérito. Eleger a canônica sob trava. Se estiver no dia errado, retratar a outra e rechavear a canônica no mesmo ato, revertendo tudo se houver recusa. `app/chamados/services/fio.py:1313-1384`, `1560-1655`, `1828-1872`.

Os testes devem cobrir D/D+1 mudas, resposta em D, resposta em D+1, dois plantões efetivamente distintos, competência exportada, mérito perdedor, corrida de resposta e rollback após falha de rechaveamento. Mutantes correspondentes incluem agrupar pela data gravada, sempre escolher menor PK, aceitar dia civil, ignorar os vetos, ler antes da trava ou remover atomicidade. Proposta apoiada nas leis L-085, L-092, L-124 e L-130. `app/docs/LEIS.md:119`, `127`, `147`, `153`.

O arquivo histórico `app/docs/RELATO-ARQUIVO.md:46688` cita ensaio verde e mutante vermelho para pergunta dupla, porém o arquivo de teste nominal não aparece na cópia. O teste disponível de plantio cobre a data do turno, plantio em D+1 e dois turnos separados. `app/chamados/tests/test_plantio_noturno_mais1.py:78-144`.

Leitura exclusivamente de arquivos. Uma janela desse último teste foi indevidamente estendida até 149 linhas. Nenhum arquivo alterado. [nao verificado]

## 19/12 18:22 · sessao 79bc6eb4c2d0 · - · - · origem=Ronald (tmux)

A emissão foi centralizada e corrigida nas origens conhecidas. Ainda existe uma lacuna estrutural para perguntas MARCO com dois dias pedidos incorretamente. `dia_do_turno_da_linha` aceita o dia informado e o índice inclui esse dia, permitindo duas identidades distintas. Ocorrência atual em produção [nao verificado]. `app/chamados/services/fio.py:2160-2170`, `app/chamados/models.py:4435-4446`.

A reprodução pelo fluxo completo, a inspeção dos fallbacks de contexto e uma validação da origem do dia são os próximos passos. Os detalhes, emissores e trechos literais foram enviados ao agente principal.

## 19/12 18:22 · sessao 9d3fef6606b4 · - · - · origem=Ronald (tmux)

**Servidor e persistência.** Os três escritores de coordenadas e precisão da batida são a porta web e as duas implementações da API. Todas chegam a `registrar_batida`, que grava os campos em `Batida` ([triagem_batida.py:715](app/ponto/services/triagem_batida.py:715), [api/views.py:659](app/api/views.py:659), [api/views_core.py:648](app/api/views_core.py:648), [registro_batida.py:223](app/ponto/registro_batida.py:223)).

- Latitude e longitude são decimais com sete casas. Precisão é float nullable, em metros. [models.py:63](app/ponto/models.py:63)
- Não existe `gps_captured_at` no modelo. Hora da batida, hora bruta do dispositivo e hora de sincronização têm significados distintos. [models.py:28](app/ponto/models.py:28), [models.py:80](app/ponto/models.py:80)
- A confirmação web recupera lat/lon separadamente, sem recuperar a precisão. [views.py:338](app/ponto/views.py:338), [triagem_batida.py:503](app/ponto/services/triagem_batida.py:503)
- A fila PWA mantém precisão e captura no IndexedDB, mas omite ambos no POST. A API grava o registro como `app`, canal `pwa`, indistinguível por esses campos da batida online web. [pwa.js:107](app/static/pwa.js:107), [pwa.js:140](app/static/pwa.js:140), [api/views.py:659](app/api/views.py:659), [registro_batida.py:83](app/ponto/registro_batida.py:83)

**Leitores.** O juiz `tem_gps` já existe, sendo usado pelo geofence, pelos feeds e pelo relatório/modal de chamados. Outros leitores ainda aplicam predicados próprios, incluindo vínculo, histórico, drawer e painel situacional. [geofence.py:126](app/ponto/services/geofence.py:126), [hasner_filters.py:38](app/core/templatetags/hasner_filters.py:38), [vinculo_na_lista.py:50](app/ponto/services/vinculo_na_lista.py:50), [detalhe.py:22](app/colaboradores/services/detalhe.py:22), [drawer.py:68](app/colaboradores/services/drawer.py:68), [colaboradores/views.py:2633](app/colaboradores/views.py:2633). A classe remanescente está registrada em [BACKLOG.md:2736](app/docs/BACKLOG.md:2736).

**Desenho.** Um único objeto de leitura GPS no cliente, preservar seus quatro campos na confirmação e sincronização, acrescentar horário de captura nullable ao modelo caso se deseje persistência, validar metadados na origem e preservar a decisão de gravar quando faltar GPS. [LEIS.md:59](app/docs/LEIS.md:59), [LEIS.md:78](app/docs/LEIS.md:78), [BACKLOG.md:2737](app/docs/BACKLOG.md:2737). Quantidade afetada, uso real das cascas e idade das capturas históricas [não verificado]. Consulta somente leitura e mapa detalhado enviados ao agente principal.

## 19/12 18:22 · sessao ad61a7ebd364 · - · - · origem=Ronald (tmux)

- **Obra registrada, cura pendente.** A retirada da barreira sem GPS foi entregue pela BO-0611-05. A classe de leitores divergentes continua na BO-0611-05-TEM-GPS-LEITORES. O estado apresentado pelo navegador é o complemento GPS-ESTADO-NA-TELA. `app/docs/BACKLOG.md:2613,2736-2737`, `app/docs/JUIZES.md:58-62`.
- **Rito atual de mão única.** A alteração dos templates `ponto/` exige censo, mutantes, verificação Codex, opus final e suite verde. Os arquivos `pwa.js`, `sw.js` e `bater_ponto_v2.html` também estão na exceção nominal de classe A. `CLAUDE.md:158-174`, `bin/mao_unica.py:233-241`, `app/docs/CORTES.md:575-577`.
- **Smoke obrigatório.** Clique de Ronald nas duas cascas antes do push, incluindo iPhone/PWA conforme o registro específico. `app/docs/LEIS.md:100-101`, `.claude/skills/front-ui/SKILL.md:14-17`, `app/docs/BACKLOG.md:2737`.
- **Selos existentes.** A forma JS impede retornos e confirmações causados pela falta de GPS, incluindo ambos os ramos offline da v2. As duas telas são renderizadas nas duas cascas. Os testes da API provam batida sem coordenadas e preservação de zero/parcial pelo escritor. `app/ponto/tests/test_l030_forma_js.py:31-112`, `app/ponto/tests/test_l030_templates_renderizados.py:14-37`, `app/api/tests/test_l030_batida_pela_porta.py:59-96`. O Chromium genérico mede o espelho e overlay, enquanto o selo PWA verifica URLs e o node_check verifica sintaxe estática. `app/core/tests/test_smoke_chromium.py:151-222`, `app/core/tests/test_pwa_endpoints.py:42-67`, `bin/node_check.sh:11-20,33-47`. Execução neste hash [não verificado].

**Leis:** L-001, L-002, L-003, L-007, L-030, L-070, L-071, L-072, L-077, L-123 (`app/docs/LEIS.md:59-65,78,99-106,146`), UI L2, L5, L7, L8 (`app/docs/LEIS-UI.md:23-29,56-66,77-93`), corte JUIZ-TEM-GPS-NASCE (`app/docs/CORTES.md:572`). Padrão Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

**Perguntas de lei:** 0 para a correção visual e de transporte preservando o juiz do GPS. Caso a proposta modifique a admissibilidade geográfica de coordenadas antigas, falta decisão escrita sobre seu tratamento. `app/docs/CORTES.md:572`, `app/templates/ponto/bater_ponto_v2.html:336-341`, `app/templates/ponto/triagem/apto.html:216-227`. A definição técnica do payload cabe à construção (`CLAUDE.md:199-203`).

A quantidade de colaboradores e dias atingidos em produção é [não verificado]. As 35 divergências entre 41 leitores são censo histórico de código (`app/docs/BACKLOG.md:2736`).

## 19/12 18:22 · sessao 233a84e66535 · - · - · origem=Ronald (tmux)

## Frontend da batida

**O código mantém os três fatos registrados.** `app/templates/ponto/bater_ponto_v2.html:197-220`, `:315-342`; `app/static/pwa.js:107-119`, `:143-157`.

### Telas e uso

- O dashboard selecionado por padrão envia o colaborador para `/ponto/bater-v2/`. `app/core/views.py:269-270`; `app/templates/core/dashboard_colaborador_v2.html:31`; `app/ponto/urls.py:12`.
- A v2 encaminha pendências para `/ponto/bater/`, que renderiza a triagem apropriada, incluindo `triagem/apto.html`. `app/templates/ponto/bater_ponto_v2.html:64-74`; `app/ponto/views.py:244-254,374-376`.
- `bater_ponto.html` ainda existe, porém não foi localizado render explícito desse template. Uso em produção [não verificado].
- V2 e triagem herdam literalmente `base.html`. Ambas as bases carregam `pwa.js`. `app/templates/ponto/bater_ponto_v2.html:1`; `app/templates/ponto/triagem/base_triagem.html:1`; `app/templates/base.html:20`; `app/templates/base_app.html:20`.
- O selo de ambas as cascas substitui deliberadamente `base.html` pelo loader de teste. `app/ponto/tests/test_l030_templates_renderizados.py:15-37`. Uso real da casca `base_app.html` nessa rota [não verificado].
- A existência de uma tela nativa Android está registrada historicamente em `app/docs/BACKLOG.md:2646`, com arquivamento posterior por falta de prova. Uso atual [não verificado].

### Estados atuais

| Estado | V2 | Triagem apta |
|---|---|---|
| Obtendo | “aguardando GPS” (`v2:95`) | Captura silenciosa; durante clique online “Obtendo localizacao...” (`base_triagem:53-73`, `apto:213-219`) |
| Leitura atual | Dentro do posto, fora do raio, localização obtida, GPS fraco >200 m (`v2:227-254`) | “Localizacao obtida” se lat e lng verdadeiros (`apto:221-224`) |
| Negado inicialmente | Placeholder explicativo e selo “sem GPS” (`v2:213-218`) | Erro silencioso, no clique aviso genérico (`base_triagem:68`, `apto:225-227`) |
| Indisponível inicialmente | “GPS indisponível”, selo “sem GPS”; sem API permanece aguardando (`v2:207-218`) | Aviso “Sem GPS - registrando para revisao”, offline toast uma vez (`apto:225-227,275-282`) |
| Leitura antiga, nova tentativa falha | Mantém coordenadas antigas e selo anterior, inclusive verde (`v2:212,336-342`) | Mantém coordenadas antigas e exibe verde quando verdadeiras (`apto:216-224`) | [nao verificado]

### Campos, inconsistências e trechos

`app/templates/ponto/bater_ponto_v2.html:200-203`

```js
if(gpsLat!=null && gpsAccuracy!=null && acc>gpsAccuracy && (Date.now()-gpsCapturedAt)<120000) return;
gpsLat=pos.coords.latitude; gpsLng=pos.coords.longitude; gpsAccuracy=acc; gpsCapturedAt=Date.now();
window._gpsAccuracy=gpsAccuracy; window._gpsCapturedAt=gpsCapturedAt;
$('v2-lat').value=gpsLat; $('v2-lng').value=gpsLng;
```

A falha posterior retorna imediatamente se existe latitude (`:212`). O clique repete uma captura com idade máxima de 10 segundos, devolve somente lat/lng/acc (`:315-323`) e grava `Date.now()` de novo. Uma captura bem sucedida no clique não redesenha mapa nem selo (`:339`).

A v2 envia precisão arredondada online e omite horário da leitura (`:357-369`). Na exceção de rede usa lat/lng locais combinadas com metadados globais, que podem ter sido alterados por outra captura em segundo plano (`:357-377`). Offline passa a leitura global (`:390`). A triagem faz renovação apenas de lat/lng e não transporta precisão no formulário online (`app/templates/ponto/triagem/apto.html:86-92,198-235`). O legado também combina coordenadas do retry com precisão/hora globais na fila (`app/templates/ponto/bater_ponto.html:480-505,530-543`).

`app/static/pwa.js:113-119`

```js
tx.objectStore('batidas_pendentes').add({
  tipo, timestamp: tsCorrigido,
  timestamp_dispositivo: new Date().toISOString(),
  timestamp_gap_ms: gap, latitude: lat, longitude: lng,
  gps_accuracy: accuracy, gps_captured_at: capturedAt,
  foto: fotoBlob || null,
});
```

`app/static/pwa.js:143-147`

```js
const form = new FormData();
form.append('tipo', b.tipo || '');
if (b.latitude != null) form.append('latitude', b.latitude);
if (b.longitude != null) form.append('longitude', b.longitude);
if (b.timestamp_dispositivo) form.append('timestamp_dispositivo', b.timestamp_dispositivo);
```

A fila retém os dois campos inicialmente, porém ambos ficam fora do multipart enviado ao endpoint (`app/static/pwa.js:148-157`).

O helper público `JulianiPWA.capturarGPS` devolve `capturedAt: new Date().toISOString()` (`app/static/pwa.js:289-318`). Sua inicialização não o invoca (`:323-346`). Chamada de prewarm efetiva [não verificado]. O ping geográfico separado envia lat/lng/accuracy para outra rota (`:392-423`).

### Desenho mínimo proposto

- Unificar os quatro valores capturados e estado numa leitura indivisível, usando `pos.timestamp`. Origem `v2:197-220`, `:315-342`, `base_triagem:53-73`, `apto:198-235`.
- Renderizar selo e mapa a partir da mesma leitura usada no envio. Ao falhar após sucesso, marcar desatualizada e preservar a possibilidade de gravar sem GPS. `v2:212-218,336-342`; `apto:215-235`.
- Snapshot único da leitura por toque para impedir mistura durante o fallback de rede. `v2:357-390`.
- Transportar precisão e captura guardadas pelo sincronizador, conforme contrato do backend a confirmar. `app/static/pwa.js:113-119,143-157`.

Casos de teste propostos [não verificado]: [nao verificado]

1. Sucesso seguido de erro após expiração, sela desatualizado e permite batida. Mata retorno antecipado que conserva verde. [nao verificado]
2. Cache de 25 s, preserva instante original. Mata `Date.now()` como captura.
3. Sucesso no retry muda selo e mapa junto com as coordenadas. Mata atualização parcial.
4. Background muda posição enquanto POST falha. Fila mantém tuple do toque. Mata mistura de globais.
5. Offline com precisão e hora, verifica multipart na sincronização. Mata omissão de cada campo.
6. Negado, indisponível, timeout e API ausente registram sem GPS. Mata qualquer barreira GPS.

O smoke deve incluir as duas bases e iPhone/PWA, conforme `app/docs/BACKLOG.md:2737`.

## 19/12 18:22 · sessao 2934699e9c64 · - · - · origem=Ronald (tmux)

## COMP11-EVENTO-SEM-DESDE

**Verde quanto ao limite temporal do suplemento.** Um evento de atributo sem `desde` alcança células geradas existentes estritamente posteriores ao dia do ato, inclusive dentro da competência corrente. As 12 células de 19–20/11, com `hoje=18/11`, satisfazem essa regra; o registro relata comportamento idêntico antes e depois da cura. `app/ponto/services/cadastro_futuro.py:8-34`, `app/docs/BACKLOG.md:3434`, `app/docs/RELATO-ARQUIVO.md:44954`.

- O alcance termina quando acabam as células existentes. Sem `desde`, o único piso temporal é `data__gt=hoje`. O atributo respeita o vínculo do dia e cada reescrita passa pela porta da célula com `estender_horizonte=False`. `app/ponto/services/cadastro_futuro.py:23-34,37-67`.
- O template e o município chamam o suplemento sem `desde`. Existem também caminhos deliberados de correção até hoje, sujeitos à guarda da lavra. `app/escala/services/cadastro_tipo.py:334-382`, `app/colaboradores/services/vinculo.py:986-999`.
- A vigência continua sendo exigida. `EscalaColaborador.data_inicio` é obrigatório e a cobertura exige início declarado. `app/escala/models.py:1007-1013`, `app/escala/alimentacao.py:213-225`.
- A porta registra `trabalha`, `escala_geradora`, `dna`, `dna_anterior`, `regenerada_em` e `regeneracoes`; conserva células humanas, barra a lavra e deixa trilha. `app/ponto/portas/celula.py:248-251,337-364,439-457`.
- Pode haver repercussão no previsto mensal da competência aberta. Dias futuros ficam fora do julgamento pelo cartório, mas a porta encaminha o efeito mensal. `app/ponto/portas/celula.py:531-549,567-581,611-627`. Impacto financeiro real das 12 células [nao verificado].

**Quanto afeta:** registro de 12 células, seis colaboradores, resultado igual nas duas árvores do DRY. Estoque atual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:44954`.

Consulta somente leitura, universo exposto e divergência atual:

```python
qs = alcance_celulas_geradas(hoje=hoje)
qs.count()
qs.order_by().values("colaborador_id").distinct().count()

medir(hoje + timedelta(days=1), None, hoje=hoje)
```

`app/ponto/services/cadastro_futuro.py:8-34`, `app/ponto/services/vigia_cadastro_futuro.py:24-99`.

Uma consulta histórica por `CelulaDia.regenerada_em__date=18/11`, `data__range=(19/11,20/11)` e `origem='gerada'`, cruzada com `LogAuditoria` de ação `regenerar_celulas_vinculo`, mede reescritas gravadas candidatas. O DNA anterior registra somente a última regeneração, por isso o DRY histórico exato exige a foto da base. `app/escala/models.py:1840-1880`, `app/core/models.py:285-310`, `app/ponto/portas/celula.py:439-457`.

**Desenho mínimo:** nenhum trecho de negócio a mudar por esse achado. Guardas já existentes atendem a correção do futuro na origem. A obra mãe consta em `app/docs/BACKLOG.md:3431-3432`.

| Caso pela regra | Mutante que deve morrer |
|---|---|
| `hoje=18/11`, sem `desde`: geradas divergentes 19, 20 e 21/11 mudam, dias ≤18 ficam | `data__gte=hoje`, teto da competência |
| Com `desde=21/11`, dias 19–20 ficam | Remover filtro `desde` |
| Editada permanece | Remover filtro de origem |
| Dia de outro vínculo permanece | `d2_sem_juiza` |
| Juíza calada e vínculo elegível segue à porta | `d2_juiza_calada_barra` |
| Nenhuma célula nova, segunda execução idempotente | Estender horizonte ou reescrever DNA igual |

Referências dos testes existentes em `app/ponto/tests/test_cadastro_futuro_sem_banco.py:499,504,523,529,737,846`, `app/ponto/tests/test_residuo_alem_da_competencia.py:58-83,106-115`, `app/ponto/tests/test_cadastro_futuro_c5b.py:31-35,122-145`. Execução [nao verificado].

Leis L-020, L-007, L-026, L-128 (`app/docs/LEIS.md:71,65,77,152`), D1/D3 (`app/docs/PROMPTS.md:2179`). A proteção do pouso da cura consta em `app/docs/PROMPTS.md:2518`, com a distinção do DRY em `app/docs/RELATO-ARQUIVO.md:44954`. Perguntas de lei para manter o comportamento atual: 0.

Trechos para o construtor, `app/ponto/services/cadastro_futuro.py:23-29,58-67`:

```python
qs = CelulaDia.objects.filter(origem='gerada', data__gt=hoje)
if colaborador_id is not None:
    qs = qs.filter(colaborador_id=colaborador_id)
if desde is not None:
    qs = qs.filter(data__gte=desde)
if datas is not None:
    qs = qs.filter(data__in=datas)
```

```python
if dias and not substitui_dono:
    from escala.alimentacao import vinculos_dos_dias
    dono = vinculos_dos_dias((ec.colaborador_id, d) for d in dias)
    dias = [d for d in dias if dono[(ec.colaborador_id, d)] is None
            or dono[(ec.colaborador_id, d)].pk == ec.pk]
total = 0
for dia in dias:
    total += regenerar_celulas_vinculo(
        ec, dia, dia, hoje=hoje, estender_horizonte=False, **opcoes)
return total
```



## 19/12 18:19 · sessao 77f76c42bf43 · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: achado | proximo: corrigir a alimentação do pareador no detector e revalidar a entrada na emissão | onde: app/ponto/utils_turno_orfao.py:20-42

A BUG continua aberta. A medida disponível é a de 17/12, com **43 perguntas vivas e 26 pessoas**. A quantidade atual, a distribuição por competência e o emissor original da pergunta 52340 são [nao verificado]. `app/docs/BACKLOG.md:3448`

## 1. Quem emite

### A divergência principal

`detectar_bloqueio_turno_orfao` chama o pareador com as batidas apuráveis, porém sem a alimentação histórica de marcos, DNA e papéis da ata. A autoridade `turnos_do_colab` fornece essa alimentação ao mesmo núcleo. O resultado da chamada simplificada pode divergir do julgamento completo. `app/ponto/utils_turno_orfao.py:20-42`, `app/ponto/turnos.py:1864-1879,1898-1962`

O caminho até o nascimento é:

1. `detectar_bloqueio_turno_orfao` devolve as entradas que considera abertas.
2. `detectar_anomalias` acrescenta `orfao_14h` e prepara `entradas_pendentes`, `data` e `hora_abertura`.
3. A API grava a batida e chama `criar_ou_atualizar_disputa`.
4. `gerar_perguntas_disputa` abre a pergunta.
5. Somente depois `perguntar_entradas_pendentes` consulta `classificar_falta`.

`app/ponto/utils_turno_orfao.py:28-65`, `app/chamados/detector_anomalias.py:29-53`, `app/api/views.py:659,747-759`, `app/chamados/services/disputa_emissao.py:769-775,286-305`

**O passo 5 pode calar e a pergunta do passo 4 já ter nascido.** A porta de nascimento verifica identidade e dia do fato, mas não verifica novamente se aquela entrada continua aberta. `app/chamados/services/disputa_emissao.py:470-479`, `app/chamados/models.py:3534-3537,3670-3684`

Há também uma janela em que a própria saída que motivou a chamada da API fecha o turno entre a detecção e a emissão. `app/api/views.py:440,659,747-759`

### Outros caminhos de emissão

| Caminho | Leitura utilizada | Onde |
|---|---|---|
| Detector de 14h | Pareador puro com alimentação incompleta | `app/ponto/utils_turno_orfao.py:20-42` |
| API, saída sem entrada e entrada sem saída | `turno_aberto_de` e `motivo_da_lei`, antes da gravação. Ambos podem acrescentar `orfao_14h` | `app/api/views.py:610-650`, `app/api/views_core.py:598-639` |
| Repasse de chamados órfãos | Marcos da ata ou `classificar_falta`. Existe passagem direta para `PerguntaDisputa.abrir` | `app/chamados/services/disputa_emissao.py:817-884,921-951,1362-1410` |
| Fábrica da célula | Marco faltante na ata. O fim faltante produz `orfao_14h` | `app/chamados/services/fabrica_da_celula.py:54-72,137-175,206-222` |
| Cron retroativo de turno aberto | `turnos_do_colab`, exigindo turno aberto | `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:86-100,149-160` |
| Alertas avançados | Núcleo recomputado e `TurnoMaterializado` | `app/ponto/management/commands/processar_alertas_avancados.py:55-65`, `app/ponto/turnos.py:3518-3528` |

O cron `detectar_ausencias` também encaminha os chamados para o repasse e para o tratamento especial de batida sem par. `app/ponto/management/commands/detectar_ausencias.py:792-831`

### Outra divergência encontrada na lei da jornada

`classificar_falta` já consulta `turnos_do_colab`. Entretanto:

- `_turno_noturno_completo` pode calar o dia pela existência de qualquer par noturno fechado no próprio dia ou na véspera, antes de verificar se existe outra entrada aberta.
- No fallback sem escala, a função pode devolver `orfao_14h` mesmo havendo E e S.

`app/escala/servico_jornada.py:249-260,364-366,401-405,478-492`

Isso importa porque a L-133 estabelece expressamente que um par fechado e uma entrada genuinamente aberta podem coexistir. `app/docs/LEIS.md:156`

## 2. Quem encerra quando o par aparece

A batida tardia, a offline e o lançamento administrativo passam por `registrar_batida`. Sua gravação aciona a recomputação do núcleo, o julgamento da célula e a reconciliação dos chamados. `app/api/views.py:659`, `app/api/views_core.py:537-590,646-662`, `app/ponto/services/veredito_celula.py:488-498`, `app/ponto/registro_batida.py:223-225`, `app/ponto/signals.py:45-48,129-167,245-257`

O núcleo emite `EventoCelula` quando desaparece a entrada anteriormente aberta. `app/ponto/nucleo.py:40-71,90-97`

Existem três caminhos relevantes de encerramento:

- **E2**, `retratar_perguntas_absolvidas_por_celula`, seleciona células julgadas que não acusam e exige que C6 considere a pergunta morta. `app/chamados/reconciliador.py:798-862`
- **S128**, acionado pelo encerramento do chamado, pula a pergunta que C6 ainda considera viva. `app/chamados/signals.py:96-129`, `app/chamados/services/disputa_emissao.py:2337-2338`
- **Evento da célula**, `encerrar_orfas_pela_lampada`, exige lâmpada do próprio marco acesa, pergunta sem resposta, dia anterior a hoje e encerramento do dia. `app/chamados/reconciliador.py:1396-1418,1426-1512,1772-1804`

### Caminho em que fica viva

Considere uma entrada já pareada pelo núcleo, mas cuja célula está sem ata adequada, com `hf` apagado ou acusando outro marco.

1. O pareador reconhece o turno fechado.
2. C6 encontra a célula acusadora e devolve `True`.
3. E2 e S128 deixam a pergunta viva.
4. O consumidor do evento recusa o encerramento porque falta a testemunha da lâmpada.
5. O vigia das órfãs usa esse mesmo predicado e também não acusa o caso como encerrável.

`app/chamados/juizes.py:996-1039,1646-1679`, `app/chamados/reconciliador.py:798-862,1396-1418,1515-1531`, `app/chamados/services/disputa_emissao.py:2337-2338`

Esse caminho existe no código. Sua ocorrência individual nas 43 perguntas é [nao verificado].

## 3. Situação da obra

**BUG-ORFAO-COM-PAR permanece obra própria, ESTRUTURA, fila 1.** PAR-PELO-TURNO encerrou sem pouso e deixou de travá-la. O registro ainda aponta DESLIGADO-PORTA-DO-CHAMADO como dependência. `app/docs/BACKLOG.md:3448,3360`, `app/docs/CORTES.md:731`

A fatia 1/2 de DESLIGADO consta como implantada em 18/12. A fatia 2/2 trata o passivo. A baixa definitiva da dependência da BUG é [nao verificado]. `app/docs/RELATO.md:11155`, `app/docs/PROMPTS.md:3994`

| Obra relacionada | O que resolveu |
|---|---|
| CODS-ORFAO14H-SEM-GATILHO | Falta de nascimento da pergunta. `app/docs/BACKLOG.md:1105` |
| ITEM-4-ORFA-PELAS-LAMPADAS | Encerramento pelo evento da lâmpada. `app/docs/BACKLOG.md:1874` |
| SAIDA-VALIDA-VIRA-ORFA | Célula que tratava saída pareada como órfã. `app/docs/BACKLOG.md:1255` |
| BUG-PLANTIO-NOTURNO-MAIS-1 | Identidade do dia do turno na emissão. `app/docs/BACKLOG.md:2295,2740` |
| ATELA-PERGUNTA-PROPRIA-SEM-PAR | Pergunta própria pela ponta sem par lavrada na ata. `app/docs/BACKLOG.md:2290` |

Falta fechar a divergência entre a autoridade do pareamento e os emissores, incluindo o contexto que pode envelhecer entre detecção e nascimento. `app/docs/BACKLOG.md:3448`, `app/ponto/utils_turno_orfao.py:20-42`, `app/chamados/services/disputa_emissao.py:769-775`

## 4. Desenho da cura na origem

### 4.1 Alterações propostas

**A. Corrigir o detector.**

Em `app/ponto/utils_turno_orfao.py:20-42`, substituir a chamada simplificada por:

```python
from ponto.turnos import turnos_do_colab

for _t in turnos_do_colab(colaborador, None, None, ate=agora):
    if not _t.aberto or _t.entrada is None:
        continue
```

A função existente entrega o julgamento histórico completo e admite a consulta de todos os turnos até o instante informado. Aplicar sobre esse resultado os critérios atuais de bloqueio, idade e regularização. `app/ponto/turnos.py:1864-1879`, `app/ponto/utils_turno_orfao.py:34-65`

**B. Revalidar antes de emitir.**

Em `app/chamados/services/disputa_emissao.py:742-753`, sob a trava já tomada, conferir as entradas candidatas no resultado atual do pareador antes de agregar o motivo à disputa.

- Para `entradas_pendentes`, conservar os PKs das entradas efetivamente abertas.
- Para `entrada_sem_saida`, conferir `entrada_id`.
- Para `saida_sem_entrada`, conferir a batida gravada e seu papel efetivo.
- Derivar `data_evento` do turno reconhecido.

As fontes desses identificadores já existem. `app/chamados/detector_anomalias.py:35-53`, `app/api/views.py:630-650,737-755`, `app/chamados/services/disputa_emissao.py:704-745`

Em `perguntar_entradas_pendentes`, aplicar a mesma verificação antes de acrescentar o dia ao conjunto de dias pendentes. Atualmente basta encontrar a batida e obter seu dia. `app/chamados/services/disputa_emissao.py:278-303`

**C. Corrigir os vetos da lei e do repasse.**

Em `_turno_noturno_completo` e `classificar_falta`, considerar o turno efetivamente cobrado. A existência de outra entrada aberta no dia deve ser respeitada, inclusive quando houver um par noturno fechado. O fallback sem escala também precisa distinguir turno completo de turno aberto. `app/escala/servico_jornada.py:249-260,364-366,478-492`, `app/docs/LEIS.md:156`

Em `_orfao_resolvido_cross_meianoite`, revisar o veto genérico por par e dia civil para consumir o turno correspondente. `app/chamados/services/disputa_emissao.py:786-814,878-884`

**D. Corrigir a publicação da testemunha quando necessário.**

Há dois tipos de pergunta no modelo:

- `origem_marco='nominal'`, que cobra o marco previsto.
- `origem_marco='batida_sem_par'`, que cobra a ponta faltante registrada pela ata.

`app/chamados/models.py:3022-3025`, `app/chamados/juizes.py:1004-1042`

A fabricação da segunda já recebe o resultado do pareador por `realizado_turno_aberto`. Se o julgamento atual reconhece o par e a ata ainda declara a ponta aberta, a correção pertence ao cartório. O ponto exato que produziu eventual ata incorreta nas 43 perguntas é [nao verificado]. `app/escala/utils.py:2202-2218`, `app/escala/orfa_classe.py:48-55`, `app/ponto/services/cartorio.py:1657-1667,1729-1747`

### 4.2 Campos e autoridades

| Campo | Escritor relevante | Leitor relevante |
|---|---|---|
| `DisputaSupervisao.contexto`, `motivos` | Agregação da disputa e repasse | Gerador e `perguntar_entradas_pendentes` |
| `PerguntaDisputa.data_evento`, `colaborador`, `motivo`, `instancia_marco` | Porta `_nascer` | Identidade do fato, C6, materialização |
| `PerguntaDisputa.origem_marco` | `_criar_pergunta_se_couber` | `fato_do_marco_no_espelho` |
| `CelulaDia.ata`, `veredito` | Cartório por `lavrar_veredito` | Leitor da lâmpada, fábrica e C6 |
| `materializada_em`, `materializada_por`, `via_resolucao` | `PerguntaDisputa.carimbar` | C6 e `q_vivas` |

Referências por linha, na ordem da tabela:

- `app/chamados/models.py:1975-1982`, `app/chamados/services/disputa_emissao.py:277-305,580-608,769-775`
- `app/chamados/models.py:3030-3045,3476,3534-3537,3670-3684`, `app/chamados/juizes.py:346-350`
- `app/chamados/services/disputa_emissao.py:921-946,1321-1326`, `app/chamados/juizes.py:1027-1039`
- `app/escala/models.py:1930-1938,1979`, `app/ponto/services/cartorio.py:2192`, `app/chamados/juizes.py:1646-1665`
- `app/chamados/models.py:3796-3816,4232-4293`, `app/chamados/juizes.py:1599-1648`

O desenho usa os campos existentes. A pergunta da família MARCO pertence ao dia e à instância do marco. A FK `batida_origem` está reservada à identidade da família BATIDA. `app/chamados/models.py:3030-3044`

### 4.3 Testes pela regra [nao verificado]

Casos propostos, ainda sem execução [nao verificado].

| Caso | Resposta esperada | Mutante atingido |
|---|---|---|
| E 31/10 19h, S 01/11 07h e detector consultado posteriormente | Zero perguntas pelo turno completo | Corte pelo dia civil |
| DNA histórico que faz o julgamento completo divergir do pareador simplificado | Emissor acompanha o julgamento completo | Restauração do pareador sem alimentação |
| Contexto capturado antes da S e emissão depois dela | Zero nova pergunta pela E já fechada | Emissão com contexto vencido |
| E, S de intervalo e E de retorno, sem saída final | Uma pergunta legítima | Qualquer S fecha turno |
| Par fechado e outra entrada efetivamente aberta | Continua a cobrança da entrada aberta | Qualquer par absolve o dia inteiro |
| Saída retratada | Continua a cobrança da entrada aberta | Inclusão de batida retratada |
| Pergunta viva, chegada posterior da S, lâmpada própria acesa e dia encerrado | Carimbo `fantasma`, trilha e encerramento idempotente | Evento ausente ou fechamento pelo marco errado |
| Pergunta respondida com divergência | Preservar a resposta para decisão | Encerramento automático indiscriminado |
| Saída sem entrada verdadeira | Preservar a cobrança correspondente | Remoção indiscriminada do motivo guarda-chuva |

Arquivos para extensão dos testes: [nao verificado]

- `app/ponto/tests/test_bloqueio_orfao_nucleo.py:23-37`
- `app/chamados/tests/test_plantio_noturno_mais1.py:77-97,132-146`
- `app/chamados/tests/test_hx_entradas_pendentes.py:32-71`
- `app/escala/tests/test_selo_b5c_universo_da_jornada.py:80-104,130`
- `app/chamados/tests/test_orfas_pelo_evento.py:96-174`
- `app/ponto/tests/test_atela_pergunta_sem_par.py:77-134,484-523`

O caso misto está decidido pela L-133. A entrada aberta das 17h permanece cobravel mesmo com o par 18h–00h fechado. `app/docs/LEIS.md:156`

### 4.4 O que acontece com as vivas existentes

Para as perguntas sem resposta cujo marco foi efetivamente cumprido, a porta existente é:

```text
cartorio.julgar_celula
    → EventoCelula
    → encerrar_orfas_pela_lampada
    → PerguntaDisputa.encerrar_fantasma
    → PerguntaDisputa.carimbar
```

`app/ponto/services/cartorio.py:2406`, `app/chamados/reconciliador.py:1772-1804,1477-1505`, `app/chamados/models.py:4120-4128`

Após a reconstrução autorizada da ata, existe a semeadura do estoque por `consumir_eventos_celula --semear`, seguida do consumo normal. A trilha registra `pergunta_fantasma_pela_lampada`, o estado anterior, via, instante, autor e célula. `app/chamados/management/commands/consumir_eventos_celula.py:25-31`, `app/chamados/reconciliador.py:1480-1488,1617-1651`

O vigia `reconciliar_perguntas_orfas --alarme` é somente leitura. `app/ponto/management/commands/reconciliar_perguntas_orfas.py:3-26`

A competência aberta segue a reconstrução pela porta, com DIFF e reversão. A exportada segue L-092/L-113 e a decisão do DP aplicável. `app/docs/LEIS.md:144,147,161`, `app/ponto/services/cartorio.py:1659-1664`

Há uma porta de retratação por ocorrência, `DisputaSupervisao.remover_motivo(..., pergunta=p, agora=agora)`, atualmente usada no escopo da lavra CSF. Ela produz `motivo_retratado` com ato de retratação. Seu uso nesta BUG exigiria respeitar aquele escopo. `app/chamados/models.py:2481-2508,2561-2564`, `app/chamados/reconciliador.py:609-644`

Quantas das 43 sairão pela porta após a correção da origem é [nao verificado].

## 5. Consulta somente leitura para produção

A consulta abaixo usa:

- A vitalidade exata por `pergunta_viva`. `app/chamados/juizes.py:936-977`
- O pareador histórico `turnos_do_colab`. `app/ponto/turnos.py:1864-1879`
- A competência do dia por `competencia_do_dia_entregue`, que respeita o corte da empresa e a vigência do TXT. `app/chamados/services/vigia_fio.py:839-861`

Conta também os dias mistos. Como a família MARCO identifica a pergunta por dia e marco, encontrar um par nesse dia não prova que todas as entradas foram fechadas. `app/chamados/models.py:3030-3044`, `app/docs/LEIS.md:156`

Para executar no shell Django conectado à produção, em transação somente leitura. Consulta preparada, execução [nao verificado].

```python
from collections import defaultdict
from datetime import timedelta

from django.db import connection, transaction
from django.utils import timezone

from chamados.models import PerguntaDisputa
from chamados.juizes import pergunta_viva
from chamados.services.vigia_fio import competencia_do_dia_entregue
from ponto.turnos import turnos_do_colab, data_local

agora = timezone.now()
memo_comp = {}
memo_turnos = {}

def grupo():
    return {
        'perguntas': 0,
        'pessoas': set(),
        'dias': set(),
        'pessoa_dia': set(),
    }

resultado = defaultdict(grupo)

def contar(dono, classe, colab, dia):
    r = resultado[dono, classe]
    r['perguntas'] += 1
    r['pessoas'].add(colab)
    if dia is not None:
        r['dias'].add(dia)
        r['pessoa_dia'].add((colab, dia))

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    qs = (
        PerguntaDisputa.objects
        .filter(motivo='orfao_14h')
        .select_related('disputa__colaborador__empresa', 'celula')
        .prefetch_related('decisoes')
        .order_by('pk')
    )

    for p in qs.iterator(chunk_size=500):
        if not pergunta_viva(p, agora=agora):
            continue

        c = p.disputa.colaborador
        dia = None if p.conversa else p.data_evento
        entregue = competencia_do_dia_entregue(
            dia, c.empresa, memo=memo_comp
        )
        dono = 'exportada' if entregue else 'aberta'

        contar(dono, 'vivas', c.pk, dia)

        if dia is None:
            contar(dono, 'sem_dia', c.pk, dia)
            continue

        if c.pk not in memo_turnos:
            por_dia = defaultdict(list)
            for t in turnos_do_colab(c, None, None, ate=agora):
                por_dia[t.data_turno].append(t)
            memo_turnos[c.pk] = por_dia

        turnos = memo_turnos[c.pk].get(dia, [])
        pares = [
            t for t in turnos
            if not t.aberto
            and t.entrada is not None
            and t.saida is not None
        ]
        noturnos = [
            t for t in pares
            if t.cross_meianoite
            and data_local(t.entrada.timestamp) == dia
            and data_local(t.saida.timestamp) == dia + timedelta(days=1)
        ]
        tem_aberta = any(
            t.aberto and t.entrada is not None for t in turnos
        )

        if pares:
            contar(dono, 'com_par', c.pk, dia)

        if noturnos:
            contar(dono, 'com_par_noturno', c.pk, dia)
            classe = 'misto' if tem_aberta else 'par_noturno_sem_aberta'
            contar(dono, classe, c.pk, dia)

for dono in ('aberta', 'exportada'):
    for classe in (
        'vivas', 'com_par', 'com_par_noturno',
        'par_noturno_sem_aberta', 'misto', 'sem_dia',
    ):
        r = resultado[dono, classe]
        print(
            dono, classe,
            'perguntas=', r['perguntas'],
            'pessoas=', len(r['pessoas']),
            'dias=', len(r['dias']),
            'pessoa_dia=', len(r['pessoa_dia']),
        )
```

Campos consultados em `app/chamados/models.py:3013-3044,4852`, `app/colaboradores/models.py:321`, `app/ponto/models.py:27-29`. Os atributos do resultado do pareador estão declarados em `app/ponto/turnos.py:43`.

A linha `par_noturno_sem_aberta` é a candidata mais direta ao passivo desta obra. `misto` exige verificar a pergunta e o marco específico. `app/docs/LEIS.md:156`

## 6. Leis que respondem

| Lei | Aplicação |
|---|---|
| L-001, L-002, L-003 | Cura na origem, consumidor lê a autoridade e medida usa função real. `app/docs/LEIS.md:59-61` |
| L-007 | Escritor e trilha. `app/docs/LEIS.md:65` |
| L-025 | Universo apurável exclui retratadas. `app/docs/LEIS.md:76` |
| L-061 | Consumidor lê a lâmpada lavrada. `app/docs/LEIS.md:97` |
| L-073 | Teto por instante ou fato encerrado. `app/docs/LEIS.md:102` |
| L-085 | Jornada pertence ao dia do início. `app/docs/LEIS.md:119` |
| L-087 | Papel da batida decidido pelo juiz contra os marcos. `app/docs/LEIS.md:121` |
| L-099, L-110 | ESTRUTURA e teste pela regra. `app/docs/LEIS.md:124,138` |
| L-121, L-124 | Reconstrução pela porta e tratamento da competência entregue. `app/docs/LEIS.md:144,147` |
| L-130 | Resposta exige texto e instante, com preservação da trilha. `app/docs/LEIS.md:153` |
| L-133 | Outra entrada realmente aberta continua cobravel mesmo havendo par fechado. `app/docs/LEIS.md:156` |

**Perguntas de lei sem resposta escrita para o escopo desta BUG: 0.** A emissão obedece ao pareador. O encerramento obedece à lâmpada lavrada. Eventual desalinhamento da lâmpada pertence à cura no cartório. `app/docs/BACKLOG.md:3448,1874`, `app/docs

[truncado em 20000 de 23224 caracteres]

## 19/12 18:18 · sessao a650bf3a1088 · LOGGING-DO-PONTO-SAI-PELO-LASTRESORT-DO-PYTHON · leitura · origem=Code

RESUMO: achado | proximo: conciliar a fila com a cura de 25/10 e conferir a raiz da mensageria | onde: app/config/settings/saas.py:183

**A classe do defeito está curada no SaaS nesta cópia.** A raiz existe, preserva WARNING, formata os registros e encaminha ERROR para o arquivo. A mensageria ainda carece de configuração explícita e o perfil on-prem continua com o defeito. `app/config/settings/saas.py:151-184`, `mensageria/config/settings.py:1-53`, `app/config/settings/prod.py:55-75`.

Cópia examinada pelo hash informado, `90bcd7bdb85cdee424a6551a0170cd1636ad5d2d`. A confirmação independente do hash pelo Git ficou indisponível. [nao verificado]

## 1. Settings e processos de produção

| Processo | Settings declarado | Estado do defeito |
|---|---|---|
| Web `saas_ui` | `config.settings.saas` | Curado. `app/docs/INFRA.md:37-39`, `app/config/wsgi.py:14`, `app/config/settings/saas.py:183` |
| Web `saas_core` | `config.settings.saas` | Curado. Mesmas referências da UI. |
| Comandos Django do SaaS | `config.settings.saas` | Curado pelo mesmo settings. `app/manage.py:9` |
| Crons Django por empresa | `config.settings.saas` | Executam `manage.py tenant_command` em `saas_core`. `app/config/crons.py:21,2030-2033` |
| Web da mensageria | `config.settings` | Ausência de `LOGGING` explícito. `mensageria/config/wsgi.py:3`, `mensageria/config/settings.py:1-53`, `docker-compose.mensageria.yml:20` |
| Comandos e crons da mensageria | `config.settings` | Mesma lacuna de configuração. `mensageria/manage.py:4`, `mensageria/bin/sentinela_diario.sh:16`, `mensageria/bin/negou_fogo_diario.sh:10-11` |
| On-prem legado | `config.settings.prod` | Sem raiz configurada. O próprio arquivo declara que esse perfil não está em uso. `app/config/settings/prod.py:31-35,55-75` |

Os pontos de entrada usam `setdefault`, permitindo sobrescrita por variável de ambiente. Os settings efetivamente carregados pelos processos vivos permanecem [nao verificado]. `app/config/wsgi.py:14`, `app/config/asgi.py:14`, `app/manage.py:9`, `mensageria/config/wsgi.py:3`.

### Roteamento atual do SaaS

| Logger | DEBUG | INFO | WARNING | ERROR |
|---|---|---|---|---|
| Apps sem configuração própria | Descartado | Descartado | Console | Console + `errors.log` |
| `ponto.*` | Descartado | `ponto.log` | `ponto.log` | `ponto.log` + console |
| `django`, `django.request` | Descartado | Descartado | Descartado | Console + `errors.log` |

Fonte da tabela: `app/config/settings/saas.py:122-183`.

O `ponto` já tem arquivo próprio em INFO e interrompe a propagação. Seu WARNING deixou de aparecer pelo `lastResort` e possui destino específico. Seu ERROR também fica fora de `errors.log`, sendo registrado em `ponto.log` e console. `app/config/settings/saas.py:160-181`.

Os handlers de console são `logging.StreamHandler` sem `stream` explícito, portanto o destino padrão é stderr. O Docker agrega essas emissões aos logs do container. `app/config/settings/saas.py:131-135,155-159`, `bin/vigia_logins.sh:45`.

### Particularidade do Gunicorn

As duas cascas declaram uma raiz Gunicorn em INFO com handlers vazios. Os loggers próprios de acesso e erro são isolados. A configuração Django posterior instala a raiz do SaaS. Uma cura na configuração do Gunicorn poderia interferir no contrato de acesso já existente. `app/gunicorn.conf.py:103-115`, `app/gunicorn.core.conf.py:95-107`, `app/core/tests/test_access_log_persistido.py:61-85`.

Na mensageria, a declaração disponível executa Gunicorn sem configuração de logging própria. Existem emissores reais, inclusive o WARNING de `nucleo.diario` e o ERROR do comando `enviar_outbox`. O comportamento efetivo do Gunicorn e do `lastResort` nesse serviço permanece [nao verificado]. `docker-compose.mensageria.yml:20`, `mensageria/nucleo/diario.py:146`, `mensageria/nucleo/management/commands/enviar_outbox.py:72`.

## 2. Quem lê os logs

### Leitores operacionais

| Leitor | O que consome | Efeito possível da mudança |
|---|---|---|
| Docker logs | Streams das cascas | WARNING de app passa a ter hora, nível e logger. `app/config/settings/saas.py:151-159` |
| `importerror_na_janela.sh` | `errors.log`, timestamp, `Internal Server Error:` e traceback | Novo ERROR pode entrar no universo lido. Duplicação pode inflar contagem. `bin/importerror_na_janela.sh:16,27-48`, `bin/deploy.sh:407` |
| `selo_paginas_500.sh` | Linhas Docker que casam ` -> 50[0-9] ` | Duplicata que case o padrão aumenta o contador. `bin/selo_paginas_500.sh:15-19`, `bin/placar_code.sh:174` |
| Vigia de logins | Docker logs de `saas_core`, `POST /api/auth/login/` | Duplicata aumenta tentativas e 401 por linha. O conjunto de aparelhos usa deduplicação. `bin/vigia_logins.sh:45-54`, `bin/vigia_logins_conta.py:20-38` |
| Lavra de abriu e não bateu | Docker logs das duas cascas | O parser exige campos de acesso. Duplicata idêntica é absorvida pelos conjuntos usados na apuração. `bin/lavrar_abriu_nao_bateu.sh:20-24`, `app/ponto/services/abriu_nao_bateu.py:31-90` |
| Placar, latência UI | Linhas de acesso em Docker logs | Duplicação parcial pode alterar amostragem e p95. `bin/placar_code.sh:428-442` |
| Portas da tela | `access-ui.log*` | Conta requisições e usuários distintos. O isolamento dos loggers Gunicorn protege esse leitor da raiz Django. `app/core/portas_da_tela.py:109-125`, `app/gunicorn.conf.py:103-115` |
| Codex, latência core | `access-core.log*` | Depende do arquivo de acesso persistido. `bin/codex_pergunta.sh:787-790` |

A ocorrência real de novas linhas que coincidam com os padrões dos vigias permanece [nao verificado].

### Leitor específico de `ponto.log`

Há consumidor de negócio das linhas de recusa crítica, inclusive nos arquivos rotacionados.

- `bin/recusa_estado.py:35-45,59-68` chama o leitor de `app/core/recusa_critica.py:95-139`.
- `bin/gerar_estado.py:247-256` leva os contadores ao ESTADO.
- `app/api/views_mensageria.py:142-151,1873-1888` usa o caminho configurado pelo `pontofile` para responder à mensageria.
- `bin/tests/test_recusa_estado.sh:96-117,199-214,229-240` certifica o leitor, inclusive a contagem de linhas repetidas.

Mover a recusa para outro arquivo, alterar seu formato ou duplicá-la em `ponto.log` pode mudar o resultado desses consumidores. `app/core/recusa_critica.py:95-139`, `bin/tests/test_recusa_estado.sh:229-240`.

### Crons, sondas e vigias de execução

| Consumidor | Contrato observado |
|---|---|
| Crons | Redirecionam stdout e stderr para logs individuais. Linhas novas aparecem nesses arquivos. `app/config/crons.py:2020-2034` |
| Vigia de cron quebrado | Julga RC, incluindo o significado especial de RC 2. A mudança apenas no logging não altera essa decisão. `bin/cron_run.sh:11-36` |
| Sonda frota | Filtra stdout e mantém stderr separado. `bin/sonda_frota.sh:41-47` |
| Sonda leitura | Seleciona `sombra` ou `saas` e captura stdout junto com stderr. `bin/sonda_leitura.sh:94-96,203,235-243` |
| Sonda rollback | Procura o último marcador `^SONDA_ROLLBACK\|`. `bin/sondas.sh:36-42`, `bin/sondas_rollback.py:66-72` |
| Vigia árvore | Executa testes em `ci`, captura ambos os streams e verifica o resultado do unittest. `bin/vigia_arvore.sh:85-86,105,113,133-148`, `bin/vigia_veredito.sh:11-15` |
| Placar, comandos | Há leitor que usa `tail -2` antes de extrair a métrica. Uma linha adicional no fim da saída pode deslocá-la. `bin/placar_code.sh:514-516` |

Por isso, o destino stderr do handler merece ser preservado no desenho. A ocorrência concreta de corrupção dessas saídas em produção está [nao verificado]. `bin/sonda_frota.sh:41-47`, `bin/placar_code.sh:514-516`.

### Testes com `assertLogs` e `assertNoLogs` [nao verificado]

O censo encontrou consumidores nos seguintes grupos.

- **Core:** `app/core/tests/test_engolir_loud.py:15,25,33`, `app/core/tests/test_contrato_recusa_critica.py:232,241`.
- **API:** `app/api/tests/test_ausencia_4xx_com_motivo.py:76-166`, `app/api/tests/test_bo_atestado_409_mudo.py:75`, `app/api/tests/test_o204_hora_do_aparelho.py:106,126`.
- **Chamados:** `app/chamados/tests/test_hx_ata_nao_sabe.py:85`, `test_raiz_disputa_acervo.py:297`, `test_e4c_f5_a1c_passagem_da_ausencia.py:497`, `test_hx_disputa_muda_sem_ata.py:54`, `test_o318_card_nao_oferece_o_que_a_porta_recusa.py:186`, `test_badge_topo_coerente.py:51`, `test_e4_c20.py:200`.
- **Ponto:** `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:340,419,453`, `test_feriado_um_juiz_porta.py:512`, `test_e4b_c5_sem_banco.py:1797,1812`, `test_guardas_par_relampago.py:83`, `test_feriado_um_juiz.py:228`, `test_razao_sobra_c11_sem_banco.py:780,796`, `test_selo_engolir_conta.py:62`, `test_juiz_unico_eventos.py:443,598-638`, `test_lost_update_ausencia_c10.py:151`, `test_previsto_zerado_sem_guarda.py:239-300`, `test_o273_recusa_do_sistema_envelhece.py:264`.
- **Colaboradores:** `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:273`, `test_calendario_um_juiz.py:97`.
- **Folha:** `app/folha/tests/test_porta_sem_beco_item4.py:111`, `test_porta_sem_beco_item2.py:221-595`.

Esses testes capturam registros no logger escolhido. Conseguem encontrar a emissão original, inclusive INFO, independentemente de seu destino na configuração de produção. Precisam do selo de roteamento como complemento. `app/core/tests/test_engolir_loud.py:15-37`, `app/ponto/tests/test_logging_de_todo_app.py:12,69-101`.

### Testes que leem stderr [nao verificado]

Foram encontrados testes de stderr explícito dos comandos Django, entre eles `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:386-396`, `app/chamados/tests/test_medir_passivo_slot_celula.py:130-140` e `app/escala/tests/test_desfazer_corroboracao_regua_sem_banco.py:24,66`. Existe também captura de stderr do argparse nos testes `app/chamados/tests/test_e4a2_disparar_e_vigia.py:121` e `test_e4a2_matriz_memoria.py:98`.

Nenhum leitor que exija especificamente o formato cru do `lastResort` foi localizado na busca. A ausência absoluta desse tipo de leitor permanece [nao verificado].

## 3. Volume e dado pessoal

### INFO que passaria a aparecer

O censo estático encontrou 27 pontos de chamada INFO e um DEBUG, excluindo testes e migrações. Destes, 16 INFO ficam abaixo da raiz WARNING do SaaS. Para fazê-los aparecer seria preciso baixar o nível efetivo do logger **e** do handler. `app/config/settings/saas.py:155-183`.

| App/logger | Conteúdo que passaria a aparecer em INFO |
|---|---|
| `chamados.signals` | Disputa e quantidade de regularizações materializadas. `app/chamados/signals.py:151-152` |
| `chamados.fcm_utils` | Tipo de mensagem, ID e prefixo real do token FCM. `app/chamados/fcm_utils.py:86` |
| `chamados.services.disputa_emissao` | Disputa, perguntas sem dia e motivos de supressão de push. `app/chamados/services/disputa_emissao.py:456,2061-2062` |
| `chamados.reconciliador` | IDs, datas, status, vetos e motivos. `app/chamados/reconciliador.py:1110,1114-1115,1128,1233,1236-1238,1255,2114,2135` |
| API | Registro e logout de FCM, colaborador e prefixo do token. `app/api/views.py:2400,2415`, `app/api/views_core.py:998` |
| `escala.services.cadastro_tipo` | Tipo anterior/novo, motivo livre e ator. `app/escala/services/cadastro_tipo.py:137-138` |

### INFO que já possui destino

As outras 11 chamadas INFO estão sob `ponto.*` e possuem destino em `ponto.log`. `app/config/settings/saas.py:160-167,181`.

- Fechamento, período, minutos, IDs, motivos e contadores. `app/ponto/services/fechamento.py:1083-1084,1254-1255,1616-1617,1765-1766,2084-2086,2248-2250,2282-2284`.
- Metadados de upload, ID, tipo, tamanho e plataforma. `app/api/views.py:1686-1689,1751-1755`, `app/ponto/views.py:2650-2654`.
- Ensaio de apuração, período, empresas e quantidade de colaboradores. `app/ponto/services/diff_frota.py:95-97`.

O DEBUG direto localizado registra falha no fechamento de anexo, ID da ausência e `exc_info`. Continua suprimido mesmo que a raiz seja baixada para DEBUG, devido ao nível INFO próprio do `ponto`. `app/ponto/services/atestados_lote.py:170-172`, `app/config/settings/saas.py:161-167,181`.

A frequência efetiva dessas chamadas e o volume diário adicional são [nao verificado].

### Dados pessoais

Há exposição possível também nos níveis que já possuem destino.

| Dado | Evidência |
|---|---|
| Nome completo | ERROR de recálculo escreve `colab.nome`. `app/ponto/services/fechamento.py:1578-1580` |
| CPF integral | WARNING de diagnóstico de câmera. `app/api/views.py:2609-2621` |
| Username que pode conter CPF | Warnings de regeneração, recusa crítica e push. Há criação e atualização de username a partir do CPF. `app/ponto/portas/regen_exportada.py:329-331`, `app/core/recusa_critica.py:70-85`, `app/chamados/push_utils.py:54`, `app/colaboradores/views.py:1285-1296,1462-1464` |
| Token | Prefixo real de 12 caracteres do FCM, inclusive em INFO, WARNING e ERROR. `app/chamados/fcm_utils.py:44,86,91,97`, `app/api/views.py:2400,2415`, `app/api/views_core.py:998` |
| Matrícula e texto livre | Diagnóstico e resposta inválida. `app/api/views.py:2431-2436`, `app/chamados/models.py:4481-4498` |
| Atestado | A allowlist exclui descrição, CID, médico, nome e conteúdo do arquivo. Registra mensagem de erro, que pode carregar conteúdo livre. `app/api/views.py:1864-1868,1883-1887` |
| Coordenadas | Os logs identificados do ping registram contexto da assinatura, IDs e mensagens de erro. As coordenadas não aparecem como argumentos diretos nesses registros. `app/api/views.py:138-204,2261-2276`, `app/api/views_core.py:56-120,869-874` |

A presença efetiva de informações pessoais adicionais em exceções, motivos livres ou tracebacks permanece [nao verificado]. `app/core/observ.py:73-82`, `app/core/erros.py:73-75`.

### Rotação e acesso

| Arquivo | Nível | Rotação |
|---|---|---|
| `/app/logs/errors.log` | ERROR | 5 MiB, três backups. `app/config/settings/saas.py:136-143` |
| `/app/logs/ponto.log` | INFO | 5 MiB, três backups. `app/config/settings/saas.py:160-167` |
| `/app/logs/errors.log` on-prem | ERROR | 5 MiB, três backups. `app/config/settings/prod.py:63-69` |

O diretório é criado com `makedirs(..., exist_ok=True)`. Os handlers não estipulam modo de permissão. `app/config/settings/saas.py:118`, `app/config/settings/prod.py:54`.

Permissões, proprietário, grupo, umask, retenção do Docker e comportamento da rotação concorrente com múltiplos workers em produção estão [nao verificado].

## 4. A classe já foi curada?

**Sim, no settings SaaS, pela obra LOG-BEST-EFFORT-EM-DOBRO.** O registro de fechamento informa pouso de `a86d0e1d` em 25/10 e registra a linha formatada de smoke. `app/docs/BACKLOG.md:1250`, `app/docs/RELATO-ARQUIVO.md:50506-50512`.

Existe uma divergência documental. A linha original continua em FILA e a linha fechada atribui a alteração a `base.py`. O código efetivo da cura nesta cópia está em `saas.py`. `app/docs/BACKLOG.md:3336,1250`, `app/config/settings/saas.py:151-184`.

O selo `test_logging_de_todo_app.py` já verifica:

- Existência de handler na cadeia. `app/ponto/tests/test_logging_de_todo_app.py:78-82`.
- Ausência do mesmo handler duas vezes na cadeia. `app/ponto/tests/test_logging_de_todo_app.py:84-91`.
- Passagem de WARNING e presença do formatter denominado `full`. `app/ponto/tests/test_logging_de_todo_app.py:93-101`.

O resultado atual da execução dos testes permanece [nao verificado]. O relato registra uma execução histórica verde, `app/docs/RELATO-ARQUIVO.md:50511`.

**Lacunas do selo existente:**

- Examina apenas o dict de `saas.py`. `app/ponto/tests/test_logger_ponto_vai_para_arquivo.py:32-45`.
- O censo de loggers aceita argumentos literais e perde casos com `__name__`, constantes como `LOGGER` e outros nomes dinâmicos. `app/ponto/tests/test_logging_de_todo_app.py:26-50`, `app/core/recusa_critica.py:30,85`.
- A asserção de formato verifica o identificador `full`, permitindo que seu formato real seja alterado. `app/ponto/tests/test_logging_de_todo_app.py:100-101`.
- Dois handlers com nomes diferentes escrevendo no mesmo destino passam pelo teste de duplicação por nome. `app/ponto/tests/test_logging_de_todo_app.py:84-91`.

## 5. Desenho mais curto da cura

### SaaS

A solução na origem está presente. O trecho que realiza a cura é este, dentro de `LOGGING`.

```python
'appconsole': {
    'level': 'WARNING',
    'class': 'logging.StreamHandler',
    'formatter': 'full',
},
```

```python
'root': {'handlers': ['appconsole', 'errfile'], 'level': 'WARNING'},
```

`app/config/settings/saas.py:155-159,183`.

O formato é `%(asctime)s %(levelname)s %(name)s %(message)s`, com WARNING no console e ERROR também no arquivo rotativo. `app/config/settings/saas.py:122,136-143,155-159`.

O próximo passo no SaaS é regularizar a fila e complementar a comprovação. A implementação já atende à regra de curar a raiz e à proibição de INFO em `errors.log`. `app/docs/BACKLOG.md:3336`, `app/config/settings/saas.py:136-183`.

### `prod.py`, se confirmado algum consumidor ativo

Proposta de delta mínimo, reproduzindo a regra da raiz existente no SaaS e eliminando a duplicação do handler dos loggers Django.

```python
# Dentro de handlers
'appconsole': {
    'level': 'WARNING',
    'class': 'logging.StreamHandler',
    'formatter': 'full',
},

# Dentro de loggers
'django.request': {
    'handlers': ['errfile'], 'level': 'ERROR', 'propagate': False,
},
'django': {
    'handlers': ['errfile'], 'level': 'ERROR', 'propagate': False,
},

# Dentro de LOGGING
'root': {'handlers': ['appconsole', 'errfile'], 'level': 'WARNING'},
```

Base da proposta: `app/config/settings/prod.py:55-75`, `app/config/settings/saas.py:155-174,183`. O perfil on-prem é declarado inativo em `app/config/settings/prod.py:31-35`.

### Mensageria

Proposta de cura para o serviço separado, condicionada à confirmação da lacuna no processo efetivo. Como o serviço monta `./mensageria` em `/srv`, o desenho abaixo dá a ele arquivo próprio persistente nesse volume. O caminho novo é uma decisão técnica proposta, ainda sem comprovação de permissões. `docker-compose.mensageria.yml:13-14`, `mensageria/Dockerfile:2`, [nao verificado].

```python
import os

os.makedirs('/srv/logs', exist_ok=True)

LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'full': {'format': '%(asctime)s %(levelname)s %(name)s %(message)s'},
    },
    'handlers': {
        'appconsole': {
            'level': 'WARNING',
            'class': 'logging.StreamHandler',
            'formatter': 'full',
        },
        'errfile': {
            'level': 'ERROR',
            'class': 'logging.handlers.RotatingFileHandler',
            'filename': '/srv/logs/errors.log',
            'maxBytes': 5 * 1024 * 1024,
            'backupCount': 3,
            'formatter': 'full',
        },
    },
    'loggers': {
        'django.request': {
            'handlers': ['appconsole', 'errfile'],
            'level': 'ERROR',
            'propagate': False,
        },
        'django': {
            'handlers': ['appconsole', 'errfile'],
            'level': 'ERROR',
            'propagate': False,
        },
    },
    'root': {'handlers': ['appconsole', 'errfile'], 'level': 'WARNING'},
}
```

Modelo da regra em `app/config/settings/saas.py:119-183`. Sitio proposto `mensageria/config/settings.py:1-53`. A compatibilidade efetiva com o Gunicorn e as permissões do novo destino precisam de comprovação [nao verificado].

### Casos pela regra, respostas e mutantes

Executar o dict real em processo de teste isolado, redirecionando os arquivos para diretório temporário. O teste vizinho já demonstra emissão com `RotatingFileHandler` isolado. `app/ponto/tests/test_logger_ponto_vai_para_arquivo.py:147-176`.

| Caso | Resposta esperada pela regra | Mutantes que deve matar |
|---|---|---|
| Logger de app comum em WARNING | Uma entrada de console, com data, nível, nome e mensagem. Nenhuma em `errors.log`. `saas.py:122,136-159,183` | Remover raiz, subir raiz/console para ERROR, retirar formato, baixar errfile para WARNING. |
| Mesmo logger em ERROR | Uma entrada no console e uma no arquivo. `saas.py:136-159,183` | Retirar errfile, retirar console, de

[truncado em 20000 de 29706 caracteres]

## 19/12 18:16 · sessao fb362a1871be · - · - · origem=Ronald (tmux)

**Classe curada em `saas`, com registro de fila desatualizado.** A obra original permanece FILA em `app/docs/BACKLOG.md:3336`. A cura aparece como FECHADA em LOG-BEST-EFFORT-EM-DOBRO, `app/docs/BACKLOG.md:1250`, e está descrita com raiz WARNING, dois handlers e propagação desabilitada em `app/docs/RELATO-ARQUIVO.md:50506-50512`. Estado atual dos processos de produção [nao verificado].

**Leitores e efeitos**

- `bin/importerror_na_janela.sh:16,27-48`, chamado por `bin/deploy.sh:407`, lê `errors.log` ativo e conta ocorrências por timestamp, `Internal Server Error:` e traceback ImportError. Duplicação correspondente duplica contador.
- `bin/selo_paginas_500.sh:15-19`, chamado pelo placar em `bin/placar_code.sh:174`, conta qualquer linha de docker logs contendo ` -> 50[0-9] `. Duplicação correspondente aumenta resultado.
- `bin/vigia_logins.sh:45-54` e `bin/vigia_logins_conta.py:20-38` contam chamadas de login. Duplicação idêntica aumenta tentativas e 401, mas conserva conjuntos de status por IP e percentual de aparelhos. O modo automático pode reverter deploy, `bin/vigia_logins.sh:60-90`.
- `bin/lavrar_abriu_nao_bateu.sh:20-24` e `app/ponto/services/abriu_nao_bateu.py:31-90` extraem eventos e usam conjuntos de colaboradores e pior status. Duplicata idêntica não modifica a conta.
- `bin/placar_code.sh:428-442` lê p95 de acesso UI, sensível à alteração da distribuição de linhas. `app/core/portas_da_tela.py:109-125` conta POST em access-ui.log, sensível à duplicação. `bin/codex_pergunta.sh:787-790` lê latência access-core.log.
- Gunicorn tem destinos próprios, propagação False e raiz deliberadamente vazia, `app/gunicorn.conf.py:103-115`, `app/gunicorn.core.conf.py:95-107`. O selo exige esse arranjo pela fusão de configuração, `app/core/tests/test_access_log_persistido.py:61-85`.
- A recusa tem leitor único e parser dependente do formato completo, `app/core/recusa_critica.py:46-51,95-151`. ESTADO utiliza `bin/recusa_estado.py:35-68` e `bin/gerar_estado.py:247-256`. HAIKU utiliza `app/api/views_mensageria.py:1873-1888`. Duplicar linhas em ponto.log aumenta as contagens. O contrato prova escrita e leitura de uma recusa em `app/core/tests/test_contrato_recusa_critica.py:203-228`.
- Crons capturam ambas as saídas em arquivo, `app/config/crons.py:2020-2034`. Vigia de cron utiliza exit code e duração, `bin/cron_run.sh:11-36`.
- Sondas capturam stdout ou stdout+stderr, `bin/sonda_frota.sh:41-47`, `bin/sonda_leitura.sh:235-243`. `bin/sondas.sh:36-42` lê o último marcador `SONDA_ROLLBACK|`. O marcador é emitido por print, `bin/sondas_rollback.py:66-72`.
- A mudança stderr→stdout pode afetar consumidores de saída de comandos. `bin/placar_code.sh:514-516` seleciona `tail -2` com stderr descartado. Ocorrência de novas linhas após as métricas [nao verificado]. O command escreve suas três linhas explicitamente em `app/core/management/commands/placar_haiku_acoes.py:16-21`.
- Vigia árvore roda CI e captura os dois streams, `bin/vigia_arvore.sh:85-86,105,113,133-135,148`, e procura marcadores de unittest. Veredito lê `^OK`, `^FAILED`, `Ran 0 tests`, `bin/vigia_veredito.sh:11-15`.
- Vigia esteira é programa stdlib executado no host, `bin/vigia_esteira.sh:11`, `app/core/esteira_vigia.py:19,39,936,1653-1698`. Seu stdout e stderr vão ao mesmo arquivo de serviço, `bin/hasner-esteira.service:15-17`. Settings Django não configuram esse processo.

**Testes** [nao verificado]

Os `assertLogs` e `assertNoLogs` encontrados usam nomes específicos, por exemplo `app/core/tests/test_engolir_loud.py:15-37`, `app/api/tests/test_ausencia_4xx_com_motivo.py:76-166` e `app/ponto/tests/test_juiz_unico_eventos.py:598-638`. Testam emissão de records e conteúdo, com destino de captura temporário. A configuração efetiva de produção fica fora dessa prova.

Testes que leem stderr de commands capturam `self.stderr`, por exemplo `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:386-396`, `app/escala/tests/test_desfazer_corroboracao_regua_sem_banco.py:24,66` e `app/chamados/tests/test_medir_passivo_slot_celula.py:130-140`. Os respectivos escritores usam streams de command, como `app/escala/management/commands/desfazer_corroboracao_regua.py:52` e `app/chamados/management/commands/medir_passivo_slot_celula.py:194`.

**Selo da raiz existente e lacunas**

`app/ponto/tests/test_logging_de_todo_app.py:26-50` enumera nomes literais de getLogger e engolir. `:53-65` reconstrói cadeia. `:74-101` verifica não vacuidade, presença de handler, ausência de repetição de nomes de handlers, nível e nome do formatter. O extrator lê exclusivamente `saas.py`, `app/ponto/tests/test_logger_ponto_vai_para_arquivo.py:34-45`.

Lacunas concretas do selo são configuração de outros settings, logger `__name__` e constantes, formato real de `full`, nível de `errfile`, dois handlers diferentes para mesmo destino e emissão real da raiz. A constante `LOGGER` de recusa exemplifica chamada omitida pelo censo, `app/core/recusa_critica.py:30,85`.

Nenhum teste executado. Nenhum arquivo criado, editado ou apagado. [nao verificado]

_5178 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
