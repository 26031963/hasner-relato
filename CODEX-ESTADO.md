# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 02:54** · publicado em **20/12/2026 02:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 02:54 · sessao 8217a94d8f3f · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e conferir mutantes | onde: app/api/views.py:1121

## 1. Cura entregue

- `status_display` passa a consumir `rotulo_para_pessoa` com `aguarda_o_colaborador`, sobre as perguntas do cartão do fio, em todos os estados. `app/api/views.py:1094,1121`.
- Reutilização por PK das instâncias julgadas pela consulta do app, conservando a pergunta original quando ausente desse mapa. `app/api/views.py:1008-1011,1094`.
- A disponibilidade de correção aproveita essas mesmas instâncias. `app/api/views.py:1156`.
- O selo AST recebeu as novas dependências. O selo dos sete estados dispensou alterações. `app/folha/tests/test_os6_botao_do_dia_c6.py:301-326`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90`.

## 2. Consultas antes e depois

Contagem por leitura estática do caminho.

| Caminho | Antes | Depois |
|---|---:|---:|
| Rótulo sem perguntas | 0 | 0 |
| Rótulo com perguntas de memo válido | 0 | 0 |
| Correção de cartão datado, competência aberta, memo inicialmente frio | 2 | 0 |
| Pergunta de conversa morta por identidade | 0 adicionais | 0 adicionais |

A estimativa para a fixture datada de R10 é **14 → 12 consultas**, excluindo autenticação e middleware, nas condições de empresa inicialmente fria, competência aberta e um cartão. `app/chamados/services/pergunta_no_app.py:50-79`, `app/chamados/juizes.py:936-976,1146-1208`, `app/api/views.py:996-1020,1101-1156`.

**Limite do caminho frio:** perguntas ausentes da consulta continuam submetidas ao C6. Uma pergunta validada tem custo adicional zero. Uma pergunta datada pode exigir uma consulta de empresa e uma de tranca por competência ainda fria. Em competência trancada, a busca de toque pode exigir uma consulta de usuário de sistema por memo e de uma a cinco consultas por pergunta efetivamente julgada, conforme os vínculos e as etapas alcançadas. Os caminhos de classificação de falta e testemunha de materialização têm custo variável. `app/chamados/juizes.py:1146-1208,1378-1508,1595-1687`.

Contagem integral em execução [nao verificado].

## 3. REDs entregues

| Caso | Referência em `app/api/tests/test_rotulo_da_espera_no_app.py` |
|---|---|
| R1 — Aberto e em análise | 99 |
| R2 — Resolvido, fechado e demais estados | 107 |
| R3 — Instante e texto | 116 |
| R4 — Instante sem texto | 123 |
| R5 — Duas perguntas vivas | 131 |
| R6 — Morte pelo C6 e julgamento da pergunta ausente | 140 |
| R7 — Destino e fallback para container | 155 |
| R8 — Disputa fechada | 168 |
| R9 — Paridade pela pílula renderizada e eleição de disputa | 76, 84, 175 |
| R10 — Uma e cinco perguntas datadas, contagem de consultas e julgamentos frios | 200, 211 |

Todos usam `TestCase`, relógio congelado e GET real da API. `app/api/tests/test_rotulo_da_espera_no_app.py:26-27,71-90`.

## 4. Mutantes para o Code

| Mutante | Trecho a trocar | RED esperado |
|---|---|---|
| Retirar predicado | Em `app/api/views.py:1121`, trocar `rotulo_para_pessoa(c.status_local, aguarda_o_colaborador(perguntas_cartao))` por `rotulo_para_pessoa(c.status_local)` | R1, R2, R4 |
| Trocar universo | Em `app/api/views.py:1094`, trocar `perguntas_do_fio.get(c.pk, ())` por `perguntas_por_chamado.get(c.pk, ())` | R9, disputa aberta não eleita |
| Restringir estados | Em `app/api/views.py:1121`, condicionar o predicado a `c.status_local in ('aberto', 'em_analise')` | R2 |
| Ignorar pergunta ausente | Em `app/api/views.py:1094`, acrescentar `if p.pk in perguntas_julgadas` à compreensão | R6, chamada do C6 ausente |
| Retirar reutilização do memo | Em `app/api/views.py:1094`, substituir a compreensão por `list(perguntas_do_fio.get(c.pk, ()))` | R10, julgamento frio repetido |

Resultados dos mutantes [nao verificado].

## 5. Conferência e comando de certificação

`python3 -m py_compile` concluiu com rc 0 nos quatro arquivos do brief. Os bytecodes temporários foram removidos. `git diff --check` sem apontamentos.

Comando para execução pelo Code, pela porta da pista (`bin/suite.sh:27-32`).

```bash
PYTHONDONTWRITEBYTECODE=1 bin/suite.sh \
  --dir /home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-024700 \
  --only "api.tests.test_rotulo_da_espera_no_app chamados.tests.test_rotulo_do_estado_nos_leitores folha.tests.test_os6_botao_do_dia_c6" \
  --parallel 1
```

Diff restrito a `app/api/views.py`, `app/folha/tests/test_os6_botao_do_dia_c6.py` e ao novo teste `app/api/tests/test_rotulo_da_espera_no_app.py`.

**Verde refere-se à compilação.** Suite, RED e morte dos mutantes permanecem [nao verificado], para certificação pelo Code e verificador opus. [nao verificado]

## 20/12 02:54 · sessao 18438485c94e · - · - · origem=Ronald (tmux)

- O C6 precisa de proteção contra escrita indireta. O caminho da tranca chama `get_user_sistema()`, que usa `get_or_create`. Consulte previamente `User.objects.only('pk').get(username='sistema').pk` e use `tranca_em_lote(sistema_pk=...)`. Dentro desse contexto, `tranca_da_consulta(perguntas)` também concentra as consultas da tranca. (`app/core/utils.py:6-18`, `app/chamados/juizes.py:1395-1409`, `:1308-1346`)
- `pergunta_viva(p, agora=agora)` usa `DecisaoPergunta.composta`, que aproveita `prefetch_related('decisoes')`. Sua avaliação utiliza a FK original `p.celula`. (`app/chamados/juizes.py:936`, `:1595-1665`, `app/chamados/models.py:4852`, `:5024-5055`, `:5150-5163`)
- `periodos_do_dia(cel, None, com_intervalo=False, conferir_tipo_nominal=True)` verifica a correspondência DNA/ata, inclusive quantidade, horas e tipos dos marcos. O retorno contém `desalinhado`, `papeis` e `nao_sei`, este último listando chaves com estado de lâmpada indeterminado. Sem marcos nominais ou com ata incompleta, retorna `desalinhado=True`, salvo forma posicional reconhecida do intermitente. Para a sonda, exigir `papeis` preenchidos, `desalinhado=False` e `nao_sei` vazio. Função expressamente de leitura e sem motor. (`app/ponto/juiz_batida.py:225-235`, `:249-299`, `:321-350`)
- `motivos_pela_ata` devolve `[]` também sem marcos vencidos ou sem testemunha, portanto seu vazio isolado é insuficiente. `_marcos_faltantes` fornece estado explícito da leitura e é a alternativa quando falta ata. (`app/chamados/services/fabrica_da_celula.py:52-74`, `app/chamados/services/declaracao_texto.py:87-144`)
- Desabilitar temporariamente logging protege a saída. O C6 pode alcançar `_tipo_pelo_marco`, que registra resposta pessoal em caso de divergência. `engolidos()` permite detectar contadores alterados durante avaliações. (`app/chamados/services/materializacao.py:583-591`, `app/core/observ.py:60-82`)
- Custo esperado por lote: duas consultas de perguntas e decisões, uma de trilha de nascimento, uma de células para cruzamento, uma por empresa/competência na tranca e até cinco consultas de toque humano. (`app/chamados/models.py:5038`, `app/chamados/juizes.py:1133-1137`, `:1197-1218`, `:1448-1503`) Avaliações sem veredito podem carregar todo o histórico de batidas, células e vínculos de cada colaborador. O pareador utiliza constantes do motor sem executá-lo. Recomendo a sombra. (`app/ponto/turnos.py:1447-1451`, `:1710-1715`, `:3140-3233`) Volume real e duração [nao verificado].

## 20/12 02:53 · sessao 82c2f0af4d9e · - · - · origem=Ronald (tmux)

- `CelulaDia.marcos_presentes(dna['marcos'])` fornece os marcos previstos. `MARCO_DA_PERGUNTA` e `CelulaDia.PARES_PAUSA_DNA` identificam todas as pontas cobertas pelo motivo. A retirada comprovada exige existência anterior e ausência atual de todas as pontas daquele motivo. `app/escala/models.py:1810`, `:1830`, `app/chamados/juizes.py:996`, `:1043`.
- A ata deve ser posterior à regeneração, conter lâmpadas correspondentes ao DNA atual e apresentar estados conhecidos. `app/ponto/portas/celula.py:1722`, `:1817`, `app/ponto/services/cartorio.py:630`, `app/ponto/marcos.py:20`.
- `vencidos_no_instante(colab, cel, hoje, agora)` alimenta `motivos_pela_ata(colab, cel.data, vencidos=venc)`. Ambas são leitoras, com registro de diagnóstico no caminho de ata ausente ou erro. `app/chamados/services/fabrica_da_celula.py:38`, `:52`, `app/chamados/services/disputa_emissao.py:992`.
- `marcos_inexistentes` pode confirmar a ausência dos antigos marcos na ata, recebendo uma projeção em memória dos pares tipo/hora anteriores. `app/ponto/services/lastro.py:100`.
- Perguntas de `origem_marco='batida_sem_par'` seguem outra testemunha de materialização. `app/chamados/juizes.py:1027`.
- Alcance atual e tempo efetivo das consultas [nao verificado].

## 20/12 02:53 · sessao 73eeec75200c · - · - · origem=Ronald (tmux)

`competencia_do_dia_entregue(dia, empresa, memo=None)` é uma composição de leitura segura dos dois juízes reais. Use a empresa carregada por `select_related('disputa__colaborador__empresa')` e um dicionário `memo` comum. O custo é de uma a duas consultas para cada tripla distinta empresa/mês/ano. (`app/chamados/services/vigia_fio.py:839`, `app/ponto/janelas.py:49`, `app/folha/export.py:668`, `app/folha/models.py:203`)

A classificação respeita o corte da empresa e a vigência da exportação, inclusive revogação. (`app/ponto/janelas.py:72`, `app/folha/export.py:703`)

A leitura de `motivos_pela_ata` exige cuidado porque `[]` pode representar testemunha insuficiente e seu caminho pode emitir logs. A alternativa é consultar `_marcos_faltantes` diretamente, preservando seu estado de leitura, e conferir a presença do marco com `CelulaDia.marcos_presentes`. (`app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/disputa_emissao.py:992`, `app/chamados/services/declaracao_texto.py:87`, `app/escala/models.py:1830`)

O DNA anterior preserva somente a versão imediatamente anterior à regeneração. A identidade registrada da pergunta também não distingue inequivocamente dois intervalos. Essas limitações exigem classificação indeterminada quando faltarem testemunhas suficientes. (`app/escala/models.py:1872`, `app/chamados/services/declaracao_texto.py:49`)

## 20/12 02:52 · sessao 2c84cd270b70 · - · - · origem=Ronald (tmux)

Sonda O169 entregue ao agente principal, com comparação controlada pela `razao_da_sobra`, fotografia persistida, assinatura do cluster, pendências e competência exportada (`app/escala/orfa_classe.py:78-120`, `app/ponto/services/cluster_espurio.py:15-86,155-175`, `app/folha/export.py:668-709`).

Ressalva: `pendencias` limita os achados à janela solicitada, mas consulta chamados vivos de qualquer idade para determinar `a_fechar` (`app/ponto/services/cluster_espurio.py:55-80,155-175`). Execução, duração e resultados em produção [nao verificado].

## 20/12 02:52 · sessao a9b10b459b74 · - · - · origem=Ronald (tmux)

A sonda proposta foi encaminhada com as referências e os custos estimados.

`turnos_do_colab` consulta o histórico integral antes de recortar os resultados. A alternativa limitada a 30 dias usa diretamente seu corpo real, `_turnos_do_colab_puro`, com alimentação em lote. `app/ponto/turnos.py:1864-1878,1884-1964,3140-3233`.

A reconstrução usa os dados atualmente armazenados. O estado da ata e do cadastro no instante original, os volumes em produção e eventual dinheiro incorreto exportado permanecem [nao verificado].

## 20/12 02:52 · sessao d00e47d2d694 · - · - · origem=Ronald (tmux)

DST-ESCRITOR-FORA-DA-PORTA: sonda prospectiva sobre os últimos 30 dias de `Justificativa.data_turno`, entregue ao agente principal.

- A comparação usa `pendentes_do_vinculo(travar=False)` e `retencao_da_retratacao`, sem executar os escritores. `app/ponto/services/justificativa.py:453-484,527-589`; `app/chamados/reconciliador.py:442-468`.
- A seleção direta corresponde ao ponteiro entre as pendências retornadas pela função real. `app/ponto/services/entrada_sincronizada.py:38-47`; `app/ponto/services/triagem_batida.py:615-626`.
- A competência usa `janela_atual` e `competencia_entregue`. `app/ponto/janelas.py:72-75`; `app/folha/export.py:668-709`.
- Custo estimado de duas consultas iniciais, até duas por chamado com pendência, uma carga de colaboradores e até duas por tripla de competência. Executar na sombra. Resultado efetivo, histórico da rejeição e impacto financeiro [nao verificado].

## 20/12 02:51 · sessao d4af4b2b8866 · BO-ROTULO-FILA-DO-VERIF-RF2 · sonda · origem=Code

RESUMO: achado | proximo: fechar a medicao da entrada e corrigir as opcoes na origem | onde: app/chamados/templatetags/chamados_tags.py:98

## 1. Item 4 — Destinos recusados

| Superfície | Chamados acervo | Colabs acervo | Chamados 30 dias | Colabs 30 dias |
|---|---:|---:|---:|---:|
| Detalhe | 39.307 | 993 | 6.513 | 501 |
| Fio/modal/turno | 2.061 | 831 | 297 | 158 |

Fonte dos quatro recortes: `mede.py:15-22` (anexo e saída raspada fornecida).

**Direção do erro, válida para chamados e colabs:**

- **Detalhe:** superestima a exposição ao ignorar perfil, permissão por área e abertura efetiva da tela. O `admin_ti` tem permissões adicionais de transição. `app/templates/chamados/detalhe_local.html:374-397`, `app/chamados/catalogo/motor.py:142-155`.
- **Fio/modal:** superestima a exposição ao ignorar `pode_agir_map` e a exclusão do formulário no modo benefício. `app/templates/chamados/fio_colaborador.html:258-275`, `app/templates/chamados/partials/modal_fio.html:693-712`.
- **Turno:** superestima ainda mais. A entrada normal seleciona somente chamados de `turno_aberto`, de colaboradores com turno aberto, em estados vivos. Dos três estados contados pela sonda, somente `registrado` pertence a esse conjunto. O número específico dessa superfície é [nao verificado]. `app/ponto/views.py:389-412`, `app/chamados/catalogo/motor.py:24-33`.
- **Subestimação nas quatro contagens:** a sonda exclui o destino igual ao estado atual, embora a tela o ofereça e o motor o recuse. Também deixa de contar recusas adicionais por justificativa pendente e disputa viva. `mede.py:20`, `app/chamados/catalogo/motor.py:148-155`, `app/chamados/models.py:162-198`.
- **Recorte de 30 dias:** pode superestimar o uso humano por incluir atualizações de sistema e subestimá-lo por omitir consultas ou mensagens sem atualização do chamado. `app/chamados/services/texto.py:30-36`, `app/chamados/services/nota.py:102-113`, `mede.py:17`.

As contagens representam alcance potencial. Exposição efetiva e quantidade de dias afetados [nao verificado].

## 2. GLPI

| Período | Chamados | Colabs |
|---|---:|---:|
| Acervo | 0 | 0 |
| Mexidos em 30 dias | 0 | 0 |

Fonte: `mede.py:15-18` (anexo).

- **Subestimação possível:** tickets externos sem ponteiro local ficam fora da consulta. A abertura no GLPI e a gravação do vínculo são operações distintas. `app/chamados/services/abertura.py:99-120`.
- **Superestimação:** nenhuma expressa nos zeros observados. Existência e movimentação diretamente no GLPI [nao verificado].

## 3. Item 5 — Falta a resposta do titular

- **380 colabs.**
- **3.653 pares distintos colab/dia do fato.**
- **6 chamados sem dia.**
- **3.685 chamados**, sendo 2.024 abertos, 978 em análise, 425 resolvidos e 258 fechados.

Fonte: `mede.py:23-34` (anexo).

**Direção do erro:**

- Os 380 colabs representam a população elegível ao rótulo segundo a mesma regra de espera usada pela tela. Podem superestimar quem efetivamente o viu, pois a sonda percorre colaboradores sem exigir usuário vinculado ou acesso registrado. `app/chamados/services/fio.py:602-604`, `app/colaboradores/models.py:351`.
- Subestimação frente ao universo de perguntas pendentes: a janela exclui silenciados e módulos internos, e a carga padrão exclui disputas fechadas. Esse recorte corresponde ao atendimento do colaborador. `app/chamados/services/janela_colab.py:49-73`, `app/chamados/services/fio.py:323-337`.
- Os 3.653 pares podem **subestimar** os dias ao reduzir várias perguntas de datas distintas a um único dia por chamado e omitir os seis chamados sem data. Podem **superestimar** por atribuir datas de contexto fraco ou do chamado divergentes da pergunta. `app/chamados/juizes.py:59-142`, `app/chamados/services/fio.py:40-89`. A magnitude de cada desvio é [nao verificado].

## 4. ENTRADA-DE-OBRA — decisão sobre o item 4

- **Já faz?** A decisão de transição existe e funciona no motor. A apresentação oferece opções que ele recusa. Achado comprovado. `app/chamados/catalogo/motor.py:139-156`, `app/chamados/templatetags/chamados_tags.py:98-107`.
- **Quanto afeta?** O alcance potencial supera dez colaboradores, mas os dias afetados e a exposição efetiva são [nao verificado]. `mede.py:15-22`, `CLAUDE.md:235-236`.
- **Cabe na origem?** Sim. A correção é fazer os seletores consultarem a decisão existente, considerando o perfil. `app/chamados/models.py:133-140`.

**Decisão:** correção localizada de tela, reutilizando o motor existente. A abertura formal de obra nova ainda carece da medição de colabs/dias exigida pela ENTRADA-DE-OBRA. `CLAUDE.md:233-238`.

## 20/12 02:50 · sessao 4cdff47837c1 · RAIZ-DA-DISPUTA-REAGE-A-REGEN · leitura · origem=Code

RESUMO: achado | proximo: medir primeiro | onde: app/chamados/juizes.py:1652

## 1. JÁ FAZ? Parcialmente.

- `regenerar_celulas_vinculo` preserva o DNA anterior, grava o novo e marca as cobranças órfãs. Em seguida, `_o_chao_do_dia_mudou` chama `julgar_celula`. (`app/ponto/portas/celula.py:349`, `:373`, `:547`)
- O cartório relavra a ata, emite `EventoCelula` e chama `perguntar_pela_celula`. O consumidor do evento roda a cada minuto. (`app/ponto/services/cartorio.py:2192`, `:1171`, `app/ponto/portas/celula.py:1557`, `app/config/crons.py:429`)
- `retratar_perguntas_absolvidas_por_celula` encerra perguntas quando a célula absolve o dia inteiro, mediante consulta ao juiz `pergunta_viva`. (`app/chamados/reconciliador.py:680`, `:798`, `:849`)

**O caso que escapa:** desaparece o marco de intervalo, mas a célula continua acusando por outro motivo.

`fato_do_marco_no_espelho` devolve `None` quando o marco desaparece. O C6 mantém a pergunta viva diante de um veredito acusador. O seletor de perguntas absolvíveis exclui justamente essas células. (`app/chamados/juizes.py:1060`, `:1652`, `app/chamados/reconciliador.py:817`)

O cartório já tenta encerrar chamados cujos marcos desapareceram, mediante `marcos_inexistentes`. Entretanto, exige que todos os marcos cobrados tenham desaparecido. A atualização de `marcos_faltantes` também conserva as perguntas individualmente. (`app/ponto/services/lastro.py:100`, `app/ponto/services/cartorio.py:1879`, `app/ponto/management/commands/detectar_ausencias.py:548`)

O encerramento do chamado consulta novamente o C6 e pode recusar o fechamento enquanto houver pergunta viva. O resolver S128 também preserva essa pergunta. (`app/chamados/models.py:462`, `app/chamados/services/disputa_emissao.py:2331`)

## 2. QUANTO AFETA?

**História:** 66 abertas em 03/12, incluindo os chamados 41733 e 42642. A quantidade atual é **[nao verificado]**. (`app/docs/BACKLOG.md:2912`)

Sonda proposta, exclusivamente de leitura:

- **Model:** `PerguntaDisputa`. Filtrar `motivo` em `intervalo_saida` e `intervalo_volta`, `conversa=False`, `data_evento` preenchida até hoje. Consultar cada linha pelo juiz real `chamados.juizes.pergunta_viva`, com instante comum. (`app/chamados/models.py:3010`, `app/chamados/juizes.py:936`)
- **Prova da regeneração:** cruzar a célula do colaborador-dia, `dna_anterior`, DNA atual, `regenerada_em` e a ata posterior. Conferir o nascimento anterior à regeneração pela trilha `LogAuditoria`, ação `pergunta_emitida`, objeto `PerguntaDisputa`. (`app/ponto/portas/celula.py:349`, `app/chamados/models.py:3690`, `app/core/models.py:285`)
- **Prova do fundamento perdido:** consultar `CelulaDia.marcos_presentes`, `motivos_pela_ata` e `fato_do_marco_no_espelho`. Separar ausência comprovada do marco de falta de ata ou testemunha insuficiente. (`app/escala/models.py:1830`, `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/juizes.py:1004`)
- **Competência:** chamar `competencia_do_dia_entregue`, que compõe `janela_atual` e `competencia_entregue`. Contar perguntas, colaboradores distintos e pares distintos colaborador-dia por empresa e competência. (`app/chamados/services/vigia_fio.py:839`)

| Competência | Colabs | Dias | Perguntas vivas indevidas |
|---|---|---|---|
| Aberta | [nao verificado] | [nao verificado] | [nao verificado] |
| Exportada | [nao verificado] | [nao verificado] | [nao verificado] |

Dinheiro exportado errado e minutos afetados: **[nao verificado]**.

## 3. CABE NA ORIGEM?

A cura proposta é no escritor da consequência da lavra. O cadastro corrigido já produz o novo DNA. Falta reavaliar individualmente a pergunta que perdeu seu fundamento. (`app/ponto/portas/celula.py:349`, `app/chamados/reconciliador.py:798`)

Reaproveitar o consumidor de `EventoCelula`, o C6 e a porta existente `DisputaSupervisao.remover_motivo`, que já admite retratação por pergunta, com trilha e preservação da conversa. (`app/chamados/reconciliador.py:1772`, `app/chamados/models.py:2441`)

A validação cadastral ou o aviso podem encaminhar o passivo ao DP, conforme a medida. (`CLAUDE.md:233`)

## 4. Obras em voo

- **INTERVALO-PRE-ASSINALADO-CONTRATO** — toca `chamados/juizes.py`. (`app/docs/RELATO.md:1686`)
- **ABONO-LE-O-CATALOGO** — toca `ponto/services/cartorio.py`, em construção a9. (`app/docs/RELATO.md:1163`, `:1749`)
- **DIA-DA-BATIDA-JUIZ-UNICO** — tem fatia de `disputa_emissao` pendente. (`app/docs/RELATO.md:1897`)

A espera original pela ACORDA fatia 2 perdeu fundamento pelo seu encerramento registrado. (`app/docs/BACKLOG.md:2409`)

## 5. Decisão proposta

**MEDIR PRIMEIRO.** A lacuna existe no código. O alcance atual ainda precisa ser demonstrado. Abaixo de 10 colaboradores e sem dinheiro exportado errado, lista ao DP. Caso contrário, fatia da RAIZ-DA-DISPUTA, pelo rito da obra dona e após conferir as dependências das obras em voo. (`CLAUDE.md:233`, `app/docs/BACKLOG.md:2147`, `app/docs/CORTES.md:744`, `:855`)

Leis e cortes aplicados: [nao verificado]

- L-001, L-003 e L-007 — origem, medida pelo juiz real e escritor único. (`app/docs/LEIS.md:59`, `:61`, `:65`)
- L-020 e L-061 — soberania da célula e consumo da ata. (`app/docs/LEIS.md:71`, `:97`)
- L-033 — furo legítimo de intervalo pode permanecer perguntado sem reter folha. (`app/docs/LEIS.md:83`)
- L-113 — respeito à guarda, à trilha e ao histórico exportado. (`app/docs/LEIS.md:160`, `:161`)
- ENTRADA-E-LACO-POR-CLASSE-1912-1600 — incorporar à obra dona quando houver dependência de juiz em unificação. (`app/docs/CORTES.md:855`)

## 20/12 02:48 · sessao 23646e20c907 · SOBRAS-O169-E4C-F5 · leitura · origem=Code

RESUMO: achado | proximo: medir impacto e aproveitar marcos existentes | onde: CLAUDE.md:233-238

**ENTRADA-DE-OBRA — SOBRAS-O169-E4C-F5**

O critério vigente manda escolher aviso, cadastro ou lista ao DP quando houver menos de 10 colaboradores afetados e nenhum dinheiro errado exportado (`CLAUDE.md:233-238`).

A cobertura dos testes foi examinada por leitura. Execução e resultado dos mutantes no hash atual [nao verificado]. [nao verificado]

| ID | Decisão | Prova | Próximo passo |
|---|---|---|---|
| O169-ATA-VAZIA-FOLGA | **Saída simples** | Já fecha corretamente. O juiz é consultado antes dos insumos (`app/ponto/services/cluster_espurio.py:23-32`, `app/chamados/juizes.py:511-517`). Os testes cobrem ata vazia e folga separadamente (`app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:64-89,107-111`). Falta a combinação exata. | Medir colaboradores e dias pelo `pendencias`, retorno `a_fechar` (`cluster_espurio.py:155-175`). Volume [nao verificado]. A origem já resolve. Acrescentar o caso de teste no próximo marco, sem novo aval. O169 pousada (`app/docs/BACKLOG.md:2113`). Outra obra no arquivo [nao verificado]. |
| O169-LIMIAR-15-DUPLO | **Medir primeiro** | Duplicação permanece (`app/escala/orfa_classe.py:14-24`, `app/ponto/services/cluster_espurio.py:33-38`). A grade compara instantes completos e exclui miolos. O chamado lê HH:MM e exige lâmpada apagada (`orfa_classe.py:78-104`, `cluster_espurio.py:33-38`). | Comparar `razao_da_sobra` com `_leitura_da_celula` e `pendencias`, contando divergências por colaborador/dia na fronteira dos 15 minutos. Volume [nao verificado]. Reutilizar `JANELA_CLUSTER_MIN` cabe como saída simples, sem aval se preservar os resultados. Unificar assinaturas com mudança de universo exige aval (`CLAUDE.md:31-32`). RAZAO pousada (`app/docs/RELATO.md:4669,4672`). Outra obra simultânea [nao verificado]. |
| E4C-F5-FILA-OPUS-B0935-SELO | **Saída simples** | Escritor restringe a operação aos IDs relidos (`app/chamados/models.py:1735-1739,1781-1791`). O selo ainda deixa passar a variante `exclude(pk__in=ids)` e limita a projeção interprocedural a um salto (`app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:281-330,381-408`). | Registrar o limite. Anexo informa A=0 e B=0 em 51.953 (`app/docs/BACKLOG.md:2481`). Repetir pelo `contar` de `app/chamados/services/vigia_ato_x_coluna.py:12-36`, discriminando colaboradores, dias e indeterminados. Medida atual [nao verificado]. Reforçar o selo no próximo marco. Ampliação do aval 1845/1945 exige Ronald (`CLAUDE.md:31-32`). Obra simultânea em `models.py` [nao verificado]. |
| E4C-F5-FILA-OPUS-B0935-COMENTARIO | **Saída simples** | Os comentários transitórios permanecem em `app/chamados/juizes.py:1579,1753`. A leitura composta já existe (`app/chamados/models.py:5150-5163`) e possui selo (`app/chamados/tests/test_e4c_f5_selo_chamada.py:189-205,251-268`). | Corrigir os dois comentários no próximo marco do arquivo, conforme a própria fila (`app/docs/BACKLOG.md:2484`). Sem novo aval. **Há obra em voo no arquivo:** INTERVALO, com VINCULO aguardando a mesma função (`app/docs/RELATO.md:1686,1733`). |
| BUG-PAR-103-MUTANTES-MAIN | **Saída simples** | `command_txt` força `exp=False`, mas o teste não afirma `exportadas=1` (`app/chamados/tests/bug_par_mutantes.py:82-84`, `test_bug_par_103.py:64-76`). No segundo mutante, o contador pode recolocar na pauta a linha sem dia retirada pelo comando (`bug_par_mutantes.py:138-140`, `app/chamados/management/commands/bug_par_103.py:59-86,143-151`). | Medir pelo `Command.handle` em dry-run e pelo contador de `materializacao.py:313-368,381-386`, deduplicando colaboradores/dias. Volume [nao verificado]. Fortalecer a primeira asserção e verificar se o segundo mutante é equivalente. Sem novo aval para correção dos testes. Obra simultânea [nao verificado]. |
| DST-ESCRITOR-FORA-DA-PORTA | **Medir primeiro** | As duas escritas diretas persistem (`app/ponto/services/entrada_sincronizada.py:32-47`, `app/ponto/services/triagem_batida.py:610-626`). A porta reúne origem e ponteiro, aplica retenção e trava (`app/ponto/services/justificativa.py:453-589`). O selo cobre somente os dois leitores originalmente migrados (`app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:128-131`). | Comparar o universo rejeitado diretamente com `pendentes_do_vinculo` sob a retenção da porta. Contar PKs divergentes, colaboradores, dias e dinheiro exportado. Tudo [nao verificado]. Cabe lista/aviso enquanto se mede. **Migração exige aval Ronald**, conforme D3 (`app/docs/BACKLOG.md:2508`). DIA tem `triagem_batida.py` no inventário (`app/docs/RELATO.md:454`), conflito no diff atual [nao verificado]. |
| ENTRADA-DEPOIS-DA-EXPIRACAO | **Medir primeiro — só registrar** | A expiração já tem juiz ancorado no fim previsto mais quatro horas (`app/ponto/turnos.py:1966-1998`). Há teste da independência do fim gravado (`app/ponto/tests/test_colabs_em_turno_stored.py:127-145`). A sugestão pode devolver E quando inexiste turno vivo (`turnos.py:2538-2566`). | Medir 30 dias por `batidas_apuraveis`, `turnos_do_colab`, `expiracao_da_aberta` e `papel_por_minuto_da_ata` (`turnos.py:2992,1864-1879,1966-1998,2300-2312`). Contar E vencida ao nascer, nova E em até 12h e correção pela ata. Volume [nao verificado]. Cabe lista ao DP. Lei somente após medida e aval Ronald (`app/docs/BACKLOG.md:3469`). DIA em voo, com interseção documentada no mesmo arquivo (`app/docs/RELATO.md:1,8763`). |

## 20/12 02:48 · sessao 01b10bf29402 · - · - · origem=Ronald (tmux)

- **E4C-F5-FILA-OPUS-B0935-SELO — saída simples.** Lacuna continua em `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:281-330,381-408`, contra a escrita real em `app/chamados/models.py:1735-1739,1781-1791`. O anexo registra A=B=0 em 51.953 perguntas (`app/docs/BACKLOG.md:2481`). Medir a frota atual por `app/chamados/services/vigia_ato_x_coluna.py:12-36`, incluindo indeterminados. Registrar o limite do selo, sem obra autônoma. Ampliação além do escopo literal exige aval (`CLAUDE.md:31`). Conflito atual no arquivo [nao verificado].

- **E4C-F5-FILA-OPUS-B0935-COMENTARIO — saída simples.** Comentários ainda presentes em `app/chamados/juizes.py:1579,1753`, apesar da composição em `app/chamados/models.py:5150-5163` e da catraca com `RESTAM` vazio em `app/chamados/tests/test_e4c_f5_selo_chamada.py:23-28,189-193`. Atualizar no próximo marco do arquivo, sem aval de lei (`app/docs/BACKLOG.md:2484`). INTERVALO toca o arquivo (`app/docs/RELATO.md:1686`).

- **BUG-PAR-103-MUTANTES-MAIN — saída simples.** Para `command_txt`, o teste precisa conferir `exportadas` (`app/chamados/tests/bug_par_mutantes.py:82-84`, `app/chamados/tests/test_bug_par_103.py:64-76`). Para `f5_sem_dia_calado`, o contador pode recolocar na pauta a linha omitida pela mutação (`app/chamados/management/commands/bug_par_103.py:63-64,81-86,143-151`). Confirmar equivalência ou escolher testemunha que diferencie os caminhos. Medir pelo DRY de `Command.handle` e por `app/chamados/services/materializacao.py:313-386`. Resultados atuais e conflito no arquivo [nao verificado]. Não exige aval para teste que preserve o comportamento autorizado.

## 20/12 02:48 · sessao 1ac6f151406a · - · - · origem=Ronald (tmux)

### DST-ESCRITOR-FORA-DA-PORTA

- **Já faz?** Não. Os dois escritores diretos permanecem em `app/ponto/services/entrada_sincronizada.py:42-47` e `app/ponto/services/triagem_batida.py:618-626`. A porta central usa a união de origem e ponteiro, exclui a justificativa em aprovação e aplica retenção (`app/ponto/services/justificativa.py:453-483,572-589`).
- O teste distingue explicitamente pendente pela origem sem ponteiro (`app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:299-308`). O selo de compartilhamento do predicado verifica apenas dois leitores (`app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:128-131`). A expressão “escritor UNICO” permanece na docstring do teste (`app/ponto/tests/test_dst_l2_jz1_c3_lote_portao.py:2-6`).
- **Quanto afeta?** Contar ocorrências `entrada_sincronizada_resolveu` e `batida_resolveu`, comparar justificativas apontadas com `pendentes_do_vinculo` e `retencao_da_retratacao`, deduplicar colaboradores e dias. Impacto e dinheiro exportado [nao verificado]. `entrada_sincronizada.py:39-47`, `triagem_batida.py:616-626`, `justificativa.py:453-483,578-586`.
- **Origem e decisão.** Medir primeiro. Cabe lista de divergências. Migrar para D3 exige aval expresso (`app/docs/BACKLOG.md:2508`). Existe porta unitária com trava por PK (`justificativa.py:507-524`). DP-LOTE já pousou (`app/docs/BACKLOG.md:2510`). Colisão atual com APP/DIA nesses arquivos [nao verificado].

### ENTRADA-DEPOIS-DA-EXPIRACAO

- **Já faz?** O juiz atual calcula expiração pelo previsto mais margem, quatro horas por padrão, e descarta aberta quando `agora > prazo` (`app/ponto/turnos.py:1966-1998`). Testes conferem a propriedade (`app/chamados/tests/test_orfas_pelo_evento.py:407-440`). Sem aberta viva, o próximo tipo sugerido pode ser E (`app/ponto/turnos.py:2538-2566`).
- **Quanto afeta?** Amostra de 30 dias de batidas apuráveis (`turnos.py:2992-3024`). Reconstituir cada E pelo corte de `turnos_do_colab(..., ate=...)` (`:1864-1879`), confrontar com `expiracao_da_aberta`, contar outra E do mesmo colaborador até 12 horas e conferir a interpretação pela ata (`:1901-1905,2300-2312`). Quantidade de colaboradores, dias, E vencidas ao nascer, correções pela ata e dinheiro [nao verificado].
- **Origem e decisão.** Medir primeiro, somente registrar. Aviso/lista ao DP é saída possível após a medida. Mudança de expiração requer novo aval (`app/docs/BACKLOG.md:3469`). DIA está em voo (`app/docs/RELATO.md:1,1902`), com conflito histórico explícito em `turnos.py` (`:8763`). Arquivos exatos da fatia atual [nao verificado].

## 20/12 02:47 · sessao cb287f74696d · - · - · origem=Ronald (tmux)

| ID | Decisão | Prova | Próximo passo |
|---|---|---|---|
| O169-ATA-VAZIA-FOLGA | Saída simples, sem aval de lei | `cluster_espurio.py:23-32` já consulta o juiz antes dos insumos. `chamados/juizes.py:511-517` reconhece folga com ata vazia. | Acrescentar o caso ao teste existente quando houver marco no arquivo. |
| O169-LIMIAR-15-DUPLO | Saída simples para a constante. Medir primeiro para unificar a assinatura. | `escala/orfa_classe.py:14-24`, `ponto/services/cluster_espurio.py:33-38`. | Reusar `JANELA_CLUSTER_MIN`. Comparar os universos antes de unificar os predicados. |

**ATA-VAZIA-FOLGA.** Testes atuais cobrem ata vazia com `trabalha=True` e folga com ata preenchida, respectivamente em `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:64-71,85-89,107-111`. O caso específico que mataria a alteração da ordem dos insumos permanece pendente. Medir colabs e dias pelo retorno `a_fechar` de `pendencias` (`app/ponto/services/cluster_espurio.py:155-175`), restritos a chamados vivos com célula `trabalha=False`, `ata={}`. Volume e impacto exportado [nao verificado]. A origem já resolve o comportamento.

**LIMIAR-15-DUPLO.** A classificação por ocorrência exclui miolos e utiliza instantes completos (`app/escala/orfa_classe.py:78-104`). O chamado utiliza HH:MM e exige lâmpada apagada (`app/ponto/services/cluster_espurio.py:33-38`). Medir diferenças por `razao_da_sobra`, `_leitura_da_celula` e `pendencias`, especialmente segundos na fronteira dos 15 minutos, miolos e virada do dia. Volume [nao verificado]. Aviso ou validação cadastral não resolve a duplicidade. Reuso da constante preservando comportamento dispensa aval de lei; mudança de universo exige aval.

**Obras em voo.** C20-O169 pousada (`app/docs/BACKLOG.md:2113`). RAZAO-DA-SOBRA pousada (`app/docs/RELATO.md:4669,4672`). Nenhuma delas consta da ordem viva atual (`app/docs/BACKLOG.md:9`). Outras intervenções simultâneas nesses arquivos [nao verificado].

## 20/12 02:45 · sessao d883df70724c · BO-ROTULO-FILA-DO-VERIF-RF2 · censo · origem=Code

RESUMO: achado | proximo: completar alcance por dia do fato e decidir o movimento GLPI | onde: app/api/views.py:1116

# Dossiê BO-ROTULO-FILA-DO-VERIF-RF2

## 1. Mapa

### Item 5 — Rótulo contextual na API

**Já faz parcialmente.** A cópia cb2 já consome o vocabulário compartilhado. O mapa literal mencionado em `medida.md` foi substituído por `rotulo_para_pessoa`. Persiste a omissão do contexto da pergunta. `app/api/views.py:988,1113-1116`.

Consequentemente, a divergência textual adicional dos 8.787 chamados relatada no anexo não pode ser atribuída à implementação atual. A equivalência entre a produção sondada e cb2 é [nao verificado].

| Caminho | Autoridade consultada |
|---|---|
| Detalhe local e GLPI | `app/chamados/views.py:223-240,291,584` |
| Meu Atendimento | `app/chamados/views.py:601-604` |
| Carga das perguntas por chamado | `app/chamados/services/fio.py:298-349` |
| Pergunta esperando texto | `app/chamados/services/fio.py:226-252` |
| Vitalidade C6 | `app/chamados/juizes.py:1595-1687,1707-1720` |
| Apresentação do rótulo | `app/chamados/services/verbos.py:162-167` |
| API | `app/api/views.py:989-1013,1090,1116` |

A API já carrega dois universos:

- `perguntas_do_fio`, produzido pela mesma carga dos detalhes web, utilizado pela disponibilidade de correção. `app/api/views.py:1005,1151`.
- `perguntas_por_chamado`, produzido da partição `pendentes + historico`, restringido a disputas abertas e agrupado pela âncora canônica. Suas perguntas já passaram pelo C6. `app/api/views.py:1006-1013`, `app/chamados/services/pergunta_no_app.py:65-79,106-118`.

**Por que o predicado ficou de fora?** O comentário registra a preocupação com as consultas à tranca e ao dia da pergunta. Essa preocupação possui fundamento no caminho frio do C6, que consulta competência, toque administrativo, classificação de falta e, conforme o caso, testemunha de materialização. `app/api/views.py:1114-1115`, `app/chamados/juizes.py:1092-1120,1595-1687`.

#### Contagem de consultas

| Alternativa | Consultas adicionais do rótulo |
|---|---:|
| Implementação atual | 0 |
| Chamar `aguarda_o_colaborador` sobre `perguntas_do_fio` ainda frias | Variável, podendo crescer por pergunta. |
| Chamar a mesma função sobre as instâncias já julgadas por `consulta_do_app`, com memo válido | 0, pela leitura estática do caminho. |

Fundamento: `app/chamados/juizes.py:936-976`, `app/chamados/models.py:5024-5056,5150-5163`, `app/chamados/services/pergunta_no_app.py:50-79`.

A carga das decisões já usa prefetch. O selo existente de memoização exige zero consultas na segunda e terceira avaliações da mesma pergunta. Outro selo exige exatamente **10 consultas para uma ou cinco perguntas**, no cenário de competência trancada e memo frio. `app/chamados/tests/test_selo_memo_pergunta_viva.py:170-181`, `app/chamados/tests/test_e3_v4_orm.py:86-99`.

Há uma diferença importante de universo. O fio carrega perguntas das disputas abertas eleitas por container. A consulta do app parte das perguntas vivas do colaborador, inclusive de disputas que podem ficar fora daquela eleição. `app/chamados/services/fio.py:137-183,260-349`, `app/chamados/services/pergunta_no_app.py:50-79`.

**Encaixe proposto:** usar a identidade das perguntas do cartão web e aproveitar as instâncias correspondentes já julgadas pela consulta do app. Assim, o predicado continua sendo `aguarda_o_colaborador`, com expectativa de **0 → 0 consultas adicionais** em uma mesma fotografia de leitura. A contagem integral do GET antes/depois e a equivalência em execução são [nao verificado].

#### Resolvido e fechado

**DECIDIDO PELA LEI: devem mostrar a espera quando existe pergunta viva, sem resposta, no universo visível do titular.**

A pergunta tem vida própria, julgada pelo C6. O corte FIO-LE-O-JUIZ determina que sua vitalidade depende do fato. A disputa fechada possui tratamento específico e suas perguntas ficam fora do fio do colaborador. `app/docs/CORTES.md:530,536`, `app/chamados/services/fio.py:321-344`.

O web já aplica essa regra:

- O rótulo contextual prevalece sobre qualquer `status_local`. `app/chamados/services/verbos.py:162-167`.
- Os dois detalhes apresentam a espera e o link de resposta ao titular. `app/templates/chamados/detalhe.html:38-51`, `app/templates/chamados/detalhe_local.html:45-58`.
- Meu Atendimento apresenta o formulário pela vitalidade da pergunta. O selo existente cobre inclusive destino cancelado com pergunta viva. `app/templates/chamados/partials/_card_atendimento.html:84-91`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:366-393`.

Portanto, os **425 resolvidos e 258 fechados, totalizando 683 chamados**, entram no alcance da cura contextual, conforme a medição fornecida em `medida.md`, item 5 (referência `mede.py:22-32`).

A autorização para responder ao questionário tem porta própria, independente do campo `pode_responder` do chamado. `app/api/views.py:1122,2540-2594`.

### Item 4 — Movimento oferecido e recusado

**Já faz no servidor.** `pode_transicionar` delega a geometria de estados ao motor. O seletor compartilha apenas os nomes dos movimentos. `app/chamados/models.py:133-165`, `app/chamados/templatetags/chamados_tags.py:98-108`.

O caminho local atravessa:

1. Perfil e autorização por área. `app/colaboradores/mixins.py:154-179`, `app/chamados/utils.py:68-81`.
2. Resposta livre do detalhe ou resposta rápida do fio/modal. `app/chamados/services/acoes_chamado.py:292-339`, `app/chamados/services/fio.py:980-1005`.
3. `transicionar_com_pauta`. `app/chamados/services/fecho_runtime.py:146-190`.
4. Matriz humana, guardas do model e escritor único. `app/chamados/catalogo/motor.py:100-108,140-155`, `app/chamados/models.py:143-289`.

As guardas adicionais incluem justificativa pendente, disputa viva, pergunta ancorada viva e premissa do furo ainda irregular. A oferta obtida apenas da matriz resolve a divergência de estado/perfil, preservando a necessidade dessas guardas. `app/chamados/models.py:168-231`.

A mensagem pode ser gravada antes de a transição ser recusada. `app/chamados/services/acoes_chamado.py:297-337`, `app/chamados/services/fio.py:990-1002`.

**GLPI:** o formulário anuncia quatro movimentos. Seu POST consome `conteudo` e chama exclusivamente `adicionar_followup`, cuja requisição ao GLPI contém comentário. Há ainda uma divergência de identidade a cobrir no RED: o formulário passa o PK local, enquanto a rota recebe `ticket_id`. `app/templates/chamados/detalhe.html:127-140`, `app/chamados/urls.py:13`, `app/chamados/views.py:304-339`, `app/chamados/glpi_client.py:219-230`.

## 2. Censo fechado

### Produtores e consumidores de `status_display`

| Papel | Arquivo e linha |
|---|---|
| Produtor de chamados v2 | `app/api/views.py:1116` |
| Produtor de ausências | `app/api/views.py:1846` |
| Produtor de histórico de justificativas | `app/api/views.py:2019` |
| Produtor de férias | `app/api/views.py:2171` |
| Produtor de benefícios | `app/api/views.py:2204` |
| Consumidor, teste dos sete estados e mutação do vocabulário | `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90` |
| Consumidor, contrato AST do serializador | `app/folha/tests/test_os6_botao_do_dia_c6.py:300-325` |
| Consumidor, contrato de ausências | `app/api/tests/test_a4_ausencia_aberta_api.py:92-103` |

A varredura por `status_display`, `statusDisplay` e `StatusDisplay`, incluindo arquivos ocultos e ignorados, encontrou esses produtores e consumidores diretos. O contrato HTTP dos chamados está em `app/api/urls.py:73`. A v1 retorna 410 e redirecionamento informativo para a v2. `app/api/views.py:867-872`.

Código-fonte nativo Android/iOS e contrato OpenAPI contendo esse campo não foram encontrados na cópia. Existe referência a repositório nativo separado. O consumo efetivo e a apresentação do campo nos clientes distribuídos são [nao verificado]. `app/docs/[nome]-IOS-PASSO6.md:383-386`.

### Todos os seletores `novo_status`

| Arquivo | Destinos fixos atuais | Condição de apresentação |
|---|---|---|
| `app/templates/chamados/detalhe_local.html:374-404` | 4 | Gestor autorizado pela área |
| `app/templates/chamados/detalhe.html:122-145` | 4 | Gestor, chamado diferente de fechado |
| `app/templates/chamados/fio_colaborador.html:256-280` | 3 | Local, diferente de fechado, área autorizada |
| `app/templates/chamados/partials/modal_fio.html:693-719` | 3 | Local, diferente de fechado, área autorizada e fora do modo benefício |
| `app/templates/chamados/partials/painel_chamado_turno.html:64-86` | 3 | Diferente de fechado, em painel restrito a gestor |

Os quatro destinos são `em_analise`, `resolvido`, `fechado`, `aberto`. Os seletores de três omitem `aberto`. Todos consomem `opcao_mover`. `app/chamados/services/verbos.py:125-146`, `app/chamados/templatetags/chamados_tags.py:98-108`.

Existem ainda dois exemplares históricos em fixtures:

- `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:393-398`.
- `app/chamados/tests/fixtures/rota_b_legacy/modal_fio.html:696-701`.

O selo atual fixa os conjuntos e a ordem dos cinco seletores e inspeciona o DOM após JavaScript, inclusive GLPI disponível/indisponível, Central, turnos abertos e modo benefício. Precisará acompanhar a mudança da regra de oferta. `app/chamados/tests/test_bo_rotulo_encerrado.py:72-80,136-143,369-417`.

### Demais arquivos de contratos lidos

| Arquivo | Contrato relevante |
|---|---|
| `app/api/tests/test_chamados_v2_destino.py:55-81` | Destino, fallback para pai e correção em terminal |
| `app/api/tests/test_api_chamado_anexo_pendente.py:42-54` | Oferta de anexo |
| `app/api/tests/test_f2_teto_consultas_app.py:48-61` | Teto de consultas das perguntas |
| `app/chamados/tests/test_e3_v4_orm.py:42-99` | Partição C6 e custo |
| `app/chamados/tests/e3_mutantes.py:44-51` | Mutações que retiram C6 ou respondidas da API |
| `app/chamados/tests/test_e3_leitores_fio_disputa.py:149-170` | Disponibilidade de correção |
| `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:395-479,552-566,728-737` | Eleição, titularidade, disputa externa e ordem |
| `app/chamados/tests/test_c1_janela_colab.py:1-7` | Janela única |
| `app/chamados/tests/test_c2_endpoints_janela.py:59-84` | Contrato AST da janela |
| `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:235-248` | Projeção compartilhada |
| `app/chamados/tests/test_rotulo_do_estado_um_nome.py:144-164,350-447` | Rótulo contextual, destino e porta |
| `app/chamados/tests/test_e3_item1b.py:90-103` | Instante sem texto |
| `app/chamados/tests/test_f6_u7b_aguardando_so_vivas.py:25-42` | Pergunta morta |
| `app/chamados/tests/test_motor_invariantes.py:27-35` | Paridade model/motor |
| `app/chamados/tests/test_transicoes.py:57-92` | Matriz humana |
| `app/chamados/tests/test_paridade_fio_modal_f8.py:38-54` | POST efetivo nos gêmeos |
| `app/folha/tests/test_os6_botao_do_dia_c2.py:98-103` | Disponibilidade do formulário |
| `app/ponto/tests/test_contract_no_batida_date.py:151-152` | Data usada para ordenação |

## 3. Leis herdadas

| Lei | Obrigação nesta obra |
|---|---|
| L-001, L-002 | Cura na origem e leitura da mesma autoridade. `CLAUDE.md:11-16` |
| L-003 | Medição pela autoridade real. `CLAUDE.md:28-29` |
| L-007 | Escritor único e trilha do ato. `CLAUDE.md:23-26` |
| LEIS-UI L2 | Oferta e ação consultam a mesma função. `app/docs/LEIS-UI.md:23-27` |
| LEIS-UI L4 | Sem ação disponível, sem controle que a prometa. `app/docs/LEIS-UI.md:39-54` |
| LEIS-UI L7 | Vocabulário compartilhado. `app/docs/LEIS-UI.md:77-85` |
| L-130 | Resposta exige instante e texto não vazio. `app/docs/LEIS.md:153` |
| FIO-LE-O-JUIZ | Vida pelo C6, com tratamento distinto entre acervo administrativo e fio do titular. `app/docs/CORTES.md:530,536` |
| Âncora única | Destino primeiro, container na ausência de destino. `app/chamados/services/fio.py:98-119` |
| Tranca C7 | Tranca viva cala a pergunta, ressalvado toque humano posterior. `app/chamados/juizes.py:1092-1120,1220-1227` |
| Entrada de obra | Necessidade da cura, colaboradores e dias medidos e insuficiência da saída simples. `CLAUDE.md:233-239` |

## 4. Contrato de entrada e alcance

| Dimensão | Item 5 | Item 4 |
|---|---|---|
| Fonte | C6, espera do titular, âncora e janela. `app/chamados/services/fio.py:98-119,226-252` | Motor, perfil efetivo e autorização contextual. `app/chamados/models.py:133-165`, `app/chamados/utils.py:68-81` |
| Unidade | Chamado distinto, colaborador distinto e par colaborador/dia do fato | Chamado, gestor, superfície e destino oferecido/recusado |
| Universo | Chamados visíveis do colaborador, com perguntas ancoradas. `app/chamados/services/janela_colab.py:43-73` | Seletores efetivamente renderizados, conforme condições do censo |
| Exclusões | Silenciados, módulos internos, chamados fora da janela sem exceção de pergunta e perguntas de disputas fechadas. `app/chamados/services/janela_colab.py:29-73`, `app/chamados/services/fio.py:321-325` | Destinos ausentes na superfície, áreas sem autorização e controles suprimidos |

**Medição fornecida:**

- Item 5 — 380 de 501 colaboradores, 3.687 de 8.787 chamados, incluindo 683 resolvidos/fechados. Os 3.434 pares medidos utilizam criação, e o total por dia do fato permanece [nao verificado]. `medida.md`, item 5 (referência `mede.py:22-32`).
- Item 4 — 39.306 de 45.031 chamados com divergência potencial para gestor comum. A sonda exclui o próprio estado e inclui acervo que pode ficar fora dos seletores. Colaboradores distintos, dias, cliques recusados e alcance GLPI [nao verificado]. `medida.md`, item 4 (referência `mede.py:17-19`).

O dia deve ser obtido por `dia_do_fato`, com ausência de data declarada quando indeterminável. `app/chamados/juizes.py:90-139`.

Dinheiro errado já exportado [nao verificado].

**Entrada:** item 5 ultrapassa o limiar de dez colaboradores. Ambos permanecem condicionados à medição exigida pela lei de entrada. `CLAUDE.md:233-239`.

## 5. Matriz RED — resposta da regra antes do código

### Item 5

| RED | Caso | Resposta esperada pela lei |
|---|---|---|
| 5.1 | Aberto ou em análise, pergunta viva sem resposta | `Falta a sua resposta`. `app/chamados/services/verbos.py:162-167` |
| 5.2 | Resolvido ou fechado, mesma pergunta | `Falta a sua resposta`, com código de estado preservado. `app/chamados/services/fio.py:602-604`, `app/chamados/services/verbos.py:162-167` |
| 5.3 | Viva com instante e texto | Rótulo normal do estado. `app/chamados/juizes.py:1745-1755` |
| 5.4 | Viva com instante e texto vazio, ou texto sem instante | Espera contextual. `app/chamados/services/fio.py:240-252` |
| 5.5 | Duas vivas, apenas uma respondida | Espera até a última resposta. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:350-364` |
| 5.6 | Morta, validada ou absolvida pelo C6 | Rótulo normal. `app/chamados/juizes.py:1595-1665` |
| 5.7 | Trancada sem toque / após toque, ainda viva | Primeiro sem espera, segundo com espera. `app/chamados/juizes.py:1092-1120,1220-1227` |
| 5.8 | Destino distinto do container | Espera somente no cartão de destino. `app/chamados/services/fio.py:98-119` |
| 5.9 | Pergunta sem destino | Espera no container. `app/chamados/services/fio.py:117-119` |
| 5.10 | Pergunta viva de disputa fechada | Fora da espera do titular. `app/chamados/services/fio.py:321-325` |
| 5.11 | Disputas concorrentes ou eleição externa | Rótulo conforme o universo real do cartão e titularidade preservada. `app/chamados/services/fio.py:137-183,260-349` |
| 5.12 | Uma e cinco perguntas, mesma fotografia | Acréscimo de zero consultas pela reutilização do memo válido. `app/chamados/tests/test_selo_memo_pergunta_viva.py:170-181` |

### Item 4

A matriz geométrica esperada para gestor comum, considerando os destinos do detalhe local, é a seguinte. `app/chamados/catalogo/motor.py:100-108,140-155`.

| RED | Origem | Destinos permitidos |
|---|---|---|
| 4.1 | Aberto | Em análise, resolvido, fechado |
| 4.2 | Em análise | Resolvido, fechado, aberto |
| 4.3 | Resolvido | Em análise, fechado |
| 4.4 | Fechado | Nenhum |
| 4.5 | Cancelado ou superado | Nenhum |
| 4.6 | Registrado | Em análise, fechado |

Para fio, modal e painel de turno, aplicar a interseção com os três destinos dessas superfícies. `app/templates/chamados/fio_colaborador.html:269-274`, `app/templates/chamados/partials/modal_fio.html:707-712`, `app/templates/chamados/partials/painel_chamado_turno.html:75-79`.

| RED | Caso | Resposta esperada pela lei |
|---|---|---|
| 4.7 | [nome] em fechado | Destinos distintos permitidos pela matriz, sujeitos às guardas. `app/chamados/catalogo/motor.py:148-155` |
| 4.8 | Mesmo estado, inclusive admin TI | Opção ausente. POST direto recusado. `app/chamados/catalogo/motor.py:148-149` |
| 4.9 | Gestor de outra área | Movimento indisponível. `app/chamados/utils.py:68-81`, `app/docs/LEIS-UI.md:39-54` |
| 4.10 | Justificativa pendente, disputa viva ou furo irregular | Recusa pela guarda existente. `app/chamados/models.py:168-231` |
| 4.11 | Movimento permitido e premissas satisfeitas | POST efetivamente altera o estado pela porta canônica. `app/chamados/services/fecho_runtime.py:146-190` |
| 4.12 | Assumir apuração | Continua em `COBRANCA`. Manual deve ensinar esse resultado. `app/chamados/catalogo/motor.py:29`, `app/templates/core/manual.html:209-210` |
| 4.13 | GLPI com PK local diferente do ID externo | Comentário chega ao ticket correto. Qualquer movimento anunciado possui efeito autorizado. `app/chamados/urls.py:13`, `app/chamados/glpi_client.py:219-230`, `app/docs/LEIS-UI.md:39-54` |

Execução dos REDs [nao verificado].

## 6. Padrões

- **Item 5 — Single Source of Truth / Aggregate Root**, associado a **Identity Map** para aproveitar as instâncias já julgadas. `app/docs/GLOSSARIO.md:11,31`, `app/docs/PLANO-PADROES.md:44-49`.
- **Item 4 — Policy Enforcement Point / Policy Decision Point**, com **Single Writer Principle** no movimento efetivo. `app/docs/GLOSSARIO.md:12,33`.

## 7. Arquivos que o construtor tocaria

**Item 5:**

- `app/api/views.py:989-1013,1116`.
- `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90`.
- `app/folha/tests/test_os6_botao_do_dia_c6.py:300-325`, cujo ambiente AST precisa fornecer qualquer nova dependência do serializador.
- Selo de consultas específico do GET v2, seguindo `app/chamados/tests/test_e3_v4_orm.py:86-99`.

**Item 4:**

- `app/chamados/templatetags/chamados_tags.py:98-108`.
- Os cinco templates enumerados no censo.
- `app/chamados/views.py:304-339,377-386`, pela porta GLPI e preparação do painel de turno.
- `app/templates/core/manual.html:209-210`.
- `app/chamados/tests/test_bo_rotulo_encerrado.py:72-80,136-143,404-417`.

A necessidade de alterar o cliente GLPI depende da decisão abaixo.

**Fatias sem arquivo em comum: sim.** O item 5 consegue consumir o serviço existente pela API. O item 4 concentra a oferta dos movimentos nos templates, tag e portas web. O teste compartilhado do vocabulário pode conservar sua prova do manual se os quatro nomes continuarem documentados com as condições corretas. `app/api/views.py:1005,1116`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:159-173`.

## 8. Perguntas de lei

**Item 5: 0. Item 4 local: 0.**

**Item 4 GLPI: 1**, caso se mantenha o requisito do anexo de efetivar o movimento anunciado.

1. **O movimento do chamado GLPI deve existir como transição local, transição também no ticket externo, ou a superfície deve oferecer somente comentários?**

   Leis candidatas lidas:

   - LEIS-UI L2 e L4 determinam que a oferta corresponda à ação real. Resolvem a retirada do controle inoperante, mas não instituem uma ação de alteração externa. `app/docs/LEIS-UI.md:23-54`.
   - L-007 determina escritor único para o estado local. Não define a coordenação com um segundo sistema. `CLAUDE.md:23-26`.
   - O motor define os estados e movimentos locais. O cliente GLPI possui vocabulário próprio de seis estados externos. `app/chamados/catalogo/motor.py:19-32,100-108`, `app/chamados/glpi_client.py:126-153`.
   - O backlog registro BO-ROTULO-GLPI-SELETOR-MORTO assinala aval próprio para a mudança da oferta. `ap

[truncado em 20000 de 20822 caracteres]

## 20/12 02:37 · sessao 3b31fda9a4ed · BO-ROTULO-FILA-DO-VERIF-RF2 · sonda · origem=Code

RESUMO: achado | proximo: completar medição por colaborador e dia do fato | onde: CLAUDE.md:233

### Item 1 — Estado desconhecido

**Zero** chamados fora de `ESTADOS`, entre 45.031 chamados examinados. Todos pertencem aos sete estados oficiais. `mede.py:15-16` (anexo), `app/chamados/catalogo/motor.py:19-20`.

**Subestimação:** filtros desconhecidos utilizados em PDFs já emitidos ficaram fora da sonda. `app/relatorios/views.py:946-975`, `app/relatorios/models.py:59-63`. Ocorrências em produção [nao verificado].

### Item 4 — Destinos oferecidos e recusados

Resultado para gestor comum, excluindo o próprio estado, conforme `mede.py:17-19` (anexo) e `app/chamados/catalogo/motor.py:140-155`.

| Estado | Destinos recusados | Chamados |
|---|---|---:|
| Aberto | Nenhum | 3.762 |
| Em análise | Nenhum | 1.963 |
| Resolvido | aberto | 23.877 |
| Fechado | em_analise, resolvido, aberto | 13.368 |
| Cancelado | em_analise, resolvido, fechado, aberto | 957 |
| Registrado | resolvido, aberto | 997 |
| Superado | em_analise, resolvido, fechado, aberto | 107 |
| **Total com divergência** | | **39.306** |

- **Superestimação:** o censo inclui todo o acervo desses estados. A exposição ao seletor depende da superfície, da área autorizada e do perfil. O fio e o modal oferecem três destinos, e o detalhe oferece quatro. `app/templates/chamados/detalhe_local.html:374-397`, `app/templates/chamados/fio_colaborador.html:258-274`, `app/templates/chamados/partials/modal_fio.html:693-712`.
- **Subestimação:** a sonda exclui a transição para o próprio estado, também oferecida e recusada, e ignora as guardas adicionais de transição do model. `mede.py:18` (anexo), `app/chamados/catalogo/motor.py:148-149`, `app/chamados/models.py:143-203`.
- O formulário GLPI também oferece mudança de estado, mas seu endpoint consome somente a mensagem. `app/templates/chamados/detalhe.html:127-140`, `app/chamados/views.py:304-339`.

Colaboradores distintos, dias do fato e tentativas efetivamente recusadas [nao verificado].

### Item 5 — Divergência API/web

**380 colaboradores e 3.687 chamados** com espera contextual omitida pela API, entre 501 colaboradores sondados e 8.787 chamados visíveis. `mede.py:22-32` (anexo).

| Estado | Chamados divergentes |
|---|---:|
| Aberto | 2.026 |
| Em análise | 978 |
| Resolvido | 425 |
| Fechado | 258 |
| **Total** | **3.687** |

Colaboradores distintos por estado [nao verificado].

**Achado adicional na cópia:** a API ainda utiliza um mapa literal em `status_display`. Os sete estados apresentam diferenças textuais em relação ao vocabulário web, mesmo sem pergunta pendente. Portanto, a comparação literal dos rótulos alcançaria os **8.787 chamados** sondados, dos quais 3.687 perdem especificamente a espera contextual. `app/api/views.py:1113-1116`, `app/chamados/services/verbos.py:114-122,162-167`.

- **Subestimação:** os outros 5.100 chamados do recorte também apresentam divergência textual pela implementação da cópia. O universo de colaboradores sem disputa aberta ficou fora da sonda. `mede.py:22-30` (anexo), `app/api/views.py:993-1004,1113-1116`.
- Os **3.434 pares colaborador/dia** utilizam a data de criação. A quantidade de dias do fato pode estar subestimada ou superestimada. `mede.py:30` (anexo), `app/chamados/juizes.py:90-134`.

Exibição efetiva pelos aplicativos nativos e equivalência da versão servida em produção com a cópia [nao verificado].

### Item 9 — Dois relógios

Às 02:34:49, havia **5.523** chamados na fila, **zero entradas e zero saídas** no minuto seguinte e **202** chamados em cobrança com silêncio futuro. `mede.py:20-21` (anexo).

Se um silêncio vencer entre os dois relógios, o chamado pode receber aviso na mesma passada, caso o SLA já esteja vencido no instante inicial. Na passada seguinte será novamente avaliado, desde que permaneça na fila. O aviso depende de vencimento, ausência de aviso anterior, corte do passivo e teto de 20 escaladas. `app/chamados/services/painel.py:188-190`, `app/chamados/services/sla.py:13-45`, `app/chamados/management/commands/alertar_chamados_sla.py:25-52`.

**Limitação:** um minuto superestima a janela da corrida entre as duas leituras e uma única fotografia subestima a exposição acumulada. A sonda tampouco aplica as guardas do aviso. Ocorrência real dessa corrida [nao verificado].

### Decisão pela ENTRADA-DE-OBRA

| Item | Decisão | Número decisório |
|---|---|---|
| 1 | Saída simples | 0 estados desconhecidos no acervo. |
| 4 | Obra condicionada | 39.306 chamados. Colaboradores distintos [nao verificado]. |
| 5 | Obra pelo alcance medido, entrada condicionada à medição dos dias do fato | 380 colaboradores, acima do limiar de 10. |
| 9 | Saída simples no recorte observado | 0 entradas em um minuto. Alcance acumulado [nao verificado]. |

Fundamento das decisões: `CLAUDE.md:233-239`, `mede.py:15-32` (anexo).

Dinheiro errado já exportado, para os quatro itens [nao verificado]. Nenhuma entrada de obra reúne ainda todas as provas exigidas por `CLAUDE.md:233-239`.

## 20/12 02:33 · sessao 8c0aec19697e · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e registrar as saidas simples, sem abrir construtor | onde: CLAUDE.md:233

## 1. Entrada de obra

A lei exige três condições cumulativas. O sistema ainda precisa da cura, o impacto precisa estar medido e uma solução simples na origem precisa ser insuficiente. Abaixo de 10 colaboradores, sem dinheiro errado já exportado, cabe saída simples. `CLAUDE.md:233-239`.

O dado fornecido não contém contagens de colaboradores, dias afetados ou diferenças financeiras em produção. **Nenhuma entrada de obra está demonstrada neste momento.** [nao verificado]

Para as sondas abaixo, contar colaboradores distintos, pares colaborador/dia do fato e chamados distintos. O dia deve vir de `dia_do_fato`, sem inventar uma data quando ela for desconhecida. `app/chamados/juizes.py:90-134`, `CLAUDE.md:28-29`.

## 2. Exame dos nove itens, agrupados pela origem

### Grupo A — Vocabulário e apresentação (1, 3, 6, 7 e 8)

**FILA 1 — Estado desconhecido vira Encerrado**

- **Já faz?** Parcialmente. O motor recusa estados desconhecidos, mas o rótulo apresenta `Encerrado` para estado vazio ou fora do mapa. A API pode entregar esse texto acompanhado de `pode_responder=True`. `app/chamados/catalogo/motor.py:125-138`, `app/chamados/services/verbos.py:162-176`, `app/api/views.py:1113-1122`.
- **Quanto afeta?** Titular do chamado, leitor do histórico HTML e PDF. O filtro GET do PDF aceita inclusive código desconhecido sem chamado correspondente. `app/templates/relatorios/historico_chamados.html:122`, `app/relatorios/views.py:946-975`, `app/relatorios/pdf_chamados.py:88`.
- **Sonda:** levantar estados fora de `ESTADOS`, contar chamados, colaboradores e dias alcançados pela janela do aplicativo. Conferir também PDFs emitidos com filtros desconhecidos, pelo `filtros_json`. `app/chamados/services/janela_colab.py:67-73`, `app/relatorios/models.py:59-63`. Resultado [nao verificado].
- **Cabe na origem?** Sim. Rótulo explícito de estado desconhecido em `verbos.py` e validação do filtro na entrada do relatório. O motor já contém a autoridade dos estados válidos. `app/chamados/services/verbos.py:162-176`, `app/chamados/catalogo/motor.py:125-138`.

**FILA 3 — Manual mistura as superfícies**

- **Já faz?** A Central distingue o verbo administrativo, o detalhe apresenta a espera do colaborador e o registro apresenta o desfecho. O manual ainda mistura esses públicos e anuncia um seletor retirado da Central. `app/chamados/services/verbos.py:149-176`, `app/templates/core/manual.html:202,275-290`, `app/templates/chamados/painel_gestao.html:145-156`.
- **Quanto afeta?** Usuários autenticados que consultam o manual, especialmente DP e supervisão. `app/core/views.py:329-331`. Sonda de acessos ao manual e colaboradores/dias dos chamados posteriormente atendidos por esses usuários. Exposição efetiva [nao verificado].
- **Cabe na origem?** Sim. Corrigir a descrição das três superfícies e dos filtros existentes no manual. `app/templates/core/manual.html:199-202,249-260,275-295`.

**FILA 6 — Carimbo e rodapé do detalhe local**

- **Já faz?** O detalhe GLPI já apresenta `Encerrado em` e `Este chamado está encerrado.`. A casca local conserva as duas expressões antigas. `app/templates/chamados/detalhe.html:61,153`, `app/templates/chamados/detalhe_local.html:68,414`.
- **Quanto afeta?** Quem abre o detalhe local de chamados encerrados. O carimbo representa a saída da vida e pode ser preservado na passagem de resolvido para fechado. `app/chamados/models.py:233-280`. Sonda dos chamados com `resolvido_em` e dos fechados que alcançam o rodapé, por colaborador e dia do fato. Acessos efetivos [nao verificado].
- **Cabe na origem?** Sim. Acerto dos dois textos. `app/templates/chamados/detalhe_local.html:68,414`.

**FILA 7 — Código cru no calendário**

- **Já faz?** O produtor ainda entrega `status_local` diretamente ao tooltip. Também existe o valor especial `cadastro` para chamados agrupados. `app/colaboradores/services/calendario.py:547-567`, `app/templates/colaboradores/partials/_calendario_grade.html:120`.
- **Quanto afeta?** Gestores que consultam calendário e gaveta de diagnóstico. `app/colaboradores/views.py:2082-2117`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`. Sonda das grades que efetivamente apresentam `ticket_falta`, contando colaboradores e datas das células. Resultado [nao verificado].
- **Cabe na origem?** Sim. O tooltip pode consumir o vocabulário existente, preservando o significado específico de `cadastro`. `app/chamados/services/verbos.py:149-176`, `app/colaboradores/services/calendario.py:560-567`.

**FILA 8 — Tooltips literais**

- **Já faz?** Ainda existem três ocorrências de `Em analise` associadas à data de uma mensagem, à área responsável e à distância do posto. `app/templates/chamados/detalhe.html:106`, `app/templates/chamados/fio_colaborador.html:229`, `app/templates/chamados/partials/_relatorio_geo.html:22`.
- **Quanto afeta?** Leitores do detalhe GLPI, gestores no fio e leitores do relatório geográfico. O último componente atende também ao modal. `app/templates/chamados/detalhe_local.html:258`, `app/templates/chamados/partials/modal_fio.html:540`. Sonda dos chamados e dias que renderizam cada uma dessas três condições. Exposição efetiva [nao verificado].
- **Cabe na origem?** Sim. Retirar o estado indevido dos tooltips ou descrever o próprio dado apresentado. `app/docs/LEIS-UI.md:77-85`.

**Lei do grupo:** L-001 e L-002, fonte única e testemunha leitora. LEIS-UI § L7, vocabulário compartilhado. `CLAUDE.md:11-16`, `app/docs/LEIS-UI.md:77-85`.

### Grupo B — Movimentos e instruções operacionais (4)

**FILA 4 — Movimento oferecido diverge do permitido**

- **Já faz?** O servidor já valida transições pela matriz central. Entretanto, os seletores oferecem destinos fixos, inclusive `aberto` como Reabrir. Para gestor comum, a transição de `resolvido` para `em_analise` é permitida e a transição para `aberto` é recusada. `app/chamados/models.py:133-165`, `app/chamados/catalogo/motor.py:102-108,140-155`, `app/templates/chamados/detalhe_local.html:392-397`.
- O manual também promete saída da fila ao assumir a apuração, embora `em_analise` continue em `COBRANCA`. `app/templates/core/manual.html:209-210`, `app/chamados/catalogo/motor.py:29`.
- **Achado adicional da mesma classe:** o formulário GLPI oferece os movimentos, mas seu endpoint apenas envia followup ao GLPI. O POST de `novo_status` não é consumido nesse caminho. `app/templates/chamados/detalhe.html:127-140`, `app/chamados/urls.py:13`, `app/chamados/views.py:304-339`.
- **Quanto afeta?** DP, gestores e titulares dos atendimentos cuja transição esperada não ocorreu. A resposta livre local pode gravar mensagem e realizar a tentativa de transição em seguida. `app/chamados/services/acoes_chamado.py:296-339`. Sonda dos destinos oferecidos versus `pode_transicionar`, por perfil, chamado, colaborador e dia. Medir separadamente tentativas recusadas e uso do formulário GLPI. Resultado [nao verificado].
- **Cabe na origem?** A instrução do manual admite acerto simples. A divergência operacional exige que a oferta consulte a autoridade da transição e que o formulário execute a ação prometida. `app/docs/LEIS-UI.md:23-37,39-54`.

**Lei do grupo:** LEIS-UI L2 e L4, tela e ação consultam a mesma função e botão só existe quando age. L-007, escritor único. `app/docs/LEIS-UI.md:23-54`, `CLAUDE.md:23-26`.

### Grupo C — Contexto da pergunta pendente (5)

**FILA 5 — API perde a espera específica**

- **Já faz?** O detalhe web e Meu Atendimento já usam a espera contextual. A API continua chamando `rotulo_para_pessoa` apenas com o estado. `app/chamados/views.py:223-240`, `app/chamados/services/fio.py:602-604`, `app/api/views.py:1116`.
- A API já recebe tanto `perguntas_do_fio` quanto a partição `pendentes/historico`. O juiz de vitalidade e a autoridade da resposta também existem. `app/api/views.py:989-1013,1151`, `app/chamados/services/pergunta_no_app.py:65-79,106-118`, `app/chamados/juizes.py:1707-1720,1745-1753`.
- **Quanto afeta?** Titulares de chamados visíveis com pergunta viva ainda aguardando texto. Sonda de divergência entre os rótulos produzidos pela API e pelo detalhe para o mesmo chamado, agrupando pela âncora canônica e contando colaboradores e datas das perguntas. `app/chamados/services/fio.py:98-117,226-252`. Quantidade e apresentação nos clientes nativos [nao verificado].
- **Cabe na origem?** Cadastro e texto fixo são insuficientes. Cabe reutilizar o contexto já carregado e a autoridade existente. Equivalência integral dos universos e custo em consultas [nao verificado].

**Lei do grupo:** L-002 e L-130. Uma autoridade para vitalidade e uma para resposta composta por instante e texto. `CLAUDE.md:14-16`, `app/chamados/juizes.py:1707-1720,1745-1753`.

### Grupo D — SLA (2 e 9)

**FILA 2 — Referência temporal implícita**

- **Já faz?** Sim, quanto à conta. O prazo parte da última resposta do DP ou da abertura, se nunca houve resposta. A reabertura limpa `resolvido_em` e restaura a urgência. `app/chamados/services/sla.py:17-39`, `app/chamados/models.py:281-286`.
- A frase permanece ambígua na nota e no push. `app/chamados/management/commands/alertar_chamados_sla.py:40-52`.
- **Quanto afeta?** DP, [nome] e setores com competência DP que recebem o push. `app/chamados/push_utils.py:64-83`. Sonda dos avisos persistidos, separando referência na abertura e referência na última resposta, com colaboradores e dias dos chamados. `app/chamados/services/sla.py:17-23,42-45`. Resultado [nao verificado].
- **Cabe na origem?** Sim. Explicitar na frase qual instante inicia a contagem, preservando a chave da ocorrência e a deduplicação. `app/chamados/services/nota.py:62-65,96-109`.

**FILA 9 — Dois relógios no SLA**

- **Já faz?** O parâmetro `agora` já existe em `qs_na_fila`, porém o cron não o repassa. `app/chamados/services/painel.py:158-190`, `app/chamados/management/commands/alertar_chamados_sla.py:25-32`.
- A mesma omissão está em `vencidos_na_fila`. A Central também seleciona a fila antes de capturar `agora_sla`. `app/chamados/services/sla.py:56-65`, `app/chamados/services/painel.py:212,345,375-378`.
- **Quanto afeta?** DP, destinatários do push e leitores dos contadores. O candidato é o chamado cujo silêncio vence entre a captura do primeiro instante e a seleção da fila. Sonda comparando os universos de `qs_na_fila` nos dois instantes e aplicando `sla.vencido` e `sla.ja_avisado`, inclusive corte do passivo e teto da passada. `app/chamados/management/commands/alertar_chamados_sla.py:25-39`. Colaboradores, dias e ocorrências reais [nao verificado].
- **Cabe na origem?** O parâmetro existente resolve a inconsistência quando recebe o instante da borda. Aviso textual não resolve a corrida temporal. `app/chamados/services/painel.py:188-190`.

**Lei do grupo:** L-002 e L-128, Clock Injection. O relógio é lido uma vez na borda e entregue ao julgamento. `app/docs/PLANO-PADROES.md:97-104`.

## 3. Dinheiro e documentos já emitidos

Para os **nove itens**, dinheiro errado já exportado em produção [nao verificado].

Os itens puramente textuais têm efeito direto de apresentação nos caminhos examinados. Os itens 4, 5 e 9 podem interferir no atendimento, na percepção da cobrança ou no momento do aviso. `app/chamados/services/verbos.py:162-176`, `app/chamados/services/acoes_chamado.py:296-339`, `app/api/views.py:1116`, `app/chamados/management/commands/alertar_chamados_sla.py:25-52`.

A sonda financeira deve cruzar os colaboradores/dias atingidos com as competências exportadas e o conteúdo preservado do TXT, apurando eventual diferença pela regra vigente. O PDF de histórico possui registro auditável próprio. `app/folha/models.py:75-86`, `app/relatorios/models.py:12-63`.

## 4. Tabela de decisão

**Obra condicionada** significa candidata técnica cuja entrada depende da medição exigida em `CLAUDE.md:233-239`.

| Item | Veredito | Sítio da origem | Quem mais lê | Caso RED proposto |
|---|---|---|---|---|
| 1 | Saída simples | `verbos.py:162-176`, `relatorios/views.py:946` | API, histórico HTML/PDF, tags e pauta de resposta tardia (`resposta_tardia.py:61-64`) | Vazio e código desconhecido recebem identificação honesta. Filtro inválido recebe tratamento explícito. Sete estados válidos preservados. |
| 3 | Saída simples | `templates/core/manual.html:202,275-295` | Central `painel.py:383-384`, histórico `historico_chamados.html:122` | Manual descreve corretamente Registro, Encerrado e Encerrado · Resolvido nas respectivas superfícies. |
| 6 | Saída simples | `detalhe_local.html:68,414` | Casca GLPI `detalhe.html:61,153` | Fechado com carimbo apresenta os mesmos textos de encerramento nas duas cascas. |
| 7 | Saída simples | `calendario.py:556-567` | Calendário e gaveta `_calendario_grade.html:120`, `_drawer_diagnostico.html:37` | Chamado em análise ganha rótulo humano. Agrupamento de cadastro preserva seu significado. |
| 8 | Saída simples | `detalhe.html:106`, `fio_colaborador.html:229`, `_relatorio_geo.html:22` | Detalhe local e modal `modal_fio.html:540` | Tooltips de data, área e distância deixam de afirmar um estado indevido. |
| 4 | Obra condicionada; manual com saída simples | `catalogo/motor.py:125-155`, `models.py:133-165` | Detalhes, fio, modal e painel de turno (`chamados_tags.py:98-108`) | Gestor comum pode retomar apuração de resolvido pela opção correta. Destino recusado não é oferecido. POST GLPI cumpre a ação anunciada. |
| 5 | Obra condicionada | `services/fio.py:226-252`, `api/views.py:1116` | Meu Atendimento `fio.py:602-604`, detalhe `views.py:236`, partição do app `pergunta_no_app.py:106-118` | API e web concordam para pergunta viva sem resposta, respondida, morta, trancada e ancorada por destino. Conferir teto de consultas. |
| 2 | Saída simples | `alertar_chamados_sla.py:40-52` | Central `painel.py:375-379`, dedup `sla.py:42-45` | Chamado de 72h, última resposta há 26h e reabertura há 1h. Nota e push identificam a referência de 26h, com uma só ocorrência. | [nao verificado]
| 9 | Obra condicionada | `alertar_chamados_sla.py:25-32`, `sla.py:56-65` | `marcar_corte_sla.py:23`, `sla_vencido_sem_aviso.py:17`, painel `painel.py:212,345` | Silêncio expira entre duas leituras simuladas. Seleção e cálculo respeitam o instante da borda, com caso de controle no instante seguinte. |

## 5. Fecho para o BACKLOG

**DECIDIDO PELA LEI ENTRADA-DE-OBRA, seção 7b:** seis itens admitem saída simples (1, 2, 3, 6, 7 e 8). Três permanecem candidatos a obra (4, 5 e 9), sujeitos à medição de alcance e dinheiro exportado. `CLAUDE.md:233-239`.

Manter a entrada **sem construtor**, acrescentando à sonda já solicitada dos itens 1 e 5 o alcance operacional de 4 e a divergência temporal de 9.

Identidade Git do comboio, impacto efetivo em produção e execução dos REDs propostos [nao verificado].

## 20/12 02:33 · sessao f8735e9bd4b4 · UI-PILULA-FILA-DO-VERIF-UH1 · sonda · origem=Code

RESUMO: verde | proximo: registrar saida simples | onde: CLAUDE.md:235-238 [nao verificado]

**1. Resultado da sonda:** 16 retratos, zero com `erros > 0` e zero sem o campo `erros`. (Saída fornecida, `mede.py:14-20`.)

| Empresa PK | Competências de 2026 | Trava export | Retratos com erros |
|---|---|---|---:|
| 1 | 09 a 12 | Desligada | 0/4 |
| 2 | 09 a 12 | Ligada | 0/4 |
| 3 | 09 a 12 | Ligada | 0/4 |
| 4 | 09 a 12 | Ligada | 0/4 |

Empresas 20, 21 e 29 sem retratos e com trava desligada. (Saída fornecida, `mede.py:12-20`.)

**2. Competências entregues:** três, todas de 09/2026, empresas 2, 3 e 4. Todas com zero erros. (Saída fornecida, `mede.py:19-20`.)

**3. Limite da prova:** o defeito existe no código. Uma falha de medição incrementa `erros` e omite o colaborador do retrato. O export monta a retenção a partir dos colaboradores presentes, sem consultar `erros`. (`app/ponto/services/he_pendente_lavrado.py:147-162`, `app/folha/export.py:1109-1145`.)

O lote seguinte sobrescreve o retrato anterior via `update_or_create`. (`app/ponto/services/he_pendente_lavrado.py:253-257`.)

Erros em lotes anteriores, colaboradores e dias efetivamente afetados ou dinheiro errado já exportado: [nao verificado].

**4. ENTRADA-DE-OBRA (2): saída simples.** Zero retratos atualmente com erros e nenhum colaborador ou dia prejudicado demonstrado pela sonda. O impacto necessário para justificar obra não foi demonstrado. (`mede.py:14-20`, `CLAUDE.md:235-238`.)

## 20/12 02:32 · sessao edd4b58fd0ad · UI-PILULA-FILA-DO-VERIF-UH1 · leitura · origem=Code

RESUMO: achado | proximo: registrar saidas simples e medir fila 3 antes de fechar | onde: app/folha/export.py:1126

**Nenhuma obra nova demonstrou passar pelos três critérios da ENTRADA-DE-OBRA.** A fila 3, porém, merece medição prioritária porque o retrato incompleto também influencia a classificação de quem entra no TXT. `CLAUDE.md:233–238`, `app/folha/export.py:1126–1147`

## Grupo A — Contrato residual do contador

### FILA 1 — `sem_retrato` e `recortes`

- **JÁ FAZ?** A interface já consome `atalhos`. Os dois campos permanecem publicados, mas `recortes` ainda participa internamente da soma de `pendentes`. `app/ponto/services/gestao_he.py:513–526`
- **QUANTO AFETA?** Sem efeito funcional demonstrado pela publicação excedente. Os testes continuam exigindo esses campos. A sonda deve comparar links, números e pares colaborador/dia antes e depois de eventual limpeza do contrato. Impacto numérico em produção [nao verificado]. `app/ponto/tests/test_tela_gestao_he_filtros.py:333–355`
- **CABE NA ORIGEM?** Sim. Limpeza eventual do retorno de `pendentes_na_central`. Preservar a soma e migrar as asserções para os campos efetivamente consumidos. Aplicam-se a LEI-AKITA, itens 1 e 11, e ENTRADA-DE-OBRA. `CLAUDE.md:11–13,35–36,233–238`

## Grupo B — Card de HE em Relatórios

### FILA 2 — Selo agregado e título com destino individual

- **JÁ FAZ?** Parcialmente. O comboio corrigiu os links individuais. O teste atual exige selo 3, título abrindo A com 1 dia e link de B com 2 dias. A divergência permanece no título. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:108–128`
- **QUANTO AFETA?** Supervisão e DP com `ver_relatorios` e alguma ação de HE. O efeito direto é de navegação e interpretação do número. A sonda deve contar colaboradores distintos e pares colaborador/dia pendentes fora do primeiro destino, por empresa e competência. Contagens reais e eventual repercussão financeira indireta [nao verificado]. `app/relatorios/views.py:21–24,39–51`, `app/templates/relatorios/index.html:115–131`
- **CABE NA ORIGEM?** Sim. Exibir o agregado fora do link individual, com indicação explícita de seu universo. A lei L1 de UI e a LEI-AKITA 8 já exigem correspondência entre contador e universo. `app/docs/LEIS-UI.md:12–21`, `CLAUDE.md:29–30`

### FILA 4 — Área clicável reduzida

- **JÁ FAZ?** O título e as linhas com pendência possuem links. A descrição e o texto de ausência de pendências ficam fora deles. `app/templates/relatorios/index.html:115–133`
- **QUANTO AFETA?** Os mesmos usuários da fila 2. A sonda deve testar o clique e o toque na descrição, no título e nas mensagens de zero, registrando o universo de colaboradores e dias dos destinos afetados. Frequência real de uso, prejuízo de navegação e geometria renderizada [nao verificado].
- **CABE NA ORIGEM?** Sim. Ampliar a área do link principal, preservando os destinos específicos. A L4 de UI orienta a correspondência entre controle e ação. Obrigatoriedade de toda a superfície do card ser clicável [nao verificado]. `app/docs/LEIS-UI.md:39–54`, `app/templates/relatorios/index.html:115–133`

## Grupo C — Retrato incompleto

### FILA 3 — Zero sem aviso de erro

- **JÁ FAZ?** A lavratura registra `erros` e exclui o colaborador cuja leitura falhou. A Gestão de HE já apresenta o aviso. Central e Relatórios ignoram esse campo, podendo transmitir uma situação de fila limpa. `app/ponto/services/he_pendente_lavrado.py:147–183`, `app/templates/ponto/gestao_he.html:57–58`, `app/ponto/services/gestao_he.py:483–493`

- **QUANTO AFETA?** Além dos gestores que consultam os atalhos, existe um efeito possível sobre colaboradores elegíveis ao TXT. `classificar_export` extrai do mesmo retrato os dias que determinam a retenção individual. Um colaborador omitido pode escapar desse critério de retenção. `app/folha/export.py:1109–1147`

- **Proteção existente.** A conferência do export mede os espelhos e atualiza o retrato antes de concluir o carimbo. O risco residual merece verificação quando uma lavratura parcial posterior substitui o retrato usado nessa conferência. Dinheiro errado efetivamente exportado [nao verificado]. `app/folha/porta_export.py:532–543,1377–1407`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–60,253–257`, `app/ponto/services/he_pendente_lavrado.py:238–258`

- **CABE NA ORIGEM?** O aviso cabe no contador compartilhado, propagando a informação de erro já lavrada. A causa da falha de medição precisa ser identificada antes de decidir por validação de cadastro ou cura estrutural. Aplicam-se MENOS-E-MAIS, L-099 e L-097, emendada em 17/12 para retenção individual. `CLAUDE.md:175–179`, `app/docs/LEIS.md:117,124`

**Sonda prioritária proposta para a fila 3**

1. Ler os snapshots `he_pendente` por empresa e competência, identificando os que possuem `erros > 0`. `app/ponto/services/he_pendente_lavrado.py:29,238–258`
2. Repetir a medição em leitura, identificando colaboradores cuja leitura falha, dias omitidos, minutos e decisões vigentes. O campo `erros` contém somente uma contagem e não identifica os colaboradores. `app/ponto/services/he_pendente_lavrado.py:147–183`
3. Contar colaboradores distintos, pares colaborador/dia omitidos e, dentre eles, os dias acima do limite sem decisão. `app/folha/porta_export.py:205–242`
4. Confrontar os casos com o TXT vigente e o carimbo da conferência. Se houver divergência financeira em competência exportada, encaminhar devido versus exportado ao DP, conforme L-092. `app/folha/export.py:1119–1137`, `app/docs/LEIS.md:127`

Todos esses resultados de produção permanecem [nao verificado].

## Vereditos e RED propostos

| Item | Veredito | Sítio da origem | Quem mais lê | Caso RED proposto |
|---|---|---|---|---|
| 1 | **Sem efeito** | `app/ponto/services/gestao_he.py:513–522` | Testes de Central e Gestão de HE (`app/chamados/tests/test_atalho_he_na_central.py:171–175`) | A sem retrato e B com dois dias. Preservar travessão, total e links após retirada dos campos públicos residuais. |
| 2 | **Saída simples** | `app/templates/relatorios/index.html:115–119` | Central consome os atalhos individuais (`app/templates/chamados/painel_gestao.html:108–112`) | A com 1 dia e B com 2. Agregado identificado como 3 e cada link abrindo seu próprio universo. |
| 4 | **Saída simples**, junto da 2 | `app/templates/relatorios/index.html:115–133` | Mesmo card de Relatórios | Clicar na descrição e na mensagem de zero abre o destino anunciado. Links específicos permanecem independentes. |
| 3 | **Saída simples para o aviso**, medição da retenção pendente | `app/ponto/services/gestao_he.py:484–493` | Gestão de HE, classificador do TXT e recusa de ponta pequena (`app/ponto/views.py:943–945`, `app/folha/export.py:1126–1137`, `app/ponto/management/commands/recusar_ponta_pequena.py:63–80`) | Lavratura com `colabs=[]`, `erros=1` exibe aviso nas duas origens. Caso adicional com colaborador elegível, dia acima do limite omitido e carimbo vigente verifica a retenção pela L-097. |

REDs propostos, sem execução [nao verificado].

## Linha proposta para `backlog.md`

| Obra | Encaminhamento | Estado |
|---|---|---|
| UI-PILULA-FILA-DO-VERIF-UH1 | F1 sem efeito demonstrado. F2+F4 saída simples no card de Relatórios. F3 aviso de retrato incompleto e sonda prioritária sobre retenção individual no TXT. | ENTRADA-DE-OBRA lida. Abertura condicionada à medição da F3 conforme `CLAUDE.md:233–238`. Dinheiro exportado [nao verificado]. |

Nenhum arquivo criado, editado ou apagado.

## 20/12 02:22 · sessao 3f424da91495 · VINCULO-DE-HOJE-FORA-DO-CENSO · sonda · origem=Code

RESUMO: vermelho | proximo: conferir o corpo de mede.py | onde: app/escala/services/furos_diarios.py:28

**1. Medição fornecida:** 1.198 chamadas colaborador × janela, abrangendo 35.940 dias.

| Volta | Antes | Depois | Acréscimo | Sobre 69 s |
|---|---:|---:|---:|---:|
| 1 | 1,06 s | 10,82 s | 9,75 s | 14,13% |
| 2 | 1,42 s | 10,40 s | 8,98 s | 13,01% |
| 3 | 1,38 s | 9,62 s | 8,23 s | 11,93% |

Fonte: saída raspada fornecida. Reprodução independente [nao verificado].

**2. Funções reais e possíveis vieses**

- A seleção antiga consulta o vínculo ativo e sua régua. `app/escala/services/furos_diarios.py:28-30`.
- A função nova existe e executa duas consultas, com possibilidade de uma terceira para geradoras faltantes. A amostra fornecida de 60 chamadas apresentou exatamente duas. `app/escala/alimentacao.py:367-370`, `app/escala/alimentacao.py:150-162`.
- O corpo de `mede.py` não foi localizado na cópia. Fidelidade das chamadas, universo, deduplicação dos donos e efeito do cache [nao verificado].
- Possível subestimação: a seleção antiga pode dispensar toda a leitura da grade quando a régua é suspeita. O custo dessa eventual diferença [nao verificado]. `app/escala/services/furos_diarios.py:28-36`.

**3. Folga do cron: sim, no orçamento declarado.**

- A cópia registra orçamento de **81 s**. Somando o maior acréscimo aos 69 s fornecidos, chega-se a 78,75 s. `app/config/crons_duracao.json:9`.
- O apurador espera o cartório, e `disparar_perguntas_competencia` espera o apurador terminar. `app/config/crons.py:1650-1664`.
- Há 300 s de folga no prazo acumulado dos carimbos. `app/config/orcamento_cron.py:8,45-50`.

O vermelho decorre da impossibilidade de auditar `mede.py`. A folga efetiva em produção permanece [nao verificado].

## 20/12 02:18 · sessao 0d1d569fdcdc · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: verde | proximo: registrar FURO-DIARIO-SEGUE-V2-2012-0215 e devolver fd1 à fila de pouso | onde: app/escala/services/furos_diarios.py:67-71

## DIVERGÊNCIA

**Nenhuma.** O V2 resolve a divergência de x_8 e corresponde à opção (a1) do RELATO vivo. A autorização preserva as fronteiras existentes de reapuração. (x_1, primeiro parágrafo; x_2, RELATO.md:4.)

## NOTAS

### 1. Fronteira da tranca e «nada a construir»

Conferência independente de x_8, com as linhas da cópia deste hash.

| Caminho | Fronteira efetiva | Prova |
|---|---|---|
| Cron, anterior | Inclui somente se estiver sem tranca | `app/escala/services/furos_diarios.py:67-71` |
| Cron, corrente | Inclusão incondicional, apuração até ontem | `app/escala/services/furos_diarios.py:25,61-66,89-102` |
| Pós-vínculo | Reapura o trecho solicitado, inclusive hoje, independentemente da entrega e da tranca | `app/colaboradores/services/pos_vinculo.py:62-63,86-93` |
| Porta `gravar_furos` | Cria, atualiza e apaga conforme os intervalos recebidos | `app/ponto/portas/celula.py:1877-1905` |

**«Nada a construir» se cumpre.** O diff fd1 altera a seleção dos dias pela régua de seu respectivo vínculo e conserva essas quatro fronteiras. (x_6, hunk de `apurar_colab`.)

### 2. Outros caminhos de escrita

Há dois chamadores adicionais da rotina pós-vínculo que merecem ficar explícitos no registro.

- **Resolver dia.** Após pelo menos um veredito bem-sucedido, reapura o intervalo entre a primeira e a última data solicitada. O ato individual do Resolver respeita a tranca. `app/ponto/views.py:3565-3579`, `app/ponto/services/veredito_celula.py:372-374`.
- **Correção retroativa de escala.** Com `--apply`, chama `reconciliar_apos_vinculo` a partir do piso escolhido. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:158-168,223-239`.

Ambos atravessam a mesma porta contemplada pelo aval. Nenhum escritor explícito adicional foi encontrado, em consonância com o contrato estrutural. A decisão permanece verde. `app/ponto/portas/celula.py:1877-1905`, `app/core/contratos_estruturais.py:113-125`.

Existe ainda a exclusão em cascata caso o próprio colaborador seja apagado. O ocorrer desse ato por caminho de produção permanece [nao verificado]. O admin de colaboradores recusa exclusão. `app/escala/models.py:2044`, `app/colaboradores/admin.py:47-48`, `app/core/admin.py:65-66`.

### 3. Precedentes citados

| Referência | Conferência |
|---|---|
| L-113 | Confere. Revoga a guarda de regeneração como trava. Sua implementação permanece parcial. `app/docs/LEIS.md:160`, `app/docs/PROMPTS.md:1077` |
| LEI-EXPORTADA-B-2511 | Confere como precedente específico da recusa de ampliar a guarda para 06, 07 e 08/2026. `app/docs/PROMPTS.md:2957`, `app/docs/BACKLOG.md:2163,2181` |
| MENOS-E-MAIS-1112-1615 | Confere. Mecanismo novo para casuísmo exige corte Ronald e custo escrito. `CLAUDE.md:175-179`, `app/docs/PROMPTS.md:3759` |
| K6 | Confere quanto à parada com número. O corte original tratava da migração dos seis leitores em 08/2026. `app/docs/CORTES.md:86,489` |
| RELATO:4 | O V2 escolhe exatamente (a1), corrigida após x_8. x_2, trecho RELATO:4. |
| LEI-AKITA 2 | Confere. A apuração lê a ata e pode ficar desatualizada caso seja congelada antes de uma correção que altere os marcos. `app/docs/LEIS.md:60`, `app/escala/services/furos_diarios.py:31-50` |

As duas omissões declaradas são pertinentes. COBPARC trata da elegibilidade do dia, com exceção expressa para a ausência parcial que cobra o resto. O104 trata da entrada sem par antiga. `app/docs/BACKLOG.md:933,1427`, `app/escala/services/furos_diarios.py:39-50`.

### 4. Compatibilidade com as leis e o K9

**K9 conferido.** Seu predicado é competência entregue OU holerite publicado para o colaborador. Sua finalidade é proteger a geração e regeneração da célula. A porta `gravar_furos` constitui operação própria de carimbar a projeção. K9 não estabelece congelamento de FuroDiario. `app/docs/CORTES.md:87,490`, `app/folha/export.py:709-740`, `app/ponto/management/commands/gerar_celulas.py:155-183`, `app/ponto/portas/celula.py:248-251,1877-1905`.

A `GUARDA_COMPETENCIA` de setembro protege o gravado financeiro, incluindo precisamente a competência das três empresas entregues sem tranca da medida histórica. FuroDiario está fora dessa proteção. `app/ponto/services/fechamento.py:39-53`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, x_5, seção 3.

Entrega e tranca possuem autoridades independentes. A permissão agora expressa resolve a dúvida que motivou a parada pelo PRINCÍPIO 7b. Está dentro do rito de resposta à pergunta de lei. `app/folha/export.py:668-706`, `app/ponto/services/fechamento.py:1844-1851`, `CLAUDE.md:162-167,193-203`, x_1 e x_2.

Nenhuma contrariedade demonstrada a lei escrita ou corte vivo.

### 5. Leitores e custo aceito

| Leitor | Prova |
|---|---|
| Ranking agregado e individual | `app/escala/services/furos_diarios.py:116-179` |
| Quem Cobrar | `app/relatorios/views.py:1704-1713` |
| Pendências | `app/relatorios/views_pend.py:23-26` |
| Auditoria A4 | `app/chamados/management/commands/auditar_invariantes_chamados.py:1411-1430` |
| Deslogados | `app/ponto/services/deslogados.py:92-102` |
| Universo do próprio cron | `app/escala/services/furos_diarios.py:74-85` |
| Placar e trilha pós-vínculo | `app/colaboradores/services/pos_vinculo.py:86-100` |

Os cinco consumidores citados no aval conferem. Os dois leitores internos completam o censo.

Nenhum consumidor financeiro foi identificado. O fechamento utiliza batidas e células, o TXT utiliza a apuração do fechamento e a retenção consulta a célula. O holerite tem seu próprio caminho de publicação. `app/ponto/services/fechamento.py:961-993`, `app/folha/views.py:203-210`, `app/folha/export.py:1432-1454,1493-1499`, `app/holerite/views.py:1192-1202`.

O custo escrito em x_1 pode ser explicitado com outros efeitos visíveis:

- Pendência de cadastro suspeito pode desaparecer quando o colaborador ganha classe `apurado`. `app/escala/services/furos_diarios.py:271-276,294-308`, `app/relatorios/pendencias.py:123-133`.
- A4 pode mudar seus contadores, inclusive o recorte de exportadas. `app/chamados/management/commands/auditar_invariantes_chamados.py:1411-1430,1480-1489,1528-1530`.
- Deslogados pode alterar o retrato lavrado e abrir ou encerrar pautas automaticamente. `app/ponto/management/commands/lavrar_deslogados.py:69-82`, `app/ponto/services/pautas_dos_deslogados.py:63-84`.

São notas porque x_1 identifica esses consumidores e autoriza expressamente a reapuração do indicador. A enumeração do custo é incompleta, mas compatível com a decisão.

### 6. Bloqueios e retorno à fila

**Bloqueios restantes dos dois verificadores contra a volta da fd1 à fila de pouso: zero.** A escrita de FuroDiario em competência entregue era o único bloqueio de ambos. O V2 a permite expressamente e resolve também a fronteira da tranca. (x_3, BLOQUEIA 1; x_7, BLOQUEIA 1; x_4, seção 5; x_1.) [nao verificado]

Os demais achados permanecem classificados como filas nos respectivos laudos. (x_3 e x_7.)

A medida confere entre os anexos, com sete empresas, 6.941 linhas na anterior, 6.502 na corrente, zero entregues sem tranca nessas duas janelas e três competências históricas entregues sem tranca. (x_2, RELATO:4; x_5, seções 1–3.)

Quantidade efetiva de linhas criadas, alteradas ou apagadas pela fd1 em produção [nao verificado]. Certificação independente dos placares de testes fornecidos [nao verificado]. [nao verificado]

**Aval V2 aprovado para registro e retorno à fila de pouso**, pelos termos de x_1 e da opção (a1) de x_2, RELATO:4. [nao verificado]

_5374 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
