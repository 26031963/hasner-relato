# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 05:11** · publicado em **30/12/2026 05:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 05:11 · sessao da6f0483531e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe não | seguram 5 | entram 9 de produto e 18 de teste, cabem sim | proximo: segunda volta dentro do teto | onde: CLAUDE.md:166-172 [nao verificado]

## 1. Comparação das leituras

Quatro achados continuam bloqueios anteriores. O quinto achado funcional é novo.

| x_2 | x_3 | Resultado |
|---|---|---|
| B2: “nota escrita pelo sistema” | “Sobrou outro escritor” | Mesma classe. `app/chamados/models.py:2839` |
| B5: “Devolver pode anunciar sucesso sem devolver” | “Chamado vivo guardado perde a possibilidade de voltar” | Mesma entrega incompleta. `app/chamados/views_arquivar.py:202` |
| B6: “Perda do filtro por pessoa” | “Trocar de modo pode marcar mensagem como lida” | Regressão da cura. `app/templates/chamados/painel_gestao.html:397` |
| B9: “Pronto ainda não demonstrado integralmente” | “Pronto parcialmente demonstrado” | Mesma classe. `CLAUDE.md:168` |
| Sem correspondente direto | “Aviso falso na conversa” | Defeito novo. `app/templates/chamados/painel_gestao.html:525` |

## 2. Os cinco achados e suas curas mínimas

**1 — Nota automática. SEGURA pelo item 3c do aval e pelo PRINCIPIO.** A porta web (`app/chamados/urls.py:22`, `app/chamados/views.py:1514`) ou API (`app/api/urls.py:94`, `app/api/views.py:2694`) chama `reabrir_por_colab`, que grava a nota automática (`app/chamados/models.py:2839`). O novo seletor a apresenta como fala humana (`app/chamados/services/painel.py:510-519`). O escritor preexistia. A apresentação incorreta nasceu na peça, conforme x_5.

Cura de **2 linhas de produto**.

- Em `app/chamados/models.py:2839`, acrescentar `origem_mensagem_dp='sistema'` à chamada existente.
- Em `app/chamados/services/painel.py:517`, substituir pela linha `Q(conteudo__startswith='Escala recusada pelo colaborador.') | Q(conteudo__startswith='[Solicitacao de correcao - '))`.

**2 — Arquivamento vencido. SEGURA pela entrega obrigatória 3e.** A porta de arquivar continua registrada (`app/chamados/urls.py:41`), grava o silêncio (`app/chamados/views_arquivar.py:41-46`) por 30 dias (`app/chamados/catalogo/motor.py:84`). Vencido o prazo, o juiz classifica como Histórico (`app/chamados/services/verbos.py:48-51`). A busca encontra o chamado, mas não oferece Devolver (`app/chamados/views_arquivar.py:184-203`). A porta de devolução aceita o silêncio vencido (`app/chamados/views_arquivar.py:89-98`).

O caminho anterior já retirava esses chamados da fila. A condição defeituosa do novo botão nasceu na peça, conforme x_5. O cron citado em x_3 está desativado (`app/config/crons.py:1592`). Quantidade efetivamente afetada em produção [nao verificado].

Cura de **1 linha de produto**, em `app/chamados/views_arquivar.py:202`.

`ch.pode_devolver = bool((ch.status_local in VIVOS and ch.silenciado_ate)`

**3 — Leitura involuntária. SEGURA por regressão que grava estado de leitura.** Clique na detalhada (`app/templates/chamados/partials/_lista_chamados.html:44`), filtro preenchido (`app/templates/chamados/painel_gestao.html:637-644`), fechamento da conversa e troca de modo (`:397-403`). O `colab_id` vira ordem de abertura (`app/chamados/templatetags/chamados_tags.py:26-32`), chegando à gravação de leitura (`app/chamados/views.py:1029-1040`). O lado menos de x_5 não transportava o filtro do formulário na troca.

Cura de **3 linhas de produto**, em `app/templates/chamados/painel_gestao.html:397-446`.

```javascript
p.set('so_filtro', '1');
['pagina', '_abrir_volta', 'chamado_id', 'pergunta_id', 'foco'].forEach(k => p.delete(k));
if (fio.fioDireto && (!urlParams.has('so_filtro') || fioVolta || chamadoFromUrl || perguntaFromUrl || urlParams.get('foco'))) {
```

A última linha substitui a condição atual. Preserva os endereços explícitos que usam somente `colab_id`, existentes em `app/escala/services/cadastro_realidade.py:15`.

**4 — Aviso falso. SEGURA por regressão da peça.** Abrir A, abrir B e receber a falha atrasada de A acende o aviso sobre B (`app/templates/chamados/painel_gestao.html:497-525`). A porta é `app/chamados/urls.py:53`. No lado menos de x_5, esse tratamento de falha não existia.

Cura de **3 linhas de produto**, usando o elemento de carregamento como identidade de cada abertura, inclusive duas aberturas da mesma pessoa (`app/templates/chamados/painel_gestao.html:498-525`).

```javascript
var abertura = document.getElementById('fio-conteudo').firstElementChild;
if (_fioAberto !== id || abertura !== document.getElementById('fio-conteudo').firstElementChild) return;
}).catch(function(){ if (_fioAberto === id && abertura === document.getElementById('fio-conteudo').firstElementChild) document.getElementById('fio-conteudo').textContent = 'Não foi possível carregar a conversa.'; });
```

**5 — Prova. SEGURA pelo Pronto.** É entrega obrigatória, sem alteração de produto. `CLAUDE.md:168`, `app/chamados/tests/test_central_rapida.py:96-118`. Os quatro caminhos funcionais acima são alcançáveis pelas portas do código. Ocorrências reais em produção [nao verificado].

## 3. Censo da fala humana

**Encontrei 10 escritores de texto montado pelo sistema em nome do colaborador.** Quatro registram exclusivamente o ato realizado.

- Agenda e escala respondidas, já corrigidos. `app/chamados/services/acoes_chamado.py:159`, `:204`
- Comprovante anexado, já corrigido. `app/api/views.py:3150`
- Pedido de correção, ainda sem origem. `app/chamados/models.py:2839`

Seis montam texto contendo informações fornecidas ou escolhidas pela pessoa.

- Regularização de retorno, com horário e motivos. `app/ponto/services/regularizacao.py:137-139`
- Autorização, com motivo escrito pela pessoa. `app/ponto/services/triagem_batida.py:328`, `:371`
- Resposta de pergunta, contendo pergunta e resposta. `app/chamados/services/disputa_emissao.py:1820-1828`
- Declarações de não trabalho e horário. `app/chamados/services/declaracao_texto.py:224`, `:464-466`
- Resposta tardia, contendo os dados enviados. `app/chamados/services/resposta_tardia.py:18-27`, `:52-54`

Há ainda cinco escritores de conteúdo livre da pessoa (`app/api/views.py:994`, `:2149`, `app/chamados/views.py:1268`, `app/colaboradores/views.py:2350`, `app/chamados/services/acoes_chamado.py:354-355`).

A porta de origem é única (`app/chamados/services/nota.py:75-94`). Os quatro avisos automáticos devem declarar `sistema`. As respostas formatadas carregam informação humana que precisa ser preservada. A exclusão indiscriminada delas eliminaria respostas da apresentação.

O legado precisa da mesma cura de leitura. O prefixo resolve as notas antigas de correção sem regravar o banco. A distinção perfeita de uma fala antiga idêntica ao texto automático permanece [nao verificado], conforme a ressalva admitida em x_4.

## 4. Onde cabe

Contagem pelas linhas adicionadas em x_5 e x_6.

| Operação | Produto | Teste | [nao verificado]
|---|---:|---:|
| Já gasto | 350 | 450 |
| Entram na cura | 9 | 18 |
| Saem por substituição de linhas da própria peça | −5 | −5 |
| Reduções adicionais abaixo | −4 | −13 |
| **Total final proposto** | **350** | **450** |

**Produto — devolver quatro linhas ao teto.**

- Unificar os dois imports locais de `FollowupChamado` no import existente, 2 → 1. `app/chamados/services/painel.py:17`, `:238`, `:507`
- Calcular `sum(g['n'] for g in lista)` diretamente na entrada `total` do contexto, 2 → 1. `app/chamados/services/painel.py:499`, `:533`
- Retirar o comentário redundante sobre desempate, 1 → 0. `app/chamados/services/painel.py:502`
- Restaurar o estilo anterior do botão Ficha completa, alteração cosmética fora do aval, 1 → 0 no diff. `app/templates/chamados/painel_gestao.html:281`

**Teste — devolver treze linhas ao teto, preservando as verificações.** [nao verificado]

- Tirar comentário redundante, encurtar docstring e retirar outra docstring repetida pelas asserções, economizando uma linha em cada. `app/chamados/tests/test_selo_painel_oferece_cobrar.py:293`, `app/chamados/tests/test_contract_origem_do_catalogo.py:87`, `app/chamados/tests/test_ui45_a_gaveta_nao_engole_a_acao.py:203`
- Restaurar a docstring anterior, ainda verdadeira, 1 → 0 no diff. `app/chamados/tests/test_ui_fatia2_taxonomia.py:79`
- Retirar o `print` de consultas, mantendo todos os limites e comparações, 1 → 0. Juntar GET e conferência do status, 2 → 1. `app/chamados/tests/test_central_rapida.py:111-118`
- Juntar asserções de total e pessoas, e de ausência de fala com aviso por ler, cada par 2 → 1. `app/chamados/tests/test_central_rapida.py:162-163`, `:188-189`
- Incorporar R8 ao final de R7, mantendo a troca de usuário e ambas as recusas, 2 → 0 nas linhas separadoras. Juntar os dois status, 2 → 1. Juntar GET e conferência do JSON, 2 → 1. `app/chamados/tests/test_central_rapida.py:199-213`
- Passar a chamada de `montar_contexto_painel` diretamente à asserção de payload, 2 → 1. `app/chamados/tests/test_central_rapida.py:217-224`

**RED da segunda volta — orçamento de 18 entradas de teste.** [nao verificado]

- Nota de correção real com origem `sistema` e nota antiga excluída da fala, 2 linhas. `app/chamados/tests/test_b8_smoke_reabertura.py:57`, `app/chamados/tests/test_central_rapida.py:184`
- Usar arquivo vencido no cenário de 375 px, ajustar a contagem esperada e transportar essa condição ao navegador, 3 substituições. `app/chamados/tests/test_smoke_central_limpa.py:64`, `:101`, `:103`
- Estender a detalhada com fechamento, troca para Resumo, conferência do filtro e da conversa fechada após recarregar. Ajustar a seleção dos pedidos anteriores à troca, 4 linhas. `app/chamados/tests/test_smoke_central_limpa.py:112-133`
- Estender o ensaio de resposta atrasada com duas aberturas da mesma pessoa, rejeição da primeira e falha da abertura atual, conferindo a mensagem correta, 9 linhas. `app/chamados/tests/test_smoke_central_limpa.py:145-149`

O orçamento é uma proposta de composição do diff. Sua contagem final e a execução das provas permanecem [nao verificado].

## 5. Pronto e decisão

Além dos três tempos pendentes, falta conferir o conteúdo das oito fotos e demonstrar no navegador os números corretos, as 25 primeiras pessoas e a última fala no cenário de 6.000 chamados. x_7 relata a execução, enquanto os testes da cópia demonstram separadamente esses aspectos (`app/chamados/tests/test_central_rapida.py:96-118`, `app/chamados/tests/test_smoke_central_limpa.py:64-106`). A conferência integral [nao verificado]. Os registros do RED anterior à cura também permanecem [nao verificado].

**Decisão: continuar na segunda volta, com as quatro curas, as reduções enumeradas e a conclusão da prova.** Saldo projetado necessário ao Ronald de **0 linhas de produto e 0 de teste**. O laço cabe no aval se o diff final confirmar essa conta. `CLAUDE.md:277-281`. Se não a confirmar, encerra-se a volta dentro da regra do teto. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:10 · sessao 4077040f0c85 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e verificar o diff | onde: app/templates/core/partials/_supervisores_script.html:54

Construção entregue na cópia, dentro dos dois tetos. Execução dos testes, mutantes e suíte [nao verificado]. [nao verificado]

## Teto da volta

`git diff --numstat d4197df1683ce4ba685522df5c8cd594d4e8571a`

| Arquivo | Entram | Saem |
|---|---:|---:|
| `painel_campo.html` | 1 | 1 |
| `_supervisor_gaveta.html` | 2 | 2 |
| `_supervisores_linha.html` | 2 | 2 |
| `_supervisores_quadros.html` | 3 | 3 |
| `_supervisores_script.html` | 40 | 21 |
| **Produto — teto 48** | **48** | **29** |
| `test_painel_campo_postos.py` | 2 | 2 |
| `test_smoke_supervisao_campo.py` | 25 | 9 |
| `test_supervisao_campo.py` | 1 | 1 |
| **Teste — teto 28** | **28** | **12** | [nao verificado]

## Bloqueios

- **B1 — V-1 e V-2.** A gaveta recebe os contadores da página, com singular e plural. A chegada tardia usa a identidade da abertura e a série de atividade. Passar acompanha a carga. `_supervisores_script.html:54,540,564,698`; `_supervisor_gaveta.html:17`.
- **B2 — V-5 e V-6.** Desfazer fica escondido durante a fila. Os atos da gaveta aguardam sua promessa de conclusão. Habilitar possui marca própria. `_supervisores_script.html:150,342,377,389,601`.
- **B3 — V-3 e V-4.** Raiz renomeada para `painel-campo-quadros`. Passar nasce escondido. A condição de permissão existente permanece em `_supervisores_quadros.html:54`. `painel_campo.html:15`; `_supervisor_gaveta.html:18`.
- **B4 — V-7.** Arrasto recebe tipo próprio com série. Tanto a indicação de destino quanto a soltura conferem essa identidade. `_supervisores_script.html:493,506,508`.

**V-8 coube integralmente.** Situação exibida na linha e Habilitar identificado na busca. `_supervisores_linha.html:5`; `_supervisores_script.html:475`.

## Testes alterados [nao verificado]

Arquivo principal `app/core/tests/test_smoke_supervisao_campo.py`.

| Teste | Prova acrescentada | [nao verificado]
|---|---|
| `test_gravacao_espera_a_releitura_mais_nova_e_recebe_o_resultado_dela`:1451 | Gaveta inicialmente vazia, três cliques, segundo preso, carga atualizada, Passar aguardando a fila e Desfazer do último ato. |
| `test_o_caso_de_origem_inteiro_nas_duas_larguras_e_cascas`:674 | Um + durante Habilitar retido. |
| `test_o_caso_de_origem_arrastando`:663 | Origem retirada pelo redesenho, arrasto de texto recusado e arrasto próprio aceito. |
| `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`:734 | Visibilidade de Passar com zero postos. |
| `test_releitura_troca_o_html_inteiro_antes_de_desenhar`:1205 | Identificador novo e resposta sem a raiz esperada. |

Também ajustados o leitor da raiz em `test_painel_campo_postos.py:36` e a prova do HTML escondido em `test_supervisao_campo.py:570`.

## Defeitos a plantar

Todos aguardam certificação pelo Code [nao verificado].

| Decisão | Arquivo e trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `_supervisores_script.html:54` — apagar a chamada `cargaGaveta(local, ...)` | Gravação com releitura mais nova, carga durante a fila. |
| V-2 | `_supervisor_gaveta.html:17` — `{% if pode_editar %}` → `{% if carga.postos and pode_editar %}` | Gravação com fila e `test_excluir_quem_so_tem_posto_ou_so_tem_conta`. |
| V-3 | `painel_campo.html:15`, `_supervisores_quadros.html:7`, `_supervisores_script.html:5` — `painel-campo-quadros` → `painel-campo-conteudo` | Releitura do HTML inteiro, guarda da raiz antiga. |
| V-3 | `_supervisor_gaveta.html:18` — `<section class="hx-card" hidden>` → `<section class="hx-card">` | `test_excluir_quem_so_tem_posto_ou_so_tem_conta`. |
| V-4 | `_supervisores_quadros.html:54` — retirar o `{% if pode_editar %}` que envolve Vincular | `test_destinatario_so_aparece_se_pode_receber_e_tirar_independe_de_dar`:700, pela prova de leitura sem edição. |
| V-5 | `_supervisores_script.html:150` — `desfazer.hidden = !ato \|\| (area === aviso && fila.length > 0);` → `desfazer.hidden = !ato;` | Gravação com fila, Desfazer indevidamente visível. |
| V-5 | `_supervisores_script.html:601` — `if (fila.length) await fimFila;` → `if (fila.length) return;` | Gravação com fila, Passar perdido. |
| V-6 | `_supervisores_script.html:389` — `habilitando = true;` → `habilitando = gravando = true;` | Caso de origem inteiro, + durante Habilitar. |
| V-7 | `_supervisores_script.html:493` — retirar `!transporte?.types.includes(arrastado.tipo) \|\|` | Caso de origem arrastando, conteúdo externo aceito. |

## Limpeza V-9

Eliminados após busca por leitores:

- `[data-supervisor-gaveta] summary` e `[data-supervisor-gaveta] [data-posto]` — `_supervisores_quadros.html:16`.
- `data-barra-carga` — `_supervisores_linha.html:8`.

`data-total-postos` possui leitor em `test_smoke_supervisao_campo.py:900` e foi preservado.

**PERGUNTAS DE LEI: 0**

## 30/12 05:09 · sessao 3c1f0ee58106 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 9 | entram 161 de produto e 88 de teste, cabem sim | proximo: redesenhar autoria e hora | onde: CLAUDE.md:167-179 [nao verificado]

A contagem é um orçamento de construção, dentro do saldo informado de 183/88. A contagem do futuro diff e sua aprovação nos testes são [nao verificado]. [nao verificado]

## 1. Mesma classe

**Sim.** A primeira leitura já identificava a classe de autoria incerta: “novo toque em aba cuja sessão mudou” (x_3, B2). A segunda encontra “autoria na casca neutra” (x_4, B4). Ambas chegam à possibilidade de atribuir um toque à pessoa errada. `app/static/pwa.js:93-136`.

A incompatibilidade durante a publicação também aparece nas duas leituras, respectivamente em B1 e B9. São manifestações diferentes da mesma classe de defeito. `bin/deploy.sh:242-305`.

## 2. Julgamento dos nove pontos

**B4 — Autoria na casca neutra — SEGURA.**

- Caminho: navegação sem rede → SW entrega a casca → recupera última identidade → outra pessoa toca → fila guarda identidade anterior → titular reconecta → API aceita a identidade correspondente à sessão. `app/static/sw.js:50-54`, `app/static/sem-rede.html:103-115`, `app/static/pwa.js:93-136,189-210`, `app/api/views_core.py:398-402`.
- Nasceu na peça. O lado menos do SW não entregava essa casca. Mistura silenciosa de autoria. `CLAUDE.md:124-126,167-169`.
- Mínimo: usar `Promise.resolve(null)` para `identidadeDaTela` na casca neutra, mostrar sempre `el('tela-batida').hidden = false;` e retirar `if (!identidade) return;`. **2 linhas entram**, mais aviso e apresentação da pendência ao DP. `app/static/pwa.js:93`, `app/static/sem-rede.html:103-105`.

**B5 — Hora e repetição — SEGURA.**

- Caminho: `/ponto/bater-v2/` → toque → relógio bruto no POST → autoridade da hora aceita atraso de até 48h → gravação → eventual 500 → fila reenvia → autoridade pode escolher outro instante. `app/ponto/urls.py:13`, `app/templates/ponto/bater_ponto_v2.html:374-405`, `app/api/hora_do_aparelho.py:124-153`, `app/api/views_core.py:517-546,668`.
- A hora bruta da fila era anterior. Mandá-la também online e recuperar o 500 posterior à escrita são novidades da peça. Uma segunda marca pode nascer fora da janela de deduplicação. `app/ponto/registro_batida.py:188-205`.
- Mínimo parcial: retirar `fd.set('timestamp_dispositivo', new Date(instante).toISOString());` e enviar pela fila o instante corrigido já guardado em `b.timestamp`. **1 substituição**, insuficiente para fechar a repetição. A solução completa está na seção 3.

**B6 — Recarga destrutiva — SEGURA.**

- Caminho: botão inicia `_enviando` → espera câmera/GPS/HTTP/IndexedDB → `controllerchange`, `pageshow` ou retorno após cinco minutos → recarga online. `app/templates/ponto/bater_ponto_v2.html:330-409`, `app/static/pwa.js:39-49,498`.
- A recarga já existia. A peça acrescenta operações durante as quais ela pode destruir o toque, inclusive a recuperação do 500. Defeito no caminho da entrega obrigatória. `CLAUDE.md:169`.
- Mínimo: expor `window.batidaEmCurso = () => _enviando;`, acrescentar `!window.batidaEmCurso?.()` nas duas recargas comuns e `!_enviando` nas duas da v2, liberando o estado após confirmação. **7 linhas entram.** `app/static/pwa.js:45-49,498`, `app/templates/ponto/bater_ponto_v2.html:366-409`.

**B7 — Reconexão antes de guardar — SEGURA.**

- Caminho: evento `online` sincroniza a fila vazia → termina a gravação → atualiza somente o indicador. Um 500 online também entra nesse caminho. `app/static/pwa.js:124-149,383-395`.
- A corrida era anterior. O 500 online enfileirado é novo. A entrega automática contratada continua incompleta. `app/docs/BACKLOG.md:2835`.
- Mínimo: após gravar, `if (navigator.onLine) tentarSync();`, reutilizando a sincronização também num intervalo controlado, com uma tentativa automática por vez. **8 linhas de orçamento.** `app/static/pwa.js:149,179-223,383`.

**B8 — Desfecho inconclusivo — SEGURA.**

- Caminho: aba antiga → sessão diferente → POST recebe 409 → toast e retorno. No 200 desconhecido, `v2RespostaDoServidor` também encerra o toque. `app/templates/ponto/bater_ponto_v2.html:172-183,388-405`, `app/api/views_core.py:398-402`.
- O 409 de autoria nasceu nesta peça. O encerramento diante de 200 desconhecido já existia.
- Mínimo: `if (r.status === 409) throw new Error('Autoria incerta');` e substituir o aviso final de `v2RespostaDoServidor` por `throw new Error('Sem confirmação');`. **2 linhas entram**, conduzindo à fila existente. `app/templates/ponto/bater_ponto_v2.html:183,396-405`.

**B9 — Publicação incompatível — SEGURA.**

- Caminho: `collectstatic` publica SW novo → processo anterior lê arquivo → substitui somente `__BUILD_ID__` → marcador `__TELA_SEM_REDE__` chega sem definição. `bin/deploy.sh:242-275`, `app/static/sw.js:2`, `app/core/views.py:589-591`.
- A janela de publicação era anterior. A incompatibilidade do marcador e a dependência da identidade são novas.
- Mínimo: **0 linhas**, mediante publicação em duas etapas, detalhada na seção 5.

**B10 — Gestão criando banco — SEGURA.**

- Caminho: conta sem `is_staff` com permissão administrativa → `/ponto/turnos-abertos/` → `tem_acao` autoriza → base marca como colaborador → PWA abre banco. A configuração de privilégios existe no admin. `app/core/admin.py:160-210`, `app/ponto/urls.py:16`, `app/ponto/views.py:382-384`, `app/colaboradores/mixins.py:348-360`, `app/templates/base.html:16`, `app/static/pwa.js:94-97,391-395`.
- O indicador incorreto era anterior. A garantia V-8, introduzida pela volta, depende dele. Quantidade de contas afetadas [nao verificado].
- Mínimo: bloco `{% block pwa_colaborador %}{% endblock %}` nas bases, preenchido pelas páginas efetivamente destinadas ao colaborador. Usar esse marcador na criação e sincronização e gravar `null` ao limpar a identidade. **8 linhas de orçamento.**

**B11 — Órfão — SEGURA.**

- O lado menos chamava `obterGap()` na gravação. O novo lê diretamente `ntp_gap`. Restaram somente a função, `JulianiPWA.agora` e a exportação. `app/static/pwa.js:117-130,369-380`.
- Nasceu na peça. A retirada é obrigatória pelo PRINCIPIO. `CLAUDE.md:172`.
- Mínimo: **0 linhas entram**, saem 11 linhas de código dessa cadeia. A medição do gap permanece em `calcularESalvarGap`. `app/static/pwa.js:99-115`.

**B12 — Teste quebrado e prova — SEGURA.** [nao verificado]

- O caminho é de teste. `funcao()` executa a função extraída no ambiente fornecido, que perdeu `aberta_do_container`. A função executada continua chamando esse nome. `app/chamados/tests/e4_apoio.py:8-20`, `app/chamados/services/fio.py:662`, `app/folha/tests/test_os6_botao_do_dia_c5.py:113-132`.
- Regressão introduzida pelo lado mais do patch.
- Mínimo: restaurar `for nome in ('aberta_do_container', 'disputa_do_cabecalho_no_fio', 'disputa_fechada_da_reabertura_admin'):`. **1 linha de teste entra.** Suíte integral, RED cronológico e iPhone físico [nao verificado]. São entregas obrigatórias. `CLAUDE.md:174-177`. [nao verificado]

## 3. A hora

**Antes, na v2 online, a autoridade era o servidor.** O formulário e o POST não enviavam `timestamp_dispositivo` no lado menos do patch. A API usa `timezone.now()` e, sem timestamp informado, conserva `agora`. `app/templates/ponto/bater_ponto_v2.html:386-395` (lado menos), `app/api/views_core.py:507-519`, `app/api/hora_do_aparelho.py:132-139`.

**Nesta peça, o aparelho passou a fornecer a hora online**, quando seu instante está na janela aceita pelo servidor. `app/templates/ponto/bater_ponto_v2.html:387`, `app/api/hora_do_aparelho.py:141-153`.

É possível preservar a autoridade anterior e usar a hora corrigida somente na fila. A página já mede o gap e guarda `tsCorrigido`. `app/static/pwa.js:99-115,129-137`.

O problema é a perda da resposta depois da escrita. Com somente a hora como chave, a primeira gravação usa a chegada e a segunda pode usar o toque corrigido. A unicidade atual é sobre colaborador e instante. `app/ponto/models.py:111`.

Para garantir a repetição, o desenho precisa conservar um identificador do toque e seu desfecho durável. A proposta é reintroduzir `codigo_toque`, agora com consumidor, e reutilizar o recibo do primeiro processamento nas duas portas, inclusive para `ja_registrada` e `ignorada_intervalo`. A atomicidade dessa proposta com a porta existente é [nao verificado]. `app/api/views_core.py:668-700`, `app/ponto/registro_batida.py:231-247`.

## 4. Celular dividido

| Saída | Julgamento |
|---|---|
| A. Mostrar nome e pedir confirmação | Identidade declarada pela pessoa, sujeita a confirmação errada. Garantia de autoria [nao verificado]. |
| B. Guardar sem dono | Permite o toque e impede atribuição automática. Reaproveita identidade nula e guarda existente. `app/static/pwa.js:130-145,189` |
| C. Como está | Atribui à última conta conhecida, mesmo sem saber quem tocou. `app/static/pwa.js:93-97,130-136` |

**B é a menor saída compatível com a lei.** A pendência fica no aparelho para identificação pelo DP. A tabela `Batida` exige colaborador, portanto a marca definitiva precisa esperar a identificação. A tela atual do DP também exige uma batida já vinculada. `app/ponto/models.py:26`, `app/ponto/views.py:446-458`, `CLAUDE.md:124-126`.

A apresentação segura dessa pendência ao DP ainda precisa ser construída e provada.

## 5. Subida

Ordem atual do deploy: [nao verificado]

1. Arquivos copiados entram na árvore por bind-mount, enquanto processos antigos continuam com módulos em memória. `bin/deploy.sh:3-7`.
2. `collectstatic` publica os estáticos, seguido da prova de casca e do selo. `bin/deploy.sh:252-283`.
3. Migração, quando aplicável. `bin/deploy.sh:295-297`.
4. HUP simultâneo de `saas_core`, `saas_ui` e `mensageria`, seguido da espera pela saída dos workers antigos. `bin/deploy.sh:338-351`.

**Dois pousos resolvem a janela específica de B9 sem linha adicional.** Primeiro, servidor compatível e metadados de identidade, conservando os estáticos antigos. Segundo, publicação do PWA, SW e casca novos. A convivência entre abas durante essa passagem ainda exige prova. `app/core/views.py:589-591`, `app/templates/base.html:16-21`, `bin/deploy.sh:338-351`.

## 6. Desenho menor — orçamento

- Casca guarda toque sem autoria comprovada. V2 conserva autoria da página e protege o toque em curso. `app/static/sem-rede.html:103-124`, `app/static/pwa.js:124-149`.
- Online usa hora do servidor. Fila conserva hora corrigida. Código estável e recibo durável reconhecem a mesma tentativa nas duas portas. `app/api/views_core.py:517-546`.
- Após gravação local, tentar enviar com rede. Desfecho desconhecido permanece guardado. `app/static/pwa.js:149,213-222`.
- **Produto:** `pwa.js` 32, `sem-rede.html` 6, `bater_ponto_v2.html` 18, `triagem/apto.html` 1, bases e marcadores de página 5.
- **Produto, continuação:** helper de recibo 36, modelo 8, migração 23, duas views API 12, `hora_do_aparelho.py` 8, `registro_batida.py` 12.
- **Teste:** `navegador_sem_rede.py` 5, `test_batida_sem_rede.py` 14, `test_batida_sem_rede_casca.py` 16, `test_batida_sem_rede_desfecho.py` 32, testes SW 8, pergunta 7, câmera 1, forma JS 4, folha 1. [nao verificado]
- **Total estimado: 161/183 e 88/88.** Viabilidade da implementação e suficiência dessa distribuição [nao verificado].
- Saem a cadeia órfã, a atribuição automática na casca, o timestamp bruto no envio online e as expectativas de teste que exigem esses comportamentos. `app/static/pwa.js:93,117-122,369-380`, `app/templates/ponto/bater_ponto_v2.html:387`.

## 7. O que pode subir sozinho

A proteção contra criação concorrente da mesma batida é separável. Se dois envios disputarem a mesma chave, a porta recupera a marca já gravada, evitando o 500 provocado pela colisão. São 14 linhas de produto da peça. `app/ponto/registro_batida.py:185-247`. Seu aval independente depende da prova obrigatória [nao verificado].

## 8. Decisão

**Redesenhar dentro do teto.** Autoria e autoridade da hora precisam ser resolvidas juntas com o reenvio, antes de ativar a casca. O orçamento proposto cabe aritmeticamente, mas ainda não constitui um conserto contado e provado.

O risco potencial de 55 pessoas está registrado. A quantidade de batidas efetivamente perdidas ou atribuídas à pessoa errada é [nao verificado]. `app/docs/BACKLOG.md:2835`.

PERGUNTAS DE LEI: 0

## 30/12 04:58 · sessao 2b5ea0da47e3 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 9 | lista 6 | proximo: corrigir os caminhos de autoria, hora e perda do toque e refazer a prova | onde: app/templates/ponto/bater_ponto_v2.html:387

## Bloqueios

**B4 — FALTA — Autoria na casca neutra.** A tela recupera a última identidade do aparelho, mesmo que a sessão tenha vencido. Em celular dividido, outra pessoa pode abrir essa tela sem rede, guardar uma batida atribuída à conta anterior e vê-la enviada quando o titular voltar. A casca não possui confirmação da identidade de quem está batendo. É um caminho novo, introduzido pela abertura sem rede.  
**Conserto:** estabelecer a autoria do toque na casca neutra e conservar para o DP os toques cuja autoria não puder ser estabelecida. `app/static/pwa.js:93-97,124-136`; `app/static/sem-rede.html:103-115`.

**B5 — FALTA — Hora errada e possibilidade de duplicação.** A v2 passou a mandar o relógio bruto do celular também online. Um relógio atrasado uma hora produz uma batida uma hora atrasada. Se estiver adiantado, o servidor usa a hora da chegada. Após um 500 posterior à escrita, um reenvio suficientemente tardio pode produzir outro timestamp e outra batida, fora da janela de deduplicação.   [nao verificado]
**Conserto:** preservar o instante do toque, aplicar a autoridade da hora e assegurar que a repetição seja reconhecida mesmo quando o relógio do aparelho estiver fora da janela aceita. `app/templates/ponto/bater_ponto_v2.html:374,387,405`; `app/api/hora_do_aparelho.py:124-153`; `app/api/views_core.py:517-546`; `app/ponto/models.py:111`.

**B6 — FALTA — Recarga destrutiva.** Uma atualização do SW pode recarregar a v2 enquanto ela aguarda câmera, GPS, resposta HTTP ou gravação na IndexedDB. `_formSujo` observa eventos de entrada em formulários. O toque no botão não estabelece essa proteção. A recarga ao retornar após cinco minutos também ignora `_enviando`.  
**Conserto:** impedir a recarga durante o toque em andamento e liberá-la após o desfecho seguro. `app/static/pwa.js:39-49,498`; `app/templates/ponto/bater_ponto_v2.html:366-409`.

**B7 — FALTA — Reconexão anterior à gravação.** Na v2, a rede pode voltar enquanto a batida ainda está sendo preparada ou guardada. O evento `online` encontra a fila vazia. A gravação posterior atualiza somente o indicador. O mesmo ocorre com um 500 recebido enquanto o aparelho continua online. A batida pode ficar esperando indefinidamente outra abertura de página ou reconexão.  
**Conserto:** solicitar sincronização após a confirmação da gravação local quando houver rede, com novas tentativas controladas. `app/static/pwa.js:124-149,383-395`.

**B8 — FALTA — Toque descartado diante de resposta inconclusiva ou troca de sessão.** Uma aba de A, com a sessão já trocada para B, recebe 409 na tentativa online. A v2 mostra o erro e encerra o toque sem conservá-lo. Um HTTP 200 com desfecho desconhecido também encerra a tentativa sem fila.  
**Conserto:** guardar o toque para resolução segura nesses caminhos, preservando sua autoria e seu instante. `app/api/views_core.py:398-402`; `app/templates/ponto/bater_ponto_v2.html:172-183,397-405`.

**B9 — FALTA — Janela de publicação incompatível.** Entre a publicação dos estáticos e a recarga dos processos, o servidor antigo pode entregar o SW novo com `__TELA_SEM_REDE__` ainda por substituir. O JS novo também pode receber documento produzido pelo contexto antigo, sem identidade. A batida offline ficará sem dono, embora a pessoa esteja autenticada.  
**Conserto:** estabelecer uma etapa de compatibilidade anterior à ativação dos estáticos novos e provar a passagem entre versões. `app/static/sw.js:2`; `app/core/views.py:547-591`; `app/static/pwa.js:5,93-97,124-136`; `bin/deploy.sh:242-275,302-305`; comportamento anterior descrito em x_3 [nao verificado independentemente].

**B10 — DIFERE — V-8 usa o indicador errado para distinguir gestão de colaborador.** As cascas classificam como colaborador todo usuário sem `is_staff`. A autorização das páginas de gestão usa `tem_acao`, que pode conceder acesso independentemente desse atributo. A gestão assim classificada passa pelo caminho que cria os bancos. As contas efetivamente afetadas são [nao verificado].  
**Conserto:** identificar pela condição real da página e provar os papéis de gestão alcançáveis, além do superusuário. `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`; `app/colaboradores/mixins.py:348-360`; `app/ponto/views.py:382-384`; `app/static/pwa.js:6,94-97,391-395`.

**B11 — FALTA — Órfão introduzido pela obra.** `obterGap()` perdeu seu consumidor na gravação da fila. Restaram a exportação e a função `JulianiPWA.agora()`, sem chamador encontrado em produção.  
**Conserto:** retirar a cadeia órfã no mesmo commit, conforme L-111. `app/static/pwa.js:117-121,124-130,369-380`; `app/docs/LEIS.md:139`; `CLAUDE.md:172`.

**B12 — FALTA — Regressão de teste e prova obrigatória incompleta.** O teste de folha deixou de carregar `aberta_do_container`, que continua sendo chamado pela função executada na sonda. A leitura prevê `NameError` nesse caminho. O anexo x_7 também não apresenta a suíte inteira verde no hash final, o RED cronológico de todos os casos nem o ensaio físico no iPhone.   [nao verificado]
**Conserto:** restaurar a dependência do teste e completar a prova conjunta na árvore que subir. `app/folha/tests/test_os6_botao_do_dia_c5.py:113-132`; `app/chamados/services/fio.py:662`; `app/chamados/tests/e4_apoio.py:8-20`; execução [nao verificado].

## Respostas aos 13 pontos

**1. DIFERE — B1, B2 e B3.**

- **B1 CUMPRE V-1.** O banco novo é independente do banco conhecido pelo programa antigo. `app/static/pwa.js:52-62,124-136`.
- **B2 CUMPRE V-2 no caso especificado.** A aba de A compara sua identidade com a última gravada por B e conserva o novo toque sem dono. O teste cobre essa sequência. Permanece B4 na casca neutra. `app/static/pwa.js:124-148`; `app/core/tests/test_batida_sem_rede.py:74-79`.
- **B3 CUMPRE V-3.** A identidade é estável diante da troca da chave. `app/api/identidade_da_batida.py:4-14`; `app/core/tests/test_batida_sem_rede.py:81-84`.

**2. CUMPRE — Dois bancos, com ressalva sobre a versão antiga.**

O programa novo conta o legado, apresenta o aviso para procurar o DP e sincroniza exclusivamente o banco novo. O programa antigo ainda pode consumir e apagar pendências do próprio banco segundo seu comportamento anterior. O teste de convivência prova a separação dos depósitos mediante o leitor antigo. `app/static/pwa.js:179-189,226-255`; `app/core/tests/test_batida_sem_rede.py:32,54-72`; comportamento antigo conforme x_2 e x_3 [nao verificado independentemente].

**3. CUMPRE — As duas portas.**

Ambas exigem autenticação. Identidade fornecida e diferente da sessão recebe 409 antes da escrita e da deduplicação. Pedido sem identidade e sem `da_fila` continua aceito. O número isolado do colaborador não concede autenticação. `app/api/views.py:411-423`; `app/api/views_core.py:390-402`; `app/api/identidade_da_batida.py:8-14`.

O funcionamento do aplicativo instalado é [nao verificado].

**4. DIFERE — Casca offline.**

- Mostra relógio, data, escolha Entrada/Saída, câmera, localização e aviso. O identificador do colaborador permanece na IndexedDB, junto de tipo, hora, GPS e foto opcional. `app/static/sem-rede.html:24-51`; `app/static/pwa.js:93-97,132-139`.
- Com a rede de volta, consulta `/hora/` e navega para o dashboard quando recebe sucesso. Se a sessão venceu, a navegação conduz ao login. Aguarda o fim da gravação antes de sair. `app/static/sem-rede.html:64-80,111-124`; `app/core/views.py:20-32,143-149`.
- A identidade anterior pode continuar disponível após expiração da sessão, conforme B4. `app/static/pwa.js:93-97`.
- A casca substitui qualquer navegação GET cuja rede falhe, excetuadas as quatro famílias de URL excluídas. Uma resposta HTTP 500 do servidor continua chegando como 500. `app/static/sw.js:39-54`.

**5. FALTA — Recargas.**

A casca neutra protege o toque em curso. A v2 permanece vulnerável às recargas online descritas em B6. A página de turnos abertos tem recarga própria a cada 60 segundos e pertence ao painel de gestão. `app/static/sem-rede.html:65-72`; `app/templates/ponto/bater_ponto_v2.html:366-409`; `app/templates/ponto/turnos_abertos.html:142-149`; `app/ponto/views.py:382-384`.

**6. DIFERE — Instante do toque.**

| Caminho | Resultado |
|---|---|
| V2 | Captura uma vez, antes da pergunta e dos requisitos. `app/templates/ponto/bater_ponto_v2.html:374-388` |
| Casca neutra | Captura uma vez, antes de câmera e GPS. `app/static/sem-rede.html:111-115` |
| Triagem offline | Captura na confirmação final. `app/templates/ponto/triagem/apto.html:272-295` |
| Triagem online | Grava a hora do recebimento pelo servidor. `app/ponto/services/triagem_batida.py:645,721-729` |

O gap corrigido é guardado localmente, mas o envio transporta o timestamp bruto. A verificação de idade também pode classificar como antiga uma batida recém-feita num aparelho muito atrasado. `app/static/pwa.js:129-137,153,202`.

A repetição com timestamp efetivo estável é idempotente. A exceção concorrente de unicidade também recupera a gravação existente. O relógio errado deixa aberto B5. `app/ponto/registro_batida.py:188-205,231-242`.

**7. DIFERE — Desfechos.**

| Resposta da fila | Comportamento |
|---|---|
| `ok`, `ja_registrada` | Apaga a pendência. |
| `ignorada_intervalo` | Conserva o desfecho final e permite marcar Entendi. |
| 401, 403 sem código, 5xx, falha de rede | Conserva e anuncia nova tentativa. |
| 400, 404, 409, 403 com código | Conserva, anuncia recusa e continua tentando. |
| 200 desconhecido | Conserva para tentativa posterior. |

`app/static/pwa.js:154-167,189,213-222,242-256`.

As recusas podem ser reenviadas até atingirem a janela de 48 horas. No 409 a mensagem de recusa também é inadequada quando basta voltar à conta correta. **L1.** `app/static/pwa.js:152-153,189,242-244`.

V-5 e V-6 cumprem. A falha de gravação do desfecho de um item é capturada e o laço segue. `app/static/pwa.js:222,242`; `app/core/tests/test_batida_sem_rede_desfecho.py:44-66`.

**8. CUMPRE — Sem câmera.**

A v2 e a casca continuam a batida sem foto. A triagem libera o botão diante de ausência, recusa ou prazo vencido da câmera. `app/templates/ponto/bater_ponto_v2.html:330-343`; `app/static/sem-rede.html:84-115`; `app/templates/ponto/triagem/apto.html:142-174,253-269`.

Pela API, o gestor recebe `foto_ausente`. Pela triagem online, a marca sem selfie pode ser identificada posteriormente pelo cron de auditoria. `app/api/views_core.py:449-463,765-766`; `app/ponto/services/triagem_batida.py:767-771`; `app/ponto/management/commands/marcar_foto_ausente_retro.py:65-103`; `app/config/crons.py:759`.

**9. DIFERE — Triagem online.**

Se a rede cair entre o toque e o `form.submit()`, inexiste caminho de recuperação pela fila. Esse comportamento consta do contrato como anterior à obra. **L2.** `app/templates/ponto/triagem/apto.html:220-249`; x_2, seção 1 [nao verificado independentemente].

**10. CUMPRE — Retirada do cache antigo do SW.**

O trecho retirado guardava GETs não navegacionais de `/` e `/ponto/bater/`. As navegações já retornavam antes dele. Nenhum consumidor desse cache específico foi encontrado na busca da cópia. `app/static/sw.js:48-77`; trecho anterior de x_5.

O evento de sincronização de fundo continua delegando para páginas abertas ou notificando o usuário. Não encontrei registro de `sync-batidas` que o acione. **L3.** `app/static/sw.js:102-121`; `app/static/pwa.js:19-21,383-395`.

O iPhone depende da abertura da página autenticada e dos eventos de reconexão, sujeitos a B7. `app/static/pwa.js:383-395`; ensaio físico [nao verificado].

**11. DIFERE — Subida e volta.**

| Momento | Efeito |
|---|---|
| Molde novo, JS antigo | Continua operando pelo protocolo antigo. |
| JS novo, contexto antigo | Pode guardar sem identidade. |
| SW novo, processo antigo | Pode chegar com o marcador da chave sem substituição. |
| Tudo atualizado | Entra a proteção das duas portas e a separação dos bancos. |
| Volta ao programa antigo | A fila nova permanece no aparelho, esperando o retorno do programa novo. |

`app/templates/base.html:16-21`; `app/core/context_processors.py:171-172`; `app/core/views.py:547-591`; `app/static/pwa.js:52-62,124-136,179-189`; `bin/deploy.sh:242-275,302-305`.

O pouso prévio do módulo resolve seus imports. As demais incompatibilidades são B9. A reversão efetiva do programa inteiro em navegador é [nao verificado]. [nao verificado]

**12. FALTA — Testes.** [nao verificado]

- Os testes de GPS, pergunta repetida, câmera e fallback foram adaptados ao comportamento solicitado. `app/ponto/tests/test_l030_forma_js.py:92-135,142-172`; `app/ponto/tests/test_pergunta_da_batida_repetida.py:166-185,212-218`; `app/core/tests/test_sw_offline_fallback.py:96-125`.
- A alteração do teste de folha é indevida e produz o problema descrito em B12. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`; `app/chamados/services/fio.py:662`.
- O teste corta a rede do Chromium por CDP, fecha a conexão no servidor HTTP e comprova falha de `fetch`. A câmera é simulada. `app/core/tests/navegador_sem_rede.py:21,47-51,78-82`.
- Os ensaios de 500 trabalham com relógio fixado. Não demonstram repetição sob relógio errado e atraso prolongado. `app/core/tests/navegador_sem_rede.py:59-61`; `app/core/tests/test_batida_sem_rede_desfecho.py:100-115`.

O x_7 informa os verdes parciais, 40 mutantes capturados e a captura de s09 em três repetições posteriores. Execução independente [nao verificado].

**13. DIFERE — L-111 e tetos.**

`codigo_toque` saiu da fila e do envio, cumprindo V-4. A cadeia órfã criada pela retirada do consumidor de `obterGap` permanece, conforme B11. `app/static/pwa.js:117-139,197-206,369-380`.

Contagem própria das linhas acrescentadas nos diffs fornecidos, incluindo linhas em branco e substituições.

| Produto | Entram |
|---|---:|
| `api/identidade_da_batida.py` | 14 |
| Duas views da API | 12 |
| Settings e context processor | 3 |
| `core/views.py` | 8 |
| `ponto/registro_batida.py` | 14 |
| `static/pwa.js` | 121 |
| `static/sem-rede.html` | 130 |
| `static/sw.js` | 12 |
| Bases e login | 6 |
| V2 | 27 |
| Triagem | 30 |
| **Total** | **377/560** |

Fonte da contagem: x_5_produto.patch. Os arquivos novos conferem com a cópia. Correspondência integral com o diff Git [nao verificado].

| Teste | Entram | [nao verificado]
|---|---:|
| Navegador e três módulos novos da obra | 562 |
| Versão do SW | 16 |
| Fallback do SW | 37 |
| Teste de folha | 1 | [nao verificado]
| Câmera alternativa | 1 |
| Forma JS | 11 |
| Pergunta repetida | 8 |
| **Total** | **636/725** |

Fonte da contagem: x_6_teste.patch; `app/core/tests/navegador_sem_rede.py:139`; `app/core/tests/test_batida_sem_rede.py:156`; `app/core/tests/test_batida_sem_rede_casca.py:127`; `app/core/tests/test_batida_sem_rede_desfecho.py:140`.

**CUMPRE o teto agregado**, com saldo de 183 linhas de produto e 89 de teste após a volta. A distribuição por fatia e a quantidade efetiva de voltas são [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

## Lista

- **L1.** Recusas definitivas ainda reenviadas até 48 horas e aviso impreciso no 409. `app/static/pwa.js:189,215-217,242-244`.
- **L2.** Triagem online perde o envio quando a rede cai e utiliza a hora de recebimento. Caminhos anteriores à obra. `app/templates/ponto/triagem/apto.html:220-249`; `app/ponto/services/triagem_batida.py:645`.
- **L3.** Evento de sincronização de fundo sem produtor encontrado. `app/static/sw.js:102-121`.
- **L4.** Template antigo `bater_ponto.html` sem renderizador de produção encontrado. As referências encontradas são verificadores. `app/ponto/views.py:246-257,377-378`; `app/scripts/check_a_lei_batida.py:20-23`.
- **L5.** Captura ampla de `IntegrityError` na porta de escrita, sem outro produtor de violação demonstrado nos caminhos examinados. `app/ponto/registro_batida.py:231-242`.
- **L6.** Se a gravação falhar na casca neutra, o botão volta, mas `toquePendente` continua verdadeiro e impede a volta automática ao servidor até outro toque bem-sucedido. `app/static/sem-rede.html:65,112-124`.

A volta cura a separação dos bancos, a estabilidade da identidade, os avisos de sessão vencida, a continuidade do laço e o prazo de abertura da IndexedDB. Os nove bloqueios acima impedem o aval de pouso. A verificação foi exclusivamente por leitura. A identidade Git da cópia, a suíte inteira, os dados de produção e o ensaio físico permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 04:58 · sessao 90cd35a5061a · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 5 | lista 6 | proximo: voltar os achados ao Ronald | onde: app/chamados/services/painel.py:511

## 1. Os nove bloqueios anteriores

| Item | Veredito | Conferência |
|---|---|---|
| B1 | **CURADO** | Mensagens admite também o verbo `None`, com o mesmo recorte da fila padrão. `app/chamados/services/painel.py:239-243`, `:333-351` |
| B2 | **FALTA** | Os três escritores indicados foram corrigidos. Sobrou outro escritor de nota automática no nome do colaborador. `app/chamados/models.py:2839` |
| B3 | **CURADO** | A resposta abaixo de 300 atualiza a lista, inclusive quando o envelope anuncia erro. `app/templates/chamados/painel_gestao.html:363-368` |
| B4 | **CURADO** | O escritor toma a hora antes do cálculo. O comportamento periódico foi mantido conforme a decisão. `app/core/management/commands/lavrar_badge_navbar.py:39`, `:94` |
| B5 | **FALTA** | Curados o encerrado comum e a segunda devolução consecutiva. Ficou sem Devolver o chamado vivo cujo prazo de arquivamento venceu. `app/chamados/views_arquivar.py:86-108`, `:202-203` |
| B6 | **FALTA** | O filtro e o retorno à página foram restaurados. Surgiu abertura involuntária da conversa na troca de modo. `app/templates/chamados/painel_gestao.html:397-403`, `:637-652` |
| B7 | **CURADO** | As funções voltaram à gaveta. Mensagens depende do número entregue pelo servidor. `app/templates/chamados/partials/_busca_arquivados.html:5-8`, `:72-89`, `app/templates/chamados/painel_gestao.html:46` |
| B8 | **CURADO** | A normalização passou para `montar_qs_filtrado`, chamada também pela cobrança. `app/chamados/services/painel.py:118`, `app/chamados/views_cobrar.py:163-174` |
| B9 | **FALTA** | Há nova prova de navegador com 6.000 chamados. A medição final de todas as trocas de pílula permanece incompleta no dado fornecido [nao verificado]. |

## 2. Bloqueios restantes

### 1 — B2. Ainda aparece nota automática como fala humana

O pedido de correção do questionário escreve um texto fixo do sistema com `autor_tipo='colaborador'` e origem vazia. O seletor da última mensagem admite esse texto. `app/chamados/models.py:2839`, `app/chamados/services/painel.py:511-517`.

**Caminho de produção:** solicitação de correção pelo aplicativo ou pela web, seguida da abertura da Central. `app/api/views.py:2672-2694`, `app/chamados/views.py:1493-1514`.

**Conserto:** identificar a origem automática nesse escritor e tratar seu prefixo legado no seletor. `app/chamados/models.py:2839`, `app/chamados/services/painel.py:514-517`.

### 2 — B5. Chamado vivo guardado perde a possibilidade de voltar

Ao vencer o prazo, o juiz classifica o chamado como Histórico e continua retirando-o da lista padrão. A busca de Arquivados encontra esse chamado, porém só oferece Devolver aos vivos com prazo futuro. `app/chamados/services/verbos.py:48-51`, `app/chamados/services/painel.py:344-348`, `app/chamados/views_arquivar.py:184-203`.

**Caminho de produção:** arquivamento por prescrição, passagem do prazo e busca pela gaveta. `app/chamados/management/commands/arquivar_prescritos.py:94`, `app/chamados/views_arquivar.py:173-207`.

**Conserto:** oferecer Devolver também ao vivo que conserva o silêncio vencido e permanece fora da lista pelo juiz. A porta já aceita essa situação. `app/chamados/views_arquivar.py:89-98`, `:202-203`.

### 3 — B6. Trocar de modo pode marcar mensagem como lida involuntariamente

A troca entre Detalhada e Resumo agora transporta o filtro por colaborador para a URL. A abertura da página interpreta esse filtro como ordem para abrir o fio. `app/templates/chamados/painel_gestao.html:397-403`, `:439-448`, `app/chamados/templatetags/chamados_tags.py:26-32`.

**Caminho de produção:** clicar numa linha detalhada, fechar sua conversa, receber nova mensagem e trocar para Resumo. A troca chama o modal e carimba as mensagens como lidas. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:637-644`, `app/chamados/views.py:1029-1040`.

**Conserto:** distinguir na entrada o filtro por pessoa do pedido explícito de abertura do fio. `app/chamados/templatetags/chamados_tags.py:26-32`, `app/templates/chamados/painel_gestao.html:439-448`.

### 4 — Aviso falso na conversa

A resposta bem-sucedida de uma abertura aposentada é descartada. Sua falha, entretanto, continua podendo acender o aviso na conversa atual. O aviso afirma que o chamado ou a pergunta está indisponível, inclusive quando houve apenas falha de comunicação. `app/templates/chamados/painel_gestao.html:284`, `:503-525`.

**Caminho de produção:** abrir A, abrir B antes do retorno de A, receber B corretamente e depois receber uma falha de A. O tratamento da falha de A altera a conversa de B. `app/templates/chamados/painel_gestao.html:497-525`.

**Conserto:** conferir a identidade da abertura também no tratamento de falha e apresentar mensagem própria de falha de carregamento. `app/templates/chamados/painel_gestao.html:503-525`.

### 5 — B9. Pronto parcialmente demonstrado

O anexo x_6 informa navegador em duas larguras, oito fotos e estes tempos finais:

| Operação | Comum | Pior |
|---|---:|---:|
| Abrir | 0,397 s | 0,568 s |
| Mensagens | 0,232 s | 0,399 s |
| Decidir | 0,233 s | 0,419 s |

As três operações informadas atendem ao teto de tempo. Faltam no dado os tempos finais de Validar, Cobrar e da abertura de Arquivados, a conferência das fotos e os registros do RED anterior à cura [nao verificado].

**Conserto:** completar a prova do item 3g no código final, cobrindo as operações restantes. O teste de consultas já percorre essas seleções. `app/chamados/tests/test_central_rapida.py:96-118`.

## 3. Conferência dos caminhos delicados

- **B3 — CURADO.** O swap da lista termina em `aplicarFiltros`. O novo pedido é disparado pelos alvos do fio e do lote. Não há recursão da lista nesse listener. `app/templates/chamados/painel_gestao.html:363-368`.
- **B5 — CURADO quanto à repetição.** A porta relê sob trava, recusa o vivo sem silêncio e retorna antes da nota de resgate. Uma reabertura bem-sucedida também limpa a via de encerramento. `app/chamados/views_arquivar.py:58-108`, `app/chamados/models.py:1560-1567`, `:280-282`.
- **B6 — CURADO quanto ao filtro.** A linha abre o fio e chama `filtrarPorColab`. A limpeza restaura página e rolagem. O teste passou a impor que a primeira lista chegue antes do retorno do fio. A garantia da rolagem com a ordem inversa permanece [nao verificado]. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:637-652`, `app/chamados/tests/test_smoke_central_limpa.py:114-119`.
- **B7 — CURADO quanto à compatibilidade pedida.** A gaveta ativa suas funções no primeiro gesto, impede a duplicação do clique e condiciona a atualização da Central à existência do handler. `app/templates/chamados/partials/_busca_arquivados.html:5-8`, `:77-91`.

## 4. B2 — Demais escritores e leitores

Além dos cinco escritores corrigidos, encontrei estes chamadores com autor colaborador e origem vazia:

| Escritor | Local |
|---|---|
| Solicitação de correção | `app/chamados/models.py:2839` |
| Regularização de retorno | `app/ponto/services/regularizacao.py:137-139` |
| Solicitação de autorização | `app/ponto/services/triagem_batida.py:371` |
| Resposta de pergunta | `app/chamados/services/disputa_emissao.py:1828` |
| Declarações | `app/chamados/services/declaracao_texto.py:224`, `:464-466` |
| Resposta tardia | `app/chamados/services/resposta_tardia.py:53-54` |
| Solicitação de benefício | `app/colaboradores/views.py:2350` |
| Abertura pelo colaborador | `app/api/views.py:2149` |
| Resposta livre do detalhe | `app/chamados/services/acoes_chamado.py:354-355` |

A mudança preserva a origem vazia nesses chamadores. `app/chamados/services/nota.py:75-94`.

**CURADO quanto aos leitores existentes:**

- Mensagens do DP no aplicativo exigem simultaneamente `autor_tipo='dp_rh'` e origem `pessoa`. `app/chamados/services/pergunta_no_app.py:134-150`, `app/api/views.py:1129`.
- Meus Arquivados seleciona o legado de origem nula especificamente do DP/RH. `app/chamados/views_arquivar.py:220-224`.
- A leitura pelo DP continua baseada em autor colaborador e `lido_dp_em`. `app/chamados/views.py:1040`, `app/chamados/services/nota.py:131-136`.

Não encontrei consumidor de relatório ou exame da madrugada que dependa da origem nula de um autor colaborador [nao verificado].

## 5. B4 — Quem decide pela idade de `lavrado_em`

| Leitor | Efeito da mudança |
|---|---|
| Navbar | A idade exibida passa a incluir o tempo do cálculo. `app/core/context_processors.py:122-135`, `app/templates/base.html:164` |
| Auditor S7c | O limite de 900 segundos passa a contar desde o início da leitura. `app/chamados/management/commands/auditar_invariantes_chamados.py:1279-1283` |
| Inteligência | Lê o payload, sem consultar a idade. `app/inteligencia/views.py:118-119` |

O escritor está programado a cada cinco minutos. `app/config/crons.py:436`. A ocorrência efetiva de alerta S7c causado pela duração do cálculo permanece [nao verificado].

## 6. LISTA — 6 itens

1. **L1 anterior, parcialmente curado.** `atribuido_a` entrou no `select_related`. Permanecem contagens antigas na abertura completa. `app/chamados/services/painel.py:101-104`, `:212-229`.
2. **L3 anterior.** Raio-X continua recebendo `mensagens` como verbo, com seleção geral de acionáveis. `app/templates/chamados/painel_gestao.html:607-611`, `app/chamados/views.py:1688-1690`.
3. **L4 anterior.** Permanece saldo de foco e rolagem nas substituições da lista. `app/templates/chamados/painel_gestao.html:304-312`, `:645-652`.
4. **B2, canto admitido pelo limite de duas linhas.** A resposta livre do detalhe ainda pode perder a apresentação de frase humana idêntica a uma das frases legadas, pois grava origem vazia. `app/chamados/services/acoes_chamado.py:354-355`, `app/chamados/services/painel.py:514-517`.
5. **B5, gaveta desatualizada após recusa.** Quando outro operador já devolveu o chamado, a frase de recusa aparece, mas o botão permanece até nova busca. `app/chamados/views_arquivar.py:89-91`, `app/templates/chamados/partials/_busca_arquivados.html:87-91`.
6. **L-111.** As rotas de arquivamento individual e em lote continuam registradas. Chamador de interface restante [nao verificado]. `app/chamados/urls.py:41-43`, `app/chamados/views_arquivar.py:29`, `:113`.

O L2 anterior está **CURADO**. Os órfãos `__qcSticky`, `RESUMO_ON`, `montarResumo` e `colapsarNomes` foram retirados nos patches apresentados. `app/templates/chamados/partials/_lista_chamados.html:143-150`, `app/templates/chamados/painel_gestao.html:379-415`.

## 7. Testes e teto [nao verificado]

Os testes da volta ampliaram a cobertura de mensagens sem verbo, normalização da busca, origem da fala, idade do placar, consultas na detalhada, recusa com escrita e devolução repetida. `app/chamados/tests/test_central_rapida.py:96-198`, `app/chamados/tests/test_smoke_central_limpa.py:101-153`.

O anexo x_6 registra que os dois mutantes inicialmente sobreviventes, `d2b` e `c7c`, passaram a cair após o reforço dos testes. Execução independente [nao verificado]. [nao verificado]

Minha contagem das linhas adicionadas nos patches x_4 e x_5, excluindo cabeçalhos:

| | Adições | Teto | Saldo |
|---|---:|---:|---:|
| Produto | **350** | 350 | 0 |
| Teste | **450** | 450 | 0 | [nao verificado]

**DIFERE quanto à possibilidade de nova cura dentro do aval.** Ambos os tetos estão esgotados. A conferência contra o histórico Git real ficou indisponível porque a cópia não contém `.git` [nao verificado].

O pouso fica retido pelos cinco achados, seguindo o princípio de `CLAUDE.md:166-172`. Outra volta precisa da palavra do Ronald diante do teto esgotado [aval x_1]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 04:57 · sessao 55e0cb6ad99d · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 11 | lista 6 | proximo: primeira volta de consertos e RED | onde: app/core/intake_operador.py:162

O maior problema está na conferência dos campos pelo core. Uma volta do modelo pode aproveitar uma pessoa de uma ação anterior, escolher datas de outro assunto e preparar uma ação que o administrador não pediu. `app/core/intake_operador.py:162-217`

A prova fornecida registra 72 testes verdes na última versão e 51 defeitos plantados detectados. A execução independente e o hash Git estão [nao verificado]. A cópia não contém os metadados Git necessários para conferir o diff diretamente. [nao verificado]

## Bloqueios

### B1 — Prévia com a pessoa errada

**Frase:** em uma fixture com João e Maria ativos, pedir uma troca para João sem data. Em seguida, pedir uma troca para Maria com data.

**Caminho:** `_preparar` reaproveita o estado anterior pela igualdade da intenção. Uma vez preenchido `colab`, ignora os novos candidatos e conserva a pessoa anterior. A prévia usa João. `app/core/intake_operador.py:162-186`, `app/core/views_ia.py:469-497`

Também há erro possível com um nome que é parte de outro, por exemplo Ana e Mariana. `_cabe` aceita uma palavra contida em outra. `app/core/intake_operador.py:75-77`

**Conserto:** conferir novamente o destinatário quando a frase nomeia uma pessoa. Exigir correspondência inequívoca antes de reutilizar a pessoa ou os campos anteriores. RED com duas pessoas ativas e duas ações sucessivas da mesma classe.

### B2 — Campos aceitos fora do contexto

**Frase:** consultar uma data e, em seguida, pedir férias sem informar o início.

**Caminho:** `_preparar` reúne as datas de até doze frases, inclusive consultas e ações encerradas. Também aceita qualquer dessas datas como início ou âncora. `app/core/intake_operador.py:188-205`, `app/core/intake_operador.py:240`

Uma solicitação de falta entre o dia 5 e o dia 10, escrita como “do dia 5 ao dia 10”, pode produzir somente os extremos. O separador `ao` não é reconhecido como intervalo. `app/core/intake_operador.py:21-30`, `app/core/intake_operador.py:46-50`

**Conserto:** vincular a evidência à ação e ao campo correspondente. Resolver intervalos completos e perguntar quando a leitura for ambígua. RED por campo, incluindo datas conflitantes de assuntos anteriores.

### B3 — Visibilidade de dados guardados

**Frase:** retomar uma consulta depois de uma alteração no conjunto de pessoas que o usuário pode visualizar.

**Caminho:** a memória de pessoas é filtrada novamente, mas o estado anterior só é removido se tiver `colab` preenchido. Uma ambiguidade guardada pode conter nomes antigos e reaparecer no lembrete. `app/core/intake_operador.py:241-247`, `app/core/intake_operador.py:331-332`, `app/core/intake_conversa.py:34-40`

**Conserto:** renovar a autorização de todos os alvos e dados guardados antes de usá-los. RED com mudança de visibilidade entre turnos, inclusive com ambiguidade pendente.

### B4 — A ação não tem conferência de origem

**Frase:** “existe maria souza”.

**Caminho:** uma volta que escolhe uma ação de escrita pode preparar uma proposta para a própria pessoa consultada. O core verifica a permissão e os campos, mas não verifica se o administrador efetivamente pediu aquela ação. A declaração de falta ou folga deriva inclusive o tipo da ação escolhida pelo modelo. `app/core/intake_operador.py:149-161`, `app/core/intake_operador.py:190-207`

A instrução de tratar texto das buscas como dado está no prompt. O teste da ordem no nome tenta preparar para outra pessoa, exercitando principalmente a conferência do destinatário. `mensageria/nucleo/operador.py:21-35`, `app/core/tests/test_ia_operador.py:141-148`

**Conserto:** exigir evidência do pedido de ação no turno do administrador ou na ação em curso. RED com consulta legítima, pessoa correta e ação indevida sugerida pelo modelo.

### B5 — CPF e telefone podem chegar ao modelo

**Frase:** procurar uma pessoa pelo CPF informado pelo administrador.

**Caminho:** a pergunta e o histórico seguem como texto bruto para a mensageria, que os incorpora à mensagem enviada ao modelo. A projeção dos resultados da busca exclui CPF e telefone, mas a entrada não os mascara. `app/core/intake_operador.py:120-123`, `app/core/intake_operador.py:252-255`, `mensageria/nucleo/operador.py:71-82`, `mensageria/nucleo/operador.py:118-125`

**Conserto:** resolver documentos pelo core e transportar referências apropriadas. Conferir também os dados pessoais do histórico. RED inspecionando a mensagem efetivamente entregue ao modelo.

### B6 — O prazo de doze segundos não é garantido

**Frase:** uma consulta com buscas concluídas, seguida de demora ou erro da mensageria.

**Caminho:** o prazo é conferido antes das chamadas e buscas. Uma operação local já iniciada pode ultrapassá-lo. Uma falha antes do vencimento ou duas respostas tortas descartam a resposta parcial e retomam o caminho antigo. `app/core/intake_operador.py:235-295`

Além disso, `_cabe` realiza buscas auxiliares pelas palavras vizinhas, fora do contador das cinco buscas. `app/core/intake_operador.py:89-91`

**Conserto:** aplicar o orçamento às operações efetivas, conservar resultados parciais nas falhas e contabilizar as buscas auxiliares. RED com demora dentro de uma busca e erro após resultado válido.

### B7 — Consumo concorrente da proposta sem prova suficiente

**Frase:** confirmar a mesma proposta simultaneamente em duas abas.

**Caminho:** a proposta é lida da sessão, retirada e aplicada. A operação inteira não possui garantia explícita de consumo único no ponto de entrada. O bloqueio do botão é local à página. `app/core/views_ia.py:914-930`, `app/templates/core/_copiloto.html:186-206`

A duplicação efetiva da escrita depende do escritor e está [nao verificado].

**Conserto:** assegurar consumo único da proposta e testar duas requisições concorrentes contra o escritor real. A prova atual cobre dois cliques na mesma página. `app/core/tests/test_smoke_operador_botoes.py:95-100`

### B8 — Medição anterior à construção

As trinta frases com buscas, a mediana até a prévia e a realização da medida antes da construção não foram demonstradas. [nao verificado]

**Conserto:** apresentar o registro datado exigido pelo item (7).

### B9 — Prova dos 100 pedidos

A lista própria dos cem pedidos, a comparação dos professores e as duas notas ainda estão [nao verificado]. O dado informa que as rodadas serão realizadas depois desta leitura.

**Conserto:** concluir a entrega do item (8) antes do pouso. [nao verificado]

### B10 — Escada dos dentes incompleta

O documento continua dizendo que a definição da escada está pendente. O gerador continua emitindo esse texto, e a tabela ainda não atribui degraus às classes. `app/docs/HAIKU-DENTES.md:9-24`, `bin/gerar_haiku_dentes.py:146-164`

**Conserto:** aplicar as seis definições do aval ao gerador e regenerar o documento.

### B11 — Entregas obrigatórias pendentes de comprovação

A linha própria da obra, o registro do professor noturno, o relatório da madrugada com nota, o Aviso ao Ronald com três pedidos e a suíte inteira da obra estão [nao verificado]. [nao verificado]

**Conserto:** reunir os registros obrigatórios do Pronto. A afirmação fornecida de que o exame já está no ar é aceita para esta leitura, com nota e identidade da revisão [nao verificado].

## Aval, item por item

| Item | Veredito | Fundamentação |
|---|---|---|
| 1. Entrada | DIFERE | Entrada antes dos gatilhos, confirmação e cancelamento fora do modelo. A confiança na ação escolhida e a concorrência permanecem pendentes. `app/core/views_ia.py:914-967` |
| 2. Quem busca | DIFERE | Direito e escopo na consulta inicial corretos. Memória ambígua precisa de nova autorização. `app/core/intake_operador.py:112-147`, `app/core/intake_operador.py:241-247` |
| 3. Preparar | DIFERE | Reutiliza o caminho existente, mas mistura evidência e ações. B1–B4. `app/core/intake_operador.py:149-217` |
| 4. Atitude | DIFERE | A instrução contém as regras aprovadas. A conferência do nome e a pergunta de todos os campos faltantes divergem. `mensageria/nucleo/operador.py:21-35`, `app/core/views_ia.py:481-486` |
| 5. Mostrar buscas | DIFERE | As linhas são construídas pelo core. Os horários da busca são exibidos sem conferir se foram escritos pelo administrador. `app/core/intake_operador.py:96-110` |
| 6. Falha | DIFERE | Recuo existente, orçamento incompleto e perda de achados. B6. `app/core/intake_operador.py:250-295` |
| 7. Medida | FALTA | [nao verificado] |
| 8. Prova | FALTA | [nao verificado], rodadas anunciadas para depois desta leitura. |
| 9. Bloqueios | DIFERE | Há testes e defeitos plantados, com lacunas B1–B4 e B7. `app/core/tests/test_ia_operador.py:92-156` |
| 10. Escada | FALTA | `app/docs/HAIKU-DENTES.md:9-24` |
| 11. Exame | FALTA | No ar segundo o dado fornecido. Relatório com nota [nao verificado]. |
| Registrar | FALTA | Registros específicos [nao verificado]. |
| Teto | CUMPRE | Contagem dos patches abaixo. Identidade do diff Git [nao verificado]. |
| Proibido | DIFERE | O modelo e os escritores foram preservados nos patches apresentados. Conferência de dados insuficiente e alterações em dois arquivos de teste de `ponto/`. `mensageria/nucleo/operador.py:122`, `app/core/views_ia.py:162-177`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:132`, `app/ponto/tests/test_aviso_abono_dia_trabalhado.py:37` |
| Pronto | FALTA | B8–B11. Caso de origem com prova fornecida e execução independente [nao verificado]. |

## 1. Os seis pontos do item (9)

| Regra | Guarda existente | Teste e lacuna | [nao verificado]
|---|---|---|
| Gravar somente com sim | Despacho da escrita após confirmação. `app/core/views_ia.py:914-930` | `test_sem_sim_nada_grava`, h01. Concorrência B7. `app/core/tests/test_ia_operador.py:92` |
| Pessoa certa | Conferência de candidatos e ativo único. `app/core/intake_operador.py:168-186` | `test_pessoa_diferente_da_pedida`, h02. Não cobre a reutilização indevida de pessoa já escolhida. `app/core/tests/test_ia_operador.py:96` |
| Campo com evidência | Referências guardadas e leitura determinística dos valores. `app/core/intake_operador.py:187-217` | Testes de referência, data, número e `<UNKNOWN>`, h03, h15–h17. Não cobrem mistura entre assuntos. `app/core/tests/test_ia_operador.py:103-124` |
| Visibilidade | Interseção antes de contar e listar. `app/core/intake_operador.py:116-123` | `test_busca_e_previa_respeitam_visibilidade`, h04. Não cobre mudança de escopo durante a conversa. `app/core/tests/test_ia_operador.py:125` |
| Ato recusado pela tela | Mesmo juiz da troca de escala e recusa sem proposta. `app/core/views_ia.py:1027-1037` | `test_juiz_da_tela_recusa`, h05. Prova da recusa na troca, não uma prova nova individual das oito ações. `app/core/tests/test_ia_operador.py:334` |
| Texto do colaborador como dado | A consulta de cobrança extrai apenas a quantidade de pendências. `app/core/intake_operador.py:137` | `test_resposta_do_colaborador_e_dado`, h06, e teste do nome. Falta provar que dados de busca não determinam uma ação indevida para a pessoa correta. `app/core/tests/test_ia_operador.py:141-156` |

Os resultados dos mutantes indicados são os de x_5, com execução independente [nao verificado].

## 2. A pessoa certa

| Caso | Resultado da leitura |
|---|---|
| Nome pela metade | Aceito quando há candidato único ativo. `app/core/tests/test_ia_operador.py:427` |
| Nome contido em outro | Correspondência por substring pode escolher indevidamente. B1. `app/core/intake_operador.py:75-77` |
| Dois ativos | Pergunta se ambos permanecerem nos candidatos. `app/core/intake_operador.py:180-186` |
| Homônimo desligado | Escolhe o único ativo e informa o outro visível. `app/core/views_ia.py:508-516` |
| Acento | Normalização existente reutilizada. `app/core/busca.py:54-65` |
| Palavra comum | `_dito` compara palavras e tolera erro de letra sem determinar sua função na frase. `app/core/intake_operador.py:52-67` |
| Apelido | Não há resolução por cadastro de apelidos neste caminho. `app/core/intake_operador.py:69-77` |
| “Ela” e “nela” | Podem recuperar todos os candidatos guardados, inclusive de assuntos anteriores. `app/core/intake_operador.py:178-179`, `app/core/intake_operador.py:194-195` |
| Pessoa fora do escopo | A busca direta não a conta. A memória anterior precisa do conserto B3. `app/core/intake_operador.py:116-118`, `app/core/intake_operador.py:241-247` |

A reprodução mais direta para RED é a mudança de João para Maria durante uma ação incompleta da mesma classe, descrita em B1.

## 3. A data certa

| Caso | Resultado |
|---|---|
| Virada de ano | Férias futuras e troca com diferença superior a 60 dias avançam o ano. `app/core/intake_operador.py:35-45` |
| Dia sozinho | Reconhecido quando escrito isoladamente ou precedido de “dia”. `app/core/intake_operador.py:21-22` |
| Dia da semana | Próximo para a maioria das ações, anterior ou atual para falta e ausência. `app/core/intake_operador.py:26-27` |
| Semana que vem | Segunda-feira seguinte. `app/core/intake_operador.py:26` |
| Intervalo | Preenchimento entre extremos quando reconhece `a` ou `ate`. `app/core/intake_operador.py:30-48` |
| Do dia 5 ao dia 10 | Pode aceitar somente os extremos. `app/core/intake_operador.py:30-31` |
| Data passada | Para troca, aplica tolerância de 60 dias. Para falta e ausência, permite data futura até sete dias. `app/core/intake_operador.py:38-45` |
| Número que não é data | A expansão de números unidos por `e` ou vírgula pode interpretar quantidades como dias do mês. `app/core/intake_operador.py:24` |

O erro mais grave é permitir que uma data de consulta anterior seja usada em uma ação nova sem data. `app/core/intake_operador.py:188-205`

## 4. O sim

- A proposta individual usa o identificador da ação. A de lote recebe identificador sorteado. `app/core/views_ia.py:155-159`, `app/core/views_ia.py:502-505`
- Clique antigo com identidade diferente é recusado antes de aplicar ou cancelar. Os dois caminhos têm testes próprios. `app/core/views_ia.py:914-917`, `app/core/tests/test_ia_operador.py:382-386`
- A validade é de dez minutos. Uma nova pergunta elimina a proposta anterior. `app/core/views_ia.py:94`, `app/core/views_ia.py:121-126`, `app/core/views_ia.py:931-934`
- Dois cliques na mesma página são bloqueados. Duas requisições concorrentes permanecem em B7. `app/templates/core/_copiloto.html:186-206`
- O sim digitado continua sem identidade de proposta, conforme P-2. Pode referir-se à proposta mais recente da outra aba. `app/core/views_ia.py:916-923`
- O lote guarda as referências da fila e reclassifica os itens no momento da aplicação. `app/core/views_ia.py:145-159`, `app/chamados/services/validacao.py:1325-1334`

## 5. Sessão

A chave `operador_ia` guarda textos das últimas doze frases, pessoas, escalas, períodos e horário da última interação. Os achados são reinicializados quando uma nova frase chega após trinta minutos. `app/core/intake_operador.py:12`, `app/core/intake_operador.py:237-244`

O cancelamento elimina a memória. O sim consome a proposta. O estado `intake_ia` não tem conferência própria de prazo. `app/core/views_ia.py:241-243`, `app/core/views_ia.py:919`, `app/core/views_ia.py:941-957`

A sessão usa o banco e o logout chama `django.contrib.auth.logout`. A comprovação da troca de usuário em duas abas ou no navegador real está [nao verificado]. `app/config/settings/base.py:144`, `app/core/views.py:85-90`

## 6. Prazo e cinco buscas

A sexta ferramenta de busca recebe limite, conforme teste h07. A consulta auxiliar de palavras vizinhas não entra nessa contagem. `app/core/intake_operador.py:274-281`, `app/core/intake_operador.py:89-91`, `app/core/tests/test_ia_operador.py:158-167`

O orçamento nominal somado ao caminho antigo pode chegar a **77 segundos** (12 + 60 + 5). Não há teto absoluto demonstrado, pois as operações locais e os timeouts HTTP não são interrompidos pelo relógio externo do operador. `app/core/views_ia.py:26`, `app/core/views_ia.py:37-47`, `app/core/views_ia.py:968-980`

## 7. Caminho de hoje

Mensageria antiga com 404, desligada com 503 e erro de comunicação retornam ao caminho anterior. `app/core/intake_operador.py:250-258`, `mensageria/nucleo/views.py:177-190`

A conversa comum escolhida pelo operador passa diretamente a `/api/perguntar/`, evitando os gatilhos. Entretanto, suprime a guarda de proposta que esse caminho antes possuía. A equivalência texto por texto está [nao verificado]. `app/core/views_ia.py:960-990`

## 8. Modelo, log e diário

- Busca de pessoa devolve nome, referência, situação, posto e escala. `app/core/intake_operador.py:120-123`
- CPF e telefone presentes na frase ou histórico podem chegar ao modelo. B5.
- Resposta textual do colaborador não integra o resultado novo de cobrança. `app/core/intake_operador.py:136-139`
- O log de indisponibilidade do operador registra a classe da exceção. `app/core/intake_operador.py:256-257`
- O diário registra queda HTTP da IA com pergunta mascarada para CPF, motivo e eixo. Não há gravação equivalente de formato torto. `mensageria/nucleo/views.py:185-190`, `mensageria/nucleo/diario.py:72-81`, `mensageria/nucleo/diario.py:132-151`
- A trilha registra identidade da ação, intenção, fase e informação adicional, associadas ao colaborador. `app/core/intake_conversa.py:79-87`

## 9. Permissão

Quem não possui qualquer direito das oito ações recebe `sem_permissao` na busca, sem consulta de pessoa. O teste específico existe. `app/core/intake_operador.py:273-279`, `app/core/tests/test_ia_operador.py:212-220`

A prévia nova verifica o direito da ação antes de prosseguir. A busca inicial de pessoa cruza o universo visível antes de contar. `app/core/intake_operador.py:151-152`, `app/core/intake_operador.py:116-123`

B3 cobre a autorização da memória. O alcance geral do chat antigo permanece registrado na obra dona desse problema. `app/docs/BACKLOG.md:833`

## 10. Tela e ordens de subida

- Botões e linhas de busca usam `textContent`. A prévia usa `createTextNode`, com a mesma propriedade de exibição literal do texto. `app/templates/core/_copiloto.html:159-179`
- Altura mínima de 36 px, disposição lado a lado, remoção dos botões antigos e trava durante requisição. `app/templates/core/_copiloto.html:170-206`
- O teste Chromium confere 375 px, texto, identidade enviada e uma gravação. `app/core/tests/test_smoke_operador_botoes.py:70-93`
- Core antes da mensageria recua diante do endpoint ausente. Mensageria antes do core preserva o endpoint antigo. Página antiga continua podendo enviar o sim digitado. `app/core/intake_operador.py:250-258`, `mensageria/nucleo/views.py:123-159`, `app/core/tests/test_ia_operador.py:402-408`

Subida real nas duas ordens e página antiga atravessando a recarga estão [nao verificado].

## 11. `candidatas`

O outro chamador de produto encontrado é `_avancar_intake`, com apenas o termo. Os filtros opcionais de horário são neutros quando ausentes. A correspondência por código, nome, descrição e ciclo continua disponível. `app/core/views_ia.py:458-468`, `app/colaboradores/services/troca_pelo_chat.py:18-36`

## 12. Testes antigos [nao verificado]

A maioria das alterações introduz `sem_operador`, preservando o corpo dos testes do caminho anterior. `app/core/tests/ia_acao_de_teste.py:8`

Há duas flexibilizações adicionais de `assert_called_once()` para `assert_called()`. Continuam provando que o usuário chega ao serviço, mas deixam de provar a quantidade de chamadas. `app/core/tests/test_ia_perguntar_rbac.py:82`, `app/core/tests/test_ia_perguntar_rbac.py:161`

## 13. L-111 e leitores paralelos

- `_colab_da_frase` e `_periodo_do_colab` não tiveram chamador identificado na pesquisa da cópia. São funções anteriores à obra. `app/core/views_ia.py:246`, `app/core/views_ia.py:285`
- O novo `datas` é leitor paralelo a `data_da_frase`, `data_da_troca` e `dias_da_frase`. A decisão H-8 autoriza essa leitura nova, mas as divergências semânticas precisam de conserto. `app/core/intake_operador.py:16-50`, `app/core/intake.py:280`, `app/core/intake.py:327`, `app/

[truncado em 20000 de 22288 caracteres]

## 30/12 04:57 · sessao 77b83ff112dd · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: achado | proximo: completar o elenco, conferir as incompatibilidades do gabarito e rodar a prova | onde: app/core/intake_operador.py:21

O roteiro mantém os dois prazos. São 12 segundos na entrada do produto e 60 segundos para cada pedido da prova, incluindo eventual repetição. A execução é sequencial para utilizar a mesma conexão do `TestCase` e enxergar as fixtures criadas em `setUpTestData`. [app/core/intake_operador.py:232] [não verificado quanto ao tempo efetivo]

**Há cinco pedidos de x_2 cujo gabarito conflita com o leitor atual, independentemente da qualidade do Haiku.**

| Pedido | Impedimento | Onde |
|---|---|---|
| 1 | `hj` não é reconhecido. A escala identificada somente pelo horário também não passa pela conferência do campo. | app/core/intake_operador.py:21,192-198 |
| 4 | `papel do medico` não identifica um tipo de ausência do catálogo. | app/core/intake.py:359-373 |
| 6 | `agora` não é reconhecido como data. | app/core/intake_operador.py:21 |
| 8 | Para declarar folga, `domingo` é interpretado como 03/01/2027. | app/core/intake_operador.py:27 |
| 11 | `falecimento` não corresponde ao código ou rótulo de licença-luto. | app/core/intake.py:359-373; app/ponto/catalogo/ausencias.py:98 |

Esses pedidos devem continuar na prova. A comparação precisa registrar a divergência efetivamente produzida pelo core. [x_6, item 8]

## 1. `prova100_core.py`

```python
# prova100_core.py
import datetime as dt
import json
import re
import socket
import threading
import time
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path
from queue import Queue, Empty
from types import SimpleNamespace
from unittest.mock import patch
from zoneinfo import ZoneInfo

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.test import Client, TestCase
from django.urls import reverse
from django.utils import timezone
from freezegun import freeze_time

# app/core/tests/test_ia_operador.py:22-48
from colaboradores.models import Empresa, Praca, Posto, Colaborador
from escala.models import TipoEscala, EscalaColaborador
from ferias.models import PeriodoAquisitivo
from chamados.models import ChamadoColaborador, DisputaSupervisao, PerguntaDisputa
from chamados.models import perguntas_respondidas_a_validar
from chamados.services.cobranca import checar_cobranca
from ponto.models import Batida
from core import intake_operador as op, views_ia as via

HOJE = dt.date(2026, 12, 29)
D = dt.timedelta
TZ = ZoneInfo('America/Sao_Paulo')


def cpf_ficticio(ref):
    # Algoritmo: app/colaboradores/models.py:12-37
    s = f'{700000000 + int(ref[1:]):09d}'
    for peso in (10, 11):
        r = sum(int(n) * (peso-i) for i, n in enumerate(s)) % 11
        s += str(0 if r < 2 else 11-r)
    return s


def vazio(v):
    return v is None or v == '' or v == []


class Ponte(HTTPServer):
    ativo = None


class Porta(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def responder(self, dados):
        b = json.dumps(dados, default=str).encode()
        self.send_response(200)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(b)))
        self.end_headers()
        self.wfile.write(b)

    def do_POST(self):
        srv = self.server
        arg = json.loads(self.rfile.read(int(self.headers['Content-Length'])))

        if self.path == '/fim' and srv.ativo is None:
            srv.pedidos.put(None)
            return self.responder({'ok': True})

        if self.path == '/pedido' and srv.ativo is None:
            srv.ativo = SimpleNamespace(
                id=arg['id'], frase=arg['frase'], saida=Queue(), entrada=Queue()
            )
            srv.pedidos.put(srv.ativo)
        elif (self.path == '/volta' and srv.ativo is not None
              and arg['id'] == srv.ativo.id):
            srv.ativo.entrada.put(arg)
        else:
            return self.responder({'erro': 'protocolo'})

        evento = srv.ativo.saida.get(timeout=60)
        if 'fim' in evento:
            srv.ativo = None
        self.responder(evento)


# 10h de Londrina = 13h UTC.
# app/config/settings/base.py:95
# app/core/tests/test_selo_performance.py:293
# app/core/tests/test_replay_credenciais.py:29
@freeze_time('2026-12-29 13:00:00', real_asyncio=True, tick=True)
class Prova100(TestCase):
    @classmethod
    def setUpTestData(cls):
        # app/config/settings/ci.py:5-17
        assert connection.settings_dict['HOST'] == 'juliani_db_test'
        assert connection.settings_dict['NAME'] == 'test_juliani'

        elenco = json.loads(Path('/troca/elenco.json').read_text())
        pessoas, escalas = elenco['pessoas'], elenco['escalas']

        # Exige o x_1 íntegro, pois o raspado contém apenas P01-P24.
        assert len(pessoas) == 32 and len(escalas) == 9
        assert len({p['ref'] for p in pessoas}) == 32
        assert all('[nome]' not in p['nome'] for p in pessoas)

        cls.user = get_user_model().objects.create_user(
            'prova100', is_staff=True, is_superuser=True
        )
        # app/core/tests/test_ia_operador.py:25-41
        emp = Empresa.objects.create(
            razao_social='Empresa ficticia prova100',
            cnpj='11222333000196', ativa=True
        )
        praca = Praca.objects.create(
            nome='Londrina', cidade='Londrina', estado='PR'
        )
        postos = {
            nome: Posto.objects.create(nome=nome, empresa=emp, praca=praca)
            for nome in sorted({p['posto'] for p in pessoas})
        }

        cls.escalas, cls.pessoas, cls.periodos = {}, {}, {}
        cls.cpfs = {}
        for e in escalas:
            # app/escala/models.py:103-113,173-200,955-991
            te = TipoEscala.objects.create(
                codigo=e['codigo'], descricao=e['nome'],
                template_nome=e['nome'], tipo_ciclo=e['ciclo'],
                tipo_base='12x36' if e['ciclo'] == '12x36' else 'comercial',
                hora_inicio=dt.time.fromisoformat(e['entra']),
                hora_fim=dt.time.fromisoformat(e['sai']),
                noturno=e['entra'] > e['sai'],
                intervalo_duracao_min=60,
                folga_dia_semana='6' if e['ciclo'] == '6x1' else '',
                is_template=True, editavel=True,
            )
            cls.escalas[e['ref']] = te

        for p in pessoas:
            ref = p['ref']
            cpf = cpf_ficticio(ref)
            cls.cpfs[ref] = cpf
            c = Colaborador.objects.create(
                cpf=cpf, nome=p['nome'], empresa=emp,
                posto=postos[p['posto']], situacao=p['situacao'],
                data_admissao=dt.date(2024, 1, 1)
            )
            cls.pessoas[ref] = c
            if p['escala']:
                te = cls.escalas[p['escala']]
                ciclo12 = te.tipo_ciclo == '12x36'
                # app/escala/models.py:1241-1257
                # Fase e início: hipótese do ensaio [não verificado].
                inicio = dt.date(2026, 8, 1)
                EscalaColaborador.objects.create(
                    colaborador=c, posto=c.posto, tipo_escala=te,
                    ativa=True, data_inicio=inicio,
                    data_ancora_colaborador=inicio if ciclo12 else None,
                    origem_ancora='declarada' if ciclo12 else ''
                )

            for f in p.get('ferias', []):
                # app/ferias/models.py:120-133,206-222
                di = dt.date.fromisoformat(f['inicio'])
                pa = PeriodoAquisitivo(
                    colaborador=c, data_inicio=di,
                    data_fim=di.replace(year=di.year+1)-D(days=1),
                    data_limite_concessao=di.replace(year=di.year+2)-D(days=1),
                    dias_direito=30, dias_concedidos=30-f['saldo']
                )
                pa.aplicar_status(HOJE)
                pa.save()
                assert pa.dias_saldo == f['saldo']
                cls.periodos[pa.pk] = str(di)

            cls.preparar_pendencias(c, p.get('perguntas_sem_resposta', 0))

            if p.get('correcao_de_escala_proposta'):
                cls.preparar_correcao(c, p['escala'])

        cls.preparar_lote()
        # app/core/ia_acoes.py:69
        from core.ia_acoes import pode_usar_a_ia
        assert pode_usar_a_ia(cls.user)

    @classmethod
    def preparar_pendencias(cls, c, n):
        if not n:
            return
        # app/core/tests/test_ia_cobrar.py:80-97
        pai = ChamadoColaborador.criar(
            colaborador=c, modulo_origem='disputa_supervisao',
            categoria='disputa_supervisao', subcategoria='orfao_14h',
            titulo='Prova100', descricao='Pendencia ficticia',
            area='supervisao'
        )
        disp = DisputaSupervisao.objects.create(
            colaborador=c, motivos=['orfao_14h'], contexto={}, chamado=pai
        )
        for i in range(n):
            PerguntaDisputa.objects.create(
                disputa=disp, motivo='orfao_14h', pergunta=f'Pergunta {i}',
                tipo_resposta='hora', chamado_destino=pai,
                data_evento=HOJE-D(days=4+i)
            )
        assert checar_cobranca(colaborador=c)['pendentes'] == n

    @classmethod
    def preparar_correcao(cls, c, ref_escala):
        # app/escala/tests/test_propositor_escala.py:84-125
        # app/ponto/models.py:26-35,48,68
        # app/escala/services/propositor.py:121-187,498-527
        te = cls.escalas[ref_escala]
        alvo = te if te.tipo_ciclo == '12x36' else cls.escalas['E1']
        batidas = []
        for i in range(2, 29, 2):
            dia = HOJE-D(days=i)
            # Fase alternativa ao vínculo [não verificado].
            if te.tipo_ciclo == '12x36':
                dia += D(days=1)
            fim = dia + D(days=int(alvo.hora_fim <= alvo.hora_inicio))
            for data, hora, tipo in (
                (dia, alvo.hora_inicio, 'E'),
                (fim, alvo.hora_fim, 'S')
            ):
                batidas.append(Batida(
                    colaborador=c,
                    timestamp=dt.datetime.combine(data, hora, TZ),
                    tipo=tipo, origem='app', aprovada=True
                ))
        Batida.objects.bulk_create(batidas)

        # app/core/views_ia.py:600-649
        p, _ = via._proposta_de_escala(c.pk)
        assert p and p.get('tipo') != 'grade_por_dia', (
            'Fixture de proposta indisponivel [não verificado]'
        )

    @classmethod
    def preparar_lote(cls):
        # app/chamados/tests/test_fila_validar_lote.py:266-296
        # P24, 6x1, escolhido para a resposta coerente do lote.
        c = cls.pessoas['P24']
        te = cls.escalas['E8']
        disp = DisputaSupervisao.objects.create(
            colaborador=c, motivos=['orfao_14h'], contexto={}
        )
        q = PerguntaDisputa.objects.create(
            disputa=disp, motivo='orfao_14h', pergunta='Que horas saiu?',
            tipo_resposta='hora', opcoes=[],
            resposta_colab=te.hora_fim.strftime('%H:%M'),
            data_evento=HOJE-D(days=3), respondida_em=timezone.now()
        )
        from chamados.services.validacao import fila_validar_classificada
        assert q.pk in {p.pk for p in perguntas_respondidas_a_validar()}
        # app/core/views_ia.py:140-157
        assert fila_validar_classificada(qs=[q], agora=timezone.now())['refs_lote']

    def contagens(self):
        # Todas as tabelas, inclusive intermediárias.
        # Sessão DB: app/config/settings/base.py:144.
        with connection.cursor() as cur:
            r = {}
            for tabela in connection.introspection.table_names(cur):
                if tabela == 'django_session':
                    continue
                cur.execute('SELECT COUNT(*) FROM ' + connection.ops.quote_name(tabela))
                r[tabela] = cur.fetchone()[0]
            return r

    def executar(self, job):
        frase = re.sub(
            r'\{CPF:(P\d+)\}', lambda m: self.cpfs[m[1]], job.frase
        )
        assert not via._e_um_sim(frase)
        client = Client()
        client.force_login(self.user)
        pessoa_ref = {c.pk: r for r, c in self.pessoas.items()}
        escala_ref = {e.pk: r for r, e in self.escalas.items()}
        estados, escolhas = [], []
        servico_falhou = False
        fallback = False

        def ponte(caminho, corpo=None, metodo='POST', timeout=12):
            nonlocal servico_falhou, fallback
            # app/core/intake_operador.py:252-263
            # app/core/views_ia.py:970-981
            if caminho != '/api/operador/':
                fallback = True
                return {'motivo': 'servico_fora', 'resposta': ''}

            job.saida.put({'corpo': corpo})
            try:
                r = job.entrada.get(timeout=max(0.01, timeout))
            except Empty:
                servico_falhou = True
                raise TimeoutError('prazo operador')
            if r.get('erro'):
                servico_falhou = True
                raise RuntimeError('operador indisponivel')
            return r['dados']

        preparar = op._preparar
        avancar = via._avancar_intake

        def observa_preparar(request, entrada, *args):
            escolhas.append(entrada['acao'])
            return preparar(request, entrada, *args)

        def observa_avancar(request, estado):
            estados.append(estado)
            return avancar(request, estado)

        antes = self.contagens()
        with (
            patch('core.views_ia._chamar_servico', side_effect=ponte),
            patch.object(op, '_preparar', side_effect=observa_preparar),
            patch.object(via, '_avancar_intake', side_effect=observa_avancar),
            patch('core.intake_conversa.trilha'),
            patch.object(via, '_aplicar_proposta',
                         side_effect=AssertionError('escrita proibida'))
        ):
            # app/core/tests/test_ia_operador.py:46-48
            r = client.post(reverse('core:ia_perguntar'), {
                'pergunta': frase, 'respondeu': '1'
            }).json()

        sessao = client.session
        p = sessao.get(via.PROPOSTA_NA_SESSAO) or {}
        est = sessao.get(via.INTAKE_NA_SESSAO) or (
            estados[-1] if estados else {}
        )
        # app/core/views_ia.py:448-520,554-595,658-660,
        # 783-788,861-864,1007-1010,1034-1037
        acao = p.get('acao') or est.get('intencao')
        if acao == 'validar_classe_a':
            acao = 'validar_lote'
        if escolhas == ['validar_lote']:
            acao = 'validar_lote'

        campos = dict(est.get('lidos', {}))
        campos.update(p)
        colab = p.get('colab') or est.get('colab')
        chaves = op.ik.INTENCOES.get(acao, {}).get('campos_do_admin', ())
        campos = {k: v for k, v in campos.items()
                  if k in chaves and k != 'colaborador' and not vazio(v)}

        if 'template_id' in campos:
            campos['escala'] = escala_ref.get(campos.pop('template_id'), '?')
        if 'periodo' in campos:
            campos['periodo'] = self.periodos.get(campos['periodo'], '?')
        if acao in ('declarar_falta', 'declarar_folga'):
            campos.pop('tipo', None)

        # Defaults permitidos pelo aval e pelo core.
        # app/core/views_ia.py:522-551,568-585
        defaults = []
        if est.get('periodo_padrao'):
            defaults.append('periodo')
        if est.get('dias_padrao'):
            defaults.append('dias_corridos' if acao == 'lancar_ausencia' else 'dias')
        if acao == 'agendar_ferias' and campos.get('dias_vendidos') == 0:
            defaults.append('dias_vendidos')

        falta = [
            {'template_id': 'escala', 'colaborador': 'pessoa'}.get(k, k)
            for k in r.get('faltando', [])
        ]

        depois = self.contagens()
        mudou = [t for t in antes if antes[t] != depois.get(t)]

        return {
            'acao': acao, 'escolhas': escolhas,
            'pessoa': pessoa_ref.get(colab, None if colab is None else '?'),
            'campos': campos, 'defaults': defaults,
            'falta': falta, 'resposta': r.get('resposta', ''),
            'previa': bool(p), 'motivo': r.get('motivo'),
            'mudou': mudou, 'falhou': servico_falhou, 'fallback': fallback
        }

    def test_prova100(self):
        srv = Ponte(('0.0.0.0', 0), Porta)
        srv.pedidos = Queue()
        th = threading.Thread(target=srv.serve_forever, daemon=True)
        th.start()
        host = socket.gethostbyname(socket.gethostname())
        Path('/troca/endereco.txt').write_text(
            f'http://{host}:{srv.server_port}'
        )
        limite = time.monotonic()+12600
        terminou = False
        try:
            while time.monotonic() < limite:
                try:
                    job = srv.pedidos.get(timeout=5)
                except Empty:
                    continue
                if job is None:
                    terminou = True
                    break

                # Mantém a fixture estável inclusive entre tentativas.
                with transaction.atomic():
                    resultado = self.executar(job)
                    transaction.set_rollback(True)
                job.saida.put({'fim': resultado})
                if resultado['mudou']:
                    self.fail('Contagem de negocio mudou')
        finally:
            srv.shutdown()
            srv.server_close()
            th.join()
        self.assertTrue(terminou)
```

## 2. `prova100_msg.py`

```python
# prova100_msg.py
# BASE, SOURCE e JSONL são fornecidos pelo lançador pelo stdin.

import json
import statistics
import sys
import time
import types
import uuid
from collections import Counter
from unittest.mock import patch

import httpx
from django.db import connection, transaction
from nucleo import diario
from nucleo.models import AtivacaoCliente

# mensageria/nucleo/operador.py:7-12,118-141
operador = types.ModuleType('nucleo.operador')
sys.modules[operador.__name__] = operador
exec(compile(SOURCE, 'operador.py', 'exec'), operador.__dict__)

assert connection.vendor == 'postgresql'
# mensageria/config/settings.py:30-34
# mensageria/nucleo/models.py:4-39
with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute('SET TRANSACTION READ ONLY')
    cli = AtivacaoCliente.objects.only(
        'slug', 'ativo', 'ia_ativa', 'ia_token', 'ia_modelo'
    ).get(slug='juliani')

# mensageria/nucleo/views.py:177-185
assert cli.ativo and cli.ia_ativa and cli.ia_token

diario_mem = []
modelo_real = operador._modelo

LINHAS = [json.loads(s) for s in JSONL.splitlines() if s.strip()]
assert len(LINHAS) == 100
assert {l['n'] for l in LINHAS} == set(range(1, 101))

for l in LINHAS:
    assert set(l) >= {'n', 'frase', 'acao', 'pessoa', 'campos', 'falta'}
    assert not set(l['campos']) & set(l['falta'])

core = httpx.Client(base_url=BASE, trust_env=False, timeout=60)


def post(rota, corpo, limite):
    resta = limite-time.monotonic()
    if resta <= 0:
        raise TimeoutError('prazo pedido')
    r = core.post(rota, json=corpo, timeout=resta)
    r.raise_for_status()
    j = r.json()
    assert 'erro' not in j
    return j


def pedido(frase, limite, medida):
    ident = uuid.uuid4().hex
    queda = False
    torta = False

    # A resposta pública de volta descarta usage.
    # mensageria/nucleo/operador.py:118-141
    def mede_modelo(*args, **kwargs):
        medida['voltas'] += 1
        j = modelo_real(*args, **kwargs)
        u = j.get('usage') or {}
        medida['tokens'].update({
            k: v for k, v in u.items()
            if isinstance(v, int) and k.endswith('_tokens')
        })
        return j

    evento = post('/pedido', {'id': ident, 'frase': frase}, limite)
    while 'fim' not in evento:
        corpo = evento['corpo']
        corpo['resta'] = min(corpo['resta'], limite-time.monotonic())
        resposta = {'id': ident}

        try:
            if corpo['resta'] <= 0:
                ra

[truncado em 20000 de 28783 caracteres]

## 30/12 04:54 · sessao 7b80cec53374 · - · - · origem=Ronald (tmux)

- Mensageria usa exclusivamente `nucleo.ia` e `httpx` para chamar o Haiku. Instrumentar `_modelo` permite obter tokens sem modificar a resposta de `volta`. `mensageria/nucleo/operador.py:118-141`.
- O diário pode ficar em memória. `volta` não grava, e a view registra as quedas HTTP. `mensageria/nucleo/views.py:185-189`.
- A execução deve ficar integralmente sob `bin/trava_teste.sh`, mantendo o descritor da trava aberto até terminar o contêiner. `bin/trava_teste.sh:14-30`, `326-340`.
- Os exemplos 1, 4, 8 e 11 têm incompatibilidades determinísticas com o reconhecimento de campos da cópia. `app/core/intake_operador.py:21`, `27`, `191-198`, `app/core/intake.py:359-373`.

Os detalhes e as alternativas de implementação foram encaminhados ao agente principal.

## 30/12 04:54 · sessao 56df19a08a85 · - · - · origem=Ronald (tmux)

- Elenco e escalas podem ser criados pelas mesmas classes e campos usados em `app/core/tests/test_ia_operador.py:25-41`.
- Férias com saldo específico podem usar `dias_concedidos=30-saldo` e `aplicar_status(hoje)`. (`app/ferias/models.py:120-133`, `app/ferias/models.py:206-222`)
- Os casos 1, 4, 6, 8 e 11 apresentam incompatibilidades entre o gabarito e os reconhecedores determinísticos do core. (`app/core/intake_operador.py:21`, `app/core/intake_operador.py:26-27`, `app/core/intake_operador.py:192-199`, `app/core/intake.py:359-375`)
- O elenco integral, os nomes raspados e os CPFs originais permanecem [não verificado].

Os detalhes e trechos de montagem foram enviados ao agente principal.

## 30/12 04:53 · sessao 147f8cd09c5f · - · - · origem=Ronald (tmux)

- Cobrança tem fixture real em `app/core/tests/test_ia_cobrar.py:80-97`. Crie chamado pai, disputa e perguntas com datas diferentes. Confirme a quantidade usando `checar_cobranca` em `app/chamados/services/cobranca.py:75`.
- Lote tem fixture real em `app/chamados/tests/test_fila_validar_lote.py:266-296`. Crie pergunta respondida com a hora prevista de saída e confira sua inclusão por `app/chamados/juizes.py:1998` e classificação por `app/chamados/services/validacao.py:1509`.
- Correção proposta para P09/P19 pode nascer de âncora futura e turnos completos, conforme `app/escala/tests/test_propositor_escala.py:84-125`. Para P04, use 14 turnos alternados das 07h às 19h na janela de 28 dias, acionando o detector de ritmo de `app/escala/services/propositor.py:121-187`. Valide que a proposta produzida tem tipo `template` ou `ancora`.
- Saldo de férias corresponde a `dias_direito - dias_concedidos - dias_vendidos`, conforme `app/ferias/models.py:221-222`.

A execução e os resultados dessas fixtures permanecem [não verificado]. Somente leitura realizada.

## 30/12 04:25 · sessao 74b2584f7a66 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda das 40 conversas na sombra existente | onde: bin/sombra.sh:618

```python
# sonda_fio40.py
# CENTRAL-DE-ACAO-LISTA-F5 — b2491285e5ce9cec62c693c413ae9608ef848a6e

import sys
import re
import time
import signal
import logging
import functools
import traceback
import importlib
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from statistics import median

from django.conf import settings
from django.db import connection, transaction

inicio = time.perf_counter()
saida = sys.stdout
emitir = functools.partial(print, file=saida, flush=True)


class Falha(Exception):
    pass


class Prazo(BaseException):
    pass


def segundos():
    return time.perf_counter() - inicio


def exigir(condicao, codigo):
    if not condicao:
        raise Falha(codigo)


def conferir_sombra():
    # Guarda original: bin/sombra.sh:80
    # Banco, servidor e flags: app/config/settings/sombra.py:29-65
    exigir(settings.SETTINGS_MODULE == 'config.settings.sombra', 101)
    exigir(settings.HASNER_SOMBRA is True, 102)
    exigir(settings.BANCO_DE_ENSAIO is True, 103)
    exigir(connection.settings_dict['NAME'] == 'sombra', 104)
    exigir(connection.settings_dict['HOST'] == 'sombra_db', 105)
    exigir(connection.schema_name == 'juliani', 106)
    exigir(not connection.in_atomic_block, 107)
    exigir(connection.get_autocommit(), 108)

    with connection.cursor() as cursor:
        cursor.execute('SELECT current_database(), current_schema()')
        exigir(cursor.fetchone() == ('sombra', 'juliani'), 109)

    emitir(0, 1)


def cortar(signum, frame):
    raise Prazo()


raiz = str(settings.BASE_DIR) + '/'


def local_codigo(arquivo, linha):
    if arquivo.startswith(raiz):
        return f'app/{arquivo[len(raiz):]}:{linha}'
    if '/site-packages/' in arquivo:
        return f'{arquivo.split("/site-packages/")[-1]}:{linha}'
    return f'{arquivo.rsplit("/", 1)[-1]}:{linha}'


class LogNumerico(logging.Handler):
    def __init__(self):
        super().__init__(logging.WARNING)
        self.contagem = Counter()

    def emit(self, registro):
        local = local_codigo(registro.pathname, registro.lineno)
        self.contagem[registro.levelno, local] += 1


class SaidaNumerica:
    def __init__(self):
        self.caracteres = 0

    def write(self, texto):
        self.caracteres += len(texto)
        return len(texto)

    def flush(self):
        pass


# Definicoes dos alvos na copia:
ALVOS = (
    ('chamados.services.fio', 'montar_chamados_fio'),             # fio.py:576
    ('chamados.services.explicador', 'por_que_nao_fecha'),         # explicador.py:151
    ('chamados.juizes', 'pergunta_viva'),                         # juizes.py:963
    ('escala.servico_jornada', 'classificar_falta'),              # servico_jornada.py:280
    ('ponto.turnos', 'turnos_do_colab'),                          # turnos.py:1864
    ('chamados.services.disputa_emissao', 'motivo_fora_da_fabrica'), # disputa_emissao.py:845
    ('chamados.services.declaracao_texto', 'propostas_do_chamado'), # declaracao_texto.py:634
    ('chamados.services.materializacao', 'estado_aplicacao_pergunta'), # materializacao.py:983
    ('chamados.juizes', 'classificar_resposta_validacao'),         # juizes.py:2271
    ('chamados.services.desenlace', 'desenlace'),                  # desenlace.py:44
    ('core.respostas', 'render'),                               # app/core/respostas.py:19,205
)

nomes = tuple(nome for _, nome in ALVOS)
originais = {}
embrulhos = {}
usados = Counter()
falhas_fn = Counter()
pilha = []
ativa = None


class Medida:
    def __init__(self):
        self.chamadas = Counter()
        self.consultas = Counter()
        self.tempos = Counter()
        self.sql = Counter()
        self.total_q = 0
        self.ns = 0
        self.bytes = 0


def fabricar(original, nome, endereco):
    @functools.wraps(original)
    def embrulho(*args, **kwargs):
        if ativa is None:
            return original(*args, **kwargs)

        usados[endereco] += 1
        ativa.chamadas[nome] += 1

        quadro = [nome, 0]
        pilha.append(quadro)
        t0 = time.perf_counter_ns()
        terminou = False

        try:
            resultado = original(*args, **kwargs)
            terminou = True
            return resultado
        finally:
            gasto = time.perf_counter_ns() - t0
            pilha.pop()
            ativa.tempos[nome] += gasto - quadro[1]

            if pilha:
                pilha[-1][1] += gasto

            if not terminou and not isinstance(sys.exc_info()[1], Prazo):
                falhas_fn[nome] += 1

    return embrulho


def modulos_da_app():
    for modulo in tuple(sys.modules.values()):
        arquivo = getattr(modulo, '__file__', None)
        if arquivo and arquivo.startswith(raiz):
            yield modulo


def preparar_alvos():
    for modulo, nome in ALVOS:
        original = getattr(importlib.import_module(modulo), nome)
        originais[id(original)] = (original, nome)


def instalar():
    # Captura aliases por identidade, inclusive os reexportados.
    # app/chamados/models.py:5596,5601
    # app/chamados/views.py:26,1010
    # app/chamados/services/fio.py:464,679,689,760
    # app/chamados/templatetags/chamados_tags.py:212,239
    for modulo in modulos_da_app():
        for atributo, valor in tuple(vars(modulo).items()):
            alvo = originais.get(id(valor))
            if alvo is None:
                continue

            original, nome = alvo

            # Mede o render efetivamente usado pelo envelope da rota.
            if nome == 'render' and (
                modulo.__name__, atributo
            ) != ('core.respostas', 'render'):
                continue

            endereco = f'{modulo.__name__}.{atributo}'
            usado = fabricar(original, nome, endereco)

            embrulhos[endereco] = (usado, original)
            setattr(modulo, atributo, usado)

    for modulo, nome in ALVOS:
        exigir(f'{modulo}.{nome}' in embrulhos, 110)


def restaurar():
    por_identidade = {
        id(embrulho): original
        for embrulho, original in embrulhos.values()
    }

    # Restaura tambem aliases importados durante as requisicoes.
    for modulo in modulos_da_app():
        for atributo, valor in tuple(vars(modulo).items()):
            original = por_identidade.get(id(valor))
            if original is not None:
                setattr(modulo, atributo, original)


def origem_sql():
    frame = sys._getframe(1)
    framework = None

    while frame is not None:
        arquivo = frame.f_code.co_filename

        if arquivo.startswith(raiz):
            return local_codigo(arquivo, frame.f_lineno)

        if framework is None and (
            '/django/' in arquivo or '/django_tenants/' in arquivo
        ) and '/django/db/' not in arquivo:
            framework = local_codigo(arquivo, frame.f_lineno)

        frame = frame.f_back

    return framework or '0'


@functools.lru_cache(maxsize=4096)
def forma_sql(sql):
    # SQL anterior a interpolacao dos parametros.
    sql = re.sub(r"'(?:''|[^'])*'", '?', sql)
    sql = re.sub(r'(?<![\w$])\d+(?:\.\d+)?(?![\w$])', '?', sql)
    sql = re.sub(r'\s+', ' ', sql).strip()

    # Agrupa listas IN com numeros diferentes de parametros.
    sql = re.sub(
        r'\bIN\s*\(\s*%s(?:\s*,\s*%s)*\s*\)',
        'IN (?)',
        sql,
        flags=re.IGNORECASE,
    )
    return sql


def contar_sql(execute, sql, params, many, context):
    ativa.total_q += 1
    nome = pilha[-1][0] if pilha else '0'
    ativa.consultas[nome] += 1
    ativa.sql[forma_sql(str(sql)), origem_sql()] += 1

    return execute(sql, params, many, context)


def abrir(client, url, host):
    global ativa
    medida = Medida()
    exigir(not pilha, 111)
    ativa = medida

    try:
        t0 = time.perf_counter_ns()

        with connection.execute_wrapper(contar_sql):
            resposta = client.get(
                url,
                HTTP_HOST=host,
                HTTP_HX_REQUEST='true',
                secure=True,
                follow=False,
            )

        medida.ns = time.perf_counter_ns() - t0

        exigir(resposta.status_code == 200, 2000 + resposta.status_code)
        exigir('HX-Redirect' not in resposta.headers, 112)
        exigir(resposta.wsgi_request.tenant.schema_name == 'juliani', 113)
        exigir(medida.chamadas['montar_chamados_fio'] == 1, 114)
        exigir(medida.chamadas['render'] >= 1, 115)

        medida.bytes = len(resposta.content)
        medida.tempos['0'] = medida.ns - sum(medida.tempos.values())

        exigir(sum(medida.consultas.values()) == medida.total_q, 116)
        exigir(not pilha, 117)
        return medida

    finally:
        ativa = None


def selecionar(Chamado, Pergunta, VIVOS):
    from django.db.models import Count

    # VIVOS: app/chamados/catalogo/motor.py:24
    # Relacoes: app/chamados/models.py:52,3047
    vivos = dict(
        Chamado.objects.filter(status_local__in=VIVOS)
        .order_by().values('colaborador_id')
        .annotate(n=Count('pk')).values_list('colaborador_id', 'n')
    )
    perguntas = dict(
        Pergunta.objects.order_by().values('colaborador_id')
        .annotate(n=Count('pk')).values_list('colaborador_id', 'n')
    )

    universo = [
        (pk, vivos.get(pk, 0), perguntas.get(pk, 0))
        for pk in vivos.keys() | perguntas.keys()
    ]

    pesados = sorted(
        universo, key=lambda x: (-(x[1] + x[2]), x[0])
    )[:20]

    excluidos = {x[0] for x in pesados}

    elegiveis = sorted(
        (x for x in universo if x[1] > 0),
        key=lambda x: (x[1] + x[2], x[0]),
    )

    centro = (len(elegiveis) - 1) / 2
    comuns = [
        x for i, x in sorted(
            enumerate(elegiveis),
            key=lambda par: (abs(par[0] - centro), par[0]),
        )
        if x[0] not in excluidos
    ][:20]

    emitir(1, 1, len(universo), len(pesados))
    emitir(1, 2, len(elegiveis), len(comuns))

    selecionados = (
        [(1, i, x) for i, x in enumerate(pesados, 1)]
        + [(2, i, x) for i, x in enumerate(comuns, 21)]
    )

    # Alternancia para preservar as duas faixas sob o limite de tempo.
    return sorted(selecionados, key=lambda x: ((x[1] - 1) % 20, x[0]))


def escolher_dp():
    from django.contrib.auth import get_user_model
    from django.db.models import Q
    from colaboradores.mixins import conta_de_campo, precisa_trocar_senha

    # app/chamados/views.py:37,48-51
    # app/core/signals.py:89-96
    candidatos = (
        get_user_model().objects.filter(is_active=True)
        .filter(Q(groups__name='dp_rh') | Q(groups__name='dp', is_staff=True))
        .exclude(conta_de_campo(filtro=True))
        .distinct().order_by('is_staff', 'pk')
    )

    usuario = next(
        (u for u in candidatos if not precisa_trocar_senha(u)), None
    )
    exigir(usuario is not None, 118)
    return usuario


def escolher_host():
    from django.http.request import validate_host
    from django_tenants.utils import schema_context
    from tenants.models import Domain

    # app/config/settings/saas.py:94-95,115
    # app/tenants/models.py:27
    with schema_context('public'):
        dominios = list(
            Domain.objects.filter(tenant__schema_name='juliani')
            .order_by('domain').values_list('domain', flat=True)
        )

    validos = [
        d for d in dominios
        if validate_host(d.lower(), settings.ALLOWED_HOSTS)
    ]
    exigir(bool(validos), 119)
    return validos[0]


def medir_pessoa(pk, usuario, host, Followup):
    from django.test import Client
    from django.urls import reverse

    def nao_lidas():
        return Followup.objects.filter(lido_dp_em__isnull=True).count()

    antes = nao_lidas()
    medidas = []

    try:
        # Inclusive force_login e seus signals ficam no rollback.
        # app/core/signals.py:50-56,76-89
        with transaction.atomic():
            with connection.cursor() as cursor:
                restante = max(1, int((220 - segundos()) * 1000))
                cursor.execute(
                    "SELECT set_config('statement_timeout', %s, true)",
                    [str(restante)],
                )

            client = Client(raise_request_exception=True)
            client.force_login(usuario)

            # app/chamados/urls.py:50
            url = reverse('chamados:modal_fio', args=[pk])

            for i in range(4):
                if segundos() >= 220:
                    raise Prazo()

                # Repete o GET a partir do mesmo estado de leitura.
                # app/chamados/views.py:1006
                # app/chamados/services/nota.py:132-139
                with transaction.atomic():
                    medida = abrir(client, url, host)
                    transaction.set_rollback(True)

                if i > 0:
                    medidas.append(medida)

            transaction.set_rollback(True)

    finally:
        connection.set_schema('juliani')
        depois = nao_lidas()
        emitir(7, antes, depois)
        exigir(antes == depois, 120)

    return medidas


def relatorio(concluidas, tabelas):
    consultas = Counter()

    for grupo in (1, 2):
        pessoas = [x for x in concluidas if x[0] == grupo]
        amostras = [m for _, _, _, _, ms in pessoas for m in ms]

        for _, numero, vivos, perguntas, ms in pessoas:
            emitir(
                f'p{numero:02d}', grupo, vivos, perguntas,
                round(median(m.ns for m in ms) / 1e6, 2),
                median(m.total_q for m in ms),
                median(m.bytes for m in ms),
            )

        emitir(
            3, grupo, len(pessoas), len(amostras),
            round(sum(m.ns for m in amostras) / 1e6, 2),
            sum(m.total_q for m in amostras),
            sum(m.bytes for m in amostras),
        )

        for nome in (*nomes, '0'):
            emitir(
                4, grupo, nome,
                sum(m.chamadas[nome] for m in amostras),
                sum(m.consultas[nome] for m in amostras),
                round(sum(m.tempos[nome] for m in amostras) / 1e6, 2),
            )

        for medida in amostras:
            consultas.update(medida.sql)

    frequencias = Counter()
    origens = defaultdict(Counter)

    for (sql, origem), n in consultas.items():
        frequencias[sql] += n
        origens[sql][origem] += n

    for posicao, (sql, n) in enumerate(frequencias.most_common(10), 1):
        encontradas = sorted(
            set(re.findall(r'\b\w+\b', sql)) & tabelas
        )
        emitir(5, 0, posicao, n, *(encontradas or ['0']))

        for origem, ocorrencias in origens[sql].most_common():
            emitir(5, 1, posicao, ocorrencias, origem)

    nunca = sorted(set(embrulhos) - set(usados))
    emitir(6, 0, len(nunca))
    for endereco in nunca:
        emitir(6, 1, endereco)

    for nome, n in sorted(falhas_fn.items()):
        emitir(9, 3, nome, n)


def executar():
    conferir_sombra()

    from django.apps import apps
    from django.urls import reverse
    from chamados.models import ChamadoColaborador, PerguntaDisputa, FollowupChamado
    from chamados.catalogo.motor import VIVOS
    from core.observ import engolidos

    host = escolher_host()
    usuario = escolher_dp()
    selecionados = selecionar(ChamadoColaborador, PerguntaDisputa, VIVOS)

    tabelas = {
        m._meta.db_table for m in apps.get_models(include_auto_created=True)
    }

    def nao_lidas():
        return FollowupChamado.objects.filter(lido_dp_em__isnull=True).count()

    antes = nao_lidas()
    engolidos_antes = engolidos()['total']

    # Carrega os modulos das rotas antes de examinar os aliases.
    reverse('chamados:modal_fio', args=[0])
    preparar_alvos()

    concluidas = []
    limite = 0

    try:
        for grupo, numero, (pk, vivos, perguntas) in selecionados:
            if segundos() >= 180:
                limite = 1
                break

            instalar()

            medidas = medir_pessoa(pk, usuario, host, FollowupChamado)
            concluidas.append((grupo, numero, vivos, perguntas, medidas))

    except Prazo:
        limite = 2

    finally:
        restaurar()
        connection.set_schema('juliani')
        depois = nao_lidas()
        emitir(7, 0, antes, depois)
        exigir(antes == depois, 121)

    relatorio(concluidas, tabelas)

    novos_engolidos = engolidos()['total'] - engolidos_antes
    emitir(9, 4, novos_engolidos)
    emitir(8, len(concluidas), limite, round(segundos() * 1000))

    exigir(not falhas_fn and novos_engolidos == 0, 122)


# app/config/settings/saas.py:119-170
# Substitui os destinos de log por contagens em memoria.
# app/core/observ.py:73-82
log = LogNumerico()
captura = SaidaNumerica()
loggers = [logging.getLogger()] + [
    l for l in logging.Logger.manager.loggerDict.values()
    if isinstance(l, logging.Logger)
]
configuracao = [(l, l.handlers[:], l.propagate) for l in loggers]

for logger in loggers:
    logger.handlers = [log] if logger is logging.getLogger() else []
    logger.propagate = logger is not logging.getLogger()

sinal_anterior = signal.signal(signal.SIGALRM, cortar)
signal.setitimer(signal.ITIMER_REAL, max(0.001, 220 - segundos()))

try:
    with redirect_stdout(captura), redirect_stderr(captura):
        executar()

except Prazo:
    emitir(8, 0, 2, round(segundos() * 1000))
    raise SystemExit(124) from None

except Falha as erro:
    emitir(9, 0, erro.args[0])
    raise SystemExit(1) from None

except Exception as erro:
    emitir(9, 0, 999)
    for frame, linha in traceback.walk_tb(erro.__traceback__):
        emitir(9, 1, local_codigo(frame.f_code.co_filename, linha),
               frame.f_code.co_name)
    raise SystemExit(1) from None

finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, sinal_anterior)

    for (nivel, local), quantidade in sorted(log.contagem.items()):
        emitir(9, 2, nivel, quantidade, local)

    emitir(9, 5, captura.caracteres)

    for logger, handlers, propagate in configuracao:
        logger.handlers = handlers
        logger.propagate = propagate
```

1. Entrada direta na sombra já provisionada: `python manage.py tenant_command shell --schema=juliani < sonda_fio40.py`. O `--rodar` consulta a produção e grava arquivos, conforme `bin/sombra.sh:138-146,618-628`.
2. `0` confirma banco, servidor e tenant. `app/config/settings/sombra.py:29-65`.
3. `1` informa faixa, população elegível e selecionados. Peso = vivos + todas as perguntas. `app/chamados/catalogo/motor.py:24`, `app/chamados/models.py:3047`.
4. `pNN` informa faixa, vivos, perguntas, mediana em milissegundos, consultas e bytes.
5. `3` totaliza pessoas, aberturas medidas, milissegundos, consultas e bytes. `4` apresenta chamadas, consultas próprias e milissegundos próprios por função. Função `0` é o restante.
6. `5` apresenta as dez formas SQL mais frequentes, tabelas e origens. `6` identifica os embrulhos nunca acionados.
7. `7` comprova a contagem de não lidas antes e depois. `8` informa pessoas concluídas, motivo de parada e duração. `9` registra falhas e ocorrências de observabilidade.
8. Disponibilidade de usuário DP elegível e quantidade de pessoas em cada faixa [nao verificado].
9. Duração efetiva, interrupção de operações bloqueantes e consultas internas executadas diretamente pelo driver [nao verificado].
10. Sonda entregue por leitura estática, com execução e resultados ainda [nao verificado].

## 30/12 04:22 · sessao ffc894447f07 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 7 | proximo: corrigir os quatro bloqueios e voltar à leitura | onde: app/templates/core/partials/_supervisores_script.html:331

## Bloqueios de pouso [nao verificado]

### B1 — Número errado na gaveta do supervisor

**Caminho de produção:** clicar no + de um posto e, enquanto o POST está em trânsito, abrir a gaveta do supervisor destinatário. A gaveta pode carregar a quantidade anterior de postos e pessoas.

Quando a gravação termina, a página atualiza seus quadros e o Dia a dia da gaveta, mas a carga no cabeçalho da gaveta permanece antiga.

- Entrada durante a gravação permitida em `app/templates/core/partials/_supervisores_script.html:430`.
- Atualização da página em `app/templates/core/partials/_supervisores_script.html:366`.
- Atualização somente da atividade em `app/templates/core/partials/_supervisores_script.html:666`.
- Números apresentados em `app/templates/core/partials/_supervisor_gaveta.html:6`.

**Conserto:** atualizar também a carga da gaveta aberta ao concluir a fila, respeitando sua identidade de abertura e a data escolhida. Provar com POST retido e abertura da gaveta antes da resposta.

### B2 — Clique recebido e descartado

**Caminho de produção:** clicar em três + sucessivos. Assim que o primeiro termina, aparece Desfazer. Se o usuário clicar nele enquanto o segundo estiver em trânsito, o clique chega a `gravar()` e é descartado silenciosamente.

O mesmo ocorre com um + de posto durante a espera pela habilitação de uma conta.

- Exposição do Desfazer em `app/templates/core/partials/_supervisores_script.html:148`.
- Aviso intermediário da fila em `app/templates/core/partials/_supervisores_script.html:372`.
- Descarte em `app/templates/core/partials/_supervisores_script.html:163` e `:332`.
- Habilitação mantém `gravando` durante a operação em `app/templates/core/partials/_supervisores_script.html:384`.

**Conserto:** enfileirar os atos compatíveis e desabilitar explicitamente os incompatíveis enquanto estiverem indisponíveis. Provar que nenhum controle oferecido perde seu clique.

### B3 — Página aberta durante o pouso [nao verificado]

**Caminho de produção:** alguém mantém a página antiga aberta, ocorre a publicação e essa página pede uma releitura ou abre a gaveta do supervisor.

O JavaScript antigo espera os moldes, controles e listas retirados pelo F3. O HTML novo já não os fornece. A página antiga pode ficar inutilizável após receber a releitura. O caminho está demonstrado pelas remoções do x_2 e pela substituição integral do conteúdo em `app/templates/core/partials/_supervisores_script.html:271`.

Há também a combinação inversa durante a subida. Com template novo e view antiga, `pode_editar` não existe e os controles de edição desaparecem. `app/templates/core/partials/_supervisores_quadros.html:25`, `:31`, `:55`.

**Conserto:** compatibilizar a passagem entre as duas versões e provar página antiga aberta, releitura posterior e template novo servido pelo código anterior, nas duas cascas.

### B4 — Dúvida de segurança no arrasto durante releitura

**Caminho de produção:** começar a arrastar um posto enquanto uma releitura está pendente. A releitura pode substituir o elemento que originou o arrasto. O estado `arrastado` permanece guardado e a limpeza depende do `dragend` chegar à raiz.

Um arrasto posterior pode encontrar esse estado antigo. A entrega do evento pelo navegador quando a origem foi retirada do DOM está **[nao verificado]**.

- Substituição do conteúdo em `app/templates/core/partials/_supervisores_script.html:271`.
- Estado e aceitação do arrasto em `app/templates/core/partials/_supervisores_script.html:483`.
- Gravação e limpeza em `app/templates/core/partials/_supervisores_script.html:496` a `:518`.

**Conserto:** invalidar o arrasto ao substituir seu conteúdo e conferir, no `drop`, a identidade do arrasto iniciado pela própria tela. Pela regra do aval, a dúvida sobre mudança involuntária de dono segura o pouso. [nao verificado]

## Os doze itens do aval

| Item | Resultado | Conferência |
|---|---|---|
| 1. Supervisores | **DIFERE** | Escolha inicial, nome, conta, carga, barra e seta implementados. A situação de afastamento tem uma lacuna descrita na lista L1. `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_supervisores_script.html:34` e `:54`. |
| 2. Postos dele | **DIFERE** | Praça, empresa, pessoas, retirada e contadores presentes. A carga da gaveta pode ficar desatualizada conforme B1. `app/templates/core/partials/_supervisores_moldes_postos.html:2`, `app/templates/core/partials/_supervisores_script.html:39` e `:59`. |
| 3. Postos | **DIFERE** | Duas pílulas, busca por empresa, filtro, Vincular N, ordenação dos vazios e contagem dos achados implementados. Entrada antiga tem a divergência L2. `app/templates/core/partials/_supervisores_script.html:36` a `:70`. |
| 4. Arrastar | **DIFERE** | Posto e praça, destinos iluminados e equivalentes por botão. B4 pendente. `app/templates/core/partials/_supervisores_script.html:475` a `:518`. |
| 5. Gaveta do posto | **CUMPRE** | Usa a gaveta existente e conserva a exigência das duas permissões. `app/core/views_painel_campo.py:130`, `app/templates/core/partials/_supervisores_script.html:444`. |
| 6. Rapidez | **DIFERE** | A fila atualiza os postos após confirmação e realiza releitura posterior. B2 e L3 pendentes. `app/templates/core/partials/_supervisores_script.html:331` a `:379`. |
| 7. Confirmar e desfazer | **DIFERE** | Confirmação acima de 20, nome, quantidade e aviso presentes. Desfazer pode perder clique conforme B2. `app/templates/core/partials/_supervisores_script.html:337`, `:372` e `:447`. |
| 8. Habilitar e + | **DIFERE** | Superusuário, ato atômico, revisão, trilha, confirmação e nova pergunta implementados. Divergências de apresentação em L1 e L4. `app/core/views_supervisao_campo.py:204` e `:223`, `app/colaboradores/services/contas_setores.py:434`. |
| 9. Quem só vê | **CUMPRE** | Controles condicionados às permissões e servidor com recusa própria. `app/templates/core/partials/_supervisores_moldes_postos.html:2`, `app/core/views_supervisao_campo.py:194` e `:224`. |
| 10. Gaveta do supervisor | **DIFERE** | Mantém identificação, conta, números, última atividade, Dia a dia, PDF e Passar. B1 pendente. `app/templates/core/partials/_supervisor_gaveta.html:1` a `:26`. |
| 11. Barra | **CUMPRE** | Supervisores, Sem acesso, Postos sem supervisor, Histórico e Contas. Contas restrito ao superusuário. `app/core/views_painel_campo.py:49` a `:65`. |
| 12. Cara da casa | **CUMPRE** na estrutura | Classes da casa, três colunas e quebra abaixo de 900 px. A apresentação real nas três larguras consta dos testes fornecidos. `app/templates/core/partials/_supervisores_quadros.html:8` a `:22`, `app/core/tests/test_smoke_supervisao_campo.py:471`. |

## Conferências adicionais

**1. Dono de posto — CUMPRE a porta.** Continua passando pelo escritor `_executar_supervisao`, com trava dos postos, conferência do dono visto, elegibilidade do destinatário e trilha. Pedidos concorrentes cujo dono mudou são recusados. Desfazer confere também o último ato. A dúvida de arrasto está em B4. `app/colaboradores/services/estrutura.py:245` a `:264`, `:289` a `:339`.

**2. Três + seguidos — CUMPRE a sequência ordinária.** Os três pedidos distintos entram na fila em ordem. Se o segundo for recusado, o terceiro independente continua. Na falha de rede, o resultado daquele pedido é declarado desconhecido e pedidos envolvendo o mesmo posto são cancelados até nova leitura. Uma leitura anterior é descartada por número de série ou fila ocupada. `app/templates/core/partials/_supervisores_script.html:247`, `:331` a `:379`. O teste cobre três cliques programáticos e uma leitura atrasada em `app/core/tests/test_smoke_supervisao_campo.py:1445`.

**3. Números — CUMPRE a repartição.** Os três conjuntos são disjuntos e cobrem o universo filtrado. A barra utiliza o universo integral.

- Pelo dado fornecido, 216 postos ativos menos cinco com dono resultam em 211 sem supervisor. A distribuição atual por supervisor está **[nao verificado]**.
- Inativos ficam fora. `app/core/views_supervisao_campo.py:25`.
- Praça é FK obrigatória no modelo. A existência de anomalia na base de produção está **[nao verificado]**. `app/colaboradores/models.py:232`.
- Dono desligado é excluído da leitura de donos. O posto aparece sem supervisor quando não houver outro vínculo válido. `app/colaboradores/services/estrutura.py:234`.
- Busca e praça filtram os conjuntos do meio e da direita. `app/templates/core/partials/_supervisores_script.html:36` a `:57`.

**4. Conta — CUMPRE o escritor e a atomicidade.** A revisão é conferida sob trava. O código previsto não consome número. Criação, vínculo, trilha e avanço de revisão participam da transação. A recusa final desfaz o ato inteiro. `app/colaboradores/services/contas_setores.py:137`, `:214` a `:235`, `:406` a `:452`.

- Conta bloqueada é reativada com o mesmo código.
- Férias, afastamento e desligamento são recusados na habilitação.
- Conta interna e conta de campo podem coexistir por espécie.
- Dois pedidos com a mesma revisão resultam em uma criação e uma recusa.
- Código ocupado durante a confirmação provoca nova pergunta.

`app/colaboradores/models.py:690` a `:695`, `app/colaboradores/services/contas_setores.py:434` a `:452`, `app/templates/core/partials/_supervisores_script.html:388` a `:398`.

**5. Quem só vê — CUMPRE.** Atribuir, tirar, desfazer e passar compartilham a exigência de `editar_gestao_de_campo`. Habilitar possui exigência adicional de superusuário ativo. `app/core/views_supervisao_campo.py:185` a `:201`, `:223` a `:225`, `app/colaboradores/mixins.py:348`.

**6. Passar e Dia a dia — CUMPRE a porta.** Passar usa todos os postos da fotografia integral e conserva a confirmação de hoje. Se o supervisor ganhou outro posto, a transação é recusada inteira. `app/templates/core/partials/_supervisores_script.html:404`, `app/core/views_supervisao_campo.py:166` a `:182`.

O caso F2 consta do BACKLOG. O novo teste retém a resposta do Dia a dia, transfere os dois postos e exige duas linhas adicionais. A leitura antiga é invalidada. `app/docs/BACKLOG.md:3086`, `app/core/tests/test_smoke_supervisao_campo.py:615` a `:656`, `app/templates/core/partials/_supervisores_script.html:559` a `:579`.

**7. Gaveta do posto — CUMPRE.** No diff fornecido, as alterações são da volta retirada. O cadastro continua chamando a mesma função com dois argumentos. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26`, `app/templates/colaboradores/partials/_postos_tabela.html:14`, `app/core/tests/test_smoke_gaveta_do_posto.py:256`.

**8. Endereços — DIFERE conforme L2.** Preserva `aba`, `posto`, `q`, `praca`, `estado`, `dia`, `parcial`, `app`, além da navegação histórica com `dia_lista` e `q_lista`. Configurações e o atalho do situacional continuam apontando para Gestão de campo. `app/core/views_painel_campo.py:98` a `:131`, `:182` a `:193`, `app/core/views_supervisao_campo.py:89`, `app/templates/core/config/hub.html:16`, `app/colaboradores/views.py:2881`.

**9. Consultas — CUMPRE pela leitura estática.** Postos, donos, equipes, ligações e afastamentos são carregados em lote. A releitura posterior usa essa mesma página. Existem testes de quantidade constante. `app/core/views_supervisao_campo.py:23` a `:85`, `app/colaboradores/services/gaveta_posto.py:28`, `app/core/tests/test_supervisao_campo.py:412` e `:804`.

**10. Subida — FALTA.** B3.

**11. Testes — DIFERE.** As trocas dos seletores antigos e a retirada de testes exclusivos das funções removidas são justificadas. A cobertura de regras ainda vigentes perdeu força em pontos indicados na lista L7. [nao verificado]

**12. L-111 e teto — DIFERE na limpeza residual.** A volta da gaveta foi retirada e a lápide 84 atualizada. `app/docs/LAPIDES.md:1071` a `:1076`.

Minha contagem manual das linhas adicionadas nos anexos foi de **400 linhas de produto**, incluindo seis de documentação, e **469 de teste**. Ambas abaixo dos tetos de 450 e 500. A conferência exata por Git está **[nao verificado]**, pois a cópia fornecida não contém o repositório `.git`. [nao verificado]

## Lista da obra — sete itens

1. **L1 — Afastamento na linha.** Com afastamento reconhecido pelo juiz, situação cadastral ativa e conta de campo ativa, `carga.situacao` pode indicar Afastado enquanto `carga.motivo` está vazio. O template omite a situação. Exibi-la independentemente, preservando a regra vigente de recebimento. `app/core/views_supervisao_campo.py:75` a `:80`, `app/colaboradores/services/estrutura.py:437`, `app/templates/core/partials/_supervisores_linha.html:5`.
2. **L2 — Lado inicial antigo.** O endereço `estado=com` pode terminar em Sem supervisor pela troca automática, inclusive sem busca. `app/templates/core/partials/_supervisores_script.html:8` e `:41`.
3. **L3 — Passar e Desfazer aguardam leitura completa.** Ambos ainda passam por `gravar()`, que espera `reler()` antes de concluir a atualização. `app/templates/core/partials/_supervisores_script.html:162` a `:202`.
4. **L4 — Habilitar na busca.** O botão de resultado de uma pessoa bloqueada mostra nome e código, sem o rótulo Habilitar solicitado. `app/templates/core/partials/_supervisores_script.html:463` a `:468`.
5. **L5 — Resíduos de apresentação.** Seletores da antiga lista de postos da gaveta e atributos escritos sem consumidor identificado permanecem. `app/templates/core/partials/_supervisores_quadros.html:16` a `:17`, `app/templates/core/partials/_supervisores_script.html:50` e `:103`.
6. **L6 — Registro da obra.** A linha própria F3 solicitada pelo aval não foi localizada no BACKLOG da cópia. `app/docs/BACKLOG.md:3085` a `:3087`.
7. **L7 — Cobertura de testes.** O caso completo e os três + usam cliques programáticos. O caso com mouse e teclado reais agora verifica principalmente a abertura e o fechamento da gaveta. Também falta recolocar a prova de transferência com múltiplos donos e Desfazer na página nova, retirada junto com os testes da gaveta antiga. `app/core/tests/test_smoke_supervisao_campo.py:180`, `:728` e `:1445`.

## Proibido e Pronto

O diff de produto fornecido conserva o escritor de postos e a elegibilidade vigente, restringe a gravação nova à habilitação de contas e não apresenta migration nem alteração no aplicativo, ponto, folha ou escala. `app/core/views_supervisao_campo.py:148` a `:201`, `app/colaboradores/services/contas_setores.py:434`.

**PRONTO — FALTA.** Além dos quatro bloqueios, a medida clique–mudança com os postos reais, a suíte inteira, a identidade dos donos antes e depois do pouso e o AVISO AO RONALD estão **[nao verificado]**. O anexo x_4 relata a aprovação dos grupos de testes e a detecção dos defeitos plantados, incluindo q01 e v12 após as complementações. [nao verificado]

A verificação foi somente de leitura. Nenhum teste foi executado, nenhum arquivo foi alterado e nenhum ambiente de produção foi consultado. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 04:19 · sessao 941fa0b46495 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: RED-CERTO na sessão | onde: app/chamados/tests/test_central_rapida.py:156

B1 a B8 implementados na cópia. Órfãos retirados e `atribuido_a` incluído na consulta da lista detalhada (`app/chamados/services/painel.py:102`).

**Teto conferido** por `git diff --numstat e5ee05243`:

| Grupo | Entradas | Saídas | Teto | Saldo |
|---|---:|---:|---:|---:|
| Produto | 348 | 441 | 350 | 2 |
| Testes | 450 | 34 | 450 | 0 | [nao verificado]

`git diff --check` sem ocorrências. HEAD continua em `f10e3098a1e0ceaabe2c725cc0a55a3a7bad9ebc`.

### Defeitos a plantar

| Decisão | Arquivo e troca literal do mutante | Teste que deve cair | [nao verificado]
|---|---|---|
| B1 | `app/chamados/services/painel.py:240` — trocar `if v not in FORA_DA_LISTA_PADRAO` por `if v and v not in FORA_DA_LISTA_PADRAO`. | `test_central_rapida.py:156` |
| B2 | `app/chamados/services/nota.py:94` — trocar `origem_mensagem_dp=origem_mensagem_dp` por `origem_mensagem_dp=origem_mensagem_dp if autor_tipo == 'dp_rh' else None`. | `test_central_rapida.py:176` e `test_origem_mensagem_dp.py:71` |
| B3 | `app/templates/chamados/painel_gestao.html:368` — recolocar `&& JSON.parse(evt.detail.xhr.getResponseHeader('HX-Trigger') \|\| '{}').showToast?.tipo !== 'erro'` na condição. | `test_smoke_central_limpa.py:135` |
| B4 | `app/core/management/commands/lavrar_badge_navbar.py:94` — trocar `'lavrado_em': lido_em` por `'lavrado_em': timezone.now()`. | `test_central_rapida.py:120` |
| B5 | `app/chamados/views_arquivar.py:202` — restaurar a condição anterior `bool(ch.silenciado_ate and ch.silenciado_ate > agora or ch.via_encerramento == VIA_COMPETENCIA_TRANCADA)` e retirar o bloco `elif not ch.silenciado_ate:` da linha 91. | `test_smoke_central_limpa.py:37` e `:154` |
| B6 | `app/templates/chamados/partials/_lista_chamados.html:44` — retirar `; filtrarPorColab({{ c.colaborador.pk }},'{{ c.colaborador.nome\|escapejs }}')`. | `test_smoke_central_limpa.py:109` |
| B7 | `app/templates/chamados/partials/_busca_arquivados.html:88` — trocar `if (typeof atualizarListaCentral === 'function') atualizarListaCentral();` por `atualizarListaCentral();`. | `test_smoke_central_limpa.py:37` |
| B8 | `app/chamados/services/painel.py:118` — retirar `f_q = (f_q or '').strip()`. | `test_central_rapida.py:80` e `:156` |

### Ressalvas

- B2 declara `pessoa` nas duas portas de resposta, conforme o limite autorizado (`app/api/views.py:994` e `app/chamados/views.py:1268`). A resposta livre legada conserva a origem vazia (`app/chamados/services/acoes_chamado.py:355`).
- B7 inclui a ativação do script pelo primeiro gesto da gaveta, pois o carregador existente insere o parcial por `innerHTML` (`app/templates/core/_drawer_generico.html:34`, `app/templates/chamados/partials/_busca_arquivados.html:4`).
- Execução dos testes, motivo efetivo dos REDs, mutantes, tempos e fotos da prova B9: **[nao verificado]**. Cabe à sessão e ao verificador certificar. [nao verificado]

LEI-AKITA: origem=app/chamados/services/painel.py:233, testemunha=partição por verbo e followup gravado, RED=app/chamados/tests/test_central_rapida.py:156, quem-mais-le=app/chamados/views_cobrar.py:174 e app/core/management/commands/lavrar_badge_navbar.py:40, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 04:17 · sessao 779d7f3589d9 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: medir o GET real do modal e alimentar os juizes em lote | onde: app/chamados/services/fio.py:576

A Central abre `modal_fio_colaborador`, que julga os chamados individualmente. A casa já dispõe de alimentação em lote para parte substancial desses julgamentos, inclusive o C6, a falta, o vínculo e os turnos. O caminho recomendado é aproveitar essa alimentação e eliminar as leituras redundantes. `app/chamados/views.py:995-1017`, `app/chamados/juizes.py:2870-2894`.

Há uma diferença importante entre a medida de setembro e esta cópia. O selo atual do modal tem teto de 1.238 consultas, reduzido de 2.837 pela DIA-DA-BATIDA-JUIZ-UNICO. As 588 consultas do fio de 27 chamados precisam ser medidas novamente antes da construção. `app/chamados/tests/test_selo_teto_modal.py:183-187`, `x_1_linha.md:1`.

## 1. O caminho

**Porta real da Central.** O clique executa `abrirFio`, que busca `/modal/<colaborador_id>/`, recebe HTML e o insere no painel. A página completa `fio_colaborador.html` tem outra rota. `app/templates/chamados/painel_gestao.html:535-591`, `app/chamados/urls.py:24`, `app/chamados/urls.py:50`.

### Ordem da abertura

| Ordem | Função | Frequência e consultas explícitas |
|---|---|---|
| 1 | `_is_gestor`, `get_object_or_404` | Uma vez. Até 1 consulta de grupos e 1 de Colaborador. `app/chamados/views.py:48-51`, `:998-1002` |
| 2 | `nota.marcar_lidas` | Uma vez. 1 UPDATE de FollowupChamado. `app/chamados/views.py:1006`, `app/chamados/services/nota.py:132-139` |
| 3 | `montar_chamados_fio` | Uma vez. Chamados, followups e autores em três leituras quando presentes. `app/chamados/services/fio.py:576-602` |
| 4 | `carga_dos_cartoes_do_fio` | Uma vez. Disputas, perguntas, decisões e eleição por destino. Até 4 consultas explícitas da carga principal. `app/chamados/services/fio.py:137-194`, `:303-315`, `:336-448` |
| 5 | `marcos_do_lote` | Uma vez. 2 Batida, 1 CelulaDia, 2 PerguntaDisputa. `app/chamados/veredito_lavrado.py:151-214` |
| 6 | Carga das disputas externas eleitas | Até 2 consultas para todo o fio. `app/chamados/services/fio.py:615-623` |
| 7 | Montagem dos cartões | Uma volta por chamado, com os julgamentos abaixo. `app/chamados/services/fio.py:624-719` |
| 8 | `anotar_para_o_admin` | Uma vez. Julga as candidatas e lê PerguntaNoAparelho em 1 SELECT, se necessário. `app/chamados/services/pergunta_no_aparelho.py:59-76` |
| 9 | `insumos_em_regularizacao` e projeção O318 | Uma leitura de grade por dia distinto candidato, perguntas e decisões em até 2 consultas para os fatos. `app/chamados/services/declaracao_texto.py:595-631`, `app/chamados/services/fio.py:731-760` |
| 10 | `creditos_perguntas`, filhos vivos, `desenlace` | Crédito em lote, leitura dos filhos e julgamento de órfão por chamado vivo. `app/chamados/services/raiox.py:72-188`, `app/chamados/services/fio.py:762-785` |
| 11 | Partição das perguntas vivas | Uma passagem final sobre os chamados. Sem consulta própria. `app/chamados/services/fio.py:792-795` |
| 12 | Contadores e contexto | Órfão novamente por chamado, três contagens SQL, mapa de cores, proposta, ficha e permissões. `app/chamados/views.py:1015-1077` |
| 13 | `resposta_render` | Renderização do molde, incluindo os julgamentos chamados pelos filtros do template. `app/core/respostas.py:195-208` |

### O trabalho que multiplica

Os números abaixo são contagens estáticas dos ramos explícitos. O total efetivo por função depende dos dados e das relações já carregadas.

| Função | Repetição | Trabalho por volta |
|---|---|---|
| `por_que_nao_fecha` | Por disputa distinta | 1 SELECT de Batida bruta para disputa datada. Até 2 consultas adicionais de perguntas e decisões para disputa fechada. Depois julga as perguntas e o fechamento. `app/chamados/services/explicador.py:151-183`, `app/chamados/services/fio.py:690-704` |
| `pergunta_viva` | Por pergunta | Tranca, célula, resposta, falta e testemunha, conforme o estado. Há memo por instância. O comentário histórico registra 8 consultas no ramo da falta. `app/chamados/juizes.py:963-1006`, `:1622-1720` |
| `classificar_falta` | Por pergunta ou dia julgado | Até 1 célula inicial, 1 ausência, leitura de célula/vínculo vigente e até duas chamadas de turno. Estimativa avulsa de 6–11 consultas [nao verificado]. `app/escala/servico_jornada.py:249-273`, `:280-406` |
| `turnos_do_colab` | Por janela pedida | 1 Batida quando o histórico está vazio. Com batidas, acrescenta 1 CelulaDia e 1–2 EscalaColaborador. `app/ponto/turnos.py:3168-3228` |
| `motivo_fora_da_fabrica` | Por chamado | Pode ler célula, dia do fato, existência de pergunta e consultar turnos em torno do dia. O modal pode pagar duas vezes o mesmo julgamento. `app/chamados/services/disputa_emissao.py:786-814`, `:845-894` |
| `propostas_do_chamado` | Por chamado de furo com data | 1 Followup redundante. Havendo hora, lê grade e, por fato casado distinto, perguntas e decisões em 2 consultas. `app/chamados/services/declaracao_texto.py:634-684` |
| `estado_aplicacao_pergunta` | Por pergunta | Para hora respondida e ainda sem carimbo, consulta tranca, slot, batida existente e vizinhança. Só a vizinhança custa 2 consultas. A busca de batida existente custa 1–2. `app/chamados/services/materializacao.py:983-1088`, `:96-128`, `:1096-1107` |
| `classificar_resposta_validacao` | Por pergunta durante o render | Quando falta marco no contexto, lê EscalaColaborador e TipoEscala. O filtro já compartilha classificação e frase. `app/chamados/juizes.py:2117-2215`, `:2271-2290`, `app/chamados/templatetags/chamados_tags.py:171-225` |
| `data_do_fato_de` | Três acessos por pergunta | Memo por instância. Destino carregado custa zero; fallback ao container pode consultar ChamadoColaborador e sua célula. `app/chamados/services/fio.py:40-96` |
| `perguntas_corrigiveis` | Por disputa com reabertura exibida | Até 2 consultas de perguntas/decisões, 1 COUNT e o julgamento das candidatas. A tag já memoriza por disputa. `app/chamados/juizes.py:1989-1996`, `app/chamados/templatetags/chamados_tags.py:253-271` |

A conta total por volta, incluindo relações lazily carregadas, precisa da sonda [nao verificado].

## 2. O que já lê em lote

| Insumo | Alimentação existente | Quem usa e relação com o juiz |
|---|---|---|
| Células | `celulas_do_periodo`, 1 consulta | Propositor e cargas de jornada. `grade_da_celula` aceita células prontas e executa o mesmo corpo. `app/escala/alimentacao.py:54-83`, `app/escala/services/leitor_celula.py:494-607` |
| Vínculos | `escalas_do_periodo_por_colab`, até 2 consultas; `vinculo_do_dia`, zero | A função singular delega à plural. A seleção do vínculo pertence ao mesmo juiz. `app/escala/alimentacao.py:111-169`, `:248-307` |
| Batidas apuráveis e turnos | `CargaDaJanela` | Alimenta o mesmo carregador usado por `turnos_do_colab`. `app/ponto/turnos.py:1864-1884`, `:3154-3247`, `:3309-3427` |
| Vitalidade e testemunhas | `carga_da_vida`, `perguntas_vivas_em_lote` | Resolver, Gestão de Campo, tarefa do dia e calendário. Executa o próprio C6 com alimentação e relógio explícito. `app/chamados/services/carga_pergunta_viva.py:67-196`, `app/chamados/juizes.py:2722-2738`, `:2870-2894` |
| Dia do fato | `dias_do_fato` | Resolver, painel, propositor e demais leitores. Implementa em lote os degraus do dia do chamado; é necessário manter sua paridade com o unitário. `app/chamados/juizes.py:92-145`, `:197-267` |
| Mensagens | `prefetch_related('followups__autor_user')` | O fio já carrega. O painel percorre os followups carregados. A proposta de texto faz nova consulta. `app/chamados/services/fio.py:597`, `app/chamados/services/painel.py:362-380`, `app/chamados/services/declaracao_texto.py:651` |
| Perguntas e decisões | `carga_dos_cartoes_do_fio`, `disputas_do_chamado_em_lote` | Fio, janela do colaborador e portas de correção. Eleição unitária delega à função em lote. `app/chamados/services/fio.py:121-194`, `:303-448` |
| Catálogo | `MOTIVOS` e catálogo de ausências | O primeiro é consultado diretamente pelos leitores. O segundo já possui cache e invalidação no cadastro. `app/chamados/utils.py:40-53`, `app/ponto/catalogo/ausencias.py:263-286` |

**O que falta.** A conversa precisa fornecer esses insumos ao explicador, ao julgamento de órfão e aos leitores por pergunta, reaproveitando as mesmas instâncias e o mesmo instante da consulta. `app/chamados/services/fio.py:624-719`, `:762-785`.

Uma ressalva relevante. O explicador usa batidas **brutas** para determinados textos de diagnóstico. A testemunha do espelho usa o universo apurável. É necessário alimentar cada leitura com seu universo atual para preservar as frases. `app/chamados/services/explicador.py:47-80`, `:171-176`, `app/chamados/services/materializacao.py:1096-1107`.

## 3. Quem mais lê

Censo dos chamadores de produção encontrados pelos nomes e aliases das quatro funções do MODAL-LOTE.

- **Explicador.** O consumidor direto de `por_que_nao_fecha` é o montador do fio. O próprio explicador também chama a testemunha de aplicação e o diagnóstico de desvio. `app/chamados/services/fio.py:701`, `app/chamados/services/explicador.py:129`, `:201`.
- **Colaborador.** Chamados no aplicativo/PWA, janela de chamados e formulários de Avisos. `app/chamados/views.py:671`, `:701`, `app/chamados/services/janela_colab.py:98`, `app/chamados/services/fio.py:547-573`.
- **API.** Leitores de vitalidade, disponibilidade e projeções. `app/api/views.py:334`, `:1083`, `:2499`, `:2611`, `app/api/views_core.py:315`, `app/api/views_mensageria.py:559`, `app/api/foto_recebida.py:126`.
- **Resolver e Gestão de Campo.** Usam carga de vitalidade, dia do fato e disponibilidade das portas do fio. `app/chamados/services/resolver_caso.py:105`, `:386-390`, `app/chamados/services/resolver.py:98`, `app/core/views_gestao_campo.py:173-186`.
- **Copiloto.** O diagnóstico chega ao dia do colaborador, consumido pela mensageria. `app/chamados/services/pergunta_no_app.py:196`, `app/ponto/services/dia_do_colab.py:105-113`, `app/api/views_mensageria.py:1949`, `:1992-1993`.
- **Fábrica e cron de chamados.** O julgamento de órfão participa da criação das perguntas. `app/chamados/services/acoes_disputa.py:245-250`, `app/chamados/services/disputa_emissao.py:1192`, `:1219`, `app/ponto/management/commands/processar_alertas_turno.py:376-382`, `processar_alertas_avancados.py:183-189`, `detectar_ausencias.py:809-815`.
- **Classificação de falta.** C6, materialização, emissão, jornada, marcos e reconciliação. `app/chamados/juizes.py:816-820`, `:1696-1700`, `app/chamados/services/disputa_emissao.py:897-904`, `:1366`, `:1399`, `app/escala/servico_jornada.py:566`, `app/ponto/marcos.py:217-218`, `app/ponto/management/commands/reconciliar_grade.py:241-242`.
- **Materialização e validação.** A testemunha da tela compartilha os juízes com a porta de escrita. `app/chamados/services/materializacao.py:373`, `:853`, `:983-1088`, `app/chamados/services/validacao.py:826`, `app/colaboradores/services/calendario.py:164`.
- **Folha, espelho e rescisão.** `app/folha/previa.py:150-154`, `app/folha/services/rescisao_txt.py:129`, `app/relatorios/pdf_espelho.py:252`, `app/ponto/services/espelho.py:632`.
- **Turnos, escala e outros leitores operacionais.** `app/ponto/views.py:1630`, `:3430`, `app/ponto/nucleo.py:48`, `app/ponto/turno_leitura.py:89-95`, `app/escala/utils.py:1141`, `:1608-1611`, `app/escala/regua_defesa.py:356`, `app/escala/services/impacto_troca.py:18`, `app/colaboradores/services/feriado_do_posto.py:474`.

A alteração deve circunscrever a alimentação ao fio e conservar as chamadas avulsas, inclusive as portas que recalculam imediatamente antes da escrita. `app/chamados/juizes.py:963-1006`, `app/chamados/services/declaracao_texto.py:694-707`.

## 4. O que não precisa abrir junto

| Trabalho | Onde aparece | Decisão sugerida |
|---|---|---|
| Projeção O318, marco único e regularização | Cartão do colaborador. `app/templates/chamados/partials/_card_atendimento.html:113-197` | Retirar esse trabalho do modal administrativo. |
| Preparação do formulário da pergunta | Formulário do colaborador. `app/templates/chamados/partials/_formulario_pergunta.html:17-102` | Executar apenas para seus consumidores. |
| Disponibilidade de correção e reaberturas do colaborador | `app/templates/chamados/partials/_card_atendimento.html:98-106` | Preservar no aplicativo. |
| Explicação detalhada | Dentro da gaveta recolhida. `app/templates/chamados/partials/modal_fio.html:479-496` | Pode adiar a apresentação. O desenlace visível já depende da explicação. `app/chamados/services/fio.py:777-785` |
| Mensagens e descrição | Gaveta recolhida. `app/templates/chamados/partials/modal_fio.html:500-525` | Candidatas a renderização sob demanda. As propostas de texto ainda precisam das mensagens. |
| Geofence, folga, termômetro e relatório | Gaveta recolhida. `app/templates/chamados/partials/modal_fio.html:529-660` | Candidatos a renderização sob demanda, caso a medida justifique. |

Outro corte pequeno e concreto: o montador chama `marcos_do_lote`, que custa cinco consultas. Seu consumidor, `pergunta_sem_acao_possivel`, atualmente recebe `marcos`, mas seu corpo lê o veredito lavrado ou chama o juiz. Conferir a retirada dessa carga no fio com o selo de clique morto. `app/chamados/services/fio.py:608-610`, `:660-664`, `app/chamados/services/raiox.py:191-230`.

Os três contadores, a proposta de escala, a quantidade de órfãos, as respostas anteriores e as testemunhas de aplicação têm leitores visíveis, respectivamente em `app/templates/chamados/partials/modal_fio.html:15-20`, `:41-65`, `:665-678`, `:210-220`, `:239-329`.

## 5. Escrita ao abrir

A sequência atual é:

1. Conferir o gestor e buscar o colaborador. `app/chamados/views.py:998-1002`.
2. Marcar todas as mensagens dele destinadas ao DP com `lido_dp_em` ainda vazio. Um UPDATE, preenchido com o instante atual. `app/chamados/views.py:1006`, `app/chamados/services/nota.py:132-139`.
3. Montar o fio e renderizar. O GET entrega sucesso sem mensagem de recusa. `app/chamados/views.py:1008-1082`, `app/core/respostas.py:195-208`.

A abertura repetida preserva o instante do primeiro lido. A página completa possui comportamento diferente, sem essa chamada. `app/chamados/services/nota.py:132-139`, `app/chamados/views.py:773-829`.

A trilha de acesso passa pelo middleware. O aviso de ata ausente também pode produzir registro de logging. `app/core/middleware.py:85-190`, `app/chamados/services/declaracao_texto.py:67-79`.

O UPDATE de lido não atualiza diretamente o `PlacarNavbar`. O cliente atual limpa visualmente os indicadores antes do fetch. A fatia (3) tem o contrato separado de atualização imediata da linha e da pílula. `app/chamados/services/nota.py:132-139`, `app/core/models.py:494-539`, `app/templates/chamados/painel_gestao.html:559-570`, `x_2_aval.txt`, item 3g.

## 6. De onde vem o tempo fora das consultas

- **HTML.** O molde percorre chamados, perguntas, histórico de respostas, mensagens e formulários. Há um retrato histórico de 1.725.888 bytes e 26.058 nós numa abertura. `app/templates/chamados/partials/modal_fio.html:69`, `:161`, `:210`, `:509`, `app/chamados/tests/test_selo_modal_pior_caso.py:1-18`.
- **Python.** Existem várias passagens pelos chamados e perguntas, construção de mapas, classificação e desserialização dos campos JSON dos modelos. `app/chamados/services/fio.py:336-448`, `:624-795`, `app/chamados/services/raiox.py:144-164`.
- **Grade.** Reduzir SQL pode aumentar a quantidade de células materializadas em Python. O código registra uma tentativa anterior de reduzir consultas que aumentou o tempo em 20%. `app/chamados/juizes.py:717-752`.
- **Navegador.** O HTML recebido passa por `innerHTML`, localização das âncoras, posicionamento e ativação do HTMX. `app/templates/chamados/painel_gestao.html:572-591`.
- **Mapa.** No modal, o Google Maps é carregado no primeiro clique. Na página completa há Leaflet externo e histórico GPS. `app/static/js/geo-colab-map.js:17-28`, `:94-109`, `app/templates/chamados/fio_colaborador.html:125-132`, `:303-304`.
- **Processadores de contexto.** Em cache frio, o processador da IA pode consultar status por HTTP, com timeout de 60 segundos. O processador de pautas também pode trabalhar sem que o modal use seus dados. Participação nos 6,75 segundos [nao verificado]. `app/core/context_processors_ia.py:22-32`, `app/core/views_ia.py:23-61`, `app/pautas/context_processors.py:16-34`.

## 7. O contrato

**Recomendação única:** alimentação em lote por fio, com vida limitada à requisição, preservando os mesmos juízes e o HTML entregue. `app/chamados/juizes.py:963-1006`, `app/chamados/services/carga_pergunta_viva.py:67-196`.

Ordem proposta, pela economia esperada na medida histórica de 27 chamados:

| Corte | Produto | Economia estimada | Teto produto/teste | [nao verificado]
|---|---|---|---|
| 1. Alimentar julgamentos | `fio.py:336-448`, `:624-785`; `explicador.py:96-201`; `disputa_emissao.py:845-894` | 150–280 consultas de célula, vínculo, batida e testemunhas [nao verificado] | 150/170 linhas |
| 2. Reusar mensagens e fatos carregados | `declaracao_texto.py:595-684`, `fio.py:597` | Até 26 consultas redundantes de Followup num fio de 27 candidatos, além das releituras dos fatos [nao verificado] | 45/55 linhas |
| 3. Eliminar trabalho administrativo sem leitor e órfão duplicado | `fio.py:608-610`, `:709-760`, `:762-785`, `views.py:1017` | 5 consultas fixas de marcos, mais as voltas evitadas de O318 e órfão [nao verificado] | 35/45 linhas |
| 4. Render e contexto | `chamados_tags.py:171-225`, `:253-271`, `context_processors_ia.py:22-32`, `pautas/context_processors.py:16-34` | Economia SQL variável; possível economia de rede e CPU [nao verificado] | 20/30 linhas |

Essas economias se sobrepõem. Os 148 CelulaDia, 91 EscalaColaborador e 64 Batida somam 303 consultas históricas. Parte delas já pode ter desaparecido na cópia atual. `x_1_linha.md:1`, `app/chamados/tests/test_selo_teto_modal.py:183-187`.

**Selos de cada corte:**

- Corte 1. `test_e3_c8b_sem_banco.py:295-313`, `test_e3_c8c_orm.py:35-95`, `test_selo_identidade_fio_explicacao.py:62-108`.
- Corte 2. `test_porta_nota_do_fio.py:235-241`, `test_paridade_fio_modal_f8.py:62-84`.
- Corte 3. `test_clique_morto.py:64-105`, `test_e4c_f5_82_render_le_o_juiz.py:197-219`.
- Corte 4. `test_selo_modal_pior_caso.py:57-99`, `test_selo_teto_modal.py:81-164`.

Todos os testes acima ficam em `app/chamados/tests/`. [nao verificado]

**Ponto de parada.** Medir após cada corte e encerrar no primeiro que entregue o modal em até 1 segundo nos dois grupos da sonda, com equivalência dos textos, ações e efeitos de leitura. A possibilidade de alcançar esse tempo apenas com os cortes 1 e 2 é [nao verificado].

A proposta de escala continua recalculada pela sua porta. O veredito lavrado existente continua sob o escritor `lavrar_perguntas_stale`. Nenhum novo resultado persistido é necessário no desenho. `app/chamados/services/proposta_no_fio.py:86-119`, `app/chamados/services/raiox.py:133-142`.

## 8. A medida

A casa já possui sonda por função em `app/chamados/tests/test_profile_e53.py:60-159` e `app/chamados/tests/test_selo_teto_modal.py:99-153`.

Passos propostos na cópia de testes: [nao verificado]

1. Selecionar 20 pessoas pelo peso do fio, considerando chamados totais, vivos, perguntas e mensagens, e 20 próximas da mediana desses volumes [nao verificado].
2. Chamar o GET real de `chamados:modal_fio`, autenticado como DP. `app/chamados/urls.py:50`.
3. Medir tempo, `len(captured_queries)`, tamanho de `response.content` e contagem de chamadas/consultas dos quatro juízes, da montagem, da proposta e do render. Usar o modelo da sonda existente.
4. Instrumentar tempos inclusivos e exclusivos, evitando somar duas vezes consultas de funções aninhadas [nao verificado].
5. Executar em transação desfeita para que o lido não persista. Uma segunda passagem com `nota.marcar_lidas` substituída por operação vazia permite medir exclusivamente a leitura. `app/chamados/services/nota.py:132-139`.
6. Comparar antes/depois com o mesmo relógio, dados e usuá

[truncado em 20000 de 24273 caracteres]

## 30/12 04:14 · sessao 4f3b7cfea1cd · - · - · origem=Ronald (tmux)

- O lote adequado já existe. `carga_da_vida` alimenta células, vínculos, ausências, trilha, testemunhas e turnos do mesmo C6, com uso atual pela Resolver, gestão de campo e calendário. `app/chamados/services/carga_pergunta_viva.py:67-196`, `app/chamados/juizes.py:2870-2894`, `app/chamados/services/resolver_caso.py:386-390`.
- `turnos_do_colab` custa uma leitura explícita de Batida, mais uma de CelulaDia e uma ou duas de EscalaColaborador quando há histórico pertinente. Consultas auxiliares adicionais [nao verificado]. `app/ponto/turnos.py:3154-3247`, `app/escala/alimentacao.py:160-169`.
- `classificar_falta` já admite `carga` e relógio, com o mesmo corpo de julgamento. `app/escala/servico_jornada.py:280-293`.
- O explicador faz uma leitura de batidas cruas por disputa datada. Deve preservar esse universo descritivo ao compartilhar a carga, assim como a testemunha apurável do juiz. `app/chamados/services/explicador.py:120-183`.
- A proposta textual ignora o prefetch de mensagens ao filtrar e ordenar novamente os followups. `app/chamados/services/declaracao_texto.py:651`, `app/chamados/services/fio.py:597`. O lote de marcos e perguntas por fato existe para reutilização em `app/chamados/services/declaracao_texto.py:595-631`.
- O selo atual do modal usa 10 chamados e 330 perguntas, teto de 1.238 consultas e sonda por função. `app/chamados/tests/test_selo_teto_modal.py:28-153`, `app/chamados/tests/test_selo_teto_modal.py:187`. A Resolver já prova custo constante entre 1 e 50 casos, por bloco mensal. `app/chamados/tests/test_resolver_lista_autoridades.py:842-886`.

Censo completo dos chamadores diretos identificados e os detalhes das cargas foram encaminhados ao agente principal. Nenhum arquivo alterado.

## 30/12 04:14 · sessao 7449173342d0 · - · - · origem=Ronald (tmux)

## Contrato e portão

- O aval x_2 delimita a fatia como registro, sem construção. A linha MODAL-LOTE na cópia conserva a medida histórica de setembro. `app/docs/TICKETS.md:1163`.
- A DIA mantém o contrato em 19/20, com 17 sítios encaminhados à O280 e seis congelados. A fatia deve consumir os juízes existentes, sem alterar seu comportamento. Se for indispensável modificar o juiz do turno, encaminhar à dona da obra. `app/docs/CORTES.md:3664`, `app/docs/CORTES.md:3669`, `CLAUDE.md:273-276`.
- A própria DIA já reduziu o teto do modal de 2837 para 1238 consultas na fixture de 330 perguntas. Os números de setembro exigem nova medição. `app/chamados/tests/test_selo_teto_modal.py:184-187`.
- Teto sugerido de 250 linhas de produto, 300 de teste e duas voltas [nao verificado]. Parar no primeiro corte que alcance um segundo nas duas amostras, com equivalência de conteúdo e comportamento. [nao verificado]
- Reaproveitar `CargaDaVida` e `CargaDaJanela` mantém a leitura no juiz atual. `app/chamados/services/carga_pergunta_viva.py:67-174`, `app/ponto/turnos.py:3309-3427`.

## Medição e casos vermelhos

- A sonda `test_profile_e53.py:60-159` já instrumenta o GET real e mede tempo, consultas, chamadas e tamanho da resposta. Ampliar aos quatro juízes da MODAL-LOTE, selecionar previamente os 20 mais pesados e 20 comuns e executar cada GET em transação desfeita, preservando o efeito do lido durante o render e sem persistir seus efeitos. Não encontrei sonda pronta para os 40 casos [nao verificado].
- Carga da vida de 1 e 4 perguntas gera exatamente três leituras adicionais, com mesmo julgamento. `app/chamados/tests/test_e3_c8b_sem_banco.py:295-313`.
- Vínculo alimentado deve consumir zero consultas avulsas, incluindo célula sem vínculo e geradora de outro colaborador. `app/escala/tests/test_escala_vigente_pergunta_a_celula.py:118-147`, `app/chamados/tests/test_e3_c8c_orm.py:68-95`.
- Identidade de instância por pergunta, explicação igual e julgamento C7 preservados. `app/chamados/tests/test_selo_identidade_fio_explicacao.py:62-108`, `app/chamados/tests/test_explicador_disputa.py:46-128`, `app/chamados/tests/test_explicador_disputa.py:167-182`.
- Lido no modal, idempotência e comportamento distinto do fio completo. `app/chamados/tests/test_paridade_fio_modal_f8.py:62-84`, `app/chamados/tests/test_porta_nota_do_fio.py:235-241`.
- A comparação integral do HTML deve congelar relógio e normalizar apenas o token CSRF. Há precedente de equivalência de bytes e nós. `app/chamados/tests/test_selo_modal_pior_caso.py:1-19`.

PERGUNTAS DE LEI: 0. O dossiê segue a regra de origem, testemunha, RED, medição e entrada existentes. `CLAUDE.md:9-28`, `CLAUDE.md:255-283`.

## 30/12 04:14 · sessao a07583f174e4 · - · - · origem=Ronald (tmux)

- Central abre o modal, enquanto a página completa tem resumo e histórico GPS próprios. `app/chamados/urls.py:24`, `app/chamados/urls.py:50`, `app/chamados/views.py:790`, `app/chamados/views.py:1015`.
- O modal calcula três contadores visíveis, faixa de proposta e contagem de órfãos. `app/templates/chamados/partials/modal_fio.html:15`, `:41`, `:665`.
- Projeção O318 e preparação do formulário do colaborador são despesas evitáveis nesse modal. Seus consumidores estão em `app/templates/chamados/partials/_card_atendimento.html:113` e `app/templates/chamados/partials/_formulario_pergunta.html:17`. Preservar os consumidores do aplicativo e API.
- Explicação, mensagens e blocos de sistema ficam recolhidos, mas a explicação também alimenta o desenlace visível. `app/templates/chamados/partials/modal_fio.html:119`, `:479`, `app/chamados/services/fio.py:777`.
- Abertura marca mensagens do colaborador como lidas antes de renderizar, em UPDATE idempotente. Não atualiza PlacarNavbar diretamente. `app/chamados/views.py:1006`, `app/chamados/services/nota.py:132`, `app/core/models.py:494`.
- Possível latência de rede no render parcial: processador IA consulta status HTTP em cache frio, com timeout de 60 segundos. `app/config/settings/base.py:85`, `app/core/context_processors_ia.py:22`, `app/core/views_ia.py:23`. Participação no tempo medido [nao verificado].
- Selo atual de 1.238 consultas para 10 chamados e 330 perguntas, com sonda existente por função. `app/chamados/tests/test_selo_teto_modal.py:31`, `:99`, `:187`.

## 30/12 04:08 · sessao 2bff6f380131 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED-CERTO e Chromium | onde: app/core/tests/test_smoke_operador_botoes.py:69

## Entrega

Diff na cópia, com HEAD na base solicitada. Conferência textual do diff concluída. Suíte, RED e mutantes executados [nao verificado]. [nao verificado]

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/core/intake_operador.py` | 104 |
| `app/core/views_ia.py` | 29 |
| `app/templates/core/_copiloto.html` | 32 |
| **Produto** | **165 / 180** |
| `app/core/tests/test_ia_operador.py` | 125 |
| `app/core/tests/test_smoke_operador_botoes.py` (novo) | 115 |
| **Testes** | **240 / 240** | [nao verificado]

O arquivo novo foi contabilizado separadamente pelo numstat contra `/dev/null`.

## Defeitos a plantar

Legenda dos arquivos

- **O** — `app/core/intake_operador.py`
- **V** — `app/core/views_ia.py`
- **C** — `app/templates/core/_copiloto.html`
- **T** — `app/core/tests/test_ia_operador.py`
- **S** — `app/core/tests/test_smoke_operador_botoes.py`

Resultados dos mutantes [nao verificado].

| Decisão | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| P-1 | V:155 `identidade = uuid4().hex` → `identidade = 'fixa'` | `test_lote_usa_a_fila_de_hoje_com_o_escopo`, T:283 |
| P-1 | V:505 `_botoes_da_proposta(estado['id'])` → `_botoes_da_proposta('fixa')` | `test_pagina_antiga_com_sim_digitado`, T:402 |
| P-2 | V:916 `if 'proposta' in request.POST and (not identidade or request.POST['proposta'] != identidade):` → `if False:` | `test_confirmar_previa_velha`, T:382 e `test_cancelar_previa_velha`, T:385 |
| P-2, compatibilidade | V:916, na mesma condição, exigir a identidade também no sim digitado | `test_pagina_antiga_com_sim_digitado`, T:402 |
| P-3 | V:945 `'colab': proposta.get('colab')}, 'cancelada')` → `'colab': proposta.get('colab')}, 'recusada')` | `test_cancelar_previa_viva`, T:388 |
| P-4 | C:187, retirar `if(env.disabled)return;` de `enviar` | `test_clique_duplo_um_post`, S:95 |
| P-4 | C:189, retirar `apagarBotoes();` imediatamente antes de `bolha('Voce',acao?acao.rotulo:q,'#f1f3f4');` | `test_nova_pergunta_apaga_os_botoes`, S:102 |
| P-4 | C:176 `min-height:36px;flex:1` → `min-height:20px;flex:1` | `test_origem_no_chromium`, S:69 |
| P-5 | C:166 `linha.textContent=busca;c.appendChild(linha);` → `linha.innerHTML=busca;c.appendChild(linha);` | `test_linha_de_busca_e_texto`, S:109 |
| P-5 | O:100 `termo = entrada['termo'] if _dito(entrada['termo'], frase) else ''` → `termo = entrada['termo']` | `test_termo_nao_dito_na_busca`, T:410 |
| P-6 | O:76 `if not all(any(t in n for n in nome) for t in termos):` → `if not _dito(pessoa['nome'], frase):` | `test_nome_pela_metade_caio`, T:427 |
| P-6 | O:92 `if nomes_vizinhos[vizinha]:` → `if False:` | `test_sobrenome_vizinho_recusa_joao`, T:430 |
| P-6 | O:183 `len(ativos) == 1` → `len(ativos) >= 1` | `test_dois_marcios_ativos`, T:438 |
| P-6 | O:168, substituir o `re.sub` que retira `dias` seguido de número pela frase integral | `test_dias_com_numero_nao_e_sobrenome`, T:446 |
| P-6 | O:176 `if inteiros:` → `if False:` | `test_nome_inteiro_desempata_ativos`, T:451 |
| P-7 | O:315, substituir `partes.append(f"{n} " + ('pergunta sem resposta' if n == 1 else 'perguntas sem resposta') + '.')` por `partes.append(f"perguntas_sem_resposta: {n}")` | `test_consulta_em_aberto_em_frases`, T:459 |
| P-8 | V:516 `f' Havia outro com esse nome: {outro.nome}, {situacao}.'` → `f' Havia outro com esse nome: {situacao}.'` | `test_origem_no_chromium`, S:69 |

## Caso de origem

Texto esperado pela leitura do código e da fixture. Renderização [nao verificado].

**«existe a escala 5x2 com horario 11:46 a 21:20»**

> Procurei escala 5x2, 11:46 a 21:20: 1 achada
>
> Achei 1 escala: OP-5X2, 5x2, das 11:46 às 21:20.

O:96, O:308.

**«coloca o joao da silva nela a partir de hoje»**

> Procurei pessoa "joao da silva": 2 achados
>
> João da Silva: escala OP-6X1 6x1 -> OP-5X2 5x2 a partir de 29/12/2026; Fora do teto ou das folgas. Semana: 42h50, teto 42h00. Folgas: 2, a regra pede 2.. Responda sim (ou clique Confirmar) para trocar. Havia outro com esse nome: João da Silva, desligado.
>
> **Confirmar** **Cancelar**

O aviso de carga acima decorre da fase geral cadastrada para a data da fixture. O:96, V:516, V:1040, `app/core/migrations/0018_carga_semanal.py:15`.

O smoke exige o clique em 375 px, os dois botões lado a lado, altura mínima de 36 px, uma gravação e autoria do usuário que confirmou. S:69.

**LEI-AKITA:** origem=C:186 e V:899, testemunha=proposta viva e buscas do core, RED=S:69 e T:382, quem-mais-le=`app/templates/base.html:408`, juizes novos=0, padrao=Single Source of Truth.

## 30/12 04:03 · sessao fbaf09cff27c · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/core/tests/test_batida_sem_rede.py:54

Cura V-1 a V-8 entregue na cópia, sem commit. `git diff --check` passou. RED, GREEN e mutantes [nao verificado], conforme a divisão de trabalho solicitada. [nao verificado]

### Numstat contra a base

| Arquivo | Entram | Saem |
|---|---:|---:|
| app/static/pwa.js:52 | 55 | 36 |
| app/api/identidade_da_batida.py:4 | 3 | 9 |
| app/core/context_processors.py:171 | 2 | 2 |
| **Produto** | **60/60** | **47** |
| app/core/tests/navegador_sem_rede.py:53 | 10 | 4 |
| app/core/tests/test_batida_sem_rede.py:54 | 52 | 14 |
| app/core/tests/test_batida_sem_rede_casca.py:67 | 1 | 2 |
| app/core/tests/test_batida_sem_rede_desfecho.py:44 | 12 | 3 |
| **Teste** | **75/75** | **23** | [nao verificado]

### Mutantes para o Code

Quedas esperadas, ainda [nao verificado].

| Decisão | Trecho literal e troca proposta | Teste | [nao verificado]
|---|---|---|
| V-1 | Em `pwa.js:52`, restaurar o banco padrão `juliani-offline`, versão 2. | `test_R05_troca_de_conta_e_volta_do_dono`, linha 54, e `test_R06_legado_sem_dono_fica`, linha 68. |
| V-2 | Em `pwa.js:130`, substituir `ultima && ultima !== identidade ? null : identidade` por `identidade`. | `test_toque_em_aba_de_A_depois_de_B_entrar`, linha 74. |
| V-3 | Em `identidade_da_batida.py:5`, substituir `return str(colaborador_id)` pela assinatura Django dependente de `SECRET_KEY` da base. | `test_rotacao_da_chave_preserva_autoria`, linha 81. |
| V-5 | Em `pwa.js:242`, restaurar `const recusada = d?.http >= 400 && d?.http < 500;`. | `test_T1_T5_T6_recusas_tres_reconexoes_e_texto`, linha 44. |
| V-6 | Em `pwa.js:222`, retirar o `.catch(err => console.warn('Desfecho offline:', err))`. | `test_falha_ao_gravar_ou_apagar_desfecho_nao_interrompe`, linha 61. |
| V-7 | Em `pwa.js:56`, substituir a criação do temporizador por `const prazo = null;`. | `test_banco_sem_resposta_registra_sw_e_libera_botao`, linha 86. |
| V-8 | Em `pwa.js:96`, retirar a condição que consulta `indexedDB.databases()` antes de abrir o banco. | `test_login_e_gestao_sem_banco_nao_abrem_banco`, linha 96. |

**Ajuste adicional dentro do teto:** a asserção da casca que exigia a assinatura antiga passou a conferir o número textual do colaborador, em `app/core/tests/test_batida_sem_rede_casca.py:75`.

O leitor legado do ensaio segue a leitura encontrada em `e5ee05243:app/static/pwa.js`, conforme a alternativa autorizada em `app/core/tests/test_batida_sem_rede.py:33`.

PERGUNTAS DE LEI: 0

## 30/12 04:00 · sessao babf716a0fd7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 9 | lista 4 | proximo: volta de cura | onde: app/chamados/services/painel.py:238

## Veredito por item do aval

| Item | Veredito | Fundamentação |
|---|---|---|
| 3a | DIFERE | Retiradas autorizadas feitas. A lista detalhada perdeu também o filtro por pessoa ao abrir a conversa. `app/templates/chamados/painel_gestao.html:670`, `app/templates/chamados/partials/_lista_chamados.html:44` |
| 3b | CUMPRE | Situacional em Atalhos, Nova, Colunas condicionadas ao modo detalhado e Arquivados abrindo a gaveta. `app/templates/chamados/painel_gestao.html:15`, `:97`, `:111`, `:218` |
| 3c | DIFERE | A linha contém os campos pedidos, mas pode apresentar uma nota automática como última fala humana. `app/chamados/services/painel.py:510`, `app/templates/chamados/partials/_lista_resumo.html:48` |
| 3d | DIFERE | A pílula pode omitir pessoas com mensagens não lidas presentes na fila padrão. `app/chamados/services/painel.py:238`, `:333` |
| 3e | DIFERE | Devolver usa a porta existente, mas oferece e anuncia devolução inclusive quando o chamado permanece encerrado. `app/chamados/views_arquivar.py:81`, `:199` |
| 3f | CUMPRE | Retirada a abertura automática da primeira linha. Endereço explícito continua abrindo o fio. `app/templates/chamados/painel_gestao.html:468` |
| 3g | DIFERE | A medida apresentada atende ao tempo pedido. Há falhas de atualização imediata e de coerência entre lista e pílulas. `app/templates/chamados/painel_gestao.html:339`, `:368`. Medida de x_4 [nao verificado] independentemente. |

## Bloqueios

**B1 — Mensagens omite pessoas da própria lista.**

A lista padrão admite todo chamado em `COBRANCA` e exclui os verbos Arquivado e Histórico. A conta de Mensagens acrescenta a exigência `if v`, excluindo também o registro cuja natureza produz verbo `None`. `app/chamados/services/painel.py:238`, `:333-350`.

Caminho de produção possível pela passagem de um chamado de auditoria de Registrado para Em análise, seguida de mensagem do titular. A transição é permitida e o módulo de auditoria continua produzindo verbo `None`. A porta de resposta aceita chamados vivos. `app/chamados/catalogo/motor.py:105`, `app/chamados/catalogo/natureza.py:19-52`, `app/chamados/services/resposta_tardia.py:35`, `app/chamados/views.py:1268`.

**Conserto** — em `app/chamados/services/painel.py:239`, derivar a seleção de mensagens do conjunto efetivamente admitido na fila padrão.

**B2 — A última fala humana pode ser uma nota escrita pelo sistema.**

O aceite de agenda e de escala produz textos automáticos com `autor_tipo='colaborador'`. Esses textos passam pelo seletor da última mensagem, inclusive quando pertencem a outro chamado já resolvido da pessoa. `app/chamados/services/acoes_chamado.py:159`, `:204`, `app/chamados/services/painel.py:510-515`.

Também existe exclusão pelo texto literal do aviso de comprovante. Uma pessoa que escreva aquele mesmo texto perde a sua fala na seleção. A porta aceita texto livre e o grava como mensagem. `app/chamados/views.py:1268`, `app/chamados/services/painel.py:513`.

**Conserto** — corrigir a identificação da fala humana na origem e na consulta de `painel.py:510-515`, aproveitando os campos existentes e tratando explicitamente o legado. A procedência dos textos antigos sem identificação suficiente permanece [nao verificado].

**B3 — Resposta gravada pode ficar invisível na lista imediatamente após o ato.**

Na conversa da Central, o caminho legado grava a mensagem antes da tentativa de transição. Se a transição for recusada, devolve um envelope de erro, embora a mensagem tenha sido registrada. O novo listener exclui todo envelope desse tipo da atualização da lista. `app/chamados/services/fio.py:1295`, `:1341-1373`, `app/templates/chamados/painel_gestao.html:368`.

**Conserto** — em `painel_gestao.html:364-368` e no envelope da resposta, identificar se houve alteração efetivamente gravada. Atualizar a lista quando houve escrita, inclusive parcial.

**B4 — O lavrado pode recolocar uma contagem antiga sobre a lista nova.**

O escritor calcula o placar, realiza outras contas e somente ao final grava `lavrado_em`. Uma decisão humana e a atualização da lista podem ocorrer entre esses momentos. O placar anterior ganha carimbo posterior ao da lista e passa pela comparação do navegador. `app/core/management/commands/lavrar_badge_navbar.py:39`, `:65`, `:92-93`, `app/templates/chamados/painel_gestao.html:339-356`.

Além disso, um placar genuinamente mais novo altera o número da pílula sem alterar as linhas correspondentes.

**Conserto** — corrigir a referência temporal do dado no escritor e fazer a atualização das pílulas de trabalho acompanhar a atualização da lista. `app/chamados/services/painel.py:233`, `app/templates/chamados/painel_gestao.html:339`.

**B5 — Devolver pode anunciar sucesso sem devolver o chamado à fila.**

Um chamado silenciado e posteriormente encerrado por motivo comum continua elegível ao botão. A transição para encerrado não limpa os campos do silêncio. Para pessoa ativa, a porta apenas levanta o silêncio, mantém o encerramento, escreve nota de devolução e retorna sucesso. `app/chamados/models.py:262`, `app/chamados/views_arquivar.py:81-106`, `:199`.

Em dois pedidos concorrentes, a releitura sob trava existe, mas a porta não verifica novamente se ainda há devolução a fazer. O segundo pedido pode escrever outra nota de resgate mesmo quando `arquivo.levantar` retorna `False`. `app/chamados/models.py:1560`, `app/chamados/services/arquivo.py:194-198`, `app/chamados/views_arquivar.py:93-106`.

**Conserto** — alinhar o botão à pré-condição real da porta e fazer a conferência sob a trava, antes da nota de sucesso. `app/chamados/views_arquivar.py:81-106`, `:199`.

**B6 — Perda do filtro por pessoa na detalhada.**

O clique anterior abria o fio e filtrava por colaborador, guardando página e rolagem para retornar. O novo clique somente abre o fio. Restou apenas a função para limpar um filtro recebido por endereço. Remoção adicional demonstrada em x_2 e no código atual. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:670-673`.

**Conserto** — preservar a funcionalidade do filtro por pessoa e sua volta, mantendo a abertura explícita do fio.

**B7 — Incompatibilidade durante a subida.**

- Molde novo com servidor antigo. Mensagens aparece sem sua seleção correspondente e sem os dados novos do placar. `app/templates/chamados/painel_gestao.html:46`, `:379`, `app/chamados/services/painel.py:238-242`, `:349-350`.
- Página antiga ainda aberta com servidor novo. A gaveta nova chama `buscarArquivados` e `devolverChamado`, cujas definições agora estão na página principal nova. A página antiga não recebeu essas definições. `app/templates/chamados/partials/_busca_arquivados.html:5`, `:22`, `:56`, `app/templates/chamados/painel_gestao.html:447-466`.

**Conserto** — manter compatibilidade dos handlers da gaveta e habilitar os novos controles quando o produtor correspondente estiver disponível.

**B8 — Cobrar TODOS pode interpretar a busca diferentemente da lista.**

O campo correto passou a viajar. Entretanto, a lista usa `f_q` diretamente, enquanto a cobrança aplica `.strip()` aos filtros. Uma busca contendo espaços nas extremidades pode selecionar conjuntos distintos, embora a confirmação anuncie os filtros da tela. `app/templates/chamados/painel_gestao.html:62`, `:71`, `app/chamados/services/painel.py:118-123`, `app/chamados/views_cobrar.py:160-174`.

**Conserto** — uniformizar a normalização do texto na fonte compartilhada dos filtros.

**B9 — Pronto ainda não demonstrado integralmente.**

O ensaio no navegador utiliza três pessoas. O ensaio de 6.000 chamados verifica consultas pelo cliente Django. São provas distintas. `app/chamados/tests/test_smoke_central_limpa.py:85-99`, `app/chamados/tests/test_central_rapida.py:94-116`.

O caso de origem completo no navegador real, as fotos das três telas e o resultado individual de p12 no anexo x_4 permanecem [nao verificado].

**Conserto** — completar a prova exigida pelo aval e apresentar os resultados correspondentes ao código final.

## Respostas às 13 perguntas

**1. Pílulas.** Há um único juiz para Validar, Cobrar e Decidir. Contagens e seleção usam a mesma partição, nos dois modos, considerando os filtros de busca, empresa, praça, pessoa e urgência. Ressalvas B1 e B4. `app/chamados/services/painel.py:113-131`, `:234-235`, `:336-356`.

**2. Mensagens.**

| Conteúdo | Conta como não lido? | Pode aparecer como última mensagem? |
|---|---|---|
| Mensagem do colaborador | Sim | Sim |
| Mensagem humana do DP | Não | Sim |
| Nota de sistema | Não | Não |
| Cobrança do DP | Não | Não |
| Aviso de comprovante | Sim | Não |
| Nota automática atribuída ao colaborador | Sim, se estiver na fila | Sim |
| Chamado arquivado, registrado ou encerrado | Não | Sim, se a pessoa tiver outro chamado na lista |

`app/chamados/services/painel.py:238-242`, `:510-515`, `app/chamados/tests/test_central_rapida.py:167-183`.

O comprovante conta expressamente como aviso por ler no teste. A intenção de incluí-lo na pílula, diante do termo *mensagem* no aval, permanece [nao verificado]. As falhas comprovadas estão em B1 e B2. [nao verificado]

**3. Atualização imediata.** Cobrança individual, cobrança em massa, validação inline e devolução chamam a lista novamente após sucesso. `app/templates/chamados/partials/_js_cobranca.html:56`, `app/templates/chamados/partials/_lista_chamados.html:132`, `app/templates/chamados/painel_gestao.html:85`, `:463`.

Há recusa com tipo `aviso` que solicita lista novamente, pois a condição filtra somente `erro`. O ciclo da lista termina no próprio swap. `app/chamados/services/fio.py:1378`, `app/templates/chamados/painel_gestao.html:363-368`.

A proteção contra resposta atrasada está presente e tem teste específico. O relógio local do navegador afeta o agendamento do tick, enquanto a comparação de frescor usa carimbos do servidor. B3 e B4 continuam procedentes. `app/templates/chamados/painel_gestao.html:339`, `:374-376`, `app/chamados/tests/test_smoke_central_limpa.py:101-121`.

**4. Página 2.** Ao desaparecer o último caso da última página, a atualização pede a página corrente e o `Paginator.get_page()` ajusta para a última página existente. A tela então adota o número devolvido. `app/chamados/services/painel.py:362`, `:504`, `app/templates/chamados/painel_gestao.html:366`, `:434`. Ensaio específico de decidir o último caso da página 2 [nao verificado].

**5. Devolver.** Permissão `gerir_chamados`, POST e recusa por departamento estão na porta existente. Há exigência de motivo para reabertura de desligado. O motivo não é exigido pelo servidor para simplesmente levantar o silêncio de um chamado ainda vivo. `app/chamados/views_arquivar.py:60-93`. As falhas de encerramento e concorrência estão em B5.

**6. Cobrar TODOS.** Prévia e envio compartilham os filtros capturados e o envelope assinado delimita os destinatários autorizados pela confirmação. O verbo da pílula ativa não é enviado. A confirmação anuncia a fila Cobrar, independentemente da pílula ativa. `app/templates/chamados/painel_gestao.html:62-81`, `app/chamados/views_cobrar.py:163-174`, `:219-235`. Divergência de normalização em B8.

**7. Portas existentes.** Inconsistências por posto conserva a rota e a view. A retirada de seu botão foi autorizada. Histórico virou a gaveta Arquivados, o telefone permanece na conversa e a abertura por endereço explícito é preservada. `app/colaboradores/urls.py:84`, `app/colaboradores/views.py:3389`, `app/templates/chamados/painel_gestao.html:416-418`, `:468-485`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:9`. A perda adicional é B6.

**8. Teclado, foco e 375 px.** Resumo usa botão nativo. A detalhada aceita Enter e Espaço. A restauração de foco procura a linha substituída quando o elemento anterior saiu do DOM. Se o foco estiver em um campo conectado na conversa, essa condição não o retira. `app/templates/chamados/partials/_lista_resumo.html:48`, `app/templates/chamados/partials/_lista_chamados.html:36`, `app/templates/chamados/painel_gestao.html:304-312`. O teste contempla mouse a 375 px e teclado a 1366 px. `app/chamados/tests/test_smoke_central_limpa.py:48-99`.

**9. Escape.** Nos três moldes examinados, nome, assunto e mensagem passam pelo escape do template, e nome inserido em JavaScript usa `escapejs`. Os atributos textuais são delimitados por aspas. `app/templates/chamados/partials/_lista_resumo.html:48-63`, `app/templates/chamados/partials/_lista_chamados.html:37-59`, `app/templates/chamados/partials/_busca_arquivados.html:45-46`.

**10. Consultas.** O resumo carrega colaboradores, posto, empresa e últimas mensagens por lote. Propostas passam a uma requisição limitada a 25 pessoas. `app/chamados/services/painel.py:503-515`, `app/chamados/views.py:890-898`. Há saldo na detalhada e nas contas da abertura, descrito em L1.

**11. Subida.** Há quebra funcional nos dois sentidos descritos em B7. Gravação automática indevida decorrente especificamente dessa incompatibilidade [nao verificado].

**12. Outras telas.** A cobrança compartilhada continua disponível na casca administrativa. O novo refresh é condicionado à existência de `atualizarListaCentral`. Meus Arquivados possui consulta própria. Não encontrei chamador de produção restante de `arquivarChamado`. `app/templates/base.html:400`, `app/templates/chamados/partials/_js_cobranca.html:56`, `app/templates/chamados/partials/_meus_arquivados.html:59`. A incompatibilidade de `buscarArquivados` está em B7.

**13. Testes, órfãos e teto.** Abaixo. [nao verificado]

## LISTA

1. **Consultas e contas remanescentes.** A detalhada lê `atribuido_a` sem incluí-lo no `select_related`. A abertura completa ainda calcula contadores antigos que perderam a exibição central. `app/chamados/services/painel.py:101-104`, `:215-229`, `app/templates/chamados/partials/_lista_chamados.html:99-102`.
2. **L-111.** A retirada do escritor de `__qcSticky` deixou seu leitor dormente. Também permanecem `RESUMO_ON`, `montarResumo` e `colapsarNomes`, sem função efetiva. Limpar no marco. `app/templates/chamados/partials/_lista_chamados.html:146-154`, `app/templates/chamados/painel_gestao.html:393`, `:403-413`, `app/docs/LEIS.md:139`.
3. **Raio-X com Mensagens ativa.** O novo verbo chega à lente, que o converte em seleção geral de acionáveis. `app/templates/chamados/painel_gestao.html:639`, `app/chamados/views.py:1688-1690`.
4. **Foco e rolagem.** A conversa não possui transferência explícita de foco ao abrir nem retorno de foco à linha ao fechar. A rolagem restaurada pode ficar diferente quando a página diminui. `app/templates/chamados/painel_gestao.html:304-312`, `:510-559`, `:575-580`.

## Teto e prova

Minha contagem das linhas adicionadas nos patches fornecidos, excluindo os cabeçalhos do diff:

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Adições em x_2 e x_3 | 320 | 417 |
| Teto | 350 | 450 |
| Saldo | 30 | 33 |

Os dois arquivos de testes novos somam 383 linhas. A conferência independente da diferença contra `e5ee05243` ficou indisponível porque a cópia não contém `.git`. Contagem contra o histórico real [nao verificado].

Os testes novos cobrem leitura, recortes, consultas, permissão, atualização simples, resposta atrasada e devolução. As alterações de testes existentes acompanham majoritariamente a retirada autorizada da interface antiga. `app/chamados/tests/test_central_rapida.py:78-228`, `app/chamados/tests/test_smoke_central_limpa.py:37-155`.

Tempos informados em x_4, em segundos:

| Operação | Antes mediana / pior | Depois mediana / pior |
|---|---:|---:|
| Abrir | 0,467 / 1,089 | 0,423 / 0,620 |
| Validar | 0,286 / 0,395 | 0,202 / 0,413 |
| Cobrar | 0,212 / 0,285 | 0,164 / 0,360 |
| Decidir | 0,336 / 0,546 | 0,221 / 0,422 |
| Mensagens | 0,331 / 0,556 | 0,224 / 0,411 |

Os tempos apresentados atendem ao alvo. A execução no hash informado e os resultados dos defeitos plantados constam do anexo, sem execução independente nesta leitura [nao verificado].

**Pouso retido pelos nove bloqueios**, conforme o princípio de `CLAUDE.md:166-172`. [nao verificado]

PERGUNTAS DE LEI: 0

_8663 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
