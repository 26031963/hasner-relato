# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 00:51** · publicado em **02/01/2027 00:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 00:51 · sessao d52c415c6c7c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: corrigir a confirmação dos lotes | onde: app/chamados/views_cobrar.py:504

**Bloqueios**

1. **Central — confirmação sem vínculo com a prévia.** O servidor confia no supervisor e nas referências enviados pelo formulário. Alterações nesses campos podem permitir validações fora da prévia exibida. app/templates/chamados/partials/_lote_preview.html:22-23; app/chamados/views_cobrar.py:503-505.
2. **Central e Resolver — mudança simultânea de dono.** Sob a trava, o escritor relê o posto da pessoa, mas utiliza os identificadores de postos obtidos antes da trava. Uma mudança de supervisor nesse intervalo pode passar despercebida. app/colaboradores/services/estrutura.py:267-270,319-328; app/chamados/services/validacao.py:1343-1357.

**Conferência dos 11 pontos**

1. A prévia da Central corrige referências, totais e classes pelo supervisor escolhido. Todos conserva a fila global. Mudança de dono anterior à leitura do envio é respeitada. A recusa aparece como “Caso nao encontrado no recorte do supervisor.” app/chamados/views_cobrar.py:467-476,504; app/chamados/services/validacao.py:1356; app/templates/chamados/partials/_lote_preview.html:7-9.
2. Na Resolver, o envelope assinado protege recorte, referências e identidade das respostas. Transferência de pessoa é conferida sob trava. Envelope antigo recebe 403 e “Abra a prévia novamente.” Resta o bloqueio 2. app/chamados/views_resolver.py:350-351,390-418; app/chamados/services/validacao.py:1351-1362.
3. **Lista pronta curada.** Divergência de posto aciona a consulta viva, usando o mesmo filtro da gaveta. Acrescenta uma consulta coletiva, sem consulta por linha. Tempo real [nao verificado]. app/chamados/services/resolver_lavrado.py:142-150; app/chamados/views_resolver.py:457-462,575-576.
4. **Justificativa curada.** `colab` dispensa a escolha guardada e efetivamente filtra a pessoa. Os demais endereços identificados usam parâmetros reconhecidos. Links genéricos da pauta semanal ainda herdam a escolha. app/templates/ponto/partials/painel_justificativa.html:86; app/chamados/views.py:859-869; app/pautas/semanal.py:137,186.
5. **Arquivados.** A consulta aplica supervisor. A reabertura recebe o campo, mas age pelo chamado individual exibido. A pílula conta arquivamento vigente e a gaveta inclui históricos e encerrados pela tranca, conforme seu contrato anterior. app/templates/chamados/partials/_busca_arquivados.html:73-85; app/chamados/views_arquivar.py:61-99,174-207; app/chamados/services/verbos.py:46-51.
6. **Fio.** A triagem procede. A troca do filtro conserva o fio identificado pelo nome e seu botão individual. A exclusão dessa cobrança consta do aval anterior. app/templates/chamados/painel_gestao.html:342-360,490-497; app/chamados/views_cobrar.py:140-145; app/docs/CORTES.md:4820.
7. **Chamadores antigos.** Os argumentos opcionais preservam os caminhos existentes:
   - Escritor de validação — porta JSON, intermediário da tela e IA. app/chamados/views_cobrar.py:374,492; app/core/views_ia.py:200.
   - Filas viva e lavrada — Gestão de campo, com entradas vazias e universo próprio. app/core/views_gestao_campo.py:81-83.
   - Montagem e apresentação — lavra, lista e gaveta. app/chamados/services/lista_resolver_lavrada.py:145; app/chamados/services/resolver.py:185; app/chamados/services/resolver_lavrado.py:186; app/chamados/views_resolver.py:207,491,575.
   - Recorte e donos — painel, placar, estrutura, supervisão, cadastro e furos diários. app/chamados/services/painel.py:134,214; app/chamados/views.py:997; app/colaboradores/services/estrutura.py:267,328,408,461,615; app/core/views_supervisao_campo.py:31,187; app/colaboradores/views.py:724; app/colaboradores/mixins.py:232; app/escala/services/furos_diarios.py:144.
8. **Placar.** H1, H2 e H4 pegam prévia, envio e campo oculto. H6–H9 pegam transferência, envelope antigo, escritor e lavra. H10–H12 pegam link e arquivo. Os ensaios correspondem aos testes. app/chamados/tests/test_supervisor_grudado.py:43,154,168; app/chamados/tests/test_resolver_validacao_lote.py:94,101,217; app/chamados/tests/test_f9_busca_historico.py:53; x_6_placar.txt:33-44.
   - H3 e H5 morreram na repetição correta. O teste exige a URL com supervisor e a exceção do HTMX. app/chamados/tests/test_fila_validar_lote.py:425-434; x_6_placar.txt:45-49.
9. **Relógio.** Retirada correta. A classe inteira agora tem `freeze_time`. app/chamados/tests/test_f9_busca_historico.py:16; app/core/tests/testes_sem_relogio.txt:74-76.
10. **Teto.** Contagem das linhas acrescentadas no x_2 fornecido: 150 de produto e 260 de teste. X_7 já está incluído. Mensagem do commit, hash efetivo e numstat do Git [nao verificado], pois a cópia veio sem `.git`. [nao verificado]
11. **Virada do relógio.** Troca correta. O temporizador dispara na fronteira dos 120 segundos. O dublê responde somente ao endereço exato com `null`, que o placar aceita sem alterar números. As verificações de navegação e erros continuam. app/templates/chamados/painel_gestao.html:276-279,328-333; app/chamados/tests/test_smoke_central_abre_resolver.py:63-87; app/core/tests/smoke_feriado_chromium.js:303; x_6_placar.txt:50-53.

**Fila (8)**

- Permanecem os cinco registros da leitura anterior, com o teto do patch agora conferido. x_3_leitura_anterior.md.
- Fio aberto, conforme triagem. app/templates/chamados/painel_gestao.html:490.
- Arquivados: conferir a reabertura após transferência e esclarecer a diferença de universos da pílula e gaveta. app/chamados/views_arquivar.py:61-99,184-207.
- Resolver: quando toda a seleção sai do recorte antes da prévia, o texto fica vazio, sem explicar a recusa. app/templates/chamados/partials/_js_resolver.html:497-498.

Ocorrência em produção e reexecução independente dos testes [nao verificado]. [nao verificado]

## 02/01 00:50 · sessao 2b43de37015b · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/colaboradores/tests/test_smoke_calendario_periodo.py:111

Cura entregue na cópia, sem commit. HEAD permanece `19fbde40368a19c085a501707eda646cf5a7c11f`.

## Decisões atendidas

| Decisão | Implementação |
|---|---|
| C-1 | Destinos e título produzidos pelo serviço. Campos legados preservados. `app/colaboradores/services/calendario.py:1044–1064,1145–1162` |
| C-2 | Setas avançam conforme o período aceso. `app/colaboradores/services/calendario.py:1053–1064` |
| C-3 | Quinzena e Semana recebem o dia de entrada adequado. `app/colaboradores/services/calendario.py:1153` |
| C-4 | Semana conserva o mês da data de referência. `app/colaboradores/services/calendario.py:424–433,1136` |
| C-5 | Títulos dos intervalos e Março com cedilha. `app/colaboradores/services/calendario.py:1149,1155–1162` |
| C-6 | Seis links com `href`, medida da casa e modo aceso em azul. `app/templates/colaboradores/calendario_partial.html:41–68` |
| C-7 | Letra uniforme na legenda, preservadas cores, ordem, palavras e dicas. `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28` |
| C-8 | Grade e cálculo dos dias intactos no diff. `app/templates/colaboradores/partials/_calendario_grade.html:75`, `app/colaboradores/services/calendario.py:997,1106` |
| C-9 e C-10 | T5 a T9 implementados, com trechos discriminados abaixo. |

## T5 a T9 — segundo commit [nao verificado]

| Defeito | Trecho exato de produto | RED e mutante |
|---|---|---|
| T5 | `app/colaboradores/services/calendario.py:1164` | Restaurar `GET.get('dia')` para Quinzena. `test_volta_calendario_chamado.py:138` detecta a volta com dia herdado incorreto. |
| T6 | `app/templates/core/_drawer_generico.html:194,201–204` | Suprimir a verificação de `r.ok`. `test_smoke_calendario_periodo.py:116` cobra aviso em 403 e 500 e nova tentativa. |
| T7 | `app/templates/colaboradores/partials/painel_colaborador.html:56` | Restaurar `{{ mes_atual }}`. `test_volta_calendario_chamado.py:123` cobra o nome Espelho. |
| T8 | `app/templates/chamados/partials/_resolver_pessoa.html:229` | Restaurar o título externo dependente do período. `test_calendario_na_gaveta.py:110` cobra Espelho na Resolver. |
| T9 | `app/colaboradores/services/calendario.py:1163` e `app/templates/colaboradores/calendario_partial.html:76` | Retirar `and tem_lote`. `test_calendario_na_gaveta.py:115` cobra ausência do lote sem dia selecionável. |

## Dez defeitos a plantar

| Mutante | Teste que deve capturá-lo | [nao verificado]
|---|---|
| 1. Seta de Quinzena pede Mês. | `test_smoke_calendario_periodo.py:111` |
| 2. Seta de Semana anda um mês. | `test_smoke_calendario_periodo.py:111` |
| 3. Semana anda seis dias. | `test_cal_competencia_nucleo.py:88` |
| 4. Semana guarda o mês da segunda-feira. | `test_smoke_calendario_periodo.py:111` |
| 5. Quinzena fixa `dia=1`. | `test_smoke_calendario_periodo.py:111` |
| 6. Semana usa o dia atual em outro mês. | `test_smoke_calendario_periodo.py:111` |
| 7. Datas livres conservam `modo=custom` nas setas. | `test_cal_competencia_nucleo.py:101` |
| 8. Competência perde seu modo nas setas. | `test_cal_competencia_nucleo.py:106` |
| 9. Retirar `href` dos controles. | `test_smoke_calendario_periodo.py:111` |
| 10. Trocar a palavra Hora extra na legenda. | `test_legenda_calendario.py:14` |

Mutantes descritos para plantio e certificação pelo Code [nao verificado].

## Tetos

Contagem pelo `git diff --numstat HEAD`, incluindo separadamente as 117 linhas do arquivo novo mediante `git diff --no-index`.

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça principal | 64/100 | 150/150 |
| T5–T9 | 10/20 | 30/30 |
| Total | **74/120** | **180/180** |

Composição do teste novo em `app/colaboradores/tests/test_smoke_calendario_periodo.py:1–117`. T6 ocupa as linhas 44–51, 55 e 115–117.

## Verificação pendente

- A matriz de navegador contempla as 16 combinações de casca, resolução, porta e gesto. A segunda casca é exercitada mediante troca do template pai no teste. `app/colaboradores/tests/test_smoke_calendario_periodo.py:95–114`.
- A guarda dos dias e números compara Mês e Competência com as respectivas janelas em datas livres. `app/colaboradores/tests/test_cal_competencia_nucleo.py:113`.
- AST dos seis arquivos Python e `git diff --check` conferidos. Sintaxe JavaScript, RED executado, mutantes, Chromium e suíte [nao verificado]. O executável Node não está disponível na cópia. [nao verificado]

**LEI-AKITA:** origem=app/colaboradores/services/calendario.py:1053, testemunha=contexto_calendario, RED=app/colaboradores/tests/test_smoke_calendario_periodo.py:111, quem-mais-le=ficha completa, gaveta, Resolver, Furos e Gestão de campo, juizes novos=0, padrao=Single Source of Truth.

Perguntas de lei: 0.

## 02/01 00:50 · sessao b8eb8f2bab98 · PIRAMIDE-DOS-JUIZES · sonda · origem=Code

RESUMO: achado | fila 1 | proximo: ajustar a exibição dos botões ao direito de editar férias | onde: app/templates/ferias/saldo.html:46 e :70

**1. Contas ativas — dado raspado fornecido**

| Grupo | Contas |
|---|---:|
| Vê e edita | 26 |
| Só o próprio saldo | 719 |
| Não abre | 6 |
| **Total** | **751** |

Conferência: 26 + 719 + 6 = 751. Soma exata. Banco [nao verificado].

**2. Contas que veriam botões sem direito**
- Vê qualquer pessoa: **0**. Só o próprio saldo: **263**, sendo 260 com Agendar e 3 com Cancelar. Dado raspado, `app/templates/ferias/saldo.html:46` e `:70`.
- Dessas 263, **223 já entraram** e 40 nunca entraram. Das 719, 556 já entraram e 163 nunca entraram. Dado raspado, histórico independente [nao verificado].

**3. Caminhos para a tela**
- Links nos formulários de criação de período e agendamento (`app/templates/ferias/criar_periodo.html:28`, `app/templates/ferias/agendar.html:31`).
- Link e endereço nas mensagens de ausência derivada de férias (`app/templates/ponto/partials/painel_ausencia.html:175`, `app/ponto/services/ausencia.py:157` e `:163`). O painel exige `ver_ausencias` (`app/ponto/views.py:2108`).
- Endereço enviado na notificação ao DP quando o colaborador recusa férias (`app/ferias/views.py:1012`). O clique na notificação web abre a aplicação (`app/static/sw.js:102`).
- Redirecionamentos de criação, agendamento e cancelamento (`app/ferias/views.py:148`, `:242`, `:305`, `:331`, `:365`, `:368`).
- Correções administrativas e edição de agendamento (`app/ferias/views.py:387`, `:435`, `:498`, `:722`).
- Edição, exclusão de período, envio para confirmação e venda de dias (`app/ferias/views.py:910`, `:911`, `:933`, `:934`, `:951`, `:960`, `:979`, `:1030`, `:1045`).
- A lista de férias abre uma gaveta (`app/templates/ferias/lista.html:81`).
- Colaborador comum, no celular ou computador, não tem link no painel web. Resta o endereço direto, sujeito ao acesso da plataforma (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37` e `:48`, `app/templates/base.html:195`, `app/core/middleware.py:309`). App nativo [nao verificado].

**4. Clique sem direito**
- **Agendar:** retorna ao painel inicial, sem mensagem de recusa (`app/ferias/views.py:290`).
- **Cancelar:** pergunta “Cancelar este agendamento?”. Confirmado, retorna à lista de férias, que também recusa e manda ao painel inicial (`app/templates/ferias/saldo.html:72`, `app/ferias/views.py:350` e `:25`).
- Ambas as portas exigem `editar_ferias` antes de alterar férias. Nenhuma exceção encontrada nessas duas portas (`app/colaboradores/mixins.py:348`, `app/ferias/views.py:290` e `:350`).
- A própria abertura do saldo pode gravar atualização automática de status e dias de direito (`app/ferias/views.py:124`, `app/ferias/services.py:399`).

**5. Limites da medida**
- Visitas efetivas ao saldo, cliques, recusas ocorridas, aparelhos utilizados e gravações reais [nao verificado].
- A medida não contou o botão Novo período, também exibido sem verificar o direito de edição (`app/templates/ferias/saldo.html:10`, `app/ferias/views.py:134`).

## 02/01 00:48 · sessao 8d2b9e86a864 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: bloqueio verdadeiro, cura cabe no teto | proximo: reduzir | onde: app/colaboradores/views_uniformes.py:117

**1. Mesma classe? Sim.** Abertura automática fora do recorte.

- x_2: “a gaveta exibe B”, apesar da escolha de A (x_2_leitura_anterior.md:5).
- x_1: “A consulta nova ignora o recorte autorizado” (x_1_leitura_da_volta.md:17).

**2. O ponto é verdadeiro.** A conta de Supervisão recebe `ver_postos` por padrão, mas vê somente as empresas dos seus setores ativos (app/colaboradores/mixins.py:217, :395; app/colaboradores/signals.py:30).
Entra pela pílula do Painel Situacional (app/colaboradores/views.py:3056; app/colaboradores/services/uniformes.py:263). Campo é barrado (app/colaboradores/services/uniformes.py:38).
Antes, o comando saía para qualquer número. Agora revela a existência do pedido e sua pertinência ao supervisor escolhido (app/colaboradores/views_uniformes.py:117; app/templates/colaboradores/uniformes/lista.html:48).
Contas efetivamente atingidas em produção [nao verificado].

**3. Quanto afeta?** Revela existência e pertinência. A gaveta, os atos e a foto continuam protegidos pelo recorte autorizado (app/colaboradores/services/uniformes.py:93, :147, :235; app/colaboradores/views_uniformes.py:260).
Colaboradores atingidos e minutos por competência em produção [nao verificado].

**4. Cabe no teto? Sim.**

- A troca proposta cura o ponto e preserva toda abertura autorizada, inclusive de pedidos encerrados (app/colaboradores/services/uniformes.py:60, :235).
- A busca do pedido continua sendo uma consulta. Na Supervisão, acrescenta três consultas à versão atual, uma de Campo e duas de perfil. Para superusuário, acrescenta uma. Sem supervisor escolhido, nenhuma (app/colaboradores/mixins.py:150, :213, :252, :340). Medição executada [nao verificado].
- O import continua usado em `PedidoUniforme.MOTIVOS` (app/colaboradores/views_uniformes.py:193).
- Teste: substituir literalmente a linha app/colaboradores/tests/test_uniformes.py:251 por:

```python
self.assertEqual((self.client.get(reverse('colaboradores:uniformes_gaveta', args=[pk])).status_code, self.client.get(reverse('colaboradores:uniformes'), {'pedido': pk, 'supervisor_id': 'sem'}).context['abrir_url']), (404, ''))
```

Preserva a conferência anterior e acrescenta a da abertura, mantendo 40/40 e 70/70 segundo a contagem fornecida (x_1_leitura_da_volta.md:23). Execução [nao verificado].

**5. DECIDIDO PELA LEI CLAUDE.md:231 — reduzir | contestável.** A troca elimina a revelação indevida dentro do teto autorizado (app/colaboradores/views_uniformes.py:117; x_3_aval.txt:2). A prova cabe na linha existente, sem ampliar permissões (app/colaboradores/tests/test_uniformes.py:251).

## 02/01 00:47 · sessao 97ab131ae791 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: pousar lote (1) | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:7

1. Sim. As quatro perguntas e os cinco destinos correspondem integralmente ao aval (`ADR 0004:15-26`, `x_2_aval.txt:5`).
2. Nenhuma regra, passo, portão ou meta adicional (`ADR 0004:9-29`).
3. Sim. `tranca_viva` devolve as trancas vigentes e `competencia_trancada` devolve um booleano (`app/ponto/services/fechamento.py:1855-1869`).
4. Sem contradição com o restante do ADR (`ADR 0004:48-76`).
5. Teto respeitado: 24 linhas acrescentadas, de 30 permitidas (`x_1_secao.patch:5`, `x_2_aval.txt:15`).

Fila 1: o corte citado em `ADR 0004:11` não foi localizado em `app/docs/CORTES.md`. O aval fornecido confirma seu conteúdo (`x_2_aval.txt:1-5`). Registro do corte [nao verificado].

## 02/01 00:39 · sessao 3c9a0a79c605 · PIRAMIDE-DOS-JUIZES · sonda · origem=Code

RESUMO: achado | fila M | proximo: medir decisões dos leitores | onde: app/chamados/rejuncao.py:83

**1. Os números** — dado raspado fornecido, arquivo da sonda [nao verificado].

| Grupo | Inteiro | Fortes |
|---|---:|---:|
| Vivos | 7.684 | 7.684 |
| Iguais | 6.700 | 6.700 |
| Dia diferente | 0 | 0 |
| Só a lista responde | 0 | 0 |
| Só `dia_do_fato` responde | 657 | 61 |
| Nenhuma responde | 327 | 923 |
| Soma conferida | 7.684 | 7.684 |

**2. As causas** — a lista lê a chave declarada. O juiz começa pela célula e desce até os carimbos (app/chamados/catalogo/modulos.py:241; app/chamados/juizes.py:92).

- **6.700 iguais:** 6.667 pela célula e 33 pela chave do catálogo. Distribuição por módulo [nao verificado].
- `disputa_supervisao`: 296 pela menor data das perguntas, 47 pela célula e 15 por carimbo fraco. `disputa_supervisao_manual`: 33 pelas perguntas, 9 pela célula e 1 por `data_turno`. Ambas têm chave de catálogo nula (app/chamados/catalogo/modulos.py:142; app/chamados/juizes.py:61; app/chamados/juizes.py:124).
- `gps_fora_geofence` (241) e `gps_ausente` (11): dia da batida identificada. O catálogo deixa a chave nula de propósito (app/ponto/services/geofence.py:344; app/chamados/catalogo/modulos.py:49; app/chamados/juizes.py:53).
- `justificativa_colab` (4): dia da célula, embora o módulo declare chave nula (app/chamados/catalogo/modulos.py:190; app/chamados/juizes.py:105).
- Dos 327 sem resposta, **18 são cadastro**: 12 `sem_previsao_escala`, com início vazio, e 6 `geofence`, revisão de vínculo sem dia próprio. O início do período representa o defeito cadastral (app/chamados/catalogo/modulos.py:126; app/chamados/catalogo/modulos.py:164; app/ponto/management/commands/detectar_ausencias.py:231).
- Outros 16 têm `data_turno` vazio: 14 `batida_fora_escala_leve` e 2 `turno_aberto_24h` (app/chamados/catalogo/modulos.py:109; app/chamados/catalogo/modulos.py:168).
- Os 293 restantes têm chave nula e nenhum degrau encontrado: `chamados` 281, `ping_geo_fora` 4, `gps_fora_geofence` 3, `agenda_dia` 2, `beneficio`, `gps_ausente` e `acesso_bloqueado` 1 cada (app/chamados/catalogo/modulos.py:147; app/chamados/catalogo/modulos.py:187; app/chamados/catalogo/modulos.py:195).

**3. Quem lê a lista**

- Rejunção e vigia descartam 597 vivos sem célula cujo juiz inteiro encontra dia. Existência da célula a ligar [nao verificado]. (app/chamados/rejuncao.py:83).
- Validação da resolvedora permite a passagem por falta de data declarada. Até 653 vivos de escopo DIA entram nessa diferença. Costuras erradas [nao verificado]. (app/chamados/juizes.py:2614).
- Cobrança exclui por falta de data. Os 252 GPS já ficam fora da cobrança em massa por natureza. Impacto nos outros 405 [nao verificado]. (app/chamados/services/cobranca_folha.py:65; app/chamados/catalogo/natureza.py:18; app/chamados/views_cobrar.py:177).
- Repasse pode deixar passar dia reservado à lista do admin por desconhecer a data. Ocorrências efetivas [nao verificado]. (app/chamados/services/disputa_emissao.py:1044).
- Cobrança de marcos e leitura da ata restringem-se a `batida_ausente`. Nenhum dos 657 pertence ao módulo (app/chamados/services/disputa_emissao.py:833; app/chamados/services/disputa_emissao.py:1344).
- Diagnóstico de pergunta no app restringe-se aos módulos de cobrança isentável. Nenhum dos 657 pertence a eles (app/chamados/services/pergunta_no_app.py:241; app/chamados/catalogo/modulos.py:257).
- Cobertura passada já reconhece os 60 pela célula. Perde os outros 597 na seleção por dia. Fechamentos afetados [nao verificado]. (app/ponto/services/cobertura.py:235).
- Mapa de divergência omite datas sem chave da sua métrica. Não decide chamados (app/ponto/management/commands/mapa_divergencia.py:293).
- Detector de ausências usa a data na referência da nota. O próprio `dia_do_fato` também lê o catálogo (app/ponto/management/commands/detectar_ausencias.py:573; app/chamados/juizes.py:120).

**4. As duas saídas** (contagens do dado raspado, fonte app/chamados/juizes.py:92).

- **(a)** Só `dia_do_fato`: 657 ganham data no modo inteiro, ou 61 no forte. Zero trocam de data.
- **(b)** Duas perguntas explícitas — «Qual data foi declarada?» e «De qual dia trata o fato?». Preserva as respostas atuais e explicita a diferença nos mesmos 657 vivos, dos quais 596 dependem dos degraus inferiores.

**5. Limites:** correção real das datas, quantidade de dias dentro de cada disputa, decisões efetivamente alteradas, chamados encerrados e distribuição por módulo dos iguais [nao verificado]. O `git grep` não funcionou porque a cópia não contém repositório Git. Conferi os leitores com `rg`, incluindo importações com apelidos.

## 02/01 00:39 · sessao b15f2950eef7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: respeitar o recorte autorizado na abertura | onde: app/colaboradores/views_uniformes.py:117

**1. A volta**

- Pedir repetido está curado. Separar, Entregar e Recusar continuam abrindo a gaveta quando o pedido pertence ao supervisor escolhido, inclusive após encerramento. `app/colaboradores/views_uniformes.py:117`, `:140`, `:146`.
- Cancelar não é um ato de Uniformes. Fechar a gaveta continua disponível. `app/colaboradores/views_uniformes.py:156`, `app/templates/core/_drawer_generico.html:100`.
- Lista e Histórico usam a mesma regra. `app/colaboradores/urls.py:10`, `:12`.

**2. Aviso e casos extremos**

- Aviso sem supervisor explícito ignora a escolha guardada e abre a gaveta normalmente. `app/core/filtro.py:79`.
- Pedido inexistente, com supervisor escolhido, não abre. Sem escolha, tenta abrir e recebe 404. `app/colaboradores/views_uniformes.py:117`, `app/colaboradores/services/uniformes.py:235`.
- Pedido sem posto ou sem dono abre com `sem` ou escolha vazia. Com supervisor nominal, fica fechado. `app/colaboradores/views_uniformes.py:56`.

**3. Regressão encontrada**

- A consulta nova ignora o recorte autorizado. A presença do comando de abertura revela a existência e pertinência de um pedido fora da visibilidade da conta. A gaveta propriamente dita continua protegida. `app/colaboradores/views_uniformes.py:117`, `:133`.
- Uma consulta adicional somente quando há pedido no endereço e supervisor escolhido. Foto e PDF conservam suas regras. `app/colaboradores/views_uniformes.py:50`, `:71`, `:117`, `:253`.

**4. Testes e teto** [nao verificado]

- Nenhuma conferência anterior desapareceu. As igualdades foram reunidas e os três caminhos novos foram acrescentados. `app/colaboradores/tests/test_uniformes.py:56`, `:87`, `:319`.
- Contagem manual de x_1 fornecido: produto **40/40**, teste **70/70**. Numstat independente [nao verificado]. [nao verificado]
- Resultado da prova x_5 [nao verificado].

**Fila anterior**

- `q=` ou `pedido=` vazio suspende a escolha guardada. `app/colaboradores/views_uniformes.py:52`.
- Navegação completa por mouse e teclado e futura peça 3 [nao verificado].

## 02/01 00:38 · sessao 2f49eb32e2f1 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: conferir as duas curas e os treze defeitos plantados | onde: app/core/tests/test_gestao_campo_uniformes.py:65

**As doze decisões**

- S-1 — Cumpre. Modo campo separado, direitos antigos preservados. `app/colaboradores/services/uniformes.py:39`
- S-2 — Cumpre. Recorte pelo posto do pedido, inclusive foto e endereço direto. `app/colaboradores/services/uniformes.py:76,284`
- S-3 — Cumpre. Campos completos, separados primeiro, ordenação por antiguidade e leitura em lote. `app/colaboradores/services/uniformes.py:283-307`
- S-4 — Cumpre. Meu dia conta separados pelo mesmo recorte. `app/core/views_gestao_campo.py:77`
- S-5 — Cumpre. Entrega única, repetição inofensiva e recusa antes da separação. `app/colaboradores/services/uniformes.py:194-219`
- S-6 — Cumpre. Pessoa ativa, ficha e vínculo conferidos novamente sob trava. Duplicidade em outro posto recebe mensagem genérica. `app/colaboradores/services/uniformes.py:80-130`
- S-7 — Cumpre. Posto travado antes da pessoa, dono relido antes da gravação. `app/colaboradores/services/uniformes.py:102,187-193`
- S-8 — Cumpre. Separar, recusar e cadastrar peças exigem os direitos da central. `app/colaboradores/services/uniformes.py:227-248`
- S-9 — Cumpre. Nome da pessoa ligada ao login, com leitura em lote. `app/colaboradores/services/uniformes.py:274-286`
- S-10 — Cumpre. Endereços novos, POST para gravar, direito e carimbo conferidos. `app/core/views_campo_uniformes.py:12-52`
- S-11 — Cumpre no desenho. Três colunas iguais e controles de 44 px. Execução a 375 [nao verificado]. `app/templates/core/gestao_campo.html:6`
- S-12 — Cumpre pelo patch fornecido. Alterações compartilhadas limitadas à navegação, contagem e rotas. `app/core/urls.py:34-38`

**Demais conferências**

- Central — Lista, PDF e histórico preservam filtros e ordenação. Gaveta e pílula conservam o recorte antigo. `app/colaboradores/views_uniformes.py:47-75,129-133`, `app/colaboradores/services/uniformes.py:307-316`
- Pessoa — Meus uniformes, Recebi e foto própria preservam mensagens, sequência das operações, recusas e redirecionamento. `app/colaboradores/views_uniformes.py:222-269`
- Travas — Campo usa posto → pessoa → pedido. Troca de supervisor trava o mesmo posto. Transferência usa empresa → pessoa → escala. Central separa e entrega travando o pedido. Nenhuma espera circular identificada nesses caminhos. `app/colaboradores/services/estrutura.py:317`, `app/colaboradores/views.py:777`, `app/colaboradores/services/vinculo.py:1242`, `app/colaboradores/services/uniformes.py:193`
- Transferência durante Pedir — Relê ficha e vínculo. Mudança para posto fora do recorte ou do conjunto travado resulta em 404. `app/colaboradores/services/uniformes.py:104-119`
- Transferência durante Entreguei — Continua permitido ao dono do posto original do pedido. `app/colaboradores/services/uniformes.py:185-193`
- Aviso — Um disparo após commit, inclusive pelo supervisor. Recebimento efetivo no aparelho [nao verificado]. `app/colaboradores/services/uniformes.py:215-219`
- Autoria — Gaveta mostra todos os autores. PDF e histórico mostram quem pediu. Central sem pessoa conserva nome completo ou usuário. Desligamento conserva a ligação do login pessoal. `app/colaboradores/services/uniformes.py:274-286`, `app/core/credenciais.py:192-200`
- Foto — Titular, central autorizada e dono atual do posto pelas respectivas portas. `@never_cache`, sem armazenamento novo pelo service worker. Antigo dono recebe 404 na próxima consulta. `app/colaboradores/views_uniformes.py:255-279`, `app/static/sw.js:78-82`
- Casos especiais — Posto inativo e pedido sem posto somem do campo. Peça desativada e pessoa afastada permanecem nos pedidos existentes, mas saem das opções de Pedir. `app/colaboradores/services/estrutura.py:249,462`, `app/core/views_campo_uniformes.py:21`, `app/colaboradores/services/uniformes.py:284`
- Consultas — Crescimento previsto de 0 entre poucas e 100 pessoas. Meu dia ganha uma consulta com postos e zero sem postos. Medição executada [nao verificado]. `app/core/tests/test_gestao_campo_uniformes.py:180-189`, `app/core/views_gestao_campo.py:57,77`

**Fila da obra**

1. Histórico da Gestão de campo ainda não recolhe os atos de Uniformes. `app/core/atos_de_gestao.py:580-592`
2. Formulários funcionam sem JavaScript, mas o aviso fica oculto. A sonda de 375 não percorre uma recusa. `app/templates/core/_gestao_campo_uniformes.html:19-29`, `app/templates/base_app.html:92`, `app/templates/base.html:328`
3. Cobertura adicional da transferência durante a trava e de dois toques realmente simultâneos no campo. Os testes novos simulam a troca do supervisor e fazem toques sequenciais. `app/core/tests/test_gestao_campo_uniformes.py:117-159`

**Prova e teto**

- Os treze defeitos têm conferências correspondentes no código dos testes. Queda efetiva pelo motivo correto [nao verificado]. `app/core/tests/test_gestao_campo_uniformes.py:65-213`
- Nenhuma conferência antiga retirada no patch fornecido. `app/colaboradores/tests/test_uniformes_pessoa.py:52-79`
- Teto pelo patch anexado, **200/200 de produto e 220/220 de teste**. Confirmação por `git diff --numstat HEAD` [nao verificado], pois a cópia não contém `.git`. [nao verificado]
- Os três anexos solicitados foram lidos pelo conteúdo fornecido na mensagem. A existência local deles [nao verificado].

Verde nesta leitura. Aprovação da sessão condicionada à prova que ainda roda. [nao verificado]

## 02/01 00:38 · sessao 9bb6d18d1c3b · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir leitura concorrente e conferir os defeitos plantados | onde: app/core/views_gestao_campo.py:137

**Decisões**
- V-1. Cumpre. Uma função em lote, usada nas três portas. app/ponto/services/geofence.py:105
- V-2. Cumpre os filtros pedidos, dependendo da integridade do histórico. app/ponto/services/geofence.py:109
- V-3. Cumpre mediana, arredondamento, quantidade, dias e concentração. app/ponto/services/geofence.py:128
- V-4. Cumpre os quatro casos. app/ponto/services/geofence.py:138
- V-5. Cumpre quadro, textos, mapa e destaque de pessoa única. app/templates/core/gestao_campo.html:22
- V-6. Cumpre marca curta e leitura em lote. app/templates/core/gestao_campo.html:67
- V-7. Cumpre POST, confirmação, trava, releitura e comparação em metros inteiros. app/core/views_gestao_campo.py:172
- V-8. Cumpre gravação exclusiva das coordenadas e trilha atômica. app/core/views_gestao_campo.py:189
- V-9. Cumpre dois toques com a mesma amostra. app/core/tests/test_gestao_campo.py:343
- V-10. **Bloqueio 1.** Na leitura, o dono pode mudar entre o recorte e `postos_e_donos`, que já carrega o novo dono, mas as telas ignoram essa informação. app/core/views_gestao_campo.py:137,157; app/core/views_supervisao_campo.py:30
- V-11. Cumpre portas somente de leitura e aumento de um no teto. app/core/tests/test_gestao_campo.py:249,263
- V-12. Cumpre. Grava a mediana refeita pelo servidor. app/core/views_gestao_campo.py:190

**Conferências**
- Sem ficha ou desligada, entra somente com posto efetivo. Admitida recentemente entra se ativa e elegível. Ordem de substituição sem posto efetivo fica fora. app/ponto/services/geofence.py:115
- Histórico ausente pode atribuir batidas antigas ao posto atual. Inclusive há uma porta que omite histórico quando os textos dos dois postos coincidem. app/colaboradores/views.py:450; app/colaboradores/services/historico_vinculo.py:10
- O histórico guarda data informada e data de registro separadamente. Transferências normais usam hoje. Data retroativa anterior ao intervalo ou futura escapa do filtro. app/colaboradores/models.py:579,586; app/colaboradores/views.py:1697
- Os 30 dias são uma janela móvel de 720 horas. Dias distintos e datas do histórico usam o fuso de São Paulo. app/ponto/services/geofence.py:108,126; app/config/settings/base.py:95
- Ato relê dono e posto ativo sob trava. Comprovante vazio, adulterado ou de outro posto é recusado. Posto sem pino pode ser validado. app/core/views_gestao_campo.py:179; app/ponto/services/geofence.py:138
- A trilha estrita participa da transação. A revisão GPS acontece após o commit. Há também o sinal síncrono de revalidação de disputas enquanto a trava está presa. app/core/observ.py:110,136; app/ponto/signals.py:348; app/colaboradores/signals.py:49
- A cura usa o posto de cada ocorrência e preserva chamado que ainda acusa. app/ponto/services/geofence.py:486,511
- Consultas adicionais: uma na lista com 100 postos e uma no detalhe. Existe índice de timestamp. Plano efetivamente escolhido [nao verificado]. app/ponto/models.py:113; app/ponto/tests/test_lugar_da_equipe.py:30
- Botão funciona com o mapa indisponível ou `L` ausente, desde que o JS próprio carregue. app/static/js/gestao-campo-lugar.js:2
- Ambas as cascas recebem o JS. O SW não grava essas páginas no cache e os estáticos de produção têm hash. Aplicativo instalado [nao verificado]. app/templates/base.html:392; app/templates/base_app.html:142; app/static/sw.js:45; app/config/settings/saas.py:111
- Coordenadas ficam na trilha exigida. O sinal registra ID e eventual exceção. Conteúdo dos logs reais [nao verificado]. app/core/views_gestao_campo.py:191; app/ponto/signals.py:339

**Prova e teto**
- **Bloqueio 2.** O teste de mudança de dono cria o vínculo dentro da transação que o próprio 404 desfaz. A leitura seguinte espera 404 com a transferência já revertida. app/core/tests/test_gestao_campo.py:313; app/core/views_gestao_campo.py:178
- **Bloqueio 3.** Falta teste de comprovante inválido em posto próprio para demonstrar que a assinatura é indispensável. Resultado do defeito plantado v14 e dos demais [nao verificado]. app/core/tests/test_gestao_campo.py:301,343
- Nenhuma conferência anterior aparece removida no patch fornecido. Teto de consultas passou de 14/15 para 15/16. app/core/tests/test_gestao_campo.py:249
- Pelo patch fornecido, produto **157/190** e teste **210/210**. Conferência por `git diff --numstat HEAD` [nao verificado]. [nao verificado]

**Fila da obra**
1. Histórico incompleto ou com data fora da janela. app/ponto/services/geofence.py:109
2. Distância inteira permite deslocamento físico entre 50 e 51 metros. app/ponto/services/geofence.py:102
3. Formulário antigo da central pode regravar o pino anterior. app/colaboradores/views.py:1051,1071

**Medida antes da subida**
- Usar `lugares_da_equipe(postos, agora)` para contar a/b/c/d e cronometrar `gestao_campo_postos`. app/ponto/services/geofence.py:105; app/core/views_gestao_campo.py:133
- `reavaliar_chamados_geofence(..., aplicar=False)` conta perda de premissa, mas ainda relê os pinos do banco. Falta permitir o pino proposto em memória para a medida exigida. app/ponto/services/geofence.py:473,488,517
- Quantidades, tempos e resultados da pista [nao verificado].

## 02/01 00:36 · sessao e178d086c69f · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: lotes (1) e (6) nas brechas | onde: x_1_aval.txt:13 (anexo fornecido) [nao verificado]

**a) Conferência por lote**

- (1) Verde. O objetivo complementa o desenho vigente. ADR/0004-piramide-dos-juizes-camada-aberta.md:17.
- (2) Verde. A unificação preserva os efeitos distintos para folha e cobrança. app/ponto/turnos.py:2733,3027.
- (3) Verde. O novo juiz resolve pergunta expressamente sem autoridade. app/core/juizes.py:378,520.
- (4) Verde. A aposentadoria está expressamente autorizada. x_1_aval.txt:8,11. [nao verificado]
- (5) Verde. As retiradas e a declaração nova têm aval literal. x_1_aval.txt:9,11. [nao verificado]
- (6) Verde. O envelope de leitura é o previsto pela casa. .claude/skills/codex-e-agentes/SKILL.md:19.

**b) Impacto**

Nenhum lote autoriza mudança de valor pago, gravado de competência exportada, migration ou motor. O N4 altera o momento do aviso e seu carimbo de envio. x_1_aval.txt:16; app/ponto/management/commands/escalonar_chamados_supervisao.py:169,178. Impacto efetivo em produção [nao verificado].

**c) Janela comercial**

Não contraria L-060 nem L-101. O comando é classificado como alerta, roda a cada cinco minutos e preserva o SLA do N1. app/docs/LEIS.md:96,129; app/config/crons.py:425,2411; app/chamados/catalogo/motor.py:76.
A cura também fecha FERI-11. app/docs/BACKLOG.md:3413.

**Observação 1.** Converter somente a janela N4 para Brasília. `agora` também serve ao silêncio, idade, SLA e carimbos dos cinco níveis. app/ponto/management/commands/escalonar_chamados_supervisao.py:47,65,90,97,104,139,159,162,178,194.

**d) Porta antiga**

Único chamador encontrado fora dos testes: `diff_e3_sombra.py:144`. O comparador consta como instrumento de uma vez. app/config/crons.py:918.
**Observação 2.** A proibição da Folha independe da existência da função. O selo examina nomes, imports e atributos por AST. app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:21,48. Adaptar também o teste que usa `mock.patch`. app/chamados/tests/test_e3_leitores_c17_chamadores.py:194.

**e) Lista certa**

**Observação 3.** A guarda usa os cinco pelo registro geral. `resumo_atestados`, `abono_oferecido_no_dia` e `escala_descreve_a_pessoa` possuem composições declaradas a reconciliar. app/core/tests/test_piramide_dos_juizes.py:45,56; app/core/juizes.py:1703,2092,2110.
Os outros dois têm cadastro próprio de prazo, que sustenta o selo e deve permanecer. app/config/crons.py:2189,2316; bin/tests/test_papel_prazo_nao_deriva.sh:260.
Nasceram por corte `turno_aberto_ha`, `lembrete_fim_turno`, `abono_oferecido_no_dia` e `escala_descreve_a_pessoa`. app/docs/CORTES.md:792,793,3426,3732. `resumo_atestados` está na base histórica. bin/tests/juizes_antes_da_trava.txt:43.
**Observação 4.** As duas perguntas da tranca são K4 e K7. `tranca_viva` já é a consulta comum de K7. app/core/juizes.py:343,355; app/ponto/services/fechamento.py:1849,1855,1862.

**f) Mão única**

Lotes (2), (3), (4) e (5). O (4) também apaga arquivo de comando. (1) mão dupla e (6) leitura. bin/mao_unica.py:27,226,283.

**g) Vez, ordem e teto**

Corretos. (1) e (6) já nas brechas, depois dos sete lotes a ordem 3, 2, 5, 4, com alternância e prioridades herdadas. Tetos conferem, duas voltas, linhas retiradas não contam e saldo sai com AVISO. x_1_aval.txt:13-15; x_3_PIRAMIDE-FECHA-OS-LUGARES-0201-0010.txt:16.
**Observação 5.** O lote documental fecha seu próprio marco, conforme L-106. A referência dos testes é a regra, conforme L-110. app/docs/LEIS.md:134,138.
**Observação 6.** Data final anterior à inicial pode diferenciar a consulta antiga da Folha. O modelo recusa esse caso; contar o legado na sombra. app/ponto/models.py:936; app/folha/export.py:91; app/ponto/turnos.py:3027.
**Observação 7.** Os arquivos x_1 a x_4 não estão na cópia. Conferi os três literais fornecidos. O registro de 06/12 existe em app/docs/PROMPTS.md:3602. Literal integral do x_4, hash Git e números das sondas [nao verificado].

## 02/01 00:35 · sessao caf6461b9811 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/colaboradores/views_uniformes.py:117

Cura entregue na cópia, sem commit. [nao verificado]

### Decisões

- **V-1:** lista e abertura automática compartilham a regra de supervisor. `views_uniformes.py:55`, `:117`.
- **V-2:** pedidos encerrados continuam elegíveis à abertura. `views_uniformes.py:117`.
- **V-3:** endereço sem supervisor conserva a abertura automática. `views_uniformes.py:117`.
- **V-4:** permissões, gravação e abertura por clique preservadas. `views_uniformes.py:132`, `:154`, `:167`.
- **V-5:** um mapa de donos e até uma consulta adicional por inspeção do código. `views_uniformes.py:50`, `:117`. Medição em execução [nao verificado].

### Três mutantes a plantar

| Defeito | Teste que pega | [nao verificado]
|---|---|
| Remover a condição de supervisor da abertura | `test_uniformes.py:91` |
| Restringir a abertura aos pedidos abertos | `test_uniformes.py:91`, após Entregar |
| Exigir supervisor para abrir pelo endereço do aviso | `test_smoke_uniformes.py:159` |

**Teto medido pelo diff acumulado:** produto **40/40**, testes **70/70**. [nao verificado]

Sintaxe Python e `git diff --check` conferidos. RED, mutantes e suíte aguardam certificação pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/views_uniformes.py:117, testemunha=estrutura.donos_dos_postos:242, RED=app/colaboradores/tests/test_uniformes.py:56, quem-mais-le=volta dos atos e endereço do aviso, juizes novos=0, padrao=Single Source of Truth.

## 02/01 00:32 · sessao 4dd318f98f86 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/core/tests/test_gestao_campo_uniformes.py:65

Construção entregue na cópia, sem commit. Conferência estática de sintaxe e `git diff --check` concluída. Certificação dos testes, navegador e desempenho [nao verificado]. [nao verificado]

## Decisões implementadas

| Decisão | Implementação |
|---|---|
| S-1 | Modo `campo=True` nas portas de Uniformes. Direitos da central preservados. `app/colaboradores/services/uniformes.py:39,91,178,283` |
| S-2 | Recorte pelo posto do pedido, inclusive na foto e nos endereços diretos. `app/colaboradores/services/uniformes.py:76,186` |
| S-3 | Separados primeiro, depois por antiguidade, com leitura em lote. `app/colaboradores/services/uniformes.py:283,307` |
| S-4 | Contador de separados no Meu dia. `app/core/views_gestao_campo.py:77` |
| S-5 | Entreguei pela porta existente, com autoria e aviso após commit. `app/colaboradores/services/uniformes.py:178,212,218` |
| S-6 | Elegibilidade pela ficha e pelo vínculo do dia, conferida novamente na gravação. `app/colaboradores/services/uniformes.py:80,116,125` |
| S-7 | Travas na ordem posto, pessoa e pedido, com releitura do dono. `app/colaboradores/services/uniformes.py:102,187` |
| S-8 | Separar, Recusar e cadastro sujeitos aos direitos da central. `app/colaboradores/services/uniformes.py:227,240,246` |
| S-9 | Nome cadastrado do autor, carregado em lote. `app/colaboradores/services/uniformes.py:274,286` |
| S-10 | Endereços novos, gravações somente por POST, direito e carimbo conferidos. `app/core/urls.py:34`, `app/core/views_campo_uniformes.py:12,34,47` |
| S-11 | Três botões iguais, controles de 44 px e prova de navegador nas duas cascas. `app/templates/core/gestao_campo.html:6`, `app/core/tests/test_gestao_campo_uniformes.py:191` |
| S-12 | Entradas do celular concentradas no arquivo novo. `app/core/views_campo_uniformes.py:18` |

## Teto

| Linhas acrescentadas | Entregue | Limite |
|---|---:|---:|
| Produto | 200 | 200 |
| Testes | 220 | 220 | [nao verificado]

Contagem por `git diff --numstat HEAD`, acrescida integralmente dos arquivos novos.

## Dez pontos para plantar defeitos

Mutantes propostos para execução individual pelo Code.

| # | Defeito | RED correspondente |
|---|---|---|
| 1 | Recortar pela ficha atual | `test_gestao_campo_uniformes.py:89` |
| 2 | Liberar foto alheia ou retirar a conferência do carimbo | `test_gestao_campo_uniformes.py:101` |
| 3 | Retirar a releitura do dono sob a trava | `test_gestao_campo_uniformes.py:117` |
| 4 | Ignorar o vínculo do dia | `test_gestao_campo_uniformes.py:133` |
| 5 | Aceitar Entreguei antes de Separado | `test_gestao_campo_uniformes.py:140` |
| 6 | Suprimir a idempotência ou inverter a ordem das travas | `test_gestao_campo_uniformes.py:148` |
| 7 | Devolver o pedido existente de outro posto | `test_gestao_campo_uniformes.py:161` |
| 8 | Exibir CPF como autor ou retirar o carregamento em lote dos autores | `test_uniformes_pessoa.py:74`, `test_gestao_campo_uniformes.py:180` |
| 9 | Autorizar os supervisores nas portas da central | `test_gestao_campo_uniformes.py:171` |
| 10 | Retirar a igualdade dos três botões ou reduzir seus controles abaixo de 44 px | `test_gestao_campo_uniformes.py:191` |

O caso de origem também verifica a prioridade dos Separados (`test_gestao_campo_uniformes.py:65`). A retirada do contador tem RED próprio em `app/core/tests/test_gestao_campo.py:191`.

Execução na BASE e morte dos mutantes [nao verificado].

## Saldos registrados

- Histórico da Gestão de campo precisa reconhecer os passos de Uniformes. `app/core/atos_de_gestao.py:577`, `app/colaboradores/services/uniformes.py:214`.
- A leitura viva do Meu dia com aviso pendente continua sendo um saldo. `app/chamados/services/resolver_lavrado.py:137`. Tempo efetivo [nao verificado].

**AVISO AO RONALD:** após certificação, abrir Gestão de campo → Uniformes, escolher a peça, pedir para alguém da equipe, separar pela central e tocar em **Entreguei** no celular. Conferir o aviso e o nome do supervisor na gaveta central. `app/templates/core/_gestao_campo_uniformes.html:13,20`, `app/colaboradores/services/uniformes.py:218,274`.

**LEI-AKITA:** origem=`app/colaboradores/services/uniformes.py:91,178` | testemunha=`app/colaboradores/services/estrutura.py:454` | RED=`app/core/tests/test_gestao_campo_uniformes.py:65` | juízes novos=0 | padrão=Single Writer Principle.

## 02/01 00:29 · sessao 5bc87572c22a · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construtor do lote 2, com RED primeiro | onde: app/templates/ferias/saldo.html:46

Os cinco lugares continuam abertos. Todos podem ser fechados sem tocar em `models.py`. A simulação do DP também precisa acompanhar a correção do FE09. (`app/templates/ferias/saldo.html:46`, `:70`, `app/ferias/services.py:695`, `:889`, `app/ferias/views.py:65`, `app/relatorios/services.py:319`, `app/ferias/management/commands/listar_ferias_dp.py:100`.)

Os anexos foram consultados pelo texto fornecido na pergunta. Seus arquivos não estavam disponíveis na cópia. A identidade do commit não pôde ser confirmada por Git. Nenhum teste foi executado e nenhuma escrita foi realizada. [nao verificado: execução dos testes e identidade do commit] [nao verificado]

## 1. Mapa dos cinco lugares

| Lugar | Conta de hoje | Juiz de destino | Medida fornecida |
|---|---|---|---|
| FE05 | `saldo.html:46` | `models.py:235` — `pode_agendar` | Igual por construção |
| FE08 | `saldo.html:70` | `models.py:342` — `pode_cancelar_em` | 0 diferenças, 3 iguais |
| FE07 | `services.py:889` | `models.py:247` — `pode_excluir` | 0 diferenças, 561 iguais |
| FE25 | `views.py:65`, `relatorios/services.py:319` | `models.py:257` — `vencendo` | 0 diferenças, 39 iguais |
| FE09 | `services.py:695` | `models.py:353` — `pode_corrigir_concluida` | Concorrência não medida |

Caminhos da tabela relativos a `app/ferias/`, exceto os templates em `app/templates/ferias/` e o PDF em `app/relatorios/`. Medidas do anexo `x_2_lista_3112.md:26`, `:31`, `:32`, `:34`, `:46`.

**Lugares já curados:**

- FE05 na seção do colaborador, que consulta `p.pode_agendar`. (`app/templates/ferias/_secao_colab.html:57`)
- FE08 na mesma seção, que consulta o resultado calculado pela view com o dia recebido. (`app/ferias/views.py:846`, `app/templates/ferias/_secao_colab.html:159`)
- FE07 na oferta do botão Excluir. (`app/templates/ferias/_secao_colab.html:100`)
- FE25 no contador principal e no relatório CSV de férias a vencer. (`app/ferias/views.py:37–38`, `app/relatorios/views.py:429–430`)
- FE06 na proposta de agendamento pela IA. (`app/core/views_ia.py:594–601`)

## 2. FE05 — Agendar e a guarda

Trocar a condição do botão por `{% if p.pode_agendar %}`. A propriedade retorna exatamente a condição atualmente escrita no template. (`app/templates/ferias/saldo.html:46`, `app/ferias/models.py:235–236`)

A lista `PASSIVO_RECALCULO_PIRAMIDE` tem uma única pendência, a FE05. Deve terminar como `()`. (`app/core/juizes.py:2127–2131`)

Os dois testes que precisam de adaptação são: [nao verificado]

- `test_M3_template_volta_ao_predicado_proprio`. Substituir a leitura do template real por uma pequena string contendo o predicado antigo e seu `endif`. Preservar as verificações do template curado, do defeito reintroduzido e da exceção morta. (`app/core/tests/test_piramide_dos_juizes.py:408–422`)
- `test_M3_catraca_morde_segundo_sitio_e_excecao_morta`. Usar a mesma condição antiga como texto do próprio teste. Continuar exigindo uma ocorrência inicial, uma ocorrência adicional detectada e a detecção da exceção morta. (`app/core/tests/test_piramide_dos_juizes.py:451–466`)

O detector continua reconhecendo o predicado duplicado, inclusive quando o passivo está vazio. (`app/core/management/commands/gerar_diagrama.py:1115–1124`, `:1150–1162`)

## 3. FE08 — Cancelar

Hoje a tela oferece Cancelar para qualquer agendamento com estado `agendado`. O juiz exige também que a data de início seja posterior ao dia recebido. (`app/templates/ferias/saldo.html:70`, `app/ferias/models.py:336–343`)

O caminho mais curto é reutilizar `_contexto_secao_ferias`, passando `_hoje_ferias(request)`, e consumir `p.ags_no_dia` e `ag.cancelavel_no_dia` no template de saldo. (`app/ferias/views.py:16–20`, `:108–129`, `:833–848`)

| Consultas adicionais por agendamento | Hoje | Depois |
|---|---:|---:|
| Julgamento do botão Cancelar | 0 | 0 |

Os agendamentos já são carregados com `prefetch_related`, e o juiz consulta somente campos do objeto. O total efetivo de consultas da requisição precisa ser confirmado no teste. (`app/ferias/views.py:119–121`, `:836–846`, `app/ferias/models.py:336–343`)

**Achado de escopo:** o escritor do cancelamento comum já barra concluídos e cancelados sob trava, mas ainda admite agendados cuja data passou e agendamentos em gozo. O aval deste lote pede a cura do botão. Registrar essa diferença separadamente. (`app/ferias/services.py:661–676`, `app/ferias/models.py:307–308`, `x_1_aval.txt:7`)

## 4. FE07 — Excluir ciclo

O escritor conta somente `agendado`, `em_gozo` e `concluido`. O juiz considera impeditivo qualquer agendamento cujo estado seja diferente de `cancelado`, incluindo um estado irregular vazio. (`app/ferias/services.py:889–891`, `app/ferias/models.py:247–248`)

Depois de adquirir `_travar_periodo`, perguntar `vivo.pode_excluir`. Somente na recusa, contar os agendamentos não cancelados para preencher a mensagem existente:

> Periodo tem %d agendamento(s) ativo(s) — cancele antes de excluir.

A contagem serve à mensagem. A decisão pertence à propriedade. (`app/ferias/services.py:887–894`, `app/ferias/models.py:247–248`)

**Travas:**

- Agendamento existente, período aquisitivo, ausência, nessa ordem. (`app/ferias/services.py:636–658`)
- Criação de agendamento e exclusão de ciclo disputam a mesma trava do período. Se a criação gravar primeiro, a exclusão precisa enxergar o agendamento recém-gravado. (`app/ferias/services.py:575–594`, `:881–894`)
- Criação e edição de vários ciclos usam primeiro a trava consultiva do colaborador, depois os ciclos em ordem de PK. (`app/ferias/services.py:471–487`)
- Quando a exclusão é permitida, conservar o `delete()` individual, que limpa a ausência vinculada ao agendamento. (`app/ferias/services.py:892–894`, `app/ferias/models.py:453–456`)

## 5. FE25 — Lista e PDF a vencer

O juiz considera vencendo um período adquirido pela situação calculada, com saldo e limite dentro da janela de 60 dias. Um período com limite anterior a hoje está vencido. (`app/ferias/models.py:99–106`, `:251–263`)

Na lista, aplicar os filtros atuais de empresa e posto, preservar a ordenação e consultar `vencendo` antes do corte de 300. O filtro de estado gravado deve sair. (`app/ferias/views.py:62–76`)

No PDF, aplicar o mesmo juiz antes de formar `periodos` e calcular `total`. O PDF já percorre todos os registros selecionados da empresa e informa esse total. (`app/relatorios/services.py:312–323`, `:339`, `:369–379`)

**Quem está depois das 300?** Um período válido que hoje fica na posição 301 pode entrar na lista quando um dos anteriores for recusado pelo juiz. O contador principal já consulta o juiz sobre o universo inteiro. O PDF de gestão também pode incluir esse período, pois não tem o corte de 300. (`app/ferias/views.py:37–38`, `:76`, `app/relatorios/services.py:322–323`)

O dado fornecido registra 39 iguais. Quantos períodos existem além do limite da tela e quantos mudariam de posição em produção estão [nao verificado].

Existe ainda uma diferença de recorte entre lista e PDF. O botão do PDF encaminha empresa e situação, enquanto a lista também aceita posto. Fica fora do lote. (`app/templates/ferias/lista.html:63–70`, `app/ferias/views.py:74–75`, `:767–776`)

## 6. FE09 — Corrigir férias concluídas

A view faz a pergunta correta antes de chamar o escritor. O escritor relê o agendamento sob trava, porém, quando recebe `permitir_concluido=True`, recusa somente o estado cancelado. (`app/ferias/views.py:439–452`, `app/ferias/services.py:695–696`)

A cura cabe imediatamente depois de `_travar_agendamento` e antes da primeira alteração do saldo:

```python
if permitir_concluido and not vivo.pode_corrigir_concluida:
    raise AgendamentoNaoCancelavel(vivo.status)
```

A exceção existente transporta o estado encontrado sob trava. Isso preserva seu contrato com os outros chamadores. (`app/ferias/services.py:599–612`, `:696–706`)

Frase proposta para a recusa concorrente:

> As férias mudaram e já não estão concluídas. Atualize a tela. Nada foi alterado.

Hoje, a recusa passa por `except AgendamentoNaoCancelavel`, que responde que já estava cancelado. `_resp` devolve a seção atualizada via HTMX ou chama `resposta_acao` para voltar ao saldo. (`app/ferias/views.py:431–435`, `:456–457`)

**Cuidado com a escrita na resposta:** a renderização da seção chama `sincronizar_status` dos períodos, que pode gravar. Para a nova recusa concorrente, o próprio `resposta_acao` pode entregar o toast HTMX com HTTP 204 ou o redirecionamento convencional, evitando essa sincronização dentro do POST recusado. A trilha normal de recusa continua disponível. (`app/ferias/views.py:839–840`, `:872–879`, `app/ferias/services.py:398–402`, `app/core/respostas.py:164–192`)

Outros chamadores de `executar_cancelamento_admin`:

- Cancelamento individual do admin. (`app/ferias/views.py:398`)
- Cancelamento em massa. (`app/ferias/views.py:618`)
- Simulação do DP. (`app/ferias/management/commands/listar_ferias_dp.py:100`)
- Testes de cancelamento, realinhamento, exclusão e integração com ausências. (`app/ferias/test_cancelar_2x.py:121`, `:156`, `app/ferias/test_hj090_um_juiz.py:99`, `:141`, `app/ferias/test_hj090_volta5.py:70`, `app/ponto/tests/test_abono_a4_portas.py:672`)

## 7. Comando `listar_ferias_dp`

A simulação passa `permitir_concluido=True` para todos os históricos futuros não cancelados, inclusive os agendados e em gozo. (`app/ferias/management/commands/listar_ferias_dp.py:62`, `:77–86`, `:100`)

Trocar o argumento para `permitir_concluido=ag.pode_corrigir_concluida`. As demais férias continuam passando pelo cancelamento administrativo comum. (`app/ferias/models.py:346–357`, `app/ferias/management/commands/listar_ferias_dp.py:100–108`)

A simulação continua restrita à sombra, consulta o juiz do agendamento normal e desfaz a transação. (`app/ferias/management/commands/listar_ferias_dp.py:52–53`, `:98–116`)

## 8. Models e rito

**Zero linha em `app/ferias/models.py`.** Os cinco juízes já existem. A recusa do FE09 também pode aproveitar a exceção existente. (`app/ferias/models.py:235`, `:247`, `:257`, `:342`, `:353`, `app/ferias/services.py:609`)

O arquivo está expressamente classificado como mão única de dinheiro. De toda forma, este lote exige opus final pela concorrência e pelo aval específico. (`bin/mao_unica.py:29–31`, `.claude/skills/cura-e-selos/SKILL.md:50–57`, `x_1_aval.txt:17`)

## 9. Quem mais lê

| Consumidor | Conferência |
|---|---|
| Aplicativo do colaborador | Lista os agendamentos registrados. POST recusado com 405. (`app/api/views.py:2195–2228`) |
| Copiloto administrativo | Consulta o juiz do agendamento e usa a porta de escrita. (`app/core/views_ia.py:600`, `:738–750`) |
| Robô de mensageria | Recebe o número de férias a vencer da API e o repassa. (`app/api/views_mensageria.py:919–922`, `:965–974`, `mensageria/nucleo/ferramentas.py:1095–1113`) |
| Relatório de férias a vencer | HTML e CSV já perguntam a `vencendo`. (`app/relatorios/views.py:429–444`) |
| Mapa e ADR | Declaram a autoridade dos modelos e registram a duplicação FE05. (`app/docs/MAPA/ausencia-ferias.md:13–45`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:45–51`) |

**Achado adicional no robô:** `periodos_vencendo` ainda seleciona pelo estado gravado `adquirido`, reproduzindo a divergência do FE25. Tem dois leitores na API de mensageria. Registrar para a fila, pois esse lugar não consta do lote autorizado. (`app/ferias/services.py:256–270`, `app/api/views_mensageria.py:921`, `:1066`, `x_1_aval.txt:7`)

### Testes existentes que exigem atenção [nao verificado]

- Os dois testes M3 falham por dependerem do template antigo após sua cura, por inspeção das asserções. (`app/core/tests/test_piramide_dos_juizes.py:412`, `:461`)
- O selo 3 exige que a remoção do predicado e a retirada da pendência aconteçam juntas. (`app/core/tests/test_piramide_dos_juizes.py:166–172`)
- Preservar os testes de exclusão com agendamento vivo e somente cancelado. (`app/ferias/test_hj090_um_juiz.py:381–398`)
- Preservar a recusa do segundo cancelamento, inclusive pela porta das concluídas. (`app/ferias/test_cancelar_2x.py:144–161`)
- Preservar a justificativa obrigatória e a trilha de correção bem-sucedida. (`app/ferias/test_corrigir_concluida.py:69–87`)
- Preservar o selo de relação entre a API, o leitor de férias a vencer e a propriedade. (`app/ferias/test_services_leitura.py:61–65`)

Resultado efetivo da suíte [nao verificado]. [nao verificado]

## 10. Só registrar — Quem vê os botões sem direito

A página de saldo admite qualquer usuário autenticado com `ver_ferias`, além do próprio colaborador cujo saldo está sendo consultado. (`app/ferias/views.py:107–117`)

Por padrão, os setores Supervisão, DP e TI recebem tanto `ver_ferias` quanto `editar_ferias`. Superusuários ativos também têm ambas as ações. As permissões efetivas podem variar por conta e grupo. (`app/colaboradores/mixins.py:348–365`, `:391–433`)

Assim, os usuários afetados são:

- O próprio colaborador sem `editar_ferias`, quando possui períodos ou agendamentos que satisfazem as condições de exibição.
- Qualquer conta com `ver_ferias` e sem `editar_ferias`.

As duas portas exigem `editar_ferias`, e a de cancelamento também exige POST. (`app/templates/ferias/saldo.html:46–50`, `:70–76`, `app/ferias/views.py:289–291`, `:349–351`)

A sessão deve medir contas distintas nesses dois grupos, considerando os alvos efetivamente exibidos e os acessos à página. Os dashboards do colaborador já têm testes que exigem a ausência do link de saldo, embora a rota continue acessível ao titular. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37–55`, `app/ferias/urls.py:13`)

Quantidade de contas afetadas e acessos reais [nao verificado].

## 11. Perguntas de lei

Nenhuma pergunta de lei impede o lote.

Conferidos os princípios de juiz único, escritor único, teste pela regra, escopo literal e contador ligado ao universo, além das decisões sobre aparência e botão que oferece ação. (`CLAUDE.md:14–45`, `app/docs/LEIS.md:138`, `app/docs/LEIS-UI.md:12–25`, `:39–41`, `:203–206`)

O caso dos direitos dos botões fica registrado por determinação expressa do aval. A emenda da P4 consta do anexo fornecido. (`x_1_aval.txt:13–14`, `app/docs/CORTES.md:647`)

# BRIEF PARA O CONSTRUTOR

**OBRA PIRAMIDE-DOS-JUIZES — lote 2**

**PAPEL:** construtor. Teto de 40 linhas de produto e 90 de teste, somente linhas que entram. Duas voltas. RED primeiro, oito defeitos plantados, verificador Codex, guarda da pirâmide, suíte do comboio e opus final com APROVA-DIFF. (`x_1_aval.txt:17–20`) [nao verificado]

leitores:

```text
app/templates/ferias/saldo.html:46 — oferta de Agendar.
app/templates/ferias/saldo.html:70 — oferta de Cancelar.
app/ferias/views.py:108 — contexto do saldo.
app/ferias/views.py:65 — seleção de períodos a vencer.
app/ferias/views.py:37 — contador de períodos a vencer.
app/ferias/views.py:439 — oferta e guarda da correção concluída.
app/ferias/views.py:833 — contexto já servido pelos juízes.
app/relatorios/services.py:319 — seleção do PDF.
app/relatorios/views.py:430 — relatório já curado.
app/ferias/management/commands/listar_ferias_dp.py:100 — simulação.
app/api/views.py:2195 — registro de férias no aplicativo.
app/api/views_mensageria.py:921 — número de férias a vencer do robô.
app/core/tests/test_piramide_dos_juizes.py:166 — selo do recálculo.
app/core/management/commands/gerar_diagrama.py:1150 — detector.
app/docs/MAPA/ausencia-ferias.md:13 — autoridade do vencimento.
```

escritores:

```text
app/ferias/services.py:563 — cria agendamento.
app/ferias/services.py:661 — cancelamento comum.
app/ferias/services.py:679 — cancelamento administrativo.
app/ferias/services.py:711 — alteração concorrente de datas.
app/ferias/services.py:881 — exclusão de ciclo.
app/ferias/services.py:367 — sincronização do estado do período.
app/ferias/services.py:969 — sincronização do estado do agendamento.
app/ponto/services/ausencia.py:1756 — rejeição das ausências.
app/ferias/models.py:453 — remoção de agendamento e ausência.
app/ferias/views.py:460 — trilha de sucesso da correção.
```

decisoes:

- **L-1.** Ciclo adquirido com saldo positivo oferece Agendar pela propriedade `pode_agendar`. (`app/ferias/models.py:235`)
- **L-2.** Agendamento com início amanhã oferece Cancelar e um agendamento iniciado hoje ou antes não oferece, pelo dia entregue à view. (`app/ferias/models.py:336–343`)
- **L-3.** Ciclo com qualquer agendamento não cancelado, inclusive estado vazio, recusa exclusão sob trava com a mensagem existente. (`app/ferias/models.py:247–248`, `app/ferias/services.py:891`)
- **L-4.** Ciclo com somente agendamentos cancelados pode ser excluído pela porta existente. (`app/ferias/models.py:247–248`, `app/ferias/services.py:892–894`)
- **L-5.** Em 31/12, ciclo com saldo e limite em 29/12 fica fora da lista e do PDF de férias a vencer. (`app/ferias/models.py:99–106`, `:257–263`)
- **L-6.** A posição 301 pode entrar entre as 300 linhas visíveis quando o juiz recusar um predecessor. (`app/ferias/views.py:76`)
- **L-7.** Férias que estavam concluídas e passaram a agendadas antes da trava recusam a correção com mensagem própria, preservando saldo, datas, estado, ausências e trilha do ato concorrente. (`app/ferias/models.py:353–357`, `app/ferias/services.py:696–706`, `:738–748`)
- **L-8.** Na simulação, somente férias concluídas usam a autorização especial e todos os resultados continuam sendo desfeitos. (`app/ferias/management/commands/listar_ferias_dp.py:98–116`)

### Testes RED e controles [nao verificado]

1. **T1:** o passivo de recálculo precisa estar vazio e recolocar o predicado antigo produz uma ocorrência proibida. (`app/core/tests/test_piramide_dos_juizes.py:166`, `:408`)
2. **T2:** o saldo esconde Cancelar no dia de início, mostra no dia anterior e usa a data da view, com zero consulta adicional por agendamento. (`app/ferias/test_hj090_volta7.py:278–307`)
3. **T3:** ciclo com agendamento de estado vazio permanece integralmente gravado após tentativa de exclusão. (`app/ferias/test_hj090_um_juiz.py:381`)
4. **T4:** em duas conexões reais, a criação ganha a trava do período e a exclusão posterior preserva o ciclo e o novo agendamento. O caso regular é controle já protegido, e a variante com estado legado vazio faz o RED. (`app/ferias/services.py:575`, `:888`, `app/ponto/tests/test_abono_a4_portas.py:485–519`)
5. **T5:** a lista rejeita adquirido vencido, aceita adquirido pela regra mesmo com estado gravado atrasado e inclui o válido após 300 candidatos recusados. (`app/ferias/views.py:65–76`)
6. **T6:** o PDF entrega o total e os registros elegíveis pela regra, inclusive com estado gravado atrasado. (`app/relatorios/test_pdf_ferias.py:20–30`)
7. **T7:** duas conexões carregam a foto da concluída e uma corrige suas datas para o futuro enquanto a outra tenta cancelar pela porta da concluída. A segunda recebe recusa sem 500 e preserva o estado integral deixado pela primeira. Conferir HTMX e a resposta convencional. (`app/ferias/services.py:696–706`, `:724–750`, `app/ferias/views.py:452–457`)
8. **T8:** simular concluída, agendada e em gozo pela porta real, conferir o argumento utilizado, os vereditos apresentados e a restauração dos registros. (`app/ferias/management/commands/listar_ferias_dp.py:89–116`)

Os testes concorrentes devem usar `TransactionTestCase`, conexões independentes e espera observável pela trava. Há infraestrutura de ensaio com `pg_blocking_pids` na suíte. (`app/ponto/tests/test_abono_a4_portas.py:357`, `:485–519`)

### Oito defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| 1. Reintroduzir a condição própria de Agendar no template | T1 |
| 2. Mostrar Cancelar somente pelo estado gravado | T2 |
| 3. Excluir pela lista fechada dos três estados ativos | T3 |
| 4. Consultar `pode_excluir` antes da trava | T4 |
| 5. Restaurar o filtro de estado gravado a vencer na lista e no PDF | T5 e T6 |
| 6. Aplicar o corte de 300 antes de perguntar ao juiz | T5 |
| 7. Omiti

[truncado em 20000 de 21328 caracteres]

## 02/01 00:29 · sessao f577bda244f3 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e navegador | onde: app/ponto/services/geofence.py:105

Peça 2 construída na cópia, com o diff dentro dos dois tetos. A certificação permanece [nao verificado].

## Decisões

| Decisão | Implementação |
|---|---|
| V-1 | Leitura única em lote. `app/ponto/services/geofence.py:105` |
| V-2 | Universo de batidas, substituições e exclusão por histórico. `app/ponto/services/geofence.py:109` |
| V-3 | Medianas arredondadas, mínimos e concentração. `app/ponto/services/geofence.py:127` |
| V-4 | Quatro casos de apresentação. `app/ponto/services/geofence.py:137` |
| V-5 | Quadro, mapa, contagens e destaque de pessoa única. `app/templates/core/gestao_campo.html:23` |
| V-6 | Marca na lista, com leitura em lote. `app/core/views_gestao_campo.py:146` |
| V-7 | POST com CSRF, trava, confirmação e limite de 50 m. `app/core/views_gestao_campo.py:172` |
| V-8 | Porta única de cadastro e trilha estrita na transação. `app/core/views_gestao_campo.py:178` |
| V-9 | Releitura sob trava, impedindo a repetição do ato com o mesmo lugar. `app/core/views_gestao_campo.py:179` |
| V-10 | Recorte conferido antes e depois da trava. `app/core/views_gestao_campo.py:174` |
| V-11 | Endereço novo independente. Tetos dos testes elevados para 15 e 16 consultas. `app/core/urls.py:26`, `app/core/tests/test_gestao_campo.py:248` |
| V-12 | Comprovante assinado, vinculado ao posto. Gravação da mediana recalculada no servidor. `app/core/views_gestao_campo.py:164`, `app/core/views_gestao_campo.py:181` |

## Teto medido

Incluídos os arquivos novos na contagem.

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/ponto/services/geofence.py:105` | 52 |
| `app/core/views_gestao_campo.py:133` | 45 |
| `app/core/urls.py:26` | 1 |
| `app/templates/core/gestao_campo.html:23` | 33 |
| `app/static/js/gestao-campo-lugar.js:1` | 26 |
| **Produto** | **157/190** |
| `app/core/tests/test_gestao_campo.py:293` | 65 |
| `app/ponto/tests/test_lugar_da_equipe.py:1` | 92 |
| `app/core/tests/test_smoke_validar_posto.py:1` | 53 |
| **Testes** | **210/210** | [nao verificado]

## Dez defeitos a plantar

| Mutante | RED que deve detectá-lo |
|---|---|
| 1. Retirar a conferência do dono | `app/core/tests/test_gestao_campo.py:301` |
| 2. Retirar a segunda conferência do dono | `app/core/tests/test_gestao_campo.py:313` |
| 3. Calcular o lugar usando o pino anterior à trava | `app/core/tests/test_gestao_campo.py:324` |
| 4. Permitir validar novamente um pino já correto | `app/core/tests/test_gestao_campo.py:343` |
| 5. Retirar a exclusão pelo histórico de vínculo | `app/ponto/tests/test_lugar_da_equipe.py:68` |
| 6. Atribuir substituição ao posto da ficha | `app/ponto/tests/test_lugar_da_equipe.py:78` |
| 7. Incluir batida retirada | `app/ponto/tests/test_lugar_da_equipe.py:84` |
| 8. Ignorar o limite de 50 m | `app/core/tests/test_gestao_campo.py:336` |
| 9. Gravar também o raio recebido no POST | `app/core/tests/test_gestao_campo.py:343` |
| 10. Aceitar concentração de 6 em 10 | `app/ponto/tests/test_lugar_da_equipe.py:46` |

Variantes complementares do RED-CERTO incluem eliminar os casos a e b, reduzir os mínimos para nove batidas e dois dias, e excluir a igualdade de 70%. `app/ponto/tests/test_lugar_da_equipe.py:34`, `:40`, `:60`.

## Certificação pendente

- Caso de origem escrito para as duas cascas a 375 px. `app/core/tests/test_smoke_validar_posto.py:25`, `:27`. Execução [nao verificado].
- Sintaxe dos seis arquivos Python conferida por AST. Verificação JavaScript pendente por ausência de Node no ambiente. `app/static/js/gestao-campo-lugar.js:1`.
- A reavaliação seca atual recarrega o posto das ocorrências ligadas à batida. A medição com pinos propostos em memória merece conferência própria antes do pouso. `app/ponto/services/geofence.py:486`.
- RED na BASE, mutantes, suíte, concorrência em conexões distintas, tempo de abertura e números de produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/geofence.py:105, testemunha=batidas com posição e cadastro do posto, RED=app/ponto/tests/test_lugar_da_equipe.py:34 e app/core/tests/test_smoke_validar_posto.py:25, quem-mais-le=app/core/views_gestao_campo.py:133 e :152, app/ponto/signals.py:332, juizes novos=0, padrao=Single Writer Principle.

## 02/01 00:27 · sessao b0e2e575e611 · TEXTO-CRU-EM-COMANDO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: conferir texto literal na prova | onde: app/core/tests/test_smoke_texto_cru.py:21

**Bloqueio**

- A sonda conta ocorrências de `data-cru`. Um texto escapado duas vezes também satisfaz essa contagem. É preciso conferir o texto literal completo. app/core/tests/test_smoke_texto_cru.py:16-37.

**1. Conferência das onze telas**

- Cobrança, hora protegida. app/templates/chamados/partials/_js_cobranca.html:55.
- Gaveta genérica, mensagem de erro protegida. app/templates/core/_drawer_generico.html:62.
- Usuários AD, senha, codename e atributos protegidos. app/templates/core/config/usuarios_ad.html:319,368,371.
- Dashboard, foto, coordenadas, justificativas, distância, histórico, cadastro, origem, terminal, escala, posto e erro protegidos. app/templates/core/dashboard2.html:249-317.
- Painel operacional, quatro campos protegidos. app/templates/core/painel_operacional.html:369-371.
- TV, nome, inicial, tempo, empresa e contagens protegidos. app/templates/core/painel_tv.html:216-237.
- Calendário, tamanho convertido em número. app/templates/escala/folga_calendario_editar.html:114.
- Justificativas e Turnos abertos, filtro e nome protegidos. app/templates/ponto/fila_justificativas.html:68, app/templates/ponto/turnos_abertos.html:130.
- Espelho e Histórico, nomes, empresas e matrícula protegidos. app/templates/relatorios/espelho_lote.html:101-102, app/templates/relatorios/historico_chamados.html:170-173.
- A correspondência individual dos 42 lugares [nao verificado]. O dossiê fornecido não os enumera.
- Foto usa `this.src`, com armazenamento de arquivos, e mapa usa coordenadas numéricas. app/templates/core/dashboard2.html:249,254,328, app/core/views.py:1023,1042-1043, app/config/settings/saas.py:109.
- Os atributos `data-*` continuam disponíveis pelo `dataset`. app/templates/core/painel_operacional.html:376, app/templates/core/config/usuarios_ad.html:391, app/templates/relatorios/historico_chamados.html:179-180.

**2–4. Escape, carregamento e valores**

- Nenhum escape duplo encontrado nos caminhos JSON conferidos. app/core/views.py:1025-1056, app/relatorios/views.py:853-863, app/ponto/views.py:3358-3368.
- O `escapejs` da TV e dos Turnos protege a passagem inicial para JavaScript. app/templates/core/painel_tv.html:146-159, app/templates/ponto/turnos_abertos.html:78.
- As duas bases carregam `hxEsc` com `defer`. Seus consumidores examinados chamam a função em eventos ou respostas assíncronas. app/templates/base.html:83, app/templates/base_app.html:77, app/templates/core/dashboard2.html:229-244, app/templates/core/config/usuarios_ad.html:300-319, app/templates/relatorios/historico_chamados.html:161.
- A TV independente carrega a peça antes da montagem inicial. app/templates/core/painel_tv.html:7,339.
- O calendário monta durante a carga e dispensa `hxEsc`. app/templates/escala/folga_calendario_editar.html:114,140.
- `hxEsc(null)` retorna `''`; `hxEsc(0)` retorna `'0'`. app/static/js/hasner-ui.js:81-87. Datas e coordenadas continuam formatadas como antes. app/templates/core/dashboard2.html:217-226,253.

**5. Guarda e fila**

- Fila 1 — a guarda ainda perde variáveis locais, campos indiretos, ternários e expressões repartidas entre linhas. Exemplos atuais de valores controlados aparecem em app/templates/core/dashboard2.html:226, app/templates/core/painel_tv.html:194-197, app/templates/core/painel_operacional.html:369. Falso positivo atual [nao verificado]. A guarda pode acusar expressões seguras por desconhecer o destino do valor. app/core/tests/test_contract_template_bem_formado.py:124-142.
- Fila 2 — Inteligência, fora das onze telas, ainda precisa proteger valores textuais da tabela. app/templates/inteligencia/index.html:313-320, app/inteligencia/views.py:240.
- Fila 3 — matrícula nula no Histórico passa de `null` visível para vazio. O modelo admite nulo, embora a gravação normal atribua matrícula. app/templates/relatorios/historico_chamados.html:170-173, app/colaboradores/models.py:304,430-440. Ocorrência em produção [nao verificado].

**6–8. Filtro, provas e teto**

- `urlencode` preserva acentos e espaços na troca de empresa. O servidor recupera o parâmetro por `GET` e aplica os mesmos filtros reconhecidos. app/templates/ponto/fila_justificativas.html:68-72, app/ponto/views.py:1723-1737. Clique efetivo [nao verificado].
- Por leitura, os vermelhos detectam a ausência da cura pelos motivos esperados. As conferências antigas continuam presentes. app/core/tests/test_smoke_texto_cru.py:39-53, app/core/tests/test_contract_template_bem_formado.py:181-211.
- O teste antigo do calendário confere a edição e a gravação dos dias. app/escala/tests/test_smoke_clique_folga_calendario.py:423-430.
- Resultado dos nove defeitos plantados [nao verificado].
- Contagem manual do patch fornecido, 36/45 linhas de produto e 80/90 de teste. `git diff --numstat HEAD` [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

## 02/01 00:25 · sessao fe4ce69737c7 · O280 · leitura · origem=Code

RESUMO: achado | proximo: guardar 11a com os REDs abaixo e submeter nova volta ao Ronald | onde: app/ponto/calculador/he_diaria.py:165

**O280 — leitura do LAÇO**

Referências abreviadas: `C/` = `app/ponto/calculador/`, `T/` = `app/ponto/tests/`. Anexos `x_N` são os fornecidos no pedido.

## 1. Mesma classe? SIM

- Anterior: “A indenização e a espera ocupam 05–06; a união desconta apenas 60 e deixa outros 60 para a semana.” `x_2`, bloqueio 4.
- Atual: “A entrada antecipada já saiu do trabalho [...] `_retidos` retira mais 60 do trabalho normal.” `x_1`, bloqueio 1.

**Classe: perda da identidade dos minutos julgados, de sua destinação e da causa da indeterminação na passagem do dia para a semana e para o mês.** `C/he_diaria.py:165`, `C/ajustes_semanais.py:36,82`, `C/fechamento.py:63–67,93`.

O número de bloqueios caiu de 14 para quatro, mas o gatilho por classe independe dessa redução. `CLAUDE.md:222–227`.

## 2. Os quatro pontos são verdadeiros?

**Ponto 1 — CONFIRMA, nas quatro variantes numéricas.**

| Variante | Pela regra | Pelo código atual |
|---|---|---|
| Diurna | 5 × 528 − 2.520 = **120** | 120 − 60 = **60** |
| Noturna | 5 × 480 × 8/7 + 60 − 2.520 − 60 = **222,857** | 282,857 − 60 × 8/7 = **214,286** |
| Partida | 480 + 4 × 528 − 2.520 = **72** | 72 − 60 = **12** |
| Horista | 2.400 / 6 = **400** | (2.400 − 60) / 6 = **390** |

Regra: `app/docs/LEIS.md:117`, `app/docs/CORTES.md:4989,4997–5001`. Código: `C/pausa_janela.py:122–126`, `C/he_diaria.py:44–50,146–165`, `C/ajustes_semanais.py:27–40,95,159`.

- Diurna e partida: `fora_entrada=60`, mas `trabalho` já começa às 08h. `sem_aval=60`. `_retidos` procura esses 60 no fim do trabalho que sobrou e retira minutos normais. `C/pausa_janela.py:120–130`, `C/he_diaria.py:62–67,127–165`.
- Noturna: a entrada 21–22 permanece efetivamente trabalhada. A retenção procura os últimos 60 minutos, 06–07, que valem 68,571 legais. A recusa atingia 21–22, que vale 60. `C/noturno.py:17–28`, `C/he_diaria.py:44–50,165`, `C/ajustes_semanais.py:30–40`.
- Horista: a espera diária de 60 gera `pendentes` contendo trabalho normal. `_extras_do_dia` mede esse trecho e a fórmula do descanso desconta 60. `C/noturno.py:117–118`, `C/ajustes_semanais.py:121,159`.

**Ponto 2 — CONFIRMA.**

- 08–17 sem pausa = 540. Indenização conhecida = 60. Dobra possível = **480**. `C/intrajornada.py:46–61,85–89`, `T/test_v3_he_diaria_dos_julgados.py:78–83`.
- A consulta falha e o retorno antecipado de `he_diaria` publica 540 pendentes, antes de retirar o intervalo. `_dia` copia 540 para HE100 e seu subconjunto feriado. `C/he_diaria.py:102–111`, `C/fechamento.py:63–67`.

**Ponto 3 — CONFIRMA.**

- 22–06 menos 60 de pausa = 420 previstos. Saída 07h acrescenta 60 de relógio, todos noturnos pela prorrogação. Espera HE50 = 60 e espera HE50 noturna = **60**. `app/docs/CORTES.md:4991,4993`, `C/noturno.py:17–28`.
- `pendentes` contém 06–07. A composição transporta 60 para HE50 e deixa zero na espera noturna, embora a interseção já seja conhecida. `C/noturno.py:117–118`, `C/fechamento.py:59–67`.

**Ponto 4 — CONFIRMA.**

- 08–14 = 360 minutos, piso de 15. 08–14h30 = 390 minutos, piso de 60. A consulta falhou e o intervalo depende da decisão. Indenização possível de 15 ou 60, portanto sem valor definitivo. `app/escala/models.py:10–24`, `C/intrajornada.py:30–47`.
- `pendente_min=None`, `semana=None`. A semana incorpora a causa numa representação textual do dicionário, com data. O reflexo fica indeterminado, mas `_rubrica` não encontra a causa literal `decisão indisponível` e responde `duvida`. O estado correto é **consulta**. `C/he_diaria.py:145–149`, `C/noturno.py:115–118`, `C/ajustes_semanais.py:81–92,141–149`, `C/fechamento.py:39,93`.

### Portas de produção

| Ponto | Existe caminho para os fatos? |
|---|---|
| 1 | Sim. Cadastro de escalas, inclusive carga acima do limite mediante motivo, `app/escala/services/cadastro_tipo.py:392–426`; vínculo `app/colaboradores/views.py:483–532`; recusa `app/ponto/portas/he.py:187–237`. |
| 1, horista | Sim, por célula explicitamente trabalhada ou cadastro com `tipo_base='intermitente'`. O intermitente comum tem previsto zero, então a montagem artificial do teste exige essa condição adicional. `app/escala/models.py:1079–1082,1364`, `app/ponto/portas/celula.py:696,785–803`, `app/escala/services/cadastro_tipo.py:176–182`, `C/regras.py:386–387`. |
| 2 | Sim. Feriado e vínculo que trabalha no feriado; intervalo indenizável pode ser cadastrado pelo admin. `app/escala/models.py:164,1155,1665–1690`, `app/escala/admin.py:20–28`, `C/cadastro.py:76–87`. |
| 3 | Sim. Marcos noturnos, prorrogação e janela de saída são fatos representáveis. `app/escala/models.py:106–109`, `app/core/models.py:75`, `app/colaboradores/models.py:102`. |
| 4 | Sim. A diferença de piso é admitida pelo juiz e a falha de consulta tem caminho explícito. `app/escala/models.py:10–24,856`, `C/dia_e_pares.py:95–100`. |

As batidas têm a porta `registrar_batida`, e são carregadas e julgadas pelo motor em `app/ponto/registro_batida.py:171,230` e `C/dia_e_pares.py:76–103`. Nos pontos 2 e 4 uma falha real afeta a consulta do lote inteiro. `C/dia_e_pares.py:93–100`.

**Impacto para a ENTRADA-DE-OBRA (2):** 0 colaboradores pagos, 0 minutos pagos alterados, nenhuma competência, conforme `x_6`, IMPACTO, e a chamada de comparação em `app/ponto/management/commands/diff_calculador.py:74–78`. Incidência e minutos candidatos por competência **[nao verificado]**. O dado fornecido não contém ocorrências individuais dessas contraprovas.

## 3. A última volta criou algum deles?

| Ponto | Antes da volta |
|---|---|
| 1 | Já existia. A linha antiga de `x_5`, hunk final de `he_diaria`, já retinha `sem_aval` sobre `livres`. |
| Horista | **A afirmação de efeito novo é falsa.** A fórmula anterior, removida em `x_5`, também descontava `base+espera`: (2.400 − 60)/6 = 390. A volta mudou a origem dos 60 descontados; nesse caso o erro numérico permaneceu igual. `x_5`, hunk final de `ajustes_semanais`; `C/ajustes_semanais.py:159`. |
| 2 | Já existia antes da última volta. O ramo de feriado não foi alterado por `x_5`. `C/he_diaria.py:102–111`. |
| 3 | Já existia na composição anterior. `x_5` acrescentou os trechos pendentes e a divisão HE50/HE100, mas continuou sem transportar a espera noturna. `C/fechamento.py:63–67`. |
| 4 | Já existia. A volta resolveu a consulta quando há espera quantificada. A consulta com quantidade indeterminada continuou sem causa literal. `x_2`, bloqueio 7; `x_5`, hunk de `descanso_e_reflexo`. |

A data exata de nascimento de cada ramo anterior à 11a **[nao verificado]**.

## 4. Reduzir cabe no teto?

Em número líquido de linhas, há trocas conservadoras para os quatro pontos. No teto de linhas que entram pelo `numstat`, o cabimento de todas é **[nao verificado]**: o contrato contabiliza adições, inclusive substituições de linhas da BASE. `x_4`, TETO.

Estas são as trocas literais possíveis para uma redução. Devem ser consideradas conjuntamente.

```diff
--- a/app/ponto/calculador/noturno.py
+++ b/app/ponto/calculador/noturno.py
@@ -115,2 +115,2 @@
-        semana = None if any(t is None for t in indenizados) else TrabalhoSemana(
+        semana = None if any(t is None for t in indenizados) or (any(h.retidos for h in hes) and any(r.base and r.envelope[0] < r.base[0] for r in rs)) else TrabalhoSemana(
             trabalho,janela,_unir(t for ts in indenizados for t in ts),_unir(tolerados),'decisão indisponível' if 'decisão indisponível' in pendencias_he else rs[0].decisao)
--- a/app/ponto/calculador/he_diaria.py
+++ b/app/ponto/calculador/he_diaria.py
@@ -102,2 +102,2 @@
         if falhou or (folga and not (autorizada or feriado and certa)):
-            return _resultado(causa=duvida,campos=campos,pendente=_medida(trabalho),retidos=trabalho)
+            return _resultado(causa=duvida,campos=campos,pendente=None if feriado and (intra.indenizado is None or sobra(intra.indenizado)) else _medida(trabalho),retidos=trabalho)
--- a/app/ponto/calculador/fechamento.py
+++ b/app/ponto/calculador/fechamento.py
@@ -60,2 +60,2 @@
         r[k] = _rubrica(getattr(n, f, 0), conhecido=sum(getattr(q, f, 0) for q in getattr(n, 'cotas', ())),
-                        causas=_textos_de_causas(n.nao_decide.get(f), {}) if n else (), decisao='falta decisão da HE')
+                        causas=_textos_de_causas(n.nao_decide.get(f), {}) if n else (), decisao=None if k.endswith('_noturna') and n and sobra(n.pendente_min or 0) else 'falta decisão da HE')
--- a/app/ponto/calculador/ajustes_semanais.py
+++ b/app/ponto/calculador/ajustes_semanais.py
@@ -142,1 +142,1 @@
-        causas.extend(t for cond,t in ((repousos not in (1,2),'repousos da semana sem cadastro'),(sobra(espera),'decisão indisponível' if consulta else 'falta decisão da HE do dia')) if cond)
+        causas.extend(t for cond,t in ((repousos not in (1,2),'repousos da semana sem cadastro'),(sobra(espera) or consulta and s.trabalho is None,'decisão indisponível' if consulta else 'falta decisão da HE do dia')) if cond)
```

- Ponto 1: semana e descanso do horista ficam sem valor quando a retenção pode ter atingido trabalho normal.
- Ponto 2: conserva o estado da consulta, sem publicar 540 como espera conhecida.
- Ponto 3: a espera noturna fica em dúvida, conservando eventual subtotal conhecido.
- Ponto 4: corrige o estado do reflexo para `consulta`.

Essas trocas custam quatro substituições, zero linhas líquidas. Perdem resposta em casos vizinhos mensuráveis, especialmente entradas noturnas corretamente retidas. A redução também precisa de testes, cujo cabimento nas 228 linhas esgotadas **[nao verificado]**. [nao verificado]

## 5. Conserto da classe, se Ronald autorizar

Há duas causas técnicas ligadas pela mesma classe: destinação física dos minutos perdida na retenção, e informação julgada perdida no transporte. A solução é conservar os trechos reais do próprio dia, medir em cada unidade apropriada e levar a causa da consulta até o consumidor. `C/he_diaria.py:129–165`, `C/ajustes_semanais.py:27–40,82`, `C/fechamento.py:59–67`.

O desconto semanal deve usar os minutos legais **dos trechos efetivamente existentes no trabalho**. A quantidade diária pode continuar em minutos de relógio, conforme a sua régua. `app/docs/CORTES.md:4997`, `C/ajustes_semanais.py:30–40`.

Proposta de diff, para nova volta, **[nao verificado] em execução**.

```diff
--- a/app/ponto/calculador/he_diaria.py
+++ b/app/ponto/calculador/he_diaria.py
@@ -13,2 +13,2 @@
 HE = namedtuple('HE', 'he50_min he100_min he50_noturna_min he100_noturna_min folga_trabalhada_min '
-                     'folga_noturna_min he100_feriado_min he100_feriado_noturna_min pendente_min cotas nao_decide retidos pendente_100_min', defaults=(0,))
+                     'folga_noturna_min he100_feriado_min he100_feriado_noturna_min pendente_min cotas nao_decide retidos pendente_100_min pendente_noturna', defaults=(0,(0,0)))
@@ -70,1 +70,1 @@
-def _resultado(cotas=(), *, causa=None, campos=RUBRICAS[:4], pendente=0, retidos=(), pendente_100=0):
+def _resultado(cotas=(), *, causa=None, campos=RUBRICAS[:4], pendente=0, retidos=(), pendente_100=0, pendente_noturna=(0,0)):
@@ -78,1 +78,1 @@
-              pendente,cotas,dict.fromkeys(campos,causa) if causa else {},retidos,pendente_100)
+              pendente,cotas,dict.fromkeys(campos,causa) if causa else {},retidos,pendente_100,pendente_noturna)
@@ -100,12 +100,14 @@
         if folga and any('classificação do cadastro indisponível' in r.pendencias for r in rs):
             return _resultado(causa='classificação do cadastro indisponível',campos=campos,pendente=None)
+        if feriado and intra.indenizado is None:
+            return _resultado(causa=(duvida,'indenização da intrajornada indisponível') if falhou else 'indenização da intrajornada indisponível',campos=campos,pendente=None)
+        trechos = _fora(trabalho,_pausa(trabalho,intra.indenizado,janela)) if feriado else trabalho
         if falhou or (folga and not (autorizada or feriado and certa)):
-            return _resultado(causa=duvida,campos=campos,pendente=_medida(trabalho),retidos=trabalho)
+            return _resultado(causa=duvida,campos=campos,pendente=_medida(trechos),retidos=trechos,
+                              pendente_100=_medida(trechos) if feriado else 0,
+                              pendente_noturna=(0,_medida(_dentro(trechos,janela))) if feriado else (0,0))
         rubrica = rubrica_da_folga(escala_certa=certa,
                                  folga_e_feriado=feriado,dobra_feriado=feriado,intermitente=False) if folga else 'horas_extras_100_feriado'
         if rubrica=='horas_trabalhadas':
             return _resultado()
-        if feriado and intra.indenizado is None:
-            return _resultado(causa='indenização da intrajornada indisponível',campos=campos,pendente=None)
-        trechos = _fora(trabalho,_pausa(trabalho,intra.indenizado,janela)) if feriado else trabalho
         return _resultado((Cota('feriado' if feriado else 'folga','relogio',trechos,0,_medida(trechos),0,_medida(_dentro(trechos,janela))),))
@@ -162,4 +164,13 @@
     livres = _fora(trabalho,_unir(t for q in cotas for t in q.trechos))
     livres = _fora(livres,_pausa(livres,intra.indenizado,janela)) if intra.indenizado is not None else livres
+    retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))
+    pontas = _retidos(_dentro(livres,ponta),janela,retido,fator)
+    retidos = _unir((*pontas,*_retidos(_fora(livres,pontas),janela,retido-medida(pontas),fator)))
+    if sobra(retido,medida(retidos)) > 0:
+        return _resultado(tuple(cotas),causa=(duvida,'destinação indeterminada') if falhou else 'destinação indeterminada',pendente=None)
+    espera_100 = max(0,pendencia-degrau) if pendencia is not None else 0
+    noturna = _medida(_dentro(retidos,janela))
+    espera_noturna = tuple(0 if not sobra(v,minimo=1e-7) else None if sobra(pendencia-medida(retidos)) else noturna*v/pendencia
+                          for v in ((pendencia or 0)-espera_100,espera_100))
     return _resultado(tuple(cotas),causa=duvida if pendencia or pendencia is None else None,pendente=pendencia,
-                      retidos=_retidos(livres,janela,sem_aval,fator),pendente_100=max(0,pendencia-degrau) if pendencia is not None else 0)
+                      retidos=retidos,pendente_100=espera_100,pendente_noturna=espera_noturna)
--- a/app/ponto/calculador/noturno.py
+++ b/app/ponto/calculador/noturno.py
@@ -11,2 +11,2 @@
-                     'folga_trabalhada_min folga_noturna_min he100_feriado_min he100_feriado_noturna_min pendente_min cotas semana pendentes pendente_100_min',
-                     defaults=(None,None,None,None,None,(),None,(),0))
+                     'folga_trabalhada_min folga_noturna_min he100_feriado_min he100_feriado_noturna_min pendente_min cotas semana pendentes pendente_100_min pendente_noturna',
+                     defaults=(None,None,None,None,None,(),None,(),0,(0,0)))
@@ -117,3 +117,5 @@
         pendentes = _unir(t for h in hes if h.pendente_min for t in h.retidos)
-        resposta[dia] = Noturno(_medida(trabalho),n,legais,*valores[:4],duvidas,*valores[4:],tuple(cotas),semana,pendentes,sum(h.pendente_100_min for h in hes))
+        espera_noturna = tuple(sum(h.pendente_noturna[i] for h in hes) if all(h.pendente_noturna[i] is not None for h in hes) else None
+                              for i in range(2))
+        resposta[dia] = Noturno(_medida(trabalho),n,legais,*valores[:4],duvidas,*valores[4:],tuple(cotas),semana,pendentes,sum(h.pendente_100_min for h in hes),espera_noturna)
     return resposta
--- a/app/ponto/calculador/fechamento.py
+++ b/app/ponto/calculador/fechamento.py
@@ -66,2 +66,8 @@
     if n and sobra(n.pendente_100_min):
         r['extra_100'] = r['extra_100']._replace(espera=n.pendente_100_min)
+    if n:
+        for k, minutos in zip(('extra_50_noturna','extra_100_noturna'), n.pendente_noturna):
+            if minutos is None:
+                r[k] = r[k]._replace(valor=None, estado='consulta' if r[k].estado=='consulta' else 'duvida')
+            elif sobra(minutos):
+                r[k] = r[k]._replace(espera=minutos)
--- a/app/ponto/calculador/ajustes_semanais.py
+++ b/app/ponto/calculador/ajustes_semanais.py
@@ -81,2 +81,4 @@
+            if (n.semana is None or n.pendente_min is None) and any('decisão indisponível' in causa for causa in n.nao_decide.values()):
+                causas.append('decisão indisponível')
             if None in (n.trabalho_min,n.noturno_legais_min,n.noturno_relogio_min) or n.semana is None:
                 causas.append(f'{dia}: {n.nao_decide or "trabalho ou parcelas indisponíveis"}')
```

**Contagem proposta contra a cópia atual:** 32 linhas de produto entrando, 40 de teste abaixo. Contagem acumulada contra a BASE **[nao verificado]**. Sem `.git` na cópia, o hash e o `numstat` acumulado também ficam **[nao verificado]**. [nao verificado]

A proposta conserva a divisão proporcional da parcela noturna que `_he` já utiliza. Quando a espera contém entrada excluída cuja parcela noturna não foi determinada, conserva dúvida nessa subdivisão. `C/he_diaria.py:55–57`.

**Três casos adicionais da classe:**

1. Entrada diurna excluída e saída recusada, ambas de 60: excedente semanal de 180, retenção efetiva de 60, HE semanal de 120. L-097, D-4.
2. Entrada 21h e saída 08h, grade 22–07: retenção legal de 60 + 480/7 = 128,571, HE semanal de 222,857. F9-6, D-4.
3. CCT, 180 minutos pendentes integralmente noturnos: HE50 e sua parcela noturna de 120 à espera, HE100 e sua parcela noturna de 60. `app/docs/CORTES.md:4993`, D-2.

**O que pode quebrar:** pausa indenizada que ocupa a ponta, extra declarada parcialmente consumida, jornada mista, entrada excluída com parcela noturna, e resíduos inferiores a um segundo. Preservar os controles de `T/test_v3_ajustes_semanais.py:121–125`, `T/test_o280_fechamento.py:175–177` e a régua de `C/pontualidade.py:73`. Prova da proposta nesses casos **[nao verificado]**.

## 6. REDs para a sessão rodar hoje

O primeiro diff de testes cobre as quatro variantes do ponto 1 e os dois casos adicionais de retenção. Usa as fábricas existentes em `T/test_v3_ajustes_semanais.py:19–60,203–206`.

```diff
--- a/app/ponto/tests/test_v3_ajustes_semanais.py
+++ b/app/ponto/tests/test_v3_ajustes_semanais.py
@@ -126,1 +126,23 @@
+    def test_RED_reter_so_minutos_do_trabalho(self):
+        js = dict.fromkeys(range(5), jornada('17:48',528))
+        for marcas, bruto, pontas in (('07:00 12:00 13:00 17:48',120,()), ('07:00 12:00 13:00 18:48',180,(('17:48','18:48'),))):
+            c,n = semana(JAN,js|{0:jornada('17:48',528,marcas,decisao='nao')})
+            s, = apura(c,n)
+            self.assertEqual((s.excedente,s.autorizada),(bruto,120))  # L-097, D-4: 5 x 528 - 2520 = 120; a entrada já saiu.
+            self.assertEqual(n[JAN].semana.tolerados,tuple((instante(a,JAN),instante(z,JAN)) for a,z in pontas))
+        noite = ('22:00 07:00 02:00 03:00','22:00 +02:00 +03:00 +07:00',480,{})
+        for saida, bruto, pontas in (('+07:00',282.857142857,(('21:00','22:00'),)),('+08:00',351.428571429,(('21:00','22:00'),('+07:00','+08:00')))):
+            c,n = semana(JAN,dict.fromkeys(range(5),noite)|{0:(noite[0],f'21:00 +02:00 +03:00 {saida}',480,dict(decisao='nao'))})
+            s, = apura(c,n)
+            self.assertAlmostEqual(s.excedente,bruto,6)
+            self.assertAlmostEqual(s.autorizada,222.857142857,6)  # F9-6, D-4: 5 x 480 x 8/7 - 2520.
+            self.assertEqual(n[JAN].semana.tolerados,tuple((instante(a,JAN),instante(z,JAN)) for a,z in pontas))
+        c,n = semana(JAN,js|{0:('08:00 20:00 12:00 16:00','07:00 12:00 16:00 20:00',480,dict(decisao='nao'))})
+        s, = apura(c,n)
+        self.assertEqual((s.excedente,s.autorizada),(72,72))  # L-097, D-4: 480 + 4 x 528 - 2520.
+    def test_RED_horista_entrada_ja_excluida(self):
+        js = dict.fromkeys(range(5),jornada('17:00',480,ciclo='intermitente'))
+        js[0] = jorn

[truncado em 20000 de 24061 caracteres]

## 02/01 00:22 · sessao b672695032a4 · TEXTO-CRU-EM-COMANDO · verificador · origem=Code

RESUMO: [nao verificado] | fila [nao verificado] | proximo: verificar a cópia e o resultado dos nove testes | onde: app/core/tests/test_contract_template_bem_formado.py:202

A leitura independente da cópia ainda não foi realizada. O material fornecido permite identificar a intenção das correções, mas a aprovação da obra permanece [nao verificado].

## 02/01 00:20 · sessao 941e481754f9 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: conferir a prova dos cinco defeitos na pista | onde: app/core/tests/test_modelo_da_casa.py:44

**1. Lista:** as dez coincidem com o aval, inclusive os nomes e acentos. `x_3_aval.txt:6` (anexo), `app/docs/LEIS-UI.md:222`.

**2. Provas externas conferidas individualmente:**

- `test_base_grande` — moldura a 1920×950. `app/ponto/tests/test_smoke_gaveta_ausencia.py:29,186`
- `test_base_menor` — mesma moldura a 1366×650. `app/ponto/tests/test_smoke_gaveta_ausencia.py:29,187`
- `test_app_grande` — moldura na casca app. `app/ponto/tests/test_smoke_gaveta_ausencia.py:29,188`
- `test_app_menor` — moldura na casca app menor. `app/ponto/tests/test_smoke_gaveta_ausencia.py:29,189`
- Colaboradores — título, campos e linhas de 28px. `app/colaboradores/tests/test_lista_no_modelo.py:36-44,87`
- Gaveta da ficha — arredondamento, fundo e moldura. `app/colaboradores/tests/test_gaveta_da_ficha.py:35-41,93,127`
- Ficha completa — título de 18px e tabelas de 28px. `app/colaboradores/tests/test_ficha_no_modelo.py:29-32,50,66`
- Postos — título, campos e linhas de 28px. `app/colaboradores/tests/test_postos_no_modelo.py:43-47,70,100`
- Configurações — título, moldura e botões. `app/core/tests/test_configuracoes_no_modelo.py:18-24,29,46`
- Chamado aberto — título, faixas, cores e largura. `app/chamados/tests/test_chamado_no_modelo.py:88,110,121-125`

Todas são testes descobríveis, com conferências efetivas de aparência pelo código. Execução [nao verificado]. [nao verificado]

**3. Colaboradores:** mantém a chamada no arquivo próprio, sem duplicação pelo selo. `app/colaboradores/tests/test_lista_no_modelo.py:87`, `app/core/tests/test_modelo_da_casa.py:131`.

**4. Renomear ou apagar um método citado:** derruba a trava. Apagar o arquivo também falha na importação. `app/core/tests/test_modelo_da_casa.py:52-56,131`.

**5. Importações:** a classe fica em variável local, sem acrescentar testes à suíte. A descoberta antecede a execução. `app/core/tests/test_modelo_da_casa.py:54-55`, `app/core/runner_quarentena.py:112-115`. Ordem efetiva [nao verificado].

**6. Teto:** pelo patch fornecido, 1 linha de produto e 40 de teste. Cabe exatamente. `app/docs/LEIS-UI.md:222`, `app/core/tests/test_modelo_da_casa.py:3-213`. Numstat e hash [nao verificado], pois a cópia não contém o repositório Git.

**Fila 1:** esvaziar o corpo de um teste mantendo seu nome escaparia da guarda de descoberta. Os corpos atuais contêm conferências. `app/core/tests/test_modelo_da_casa.py:55`.

Os cinco defeitos plantados têm conferências correspondentes no código. Resultado da pista [nao verificado].

## 02/01 00:19 · sessao eda4cc245bb0 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a releitura e o tratamento de falhas | onde: app/ponto/services/geofence.py:454

**Bloqueios**

- **B1 — Erro engolido.** O evento inteiro está dentro de `engolir`. Se falhar no quinto chamado, os quatro anteriores ficam encerrados, o quinto sofre rollback e os seguintes deixam de ser examinados. A central recebe sucesso. É comportamento herdado, mas alcança o caminho desta peça. `app/ponto/signals.py:337-348`, `app/core/observ.py:86-91`, `app/colaboradores/views.py:1071-1077`.
- **B2 — Divergência sem aplicar.** Carregue um chamado aberto cuja premissa morreu, encerre-o no banco e passe a instância antiga aos dois modos. O dry-run ainda o conta. O apply relê e descarta. A releitura do chamado precisa atender aos dois modos. O teste atual cobre somente dados estáveis. `app/ponto/services/geofence.py:450-467`, `app/ponto/tests/test_reconciliar_geofence.py:154-158`.

**D-1 a D-9**

| Decisão | Código e proteção |
|---|---|
| D-1 | Cumpre. Posto da própria batida e juiz existente. `app/ponto/services/geofence.py:440-461`, `app/ponto/models.py:103-105`. Teste: `app/ponto/tests/test_reconciliar_geofence.py:128-145`. |
| D-2 | Cumpre. Retiradas excluídas e universo vazio preservado. `app/ponto/services/geofence.py:439-456`. Teste: `app/ponto/tests/test_reconciliar_geofence.py:147-158`. |
| D-3 | Cumpre. Posto da ficha e precisão desconhecida. `app/ponto/services/geofence.py:440-441`. Teste legado: `app/ponto/tests/test_reconciliar_geofence.py:76-96`. |
| D-4 | Cumpre. Qualquer posto sem pino impede encerramento. `app/ponto/services/geofence.py:456-459`. Teste: `app/ponto/tests/test_reconciliar_geofence.py:152-158`. |
| D-5 | Cumpre no caminho atual. Trava ordenada, releitura, recusa de posto novo e encerramento sob trava. `app/ponto/services/geofence.py:449-470`. Testes: `app/chamados/tests/test_resolver_atos.py:533-572`, `:579-603`. |
| D-6 | Bloqueia pelo B2. Julgamento compartilhado, porém releitura exclusiva do apply. `app/ponto/services/geofence.py:450-467`. |
| D-7 | Cumpre. Uma seleção com subconsulta e conferência das ocorrências vinculadas. `app/ponto/signals.py:343-347`, `app/ponto/services/geofence.py:458`. Teste: `app/ponto/tests/test_reconciliar_geofence.py:133-145`. |
| D-8 | Preserva retorno, recusa e trilha. `app/ponto/services/geofence.py:465-478`. Testes: `app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524`, `app/ponto/tests/test_reconciliar_geofence.py:145`. A auditoria continua best-effort. `app/core/observ.py:94-110`, `:156-162`. |
| D-9 | Cumpre. Evento da cerca ligado ao posto. `app/ponto/signals.py:331-348`. Teste específico da ausência de evento na transferência [nao verificado]. |

**Ordem das travas**

- Postos por PK, depois pessoa, disputa, chamado e pergunta. `app/ponto/services/geofence.py:451-453`, `app/chamados/models.py:3329-3363`.
- Os outros caminhos encontrados seguem posto primeiro. `app/chamados/services/acoes_chamado.py:55-72`, `app/colaboradores/services/feriado_do_posto.py:348-373`, `app/colaboradores/services/estrutura.py:317-322`. Caminho inverso encontrado [nao verificado].
- Nas duas edições concorrentes, a revisão começa após liberar a transação do cadastro. Postos comuns são travados na mesma ordem e cada chamado libera suas travas ao terminar. Nesse caminho, não identifiquei espera circular. `app/ponto/signals.py:348`, `app/ponto/services/geofence.py:448-478`.

**Quarta pessoa, evento e peça 2**

- A quarta pessoa escreve a resposta da **regra**. Sua batida fica aproximadamente 1.323 m do posto efetivo, com raio de 200 m e precisão de 10 m. O esperado é `aberto`. `app/ponto/tests/test_reconciliar_geofence.py:121-142`, `app/ponto/services/geofence.py:91-129`.
- O sexto caso também protege contra substituição alheia às ocorrências do chamado. `app/ponto/tests/test_reconciliar_geofence.py:134-145`.
- A peça 2 convive com a trava prévia do posto se usar `atualizar_posto` e deixar a revisão para o commit externo. `app/colaboradores/services/estrutura.py:156-177`, `app/ponto/signals.py:348`.
- O comando normal e `--alarme` chamam sem aplicar, sem escrita nem trava explícita de linha. A divergência está no B2. `app/ponto/management/commands/reconciliar_geofence.py:25-43`, `app/ponto/services/geofence.py:449-467`.
- O acerto da sessão abre transação também no dry-run. Dentro de outra transação, cria savepoint. O teste agora prende `chegou` e `ch` a cada volta. `app/ponto/services/geofence.py:449`, `app/chamados/tests/test_resolver_atos.py:587-593`.

**Fila**

1. Medir espera da tela. A revisão é síncrona após o commit, com até sete consultas por chamado antes da retratação, além das escritas. Tempo real [nao verificado]. `app/ponto/signals.py:337-348`, `app/ponto/services/geofence.py:435-468`.
2. Aplicação dentro de transação externa conserva travas entre chamados e pode perder a ordem global entre postos. Manter o evento após o commit na peça 2. `app/ponto/services/geofence.py:448-453`, `app/chamados/services/acoes_chamado.py:62-65`.
3. A previsão com pino em memória precisa de parâmetro próprio. As batidas ligadas carregam os postos do banco. Reaproveitar o julgamento existente. `app/ponto/services/geofence.py:435-441`, `:460-462`.
4. Completar proteção direta da auditoria, da ausência de evento na transferência e da concorrência envolvendo múltiplos postos. Testes específicos [nao verificado]. [nao verificado]

**Teto e placar**

- Produto 35 + 5 = **40/40**. Teste 50 + 40 = **90/90**. Contagem das adições do `x_1_peca.patch` fornecido. Numstat local e HEAD [nao verificado]. [nao verificado]
- Os dez defeitos plantados foram pegos conforme `x_5_placar.txt:1-10`. Nenhum escape registrado naquele placar. Reexecução [nao verificado].

## 02/01 00:16 · sessao 059b60c75606 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir lote 1 com RED antes | onde: app/inteligencia/views.py:115

## 1. Mapa dos lugares

Os oito lugares autorizados continuam abertos. O IN08 3/4 permanece curado.

| Lugar | Situação atual | Autoridade de destino |
|---|---|---|
| IN06 1/1 | O JavaScript substitui a data final por hoje. `app/templates/inteligencia/index.html:255` | `_filtros`, `app/inteligencia/views.py:48` |
| IN07 1/4 | Cartão multiplica passagem, viagens e dias úteis em float. `app/inteligencia/views.py:168` | `LinhaTransporte.custo_mensal`, `app/colaboradores/models.py:980` |
| IN07 2/4 | Detalhe repete a multiplicação. `app/inteligencia/views.py:475` | Mesmo método |
| IN07 3/4 | Cartão calcula VA por empresa. `app/inteligencia/views.py:170` | Função comum da Inteligência |
| IN07 4/4 | Detalhe repete o cálculo do VA. `app/inteligencia/views.py:487` | Mesma função |
| IN08 1/4 | Painel agrega os fechamentos. `app/inteligencia/views.py:129` | Função comum de totais |
| IN08 2/4 | Detalhe repete o predicado de extras superiores a dez horas. `app/inteligencia/views.py:403` | Consulta comum ao cartão |
| IN08 4/4 | PDF repete três agregações do painel. `app/inteligencia/views.py:553` | Mesma função de totais |
| IN08 3/4 | **Curado.** Detalhe de DSR consulta a competência oficial. `app/inteligencia/views.py:417` | `app/ponto/janelas.py:117` |

O defeito de origem permanece nos três filtros de férias. `app/inteligencia/views.py:108`, `:291`, `:301`.

A cópia contém o código consultado. A confirmação independente do hash é [nao verificado], pois ela não contém metadados Git. Os dois anexos foram lidos a partir do texto fornecido.

## 2. IN06 — Data final

| Etapa | Hoje | Depois |
|---|---|---|
| Formulário | GET com `data_inicio` e `data_fim`. Campo final renderiza hoje. | Renderiza a data final efetiva. `app/templates/inteligencia/index.html:17`, `:33` |
| `_filtros` | Interpreta `data_fim` em qualquer período. | Interpreta somente no personalizado. `app/inteligencia/views.py:48` |
| Painel | Consulta ausências com as duas datas, porém o contexto omite `data_fim`. | Entrega também `data_fim` ao template. `app/inteligencia/views.py:88`, `:183` |
| Texto do período | Mostra sempre hoje como término. | Mostra o término efetivo. `app/templates/inteligencia/index.html:37` |
| Detalhe | `FILTROS` envia hoje no personalizado. | Envia as duas datas efetivas. `app/templates/inteligencia/index.html:255`, `:272` |
| PDF | Recebe o mesmo `FILTROS` incorreto. | Recebe as duas datas efetivas. `app/templates/inteligencia/index.html:256` |

O PDF já filtra ausências por ambas as datas e escreve ambas no subtítulo. `app/inteligencia/views.py:532`, `:597`.

**Casos de borda**

- Data final vazia ou inválida termina em hoje. Data futura é limitada a hoje. `app/inteligencia/views.py:61–66`.
- Data inicial personalizada vazia ou inválida começa no primeiro dia do mês. `app/inteligencia/views.py:55–58`.
- Data final anterior à inicial permanece invertida, produzindo zero ausências no recorte delimitado. `app/inteligencia/views.py:67`, `:88`, `:256`, `:532`.
- Mês atual começa no primeiro dia do mês. Últimos 90 dias começa em hoje menos 90 dias. Ambos devem terminar em hoje, inclusive se chegaram datas antigas pelo formulário. `app/inteligencia/views.py:52–67`, `x_1_aval.txt:6` (anexo).

**Achado adicional:** o cartão e o detalhe de Sem ausência no período consideram apenas o limite inicial. É outra conta, comum aos dois leitores, que permanece fora dos oito lugares enumerados. `app/inteligencia/views.py:101`, `:249`.

## 3. IN07 — Benefícios

### VT

Assinatura proposta: `def custo_mensal(self, dias_uteis=None)`.

Retirar `@property`, calcular os dias somente quando o argumento for `None` e manter o retorno Decimal. Zero informado é válido e deve produzir custo zero. `app/colaboradores/models.py:979–985`.

Os outros leitores encontrados são:

- `app/colaboradores/views.py:2487` — soma da tela de linhas de transporte.
- `app/templates/colaboradores/linhas_transporte.html:59` — valor individual.

A tela de linhas de transporte pode calcular os dias uma vez, chamar o método para cada linha em memória e entregar o valor já calculado ao template.

Os dias úteis já vêm da mesma função nos dois leitores da Inteligência e no próprio modelo. Segunda a sexta, descontados feriados nacionais quando não há município. O mês é o civil de hoje. `app/inteligencia/views.py:163–164`, `:466–467`, `app/colaboradores/models.py:983–985`, `:1152–1163`, `app/core/feriados.py:57`.

Caso da lista: R$ 0,10 × 3 × 22 resulta em Decimal **6,60**. Hoje, a multiplicação em float resulta em `6.600000000000001`. O cartão mostra reais inteiros e o detalhe mostra duas casas. `app/inteligencia/views.py:168`, `:475`, `:481`, `app/templates/inteligencia/index.html:207`.

### VA

Uma função `_custos_va(hoje, empresa_id)` pode devolver configuração, quantidade de ativos e custo Decimal. A contagem deve vir de `Count` condicionado a `situacao='ativo'`, usando a relação `empresa__colaboradores`, com empresa carregada na mesma consulta. `app/colaboradores/models.py:323`, `:988–1007`, `app/inteligencia/views.py:170–176`, `:487–505`.

Somar VT e VA em Decimal, inclusive os vazios:

| VT | VA | Total |
|---:|---:|---:|
| 6,60 | 200,00 | 206,60 |
| 0 | 200,00 | 200,00 |
| 6,60 | 0 | 6,60 |
| 0 | 0 | 0 |

Casos propostos pela regra de composição do cartão. `app/inteligencia/views.py:177`, `app/docs/LEIS.md:138`.

## 4. IN08 — Jornada

O painel agrega quatro campos gravados: inconsistências, turnos abertos, horas extras e semanas de DSR perdido. O PDF agrega três deles e atualmente exibe somente inconsistências. `app/inteligencia/views.py:132–141`, `:553`, `:602–606`.

Os dois já consultam a competência corrente de cada empresa pelo juiz de janela. `app/inteligencia/views.py:129`, `:536`, `app/ponto/janelas.py:117–133`.

Unir:

- `_totais_jornada(qs_fech)` — quatro somas com zero para conjunto vazio, usadas pelo painel e pelo PDF.
- `_extras_acima_10h(qs_fech)` — queryset filtrado por `horas_extras__gt=10`, cujo `count()` abastece o cartão e cujas linhas abastecem o detalhe.

Hoje o predicado de extras é igual nos dois leitores, ambos estritamente acima de dez. `app/inteligencia/views.py:142`, `:403–414`.

O PDF conserva seus elementos atuais e passa a obter o total exibido da função comum. `app/inteligencia/views.py:602–606`.

## 5. Férias em 30 dias

| Filtro atual | Defeito |
|---|---|
| Cartão, `app/inteligencia/views.py:108–115` | Busca `aprovado` e conta períodos aquisitivos distintos. |
| Detalhe externo, `app/inteligencia/views.py:291–298` | Repete a seleção de períodos. |
| Detalhe interno, `app/inteligencia/views.py:301–305` | Repete o filtro e consulta os agendamentos de cada período. |

Os quatro estados válidos são `agendado`, `em_gozo`, `concluido` e `cancelado`. O literal `aprovado` não pertence ao catálogo. `app/ferias/models.py:298–321`.

Uma função comum deve consultar diretamente `AgendamentoFerias`, pela data de início, excluindo `AgendamentoFerias.CANCELADO`. O cartão conta os agendamentos e o detalhe lê os mesmos agendamentos, com colaborador e empresa carregados juntos. A L1 exige a mesma unidade entre contador e lista. `app/ferias/models.py:307–315`, `app/docs/LEIS-UI.md:12–20`.

Caso de origem, em dados de teste: [nao verificado]

| Hoje | Início | Estado | Entra |
|---|---|---|---|
| 05/01/2027 | 04/01/2027 | em_gozo | Não |
| 05/01/2027 | 05/01/2027 | em_gozo | Sim |
| 05/01/2027 | 20/01/2027 | agendado | Sim |
| 05/01/2027 | 04/02/2027 | concluido | Sim |
| 05/01/2027 | 05/02/2027 | agendado | Não |
| 05/01/2027 | 20/01/2027 | cancelado | Não |

Resultado esperado desse conjunto: **3 agendamentos e 3 linhas**, independentemente da situação gravada dos três não cancelados. `x_1_aval.txt:6` (anexo), `app/ferias/models.py:298–303`.

Para a pessoa isolada do caso de origem, resultado esperado: **1 no cartão e uma linha com seu nome**, em 05/01/2027. `x_1_aval.txt:4` (anexo).

Existem duas funções de férias próximas, com outros universos:

- `comecam_entre` admite somente agendado e em gozo. `app/ferias/services.py:46`, `:243–252`.
- `ferias_na_janela` admite agendamentos não cancelados que tocam o intervalo, inclusive os iniciados anteriormente. `app/ferias/services.py:49–56`.

O recorte específico autorizado cabe na função comum da Inteligência.

### Baixa da pendência

Sai a entrada inteira de duas linhas de `app/core/juizes.py:992–993`, família `tela`, grupo 5, e sua publicação derivada TELA-76. `app/docs/BACKLOG.md:3239`, `bin/gerar_backlog.py:145–155`.

Contagem estática do registro nesta cópia: **105 → 104** entradas. O contador deriva do tamanho da lista. `app/core/juizes.py:778–1080`, `:1519–1521`.

O selo que acusa a impressão desaparecida é `test_MORDE_pendente_curado_sai_da_lista`, em `app/core/tests/test_contract_juiz_tela.py:34–38`.

O teto atual é 106. Ao baixar, conferir o tamanho real, ajustar o teto a 104 e nomear a folga anterior de uma entrada, conforme as instruções do próprio teste. `app/core/tests/test_contract_juiz_tela.py:56–104`.

O `PASSIVO_RECALCULO_PIRAMIDE` contém FE05, destinado ao lote 2. `app/core/juizes.py:2127–2131`.

## 6. Leitores, testes e documentos existentes [nao verificado]

| Arquivo | Relação com o lote |
|---|---|
| `app/inteligencia/urls.py:6–9` | Entradas do painel, detalhes e PDF. |
| `app/core/tests/test_setas_voltar_origem.py:262` | Preservação dos filtros personalizados no retorno à Inteligência. |
| `app/inteligencia/tests/test_intel_juiz.py:64` | Exercita o painel inteiro. |
| `app/colaboradores/tests/test_dia_util_pelo_feriado.py:26` | Calendário nacional e municipal. |
| `app/ponto/tests/test_contract_juiz_feriado.py:82` | Exige consulta ao juiz de feriados. |
| `app/ponto/tests/test_selo_turnos_abertos_gravados.py:16` | Protege leitores do fechamento gravado. |
| `app/ponto/tests/test_aus_f6_vencidas_pelo_juiz.py:37` | Protege férias vencidas nos três leitores. |
| `app/core/tests/test_medida_turno_do_par.py:365` | Classifica a leitura do relógio em `LinhaTransporte.custo_mensal`. |
| `app/core/tests/test_piramide_dos_juizes.py:166` | Guarda dos recálculos por lugar. |
| `app/docs/TICKETS.md:970` | Registra a unificação da conta de dias úteis. |
| `app/docs/PENDENTES_RONALD.json:1328` | Registra efeito informativo do calendário de VT. |

**Testes que podem cair:** o selo de impressão desaparecida cai se a baixa de férias faltar. A classificação do relógio precisa de conferência caso a implementação altere a chamada de data atual. Mantendo-a dentro do ramo sem `dias_uteis`, preserva-se a leitura de hoje. `app/core/tests/test_contract_juiz_tela.py:34`, `app/core/tests/test_medida_turno_do_par.py:647`.

Nenhuma execução de teste foi feita nesta leitura. Resultado efetivo da suíte [nao verificado]. [nao verificado]

## 7. Consultas

Contagem estática das consultas diretamente identificáveis. Total HTTP com autenticação, middleware e template base [nao verificado].

| Caminho | Hoje | Proposta |
|---|---:|---:|
| VT cartão | 2 | 2 |
| VT detalhe | 2 | 2 |
| VA cartão, V configurações | 1 + 2V | 1 |
| VA detalhe, V configurações | 2 + V | 1 |
| Férias cartão | 1 | 1 |
| Férias detalhe, P períodos encontrados | 1 + P | 1 |
| Jornada cartão, E empresas | 3 + E | 3 |
| Jornada detalhe de extras | 2 + E | 2 |
| Jornada no PDF | 2 + E | 2 |

Fontes: `app/inteligencia/views.py:108–142`, `:163–176`, `:291–305`, `:403–406`, `:466–496`, `:536–553`.

Há ainda duas economias de carregamento necessárias para tornar fixo o número da tela:

- Carregar o dia de corte junto da empresa e entregar o objeto a `janela_atual`, evitando consultar novamente cada empresa. `app/ponto/janelas.py:48–64`, `:127–133`.
- Carregar o colaborador junto dos alertas. Hoje o template pode consultar um colaborador por alerta. `app/inteligencia/views.py:148`, `app/templates/inteligencia/index.html:61–62`.

Com essas duas pequenas alterações, o painel passa de **27 + E + 2V + A para 27 consultas identificáveis**, sendo A os alertas com colaborador acessado. Estimativa estática a confirmar no teste, incluindo as consultas descritas acima. `app/inteligencia/views.py:77–216`.

O ranking do PDF continua com seu leitor oficial de ausências, cujo custo completo depende dos registros. `app/folha/export.py:181–192`.

---

# 8. BRIEF — Pedido pronto ao construtor

**OBRA:** PIRAMIDE-DOS-JUIZES, lote 1.

Executar RED, cura, oito defeitos plantados, verificador e suíte. Teto de 65 linhas de produto e 100 de teste adicionadas, conforme `x_1_aval.txt:17–19` (anexo). Padrão: fonte única, sem autoridade nova no registro. `CLAUDE.md:14–16`, `app/docs/GLOSSARIO.md:11–12`.

### leitores:

```text
app/inteligencia/views.py:77 — painel e filtros.
app/inteligencia/views.py:224 — detalhe e filtros.
app/inteligencia/views.py:291 — detalhe de férias.
app/inteligencia/views.py:403 — detalhe de extras.
app/inteligencia/views.py:460 — detalhes financeiros.
app/inteligencia/views.py:511 — PDF.
app/templates/inteligencia/index.html:33 — campo final.
app/templates/inteligencia/index.html:117 — contador de férias.
app/templates/inteligencia/index.html:180 — cartões de jornada.
app/templates/inteligencia/index.html:207 — cartões de benefícios.
app/templates/inteligencia/index.html:255 — parâmetros do detalhe e PDF.
app/colaboradores/views.py:2487 — total individual de VT.
app/templates/colaboradores/linhas_transporte.html:59 — custo individual de VT.
app/ponto/janelas.py:117 — universo da competência.
app/core/juizes.py:992 — pendência do caso de origem.
app/core/views.py:440 — outro leitor do juiz de competência.
app/ferias/services.py:243 — consulta de início com universo próprio.
app/core/tests/test_contract_juiz_tela.py:34 — selo da pendência.
```

### escritores:

```text
app/colaboradores/services/beneficios.py:36 — criação de linha de VT.
app/colaboradores/services/beneficios.py:41 — desativação de linha de VT.
app/colaboradores/services/beneficios.py:47 — configuração de VA.
app/colaboradores/services/colaborador.py:126 — gravação cadastral, inclusive situação.
app/colaboradores/services/estrutura.py:90 — alteração do corte empresarial.
app/core/views_config.py:43 — cadastro de feriados.
app/ferias/services.py:273 — agendamento de férias.
app/ferias/services.py:679 — cancelamento administrativo.
app/ferias/services.py:758 — remarcação.
app/ferias/services.py:765 — aprovação de solicitação.
app/ferias/services.py:957 — alinhamento de status.
app/ponto/services/ausencia.py:391 — registro de ausência.
app/ponto/services/fechamento.py:1235 — gravação de horas extras.
app/ponto/services/fechamento.py:1292 — gravação de turnos abertos.
app/ponto/services/fechamento.py:1380 — gravação de inconsistências e DSR perdido.
```

O lote altera leitores e carregamento de dados. Os escritores de negócio acima estão fora do patch, pelo proibido do aval. `x_1_aval.txt:19` (anexo).

### decisoes:

Identificadores locais do brief, conforme a certificação por casos da L-110. `app/docs/LEIS.md:138`.

- **L-1** — Personalizado de 01/12 a 10/12, ausência em 15/12, resulta em zero no painel, detalhe de faltosos e PDF. `app/inteligencia/views.py:88`, `:256`, `:532`.
- **L-2** — Ao voltar de 01/12 a 10/12 para Mês atual, em 31/12, o término passa a 31/12 e a ausência do dia 15 entra uma vez. `app/inteligencia/views.py:48–67`.
- **L-3** — Data final vazia ou inválida termina em hoje, data futura é limitada a hoje e intervalo invertido conserva zero ausências delimitadas. `app/inteligencia/views.py:61–67`.
- **L-4** — Passagem Decimal 0,10, três viagens e 22 dias úteis resulta em 6,60 nos dois leitores, com zero dias resultando em 0. `app/colaboradores/models.py:980–985`.
- **L-5** — VA de 100 para dois ativos resulta em 200, e adicionar VT de 6,60 resulta em 206,60, inclusive quando qualquer parcela está vazia. `app/colaboradores/models.py:993`, `app/inteligencia/views.py:175–177`.
- **L-6** — Dois fechamentos correntes com inconsistências 2 e 3, abertos 1 e 4, extras 10 e 12, DSR 0 e 2 resultam em totais 5, 5, 22 e 2. `app/inteligencia/views.py:132–141`.
- **L-7** — Extras de 9,99h, 10h e 10,01h produzem contador 1 e uma única linha no detalhe. `app/inteligencia/views.py:142`, `:403`.
- **L-8** — Em 05/01/2027, férias agendadas para 20/01 produzem contador 1 e uma linha nominal, com os limites 05/01 e 04/02 incluídos. `x_1_aval.txt:4–6` (anexo).
- **L-9** — Duas frações válidas do mesmo período aquisitivo produzem contador 2 e duas linhas. `app/docs/LEIS-UI.md:12–20`, `app/ferias/models.py:311–315`.

### Testes vermelhos propostos [nao verificado]

- T1 — Conferir campo, texto, `FILTROS` renderizado, detalhe e conteúdo do PDF com a data final personalizada. `app/templates/inteligencia/index.html:33`, `:37`, `:255`.
- T2 — Reenviar a data final antiga com `periodo=mes` e `periodo=trimestre`, exigindo término em hoje. `app/inteligencia/views.py:61`.
- T3 — Exigir custo VT Decimal, argumento de dias úteis respeitado e consulta de feriados feita uma vez, mesmo com várias linhas. `app/inteligencia/views.py:168`, `:475`.
- T4 — Exigir que cartão e detalhe chamem o método de VT, além de conferir o valor formatado. `app/colaboradores/models.py:980`.
- T5 — Exigir função comum de VA, empresa sem ativos, exclusão de inativos e soma dos benefícios com cada parcela vazia. `app/inteligencia/views.py:170–177`, `:487–505`.
- T6 — Conferir totais pela competência oficial de empresas com cortes distintos e comprovar que painel e PDF chamam a mesma função. `app/ponto/janelas.py:117`, `app/inteligencia/views.py:553`.
- T7 — Conferir a fronteira estrita de 10h e o mesmo queryset nos dois leitores. `app/inteligencia/views.py:142`, `:403`.
- T8 — Conferir o caso de origem, ambas as pontas, cancelado, outra empresa e duas frações do mesmo período, incluindo o limite de uma consulta no detalhe. `app/inteligencia/views.py:108–115`, `:291–305`.

Os testes de identidade da função comum são necessários nos lugares em que a conta antiga já dava o resultado esperado. `CLAUDE.md:14–25`. [nao verificado]

### Oito defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| M1 — Reintroduzir hoje no `FILTROS`. `app/templates/inteligencia/index.html:255` | T1 |
| M2 — Aceitar a data final antiga em Mês atual. `app/inteligencia/views.py:61` | T2 |
| M3 — Voltar à multiplicação float no cartão de VT. `app/inteligencia/views.py:168` | T3 |
| M4 — Voltar à multiplicação própria no detalhe de VT. `app/inteligencia/views.py:475` | T4 |
| M5 — Reintroduzir a conta própria no detalhe de VA. `app/inteligencia/views.py:495–496` | T5 |
| M6 — Reintroduzir agregação própria no PDF. `app/inteligencia/views.py:553` | T6 |
| M7 — Trocar `gt=10` por `gte=10`. `app/inteligencia/views.py:403` | T7 |
| M8 — Voltar a contar períodos aquisitivos distintos nas férias. `app/inteligencia/views.py:115` | T8 |

### Estimativa de linhas adicionadas

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/inteligencia/views.py` | 46 | |
| `app/inteligencia/index.html` em `app/templates/` | 3 | |
| `app/colaboradores/models.py` | 5 | |
| `app/colaboradores/views.py` | 5 | |
| `app/templates/colaboradores/linhas_transporte.html` | 1 | |
| `app/ponto/janelas.py` | 2 | |
| `app/core/juizes.py` — baixa e ponteiro | 2 | |
| `app/inteligencia/tests/test_piramide_lote1.py` — proposto | | 94 |
| `app/core/tests/test_contract_juiz_tela.py` | | 3 |
| **Total estimado** | **64/65** | **97/100** |

Estimativa de implementação, diff ainda [nao verificado].

## 9. Perguntas de lei e conferência do aval

- **Intervalo invertido:** o aval determina o transporte da data final, mas não especifica recusa ou correção automática quando ela precede a inicial. Preservar a resposta existente de intervalo vazio nesta fatia. Qualquer mudança desse comportamento pede decisão própria. Lei lida: `app/docs/LEIS.md:138`, `app/inteligencia/views.py:61–67`.
- **Sem ausência no período:** há autorização para ampliar o IN06 a esse contador, que ignora a ponta 

[truncado em 20000 de 20774 caracteres]

_3299 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
