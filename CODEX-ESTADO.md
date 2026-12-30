# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 17:15** · publicado em **30/12/2026 17:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 17:15 · sessao a937f5833727 · ESPERA-O-ATESTADO · leitura · origem=Code

RESUMO: achado | cabe sim | proximo: RED e conferencia da gaveta em obra | onde: app/chamados/services/tarefa_do_dia.py:839

## 1. Caso de origem

- A resposta Atestado materializa uma ausência pela porta existente. Sem comprovante, ela nasce aguardando documento, com prazo (`app/chamados/services/materializacao.py:1142`, `app/ponto/services/ausencia.py:1112`).
- A carga expande a ausência pelos dias cobertos e entrega o próprio objeto ao juiz (`app/ponto/turnos.py:2906`, `app/ponto/turnos.py:3426`).
- O juiz encontra os marcos vencidos sem batida, escreve `ausencia_aguarda_documento` e oferece `entregar_documento/colaborador` (`tarefa_do_dia.py:328-333`).
- **O dono se perde nas linhas 839-841**, onde somente `RESPONDER` com pergunta pendente no aplicativo dá dono ao colaborador.
- Sem outro dono, sai `fio='nada'`, `rota=None` e a porta publicada é `None` (`tarefa_do_dia.py:862`, `tarefa_do_dia.py:869`, `tarefa_do_dia.py:1234`). [nao verificado]
- A Folha traduz esse fio para `sem_acao_disponivel` (`app/folha/retrato_folha.py:224-234`).

## 2. Regra literal proposta

Em `app/chamados/services/tarefa_do_dia.py:333`, acrescentar ao ramo que já pede o documento:

```python
if aus.prazo_documento:
    linha['prazo_documento'] = aus.prazo_documento
```

Imediatamente antes do último `return tarefa`, na linha 810, depois do Resolver dia e da ação do DP:

```python
prazo = next((i['prazo_documento'] for i in tarefa['instancias']
              if i.get('prazo_documento')), None)
if tarefa['fio'] == 'nada' and prazo:
    from chamados.veredito_lavrado import _hoje
    if prazo >= _hoje(self.agora):
        responde = any(p.pk in self._pendentes_app
                       for p in self._perg.get((cid, dia), ()))
        return dict(tarefa, fio='colab', rota='porta_app',
                    prazo_documento=None if responde else prazo)
```

- `_hoje(self.agora)` usa o dia civil local do instante recebido. O próprio dia do vencimento ainda vale (`app/chamados/veredito_lavrado.py:95-104`, `app/ponto/services/ausencia.py:1455-1457`).
- Em `porta_da_tarefa`, linha 1236, transportar o prazo quando presente. Conservar `acao=None`, fila vazia e os verbos existentes. Assim não nasce botão administrativo (`app/folha/portas_retencao.py:391`).
- A nova exceção é o corte literal do aval. A precedência anterior continua regida pela L-129 e pela escada publicada (`app/docs/LEIS.md:151`, `app/docs/CORTES.md:841`).

## 3. O prazo viaja

| Etapa | Campo e sítio |
|---|---|
| Ausência | `prazo_documento`, DateField opcional. `app/ponto/models.py:792` |
| Juiz | `instancias[].prazo_documento` → `tarefa['prazo_documento']`. `tarefa_do_dia.py:333,810` |
| Porta | `porta['prazo_documento']`. `tarefa_do_dia.py:1236` |
| Publicação | `_acao_publicada` converte para ISO, dentro de `registro['acao']`. `app/folha/portas_retencao.py:149,405` |
| Lote | `tarefas_retencao[].acao.prazo_documento`. `app/folha/fora_da_folha.py:264-293` |
| Foto | `montar_linhas` guarda `tarefas_retencao` no JSON. `app/folha/retrato_folha.py:1448-1470`, `app/folha/models.py:455` |
| Gravação | `update_or_create` da foto. `app/folha/management/commands/lavrar_retrato_folha.py:76` |
| Gaveta | `linha_do_colab`, `portas_e_dias_da_linha`, `o_que_fazer`. `app/colaboradores/views.py:1234-1245` |

Foto antiga sem prazo conserva o dono e os textos que tinha. No caso de origem, continua Sem ação disponível/Sem porta até a nova lavra (`retrato_folha.py:225,240,587-608`).

## 4. Onde entra a frase

Centralizar `Espera o documento ate DD/MM` na função existente `texto_das_portas_gravadas`, lendo o prazo ISO opcional (`app/folha/portas_retencao.py:477-480`).

| Local atual | Alteração proposta |
|---|---|
| Responsável da linha da Folha | `_rotulo_do_dono_publicado` inclui a frase mesmo com dono único. `retrato_folha.py:640-645,1056-1059` |
| Sem porta por dia | A apresentação passa a ler a publicação nova. `retrato_folha.py:603,1209-1214` |
| Responder no app, foto | Usar a frase quando houver prazo publicado. `retrato_folha.py:606` | [nao verificado]
| Responder no app, consulta vigente | Manter Responder no app quando a porta vigente for uma pergunta. `retrato_folha.py:1228-1242` |
| O que destrava, gaveta | Liberar os rótulos diários também para dono único com prazo; reaproveitar a composição existente. `retrato_folha.py:587,1293-1320` |
| O que segura, consulta individual | Usar o texto do prazo antes do `DESTRAVA` genérico. `fora_da_folha.py:358-364` |

Os textos genéricos de `DESTRAVA` continuam atendendo os demais casos (`fora_da_folha.py:47-57`). O HTML já imprime o responsável recebido (`app/templates/folha/_gestao_lista.html:38`).

## 5. Leitores e contadores

| Leitor | Efeito |
|---|---|
| Folha | `dias_por_fio`: nada −6, colab +6 no recorte correspondente. `fora_da_folha.py:264-297` |
| Cartório do Retrato | Passa a gravar o fio colab. `retrato_folha.py:1444-1470` |
| Barra, PDF e Raio-X | Herdam a classificação e o rótulo. Contam pessoas, conforme os demais dias de cada pessoa. `retrato_folha.py:640-682,964-1030` |
| Vigia do fio | Aumenta `fio_vivo`, reduz os baldes anteriores sem porta. `app/chamados/services/vigia_fio.py:391-419` |
| Vigia de alcance | Aumenta `alcance_porta_app`; o alcance do admin permanece. `vigia_fio.py:644-665` |
| Furo sem canal | Aumenta `com_porta_app`, reduz `total` sem canal. `app/chamados/services/furo_sem_canal.py:98-118` |
| Retido calado | Pode reduzir `calados` ou `roteados` por pessoa, depois da foto. `app/folha/vigia_retido_calado.py:73-97` |
| Pauta dos discordantes e beco C11 | Excluem esses dias caso estejam em seus respectivos universos. `app/ponto/services/pautas_dos_discordantes.py:87-96`, `app/escala/services/cadastro_realidade.py:552-559` |
| Gestão de campo | Lê exigências por pergunta e verbo. Sem alteração. `app/core/views_gestao_campo.py:88-105,187-203` |
| Aplicativo | Lê exigências por pergunta. Sem alteração. `app/api/views.py:2511-2526` |
| Calendário | Lê instâncias e ações de validação. Sem alteração. `app/colaboradores/services/calendario.py:150-170,272-275` |
| Fila | Lê perguntas vivas e verbos existentes. Sem alteração. `app/chamados/juizes.py:2870-2886`, `app/chamados/services/verbos.py:30-62` |
| Cartório de ponto e backfill | O primeiro julga a célula; o segundo lê ações por instância. Nenhum ganha ação nova. `app/chamados/management/commands/backfill_fio_morto_e4b.py:86-118` |

As mudanças de classificação são desejadas pelo aval. O total de bloqueados, os dias retidos e as contas permanecem pelo universo existente (`retrato_folha.py:151-159`, `fora_da_folha.py:122-139`). Os números absolutos dos vigias e da barra de pessoas são [nao verificado].

## 6. Cobrar todos

A cobrança parte dos chamados vivos com verbo `cobrar`, dependente de pergunta sem resposta. A confirmação recalcula o verbo e revalida sob trava (`app/chamados/catalogo/natureza.py:43-73`, `app/chamados/views_cobrar.py:67-92,173-183`).

A mudança proposta publica o dono do dia e preserva os créditos, os verbos e as perguntas. Esses seis dias continuam fora de Cobrar todos. A existência de cobrança independente para a mesma pessoa é [nao verificado].

## 7. Nada se perde

- **Resolver dia**, inclusive em competência encerrada quando já oferecido. Continua antes da nova regra (`tarefa_do_dia.py:783-810`).
- **Competência trancada.** Continua saindo antes do exame da ausência (`tarefa_do_dia.py:239-247`).
- **Admin ou outra resposta.** As rotas existentes continuam ganhando antes do último degrau (`tarefa_do_dia.py:839-863,801-809`).
- **Documento enviado.** O envio transfere a ausência para `aguardando_decisao` no mesmo ato, e o juiz oferece decidir ao admin (`app/ponto/services/ausencia.py:1217-1241`, `tarefa_do_dia.py:335-336`).
- **Sem prazo ou vencido.** Permanece como hoje. A rotina das 08:41 encaminha o vencido ao DP (`app/ponto/services/ausencia.py:1452-1471`, `app/config/crons.py:791`).
- **Atestado de vários dias.** A pendência do aplicativo é consultada pela chave do próprio dia. A frase de espera não invade o dia com pergunta aberta (`tarefa_do_dia.py:750,695-709`).
- **Dia sem trabalho.** Não gera a ação de entregar documento (`tarefa_do_dia.py:307-316`).
- A variante `absorcao_aguarda_documento` existe separadamente. A proposta se limita à razão indicada no aval, `ausencia_aguarda_documento` (`tarefa_do_dia.py:201-202,331-333`). Seu alcance com prazo não consta da sonda [nao verificado].

## 8. Sonda de 30/12

Os seis dias abaixo mudam de nada para colab, pela regra proposta em `tarefa_do_dia.py:810`. Fonte: registros D do anexo.

| Pessoa | Dia | Competência | Prazo |
|---|---|---|---|
| col304 | 21/12/2026 | 01/2027 | 05/01 |
| col304 | 22/12/2026 | 01/2027 | 05/01 |
| col304 | 23/12/2026 | 01/2027 | 05/01 |
| col304 | 24/12/2026 | 01/2027 | 05/01 |
| col1012 | 27/12/2026 | 01/2027 | 04/01 |
| col327 | 30/12/2026 | 01/2027 | 06/01 |

**Confere com o aval. 6 dias, 3 pessoas.** Dos sete dias sem responsável enumerados, sobra um, col284 em 29/12/2026, competência 01/2027, cuja razão é `dia_sem_trabalho` (`tarefa_do_dia.py:307-316`).

Os sete dias com dono admin permanecem. A sonda informa 22 aguardando documento, mas enumera 14 colab-dias. O restante do universo é [nao verificado]. A barra da Folha ainda possui o balde Hoje, quando todos os dias sem fio são de hoje em diante (`retrato_folha.py:531-538`).

## 9. Juiz em obra

- E3-MORRE e E3-RESTO-R2 estão fechadas (`app/docs/BACKLOG.md:760,780`).
- ARQUIVO-DO-MES-DEVOLVE-UM-NO-CALENDARIO está aberta e cita precisamente o ramo da tranca do juiz. Espera o arquivo por mês (`app/docs/BACKLOG.md:3029`). Alteração efetiva em sua cópia [nao verificado].
- **Achado de coordenação:** FOLHA-GESTAO-ETAPA-4, fatia 2, vai trocar a gaveta da pessoa pela da Resolver para quem tem acesso (`app/docs/BACKLOG.md:3120`, `app/docs/CORTES.md:3785,4070`).
- Nesta cópia, a Folha ainda abre o painel do colaborador (`app/templates/folha/_gestao_lista.html:34`). Conferir a fatia 2 antes de construir, para que a frase continue aparecendo na gaveta chamada pela Folha, sem criar caso na Resolver. A implementação daquela fatia é [nao verificado].
- A posição de PARCIAL-NAO-E-DIA consta do aval fornecido, mas seu registro nesta cópia é [nao verificado].

## 10. Processo antigo e foto antiga

O risco entre merge e recarga é um leitor novo importar um símbolo ausente no módulo antigo residente. Essa falha já está registrada (`bin/import_tardio_contra_o_ar.py:1-14`, `app/docs/BACKLOG.md:3027`).

Reaproveitar `texto_das_portas_gravadas`, manter assinaturas e ler o campo opcional com `.get`. Mesmo entre versões, o prazo novo pode ser ignorado e a apresentação divergir temporariamente. Relavrar a foto após a recarga (`app/folha/portas_retencao.py:477`, `lavrar_retrato_folha.py:76`). A execução dessa transição é [nao verificado].

## 11. Testes atuais [nao verificado]

Em `app/chamados/tests/test_e3_degrau_dono_e_porta.py`:

- Linha 95, `test_L10_documento_sem_porta_continua_sem_dono`.
- Linha 156, `test_C10_documento_sem_porta_nao_da_colab`.

Ambos testam entrega de documento sem prazo na camada anterior ao novo degrau. Conservam a expectativa `nada`; explicitar **sem prazo** nos nomes. Não encontrei teste atual que afirme `nada` para prazo futuro. [nao verificado]

O selo `test_juiz_nao_consulta_prazo_nem_repete_predicado_app`, linha 382, continua válido porque examina `_portas_da_tarefa`. A matriz E3 não contém `aguarda_documento` (`app/docs/e3_v8_matriz.txt:9-26`).

## 12. Conta contra o teto

Estimativa por arquivo, a confirmar no diff [nao verificado].

| Produto | Linhas | Sítios |
|---|---:|---|
| `app/chamados/services/tarefa_do_dia.py` | 13 | 333,810,1236 |
| `app/folha/portas_retencao.py` | 10 | 149,477 |
| `app/folha/fora_da_folha.py` | 3 | 358 |
| `app/folha/retrato_folha.py` | 23 | 587,606,640,1228 |
| **Total** | **49/60** | |

Testes estimados em **121/130**, reaproveitando as fixtures abaixo. Cabe nesta cópia. Eventual adaptação à gaveta em construção não está incluída [nao verificado]. [nao verificado]

## 13. Arquivos de teste, RED e defeitos [nao verificado]

| Teste proposto | Afirmação | Base para reutilizar | [nao verificado]
|---|---|---|
| `test_RED_espera_documento_so_no_degrau_final` | Prazo, relógio, Resolver, DP, tranca, demais respostas e período de vários dias. | `app/chamados/tests/test_e2_tarefa_do_dia.py:376,1096` |
| `test_RED_atestado_respondido_espera_documento_na_folha` | Caso literal 21/12/2026, comp. 01/2027, linha e gaveta dizendo 05/01. | `app/folha/tests/test_dono_cadastral_do_dia.py:125-188` |
| `test_RED_prazo_publicado_na_foto_unica_e_mista` | Transporte, JSON, foto antiga e textos por data. | `app/folha/tests/test_retrato_porta_pelo_motivo.py:407-420` |
| `test_RED_espera_documento_fica_fora_de_cobrar_todos` | Novo dono colab, zero cobrança por esse dia. | `app/chamados/tests/test_e5b_cobrar_massa.py:58-90` |

Oito defeitos para plantar:

1. Promover antes do Resolver dia (`tarefa_do_dia.py:783`).
2. Promover antes da ação do DP (`tarefa_do_dia.py:808`).
3. Sobrescrever o dono existente de outra resposta (`tarefa_do_dia.py:801`).
4. Aceitar prazo ausente (`tarefa_do_dia.py:810`, sítio proposto).
5. Aceitar prazo vencido (`tarefa_do_dia.py:810`).
6. Usar relógio próprio ou excluir o dia do vencimento (`app/chamados/veredito_lavrado.py:95`).
7. Descartar o prazo na foto ou suprimir a frase com dono único (`portas_retencao.py:149`, `retrato_folha.py:587`).
8. Incluir entrega de documento em Cobrar todos (`app/chamados/views_cobrar.py:173`).

**Rito:** mão única, pois toca `folha/`. Exige leitura final no Opus após verificador Codex, suíte e defeitos plantados (`CLAUDE.md:163-178`). Juízes novos = 0. O teto e a exceção de impacto abaixo de 10 pessoas estão expressamente autorizados no aval anexo. [nao verificado]

**Registro sem construir:** o servidor oferece Anexar comprovante pelo chamado `ausencia_colab`. A ausência materializada da resposta segue outra origem (`app/api/views.py:1046-1066`, `materializacao.py:1170-1178`). A tela nativa é [nao verificado].

Leitura somente. O arquivo `x_1_aval.txt` e os metadados Git não estavam disponíveis na cópia. Usei o anexo e `rg`. Duas janelas de teste de uma subleitura excederam a dieta. Nenhum arquivo foi criado, alterado ou apagado. Nenhum teste foi executado. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:14 · sessao 6d4a1532a544 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | acordadas 2014 | mecanicas entre 0 e 139 | proximo: conferencia | onde: x_2_conta.txt

**AVISO AO RONALD — ESMERIL-DA-FABRICA**

A faixa é uma extrapolação da amostra. Nenhuma das cinco acordadas classificadas como LARGOU satisfez a definição do aval. (x_1_aval.txt:5, x_4_amostra.txt:383,827,1223,1331,1344)

### 1. Por quem

| Origem | Acordadas |
|---|---:|
| Mensagem atribuída ao Ronald | 226 |
| Resultado de trabalho | 192 |
| Espera com resultado | 1.107 |
| Espera vencida | 138 |
| Rotina — gancho de parada | 134 |
| Rotina — despertador | 53 |
| Rotina — retomada depois do clear | 33 |
| Recado de agente | 110 |
| Espera antecipada sem motivo identificado | 14 |
| Espera não medida | 7 |
| **TOTAL** | **2.014** |

Fonte de todas as linhas: x_2_conta.txt:51-60.

Das 12 mensagens examinadas na amostra, nenhuma é comprovadamente automática. A mensagem 1396, «segue», tem origem incerta. Os despertadores 581, 1706, 1923 e 1999 e a retomada 1782 já estão classificados como rotina. As mensagens 1080, 1104 e 1129 são trechos de avais. Assim, há **zero reclassificações comprovadas**, e o número real de mensagens automáticas entre as 226 permanece não medido. (x_4_amostra.txt:581,1080,1104,1129,1396,1706,1782,1923,1999)

### 2. Conferência da regra do script

Examinei as 85 acordadas da amostra pelos comandos e pelas falas disponíveis. A letra do aval exige resultado colhido, próximo passo previamente escrito no PROXIMO.md e ausência de decisão nova. (x_4_amostra.txt, x_1_aval.txt:5)

| Classe do script | Total | Amostra | Mecânica na letra do aval | Não | Indeterminada |
|---|---:|---:|---:|---:|---:|
| Largou | 66 | 5 | 0 | 5 | 0 |
| Só colheu e anotou | 181 | 8 | 0 | 8 | 0 |
| Só leu | 298 | 11 | 0 | 11 | 0 |
| Só voltou a esperar | 87 | 6 | 0 | 6 | 0 |
| Escreveu | 1.056 | 38 | 0 | 33 | 5 |
| Commit ou pouso | 70 | 5 | 0 | 5 | 0 | [nao verificado]
| Abriu agente | 9 | 2 | 0 | 2 | 0 |
| Chegou junto, sem turno próprio | 247 | 10 | — | — | 10 |
| **Total** | **2.014** | **85** | **0** | **70** | **15** |

Fonte: x_2_conta.txt:43-50 e x_4_amostra.txt, pelos números abaixo.

- **a) Possíveis despachos mecânicos:** 578, 799, 987, 1509 e 1547. Falta demonstrar o passo anterior e a ausência de decisão.
- **b) Só anotou, com trabalho já andando:** 162 e 1047. Possíveis: 198, 242, 778, 907, 936, 1547 e 1995.
- **c) Só conferiu estado ou esperou:** 1007, 1043 e 1999. Possíveis: 939 e 1547.
- Os cinco LARGOU recusados são 383, 827, 1223, 1331 e 1344.
- Os demais casos com turno próprio ficaram fora de a), b) e c) pela atividade observada na amostra.

Referências: x_4_amostra.txt, identificadores das acordadas acima.

O próprio juiz distingue resultado sem colher de resultado colhido sem etapa seguinte. Essa distinção não aparece demonstrada pelo classificador da medida. (bin/rc_sem_colher.py:74-75)

### 3. Total corrigido e gasto

A faixa aplica, dentro de cada classe, a proporção de casos confirmados até a proporção que inclui os possíveis. Para turnos e leitura, aplica a mesma proporção aos gastos da classe. A representatividade da amostra e essa distribuição de gastos são hipóteses [nao verificado].

| Grupo | Acordadas (% do total) | Turnos (% do total) | Leitura em milhões (% do total) |
|---|---:|---:|---:|
| a) Mecânica pelo aval | 0–139 (0–6,9%) | 0–1.238 (0–10,7%) | 0–315,6 (0–10,7%) |
| b) Só anotou | 45–193 (2,2–9,6%) | 150–729 (1,3–6,3%) | 38–184,5 (1,3–6,3%) |
| c) Só leu ou esperou | 56–99 (2,8–4,9%) | 121–396 (1,1–3,4%) | 30,4–100 (1–3,4%) |
| Demais, com turno próprio | 1.392–1.666 (69,1–82,7%) | 9.670–11.266 (83,8–97,6%) | 2.469–2.874,4 (83,9–97,7%) |
| Sem turno próprio | 247 (12,3%) | 0 | 0 |
| **Total observado** | **2.014** | **11.537** | **2.942,8** |

Cálculo sobre x_2_conta.txt:3,43-50 e a classificação acima. Os máximos individuais não são somáveis porque o caso 1547 admite mais de uma classificação.

Pela definição estrita do aval, ficam fora de a) aproximadamente **89,3% a 100% dos turnos e da leitura**, incluindo b) e c). A faixa depende das hipóteses acima. (x_2_conta.txt:3,43-50)

### 4. Dez exemplos

**Cinco de atividade mecânica no sentido amplo (b/c).** Não há cinco exemplos comprovados na letra estrita do aval.

| Linha | Hora | O que ocorreu |
|---:|---|---|
| 162 | 28/12 00:52 | Colheu os resultados com as duas vagas ocupadas e rearmou a espera. |
| 1007 | 29/12 10:33 | Conferiu a saída da espera e os arquivos existentes. |
| 1043 | 29/12 11:18 | Cinco minutos sem resultado, nova espera armada. |
| 1047 | 29/12 11:30 | Registrou a suíte verde enquanto a bateria já rodava. | [nao verificado]
| 1999 | 30/12 16:22 | Conferiu o estado da fila após o clear não executado. |

**Cinco que parecem mecânicas pela classificação LARGOU.**

| Linha | Hora | Por que não são |
|---:|---|---|
| 383 | 28/12 09:04 | Corrigiu o lançador que pedia um anexo inexistente. |
| 827 | 29/12 06:17 | Investigou provas e escolheu testar um acerto de desempenho. |
| 1223 | 29/12 16:13 | Investigou fila presa e alterou lançadores. |
| 1331 | 29/12 19:51 | Recebeu um aval novo e preparou seu registro. |
| 1344 | 29/12 20:28 | Encontrou roteiro incompleto e corrigiu a medida. |

Fonte dos dez exemplos: x_4_amostra.txt, respectivos identificadores.

### 5. Não medido

- O conteúdo histórico do PROXIMO.md imediatamente anterior a cada resultado e a correspondência com cada despacho [nao verificado].
- O código do script classificador, seus filtros de escrita, critérios de lançamento, reconhecimento de mensagens automáticas e seleção da amostra [nao verificado].
- A margem estatística da extrapolação. Os cinco LARGOU examinados não permitem excluir despachos mecânicos entre os outros 61 [nao verificado].
- A divisão causal do trabalho entre avisos consecutivos. Há 247 avisos sem turno próprio e o trabalho pode continuar de uma acordada para outra. (x_2_conta.txt:45)
- Tempo efetivamente economizável, leitura única, custo monetário e consumo dos subagentes [nao verificado]. A conta exclui a escrita dos subagentes e três turnos anteriores ao primeiro aviso da janela. (x_2_conta.txt:1)

A conferência usou os anexos reproduzidos na mensagem. Os quatro arquivos avulsos não foram encontrados na cópia local. [nao verificado]

## 30/12 17:13 · sessao f85480702bfa · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: autorizar 1 linha adicional de produto | onde: app/core/views_ia.py:257

**O teto impede a entrega.** As trocas literais exigem 6 linhas de produto.

| Decisão | Linhas | Local |
|---|---:|---|
| B-1 | 4 | `views_ia.py:943`, `_copiloto.html:176,186` |
| B-2 | 0 | Ausência fora desta volta |
| B-3 | 36 testes | Anexo x_2, seção 7 | [nao verificado]
| B-4 | 2 | `views_ia.py:20,257` |
| B-5 | 0 | `views_ia.py:943,957` |

Total previsto: **116/115 de produto e 266/270 de teste**. [nao verificado]

O motor de sessão é `django.contrib.sessions.backends.db`, conforme `app/config/settings/base.py:144`. A troca para `Session` é compatível.

**Cinco mutantes para plantar (execução [nao verificado])**

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| Botão envia `pergunta` | `test_cliques_e_recarregar` |
| Servidor ignora `confirmacao` | `CorridaDoSim.test_duas_conexoes` |
| Ignora identidade da proposta | `test_velha_ou_de_outra_conta_preserva_a_viva` |
| Retira a trava | `test_trava_trilha_estrita_e_reenvio_da_sessao` |
| Volta a `request.session.model` | `test_zero_trava_fora_de_trava_na_ordem` |

Parei conforme a ordem expressa do brief. Nenhum arquivo alterado. Nenhum teste executado. [nao verificado]

## 30/12 17:11 · sessao 95426d373beb · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: autorizar 116 linhas de produto | onde: app/core/views_ia.py:257

**Parei pelo teto**, conforme `CLAUDE.md:31`.

| Linhas | Produto | Teste | [nao verificado]
|---|---:|---:|
| Base informada | 110 | 230 |
| B-1 | +4 | 0 |
| B-3 | 0 | +36 |
| B-4 | +2 | 0 |
| Total previsto | **116** | **266** |
| Teto | 115 | 270 |

**B-1 a B-5**

- B-1. Quatro linhas conforme as trocas literais. `app/core/views_ia.py:943`, `app/templates/core/_copiloto.html:176,186`.
- B-2. Ausência fora da entrega.
- B-3. A fixture cria seu próprio cadastro. Limpeza efetiva e concorrência [nao verificado]. `app/core/tests/test_ia_botoes_da_proposta.py:19`.
- B-4. Motor confirmado como `django.contrib.sessions.backends.db`. A troca exige uma linha de import e uma na trava. `app/config/settings/base.py:144`, `app/core/views_ia.py:20,257`.
- B-5. A confirmação digitada permanece compatível pela leitura de `pergunta`. `app/core/views_ia.py:943,957`.

**Cinco mutantes previstos**

| Defeito plantado | Teste que deve detectá-lo | [nao verificado]
|---|---|
| Botão envia `pergunta` | `test_smoke_operador_botoes.py:37` |
| Remover leitura de `confirmacao` | `CorridaDoSim.test_duas_conexoes` — proposto |
| Ignorar identidade vencida | `test_ia_botoes_da_proposta.py:53` |
| Remover trava de sessão | `test_ia_botoes_da_proposta.py:71` |
| Restaurar `request.session.model` | `test_e1_v7_catracas.py:387` |

Resultados dos REDs e mutantes [nao verificado].

Nenhum arquivo alterado. Nenhuma suíte executada. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:11 · sessao 5046c200a5d5 · CONSTRUTOR-FORA-DA-VPS-1012-0352 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: desenho na vaga de leitura | onde: app/docs/CORTES.md:4048

**Conferência por item**

- (1a) Verde. Levantar os dependentes da pasta viva é compatível com a cura na origem. app/docs/INFRA.md:35, CLAUDE.md:11.
- (1b) Verde. Comparar imagem e pasta fechada, com números fundamentados. app/Dockerfile:40, CLAUDE.md:29. [nao verificado]
- (1c) Verde. A migration antecede a troca de código, justificando a investigação da reversão. bin/deploy.sh:152.
- (1d) Verde. Identificar selos aposentáveis preserva a exigência de cura na origem. app/docs/CORTES.md:4050, app/docs/BACKLOG.md:2607.
- (2) Verde. O corte emenda as proibições anteriores nos limites do ensaio isolado. CLAUDE.md:210–215, app/docs/CORTES.md:4055.
- (3) Verde. O contrato escrito preserva a autorização posterior para ligar. app/docs/CORTES.md:4046.

**Regras para o ensaio**

- CPU 4–7, teto de 4 vCPU e memória de 2 GB por contêiner de teste, conforme a fonte única. bin/recursos.sh:41–81.
- Banco próprio, também nos processadores de teste. Preservar os bancos existentes e a regra de um run por banco. app/docs/INFRA.md:27–32, CLAUDE.md:146.
- Isolar a rede da produção. POST em produção é escrita. CLAUDE.md:158.
- Comandos de fabricação de batidas exigem `BANCO_DE_ENSAIO=True`. app/ponto/registro_batida.py:480–493.
- Credenciais próprias por arquivo de modo 600, fora do argv. app/docs/LEIS.md:105.
- Construir imagens com nomes próprios e agrupar instalações no rebuild. .claude/skills/infra-operacional/SKILL.md:21.
- Deixar o cache de montagem para a retenção existente, após sete dias. Preservar volumes e bancos existentes. bin/retencao_disco.py:31–36.

**Observações**

1. PELE e ALIVIO foram conferidos pelos anexos fornecidos. Registro desses cortes na cópia [nao verificado].
2. O vigia mantém AVISO aos 75% e PAREI aos 85%. O teto de 80% do ensaio é compatível. bin/disco_estado.py:19.
3. Uso atual do disco, inventário dos contêineres, imagens e histórico das migrations [nao verificado].

## 30/12 17:10 · sessao 0e3fdcd4ee25 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 3 | saldo 2 | cabe sim | saida continuar | proximo: assinar o quadro inteiro e corrigir os dois atos | onde: app/chamados/services/acoes_chamado.py:35

**1. MESMA CLASSE? SIM.**

- Atual: “Os três atos podem gravar sobre quadro desatualizado”. `x_1_verificador.md:7`
- Laço anterior, B1: “A confirmação passa com conjunto diferente do mostrado”. `x_3_laco_anterior.md:§2`
- Laudo anterior citado pelo laço: “O julgamento GPS permanece o anterior”. Original integral [nao verificado].
- Impacto da fatia: 175 colaboradores na medida original. Hoje são 251 chamados vivos e 49 transferências posteriores ao nascimento do chamado. `app/docs/CORTES.md:4018–4021`, `x_2_medida.txt:4–5`

**2. OS TRÊS BLOQUEIOS**

- **B1 — Quadro desatualizado.** Herdado, com exposição nova pelo mapa do posto atual. A volta corrigiu os IDs de pé, mas a assinatura continua ignorando os demais campos. `app/chamados/services/acoes_chamado.py:35–41`, `app/chamados/services/resolver_caso.py:444–464`
- Transferência, edição do posto, inversão ou correção de horário podem mudar a decisão. Foram 49 transferências e 930 inversões em 90 dias. Frequência da coincidência com uma decisão [nao verificado]. `x_2_medida.txt:5–7`
- Pode gravar encerramento, advertência formal ou retirada de batida com base em quadro superado. Trilhas `autoriz_geo`, `recusar_geo` e `recusar_batida_fora_do_posto`. `app/chamados/services/acoes_chamado.py:254–290,353–365`
- **BLOQUEIA:** “bug provado no caminho da fatia” e entrega obrigatória do aval. `CLAUDE.md:168`, `app/docs/CORTES.md:4099`

- **B2 — Alerta histórico.** Divergência introduzida pela gaveta. A leitura exclui obsoletos, a recusa recupera sua frase. `app/chamados/services/resolver_caso.py:196`, `app/chamados/services/acoes_chamado.py:343–352`
- A marcação de obsolescência tem porta real. Hoje nenhum vivo está nessa condição. Há 357 alertas obsoletos históricos, último carimbo em 28/07/2026, e uma recusa GPS em 90 dias. Probabilidade conjunta [nao verificado]. `app/ponto/management/commands/reconciliar_alertas_geofence.py:49–52`, `x_2_medida.txt:7–8`
- A nota e as duas auditorias recebem uma frase ausente do quadro. **BLOQUEIA:** “entrega obrigatoria ... nao cumprida”. O aval exige a frase histórica da escolhida. `app/chamados/services/acoes_chamado.py:350–365`, `app/docs/CORTES.md:4025`, `CLAUDE.md:168`

- **B3 — Aceite vazio.** Herdado, agora comprovado em três chamados, 1,2% dos vivos. A tela sempre oferece aceite e advertência, inclusive quando `quantidade == 0`. `x_2_medida.txt:4`, `app/chamados/services/resolver_caso.py:216–224`, `app/chamados/tests/test_resolver_decide.py:625–629`
- Retirar pelo Espelho deixa o chamado vivo sem batidas válidas. Aceitar encerra; advertir também cria registro disciplinar. **BLOQUEIA:** “bug provado no caminho da fatia”. `app/ponto/views.py:3530–3540`, `app/chamados/services/acoes_chamado.py:239–290`, `CLAUDE.md:168`
- Volta dos três: advertência admite anulação no modelo. A devolução comum do Espelho recusa retratação proveniente de geofence. Reversão integral e efeitos reais na folha [nao verificado]. `app/ponto/models.py:1211–1230`, `app/ponto/services/retratar_humano.py:200–220`

**3. UMA ASSINATURA DO QUADRO**

- Deve cobrir todas as batidas, ordem, retirada, E/S, horário, coordenadas usadas, distância histórica e atual, indicação dentro do posto, escolha inicial, posto atual (ID, nome, coordenadas e raio efetivo), alerta individual e sua obsolescência. O contexto já contém o julgamento histórico. `app/chamados/services/resolver_caso.py:188–211,444–450`, `app/templates/chamados/partials/_resolver_pessoa.html:77–90`
- Portas adicionais confirmadas: correção de horário pela regularização externa, inclusive confirmação pelo aplicativo, e edição de coordenadas e raio do posto. `app/chamados/services/regularizacao_ext.py:148–162`, `app/api/views_core.py:1296–1314`, `app/colaboradores/views.py:1056–1079`
- Uma assinatura basta se nascer dos mesmos objetos que desenham o quadro e a conferência permanecer protegida até a gravação. Posto e alerta precisam de proteção própria. `app/chamados/services/acoes_chamado.py:51–57`, `app/colaboradores/services/estrutura.py:157–176`, `app/ponto/management/commands/reconciliar_alertas_geofence.py:52`
- Resolver, Folha e casca app compartilham a porta conferida. Fio comum e detalhe chamam os mesmos atos, com o contrato antigo. O aplicativo nativo também pode confirmar regularização e alterar o horário. `app/chamados/views_resolver.py:680–702`, `app/templates/folha/gestao.html:33`, `app/core/tests/test_smoke_resolver_portas.py:184`, `app/chamados/views.py:600–604,799`, `app/api/views_core.py:1314`

**4. TROCAS PARA O CONSTRUTOR**

**`app/chamados/services/acoes_chamado.py:35–41`** — substituir a assinatura e o ramo GPS, preservando a serialização final.

```python
def contexto_visto(chamado, quadro=None, *, posto=None, travar=False):
    contexto = chamado.contexto_json or {}
    if chamado.modulo_origem in MODULOS_GPS:
        if quadro is None:
            if not travar:
                from colaboradores.models import Colaborador
                posto = Colaborador.objects.select_related('posto').get(pk=chamado.colaborador_id).posto
            quadro = _quadro_gps(chamado, posto, travar=travar)['gps_visto']
        contexto = [contexto, quadro]
    dados = json.dumps(contexto, sort_keys=True, ensure_ascii=False)
    return sha256(dados.encode()).hexdigest()
```

Mover `_quadro_gps` de `resolver_caso.py:188–211` para este arquivo. Extrair sua montagem de ocorrências e centralizar a frase histórica.

```python
def _ocorrencias_gps(contexto):
    ocorrencias = {}
    for occ in [contexto, *(contexto.get('ocorrencias') or [])]:
        if occ and occ.get('batida_id'):
            ocorrencias.setdefault(int(occ['batida_id']), {}).update(occ)
    return ocorrencias

def _frase_alerta(occ, alerta):
    if alerta:
        return ('Alerta histórico obsoleto: ' if alerta.obsoleto_em else '') + (alerta.log or 'sem frase')
    return f"Alerta indisponível. Posto {occ.get('posto_nome') or '-'} (raio {occ.get('raio_metros') or '-'}m)"
```

Na função movida, substituir assinatura, importação de modelos, montagem das ocorrências e consulta dos alertas pelas seguintes linhas.

```python
def _quadro_gps(chamado, posto, batidas=None, de_pe=None, rotulos=None, *, travar=False):
    from ponto.models import AlertaGeofence, Batida
    # Manter a importação das funções geofence.
    if batidas is None:
        ids = _batidas_do_chamado(chamado)
        batidas = Batida.objects.filter(colaborador_id=chamado.colaborador_id).in_bulk(ids)
        de_pe = [batidas[pk] for pk in ids if pk in batidas and not batidas[pk].retratada_em]
    ocorrencias = _ocorrencias_gps(chamado.contexto_json or {})
    # Manter ids_alertas.
    qs = AlertaGeofence.objects.filter(colaborador_id=chamado.colaborador_id, pk__in=ids_alertas).order_by('pk')
    alertas = {(a.pk, a.batida_id): a for a in (qs.select_for_update(no_key=True) if travar else qs)}
```

Trocar `frase=alerta.log if alerta else ''` por `frase=_frase_alerta(occ, alerta)` e `rotulos.get(...)` por `(rotulos or {}).get(...)`. Substituir o retorno:

```python
    marca = [[posto.pk, posto.nome, posto.latitude, posto.longitude, raio] if posto else None,
             [(l['batida'].pk, l['batida'].timestamp, l['batida'].tipo, bool(l['batida'].retratada_em), l['blat'], l['blon'],
               l['dist'], l['distancia'], l['frase'], l['dentro'], l['escolhida']) for l in linhas],
             [(a.pk, a.batida_id, bool(a.obsoleto_em), a.log, a.distancia_metros) for a in alertas.values()]]
    return dict(gps_batidas=linhas, gps_mapa=next((l for l in linhas if l['escolhida']), {}), gps_raio=raio,
                gps_posto=posto, gps_visto=json.dumps(marca, default=str, ensure_ascii=False))
```

- Na recusa, substituir a busca e mesclagem de `occ` por `occ = _ocorrencias_gps(_ctx).get(bid, {})` e a atribuição de `frase` por `frase = _frase_alerta(occ, alerta)`. `acoes_chamado.py:339–348`

**`app/chamados/services/resolver_caso.py:213–224,449–464`** — trocar `_do_gps` para receber `quadro` como quarto argumento. Passar esse argumento a `contexto_visto(chamado, quadro)`. Substituir as duas linhas que montam o quadro e as que oferecem os atos:

```python
        quadro = acoes_chamado._quadro_gps(chamado, caso['colab'].posto, batidas, de_pe, rotulos)
        saida.update(quadro)
```

```python
        porta = bool(de_pe)
        saida['atos'] = _do_gps(chamado, de_pe, rotulos, quadro['gps_visto']) if porta else []
        if not porta:
            saida['aviso'] = 'Nenhuma batida de pé. Registre o motivo no chamado.'
```

**`app/templates/chamados/partials/_resolver_pessoa.html:77–84`** — acrescentar `posto=aberto.gps_posto` ao `{% with %}` e substituir `colab.posto` por `posto` nesse trecho.

**`app/chamados/services/fio.py:977–987`** — conferir usando posto e alertas protegidos. Preservar a ordem de trava Posto → Colaborador, já usada pela casa (`app/colaboradores/services/feriado_do_posto.py:348–373`). Também exigir batida de pé para os atos GPS da Resolver.

**Zero batida:** `porta=False` libera `_responder()`, com **Responder e encerrar**, pela porta existente. Exigir nova conferência de ausência de batidas sob a trava ao encerrar por essa resposta, em `fio.py:1289–1294`. `resolver_caso.py:230–231,481–484`

**5. RED E TETO**

- Mudança de posto, tipo, horário, cerca e alerta invalida os três atos sem efeitos. Reutilizar `conferir_gps_mudou`. Incluir controle com quadro intacto, evitando recusa por cálculo divergente. `test_resolver_atos.py:207–257`
- Alerta obsoleto aparece identificado como histórico e sua mesma frase chega às três trilhas. `test_resolver_atos.py:259–285`
- Zero batidas nos dois módulos GPS oferece resposta livre, recusa aceite e advertência; restauração antes do encerramento exige releitura. `test_resolver_decide.py:625–629`, `test_resolver_atos.py:287–294`
- Duas conexões: edição do posto e carimbo do alerta devem respeitar a conferência protegida. Reutilizar a infraestrutura de `test_resolver_atos.py:420–465`.
- Produto projetado: **147/165**. Testes: orçamento **216/220**. Contagem do diff final, testes vermelhos executados e censo completo das travas [nao verificado]. [nao verificado]
- Saldo: postos homônimos e publicação mista. Reavaliação automática permanece na peça registrada. `x_1_verificador.md:27–34`, `app/docs/BACKLOG.md:3031`

**DECIDIDO PELA LEI `CLAUDE.md:277–281` — continuar, condicionado à prova e à conta final.**

PERGUNTAS DE LEI: 0

## 30/12 17:10 · sessao 16b6b8371200 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | divergencias 1 | observacoes 4 | proximo: item (1) e esclarecer o pouso do item (2) | onde: app/docs/CORTES.md:2452

**1. Conferência por item**

- **(1) Verde.** Medição pelo Codex, sem reabrir o orquestrador. Compatível com CLAUDE.md:327 e app/docs/LEIS.md:815.
- **(2a) Verde.** Dossiê antes da construção, com o limite de 15 minutos previsto no aval. .claude/skills/fila-e-dossie/SKILL.md:34.
- **(2b) Verde.** Cadastro por selo, preservando a execução obrigatória dos demais. bin/suite_impacto_host.sh:20.
- **(2c) Verde.** Seleção por caminho restrita ao pouso. O seletor da volta intermediária permanece separado. bin/suite_impacto.py:199.
- **(2d) Verde.** A periodicidade da bateria inteira está expressamente autorizada pelo corte fornecido. [nao verificado] na cópia. [nao verificado]
- **(2e) Verde.** Recibo obrigatório, vinculado à árvore, preservando o portão de subida. bin/commit_msg.sh:40.
- **(2f) Verde isoladamente.** O corte autoriza continuar após o primeiro vermelho exclusivamente no pouso. bin/suite_impacto_host.sh:68.
- **(2g) Verde.** Dois comboios de anotação, prova histórica e defeitos plantados são compatíveis com o rito de verificação. CLAUDE.md:176. [nao verificado]
- **(3) Verde.** O `except` realmente apaga seis campos, inclusive quando ocorre erro de programa. A invalidação por escala apaga apenas o carimbo. app/ponto/services/fechamento.py:1367 e :2135; app/escala/signals.py:138.

**Divergência única**

O IMPORT-TARDIO-ANTES-DA-VM-2612-1815, item (5), obriga incorporar o verificador de import tardio à volta do meio no próximo pouso que mexer em `bin/volta_intermediaria.sh`. Este aval prevê mexer no cabeçalho e manter a volta como está, sem emendar aquele corte. Precisa conciliar antes da construção. app/docs/CORTES.md:2452; app/docs/LEIS.md:776.

**2. Quem constrói**

- `bin/suite_impacto_host.sh`, `bin/suite_impacto.py`, `bin/volta_intermediaria.sh` e arquivo de dados novo em `bin/`: Codex, fora da pétrea. CLAUDE.md:331; bin/codex_pergunta.sh:345-358.
- `bin/commit_msg.sh` e skill `suite-e-pistas`: Codex, dentro da pétrea. CLAUDE.md:345-352.
- `bin/tests/test_suite_impacto.py`: Codex. Os demais testes são julgados pelo texto da base e da candidata. Selo exclusivamente residual de deploy ou raspagem fica com opus. bin/codex_pergunta.sh:348-358.
- Opus faz a leitura final completa com `APROVA-DIFF`. CLAUDE.md:352.

**3. Volta e bateria**

Sim, a letra f preserva um run por banco, o impacto da volta do meio e a parada no primeiro vermelho fora do pouso. Ressalvada a divergência do import tardio acima. CLAUDE.md:146-154; app/docs/CORTES.md:970.

**Observações**

1. Separar explicitamente pouso, pre-opus e volta intermediária nos chamadores da bateria. Preservar os tetos e códigos de retorno. bin/volta_intermediaria.sh:17-28; bin/suite.sh:269.
2. A cobrança do recibo precisa respeitar o juiz do merge carregado do HEAD aprovado. bin/commit_msg.sh:40-49.
3. Os dois pousos do instrumento devem ser próprios. .claude/skills/raias-e-pouso/SKILL.md:48.
4. Avais anexados ausentes como arquivos locais, condição de produção, contagens, tempos e causas históricas dos fechamentos [nao verificado].

## 30/12 17:10 · sessao d0c6ee6c1783 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: achado | cabe nao | proximo: devolver o teto ao Ronald antes do construtor | onde: app/folha/export.py:143

## 1. A regra num lugar só

A origem está em `_parcelas_de_falta`. Seu último `return`, na linha 163, decide simultaneamente os dias da 8792 e os minutos de falta. `atraso` e `saida_antecipada` passam hoje pelo filtro de tipos descontáveis. app/folha/export.py:150,163,203,234.

Acrescentar antes de `_parcelas_de_falta`:

```python
def parcial_sem_falta(a, dia, empresa):
    return (a.status == 'aprovada'
            and a.tipo in ('atraso', 'saida_antecipada')
            and falta_alcancada(dia, empresa))
```

Substituir o retorno da linha 163 por:

```python
    return [(a, d, m, not (
        (a.tipo == 'falta' and a.status == 'aprovada'
         and d in alcancadas and d in inteiros)
        or parcial_sem_falta(
            a, d, empresa if empresa is not None else a.colaborador.empresa)))
            for a, d, m in parcelas]
```

A parcela continua existindo como decisão humana, com o desconto desativado. Isso preserva os dias decididos do cartão. app/relatorios/cartao_pela_celula.py:427.

Os dois códigos são o corte literal. `parciais_vigentes()` responde quais tipos admitem lançamento por minutos, pergunta mais ampla. A declaração de acompanhante sem abono deve continuar descontando. app/ponto/catalogo/ausencias.py:90,91,341; app/folha/tests/test_falta_coberta_por_abono.py:129.

## 2. Leitores conferidos

| Leitor atual | Efeito da alteração |
|---|---|
| Folha, TXT e homologação | Automático. app/folha/export.py:203,234,922,1251 |
| Rescisão, posição | Automático nas datas. app/folha/services/rescisao.py:163 |
| Rescisão, TXT, leitor adicional ao censo | Automático nas datas, horas dependem da lavratura. app/folha/services/rescisao_txt.py:145,196,206 |
| Fechamento mensal | Automático no próximo cálculo. app/ponto/services/fechamento.py:1182,1289 |
| DiaPago, motor e oráculo | Automático na próxima lavratura. app/ponto/services/fechamento.py:1475,1541 |
| Cartão por competência | Datas corrigidas imediatamente, horas pela fonte do fechamento. app/relatorios/cartao_pela_celula.py:87,100,110 |
| Cartão parcial | Datas corrigidas imediatamente, horas dependem do DiaPago. app/relatorios/cartao_pela_celula.py:429,435 |
| Espelho e PDF | Herdam `folha_manda`. app/ponto/services/espelho.py:1376; app/relatorios/pdf_espelho.py:241,479 |
| Dias em aberto | Preservados pela coleção de todas as parcelas decididas. app/relatorios/cartao_pela_celula.py:427,473 |
| Calendário, rubricas | Lê DiaPago. app/colaboradores/services/calendario.py:920 |
| Inteligência, `faltas_total` | Exige ampliar `registros_que_contam`. app/inteligencia/resumo.py:45 |
| Ranking de faltosos | Herda essa ampliação. app/inteligencia/views.py:18,259,554 |
| Score de assiduidade e alertas | Herdam a alteração da contagem por registro. app/inteligencia/management/commands/calcular_scores.py:16; app/inteligencia/management/commands/gerar_alertas.py:61 |
| Score de pontualidade | Lê horas de atraso e falta. A saída antecipada está ausente da soma atual. app/inteligencia/management/commands/calcular_scores.py:21 |
| Absenteísmo | Mantém os tipos e ocorrências. app/relatorios/views.py:214,222 |
| Férias | Já exclui os dois códigos. app/ferias/models.py:148 |

Em `registros_que_contam`, ampliar a condição da linha 179 para incluir `atraso` e `saida_antecipada` aprovados. O restante já consulta `_parcelas_de_falta`. Preservar `dias_do_registro_que_contam` para o absenteísmo. app/folha/export.py:167,174.

Histórico de ausências do app, cadastro administrativo, copiloto e histórico 360 continuam mostrando o lançamento original. app/api/views.py:1700; app/ponto/views.py:2215; app/api/views_mensageria.py:709,1049; app/colaboradores/services/detalhe.py:104.

Comandos de diagnóstico, situacional e retrato, conferência integral de cada caminho [nao verificado]. Referências localizadas em app/ponto/management/commands/ausencias_sem_efeito_na_celula.py:35 e app/folha/retrato_folha.py:1394.

O registro de juízes permanece suficiente. app/core/juizes.py:264,888,979,1049.

### Palavra do dia e Gestão de campo

| Local | Hoje | Mudança necessária |
|---|---|---|
| `ponto/status_dia.py:325` | Sem batida e sem lavra, classifica pelo efeito DESCONTA como `falta`. | Identificar parcial aprovada alcançada e devolver o rótulo do tipo. |
| `ponto/status_dia.py:297` | Com lavra, devolve status gravado. | Preservar a autoridade da lavra. Com batida, o status pode ser `ok` ou `irregular`, conforme o veredito de :158. |
| `colaboradores/services/calendario.py:937` | Campo `falta=True` para saída antecipada descontável. | Consultar a regra nova e transmitir o rótulo específico. |
| `core/views_gestao_campo.py:243-244` | Transmite booleano `falta` e monta legenda. | Transmitir também o rótulo já resolvido pelo calendário. |
| `templates/core/_gestao_campo_pessoa.html:41,45` | Imprime literalmente `Falta` pelo booleano. | Imprimir `Saída antecipada` ou `Atraso` na célula e legenda. |
| `ponto/services/dia_decidido.py:255,550` | Já diz `Saída ant. (desconta Xh)` usando minutos do lançamento. | Em parcial alcançada, mostrar o tipo. As horas efetivas vêm da pontualidade. |

O app já recebe `palavra_dia`. app/api/views.py:1540. É possível conservar seu vocabulário de 11 estados e o rótulo específico, evitando alterar as escolhas gravadas de CelulaDia. app/ponto/status_dia.py:35,83; app/escala/models.py:2096.

**Achado adicional:** cartão de período livre, fora da competência exata e fora da lavratura parcial, ainda conserva falta oriunda do motor. A exclusão financeira em `_parcelas_de_falta` sozinha não corrige esse caminho. app/ponto/services/espelho.py:1353; app/relatorios/cartao_pela_celula.py:390,429.

## 3. A 8069

- O motor calcula as duas pontas contra os marcos previstos. app/ponto/motor_calculo_v2.py:2437,2643.
- Soma os minutos de atraso e antecipada dos períodos. app/ponto/motor_calculo_v2.py:380,384.
- O mensal grava as horas e o DiaPago distribui as parcelas diárias. app/ponto/services/fechamento.py:1288; app/ponto/services/dia_pago.py:196,283.
- `rubrica_atraso_parcial` soma atraso e antecipada na 8069. app/folha/export.py:454,470,519.

Sem entrada, o pareador retorna anomalia. Sem saída, o período aberto retorna antes da apuração de pontualidade. app/ponto/adaptador_motor.py:64; app/ponto/motor_calculo_v2.py:3218,3369,3680.

Também pode zerar quando os dois marcos divergem mais de três horas, quando inexiste previsto válido ou quando há abono integral vencedor. app/ponto/motor_calculo_v2.py:2358,2429,1250.

**Lista ao DP pela sonda fornecida:**

| Competência | Dias sem par fechado ou ambas as pontas zeradas |
|---|---:|
| 12/2026 | 0 |
| 01/2027 | 0 |

Fonte: sonda fornecida [nao verificado].

O único caso aprovado da 12 é col558, empresa 2, 21/11/2026, batidas 18:57E e 21:53S, antecipada 543,6 minutos. A saída órfã de 20/11 aparece na janela da sonda, em outro dia. [nao verificado]

## 4. Caso de origem — 04/12/2026

1. Previsto de 480 minutos, trabalhado de 360 após a pausa.
2. A saída às 15h perante o marco das 17h produz 120 minutos de antecipada. app/ponto/motor_calculo_v2.py:2643.
3. A tolerância efetiva é 10 minutos. Ultrapassada, considera o desvio integral. app/ponto/motor_calculo_v2.py:60,2433.
4. O teto de pontualidade admite os 120 minutos que faltaram à jornada. app/ponto/motor_calculo_v2.py:1402,1418.

| Rubrica | Hoje | Depois |
|---|---:|---:|
| 8792 | 1 dia | 0 |
| 8069 | 2,00 horas | 2,00 horas |
| Minutos de falta, se lançados 120 | 120 | 0 |

Fundamento: app/folha/export.py:163,203,269,470,519.

Depois, as duas horas aparecem uma única vez na conta financeira. A tolerância permanece a mesma. Prova executada do caso [nao verificado].

## 5. Dois lançamentos no dia

Considere dia alcançado, registros aprovados, `S` minutos lançados de antecipada, `A` de atraso e `F` de falta.

| Caso | Hoje, 8792 e minutos de falta | Depois |
|---|---|---|
| Saída antecipada + falta vencedora | 2 dias, S + F | 1 dia, F |
| Saída antecipada + abono integral vencedor | 1 dia, S | 0 dias, 0 minutos |
| Atraso + saída antecipada | 2 dias, A + S | 0 dias, 0 minutos |
| Saída antecipada sem minutos | 1 dia, 0 minutos | 0 dias, 0 minutos |
| Saída antecipada sem batidas | 1 dia, S | 0 dias, 0 minutos |

Fundamento: app/folha/export.py:117,155,163,203,234.

A 8069 continua seguindo as batidas. No segundo caso, o abono integral zera a pontualidade. No último, sem par, a 8069 pode ficar zerada. app/ponto/motor_calculo_v2.py:1250,3218; app/folha/export.py:470.

A falta verdadeira permanece mesmo que a saída antecipada seja outro lançamento do dia. O desempate da cobertura permanece vigente. app/folha/export.py:156; app/ponto/turnos.py:2872.

## 6. DSR e absenteísmo

O DSR do motor considera dias obrigatórios, trabalho e datas justificadas. Não consome as datas financeiras da 8792. app/ponto/motor_calculo_v2.py:3039,3065,3070; app/ponto/services/fechamento.py:951.

Uma saída antecipada em dia sem nenhuma batida pode continuar afetando o DSR pela ausência de trabalho e de abono. app/ponto/motor_calculo_v2.py:3065.

O relatório de absenteísmo agrupa por tipo e conta ocorrências e dias ocupados. Preservar sua porta atual mantém atraso e antecipada. app/relatorios/views.py:214-224; app/folha/export.py:167.

## 7. Férias

O157 declara expressamente os dois tipos como parciais. app/docs/BACKLOG.md:1628.

A consulta de férias seleciona exclusivamente `tipo='falta', status='aprovada'`. Os dois códigos sequer chegam à contagem. app/ferias/models.py:145-152. O direito deriva de `faltas_periodo`. app/ferias/services.py:408.

## 8. Competências

`falta_alcancada` usa o mês/ano do fim da janela da empresa, compara com o horizonte e consulta a guarda. app/folha/export.py:130-140; app/ponto/janelas.py:71.

| Competência | Resultado com horizonte padrão |
|---|---|
| 09/2026 | Falso, também consta na guarda |
| 10/2026 | Falso |
| 11/2026 | Falso |
| 12/2026 em diante | Verdadeiro, salvo guarda ou chave própria posterior |

A chave própria é o CNPJ. Se cadastrada com `2027-01`, dezembro conserva a regra antiga. O mapa está vazio na cópia. app/folha/export.py:131,139.

O gravado de setembro continua protegido. Outubro e novembro permanecem fora do recálculo desta obra, e eventual leitura viva conserva as parcelas antigas pelo horizonte. app/ponto/services/fechamento.py:39,654; app/folha/export.py:140.

TXT entregue antes do pouso exige verificar a empresa e fixar o horizonte correspondente. A situação real de entrega não consta da sonda. [nao verificado] [nao verificado]

## 9. Testes existentes que precisam mudar [nao verificado]

- `test_F3_rateia_antes_de_retirar_e_preserva_multiplicidade` — atraso de 20 minutos acrescenta hoje uma data repetida e transforma 480 em 500 minutos. Depois, uma data e 480 minutos. app/folha/tests/test_falta_coberta_por_abono.py:124-125.
- `test_F4_so_falta_e_so_abono_integral` — espera 440 minutos e uma data para cada um dos cinco tipos sobrepostos a folga. Retirar somente atraso e saída antecipada dos resultados esperados. app/folha/tests/test_falta_coberta_por_abono.py:127-135.

Preservar `test_falta_atraso_e_saida_antecipada_descontam`, que afirma o efeito do catálogo, e `test_evento_8069_soma_atraso_e_antecipada`, que afirma a soma das horas. app/ponto/tests/test_catalogo_ausencias.py:39; app/folha/tests/test_export_8069_antecipada.py:22.

Outras asserções indiretas em toda a suíte [nao verificado]. [nao verificado]

## 10. Processo antigo

Durante a janela entre merge e recarga, processos com `export.py` antigo em memória podem continuar incluindo o dia na 8792, enquanto processos novos já o retiram. A lavratura antiga também pode continuar gravando os minutos antigos. app/folha/export.py:163,922; app/ponto/services/fechamento.py:1182.

Um import tardio do novo auxiliar pode produzir `ImportError` contra módulo antigo. O checador existente deve rodar depois do commit e antes da VM. bin/import_tardio_contra_o_ar.py:3-21; app/docs/LEIS.md:776.

Merge, recarga e regravação devem ocorrer no mesmo marco. .claude/skills/raias-e-pouso/SKILL.md:63,79; .claude/skills/dinheiro-e-exportacao/SKILL.md:32.

## 11. Teto

Estimativa de linhas alteradas, sem diff construído [nao verificado].

| Trabalho | Produto | Teste | [nao verificado]
|---|---:|---:|
| Regra e contagem por registro | 9 | 30 |
| Status, palavra, calendário e Gestão de campo | 19 | 34 |
| Cartão livre e preservação das decisões | 12 | 20 |
| Vigência, TXT, rescisão e DSR | 0 | 34 |
| **Total estimado** | **40/30** | **118/110** |

Para caber no teto atual, teriam de sair leitores visuais ou o tratamento do cartão livre. Ambos fazem parte do aval. Portanto, devolver o número ao Ronald. CLAUDE.md:9,37.

## 12. Arquivos, REDs e defeitos plantados

Produto previsto: `app/folha/export.py`, `app/ponto/status_dia.py`, `app/ponto/services/dia_decidido.py`, `app/colaboradores/services/calendario.py`, `app/core/views_gestao_campo.py`, `app/templates/core/_gestao_campo_pessoa.html`, `app/relatorios/cartao_pela_celula.py`. [nao verificado por diff]

REDs propostos em `app/folha/tests/test_falta_coberta_por_abono.py`, aproveitando suas fixtures [nao verificado]:

- `test_parcial_origem_8069` — caso de origem e equivalente com atraso, 8792 zerada e 8069 correta.
- `test_parcial_sem_minutos_e_sem_batidas` — nenhum dia financeiro e decisão preservada.
- `test_parcial_com_falta_e_abono` — cinco combinações, suspensão e acompanhante preservados.
- `test_parcial_horizonte_empresa_guarda` — competências antigas, chave própria e guarda.
- `test_parcial_leitores` — TXT mensal, rescisão, cartão livre, espelho e palavra.
- `test_parcial_dsr_absenteismo_ferias` — repouso pela cobertura, ocorrência por tipo e férias preservados.

Oito defeitos a plantar em cópia de teste, sem alterar produção [nao verificado]: [nao verificado]

1. Retirar apenas antecipada.
2. Retirar apenas atraso.
3. Retirar todos os tipos parciais.
4. Retirar somente registros com minutos positivos.
5. Ignorar horizonte ou guarda.
6. Retirar a falta verdadeira sobreposta.
7. Reabrir o dia decidido ao retirar sua parcela financeira.
8. Corrigir a 8792 e conservar a palavra `Falta` na Gestão de campo.

## 13. Quem recalcular no pouso [nao verificado]

**12/2026:** col558, empresa 2, 21/11/2026. A 8792 perde um dia. Os minutos de falta já estão zerados pela sonda. O DiaPago pode mudar no detalhe, pois hoje grava `falta_min: 0` quando existe a parcela. app/ponto/services/dia_pago.py:292-295,365. A existência efetiva desse detalhe no gravado [nao verificado].

**01/2027:** nenhuma pessoa na sonda fornecida. [nao verificado]

Recálculo somente após nova sonda e confirmação de competência elegível, pela porta `recalcular_fechamento_mes`, com `colaborador_ids=[558]`. app/ponto/services/fechamento.py:654.

**AVISO AO RONALD:** a sonda contém cinco pessoas e 887 minutos nas competências 10, 11 e 12. Pela vigência, somente uma pessoa e um dia da 8792 são alcançados, com zero minuto de falta a retirar. [nao verificado]

O corte anterior consta em app/docs/CORTES.md:3322,3353. Usei o novo aval fornecido no pedido. Os arquivos dos anexos e o repositório Git estavam indisponíveis na cópia, e a conferência foi feita com `rg` e `sed`. Nenhum teste foi executado.

PERGUNTAS DE LEI: 0

## 30/12 17:10 · sessao c13988753b3f · - · - · origem=Ronald (tmux)

**Folha**. O prazo opcional pode ser guardado em `porta['prazo_documento']`, convertido para ISO em `_acao_publicada`, e viajar dentro de `tarefas_retencao[].acao`. As fotos já persistem o dicionário inteiro, sem migration. `tarefa_do_dia.py:1234-1244`, `portas_retencao.py:149-153,405-411`, `fora_da_folha.py:255-293`, `retrato_folha.py:1448-1470`, `models.py:455-459`.

- Frase única em `texto_das_portas_gravadas`, reaproveitando símbolo existente e evitando importações incompatíveis com processos antigos. `portas_retencao.py:477-480`.
- Linha Folha, Retrato, PDF e raio-X compartilham `_rotulo_do_dono_publicado`. Acrescentar frase do prazo mesmo com dono único, preservando quantidades e cores. `retrato_folha.py:640-645,680-682,1056-1059`, `_gestao_lista.html:38`.
- Gaveta necessita liberar as guardas de dono único quando existir prazo gravado, conservar a leitura vigente do app e publicar a frase no lugar de Responder no app apenas enquanto a porta vigente ainda representa espera. `retrato_folha.py:587-608,1228-1243,1293-1320`. A consulta individual também apresenta a frase, `fora_da_folha.py:358-364`.
- Foto velha sem prazo mantém apresentação anterior. Campos opcionais com `.get` permitem coexistência entre processos e fotos; relavrar logo após publicação. `models.py:419-427`, `lavrar_retrato_folha.py:65-79`.
- O dia com documento pendente permanece sem verbo administrativo e fora da contagem de botões faltantes. `portas_retencao.py:211-221,249-275`, `retrato_folha.py:1215-1216`.

Estimativa de 29–33 linhas de produto para a Folha, além do juiz. Testes propostos, aproximadamente 119 linhas no conjunto, conforme referências enviadas ao agente principal. Contagens finais dependem da construção [nao verificado]. [nao verificado]

Duas janelas de testes excederam a dieta de aproximadamente 120 linhas. Nenhum arquivo foi alterado. [nao verificado]

## 30/12 17:10 · sessao 791e008a956b · - · - · origem=Ronald (tmux)

O juiz perde o dono em `app/chamados/services/tarefa_do_dia.py:839-841`, pois só reconhece o colaborador com ação `RESPONDER` e pergunta pendente. A entrega de documento já existe nas linhas 332-333. O fio fica `nada` nas linhas 862-863.

A cura pode entrar imediatamente antes do retorno da linha 810, após os retornos do Resolver dia e da ação DP. O prazo vem da ausência carregada, com comparação inclusiva por `_hoje(self.agora)` (`app/chamados/veredito_lavrado.py:95-104`; `app/ponto/services/ausencia.py:1452-1457`). Publicar o prazo exclusivamente na nova rota evita alterar as frases existentes.

Os testes de degrau L10 e C10 continuam afirmando ausência de dono sem prazo (`app/chamados/tests/test_e3_degrau_dono_e_porta.py:95-98`, `:156-159`). O RED necessário exercita a carga completa com prazo válido.

Os seis dias da sonda correspondem ao aval. Col284 permanece sem dono, pois não apresenta ação de entrega. O total observado passa de sete para um sem responsável. O universo completo permanece [nao verificado].

## 30/12 17:09 · sessao eded7207fb33 · FOLHA-GESTAO-ETAPA-4 · leitura · origem=Code

RESUMO: achado | bloqueia 1 | saldo 3 | cabe sim | saida redesenhar | proximo: distinguir o recorte do ato | onde: app/templates/folha/gestao.html:58

### 1. mesma classe? sim

- x_3: «a releitura conserva a competência original e pode marcá-la como resolvida» após decisão na competência vizinha. `app/templates/chamados/partials/_js_resolver_gaveta.html:61`.
- x_1: «a correção elimina uma marca legítima» após decisão na própria competência. `app/templates/folha/gestao.html:58`.
- A mesma classe é a atribuição da decisão à competência errada. A volta criou uma regressão bloqueante. `CLAUDE.md:166,222`.
- **Impacto:** 35 das 360 pessoas examinadas têm zero caso e ao menos um dia oferecido. Aproximadamente 55 de 566 por extrapolação. Decisões efetivamente realizadas e minutos afetados [nao verificado]. Fonte: anexo x_2.
- Há margem de 49 linhas de produto e zero de teste, conforme o teto informado. `app/docs/CORTES.md:3791`.

### 2. Atos e avisos atuais

`G` abaixo significa `app/templates/chamados/partials/_js_resolver_gaveta.html`. Em todos os atos, perda da resposta produz `erro`, `incerto=true`. G:105,116,151.

| Ato | `tipo` / `decisao` na Folha | Alcance |
|---|---|---|
| Decisão de caso | sucesso ou recusa / true | Caso do recorte; pergunta pode ter dia próprio. `app/chamados/views_resolver.py:527,656,691` |
| Coletivo | sucesso, aviso ou erro / true, salvo envio de perguntas | Caso, perguntas escolhidas ou escala inteira. `app/chamados/services/resolver_caso.py:274,332,356,389` |
| HE | sucesso, aviso, info ou erro / true | Dia ou lote de `dias`, limitado pelo recorte oferecido. `app/chamados/services/resolver_he.py:78,86,92` |
| Resolver dia | sucesso, aviso ou erro / true | `data` ou `datas` efetivamente julgadas. `app/ponto/views.py:3609,3660,3692` |
| Cobrança | sucesso ou aviso / false | Dia cobrado ou chamado. G:233-235; `app/chamados/views_cobrar.py:438` |
| Validação integral | sucesso ou aviso / true | Perguntas aceitas e materializadas, inclusive pares. G:128-135; `app/chamados/services/validacao.py:1418` |
| Troca de plantão | sucesso ou erro / true | Dois dias da permuta, inclusive ao desfazer. G:388-409; `app/ponto/services/troca_de_plantao.py:90` |
| Conversa ou só responder | sucesso / false | Chamado. G:125,233-235 |

### 3. Regra

Após decisão confirmada na competência da Folha, com zero casos na releitura, mostrar a marca até recarregar a página. `app/docs/CORTES.md:3785`; `app/templates/folha/gestao.html:48-61`.

| Ato | Zero antes | Zero depois | Nova marca |
|---|---|---|---|
| Decisão própria | Sim ou não | Sim | Sim |
| Decisão própria | Sim ou não | Não | Não |
| Decisão vizinha | Sim ou não | Sim ou não | Não |
| Cobrança ou conversa | Sim ou não | Sim ou não | Não |
| Resposta incerta | Sim ou não | Sim ou não | Não |

### 4. Menor desenho

Hoje `aviso.decisao` identifica o gênero do ato; `showToast` traz apenas `tipo` e `msg`. Falta identificar o alcance. G:233; `app/core/respostas.py:179`.

A janela correta já vem de `janela_fechamento`, pela empresa da pessoa. Basta transportar suas duas datas e as datas do ato. `app/chamados/views_resolver.py:527,602`.

**Trocas propostas, sem recalcular competência:**

- `app/templates/chamados/partials/_resolver_pessoa.html:10` — acrescentar junto a `data-folha`:
  `data-periodo-de="{{ periodo_de|date:'Y-m-d' }}" data-periodo-ate="{{ periodo_ate|date:'Y-m-d' }}"`.
- No mesmo arquivo, :170,187, acrescentar `data-dias-ato="{{ aberto.pergunta.data_evento|date:'Y-m-d' }}"` quando `ato.ocultos.pergunta_id` existir.
- Em :199, registrar em `data-dias-ato` os dias de `ato.dias`, `ato.conferencia` ou `ato.proposta`, quando presentes.
- `app/templates/ponto/partials/_troca_de_plantao.html:13` — acrescentar `data-dias-ato="{{ feita.dias|join:' ' }}"` ao formulário de desfazer.
- G:156 — acrescentar a leitura do alvo antes de gravar:

```js
function diasDoAto(form, espelho) {
  const dados = new FormData(form);
  if (dados.has('dias')) return dados.get('dias').split(',').map(d => d.split(':')[0]);
  if (form.hasAttribute('data-dias-ato')) return form.dataset.diasAto.split(' ').filter(Boolean);
  if (!espelho) return null; // Ato sobre o caso do recorte.
  const origem = form.closest('[data-popover-painel]')?.popoverOrigem || form;
  return [...dados.getAll('datas'), dados.get('data'), dados.get('dia'),
    dados.get('outro_dia'), origem.closest('[data-celula-dia]')?.id.slice(-10)].filter(Boolean);
}
```

- G:229,232 — antes do POST, `const dias = diasDoAto(form, espelho);`; depois da resposta, `if (!Object.hasOwn(aviso, 'dias')) aviso.dias = dias;`.
- G:405 — capturar `diasDoAto(form, true)` antes do `loadend` e incluí-lo no aviso da troca.
- `app/chamados/views_resolver.py:384` e G:135 — devolver `dias` das referências em `aceitas` e `materializadas`, preservando esse campo no aviso JSON. A resposta já identifica essas referências em `app/chamados/services/validacao.py:1418`.
- `app/chamados/services/acoes_disputa.py:294-308` e `app/core/respostas.py:123,179` — permitir `dias` opcional no toast e preenchê-lo pelos `carimbadas_do_ato`, pois a seleção pode ter recusas.
- `app/templates/folha/gestao.html:58` — retirar `secao.dataset.totalCasos !== '0'` e substituir a condição pela seguinte:

```js
const dentro = aviso.dias === null || aviso.dias?.some(d =>
  d >= secao.dataset.periodoDe && d <= secao.dataset.periodoAte);
if (nova.dataset.folha && nova.dataset.totalCasos === '0' &&
    aviso.tipo === 'sucesso' && aviso.decisao && !aviso.incerto && dentro) {
```

### 5. Testes e teto [nao verificado]

Em `app/folha/tests/test_smoke_gestao_folha.py`:

- :639,687-699 — antes, uma HE. Depois, duas HEs e um laço pelos resultados `['1','0']`. Conferir ausência da marca na primeira decisão e sua presença antes do espelho na última. Acréscimo de duas linhas do laço.
- :724-731 — mudar o corte da Sul para 10, congelar os pedidos em 09/12 e criar células em 09/11 e 10/11. Acréscimo de três linhas.
- :747-765 — substituir `semMarca` por `conferirMarca(..., marca=false)`, com igualdade entre visibilidade e `marca`. Repetir o laço existente para ambos os dias, navegando à competência anterior somente para 09/11.
- Cobrar nos dois dias deve dar falso. Decidir 09/11 deve dar falso; decidir 10/11 deve dar verdadeiro, ambos partindo de zero. Preservar conversa, resposta perdida, foto e releitura. :675-782.
- **Saem cinco linhas:** os dois `return;` finais dos ramos (:673,708), `tela = reverse(...)` (:646) e as duas variáveis de rota (:735-736). Incorporar as três expressões nos respectivos usos.

O desenho cabe nas 49 linhas restantes de produto por estimativa. Contagem do diff final, RED, defeitos plantados e navegador [nao verificado].

**Saldo:** guarda individual de visibilidade, espelho semanal de HE e demais provas pendentes dos laudos. Revalidação [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 17:09 · sessao 24dd3d9f83cc · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os REDs e mutantes | onde: app/ponto/services/checar_ausencia.py:24

Cura entregue na cópia, sem commit. [nao verificado]

- **A-1** — Lista única de ativos e afastados, ordenada por nome. A tela conserva sua recusa. `app/ponto/services/checar_ausencia.py:14`, `app/ponto/views.py:2525`, `:2562`.
- **A-2** — Prévia e confirmação consultam o banco. A confirmação recusa com `AusenciaInvalida`. `app/ponto/services/checar_ausencia.py:24`, `:51`.
- **A-3** — Frase solicitada nas duas recusas. `app/ponto/services/checar_ausencia.py:25`, `:52`.
- **A-4** — Importação no topo da view, sem dependência circular identificada na leitura. `app/ponto/views.py:10`.
- **A-5** — Escritor comum e demais ações preservados no diff. `app/ponto/services/ausencia.py:391`, `app/core/intake.py:108`.

**Conta contra a BASE** — 10/10 linhas de produto e 15/15 de teste. `git diff --check` passou. [nao verificado]

**Quatro mutantes a plantar**

| Defeito | Teste que deve falhar | [nao verificado]
|---|---|
| Apagar a recusa na prévia | `test_RED_ausencia_desligado_na_previa` — `app/core/tests/test_haiku_cirurgico.py:109` |
| Apagar a recusa na confirmação | `test_RED_ausencia_desligado_antes_do_sim` — `:113` |
| Consultar a situação do objeto antigo na confirmação | Mesmo teste — `:118` | [nao verificado]
| Retirar afastado da lista | `test_MORDE_golden_ausencia` — `:94` |

Testes escritos primeiro. Suíte, RED na BASE e mutantes pendentes de certificação pelo Code [nao verificado]. [nao verificado]

## 30/12 17:09 · sessao 3ada26a42a45 · - · - · origem=Ronald (tmux)

- A Folha lê `fio` do envelope quando há rota (`app/folha/fora_da_folha.py:90-96`). A regra deve publicar `colab`, `porta_app`, fila vazia, após Resolver e DP (`app/chamados/services/tarefa_do_dia.py:808-809,1223-1244`).
- `dias_por_fio` passa seis dias de `nada` para `colab`. O contador de pessoas por grupo depende dos demais dias (`app/folha/fora_da_folha.py:264-297`). Total de bloqueados permanece (`app/folha/retrato_folha.py:151-159`).
- Vigias passam a contar porta viva e porta_app. Podem diminuir `fio_morto`, `fio_morto_alcance`, `total` de furos sem canal, `calados` e `roteados`. Quantidades exatas dependem dos respectivos universos, ausentes na sonda (`app/chamados/services/vigia_fio.py:391-410,644-665,696-702`; `app/chamados/services/furo_sem_canal.py:98-118`; `app/folha/vigia_retido_calado.py:73-97`).
- Pauta dos discordantes e beco C11 deixam de incluir esses dias, quando elegíveis, por lerem a porta publicada (`app/ponto/services/pautas_dos_discordantes.py:87-96`; `app/escala/services/cadastro_realidade.py:552-559`).
- Gestão de campo e app leem ações por pergunta. Calendário lê instâncias e validações. Nenhuma dessas fontes muda (`app/core/views_gestao_campo.py:88-105,187-203`; `app/api/views.py:2511-2526`; `app/colaboradores/services/calendario.py:150-170,272-275`).
- Cobrar todos seleciona chamados vivos cujo verbo é `cobrar`, calculado pelo crédito de perguntas sem resposta. A confirmação recalcula a seleção e revalida sob trava. O novo dono não muda créditos nem verbos (`app/chamados/services/raiox.py:164-190`; `app/chamados/catalogo/natureza.py:43-73`; `app/chamados/views_cobrar.py:67-92,173-183`). O Resolver utiliza o mesmo verbo (`app/chamados/services/resolver.py:32,42-56`).
- Os testes L10 e C10 afirmam ausência de dono para ação sintética de entregar documento **sem prazo**. Devem conservar a expectativa e ganhar um teste de prazo futuro após a decisão final (`app/chamados/tests/test_e3_degrau_dono_e_porta.py:95-98,156-159`). O mutante histórico de promover toda ação do colaborador continua pertinente (`app/chamados/tests/e3_degrau_mutantes.py:48-49`).
- O prazo inclui o próprio dia do vencimento (`app/ponto/services/ausencia.py:1447-1471`). A API de anexo existe, mas a oferta do botão depende de chamado `ausencia_colab` (`app/api/views.py:1046-1066,3076-3135`). A interface nativa está [nao verificado].

## 30/12 17:07 · sessao 0cb40f7299a5 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 10 | saldo 1 | cabe nao | saida C | proximo: encerrar pelo item (3) | onde: CLAUDE.md:277-281

## 1. Os seis achados

**1 — Pergunta ressuscitada após transferência. MESMA CLASSE: SIM.**

- x_4: “Após transferência, a pergunta guardada pode voltar a viver”. x_1: “pergunta anteriormente calada pela tranca financeira não entra no alcance do arquivo”. A cura anterior alcançou apenas as perguntas selecionadas como vivas. `app/chamados/juizes.py:1208-1241`, `app/chamados/services/competencia_trancada.py:265-274`.
- A dependência da empresa atual já existia na tranca financeira. Perder o silêncio de um arquivo expressamente confirmado é defeito novo. `app/chamados/juizes.py:1230-1241`.
- Produtor: edição do cadastro pelo administrador. A medida registra 160 edições em 90 dias. Quantas foram transferências [nao verificado]. `app/colaboradores/views.py:1599,1634`.
- A pergunta reaparece no atendimento. O arquivo continua ativo. A correção posterior pode alcançar batidas. Alteração efetiva de folha ou TXT [nao verificado]. `app/chamados/services/pergunta_no_app.py:71-72`.
- **BLOQUEIA**, por entrega obrigatória não cumprida. `CLAUDE.md:168`. Cura conjunta com o ponto 2, abaixo.

**2 — Dois arquivos capturam o mesmo chamado. MESMA CLASSE: SIM.**

- x_4: “O chamado fica preso a dois arquivos”. x_1: “uma transferência permite que outra empresa capture o mesmo chamado ainda vivo”. Mudou o percurso, permaneceu a duplicidade. `app/chamados/services/competencia_trancada.py:196-205`.
- Nasce com o arquivo. A tranca financeira possui conferência da empresa relida na porta da disputa. `app/chamados/models.py:2293-2304`.
- Produtor: administrador confirma o arquivo, ocorre transferência e outro administrador arquiva na empresa de destino. São sete empresas e 160 edições cadastrais na medida fornecida. Frequência dessa combinação [nao verificado].
- Dois alcances e duas trilhas mensais podem disputar a devolução do mesmo chamado. Alteração financeira direta [nao verificado]. `app/chamados/services/competencia_trancada.py:279-289,399-408`.
- **BLOQUEIA**, por “mistura dado em silencio”. `CLAUDE.md:166-167`.

**Uma cura para a classe 1–2.**

O alcance deve guardar os PKs das perguntas do mês antes do silêncio financeiro e impedir que outro arquivo ativo capture os mesmos registros. `app/chamados/services/competencia_trancada.py:196,265-281`.

- Em `:265-267`, carregar primeiro `perguntas_do_mes`, mantendo o filtro de empresa e datas. Entregar essa lista ao C6 para selecionar as disputas.
- Em `:274`, guardar `perguntas=[p.pk for p in perguntas_do_mes]`.
- Em `:196`, retirar o filtro `empresa_id=empresa_id` e indexar os alcances por `(empresa_id, ano, mes)`.
- Em `:203,205`, usar a chave completa para excluir outro arquivo e somente `(ano, mes)` para devolver a listagem.
- Excluir também perguntas pertencentes a outro arquivo ativo antes de gravar o alcance. Estimativa conjunta de **10 linhas de produto** [nao verificado].
- Uma recusa de transferência enquanto o encerramento roda fecharia o ponto 2. Para fechar o ponto 1 precisaria durar enquanto o arquivo estivesse ativo, inclusive após o processo terminar. Essa restrição cadastral ampla carece de aval. `app/chamados/services/competencia_trancada.py:283-292`.

**3 — Alteração individual de fechado para resolvido. MESMA CLASSE: SIM.**

- x_4: “devolver um chamado individual pelo seletor de status”. x_1: “mudar um chamado arquivado de fechado para resolvido”. Ambos furam a proteção mensal. `app/chamados/models.py:158-164,192-228,511-515`.
- A transição humana já existe. O dano ao vínculo com o arquivo é novo. O [nome] pode executar a passagem. `app/chamados/catalogo/motor.py:151-159`.
- A medida mostra 18 trocas de status, seis para resolvido, e 557 registros arquiváveis de batida fora da escala leve. Esta última é uma origem dos chamados de auditoria. `app/api/views_core.py:712-732`. Interseção entre esses números [nao verificado].
- A via vira `admin`, com trilha de estado. Devolver procura exclusivamente a via mensal e perde o chamado. `app/chamados/models.py:290,340-347,514`, `app/chamados/services/competencia_trancada.py:399-405`. Dano financeiro [nao verificado].
- **BLOQUEIA**, por regressão e entrega obrigatória. `CLAUDE.md:167-168`.
- Cura estimada em **4 linhas**: em `models.py:158-164`, levar a releitura sob trava e a recusa `if self.via_encerramento == 'competencia_arquivo':` para antes da bifurcação por destino. Preservar a guarda de estado concorrente.

**4 — Disputa mista libera regularização. MESMA CLASSE: SIM.**

- x_4: “Arquivar fecha disputa e dispara [...] a retomada de regularização externa confirmada”. x_1: validar a pergunta mais nova fecha pelo motivo `veredito`. A cascata indireta sobreviveu. `app/chamados/services/materializacao.py:2362-2379`.
- A cascata existe na tranca financeira. O arquivo cria outra causa de silêncio, inclusive em mês sem tranca. `app/chamados/signals.py:135-158`.
- Produtor: administrador arquiva o mês antigo e depois valida a pergunta nova da disputa mista. A medida encontrou duas regularizações confirmadas aguardando e duas disputas abertas dessas pessoas. Quantas são mistas [nao verificado].
- O fechamento ordinário pode liberar criação, correção ou remoção de batidas. Devolver o arquivo não desfaz a regularização. Há trilha de fechamento e de materialização. `app/chamados/services/regularizacao_ext.py:117-156,200-228`, `app/chamados/models.py:2452`. Folha e TXT efetivamente alterados [nao verificado].
- **BLOQUEIA**, pela regra (b) e pela prova expressamente exigida no aval. `app/docs/CORTES.md:3996`, `app/docs/PROMPTS.md:4687`.
- Cura na origem: em `models.py:2350`, fazer a porta distinguir o fechamento ordinário dependente do silêncio do arquivo e atribuir `FECHOU_COMPETENCIA_ARQUIVO` antes do save. As guardas dos sinais passam a valer. Estimativa de **5 linhas** para o trecho, suficiência para todos os casos [nao verificado].

**5 — Devolução transforma registrados em cobrança. MESMA CLASSE: NÃO.**

- x_4 tratava da possibilidade de devolver individualmente. x_1 trata do estado gravado na devolução mensal. `app/chamados/models.py:158-164,1570-1584`.
- A transformação para `em_analise` já existe na reabertura financeira. O arquivo amplia sua incidência. `app/chamados/catalogo/motor.py:114`.
- Produtor: administrador clica Devolver. Dos 2.998 arquiváveis da medida, 1.221 são abertos e 561 registrados. São **1.782 (59,4%)** com estado anterior diferente.
- Os 561 registrados passam a integrar a cobrança, contrariando a distinção vigente do catálogo. `app/chamados/catalogo/motor.py:25-30`, `app/chamados/services/painel.py:183-184`.
- O contrato diz “Devolver traz o mes de volta” e preserva a aprovação. O aval mantém esse contrato. `app/docs/CORTES.md:3996`, `app/docs/PROMPTS.md:4665,4687`.
- **O estado anterior já está na trilha**, em `antes={'status_local': status_antes}`. A devolução ignora esse valor. Cuidado: a trilha é best-effort e a captura antecede a releitura do fechamento. `app/chamados/services/competencia_trancada.py:313-325,408`, `app/core/observ.py:94-110`.
- **BLOQUEIA**, por corrupção silenciosa da classificação da fila. Efeito financeiro direto [nao verificado]. `CLAUDE.md:166-168`.
- Cura: capturar o status sob trava, tornar estrita a trilha mensal e recuperar o estado daquele encerramento na devolução. Em `models.py:1574`, usar o estado anterior validado em `VIVOS` na chamada existente de `_gravar_estado`. Estimativa de **12 linhas** [nao verificado].

**6 — Queda entre confirmação e encerramento. MESMA CLASSE: NÃO.**

- x_4 identificou a janela da duplicidade concorrente. x_1 identifica a interrupção nessa janela, mesmo com um único administrador. `app/chamados/services/competencia_trancada.py:283-292,313-326`.
- A tranca financeira já confirma antes do disparo best-effort e também usa processo separado acima de 100 ações. `app/ponto/services/fechamento.py:1805-1813`, `app/chamados/services/competencia_trancada.py:48,430-449`.
- A medida contém 2.998 arquiváveis. Quantos meses ultrapassam 100 ações e frequência de quedas [nao verificado].
- **Repetir Arquivar pelo servidor retoma os chamados remanescentes:** preserva o instante, soma o alcance e seleciona os ainda vivos. `app/chamados/services/competencia_trancada.py:208-215,279-292`.
- A tela oferece Devolver assim que o estado mensal existe. A contagem é recalculada e pode ocultar remanescentes cuja competência mudou após o silêncio. O aviso de processo dura naquela abertura da gaveta. `app/chamados/views_arquivar.py:261`, `app/templates/chamados/partials/_arquivo_meses.html:15-19`, `app/templates/chamados/partials/_busca_arquivados.html:96`.
- O contador antigo mede somente trancas financeiras. Retomada automática do arquivo [nao verificado]. `app/chamados/services/competencia_trancada.py:457-479`.
- **BLOQUEIA**, por pronto obrigatório não cumprido. Alteração financeira pela queda [nao verificado]. `CLAUDE.md:168`.
- Cura mínima: oferecer **Retomar** junto de Devolver, usando a ação `arquivar` e conferindo o alcance gravado na prévia. Estimativa de **5 linhas** [nao verificado].

## 2. As quedas da prova

O arquivo `x_8_quedas.md` está ausente da cópia. Analisei os quatro grupos descritos no pedido. Demais quedas e seus rastreamentos [nao verificado].

**(a) Juiz e tarefa discordam — regressão na prova com ORM.**

- `PerguntaDisputa._nascer` agora consulta `dias_trancados(..., so_arquivo=True)` e aquece também o memo financeiro antes de existir a tranca. `app/chamados/models.py:3595-3597`, `app/chamados/juizes.py:1230-1238`.
- O teste cria a pergunta, grava a tranca e consulta a mesma instância dentro da mesma transação. A estampa permanece e o memo conserva a ausência anterior de tranca. `app/chamados/tests/test_e2_tarefa_do_dia.py:1137-1144`, `app/chamados/juizes.py:1332-1338`.
- Com tranca financeira já existente e leitura fresca, `_marcos_do_periodo` continua devolvendo `fechado_em`. Reprodução da sequência de memo nas portas de produção [nao verificado]. `app/chamados/juizes.py:1256-1263`.
- Cura: isolar a leitura de emissão em `with tranca_da_consulta([]):`, preservando o teste original. **3 linhas estimadas**. Bloqueia a suíte. `CLAUDE.md:175-176`. [nao verificado]

**(b) Consultas 59/56 e 96/92 — regressão de produto.**

- Os tetos estão expressamente registrados em `app/core/tests/test_selo_performance.py:153,262`.
- O novo custo identificável é a consulta global ao alcance a cada `dias_trancados` com perguntas, além da releitura em `carga_da_vida`. `app/chamados/juizes.py:1209-1213`, `app/chamados/services/carga_pergunta_viva.py:88-89`.
- A origem de cada uma das sete consultas excedentes [nao verificado], pois falta a captura SQL.
- A união financeira e mensal já usa uma consulta. Levar o instante do alcance guardado por PK como `Subquery` na seleção existente das perguntas do calendário e do fio, aproveitando a expressão de `raiox`. Reutilizar o lote da tarefa para o restante. `app/chamados/juizes.py:1262`, `app/colaboradores/services/calendario.py:734-738`, `app/chamados/services/fio.py:314-320`, `app/chamados/services/raiox.py:169-177`.
- Bloqueia pelo teto vigente. Economia e quantidade de linhas finais [nao verificado].

**(c) Warning da grade — dublê incompleto.**

- O ambiente extraído de `dias_trancados` carece de `CompetenciaArquivada`. A função nova procura esse nome quando recebe pergunta com PK. `app/ponto/tests/test_resolver_passa_na_frente.py:150-160`, `app/chamados/juizes.py:1211`.
- Antes/depois: acrescentar ao ambiente do teste `'CompetenciaArquivada': NS(objects=Mock(**{'filter.return_value.values_list.return_value': []})),`. **1 linha de teste.** [nao verificado]
- A grade captura exceções dessa leitura, emite warning e marca a oferta desconhecida. Em produção uma falha real da consulta também segue esse caminho. Ocorrência efetiva [nao verificado]. `app/colaboradores/services/calendario.py:759-761`.
- Bloqueia a prova. Preservar `assert_not_called()` do warning. `app/ponto/tests/test_resolver_f1a_grade.py:201`.

**(d) `m1_sem_retrato` — prova insuficiente até identificar o mutante.**

- O retrato por chamado ainda tem consumidor. Seu dia é usado para julgar o silêncio mesmo quando a competência recalculada muda. `app/chamados/juizes.py:2706-2715`.
- O teste guarda novembro e depois arquiva outubro antes de encerrar novembro. Assim, o mês recalculado também pode estar calado. `app/chamados/tests/test_arquivo_competencia.py:103-126`.
- Discriminar isoladamente novembro, deixando outubro livre, conferindo dia guardado e encerramento. A exclusão exata feita pelo mutante [nao verificado].
- Bloqueia a prova obrigatória. A exclusão do retrato exige primeiro demonstrar sua inutilidade. `CLAUDE.md:172,177-178`.

## 3. Conta e decisão

Contagem de bloqueios: seis contra-exemplos e quatro grupos da prova. Saldo: recibo do pouso nas três cascas, anteriormente identificado. `CLAUDE.md:166-178`, `bin/deploy.sh:302-351`.

- **A — Continuar.** 408/430 de produto e 579/580 de teste, conforme a contagem fornecida. Sobram 22 e 1. As curas estimadas dos seis somam 36 linhas de produto, compartilhando a dos pontos 1–2. Chegam a **444/430**, antes das quedas da prova. Medição final [nao verificado]. [nao verificado]
- **B — Reduzir.** Retirar Devolver elimina a operação do ponto 5, mas viola a devolução obrigatória e deixa os demais. Limitar a meses trancados conserva os problemas de transferência, estado, cascata e disparo. `app/docs/CORTES.md:3996`, `app/chamados/services/competencia_trancada.py:279-292,399-408`.
- **C — Encerrar a peça pela saída existente.** Zero linhas adicionais de produto e teste. Usar a gaveta existente e a lista ao DP. Os 166 chamados do passivo financeiro possuem aval específico para o comando existente. `app/chamados/views_arquivar.py:185`, `app/docs/PROMPTS.md:4665`.

**DECISÃO: C.** A lei determina que, estourado o teto, cabe reduzir ao que cabe ou encerrar pela saída do item (3). O aval também autorizou uma única volta para os quatro pontos anteriores e seus testes. `CLAUDE.md:270-281`, `app/docs/PROMPTS.md:4687`.

Ficam registrados os seis consertos, os quatro grupos da prova e o recibo do pouso. Cortes de testes que preservem todas essas provas dentro de 580 linhas [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 17:05 · sessao 4024a9f91f98 · ESPERA-O-ATESTADO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: dossie Codex | onde: app/chamados/services/tarefa_do_dia.py:815

(1) DONO — Segue. O corte emenda expressamente o criterio anterior de dono por acao alcancavel. A L-129 continua respeitada. app/docs/CORTES.md:841; app/docs/LEIS.md:151.

(2) FRASE — Segue. Publicar o prazo pelo juiz atende a regra do leitor unico. app/docs/LEIS.md:60; app/folha/retrato_folha.py:606.

(3) NADA SE PERDE — Segue. As prioridades existentes e a retencao podem ser conservadas. app/chamados/services/tarefa_do_dia.py:785; app/folha/fora_da_folha.py:119.

(4) COBRANCA — Segue. Cobrar todos seleciona pelo verbo `cobrar` do chamado. app/chamados/views_cobrar.py:175.

OBS 1 — Distinguir dono de porta alcancavel. O vigia conta as rotas publicadas pelo juiz. app/chamados/services/vigia_fio.py:644.
OBS 2 — O proprio dia do vencimento ainda vale. O escalonamento ocorre depois do prazo, na rotina das 08:41. app/ponto/services/ausencia.py:1456; app/config/crons.py:791.
OBS 3 — O dossie deve cobrir a frase nos dias mistos e quando ha somente esse dono. app/folha/retrato_folha.py:581; app/folha/retrato_folha.py:1293.
OBS 4 — Conferir a gaveta compartilhada com a Resolver, prevista na FOLHA-GESTAO-ETAPA-4, sem duplicar regra. app/docs/CORTES.md:3785.
OBS 5 — A abertura abaixo de 10 foi autorizada expressamente. A estratificacao, os 6 dias, os 3 colabs e os 0 minutos constam do aval, sem conferencia independente [nao verificado]. CLAUDE.md:214; CLAUDE.md:264.
OBS 6 — A vez da PARCIAL-NAO-E-DIA e o registro do botao de anexar no BACKLOG [nao verificado].

Rito compativel com mao unica, incluindo RED-CERTO, censos, suite certificada e leitura final. CLAUDE.md:163; .claude/skills/codex-e-agentes/SKILL.md:22; .claude/skills/suite-e-pistas/SKILL.md:46.

## 30/12 17:04 · sessao 686ecbef91cc · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: prova da 2B e brief da ausencia; causa em paralelo | onde: CLAUDE.md:175 [nao verificado]

**1. O280 — VERDE.** Teto de 37 testes expressamente liberado. A prova do dinheiro antes e depois respeita a L-110 e o aval de origem. app/docs/CORTES.md:3876-3877,4014.

- Obs. 1 — Usar o mesmo banco e horário nas duas rodadas e medir também o tempo da batida e do recálculo. Resultado financeiro e recontagem das 32 sobras [nao verificado]. app/docs/CORTES.md:3877.

**2. Ausência — VERDE.** A lista única atende à LEI-AKITA 2. A recusa no pedido do chat preserva o escritor comum às demais portas. CLAUDE.md:14-16, app/ponto/views.py:2525-2527, app/ponto/services/checar_ausencia.py:46.

- Obs. 2 — Reconsultar a situação gravada sob a ordem de travas existente, antes da escrita. Impacto em colaboradores e minutos [nao verificado]. app/ponto/services/ausencia.py:118-128,505.

**3. Botões — VERDE.** Os novos tetos e a volta adicional estão liberados pelo aval fornecido. O programa antigo recusa pedido sem `pergunta`. app/core/views_ia.py:889-891.

- Obs. 3 — A confirmação do botão deve viajar sem `pergunta=sim`, inclusive durante a troca de versões. app/core/views_ia.py:889-895.
- Obs. 4 — Exigir opus final com APROVA-DIFF, prova de concorrência e smoke nas duas cascas. app/docs/CORTES.md:3973, CLAUDE.md:177, .claude/skills/front-ui/SKILL.md:15-16.

**4. Causa, itens (3) e (4) — VERDE.** A separação, os tetos e a prioridade do português seguem o aval fornecido e preservam o escopo original. app/docs/CORTES.md:4081-4082.

- Obs. 5 — Traduzir somente na apresentação, preservando inclusive a frase lavrada e as notas de recusa. app/chamados/services/lista_resolver_lavrada.py:176-177, app/chamados/services/materializacao.py:1998-2007. Manter a prova de navegador em 1366 e 375. app/docs/CORTES.md:4093.

**Rito comum — Conforme.** Suite certificada, conferência elo a elo e merge com deploy no mesmo ato. app/docs/CORTES.md:4066, app/docs/LEIS.md:135, .claude/skills/suite-e-pistas/SKILL.md:18-27.

- Obs. 6 — Registro do aval novo na cópia, identidade Git e provas executadas nas árvores candidatas [nao verificado].

## 30/12 17:03 · sessao 5264ed22d84e · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie | onde: app/folha/export.py:143

(1) **Sem divergência.** A regra é coerente com a definição de falta da L-088 e com o desconto de pontualidade da L-093. A rubrica 8069 já soma atraso e saída antecipada. app/docs/LEIS.md:122, app/docs/LEIS.md:113, app/folha/export.py:470.

(2) **Sem divergência.** A autoridade compartilhada atende à L-002. O censo deve incluir os leitores que classificam pelo tipo. app/docs/LEIS.md:60, app/ponto/status_dia.py:325.

(3) **Sem divergência.** A emenda é restrita aos dois tipos autorizados. app/folha/tests/test_falta_coberta_por_abono.py:127.

(4) **Sem divergência.** Vigência por competência da empresa e preservação da guardada são coerentes com a regra anterior. app/docs/LEIS.md:839, app/folha/export.py:134.

(5) **Sem divergência.** A lista ao DP para casos sem par fechado respeita a L-099. app/docs/LEIS.md:124.

(6) **Sem divergência.** A porta existente permite recalcular por colaborador. app/ponto/services/fechamento.py:654, app/ponto/services/fechamento.py:761.

**O157:** sim. O literal diz: “para o art.130 contam falta + suspensao; atraso e saida antecipada sao parciais e NAO entram”. app/docs/BACKLOG.md:1628.

**Observações**

1. A abertura abaixo de dez pessoas está expressamente autorizada no corte fornecido. CLAUDE.md:214. Registro do novo aval na cópia [nao verificado].
2. Preservar a palavra “Sem turno pareado” onde a L-102 se aplica. app/docs/LEIS.md:130.
3. Conferir o horizonte por empresa antes do pouso. Situação efetiva das competências [nao verificado]. app/folha/export.py:129.
4. O dado fornecido informa presença de batidas. Quantidade de dias sem par fechado [nao verificado].
5. Recalcular somente em competência aberta, com reversão prévia, integridade da exportada, prova de frota e medida da porta após a regravação. .claude/skills/dinheiro-e-exportacao/SKILL.md:20, .claude/skills/dinheiro-e-exportacao/SKILL.md:30.

## 30/12 16:08 · sessao 14037555f9ef · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code validar suíte e mutante | onde: app/chamados/tests/test_arquivo_competencia.py:445

- **R-1:** Caso movido para `TransactionTestCase`, com cenário criado no `setUp` e verificação de autocommit. `test_arquivo_competencia.py:439-446`.
- **R-2:** Comparação integral dos registros de chamado, disputa, pergunta e trilha, além da ausência de `CompetenciaArquivada`. `test_arquivo_competencia.py:447-458`.
- **R-3:** Importação pelo caminho pontilhado e chamada efetiva de `operar_arquivo`. `test_arquivo_competencia.py:13,42`.
- **R-4:** Cenário compartilhado, fotografias do banco reutilizadas e asserções repetidas agrupadas. A análise AST confirmou os mesmos 25 casos.

**Linhas compensadas**

| Linhas na base | Consolidação na cópia |
|---|---|
| 99–102, 137–138, 163–164, 218–219 | Verificações agrupadas, com os mesmos valores esperados. |
| 265–269, 286–305 | Fotografias reutilizadas por `foto()`, na linha 26. |
| 335–337 | Contextos unidos na linha 334. |
| 380–387, 416–445 | Verificações de competências, respostas e permissões agrupadas. |

**Mutante RED:** retirar `transaction.atomic(durable=aplicar)` e desindentar seu corpo em `app/chamados/services/competencia_trancada.py:241`. A trava da linha 242 passa a executar em autocommit, provocando erro antes da falha de trilha esperada na linha 455 do teste. Essa conclusão decorre da leitura do código. Execução do mutante [nao verificado].

**Conta final:** 69 linhas adicionadas − 69 removidas = **zero**. Produto: zero linhas. Diff na cópia, sem commit. [nao verificado]

AST válida. Suíte e banco não executados, conforme solicitado. [nao verificado]

## 30/12 16:07 · sessao 7be3d4bb175f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: corrigir os seis contra-exemplos | onde: CLAUDE.md:166-171

**Os quatro pontos da volta**

1. **B1 — Origem fechada.** O PK guardado acompanha a pergunta após transferência, no C6 avulso, lote e créditos. `app/chamados/juizes.py:1208-1241`, `app/chamados/services/raiox.py:169-177`.
   - **BLOQUEIA:** pergunta anteriormente calada pela tranca financeira não entra no alcance do arquivo. Transferir o colaborador para empresa sem tranca pode fazê-la reaparecer. `app/chamados/services/competencia_trancada.py:265-274`, `app/colaboradores/views.py:1599`, `app/chamados/juizes.py:1230-1241`.
2. **B2 — Origem fechada dentro da mesma empresa.** `app/chamados/services/competencia_trancada.py:196-205`.
   - **BLOQUEIA:** durante o encerramento em processo separado, uma transferência permite que outra empresa capture o mesmo chamado ainda vivo. A exclusão consulta somente arquivos da empresa atual. `app/colaboradores/views.py:1599,1634`, `app/chamados/services/competencia_trancada.py:196,443-449`.
3. **B3 — Reabertura direta recusada.** `app/chamados/models.py:158-164`.
   - **BLOQUEIA:** [nome] pode mudar um chamado arquivado de fechado para resolvido, substituindo a via por `admin`. A devolução mensal perde esse chamado. Exemplo produzido pelo registro de batida fora da escala leve. `app/api/views_core.py:712-732`, `app/chamados/catalogo/motor.py:151-159`, `app/chamados/models.py:511-515`, `app/chamados/services/competencia_trancada.py:399-405`.
4. **B4 — Cascata direta corrigida.** Os sinais do pai, regularização, materialização, filho e retorno têm guardas. `app/chamados/signals.py:32,143,167,224,388`, `app/chamados/services/becos.py:22`.
   - **BLOQUEIA:** numa disputa mista, validar a pergunta mais nova fecha pelo motivo `veredito`, pois a antiga está calada pelo arquivo. Esse fechamento ordinário retoma regularizações anteriormente impedidas. `app/chamados/tests/test_arquivo_competencia.py:144-177`, `app/chamados/services/materializacao.py:2362-2379`, `app/chamados/signals.py:143-158`, `app/chamados/services/regularizacao_ext.py:117-125,214-228`.

**Devolução e atomicidade**

5. **BLOQUEIA:** chamado `aberto` ou `registrado` retorna como `em_analise`. O registrado passa inclusive pelo filtro de cobrança da fila. `app/chamados/catalogo/motor.py:25-30,114`, `app/chamados/services/painel.py:183-184`.
   - Via e carimbo são limpos, urgência restaurada, atualização renovada. A relavra altera três campos da pergunta. `app/chamados/models.py:275-301,365-368`, `app/chamados/veredito_lavrado.py:283-289`.
   - Disputa limpa os cinco campos do fechamento quando o fio volta a viver. `app/chamados/models.py:2741-2746`.
6. **BLOQUEIA:** arquivo e trilha confirmam antes do disparo. Uma queda nesse intervalo ou entre chamados deixa o mês parcialmente encerrado. `app/chamados/services/competencia_trancada.py:283-292,313-326`. Retomada automática [nao verificado].

**Demais verificações**

- **Ordem dos sinais:** na porta mensal, via do chamado e motivo da disputa são atribuídos antes do `save`. Caminhos ordinários continuam gravando seus próprios motivos, como no B4. `app/chamados/models.py:290,348,2442-2449`.
- **Transação curta:** a porta mensal pula a recusa antecipada. A reconferência continua dentro da trava, com o `atomic` interno. `app/chamados/models.py:2301-2304,2353-2388`.
- **Fila 1 — Custo:** Central e Resolver compartilham os créditos. O aplicativo agrupa a leitura, mas leitores avulsos ganham uma consulta aos arquivos por pergunta. A gaveta consulta por empresa. `app/chamados/services/raiox.py:169-176`, `app/chamados/services/resolver.py:51`, `app/chamados/services/pergunta_no_app.py:71-72`, `app/chamados/juizes.py:1211`, `app/chamados/views_arquivar.py:256-259`. Tempos [nao verificado].
- **Folha:** a porta mensal não chama a reabertura financeira. O B4 conserva caminho indireto para batidas e recálculo. `app/chamados/services/competencia_trancada.py:288-292`, `app/ponto/services/fechamento.py:1832-1837`, `app/ponto/registro_batida.py:228-236`. Alteração efetiva de folha, retrato e TXT [nao verificado].
- **Migration:** tabela nova, FK e unicidade. A alteração do campo existente acrescenta uma opção, mantendo seu tamanho. Cron desnecessário para criá-la. Duração das travas [nao verificado]. Reverter a migration depois de utilizada perde o alcance gravado. `app/chamados/migrations/0066_competencia_arquivada.py:6-21`.
- **Fila 2 — Pouso:** código novo com modelo antigo pode falhar na importação tardia; parcial novo com rotas antigas falha ao resolver a URL. `app/chamados/services/competencia_trancada.py:37`, `app/ponto/services/fechamento.py:1812`, `app/templates/chamados/partials/_busca_arquivados.html:9`. Recarga efetiva das três cascas [nao verificado].
- **Outros leitores:** ficha do colaborador, vigia de cluster, tarefa do dia e Resolver do calendário. `app/colaboradores/services/ficha.py:166`, `app/ponto/services/cluster_espurio.py:104,145`, `app/chamados/services/tarefa_do_dia.py:551`, `app/ponto/services/veredito_celula.py:534`.

Os dois arquivos iniciais não existem na cópia [nao verificado]. Usei os anexos fornecidos e conferi o código presente. Execução dos testes e incidência dos novos contra-exemplos em produção [nao verificado]. [nao verificado]

## 30/12 16:05 · sessao 2df882257750 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: distinguir decisão na própria competência | onde: app/templates/folha/gestao.html:58

**1. O ponto anterior está fechado.**

- Duas decisões seguidas recebem seções distintas, com a contagem atualizada após cada releitura. `app/templates/chamados/partials/_js_resolver_gaveta.html:75`, `:219`.
- Releitura que falha preserva a seção e a contagem original para a nova tentativa. `app/templates/chamados/partials/_js_resolver_gaveta.html:82`, `:99`.
- Gaveta trocada durante a gravação preserva a referência antiga. A marca é aplicada antes da verificação de visibilidade. `app/templates/chamados/partials/_js_resolver_gaveta.html:72`, `:252`.
- O coletivo também conserva a seção original, inclusive na troca de plantão. `app/templates/chamados/partials/_js_resolver_gaveta.html:230`, `:378`, `:405`.

**2. BLOQUEIO 1. A correção elimina uma marca legítima.**

Contraexemplo pela porta de produção:
- Abrir dezembro com zero casos e um dia pendente no próprio espelho. O calendário oferece decisões independentemente da contagem da Resolver. `app/chamados/views_resolver.py:571`, `app/colaboradores/services/calendario.py:100`.
- Decidir «Não trabalhou (falta)» em 16/12. A porta grava a ausência e devolve sucesso. `app/templates/ponto/partials/_veredito_dia.html:61`, `app/ponto/services/veredito_celula.py:654`, `app/ponto/views.py:3692`.
- Se a releitura continua com zero casos, a condição nova impede a marca. O item 9 do aval exige a marca após decidir. `app/templates/folha/gestao.html:58`, `app/docs/CORTES.md:3785`.

É uma regressão da volta, conforme `CLAUDE.md:166`. Execução no navegador [nao verificado].

**3. Outros pontos da tela.** Os blocos e as colunas compartilham a mesma marca, identificada por pessoa e competência. Não encontrei outra implementação independente. `app/templates/folha/gestao.html:51`, `app/templates/folha/_gestao_colunas.html:18`, `app/templates/folha/_gestao_lista.html:36`.

**4. Comparação dos testes.** [nao verificado]

- Sul no lugar de Norte fortalece a prova contra o uso de `empresas[0]`, preservando as verificações anteriores. `app/chamados/tests/test_resolver_gaveta.py:153`, `app/colaboradores/queries.py:92`.
- A marca imediatamente após a releitura ganhou uma verificação temporal. As verificações de erro e console foram preservadas no método extraído. `app/folha/tests/test_smoke_gestao_folha.py:627`, `:694`.
- **FILA 1:** saiu a cobrança na própria competência. Entraram cobrança e decisão na competência anterior, ambas partindo de zero. A condição nova mascara uma eventual falha específica na classificação da cobrança. `app/folha/tests/test_smoke_gestao_folha.py:727`, `:755`.
- Filas 2 e 3 da leitura anterior permanecem registradas. Revalidação nesta volta [nao verificado].

Suíte e defeitos plantados [nao verificado]. [nao verificado]

_8872 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
