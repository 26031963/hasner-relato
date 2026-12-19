# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 19:31** · publicado em **19/12/2026 19:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 19:31 · sessao c70d72ae2ba4 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a prioridade das vagas e a abrangencia do bloqueio de obras novas | onde: app/docs/CORTES.md:822, app/docs/RELATO.md:6456-6457

## DIVERGENCIA

1. **Prioridade das três leituras.** O item (2) dá preferência às leituras quando houver espera de pista superior a 30 minutos. A ORDEM-VIVA-1912-1012 reserva a primeira vaga à cadeia SELOS-LENTOS → B3 → ESMERIL e à PISTA-PESO, quando houver passo andável. O aval altera essa precedência sem declarar `corte Ronald`. (`app/docs/CORTES.md:822`, `CLAUDE.md:208-212`, `.claude/skills/fila-e-dossie/SKILL.md:16-35`)

2. **Bloqueio indiscriminado de obras novas.** O item (2) retém qualquer obra nova admitida pela ENTRADA-DE-OBRA. PECA-E-PISTA restringe esse bloqueio à fila livre, preservando o topo da ORDEM VIVA. A definição vigente de pista cheia exige ocupação confirmada nas duas pistas. A espera de um job por 30 minutos é um critério diferente. (`app/docs/PROMPTS.md:3906`, `app/docs/RELATO.md:6456-6457`, `app/docs/BACKLOG.md:3389`)

## NOTA — conferência dos estados

| Item do aval | Conferência |
|---|---|
| DIA-DA-BATIDA | Confere. dna1 está verificada sem bloqueio, aguardando INTERVALO, rebase, baixa da catraca, inteira e opus final. (x_2, PROXIMO, 19/12 18:11) |
| Seis desenhos do censo_16 | Já entregues. O V4 preserva expressamente os desenhos colhidos. (`app/docs/RELATO.md:1494-1496`, `app/docs/CORTES.md:836`) |
| ESMERIL, a13 em voo | Confere. Treze mutantes mortos, volta aguardando VM. Pouso ainda pendente. (x_2, PROXIMO e RUNNER, 19/12 19:17) | [nao verificado]
| Congelamento da 3b | Confere para o construtor sobre o wrapper antigo. O corte das 13:45 autorizou o objetivo do orquestrador sobre o runner, condicionado ao pouso do registro do job. (`app/docs/CORTES.md:754-757`) |
| Etapas 3, 4 e 5 | Confere. Orquestrador, isolamento da volta e isolamento da inteira. Todas ainda sem início registrado. (x_2, RUNNER.md, 19:17) |
| PIRAMIDE P0 fechado | Confere. 1.031 faces, diferença zero, 124 fichas com dinheiro correspondentes a 216 faces. O PROXIMO está desatualizado. (x_2, RELATO:424, leitura_c19 e PROXIMO) |
| Dial 2 | Confere. (`bin/codex_vagas.conf:1`, `app/docs/CORTES.md:790`) |
| Espera superior a 30 minutos e custo de 0,1 a 0,25% por rodada | [nao verificado] |

## NOTA — conformidade com as demais leis

- **L-117 e PARADA 3.** O rascunho solicitado para P1 é compatível com a moratória. Cada pergunta publicada precisa demonstrar a lacuna real, citar as leis candidatas e explicar por que elas não respondem. Questão resolvida pela lei escrita recebe `DECIDIDO PELA LEI`. (`app/docs/LEIS.md:140`, `CLAUDE.md:193-203,219-228`)
- **PARADA 2, 4 e 5.** As leituras são permitidas. Eventual ampliação do `!`, pergunta de desenho ou liberação de B3 segue seu rito próprio. O encaixe técnico cabe ao Code. (`CLAUDE.md:190-192`, `.claude/skills/paradas-e-avais/SKILL.md:20-44`)
- **ENTRADA-DE-OBRA.** Incluir a quarta pergunta sobre peça padrão de mercado. O x_2 também registra ENTRADA-E-LACO-POR-CLASSE-1912-1600, cujo texto integral está [nao verificado]. (`app/docs/PROMPTS.md:3906`, x_2 CORTES:852)
- **DOSSIE-ANTES-DO-CONSTRUTOR.** O objetivo de abrir a fatia seguinte imediatamente exige dossiê completo, conferido, pré-requisitos pousados e vaga disponível. (`.claude/skills/fila-e-dossie/SKILL.md:32-35`)
- **Registros.** A atualização do PROXIMO e as perguntas no RELATO cabem ao Code na colheita. (`.claude/skills/codex-e-agentes/SKILL.md:16-21`, `CLAUDE.md:204-207`)

## O que entregar às três leituras

### A. DIA-DA-BATIDA-JUIZ-UNICO

- **censo_16 integral**, com as dez fatias, autoridades, leitores, REDs e as duas catracas compartilhadas. O trecho fornecido termina no sítio 4. (x_2, censo_16 resumo)
- Laudos **desenho_a e desenho_b**, cobrindo os sítios 5, 6, 7, 11, 15 e 16. (`app/docs/RELATO.md:1483,1494-1496`)
- Dossiês e laudos da prop4 e dna1, inventário dos arquivos em voo na INTERVALO e situação atual das duas catracas. A lista exata das fatias ainda sem construtor está [nao verificado]. (x_2, PROXIMO, 14:03-18:11)
- V4 integral, casos de origem da MOTOR, contraexemplos n1v/n1y e quatro invariantes. (`app/docs/CORTES.md:829,834-839`)

**Entrega esperada:** dossiê por fatia restante, com trechos de código, censo fechado, contrato de entrada, matriz RED, padrão, dependências e perguntas de lei. (`.claude/skills/fila-e-dossie/SKILL.md:32-35`, x_2, CONSTRUTOR-COM-RECORTE)

### B. ESMERIL-DA-FABRICA

- **mapa_runner/r.md integral**, **fatia3b_contrato/r.md**, dossiê do registro do job e RUNNER.md atualizado. (`app/docs/BACKLOG.md:2985`, `app/docs/RELATO.md:6933`, x_2, RUNNER.md)
- Cortes do registro, orquestrador, ESTOQUE-PARADO e V2 da volta. Incluir diff e laudos da a13 disponíveis na colheita. (`app/docs/CORTES.md:748,754-757,787`, x_2, CORTES:860 e PROXIMO)
- Referências já medidas para os contratos: 276 turnos e 1,208 ponto de cota em 99 minutos, 341 minutos perdidos na volta e 166 na inteira. (x_2, RUNNER.md)

**Entrega esperada:** três contratos com responsáveis, dependências, falhas, limites, medidas de aceite e desligamento, preservando a política nos juízes. (`.claude/skills/fila-e-dossie/SKILL.md:36`, `app/docs/CORTES.md:748,754-757`)

### C. PIRAMIDE-DOS-JUIZES

- Aval original com as quatro camadas e etapas P0–P4. (`app/docs/PROMPTS.md:3602`)
- **leitura_c19 integral**, manifesto c16 e deltas c5/c14, fichas da c15 e mapa consolidado das perguntas, juízes e consumidores. (x_2, leitura_c19)
- RELATO:424 vivo e leis existentes sobre autoridade, célula soberana e escritor único. (x_2, RELATO:424, `CLAUDE.md:12-28`, `app/docs/LEIS.md:71`)

**Entrega esperada:** perguntas de lei de camada com juízes identificados, lacuna demonstrada, duas opções e seus custos. Preservar as ressalvas existentes sobre leitores exaustivos, despachos dinâmicos, cliente móvel e produção [nao verificado]. (x_2, leitura_c19, `CLAUDE.md:199-203,220-221`)

**Cuidado comum aos três despachos:** entregar recortes completos em lotes. O wrapper limita o conjunto dos anexos raspados a 300.000 bytes, com possibilidade de truncamento da evidência. (`bin/codex_pergunta.sh:948-952`)



## 19/12 19:25 · sessao 7db0c16f31d5 · O38 · leitura · origem=Code

RESUMO: achado | proximo: medir os desfechos e corrigir o retorno na origem | onde: app/chamados/services/validacao.py:912

## 1. JÁ FAZ?

**Parcialmente. O38 continua procedente.** A casca web já informa recusas, mas o serviço ainda termina com “Pergunta validada e ponto gravado no espelho” mesmo quando a resposta pertence ao ramo `escolha`, cuja resolução ocorre sem criar Batida. `app/chamados/services/acoes_disputa.py:42-74`, `app/chamados/services/validacao.py:912-913`, `app/chamados/services/materializacao.py:1865-1884`.

Os outros dois requisitos continuam pendentes. O fio informa quantas respostas aguardam validação, sem identificar explicitamente cada marco e PK, e cada toast cria uma nova caixa. `app/chamados/services/explicador.py:193-195`, `app/templates/chamados/partials/modal_fio.html:473-489`, `app/templates/core/_dialogo.html:35-43`.

## 2. QUANTO AFETA?

O registro histórico encontrou 105 perguntas validadas sem `materializada_em`, das quais 90 em disputas abertas. Eram 52 do universo-alvo do materializador e 53 fora dele. `app/docs/BACKLOG.md:1499`.

A incidência atual em produção está [nao verificado].

### Consulta somente leitura

Primeiro, reproduzir a contagem histórica e medir o universo vigente pela sequência de decisões. Campos confirmados em `app/chamados/models.py:3020-3052`, `:3170-3173`, `:4165-4227`, `:4295-4320` e `app/ponto/models.py:45-49`, `:72`.

```python
from django.db.models import Exists, OuterRef, Count
from chamados.models import PerguntaDisputa as P
from ponto.models import Batida

historico = P.objects.filter(
    validada_em__isnull=False,
    materializada_em__isnull=True,
)
print(historico.count())
print(historico.filter(disputa__fechada_em__isnull=True).count())

vigentes = P.objects.filter(P.q_validada_pelo_ato()).annotate(
    tem_batida=Exists(
        Batida.objects.filter(
            pergunta_origem_id=OuterRef('pk'),
            retratada_em__isnull=True,
        )
    )
)

print(list(vigentes.values(
    'tipo_resposta', 'motivo', 'via_resolucao',
    'tem_batida', 'recusa_motivo',
).annotate(
    perguntas=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
)))
```

A ausência de FK é um indicador de investigação. O vínculo poderá faltar em registros históricos, e a batida pode ter sido registrada anteriormente. `app/ponto/models.py:45-49`, `app/chamados/services/materializacao.py:1567-1581`.

Para medir o lastro efetivo, já existe um censo somente leitura que distingue ausência de plantio, plantio fora do slot e slot não derivável. `app/chamados/services/vigia_carimbo.py:52-79`, `:114-144`.

```python
from chamados.services.vigia_carimbo import censo

print(censo())
```

Para contar tentativas recusadas, cruzar a trilha existente com as perguntas. `app/core/models.py:295-307`, `app/chamados/services/validacao.py:872-889`, `app/chamados/services/acoes_disputa.py:29-32`.

```python
from core.models import LogAuditoria

print(list(LogAuditoria.objects.filter(
    modelo='PerguntaDisputa',
    acao__in=[
        'val_perg_disp',
        'val_perg_nao_gravou',
        'validacao_devolvida',
        'validar_pergunta_plantio_mudou',
        'veto_competencia_do_fato',
    ],
).values('acao').annotate(
    tentativas=Count('pk'),
    perguntas=Count('objeto_id', distinct=True),
)))
```

Para o caso nominal 25092, consultar também `FechamentoMensal` pelo mês e ano retornados por `janela_atual(data_evento, empresa)`, `PeriodoFechado` da mesma empresa e as Batidas do slot. A guarda de plantio consulta o status mensal, enquanto a tranca do dia consulta o período da empresa. `app/ponto/models.py:403-415`, `:956-985`, `app/ponto/janelas.py:72-75`, `:87-104`, `app/chamados/juizes.py:2337-2355`.

Quantidade de toasts efetivamente apresentados ao DP [nao verificado]. A trilha registra operações e recusas, e o toast é produzido no navegador. `app/core/model​s.py:295-307`, `app/templates/core/_dialogo.html:78-86`.

## 3. CABE NA ORIGEM?

**Sim, para o defeito de comunicação.** O materializador já conhece a Batida retornada, a criação naquele toque, o reuso e o motivo da recusa. A validação descarta parte dessas informações antes de compor sua mensagem. `app/ponto/registro_batida.py:171-230`, `app/chamados/services/materializacao.py:1576-1581`, `:1685-1708`, `app/chamados/services/validacao.py:835-865`.

A cura proposta é devolver o desfecho efetivo por pergunta e fazer todas as cascas consumirem esse resultado. Juízes novos previstos = 0. `app/docs/BACKLOG.md:1499`, `app/docs/LEIS.md:59-61`.

## 4. DEPENDE DE JUIZ EM OBRA?

**Consome autoridades envolvidas em obras vivas. A correção do aviso pode ser construída preservando essas autoridades.** `app/chamados/services/materializacao.py:509-565`, `:856-931`, `:1683-1689`.

| Obra viva | Interseção com O38 |
|---|---|
| ROTULO-APLICADA-SEM-BATIDA | Sobreposição direta. A testemunha ainda devolve `aplicada` pelo carimbo. A obra registrou 361 perguntas de 88 colaboradores. `app/chamados/services/materializacao.py:970-975`, `app/docs/BACKLOG.md:2520`. |
| COMPETENCIA-PAGA-UM-JUIZ | A validação consome K6 e F6. Preservar as guardas e seus retornos durante a correção textual. `app/chamados/services/validacao.py:214-240`, `app/docs/BACKLOG.md:2546`. |
| INTERVALO-PRE-ASSINALADO-CONTRATO / DIA-DA-BATIDA-JUIZ-UNICO | O plantio consome o juiz do par, os marcos da célula e o dia do turno. `app/chamados/services/validacao.py:657-688`, `app/chamados/services/materializacao.py:509-565`, `:1683-1689`, `app/docs/BACKLOG.md:1929`, `:2923`. |
| VINCULO-DE-HOJE-FORA-DO-CENSO / O50-CELULA-APOS-DESLIGAMENTO / BUG-ORFAO-COM-PAR | A declaração consome a grade e a identidade do fato. A validação verifica o encerramento por desligamento. `app/chamados/services/declaracao_texto.py:87-113`, `app/chamados/services/validacao.py:761-763`, `app/docs/BACKLOG.md:1513`, `:1953`, `:3448`. |
| ABONO-LE-O-CATALOGO / AVISO-ABONO-EM-DIA-TRABALHADO | Interseção pelos efeitos de ausência. A escolha pode declarar falta pela porta existente. `app/chamados/services/materializacao.py:1064-1087`, `:1873-1884`, `app/docs/BACKLOG.md:2326`, `:2920`. |
| FOLGA-TRABALHADA-RESOLVE | O aceite de folga já decide o dia por porta própria e tem mensagens próprias. `app/chamados/services/validacao.py:514-541`, `:577-587`, `app/docs/BACKLOG.md:1159`. |
| A4-PUSH-E-BOTAO-DA-ESPERA | Pertence à comunicação das esperas de ausência. Dependência direta da validação de resposta [nao verificado]. `app/docs/BACKLOG.md:3485`. |

**Classe parcialmente curada em outras obras.** O39 absorveu o item (a) de O38, mas O44 suspendeu O39 e alterou a regra da tranca. O199 curou o aceite de folga. O261 devolve a validação de horário recusada quando a pergunta continua pendente. `app/docs/BACKLOG.md:1500`, `:1505`, `:1654`, `app/chamados/services/validacao.py:243-265`.

---

## 5. As portas até o aviso

| Porta | Caminho e resultado visível |
|---|---|
| Web, detalhe do chamado | Exige pergunta pertencente ao cartão e disputa aberta. Chama `acao_validar_pergunta`, que traduz a recusa e devolve mensagem por HX-Trigger ou redirect. `app/chamados/views.py:407-452`, `:516-535`, `app/chamados/services/acoes_disputa.py:13-74`. |
| Modal e fio | Compartilham `processar_post_fio`. Aceitam inclusive pergunta viva em disputa fechada, com `sem_reabrir`. Usam o mesmo adaptador do serviço. `app/chamados/views.py:694-709`, `:904-989`, `app/chamados/services/fio.py:845-889`. |
| Lote classe A | Conta validações pelo ato persistido. Contudo, usa o tipo do aviso para determinar `nao_gravados`. Uma gravação bem-sucedida com aviso de irmã travada pode entrar nessa lista. `app/chamados/services/validacao.py:1208-1226`, `app/chamados/services/acoes_disputa.py:68-74`. |
| Tela do lote | Mostra motivos dos recusados, mas somente referências dos `nao_gravados`. O copiloto ignora esta última lista e pode anunciar “Todos entraram”. `app/templates/chamados/partials/_lote_preview.html:6-10`, `app/templates/core/_copiloto.html:248-258`. |
| Validação inline | Conta pelo tipo `sucesso`. Quando há sucesso parcial, o texto final omite avisos dos demais itens. `app/chamados/views_cobrar.py:204-232`, `app/templates/chamados/partials/_lista_chamados.html:150-172`. |
| Veredito da célula | `resolver_horario` consulta as guardas de competência, chama `validar_pergunta` com `somente_pergunta=True` e devolve `ok` mais os erros concatenados ou `msg`. `app/ponto/services/veredito_celula.py:259-315`, `app/ponto/views.py:3550-3553`. |
| Declaração por texto | O serviço chama `validar_pergunta`, mas descarta `erros`, `devolvida` e `irmas`. O detalhe mostra somente `msg`. Uma recusa cujo motivo esteja em `erros` perde a explicação. `app/chamados/services/declaracao_texto.py:745-749`, `app/chamados/views.py:510-514`. |
| Declaração pelo modal | **Botão sem ação correspondente.** O formulário posta `aplicar_declaracao_texto`, mas o roteador do fio não trata essa ação e cai em “Nada a fazer.” `app/templates/chamados/partials/modal_fio.html:138-145`, `app/chamados/views.py:986-989`, `app/chamados/services/fio.py:760-819`, `:981-1019`. |
| Correção de resposta | Também chama a validação central, mas substitui o sucesso pela frase fixa de horário corrigido e gravado, perdendo a informação de reuso. `app/chamados/services/acoes_disputa.py:439-455`. |

Há ainda dois consumidores sem toast do DP. A API de foto conta `r.ok`, e o comando `validar_classe_a` agrega resultados e exige autor existente. `app/api/foto_recebida.py:92-99`, `app/chamados/management/commands/validar_classe_a.py:105-138`.

## 6. Cada desfecho do serviço

| Desfecho | Serviço e aviso atual | Corresponde ao fato? |
|---|---|---|
| Batida nova | `ok=True`, `estado=validada`, “ponto gravado no espelho”. `app/chamados/services/validacao.py:912-913`. | Sim, quando a Batida foi efetivamente criada. `app/ponto/registro_batida.py:223-230`. |
| Batida reaproveitada | `ok=True`, `ja_no_espelho`, mensagem de que a batida já existia. `app/chamados/services/validacao.py:903-907`. | Geralmente sim. Há risco de atribuir à principal o primeiro reuso de uma irmã, pois a lista é agregada. `app/chamados/services/validacao.py:863-864`. |
| Escolha sem Batida | Materializador retorna `True` por resolução da escolha, podendo declarar ausência. A validação anuncia ponto gravado. `app/chamados/services/materializacao.py:1865-1884`, `app/chamados/services/validacao.py:912-913`. | **Não. Defeito confirmado por desenho.** |
| Pergunta previamente materializada | A unidade e o lote pulam o plantio. A validação pode chegar ao sucesso genérico. `app/chamados/services/validacao.py:829-835`, `app/chamados/services/materializacao.py:2479-2488`. | O carimbo sozinho é insuficiente para afirmar gravação. |
| Competência trancada, `PeriodoFechado` | O44 permite o toque humano na validação geral. O Resolver dia, por sua vez, retorna `False, 'Competência trancada.'` pela guarda própria. `app/chamados/services/materializacao.py:2178-2180`, `app/ponto/services/veredito_celula.py:262-267`. | A regra atual distingue os caminhos. Os testes expressamente exigem que a tranca isolada permita a validação geral. `app/chamados/tests/test_validacao_respeita_tranca.py:57-80`. |
| Competência aprovada/exportada, F6 | `registrar_batida` retorna `(None, motivo)` com “reabra antes de ajustar”. A validação devolve `nao_gravou`, podendo desfazer o carimbo. `app/ponto/janelas.py:100-104`, `app/ponto/registro_batida.py:205-210`, `app/chamados/services/validacao.py:881-896`. | A recusa aparece, mas o catálogo afirma “a validacao existe” inclusive quando o prefixo diz que a validação foi devolvida. `app/chamados/catalogo/recusa.py:54-59`, `app/chamados/services/acoes_disputa.py:45-51`. |
| Competência entregue, K6 | Retorno `ok=False`, `bloqueada_competencia_entregue`, motivo e indicação de Pauta DP. Guarda específica das metades de intervalo na validação geral. `app/chamados/services/validacao.py:214-240`, `app/chamados/services/materializacao.py:872-894`. | Sim, a guarda fala expressamente e precede o carimbo. |
| Colisão | O registro recusa com motivo. O materializador pode encerrar pela via `fato_ocupado` quando o carimbo é aceito, ou manter a pergunta pendente. `app/ponto/registro_batida.py:213-220`, `app/chamados/services/materializacao.py:1921-1933`, `app/chamados/models.py:3846-3852`. | A tela informa a colisão. A instrução “depois valide novamente” é inadequada quando a pergunta ficou terminal e já validada. `app/chamados/catalogo/recusa.py:85-89`, `app/chamados/services/validacao.py:781-783`. |
| Disputa fechada | Detalhe local recusa. Fio e Resolver podem validar uma pergunta ainda viva. O retorno do materializador contém `disputa_fechada`, que a validação central não propaga. `app/chamados/services/validacao.py:765-772`, `app/chamados/services/fio.py:845-889`, `app/ponto/services/veredito_celula.py:278-315`, `app/chamados/services/materializacao.py:2495-2501`. | A mensagem pode informar corretamente a validação, porém omite a situação final da disputa. |
| Sem autor | `validar_pergunta` admite `autor=None` no carimbo. Os dois campos de autoria são anuláveis. `Disputa.fechar()` exige autor e pode levantar `ValueError` depois da validação/materialização. `app/chamados/services/validacao.py:165-180`, `app/chamados/models.py:4295-4301`, `:4852-4857`, `:2240-2241`. | Falta retorno específico `sem_autor` na porta central. A execução sem autor pelas telas autenticadas está [nao verificado]. O comando já recusa autor inexistente. `app/chamados/management/commands/validar_classe_a.py:105-109`. |
| Recusa genérica do registro | Exceções e reprovações viram `erros`; `_carimbar_recusa` registra o motivo. A web traduz pelo catálogo, a célula mostra o erro cru e a declaração perde o detalhe. `app/chamados/services/materializacao.py:2249-2265`, `app/chamados/catalogo/recusa.py:96-107`, `app/ponto/services/veredito_celula.py:315`, `app/chamados/services/declaracao_texto.py:749`. | Parcial. A informação existe na origem e se perde em consumidores. |
| Projeção adiada | A validação grava ato e coluna juntos e emite `EventoCelula`. O consumidor roda pelo cron a cada minuto e pode deixar o evento pendente para nova passada. `app/chamados/models.py:5328-5355`, `:4043-4064`, `app/config/crons.py:429`, `app/chamados/reconciliador.py:1722-1732`. | A validação não informa o estado da projeção ao DP. Falhas do recálculo mensal também ficam em log. `app/ponto/services/fechamento.py:2285-2299`, `app/chamados/services/validacao.py:912-913`. |

O RED original precisa distinguir **tranca da empresa, aprovação mensal e competência entregue**, conforme as guardas vigentes. `app/docs/BACKLOG.md:1499`, `app/ponto/janelas.py:87-104`, `app/chamados/services/materializacao.py:872-894`.

## 7. Fio e toasts

- **Marco faltante:** o item já possui `pergunta_id`, texto, dia e estado `aguarda_validacao`. A gaveta mostra “Resposta aguardando decisão”, mas deixa o PK fora do texto visível. `app/chamados/services/explicador.py:96-109`, `app/templates/chamados/partials/modal_fio.html:473-489`.
- **Quem impede o fechamento:** já existe `DisputaSupervisao.respostas_sem_veredito`, consumida por `pode_fechar`. O marco tem identidade persistida em `instancia_marco`. `app/chamados/models.py:2082-2146`, `:3030-3037`.
- **Empilhamento:** sim. Cada chamada cria um `div`, acrescenta ao contêiner e espera dez segundos para removê-lo. Nove avisos rápidos podem ocupar nove caixas. Ambas as cascas usam o componente. `app/templates/core/_dialogo.html:26-43`, `app/templates/base.html:405`, `app/templates/base_app.html:145`.

## 8. Desenho mínimo para construção

Proposta de alterações, derivada dos pontos acima.

| Trecho | Mudança |
|---|---|
| `app/chamados/services/materializacao.py:1576-1581`, `:1685-1698`, `:2098-2113` | Transportar o desfecho por PK, identificando Batida criada ou reaproveitada, decisão sem batida, recusa e eventual efeito pendente. |
| `app/chamados/services/validacao.py:705`, `:835-913` | Fazer o resultado final consumir o desfecho da própria pergunta. Preservar erros e reusos por dono. Verificar autor antes do carimbo. |
| `app/chamados/catalogo/recusa.py:54-59`, `:85-89` | Ajustar a mensagem para respeitar se a validação ficou, se a pergunta encerrou e qual recusa ocorreu. |
| `app/chamados/services/acoes_disputa.py:33-74`, `:439-455` | Compartilhar a apresentação do resultado com as demais portas. |
| `app/chamados/services/validacao.py:1208-1226`, `app/chamados/views_cobrar.py:204-232` | Contabilizar o resultado de negócio por pergunta, exibindo os motivos de todas as recusas. |
| `app/chamados/services/declaracao_texto.py:747-749`, `app/chamados/services/fio.py:818-827` | Preservar o retorno integral e religar a ação do formulário do modal pela guarda existente. |
| `app/ponto/services/veredito_celula.py:310-315` | Usar a mesma apresentação do resultado. |
| `app/chamados/services/explicador.py:96-109`, `app/templates/chamados/partials/modal_fio.html:473-489` | Exibir `falta validar: <marco> (<pk>)`, consumindo a lista existente que o C7 consulta. |
| `app/templates/core/_dialogo.html:26-43` | Uma caixa por conjunto de avisos consecutivos, total acumulado e motivos distintos preservados. |

### Campos envolvidos

| Campo | Escritor e leitor existentes |
|---|---|
| `validada_em`, `validada_por` | `_carimbar_validacao` e `devolver_validacao_recusada` pela sequência. Leitores `DecisaoPergunta.composta`, validação e lote. `app/chamados/services/validacao.py:165-180`, `:301-313`, `:773-783`, `:1216-1226`. |
| `materializada_em`, `materializada_por`, `via_resolucao` | `_escrever_carimbo` e `carimbar`. Leitores materializador, testemunha e juiz do lastro. `app/chamados/models.py:3796-3816`, `app/chamados/services/materializacao.py:958-975`, `:2484-2488`. |
| `recusa_motivo` | `_carimbar_recusa` e a pendência de tipo. Leitores devolução e apresentação da recusa. `app/chamados/services/materializacao.py:1555-1559`, `:1925-1933`, `app/chamados/services/validacao.py:286-291`. |
| `Batida.pergunta_origem`, `retratada_em` | Porta de registro/anotação. Leitores vigia e juiz do slot. `app/chamados/services/materializacao.py:1745-1749`, `app/ponto/registro_batida.py:392-398`, `app/chamados/juizes.py:809-817`. |
| `EventoCelula.processado_em`, `tentativas`, `erro` | Consumidor do outbox. A emissão nasce na porta de célula. `app/ponto/portas/celula.py:1503-1514`, `app/chamados/reconciliador.py:1723-1732`. |

O desenho pode usar somente o envelope de retorno em memória. Migração de model [nao verificado como necessária].

## 9. Casos de teste e mutantes [nao verificado]

Casos propostos, execução [nao verificado].

| Caso e resposta da regra | Mutante que deve morrer | Arquivo de teste | [nao verificado]
|---|---|---|
| Competência aberta, horário válido. Batida correta presente e aviso de gravação. | Sucesso pelo carimbo sozinho. | `app/chamados/tests/test_service_validar_puro.py:56-74` |
| Tranca isolada versus FM aprovado e K6 entregue. Cada guarda produz seu efeito e motivo vigente. | Confundir tranca da empresa com aprovação da linha. | `app/chamados/tests/test_validacao_respeita_tranca.py:57-80` |
| Colisão terminal e colisão que devolve a pergunta. Avisos distintos, zero Batida nova. | Afirmar nova gravação ou mandar validar de novo uma terminal. | `app/chamados/tests/test_o261_recusa_fala.py:87-110` |
| Escolha resolvida, zero Batida criada. Aviso de decisão realizada. | Retorno fixo “ponto gravado”. | `app/chamados/tests/test_service_validar_puro.py:56` |
| Principal gravada, irmã recusada ou reaproveitada. A principal mantém sua verdade. | Primeiro erro/reuso de outra pergunta vence o desfecho próprio. | `app/chamados/tests/test_validar_diz_o_seu.py:51-105` |
| Autor ausente, tentativa por serviço. Recusa antes de qualquer carimbo. | Gravar primeiro e falhar no fecho. | `app/chamados/tests/test_service_validar_puro.py:67` |
| Lote misto, preservar contagens e causas em HTML e JSON. | Inferir Batida pelo tipo `sucesso`. | `app/chamados/tests/test_e4c_f5_voltaD_portas

[truncado em 20000 de 25225 caracteres]

## 19/12 19:24 · sessao ed61e54cd3ea · A4-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | proximo: fechar tripwire, corrigir comentario e unificar oferta de anexo | onde: app/ponto/services/dia_decidido.py:144,479; app/api/views.py:1033

## 1. JA FAZ? QUANTO AFETA? CABE NA ORIGEM? DEPENDE DE JUIZ?

| Ponto do BACKLOG:2158 | Situação no hash | Quanto afeta | Cabe na origem? | Dependência |
|---|---|---|---|---|
| 1. Estado aberto novo derruba leitores | **Defeito latente.** As duas chaves atuais coincidem, mas o acesso direto continua vulnerável. | Zero estados abertos atuais sem palavra. | Sim, tripwire de igualdade dos conjuntos. | Nenhuma para essa correção. `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146-149,479` |
| 2. Comentário desatualizado | **Sim.** A descrição diverge da implementação. | Zero efeito funcional direto. | Sim, corrigir duas linhas de comentário. | Nenhuma. `app/ponto/services/dia_decidido.py:144-145,479,674` |
| 3. Histórico com prefixo contraditório | **Curado.** O Histórico já usa o compositor da palavra. | Registro anterior de 21 lançamentos, 12 pessoas. Volume atual [nao verificado]. | Já resolvido pela A4-HISTORICO-UMA-ESPERA. | Nenhuma nova intervenção. `app/docs/BACKLOG.md:2159`, `app/ponto/services/dia_decidido.py:668-674` |
| 4. API oferece anexo para férias abertas | **Sim.** A oferta existe e a porta recusa a ação. | Estoque em produção [nao verificado]. | Sim, compartilhar a guarda de férias entre oferta e execução. | HJ-091 já protege a escrita. Falta o leitor. `app/api/views.py:1033-1039,3073-3081`, `app/ponto/services/ausencia.py:139-145` |

A obra pode ser reduzida aos pontos 1, 2 e 4. O ponto 3 tem código e teste específicos da cura já presentes. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110-166`

## 2. Caminho concreto dos quatro pontos

### 2.1 Estado aberto novo sem palavra

A autoridade dos estados abertos é `ABERTAS`, registrada como juiz em `app/core/juizes.py:267`. Atualmente contém `aguardando_documento` e `aguardando_decisao`, ambos presentes em `ESPERA`. `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146-149`

**Entrada que demonstra o defeito latente:** uma declaração em dia passado da janela, sem ausência aprovada concorrente, com um hipotético estado `aguardando_revisao` acrescentado a `ABERTAS` e `STATUS_CHOICES`, sem acrescentar sua palavra a `ESPERA`. O estado é hipotético, mas o caminho da exceção está demonstrado. `app/ponto/models.py:706-710`, `app/ponto/services/dia_decidido.py:475-480`

1. `cobertura_ausencia_periodo` para cobrança admite a ausência não rejeitada. A cobertura de folha admite somente aprovadas. `app/ponto/turnos.py:2604-2608,2867-2918`
2. O espelho transporta o lançamento em `_pendente_do_dia` porque seu estado pertence a `ABERTAS`. `app/ponto/services/espelho.py:601-611,915-917`
3. `aplicar_palavra_do_dia` entrega a ausência pendente a `do_dia`. `app/ponto/services/espelho.py:314-334`
4. `ESPERA[status]` levanta `KeyError` antes de montar a palavra. `app/ponto/services/dia_decidido.py:475-480`

Os três caminhos atingidos são:

| Leitor | Caminho |
|---|---|
| Espelho web | Chama o serviço e posteriormente renderiza o crachá de ausência. `app/ponto/views.py:161-163,211-218`, `app/templates/ponto/espelho.html:206-208` |
| PDF | Consome o mesmo espelho e imprime `palavra_dia` na observação. `app/relatorios/pdf_espelho.py:239-243,641-643,681-692` |
| API v2 | Consome o mesmo espelho e publica `palavra_dia` no JSON. `app/api/views.py:1335-1340,1373,1499,1567` |

A exceção antecede a apresentação nos três leitores. A reprodução HTTP efetiva e a renderização no aplicativo nativo estão [nao verificado].

Não localizei o tripwire de igualdade pedido pelo BACKLOG [nao verificado]. O selo existente verifica o acesso ao mapa e a recusa de estados inválidos, usando exemplos fixos. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:35-65`

### 2.2 Comentário de `dia_decidido.py`

O comentário afirma que a palavra sai de `get_status_display` quando existe. O caminho do dia consulta diretamente `ESPERA`. O Histórico prefere o mapa e usa o texto do cadastro quando falta uma chave. `app/ponto/services/dia_decidido.py:144-149,479,674`

**Entrada concreta:** `status='aguardando_documento'`. O modelo oferece `Aguardando documento do colaborador`, enquanto o mapa oferece `aguardando documento`. `do_dia` usa a segunda expressão. `app/ponto/models.py:706`, `app/ponto/services/dia_decidido.py:147,479`

A correção é documental e pode declarar o contrato entre `ESPERA` e `ABERTAS`. `app/docs/BACKLOG.md:2158`

### 2.3 Histórico

**Curado no hash.** A obra A4-HISTORICO-UMA-ESPERA consta como fechada em 17/12, commit `763d2aefc`. `app/docs/BACKLOG.md:2159`

Entrada concreta:

| Lançamento | Texto produzido atualmente |
|---|---|
| Atestado sem anexo, `aguardando_documento` | `Atestado aguardando documento` |
| Atestado com anexo, `aguardando_decisao` | `Atestado aguardando decisao do DP` |

Os dois resultados estão explicitamente cobertos pelo teste. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:151-166`

A sequência é `Ausencia.status` → `veredito_do_lancamento` → `linha_do_tempo` → `palavra_do_dia` → `h.rotulo` no template. `app/ponto/services/dia_decidido.py:498-509,646-674,259-267`, `app/templates/ponto/partials/painel_ausencia.html:198`

O lote também consome essas linhas, inclusive para o CSV. `app/ponto/services/atestados_lote.py:46-65,128`

### 2.4 Oferta de anexo para férias

**Entrada concreta reproduzível em fixture:**

- Colaborador C.
- Ausência `pk=7`, `tipo='ferias'`, `status='aguardando_decisao'`, documento vazio.
- Chamado visível de C com `modulo_origem='ausencia_colab'` e `contexto_json={'ausencia_id': 7}`.

Os campos existem em `app/ponto/models.py:748-755,782-785,814-815` e `app/chamados/models.py:52,60-61`.

O GET `/api/chamados/v2/` encontra a ausência e oferece o bloco:

```json
{
  "ausencia_id": 7,
  "url": "/api/ausencias/7/documento/",
  "rotulo": "Anexar comprovante",
  "ajuda": "Anexe a foto do atestado ou declaracao."
}
```

`app/api/urls.py:73,83`, `app/api/views.py:1023-1039,1123`

O POST do mesmo colaborador com arquivo válido passa pela condição de estado aberto, chega a `anexar_documento` e recebe **409, `ferias_derivada`**, com orientação para corrigir férias na Gestão de Férias. `app/api/views.py:3042-3047,3073-3081`, `app/ponto/services/ausencia.py:117,126-145,1200-1207`

O defeito está provado no contrato HTTP. O botão no cliente nativo está [nao verificado].

O caso é de passivo potencial. A criação avulsa de férias é vetada e o espelho regular do agendamento nasce aprovado. A guarda protege férias com ou sem FK de origem. `app/ponto/services/ausencia.py:139-145,421-426,1615-1620`

Existe ainda um leitor irmão da mesma ação no card web, que oferece anexo pelo valor histórico `contexto_json.tem_documento`. Ele também precisa consumir a ausência atual para garantir a classe inteira. `app/templates/chamados/partials/_card_atendimento.html:67-73`

## 3. Consultas somente leitura em produção

Resultados atuais de produção [nao verificado]. As seguintes consultas usam campos confirmados nos models.

### Pontos 1 e 2

```python
from django.db.models import Count
from ponto.models import Ausencia
from ponto.services.ausencia import ABERTAS
from ponto.services.dia_decidido import ESPERA

abertas = Ausencia.objects.filter(status__in=ABERTAS)

sem_palavra = abertas.exclude(status__in=tuple(ESPERA))

list(sem_palavra.values('status', 'tipo').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
))

list(abertas.values('status', 'tipo').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
))
```

Campos em `app/ponto/models.py:748-755,814-815`. A primeira consulta é necessariamente vazia pelos conjuntos atuais. A segunda mede a população que depende da existência da palavra. `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146-149`

Para medir dias efetivamente expostos numa janela, ler `cobertura_ausencia_periodo` nos dois efeitos, contar as chaves `(colaborador, dia)` cuja cobertura de cobrança tem estado aberto sem palavra e cuja cobertura de folha está ausente. Isso respeita o desempate e o alcance dos intervalos originais. `app/ponto/turnos.py:2867-2918`, `app/ponto/services/espelho.py:601-611`

O comentário do ponto 2 não possui população própria de registros afetados. `app/ponto/services/dia_decidido.py:144-149`

### Ponto 3

```python
list(Ausencia.objects.filter(
    documento_referencia__isnull=True,
    status__in=ABERTAS,
).values('status').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
))
```

Mede as linhas pertencentes à classe anteriormente afetada, respeitando o filtro de raízes do Histórico. `app/ponto/models.py:806-815`, `app/ponto/services/dia_decidido.py:646-654`

### Ponto 4

```python
from django.db.models import Q
from chamados.services.janela_colab import chamados_visiveis_colab

candidatas = Ausencia.objects.filter(
    tipo='ferias',
    status__in=ABERTAS,
).filter(
    Q(documento__isnull=True) | Q(documento='')
).select_related('colaborador')

ofertas = set()

for a in candidatas:
    chamados = chamados_visiveis_colab(a.colaborador).filter(
        modulo_origem='ausencia_colab',
        contexto_json__ausencia_id=a.pk,
    )
    for chamado_id in chamados.values_list('pk', flat=True):
        ofertas.add((chamado_id, a.pk, a.colaborador_id, a.data))

len(ofertas)
len({x[1] for x in ofertas})       # ausências
len({x[2] for x in ofertas})       # pessoas
len({(x[2], x[3]) for x in ofertas})  # pessoas-data de início
```

A consulta reproduz o cruzamento da oferta da API e usa a autoridade da janela visível. Campos em `app/ponto/models.py:748-755,782-785,814-815`, `app/chamados/models.py:52,60-61`, `app/chamados/services/janela_colab.py:49-74`.

Para dias cobertos dentro de uma janela explícita, expandir cada ausência com `dias_da_ausencia`. `app/ponto/turnos.py:2922-2938`

A medição deve consultar o banco diretamente, pois o GET da API também marca mensagens como lidas. `app/api/views.py:1015`

## 4. Cruzamento com obras vivas

A intervenção mínima proposta preserva o julgamento do dia, da cobertura, do pareamento e do pagamento. O corte da A4 autoriza expressamente a distinção textual das esperas. `app/docs/PROMPTS.md:2954`

| Obra viva | Relação com esta fatia |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO e DIA-DA-BATIDA-JUIZ-UNICO | Tratam de períodos e geometria. O tripwire é independente desses cálculos. `app/docs/BACKLOG.md:2923,1929` |
| ABONO-LE-O-CATALOGO | Trata do efeito financeiro do tipo. A oferta de documento consulta tipo e estado. `app/docs/BACKLOG.md:2326`, `app/api/views.py:1033` |
| COMPETENCIA-PAGA-UM-JUIZ | Trata da autoridade de competência paga. `app/docs/BACKLOG.md:2546` |
| AVISO-ABONO-EM-DIA-TRABALHADO | Possível concorrência de edição nas portas de ausência e API. O aviso depende de trabalho apurável, pergunta distinta da oferta de anexo. `app/docs/BACKLOG.md:2920` |
| VINCULO-DE-HOJE-FORA-DO-CENSO | Possível cruzamento no espelho, cuja seleção de vínculo é objeto dessa obra. `app/docs/BACKLOG.md:1953` |
| ROTULO-APLICADA-SEM-BATIDA e BUG-ORFAO-COM-PAR | Tratam da materialização de perguntas e da existência de par. `app/docs/BACKLOG.md:2520,3448` |
| O50-CELULA-APOS-DESLIGAMENTO e FOLGA-TRABALHADA-RESOLVE | Tratam da geração da célula e do Resolver dia. `app/docs/BACKLOG.md:1513,1159` |

**Conclusão sobre dependência:** nenhuma alteração proposta exige aguardar a unificação desses juízes. A interseção efetiva com os diffs em construção está [nao verificado].

### A4-PUSH-E-BOTAO-DA-ESPERA [nao verificado]

Existe coincidência direta na **palavra da espera**, sobretudo com os pontos 2 e 3.

- O push ao DP ainda diz `Aguarda validacao do DP.` quando a ausência recém-lançada tem `aguardando_documento`. O título inclusive contém `SEM DOCUMENTO`. O registro da obra informa 25 chamados em 90 dias, 12 pessoas, medidos na sombra. `app/ponto/services/ausencia.py:954-987`, `app/docs/BACKLOG.md:3485`
- O lote de atestados já oferece somente CSV e ZIP no template do hash. Sua view exporta esses dois formatos. `app/templates/relatorios/atestados_lote.html:43-48`, `app/relatorios/views.py:385-398`
- O botão PDF do drawer Histórico continua apontando para uma view que renderiza HTML. `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:2035,3055`
- A reversão de rejeição ainda afirma `o DP (o anexo ja esta la)` até para tipos que podem aguardar decisão sem documento. O painel ainda contém texto de espera escrito diretamente no template. Ambos constam na fila associada à obra viva. `app/ponto/views.py:2739-2742`, `app/ponto/services/ausencia.py:1097-1103`, `app/templates/ponto/partials/painel_ausencia.html:341`, `app/docs/BACKLOG.md:3486`
- A A4-FILA-TEXTO também pede a apresentação da fonte `ESPERA` e a acentuação de `decisão` na origem. `app/docs/BACKLOG.md:2160`

O cruzamento com o ponto 4 é de coerência do botão com a porta. O BACKLOG da obra viva descreve outro botão, o de PDF. Alteração do bloco `anexo_pendente` na obra em prova [nao verificado]. `app/docs/BACKLOG.md:3485`

## 5. Desenho mais curto

Padrão **Single Source of Truth**, conforme o vocabulário da obra. `app/docs/GLOSSARIO.md:11`

1. Em `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:28`, acrescentar selo que compare `set(ESPERA)` com `set(ABERTAS)` e exija todas as palavras preenchidas.
2. Em `app/ponto/services/dia_decidido.py:144-145`, documentar a autoridade da espera curta e o contrato de cobertura de estados abertos.
3. Em `app/ponto/services/ausencia.py:139-145`, permitir que o leitor consulte a mesma condição de veto que a porta de férias já usa.
4. Em `app/api/views.py:1033`, incluir essa guarda compartilhada na oferta de anexo. Preservar a revalidação sob trava na escrita. `app/ponto/services/ausencia.py:1200-1213`
5. Preservar a cura do Histórico e seus selos. `app/ponto/services/dia_decidido.py:668-674`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110-166`

O card web pode consumir a mesma projeção de oferta para encerrar a classe dos leitores dessa porta. `app/templates/chamados/partials/_card_atendimento.html:67-73`

### Escritores e leitores dos campos envolvidos

| Campo | Escritores canônicos no caminho | Leitores envolvidos |
|---|---|---|
| `Ausencia.status` | Criação por `estado_inicial`, transição por `mudar_estado`, materialização e rejeição específicas de férias. `app/ponto/services/ausencia.py:618-637,1085-1103,1132-1174,1615-1620,1715-1722` | `esta_aberta`, espelho, Histórico, API. `app/ponto/models.py:716-725`, `app/ponto/services/espelho.py:915-917`, `app/ponto/services/dia_decidido.py:506-508,674`, `app/api/views.py:1033` |
| `Ausencia.tipo` | Criação e edição, com veto de/para férias. `app/ponto/services/ausencia.py:616-640,776-778,801-813` | Catálogo, guarda de férias, palavra do dia. `app/ponto/services/ausencia.py:139-145,1099-1103`, `app/ponto/services/dia_decidido.py:247-267` |
| `Ausencia.documento` | Criação e `anexar_documento`. `app/ponto/services/ausencia.py:616-640,1200-1213` | Histórico e oferta da API. `app/ponto/services/dia_decidido.py:682`, `app/api/views.py:1033` |
| `ChamadoColaborador.contexto_json` e `modulo_origem` | `abrir_chamado_ausencia_colab`, atualização do contexto após entrega. `app/ponto/services/ausencia.py:964-983`, `app/api/views.py:3084-3097` | Oferta da API e card web. `app/api/views.py:1023-1039`, `app/templates/chamados/partials/_card_atendimento.html:67-73` |

## 6. Casos de teste e mutantes [nao verificado]

Casos propostos, execução [nao verificado].

| Caso | Resposta exigida | Mutante que mata |
|---|---|---|
| Estado aberto novo sem entrada em `ESPERA` | Selo vermelho | Acrescentar estado e esquecer palavra |
| Chave em `ESPERA` fora de `ABERTAS` ou palavra vazia | Selo vermelho | Chave órfã ou esvaziamento de palavra |
| Atestado aguardando documento e esperando DP | Cada um produz sua própria espera | Fusão das duas frases, inversão dos donos |
| Férias sem documento nos dois estados abertos, com e sem origem vinculada | GET sem oferta, POST 409 `ferias_derivada` | Retirar veto ou baseá-lo somente na FK |
| Atestado aberto sem documento | GET com oferta, POST aceita documento, estado passa a decisão quando necessário | Suprimir toda oferta ou excluir `aguardando_decisao` |
| Falta aguardando decisão sem documento | Oferta disponível pela regra existente | Substituir a condição por `exige_documento` |
| Ausência com documento ou decidida | Oferta ausente | Retirar as guardas de documento e estado |
| Chamado aponta ausência de outro colaborador | Oferta ausente | Retirar o filtro de propriedade |

Arquivos de teste para aproveitar: [nao verificado]

- `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:28-65,110-166`
- `app/api/tests/test_a4_ausencia_aberta_api.py:42-91`
- `app/ponto/tests/test_hj091_ferias_derivadas.py:506-523`
- `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:36-47`
- `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:97-119`

Os selos de espera já existentes também verificam os estados finais e a composição pelo mapa compartilhado. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:125-166`

## 7. Leis que respondem

- **L-001** — cura na origem. `app/docs/LEIS.md:59`
- **L-002** — todos os leitores consultam a mesma autoridade. `app/docs/LEIS.md:60`
- **L-003** — medida pela função real. `app/docs/LEIS.md:61`
- **L-007** — estado com escritor canônico e tripwire. `app/docs/LEIS.md:65`
- **L-037 e L-038** — espelho e cartão compartilham a regra do dia. `app/docs/LEIS.md:87-88`
- **L-070** — selo com caso que morde. `app/docs/LEIS.md:99`
- **L-110 e L-123** — prova pela regra e cura da classe. `app/docs/LEIS.md:138,146`
- **UI L2 e L4** — tela e ação consultam a mesma função, botão só existe se age. `app/docs/LEIS-UI.md:23-55`
- **Corte A4-ESPELHO-ESCOPO-2511** — distinguir as esperas pela autoridade. `app/docs/PROMPTS.md:2954`
- **HJ-091** — férias são derivadas do agendamento e as portas genéricas recusam sua alteração. `app/ponto/services/ausencia.py:114-145`, `app/docs/PROMPTS.md:2231`

**Perguntas de lei sem resposta escrita: 0**, para os quatro pontos registrados, conforme os cortes e guardas acima.

Leitura efetuada na árvore fornecida, sem criação ou alteração de arquivos. A confirmação independente do SHA por Git e a execução dos testes estão [nao verificado]. Uma janela de leitura do teste excedeu as 120 linhas prescritas (`app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:1-166`).

## 8. Trechos existentes para o construtor

**`app/ponto/services/ausencia.py:1071`**

```python
ABERTAS = ('aguardando_documento', 'aguardando_decisao')
```

**`app/ponto/services/dia_decidido.py:144-149`**

```python
# O que o STATUS do lancamento diz, em lingua de admin. Sai do `get_status_display` quando existe;
# este mapa e so o encurtamento para caber na linha do tempo.
ESPERA = {
    'aguardando_documento': 'aguardando documento',
    'aguardando_decisao': 'aguardando decisao do DP',
}
```

**`app/ponto/services/espelho.py:915-917`**

```python
'_pendente_do_dia': (
    _aus_por_data.get(data)
    if getattr(_aus_por_data.get(data), 'status', None) in _ABERTAS_AUS else None),
```

**`app/ponto/services/dia_decidido.py:474-480`**

```python
if cobertura is None and pendente is not None:
    return {'veredito': v,
            'palavra': palavra_do_dia(PENDENTE, tipo=getattr(pendente, 'tipo', None),
                                      minutos=getattr(pendente, 'minutos', 0) or 0,
                                      sem_anexo=not getattr(pendente, 'documento', None),
                                      espera=ESPERA[getattr(pendente, 'status', None)]),
            'cor': CORES[PENDENTE], **_ninguem}
```

**`app/ponto/services/dia_decidido.py:669-674` — Histórico já curado**

```python
v = veredito_do_lancamento(a)
if v != c

[truncado em 20000 de 22129 caracteres]

## 19/12 19:22 · sessao 0ff95fca3227 · - · - · origem=Ronald (tmux)

**Achado O38** — o erro de sucesso falso permanece no retorno `validada` para resposta `escolha`, que materializa sem criar Batida por lei. A correção da competência trancada já existe parcialmente. [app/chamados/services/validacao.py:912-913; app/chamados/services/materializacao.py:1865-1885; app/chamados/services/acoes_disputa.py:53-64]

- **Web** — detalhe local exige disputa aberta e pergunta listada pelo chamado. A casca HTMX re-renderiza o cartão e envia `HX-Trigger`. Formulário comum usa `resposta_acao`. [app/chamados/views.py:407-452,516-535]
- **Modal e fio** — compartilham `processar_post_fio`, cuja validação usa `_resp_parcial`, re-renderizando o modal. Uma pergunta viva em disputa fechada é admitida com `sem_reabrir`; pergunta fechada sem vida ou alteração concorrente recebe “Pergunta invalida.” [app/chamados/views.py:694-709,904-989; app/chamados/services/fio.py:754-759,845-889]
- **Aviso** — `acao_validar_pergunta` lê `ok/msg`, traduz a recusa, informa se a validação foi devolvida e acrescenta aviso de irmãs. Porém o catálogo de competência aprovada ainda diz “a validacao existe” mesmo quando o prefixo informa que ela foi desfeita. [app/chamados/services/acoes_disputa.py:13-75; app/chamados/catalogo/recusa.py:50-58]
- **Correção da resposta** — também chama `validar_pergunta`, porém substitui a mensagem de sucesso por “Horario corrigido para ... e gravado no espelho”, perdendo reuso e mensagem de par. [app/chamados/services/acoes_disputa.py:439-455]
- **Marco faltante** — o fio mostra pergunta e data, e a gaveta explica “Resposta aguardando decisão”, sem exibir o PK ao leitor. A identidade `instancia_marco` já existe, e o C7 possui `respostas_sem_veredito`, fonte apta a identificar os marcos que impedem fechar. [app/templates/chamados/partials/modal_fio.html:159-187,473-489; app/chamados/services/explicador.py:96-109,177-212; app/chamados/models.py:3029-3037,2082-2146]
- **Empilhamento** — cada toast cria e acrescenta um elemento ao contêiner em coluna, removido após dez segundos mais 300 ms. Não há agrupamento ou contagem. Ambas as cascas incluem o componente. [app/templates/core/_dialogo.html:24-53,78-86; app/templates/base.html:405; app/templates/base_app.html:145]

**Desenho proposto** — adequar resultado do serviço ao desfecho efetivo, deixar tradutor de recusa independente do estado da validação, consumir o resultado pelas cascas e exibir os marcos pendentes com PK usando o C7. Agrupar notificações no componente único preservando motivos distintos e total. [app/docs/BACKLOG.md:1499; app/docs/LEIS.md:59-65; app/templates/core/_dialogo.html:24-53]

**Medida somente leitura** — utilizar `vigia_carimbo.classificar` para contar perguntas de hora sem registro pelo juiz canônico, agregando por colaborador/dia e classe. Para respostas não-hora, cruzar `tipo_resposta`, `motivo`, `materializada_em`, `via_resolucao` e logs `val_perg_disp`/`val_perg_nao_gravou`. A reprodução de toasts efetivamente vistos em produção fica [nao verificado]. [app/chamados/services/vigia_carimbo.py:62-146; app/chamados/models.py:3012-3051,3170-3174; app/core/models.py:285-307]

**Casos RED propostos** — resposta escolha sem Batida não anuncia gravação; competência aprovada recusada com devolução não diz validação existente; reuso mantém mensagem específica; pergunta viva em disputa fechada não reabre em lote; duas perguntas, uma sem resposta e outra aguardando validação, exibem apenas a segunda como falta validar com seu PK; nove avisos preservam motivos em uma apresentação com contagem. [app/docs/BACKLOG.md:1499; app/chamados/services/materializacao.py:1865-1885; app/chamados/services/validacao.py:243-329,904-932; app/chamados/services/fio.py:845-889; app/chamados/models.py:2082-2146; app/templates/core/_dialogo.html:24-53]

Nenhuma alteração de arquivo executada.

## 19/12 19:21 · sessao 8beb1c149f0b · - · - · origem=Ronald (tmux)

**Lote e célula — achado.** O serviço central ainda pode anunciar ponto gravado para uma resposta de escolha, cuja materialização é explicitamente sem batida. `app/chamados/services/materializacao.py:1865-1884`, `app/chamados/services/validacao.py:912-913`.

- **Lote da Central:** `validar_lote_classe_a` conta a validação pela decisão persistida, mas infere a ausência de gravação pelo tipo do aviso. Uma gravação acompanhada de aviso sobre irmãs pode ser classificada como não gravada. A tela mostra os IDs sem o motivo de `nao_gravados`. `app/chamados/services/validacao.py:1208-1226`, `app/chamados/services/acoes_disputa.py:66-72`, `app/templates/chamados/partials/_lote_preview.html:6-10`.
- **Copiloto:** o JSON entrega `nao_gravados`, mas o JS ignora o campo e pode dizer “Todos entraram”. O chat IA mostra contagens, omitindo os motivos individuais. `app/chamados/views_cobrar.py:279-285`, `app/templates/core/_copiloto.html:248-258`, `app/core/views_ia.py:191-207`.
- **Validação inline:** conta sucessos pelo tipo, ignora erro/info e recolhe avisos. Num resultado misto, a tela omite todos os avisos quando houve algum sucesso. Se nenhum sucesso, mostra apenas o primeiro. `app/chamados/views_cobrar.py:204-232`, `app/templates/chamados/partials/_lista_chamados.html:150-172`.
- **Resolver dia:** barra competência trancada previamente e competência entregue. Chama o serviço com `somente_pergunta=True`, devolvendo `ok` e erros concatenados ou `msg`. A view conserva esse texto; não traduz a recusa como o fio, não inclui avisos das irmãs e herda o sucesso falso da origem. `app/ponto/services/veredito_celula.py:249-315`, `app/ponto/views.py:3550-3553`, `app/core/respostas.py:151-170`.

**Desenho:** produzir o recibo de gravação na unidade materializadora, preservá-lo até `validar_pergunta` e consumir o resultado por pergunta nas agregações. Separar erro da pergunta e das irmãs, mantendo o motivo retornado. Adaptar os templates citados. Não inferir pela coluna `materializada_em`, pois já existe abertura explícita para escolha sem batida e colisão terminal. `app/chamados/services/materializacao.py:1865-1884,1890-1933`, `app/chamados/services/validacao.py:865-913`.

**Testes/mutantes propostos:** misto sucesso/recusa por competência/irmã travada, assertindo a Batida por pergunta e aviso apresentado. Mata o mutante `tipo == sucesso` como prova de batida, descarte de motivos, erro da irmã atribuído à principal e fallback “gravou”. Ampliar os testes existentes `app/chamados/tests/test_e4c_f5_voltaD_portas.py:351-375`, `app/chamados/tests/test_fila_validar_lote.py:155-163`, `app/ponto/tests/test_resolver_f1a.py:464-489`. Execução [nao verificado].

**Dependência:** não usar a testemunha `estado_aplicacao_pergunta` para provar a gravação, pois ela ainda declara aplicada pelo carimbo, classe da obra ROTULO-APLICADA-SEM-BATIDA. A mudança de critério de competência pertence à COMPETENCIA-PAGA-UM-JUIZ. O recibo da operação pode conservar as autoridades existentes. `app/chamados/services/materializacao.py:948-972`, `app/docs/BACKLOG.md:2520,2546`, `app/chamados/services/validacao.py:214-240`.

**Medição:** vigia existente `vigiar_carimbo_sem_registro`, que conta pelo juiz do lastro as perguntas validadas de hora/data_hora sem registro correto. `app/chamados/services/vigia_carimbo.py:68-84,113-145`, `app/chamados/management/commands/vigiar_carimbo_sem_registro.py:10-15,59-71`. Número atual [nao verificado].

**Leis:** L-002, L-007, L-011, L-060, L-061, L-092, L-130. `app/docs/LEIS.md:60,65,69,96,97,127,153`. Pergunta de lei nova identificada nesta fatia: 0 [nao verificado quanto às demais portas].

**Trechos iniciais**

`app/chamados/services/validacao.py:1216-1226`

```python
if DecisaoPergunta.composta(perg).validada_em:
    validadas += 1
    if resultado.get('tipo') != 'sucesso':
        nao_gravados.append(
            {'ref': ref,
             'motivo': resultado.get('msg') or 'Ponto nao gravado.'})
else:
    recusados.append({'ref': ref,
                      'motivo': resultado.get('msg') or 'Nao validada.'})
return {'validadas': validadas, 'recusados': recusados,
        'nao_gravados': nao_gravados, 'erros': []}
```

`app/ponto/services/veredito_celula.py:310-315`

```python
resultado = validar_pergunta(
    p.pk, request.user, request=request, disputa=p.disputa, somente_pergunta=True,
    confirmar_implausivel=request.POST.get('confirmar_implausivel') == '1',
    sem_reabrir=p.disputa.fechada_em is not None,
)
return resultado['ok'], ' '.join(resultado['erros']) or resultado['msg']
```

`app/chamados/services/validacao.py:912-913`

```python
return {'ok': True, 'estado': 'validada',
        'msg': 'Pergunta validada e ponto gravado no espelho.', 'erros': [], 'irmas': irmas}
```

## 19/12 19:21 · sessao 3e7ca03f13d4 · O-OUTBOX-PUSH-ANTES-DO-COMMIT · leitura · origem=Code

RESUMO: achado | proximo: centralizar a expedicao pos-commit, preservar recibos sincronos e curar a recusa C3 na porta | onde: app/chamados/services/disputa_emissao.py:780, app/chamados/models.py:2279

## 1. JA FAZ?

**O-OUTBOX-PUSH-ANTES-DO-COMMIT: defeito confirmado e maior que o registro.** [nao verificado]

Os três fluxos registrados continuam alcançáveis. Também existem os bloqueios de batida sem posto e em férias, o envio de holerite e duas notificações do Resolver dia executadas dentro de transação. `app/chamados/services/disputa_emissao.py:718,780,1458,1560,2025`; `app/ponto/services/cartorio.py:2215`; `app/ponto/utils.py:9,70,81,149`; `app/holerite/servicos.py:144`; `app/ponto/services/veredito_celula.py:259,300,333`.

**PORTA-CONFERE-TRAVA-C3: defeito confirmado.**

A porta ainda levanta `RecusaDaPorta`, subclasse de `ValueError`, ao encontrar resposta sem veredito. A exceção interrompe o encerramento das disputas seguintes e impede a chamada que produz a pauta do DP. `app/chamados/models.py:1936,2279,2336`; `app/chamados/services/competencia_trancada.py:221-237`.

## 2. QUANTO AFETA?

### Push [nao verificado]

Quantidade de notificações efetivamente enviadas por atos desfeitos: **[nao verificado]**.

O registro confirma a ausência de trilha capaz de contar esse fenômeno. O Firebase registra tipo, identificador da mensagem e parte do token no logger. O Web Push devolve contadores ao chamador. `app/docs/BACKLOG.md:2248`; `app/chamados/fcm_utils.py:85-94`; `app/chamados/push_utils.py:59-61`.

A consulta possível em produção mede a exposição dos atos sobreviventes. Exemplo parametrizado para 90 dias:

```python
from datetime import timedelta
from django.utils import timezone
from chamados.models import DisputaSupervisao, ChamadoColaborador
from chamados.models import FollowupChamado
from core.models import LogAuditoria

desde = timezone.now() - timedelta(days=90)

def contar(qs):
    return {
        'atos': qs.count(),
        'pessoas': qs.order_by().values(
            'colaborador_id'
        ).distinct().count(),
    }

disputas = DisputaSupervisao.objects.filter(aberta_em__gte=desde)

print('disputas', contar(disputas))
print('repasse', contar(disputas.filter(contexto__origem='manual_orfaos')))
print('ancora', contar(disputas.filter(contexto__origem='ancora_limbo')))

recobras = LogAuditoria.objects.filter(
    criado_em__gte=desde,
    acao='recobrar_questionario',
    modelo='DisputaSupervisao',
)
print('recobras', recobras.count())
print('pessoas recobradas', DisputaSupervisao.objects.filter(
    pk__in=recobras.values('objeto_id')
).order_by().values('colaborador_id').distinct().count())

for origem in ('batida_ausente',
               'colaborador_sem_posto',
               'colaborador_em_ferias'):
    print(origem, contar(ChamadoColaborador.objects.filter(
        criado_em__gte=desde, modulo_origem=origem
    )))

print('agrupamentos em disputa existente', FollowupChamado.objects.filter(
    criado_em__gte=desde,
    conteudo__startswith='Novos orfaos agrupados:',
).count())
```

Campos conferidos em `app/chamados/models.py:50-99,1894-1900,1973-1993`; `app/core/models.py:295-308`. Valores dos filtros conferidos em `app/chamados/services/disputa_emissao.py:1274-1278,1536,2031`; `app/ponto/management/commands/detectar_ausencias.py:29`; `app/ponto/utils.py:36-57,126-136`.

Os números representam nascimentos, agrupamentos e recobranças registrados. Um mesmo ato pode enviar para vários aparelhos, e um rollback elimina seus registros transacionais. `app/chamados/push_utils.py:25-61`; `app/docs/BACKLOG.md:2248`.

### C3

Quantidade histórica de interrupções do laço: **[nao verificado]**.

Existe um leitor próprio para medir a exposição atual, `competencia_trancada.medir`. `app/chamados/services/competencia_trancada.py:66-186`.

```python
from django.contrib.auth.models import User
from ponto.models import PeriodoFechado
from chamados.models import DisputaSupervisao
from chamados.services.competencia_trancada import medir
from pautas.models import Pauta

assert User.objects.filter(username='sistema').exists()

for emp, mes, ano in PeriodoFechado.objects.filter(
    reaberto_em__isnull=True
).values_list('empresa_id', 'mes', 'ano'):
    r = medir(emp, mes, ano)

    candidatas = DisputaSupervisao.objects.filter(
        pk__in=r['disputas']
    )

    respostas_latentes = [
        d.pk for d in candidatas
        if d.respostas_sem_veredito(ignorar_tranca=True)
    ]

    pauta = Pauta.objects.filter(
        ancora_tipo='competencia',
        ancora_id=f'{emp}:{ano}-{mes:02}',
        texto__startswith='[TRANCA]',
    )

    print(emp, mes, ano, {
        'disputas_candidatas': len(r['disputas']),
        'candidatas_com_resposta_latente': respostas_latentes,
        'respostas_para_dp': len(r['decidir_pelo_dp']),
        'pauta_existente': pauta.exists(),
    })
```

Executar em conexão de leitura. A conferência prévia do usuário sistema evita o caminho de criação do `get_user_sistema`. Campos e leitores conferidos em `app/ponto/models.py:956-982`; `app/pautas/models.py:83-115`; `app/chamados/models.py:2114-2146`; `app/core/utils.py:6-17`.

A consulta mede candidatas expostas à mudança de situação da resposta e eventuais pautas ausentes. A ocorrência histórica da corrida permanece [nao verificado].

## 3. CABE NA ORIGEM COM VALIDACAO OU AVISO SIMPLES?

| Obra | Resposta |
|---|---|
| Push | Sim, mediante expedição posterior ao commit na origem. A própria aplicação já emprega esse mecanismo. `app/colaboradores/services/desligamento.py:267`; `app/colaboradores/services/vinculo.py:460`. |
| C3 | Sim. A porta já possui o protocolo `False` acompanhado de `RECUSA_COMPETENCIA`. Falta empregá-lo quando reaparece a resposta sem veredito. `app/chamados/models.py:2279-2294,2304-2307,2336-2341`. |

**As duas curas temporais cabem sem migration.** A obra integral O-OUTBOX, conforme registrada, prevê tabela durável e consumidor idempotente. `app/docs/BACKLOG.md:2248`; `app/docs/PLANO-PADROES.md:10,15-21`.

## 4. DEPENDE DE JUIZ EM OBRA?

**Nenhuma dependência funcional exige aguardar a conclusão das obras vivas para realizar essas duas curas.** A expedição recebe a decisão já tomada. A C3 utiliza a resposta dos juízes existentes e modifica o tratamento da recusa. `app/chamados/services/disputa_emissao.py:2054-2086`; `app/chamados/models.py:2274-2294`.

| Obra viva | Relação |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO, DIA-DA-BATIDA-JUIZ-UNICO | Podem modificar o fato julgado a montante. O agendamento do aviso independe desse julgamento. `app/docs/BACKLOG.md:2923,1929`. |
| ABONO-LE-O-CATALOGO, AVISO-ABONO-EM-DIA-TRABALHADO | Tratam cálculo e apresentação da ausência. `app/docs/BACKLOG.md:2326,2920`. |
| COMPETENCIA-PAGA-UM-JUIZ | A C3 consulta competência **trancada**, autoridade já existente. `app/docs/BACKLOG.md:2546`; `app/ponto/services/fechamento.py:1835-1851`. |
| VINCULO-DE-HOJE-FORA-DO-CENSO, O50-CELULA-APOS-DESLIGAMENTO | Alteram insumos do julgamento. A C3 utiliza a releitura existente do dono e da pergunta sob a trava. `app/docs/BACKLOG.md:1953,1513`; `app/chamados/models.py:2323-2339`. |
| ROTULO-APLICADA-SEM-BATIDA | C3 já consome `materializada_em` pela leitura composta. Essa obra trata o rótulo de aplicação. `app/docs/BACKLOG.md:2520`; `app/chamados/models.py:2127-2134`. |
| BUG-ORFAO-COM-PAR, FOLGA-TRABALHADA-RESOLVE | Possível sobreposição em emissores e Resolver dia. A cura do push preserva seus vereditos e entradas. `app/docs/BACKLOG.md:3448,1159`; `app/ponto/services/veredito_celula.py:259-333`. |
| A4-PUSH-E-BOTAO-DA-ESPERA | Sobreposição direta de sítio, pois muda a frase enviada ao DP. Pode utilizar a mesma expedição pós-commit. `app/docs/BACKLOG.md:3485`; `app/ponto/services/ausencia.py:986`. |

A C3 consome transitivamente C6, C7, C20 e dados da célula. O predicado desses juízes permanece sob sua autoridade existente. `app/chamados/models.py:2114-2146`; `app/chamados/juizes.py:1595-1624`.

A O-OUTBOX original foi concluída para eventos da célula. A fatia de push continua registrada, assim como a C3. `app/docs/BACKLOG.md:821,2140,2248`.

---

# O-OUTBOX-PUSH-ANTES-DO-COMMIT [nao verificado]

## 5. Censo dos emissores

### Transportes reais

Há cinco implementações, com seis sítios de envio à rede.

| Transporte | Sítio | Comportamento |
|---|---|---|
| Web Push de chamados | `app/chamados/push_utils.py:40` | Imediato. |
| Firebase/FCM | `app/chamados/fcm_utils.py:85` | Imediato. |
| Web Push de holerite | `app/ponto/webpush.py:50` | Imediato. |
| Alertas de turno | `app/ponto/management/commands/processar_alertas_turno.py:288` | Imediato. |
| Alertas avançados, nível 3 | `app/ponto/management/commands/processar_alertas_avancados.py:225` | Imediato. |
| Alertas avançados, DP | `app/ponto/management/commands/processar_alertas_avancados.py:260` | Imediato. |

**A porta única de transporte ainda não existe.** `push_dp`, `push_supervisao` e `push_colaborador` compartilham `_enviar_push_usuario`. Os demais transportes possuem implementações próprias. `app/chamados/push_utils.py:12,64,89,114`; `app/chamados/fcm_utils.py:49`; `app/ponto/webpush.py:24`.

### Emissores com envio dentro de atomic comprovado

| Emissor | Transação e envio |
|---|---|
| Disputa automática, varredura | `app/chamados/services/disputa_emissao.py:718,780,782`. |
| Repasse de órfãos | `app/chamados/services/disputa_emissao.py:1174,1458`. |
| Âncora | `app/chamados/services/disputa_emissao.py:1492,1560`. |
| Recobrança de questionário | `app/chamados/views.py:1468-1486` → `app/chamados/services/disputa_emissao.py:2025`. |
| Supervisão pela batida ausente | `app/ponto/services/cartorio.py:2215-2229` → `app/ponto/management/commands/detectar_ausencias.py:792`. |
| Bloqueio por colaborador sem posto | `app/ponto/utils.py:9,70`. |
| Bloqueio por colaborador em férias | `app/ponto/utils.py:81,149`. |
| Validação e envio de holerite | `app/holerite/views.py:617` → `app/holerite/servicos.py:144-157,109`. |
| Resolver dia, devolver resposta | `app/ponto/services/veredito_celula.py:259,300` → `app/chamados/services/validacao.py:1052`. |
| Resolver dia, aprovar justificativa | `app/ponto/services/veredito_celula.py:259,333` → `app/ponto/services/justificativa.py:430,437`. |

A supervisão pelo cron `detectar_ausencias` também possui caminho direto, sem a transação externa do cartório. `app/ponto/management/commands/detectar_ausencias.py:444`.

### Emissores já protegidos por on_commit

| Emissor | Sítio |
|---|---|
| Desligamento | `app/colaboradores/services/desligamento.py:267`. |
| Vínculo | `app/colaboradores/services/vinculo.py:460`. |
| Rejeição de justificativa em lote | `app/ponto/views.py:1854,1859,1893`. |
| Aprovação de ausência | `app/ponto/views.py:2799,2806,2810`. |
| Rejeição de ausência | `app/ponto/views.py:2870,2877,2881`. |

### Demais emissores diretos

Nestes sítios o envio é síncrono, fora de um bloco atomic local ativo. A presença de transação externa em todos os possíveis chamadores permanece [nao verificado], salvo os caminhos adicionais comprovados acima.

| Arquivo | Sítios de emissão direta |
|---|---|
| `app/chamados/views.py` | 1027, 1109, 1133, 1145, 1399, 1400, 1506 |
| `app/chamados/views_regularizacao.py` | 175, 182, 213 |
| `app/chamados/views_cobrar.py` | 44, 123 |
| `app/chamados/services/fio.py` | 954, 961, 1002, 1010 |
| `app/chamados/services/acoes_disputa.py` | 157, 163, 296, 307 |
| `app/chamados/services/acoes_chamado.py` | 72, 115, 160, 310, 318 |
| `app/chamados/services/abertura.py` | 77, 84 |
| `app/chamados/services/cobranca.py` | 107, 112, chamados após o atomic de 176-187 |
| `app/chamados/services/validacao.py` | 1052, após atomic próprio em 1007-1034 |
| `app/api/views_mensageria.py` | 508, 519 |
| `app/api/views.py` | 1906, 2109, 2116, 2362, 2760 |
| `app/api/views_core.py` | 960, 1095 |
| `app/ponto/views.py` | 325, 2695, 3198 |
| `app/ponto/services/triagem_batida.py` | 297, 386 |
| `app/ponto/services/ausencia.py` | 986, 1431 |
| `app/ponto/services/geofence.py` | 333 |
| `app/ponto/services/justificativa.py` | 430, 437, 654, 661 |
| `app/ponto/services/cobertura.py` | 165, 176, após atomic de 102-143 |
| `app/ferias/views.py` | 963, 970, 1010 |
| `app/colaboradores/views.py` | 2155, 2250, 2546 |
| `app/holerite/views.py` | 1762 |
| `app/holerite/servicos.py` | 38, 42, 109 pelo reenvio de `app/holerite/views.py:744` e pelo comando `app/holerite/management/commands/enviar_holerites_em_lote.py:66` |

Demais comandos com emissão direta:

| Arquivo | Linhas |
|---|---|
| `app/chamados/management/commands/alertar_chamados_sla.py` | 48 |
| `app/ferias/management/commands/alertar_ferias_vencendo.py` | 50, 57, 64, 85 |
| `app/ferias/management/commands/alertar_retornos.py` | 45 |
| `app/inteligencia/management/commands/gerar_alertas.py` | 16 |
| `app/ponto/management/commands/processar_alertas_turno.py` | 267, 288, 361 |
| `app/ponto/management/commands/processar_alertas_avancados.py` | 225, 260 |
| `app/ponto/management/commands/alertar_justificativas_sla.py` | 32 |
| `app/ponto/management/commands/tripwire_tipo_batida.py` | 73 |
| `app/ponto/management/commands/alertar_disputas_pendentes.py` | 59, 103 |
| `app/ponto/management/commands/escalonar_chamados_supervisao.py` | 99, 115, 173, 189 |
| `app/ponto/management/commands/flip_automatico.py` | 89 |

## 6. Um on_commit na porta fecha a classe inteira?

**Um `on_commit` indiscriminado quebraria contratos reais de retorno.**

| Consumidor do resultado | Uso |
|---|---|
| Cobrança | Fallback FCM → Web Push, canal e motivo do resultado. `app/chamados/services/cobranca.py:98-119,176-196`. |
| Tela de cobrança | Contadores e feedback conforme `ok` e `motivo`. `app/chamados/views_cobrar.py:44-57,123-141`. |
| API mensageria | Fallback e resposta JSON. `app/api/views_mensageria.py:508-533`. |
| Holerite | Carimba sucesso, falha ou ausência de canal pelo resultado real. `app/holerite/servicos.py:109-133`. |
| Holerite por lote | Atualiza `avisado_em` e `avisados_n`. `app/holerite/views.py:1762-1778`. |
| Cobertura | Persiste `push_status`, `push_enviado_em` e devolve motivo. `app/ponto/services/cobertura.py:183-199`. |
| API ausência | Usa `ok` na trilha. `app/api/views.py:1906-1909`. |
| Escalonamento | O envio deve preceder o carimbo de escalada. `app/chamados/models.py:649-664`; `app/ponto/management/commands/escalonar_chamados_supervisao.py:99-105`. |

A recobrança devolve `{'pendentes': N, 'push': enviou}`, mas a view descarta esse retorno. Seu `enviou=True` é atribuído mesmo quando o FCM devolve um resultado negativo sem exceção. `app/chamados/services/disputa_emissao.py:2023-2035`; `app/chamados/views.py:1486-1491`.

## 7. Desenho mínimo

Proposta derivada dos contratos existentes:

1. **Criar uma porta comum de agendamento** em `app/chamados/push_utils.py`, usando `transaction.on_commit` com o callable e os argumentos do envio. Empregá-la nos emissores sem recibo, inclusive quando executados por chamadores externos em atomic.
2. Preservar os transportes síncronos para quem consome o resultado. Deslocar esses envios para depois da conclusão da transação proprietária do ato. O caso explícito a corrigir é `validar_e_enviar`. `app/holerite/servicos.py:144-157`.
3. Em disputa, avaliar o silêncio e registrar `previstos` no momento do ato. Agendar apenas o efeito de rede. `app/chamados/services/disputa_emissao.py:2038-2086`.
4. Na recobrança, renovar prazo e gravar trilha no ato. A mensagem da tela e a trilha devem declarar aviso programado, conservando o significado real do resultado. `app/chamados/services/disputa_emissao.py:2015-2035`; `app/chamados/views.py:1486-1491`.
5. Usar uma guarda de expedição que impeça o envio síncrono antes do commit nos caminhos de escrita e selar os seis sítios de rede identificados. [nao verificado]

A implementação comum precisa preservar as diferenças existentes de payload, TTL e tratamento de canal expirado. `app/chamados/push_utils.py:28-61`; `app/ponto/webpush.py:44-76`; `app/chamados/fcm_utils.py:55-98`; `app/ponto/management/commands/processar_alertas_turno.py:264-288`.

O padrão `on_commit` já está explicitamente empregado para cancelar efeitos, inclusive push, quando o ato é desfeito. `app/ponto/portas/celula.py:791-810`.

A garantia obtida é que o envio depende do commit. A entrega durável após queda do processo e a retentativa pertencem ao contrato O-OUTBOX registrado, com tabela e consumidor. `app/docs/PLANO-PADROES.md:15-21`.

### Escritores e leitores envolvidos

Nenhum campo novo é necessário no recorte temporal proposto.

| Campo existente | Escritor | Leitor |
|---|---|---|
| `ChamadoColaborador.prazo_sla` | `models.py:627-645` | `app/chamados/catalogo/motor.py:54-68`; `app/chamados/services/cobranca.py:86,256` |
| `FollowupChamado.conteudo` | `app/chamados/services/nota.py:75-109` | `app/chamados/views.py:938`; `app/chamados/models.py:1894-1900` |
| `LogAuditoria.acao`, `descricao` | `app/core/observ.py:149-152`, via `auditoria.py:8-25` | Consulta histórica acima |
| `Holerite.avisado_em`, `falha_em`, `falha_motivo` | `app/holerite/servicos.py:109-133`; `app/holerite/views.py:1772` | `app/holerite/matriz.py:476-489`; `app/holerite/views.py:634,1019` |
| `OrdemSubstituicao.push_enviado_em`, `push_status` | `app/ponto/services/cobertura.py:190-192` | Mesma porta, resposta em `app/ponto/services/cobertura.py:194-199` |
| `escalonado_para_dp`, `escalonado_em` | `app/chamados/models.py:648-669` | `app/ponto/management/commands/escalonar_chamados_supervisao.py:99-105` |
| `Colaborador.fcm_token`, campos de remoção | `app/colaboradores/fcm.py:61-64` | `app/chamados/fcm_utils.py:101-106` |
| `PushSubscription.ativa` | `app/ponto/views.py:1987`; `app/ponto/webpush.py:65-66` | `app/chamados/push_utils.py:25`; `app/ponto/webpush.py:35` |

Os escritores dos recibos e do estado do canal devem continuar recebendo o resultado da expedição efetiva.

### Testes e mutantes [nao verificado]

Casos propostos para o construtor.

| Caso | Resposta esperada | Mutante |
|---|---|---|
| Disputa nova, repasse e âncora dentro de atomic externo | Zero envios antes do commit; Web Push e FCM após commit | Envio direto dentro do savepoint | [nao verificado]
| Rollback após emissão programada | Zero envios, inclusive após sair do atomic externo | Envio antes do commit | [nao verificado]
| Rollback apenas do savepoint interno | Cancelar apenas seus callbacks | Fila fora da vida do savepoint |
| Recobrança | Prazo e trilha gravados, aviso após commit, respostas intactas | Push síncrono; recobrança apagando respostas | [nao verificado]
| Cartório, batida ausente e bloqueios de batida | Notificação somente depois de confirmado o chamado | Corrigir apenas `disputa_emissao.py` |
| Modo `push_disputa_silenciado` | Zero envio; `previstos` preenchido | Consultar o ContextVar tardiamente no callback | [nao verificado]
| FCM falha e Web Push funciona | Resultado real de sucesso pelo Web Push | Retorno fictício ou perda do fallback | [nao verificado]
| Holerite sem token ou com falha | Placar e carimbos correspondem ao resultado recebido | Carimbar sucesso ao agendar |
| Falha em um callback | Os avisos independentes restantes são executados | Callback interrompendo toda a fila |

Arquivos de teste existentes que podem servir de base: [nao verificado]

- `app/chamados/tests/test_recobrar_questionario.py:81-142`.
- `app/chamados/tests/test_porta_disputa_emissao.py:223-231`.
- `app/chamados/tests/test_push_fcm.py:106-227`.
- `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:253-267`.
- `app/colaboradores/tests/test_desligamento_liquida_fio.py:289`, exemplo de `captureOnCommitCallbacks`.

Há uma particularidade do ensaio de backfill. Ele mantém a previsão de push e a fila de callbacks sob controle explícito de savepoints. Deve-se preservar esse protocolo. `app/chamados/management/commands/backfill_fio_morto_e4b.py:467,490-491,543-575`.

---

# PORTA-CONFERE-TRAVA-C3

## 8. Caminho do produtor real

Cenário alcançável pela compo

[truncado em 20000 de 29511 caracteres]

## 19/12 19:21 · sessao 353552cce67c · - · - · origem=Ronald (tmux)

**Declaração por texto — dois defeitos confirmados.**

- O formulário do modal posta `aplicar_declaracao_texto`, mas o roteador não reconhece essa ação e devolve “Nada a fazer.” `app/templates/chamados/partials/modal_fio.html:140-145`, `app/chamados/views.py:986-989`, `app/chamados/services/fio.py:818-819`, `:981-1019`.
- O POST direto do detalhe local realmente aplica a declaração. O serviço chama `validar_pergunta`, mas descarta `erros`, `irmas` e `devolvida`. A view mostra somente `msg`, com cor por `ok`. Assim a recusa cuja causa está em `erros` perde a explicação. `app/chamados/services/declaracao_texto.py:745-749`, `app/chamados/views.py:510-514`, `app/chamados/services/validacao.py:867-896`.
- O caminho de pergunta antiga já validada sem batida está curado. Retorna `validada_sem_registro`, `ok=False`, manda refazer pela supervisão e o botão é substituído por esse aviso. `app/chamados/services/declaracao_texto.py:713-731`, `app/templates/chamados/partials/modal_fio.html:138-150`.

**Fio e toasts.**

- O explicador conta respostas aguardando validação e já fornece `pergunta_id`, dia e texto. A gaveta mostra data, pergunta truncada e “Resposta aguardando decisão”, sem PK visível. Falta a indicação explícita pedida pelo backlog. `app/chamados/services/explicador.py:96-109`, `:193-195`, `app/templates/chamados/partials/modal_fio.html:473-488`.
- As duas cascas incluem `_dialogo.html`. Cada chamada cria e acrescenta um novo elemento, removido após dez segundos. Nove chamadas rápidas produzem nove caixas. `app/templates/base.html:405`, `app/templates/base_app.html:145`, `app/templates/core/_dialogo.html:26-43`.

**Desenho proposto.**

- Religação da declaração no `processar_post_fio`, com a guarda de colaborador/RBAC já existente em `app/chamados/services/fio.py:823-827`. Preservar retorno completo de `validar_pergunta` e reutilizar a tradução de `app/chamados/services/acoes_disputa.py:33-74`.
- Incluir nome do marco e PK nos itens já classificados como `aguarda_validacao`. A identidade está nos campos `motivo`, `instancia_marco` e PK, e o catálogo dispõe de `label_motivo`. `app/chamados/models.py:3020-3037`, `app/chamados/catalogo/query.py:34-41`, `app/chamados/services/explicador.py:96-109`.
- Agrupar chamadas de `showToast` em um elemento com contagem, preservando cada razão distinta. `app/templates/core/_dialogo.html:26-43`, `app/docs/BACKLOG.md:1499`.

**RED e mutantes propostos.**

| Caso | Mutante que deve morrer |
|---|---|
| POST HTMX da declaração com competência aberta, nova Batida e aviso verdadeiro | Rota omitida, retorno “Nada a fazer” |
| Recusa de plantio pela declaração, nenhuma Batida e motivo traduzido | Descartar `erros`, usar apenas `ok` |
| Duas perguntas pendentes de validação e uma já validada | Mostrar apenas contagem, PK errado, incluir a validada |
| Nove toasts rápidos nas duas cascas, um elemento com contagem nove | `appendChild` por evento |
| Razões distintas no mesmo intervalo | Perder motivo por sobrescrita |

O teste existente de declaração chama o serviço diretamente, por isso não detecta a rota HTTP perdida. `app/chamados/tests/test_declaracao_texto.py:69-78`. O teste JS existente já exercita ambas as cascas. `app/core/tests/test_toast_le_o_motivo.py:100-103`.

**Leis aplicáveis.** Origem, testemunha, escritor único e medida na fonte. `app/docs/LEIS.md:59-65`. Tela e ação consultam o mesmo juiz, botão somente se age, feedback obrigatório e texto compartilhado. `app/docs/LEIS-UI.md:23-25`, `:39-41`, `:56-65`, `:77-80`.

**Trechos para o construtor.**

`app/chamados/services/declaracao_texto.py:747-749`

```python
r = validar_pergunta(perg.pk, autor, confirmar_implausivel=True, disputa=d, request=request,
                     resposta_esperada=aceita)
return {'ok': bool(r.get('ok')), 'estado': r.get('estado'), 'msg': r.get('msg') or '', 'pergunta_id': perg.pk}
```

`app/chamados/services/fio.py:1018-1019`

```python
# Fix F8-1A: POST sem acao reconhecida (era UnboundLocalError no fio)
return resp_final('aviso', 'Nada a fazer.')
```

`app/chamados/services/explicador.py:105-109`

```python
if est == PerguntaDisputa.RESPONDIDA:
    base.update(estado='aguarda_validacao', dono='admin',
                acao='Resposta aguardando decisão.',
                motivo='colaborador respondeu %s' % (p.resposta_colab or ''))
    return base
```

`app/templates/core/_dialogo.html:35-43`

```javascript
var box = document.createElement('div');
// ...
box.textContent = msg;
document.getElementById('hx-toast-container').appendChild(box);
setTimeout(function(){
  box.style.transition = 'opacity .3s ease';
  box.style.opacity = '0';
  setTimeout(function(){ box.remove(); }, 300);
}, 10000);
```

Execução em navegador e incidência atual em produção [nao verificado].

## 19/12 19:21 · sessao ea3c86b322fe · - · - · origem=Ronald (tmux)

### Pontos 1 e 2

**(1) Achado estrutural ainda existente, sem caso atual.** As duas chaves de `ESPERA` coincidem com `ABERTAS` hoje. Um novo estado aberto sem correspondência no mapa derrubaria os três leitores, pelo acesso direto `ESPERA[status]`. Não localizei a guarda que compara os conjuntos. `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146-149`, `:475-480`, `app/docs/BACKLOG.md:2158`.

Entrada concreta para reproduzir futuramente o defeito: declaração em dia passado da janela, sem cobertura aprovada concorrente, com estado hipotético `aguardando_revisao` acrescentado a `ABERTAS` e `STATUS_CHOICES`, mas sem entrada em `ESPERA`. A cobertura da cobrança selecionaria a ocorrência, o espelho a transportaria como pendente e `do_dia` levantaria `KeyError`. `app/ponto/turnos.py:2604-2608`, `app/ponto/services/espelho.py:601-611`, `:910-917`, `:314-334`, `:1388`, `app/ponto/services/dia_decidido.py:479`.

Os leitores atingidos:

- Espelho web, antes de renderizar o crachá de ausência. `app/ponto/views.py:161-163`, `:211-218`, `app/templates/ponto/espelho.html:206-208`.
- PDF, antes de alcançar a coluna Obs. `app/relatorios/pdf_espelho.py:239-243`, `:641-643`, `:681-692`.
- API v2, antes de montar `palavra_dia` no JSON. `app/api/views.py:1295-1304`, `:1335-1340`, `:1493-1501`, `:1561-1569`, `app/api/urls.py:81`. Renderização no aplicativo compilado [nao verificado].

Consulta de exposição, somente leitura, com campos existentes no modelo (`app/ponto/models.py:748-760`, `:814-815`):

```python
from django.db.models import Count
from ponto.models import Ausencia
from ponto.services.ausencia import ABERTAS
from ponto.services.dia_decidido import ESPERA

Ausencia.objects.filter(
    status__in=ABERTAS,
).exclude(
    status__in=tuple(ESPERA),
).values('status', 'tipo').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
)
```

O resultado é necessariamente vazio com os conjuntos atuais. Contagens de produção [nao verificado].

**(2) Comentário ainda desatualizado.** Afirma que a palavra sai de `get_status_display` quando existe e que o mapa apenas encurta. O compositor do dia efetivamente consulta o mapa diretamente, enquanto o Histórico prefere o mapa e aceita o texto do cadastro na ausência de chave. `app/ponto/services/dia_decidido.py:144-149`, `:479`, `:671-674`. Impacto funcional do comentário isolado: zero.

### Desenho curto

1. Acrescentar ao teste existente `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:28-65` a igualdade `set(ESPERA) == set(ABERTAS)` e a verificação de palavras não vazias. Mutantes: acrescentar estado aberto sem palavra, remover palavra, acrescentar chave órfã, substituir texto por vazio.
2. Preservar os casos existentes que distinguem documento e DP, exigem `KeyError` para estado fechado/inválido e verificam consumo do mapa por substituição controlada. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:35-65`.
3. Corrigir exclusivamente o comentário `app/ponto/services/dia_decidido.py:144-145` para descrever o mapa como fonte da espera curta e seu contrato de cobertura dos estados abertos.
4. Preservar os casos PDF `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:36-47` e web `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:97-119`.

Nenhum campo persistido precisa mudar. O status nasce de `estado_inicial`, é gravado na criação após validação e posteriormente escrito por `mudar_estado`. `app/ponto/services/ausencia.py:618-637`, `:674-679`, `:1085-1103`, `:1132-1173`. `ABERTAS` já consta como autoridade registrada. `app/core/juizes.py:262-267`.

Não há dependência de um juiz em unificação para esses dois reparos, pois a proposta conserva o veredito e suas entradas. Existe coincidência textual com `A4-PUSH-E-BOTAO-DA-ESPERA` e `A4-FILA-TEXTO`, cuja fila já pede texto único e acentuação de decisão. `app/docs/BACKLOG.md:2160`, `:3485-3486`. O push atual ainda contém a frase fixa `Aguarda validacao do DP.` em `app/ponto/services/ausencia.py:986`.

Leis aplicáveis: L-001, L-002, L-003, L-007, L-037 e L-110. `app/docs/LEIS.md:59-65`, `:87`, `:138`. O corte específico autoriza distinguir as duas esperas pela autoridade, sem regra nova do dia. `app/docs/PROMPTS.md:2948`, `:2954`, `:2982`. Perguntas de lei sem resposta para pontos 1 e 2: **0**.

### Recortes para o construtor

`app/ponto/services/ausencia.py:1071`

```python
ABERTAS = ('aguardando_documento', 'aguardando_decisao')
```

`app/ponto/services/dia_decidido.py:144-149`

```python
# O que o STATUS do lancamento diz, em lingua de admin. Sai do `get_status_display` quando existe;
# este mapa e so o encurtamento para caber na linha do tempo.
ESPERA = {
    'aguardando_documento': 'aguardando documento',
    'aguardando_decisao': 'aguardando decisao do DP',
}
```

`app/ponto/services/espelho.py:915-917`

```python
'_pendente_do_dia': (
    _aus_por_data.get(data)
    if getattr(_aus_por_data.get(data), 'status', None) in _ABERTAS_AUS else None),
```

`app/ponto/services/dia_decidido.py:474-480`

```python
if cobertura is None and pendente is not None:
    return {'veredito': v,
            'palavra': palavra_do_dia(PENDENTE, tipo=getattr(pendente, 'tipo', None),
                                       minutos=getattr(pendente, 'minutos', 0) or 0,
                                       sem_anexo=not getattr(pendente, 'documento', None),
                                       espera=ESPERA[getattr(pendente, 'status', None)]),
            'cor': CORES[PENDENTE], **_ninguem}
```

`app/ponto/services/dia_decidido.py:671-674`

```python
# ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
cartao = dict(cartao, veredito=v, cor=CORES[v],
              rotulo=palavra_do_dia(v, tipo=a.tipo,
                                    espera=ESPERA.get(a.status, a.get_status_display())))
```

Nenhum arquivo foi alterado.

## 19/12 19:21 · sessao bca3fdca4ea1 · - · - · origem=Ronald (tmux)

**Ponto 4 permanece no hash.** A API oferece `Anexar comprovante` em qualquer ausência aberta sem documento, inclusive férias. O POST recusa essa ação com 409 e `ferias_derivada`. A escrita já foi protegida pelo HJ-091, mas a oferta ainda ignora essa guarda. `app/api/views.py:1018-1039,1123,3073-3081`; `app/ponto/services/ausencia.py:139-145,1190-1213`.

A entrada concreta é uma ausência `tipo='ferias'`, `status='aguardando_decisao'` ou `'aguardando_documento'`, documento vazio, associada a um chamado visível do mesmo colaborador por `contexto_json.ausencia_id`. O problema é demonstrável pelo contrato HTTP. A renderização nativa [nao verificado]. `app/chamados/services/janela_colab.py:49-74`; `app/api/tests/test_api_chamado_anexo_pendente.py:3-5`.

**Alcance:** contar os cruzamentos de férias abertas sem documento com chamados visíveis `modulo_origem='ausencia_colab'`, comparando seus identificadores e colaboradores. A consulta deve usar `chamados_visiveis_colab`, pois o GET grava marcações de leitura. Volume em produção [nao verificado]. `app/ponto/models.py:716-725,751-755,782-785,812-814`; `app/chamados/models.py:52,60-61`; `app/api/views.py:1015-1039`.

**Desenho:** compartilhar a consulta à guarda de férias entre o leitor API e a porta de anexo. Preservar a oferta para ambos os estados abertos dos demais tipos. O card web também tem um leitor independente que usa `contexto_json.tem_documento`, em vez da ausência atual, e oferece essa mesma porta. `app/ponto/services/ausencia.py:139-145,1071,1200-1207`; `app/templates/chamados/partials/_card_atendimento.html:67-73`.

**Leis:** L-001, L-002, L-003, L-007, UI L2/L4 e a exclusão expressa de férias da A4. Zero perguntas de lei pendentes para ocultar a oferta ilegal. `app/docs/LEIS.md:59-65`; `app/docs/LEIS-UI.md:23-26,39-49`; `app/ponto/services/ausencia.py:114-145,1053-1057`.

**Dependência:** a obra A4-PUSH-E-BOTAO-DA-ESPERA tem a mesma classe de incoerência na apresentação, mas o BACKLOG descreve mudança no push e nos formatos oferecidos pelo lote, sem indicar alteração no bloco `anexo_pendente`. `app/docs/BACKLOG.md:3485-3486`. Detalhes da obra em prova [nao verificado].

Os recortes, escritores, leitores e casos de teste com mutantes foram encaminhados ao agente principal. [nao verificado]

## 19/12 19:20 · sessao 0e849502a99d · - · - · origem=Ronald (tmux)

**Ponto 3 — curado.** O BACKLOG registra a baixa pela A4-HISTORICO-UMA-ESPERA em 17/12, após identificar 21 lançamentos de 12 pessoas. (app/docs/BACKLOG.md:2159)

- A entrada com `tipo='atestado', status='aguardando_documento', documento=None` tem veredito `PENDENTE`; a função `linha_do_tempo` usa `ESPERA` no compositor único, que devolve `Atestado aguardando documento`. A guia Histórico imprime `h.rotulo`. (app/ponto/services/dia_decidido.py:146-149,259-267,498-509,668-674; app/templates/ponto/partials/painel_ausencia.html:198)
- O relatório em lote usa as mesmas linhas e imprime o mesmo rótulo na tabela e no CSV. (app/ponto/services/atestados_lote.py:46-65,128; app/templates/relatorios/atestados_lote.html:79)
- O selo existente cobre ambos os estados abertos, todos os tipos, presença de anexo, minutos, status fora do mapa e os estados finais. (app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110-166)
- Nenhuma nova cura necessária. O aval autoriza exclusivamente alterar texto da autoridade, sem regra de dia. (app/docs/PROMPTS.md:2954)

**Consulta somente leitura** para quantificar lançamentos atualmente pertencentes à classe anteriormente afetada, respeitando as raízes do Histórico:

```python
from django.db.models import Count
from ponto.models import Ausencia
from ponto.services.ausencia import ABERTAS

Ausencia.objects.filter(
    documento_referencia__isnull=True,
    status__in=ABERTAS,
).values('status').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador', distinct=True),
)
```

Campos confirmados em app/ponto/models.py:748-750,806-815. Resultado em produção [nao verificado].

**Sobreposição A4-PUSH** [nao verificado]

- O push ainda tem corpo fixo `Aguarda validacao do DP.`, inclusive na entrada cujo estado é `aguardando_documento`. O título já informa `SEM DOCUMENTO`. Cabe corrigir a frase na origem lendo o estado escrito por `estado_inicial`. (app/ponto/services/ausencia.py:954-987,1085-1103)
- O lote no hash só oferece CSV e ZIP. Um GET manual com `formato=pdf` cai em HTML, porém o botão PDF do lote já desapareceu do template. (app/templates/relatorios/atestados_lote.html:43-48; app/relatorios/views.py:385-398)
- O botão PDF do drawer Histórico continua encaminhando a uma view HTML. (app/templates/ponto/partials/painel_ausencia.html:258; app/ponto/views.py:2035,3055)
- O texto de reversão ainda afirma que o anexo está presente quando o estado é `aguardando_decisao`, inclusive para tipos que podem começar nesse estado sem documento. O painel também escreve literalmente `Aguardando o documento`. (app/ponto/views.py:2739-2742; app/ponto/services/ausencia.py:1097-1103; app/templates/ponto/partials/painel_ausencia.html:341)
- Esses textos estão registrados como fila conjunta da A4-PUSH. (app/docs/BACKLOG.md:3485-3486)

**Leis** L-001, L-002, L-003, L-007 e L-123. (app/docs/LEIS.md:59-65,146) A ordem específica determina o mesmo compositor para o Histórico e a distinção dos dois estados no espelho e PDF. (app/docs/PROMPTS.md:123,2948,2954) Perguntas de lei sem resposta escrita para o ponto 3: 0.

**Trecho central já curado** (app/ponto/services/dia_decidido.py:669-674)

```python
v = veredito_do_lancamento(a)
if v != cartao['veredito']:
    # ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
    cartao = dict(cartao, veredito=v, cor=CORES[v],
                  rotulo=palavra_do_dia(v, tipo=a.tipo,
                                        espera=ESPERA.get(a.status, a.get_status_display())))
```

**Trecho do push ainda pendente** (app/ponto/services/ausencia.py:985-988)

```python
if criado:
    push_dp(titulo=titulo, corpo='Aguarda validacao do DP.', [nao verificado]
            url='/ponto/ausencias/?registro=%s' % ausencia.pk)
return chamado
```

Testes do Histórico já existentes verificam os mutantes de prefixo duplicado, fusão ou troca dos estados, compositor paralelo, ausência de alternativa textual para estado novo e alteração indevida dos estados finais. (app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:125-166) Execução nesta leitura [nao verificado].

## 19/12 19:20 · sessao df199dbfbcc7 · A-TELA-PARTE-2 · leitura · origem=Code

RESUMO: achado | proximo: unificar a palavra e o predicado pelo D4, corrigindo a lavra na origem | onde: app/ponto/status_dia.py:201

## 1. Respostas da entrada

| Pergunta | Resposta |
|---|---|
| **Já faz?** | **Parcialmente. O defeito permanece.** O calendário lê o status do D4, mas calcula a palavra por `datas_em_aberto`. O PDF recebe essa palavra pelo espelho. `app/colaboradores/services/calendario.py:834-849`, `app/ponto/services/espelho.py:1388` |
| **Quanto afeta?** | A última medida registrada, de 17/12, encontrou **79 dias de 55 pessoas** com divergência calendário/PDF e **101 dias de 66 pessoas** com aberto e ok simultaneamente, na competência 11. `app/docs/BACKLOG.md:2186`. Remedição no hash fornecido [nao verificado]. |
| **Cabe na origem com validação ou aviso simples?** | **Não.** Existe um defeito de classificação na lavra e uma duplicidade de autoridade na leitura. A correção exige os dois pontos. `app/ponto/supra_juiz.py:343-356`, `app/docs/CORTES.md:705` |
| **Depende de juiz em obra?** | **Sim.** Consome a geometria e o dia da batida, a célula e a guarda da competência entregue. Compartilha diretamente o juiz do botão com FOLGA-TRABALHADA-RESOLVE. `app/ponto/status_dia.py:282-300`, `app/ponto/services/cartorio.py:1660`, `app/docs/BACKLOG.md:1159,1929,2546` |

A primeira parte está registrada como pousada em `4bac7b0f9`. A parte 2 continua registrada e perdeu a dependência da PAR em 17/12. `app/docs/BACKLOG.md:2141,2186`.

## 2. Onde nasce a contradição

Existem três respostas no mesmo dia.

| Resposta | Autoridade atual |
|---|---|
| Status, como `ok`, `irregular`, `aberto` | D4, lendo a coluna lavrada ou o relógio. `app/ponto/status_dia.py:201-217,282-300` |
| Palavra, como `Em aberto`, `Trabalhou`, `Falta` | `do_dia`, alimentado pela lista derivada em `folha_manda`. `app/ponto/services/dia_decidido.py:358-434`, `app/relatorios/cartao_pela_celula.py:469-472` |
| Botão Resolver dia | Status D4, pergunta aberta ou último recurso, dia passado e ausência de recusa. `app/colaboradores/services/calendario.py:93-104` |

A lista antiga de abertos reúne:

- Turnos abertos descontadas as sobras.
- Saídas órfãs.
- Furos apurados pelo motor, respeitando o teto temporal e a isenção.
- Subtração das faltas decididas e do turno vivo.

`app/ponto/services/espelho.py:371-386`, `app/ponto/services/dia_decidido.py:346-355`.

Portanto, uma célula lavrada `ok` pode coexistir com um candidato a aberto produzido pelo motor. O calendário publica ambos no mesmo dicionário. `app/colaboradores/services/calendario.py:782-849`.

**A lei de 24/11 já determina a autoridade de destino, o D4.** `app/docs/CORTES.md:705`.

## 3. Censo dos leitores

O registro original enumera nove sítios. `app/docs/RELATO.md:12735`. O caminho atual é este.

| Leitor ou produtor | O que responde | Autoridade atual |
|---|---|---|
| API do espelho | Palavra, cor e veredito | Espelho. O status vem separadamente do D4. `app/api/views.py:1364-1385,1454-1466` |
| Espelho, compositor | Palavra individual | `do_dia` e lista de abertos. `app/ponto/services/espelho.py:301-334` |
| Espelho, montagem final | Aplica palavra aos dias | `folha_manda`. `app/ponto/services/espelho.py:1369-1388` |
| Pauta do DP | Pessoas e dias com passivo aberto | Lista do cartão. `app/ponto/services/dias_em_aberto.py:115-129` |
| `folha_manda` | Datas e quantidade de dias abertos | Motor, geometria, decisões e fechamento mensal. `app/relatorios/cartao_pela_celula.py:393-395,469-472` |
| PDF, cabeçalho | Quantidade de dias a decidir | `dias_em_aberto`. `app/relatorios/pdf_espelho.py:490-491` |
| PDF, linha | Palavra do dia | Espelho. `app/relatorios/pdf_espelho.py:238-259,641-643` |
| Painel de furos | Dias a cobrar | D4, status `irregular`. Abre o calendário com `NAO_PERGUNTADO`. `app/relatorios/furos.py:146-188` |
| Diff PDF/espelho | Divergência entre resumos | Compara cardinalidade das listas. `app/relatorios/management/commands/diff_pdf_x_espelho.py:36,80-92` |

O censo atual ainda inclui os seguintes consumidores.

- **Calendário:** status D4, palavra pela lista antiga e botão pelo predicado próprio da oferta. `app/colaboradores/services/calendario.py:719-725,832-849,897-901`.
- **Tarefa do dia:** consome a oferta plural de Resolver dia. `app/chamados/services/tarefa_do_dia.py:760-766`.
- **Placar da folha e vigias:** agregam `dias_em_aberto`. `app/folha/porta_export.py:647,762-763`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:64,78`.

## 4. Em que entradas calendário e PDF divergem

**O PDF atual é uma projeção do espelho. Ambos os caminhos apuram fatos vivos e consultam dados gravados.** `app/relatorios/pdf_espelho.py:238-259`, `app/ponto/services/espelho.py:390-404`, `app/relatorios/cartao_pela_celula.py:347-351`.

| Entrada concreta | Calendário | PDF |
|---|---|---|
| Ausência aguardando documento | Omite `pendente` | Recebe `pendente` e escreve `Atestado aguardando documento` |
| Ausência aguardando decisão | Mesma omissão | Escreve `Atestado aguardando decisao do DP` |
| Geometria | `CargaDaJanela.turnos(ate=agora)` | `turnos_do_colab` sem esse corte explícito |
| Janela de apuração | Até hoje | Período exato, até ontem |
| Alimentação da precedência A2 | Pode fornecer o vínculo ativo e sua foto de folgas | Consulta A2 sem esses argumentos |

Fontes, respectivamente, `app/colaboradores/services/calendario.py:357-361,634-647,834-839`, `app/ponto/services/espelho.py:329-332,634-637,665-668,915-918,1295-1302`, `app/ponto/services/dia_decidido.py:474-480`.

### O leitor que não migrou

**O calendário ficou fora da migração da palavra de ausência pendente.** Ele já carrega `_aus_map` pela autoridade da cobertura para cobrança, mas omite esse insumo ao chamar `do_dia`. O espelho entrega o insumo e o PDF imprime sua resposta. `app/colaboradores/services/calendario.py:619-623,834-839`, `app/ponto/services/espelho.py:915-918,329-332`.

Há também o painel de furos, cujo código declara expressamente que ainda deixa de perguntar a palavra, esperando poder lê-la pela lavra. `app/relatorios/furos.py:170-188`.

### Casos nominais registrados

- Col945, 24, 26 e 28/10, estava entre os casos de `ok` com texto Em aberto. `app/docs/PROMPTS.md:2814`.
- Col94, 719/720 minutos, col438, 659/660, col220, 418/420, e col922, 474/480, motivaram a lei da tolerância de dia cheio. `app/docs/RELATO.md:12735`.
- Col941, 16–19/11, tinha uma falta aprovada de 1.920 minutos. A palavra repetia 32h por dia, embora o rateio fosse 480 minutos por dia. Esse defeito permanece no compositor usado pelos dois leitores. `app/docs/RELATO.md:12825`, `app/ponto/services/dia_decidido.py:543-556`, `app/folha/export.py:113-141`.

A identificação individual dos 79 e dos 101 dias de 17/12, assim como sua distribuição entre essas causas, está [nao verificado].

## 5. Consulta de produção, somente leitura

A medida precisa chamar os produtores reais. `em_aberto`, `palavra_dia` e `resolver_dia_oferecido` são chaves de respostas em memória. `CelulaDia.status_dia` e `DiaPago.furo_apurado` são campos persistidos. `app/colaboradores/services/calendario.py:840-849,900`, `app/escala/models.py:1976-1977`, `app/ponto/models.py:374-376`.

Consulta proposta, com transação explicitamente de leitura, seguindo o precedente de `app/chamados/management/commands/medir_passivo_slot_celula.py:184`. Universo pela porta existente em `app/ponto/services/fechamento.py:505-566`.

```python
from collections import defaultdict
from django.db import connection, transaction
from django.utils import timezone
from ponto.services.fechamento import universo_da_competencia
from ponto.janelas import janela_fechamento
from colaboradores.services.calendario import contexto_calendario
from relatorios.pdf_espelho import _coletar_dados_espelho

achados = defaultdict(set)
erros = []

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    agora = timezone.now()
    colabs = universo_da_competencia(11, 2026).select_related('empresa')

    for c in colabs:
        try:
            with transaction.atomic():
                di, df = janela_fechamento(11, 2026, c.empresa)
                cal = contexto_calendario(c, {
                    'modo': 'competencia', 'mes': '11', 'ano': '2026',
                }, agora=agora)
                pdf = _coletar_dados_espelho(c, di, df, agora=agora)

                C = {x['data']: x for x in cal['dias']}
                P = {x['data']: x for x in pdf['dias']}

                for d in C.keys() ^ P.keys():
                    achados['sem_linha'].add((c.pk, d))

                for d in C.keys() & P.keys():
                    x, y = C[d], P[d]
                    par = (c.pk, d)

                    if not x['em_aberto_perguntado']:
                        achados['nao_medido'].add(par)
                        continue

                    aberto = x['veredito_dia'] == 'em_aberto'

                    if aberto != (y['veredito_dia'] == 'em_aberto'):
                        achados['predicado_diverge'].add(par)
                    if x['palavra_dia'] != y['palavra_dia']:
                        achados['texto_diverge'].add(par)
                    if aberto and x['status'] == 'ok':
                        achados['aberto_e_ok'].add(par)
        except Exception as e:
            erros.append((c.pk, str(e)))

for classe, pares in achados.items():
    print(classe, len(pares), len({p for p, _ in pares}))
    print(sorted(pares))

print('erros', erros)
```

As assinaturas e chaves existem em `app/ponto/janelas.py:66-69`, `app/colaboradores/services/calendario.py:293-316,840-849` e `app/relatorios/pdf_espelho.py:176-259`.

Para cada par divergente, complementar a consulta com:

- `CelulaDia.colaborador_id`, `data`, `ata`, `veredito`, `protestos`, `status_dia`.
- `DiaPago.colaborador_id`, `data`, `mes`, `ano`, `tipo`, `versao`, `furo_apurado`.
- `FechamentoMensal.colaborador_id`, `mes`, `ano`, `turnos_abertos`.

`app/escala/models.py:1839-1859,1930-1977`, `app/ponto/models.py:320-328,374-376,410-434`.

A consulta está proposta, sem execução em produção. O universo exato da medição anterior está [nao verificado].

## 6. Dependência das obras vivas

| Obra | Relação comprovada |
|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | **Direta.** D4 consome turnos e encerramento. `app/ponto/status_dia.py:282-295`, `app/docs/BACKLOG.md:1929` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | **Entrada compartilhada.** Muda períodos e realizado, que alimentam a classificação de dia cheio. `app/ponto/supra_juiz.py:343`, `app/docs/BACKLOG.md:2923` |
| FOLGA-TRABALHADA-RESOLVE | **Direta.** Mesmo juiz `resolver_dia_oferecido`. `app/docs/BACKLOG.md:1159` |
| COMPETENCIA-PAGA-UM-JUIZ | **Direta na cura da lavra.** A ponta sem par passa pela guarda de competência entregue. `app/ponto/services/cartorio.py:1660`, `app/docs/BACKLOG.md:2546` |
| O50-CELULA-APOS-DESLIGAMENTO | **Entrada compartilhada.** Corrige `CelulaDia.trabalha`, lida pela precedência e pelo D4. `app/ponto/precedencia.py:415-434`, `app/docs/BACKLOG.md:1513` |
| VINCULO-DE-HOJE-FORA-DO-CENSO | **Entrada compartilhada.** O calendário alimenta A2 com vínculo ativo em determinado ramo. `app/colaboradores/services/calendario.py:634-647`, `app/docs/BACKLOG.md:1953` |
| BUG-ORFAO-COM-PAR | Consome a mesma geometria. Cura própria do emissor. `app/docs/BACKLOG.md:3448` |
| ABONO-LE-O-CATALOGO | Corrige rubrica de abono. O D4 já consulta o catálogo. `app/ponto/status_dia.py:324-325`, `app/docs/BACKLOG.md:2326` |
| AVISO-ABONO-EM-DIA-TRABALHADO | Consome fato de trabalho para aviso. `app/ponto/services/ausencia.py:260-285`, `app/docs/BACKLOG.md:2920` |
| ROTULO-APLICADA-SEM-BATIDA | Atua sobre estado da materialização da pergunta. `app/docs/BACKLOG.md:2520` |
| A4-PUSH-E-BOTAO-DA-ESPERA | Compartilha o significado da espera. Sua fila trata frase do push e formato de documento. `app/docs/BACKLOG.md:3485` |

A troca dos leitores pode consumir o D4 existente. A correção da origem precisa coordenar as entradas do turno, a proteção da competência e a extensão do botão. `app/docs/CORTES.md:705`, `app/ponto/status_dia.py:201-217`, `app/docs/BACKLOG.md:1159,1929,2546`.

## 7. Desenho mínimo

1. **Corrigir a lavra da ponta sem par.** Aplicar a lei de dia cheio com lacuna de até dez minutos em `app/ponto/supra_juiz.py:343-356`. Hoje a comparação é estrita, `real < prev`.

2. **Publicar a resposta comum pelo D4.** Estender a composição existente com a decisão lavrada, a fonte, o andamento e a informação de ausência necessária. O predicado `status in STATUS_QUE_PEDEM_DECISAO` sozinho falha nos casos registrados de turno vivo e isento sem certidão. `app/ponto/status_dia.py:201-217`, `app/docs/RELATO.md:12735`.

3. **Migrar os produtores de palavra e lista.** Substituir a classificação antiga de `folha_manda` pela resposta comum, alimentando calendário e espelho. PDF, app e Pauta herdam a publicação. `app/relatorios/cartao_pela_celula.py:469-472`, `app/ponto/services/espelho.py:301-334`, `app/colaboradores/services/calendario.py:834-849`.

4. **Completar o insumo da ausência pendente e do rateio diário.** Reutilizar `_aus_map`, `ABERTAS`, `ESPERA` e a autoridade de rateio. `app/colaboradores/services/calendario.py:623`, `app/ponto/services/dia_decidido.py:146-149,474-480,543-556`, `app/folha/export.py:113-141`.

5. **Migrar painel e vigia.** Comparar identidade das datas e resposta da regra por dia. `app/relatorios/furos.py:170-188`, `app/relatorios/management/commands/diff_pdf_x_espelho.py:80-92`.

### Escritores e leitores dos campos envolvidos

| Campo | Escritor | Leitor relevante |
|---|---|---|
| `CelulaDia.veredito`, `protestos`, `ata`, `status_dia`, `status_rotulo` | Porta P13 `lavrar_veredito`, inclusive decisão humana | D4 e consumidores da célula. `app/ponto/portas/celula.py:1622-1659`, `app/ponto/services/cartorio.py:2192`, `app/ponto/status_dia.py:297-300` |
| `DiaPago.furo_apurado` | Lavratura diária | Vigia da folha. `app/ponto/services/dia_pago.py:378,710-712`, `app/folha/porta_export.py:488-504` |
| `FechamentoMensal.turnos_abertos` | Fechamento mensal | `folha_manda`, que hoje usa zero como veto sobre candidatos. `app/ponto/services/fechamento.py:1272-1278`, `app/relatorios/cartao_pela_celula.py:48-70,393-395` |
| `Ausencia.status`, `minutos` | Serviço de ausência | Cobertura, compositor e rateio. `app/ponto/services/ausencia.py:629,1132-1159`, `app/ponto/services/dia_decidido.py:474-486,543-556` |
| `datas_em_aberto`, `dias_em_aberto` | Publicação em `folha_manda` | Espelho, PDF, Pauta e placar. `app/relatorios/cartao_pela_celula.py:469-472`, `app/ponto/services/espelho.py:1388`, `app/ponto/services/dias_em_aberto.py:115` |

## 8. Casos de teste e mutantes [nao verificado]

Proposta de bateria pela regra, com valores esperados explícitos.

| Caso | Resposta esperada | Mutante que deve morrer | Arquivo |
|---|---|---|---|
| E sem S, dia encerrado, marcos acesos, 320/480 | FURO_PARCIAL, aberto | Lavrar concorde | `app/ponto/tests/test_atela_pergunta_sem_par.py:77` |
| S órfã com realizado positivo | FURO_PARCIAL, falta entrada | Ignorar saída órfã | Mesmo arquivo, linha 79 |
| Lacunas 0, 1, 6 e 10 min, ponta sobrando | Dia cheio | `real < prev` ou excluir exatamente 10 | Mesmo arquivo, linha 86. Lei em `app/docs/PROMPTS.md:2868` |
| Lacuna 11 min, ponta sem par | FURO_PARCIAL | Tolerar 11 | Mesmo arquivo, linha 77. `app/docs/PROMPTS.md:2868` |
| Turno vivo às 10h | Andamento, sem palavra de furo | Usar simplesmente o status `aberto` | `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:339` |
| Isento sem batidas, inclusive sem célula | Sem acusação de furo | Todo `sem_certidao` vira aberto | Mesmo arquivo, linha 272 |
| Isento com entrada sem saída, turno vencido | Aberto | Excluir todo isento | Mesmo arquivo, linha 306 |
| Aguardando documento e aguardando decisão | Frases distintas e iguais nos leitores | Omitir `pendente` ou fundir esperas | `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:36-47` |
| Falta aprovada, quatro dias, 1.920 minutos | 8h por dia | Repetir total do lançamento | `app/folha/tests/test_bug8792_rateio_da_falta_por_dia.py`, autoridade em `app/folha/export.py:125-141` |
| Status lavrado concorde versus apuração viva acusando | Palavra e oferta coerentes com a lavra | Restaurar lista do motor no leitor | `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:241` |
| Dia com pergunta aberta e status elegível | Resolver disponível, respeitando guardas | Exigir ausência de pergunta aberta | `app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py`, regra em `app/colaboradores/services/calendario.py:96-104` |
| Competência entregue | Gravado preservado | Relavrar unicamente pela cura | `app/ponto/tests/test_atela_pergunta_sem_par.py:132-134` |

## 9. Leis e perguntas pendentes

- **L-002 e L-061:** testemunhas leem a mesma autoridade e a lâmpada. `app/docs/LEIS.md:60,97`.
- **L-039 e L-088:** falta decidida e furo em aberto têm significados distintos. `app/docs/LEIS.md:89,122`.
- **L-099:** coerência estrutural entre leitores. `app/docs/LEIS.md:124`.
- **L-092 e L-095:** proteção do gravado exportado e autoridade do dinheiro lavrado. `app/docs/LEIS.md:115,127`.
- **L-102:** palavra própria para ata com minuto e sem turno pareável. `app/docs/LEIS.md:130`.
- **ADR 0002, D1–D5:** escritor único, precedência humana, D4 e relógio. `app/docs/ADR/0002-celula-e-o-dia.md:8-36`.
- **RESPOSTA-LEI-A-TELA-2411-0050:** texto, aberto e botão pelo D4, com correção prévia da lavra. `app/docs/CORTES.md:705`.
- **RESPOSTAS-1-11-2411-0815, item 11:** parte 2 separada e lacuna de até dez minutos considerada dia cheio. `app/docs/PROMPTS.md:2868`.

**Perguntas de lei substantivas sem resposta confirmadas: 0.** Resta uma pendência de autoridade para a espúria de dia cheio. A classificação de cluster continua registrada em `SEM_JUIZ`, com dois sítios de decisão. A exclusão do FURO_PARCIAL está autorizada pela lei, enquanto o tratamento definitivo da espúria precisa respeitar essa pendência. `app/docs/RELATO.md:12735`, `app/core/juizes.py:1236-1241`.

## 10. Trechos para o construtor

**`app/ponto/supra_juiz.py:343-346` — defeito na origem.**

```python
if (dia_encerrado and dia_de_cobranca and 0 <= real < prev
        and not (dia.get('justificado') or sem_ancora or sem_vinculo)
        and insumo.get('trabalha') is not False):
```

**`app/ponto/status_dia.py:297-300` — autoridade lavrada.**

```python
if not em_curso and cel is not None and cel.status_dia:
    out[(_pk, data)] = {'status': cel.status_dia,
                        'rotulo': cel.status_rotulo or ROTULO_STATUS[cel.status_dia], 'fonte': 'lavrado'}
    continue
```

**`app/ponto/services/dia_decidido.py:346-355` — derivador antigo.**

```python
universo = set(resumo.get('datas_turno_aberto') or [])
universo |= set(resumo.get('datas_saida_orfa') or [])
if not isento:
    universo |= {d for d in (resumo.get('datas_furo_apurado') or []) if d <= ate}
fora = set(decididas or ())
if em_curso is not None:
    fora.add(em_curso)
return sorted(universo - fora)
```

**`app/relatorios/cartao_pela_celula.py:469-472` — publicação a migrar.**

```python
_aberto = datas_em_aberto_de(resumo, ate=_ate, isento=_isento_fn(colaborador),
                             decididas=_decididas, em_curso=_em_curso)
resumo['dias_em_aberto'] = len(_aberto)
resumo['datas_em_aberto'] = _aberto
```

**`app/colaboradores/services/calendario.py:834-839` — leitor com insumo ausente.**

```python
_dd = _do_dia(_fd, houve_trabalho=bool(entradas or saidas),
              em_aberto=data in _em_aberto,
              cobertura=_aus_folha_map.get(data), decisao=_decididos.get(data),
              ata_sem_turno=_ata_sem_turno(ata_minutos=ata_min_map.get(data),
                                           sem_turno=not turnos_dia),
              falta_marcos=falta_map.get(data))
```

**`app/ponto/services/espelho.py:329-332` — leit

[truncado em 20000 de 20782 caracteres]

## 19/12 19:18 · sessao 04ba02c1fe24 · - · - · origem=Ronald (tmux)

**A obra ainda tem defeito.** O calendário lê o D4 para status e botão, porém compõe a palavra por outro caminho, `do_dia` + `folha_manda` (`calendario.py:722-723,834-849,900`; `dia_decidido.py:346-355`). O PDF projeta o espelho (`pdf_espelho.py:239-259,641-643`).

Há ainda uma violação da tolerância decidida em 24/11. `supra_juiz.py:343` testa `0 <= real < prev`, enquanto a lei manda considerar cheia uma jornada com lacuna de até dez minutos (`PROMPTS.md:2868`; `BACKLOG.md:2186`).

**Dependências.**

- DIA-DA-BATIDA-JUIZ-UNICO fornece turnos e encerramento ao D4 (`status_dia.py:282-295`; `BACKLOG.md:1929`).
- INTERVALO-PRE-ASSINALADO-CONTRATO altera períodos e minutos usados na avaliação da lacuna (`core/juizes.py:1220`; `CORTES.md:786`).
- FOLGA-TRABALHADA-RESOLVE consome explicitamente o mesmo juiz do botão (`BACKLOG.md:1159`; `calendario.py:96-104`).
- O50 altera `CelulaDia.trabalha`, entrada de precedência e D4 (`BACKLOG.md:1513`; `precedencia.py:415-434`).
- COMPETENCIA-PAGA-UM-JUIZ toca a guarda da lavra de ponta sem par (`cartorio.py:1409-1417,1660-1664`; `BACKLOG.md:2546`).
- VINCULO-DE-HOJE-FORA-DO-CENSO compartilha a alimentação do vínculo (`calendario.py:382,634-647`; `alimentacao.py:281-298`; `BACKLOG.md:1953`).
- ABONO-LE-O-CATALOGO corrige cálculo de abono na grade, usando catálogo já existente (`dia_pago.py:399-437`; `BACKLOG.md:2326`). Mudança da autoridade do D4 [nao verificado].
- AVISO-ABONO-EM-DIA-TRABALHADO usa fato apurável e efeito para aviso (`ausencia.py:260-285`; `BACKLOG.md:2920`).
- ROTULO-APLICADA-SEM-BATIDA julga aplicação da pergunta (`materializacao.py:948-973`; `BACKLOG.md:2520`). [nao verificado]
- BUG-ORFAO-COM-PAR corrige emissor que deve ler pareamento (`BACKLOG.md:3448`).
- A4-PUSH-E-BOTAO-DA-ESPERA troca mensagem do push e ação de formato (`BACKLOG.md:3485`; `ausencia.py:986`). O mapa de espera já existe (`dia_decidido.py:146-149`). [nao verificado]

**Casos universais e mutantes.**

- 470/480 minutos com E sobrando e marcos acesos, dia cheio. 469/480, furo se restantes premissas satisfazem. Mata limiar `< prev` e erros inclusivo/exclusivo da tolerância (`supra_juiz.py:343-356`; `PROMPTS.md:2868`).
- Turno vivo hoje, sem palavra Em aberto. Turno vencido com ponta faltante, Em aberto com parcial rotulado. Mata derivação `status == aberto` e teto civil indiscriminado (`PROMPTS.md:376-378`; `test_o197_futuro_nao_e_em_aberto.py:319-348`).
- Isento sem batida, sem furo. Isento com turno vencido aberto, fato permanece. Mata supressão geral do isento e interpretação de `sem_certidao` como furo (`test_o197_futuro_nao_e_em_aberto.py:272-318`).
- Ausência esperando documento/decisão, palavra com espera idêntica. O calendário omite `pendente` em `do_dia`, espelho fornece (`calendario.py:834-839`; `espelho.py:317-334`; `dia_decidido.py:474-480`).

**Leis:** L-002 (`LEIS.md:60`), L-020 (:71), L-061 (:97), L-088 (:122), L-099 (:124), L-110 (:138), L-111 (:139), L-124 (:147), L-114 (:159), ADR 0002 D1-D5 (`ADR/0002-celula-e-o-dia.md:8-24`), R3 (`PROMPTS.md:376-378`) e respostas de 24/11 (:2868).

Perguntas de lei substantiva confirmadas sem resposta escrita: **0**. Permanece uma pergunta sem juiz declarado, classificação de batida espúria/cluster (`core/juizes.py:1236-1241`; `RELATO.md:12735`). A tolerância decidida autoriza considerar o dia cheio. Como classificar automaticamente toda sobra desse dia como espúria [nao verificado].

## 19/12 19:18 · sessao 6ec9e920744c · - · - · origem=Ronald (tmux)

**ACHADO confirmado.**

Há seis chamadas diretas de rede em cinco módulos:

- `app/chamados/push_utils.py:40`
- `app/chamados/fcm_utils.py:85`
- `app/ponto/webpush.py:50`
- `app/ponto/management/commands/processar_alertas_turno.py:288`
- `app/ponto/management/commands/processar_alertas_avancados.py:225,260`

Todos os três fluxos registrados permanecem vulneráveis. Também encontrei emissão sob atomic em `ponto/utils.py:9,70,81,149`, holerite `holerite/servicos.py:144-157` e nos caminhos de recusa/aprovação acionados por `ponto/services/veredito_celula.py:259,300,333`.

A porta pós-commit pode eliminar notificações de atos desfeitos, sem migration, para chamadores que dispensam recibo. Há consumidores síncronos do resultado, incluindo `chamados/services/cobranca.py:98-119`, `chamados/views_cobrar.py:44-57,123-141`, `api/views_mensageria.py:508-533` e `holerite/servicos.py:109-133`.

O censo integral de chamadores, classificações, desenho e referências dos testes foi entregue ao agente principal. Incidência em produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 19/12 19:17 · sessao 1a2f61c304d7 · - · - · origem=Ronald (tmux)

**Impacto e divergências**

- A medição de 17/12 está registrada em `app/docs/BACKLOG.md:2186`: 79 dias de 55 pessoas com divergência calendário/PDF, 101 dias de 66 pessoas apresentando aberto e ok simultaneamente. Os IDs específicos dessa medição estão [nao verificado].
- O registro anterior de 24/11 contém 394 divergências D1 e 788 D2, além dos casos de lacuna col94 719/720, col438 659/660, col220 418/420 e col922 474/480. `app/docs/RELATO.md:12735,12741`.
- Ambos os leitores utilizam `autoridade_do_periodo`, apuram candidatos ao aberto e passam por `folha_manda`. Ambos leem as sobras da ata e vetam turnos abertos se o fechamento gravado tem zero. `app/ponto/services/espelho.py:371-404,492-523,1302-1328`, `app/colaboradores/services/calendario.py:434-449,688-694`, `app/relatorios/cartao_pela_celula.py:48-70,393-395,469-472`.
- O calendário entrega turnos com corte `ate=agora`, enquanto o PDF recebe `turnos_do_colab` sem esse corte. O calendário apura até hoje, o PDF até ontem. `app/colaboradores/services/calendario.py:356-361`, `app/ponto/services/espelho.py:393-404,634-637,1295-1302`. Para competência passada, o efeito dessa diferença sobre os 79 dias está [nao verificado].
- O leitor que deixou de migrar para a palavra pendente é o calendário. Ele possui `_aus_map` da cobrança, mas omite `pendente=` ao invocar `do_dia`. O espelho/PDF entrega a ausência em estado `ABERTAS`, e `do_dia` publica a espera preservando o veredito. `app/colaboradores/services/calendario.py:619-623,779,834-839`, `app/ponto/services/espelho.py:329-332,915-918`, `app/ponto/services/dia_decidido.py:474-480`.
- O aberto+ok resulta de autoridades concorrentes. O status lê D4 e a lavra `CelulaDia.status_dia`, enquanto a palavra recebe a lista derivada de furo apurado, turno aberto e saída órfã, descontadas as decisões e o turno vivo. `app/ponto/status_dia.py:282-300`, `app/ponto/services/dia_decidido.py:346-355`, `app/colaboradores/services/calendario.py:834-849`.

**Consulta sugerida, somente leitura**

Executar as funções reais em transação PostgreSQL `REPEATABLE READ, READ ONLY`, mantendo um instante fixo de leitura. Há precedente em `app/chamados/management/commands/medir_passivo_slot_celula.py:184`.

Para cada colaborador do universo de 11/2026, medir por `(pk, data)`:

```python
di, df = janela_fechamento(11, 2026, c.empresa)
cal = contexto_calendario(
    c, {'modo': 'competencia', 'mes': '11', 'ano': '2026'},
    agora=agora)
pdf = _coletar_dados_espelho(c, di, df, agora=agora)
C = {d['data']: d for d in cal['dias']}
P = {d['data']: d for d in pdf['dias']}
for data in C.keys() & P.keys():
    aberto = C[data]['veredito_dia'] == 'em_aberto'
    diferente = aberto != (P[data]['veredito_dia'] == 'em_aberto')
    aberto_ok = aberto and C[data]['status'] == 'ok'
    texto_diferente = C[data]['palavra_dia'] != P[data]['palavra_dia']
```

Referências das funções e chaves reais: `app/ponto/janelas.py:66-69`, `app/colaboradores/services/calendario.py:293-316,840-849`, `app/relatorios/pdf_espelho.py:176-259`, `app/ponto/services/espelho.py:329-334`. Contar pares e pessoas distintas por condição, registrar abstensão e erros separadamente. Proposta não executada [nao verificado].

Campos persistidos úteis para detalhar cada divergência são `CelulaDia.colaborador/data/ata/veredito/status_dia`, `DiaPago.colaborador/data/mes/ano/tipo/versao/furo_apurado` e `FechamentoMensal.colaborador/mes/ano/turnos_abertos`. `app/escala/models.py:1839-1859,1930-1938,1976-1977`, `app/ponto/models.py:320-328,374-376,410-434`. A consulta pelos campos sozinhos só mede aproximação, pois os leitores derivam a lista de datas em memória. `app/ponto/services/dia_decidido.py:346-355`.

**Regra dos dez minutos**

Ainda existe divergência na origem da lavra: `app/ponto/supra_juiz.py:343-356` usa `0 <= real < prev` estrito:

```python
if (dia_encerrado and dia_de_cobranca and 0 <= real < prev
        and not (dia.get('justificado') or sem_ancora or sem_vinculo)
        and insumo.get('trabalha') is not False):
```

A regra registrada considera lacuna de até dez minutos dia cheio. Fixar casos de 0, 1, 6, 10 e 11 minutos, com batida sem par, lâmpadas nominais acesas e dia encerrado. Até 10, sem acusação de FURO_PARCIAL. Em 11, furo com chamado. Mutantes: preservar comparação estrita atual, excluir exatamente 10, dispensar também 11. `app/docs/PROMPTS.md:2868`, `app/docs/CORTES.md:705`, `app/docs/RELATO.md:12722,12735`.

Nenhum arquivo foi alterado.

## 19/12 19:17 · sessao 3d91eb8d0d00 · - · - · origem=Ronald (tmux)

**Achado.** O defeito permanece. O calendário lê o status e o botão pelo D4, mas a palavra continua derivada de `datas_em_aberto`. O espelho/PDF seguem a mesma lista derivada, sem ler D4 na composição do texto. A lei manda substituir essa autoridade. `app/docs/CORTES.md:705`, `app/colaboradores/services/calendario.py:722`, `app/colaboradores/services/calendario.py:834`, `app/ponto/services/espelho.py:329`, `app/ponto/services/espelho.py:1388`.

### Divergências comprováveis

- **Ausência aguardando documento ou decisão.** O calendário omite o parâmetro `pendente` na chamada de `do_dia`, embora já tenha carregado a ausência para cobrança. O espelho puxa essa ausência e passa `pendente`, permitindo que a palavra diferencie quem deve agir. É o leitor que ficou fora dessa migração. `app/colaboradores/services/calendario.py:623`, `app/colaboradores/services/calendario.py:834`, `app/ponto/services/espelho.py:329`, `app/ponto/services/espelho.py:915`, `app/ponto/services/dia_decidido.py:474`.
- **Geometria.** O calendário usa turnos com `ate=agora`, enquanto o espelho consulta `turnos_do_colab` sem esse corte. `app/colaboradores/services/calendario.py:358`, `app/ponto/services/espelho.py:634`.
- **Janela.** O calendário apura até hoje, enquanto o cartão usa período exato até ontem. Para competências passadas idênticas, ambos consultam a mesma contagem mensal gravada. `app/ponto/services/espelho.py:390`, `app/ponto/services/espelho.py:1299`, `app/relatorios/cartao_pela_celula.py:348`.
- **Falta de vários dias.** Ambos repetem os minutos do lançamento inteiro na palavra de cada dia. O caso registrado de 16–19/11 tem 1.920 minutos, quando o rateio diário é 480 minutos. `app/docs/RELATO.md:12825`, `app/ponto/services/dia_decidido.py:543`, `app/ponto/services/dia_decidido.py:615`, `app/folha/export.py:113`.

A distribuição das 79 divergências de 17/12 entre essas causas está [nao verificado]. A regra própria de alimentação dos leitores existe mesmo em períodos passados.

### Leitores

O registro dos nove sítios consta em `app/docs/RELATO.md:12735`. No hash atual:

- `app/api/views.py:1364` copia palavra e veredito publicados pelo espelho.
- `app/ponto/services/espelho.py:301` compõe a palavra e `:1388` aplica a lista derivada.
- `app/ponto/services/dias_em_aberto.py:115` conta o passivo a partir do PDF.
- `app/relatorios/cartao_pela_celula.py:469` escreve a lista e sua contagem.
- `app/relatorios/pdf_espelho.py:490` lê a contagem do topo, `:641` lê a palavra da linha.
- `app/relatorios/furos.py:164` lê status irregular do D4 e `:188` declara que não perguntou a palavra. Esse leitor continua explicitamente sem migração da palavra.
- `app/relatorios/management/commands/diff_pdf_x_espelho.py:80` compara somente cardinalidade das listas, podendo perder a substituição de uma data por outra.

Além deles, o calendário compõe sua própria entrada para `do_dia`, `app/colaboradores/services/calendario.py:834`, e publica o botão por `:900`. A tarefa do dia lê a porta plural da oferta, `app/chamados/services/tarefa_do_dia.py:760`. O placar da folha agrega a contagem, `app/folha/porta_export.py:647`.

**Teste prioritário.** Estender os casos A4 dos dois estados de espera ao calendário e PDF, assertando a frase inteira, com mutantes que omitem `pendente`, trocam as duas esperas ou copiam o texto da fonte. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:35`, `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:36`, `app/docs/PROMPTS.md:2948`.

A4-PUSH-E-BOTAO-DA-ESPERA é fila de frase do push e formato do lote. O ajuste da entrada `pendente` consome `ABERTAS` e `ESPERA`, já existentes. `app/docs/BACKLOG.md:3485`, `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146`.

## 19/12 19:17 · sessao e1351bd3fc59 · - · - · origem=Ronald (tmux)

**PORTA-CONFERE-TRAVA-C3 — achado confirmado.**

1. **Já faz?** O defeito permanece. `RecusaDaPorta` deriva de `ValueError` (`app/chamados/models.py:1936`). A guarda da porta levanta essa exceção quando `_pend` contém resposta sem veredito (`:2274-2286`). A guarda roda antes da trava (`:2304`) e novamente sob ela (`:2338`). O laço de `encerrar` espera retorno booleano, mas a exceção interrompe as disputas seguintes e a criação da pauta (`app/chamados/services/competencia_trancada.py:221-237`).
2. **Quanto afeta?** A incidência histórica é [nao verificado]. O contorno do fechamento registra o erro em logger e contador em memória (`app/ponto/services/fechamento.py:1794-1799`, `app/core/observ.py:52-93`). Para medir a exposição presente, consultar períodos com `PeriodoFechado.objects.filter(reaberto_em__isnull=True)` e executar `medir(empresa_id, mes, ano)` para cada período. Contar `r['disputas']`, `r['decidir_pelo_dp']` e, nas disputas candidatas, as respostas em `d.respostas_sem_veredito(ignorar_tranca=True)` (`app/ponto/models.py:956-982`, `app/chamados/services/competencia_trancada.py:66-186`, `app/chamados/models.py:2082-2135`). Cruzar a existência de pautas por `ancora_tipo='competencia'`, `ancora_id=f'{empresa_id}:{ano}-{mes:02}'`, `texto__startswith='[TRANCA]'` (`app/pautas/models.py:83-96`, `app/chamados/services/competencia_trancada.py:241-254`). Executar em transação de leitura e verificar previamente a existência do usuário `sistema`, pois o auxiliar usa `get_or_create` (`app/core/utils.py:6-17`).
3. **Cabe na origem?** Sim. A origem é a guarda da porta. Quando `_pend` estiver preenchido e `motivo_pedido == self.FECHOU_COMPETENCIA_TRANCADA`, retornar `[], None, instante_efetivo`, usando o caminho de recusa existente (`app/chamados/models.py:2279-2294,2304-2307,2338-2341`). Preservar a exceção das demais modalidades, conforme o teste de fechamento administrativo (`app/chamados/tests/test_f5_contrato_v1_guarda_sob_trava.py:173-218`).
4. **Depende de juiz em obra?** A alteração proposta opera sobre o resultado já calculado pelo juiz da resposta. C6, C7, C20 e C21 continuam com seus endereços registrados em `app/core/juizes.py:300-315`. A fatia própria está registrada em `app/docs/BACKLOG.md:2140`.

### Produtor real

Uma disputa contém uma pergunta da competência A e uma resposta sem julgamento da competência B, ambas trancadas. A resposta existe, mas a tranca de B a exclui da guarda (`app/chamados/models.py:2127-2135`, `app/chamados/juizes.py:1092-1113`).

Entre a primeira guarda e a aquisição da trava, o [nome] reabre B pela rota real `app/ponto/views.py:1543-1570`, que chama `app/ponto/services/fechamento.py:1803-1819` e grava `reaberto_em`. A autorização referente à competência A continua válida (`app/chamados/models.py:2252-2254`). A nova leitura sob a trava encontra a resposta da irmã. O memo da tranca é renovado pela estampa de aquisição (`app/chamados/juizes.py:1269-1292`).

A resposta original é produzida pela API (`app/api/views.py:2540-2585`), que entra no escritor canônico (`app/chamados/services/disputa_emissao.py:1636-1740`). Outra forma de reaparecimento é o toque humano **Cobrar este dia**, cuja trilha nasce antes do cartório (`app/chamados/services/cobrar_dia.py:32-45`) e é lida pelo juiz (`app/chamados/juizes.py:1210-1221,1378-1458`).

### Testes e mutantes propostos [nao verificado]

- Interpor a reabertura real da competência irmã antes da aquisição da trava de D1. Resultado esperado: D1 fica aberta, sua resposta intacta, D2 fecha e conta, a pauta prevista nasce. Pega o `raise` atual, a perda da guarda sob a trava e o fecho indevido. Aproveitar `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:28-45`, `app/chamados/tests/test_porta_confere_trava_c2d.py:123-133` e `app/chamados/tests/test_competencia_trancada.py:140-162`.
- Controle sem mudança concorrente: fecha e conta (`app/chamados/tests/test_porta_confere_trava_c2d.py:91-94`). Pega recusa incondicional.
- Resposta concorrente na modalidade administrativa continua causando recusa explicada. Pega a transformação indiscriminada das exceções em `False` (`app/chamados/tests/test_f5_contrato_v1_guarda_sob_trava.py:200-218`).
- Recusa barata e recusa sob a trava da modalidade competência retornam `False` e `RECUSA_COMPETENCIA`, exercitando a mesma guarda (`app/chamados/models.py:2304-2307,2338-2341`).

Nenhum campo persistente precisa mudar. `recusa_do_fechamento` é atributo em memória da porta (`app/chamados/models.py:2027-2036`). O escritor do estado do fechamento continua no mesmo `save` (`:2390-2402`).

Leis aplicáveis: L-001, L-002, L-003 e L-007 (`app/docs/LEIS.md:59-65`), L-051 (`:94`), L-130 (`:153`), C7 (`app/docs/CORTES.md:478`), C20 (`:570`), decisão específica de recusa sem `except` (`app/docs/RELATO.md:12328`, `app/docs/BACKLOG.md:2140`). Perguntas de lei em aberto para essa cura: **0**.

Trecho indispensável para o construtor (`app/chamados/models.py:2274-2280`):

```python
_pend = self.respostas_sem_veredito(perguntas=perguntas, **corte)
if alvo is not None:
    _pend = [q for q in _pend if q.pk in alvo]
if _pend:
    raise RecusaDaPorta(
```

Inserir a recusa específica de competência antes desse `raise`, seguindo o retorno já consumido em `app/chamados/models.py:2338-2341`:

```python
vivas, motivo, instante_efetivo = _guardas(relogio_do_fecho)
if motivo is None:
    self.recusa_do_fechamento = self.RECUSA_COMPETENCIA
    return False
```

Leitura concluída. Testes executados e valores de produção [nao verificado]. [nao verificado]

## 19/12 19:16 · sessao 657b9160ec87 · - · - · origem=Ronald (tmux)

### Leis que respondem

- L-001: curar na origem. `app/docs/LEIS.md:59`.
- L-002: consultar a autoridade existente. `app/docs/LEIS.md:60`.
- L-051: nenhuma pergunta nova recebe via `competencia_trancada`. `app/docs/LEIS.md:94`.
- L-099: defeito estrutural é do sistema. `app/docs/LEIS.md:124`.
- L-110: escrever casos com resultados previstos pela regra. `app/docs/LEIS.md:138`.
- L-123: curar a classe pelo padrão declarado. `app/docs/LEIS.md:146`.
- L-130: resposta válida exige instante e texto. `app/docs/LEIS.md:153`.
- C7: disputa fecha quando C6 está vazio e nenhuma resposta aguarda veredito. `app/chamados/models.py:2151-2152`.
- E1-ORDEM-POR-TRANSACAO: trava do colaborador precede escrita de disputa, chamado e pergunta. `app/chamados/services/trava_do_colaborador.py:92-108`.

**Perguntas de lei pendentes: 0** no recorte temporal e da recusa C3. O aval já determina C3 sem `except`. `app/docs/BACKLOG.md:2140`; `app/docs/PROMPTS.md:3062`.

### Dependências

- Push: corrigir a ordem do envio na origem independe de juiz novo. A4 muda a frase na origem, `app/docs/BACKLOG.md:3485`.
- C3: reutilizar C7 e C20, sem mudar seu predicado. `app/chamados/models.py:2114-2146`; `app/chamados/juizes.py:1092-1112`.
- COMPETENCIA-PAGA-UM-JUIZ trata outra pergunta. Trancada é `PeriodoFechado` sem reabertura, paga é outro marco. `app/ponto/services/fechamento.py:1835-1851`; `app/docs/BACKLOG.md:2546`.
- A vitalidade consome a célula e o fato do marco. Mudanças a montante influenciam seus resultados, mas a cura C3 não demanda reimplementar essas autoridades. `app/chamados/juizes.py:1595-1675`.
- ROTULO-APLICADA altera testemunha do carimbo de materialização. C3 consulta o carimbo existente pela leitura composta. `app/docs/BACKLOG.md:2520`; `app/chamados/services/materializacao.py:948-976`; `app/chamados/models.py:2127-2134`.

### Ressalva de desenho

`on_commit` elimina o envio associado a um rollback, conforme a semântica documentada em `app/chamados/services/trava_do_colaborador.py:33-39`. Entretanto, a fatia registrada expressamente pede migration, e o padrão Transactional Outbox prevê evento durável e consumidor idempotente. `app/docs/BACKLOG.md:2248`; `app/docs/PLANO-PADROES.md:10,15-21`; `app/docs/CORTES.md:557`.

O carimbo de escalonamento DP tem semântica de recibo, exigindo que o envio preceda a gravação. `app/chamados/models.py:649-653`; `app/ponto/management/commands/escalonar_chamados_supervisao.py:99-141`. O `push_dp` atualmente descarta os resultados individuais, `app/chamados/push_utils.py:64-86`. A mudança para envio assíncrono deve preservar essa relação.

## 19/12 19:15 · sessao 224fa6d3d3a0 · BO-ROTULO-FILA-DO-VERIF-C6 · construtor · origem=Code

RESUMO: achado 4 | proximo: Code executar RED-CERTO e homologar a suite | onde: app/chamados/tests/test_saida_noturna_c45_sem_banco.py:335

## Entrega

Diff entregue na cópia em dois arquivos.

- [views.py](/home/ronald/wt-codex-bo-rotulo-fila-do-verif-c6-190800/app/chamados/views.py:1436) — cinco inserções e uma remoção.
- [test_reabrir_recusado_nao_mostra_o_fio.py](/home/ronald/wt-codex-bo-rotulo-fila-do-verif-c6-190800/app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:1) — novo teste com 215 linhas. [nao verificado]

## Decisões

- **D1.** `_is_gestor` exigido antes da busca do chamado, com a recusa e o destino solicitados. `app/chamados/views.py:1436-1441`.
- **D2.** Preservada a guarda contextual, usando `resposta_acao` na recusa de permissão. As recusas operacionais continuam por `_responder`. `app/chamados/views.py:1443-1466`.
- **D3.** Reutilizados os juízes existentes. `app/chamados/utils.py:52-72`, `app/chamados/views.py:1436,1452-1456`.
- **D4.** Os oito casos foram escritos para HX e nativo, incluindo formulário válido, fotografia dos registros, verificação dos textos sigilosos, reabertura autorizada e inexistência do chamado. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:29-215`. Resultado funcional [nao verificado].

## D5. Testes existentes afetados [nao verificado]

Quatro falhas previstas por leitura:

| Teste | Motivo | [nao verificado]
|---|---|
| `test_saida_noturna_c45_sem_banco.py:446` | Espera sucesso na linha 455. O ambiente sintético não fornece `_is_gestor` (linha 335). |
| `test_saida_noturna_c45_sem_banco.py:498` | Espera sucesso na linha 508, com o mesmo ambiente sintético. |
| `test_saida_noturna_c45_sem_banco.py:430` | Chama a porta na linha 438, com o mesmo ambiente sintético. |
| `test_f5_v5_guarda_sob_trava.py:53` | A fixture cria usuário comum (`cortes_f2_f9_apoio.py:63`), eleva somente `is_superuser` (linha 56) e espera alcançar a trava (linha 69). |

Todos os caminhos da tabela ficam sob `app/chamados/tests/`. Falhas em execução [nao verificado]. Os testes existentes permanecem intactos. [nao verificado]

## Mutantes

Os três passaram individualmente em `git apply --check --recount --unidiff-zero`. Sua morte em execução depende da homologação pelo Code.

### M1 — remover a guarda `_is_gestor`

RED esperado nos testes HX e nativo, pois o colaborador sem departamento passa pelo juiz contextual e apresenta formulário válido. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:44-51,106-124,188-202`.

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1436,3 +1435,0 @@
-    if not _is_gestor(request.user):
-        return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                             redirect_url=reverse('chamados:meu_atendimento'))
```

### M2 — voltar a entregar o fio na recusa contextual

RED esperado no subcaso gestor de outra área sem `gerir_chamados`, em ambos os envelopes. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:126-133,188-202`.

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1455,2 +1455,1 @@
-            return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                                 redirect_url=reverse('chamados:meu_atendimento'))
+            return _responder('erro', 'Sem permissao para reabrir.')
```

### M3 — buscar o chamado antes da guarda

RED esperado em `test_chamado_inexistente_e_existente_tem_mesma_recusa`, pelo 404 antecipado. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:204-215`.

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1436,6 +1436,6 @@
-    if not _is_gestor(request.user):
-        return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                             redirect_url=reverse('chamados:meu_atendimento'))
     if request.method != 'POST':
         return redirect('chamados:detalhe_local', chamado_id=chamado_id)
     chamado = get_object_or_404(ChamadoColaborador, pk=chamado_id)
+    if not _is_gestor(request.user):
+        return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
+                             redirect_url=reverse('chamados:meu_atendimento'))
```

## Verificação

- `python3 -m py_compile` dos dois arquivos retornou **0**, com cache temporário removido.
- `git diff --check` sem apontamentos.
- Suíte, RED e execução dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 19/12 19:08 · sessao c95c4d7825ed · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar R18 e certificar RED/mutantes | onde: bin/tests/test_suite_impacto_host_mundo.sh:38

Cura construída nos nove arquivos autorizados. O [r.md](/tmp/tmp.wYbvKGsP2S/r.md) contém o relato completo e os 13 mutantes.

## Decisões

- **D1** — Verde condicionado à declaração final da porta. R11 cobre TERM nas quatro portas e R12 cobre as saídas legítimas, inclusive a consulta `--quem` sob a subporta da suite. `bin/registro_job.py:728`, `bin/tests/test_registro_job.sh:420`, `bin/tests/test_registro_job.sh:432`.
- **D2** — Falha de anotação conserva o bruto nulo. `bin/registro_job.py:351`, `bin/tests/test_registro_job.sh:479`.
- **D3** — ACORDA verifica a importação e, diante da falha, executa diretamente o lançador. `bin/acorda.py:202`, `bin/tests/test_registro_job.sh:496`.
- **D4** — Abertura perdida acrescenta uma linha e entra na medida de DESCOBERTO. `bin/registro_job.py:74`, `bin/registro_job.py:662`, `bin/tests/test_registro_job.sh:535`.
- **D5** — Cobertura individual por tentativa e janela temporal da etapa. A última linha do lançador tem limite superior aberto. `bin/registro_job.py:536`, `bin/registro_job.py:587`, `bin/tests/test_registro_job.sh:552`.
- **D6** — Obra do pai transmitida por `REGISTRO_JOB_OBRA`, preservando `CODEX_OBRA`. `bin/volta_intermediaria.sh:42`, `bin/suite_impacto_host.sh:26`, `bin/tests/test_registro_job.sh:587`.
- **D7** — Prova de montagem condiciona as exigências do registro à presença do módulo. `bin/tests/test_suite_impacto_host_mundo.sh:113`, `bin/tests/test_registro_job.sh:606`.
- **D8** — Cópia dos módulos por `BIN.glob('*.py')`. A expressão da JUIZ-FECHADA encontrou conjunto vazio nos três selos alterados. `bin/tests/test_suite_impacto.py:118`, `bin/codex_pergunta.sh:344`.
- **D9** — Recuperação, prazo e campos de recursos preservados. `bin/registro_job.py:38`, `bin/registro_job.py:269`, `bin/registro_job.py:365`.
- **D10** — R11–R18 acrescentados, preservando R1–R10. `bin/tests/test_registro_job.sh:617`.

## Prova local

- `bash -n`, `py_compile` e `git diff --check` concluídos com rc 0. [nao verificado pelo Code]
- R1–R17 passaram no selo `test_registro_job.sh`. R16 passou também isoladamente após o ajuste da última linha. `bin/tests/test_registro_job.sh:552`.
- R18 bloqueado pelo sistema de arquivos somente para leitura ao criar `/tmp/selos-worktree.XXXXXX`. A montagem permanece por verificar. `bin/tests/test_suite_impacto_host_mundo.sh:38`.

## Mutantes

Todos os blocos abaixo passaram por `git apply --check --recount --unidiff-zero`. A execução e certificação dos mutantes cabem ao Code. [nao verificado]

**R11 — Suite.** Declaração incondicional permite o falso verde após TERM. `bin/suite.sh:45`.

```diff
--- a/bin/suite.sh
+++ b/bin/suite.sh
@@ -45 +45 @@
-    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" "${_JOB_DECISAO[@]}" \
+    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" --decidido \
```

**R11 — Volta.** Declaração incondicional. `bin/volta_intermediaria.sh:22`.

```diff
--- a/bin/volta_intermediaria.sh
+++ b/bin/volta_intermediaria.sh
@@ -22 +22 @@
-    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" "${_JOB_DECISAO[@]}" \
+    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" --decidido \
```

**R11 — Host.** Declaração incondicional. `bin/suite_impacto_host.sh:21`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -21 +21 @@
-    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" "${_JOB_DECISAO[@]}" \
+    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" --decidido \
```

**R11 — Sombra.** Declaração incondicional. `bin/sombra.sh:71`.

```diff
--- a/bin/sombra.sh
+++ b/bin/sombra.sh
@@ -71 +71 @@
-    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" "${_JOB_DECISAO[@]}" \
+    python3 -B "$_JOB_MOD" fecha --id "$_JOB_ID" --pid "$$" --rc "$rc" --decidido \
```

**R12.** Retira a declaração do seco legítimo. `bin/suite.sh:396`.

```diff
--- a/bin/suite.sh
+++ b/bin/suite.sh
@@ -396 +395,0 @@
-  _JOB_DECISAO=(--decidido)
```

**R13.** Restaura o preenchimento do bruto pelo rc traduzido. `bin/registro_job.py:351`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -351 +351 @@
-            rc_executor = dados.get('rc_executor')
+            rc_executor = dados.get('rc_executor', rc_job)
```

**R14.** Seleciona o intermediário pela existência do arquivo. `bin/acorda.py:202`.

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -201,9 +201 @@
-    try:
-        spec = importlib.util.spec_from_file_location('registro_job', modulo)
-        registro = importlib.util.module_from_spec(spec)
-        spec.loader.exec_module(registro)
-        if not callable(registro.main):
-            raise ValueError('modulo sem porta')
-    except (Exception, SystemExit):
-        print('registro_job: modulo indisponivel', file=sys.stderr)
-    else:
+    if modulo.is_file():
@@ -213,0 +206,2 @@
+    else:
+        print('registro_job: modulo indisponivel', file=sys.stderr)
```

**R15 — Porta.** Elimina a linha de abertura perdida. `bin/registro_job.py:403`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -403 +403 @@
-        _abertura_perdida(raiz, obra, tipo, erro)
+        avisa(erro)
```

**R15 — Executor.** Elimina a linha de reserva perdida. `bin/registro_job.py:436`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -436 +436 @@
-        _abertura_perdida(raiz, obra, tipo, erro)
+        avisa(erro)
```

**R16 — Disparo.** Restaura a reutilização do registro anterior. `bin/registro_job.py:587`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -587,9 +587,3 @@
-            candidatos = sorted(j['reservado_em'] for j in registros if j.get('insumo') == lanca)
-            i = 0
-            for k, (instante, n) in enumerate(linhas):
-                limite = linhas[k + 1][0] + 1 if k + 1 < len(linhas) else float('inf')
-                while i < len(candidatos) and candidatos[i] < instante:
-                    i += 1
-                if i < len(candidatos) and candidatos[i] <= limite:
-                    i += 1
-                else:
+            for instante, n in linhas:
+                if not any(j.get('insumo') == lanca and j['reservado_em'] <= instante + 1
+                           for j in registros):
```

**R16 — Etapa.** Elimina a janela temporal da cobertura. `bin/registro_job.py:537`.

```diff
--- a/bin/registro_job.py
+++ b/bin/registro_job.py
@@ -537 +537 @@
-        return any(durante(j, instante) and any(
+        return any(any(
```

**R17.** Restaura a obra do ambiente original no filho. `bin/suite_impacto_host.sh:26`.

```diff
--- a/bin/suite_impacto_host.sh
+++ b/bin/suite_impacto_host.sh
@@ -26 +26 @@
-_JOB_OBRA="${REGISTRO_JOB_OBRA:-${CODEX_OBRA:-avulsa}}"
+_JOB_OBRA="${CODEX_OBRA:-avulsa}"
```

**R18.** Torna obrigatória a cópia do módulo na candidata antiga. `bin/tests/test_suite_impacto_host_mundo.sh:113`.

```diff
--- a/bin/tests/test_suite_impacto_host_mundo.sh
+++ b/bin/tests/test_suite_impacto_host_mundo.sh
@@ -113,4 +113,2 @@
-    if [[ -e $registro_job || -L $registro_job ]]; then
-        cp -- "$registro_job" "$dir/registro_job.py" || exit 1
-        tem_registro=1
-    fi
+    cp -- "$registro_job" "$dir/registro_job.py" || exit 1
+    tem_registro=1
```

**Pendente:** execução de R18, certificação RED-CERTO pelo Code e verificação pelo opus. [nao verificado]

## 19/12 19:05 · sessao 300d7995536b · BO-ROTULO-FILA-DO-VERIF-C6 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, M1, M2 e suite | onde: app/chamados/views.py:1453

Construção entregue, com sintaxe conferida. Execução dos testes e morte dos mutantes [nao verificado]. [nao verificado]

[Diff completo da cura e dos testes](/tmp/tmp.p26vB4Ods3/cura.diff) [nao verificado]

## Decisões

- **D1.** A recusa utiliza `resposta_acao`, com a frase original, HTTP 204 e toast em HTMX. `app/chamados/views.py:1453`, `app/core/respostas.py:167`.
- **D2.** O destino nativo é Meu Atendimento. O detalhe alheio devolveria 404. Meu Atendimento busca o colaborador da sessão e encaminha usuários sem vínculo ao dashboard. `app/chamados/views.py:397-400,594-603,1454`.
- **D3.** A guarda antecede a busca da disputa. As demais recusas conservam `_responder`. `app/chamados/views.py:1441-1464`.
- **D4.** Preservados `tem_acao` e `pode_agir_chamado`. Juízes novos = 0. `app/chamados/views.py:1450-1452`.
- **D5.** Cobertos os cinco cenários pedidos, incluindo textos exclusivos, fotografia da disputa, perguntas e decisões, formulário completo e incompleto. `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:18-141`.

## D6 — Censo de leitores

Na leitura estática, não encontrei outra view com retorno de fio, pergunta ou resposta de terceiro sem guarda.

| Leitor | Quem alcança |
|---|---|
| Fio e modal | Gestores. `app/chamados/views.py:697,907` |
| Detalhe e cartões de perguntas | Titular ou gestor no detalhe, gestor nos atos sobre perguntas. `app/chamados/views.py:397,516,539,557` |
| Mensagem rápida e arquivo geral | Quem tem `gerir_chamados`. `app/chamados/views.py:1002`, `app/chamados/views_arquivar.py:170` |
| Disputas administrativas | Administrador. `app/chamados/views_disputa_admin.py:38,56,64` |
| Prévia de validação em lote | Gestor autorizado na área. `app/chamados/views_cobrar.py:356-386` |

**Limite preservado por D4.** O juiz existente permite agir a usuários sem departamento declarado. A fixture de recusa usa um colaborador vinculado ao Financeiro, sem permissões de ação, para exercitar a recusa efetiva. `app/chamados/utils.py:59-72`, `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:32-49`.

## Mutantes

### M1 — Restaurar o envelope que expõe o fio

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1453,2 +1453,1 @@
-            return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                                 redirect_url=reverse('chamados:meu_atendimento'))
+            return _responder('erro', 'Sem permissao para reabrir.')
```

RED esperado:

- HTMX recebe 200 com o modal, em vez de 204.
- POST nativo volta ao detalhe alheio, que responde 404.

Testes correspondentes em `app/chamados/tests/test_reabrir_recusado_nao_mostra_o_fio.py:62,94`.

### M2 — Remover integralmente a guarda

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1450,5 +1449,0 @@
-    from colaboradores.mixins import tem_acao
-    if not tem_acao(request.user, 'gerir_chamados'):  # J3 classe-2 20/07
-        if not pode_agir_chamado(request.user, chamado):
-            return resposta_acao(request, tipo='erro', msg='Sem permissao para reabrir.',
-                                 redirect_url=reverse('chamados:meu_atendimento'))
```

RED esperado nos mesmos dois testes. Com anúncio incompleto, a requisição alcança a recusa de formulário, que renderiza o fio em HTMX e redireciona ao detalhe no POST nativo. `app/chamados/views.py:1441-1448,1462-1464`.

## Conferências executadas

- `python3 -m py_compile` dos dois arquivos, rc 0.
- `git apply --check --recount --unidiff-zero` para ambos os mutantes, rc 0.
- Alterações restritas aos dois arquivos autorizados.

Suite, RED efetivo e certificação dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

_5212 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
