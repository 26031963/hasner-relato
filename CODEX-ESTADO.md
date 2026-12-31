# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 22:33** · publicado em **30/12/2026 22:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 22:33 · sessao 58f607aa608f · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO e verificar mutantes | onde: app/colaboradores/tests/test_vincular_ui_filtros.py:93

Diff entregue na cópia, com HEAD na BASE indicada. Certificação da suíte e dos mutantes [nao verificado]. [nao verificado]

### Decisões

| Item | Entrega | Evidência |
|---|---|---|
| V-1 | Interseção legada preservada, nenhuma pílula acesa, contagens e endereços individuais corretos pela regra comum. | `views.py:95`, `views.py:127`, `test_vincular_ui_filtros.py:93` |
| V-2 | Caixa inclui a empresa excepcional selecionada, na mesma consulta e ordenação. Teste cobre empresa inativa e de diagnóstico. | `views.py:103`, `test_vincular_ui_filtros.py:103` | [nao verificado]
| V-3 | Preservados `_posicao_volta`, `_filtros_painel_volta`, `_abrir_volta` e fragmento. | `vincular.html:79` |
| V-4 | Roteiro nas três larguras, com cliques reais, empresa, página 2, busca, foco e volta. Confere pessoas, pílula, número e endereço. | `test_vincular_ui_filtros.py:161`, `test_vincular_ui_filtros.py:192` |
| V-5 | Cenários consolidados dentro do teto. | `test_vincular_ui_filtros.py:79`, `test_vincular_ui_filtros.py:117` |

Em V-3, primeiro roda a canonicalização de Vínculos (`vincular.html:78`). Depois, a casca inclui `_posicao_volta.html` (`base.html:407`), que lê os quatro valores (`_posicao_volta.html:39`) e consome os três parâmetros após restaurar a posição (`_posicao_volta.html:158`).

### Consolidação dos testes [nao verificado]

- Contagens condicionais e troca de pílula reunidas na linha 79.
- Interseção conferida pelas pessoas das duas páginas na linha 93.
- Endereços antigos, seis campos de busca, aplicativo, busca vazia e Limpar reunidos na linha 117.
- Asserções literais de HTMX, paginação e histórico substituídas pelo percurso funcional, nas linhas 161–221. O cabeçalho `HX-Push-Url` também é conferido na linha 212. [nao verificado]

### Teto medido

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 190 | 190 |
| Testes | 240 | 240 | [nao verificado]

Conferido por `git diff --numstat 91c2fd28a71d0edc2d3c99ad04bff789775db6d9`. Maior função de teste com 30 linhas (`test_vincular_ui_filtros.py:192`).

### Quatro mutantes a plantar

| Arquivo e linha | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| `views.py:127` | `ativo = filtro.get(campo) == valor` | `ativo = valor in selecao if campo == "estado" else filtro.get(campo) == valor` | `test_duas_marcas_legadas` |
| `views.py:106` | `empresas \|= Empresa.objects.filter(pk=filtro["empresa_id"])` | Apagar a linha | `test_empresa_fora_da_caixa` |
| `vincular.html:82` | `history.replaceState(history.state, '', url);` | `history.replaceState(history.state, '', '{{ canonica\|escapejs }}');` | `test_barra_e_tabela_no_navegador`, perda dos parâmetros e âncora |
| `views.py:116` | `dados = cf.aplicar(todos, filtro, _VINCULO_LEITOR, estados)` | Aplicar o mesmo filtro excluindo `empresa_id` do dicionário | `test_barra_e_tabela_no_navegador`, pessoas indevidas na página 2 |

Execução dos REDs e mutantes [nao verificado].

**V-6 registrado:** atualização da barra após gravação (`views.py:394`, `views.py:480`), ordenação das duas colunas (`vincular.html:58`), medição com 500 pessoas [nao verificado].

LEI-AKITA: origem=app/colaboradores/views.py:89, testemunha=core.filtro.aplicar:171, RED=test_vincular_ui_filtros.py:93, quem-mais-le=menu, ficha, Cadastro x Realidade e Resolver, juizes novos=0, padrao=Single Source of Truth

PERGUNTAS DE LEI: 0

## 30/12 22:22 · sessao d4381c1d4c79 · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | proximo: resolver as quatro perguntas de lei e preparar os RED | onde: app/colaboradores/services/vinculo.py:1210

## 1. As três portas

| Porta | Comportamento atual |
|---|---|
| `vincular_posto` | Painel Vincular, direito `editar_postos`, grava posto da ficha e histórico no mesmo atomic. Lê dia local. `app/colaboradores/views.py:408-491` |
| `posto_add_colab` | Gaveta, direitos `editar_postos`, `ver_postos` e `ver_cadastro`. Aceita várias pessoas, trava e grava todas ou nenhuma. Histórico usa `date.today()`. `app/colaboradores/views.py:787-861` |
| `transferir_posto` | Formulário da ficha, direito `editar_postos` e gate de disputa. Grava posto **e empresa**, com histórico no atomic. Histórico usa `date.today()`. `app/colaboradores/views.py:1665-1718` |

As três estão autorizadas pelo aval fornecido, x_1_aval.txt:5.
- A retirada da gaveta é uma quarta escrita. Conserva vínculo e aviso, conforme a borda (f). `app/colaboradores/views.py:864-893`
- Admissão cria ficha com posto da empresa escolhida. Está fora da troca de vínculo existente. `app/colaboradores/views.py:1379-1499`
- Edição comum recebe empresa, sem campo de posto. O save inteiro pode sobrescrever um posto alterado concorrentemente. `app/colaboradores/views.py:1518-1635`, `app/colaboradores/services/colaborador.py:156-178`
- Admin Django somente leitura. `app/colaboradores/admin.py:72-96`, `app/core/admin.py:66-88`
- Chat altera escala pela porta de vínculo. Aplicativo grava campos de credencial e aparelho. `app/colaboradores/services/troca_pelo_chat.py:50-78`, `app/api/views.py:2442`, `app/api/views_core.py:1011`
- Importação AEJ desativada. Integração externa Nexti permanece [nao verificado]. `app/ponto/views.py:58-75`
- Escrita em lote recusa posto. `app/colaboradores/services/colaborador.py:181-188`
- Outras escritas externas à cópia [nao verificado].

## 2. O molde

`ajustar_vinculo_pelo_sistema` fecha na véspera do início, cria outro vínculo ativo no mesmo posto, com template derivado, âncora, origem da âncora, chave de feriado e calendário. `app/colaboradores/services/vinculo.py:1210-1224`

- `fechar_vigencia` recusa fim anterior ao início, desativa e regenera futuras existentes. `app/colaboradores/services/vinculo.py:646-769`
- O molde deixa para trás `data_fim`, `chamado_ancora` e os seis campos de régua e corroboração. `app/escala/models.py:1132-1145`, `app/escala/models.py:1259`
- A transação exterior, a regeneração explícita e o histórico pertencem ao executor ESCALA-AUTO. `app/escala/services/escala_auto_executor.py:87-115`
- O ajuste normal de escala absorve vínculos posteriores. Essa operação seria inadequada para esta troca de posto. `app/colaboradores/services/vinculo.py:285-294`
- Decisão proposta: função irmã em `vinculo.py`, compartilhando a cópia simples do molde. A nova operação precisa preservar o tipo, o fim e os vínculos futuros. `app/colaboradores/services/vinculo.py:1210-1224`, x_1_aval.txt:5-6.

## 3. A chave ao nascer

`chave_ao_nascer(posto, tipo_escala, cargo, herdada)` pergunta ao juiz existente quando há marca declarada ou cargo administrativo. Sem marca, cargo comum herda. Administrativo recebe `False` em qualquer posto. `app/colaboradores/services/feriado_do_posto.py:194-206`, `app/escala/models.py:1161-1184`

A transformação de feriado em folga vale para 5x2, 6x1 e semanal. Na 12x36, a chave pode ser falsa e o plantão continuar previsto. `app/escala/models.py:88`, `app/escala/models.py:1646-1676`

## 4. As células

- Fechar o vínculo regenera futuras que perderam cobertura. Sem sucessor, ficam sem geradora e sem marcos. `app/colaboradores/services/vinculo.py:750-762`, `app/ponto/portas/celula.py:329-354`
- Criar sucessor ou salvar somente seu posto não dispara regeneração de vigência e âncora. É necessária chamada explícita. `app/escala/signals.py:54-59`, `app/escala/signals.py:111-116`
- Reutilizar `regenerar_futuras_do_cadastro` e a porta `regenerar_celulas_vinculo`, com alcance de cada trecho. A primeira alcança futuras existentes, a segunda também cria ausentes. `app/ponto/services/cadastro_futuro.py:23-67`, `app/ponto/portas/celula.py:363-383`
- Célula gerada reescrita conserva denúncia da mudança e perde julgamento automático futuro. Decisão humana permanece. `app/ponto/portas/celula.py:371-383`, `app/ponto/portas/celula.py:1981-2035`
- Célula editada exige reapontar geradora e `dna.vinculo_id`, preservando conteúdo, data, autoria e PK. Hoje a regeneração pula editadas. `app/ponto/portas/celula.py:371-383`, `app/ponto/management/commands/gerar_celulas.py:104-113`
- `editar_dia` reconstruiria a edição e prejudicaria a reversão de permutas. `app/ponto/portas/celula.py:784-812`, `app/ponto/portas/celula.py:1229-1259`
- Folga manual já tem porta de migração por pessoa e dia. O signal engole falhas e pode encontrar a geradora anterior inválida. Executar explicitamente após acertar as referências, limitado ao corte. `app/escala/signals.py:189-211`, `app/escala/folgas.py:712-770`
- Calendário copiado não transporta sozinho sua foto de `FolgaDia`. Sincronizar foto futura, preservando manuais. `app/escala/folgas.py:322-335`, `app/escala/folgas.py:833-900`
- Plano de Folgas já separa vínculos e suas vigências no mês. `app/escala/views_plano_folgas.py:74-126`
- **Achado de fase:** copiar a âncora preserva a paridade 12x36 sem foto. Havendo foto mensal, a folga mais próxima pode prevalecer, inclusive uma anterior ao corte. `app/escala/models.py:1544-1597`, `app/escala/models.py:1610-1637`
- **Achado de lavra:** trocar posto no mesmo PK futuro pode manter o DNA igual e deixar julgamento automático antigo. `app/ponto/management/commands/gerar_celulas.py:104-113`, `app/ponto/portas/celula.py:371-383`

## 5. Censo dos leitores

`ativa` é BooleanField gravado. A autoridade diária aceita vínculo encerrado com fim inclusivo. Geradora fora da vigência devolve ausência de vínculo. `app/escala/models.py:1127-1133`, `app/escala/alimentacao.py:221-306`

| Leitor | Resposta na noite da troca |
|---|---|
| Feriado | A pelo vínculo do dia. `app/core/feriados.py:124-166` |
| Precedência | A pelo dia. `app/ponto/precedencia.py:417`, `:498` |
| Gaveta do posto | Ficha em B, escala do dia em A. `app/colaboradores/services/gaveta_posto.py:28-50` |
| Supervisão operacional | Agrupa pela ficha B e escolhe vínculo ativo futuro. `app/core/services/painel_op.py:98-103`, `:133-147`, `:254-255` |
| Semana do posto | Pode mostrar os mesmos dias em A e B. Seleciona quem cobriu algum dia da semana, depois percorre todos. `app/escala/services/semana_do_posto.py:59-79`, `:136-168` |
| Escopo do supervisor | Pessoa deixa o escopo A pela ficha, embora seu vínculo diário ainda seja A. `app/escala/escopo.py:8-15`, `app/colaboradores/mixins.py:248-265` |
| Geocerca | Ficha ou posto efetivo da batida do turno aberto. `app/ponto/services/geofence.py:209-258` |
| Folha | Cálculo por vínculo e período. `app/ponto/services/fechamento.py:238-285`, `app/folha/portas_retencao.py:310-400` |
| CCT | Regra do vínculo. `app/core/regua_cct.py:378-390` |
| Resolver | Apresentação e responsável pelo posto da ficha, escala pela data. `app/chamados/services/resolver.py:60-61`, `:293-297`, `app/chamados/views_resolver.py:576` |
| Chat | Feriado diário correto. Busca de plano por ativo seco. `app/api/views_mensageria.py:988-1005`, `:1235-1247` |
| Aplicativo | Escala ativa futura escolhida cedo e posto da ficha. `app/api/views.py:330-372`, `:906-965`, `app/api/views_core.py:311-353` |
| Ficha individual | Ativo futuro apresentado cedo. `app/colaboradores/services/drawer.py:28-38` |
| Vincular | Ativo futuro aparece imediatamente, com início amanhã. `app/colaboradores/views.py:74`, `:332-358` |
| Relatório frota | Vínculo do dia, fallback ficha. `app/relatorios/dia_da_frota.py:37-61` |
| Furos | Ativo sem fim, podendo excluir sucessor finito. `app/relatorios/furos.py:70-112` |
| Pendências e relatórios | Ativo seco. `app/relatorios/pendencias.py:68-78`, `app/relatorios/views.py:889`, `:914`, `:1383-1401` |
| Espelho e lista DP | Resumo pelo ativo, que pode ser futuro. `app/ponto/services/espelho.py:45-51`, `:212-244`, `app/ponto/worklist.py:51-74` |
| Uniformes | Posto do vínculo diário. `app/colaboradores/services/uniformes.py:49-58` |
| Cadastro x Realidade | Vigência do dia. `app/escala/services/cadastro_realidade.py:914-936` |

Não há buraco obrigatório entre 28 e 29 pela juíza. O problema comprovado é antecipação de B ou exclusão de vínculo finito nos leitores de ativo seco. Exaustividade desse censo [nao verificado].

## 6. Quem bateu e turno noturno

- A jornada que entra dia 28 e sai dia 29 pertence ao dia 28, inclusive sua escala. `app/ponto/turnos.py:3213-3257`, `app/escala/servico_jornada.py:15-49`
- A batida guarda template e pode guardar posto efetivo. Quando este é nulo, `posto_para_calculo` usa a ficha atual. Portanto uma batida antiga pode passar a indicar B. `app/ponto/models.py:34`, `:94-105`
- O turno e o feriado da jornada podem continuar em A enquanto a geocerca responde B. `app/ponto/services/geofence.py:209-258`, `app/core/feriados.py:124-166`

## 7. Bordas do aval

| Borda | Já existe e falta |
|---|---|
| (a) Fim herdado | Campo e validação existem. Copiador esquece o fim. `app/colaboradores/services/vinculo.py:646-675`, `:1218-1224` |
| (b) Futuro | Unicidade pessoa/início existe. Falta mudar posto no mesmo PK, sem absorver o futuro. `app/escala/models.py:1271`, `app/colaboradores/services/vinculo.py:285-294` |
| Dois futuros | Proposta: conservar os dois intervalos e mudar ambos. Limitar o sucessor novo à véspera do primeiro. `app/escala/alimentacao.py:235-245`, x_1_aval.txt:6 |
| Aberto mais futuro | Limitar por menor fim entre o declarado e a véspera do futuro. `app/colaboradores/services/vinculo.py:646-675`, x_1_aval.txt:6 |
| Duas trocas no dia | Reusar PK iniciado amanhã. `app/escala/models.py:1271`, x_1_aval.txt:6 |
| Voltar a A no dia | Reusar o mesmo sucessor, preservando fim e referências. O desfazer do sistema apaga o sucessor e reabre sem fim. `app/colaboradores/services/vinculo.py:1233-1248` |
| (c) Humana | Regeneração preserva editada. Falta reapontá-la e garantir migração da folga. `app/ponto/portas/celula.py:371-383`, `app/escala/folgas.py:712-770` |
| (d) Atomicidade | Há atomic nas portas. Falta incluir vínculo, células, folgas e trilha estrita. `app/colaboradores/views.py:443`, `:832`, `:1692` |
| (e) Sem vínculo | Ficha somente, como hoje. `app/colaboradores/services/aviso_posto.py:12-24` |
| (f) Retirada | Manter comportamento e aviso. `app/colaboradores/views.py:864-893` |
| (g) Relógio | Trocar os três `date.today()` do histórico pelo dia local capturado. `app/colaboradores/views.py:852`, `:887`, `:1703` |

## 8. Travas e vetos

- Lotação mínima e máxima estão sem efeito. `app/core/contratos_estruturais.py:340`, `app/colaboradores/views.py:968-969`
- Veto específico por posto lotado ou praça diferente [nao verificado]. O julgamento existente recusa ausência de posto, desligado, início abaixo do piso e âncora inválida. `app/colaboradores/services/vinculo.py:96-171`
- Empresa diferente é aceita nas portas atuais. Transferir muda empresa, as demais preservam. `app/colaboradores/views.py:439-446`, `:850`, `:1694`
- Banco impede mesma data de início e fim anterior ao início. Interseções continuam possíveis. `app/escala/models.py:1271`, `:1286-1310`
- A tranca genérica de cadastro saiu na O44. Há proteção de célula por TXT, holerite, tranca e GUARDA_COMPETENCIA. `app/colaboradores/services/vinculo.py:65-88`, `app/ponto/services/fechamento.py:2048-2096`
- Recusa atual do vínculo pode devolver sucesso parcial acompanhado de aviso. Para o aval novo, falha em trecho exigido precisa desfazer o ato inteiro. `app/colaboradores/services/vinculo.py:374-375`, x_1_aval.txt:6.
- Vincular mostra erro, gaveta retorna 409 com “Nada foi gravado”, transferir captura apenas a recusa de desligado. Ampliar tratamento para a recusa da operação nova. `app/colaboradores/views.py:447-471`, `:802-806`, `:1708-1712`

## 9. Concorrência e commit [nao verificado]

Ordem proposta dentro do atomic:

1. Travar empresa(s) em ordem crescente pela porta de entrega, quando exigida pelo ato. `app/folha/export.py:662-681`
2. Travar colaboradores pela ordem global, reler ficha e verificar permissão e situação. `app/chamados/models.py:3264-3274`, `app/colaboradores/services/colaborador.py:72-91`
3. Travar vínculos em PK crescente e depois células por colaborador/data. `app/colaboradores/services/vinculo.py:1123-1133`, `app/ponto/services/cadastro_futuro.py:11-33`
4. Acertar vigências, geradoras, folgas e fotos dentro da transação. A sequência deve respeitar a autoridade diária. `app/escala/alimentacao.py:289-306`, `app/escala/folgas.py:721-754`

Após commit seguem reconciliação de chamados, faltas espúrias e mensal. O save também dispara invalidação do previsto, revalidação de disputa, materialização de turnos e tentativa de mover folgas. `app/ponto/portas/celula.py:639-656`, `app/ponto/services/fechamento.py:2433-2435`, `app/escala/signals.py:137-211`, `app/ponto/signals.py:65-86`

## 10. Registro

- Vincular registra mudança de posto, antes/depois e autor. Gaveta e transferir registram evento de vínculo com motivo e observação. `app/colaboradores/views.py:441-446`, `:851-857`, `:1696-1707`
- `registrar_mudanca` aceita data do ato, vigência do efeito, autor e motivo. `app/colaboradores/services/historico_vinculo.py:7-27`
- O molde só registra alteração da chave quando ela difere da herdada. O executor automático registra o histórico da escala. `app/colaboradores/services/vinculo.py:1192-1207`, `app/escala/services/escala_auto_executor.py:109-113`
- **Achado:** `registrar_log` engole falhas. Para garantir registro obrigatório no mesmo atomic, existe `evento(..., estrito=True)`. `app/core/auditoria.py:17-27`, `app/core/observ.py:94-110`
- A nova trilha deve guardar fechamento, criação ou alteração futura, posto antes/depois, autor, motivo e início do efeito. L-007. `app/docs/LEIS.md:65`

## 11. A frase e as telas

- Hoje nasce em `aviso_posto`: “Para escala e feriado, o vínculo de hoje segue no posto…”. `app/colaboradores/services/aviso_posto.py:4-24`
- Vincular devolve toast HTMX ou confirmação normal. Gaveta devolve aviso nominal. Transferir acrescenta aviso à confirmação. `app/colaboradores/views.py:486-491`, `:860-861`, `:1714-1718`
- Frase proposta para as três: **“Posto alterado. A escala permanece em A até 28/12 e passa a B em 29/12.”** x_1_aval.txt:5-7.
- Sem vínculo, confirmação simples. Retirada, aviso antigo. A gaveta pode mostrar ficha B e escala A naquele dia. `app/colaboradores/services/aviso_posto.py:12-24`, `app/colaboradores/services/gaveta_posto.py:43-50`

## 12. RED e fábricas

- `test_vincular_htmx_desenha_posto_b_e_avisa_que_o_dia_segue_em_a`, `test_vincular_sem_htmx_acrescenta_aviso_na_mesma_confirmacao`, `test_vinculo_futuro_em_b_nao_toma_o_dia_da_celula_gerada_por_a`. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73-92`
- `test_adicionar_pelo_posto_avisa_no_fragmento_do_fetch`, `test_transferir_acrescenta_aviso_e_preserva_a_troca_de_empresa`, `test_as_quatro_portas_leem_a_data_local_uma_vez_e_o_vinculo_antes_da_gravacao`. Mesmo arquivo, linhas 139, 162, 173.
- `test_so_o_posto_do_cadastro_muda`, `test_o_aviso_da_escala_diz_o_nome_de_cada_pessoa`. `app/colaboradores/tests/test_gaveta_do_posto.py:211-234`
- Fábricas `_vinculo`, `_post`, `_gravado` e `Gaveta.escalar`, `por`, `tirar`. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:29-71`, `app/colaboradores/tests/test_gaveta_do_posto.py:30-68`
- Navegador reutilizável: `SmokeGavetaDoPostoTest` e `_FixturePainel`. `app/core/tests/test_smoke_gaveta_do_posto.py:188-256`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:65-106`, `:375-438`
- Transferência usa formulário real em `app/templates/colaboradores/editar.html:213-225`. Fábrica específica de navegador [nao verificado].
- Preservar o selo da transferência às 20h e o teste da saída noturna da jornada anterior. `app/chamados/tests/test_jv1_volta4_posto_do_dia.py:111-138`, `app/escala/tests/test_dia_batida_c1.py:155-180`

## 13. Arquivos e teto

| Produto necessário | Estimativa de linhas [nao verificado] |
|---|---:|
| `app/colaboradores/services/vinculo.py:1210` | 45–60 |
| `app/colaboradores/views.py:409`, `:810`, `:1669` | 20–30 |
| `app/ponto/portas/celula.py:693` | 12–18 |
| `app/escala/folgas.py:712`, `app/escala/signals.py:190` | 20–35 |
| Supervisão e semana, `app/core/services/painel_op.py:98`, `app/escala/services/semana_do_posto.py:136` | 25–40 |

Estimativa total de 122–183 linhas de produto e 230–310 de teste [nao verificado]. **O teto de 130/280 está em risco.** [nao verificado]

Retirar primeiro refatorações da UI, testes duplicados, correções de leitores estranhos ao caso de origem e qualquer desenho da lista dos 71. Preservar as bordas e as três provas de navegador. Se exceder, devolver conforme o teto. x_1_aval.txt:10,14-17. [nao verificado]

## 14. Matriz vermelha

A e B representam postos de cidades diferentes. F(A) e F(B) representam os feriados declarados para cada lugar.

| Caso | Antes | Depois exigido |
|---|---|---|
| 28/12, três portas | A/A/F(A) | A/A/F(A) |
| 29/12, três portas | A/A/F(A) | B/B/F(B) |
| 30/12, folga 12x36 | A/folga/F(A) | B/mesma folga/F(B) |
| Fim em 31/12 | A até 31 | B de 29 a 31 |
| Futuro em 29/12 | PK futuro A | Mesmo PK B |
| Futuro em 01/01 | A aberto, futuro A | B de 29 a 31, futuro B |
| Dois futuros | Dois trechos A | Dois trechos B, limites preservados |
| A→B→C em 28/12 | A | Um sucessor C |
| A→B→A em 28/12 | A | Um sucessor A |
| Editada em 29/12 | Geradora A | Geradora B, conteúdo igual |
| Folga manual/permuta | Registro A | Registro preservado em B |
| Recusa intermediária | Cadastro A | Tudo permanece A |
| Sem vínculo | Sem escala | Ficha B, sem escala |
| Retirada | Vínculo A | Vínculo A, ficha vazia |
| Batida dia 28 | A | A |
| Noite 28–29 | Jornada A | Jornada A |
| Administrativo weekday | Chave False | Chave False, feriado de B |
| Virada do relógio | Histórico pode divergir | Único dia local |

Fontes da matriz: x_1_aval.txt:4-10, `app/escala/alimentacao.py:221-306`, `app/escala/models.py:1646-1676`, `app/ponto/portas/celula.py:371-383`, `app/ponto/turnos.py:3213-3257`. Resultados depois ainda [nao verificado].

## 15. Quinze decisões para o construtor

| Decisão | Encaminhamento |
|---|---|
| T-1 | Função irmã na porta de vínculo. `app/colaboradores/services/vinculo.py:1210` |
| T-2 | Receber `inicio` e `hoje` separados. `app/colaboradores/services/vinculo.py:683` |
| T-3 | Usar a juíza existente para coberturas. `app/escala/alimentacao.py:221` |
| T-4 | Fechar na véspera e herdar o fim. `app/colaboradores/services/vinculo.py:678` |
| T-5 | Manter PK de cada futuro declarado. `app/escala/models.py:1271` |
| T-6 | Conservar tipo, âncora e calendário. `app/colaboradores/services/vinculo.py:1220` |
| T-7 | Chave pelo juiz existente, sujeita à pergunta 1. `app/colaboradores/services/feriado_do_posto.py:194` |
| T-8 | Reapontar editadas pela porta da célula. `app/ponto/portas/celula.py:693` |
| T-9 | Migrar folgas estritamente no alcance autorizado. `app/escala/folgas.py:757` |
| T-10 | Conferir fase também pela foto mensal. `app/escala/models.py:1610` |
| T-11 | Regenerar por trecho, explicitamente. `app/ponto/services/cadastro_futuro.py:37` |
| T-12 | Respeitar ordem de travas e revalidar sob trava. `app/chamados/models.py:3264` |
| T-13 | Gravar trilha estrita com autor e efeito. `app/core/observ.py:94` |
| T-14 | Manter retirada e caso sem vínculo. `app/colaboradores/views.py:893` |
| T-15 | Corrigir leitores necessários à supervisão diária pela autoridade existente. `app/escala/services/semana_do_posto.py:136` |

## 16. Encaixe dos 71

A mesma função recebe a data de efeito explicitamente. Nas três portas será amanhã. Na etapa autorizada da lista poderá ser desde 21/12/2026, observadas primeira batida e vigência. Par

[truncado em 20000 de 22605 caracteres]

## 30/12 22:21 · sessao 3936adc0b19d · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: verde | proximo: conferir os dois lancadores e pousar em anotacao | onde: bin/selos_pouso.py:78

**1. MESMA CLASSE? Sim.**

- x_1: “O wrapper executa o juiz do HEAD anterior”, deixando a primeira subida sem cobrança. (x_1_leitura_1.md:20)
- x_2: “Primeira subida usa o juiz do HEAD antigo, sem cobrança”. (x_2_leitura_2.md:5)
- A queda de nove para seis bloqueios conserva o gatilho por classe. (CLAUDE.md:223-228)

**2. Julgamento dos seis bloqueios**

- **B1 — Morde agora.** O primeiro merge usa o juiz antigo, que ainda não cobra recibo. Limite existente. Segura enquanto o lançador novo não fizer a cobrança antes do primeiro merge. (bin/hooks.sh:87-90)
- **B2 — Morde agora em parte.** Sem `--pouso`, não há recibo. O mínimo de 140 somente prejudicará dispensas futuras. Segura enquanto a integração dos lançadores estiver incompleta. (bin/suite_impacto_host.sh:479, x_8_lancador_do_pouso_de_hoje.sh:28)
- **B3 — Morde agora.** Documento vigiado pode ficar vermelho. Num merge exclusivamente documental, `cobra` responde `Merge so de documento`, rc 0. O hook prossegue aos demais juízes. A exceção documental já existe e foi preservada pela decisão R-5. (bin/selos_pouso.py:108-109, bin/commit_msg.sh:57-63, x_6_pedido_da_volta.md:41)
- B3 também permite documentos vigiados diferentes dos certificados junto de outros arquivos. Responde `Recibo verde` se o restante conferir. O lançador anterior já compara árvores desconsiderando `app/docs/`. Limite existente. Não segura esta subida. (bin/selos_pouso.py:108-113, x_8_lancador_do_pouso_de_hoje.sh:19,92)
- **B4 — Morde agora na prova dos elos.** Elo inferior muda uma dependência, superior restaura, bateria inteira verde no topo. Ao cobrar o inferior, `cobra` aceita a árvore registrada entre os elos e responde `Recibo verde`, rc 0. Vermelho efetivo no inferior [nao verificado]. (bin/selos_pouso.py:48-49,111-113)
- A bateria única do topo já existe. A dispensa acrescentaria outro risco. O pedido da volta colocou expressamente esse caso na lista. Não segura esta subida. (x_7_lancador_da_bateria_de_hoje.sh:1-2, x_6_pedido_da_volta.md:45)
- **B5 — Morde agora após existir recibo anterior.** Recibo verde válido, nova tentativa falha ao gravar, bateria devolve 71. O lançador recusa. A cobrança isolada ainda pode responder `Recibo verde`, rc 0, pelo recibo anterior. (bin/suite_impacto_host.sh:495-503, bin/selos_pouso.py:110-113)
- A guarda anterior dependia do lançador. Conservada a cobrança do resultado da tentativa corrente, não há regressão demonstrada. Não segura esta subida. (x_8_lancador_do_pouso_de_hoje.sh:26-28)
- **B7 — Só prejudica a execução quando ligar a dispensa.** Impressão incompleta pode produzir escolha errada, mas `anota: true` obriga a execução. Não segura esta subida. (bin/selos_pouso.py:27-37,78)

**3. Decisão pela lei viva**

- ENTRADA-DE-OBRA (2). Impacto declarado de zero colaboradores, zero minutos de folha e nenhuma competência. Dias medidos pela função real [nao verificado]. (x_3_aval.txt:3, CLAUDE.md:263-270)
- MENOS-E-MAIS. Aproveitar os lançadores existentes e conservar os 149 selos obrigatórios atende à primeira subida sem ampliar o mecanismo. (CLAUDE.md:179-183, bin/selos_pouso.py:78, x_2_leitura_2.md:51-52)
- **DECIDIDO PELA LEI 7b, opção (a) | contestável.** Pousar após fechar B1 e B2 nos lançadores. Os demais achados ficam registrados nas condições da dispensa. (CLAUDE.md:166-174)
- Teto de 200/200 em ambas as contas. Conservar a segunda volta disponível. Contagem independente do diff [nao verificado]. (x_2_leitura_2.md:66-67)
- A sessão informa 14/14 defeitos plantados e nove selos vizinhos verdes. Bateria integral e aprovação final [nao verificado]. (x_3_aval.txt:19,22)

**4. Comandos obrigatórios nos lançadores**

- Bateria: `rodada_exclusiva "$D" "$W" timeout -k 60 7200 bash "$W/bin/volta_intermediaria.sh" --somente-host "$W" --pouso` (bin/volta_intermediaria.sh:30-33).
- Preservar o rc real, a conferência da cópia e exigir `grep -aEx 'SELOS POUSO: rodados 149, dispensados 0, dispensaria [0-9]+, soma 149' "$D/volta.out"` para certificar o verde da tentativa corrente. (bin/suite_impacto_host.sh:501-504)
- Pouso: conservar rc 0, SHA certificado e censo. Ler `SELOS POUSO` no lugar do mínimo de 140. (x_8_lancador_do_pouso_de_hoje.sh:27-28) [nao verificado]
- Antes do primeiro merge: `python3 -IB "$W/bin/selos_pouso.py" cobra --casa "$CASA" --arvore "$TX" || fim "rc=2 recibo recusado"` (bin/selos_pouso.py:104-125).
- Lançadores novos efetivamente escritos e conferidos [nao verificado].

**5. BACKLOG — condições para ligar a dispensa**

- Cumprir dois comboios de anotação para os 53 selos e cinco para os oito, mantendo obrigatórios os que ficarem vermelhos quando seriam dispensados. (x_4_respostas.txt:7)
- B3: exigir nova prova quando documento vigiado mudar depois da bateria. (bin/selos_pouso.py:108-111)
- B4: certificar dependências e selos de cada elo, inclusive mudanças desfeitas no topo. (bin/selos_pouso.py:48-49,111)
- B5: invalidar a prova anterior na abertura de nova tentativa. (bin/selos_pouso.py:101-113)
- B6: conferir o tipo regular das entradas de selos na árvore. (bin/selos_pouso.py:38-40)
- B7: fechar dependências transitivas e ambientais antes de habilitar cada registro. (bin/selos_pouso.py:27-37, bin/tests/test_pista_admissao.sh:247-275)

PERGUNTAS DE LEI: 0

## 30/12 22:20 · sessao ef0a5676829c · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/ponto/tests/test_o280_bateria_da_lei.py:6616

**Cura entregue na cópia**, nos três arquivos autorizados.

| Decisão | Alteração | Referência |
|---|---|---|
| C-1 | Recuperação da parte fechada pelos pares do próprio bloco. | `app/ponto/calculador/pausa_janela.py:86` |
| C-2 | Retirada da guarda de indenizável sem trilha. | `app/ponto/calculador/pausa_janela.py:76` |
| C-3 | Laço único na ordem diurno, restante da base, entrada e saída. | `app/ponto/calculador/pausa_janela.py:118` |
| C-4 | Bloqueio da folga incerta com pendência explícita. | `app/ponto/calculador/pausa_janela.py:56` e `:67` |
| C-5 | As quatro pendências impedem a pausa presumida também sem célula. | `app/ponto/calculador/pausa_janela.py:77` |
| C-6 | Import movido para o topo. | `app/ponto/calculador/dia_e_pares.py:10` |
| C-7 | Consulta isolada em `atomic()`, com captura externa. | `app/ponto/calculador/dia_e_pares.py:87` |

### Teto

Medido contra `07dd177e2a` com `git diff --numstat`.

| Produto | Linhas |
|---|---:|
| `pausa_janela.py` | 127 |
| `dia_e_pares.py` | 21 |
| `diff_calculador.py` | 2 |
| **Total** | **150/150** |

| Testes | Linhas | [nao verificado]
|---|---:|
| `test_o280_bateria_da_lei.py` | 130 |
| Demais três selos da fatia | 10 |
| **Total** | **140/140** |

Na bateria, reuni as conferências de totais, minutos por bloco, pausa recortada, teto, consulta indisponível, troca de vínculo, origem, recusa e folga. As cinco conferências pedidas estão presentes em `app/ponto/tests/test_o280_bateria_da_lei.py:6732` e `:6735`.

### Oito defeitos a plantar

As quedas abaixo são esperadas por leitura. Execução e certificação [nao verificado].

| # | Trecho literal → troca | Caso que deve cair |
|---|---|---|
| 1 | `s = max(...)` → `s = None`, em `pausa_janela.py:88` | 24, parte fechada e contraexemplo dos dois blocos. Bateria `:6668` e `:6669`. |
| 2 | `or trabalho is False or` → `or trabalho is False or getattr(te, 'intervalo_indenizavel', False) or`, em `pausa_janela.py:76` | 13, marca sem trilha, 241 em vez de 181. Bateria `:6641`. |
| 3 | `noturnas_do_dia((p[:2] for p in r.trabalho_base), prorrogacao_pos5h=False, hora_reduzida_afastada=True)[0]` → `0`, em `pausa_janela.py:121` | 13, diurno primeiro e sem prorrogação. Bateria `:6642` e `:6643`. |
| 4 | `ativa and trabalho is False and decisao` → `ativa and trabalho is False and certa is not False and decisao`, em `pausa_janela.py:67` | 22, folga incerta, base 240 em vez de zero. Bateria `:6662`. |
| 5 | `any(p[0] == dia and p[1] in ('saida orfa', 'aberto', 'marca sem par', 'ata recusada ou duvida') for p in julgado.pendencias)` → `False`, em `pausa_janela.py:77` | 28, quatro variantes sem célula, 181 em vez de 241. Bateria `:6673`. |
| 6 | Remover `with transaction.atomic():` e desindentar seu corpo, em `dia_e_pares.py:87` | Carga de uma e trinta pessoas, cinco consultas em vez de sete. Bateria `:6609`. |
| 7 | `('diurno', 'minutos_base', 'fora_entrada', 'fora_saida')` → `('diurno', 'fora_entrada', 'minutos_base', 'fora_saida')`, em `pausa_janela.py:118` | 13, resto da base. Bateria `:6644`. |
| 8 | Na mesma tupla, trocar as posições de `'fora_entrada'` e `'fora_saida'`. | 13, entrada antes da saída. Bateria `:6645` e `:6734`. |

Os defeitos 7 e 8 conferem a preservação da ordem durante a refatoração do laço.

**Conta de consultas:** cinco leituras em lote, um `SAVEPOINT` e um `RELEASE`, total esperado de sete para uma ou trinta pessoas. `app/ponto/tests/test_o280_bateria_da_lei.py:6609`.

**Prova pendente:** RED, morte dos mutantes, suíte e identidade dos valores pagos [nao verificado]. Nenhuma execução de teste ou compilador nesta volta. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 30/12 22:19 · sessao aa1075e9bad9 · - · - · origem=Ronald (tmux)

- O fechamento por `fechar_vigencia` desativa o vínculo e regenera geradas futuras a partir do fim alterado. Sem sucessor, fica geradora nula, sem marcos e sem trabalho. `app/colaboradores/services/vinculo.py:738-762`, `app/ponto/portas/celula.py:329-354`.
- Criar vínculo ou salvar exclusivamente seu posto não dispara regeneração de vigência/âncora. Dispara invalidação de previsto, núcleo de turnos, eventual revalidação de disputa e aviso Resolver. Criação também tenta migrar folgas. `app/escala/signals.py:54-59,111-116,137-211`, `app/ponto/signals.py:65-86`, `app/chamados/signals.py:421-474`.
- Chamar explicitamente `regenerar_futuras_do_cadastro(..., desde=inicio, substitui_dono=True)` para alcançar todas as existentes futuras. Para criar ausentes, o molde ESCALA-AUTO usa `regenerar_celulas_vinculo` até o horizonte autorizado. Cron cria ausentes, preserva editadas e vigia futuras existentes. `app/ponto/services/cadastro_futuro.py:23-67`, `app/escala/services/escala_auto_executor.py:101-113`, `app/ponto/portas/celula.py:1683-1716`.
- Editada exige operação nova dentro da porta de célula, preservando PK, conteúdo e autoria, alterando geradora e `dna.vinculo_id`. `editar_dia` reconstrói DNA e autoria. Sua trilha invalida a permuta já aplicada. `app/ponto/portas/celula.py:783-812,1229-1241`, `app/ponto/management/commands/gerar_celulas.py:104-113`.
- Folga manual migra pelo juiz da data. O sinal atual pode calar se geradora fora da vigência, ou reparar dias alheios ao corte. Necessário alcance explícito e recusa propagada. Depois de migrar manuais, materializar foto do calendário novo e regenerar. `app/escala/alimentacao.py:289-306`, `app/escala/folgas.py:712-770,833-900,322-336`.
- A fase 12x36 sem foto utiliza âncora individual e módulo 2. Foto de folgas do mês vence âncora pela folga mais próxima, inclusive anterior ao corte. Preservar fase quando só resta foto anterior exige decisão explícita de como transportar a referência sem fabricar folga ou âncora. `app/escala/models.py:1544-1568,1610-1637`.
- Plano de Folgas mostra vínculos vigentes no mês, separados por posto e com dias fora da cobertura indisponíveis. `app/escala/views_plano_folgas.py:74-126`.
- Futura regenerada perde julgamento automático e preserva decisão humana, com trilha obrigatória. Alteração de posto no vínculo futuro pode manter DNA igual e não disparar essa limpeza. `app/ponto/portas/celula.py:371-383,1981-2035`.
- Ordem de travas recomendada, Empresa pela porta de entrega, colaborador pela ordem global, vínculos em PK crescente, células por pessoa/data. `app/folha/export.py:662-681`, `app/chamados/models.py:3264-3274`, `app/escala/views_plano_folgas.py:132-141`, `app/colaboradores/services/vinculo.py:1123-1133`, `app/ponto/services/cadastro_futuro.py:30-33`.
- Rejunção, falta espúria e mensal rodam após commit. `app/ponto/portas/celula.py:639-656`, `app/ponto/services/fechamento.py:2430-2438`.
- Tranca de competência deixou de vetar genericamente a edição cadastral O44. Regeneração, porém, pula dia exportado ou com holerite publicado. O executor atual exibe recusa parcial. O novo ato precisa propagar recusa para satisfazer atomicidade do aval. `app/colaboradores/services/vinculo.py:65-88,374-375`, `app/ponto/management/commands/gerar_celulas.py:160-189`.
- Lotação mínima/máxima sem efeito, aviso CCT é conselho. `app/colaboradores/views.py:968-969`, `app/colaboradores/services/vinculo.py:91-93`.
- Testes de apoio em `app/escala/tests/test_folga_segue_a_pessoa.py:64,115,124`, `app/ponto/tests/test_cadastro_futuro_c4.py:60,73,108`, `app/ponto/tests/test_cadastro_futuro_c5.py:154,221,232`, `app/escala/tests/test_escala_auto_executor.py:66,86,117`, `app/ponto/tests/test_cadastro_futuro_c5e.py:82`.

Teto exato [nao verificado]. Nenhum arquivo gravado, suíte não executada. [nao verificado]

## 30/12 22:19 · sessao 75cb52d40d42 · UNIFORMES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/colaboradores/tests/test_uniformes_pessoa.py:51

As 12 decisões estão construídas na cópia, dentro do teto. A verificação de comportamento permanece pendente [nao verificado].

## Decisões

| Decisão | Implementação |
|---|---|
| U-1 | Escritor único, titular pela sessão e trava da pessoa. `app/colaboradores/services/uniformes.py:46` |
| U-2 | Três campos novos e migration aditiva reversível. `app/colaboradores/models.py:1192`, `app/colaboradores/migrations/0067_uniformes_pessoa.py:4` |
| U-3 | Motivos pessoais, tamanho, repetição e última entrega. `app/colaboradores/services/uniformes.py:74`, `:253` |
| U-4 | Foto posterior à gravação, validação, nome aleatório, limpeza e redução no celular. `app/colaboradores/services/uniformes.py:108`, `app/templates/colaboradores/uniformes/meus.html:91` |
| U-5 | Porta própria autorizada e bloqueio normalizado da porta geral. `app/colaboradores/views_uniformes.py:229`, `app/core/media_protegida.py:11` |
| U-6 | Recebi com trava, confirmação e trilha de auditoria. `app/colaboradores/services/uniformes.py:142` |
| U-7 | Diversos, Uniforme e contador compartilhado. `app/api/painel_do_app.py:54`, `app/core/views.py:261` |
| U-8 | Página única nas duas cascas, formulário, histórico e tratamento de internet indisponível. `app/templates/colaboradores/uniformes/meus.html:1` |
| U-9 | Foto, confirmação na gaveta e publicação do motivo novo. `app/templates/colaboradores/uniformes/_gaveta.html:5`, `:23` |
| U-10 | Processo após commit, FCM e PWA, com registro de falha. `app/colaboradores/services/uniformes.py:133`, `:169`, `app/colaboradores/management/commands/avisar_uniforme.py:17` |
| U-11 | Foto incluída em MARCADOR. `bin/sombra_regras_pessoais.py:81` |
| U-12 | Endereços literais e campos condicionais nos templates em uso. `app/templates/core/dashboard_colaborador_v2.html:98`, `app/templates/colaboradores/uniformes/_gaveta.html:5` |

## Teto

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/colaboradores/models.py` | 3 | |
| `app/colaboradores/migrations/0067_uniformes_pessoa.py` | 15 | |
| `app/colaboradores/services/uniformes.py` | 137 | |
| `app/colaboradores/views_uniformes.py` | 51 | |
| `app/colaboradores/urls.py` | 2 | |
| `app/colaboradores/management/commands/avisar_uniforme.py` | 31 | |
| `app/api/painel_do_app.py` | 5 | |
| `app/core/views.py` | 4 | |
| `app/core/media_protegida.py` | 2 | |
| `app/templates/core/dashboard_colaborador_v2.html` | 6 | |
| `app/templates/colaboradores/uniformes/_gaveta.html` | 3 | |
| `app/templates/colaboradores/uniformes/meus.html` | 118 | |
| `bin/sombra_regras_pessoais.py` | 1 | |
| `app/colaboradores/tests/test_uniformes_pessoa.py` | | 252 |
| `app/colaboradores/tests/test_smoke_uniformes_pessoa.py` | | 84 |
| `app/api/tests/test_painel_do_app.py` | | 3 |
| `app/core/tests/test_casca_telas_colab.py` | | 1 |
| **Total** | **378/380** | **340/340** |

Contagem por `git diff --numstat` contra a base, somada às linhas dos cinco arquivos novos ainda não rastreados.

## Testes antigos alterados [nao verificado]

- `app/api/tests/test_painel_do_app.py:35`, `:43` — nome Diversos, ícone Uniforme e endereço.
- `app/core/tests/test_casca_telas_colab.py:19` — inclusão da nova página na enumeração das duas cascas.

## 12 defeitos a plantar

Os testes abaixo foram escritos para os respectivos mutantes. A morte efetiva de cada mutante permanece [nao verificado]. [nao verificado]

| Defeito a plantar | Caso que deve pegá-lo |
|---|---|
| 1. Aceitar a pessoa enviada no POST. | `test_uniformes_pessoa.py:51` |
| 2. Permitir Primeira entrega na porta pessoal. | `test_uniformes_pessoa.py:70` |
| 3. Remover o bloqueio normalizado da pasta de fotos. | `test_uniformes_pessoa.py:80` |
| 4. Remover a limpeza do arquivo parcial após falha do disco. | `test_uniformes_pessoa.py:97` |
| 5. Regravar a confirmação no segundo Recebi. | `test_uniformes_pessoa.py:118` |
| 6. Exibir o motivo de recusa antiga. | `test_uniformes_pessoa.py:137` |
| 7. Retirar o filtro de peças ativas. | `test_uniformes_pessoa.py:148` |
| 8. Disparar o aviso antes do commit. | `test_uniformes_pessoa.py:159` | [nao verificado]
| 9. Contar pedidos em Pedido no ícone. | `test_uniformes_pessoa.py:186` |
| 10. Retirar a trava do pedido em `_passar`. | `test_uniformes_pessoa.py:213` |
| 11. Retirar o `db_default` da foto na migration. | `test_uniformes_pessoa.py:231` |
| 12. Retirar a redução da foto a 1.600 px. | `test_smoke_uniformes_pessoa.py:49` |

## Pendências de verificação

- RED na base, mutantes, suíte, concorrência e migration real [nao verificado]. [nao verificado]
- Chromium a 375 px, tempos de `/api/me/` e evidências das telas [nao verificado].
- Câmera dentro do app 35 e entrega efetiva dos avisos no aparelho [nao verificado].

A conferência estática de sintaxe Python, pares de tags Django, limite de 40 linhas por teste e `git diff --check` passou. Nenhuma execução de suíte ou migration foi feita. [nao verificado]

## AVISO AO RONALD

Quando o Code liberar a fatia, abrir o app 35 e tocar em **Diversos → Uniforme → Camisa → Rasgou → G**, anexar uma foto e pedir. Na central, separar o pedido. No celular, confirmar com **Recebi** e conferir a identificação e o horário na gaveta. Repetir pela PWA. `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:49`

LEI-AKITA: origem=app/colaboradores/services/uniformes.py:74, testemunha=pedido e passos, RED=app/colaboradores/tests/test_uniformes_pessoa.py:51 e test_smoke_uniformes_pessoa.py:49, quem-mais-le=central, PDF, pílula, dois kernels e PWA, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 22:19 · sessao 3c73bbb714c2 · - · - · origem=Ronald (tmux)

Leitores do vínculo e suas bordas encaminhados ao construtor. A autoridade diária preserva o posto antigo até o fim inclusivo da vigência. Os leitores por `ativa=True` antecipam o vínculo novo, e a geocerca continua dependendo do posto cadastral nas batidas sem posto efetivo. A supervisão semanal também pode duplicar a pessoa entre postos após a transferência. `app/escala/alimentacao.py:221–306`, `app/ponto/models.py:94–105`, `app/escala/services/semana_do_posto.py:59–168`.

Nenhum arquivo alterado e nenhuma suíte executada. [nao verificado]

## 30/12 22:19 · sessao a1736f0dd104 · - · - · origem=Ronald (tmux)

Leitura concluída, sem escrita ou execução de suíte. [nao verificado]

- As três portas autorizadas estão em `app/colaboradores/views.py:409`, `:810` e `:1669`. A retirada em `:865` conserva o vínculo e o aviso. A terceira porta atualiza também a empresa (`:1694`).
- O relógio local já é lido nas quatro portas (`:428`, `:828`, `:877`, `:1688`), mas três históricos usam `date.today()` (`:852`, `:887`, `:1703`).
- Os testes contrários estão em `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73-199` e `app/colaboradores/tests/test_gaveta_do_posto.py:211-232`.
- A tela Vincular escolhe o vínculo por `ativa=True`, podendo mostrar amanhã antecipadamente (`app/colaboradores/views.py:74`, `:332`, `:474`). A gaveta do posto consulta a escala do dia e indica divergência de posto corretamente (`app/colaboradores/services/gaveta_posto.py:28-50`).
- O admin Django é somente leitura (`app/colaboradores/admin.py:72`, `app/core/admin.py:66-88`). A edição comum não recebe posto, embora o save inteiro possa sobrescrever valor concorrente (`app/colaboradores/views.py:1597-1635`, `app/colaboradores/services/colaborador.py:156-178`). Importação AEJ está descontinuada e integração externa com o banco permanece [nao verificado] (`app/ponto/views.py:58-75`).
- A lotação não constitui veto (`app/core/contratos_estruturais.py:340`), e a tranca não impede toque de cadastro (`app/colaboradores/services/vinculo.py:65-88`). As recusas reais devem preservar a atomicidade da ficha e da história (`app/colaboradores/views.py:443-471`, `:832-861`, `:1692-1712`).

## 30/12 22:18 · sessao d79fdc55fb33 · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: dossiê curto antes do construtor | onde: CLAUDE.md:193 [nao verificado]

1. Célula editada: o item (2c) autoriza trocar a referência. Preservar marcos, conteúdo humano e origem, pela porta única da célula, mantendo o DNA coerente (app/ponto/portas/celula.py:49; app/escala/tests/test_celula_dia.py:124).
2. Folga manual: já existe a regra de seguir a pessoa. Reaproveitar a porta existente, respeitando a data de corte (app/escala/folgas.py:699).
3. Atomicidade: o signal de folgas captura falhas. O item (2d) exige garantir que elas desfaçam o ato inteiro (app/escala/signals.py:206).
4. Vínculo nascido amanhã: regenerar as células futuras já materializadas. O molde completo está no executor (app/escala/services/escala_auto_executor.py:103).
5. Vínculo futuro: preservar início e fim, respeitar a unicidade por pessoa/data e evitar sobreposição (app/escala/models.py:1271; app/colaboradores/services/vinculo.py:678).
6. Troca repetida e vínculo futuro precisam considerar a marca de feriado do destino pelo juiz existente (app/colaboradores/services/feriado_do_posto.py:194).
7. Relógio único: corrigir os históricos que ainda usam `date.today()` (app/colaboradores/views.py:852; app/colaboradores/views.py:1703).
8. Os dois avais anteriores são compatíveis com a emenda e com a substituição expressa dos testes antigos no novo aval (app/docs/CORTES.md:2048; app/docs/CORTES.md:4127).
9. A lista dos 71 permanece sujeita ao `!`. Eventual regravação no pouso segue a regra vigente (CLAUDE.md:193; app/docs/CORTES.md:1478).
10. Registro do novo aval na cópia, composição individual dos 71 e impacto financeiro [nao verificado].

## 30/12 22:17 · sessao 8469f079ad27 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 6 | fila 5 | proximo: segunda volta e conferencia dos lancadores | onde: bin/selos_pouso.py:109

**1. Os nove pontos anteriores**

- B1 — **Aberto, bloqueia.** Primeira subida usa o juiz do HEAD antigo, sem cobrança. Exigir recibo no lançador antes do primeiro merge. `bin/hooks.sh:87-90`.
- B2 — **Fechado em parte, bloqueia.** `suite.sh` corrigido. Lançador antigo sem `--pouso` não gera recibo e mínimo de 140 verdes recusa dispensas legítimas. Integrar ocasião e cobrança. Correção dos lançadores externos [nao verificado]. `bin/suite.sh:269`, `bin/suite_impacto_host.sh:479`.
- B3 — **Fechado em parte, bloqueia.** Alterar `LEIS.md` deixando corte sem índice permite merge documental sem prova, mesmo com selo vermelho. Restringir a exceção aos documentos sem leitor. `bin/selos_pouso.py:109-111`, `bin/tests/test_leis_indice.sh:54-61`.
- B4 — **Aberto, bloqueia.** Elo inferior altera dependência e superior a restaura. A prova do topo não cobre o inferior. Considerar mudanças e selos de cada elo. `bin/selos_pouso.py:48-49,111-112`.
- B5 — **Fechado em parte, bloqueia.** A idade agora é cobrada. Nova tentativa cuja gravação falha deixa o verde anterior utilizável. Invalidar a tentativa anterior na abertura da nova. `bin/selos_pouso.py:101-113`, `bin/suite_impacto_host.sh:496-498`.
- B6 — **Fechado em parte, fila.** Conjunto exato e motivo com conteúdo corrigidos. Tipo Git das entradas ainda ignorado. Conferir arquivos regulares. `bin/selos_pouso.py:38-40`.
- B7 — **Fechado em parte, bloqueia.** Dependências explícitas ganham impressão. Código coberto somente por pasta ainda pode ganhar leitura externa sem envelhecer o registro. Além disso, `pista_admissao` lê `/proc` fora do mapa. Manter obrigatórios os registros sem dependências fechadas. `bin/selos_pouso.py:34`, `bin/selos_pouso.json:458-470`, `bin/tests/test_pista_admissao.sh:247-275`.
- B8 — **Fechado.** Vermelho em anotação sobrevive à troca da impressão. `bin/selos_pouso.py:68-69`.
- B9 — **Aberto, fila.** Conferente recebe base da obra empilhada. Passar o commit efetivamente implantado. `bin/volta_intermediaria.sh:71`.

**2. Decisões da volta**

- R-1 — Cumprida para arquivos explícitos. As 61 impressões conferem por cálculo estático. `bin/selos_pouso.py:27-37,95`, `bin/selos_pouso.json:3-758`.
- R-2 — Cumprida. `bin/selos_pouso.py:68-69`.
- R-3 — Cumprida. `bin/selos_pouso.py:40`.
- R-4 — Cumprida. `bin/selos_pouso.py:112`.
- R-5 — Implementada, com o bloqueio B3. `bin/selos_pouso.py:109`.
- R-6 — Cumprida. `bin/selos_pouso.py:6`, `bin/suite.sh:269`.
- R-7 — Cumprida. `bin/selos_pouso.json:416`.

**3. Impressão e dependências**

- Pasta válida terminada em `/` fica fora da impressão. Pasta onde se esperava arquivo, caminho ausente, ilegível ou atalho obriga o selo individual. `bin/selos_pouso.py:31-37,76-78`.
- Se a dependência desaparecer entre escolha e gravação, a bateria pode terminar sem certificação. `bin/selos_pouso.py:82,95`, `bin/suite_impacto_host.sh:498`.
- **Zero selos adicionais** obrigados por dependência inválida nesta cópia. São 11 registros com pastas válidas, zero dependências ilegíveis e zero impressões divergentes. `bin/selos_pouso.json:3-758`. Situação em produção [nao verificado].

**4. Vermelho em anotação**

Sim, fica obrigatório indefinidamente enquanto o recibo histórico existir, mesmo corrigida a causa. É a regra expressa do aval. `bin/selos_pouso.py:68-69`, `x_2_respostas.txt:7`.

**5. Validade e emergência**

- Até sete dias exatos, vale. Passado esse prazo, exige nova bateria certificada. A última inteira vencida também força execução integral. `bin/selos_pouso.py:58,112`.
- `git revert` comum segue sem essa cobrança, pois não possui `MERGE_HEAD`. Os demais juízes continuam aplicáveis. `bin/commit_msg.sh:25-36,52-60`.

**6. Documentos**

Somente diferenças sob `app/docs/` recebem passagem automática. `CLAUDE.md` e `.claude/` exigem recibo. Documentos vigiados também recebem a passagem automática, conforme B3. `bin/selos_pouso.py:108-111`.

**7. Comboio de três elos**

Com recibo verde, válido e contendo as três árvores, elo 1 = **0**, elo 2 = **0**, elo 3 = **0**. Com elo 1 no ar, elo 2 = **0**. `bin/selos_pouso.py:49,110-113`.

**8. Primeira bateria**

- A mudança em `PECAS` força a inteira nesta subida. A primeira bateria posterior também executará todos enquanto os 61 registros conservarem `anota: true`. `bin/selos_pouso.py:6,50,78`.
- Conferidos 61 registros, todos com `anota: true`. Logo, nenhum deles será dispensado pelo novo seletor. `bin/selos_pouso.json:26-758`.
- A pasta contém 149 selos. Plano vazio não certifica verde. `bin/suite_impacto_host.sh:414,498`. Execução integral efetiva [nao verificado].

**9. Seis defeitos silenciosos**

B1, B3, B4, B5, B7 e B9 acima contêm os seis casos e respectivas correções. As provas atuais não exercitam essas combinações. `bin/tests/test_hook_mensagem_em_toda_copia.sh:149-154`, `bin/tests/test_selos_pouso.sh:43,52,63,75-90`, `bin/tests/test_volta_intermediaria_rc.sh:145`.

Fila adicional aos B6 e B9:

- F1 — Custo e efeitos do isolamento individual [nao verificado]. `bin/suite_impacto_host.sh:471-493`.
- F2 — Exclusão isolada de Python pode pular o conferente. `bin/volta_intermediaria.sh:54-55,68`.
- F3 — Falha no preparo do MUNDO interrompe a bateria antes dos selos. `bin/suite_impacto_host.sh:424-430`.

**10. Tetos e entrega**

- Ferramenta e texto **200/200**. Teste **200/200**. Contagem dos acréscimos do patch inteiro fornecido. Diff Git independente [nao verificado]. [nao verificado]
- O patch fornecido respeita os arquivos permitidos. Bateria integral, certificação oficial, aprovação final e dois/cinco comboios de anotação [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 22:12 · sessao 45211b1bd07c · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e opus conferir o diff | onde: bin/selos_pouso.py:27

### Sete decisões entregues e defeitos a plantar

| Decisão | Cura | Mutante e caso que o pega |
|---|---|---|
| R-1 | Impressão compartilhada entre seletor e recibo, cobrindo as dependências executáveis. 61 impressões refeitas. `bin/selos_pouso.py:27,95` | Retirar as dependências da impressão. RED no segundo comboio. `bin/tests/test_selos_pouso.sh:61` |
| R-2 | Vermelho em anotação permanece obrigatório após mudar a impressão. `bin/selos_pouso.py:68` | Restaurar a comparação da impressão. RED em `bin/tests/test_selos_pouso.sh:90` |
| R-3 | Conjunto exato e motivo com conteúdo. `bin/selos_pouso.py:40` | Restaurar `<=` e retirar `strip()`. REDs em `bin/tests/test_selos_pouso.sh:72` |
| R-4 | Recibo válido por até sete dias, inclusive, recusando datas futuras. `bin/selos_pouso.py:112` | Retirar o limite de idade. RED aos 7,00001 dias. `bin/tests/test_selos_pouso.sh:52` |
| R-5 | Merge exclusivamente documental aceito sem recibo. `bin/selos_pouso.py:109` | Retirar a saída documental. RED em `bin/tests/test_selos_pouso.sh:43` |
| R-6 | Duas portas acrescentadas e ocasião de pouso encaminhada. `bin/selos_pouso.py:6`, `bin/suite.sh:269` | Retirar as portas ou o encaminhamento. REDs em `bin/tests/test_selos_pouso.sh:92,104` |
| R-7 | Dependência `app/config/__init__.py` registrada. `bin/selos_pouso.json:416` | Retirar a dependência. RED em `bin/tests/test_selos_pouso.sh:107` |

### Teto

Contagem pelo `git diff --numstat` contra `07dd177e2ad8cd3815def2cc0d1cc2a5b098fedd`.

- **Ferramenta e texto: 200/200.** `bin/selos_pouso.py:125`, `bin/suite.sh:269`.
- **Testes: 200/200.** `bin/tests/test_selos_pouso.sh:110`.
- **Mapa:** 761 linhas, excluídas da conta. `bin/selos_pouso.json:761`.

### Execução local

- `test_selos_pouso.sh` — rc 0. `bin/tests/test_selos_pouso.sh:109`.
- `test_suite_sh.sh` — rc 0. `bin/tests/test_suite_sh.sh:174`.
- `test_suite_motivo.sh` — rc 0, 44/44 itens verdes e 42 mutantes mortos. `bin/tests/test_suite_motivo.sh:401`.

O RED contra a BASE caiu pelo merge documental. As 12 variantes isoladas dos sete defeitos também caíram pelos motivos esperados, incluindo impressão do recibo, atalho e ocasião pre-opus. `bin/tests/test_selos_pouso.sh:43,64,71,104`.

Diff entregue na cópia, restrito aos quatro arquivos pedidos, com HEAD na BASE original. Certificação oficial pelo Code e aprovação final pelo opus [nao verificado].

## 30/12 22:10 · sessao d7b1dcfce434 · NUNCA-BATEU-NA-FOLHA · leitura · origem=Code

RESUMO: achado | proximo: marcar C5 na carga da Folha, antes do filtro | onde: app/folha/views_retrato.py:209

## 1. Caminho do dado

- **Escritor único:** `lavrar_retrato_folha` chama `montar_linhas` e grava a foto por `update_or_create`. app/folha/management/commands/lavrar_retrato_folha.py:65-77.
- A foto guarda o fio em `dono`. `fio_da_linha` o lê e `dono_da_linha` consulta `dono_e_acao_do_fio`. O fio `ninguem` produz `sem_acao_disponivel`. app/folha/retrato_folha.py:233-240,479-540; app/chamados/services/tarefa_do_dia.py:1258-1263.
- **Pílula:** `quadros_da_gestao` chama `_pilula`, que conta pelo mesmo `recortar` da lista. app/folha/retrato_folha.py:938-966,1074-1104.
- **Filtro:** o eixo `dono` lê `dono_da_linha`. app/folha/retrato_folha.py:710,751-784.
- **Responsável:** `responsavel_da_gestao` alimenta `_linha`, que entrega o texto ao HTML. app/folha/retrato_folha.py:1062-1065; app/folha/views_gestao.py:37-45; app/templates/folha/_gestao_lista.html:41.
- **PDF:** usa `_recorte_da_barra`, os mesmos quadros e `desenho_do_led` para texto, cor e ordenação. app/folha/views_retrato.py:418-491.
- **Gaveta:** relê a foto da competência e extrai a linha da pessoa. app/colaboradores/views.py:1230-1255.
- **Ponto único da carga principal:** imediatamente depois de `_linhas = _cadastro(_linhas)`. Ali os dicionários são cópias da foto. A marca chega ao filtro universal, ao recorte, à Folha, ao Retrato, ao PDF e ao Raio-X. app/folha/views_retrato.py:96-125,202-240,306,418,552.

## 2. Dias sem porta

- `dias_sem_porta` é uma lista de datas ISO (`AAAA-MM-DD`), formada pelas publicações cujo fio é `nada`. `nao_sei` alimenta `dias_sem_leitura`. app/folha/fora_da_folha.py:263-291; app/folha/portas_retencao.py:370-414.
- O lavrador copia essas listas para cada linha da foto. app/folha/retrato_folha.py:1467-1478.
- Passado significa data menor que `hoje`, recebido da borda da carga. Hoje e futuro ficam fora dessa seleção. app/folha/views_retrato.py:185-192; app/folha/retrato_folha.py:495-540.
- Linha sem datas gravadas tem `datas` ausente, `None` ou vazia. A marca exige pelo menos um dia passado em `dias_sem_porta`, evitando aprovação por conjunto vazio. app/folha/retrato_folha.py:1539-1591; x_1_aval.txt:5.

## 3. C5 e custo

- `colabs_nunca_bateu(empresas=None, hoje=None)` recebe IDs de empresas e uma data. Devolve `{colab_id: [date, ...]}` de células lavradas com veredito `nunca_bateu`. app/escala/services/cadastro_realidade.py:140-176.
- A janela começa na competência anterior e termina ontem. O desligado efetivado é excluído pelo juiz em lote. O afastado depende do veredito gravado, pois a C5 carece de uma exclusão própria por afastamento. app/escala/services/cadastro_realidade.py:140-176; app/colaboradores/services/desligamento.py:29-56.
- Custo de até **1 + 2E consultas**, sendo E o número de empresas consultadas. Uma empresa com candidatos custa três consultas. A busca é em lote por empresa. app/escala/services/cadastro_realidade.py:166-176.
- `acao('C5', {'colab_id': cid}, hoje)` devolve dois valores, sem consulta adicional. app/escala/services/cadastro_realidade.py:19,807-831.
  - Frase `Fazer a adesao ao app ou lancar a ausencia do dia`.
  - Endereço `/colaboradores/<id>/detalhe/`.
- O papel vem separadamente do juiz, em `dono_do_dia`. A apresentação como Admin está determinada pelo aval. app/escala/services/cadastro_realidade.py:243,1196-1215; x_1_aval.txt:5.

## 4. Leitura em lote proposta

- Selecionar as linhas atualmente em `sem_acao_disponivel`. Chamar C5 uma vez com as empresas da carga e o mesmo `hoje`. Comparar em memória os dias passados de cada linha com os dias devolvidos para seu ID. app/folha/views_retrato.py:174,188,209; app/escala/services/cadastro_realidade.py:140-176.
- Exigir conjunto passado não vazio e integralmente contido na C5. Aproveitar `acao` para guardar frase e endereço na marca transitória. x_1_aval.txt:5; app/escala/services/cadastro_realidade.py:829-831.
- A competência aberta já delimita as datas da foto. Competências anteriores à janela da C5 ficam sem cobertura pela lista existente. app/folha/views_retrato.py:202-209; app/escala/services/cadastro_realidade.py:140-176.
- Custo adicional proposto de até três consultas em uma empresa, independentemente da quantidade de pessoas. Sem candidatos, pode-se dispensar a chamada. app/escala/services/cadastro_realidade.py:166-176.

## 5. Vigia e contadores

- O vigia lê as fotos bloqueadas, seleciona `sem_acao_disponivel` e cruza os IDs com `colabs_nunca_bateu`. Basta a presença do ID na C5 para contar como roteado. app/folha/vigia_retido_calado.py:71-80.
- Com a marca restrita à carga visual, seguem iguais `bloqueados`, `calados`, `roteados`, `cego`, dias sem leitura, linhas sem campo e totais por empresa/competência. app/folha/vigia_retido_calado.py:84-118.
- Para N linhas marcadas, no universo sem filtro de responsável, Admin ganha N e Sem ação disponível perde N. A cor passa de vermelho para amarelo. app/folha/retrato_folha.py:352-358,1103-1104.
- A pílula Sem ação disponível pode desaparecer quando zerada e inativa. app/folha/retrato_folha.py:1103-1104.
- Com filtro de responsável ativo, mudam também os números condicionados ao recorte, incluindo Motivo, Dias, quantidade de linhas, paginação, Raio-X e cabeçalho do PDF. app/folha/retrato_folha.py:757-784,938-966,1074-1105; app/folha/views_gestao.py:103,182-194; app/folha/views_retrato.py:454-483,565-572.
- Permanecem os totais gerais de entradas, bloqueados, rescisões, dias e valores da folha. app/folha/retrato_folha.py:126-158,552-560.

## 6. Censo de leitores e escritores

| Leitor da foto | Efeito da proposta e referência |
|---|---|
| Folha, Retrato, PDF e Raio-X | Recebem a marca. app/folha/views_retrato.py:209,306,418,552 |
| Colunas da Folha | Recebem as pessoas do recorte. A causa e os valores continuam vindo do fechamento. app/folha/services/gestao_fechamento.py:53-98; app/templates/folha/_gestao_colunas.html:25-50 |
| Gaveta | Recebe a marca na própria carga. app/colaboradores/views.py:1237-1254 |
| Vigia | Lê a foto gravada. app/folha/vigia_retido_calado.py:77-98 |
| Cadastro x Realidade, A11 | Lê avisos da foto gravada. app/escala/services/cadastro_realidade.py:644-693 |
| Sonda de botões | Lê as linhas gravadas. app/folha/management/commands/sondar_botoes_do_retrato.py:54-69 |
| Frescor e placar ontem/hoje | Leem metadados ou existência da foto. app/folha/retrato_folha.py:842-849,1629-1662 |

Os demais caminhos pesquisados possuem fontes próprias e ficam fora da mudança:

- Central e Gestão de Campo leem chamados e verbos. app/chamados/views.py:846-880; app/core/views_gestao_campo.py:90-107.
- Resolver lê sua publicação e fila viva. app/chamados/views_resolver.py:433-448.
- Aplicativo lê `projecao_do_app`. app/chamados/services/pergunta_no_app.py:154-172; app/api/views.py:334-335.
- Chat e métricas leem snapshots e `classificar_export`. app/api/views_mensageria.py:166-181,262-292; app/inteligencia/calculadores.py:181-208.
- Exportação TXT e PDF de exportação têm caminho próprio. app/folha/views.py:170-271,961-1013.
- O único escritor de produção da foto encontrado é `lavrar_retrato_folha`. app/folha/models.py:398-399; app/folha/management/commands/lavrar_retrato_folha.py:77.

**Permissão:** quem possui `ver_folha` sem `ver_cadastro` vê a classificação Admin e a frase, mas deve receber a apresentação sem link para ficha. A ficha e a gaveta exigem `ver_cadastro`. app/folha/views_retrato.py:303; app/colaboradores/views.py:579-589,1132-1142,1174.

## 7. Gaveta

- Existem duas apresentações de Sem porta: junto às datas ISO e nos estados diários montados por `portas_e_dias_da_linha`. Ambas precisam respeitar a marca. app/templates/folha/_retrato_o_que_fazer.html:47,92-95; app/folha/retrato_folha.py:1214-1220.
- A abertura atual é outro GET, com mês e ano. A marca da página anterior não viaja nesse endereço. app/templates/folha/_gestao_lista.html:36; app/colaboradores/views.py:1230-1243.
- Reusar a mesma função de marcação uma vez na carga independente da gaveta, antes de montar `retrato_fazer` e os estados visíveis. A apresentação recebe os dias, frase e endereço prontos. É a emenda de tela autorizada em x_1_aval.txt:6.
- Eliminar também eventual texto contraditório de `O que destrava`, preservando os estados e botões publicados do juiz. app/folha/retrato_folha.py:1301-1344.

## 8. Testes e fábrica [nao verificado]

- Fábrica C5 pronta, com colaborador ativo e células por data. app/escala/tests/test_classe_d_c5_por_dia.py:53-58,97-109.
- Bancada Folha com login, foto e relógio controlável. Acrescentar os casos ali. app/folha/tests/test_gestao_folha.py:44-86,527-554.
- Já existem exemplos de teste de PDF, gaveta, consultas e foto intacta. app/folha/tests/test_gestao_folha.py:625-652,871-896,919-965.
- Regressões a preservar: vigia e desligado, LU-05 residual, Sem porta e Sem leitura dos demais casos. app/folha/tests/test_vigia_retido_calado.py:80-136; app/folha/tests/test_retrato_folha_dono_sao_tres.py:62-113; app/folha/tests/test_dono_cadastral_do_dia.py:1259-1273.

## 9. Arquivos e teto estimado

| Arquivo de produto | Linhas estimadas |
|---|---:|
| app/folha/retrato_folha.py | 18–25 |
| app/folha/views_retrato.py | 2 |
| app/folha/views_gestao.py | 3–4 |
| app/colaboradores/views.py | 3–5 |
| app/templates/folha/_gestao_lista.html | 3–4 |
| app/templates/folha/_retrato_o_que_fazer.html | 3–5 |

Produto estimado em **32–45 linhas**, teste em **65–85 linhas** em `app/folha/tests/test_gestao_folha.py`. Cabe em princípio. [nao verificado] em implementação. Para respeitar o teto, aproveitar a classificação e os quadros existentes, sem criar lista, rota ou botão do Resolver.

## 10. Decisões prontas

- **D-1** — Anotar somente cópias de linhas da tela. app/folha/views_retrato.py:96-125,209.
- **D-2** — Elegibilidade inicial pelo balde `sem_acao_disponivel`. app/folha/retrato_folha.py:511-540.
- **D-3** — Exigir dias passados gravados e cobertura integral pela C5. x_1_aval.txt:5.
- **D-4** — Usar o `hoje` da carga e ignorar hoje/futuro na conferência. app/folha/views_retrato.py:188.
- **D-5** — Uma chamada C5 por carga com candidatos. app/escala/services/cadastro_realidade.py:140-176.
- **D-6** — Frase e endereço exclusivamente de `acao`. app/escala/services/cadastro_realidade.py:829-831.
- **D-7** — A marca faz o leitor de dono visual devolver Admin. app/folha/retrato_folha.py:511,710.
- **D-8** — Endereço condicionado a `ver_cadastro`. app/colaboradores/views.py:581.
- **D-9** — A gaveta usa a marca preparada para sua carga e substitui Sem porta apenas nos dias marcados. x_1_aval.txt:6.
- **D-10** — Preservar foto, vigia, juiz, retenção, TXT e oferta do Resolver dia. x_1_aval.txt:7-12.

**Casos vermelhos, na ordem do aval**

1. Ativo, quatro dias passados na C5 → Admin, frase, endereço, gaveta, filtro, pílula e PDF. x_1_aval.txt:9.
2. Um dia passado fora da C5 → Sem ação disponível. x_1_aval.txt:9.
3. Linha sem dia gravado → Sem ação disponível. x_1_aval.txt:9.
4. Dias passados na C5 mais hoje → Admin, marca apenas nos passados. x_1_aval.txt:9.
5. Desligado → excluído da marca. x_1_aval.txt:9.
6. Várias pessoas elegíveis → uma chamada C5 por carga. x_1_aval.txt:9.

## 11. Obras em voo e produção

- VINCULAR-UI toca `app/colaboradores/views.py`, também necessário para a gaveta. app/docs/BACKLOG.md:3030.
- RETRATO-POR-EVENTO trata lavra e frescor da foto. Sobreposição efetiva de arquivos [nao verificado]. app/docs/BACKLOG.md:2845; app/docs/CORTES.md:3052.
- UNIFORMES e O280 constam no backlog. Sobreposição efetiva [nao verificado]. app/docs/BACKLOG.md:3129,1784.
- ACABAMENTO-DO-LAUDO-3012 e PILULA-UMA-MEDIDA — arquivos em voo [nao verificado].
- Produção fornecida: 19 colaboradores, zero minutos, competência 01/2027. Dos 13 abertos, 12 nunca bateram e o cadastro 304 pertence a outra obra. x_1_aval.txt:3.
- Quantos satisfazem a cobertura integral, quantos migrarão e os motivos individuais dos remanescentes [nao verificado]. O anexo não contém as listas de datas por cadastro.
- Suíte e confirmação independente do hash [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:09 · sessao 668205276838 · SMOKE-NAVEGADOR-ZUMBI-PISTA2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir verificação do teto | onde: app/core/tests/smoke_processo.py:147

**1. Decisões**

- Z-1 — Parcial. Prazo fixo e reavaliação a cada volta, mas `task` vazio concede tolerância sem evidência. `app/core/tests/smoke_processo.py:115-149`
- Z-2 — Bloqueia. A leitura das threads ocorre mesmo quando os 15 segundos já venceram. Uma consulta demorada pode ultrapassar o teto. `app/core/tests/smoke_processo.py:144-150`
- Z-3 — Preservada. Zumbi com múltiplas threads continua contando como vivo. `app/core/tests/smoke_processo.py:107`
- Z-4 — Atendida. Relógio monotônico. `app/core/tests/smoke_processo.py:141-148`
- Z-5 — Atendida. A exceção original prevalece. `app/core/tests/smoke_processo.py:152-155`

**2. Caminho até 5 segundos**

Preservado. A consulta das threads começa somente quando vence o prazo original. `app/core/tests/smoke_processo.py:144-151`

**3. Casos de fronteira**

- D sem SIGKILL pendente — falha na primeira avaliação após o prazo original. `app/core/tests/smoke_processo.py:128-150`
- Processo novo sem SIGKILL pendente — falha quando encontrado na próxima avaliação. `app/core/tests/smoke_processo.py:93-128`
- `task` vazio — retorna `terminando=True`, mas ainda depende do desaparecimento do membro vivo para obter sucesso. `app/core/tests/smoke_processo.py:115-144`

**4. Permissões no contêiner**

Leitura de processos de outro usuário [nao verificado]. Se houver `PermissionError` no status, a tolerância é recusada. `app/core/tests/smoke_processo.py:129-135`

**5. RED por inspeção da BASE**

- (a), (d) — falham aos 5 segundos, pelo motivo esperado. `app/core/tests/test_smoke_processo_prazo.py:320-354`
- (b), (c), (e) e leitura ilegível — falham pela ausência do diagnóstico `threads:`. Em (c) e (e), o tempo incorreto também faria falhar. `app/core/tests/test_smoke_processo_prazo.py:325-360`
- (f) — falha pela espera de 5 em vez de 15 segundos. `app/core/tests/test_smoke_processo_prazo.py:362-374`
- Execução dos REDs e testes anteriores [nao verificado]. [nao verificado]

**6. Fila — três defeitos que escapariam aos testes** [nao verificado]

- Aceitar D sem SIGKILL. `app/core/tests/test_smoke_processo_prazo.py:292-330`
- Examinar apenas o primeiro PID do grupo. `app/core/tests/test_smoke_processo_prazo.py:292-318`
- Conceder tolerância com `task` vazio. `app/core/tests/smoke_processo.py:115-135`

**7. Tetos**

Patch fornecido: auxiliar 29/30, testes 89/90, produto zero. Conferência independente por `git diff --numstat` [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:08 · sessao 638953faea7a · - · - · origem=Ronald (tmux)

- Censo de leitores da foto fora da tela: vigia (`app/folha/vigia_retido_calado.py:52–78`), gaveta (`app/colaboradores/views.py:1132–1142,1230–1255`), avisos A11 do Cadastro x Realidade (`app/escala/services/cadastro_realidade.py:644–693`), sonda de botões (`app/folha/management/commands/sondar_botoes_do_retrato.py:54–69`) e frescor (`app/folha/retrato_folha.py:1629–1662`). Escritor único: `app/folha/management/commands/lavrar_retrato_folha.py:2–5,45–77`.
- Central, Resolver, app, chat, métricas de prontidão e TXT têm fontes próprias (`app/chamados/views.py:846–880`, `app/chamados/views_resolver.py:433–448`, `app/chamados/services/pergunta_no_app.py:154–172`, `app/api/views_mensageria.py:166–181,262–292`, `app/inteligencia/calculadores.py:181–208`, `app/folha/views.py:271`). Marca exclusiva na carga não os alcança.
- Ficha exige `ver_cadastro`, Folha exige `ver_folha`, gaveta exige ambos para abrir a foto. RBAC editável em cada permissão. `app/colaboradores/views.py:579–589,1132–1175`, `app/folha/views_retrato.py:303,403,549`, `app/colaboradores/mixins.py:348–365,391–422`.
- Gaveta recebe hoje só competência via URL e relê foto. Transportar marca e datas da carga por endereço validado, sem nova consulta C5. `app/templates/folha/_gestao_lista.html:36`, `_gestao_colunas.html:18`, `_retrato_lista.html:61`, `app/colaboradores/views.py:1230–1243`.
- VINCULAR-UI toca o mesmo `app/colaboradores/views.py` em outras funções (`app/docs/BACKLOG.md:3030`). RETRATO-POR-EVENTO tem contato potencial com carga/frescor, pois atualiza foto por ato (`app/docs/BACKLOG.md:2845`, `app/docs/CORTES.md:3052`). UNIFORMES e O280 têm escopos distintos documentados (`app/docs/BACKLOG.md:3129,1784`), interseção efetiva de arquivos [nao verificado]. ACABAMENTO-DO-LAUDO-3012 e PILULA-UMA-MEDIDA [nao verificado].


## 30/12 22:08 · sessao f3f05fd3ff87 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir passo 1 | onde: app/colaboradores/views.py:125

### 1. Decisões

- P-1 — Conforme. Quatro quadros, barra compartilhada e Painel Situacional. `app/colaboradores/views.py:54-59,134-136`.
- P-2 — Conforme por leitura. Aplicador único e busca opcional. `app/core/filtro.py:37,216`.
- P-3 — Bloqueia na combinação legada. `app/colaboradores/views.py:125-131`.
- P-4 — Bloqueia por perda do filtro de empresa em um caso legado. `app/templates/colaboradores/vincular.html:89-94`.
- P-5 — Marcas antigas traduzidas, inclusive interseção. Há ressalvas abaixo. `app/colaboradores/views.py:94-105`.
- P-6 — Conforme. Definições reunidas em `dados_vinculo`. `app/colaboradores/views.py:62-71`.
- P-7 — Conforme. Busca sem paginação e 25 por página sem busca. `app/colaboradores/views.py:117`.
- P-8 — SVGs, indicador e campos entregues. Rolagem merece ajuste. `app/templates/colaboradores/vincular.html:5-11,28-34`.
- P-9 — Renderização com contexto antigo prevista e testada no código. Execução [nao verificado]. `app/colaboradores/tests/test_vincular_ui_filtros.py:173`.
- P-10 — Teto de consultas constante por leitura. Medição [nao verificado]. `app/colaboradores/views.py:106-131`.
- P-11 — Imports no topo, patch sem migrations. `app/colaboradores/views.py:5-25`.

### Bloqueios

- B1 — Com `sem_posto=1&sem_escala=1`, a própria massa de teste contém 34 pessoas na interseção e 35 em cada pílula individual. Ambas aparecem acesas com 35. Corrigir a representação e contagem da seleção legada em `app/colaboradores/views.py:125-131`. O teste só confere a interseção e o endereço de troca. `app/colaboradores/tests/test_vincular_ui_filtros.py:122-124`.
- B2 — Abrir endereço antigo de empresa inativa ou de diagnóstico com colaboradores ativos. A lista é filtrada, mas a empresa não consta na caixa. Clicar numa pílula apaga silenciosamente `empresa_id`. Corrigir a preservação da seleção legada em `app/templates/core/_filtro_campos.html:161-162` e `app/templates/colaboradores/vincular.html:90-94`. Origem da divergência em `app/colaboradores/queries.py:83-91`.
- B3 — Falta a prova obrigatória do caso de origem no navegador. O teste nas três larguras começa com busca geral e troca somente a busca. Não percorre Sem posto, empresa, página 2 e busca cumulativa. Estender o roteiro em `app/colaboradores/tests/test_vincular_ui_filtros.py:188-221`.

### 2. Direito e empresa

Antes e agora, usuário ativo com `editar_cadastro`, inclusive superusuário, vê todos os colaboradores ativos do universo consultado. Sem essa ação, redireciona ao dashboard. `x_1_mudanca.patch` [nao verificado quanto à linha do anexo]; `app/colaboradores/views.py:89-110`, `app/colaboradores/mixins.py:348-364`.
A caixa exclui empresas inativas e de diagnóstico. A lista admite colaboradores dessas empresas, como na BASE. `app/colaboradores/queries.py:83-91`, `app/colaboradores/views.py:108-110,145`. Recortes efetivos dos usuários em produção [nao verificado].

### 3. Endereços antigos

- `pendentes=1` — falta posto ou escala. `app/colaboradores/views.py:49`.
- `sem_posto=1` — sem posto ou A DEFINIR. `app/colaboradores/views.py:50,67`.
- `sem_escala=1` — sem escala ativa. `app/colaboradores/views.py:51,68`.
- `completos=1` — ambos presentes. `app/colaboradores/views.py:52`.
- `revisar=1` — posto marcado para revisão. `app/colaboradores/views.py:83,101-102`.
- `empresa_id` — igualdade pelo identificador, com ressalva B2. `app/colaboradores/views.py:82,104-105`.
- `q` — seis campos preservados, agora em memória. `app/colaboradores/views.py:74-77`.
- Duas marcas antigas — interseção preservada, ressalva B1. `app/colaboradores/views.py:95-100`.
- Menu, ficha, Cadastro x Realidade e Resolver mantêm seus destinos. `app/templates/base.html:152`, `app/templates/colaboradores/partials/painel_colaborador.html:170`, `app/escala/services/cadastro_realidade.py:13,922`, `app/chamados/views_resolver.py:112`. Outro endereço vindo do painel [nao verificado].

### 4–5. Componentes compartilhados

Sem mudança identificada por leitura nos seguintes consumidores. Igualdade byte a byte [nao verificado].

- Gestão da Folha. `app/templates/folha/gestao.html:28`.
- Retrato da Folha. `app/templates/folha/retrato_folha.html:50`.
- Holerite. `app/templates/holerite/_drawer_celula.html:49`.
- Tipos de Escala. `app/templates/escala/tipos_lista.html:20,71`.
- Uniformes. `app/templates/colaboradores/uniformes/lista.html:6,10`.
- Contas e Setores. `app/templates/core/config/contas_setores.html:47,61`.
- Gestão de Campo. `app/templates/core/painel_campo.html:16`.
- Resolver. `app/templates/chamados/resolver.html:34-35`.
- Painel Situacional. `app/templates/colaboradores/partials/painel_situacional.html:228`.
- Painel Operacional. `app/templates/core/painel_operacional.html:139`.
- Painel de Chamados. `app/templates/chamados/painel_gestao.html:111`.

Os novos campos exigem leitor declarado. Não encontrei outro leitor com essas três chaves. `app/core/filtro.py:71,183`; novos ícones restritos aos valores acrescentados em `app/templates/core/_icone_barra.html:8`.

### 6–10. Demais verificações

- `refreshOnHistoryMiss` é global no documento e provoca recarga em falta de cache. Os acessos identificados usam navegação completa, que reinicia a configuração. `app/templates/base.html:19,152`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
- `replaceState` preserva o estado do histórico, mas elimina parâmetros de posição e fragmento antes de a casca os ler. `app/templates/colaboradores/vincular.html:79`, `app/templates/core/_posicao_volta.html:40-44`.
- Clique, painel e escritores conservam suas portas. `app/templates/colaboradores/partials/vinculo_row.html:4`, `app/templates/colaboradores/vincular.html:102-127`, `app/colaboradores/views.py:224,395,481`.
- `#hx-search` e `.hx-table-wrapper` acionavam busca e paginação concorrentes. Sua retirada resolve esse conflito. Uso externo de `#sel-empresa` nesta tela [nao verificado]. `app/static/js/hasner-table.js:233-245,361-366`.
- Até seis consultas do recorte completo, cinco na resposta parcial, além de autenticação e casca. Oito pílulas × 500 pessoas = 4.000 passagens, mais 500 da lista. `app/colaboradores/views.py:106-151`. Tempo e total HTTP [nao verificado].
- Nenhum emoji literal encontrado na barra, lista ou linha novas. `app/templates/colaboradores/partials/vinculo_row.html:12,34-41`.
- Em 375, a tabela de 520 px rola internamente e o painel recebe aproximadamente metade da largura disponível. Impressão e usabilidade do painel aberto [nao verificado]. `app/templates/colaboradores/vincular.html:5-11,52`.

### 11. Seis defeitos ou lacunas silenciosas

- B1 — Contagem incorreta no legado composto. Correção acima.
- B2 — Perda da empresa fora da caixa. Correção acima.
- F1 — Preservar fragmento e parâmetros de retorno no `replaceState`. `app/templates/colaboradores/vincular.html:79`.
- F2 — Verificar equivalência da busca Unicode entre SQL da BASE e `upper()` Python. `app/core/filtro.py:217` [nao verificado].
- F3 — `data-fixed` também retira ordenação das duas colunas. Separar retirada dos links da ordenação. `app/templates/colaboradores/vincular.html:58-59`, `app/static/js/hasner-table.js:202`.
- F4 — Barra atualizada após filtro, porém desatualizada após gravação. Correção reservada ao passo 2. `app/colaboradores/views.py:472,506`.
- F5 — Conferir rolagens aninhadas e impressão com painel aberto. `app/templates/colaboradores/vincular.html:10-11`, `app/templates/colaboradores/partials/painel_vinculo.html:2`.

### 12. Tetos

Produto 188/190. Testes 240/240, contando 221 + 19 linhas acrescentadas no patch fornecido. Conferência independente contra Git [nao verificado]. Nenhuma suíte executada. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:08 · sessao b2d278a188c4 · - · - · origem=Ronald (tmux)

- Fábrica de origem: `_colab(emp, nome, cpf, dias)` cria ativo e uma célula `nunca_bateu` por data. `app/escala/tests/test_classe_d_c5_por_dia.py:53-58`.
- Bancada Folha: `BaseGestao` cria empresas, pessoas, foto e login. `RecolherTest` congela relógio, grava foto, abre parcial e gaveta. `app/folha/tests/test_gestao_folha.py:44-86,527-554`.
- Acrescentar os seis casos do aval em teste parametrizado, conferindo Admin, frase, endereço, marca diária, filtros, pílulas, PDF e foto intacta. Usar captura da tabela do PDF. `app/folha/tests/test_gestao_folha.py:625-652,871-896`.
- Regressões existentes a preservar: vigia encaminhado e desligado excluído, LU-05 do passado, hoje, fio gravado e soma dos donos. `app/folha/tests/test_vigia_retido_calado.py:80-136`; `app/folha/tests/test_retrato_folha_dono_sao_tres.py:62-113`.
- Contadores e leituras: manter recorte único, SQL independente do tamanho, foto e fechamentos intactos. `app/folha/tests/test_gestao_folha.py:493-521,919-965`.
- Preservar gaveta residual Sem porta, regra de botões publicados e ausência de motor na leitura. `app/folha/tests/test_dono_cadastral_do_dia.py:1259-1273`; `app/folha/tests/test_retrato_porta_pelo_motivo.py:496-516`; `app/folha/tests/test_retrato_folha_tela2.py:573-584`.
- Estimativa de 65–85 linhas de testes novos com a bancada existente. Nenhuma inversão obrigatória identificada para os testes de comportamento residual. [nao verificado] em execução. [nao verificado]

## 30/12 22:07 · sessao 1c78907965d2 · NUNCA-BATEU-NA-FOLHA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie curto apos c61 | onde: app/docs/CORTES.md:2096
- A emenda (1b) autoriza expressamente a exceção de leitura na abertura da tela (app/docs/CORTES.md:2096).
- O juiz do dia permanece único, conforme o item (3) do aval e a L-129 (app/core/juizes.py:315; app/docs/LEIS.md:151).
- LU-05 permanece válida para dias sem caminho disponível (app/docs/CORTES.md:857).
- A C5 fornece as datas, exclui desligados e já fornece a frase e o endereço pedidos (app/escala/services/cadastro_realidade.py:140–175,829–831).
- O rito proposto atende à classificação de mão única (CLAUDE.md:163–179).
- Obs. 1. Preservar a contagem do vigia, que consulta a foto diretamente (app/folha/vigia_retido_calado.py:71–80).
- Obs. 2. Marcar antes do recorte comum à lista, às pílulas e ao PDF (app/folha/views_retrato.py:240,376).
- Obs. 3. A gaveta carrega sua própria linha da foto e precisa da mesma leitura C5 (app/colaboradores/views.py:1237–1242).
- Obs. 4. Conferir arquivos compartilhados com ESPERA-O-ATESTADO e RETRATO-POR-EVENTO no dossiê (app/docs/CORTES.md:4190–4191,4314).
- Obs. 5. Impacto exato, universo integral e competência anterior [nao verificado], conforme a exigência de estratificação (CLAUDE.md:263–269).

## 30/12 22:07 · sessao 0d6ec2ff5e1e · - · - · origem=Ronald (tmux)

- `colabs_nunca_bateu(empresas, hoje)` devolve `{colab_id: [date]}` de dias lavrados `nunca_bateu`, desde o início da competência anterior até ontem. Exclui desligados pelo juiz em lote. Afastados permanecem se tiverem esse veredito. `app/escala/services/cadastro_realidade.py:140-176`, `app/colaboradores/services/desligamento.py:29-56`.
- Custo de até `1 + 2E` consultas para E empresas, sendo três para uma empresa com candidatos. Consulta das células e consulta de desligados são em lote por empresa. `app/escala/services/cadastro_realidade.py:166-176`, `app/ponto/janelas.py:48-82`.
- `acao('C5', {'colab_id': cid}, hoje)` devolve frase e endereço `/colaboradores/%d/detalhe/`. O dono da assinatura C5 vem separadamente do juiz. `app/escala/services/cadastro_realidade.py:19,243,807-831,1196-1215`.
- A carga da Folha deve chamar C5 uma vez, converter datas para ISO e exigir conjunto não vazio de dias passados sem porta integralmente contido nos dias C5 daquela pessoa. Competência anterior à janela atual da C5 continuará sem cobertura. `app/escala/services/cadastro_realidade.py:140-176`.
- `dias_sem_porta` é lista de datas string das publicações cujo fio é `nada`. A foto conserva também `datas`, `dias_sem_leitura`, `por_fio`. Datas desconhecidas podem ser reconhecidas pela diferença entre total ordinal e datas conhecidas. `app/folha/fora_da_folha.py:263-291`, `app/folha/portas_retencao.py:173-209,370-414`.
- O vigia lê a foto bloqueada e classifica pelo `dono_da_linha`, depois verifica a presença do ID no conjunto C5. Conta roteados por pessoa/competência, independentemente dos dias específicos da C5. A marca exclusivamente na carga visual mantém todos os números do vigia. `app/folha/vigia_retido_calado.py:54-118`.

## 30/12 22:07 · sessao 0e6e8cccbac2 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: abrir construtor | onde: app/static/css/hasner-ponto.css:49
1. A regra geral de família da letra é compatível com as classes existentes (`hasner-ponto.css:352`).
2. O teste deve conferir família igual à do corpo e tamanho de 11 px nas pílulas. O corpo tem 13 px (`hasner-ponto.css:49–50`, `:535`). [nao verificado]
3. As duas cascas carregam o mesmo CSS, atendendo à abrangência exigida pela L-071 (`base.html:17`, `base_app.html:17`, `LEIS.md:100`).
4. O Painel Situacional usa um partial compartilhado pelas três telas, e a troca para SVG atende à L10 (`botao_painel_situacional.html:3–4`, `LEIS-UI.md:121`).
5. As emendas de Uniformes e O122 estão expressas no aval de origem (`CORTES.md:3823`, `:692`). A nova linha de UI tem autorização literal de Ronald, conforme L-117 (`LEIS.md:140`).
6. Os três anexos foram lidos pelo texto fornecido. Seus registros na cópia e os números de produção permanecem [nao verificado].

## 30/12 22:05 · sessao c8e2a4ad9a27 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 6 | proximo: corrigir a descoberta e a espera dos fatos | onde: app/folha/management/commands/lavrar_retrato_folha.py:71

### 1. Decisões

- R-1 — Conforme por leitura. Igualdade das 478 linhas em produção [nao verificado]. `app/folha/fora_da_folha.py:154`
- R-2 — Conforme. Escritor único e lavra matinal preservada. `app/folha/management/commands/lavrar_retrato_folha.py:183`
- R-3 — Conforme. Marcas individuais, apagadas pela manhã. `app/folha/management/commands/lavrar_retrato_folha.py:117`
- R-4 — Falha. Contagem igual pode esconder fato novo. `app/folha/management/commands/lavrar_retrato_folha.py:89`
- R-5 — Falha. Espera permanente e possibilidade de gravar conta vencida. `app/folha/management/commands/lavrar_retrato_folha.py:94`
- R-6 — Parcial. Descoberta em lote, mas há releituras na montagem e risco de perder decisão de HE. `app/folha/fora_da_folha.py:158`
- R-7 — Falha. Trava e teto corretos, recuperação da montagem somente no próximo múltiplo de cinco. `app/chamados/management/commands/consumir_eventos_celula.py:41`
- R-8 — Conforme. Somente competências da manhã com foto existente. `app/folha/management/commands/lavrar_retrato_folha.py:54`
- R-9 — Parcial. Gravação seletiva correta, transferência entre empresas incompleta. `app/folha/management/commands/lavrar_retrato_folha.py:82`
- R-10 — Conforme à comparação pedida, com pontos cegos durante a espera. `app/folha/retrato_folha.py:1681`
- R-11 — Conforme quanto às barras e aos contadores. `app/folha/views_gestao.py:285`, `app/folha/views_retrato.py:354`
- R-12 — Parcial. Espera medida até o início da rodada. `app/folha/management/commands/lavrar_retrato_folha.py:134`
- R-13 — Conforme. Os três fatos isolados aguardam a manhã. `app/folha/management/commands/lavrar_retrato_folha.py:91`
- R-14 — Publicação da foto de HE é uma causa possível. Causa individual [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:253`
- R-15 — Nenhuma alteração proibida no patch fornecido. Comparação Git com a base [nao verificado].

### 2. Sete bloqueios e reprodução

- **B1 — Evento antigo confirmado tarde.** Criado antes do corte de dez minutos, consumido depois da manhã, sem fechamento novo. Nunca entra por esse fato. Corrigir a seleção para reconhecer também a confirmação recente. `app/folha/management/commands/lavrar_retrato_folha.py:72-91`
- **B2 — Colisão da contagem.** Apagar um evento visto e inserir outro antes da próxima leitura mantém a mesma contagem. Reprocessar o mesmo registro também pode passar despercebido. Conservar identificação dos fatos vistos junto da contagem. `app/folha/management/commands/lavrar_retrato_folha.py:89-93`
- **B3 — Transferência.** Com fechamento antigo e sem evento novo, a empresa anterior perde a pessoa, mas a nova não a recebe até a manhã. Incluir a entrada no universo como mudança. `app/folha/management/commands/lavrar_retrato_folha.py:84-93`
- **B4 — Espera permanente.** Desligado fora do universo da derivação pode conservar `derivado_em=None` indefinidamente. Distinguir pelo universo existente quem aguarda recálculo e publicar aviso persistente para esperas sem solução. `app/ponto/services/fechamento.py:2233-2252`, `app/folha/management/commands/lavrar_retrato_folha.py:94`
- **B5 — Conta vencida durante a montagem.** Invalidar fechamento depois da leitura inicial e antes de `montar_linhas` permite gravar linha baseada na conta vencida. Revalidar os carimbos e a fila sob proteção antes da gravação. `app/ponto/services/fechamento.py:2185`, `app/folha/management/commands/lavrar_retrato_folha.py:117-131`
- **B6 — Decisão de HE sem relavra bem-sucedida.** A decisão fica gravada, o aviso é emitido e a relavra pode falhar. A Folha continua retendo até a manhã sem novo fechamento. Reconhecer o aviso desse ato e acompanhar a conclusão da conta. `app/chamados/services/resolver_he.py:166-168`, `app/ponto/services/fechamento.py:2427-2431`
- **B7 — Recuperação incompleta.** Se a montagem falhar às 09:25, às 09:26 o consumidor roda sem tentar novamente a foto. Falta a recuperação no minuto seguinte pedida em R-7. `app/chamados/management/commands/consumir_eventos_celula.py:41-42`

### 3. Fato perdido e laço

- Evento criado antes da leitura e confirmado depois, dentro do corte e com contagem diferente, entra na próxima rodada. O caso antigo está em B1. `app/folha/management/commands/lavrar_retrato_folha.py:87-94`
- Evento apagado ou deslocado de competência, com `visto` anterior e contagem alterada, entra na próxima. Sem `visto` na origem ou com contagem compensada, aguarda a manhã. Escritor que altere a data do evento [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:86-93`
- Fechamento refeito sem evento entra na próxima quando o carimbo muda. Fechamento apagado retira a linha na próxima, salvo espera por evento pendente. `app/folha/management/commands/lavrar_retrato_folha.py:89-95`
- Transferência de empresa tem a lacuna B3. `app/folha/management/commands/lavrar_retrato_folha.py:91`
- Sem linha devolvida pela montagem, mas com fechamento ainda existente e elegível, a pessoa pode voltar em toda rodada. `app/folha/management/commands/lavrar_retrato_folha.py:117-131`

### 4. Teto, conta e trava

- Os 150 são pares pessoa/foto. Os excedentes conservam o `visto` anterior e voltam a concorrer. A gravação preserva as demais linhas. `app/folha/management/commands/lavrar_retrato_folha.py:111-131`
- `derivado_em` vazio é o sinal existente de projeção vencida. O vigia padrão examina a competência corrente. A anterior pode esperar sem alerta individual, conforme B4. `app/ponto/services/fechamento.py:2222-2229`
- Em 28/12 houve 224 ocorrências por empresa/competência. Refazer fotos inteiras nesses volumes custaria cerca de 92,7 minutos acumulados pelo tempo medido. `x_5_medidas.txt:4-12`, `x_5_medidas.txt:21-22`
- Uma passagem pelas oito fotos inteiras levou 104,7 s. Somada aos 45 s previstos para consumo, seriam aproximadamente 150 s de trava. O tempo real do recorte de 150 pessoas [nao verificado]. `app/chamados/reconciliador.py:1544`, `x_5_medidas.txt:12`
- Os eventos bem-sucedidos já receberam baixa antes da montagem. Uma falha posterior conserva essas baixas e libera a trava. `app/chamados/reconciliador.py:1574-1576`, `app/chamados/reconciliador.py:1724-1741`

### 5. Frescor, telas e leitores

- Três consultas por leitura estática. O SQL omite linhas sem `visto`, aceita fechamento nulo e converte agregado vazio em `{}`. `app/folha/retrato_folha.py:1656-1682`
- O aviso pode ficar verde com evento pendente sem fechamento posterior à manhã, inclusive após apagar o fechamento. `app/folha/retrato_folha.py:1680-1687`
- Hora da manhã preservada, hora das mudanças condicional, com data quando necessário. `app/templates/folha/_gestao_barra.html:6-7`, `app/templates/folha/_retrato_barra.html:23-24`
- Ação `ver_folha` protege as telas e o PDF. O PDF conserva sua apresentação e lê as linhas atualizadas. `app/folha/views_gestao.py:33`, `app/folha/views_retrato.py:309`, `app/folha/views_retrato.py:424-490`
- Vigia, gaveta e cadastro/realidade leem campos determinados. As duas chaves novas não alteram diretamente suas respostas. `app/folha/vigia_retido_calado.py:77-86`, `app/colaboradores/views.py:1237-1244`, `app/escala/services/cadastro_realidade.py:671-673`
- Importação compatível com L-129. O selo restringe `fora_da_folha.py`. No início, o escritor importa apenas `BaseCommand` e `timezone`. `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:14-19`, `app/folha/management/commands/lavrar_retrato_folha.py:29-30`

### 6. Fila

Os seis defeitos silenciosos sem cobertura específica são B1 a B6. A execução dos testes permanece [nao verificado]. [nao verificado]

- F1 — Teste do teto devolve lista vazia e termina na primeira rodada. Testar duas rodadas reais, incluindo o excedente. `app/folha/tests/test_retrato_por_fato.py:239-248`
- F2 — Ordenação por nome sem desempate. A fonte injetada usa ordenação Python. Uniformizar ordem e testar nomes empatados e acentuados. Fuso configurado e datas conscientes de fuso são compatíveis. `app/folha/export.py:867,983`, `app/config/settings/base.py:95-97`
- F3 — Teste de consultas substitui toda a montagem. Medir o custo real sob a trava. `app/folha/tests/test_retrato_por_fato.py:194-206`
- F4 — Seleção direta pela empresa na URL ignora o conjunto de empresas visíveis, condição preexistente. Restringir a seleção ao mesmo conjunto. `app/folha/views_retrato.py:170-177`
- F5 — A mudança individual de HE não está demonstrada pelo dado raspado. A publicação independente existe. `app/folha/export.py:1204-1222`, `app/ponto/services/he_pendente_lavrado.py:253`
- F6 — Medir a espera até a gravação efetiva. O contador atual inclui pessoas pedidas mesmo quando nenhuma linha foi devolvida. `app/folha/management/commands/lavrar_retrato_folha.py:132-136`

### 7. Tetos

Pelo patch e pela entrega, **156/160 produto e 260/260 teste**. `git diff --numstat` indisponível nesta cópia sem repositório Git [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

_8998 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
