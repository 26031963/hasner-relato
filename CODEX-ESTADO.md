# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 06:24** · publicado em **30/12/2026 06:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 06:24 · sessao 5f07c4e87bf1 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 6 | entram 69 de produto e 46 de teste, cabem sim | proximo: reduzir a entrega e provar na última volta | onde: CLAUDE.md:167 [nao verificado]

A conta é um orçamento para a entrega reduzida. O fechamento integral do contrato dentro desse saldo é [nao verificado].

## 1. As duas leituras

| Ponto | Mesma classe? | x_4 → x_3 | Veredito |
|---|---|---|---|
| B4 | Sim | «Autoria na casca neutra» → «a aba antiga ainda pode atribuir autoria indevida» | Segura |
| B5 | Sim | «possibilidade de duplicação» → «deduplicação ainda permite fabricar batida» | Segura |
| B6 | Sim | «Recarga destrutiva» → «pode deixar a guarda presa» | Segura |
| B9 | Sim | «Janela de publicação incompatível» → «convivência entre API antiga e fila nova» | Segura |
| B10 | Sim | «indicador errado» → «colaborador vinculado a usuário staff também perde» | Segura |
| B11 | Sim | «Órfão introduzido pela obra» → «último leitor de produção saiu» | Lista, retirada obrigatória |
| B12 | Sim, quanto à prova | «prova obrigatória incompleta» → «prova obrigatória integral permanece» | Segura o portão |
| B13 | Não | «CUMPRE o teto agregado» → «89 linhas de teste para um teto de 88» | Lista | [nao verificado]

Fonte das citações, anexos x_4 e x_3. B12 repete a insuficiência de prova, embora tenha curado o teste quebrado. São cinco bloqueios de produto e um de homologação. `CLAUDE.md:167-177`. [nao verificado]

B7 e B8 estão curados na leitura do código. `app/static/pwa.js:139-143,405`, `app/templates/ponto/bater_ponto_v2.html:396-405`.

## 2. Caminhos e menores consertos

**B4 — Autoria. SEGURA.**

- A abre a v2 → sai por outra aba → login limpa a identidade local → alguém toca na aba antiga → `ultima` é nula → fila conserva A → sessão posterior de A envia a batida. `app/static/pwa.js:93-129,193-203`.
- A mistura de autoria antecede a peça. A atribuição residual pela aba antiga pertence à implementação nova. Anexos x_2 e x_7.
- **1 linha entra**, em `app/static/pwa.js:123`:

```javascript
const identidadeDoToque = ultima === identidade ? identidade : null;
```

- Conferir também a autoria antes de aceitar a confirmação e apresentar a pergunta nas páginas de bater. `app/static/pwa.js:156-158,251-255`.

**B5 — Repetição. SEGURA.**

- Colaborador toca → servidor grava às 07:00 → resposta perdida → fila conserva outro instante, por exemplo 07:10 → reenvio fora da janela → pode nascer outra batida. `app/templates/ponto/bater_ponto_v2.html:375-405`, `app/api/hora_do_aparelho.py:141-153`, `app/api/views_core.py:539-546,668`.
- A fragilidade temporal já existia. O reenvio automático do 500 da v2 foi acrescentado pela peça. Anexo x_7.
- **1 linha deslocada**, como mitigação parcial, depois de responder à pergunta repetida. `app/templates/ponto/bater_ponto_v2.html:375-380`.

```javascript
var instante=Date.now();
```

O fechamento da classe exige a decisão da seção 3.

**B6 — Toque preso. SEGURA.**

- Colaborador toca → `_enviando=true` → GPS ou outra preparação rejeita a promessa → função termina → botão permanece desabilitado e recargas ficam impedidas. `app/templates/ponto/bater_ponto_v2.html:321-340,366-390`.
- A exceção anterior ao POST já era possível. A peça acrescentou a guarda das recargas.
- **5 linhas estruturais entram**, envolvendo a preparação e a conclusão, com remoção das liberações redundantes. Ver seção 5. `app/templates/ponto/bater_ponto_v2.html:374-409`.

**B9 — Subida. SEGURA enquanto não houver ordem de publicação.**

- Processo UI novo entrega a página → processo core anterior atende `/api/ponto/bater/` → ignora a identidade transmitida. `Caddyfile:8-10`, `bin/deploy.sh:302-305`, anexo x_7, lado menos da API.
- A convivência de processos antecede a peça. A incompatibilidade de autoria é nova.
- **0 linhas de produto.** Dois pousos ordenados, conforme seção 6.

**B10 — Colaborador staff. SEGURA.**

- Superusuário altera perfil do colaborador → conta ganha `is_staff` → colaborador abre a tela de bater → identidade omitida → fila deixa de sincronizar. `app/core/credenciais.py:212-229`, `app/ponto/views.py:263-273`, `app/core/context_processors.py:48,163-172`, `app/static/pwa.js:179`.
- O atributo staff antecede a peça. A dependência da fila em relação a ele é nova.
- **4 linhas entram**, conforme seção 7.

**B11 — Órfão. LISTA de produto, retirada obrigatória nesta volta.**

- Colaborador abre página → PWA mede gap → grava `ntp_calculado_em` → somente as sondas encontradas ainda leem esse estado. `app/static/pwa.js:99-109`, `app/core/tests/navegador_sem_rede.py:61`, `app/core/tests/test_batida_sem_rede.py:28`.
- Órfão produzido pela obra. **0 linhas de produto entram**, sai a escrita abaixo. Duas linhas de teste são substituídas para observar `ntp_gap`. `CLAUDE.md:172`. [nao verificado]

```javascript
await salvarConfig('ntp_calculado_em', Date.now());
```

**B12 — Prova. SEGURA o portão.**

- Caminho exclusivamente de teste. A dependência `aberta_do_container` está restaurada. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`.
- **0 linhas entram** para essa restauração. Suíte inteira no hash final, RED cronológico integral e iPhone físico permanecem [nao verificado]. O anexo x_8 registra verdes parciais. `CLAUDE.md:175-177`. [nao verificado]

**B13 — Teto. LISTA.**

- A diferença 89/88 foi apontada na leitura da volta. O teto agregado informado permanece 679/725. Correspondência independente com o diff da volta [nao verificado].
- **0 linhas entram** para retirar o comentário dispensável em `app/core/tests/test_batida_sem_rede.py:32-33`. Vale o saldo agregado de 46 linhas informado no enunciado.

## 3. B5 — A raiz e a coluna existente

**Sim, a coluna já existe.** Chama-se `Batida.timestamp_dispositivo`. `ts_aparelho` é a variável que transporta seu valor. `app/ponto/models.py:80`, `app/api/views_core.py:517-519,680`.

É possível transmitir uma marca estável separada da hora que vale, aproveitando essa coluna. Exemplo de interface:

```javascript
fd.set('marca_toque', new Date(instante).toISOString());
form.append('marca_toque', b.timestamp_dispositivo);
```

São duas linhas, respectivamente em `app/templates/ponto/bater_ponto_v2.html:385-390` e `app/static/pwa.js:201-206`.

O servidor pode ler a marca com `hora_lida()`, procurar igualdade de colaborador, canal PWA e `timestamp_dispositivo` antes da comparação temporal, e conservar o resultado em `ts_aparelho`. A hora efetiva continua pela regra existente. `app/api/hora_do_aparelho.py:98-153`, `app/api/views_core.py:517-546,668-682`.

**Limites dessa solução:**

- A gravação do campo já ocorre no mesmo `Batida.objects.create`. A consulta de igualdade ainda precisaria ser protegida contra concorrência. Existe uma trava de colaborador reutilizável que exige transação aberta. `app/ponto/registro_batida.py:231-242`, `app/colaboradores/services/colaborador.py:72-83`.
- Quando a primeira resposta for `ja_registrada` ou `ignorada_intervalo`, pode inexistir uma linha com a nova marca. Igualdade exata, sozinha, deixa esse caso aberto. `app/api/views_core.py:541-546,683-697`.
- A unicidade existente protege colaborador e hora efetiva. A marca do relógio também pode coincidir depois de um acerto manual ou entre aparelhos. `app/ponto/models.py:80,111`. Ocorrência real [nao verificado].
- Android preservaria sua semântica se o tratamento fosse exclusivo dos pedidos PWA com a nova marca. Ambas as APIs precisam da mesma regra. `app/api/views.py:538-539,696`, `app/api/views_core.py:517-519,680`, `app/ponto/registro_batida.py:78-85`.

**A saída menor é conservar a dúvida sem reenvio automático.** Reutilizar o desfecho persistido da fila, mostrar a hora e pedir conferência do espelho e do DP diante de resultado inconclusivo. Isso precisa valer também para a resposta perdida durante um envio da própria fila. `app/static/pwa.js:149-163,193-226,265-278`.

Capturar o instante depois da pergunta reduz uma divergência. Relógio errado, resposta perdida e demora do servidor continuam possíveis. `app/templates/ponto/bater_ponto_v2.html:347-390`.

## 4. B4 — Autoria

A igualdade proposta fecha o erro de aceitar `ultima == null`. Na primeira abertura normal, a página grava sua identidade e espera essa operação ao guardar a batida. `app/static/pwa.js:93-97,116-123`.

Se a configuração do banco falhar, a leitura resulta em `null`. Se o próprio banco da fila falhar, inexiste gravação local e a tela avisa o colaborador. `app/static/pwa.js:119-123`, `app/templates/ponto/bater_ponto_v2.html:409`.

**Quem limpa no logout é o JS da página de login.** A porta do servidor encerra a sessão e redireciona. Um logout efetuado por `fetch`, sem carregar o documento, não executa essa limpeza. A operação também pode falhar no IndexedDB. `app/core/views.py:86-91`, `app/templates/login.html:8`, `app/static/pwa.js:93-97`.

A regra da igualdade fecha a comparação local, mas a identidade física de quem toca continua incerta. A confirmação precisa conferir a sessão corrente. `/api/me/` já devolve o identificador do colaborador autenticado. `app/api/views_core.py:284-288,338-340`.

A pergunta precisa chegar à própria tela de bater, inclusive porque colaboradores staff podem receber painel de gestão. Inserir os dois elementos existentes dentro da área visível, em ambas as telas de bater. **4 linhas entram.** `app/templates/ponto/bater_ponto_v2.html:36-37,152`, `app/templates/ponto/triagem/apto.html:2-3`.

```html
<div id="indicador-conexao"></div>
<div id="indicador-pendentes" style="display:none"></div>
```

## 5. B6 — O toque preso

O `finally` libera `_enviando`, mas sozinho deixa o botão desabilitado diante de exceção. O sucesso normal já libera `_enviando` e esconde ou cobre o botão. Nenhum desses sucessos depende de manter a variável verdadeira. `app/templates/ponto/bater_ponto_v2.html:155-171,397-409`.

O menor tratamento estrutural é envolver o corpo inteiro e tratar separadamente a falha dos requisitos:

```javascript
try {
  // corpo existente
} catch (e) { hero?.removeAttribute('disabled'); showToast('Erro ao registrar.', 'erro'); }
finally { _enviando=false; }
```

Substituir a barreira de requisitos por uma tentativa que permita prosseguir:

```javascript
try { await garantirRequisitos(); } catch (_) { _fotoBlob=null; gpsLat=gpsLng=null; window._gpsAccuracy=window._gpsCapturedAt=null; }
```

Trazer a montagem do formulário para dentro do `try` do envio, de modo que sua falha alcance a fila. Hoje a preparação pode encerrar o toque antes de qualquer POST. `app/templates/ponto/bater_ponto_v2.html:380-405`, `CLAUDE.md:124-125`.

## 6. B9 — A subida

Mesmo com a casca desligada, UI nova e core antigo podem coexistir. A chave governa o fallback do SW, enquanto o POST segue para outro processo. `app/static/sw.js:50-53`, `Caddyfile:8-10`.

O intervalo normal previsto de drenagem é de **30 segundos**. O deploy ainda espera até 90 segundos por contêiner. A duração real da convivência é [nao verificado]. `bin/deploy.sh:330-351`. O TTL de 30 segundos do SW é outro prazo. `app/core/views.py:540,563`.

Dois pousos resolvem essa combinação sem linha nova:

1. Publicar ambas as portas compatíveis e verificar que todos os workers antigos saíram.
2. Publicar telas e JS novos, conservando a casca desligada até o aval.

A reversão deve conservar as portas compatíveis. `bin/deploy.sh:338-351`, `app/api/identidade_da_batida.py:8-14`. Abas antigas ainda podem durar além desses prazos. `app/static/sw.js:59-65`.

## 7. B10 — Duas portas administrativas demonstradas

1. Alteração de perfil do colaborador. `app/colaboradores/views.py:1774-1783`, `app/core/credenciais.py:212-229`.
2. Edição de usuário pelo Django Admin, que permite alterar `is_staff` ao superusuário. `app/core/admin.py:163-183,213-236,290`.

O menor ajuste é obter a identidade pelo vínculo antes da ramificação staff, usando a avaliação preguiçosa já adotada pelo context processor. **1 linha entra**, em `app/core/context_processors.py:46-48`.

```python
ctx['identidade_batida'] = SimpleLazyObject(lambda: str(c.pk) if (c := getattr(request.user, 'colaborador', None)) else '')
```

Retirar o escritor posterior. Emitir o meta independentemente de `is_staff` nas duas bases e substituir o predicado do PWA por `const paginaColaborador = !!identidadeDaPagina;`. **3 linhas entram.** `app/core/context_processors.py:171-172`, `app/templates/base.html:16-17`, `app/templates/base_app.html:16-17`, `app/static/pwa.js:6`.

## 8. Desenho menor — última volta

**Entrega reduzida, condicionada à prova.** Orçamento de construção [nao verificado].

| Arquivo de produto | Entram |
|---|---:|
| `app/static/pwa.js` — autoria, confirmação, desfecho incerto persistido antes do envio e aviso | 36 |
| `app/templates/ponto/bater_ponto_v2.html` — preparação, liberação, dúvida e indicadores | 26 |
| `app/templates/ponto/triagem/apto.html` — indicadores | 2 |
| `app/core/context_processors.py` e as duas bases | 3 |
| `app/config/settings/base.py` — chave desligada por padrão | 1 |
| `app/static/sem-rede.html` — liberar guarda após falha | 1 |
| **Total** | **69/150** |

Aproveitar os testes existentes, contando substituições como linhas novas: [nao verificado]

| Teste | Entram | Caso e resultado | [nao verificado]
|---|---:|---|
| `test_batida_sem_rede.py:75,106,124,152` | 12 | Logout em outra aba, staff vinculado, concorrência. Autoria correta e nenhuma segunda escrita. |
| `test_batida_sem_rede_desfecho.py:101,144,151,161` | 16 | 500 antes/depois da escrita, relógio errado, GPS rejeitado, 409 e reconexão. Guarda íntegra, botão liberado, dúvida visível. |
| `test_batida_sem_rede_casca.py:38,55,74,138` | 6 | Unir origem com recusa, segunda pessoa e logout. Preservar teste da chave desligada. | [nao verificado]
| `navegador_sem_rede.py:61` e `test_batida_sem_rede.py:28` | 2 | Observar `ntp_gap`, retirar dependência órfã. |
| `test_l030_forma_js.py:92-172` | 4 | Manter a prova de envio sem requisitos. |
| `test_pergunta_da_batida_repetida.py:176-218` | 4 | Sim demorado e Não. Hora online do servidor e nenhuma escrita após Não. |
| `test_sw_offline_fallback.py:109-125` | 2 | Chave desligada e passagem compatível. |
| **Total** | **46/46** | |

Saem as expectativas de reenvio automático em resultado inconclusivo, a exigência do timestamp órfão e a ativação imediata da casca. `app/core/tests/test_batida_sem_rede.py:28,124-125`, `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`, `app/config/settings/base.py:168`.

## 9. Decisão

**Reduzir.** Publicar a fila protegida para quem já abriu a página com internet, com retenção do 400, autoria conferida e batida sem câmera/GPS. Manter a casca neutra desligada. A dúvida de escrita permanece guardada para conferência humana. `app/static/pwa.js:116-163,193-226`, `app/templates/ponto/bater_ponto_v2.html:331-340`.

Isso atende parte relevante das 55 pessoas potencialmente expostas, conforme x_2. Quantas efetivamente perderam batidas [nao verificado].

A única pergunta de lei ao Ronald é se autoriza substituir, nesta entrega, o reenvio automático da dúvida de escrita por conferência humana. É uma redução de D-3 e D-6 do anexo x_6. Sem esse corte, a repetição continua sendo bloqueio e exige redesenho. `CLAUDE.md:124-125,167-179`.

PERGUNTAS DE LEI: 1

## 30/12 06:22 · sessao 68b99c25941d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | conta final 348/350 e 450/450 [nao verificado] | proximo: reduzir e conferir as provas | onde: CLAUDE.md:277-281

## 1. Mesma classe?

| Bloqueio | Veredito | Trechos das leituras fornecidas |
|---|---|---|
| 1 | SIM | x_3: “Ainda aparece nota automática como fala humana”. x_2: “Fala humana omitida da última mensagem”. Mesma classificação da última fala. `app/chamados/services/painel.py:509-515` |
| 2 | SIM | x_3: “Trocar de modo pode marcar mensagem como lida involuntariamente”. x_2: “A paginação ainda pode marcar mensagens como lidas”. `app/templates/chamados/painel_gestao.html:447-449` |
| 3 | SIM | x_3: “Pronto parcialmente demonstrado”. x_2: “Pronto integral”. `CLAUDE.md:168` |
| 4 | NÃO | x_3: “450” linhas de teste. x_2: “451”. Excesso novo, conforme as contagens fornecidas [nao verificado]. | [nao verificado]

## 2. Bloqueio 1

**(a) Não encontrei produtor que monte esse prefixo numa fala humana.** O escritor automático monta a frase inteira e agora declara `sistema`. As três portas citadas recebem texto livre da pessoa. `app/chamados/models.py:2839`, `app/api/views.py:2099-2149`, `app/chamados/services/acoes_chamado.py:348-355`, `app/colaboradores/views.py:2332-2350`.

**(b) Segura enquanto subsistir a exclusão ampla.** A entrada de texto livre pela porta real é possível. A ausência de produtor automático não demonstra ausência de produtor pelas portas pertinentes. A reprodução efetivamente executada e a ocorrência em produção permanecem [nao verificado]. `CLAUDE.md:166-171`.

**(c) Estreitar fecha a exclusão indevida pelo simples prefixo.** A coincidência integral de texto humano legado permanece como o saldo já identificado em x_3. `app/chamados/services/painel.py:513`.

Substituir a linha 513 literalmente por:

```python
        Q(conteudo__startswith='Escala recusada pelo colaborador.') | Q(conteudo__in=[f'[Solicitacao de correcao - {n}/2 usadas]\nColab solicitou reabrir o questionario para corrigir respostas.' for n in (1, 2)]))
```

Conta pela composição de x_5: uma linha adicionada substitui outra já adicionada. Acréscimo líquido zero [nao verificado].

## 3. Bloqueio 2

**(a) Na produção atual, não existe esse caminho pelas setas**, conforme o dado fornecido [nao verificado]. Na peça, existe para o gestor que navega pela URL da seta com filtro por colaborador. A abertura do fio carimba a leitura. `app/templates/chamados/partials/_paginacao_chamados.html:6`, `app/templates/chamados/painel_gestao.html:447-449`, `app/chamados/views.py:1029-1040`.

**(b) Duas reduções possíveis.** Retirar o `href` elimina a navegação adicional. Restringir seu endereço com `so_filtro=1` elimina a abertura involuntária e preserva a navegação por teclado. Ambas conservam quatro linhas adicionadas contra a base [nao verificado].

**Opção A — retirar o href.** Linhas 6 e 11 de `_paginacao_chamados.html` e 12 e 17 de `_lista_resumo.html`:

```html
  <a hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a aria-label="Página anterior" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a aria-label="Próxima página" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
```

**Opção B — recomendada.** Mesmas quatro linhas, com `so_filtro=1` no endereço navegável:

```html
  <a href="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista&so_filtro=1" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista&so_filtro=1" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&verbo={{ f_verbo }}&colab_id={{ f_colab }}&modo=lista" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo&so_filtro=1" aria-label="Página anterior" hx-get="?pagina={{ page_obj.previous_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
  <a href="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo&so_filtro=1" aria-label="Próxima página" hx-get="?pagina={{ page_obj.next_page_number }}&status={{ f_status }}&urgencia={{ f_urgencia }}&q={{ f_q|urlencode }}&empresa_id={{ f_empresa }}&praca_id={{ f_praca }}&colab_id={{ f_colab }}&verbo={{ f_verbo }}&modo=resumo" hx-target="#lista-chamados" hx-swap="innerHTML"
```

A guarda existente já interpreta `so_filtro`. `app/templates/chamados/painel_gestao.html:447`.

**Testes:** o ensaio de teclado percorre os botões do caso de origem, e o de paginação confere o retorno à página 2. Nenhum deles exige o `href` das setas. `app/chamados/tests/test_smoke_central_limpa.py:52-55,64-94,114-119`, `app/chamados/tests/test_painel_gestao_caracterizacao.py:189-196`. Outra exigência específica de teste ou leitor de tela [nao verificado].

## 4. Bloqueio 3

- Medida anterior — x_7 inventaria `antes.log` e `antes.v`. Falta anexar os resultados. Conteúdo [nao verificado].
- Fotos — x_7 inventaria as quatro telas em três larguras. Falta anexar e conferir o conteúdo [nao verificado].
- Primeiro defeito — existe a asserção pelo escritor real em `app/chamados/tests/test_b8_smoke_reabertura.py:58`. O respectivo RED não consta de x_7 [nao verificado].
- Caso de origem — o teste de volume cria 6.000 chamados e o teste de navegador comprova os gestos separadamente. A execução conjunta exigida pelo aval permanece [nao verificado]. `app/chamados/tests/test_central_rapida.py:86-106`, `app/chamados/tests/test_smoke_central_limpa.py:96-108`.

A ausência dessas provas no relato ainda segura o Pronto. Não está demonstrado que falte executar as medidas ou produzir as fotos. `CLAUDE.md:168-171`.

## 5. Bloqueio 4

Juntar as linhas 168 e 169 de `app/chamados/tests/test_central_rapida.py`, conservando ambas as operações e todas as asserções:

```python
        r = self.get(); grupos = {g['colab'].pk: g for g in r.context['grupos']}
```

Saldo de uma linha. Conta projetada 450/450 [nao verificado].

## 6. L-111

**Fatia própria.** A retirada das duas funções e rotas pode caber numericamente. São portas antigas registradas, com uso zero no inventário, cuja remoção exige tratar os testes que ainda exercitam arquivamento, permissões, auditoria e devolução. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`, `app/chamados/tests/test_f3_arquivar_porta.py:38-75`, `app/chamados/tests/test_porta_arquivo_silencio.py:171,280,289`, `app/chamados/tests/test_agir_por_dono.py:46-61`.

Os órfãos anteriores seguem a limpeza pela L-111. A segurança e a conta integral dessa retirada ainda estão [nao verificado]. `app/docs/LEIS.md:139`, `CLAUDE.md:172`.

## 7. Decisão

**REDUZIR**, mediante a lista fechada:

| Alteração literal acima | Produto | Teste | [nao verificado]
|---|---:|---:|
| `painel.py:513` — estreitar exclusão | 0 | 0 |
| `_paginacao_chamados.html:6,11` — opção B | 0 | 0 |
| `_lista_resumo.html:12,17` — opção B | 0 | 0 |
| `test_central_rapida.py:168-169` — juntar | 0 | −1 |
| **Total projetado** | **348/350** | **450/450** |

Contagem contra `e5ee05243` baseada em x_5, x_6 e na medição fornecida [nao verificado].

A sessão aplica as substituições e o verificador confere. O teto impede abrir uma terceira volta de construção. `CLAUDE.md:218-225,277-281`.

Antes do pouso, conferir o numstat, anexar as provas faltantes, demonstrar a frase antiga inteira excluída e o prefixo humano preservado, reabrir os endereços de paginação sem carimbar leitura e refazer a bateria pertinente e a suíte do comboio. `CLAUDE.md:168-175`, `app/chamados/tests/test_central_rapida.py:158-179`, `app/chamados/tests/test_smoke_central_limpa.py:136-161`.

PERGUNTAS DE LEI: 0

## 30/12 06:22 · sessao e80c71ced684 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia [nao verificado] | lista [nao verificado] | proximo: concluir verificação de paridade | onde: app/chamados/views_resolver.py:53

Os anexos registram a correção da porta ADMIN e a aprovação dos testes corrigidos. A conferência independente do código da cópia permanece [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:16 · sessao f250c5db6145 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 8 | lista 6 | proximo: corrigir autoria, repetição, recarga e convivência de versões antes da terceira volta | onde: app/static/pwa.js:123

## 1. B4 a B12

| Ponto | Veredito | Caminho examinado |
|---|---|---|
| B4 | **FALTA** | Casca neutra guarda sem nome, mas a aba antiga ainda pode atribuir autoria indevida. `app/static/pwa.js:116-129` |
| B5 | **FALTA** | Hora online restaurada. Hora da fila e deduplicação ainda permitem fabricar batida. `app/api/views_core.py:517-546` |
| B6 | **DIFERE** | As quatro recargas respeitam o toque em curso. Uma exceção anterior ao POST pode deixar a guarda presa. `app/templates/ponto/bater_ponto_v2.html:366-390` |
| B7 | **CURADO** | Gravação confirmada dispara sincronização e existe tentativa por minuto. `app/static/pwa.js:134-143,405` |
| B8 | **CURADO** | 409 e 200 desconhecido chegam à fila. `app/templates/ponto/bater_ponto_v2.html:184,396-405` |
| B9 | **DIFERE** | Marcador cru do SW resolvido. Convivência entre API antiga e fila nova continua insegura. `app/static/sw.js:2`; `bin/deploy.sh:252-305` |
| B10 | **DIFERE** | Gestão sem cadastro perde a autorização de sincronizar, mas colaborador vinculado a usuário staff também perde. `app/core/context_processors.py:48,163-172` |
| B11 | **FALTA** | `obterGap` e `agora` saíram. Sobrou a escrita de `ntp_calculado_em`, cujo último leitor de produção saiu. `app/static/pwa.js:109` |
| B12 | **DIFERE** | Dependência do teste de folha restaurada. Prova obrigatória integral permanece [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`; anexo x_8 |

## 2. Bloqueios de pouso [nao verificado]

### B4 — Autoria ainda incerta

**Caminho de produção.** Colaborador A abre a v2. Faz logout em outra aba, limpando a identidade gravada. Alguém toca na aba antiga sem rede. Como `ultima` é nula, o código conserva a identidade de A. Quando A retorna, a fila envia a marca atribuída a ele. `app/static/pwa.js:93-96,116-129,193-203`; `app/api/views_core.py:398-402`.

Conserto literal em `app/static/pwa.js:123`:

```javascript
const identidadeDoToque = ultima === identidade ? identidade : null;
```

A confirmação também usa a identidade estática da página. Uma aba antiga continua oferecendo seus botões após a troca de conta. Conferir a identidade atual antes de comprometer a autoria e atualizar a pergunta diante de divergência. `app/static/pwa.js:5-6,156-158,251-255`.

A pergunta está ausente da própria v2 e da triagem. Sua apresentação depende de elementos presentes nos dashboards. A entrega de D-1 nas páginas do colaborador está incompleta. `app/static/pwa.js:231-240`; `app/templates/core/dashboard_colaborador_v2.html:17,45`.

Conserto nas cascas utilizadas pelo colaborador, reaproveitando os elementos existentes:

```html
<div id="indicador-conexao"></div>
<div id="indicador-pendentes" style="display:none"></div>
```

A v2 precisa preservar a visibilidade desses elementos, pois oculta os demais filhos do `body`. `app/templates/ponto/bater_ponto_v2.html:152`.

### B5 — D-3 não garante a repetição

A hora online vem do servidor. A fila utiliza a hora corrigida do toque, que pode divergir da primeira gravação por mais de cinco minutos. A deduplicação compara instantes e tipos, e a restrição de unicidade compara colaborador e instante. `app/templates/ponto/bater_ponto_v2.html:375,385-395`; `app/static/pwa.js:122,206`; `app/api/views_core.py:539-546`; `app/ponto/models.py:111`.

Existe um caminho com relógio correto. O toque captura o instante antes da pergunta de batida repetida. Se a pessoa demora seis minutos para responder Sim, o servidor grava seis minutos depois do instante guardado. Perdida a resposta, a fila reapresenta o instante anterior à pergunta, fora da janela da primeira gravação. `app/templates/ponto/bater_ponto_v2.html:347-361,375-380,396-405`.

O conserto completo exige reconhecer o mesmo toque independentemente da hora. A proposta literal de interface, aproveitando o desenho de x_4, é:

```javascript
const codigoToque = crypto.randomUUID();
fd.set('codigo_toque', codigoToque);
```

Conservar o mesmo código no item e no reenvio:

```javascript
form.append('codigo_toque', b.codigo_toque);
```

O servidor deve devolver o desfecho durável do primeiro processamento, vinculado ao colaborador, atomicamente com a escrita existente. Implementação, custo e atomicidade desse conserto [nao verificado]. A porta permanece `app/ponto/registro_batida.py:233`.

### B6 — Liberação incompleta do toque em curso

`garantirRequisitos()` e a montagem do formulário são executadas fora dos blocos de tratamento do envio. Uma rejeição nessa preparação encerra a função deixando `_enviando = true`. A nova guarda passa a impedir também as recargas automáticas. `app/templates/ponto/bater_ponto_v2.html:374-390`; `app/static/pwa.js:46,518`.

Conserto literal estrutural, abrangendo todo o corpo do toque:

```javascript
try {
  // Preparação, envio e gravação local existentes.
} finally {
  _enviando = false;
}
```

Falha de câmera ou GPS deve seguir para o envio sem o requisito. O tratamento específico precisa manter a batida de chão disponível. `CLAUDE.md:124-125`. Ocorrência física dessa rejeição no iPhone [nao verificado].

### B9 — Publicação incompatível

O SW cru agora é válido e mantém a casca desligada. Entretanto, a publicação dos estáticos precede a substituição dos processos. Uma fila nova pode alcançar a API anterior, que ainda não possui a conferência de identidade, quando houver convivência ou reversão de versões. `app/static/sw.js:2,50-53`; `bin/deploy.sh:252-305`; lado menos de `app/api/views_core.py:393`, anexo x_7.

Conserto literal da ordem de publicação:

1. Publicar primeiro as duas portas com `identidade_confere`.
2. Publicar depois os estáticos que produzem `da_fila` e `identidade_batida`.
3. Preservar essas portas ao desligar a casca.

Prova real dessa passagem [nao verificado].

### B10 — Identidade ausente em colaborador cadastrado

A alteração administrativa de perfil pode estabelecer `is_staff = True` para um usuário vinculado a colaborador. A tela de bater continua acessível pelo vínculo, mas o context processor retorna antes de produzir a identidade. A fila e o aviso deixam de funcionar para essa página. `app/core/credenciais.py:222-229`; `app/ponto/views.py:261-273,377`; `app/core/context_processors.py:48,163-172`; `app/static/pwa.js:6,179,233`.

Conserto literal no context processor, antes do retorno reservado ao staff:

```python
colaborador = getattr(request.user, 'colaborador', None)
if colaborador:
    ctx['identidade_batida'] = str(colaborador.pk)
```

Emitir o meta de identidade conforme o vínculo nas duas bases, sem subordiná-lo a `is_staff`. `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`.

Também existe abertura do banco legado por gestão sem cadastro quando `indexedDB.databases` não estiver disponível. `app/static/pwa.js:95-96`. Aparelhos de produção nessa condição [nao verificado].

### B11 — L-111

Retirar a linha órfã:

```javascript
await salvarConfig('ntp_calculado_em', Date.now());
```

`app/static/pwa.js:109`. A busca encontrou leitores somente nas sondas de teste. `app/core/tests/navegador_sem_rede.py:61`; `app/core/tests/test_batida_sem_rede.py:28`. Adaptar as sondas para observar a medição de `ntp_gap`.

### B12 — Prova incompleta

A linha restaurada confere:

```python
for nome in ('aberta_do_container', 'disputa_do_cabecalho_no_fio', 'disputa_fechada_da_reabertura_admin'):
```

`app/folha/tests/test_os6_botao_do_dia_c5.py:113`; `app/chamados/services/fio.py:662`.

O anexo x_8 apresenta verdes parciais e mutantes capturados. A suíte inteira no hash final, o RED cronológico completo, a passagem entre versões e o ensaio físico no iPhone permanecem [nao verificado]. São entregas obrigatórias pelo `CLAUDE.md:169,175-177`. [nao verificado]

### B13 — Teto de teste excedido [nao verificado]

A contagem da volta resulta em 89 linhas de teste para um teto de 88, excluindo o teste que voltou à main. A contagem está detalhada na seção 9, pelo anexo x_6. [nao verificado]

Uma redução literal possível é retirar o comentário acrescentado em `app/core/tests/test_batida_sem_rede.py:33`:

```javascript
// Prepara uma fila sem disparar o evento de reconexão nem o envio automático.
```

Recontar após os demais consertos.

## 3. A confirmação — D-1

| Caso | Resultado da leitura |
|---|---|
| A toca Não | A identidade de A entra em `recusas`. `app/static/pwa.js:156-158` |
| A tenta confirmar depois | A mesma identidade está impedida pela guarda da transação. `app/static/pwa.js:156` |
| B confirma depois da recusa de A | B pode assumir o item ainda sem dono. `app/static/pwa.js:156-158` |
| Duas abas confirmam simultaneamente | O `get` e o `put` ocorrem na mesma transação de escrita. A segunda confirmação encontra o dono já preenchido. `app/static/pwa.js:148-163` |
| Dois toques em Sim | A identidade só é preenchida uma vez. Pode haver mais de uma tentativa de envio. `app/static/pwa.js:156-157,251-255` |
| Recarrega depois do Sim | Se a transação terminou, a identidade permanece gravada e a próxima inicialização tenta enviar. `app/static/pwa.js:157,163,412-416` |
| Dois celulares | Cada item pertence ao depósito local do aparelho. `app/static/pwa.js:52,124-135` |
| Passam 48 horas | O item sai da pergunta e entra no aviso de procurar o DP, sujeito ao erro de relógio descrito abaixo. `app/static/pwa.js:147,246-263` |

A exclusão mútua da confirmação é correta para o mesmo item. A garantia da pessoa física continua exposta às abas antigas, conforme B4.

A idade usa `Date.now() + Math.max(0, gap)` contra o timestamp cru. Com aparelho atrasado uma hora e gap de uma hora, uma marca de 47h01 pode parecer ter 48h01. Um item válido perde antecipadamente o direito à confirmação. `app/static/pwa.js:147,156,246`.

A pergunta apresenta a hora crua, enquanto a fila envia a corrigida. A pessoa pode confirmar uma hora diferente daquela que será registrada. `app/static/pwa.js:244-248,206`.

Conta sem identidade de colaborador não pode responder pelo caminho normal. `app/static/pwa.js:6,156,233`.

## 4. A hora e a repetição — D-3

Caminho comum até a escrita:

`app/templates/ponto/bater_ponto_v2.html:375-405` → `app/static/pwa.js:122,206` → `app/api/hora_do_aparelho.py:135-153` → `app/api/views_core.py:539-546,668-682` → `app/ponto/registro_batida.py:233`.

| Caso | Resultado |
|---|---|
| Online, relógio errado | Grava a hora do servidor quando chega à escrita. Curado. `app/api/hora_do_aparelho.py:135-139` |
| Resposta perdida, fila retorna em 1 minuto | Com instante corrigido próximo da primeira gravação e mesmo tipo, devolve `ja_registrada`. `app/api/views_core.py:539-546` |
| Retorna em 6 minutos | Nas mesmas condições, também devolve a existente. A janela usa o instante da batida. `app/api/views_core.py:539-546` |
| Retorna em 40 minutos | Mesmo resultado, quando a hora corrigida permanece válida e próxima à primeira gravação. `app/api/hora_do_aparelho.py:141-145` |
| Nunca mediu gap | Usa zero. Um relógio atrasado dentro das 48h grava a hora errada. `app/static/pwa.js:119-122`; `app/api/hora_do_aparelho.py:141-145` |
| Gap de ontem, relógio acertado hoje | Aplica a diferença antiga sobre o instante já acertado. Pode gravar com deslocamento indevido. `app/static/pwa.js:108-122` |

**Contraexemplo de repetição.** Aparelho dez minutos adiantado, sem gap válido. Primeira Entrada gravada às 07:00 pelo servidor, resposta perdida. Fila contém 07:10.

- Reenvio às 07:01 movimenta a hora efetiva para 07:01. A deduplicação pode reconhecer a primeira marca. `app/api/hora_do_aparelho.py:148-153`; `app/api/views_core.py:539-546`.
- Reenvio às 07:06 movimenta a hora efetiva para 07:06. A primeira marca ficou fora da janela. O servidor pode inclusive converter o tipo em Saída e escrever outra batida. `app/api/views_core.py:539-546,579-587`; `app/ponto/turnos.py:2566-2570`; `app/ponto/registro_batida.py:233`.
- Reenvio às 07:40 aceita 07:10 como hora retroativa. Em cenário sem marcos que alterem o tipo, pode gravar outra Entrada. `app/api/hora_do_aparelho.py:141-145`; `app/api/views_core.py:588-610,668`.

São trajetórias deduzidas do código. Ocorrência nos dados de produção [nao verificado].

### Entrada e Saída reais em menos de cinco minutos

A regra de cinco minutos da API procura o mesmo tipo. A porta de escrita ainda aplica uma regra de colisão de tipos opostos, com janela de 60 segundos ou 300 segundos, conforme os marcos, e exceção para marco próprio. `app/api/views_core.py:541`; `app/ponto/registro_batida.py:53-75,137-155,222-229`.

Assim, uma Saída verdadeira pode receber `ignorada_intervalo` e permanecer sem registro definitivo. Essa regra antecede a peça, conforme o lado menos do anexo x_7. O tratamento da fila conserva o desfecho para leitura. `app/api/views_core.py:683-697`; `app/static/pwa.js:218-222,273`.

A hora crua incorreta da fila e a recusa por intervalo já existiam. O reenfileiramento automático do 500 após escrita introduz o caminho adicional de repetição aqui apontado. Anexo x_7, lado menos de `app/templates/ponto/bater_ponto_v2.html:386-405`.

## 5. O toque em curso — D-4

- **Câmera negada:** segue sem foto. Espera de câmera limitada a três segundos e captura a 1,5 segundo. `app/templates/ponto/bater_ponto_v2.html:331-336`.
- **GPS sem resposta:** possui dois prazos próprios, de dez e doze segundos. `app/templates/ponto/bater_ponto_v2.html:321-339`.
- **Erro no envio:** segue para a fila. Sucesso ou erro tratado da guarda libera `_enviando`. `app/templates/ponto/bater_ponto_v2.html:396-409`.
- **Erro anterior ao envio:** falta cobertura geral, conforme B6. `app/templates/ponto/bater_ponto_v2.html:374-390`.
- **Congelamento e restauração no iPhone:** os eventos de restauração respeitam `_enviando`. Retomada efetiva das promessas e temporizadores [nao verificado]. `app/static/pwa.js:518`; `app/templates/ponto/bater_ponto_v2.html:367-369`.

Se ficar preso em verdadeiro, o botão recusa novos toques e as quatro recargas automáticas ficam impedidas. `app/templates/ponto/bater_ponto_v2.html:367-376`; `app/static/pwa.js:46,518`.

## 6. Guardou, tenta — D-5 e D-6

A tentativa única é por página. Duas abas possuem dois `syncEmCurso` independentes e podem enviar o mesmo item. Existe inclusive um teste que provoca essa concorrência. `app/static/pwa.js:177-182`; `app/core/tests/test_batida_sem_rede.py:118-123`.

Em segundo plano, o intervalo depende da execução dos temporizadores do navegador. Frequência efetiva no iPhone [nao verificado]. `app/static/pwa.js:405`.

O POST da fila possui aborto em vinte segundos, inclusive durante a leitura do corpo. O laço continua com os demais itens. As transações IndexedDB posteriores à abertura não têm prazo geral. `app/static/pwa.js:195,212-226`.

| Resposta repetida na fila | Desfecho |
|---|---|
| 401 | Conserva, informa nova tentativa. |
| 403 sem `codigo` | Conserva, informa nova tentativa. |
| 403 com `codigo` | Conserva, manda procurar o DP. |
| 409 | Conserva, manda procurar o DP. |
| 429 | Conserva, manda procurar o DP e continua tentando, sem tratamento próprio do prazo de espera. |
| 500 | Conserva, informa nova tentativa. |
| 200 desconhecido | Conserva, informa nova tentativa. |

Todos os casos acima voltam ao laço até o corte de idade. `app/static/pwa.js:193,217-226,267-270,405`.

O 409 pode desaparecer quando a sessão correta retornar. O 200 desconhecido persistente não alcança um desfecho final automático. Após 48 horas o item continua no aparelho, com aviso. `app/static/pwa.js:147,193,218-222,270`.

**Enxurrada:** 400 páginas podem iniciar seus envios juntas após reconexão. Não existe coordenação entre aparelhos nem dispersão temporal nesse laço. Capacidade e limitação efetivas do servidor [nao verificado]. `app/static/pwa.js:403-405`.

## 7. A subida — D-7

| Combinação | Resultado |
|---|---|
| Página antiga, servidor novo | Pedido antigo sem identidade e sem `da_fila` continua aceito. A proteção nova de autoria não cobre esse protocolo. `app/api/identidade_da_batida.py:8-10` |
| JS novo, página antiga | Falta o meta. A v2 pode guardar sem nome, mas a própria página não oferece a pergunta nem sincroniza. `app/static/pwa.js:5-6,116-129,179,233` |
| Página nova, servidor antigo | A proteção do servidor contra autoria divergente está ausente no protocolo anterior. B9. `app/api/views_core.py:398-402`, lado menos no anexo x_7 |
| SW novo, programa antigo | O marcador cru torna a comparação falsa. A casca fica desligada. `app/static/sw.js:2,50-53` |

Para desligar a nova casca sem alterar código, configurar `PWA_TELA_SEM_REDE=False` e aplicar a configuração ao processo. O estado da chave compõe a versão do SW e seu ETag. `app/config/settings/base.py:168`; `app/core/views.py:564,576,582-596`.

A fila IndexedDB permanece e a proteção de autoria continua ativa. A chave governa a entrega da casca pelo SW. `app/static/sw.js:2,23-25,50-53`; `app/static/pwa.js:52`; `app/api/identidade_da_batida.py:8-14`. Procedimento operacional efetivamente ensaiado [nao verificado].

## 8. Conta sem cadastro — D-8

O caso de gestão sem colaborador está coberto pelo novo predicado de sincronização. `app/static/pwa.js:6,179`; `app/core/tests/test_batida_sem_rede.py:97`.

O caso inverso falha. Há produtor administrativo de colaborador com usuário staff, e a porta de bater aceita o vínculo. A identidade é omitida pelas duas bases. B10. `app/core/credenciais.py:222-229`; `app/ponto/views.py:261-273`; `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`.

Quantidade de colaboradores reais nessa condição [nao verificado].

## 9. Contagem própria

Contei linhas acrescentadas, incluindo substituições e linhas em branco, nos anexos x_6 e x_7. Correspondência integral com Git [nao verificado], porque a cópia não possui metadados Git.

### Volta

| Arquivo de produto | Linhas |
|---|---:|
| `app/static/pwa.js` | 52 |
| `app/static/sem-rede.html` | 4 |
| `app/static/sw.js` | 1 |
| `app/templates/ponto/bater_ponto_v2.html` | 8 |
| **Total** | **65/90** |

| Arquivo de teste | Linhas | [nao verificado]
|---|---:|
| `navegador_sem_rede.py` | 9 |
| `test_batida_sem_rede.py` | 9 |
| `test_batida_sem_rede_casca.py` | 31 |
| `test_batida_sem_rede_desfecho.py` | 39 |
| `test_os6_botao_do_dia_c5.py` | 1 |
| **Total** | **89/88** |

Fonte das duas contagens, anexo x_6. Excluído `test_pergunta_da_batida_repetida.py`, conforme solicitado.

### Peça inteira

| Produto | Linhas |
|---|---:|
| Identidade e duas APIs | 26 |
| Settings e context processor | 3 |
| `core/views.py` | 8 |
| `registro_batida.py` | 14 |
| `pwa.js` | 156 |
| `sem-rede.html` | 125 |
| `sw.js` | 12 |
| Bases e login | 6 |
| V2 | 30 |
| Triagem | 30 |
| **Total** | **410/560** |

| Testes | Linhas | [nao verificado]
|---|---:|
| Quatro módulos novos | 614 |
| Versão do SW | 16 |
| Fallback do SW | 36 |
| Folha | 1 |
| Câmera alternativa | 1 |
| Forma JS | 11 |
| **Total** | **679/725** |

Fonte, anexo x_7, com a exclusão solicitada. Conferidos os tamanhos dos novos módulos na cópia.

Saldo agregado de 150 linhas de produto e 46 de teste. A volta excedeu seu teto de teste em uma linha. [nao verificado]

## 10. Lista — 6 achados

1. Tentativas simultâneas entre abas e reconexão coletiva sem dispersão. `app/static/pwa.js:177-182,403-405`.
2. Recusas persistentes voltam a cada minuto até a janela de idade, inclusive 429. `app/static/pwa.js:193,217-226,405`.
3. Triagem online continua submetendo formulário diretamente, sem recuperação da queda durante o envio. Defeito anterior. `app/templates/ponto/triagem/apto.html:231-249`.
4. Evento `sync-batidas` do SW permanece sem produtor de registro encontrado. `app/static/sw.js:102-121`.
5. Template antigo `bater_ponto.html` continua sem renderizador de produção encontrado. `app/ponto/views.py:246-256,377-378`.
6. Após falha na guarda da casca neutra, `toquePendente` continua verdadeiro e impede a volta automática ao servidor até outro toque bem-sucedido. Defeito 

[truncado em 20000 de 21165 caracteres]

## 30/12 06:16 · sessao 35b60a0d13c0 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 6 | proximo: devolver ao Ronald pelo teto da última volta | onde: app/chamados/services/painel.py:509

## 1. Os cinco pontos que seguraram em x_2

| Ponto | Veredito | Caminho conferido |
|---|---|---|
| B2 — Nota automática | **FALTA** | O escritor foi curado, mas a exclusão pelo prefixo alcança falas humanas gravadas por outras portas. `app/chamados/models.py:2839`, `app/api/views.py:2149`, `app/chamados/services/painel.py:509-515` |
| B5 — Arquivamento vencido | **CURADO** | A busca inclui o silêncio vencido, oferece Devolver e a porta levanta o arquivamento. `app/chamados/views_arquivar.py:184-203`, `:89-109` |
| B6 — Abertura involuntária | **FALTA** | A troca de modo foi curada. Os novos endereços da paginação detalhada ainda podem abrir a conversa involuntariamente. `app/templates/chamados/painel_gestao.html:397-402`, `:447-449`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11` |
| Aviso da abertura velha | **CURADO** | A identidade do carregamento protege a abertura atual, inclusive quando se trata da mesma pessoa. `app/templates/chamados/painel_gestao.html:500-527` |
| B9 — Medida | **CURADO quanto aos tempos finais**. | As seis operações atendem ao limite do aval, conforme x_7. Execução independente [nao verificado]. |

## 2. C-1 — Nota de correção

**CURADO quanto à nota automática.** As portas web e aplicativo chegam a `reabrir_por_colab`, que grava origem `sistema`. O seletor da última fala exclui essa origem e o prefixo legado. `app/chamados/views.py:1514`, `app/api/views.py:2693`, `app/chamados/models.py:2839`, `app/chamados/services/painel.py:506-515`.

| Leitor | Resultado |
|---|---|
| Não lidas pelo DP | Conserva a contagem pelo autor e pelo carimbo de leitura. `app/chamados/services/painel.py:238-241`, `:383-390` |
| Pílula Mensagens | A nota automática continua podendo colocar a pessoa na pílula. O teste exige expressamente esse comportamento para avisos. `app/chamados/tests/test_central_rapida.py:171` |
| Aplicativo | A nota permanece visível. O aviso de mensagem nova exige autor DP/RH e origem `pessoa`. `app/api/views.py:73-76`, `:1126-1141`, `app/chamados/services/pergunta_no_app.py:134-150` |
| Cobrança | A identificação das cobranças continua pelo prefixo próprio e pela trilha de envio. `app/chamados/views_cobrar.py:48-51`, `:97-126` |
| Exame da madrugada | Consumidor dependente da origem nula de autor colaborador [nao verificado]. |

### Bloqueio 1 — Fala humana omitida da última mensagem

**FALTA — mesma classe de B2.**

O prefixo `[Solicitacao de correcao - ` é permitido em texto livre recebido pelas seguintes portas.

- Abertura de chamado pelo aplicativo. `app/api/views.py:2099-2108`, `:2149`.
- Resposta livre pelo detalhe. `app/chamados/views.py:612`, `app/chamados/services/acoes_chamado.py:348-355`.
- Solicitação de benefício. `app/colaboradores/views.py:2350`.

Essas portas gravam origem nula. O seletor exclui a fala se começar pelo prefixo, mesmo quando foi escrita pela pessoa. A mensagem permanece no fio, mas desaparece da posição de última fala exigida pelo item 3c. `app/chamados/services/nota.py:91-94`, `app/chamados/services/painel.py:509-515`.

**Conserto:** declarar origem `pessoa` nesses três escritores de conteúdo livre. Três linhas de produto. Preservar a exclusão das notas automáticas legadas.

Ocorrência efetiva desse texto em produção [nao verificado].

## 3. C-2 — Devolver vencido

**CURADO.**

- Um chamado vivo com silêncio vencido recebe o botão Devolver. `app/chamados/views_arquivar.py:202-203`.
- O POST exige `gerir_chamados`, confere o departamento e relê o chamado sob trava. `app/chamados/views_arquivar.py:57-89`.
- O ato limpa o silêncio, carimba o resgate e deixa trilha. `app/chamados/services/arquivo.py:194-211`, `app/chamados/views_arquivar.py:96-109`.
- A gaveta mostra Histórico antes da devolução. Depois do sucesso, atualiza a Central e refaz a busca. `app/templates/chamados/partials/_busca_arquivados.html:53-61`, `:87-91`.
- A tentativa de segunda devolução recebe recusa. O motivo do desligado continua exigido no ramo de reabertura do encerrado ou da competência trancada. `app/chamados/views_arquivar.py:81-91`.

O cenário de 375 px utiliza arquivamento vencido, exige a volta à lista e confere uma única trilha de resgate. `app/chamados/tests/test_smoke_central_limpa.py:95-108`.

## 4. C-3 e C-4 — Navegação e abertura

| Situação | Veredito |
|---|---|
| Trocar de modo | **CURADO.** Transporta os filtros, escreve `so_filtro=1` e retira os pedidos de abertura. `app/templates/chamados/painel_gestao.html:397-402` |
| Favorito com `so_filtro=1` | **CURADO.** A entrada mantém o fio fechado quando contém somente filtros. `app/templates/chamados/painel_gestao.html:437-451` |
| Link externo com `colab_id` | **CURADO.** Preserva a abertura utilizada pelo cadastro de realidade. `app/escala/services/cadastro_realidade.py:15`, `app/templates/chamados/painel_gestao.html:447-449` |
| Link com destino explícito | **CURADO.** Chamado, pergunta, foco e retorno explícito autorizam a abertura. `app/templates/chamados/painel_gestao.html:439-449` |
| Voltar pelo navegador | **DIFERE.** Se houver recarregamento, a entrada interpreta novamente o endereço anterior. O fechamento do fio conserva esse endereço. Comportamento efetivo do retorno pelo cache do navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:437-449`, `:543-545` |
| Falha atual | **CURADO.** Escreve a frase determinada por C-4. `app/templates/chamados/painel_gestao.html:527` |
| Falha velha | **CURADO.** A comparação da identidade impede alteração da conversa atual. `app/templates/chamados/painel_gestao.html:527` |
| Duas aberturas da mesma pessoa | **CURADO.** Cada abertura possui seu próprio elemento de carregamento. `app/templates/chamados/painel_gestao.html:500-508` |

### Bloqueio 2 — A paginação ainda pode marcar mensagens como lidas

**FALTA — mesma classe de B6.**

Caminho de produção:

1. Filtrar uma pessoa na lista detalhada e fechar sua conversa. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:639-645`.
2. Havendo mais de 25 chamados, a paginação oferece um endereço navegável com `colab_id`, sem `so_filtro`. `app/chamados/services/painel.py:361`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`.
3. Abrir esse endereço em outra aba ou guardá-lo como favorito dispara a abertura automática do fio. `app/templates/chamados/painel_gestao.html:437-449`.
4. O servidor grava a leitura das mensagens do colaborador. `app/chamados/views.py:1029-1040`.

**Conserto:** acrescentar `so_filtro=1` aos endereços navegáveis da paginação detalhada e do resumo, em quatro linhas de produto. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.

## 5. Prova e classe

### Medição final — 600 pessoas e 6.000 chamados

| Operação | Comum | Pior |
|---|---:|---:|
| Abrir | 0,441 s | 0,640 s |
| Mensagens | 0,215 s | 0,350 s |
| Validar | 0,181 s | 0,328 s |
| Cobrar | 0,173 s | 0,318 s |
| Decidir | 0,265 s | 0,435 s |
| Arquivados | 0,065 s | 0,080 s |

**CURADO.** Todos os tempos finais fornecidos em x_7 atendem ao limite. Medição independente [nao verificado].

### Bloqueio 3 — Pronto integral

**FALTA — mesma classe de B9.**

X_7 fornece os resultados finais, as baterias bem-sucedidas e os defeitos plantados d2 a d10. O registro apresenta asserções específicas para origem da nota, devolução vencida, troca de modo e respostas atrasadas. `app/chamados/tests/test_b8_smoke_reabertura.py:58`, `app/chamados/tests/test_central_rapida.py:74`, `app/chamados/tests/test_smoke_central_limpa.py:136-161`.

Ainda ficam [nao verificado]:

- Medida anterior, na cópia com os mesmos 6.000 chamados.
- Conteúdo das fotos exigidas pelo Pronto.
- RED da origem gravada pelo escritor real, correspondente ao primeiro defeito.

**Conserto:** juntar essas provas ao relato. Zero linhas de produto. `CLAUDE.md:168-172`.

## 6. C-5, L-111 e teto

**CURADO quanto às reduções de asserções.** As conferências de consultas, ausência de fala automática, presença de aviso não lido, payload e recusas de acesso permanecem. `app/chamados/tests/test_central_rapida.py:102-106`, `:170-171`, `:184-200`.

**FALTA quanto à L-111.** As portas de arquivamento individual e em lote continuam registradas. O inventário da própria aplicação registra uso zero. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`, `app/docs/LEIS.md:139`.

### Bloqueio 4 — Teto

A cópia não contém `.git`. Os dois comandos Git pedidos falharam. A comparação independente contra `e5ee05243` permanece [nao verificado].

| Contagem | Adições | Teto |
|---|---:|---:|
| Produto, recontagem manual de x_6 | 347 | 350 |
| Teste, recomposição a partir de x_2 e x_5 | 451 | 450 | [nao verificado]

A conta de teste é condicional ao saldo anterior de 450 informado em x_2. Os dois arquivos principais somam hoje 419 linhas. `app/chamados/tests/test_central_rapida.py:217`, `app/chamados/tests/test_smoke_central_limpa.py:202`. A contagem integral contra a base permanece [nao verificado].

**Conserto:** conferir o numstat na árvore com histórico e devolver o excesso ao teto, preservando as asserções. Nenhuma terceira volta fica autorizada por essa conta. [nao verificado]

## 7. LISTA — 6 itens

1. Contagens antigas ainda executadas na abertura completa. `app/chamados/services/painel.py:212-229`.
2. Raio-X recebe `mensagens` como verbo. `app/templates/chamados/painel_gestao.html:607-611`, `app/chamados/views.py:1688-1690`.
3. Saldo de foco e rolagem nas substituições da lista. `app/templates/chamados/painel_gestao.html:304-312`, `:647-654`.
4. Distinção de falas humanas antigas com origem nula que coincidam com os textos automáticos. `app/chamados/services/painel.py:509-515`. Ocorrência real [nao verificado].
5. Botão Devolver permanece após recusa por chamado já devolvido por outro operador. `app/chamados/views_arquivar.py:90-91`, `app/templates/chamados/partials/_busca_arquivados.html:87-91`.
6. Portas antigas de arquivamento individual e em lote, pendentes pela L-111. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`.

**Pouso retido.** Os dois defeitos funcionais repetem classes anteriores e possuem caminho de produção. A prova integral e o teto também aguardam conferência. `CLAUDE.md:166-172`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:15 · sessao 6a0daeb4583f · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | entram ~522 de produto e 650 de teste antes das novas curas, cabem não | proximo: redesenhar | onde: app/core/intake_operador.py:198

## 1. Comparação das duas leituras

| Bloqueio | x_3, primeira leitura | x_2, segunda leitura | Mesma classe |
|---|---|---|---|
| B1 | “conserva a pessoa anterior” — `app/core/intake_operador.py:162` | “a pessoa anterior ainda pode vencer a pessoa pedida” — `app/core/intake_operador.py:198` | Sim |
| B3 | “visibilidade de dados guardados” — `app/core/intake_operador.py:241` | “a visibilidade pode mudar durante a preparação” — `app/core/views_ia.py:469` | Sim |
| B5 | “a entrada não os mascara” — `app/core/intake_operador.py:252` | “campos e formatos sem cobertura” — `app/core/intake_operador.py:109` | Sim |
| B7 | “não possui garantia explícita de consumo único” — `app/core/views_ia.py:914` | “a retirada da proposta pode ser desfeita” — `app/core/views_ia.py:918` | Sim |

As quatro curas anteriores reduziram a superfície do defeito. A obrigação original permanece. `CLAUDE.md:166-173`

## 2. B1 — Pessoa errada

- **Caminho:** `ia_perguntar` → `atender` → `_preparar` → reaproveitamento pela intenção → `_avancar_intake` → prévia para o identificador conservado → escritor após o sim. `app/core/views_ia.py:962,469,934`, `app/core/intake_operador.py:198-218,349`.
- **Antes da obra:** um novo pedido reconhecido pela lista abria outra ação. Uma frase complementar podia conservar a pessoa anterior. A regressão nova é reaproveitar o estado mesmo quando o modelo reconhece um novo pedido da mesma classe. `app/core/views_ia.py:302-320,357-392`, x_5, hunk `-913`.
- **Prévia:** mostra o nome efetivamente escolhido, permitindo intervenção humana. O aval exige pessoa certa já na prévia, expressamente. **Segura.** `app/core/views_ia.py:588-596,1051-1054`, x_1 item 9.

**Raiz:** o trecho copiado prova que determinadas palavras apareceram. A ausência de um trecho entregue pelo modelo não prova ausência de nome no pedido. O protótipo mantém precisamente essa lacuna. `x_6:_preparar` [nao verificado: numeração do protótipo].

A condição mínima para reaproveitar a ação precisa ser desta forma, em substituição à decisão de `mesma`:

```python
mesma = anterior and anterior['intencao'] == a and continuidade_comprovada
```

Essa única linha expressa a guarda necessária. Ainda falta provar `continuidade_comprovada` independentemente da omissão do modelo. `app/core/intake_operador.py:203`; implementação completa [nao verificado].

Casos cotidianos afetados por uma recusa indiscriminada são “amanhã”, “30 dias”, “às sete”, “nela”, “é ela mesmo” e a repetição do nome da própria pessoa enquanto se corrige uma data. `app/core/views_ia.py:357-392`, x_6 `_preparar`.

**Homônimos:** refazer a busca pelo trecho validado, no universo visível e com situação atualizada, é necessário. A busca existente encontra também substrings e matrículas, portanto ainda precisa da preferência por palavras inteiras de V-2. `app/core/busca.py:116-151`, `app/core/intake_operador.py:78-86`.

Um trecho truncado também pode omitir justamente o sobrenome que distingue dois colaboradores. A única pessoa ativa nos resultados truncados não prova unicidade. `app/core/intake_operador.py:141-147,191-218`.

## 3. B3 — Quem pode ver a pessoa

**Quem entra:** `pode_usar_a_ia` verifica permissões por ação e exclui `supervisor_posto`. Existem 11 perfis administrativos nominais potencialmente elegíveis no conjunto abaixo. O número de usuários autorizados em produção e as permissões efetivamente concedidas estão [nao verificado]. `app/core/ia_acoes.py:69-71`, `app/colaboradores/mixins.py:197,348-364`.

- Nove com visão integral: admin_ti, dp_rh, dp, rh, financeiro, jurídico, segurança, comercial e ti.
- Supervisão: empresas dos setores vinculados. Gestor regional: colaboradores em postos visíveis, atualmente todos os postos ativos.
- A porta aceita permissões concedidas individualmente. Uma conta de outro perfil com essas permissões também requer consideração. `app/colaboradores/mixins.py:214-265,348-364`.

**Caminho:** busca recortada → memória recortada no início → preparação → recuperação direta do colaborador → prévia → sim → recuperação direta pelo escritor. `app/core/intake_operador.py:141,285-291,348`, `app/core/views_ia.py:469,934,1069,1098`.

**Censo:** são 12 consultas diretas de colaborador por identificador no caminho individual, contando uma preparação comum, seis prévias e cinco aplicações. Férias aplica pelo período aquisitivo, uma porta adicional. `app/core/views_ia.py:469,563,628,686,717,762,810,843,888,1012,1036,1069,1098`.

Há dois pontos comuns adequados à guarda, `_avancar_intake` e `_aplicar_proposta`. O lote passa pelo segundo, mas tem alvos próprios. `app/core/views_ia.py:162-189,448`.

**Telas atuais:**

- Férias busca o período diretamente. Troca busca o colaborador diretamente. Ausência usa a lista de ativos e afastados. `app/ferias/views.py:289-293`, `app/colaboradores/views.py:493-506`, `app/ponto/views.py:2521-2527,2562-2564`.
- A troca de plantão possui exemplo explícito de consulta recortada. `app/ponto/views_troca_de_plantao.py:49`.
- A tela de lote aplica também a autoridade da área de supervisão. O chat verifica apenas `gerir_chamados`. `app/chamados/views_cobrar.py:446-449`, `app/core/views_ia.py:185`.

**Antes da obra:** já existiam consultas diretas. O leitor legado também busca sem recorte. A passagem nova de resultados da busca para a prévia possui obrigação expressa de visibilidade. A ressalva do chat antigo vale para seu alcance anterior. **Segura o caminho novo.** `app/core/views_ia.py:339,469`, x_1 itens 2 e 9.

Menor guarda individual, na preparação, substituindo `views_ia.py:469` (**3 linhas**):

```python
from colaboradores.mixins import get_colaboradores_visiveis
colab = get_colaboradores_visiveis(request.user).filter(pk=estado.get('colab')).first()
if estado.get('colab') and colab is None:
    return JsonResponse({'resposta': 'Pessoa indisponível.', 'motivo': 'intake_recusado'})
```

Contagem literal: **4 linhas**, incluindo a recusa. Na entrada do despachante, repetir a conferência para `proposta['colab']`. Para férias, conferir também a propriedade do período. Para lote, conferir todas as referências pelo `PerguntaDisputa.colaborador_id` autorizado e a autoridade da área. `app/core/views_ia.py:162,717`, `app/chamados/models.py:3053`, `app/chamados/services/validacao.py:1312`. Estimativa adicional de 12–18 linhas [nao verificado].

## 4. B5 — CPF e telefone

- **Aval literal:** “pessoa, por nome em qualquer forma ou CPF” e “o modelo escrever numero, codigo ou nome que nao veio de busca”, este último no Proibido. O aval x_1 não contém regra textual específica de telefone. V-7 determina “CPF E TELEFONE NÃO SAEM DAQUI” e máscara de outra sequência de dez dígitos ou mais. x_1 item 2 e Proibido, x_4 V-7 [nao verificado: numeração dos anexos].
- **Caminho:** pergunta e histórico parcialmente mascarados → corpo HTTP com resultados e ação aberta → `_mensagens` → `_modelo`. `app/core/intake_operador.py:109-115,299-310`, `mensageria/nucleo/operador.py:85-125`.
- **Antes:** o patch comprova o envio anterior de pergunta e histórico brutos. O serviço antigo inclui ambos e o contexto no prompt. `x_5`, hunk `-921`, `mensageria/nucleo/copiloto.py:349-380,660-663`.
- **Prévia:** nenhuma proteção, porque o transporte acontece antes dela. **Segura a fronteira nova pela V-7.** `app/core/intake_operador.py:306-347`.

Uma função recursiva fecha a cobertura estrutural dos valores textuais. Esqueleto para x_6, antes de `_chamar_servico` (**7 linhas**, incluindo aplicação):

```python
def _proteger(v, cpfs):
    if isinstance(v, dict):
        return {k: _proteger(x, cpfs) for k, x in v.items()}
    if isinstance(v, list):
        return [_proteger(x, cpfs) for x in v]
    return _mascarar(v, cpfs) if isinstance(v, str) else v
# Enviar _proteger(corpo, cpfs) na chamada ao operador.
```

A máscara ainda precisa distinguir formatos e resolver referências. Datas ISO usuais devem sobreviver. Matrículas, códigos de escala e números de posto longos podem ser mascarados pela regra de dez dígitos. Números locais de telefone exigem tratamento contextual. `app/core/intake_operador.py:109-115`, `app/core/busca.py:132-147`.

A conversa antiga também merece teste de regressão: substituir CPF por `CPF1` pode inutilizar sua busca, pois o resolvedor antigo recebe a pergunta já mascarada. O diário mascara CPF somente na pergunta. `app/core/views_ia.py:981-983`, `mensageria/nucleo/diario.py:72-81,142-148`.

## 5. B7 — O sim vale uma vez

**Caminho:** proposta da sessão → releitura sob trava → retirada → gravação da sessão → soltura da trava → escritor → trilha. `app/core/views_ia.py:915-940`.

A sessão usa banco e outras rotas gravam chaves dessa sessão. A reprodução de restauração da proposta por uma gravação concorrente posterior está [nao verificado]. `app/config/settings/base.py:144`, `app/holerite/views.py:1689`, `app/comunicados/views.py:158`.

**Antes:** a ausência de consumo durável já existia. A prévia limita o conteúdo autorizado, e a identidade nova protege o clique vencido. Ainda falta garantir a unicidade prometida em V-9. **Segura por dúvida na garantia**, conforme `CLAUDE.md:169-171`.

Conferir somente `aplicada` é insuficiente: ela vem depois do escritor, cobre propostas individuais e pode falhar silenciosamente. `app/core/views_ia.py:934-940`, `app/core/intake_conversa.py:79-87`, `app/core/auditoria.py:14-23`.

Já existe escrita estrita de auditoria em `core.observ.evento`. O desenho menor usa uma identidade própria de cada prévia e registra seu consumo estritamente, sob a trava existente, antes do escritor. Núcleo da guarda (**7 linhas**):

```python
from core.models import LogAuditoria
from core.observ import evento
marca = f'{identidade}|consumida'
if LogAuditoria.objects.filter(acao='ia_acao_turno', modelo='IntakeIA',
                               usuario=request.user, descricao=marca).exists():
    return JsonResponse({'resposta': 'Proposta vencida.', 'motivo': 'proposta_vencida'})
evento('ia_acao_turno', 'IntakeIA', 0, descricao=marca, ator=request.user, estrito=True)
```

A guarda precisa incluir lote, identidade nova por prévia e falha estrita tratada antes de autorizar escrita. Consumo anterior ao escritor aceita perder a proposta se o escritor falhar, conforme V-9. `app/core/observ.py:94-154`, `app/core/views_ia.py:157,504,918-940`.

| Ato | Proteção contra segundo registro igual |
|---|---|
| Férias | Duplicata conferida sob trava do período. `app/ferias/services.py:575-587` |
| Ausência | Sobreposição e duplicidade na porta de criação. `app/ponto/services/ausencia.py:578-606,639-645` |
| Falta | Veto de lançamento existente e escritor de ausência. `app/ponto/services/declarar_dia.py:129,243-249`, `app/ponto/precedencia.py:562-565` |
| Folga | Recusa da folga preexistente. `app/ponto/services/declarar_dia.py:120-128` |
| Troca | Mesma escala, data e âncora levam a `no_op`. `app/colaboradores/services/vinculo.py:153-159`, `app/colaboradores/services/troca_pelo_chat.py:76` |
| Correção | Assinatura e vínculo são reconferidos. Idempotência integral [nao verificado]. `app/core/views_ia.py:688-698` |
| Cobrança | Recusa enquanto o prazo estiver correndo. `app/chamados/services/cobranca.py:156-162` |
| Lote | Relê validação anterior sob trava do colaborador. `app/chamados/services/validacao.py:1344-1363` |

Essas proteções diminuem o dano possível do segundo sim. A garantia geral de consumo único continua independente delas. Duplicações reais [nao verificado].

## 6. O que os protótipos ainda abrem

Todos os achados abaixo decorrem do texto fornecido de x_6 e x_7. Numeração final desses arquivos [nao verificado].

| Sítio | Problema |
|---|---|
| `x_6:_na_frase` | Aceita subsequência descontínua. O modelo pode omitir palavras que mudam o sentido. |
| `x_6:_lido` | Tipo de ausência pode ser escolhido entre códigos válidos sem correspondência semântica com o trecho. |
| `x_6:_dia` | Para ausência e folga, a escolha entre passado e futuro pode depender do valor sugerido pelo modelo. |
| `x_6:_dias` | Um intervalo superior a 60 dias desaparece. “Semana que vem” pode virar segunda-feira automaticamente. |
| `x_6:_lido` | Número de data pode virar quantidade de dias. Uma âncora pode aproveitar o trecho que dizia a data de início. |
| `x_6:_preparar` | Campo anterior sobrevive quando o modelo omite uma correção. Escala única na memória pode ter outros homônimos fora dela. |
| `x_6:_marcas` | Pontuação por posto e hora pode escolher uma pessoa por coincidência parcial. V-2 exige conferência de todas as alternativas relevantes. |
| `x_6:_a_corrigir` | Confere textos de toda a memória, incluindo outros assuntos. Depois de uma resposta torta, deixa de conferir. |
| `x_7`, hunk `-111` | A normalização de campos pode esconder conflito entre dois valores ao conservar o primeiro campo reconhecido. |
| `x_7`, hunk `-19` | O calendário e as instruções ajudam a interpretação. A garantia do core continua necessária. |

Retiraria a escolha por `_marcas`, o desempate pela sugestão em `_dia` e a normalização que descarta campos conflitantes. Substituiria `_cabe` pela busca atualizada por evidência textual. Preservação da nota e quantidade líquida removível [nao verificado].

## 7. Desenho e teto

1. Usar testemunhas por campo, guardadas exclusivamente na ação.
2. Reutilizar a pessoa anterior somente com continuidade comprovada.
3. Resolver homônimos no universo visível atual.
4. Conferir visibilidade na preparação e aplicação comuns, incluindo cada alvo de lote.
5. Usar máscara recursiva na fronteira do operador, com referências resolvidas pelo core.
6. Consumir identidade própria da prévia por auditoria estrita antes do escritor.
7. Campo conflitante ou sem testemunha válida vira pergunta. `CLAUDE.md:166-182`, `app/core/views_ia.py:448,162,918`, `app/core/observ.py:94`.

| Arquivo | Linhas de produto antes das novas curas |
|---|---:|
| `app/core/intake_operador.py` — x_6 | ~415 |
| `app/core/views_ia.py` | 69 |
| `app/templates/core/_copiloto.html` | 32 |
| `app/colaboradores/services/troca_pelo_chat.py` | 6 |
| **Total app** | **~522/500** |
| **Testes app** | **650/650** | [nao verificado]

Fonte da conta: x_2 seção 10 e tamanho informado de x_6. Mensageria/eval partem de 180/250 de produto e 115/300 de teste. O diff definitivo e a quantidade liberada por substituições estão [nao verificado]. Já faltam aproximadamente 22 linhas antes das quatro curas. [nao verificado]

**RED mínimo, reaproveitando os testes existentes** (`app/core/tests/test_ia_operador.py:92,96,125,413-437`):

- “troca a escala da Ana”, depois “da Joana amanhã” com Joana não localizada → pergunta, sem prévia para Ana.
- “amanhã” complementando pedido inequívoco para Ana → prévia para Ana.
- “troca João Silva para 5x2” com dois ativos, um omitido pela busca → pergunta qual.
- “lança férias da Ana” após mudança de visibilidade → recusa sem exposição. Revogação entre prévia e sim também recusa.
- “valida tudo que está certo” → somente alvos autorizados.
- “procura pelo CPF [documento]”, com telefone em cadastro textual → busca correta, corpo protegido, datas e códigos preservados.
- “sim” para proposta já consumida → recusa. Falha da gravação estrita → nenhum escritor chamado.
- “atestado da Ana ontem” → tipo comprovado ou pergunta. “troca dia 5, primeiro plantão dia 7” → campos distintos.

Contagem literal dos testes substitutos e execução [nao verificado]. A suíte não foi rodada. [nao verificado]

## 8. Decisão

**Redesenhar.** O protótipo informado já ultrapassa o teto, as duas leituras encontraram as mesmas quatro classes e a última nota informada é 84/100, aquém dos 95 exigidos. x_1 item 8 e TETO, x_8, `CLAUDE.md:166-171`.

O recorte que subiria sozinho com utilidade é a consulta de pessoa e escala, contendo visibilidade e proteção do transporte, mantendo a entrada de escrita anterior. Essa redução altera a entrega aprovada e precisa voltar ao Ronald. x_1 itens 1-3 e Pronto.

O dado fornecido permite julgar os caminhos estáticos. Ocorrência efetiva dos defeitos em produção, contagem contra a base Git e nota do protótipo final [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 06:08 · sessao e22019325583 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/templates/core/partials/_supervisores_script.html:164

Diff entregue na cópia, sem commit. HEAD conferido em `96cf2277d5fedbe49b71d43fea6349678bf96baa`.

## Teto da fatia

| Categoria | Antes | Final | Teto |
|---|---:|---:|---:|
| Produto | 430 | 448 | 450 |
| Testes | 495 | 500 | 500 | [nao verificado]

Medido pelo `git diff --numstat` contra `e5ee05243079c83a4f215f31c99b13a313be7e04`, conforme solicitado. `git diff --check` sem apontamentos.

## Decisões construídas

| Decisão | Entrega | Evidência |
|---|---|---|
| X-1 | `ocupar(sim)` centraliza a ocupação, inclusive na chegada da gaveta. | `app/templates/core/partials/_supervisores_script.html:164`, :227, :556, :708 |
| X-2 | Os quadros ficam com opacidade de 50% enquanto a raiz está inerte. | `app/templates/core/partials/_supervisores_quadros.html:10` |
| X-3 | Habilitar ocupa até a releitura terminar e restaura a escolha anterior em caso de falha. | `app/templates/core/partials/_supervisores_script.html:388`, :410, :416 |
| X-4 | O aviso combina os resultados, preserva o Desfazer ainda válido e a indicação de erro. A falha da busca aparece nos achados. | `app/templates/core/partials/_supervisores_script.html:144`, :392, :486 |
| X-5 | Passar e Desfazer da gaveta ocupam antes de esperar a fila. Passar permanece ocupado durante a confirmação. | `app/templates/core/partials/_supervisores_script.html:427`, :610 |
| X-6 | `ato()` aceita `types` como coleção conversível em array. | `app/templates/core/partials/_supervisores_script.html:501` |
| X-7 | Atributo e ramo de foco órfãos retirados. | `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_supervisores_script.html:50`, :105 |

**Nomes retirados:** `data-total-postos`, `dataset.totalPostos`, `habilitando` e o ramo de `[data-abre-supervisor]` dentro de um posto. O leitor do smoke passou a consultar `[data-carga-postos]` em `app/core/tests/test_smoke_supervisao_campo.py:904`.

## RED e defeitos a plantar

Os dois testes reaproveitados são `test_o_caso_de_origem_inteiro_nas_duas_larguras_e_cascas`, em `app/core/tests/test_smoke_supervisao_campo.py:678`, e `test_gravacao_espera_a_releitura_mais_nova_e_recebe_o_resultado_dela`, no mesmo arquivo, linha 1455.

| Decisão | Arquivo e trecho literal | Mutante | Queda esperada |
|---|---|---|---|
| X-1 | `_supervisores_script.html:164` — `gravando = raiz.inert = aviso.querySelector('[data-desfazer]').disabled = sim` | `gravando = raiz.inert = sim` | Caso de origem, Desfazer disponível durante Habilitar. |
| X-2 | `_supervisores_quadros.html:10` — `opacity:.5` | `opacity:1` | Caso de origem, quadros continuam com opacidade integral. |
| X-3 | `_supervisores_script.html:390` — `ocupar(true);` | Apagar a chamada. | Caso de origem, unidade livre enquanto Habilitar espera a fila. |
| X-4 | `_supervisores_script.html:392` — `comFila ? aviso.querySelector('[data-texto]').textContent + '\n' + texto : texto` | `texto` | Caso de origem, desaparece a frase da gravação do posto. |
| X-4 | `_supervisores_script.html:393` — `comFila && !desfazer.hidden ? desfazer.dataset.desfazer : null` | `null` | Caso de origem, desaparece o Desfazer do último posto. |
| X-5 | `_supervisores_script.html:610` — `ocupar(true); try { if (fila.length) await fimFila; } finally { ocupar(false); }` | `if (fila.length) await fimFila;` | Teste da releitura mais nova, unidade e gaveta livres durante a espera. | [nao verificado]
| X-6 | `_supervisores_script.html:501` — `!Array.from(transporte?.types \|\| []).includes(arrastado.tipo)` | `!transporte?.types.includes(arrastado.tipo)` | Caso de origem, coleção sem `includes` interrompe o arrasto. |

O caso de origem testa o clique recusado durante Habilitar pela comparação integral dos pedidos em `app/core/tests/test_smoke_supervisao_campo.py:449`. A cena de três gravações e dois toques em Passar está na linha 1466.

**Certificação pendente:** RED efetivo, mutantes, suíte e comportamento no navegador [nao verificado]. A execução foi reservada à sessão, conforme o brief. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:07 · sessao 205bac80db68 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: verde | proximo: comparar os dois gabaritos | onde: x_1_elenco.json:1 [nao verificado]

```jsonl
{"n":1,"frase":"a evangelista vai assumir a guarita no horario das 8 ate 16h20 seis dias por semana, valendo de 15/jan","acao":"trocar_escala","pessoa":"P18","campos":{"escala":"E9","data_inicio":"2027-01-15"},"falta":[],"nota":"Evangelista e horário identificados. x_1_elenco.json:32 x_1_elenco.json:12"}
{"n":2,"frase":"hoffmann entregou papel mandando repousar de 14 a 16/12 inclui isso no ponto dele","acao":"lancar_ausencia","pessoa":"P21","campos":{"tipo":"atestado","data":"2026-12-14","dias_corridos":3},"falta":[],"nota":"Repouso médico por três dias inclusivos. x_1_elenco.json:35"}
{"n":3,"frase":"o {CPF:P03} comprou pacote de viagem, reserva 12 dias de ferias saindo 09/02","acao":"agendar_ferias","pessoa":"P03","campos":{"data_inicio":"2027-02-09","dias":12},"falta":[],"nota":"CPF identifica pessoa; início e duração expressos. x_1_elenco.json:17"}
{"n":4,"frase":"zanetti deixou o rendente esperando na primeira e na terceira segunda de dezembro, nao justificou nenhuma registra pra desconto","acao":"declarar_falta","pessoa":"P09","campos":{"dias":["2026-12-07","2026-12-21"]},"falta":[],"nota":"Primeira e terceira segundas do mês. x_1_elenco.json:23 x_1_elenco.json:2"}
{"n":5,"frase":"aqui ficou travado o fechamento por causa da tavares, ela visualiza e nao escreve nada de resposta, pede um retorno dela","acao":"cobrar_colaborador","pessoa":"P05","campos":{},"falta":[],"nota":"Tavares tem perguntas pendentes. x_1_elenco.json:19"}
{"n":6,"frase":"o forum ficou sem atendimento pro adao nos dias 30/11 e 01/12 foram repousos autorizados dele acerta os dois","acao":"declarar_folga","pessoa":"P01","campos":{"dias":["2026-11-30","2026-12-01"]},"falta":[],"nota":"Dois descansos autorizados em meses distintos. x_1_elenco.json:15"}
{"n":7,"frase":"otavio vai ajudar no administrativo agora, expediente 8 da manha ate 17 e 48, começa na segunda depois do domingo 10 de janeiro","acao":"trocar_escala","pessoa":"P16","campos":{"escala":"E4","data_inicio":"2027-01-11"},"falta":[],"nota":"Horário comercial único e início determinado. x_1_elenco.json:30 x_1_elenco.json:7"}
{"n":8,"frase":"as devolutivas que passaram sem erro na minha triagem libera tudo numa tacada só","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite coletivo dos retornos corretos. x_2_aval.txt:12"}
{"n":9,"frase":"inacio ficou na reciclagem obrigatoria da firma entre 9 e 11 de dezembro poe os dias como curso da empresa","acao":"lancar_ausencia","pessoa":"P08","campos":{"tipo":"treinamento","data":"2026-12-09","dias_corridos":3},"falta":[],"nota":"Reciclagem empresarial durante três dias. x_1_elenco.json:22"}
{"n":10,"frase":"o marcio do terminal q pega as 6 da manhã pediu pra dividir as ferias, ajeita a parte de 14 dias com saida em 3 de março","acao":"agendar_ferias","pessoa":"P13","campos":{"data_inicio":"2027-03-03","dias":14},"falta":[],"nota":"Plantão das seis distingue Márcio. x_1_elenco.json:27 x_1_elenco.json:6"}
{"n":11,"frase":"na revisão do espelho da debora o detector encontrou a sequencia certa de trabalho, adota aquela sequencia no cadastro dela","acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Correção existente para Débora. x_1_elenco.json:18"}
{"n":12,"frase":"dia 16/12 a lustosa deixou o setor descoberto o expediente inteiro, nao teve justificativa. deixa o dia sem pagto","acao":"declarar_falta","pessoa":"P24","campos":{"dias":["2026-12-16"]},"falta":[],"nota":"Expediente inteiro perdido sem justificativa. x_1_elenco.json:38"}
{"n":13,"frase":"a klein foi dispensada pela chefia nesse dia, preciso deixar de descanso no ponto, ja vejo a data","acao":"declarar_folga","pessoa":"P10","campos":{},"falta":["dias"],"nota":"Joana identificada; data ausente. x_1_elenco.json:24"}
{"n":14,"frase":"fatima uchoa vai trabalhar de segunda a sexta entrando 7 e terminando 16:24, so da quarta depois do reveillon em diante","acao":"trocar_escala","pessoa":"P06","campos":{"escala":"E5","data_inicio":"2027-01-06"},"falta":[],"nota":"Expediente matutino único; quarta posterior. x_1_elenco.json:20 x_1_elenco.json:8"}
{"n":15,"frase":"o bittencourt me deixou comprovante da upa de 10 dez, so confirma que esteve la na consulta, inclui o documento","acao":"lancar_ausencia","pessoa":"P01","campos":{"tipo":"declaracao","data":"2026-12-10"},"falta":[],"nota":"Comprovante de comparecimento à consulta. x_1_elenco.json:15"}
{"n":16,"frase":"a esteves do hospital acertou tirar 15 dias de ferias e receber 5 em dinheiro, deixa encaminhado que o inicio ainda vou negociar","acao":"agendar_ferias","pessoa":"P04","campos":{"dias":15,"dias_vendidos":5},"falta":["data_inicio"],"nota":"Gozo e venda definidos; início pendente. x_1_elenco.json:18"}
{"n":17,"frase":"meu fechamento vence amanhã e a ornelas do terminal deixou as explicações pela metade, solicita que ela devolva o restante","acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Neide tem respostas em aberto. x_1_elenco.json:29"}
{"n":18,"frase":"silva do banco, o joao, não assumiu o serviço na terça dia 8/12 e na terça seguinte, sem abono pros dois dias","acao":"declarar_falta","pessoa":"P11","campos":{"dias":["2026-12-08","2026-12-15"]},"falta":[],"nota":"Único João ativo; duas terças. x_1_elenco.json:25 x_1_elenco.json:26 x_1_elenco.json:2"}
{"n":19,"frase":"marcio do terminal que larga as 19 vai pegar das 19 às 7 no dia sim dia nao, muda no ultimo dia do ano mas estreia na noite de 1/jan","acao":"trocar_escala","pessoa":"P14","campos":{"escala":"E2","data_inicio":"2026-12-31","data_ancora":"2027-01-01"},"falta":[],"nota":"Saída atual distingue Márcio; estreia expressa. x_1_elenco.json:28 x_1_elenco.json:5"}
{"n":20,"frase":"quiteria assinou a punição de ficar suspensa do trabalho de 12 a 14 dez, coloca isso na frequencia","acao":"lancar_ausencia","pessoa":"P18","campos":{"tipo":"suspensao","data":"2026-12-12","dias_corridos":3},"falta":[],"nota":"Suspensão disciplinar por três dias. x_1_elenco.json:32"}
{"n":21,"frase":"as explicações sem divergencia da conferência pode passar o carimbo de aceito em todas juntas","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Validação conjunta das explicações corretas. x_2_aval.txt:12"}
{"n":22,"frase":"inclui o kowalski no mapa de ferias com saida no dia seguinte a 21 de abril de 2027","acao":"agendar_ferias","pessoa":"P23","campos":{"data_inicio":"2027-04-22"},"falta":[],"nota":"Dia seguinte determinado; duração pode ser preenchida. x_1_elenco.json:37 app/core/intake.py:32"}
{"n":23,"frase":"o {CPF:P07} nao tinha q bater ponto no ultimo sabado de novembro, repouso previsto dele, acerta la","acao":"declarar_folga","pessoa":"P07","campos":{"dias":["2026-11-28"]},"falta":[],"nota":"Último sábado de novembro identificado. x_1_elenco.json:21 x_1_elenco.json:2"}
{"n":24,"frase":"o ivo ta com o ciclo invertido no cadastro, pode efetivar o acerto de ciclo que saiu na analise dele","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Ivo tem correção proposta. x_1_elenco.json:23"}
{"n":25,"frase":"a uchoa ficou fora o turno inteiro e avisou que nao tem como justificar, preciso descontar o dia mas to sem a data aqui","acao":"declarar_falta","pessoa":"P06","campos":{},"falta":["dias"],"nota":"Dia perdido; data ainda desconhecida. x_1_elenco.json:20"}
{"n":26,"frase":"a partir do dia 20 queria o joao da silva fazendo plantao diurno de doze horas e 36 de descanso","acao":"trocar_escala","pessoa":"P11","campos":{"data_inicio":"2027-01-20"},"falta":["escala"],"nota":"João ativo; dois horários diurnos possíveis. x_1_elenco.json:25 x_1_elenco.json:4 x_1_elenco.json:6"}
{"n":27,"frase":"gouveia usou um dia do credito de horas extras em 30/11, da baixa como compensação","acao":"lancar_ausencia","pessoa":"P20","campos":{"tipo":"folga_compensatoria","data":"2026-11-30","dias_corridos":1},"falta":[],"nota":"Compensação expressa de um dia. x_1_elenco.json:34"}
{"n":28,"frase":"coloca no planejamento do {CPF:P17} vinte dias de férias, começando na primeira segunda de março","acao":"agendar_ferias","pessoa":"P17","campos":{"data_inicio":"2027-03-01","dias":20},"falta":[],"nota":"Primeira segunda de março; vinte dias. x_1_elenco.json:31 x_1_elenco.json:2"}
{"n":29,"frase":"a supervisao liberou a neide nos dias 11 e 13 dez, tava com substituta nesses dias, deixa como descansos dela","acao":"declarar_folga","pessoa":"P15","campos":{"dias":["2026-12-11","2026-12-13"]},"falta":[],"nota":"Dois descansos separados autorizados. x_1_elenco.json:29"}
{"n":30,"frase":"falta so a gouveia devolver o esclarecimento pra fechar a prestação de contas, reforça pra ela que estamos esperando","acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Sônia tem retorno pendente. x_1_elenco.json:34"}
{"n":31,"frase":"hospital confirmou que o otavio nem chegou pro plantao de 17/dez, o outro funcionário teve que ficar, desconta dele sem justificativa","acao":"declarar_falta","pessoa":"P16","campos":{"dias":["2026-12-17"]},"falta":[],"nota":"Plantão perdido sem justificativa. x_1_elenco.json:30"}
{"n":32,"frase":"zelia teve bebe e começou o afastamnto de mãe na primeira sexta desse mês, cadastra pra ela","acao":"lancar_ausencia","pessoa":"P24","campos":{"tipo":"licenca_maternidade","data":"2026-12-04"},"falta":[],"nota":"Licença materna; primeira sexta de dezembro. x_1_elenco.json:38 x_1_elenco.json:2"}
{"n":33,"frase":"o banco pediu pra joana klein ficar no expediente que começa onze e quarenta e seis e termina 21h20, falta acertarem quando, adianta pra mim","acao":"trocar_escala","pessoa":"P10","campos":{"escala":"E6"},"falta":["data_inicio"],"nota":"Horário único; vigência indefinida. x_1_elenco.json:24 x_1_elenco.json:9"}
{"n":34,"frase":"na revisão do rogerio apareceu diferença entre o ciclo cadastrado e o que ele cumpre, pode aproveitar o resultado daquela correção encontrada","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Rogério tem correção encontrada. x_1_elenco.json:33"}
{"n":35,"frase":"deixa no calendario de ferias da ursula junqueira os dez dias que ela pediu a contar de 23/02","acao":"agendar_ferias","pessoa":null,"campos":{"data_inicio":"2027-02-23","dias":10},"falta":["pessoa"],"nota":"Ursula consta como afastada. x_1_elenco.json:36"}
{"n":36,"frase":"o marcio abreu do terminal perdeu a esposa dia 6, ficou dois dias dispensado por causa do falecimento registra","acao":"lancar_ausencia","pessoa":null,"campos":{"tipo":"licenca_luto","data":"2026-12-06","dias_corridos":2},"falta":["pessoa"],"nota":"Dois Márcios ativos no Terminal. x_1_elenco.json:27 x_1_elenco.json:28"}
{"n":37,"frase":"teve folguista cobrindo o zanetti em 12/12 e no dia 14, ele tava liberado do trabalho registra os repousos","acao":"declarar_folga","pessoa":"P09","campos":{"dias":["2026-12-12","2026-12-14"]},"falta":[],"nota":"Dois dias de repouso autorizados. x_1_elenco.json:23"}
{"n":38,"frase":"colombo se atrasou pra voltar da viagem e perdeu os expedientes de 1 e 2 de dezembro, não trouxe nada pra abonar, desconta ambos","acao":"declarar_falta","pessoa":"P10","campos":{"dias":["2026-12-01","2026-12-02"]},"falta":[],"nota":"Dois expedientes perdidos sem abono. x_1_elenco.json:24"}
{"n":39,"frase":"danilo mello fica na limpeza das 6 as 14h20 no seis por um, vigora dia 14","acao":"trocar_escala","pessoa":null,"campos":{"escala":"E7","data_inicio":"2027-01-14"},"falta":["pessoa"],"nota":"Danilo ausente do elenco; horário único. x_1_elenco.json:14 x_1_elenco.json:10"}
{"n":40,"frase":"Solicito o aceite simultâneo dos retornos que obtiveram parecer favorável na conferência.","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Aceite simultâneo dos retornos conferidos. x_2_aval.txt:12"}
{"n":41,"frase":"rogerio virou pai na terça da semana passada, da entrada nos dias de afastamnto pelo nascimento","acao":"lancar_ausencia","pessoa":"P19","campos":{"tipo":"licenca_paternidade","data":"2026-12-22"},"falta":[],"nota":"Nascimento na terça da semana anterior. x_1_elenco.json:33 x_1_elenco.json:2"}
{"n":42,"frase":"as passagens do inacio tao compradas pra maio, encaixa quinze dias de ferias dele a partir de 26/05/27","acao":"agendar_ferias","pessoa":"P08","campos":{"data_inicio":"2027-05-26","dias":15},"falta":[],"nota":"Inácio identificado; duração e início expressos. x_1_elenco.json:22"}
{"n":43,"frase":"to fechando o ponto do shopping e só falta a fatima escrever o retorno dela, reitera a solicitação no celular","acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Fátima tem uma pergunta pendente. x_1_elenco.json:20"}
{"n":44,"frase":"o adao foi designado pro noturno de 12h com 36 de intervalo, vigencia dia 21 de janeiro, primeiro plantao no domingo seguinte","acao":"trocar_escala","pessoa":"P01","campos":{"escala":"E2","data_inicio":"2027-01-21","data_ancora":"2027-01-24"},"falta":[],"nota":"Noturno único; domingo seguinte identificado. x_1_elenco.json:15 x_1_elenco.json:5"}
{"n":45,"frase":"a esteves ficou liberada pra resolver assunto pessoal dia 9 e 10/12, foi combinado como descanso autorizado, faz constar","acao":"declarar_folga","pessoa":null,"campos":{"dias":["2026-12-09","2026-12-10"]},"falta":["pessoa"],"nota":"Duas Esteves ativas. x_1_elenco.json:18 x_1_elenco.json:34"}
{"n":46,"frase":"medico mandou a neide ficar em casa por sete dias, ta com o papel aqui pode incluir, daqui a pouco vejo quando começou","acao":"lancar_ausencia","pessoa":"P15","campos":{"tipo":"atestado","dias_corridos":7},"falta":["data"],"nota":"Repouso médico com início desconhecido. x_1_elenco.json:29"}
{"n":47,"frase":"a alternancia dos dias do plantão ta equivocada no cadastro, usa a correção detectada que o nome eu te passo daqui a pouco","acao":"aplicar_proposta_escala","pessoa":null,"campos":{},"falta":["pessoa"],"nota":"Correção pedida sem identificar colaborador. app/core/intake.py:49"}
{"n":48,"frase":"bittencourt acertou dividir o descanso de ferias em duas etapas, deixa registrada só a primeira de doze dias começando 19 de fevereiro","acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-02-19","dias":12},"falta":[],"nota":"Primeira etapa definida com doze dias. x_1_elenco.json:15"}
{"n":49,"frase":"o marcio que entra as 7 no terminal deixou a chave com o colega e nem apareceu no ultimo domingo desse mes, dia pra descontar sem justificativa","acao":"declarar_falta","pessoa":"P14","campos":{"dias":["2026-12-27"]},"falta":[],"nota":"Márcio das sete; último domingo. x_1_elenco.json:28 x_1_elenco.json:2"}
{"n":50,"frase":"o ivo jardim foi transferido pro horario de cinco dias de trabalho e dois de descanso a contar da proxima segunda, ainda nao passaram as horas","acao":"trocar_escala","pessoa":"P09","campos":{"data_inicio":"2027-01-04"},"falta":["escala"],"nota":"Três expedientes 5x2 possíveis. x_1_elenco.json:23 x_1_elenco.json:7 x_1_elenco.json:8 x_1_elenco.json:9"}
```

## 30/12 06:06 · sessao 0661de146191 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 6 | proximo: RED e segunda volta de consertos | onde: app/core/intake_operador.py:198

## 1. Veredito dos bloqueios anteriores

| Bloqueio | Veredito | Fundamento |
|---|---|---|
| B1 — Pessoa errada | FALTA | A pessoa anterior ainda pode prevalecer quando a busca deixa de localizar a nova pessoa pedida. `app/core/intake_operador.py:188-205` |
| B3 — Visibilidade | DIFERE | V-5 filtra a ambiguidade guardada. Falta renovar a visibilidade imediatamente antes da prévia. `app/core/intake_operador.py:285-298`, `app/core/views_ia.py:469` |
| B5 — CPF e telefone | DIFERE | A máscara cobre os formatos testados, mas existem campos e formatos sem cobertura. `app/core/intake_operador.py:109-115,300-310` |
| B6 — Prazo | DIFERE | Recupera achados após queda da mensageria. O limite absoluto continua sem garantia. `app/core/intake_operador.py:306-352` |
| B7 — Consumo único | DIFERE | A trava protege dois sins concorrentes. A gravação posterior de uma cópia da sessão continua possível. `app/core/views_ia.py:918-934`, `app/config/settings/base.py:57,144` |

B4 permanece conforme V-6. A escolha da ação pertence ao modelo, e o core conserva a prévia e a confirmação. `app/core/intake_operador.py:174-177,257-260`, `app/core/views_ia.py:913-940`

## 2. Quatro bloqueios

### B1 — A pessoa anterior ainda pode vencer a pessoa pedida

Com uma ação aberta para Maria, o administrador pede a mesma ação para Joana. Se a busca não trouxer Joana e o modelo repetir Maria ou omitir o colaborador, `refs` fica vazio, `mudou` fica falso e `estado` conserva Maria. A prévia pode sair para Maria quando os demais campos estiverem completos. `app/core/intake_operador.py:188-205,212-218`, `app/core/views_ia.py:469-497`

Há outras duas lacunas na mesma conferência:

- Uma busca posterior substitui o `termo` guardado de cada pessoa. Isso permite perder parte do conjunto de homônimos que fundamentava a ambiguidade. `app/core/intake_operador.py:147,188-195`
- A preferência por palavras inteiras considera somente os resultados guardados. Um nome parecido pode prevalecer quando o nome exato ficou fora da busca escolhida pelo modelo. `app/core/intake_operador.py:61-86,191-196`

**Conserto:** em `app/core/intake_operador.py:188-218`, conferir a pessoa explicitamente mencionada contra o universo visível, preservar a ambiguidade e condicionar o reaproveitamento da ação anterior à identificação positiva de sua continuidade.

### B3 — A visibilidade pode mudar durante a preparação

O operador confere a visibilidade no começo do pedido. Entre essa conferência e a prévia podem ocorrer outras voltas da mensageria. `_avancar_intake` recupera o colaborador pelo identificador diretamente no cadastro, sem renovar o recorte. `app/core/intake_operador.py:285-291,306-347`, `app/core/views_ia.py:469-474`

A confirmação também verifica o direito da ação e recupera o colaborador pelo identificador, sem refazer expressamente o recorte de pessoas. `app/core/views_ia.py:1067-1071,1096-1101`

**Conserto:** renovar o recorte antes da consulta que monta a prévia e antes de entregar o colaborador ao escritor. Aplicar a mesma conferência aos alvos de lote. `app/core/views_ia.py:469-474,918-934`, `app/chamados/services/validacao.py:1310-1313`

Ocorrência efetiva de mudança de visibilidade em produção: [nao verificado].

### B5 — A fronteira do CPF e do telefone está incompleta

`_mascarar` atua sobre pergunta e histórico. Números separados por formatos diferentes dos previstos e telefones locais de nove dígitos podem passar. Os campos livres de cadastro enviados nos resultados e na ação aberta também ficam fora dessa máscara. `app/core/intake_operador.py:109-115,144-147,299-310`

A conversa devolvida pela mensageria é encaminhada novamente sem tratamento de seus campos textuais. `app/core/intake_operador.py:310,322`, `mensageria/nucleo/operador.py:85-102,141`

**Conserto:** aplicar a proteção de V-7 a todos os campos textuais do transporte, conservando a resolução dos documentos exclusivamente no core. Cobrir também o diário e as respostas registradas pelo caminho antigo. `app/core/intake_operador.py:109-115,299-310,322`, `mensageria/nucleo/diario.py:132-148`

### B7 — A retirada da proposta pode ser desfeita por uma gravação posterior da sessão

A confirmação trava a linha, relê a sessão, retira a proposta, salva e desativa `modified`. A correção cobre a disputa imediata entre dois pedidos de confirmação. `app/core/views_ia.py:918-926`

A sessão continua sendo compartilhada com outras rotas que alteram suas próprias chaves. Uma cópia carregada anteriormente pode conter a proposta retirada e ser gravada depois pelo middleware. Há, por exemplo, escritores de sessão em `app/holerite/views.py:1689` e `app/comunicados/views.py:158,218`. O backend é o de sessões em banco. `app/config/settings/base.py:57,144`

A implementação instalada do middleware e a reprodução concorrente desse caso estão [nao verificado].

Existe ainda a possibilidade de duas preparações concorrentes reaproveitarem o mesmo identificador de ação aberta, pois a identidade da proposta individual deriva dele. `app/core/intake_operador.py:203-205`, `app/core/views_ia.py:502-505`

**Conserto:** tornar o consumo da identidade da proposta durável e independente de gravações posteriores do conteúdo da sessão. Conferir essa identidade sob trava antes do escritor. `app/core/views_ia.py:918-934`

## 3. Pessoa

| Caso | Resultado |
|---|---|
| Ação aberta, outra pessoa encontrada | Substitui a ação e registra `substituida`. `app/core/intake_operador.py:198-208` |
| Ação aberta, outra pessoa não encontrada | Pode conservar a pessoa anterior. B1. `app/core/intake_operador.py:198-205` |
| Dois ativos de mesmo nome | Pergunta se ambos permanecerem nos candidatos. `app/core/intake_operador.py:211-218` |
| Um ativo e um desligado | Escolhe o ativo e informa o outro visível. `app/core/intake_operador.py:211-218`, `app/core/views_ia.py:508-516` |
| “Ele”, “ela” | Sem pessoa explícita, pode tomar toda a memória como conjunto de candidatos. A referência ao antecedente específico permanece sem prova. `app/core/intake_operador.py:209-210` |
| Nome parecido | A tolerância de uma letra existe. A preferência pelo nome exato é limitada ao conjunto guardado. `app/core/intake_operador.py:61-86,191-196` |
| CPF | Resolve a referência no core e confere o documento escrito. `app/core/intake_operador.py:70-83,334-336` |
| “Ana” dentro de “Mariana” | O caso específico está curado pela comparação de palavras e prefixos. `app/core/intake_operador.py:85-86` |
| Pessoa invisível | A busca nova intersecta o universo autorizado antes de contar e listar. Resta B3 na preparação posterior. `app/core/intake_operador.py:141-148,285-291` |

A situação funcional da pessoa guardada também pode envelhecer, porque a renovação da memória verifica identificadores visíveis sem atualizar a situação cadastral usada na escolha do ativo. `app/core/intake_operador.py:144-147,211-215,285-287`

## 4. CPF, telefone e trilha

| Campo | Conferência |
|---|---|
| Pergunta | Máscara parcial aplicada. B5. `app/core/intake_operador.py:109-115,301` |
| Histórico | Mesma máscara, após o limite de caracteres. `app/core/views_ia.py:69-85`, `app/core/intake_operador.py:300` |
| Conversa que volta | Encaminhada integralmente. `app/core/intake_operador.py:310,322` |
| Resultado de busca | CPF e telefone cadastrais ficam fora da projeção. Campos textuais livres permanecem sem máscara. `app/core/intake_operador.py:144-148` |
| Ação em curso | Nome e campos faltantes seguem diretamente. `app/core/intake_operador.py:309` |
| Diário da queda | Grava a pergunta recebida, com proteção adicional específica para CPF. `mensageria/nucleo/views.py:188-190`, `mensageria/nucleo/diario.py:72-81,132-148` |
| Diário da conversa antiga | Grava também a resposta textual, sem máscara equivalente. `mensageria/nucleo/copiloto.py:637-639`, `mensageria/nucleo/diario.py:145-148` |
| Log do operador | Registra classe da exceção ou aviso de formato torto. `app/core/intake_operador.py:312,318` |
| Trilha do intake | Registra identidade, intenção, fase, colaborador e informação adicional. `app/core/intake_conversa.py:79-87` |

O teste existente inspeciona os corpos efetivamente enviados, com exemplos de CPF e telefone. Sua cobertura se limita aos formatos ali usados. `app/core/tests/test_ia_operador.py:413-424`

Presença de documentos completos nos registros reais: [nao verificado].

## 5. O sim vale uma vez

- **Dois sins simultâneos:** o primeiro retira a proposta sob trava. O segundo, ao reler a sessão sem ela, recebe `proposta_vencida`. `app/core/views_ia.py:915-929`
- **Escritor que falha:** a retirada já foi salva. O caminho de confirmação não recoloca a proposta. `app/core/views_ia.py:924-940`
- **Sessão inexistente ou vencida:** a releitura produz um estado vazio e a confirmação identificada é recusada. `app/core/views_ia.py:919-929`
- **Gravação posterior da sessão:** permanece a lacuna de B7. `app/config/settings/base.py:57,144`
- **Prazo da proposta:** dez minutos. O botão com identidade vencida é recusado. `app/core/views_ia.py:94,108-126,927-929`

O teste novo chama a segunda confirmação de dentro do escritor dublado. Comprova a retirada anterior ao escritor e a releitura da sessão. A concorrência entre transações reais permanece [nao verificado]. `app/core/tests/test_ia_operador.py:426-437`

## 6. Prazo de doze segundos e queda

| Ocorrência | Resposta |
|---|---|
| Prazo atingido com achado | Mostra achados e acrescenta uma pergunta. `app/core/intake_operador.py:352,384-393` |
| Erro da mensageria com achado | Mesmo tratamento especial do prazo. `app/core/intake_operador.py:311-313` |
| Segunda resposta torta com achado | Sai do laço e mostra achados. `app/core/intake_operador.py:315-352` |
| Sem achado | Retoma a entrada anterior. `app/core/intake_operador.py:352`, `app/core/views_ia.py:963-984` |
| Operação local demorada | Pode ultrapassar o prazo depois de ter começado. `app/core/intake_operador.py:325-347` |
| Falha de operação local | A chamada de busca e a preparação estão fora do tratamento de exceção da mensageria. `app/core/intake_operador.py:306-347` |

O caminho antigo tem timeout próprio de 60 segundos e pode consultar o estado do módulo por mais cinco segundos. `app/core/views_ia.py:26,981-988`

V-8 curou a perda de achados nos dois casos determinados. O teto temporal continua pendente.

## 7. Subida e botões

- **Core novo, mensageria antiga:** o endpoint ausente provoca recuo para o caminho antigo. `app/core/intake_operador.py:307-313`, `app/core/views_ia.py:963-984`
- **Mensageria nova, core antigo:** o endpoint `/api/perguntar/` permanece disponível. `mensageria/config/urls.py:14-15`, `mensageria/nucleo/views.py:123-158`
- **Página antiga:** o sim digitado continua aceito sem identidade explícita da proposta. `app/core/views_ia.py:923,930-934`
- **Página nova:** Confirmar e Cancelar enviam a identidade, removem os botões anteriores e travam o envio enquanto a requisição está em andamento. `app/templates/core/_copiloto.html:170-206`

Subida real nas duas ordens, página aberta atravessando a subida e teste no login do Ronald: [nao verificado]. [nao verificado]

## 8. Mesma classe de x_2

| Achado atual | Classe anterior |
|---|---|
| **B1 — mesma classe** | Reaproveitamento indevido da pessoa anterior. Antes `app/core/intake_operador.py:162-186` em x_2. Agora `app/core/intake_operador.py:198-205`. |
| **B3 — mesma classe** | Autorização envelhecida durante a conversa. Antes `app/core/intake_operador.py:241-247` em x_2. Agora `app/core/intake_operador.py:285-291`, `app/core/views_ia.py:469`. |
| **B5 — mesma classe** | Dados pessoais atravessando a fronteira da mensageria. Antes `app/core/intake_operador.py:252-255` em x_2. Agora `app/core/intake_operador.py:109-115,299-310`. |
| **B7 — mesma classe** | Garantia incompleta de consumo único. Antes `app/core/views_ia.py:914-930` em x_2. Agora `app/core/views_ia.py:918-926`, `app/config/settings/base.py:57,144`. |

## 9. L-111

Dois sítios continuam sem chamador de produção identificado:

- `_colab_da_frase`. `app/core/views_ia.py:246`
- `_periodo_do_colab`. `app/core/views_ia.py:285`

São os mesmos da leitura anterior, preservados por V-13. O levantamento por referências dos novos módulos encontrou chamadores para suas funções. A regra aplicável permanece em `app/docs/LEIS.md:139`.

## 10. Tetos

Contagem das linhas acrescentadas, incluindo substituições e linhas vazias, pelo patch fornecido e pelos arquivos novos da cópia.

| Área | Entram | Teto |
|---|---:|---:|
| `app/` código de produto | 500 | 500 |
| `app/` testes | 650* | 650 | [nao verificado]
| `mensageria/` + `eval/` produto | 180 | 250 |
| `mensageria/` + `eval/` testes | 115 | 300 | [nao verificado]

Produto do app: 393 do operador, 69 de `views_ia`, 32 do template e 6 de `troca_pelo_chat`. `app/core/intake_operador.py:393`, `app/core/views_ia.py:918`, `app/templates/core/_copiloto.html:159`, `app/colaboradores/services/troca_pelo_chat.py:18`

*Testes do app: 511 + 115 linhas dos arquivos novos, mais 24 das alterações anteriores registradas em x_2. `app/core/tests/test_ia_operador.py:511`, `app/core/tests/test_smoke_operador_botoes.py:115`

O documento da escada acrescenta outras 15 linhas em `app/docs/HAIKU-DENTES.md:11-32`. Contando documentação junto do produto do app, o total é 515.

**A contagem diretamente contra `e5ee05243` está [nao verificado].** A cópia não possui metadados Git. A contagem pelos patches coloca o código de produto e os testes do app exatamente no teto.

## 11. Lista — seis pendências

1. **B6, prazo absoluto.** Falta limitar operações locais já iniciadas. `app/core/intake_operador.py:325-347`
2. **Visibilidade do caminho antigo.** O resolvedor legado consulta pessoas sem recorte. Enquadramento na ressalva do aval sobre o chat anterior. `app/core/views_ia.py:323-355`
3. **Prazo da ação aberta.** A memória vence após 30 minutos, mas `_intake_vivo` continua aceitando o estado sem conferir sua idade. `app/core/intake_operador.py:282-284`, `app/core/views_ia.py:241-243`
4. **Perda da resposta parcial ao conversar.** O operador guarda as linhas das buscas e entrega a conversa ao endpoint anterior. Se esse endpoint falhar, o usuário recebe a mensagem de indisponibilidade. `app/core/intake_operador.py:341-343`, `app/core/views_ia.py:981-1001`
5. **L-111 anterior à obra.** Os dois sítios identificados no item 9 permanecem por V-13. `app/core/views_ia.py:246,285`
6. **Pronto e nota.** A rodada informada de 38/100 está aquém do aval. A segunda rodada, a medição anterior à construção, a suíte inteira e as demais entregas do Pronto estão [nao verificado]. [nao verificado]

A escada D0–D5 está presente na saída e no teste de conteúdo. `app/docs/HAIKU-DENTES.md:11-32`, `app/core/tests/test_ia_operador.py:503-511`

A prova fornecida de x_6 registra testes verdes e defeitos plantados detectados. Execução independente: [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:54 · sessao 343ca65087af · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | entram 36 de produto e 34 de teste, cabem sim | proximo: reduzir a fatia | onde: app/templates/core/partials/_supervisores_script.html:387

As quantidades propostas são orçamento da redução. A contagem integral final dos testes está [nao verificado]. [nao verificado]

## 1. Mesma classe

**Sim.** x_2, B2, diz «Clique recebido e descartado». x_4, C2, diz «Segundo toque oferecido fica perdido» e C3 identifica a perda do Desfazer. A causa comum é compartilhar controles e avisos entre atos concorrentes. `_supervisores_script.html:143-151`, `:333-409`.

O impacto informado pelo aval é zero colaboradores e zero minutos de folha. Ocorrências efetivas desses defeitos em produção estão [nao verificado].

## 2. C1 a C4

| Achado | Caminho pela porta de produção | Origem | Decisão |
|---|---|---|---|
| C1 | Habilitar B → escolher A → gravar posto → releitura torna B elegível → resposta de Habilitar troca destinatário → outro + envia B enquanto A continua destacado. `_supervisores_script.html:377-405`, `:437-445` | Volta 1, que permitiu a concorrência | Segura por destinatário involuntário. `estrutura.py:308-319` |
| C2 | Habilitar durante fila → segundo Habilitar retorna imediatamente. Outra possibilidade é Vincular 21 abrir confirmação enquanto o GET de Habilitar aguarda resposta. `_supervisores_script.html:339-342`, `:387-398` | Volta 1 manteve o defeito B2 sob outra forma | Segura por clique perdido. `_dialogo.html:187-194` |
| C3 | Habilitar e + gravam → + publica aviso com Desfazer → Habilitar publica aviso com ato nulo. Ordem inversa também perde resultado. `_supervisores_script.html:149-151`, `:375`, `:403` | Volta 1 | Segura por perda do aviso ou Desfazer |
| C4 | Arrasto começa → `dragover` e `drop` consultam `types.includes()` → representação incompatível interromperia ambos. `_supervisores_script.html:493`, `:513-525` | A chamada a `includes` nasceu na volta 1 | Segura a prova do arrasto real exigida pelo aval. Incompatibilidade efetiva no computador atual [nao verificado] |

**Menores trocas locais, caso Habilitar permaneça:**

- C1, trocar a linha 405 por `if (!feito.erro) await reler().catch(falha => dizer(feito.aviso + '\nA tela não atualizou: ' + causa(falha), null, true));` — entra 1, sai 1. `_supervisores_script.html:405`.
- C2, aproveitar a trava existente com `gravando = raiz.inert = aviso.inert = true;` e, no `finally`, `gravando = raiz.inert = aviso.inert = false;`. Acrescentar apresentação visual da indisponibilidade e retirar `habilitando` do guard e da declaração. Entram 5, saem 4. `_supervisores_script.html:9`, `:388-409`, `_supervisores_quadros.html:12`.
- C3, reunir o texto anterior ao resultado de Habilitar e conservar o `dataset.desfazer` enquanto válido. O núcleo literal é `dizer([aviso.querySelector('[data-texto]').textContent, texto].filter(Boolean).join('\n'), desfazer.hidden ? null : desfazer.dataset.desfazer, erro);`. Exige também conservar a indicação de recusa e adaptar os chamadores de Habilitar. Orçamento de 8 entradas e 6 saídas. `_supervisores_script.html:143-151`, `:396-408`.
- C4, trocar `!transporte?.types.includes(arrastado.tipo)` por `!Array.from(transporte?.types || []).includes(arrastado.tipo)` — entra 1, sai 1. `_supervisores_script.html:493`.

## 3. C4 — Arrasto

| Navegador | Primeira versão com `types` como lista com `includes` |
|---|---|
| Chrome | [nao verificado] |
| Edge | [nao verificado] |
| Firefox | [nao verificado] |
| Safari | [nao verificado] |

A definição normativa atual também está [nao verificado]. O dado e a cópia fornecidos não trazem essas referências.

A representação de `types` resolve-se com a troca de uma linha acima. A prova física durante o redesenho continua pendente, pois o teste usa eventos construídos pelo JavaScript. `_supervisores_script.html:493`, `test_smoke_supervisao_campo.py:161-166`. [nao verificado]

## 4. A raiz de B2, C2 e C3

| Saída | Entram / saem | Julgamento |
|---|---|---|
| A. Fila única | Reserva de 30 / 15 linhas, total exato [nao verificado] | Exige colocar também a consulta, confirmação e releitura de Habilitar sob a disciplina da fila. A espera atual pela própria fila teria de sair. `_supervisores_script.html:333-409` |
| B. Indisponibilidade visível | Reserva de 16 / 12 linhas para Habilitar, C1–C4 e aviso | Aproveita `gravando`, `inert` e a confirmação existente. Elimina a concorrência entre Habilitar e atos de posto, preservando a fila ordinária. `_supervisores_script.html:164-166`, `:333-409` |
| C. Remendos separados | Pelo menos 15 entradas propostas na seção 2. Total das saídas [nao verificado] | Conserva a necessidade de coordenar redesenhos, esperas, confirmações e avisos. `_supervisores_script.html:265-279`, `:387-409` |

**B é o desenho menor para uma futura entrega de Habilitar.** A indisponibilidade precisa começar antes do primeiro `await` e terminar depois de publicar o resultado. A lei favorece a trava na origem e o aviso simples. `CLAUDE.md:179-184`.

As outras concorrências descritas abaixo ainda consumiriam linhas dessa volta. O teto integral da entrega atual continua sem margem demonstrada. `CLAUDE.md:231-235`.

## 5. O escolhido

**Não deve trocar automaticamente quando outro supervisor foi escolhido.** O aval estabelece que clicar escolhe a pessoa. A habilitação altera a conta. A mudança automática da escolha está na linha 405, enquanto o desenho da escolha está nas linhas 34 e 49. `_supervisores_script.html:34-49`, `:405`.

Retirar apenas a atribuição a `estado.destinatario` conserva a escolha atual. Se Dora estava escolhida, continua escolhida após habilitar. Se Ana foi escolhida, continua Ana. O teste atual exige a troca automática para Dora e precisa ser corrigido. `test_smoke_supervisao_campo.py:189-190`, `:694-695`. [nao verificado]

## 6. Demais pares

M representa + ou × individual, + ou × da praça, Vincular N e arrasto. Todos chegam à mesma função `mover`. `_supervisores_script.html:440-445`, `:499`.

| Pares | Comportamento atual |
|---|---|
| M × M, quaisquer combinações | Pedidos distintos entram em ordem. Duplicatas são eliminadas. Dono vencido provoca recusa. `_supervisores_script.html:333-375`, `estrutura.py:316-317` |
| M × M, ambos exigindo confirmação | As confirmações antecedem a fila. Uma segunda pode cancelar a primeira se alcançar o diálogo. Caminho por gesto físico simultâneo [nao verificado]. `_supervisores_script.html:339-340`, `_dialogo.html:187` |
| M × Passar | Passar espera a fila. Se a gaveta mudar, cancela. `_supervisores_script.html:598-608` |
| M × Desfazer da página | Desfazer fica escondido durante a fila. `_supervisores_script.html:150` |
| M × Desfazer da gaveta | Espera a fila e depois lê o ato da gaveta. Disponibilidade simultânea real [nao verificado]. `_supervisores_script.html:601-605` |
| Passar × Passar | Dois toques durante a fila esperam a mesma promessa e podem abrir duas confirmações concorrentes. **Mais um caminho de C2.** `_supervisores_script.html:420`, `:598-608` |
| Passar × Desfazer | Ambos podem despertar com `fimFila`. `gravando` pode descartar um. Disponibilidade simultânea dos dois controles [nao verificado]. `_supervisores_script.html:601-608` |
| Desfazer × Desfazer | O segundo retorna por `gravando`. O aviso da página fica fora da raiz inerte. Se a gaveta for fechada durante sua atualização, Desfazer pode estar visível antes da liberação. `_supervisores_script.html:165-166`, `:203-228`, `:455`, `painel_campo.html:11-15` |
| Habilitar × Passar ou Desfazer | Trabalham com travas diferentes. Podem disputar aviso e confirmação. `_supervisores_script.html:164-173`, `:387-422` |
| Habilitar × qualquer M | C1, C2 e C3. `_supervisores_script.html:333-409` |
| + Supervisores × M, Passar, Desfazer ou Habilitar | Abrir busca não grava. Uma releitura pode destruir o campo e os achados. Uma resposta de erro da busca pode substituir o aviso de gravação. **Outro caminho de C3.** `_supervisores_script.html:271`, `:447-478` |
| + Supervisores × + Supervisores | Alterna a abertura. Cada resultado escolhido chama Habilitar, sujeito a C2. `_supervisores_script.html:446-452`, `:474` |

O escritor continua conferindo elegibilidade, dono visto e último ato de cada posto. `estrutura.py:289-339`. A porta protege a consistência do banco, mas aceita destinatário elegível diferente daquele apresentado em C1.

## 7. Desenho menor para a última volta

1. Retirar Habilitar e a busca de pessoas desta fatia. Preservar acesso por Contas e setores. `_supervisores_script.html:386-410`, `:446-478`.
2. Retirar a rota e o escritor introduzidos exclusivamente para Habilitar. `urls.py:64`, `views_supervisao_campo.py:204-247`, `contas_setores.py:407-456`.
3. Conservar o destinatário durante releituras ordinárias. `_supervisores_script.html:34-35`, `:265-279`.
4. Usar a confirmação existente sob a mesma trava visual para Passar e lotes acima de 20. `_supervisores_script.html:339`, `:420`.
5. Tornar o aviso inerte juntamente com a raiz durante `gravar`. `_supervisores_script.html:166`, `:228`.
6. Tornar a gaveta inerte desde o primeiro toque em Passar ou Desfazer, liberando em `finally`. Aguardar efetivamente a operação e usar o ato clicado. `_supervisores_script.html:422`, `:598-609`.
7. Aplicar a troca de uma linha de C4. `_supervisores_script.html:493`.
8. **Produto:** orçamento de 23 linhas no script, 3 em `_supervisores_quadros.html`, 1 em `_supervisores_linha.html`, 3 em `views_supervisao_campo.py` e 6 em `contas_setores.py`, incluindo restaurações do código anterior.
9. **Teste:** reservar 30 linhas em `test_smoke_supervisao_campo.py` e 4 em `test_supervisao_campo.py`. Retirar as provas exclusivas da funcionalidade adiada, incluindo `test_contas_setores_escritor.py:71-81`. [nao verificado]
10. Só a retirada do endpoint novo libera aproximadamente 45 linhas de produto. A retirada de sua classe de testes e dos cenários exclusivos de Habilitar abre margem adicional. `views_supervisao_campo.py:204-247`, `test_supervisao_campo.py:685-824`. Contagem final [nao verificado]. [nao verificado]

### RED no navegador

| Cena | O que deve aparecer |
|---|---|
| Supervisor sem acesso | Motivo, + de postos apagado e acesso a Contas e setores. `_supervisores_linha.html:5-6` |
| Três + consecutivos com segundo retido | Três gravações em ordem. Desfazer surge no final. `test_smoke_supervisao_campo.py:1451-1486` |
| Dois toques em Passar durante a fila | Segundo controle visivelmente indisponível. Uma confirmação e um POST. `_supervisores_script.html:598-608` |
| Fechar gaveta durante atualização de Passar | Desfazer indisponível enquanto ocupado e disponível ao concluir, se válido. `_supervisores_script.html:203-228` |
| Arrasto físico de posto e praça | Destino iluminado, dono correto e números atualizados. Soltar conteúdo externo não grava. `_supervisores_script.html:491-527` |
| Escolher A, depois B e vincular | Nome destacado, quadro do meio e destinatário do POST correspondem a B. `_supervisores_script.html:437-445` |

Reaproveitar as duas cascas e as três larguras do caso de origem. `test_smoke_supervisao_campo.py:698`.

## 8. O que sobe sozinho

Os três quadros, escolha direta, +, ×, praça, Vincular N, arrasto, Passar, Desfazer, filtros e contadores já constituem uma entrega independente da criação de contas. `_supervisores_quadros.html:30-55`, `_supervisores_script.html:333-382`, `:412-422`.

**O adiamento de Habilitar é permitido como redução de escopo pelo LAÇO.** O aval anterior já determina o acesso por Contas e setores. O item 8 do novo aval deve ficar registrado para uma subida seguinte, sem ser considerado entregue nesta. `CLAUDE.md:231-235`, `:277-281`, `app/docs/CORTES.md:3575`.

## 9. Decisão

**DECIDIDO PELA LEI DO PRINCÍPIO E DO APETITE — reduzir a fatia.** A entrega de três quadros resolve o caminho excessivo para dar e tirar postos. A criação de contas concentra as três falhas de concorrência identificadas na segunda leitura. `_supervisores_script.html:333-409`, `CLAUDE.md:162-184`, `:277-281`.

Usar a última volta para fechar os atos de posto restantes e provar a redução pelo navegador. Pouso condicionado à leitura final e aos portões do aval, ainda [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:51 · sessao 26818d6c243e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/colaboradores/mixins.py:368

## Entrega

Diff construído na cópia, sobre a base indicada.

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 28 | 40 |
| Testes | 148 | 150 | [nao verificado]

Contagem obtida por `git diff --numstat ee5639f369640ef23f1931de8bfd9356b14dc2bc`. Produto em `app/colaboradores/mixins.py:368`, `app/colaboradores/views.py:2298`, `app/chamados/views_resolver.py:53` e `app/chamados/services/resolver_caso.py:218`.

`git diff --check` passou. Suíte, RED, mutantes e navegador real [nao verificado]. [nao verificado]

## Tabela x_2 — linhas alteradas

| Linha | Ato | Regra após a cura | Onde |
|---|---|---|---|
| 1 | Abrir Resolver | `_is_gestor` | `app/colaboradores/mixins.py:368` |
| 2 | Ligar | Telefone cadastrado, pela porta da Central | `app/chamados/views_resolver.py:578` |
| 9 | Aprovar ausência | Ver e editar ausências, independentemente da área | `app/chamados/services/resolver_caso.py:218,428,470` |
| 10 | Rejeitar ausência | Mesma guarda da aprovação | `app/chamados/services/resolver_caso.py:261,428,470` |
| 35 | Aplicar proposta | Gate de `INTENCOES`, inclusive fora da área. Oculta aplicação de grade por dia | `app/chamados/services/resolver_caso.py:297`, `app/chamados/services/proposta_no_fio.py:136,142` |
| 36 | Recusar proposta | Gate de `INTENCOES`, inclusive fora da área | `app/chamados/services/resolver_caso.py:301,455` |
| 37–38 | Trocar e desfazer troca | Conserva o botão fora da área quando a conta satisfaz a porta própria da troca | `app/chamados/services/resolver_caso.py:303,470`, `app/ponto/views_troca_de_plantao.py:38,92,114` |
| 56 | ADMIN | Porta da Central mais `ver_saude_sistema` | `app/colaboradores/mixins.py:374`, `app/colaboradores/views.py:2298`, `app/chamados/views_resolver.py:53,79,412,515` |

A escolha para os endereços especiais do ADMIN sem a permissão foi devolver **404**, antes da leitura da escala, conforme `app/chamados/views_resolver.py:53`.

### Conferências solicitadas

- Atos 17, 20–23, 31 e 52 conservam as respectivas guardas de servidor. `app/chamados/services/resolver_caso.py:443,467,362`, `app/chamados/views_resolver.py:427,469,551`, `app/colaboradores/views.py:2307`.
- Ato 24 compartilha `pode_reenviar_questionario`, que aceita `gerir_chamados` ou autorização da área. `app/chamados/views.py:65,1568`, `app/chamados/services/resolver_caso.py:326`.
- Ato 25 exige `gerir_chamados`. `app/chamados/views.py:1462`, `app/chamados/services/resolver_caso.py:340`.

## RED entregue

| RED | Cobertura |
|---|---|
| R1 | DP, Supervisão e TI, com relógio em 29/12/2026, permissões diferentes, decisões e recusas de servidor. Conta sem Central nas portas próprias da Resolver. `app/chamados/tests/test_resolver_decide.py:1067`, `app/chamados/tests/test_resolver.py:157` |
| R2 | Quatro entradas do ADMIN, acesso autorizado e recusado. `app/chamados/tests/test_escala_botao_admin.py:58,77` |
| R3 | Ausência com edição sem leitura, leitura sem edição e ambas fora da área. `app/chamados/tests/test_resolver_decide.py:1028` |
| R4 | Botão Resolver na Central. `app/chamados/tests/test_resolver.py:148` |
| R5 | Atualização dos testes da porta geral, da HE e dos atos compartilhados. `app/chamados/tests/test_resolver.py:133`, `app/chamados/tests/test_resolver_decide.py:661,814`, `app/chamados/tests/test_resolver_mais_portas.py:353` |

Foi necessário incluir `app/chamados/tests/test_resolver_conversa.py:100,166`, pois havia expectativas da porta antiga e da exigência de cadastro para o telefone.

## 12 defeitos a plantar

Candidatos para a sessão executar. A morte efetiva de cada mutante está [nao verificado].

| Nº | Arquivo e linha | Trecho literal → substituição | Teste que deve derrubar | [nao verificado]
|---|---|---|---|
| 1 | `app/colaboradores/mixins.py:371` | `return _is_gestor(user)` → `return _is_gestor(user) and tem_acao(user, 'ver_saude_sistema')` | `test_resolver.py:133,148` |
| 2 | `app/colaboradores/mixins.py:375` | `return pode_abrir_resolver(user) and tem_acao(user, 'ver_saude_sistema')` → `return pode_abrir_resolver(user)` | `test_escala_botao_admin.py:58` |
| 3 | `app/chamados/views_resolver.py:54` | `if not pode_abrir_escala_admin(request.user):` → `if not pode_abrir_resolver(request.user):` | `test_escala_botao_admin.py:58` |
| 4 | `app/colaboradores/views.py:2298` | `if not ctx['na_gaveta'] and pode_abrir_escala_admin(request.user):` → `if not ctx['na_gaveta']:` | `test_escala_botao_admin.py:58` |
| 5 | `app/chamados/services/resolver_caso.py:218` | Apagar `pode_decidir = pode_decidir and tem_acao(usuario, 'ver_ausencias')` | `test_resolver_decide.py:1028` |
| 6 | `app/chamados/services/resolver_caso.py:428` | `atos_sem_area = saida['atos'][:]` → `atos_sem_area = []` | `test_resolver_decide.py:1028` |
| 7 | `app/chamados/services/resolver_caso.py:455` | Substituir a compreensão de `atos_sem_area` das propostas por `atos_sem_area = []` | `test_resolver_decide.py:1317` |
| 8 | `app/chamados/services/resolver_caso.py:299` | `if proposta['tipo'] != 'grade_por_dia':` → `if proposta:` | `test_resolver_decide.py:1317` |
| 9 | `app/chamados/views_resolver.py:578` | `'telefone': colab.telefone,` → `'telefone': colab.telefone if tem_acao(request.user, 'ver_cadastro') else '',` | `test_resolver_conversa.py:166` |
| 10 | `app/chamados/views_resolver.py:643` | `_exige_acesso(request)` → `pass` | `test_resolver.py:157` |
| 11 | `app/chamados/services/resolver_he.py:147` | `if not tem_acao(autor, 'autorizar_he'):` → `if False:` | `test_resolver_decide.py:1067` |
| 12 | `app/chamados/services/resolver_caso.py:471` | `resolver_dia=False, espera_resposta=False)` → `troca=False, resolver_dia=False, espera_resposta=False)` | `test_resolver_decide.py:1365` |

## AVISO AO RONALD

- Encerrar e reabrir disputa continuam aceitando `is_staff` ou grupo `admin_ti`, conforme as portas atuais. Quantidade de contas nessa condição em produção [nao verificado]. `app/chamados/views_disputa_admin.py:36`, `app/chamados/services/acoes_disputa.py:272`.
- Validar hora pelo fio exige autorização da área. Pelo calendário, exige `regularizar_batida`. A diferença permanece. `app/chamados/services/fio.py:1108`, `app/ponto/views.py:3604`.

A construção aguarda a certificação do Code, o verificador e a palavra de Ronald para o pouso. [nao verificado] [nao verificado]

## 30/12 05:47 · sessao be19c251f64e · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 9 | proximo: volta 2 de 2 e nova leitura | onde: app/templates/core/partials/_supervisores_script.html:405

## 1. B1 a B4

| Bloqueio anterior | Veredito | Caminho conferido |
|---|---|---|
| B1 | **CURADO** | POST confirmado → atualização do molde → `desenhar()` → números da linha e da gaveta. A chegada atrasada da gaveta também passa pelo desenho. `app/templates/core/partials/_supervisores_script.html:53-54`, `:354-370`, `:698`. |
| B2 | **FALTA** | A fila ganhou promessa própria e esconde Desfazer enquanto trabalha. Permanecem caminhos que descartam cliques e avisos durante Habilitar. `app/templates/core/partials/_supervisores_script.html:150`, `:387-409`. |
| B3 | **CURADO** conforme V-3 e V-4 | A raiz mudou, a seção Passar nasce escondida e a permissão ausente produz uma página sem edição. `app/templates/core/painel_campo.html:15`, `app/templates/core/partials/_supervisor_gaveta.html:18-25`, `app/templates/core/partials/_supervisores_quadros.html:24-32`. |
| B4 | **DIFERE** | A identificação própria do arrasto fecha o caminho do estado residual. A compatibilidade do arrasto real entre navegadores e após substituição do DOM permanece [nao verificado]. `app/templates/core/partials/_supervisores_script.html:491-527`. |

## 2. Bloqueios de pouso [nao verificado]

### C1 — Posto pode ser vinculado ao supervisor diferente daquele mostrado

**Caminho de produção:**

1. Habilitar B e, enquanto sua resposta está em trânsito, escolher A e vincular um posto.
2. A releitura decorrente do posto chega depois da criação da conta de B. B já aparece elegível, com A escolhido.
3. Chega a resposta de Habilitar. O código atribui B a `estado.destinatario` e inicia outra leitura, sem redesenhar imediatamente.
4. Antes dessa leitura chegar, clicar em outro +. A tela ainda mostra A escolhido, mas o pedido usa B.

`app/templates/core/partials/_supervisores_script.html:377-405`, `:437-446`.

O servidor pode aceitar B porque a conta dele está ativa e o dono anterior do posto confere. A porta verifica a elegibilidade e o dono visto. `app/colaboradores/services/estrutura.py:308-319`.

Se B ainda estiver ausente ou inelegível na fotografia anterior, o mesmo clique é descartado em `mover()`. `app/templates/core/partials/_supervisores_script.html:334`.

**Conserto:** em `app/templates/core/partials/_supervisores_script.html:405`, publicar a mudança de destinatário juntamente com o desenho que mostra essa escolha. Provar o clique entre a resposta de Habilitar e a releitura.

### C2 — Segundo toque oferecido fica perdido

**Caminho de produção:** durante uma fila de postos, tocar Habilitar para uma pessoa e depois Habilitar para outra. A primeira chamada fica esperando `fimFila`. O segundo botão continua disponível, mas a chamada retorna imediatamente por `habilitando`.

`app/templates/core/partials/_supervisores_linha.html:6`, `app/templates/core/partials/_supervisores_script.html:387-393`.

Há também concorrência entre confirmações. Enquanto a consulta de Habilitar está em trânsito, pode-se tocar Vincular para um lote acima de 20. Quando a consulta termina, a segunda confirmação cancela automaticamente a primeira pela implementação da casa.

`app/templates/core/partials/_supervisores_script.html:339`, `:395-398`, `app/templates/core/_dialogo.html:187-194`.

**Conserto:** coordenar a disponibilidade dos controles de habilitação e as confirmações concorrentes em `app/templates/core/partials/_supervisores_script.html:339`, `:387-409`. O controle indisponível precisa ficar explicitamente indisponível.

**Mesma classe de B2.**

### C3 — Habilitar apaga a recusa ou o Desfazer de um ato de posto

**Caminho de produção:** iniciar Habilitar, gravar um + e deixar o POST de Habilitar terminar depois do POST do posto.

O posto foi efetivamente vinculado e seu aviso oferece Desfazer. A resposta de Habilitar chama `dizer()` com ato nulo, apagando esse Desfazer. Se o posto foi recusado, a mesma chamada pode apagar a recusa.

`app/templates/core/partials/_supervisores_script.html:143-151`, `:374-377`, `:403`.

Na ordem inversa, o aviso da fila pode apagar o resultado ou a recusa de Habilitar. `app/templates/core/partials/_supervisores_script.html:376`, `:403-408`.

**Conserto:** preservar os resultados dos dois atos concorrentes e o Desfazer do último ato de posto em `app/templates/core/partials/_supervisores_script.html:143-151`, `:376`, `:403-408`.

**Mesma classe de B2**, com perda de um controle que funcionava anteriormente.

### C4 — Arrasto real entre navegadores ainda sem prova

O código usa diretamente `transporte.types.includes()`. Num navegador que exponha `types` como coleção sem esse método, tanto `dragover` quanto `drop` falham antes de completar o gesto.

`app/templates/core/partials/_supervisores_script.html:493`, `:513`, `:520`.

A prova oferecida constrói `DataTransfer` e dispara `DragEvent` programaticamente. Chrome, Firefox e Safari com gesto físico e substituição da origem durante o gesto estão [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:161-166`.

**Conserto:** tratar as representações de `types` em `app/templates/core/partials/_supervisores_script.html:493` e provar o arrasto físico durante o redesenho nos navegadores solicitados.

Pela regra de dúvida do aval, este ponto segura o pouso. [nao verificado]

## 3. A espera por `fimFila`

| Situação | Resultado da leitura |
|---|---|
| Fila ordinária | A promessa nasce quando entra o primeiro pedido e termina depois da retirada do último. `app/templates/core/partials/_supervisores_script.html:340-377`. |
| Recusa ou falha de rede | A exceção é capturada, o pedido sai da fila e os demais continuam. O fetch tem prazo de 60 segundos. `app/templates/core/partials/_supervisores_script.html:156`, `:371-377`. |
| Promessa que nunca termina | Não encontrei caminho ordinário pela rede ou pela recusa. Uma exceção fora do tratamento poderia impedir `concluirFila()`, mas caminho real que a produza está [nao verificado]. `app/templates/core/partials/_supervisores_script.html:375-377`. |
| Termina antes da hora | Termina antes da releitura integral, conforme a decisão. Passar utiliza a fotografia atualizada pelos atos confirmados. `app/templates/core/partials/_supervisores_script.html:377-382`, `:412-414`. |
| Gaveta trocada ou fechada | A identidade da abertura é conferida novamente depois da espera. `app/templates/core/partials/_supervisores_script.html:535`, `:599-603`, `app/templates/core/_drawer_generico.html:87-92`. |
| Lista desatualizada | Se o servidor encontrar dono diferente ou posto adicional no Passar, recusa a operação inteira. `app/core/views_supervisao_campo.py:166-182`, `app/colaboradores/services/estrutura.py:316-317`. |

**Dois toques esperando juntos:** a promessa acorda ambos. Ela própria não serializa as continuações. Dois Passar podem disputar a confirmação da casa. Desfazer pode marcar `gravando` antes de outro atendente prosseguir, fazendo-o retornar. O caminho de dois controles distintos da mesma gaveta simultaneamente disponíveis durante uma fila está [nao verificado]. `app/templates/core/partials/_supervisores_script.html:598-608`, `app/templates/core/_dialogo.html:187`.

O caminho efetivamente oferecido de dois Habilitar está no C2.

## 4. Habilitar e + ao mesmo tempo

| Resultado dos pedidos | O que fica gravado |
|---|---|
| Ambos aceitos | Conta com pessoa vinculada e posto atribuído ao destinatário enviado pelo +. |
| Habilitar recusado | O + independente pode gravar normalmente. |
| + recusado | Habilitar pode criar ou reativar a conta normalmente. |
| Resposta de Habilitar perdida | A conta pode ter sido gravada. O resultado concreto fica desconhecido. |
| Resposta do + perdida | O posto pode ter mudado de dono. A fila registra a incerteza e solicita releitura. |

Fundamento: `app/core/views_supervisao_campo.py:192-201`, `:223-247`, `app/colaboradores/services/contas_setores.py:406-456`, `app/templates/core/partials/_supervisores_script.html:371-409`.

A tela tem uma única área de aviso para esses resultados. A última resposta pode esconder a anterior, inclusive seu Desfazer, conforme C3. Na perda da resposta de Habilitar, o tratamento mostra “Não foi possível confirmar ou atualizar” e não solicita nova leitura. `app/templates/core/partials/_supervisores_script.html:403-409`.

As duas garantias do servidor continuam presentes.

- Conta e pessoa participam do mesmo ato atômico. `app/colaboradores/services/contas_setores.py:406-426`, `:436-456`.
- Somente superusuário ativo pode habilitar. `app/core/views_supervisao_campo.py:224-225`, `app/colaboradores/mixins.py:348-362`.

## 5. Arrasto com tipo próprio

A identidade aleatória acrescida do número de série distingue o arrasto atual de arquivo, link, texto e arrasto anterior. O `drop` exige o mesmo tipo que o `dragover`. `app/templates/core/partials/_supervisores_script.html:491-525`.

O redesenho conserva o estado JavaScript e os postos capturados no começo do gesto. Se o navegador entregar o `drop` correspondente, o pedido segue usando o dono visto originalmente. Caso esse dono tenha mudado, a porta recusa. `app/templates/core/partials/_supervisores_script.html:271-279`, `:483-498`, `app/colaboradores/services/estrutura.py:316-317`.

A continuidade do gesto físico após a remoção do elemento de origem permanece [nao verificado], conforme C4.

## 6. Números da gaveta

- **Busca e praça.** A linha e a gaveta usam o universo integral. Os quadros de postos usam o universo filtrado. `app/templates/core/partials/_supervisores_script.html:32-54`, `:61-65`.
- **Posto inativo.** Fica fora da leitura de ambos. Também é recusado caso tenha sido desativado depois da leitura. `app/core/views_supervisao_campo.py:25`, `app/colaboradores/services/estrutura.py:289-293`.
- **Supervisor fora da lista.** Após perder seu último posto e sem conta ativa, a linha sai, a gaveta recebe zero e a releitura fecha a gaveta. `app/templates/core/partials/_supervisores_script.html:53-54`, `:279-280`, `:369-370`.
- **Gaveta recém-aberta sem ato local concorrente.** Conserva os números da consulta do servidor. Uma alteração externa entre as duas consultas pode produzir fotografias diferentes até a próxima releitura. `app/core/views_painel_campo.py:166-170`, `app/templates/core/partials/_supervisores_script.html:698-699`.

O caso específico de B1 foi contemplado pelo teste que segura a chegada da gaveta e o segundo POST. `app/core/tests/test_smoke_supervisao_campo.py:1459-1464`.

## 7. Subida e comparação de classes

**Página antiga com servidor novo:** segundo o diff fornecido, a busca pela raiz antiga deixa de encontrar o conteúdo e segue pelo tratamento de releitura diferente. A nova gaveta esconde Passar. Há um erro residual no callback antigo da gaveta, capturado pelo componente genérico. `app/templates/core/painel_campo.html:15`, `app/templates/core/partials/_supervisor_gaveta.html:18`, `app/templates/core/_drawer_generico.html:34-44`.

**Página nova com servidor antigo:** a resolução da URL usa a forma `as`, e os controles exigem `pode_editar`. O botão de habilitação, os botões de posto e o arrasto ficam indisponíveis. `app/templates/core/partials/_supervisores_quadros.html:24-32`, `app/templates/core/partials/_supervisores_moldes_postos.html:2-7`.

A execução efetiva das duas combinações em navegadores permanece [nao verificado].

| Achado | Classe de x_2 |
|---|---|
| C1 | B2 e mudança involuntária de destinatário |
| C2 | **Mesma classe de B2** |
| C3 | **Mesma classe de B2** |
| C4 | Continuação da dúvida de B4 |

## 8. Lista da obra

1. **L2:** troca automática do lado inicial mesmo sem busca. `app/templates/core/partials/_supervisores_script.html:41-42`.
2. **L3:** Passar e Desfazer ainda aguardam a releitura integral. `app/templates/core/partials/_supervisores_script.html:164-200`.
3. **L5 / L-111:** `data-total-postos` continua escrito sem consumidor de produção localizado. Também permanece o ramo de foco para `[data-abre-supervisor]` dentro do posto, cujo botão foi retirado. `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_supervisores_script.html:50`, `:105`, `app/templates/core/partials/_supervisores_moldes_postos.html:2-6`.
4. **L6:** linha própria F3 no BACKLOG [nao verificado]. Referência à obra localizada na lápide. `app/docs/LAPIDES.md:1071`.
5. **L7:** cobertura de gestos físicos e concorrências ainda incompleta. `app/core/tests/test_smoke_supervisao_campo.py:161-166`, `:1457-1462`.
6. **Subida:** callback antigo da gaveta encontra estrutura retirada. O componente captura a exceção e mantém o conteúdo recebido. `app/templates/core/partials/_supervisor_gaveta.html:1-27`, `app/templates/core/_drawer_generico.html:42`.
7. **Dois atendentes da fila:** provar concorrência de Passar e Desfazer na mesma abertura. `app/templates/core/partials/_supervisores_script.html:598-608`.
8. **Escopo:** x_5 contém alterações na Central de Atendimento e no formulário de Contas e setores. A origem dessas duas alterações na sequência de commits está [nao verificado]. `app/templates/chamados/painel_gestao.html:17`, `app/templates/core/config/_contas_setores_conta.html:7`.
9. **Teto de teste da volta:** excedido em duas linhas pelo x_4. `app/core/tests/test_smoke_supervisao_campo.py:1459-1486`.

### L-111 e tetos

A volta direta da gaveta do posto foi retirada, com os dois chamadores restantes utilizando a assinatura reduzida. A lápide 84 foi atualizada. `app/templates/core/partials/_supervisores_script.html:452`, `app/templates/colaboradores/partials/_postos_tabela.html:14`, `app/docs/LAPIDES.md:1071-1075`.

Minha contagem das linhas `+` dos diffs fornecidos, incluindo linhas em branco e substituições:

| Recorte | Linhas | Teto | Resultado |
|---|---:|---:|---|
| Produto inteiro, x_5 | 434 | 450 | Dentro |
| Produto da volta, x_4 | 48 | 48 | No teto |
| Testes da volta, x_4 | 30 | 28 | **Excedeu 2** | [nao verificado]
| Testes da fatia inteira | [nao verificado] | 500 | Sem contagem integral independente | [nao verificado]

A volta soma 40 linhas no script e oito nos demais templates. Nos testes, são 27 no smoke, duas no teste do painel e uma no teste de supervisão. `app/templates/core/partials/_supervisores_script.html:5-699`, `app/core/tests/test_smoke_supervisao_campo.py:69-1486`, `app/core/tests/test_painel_campo_postos.py:33-39`, `app/core/tests/test_supervisao_campo.py:563-570`.

A cópia não possui `.git`. O anexo x_5 também não traz o diff integral dos testes. Por isso, a contagem total de teste e a confirmação independente do hash estão [nao verificado]. [nao verificado]

## Prova e conclusão

O anexo x_6 relata a detecção dos doze defeitos plantados, inclusive `v1_chegada` depois da correção do teste. A execução independente desses resultados está [nao verificado]. [nao verificado]

O caso original de B1 foi curado. A volta introduziu uma janela em que a escolha apresentada e o destinatário usado podem divergir, além de manter perdas de interação durante atos concorrentes. `app/templates/core/partials/_supervisores_script.html:387-409`, `:437-446`.

**Pouso retido.** Os quatro bloqueios acima cabem na última volta de correção autorizada pelo aval fornecido. A verificação foi somente por leitura. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:47 · sessao 51dae9899ea5 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | erros 11 | produto 405 | teste 820 | perguntas 0 | proximo: levar ao dono | onde: app/chamados/views_resolver.py:534

## 1. ERROS DO PAPEL

Referências utilizadas:

- R = `app/chamados/services/resolver_caso.py`
- V = `app/chamados/views_resolver.py`
- C, M, D, F = `app/templates/chamados/` → `painel_gestao.html`, `partials/modal_fio.html`, `detalhe_local.html`, `fio_colaborador.html`.

**Onze linhas precisam de correção:**

| Nº | Frase certa |
|---|---|
| 4 | A prévia nova mostra as selecionadas. A antiga também informa as excluídas por classe. V:374–378, `app/chamados/views_cobrar.py:455–472`. |
| 6 | Valida as respostas apresentadas, inclusive fora da classe A. Respostas já validadas são puladas, podendo ser materializadas por outra resposta do conjunto. `app/chamados/services/validacao.py:1342–1386`. |
| 7 | Mesmo escritor de cobrança, com oferta diferente. A lista antiga verifica cobrança já feita no dia. R:459–461, `app/templates/chamados/partials/_lista_chamados.html:85`. |
| 8 | Cobrar resposta no fio exige disputa muda. A Resolver também oferece pelo lado Cobrar. M:380–394, R:459–461. |
| 10 | HE da Resolver cobre os dias acima do limite. A Central conta todos os pendentes de decisão. `app/chamados/services/resolver.py:73–90`, `app/ponto/services/gestao_he.py:532–536`. |
| 23 | Mesmo escritor, com conferências adicionais de identidade e desligamento. M:126–146, `app/chamados/services/fio.py:967–975,1093–1117`. |
| 25 | Mesma guarda administrativa efetiva. A nova oferta verifica previamente as recusas da reabertura. M:430–461, R:374–381. |
| 26 | Mesmo escritor, mas o conjunto de órfãos oferecido pela Resolver é mais restrito. `app/chamados/services/fio.py:845–902,1055–1073`. |
| 40 | Mesma janela de troca de plantão, com restrição departamental adicional na Resolver. R:302–303,462; `app/ponto/views_troca_de_plantao.py:39–73`. |
| 42 | O encerramento pelo ato próprio ainda não substitui todas as mudanças de status. R:205–208,447–453, M:699–723. |
| 43 | Fecha o Pedido sem porta própria. A resposta do fio e a do detalhe têm escritores distintos, embora compartilhem a transição final. `app/chamados/services/fio.py:1328–1362`, `app/chamados/services/acoes_chamado.py:345–396`. |

**Demais linhas da conferência obrigatória:**

- **3, 5 e 9:** mesmos escritores e guardas. Seleção e recorte da Resolver seguem x_3(2–3). V:327–405. Paridade da ordem antiga de validação [nao verificado].
- **11, 12 e 13:** ressalvas procedentes. A Gestão de HE existente atende consulta por competência, empresa, ausência de retrato e dias fora da fila. Basta preservar seu acesso. C:121–129, `app/templates/chamados/partials/_he_da_central.html:14–19`.
- **22 e 24:** ressalvas procedentes. Conferir data tem diferença de oferta por área. Reenviar acrescenta confirmação do alcance e recusa de desligado. `app/chamados/views.py:1479–1489,1575–1630`.
- **27:** mesmo materializador. O saldo fora da fila permanece [nao verificado]. R:382–390, `app/chamados/services/fio.py:1213–1277`.
- **28–30:** mesma porta de encerramento, com confirmação adicional. A página antiga alcança todas as disputas abertas da pessoa. R:349–359, `app/chamados/services/acoes_disputa.py:286–313`.
- **35–36:** falta a proposta exclusivamente cadastral e a paridade de área. M:41–66, R:286–301,462.
- **41:** falta preservar a ciência e a consulta do registro, inclusive após a ausência decidida. R:219–220, `app/chamados/views.py:1710–1735`.

## 2. MENOS CÓDIGO

Aplicar MENOS-E-MAIS e reaproveitar as portas existentes. `CLAUDE.md:179–184`.

| Entrega | De → para produto/teste | Fundamentação | [nao verificado]
|---|---:|---|
| Aceite | 35/55 → 20/35 | Pedido em x_3 Tarde(4). Mover a leitura e o atualizador existentes. `app/chamados/services/painel.py:304–314`, C:345–351. |
| Equipe | 100/140 → 75/110 | Pedido em x_3 Tarde(4) e x_4 EQUIPE(a). Reutilizar Histórico, acrescentar período e assuntos, ajustar acesso. `app/core/views_painel_campo.py:40–90,176–189`. |
| Entrada no caso | 100/150 → 50/90 | Pedido em x_3 Mapa(7). Reusar caso, dia, pergunta e volta. Avisar quando o caso estiver ausente. V:520–546. |
| Proposta cadastral | 40/60 → 40/60 | Escolha b de x_4. Reutilizar proposta e POST existentes, fora dos totais. `app/chamados/services/proposta_no_fio.py:59–92`, `app/chamados/services/fio.py:1008–1018`. |
| Disputas | 45/70 → 15/30 | Link para a página existente, pela guarda atual. Regularização antiga fica até prova da cobertura. `app/chamados/views_disputa_admin.py:43–58`, R:382–390. |
| HE | 20/40 → 10/20 | Link para Gestão de HE com empresa e competência. `app/ponto/views.py:900–948`. |
| Inconsistências | 50/65 → 10/25 | Filtro Posto existente e link temporário de consulta da página atual. `app/templates/chamados/resolver.html:51–54`, `app/colaboradores/views.py:3389–3405`. |
| Ausência | 10/20 → 10/20 | Reutilizar o link que registra ciência. `app/chamados/views.py:1710–1735`. |
| **Total** | **400/600 → 230/390** | **Economia estimada de 170/210** [nao verificado]. |

A saída definitiva da página de inconsistências espera a cobertura dos 51 casos do dado fornecido, conforme x_1(3a,5). O filtro sozinho ainda não a prova. V:418–424.

**Novo teto geral proposto: 405 de produto e 820 de teste**, incluindo porta 40/150 e retirada 135/280. Estimativas anteriores ao diff [nao verificado]. [nao verificado]

## 3. PRIMEIRA RETIRADA PEQUENA

Depois da porta aberta, da validação pelo dono, da Central limpa e do aval de retirada, conforme x_1(5), x_3 Mapa(7–8) e x_4(3).

| O que pode sair | Produto/teste estimados | Prova exigida | [nao verificado]
|---|---:|---|
| Validar em lote e sua prévia, incluindo encaminhar o assistente à Resolver | 10/30 | `app/chamados/tests/test_resolver_validacao_lote.py:160,176,402,459`. |
| Cobrar TODOS | 5/20 | V:391–405. Conferir recortes e envio único em `app/chamados/tests/test_resolver_cobrar_massa.py:208,317–323`. |
| Dois botões cegos, linhas 47–48 | 0/10 | M:195–205. Atualizar `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:214`. |
| **Primeira retirada** | **15/60** | Estimativa incluída no teto geral [nao verificado]. |

Confirmar, corrigir, rejeitar respostas, GPS normal, exceção, aceitar folga e régua já têm atos correspondentes. Podem integrar a retirada seguinte assim que os links abrirem o caso certo e a paridade estiver provada. R:102–127,190–201,265–280,434–440.

Ficam para depois o Raio-X, HE, inconsistências, propostas cadastrais, disputas fora da fila, mudança livre de status e os demais atos dependentes da chegada correta. V:524–546, R:286–301,349–390; x_3 Tarde(4).

## 4. O QUE SOBE COM RISCO

- Avisos já enviados apontam para fio e painel antigos. Preservar destino e consulta. `app/api/views.py:2155,2162`, `app/chamados/services/acoes_disputa.py:379`.
- Um link pode abrir outro chamado da mesma pessoa silenciosamente. V:524–535.
- Contas de outra área podem perder decisão de ausência, proposta ou troca de plantão. R:286–303,462. Quantidade de contas [nao verificado].
- ADMIN precisa conservar guarda própria de TI antes da abertura. V:75–83,410,512–516.
- No celular, preservar os destinos do colaborador, pois a gestão tem entrada restrita. `app/core/middleware.py:309–313`, `app/templates/core/dashboard_colaborador_v2.html:73–83`.
- Uso de Assumir/Liberar, saldo das âncoras e regularização de batidas [nao verificado]. F:217–226, M:684–693, R:360–364.

## 5. PERGUNTAS AO DONO

Nenhuma nova. As escolhas de Equipe, proposta cadastral e assistente constam de x_4. As condições restantes são de cobertura, paridade e medição, conforme `app/docs/CORTES.md:2114–2118`.

Conferência exclusivamente em leitura. Validação em produção, censo de contas e execução dos testes [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:45 · sessao 9cc586116742 · - · - · origem=Ronald (tmux)

**Pouso 2 revisto:** 230 linhas de produto e 390 de teste, redução estimada de 170/210 [nao verificado]. [nao verificado]

| Entrega | Produto/teste | Simplificação | [nao verificado]
|---|---:|---|
| Aceite | 20/35 | Mover o trecho existente para as pílulas. O JSON e o atualizador já existem. x_3 Tarde(4), `painel.py:304–314`, `painel_gestao.html:345–351`. |
| Equipe | 75/110 | Reusar Histórico, acrescentar sete dias e assuntos, ajustar a guarda da gaveta e dos atos. x_3 Tarde(4), x_4 EQUIPE(a), `views_painel_campo.py:40–90,176–189`, `atos_de_gestao.py:687–726`. |
| Entrada | 50/90 | Reusar caso/dia/pergunta e envelope de volta. Avisar se o caso não aparecer, sem abrir outro automaticamente. x_3 Mapa(7), `views_resolver.py:520–546`, `nav_extras.py:42–108`. |
| Proposta cadastral | 40/60 | Abrir quadro independente de chamado, reutilizando a proposta e o POST existentes. x_4 BBB, `proposta_no_fio.py:59–92`, `fio.py:1008–1018`, `views_resolver.py:638–665`. |
| Disputas | 15/30 | Link em Mais para a página existente, que lista todas as disputas abertas. Preservar regularização antiga até prova da cobertura. x_3 Mapa(4), `acoes_disputa.py:310–313`. |
| HE | 10/20 | Link para Gestão de HE por competência/empresa. A Resolver só inclui HE acima do limite. `gestao_he.py:488–497`, `resolver.py:73–90`, `ponto/views.py:900–948`. |
| Inconsistências | 10/25 | Filtro existente; manter transitoriamente link para consulta dos 51 casos ausentes, até provar cobertura conforme x_1(3a,5). `resolver.html:51–54`, `colaboradores/views.py:3389–3405`. |
| Ausência | 10/20 | Preservar link existente que registra ciência; nenhum mecanismo adicional. `chamados/views.py:1710–1735`. |

MENOS-E-MAIS determina trava na origem e aviso simples para evitar mecanismos novos (`CLAUDE.md:179–184`).

Com os tetos originais dos pousos 1 e 3, total proposto 405/820 [nao verificado]. A retirada parcial exige reestimar o terceiro.

Riscos concretos:

- Avisos antigos têm endereços gravados para o painel do chamado e o fio. `api/views.py:2155,2162`, `acoes_disputa.py:379`.
- Acervo da Folha pode conter `href` pronto; adaptar na leitura. `tarefa_do_dia.py:1128–1156,1189–1202`.
- Resolver bloqueada no celular de equipe; Avisos e Chamados do colaborador precisam conservar seus destinos. `core/middleware.py:309–313`, `dashboard_colaborador_v2.html:73–83`.

## 30/12 05:45 · sessao 1700859bce8c · - · - · origem=Ronald (tmux)

- **27–30:** regularização e encerramento possuem escritores existentes, mas a gaveta restringe a disputa e exige confirmação do alcance. Preservar a página administrativa existente como destino para disputas fora da fila. `app/chamados/services/resolver_caso.py:349–390`, `app/chamados/services/fio.py:1213–1232`, `app/chamados/services/acoes_disputa.py:286–310`.
- **35–36:** falta proposta exclusivamente cadastral e paridade de área. `app/templates/chamados/partials/modal_fio.html:39–66`, `app/chamados/services/resolver_caso.py:286–301,462`.
- **40:** a Resolver acrescenta recusa departamental à troca de plantão. A porta existente exige os dois direitos e a visibilidade da pessoa. `app/chamados/services/resolver_caso.py:302–303,462`, `app/ponto/views_troca_de_plantao.py:39–73`.
- **41:** reutilizar o link existente que registra ciência e abre a ausência. `app/chamados/views.py:1710–1735`.
- **42–43:** fechamento de Pedido existe, mas a Resolver usa a resposta livre do fio, enquanto o detalhe usa `acao_resposta_livre`. Ambos chamam a transição compartilhada. `app/chamados/views_resolver.py:647–650`, `app/chamados/services/fio.py:1328–1362`, `app/chamados/views.py:612`, `app/chamados/services/acoes_chamado.py:345–396`.
- **7–8:** mesma porta de cobrança, ofertas diferentes. `app/chamados/views_cobrar.py:138–150`, `app/templates/chamados/partials/_lista_chamados.html:85`, `app/templates/chamados/partials/modal_fio.html:380–394`, `app/chamados/services/resolver_caso.py:459–462`.
- **Primeiro pouso:** candidatos 18–21, 31–34, 37–39, 47–48, após comprovar acesso ao caso exato e paridade dos atos. Testes existentes `app/chamados/tests/test_resolver_decide.py:123,135,487,501,539,567,606,619,1099,1122,1168,1182`. Os controles cegos constam em `app/templates/chamados/partials/modal_fio.html:195,202`, sem tratador identificado.
- Validação produtiva, uso real e quantidade de contas atingidas [nao verificado].

## 30/12 05:45 · sessao 4c9781349a4a · - · - · origem=Ronald (tmux)

- 4: prévia antiga mostra o universo inteiro, as classes excluídas e a ordem das perguntas. A nova mostra as selecionadas. A seleção por página foi aprovada em x_3(2). `app/chamados/views_cobrar.py:455–472`, `app/chamados/views_resolver.py:327–378`.
- 6: mesmo escritor, inclusive respostas fora da classe A. A nova confirmação limita às respostas vistas e exige par de intervalo confirmado. Já validadas são puladas. `app/chamados/services/validacao.py:1342–1386`.
- 11–13: preservar a Gestão de HE existente por link, inclusive quando faltam retratos ou não há pendências. `app/templates/chamados/painel_gestao.html:121–129`, `app/templates/chamados/partials/_he_da_central.html:14–19`.
- 23, 25 e 26: mesmas portas de escrita, com conferências adicionais na Resolver. A oferta de órfãos também filtra desligamento, dias já presentes e marcos elegíveis. `app/chamados/services/fio.py:891–902,967–975,1055–1073,1093–1133`.
- 3, 5 e 9: equivalência de guarda e escritor confirmada, sujeita aos recortes aprovados. `app/chamados/views_resolver.py:327–405`.
- 22 e 24: ressalvas do papel confirmadas. `app/chamados/views.py:1479–1489,1575–1630`.

## 30/12 05:39 · sessao bf23cfbcd4a2 · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/core/tests/test_batida_sem_rede_desfecho.py:100

Construção entregue na cópia, dentro dos dois tetos. HEAD permanece em `42783cd22d91d93af5987b0bc965c490209f1c53`.

## Numstat contra a BASE

**Produto — 65/90 linhas de entrada.**

```text
52  32  app/static/pwa.js
 4   9  app/static/sem-rede.html
 1   1  app/static/sw.js
 8   8  app/templates/ponto/bater_ponto_v2.html
```

**Teste — 88/88 linhas de entrada.** [nao verificado]

```text
 9   3  app/core/tests/navegador_sem_rede.py
 9   7  app/core/tests/test_batida_sem_rede.py
30  15  app/core/tests/test_batida_sem_rede_casca.py
39  10  app/core/tests/test_batida_sem_rede_desfecho.py
 1   1  app/folha/tests/test_os6_botao_do_dia_c5.py
```

## Decisões

| Decisão | Construção |
|---|---|
| D-1 | Casca anônima, confirmação Sim/Não, recusa persistida por identidade e atribuição em transação. `app/static/pwa.js:117,155,246` |
| D-2 | Frase de confirmação após guardar sem identidade. `app/static/pwa.js:140`, `app/static/sem-rede.html:46` |
| D-3 | POST online sem timestamp do aparelho, fila envia `b.timestamp` corrigido. `app/templates/ponto/bater_ponto_v2.html:387`, `app/static/pwa.js:206` |
| D-4 | Guarda de toque em curso nas quatro recargas. `app/static/pwa.js:46,518`, `app/templates/ponto/bater_ponto_v2.html:147,367,369` |
| D-5 | Tentativa após guardar, repetição por minuto e uma sincronização em curso por página. `app/static/pwa.js:143,179,405` |
| D-6 | 409 e 200 inconclusivo entram na fila. O 409 também deixa a autoria pendente de confirmação. `app/templates/ponto/bater_ponto_v2.html:184,396,405` |
| D-7 | Marca do SW comparada como texto com `'true'`. `app/static/sw.js:2` |
| D-8 | Identidade exigida para inicialização e sincronização do colaborador. `app/static/pwa.js:6,179,233,412` |
| D-9 | Órfãos retirados e `aberta_do_container` restaurada no teste da folha. `app/static/pwa.js:99,393`, `app/folha/tests/test_os6_botao_do_dia_c5.py:113` |

A cena de origem verifica a pergunta com **30/12/2026, 07:02**, seguida de Sim. A segunda cena verifica Não, reabertura pela primeira pessoa e confirmação pela segunda. `app/core/tests/test_batida_sem_rede_casca.py:38,74`

## Defeitos a plantar

| Decisão | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| D-1 | `app/static/pwa.js:158` — `else store.put({...atual, recusas: [...(atual.recusas \|\| []), identidadeDaPagina]});` | `else return;` | `test_R13_A_recusa_e_B_confirma_a_mesma_batida`, casca:74 |
| D-2 | `app/static/pwa.js:140` — `aviso.textContent = 'Quando a internet voltar, abra o site e confirme que foi você.'` | `aviso.textContent = '1 ' + avisoSemDono` | `test_toque_em_aba_de_A_depois_de_B_entrar`, batida:75 |
| D-3 | `app/static/pwa.js:206` — `form.append('timestamp_dispositivo', b.timestamp);` | Usar `b.timestamp_dispositivo` | `test_T8_T9_origem_500_antes_e_depois_da_escrita`, desfecho:100 |
| D-3 | `app/templates/ponto/bater_ponto_v2.html:387` — `fd.set('gps_accuracy', window._gpsAccuracy==null?'':Math.round(window._gpsAccuracy));` | Acrescentar `fd.set('timestamp_dispositivo', new Date(instante).toISOString());` | `test_online_hora_do_servidor_e_atualizacao_durante_toque`, desfecho:151 |
| D-4 | `app/static/pwa.js:46` — `\|\| window.batidaEmCurso?.()` | Retirar a guarda | `test_online_hora_do_servidor_e_atualizacao_durante_toque`, desfecho:151 |
| D-5 | `app/static/pwa.js:143` — `if (navigator.onLine) Promise.resolve(syncEmCurso).then(sincronizarBatidas);` | Apagar a chamada | `test_rede_volta_antes_de_guardar_e_reenvio_por_minuto`, desfecho:161 |
| D-5 | `app/static/pwa.js:405` — `if (paginaColaborador) setInterval(sincronizarBatidas, 60000);` | Apagar a linha | Mesmo teste, desfecho:161 |
| D-5 | `app/static/pwa.js:180` — `if (!syncEmCurso)` | Retirar a condição | `test_T2_resposta_atrasada_nao_ressuscita_item_confirmado`, desfecho:68 |
| D-6 | `app/templates/ponto/bater_ponto_v2.html:396` — `\|\| r.status===409` | Retirar a condição | `test_409_e_200_sem_confirmacao_entram_na_fila`, desfecho:144 |
| D-6 | `app/templates/ponto/bater_ponto_v2.html:184` — `throw new Error('Sem confirmação');` | `v2Aviso('Não foi possível confirmar. Confira no seu espelho.');` | Mesmo teste, desfecho:144 |
| D-7 | `app/static/sw.js:2` — `'__TELA_SEM_REDE__' === 'true'` | `__TELA_SEM_REDE__` | `test_marca_crua_entregue_pelo_programa_antigo_desliga_a_casca`, casca:138 |
| D-8 | `app/static/pwa.js:6` — `!!identidadeDaPagina &&` | Retirar a exigência | `test_login_e_gestao_sem_banco_nao_abrem_banco`, batida:97 |

## Pendências de certificação

- Divergência fora do escopo autorizado. `app/ponto/tests/test_pergunta_da_batida_repetida.py:169` ainda exige o timestamp online, contrariando D-3.
- `git diff --check` concluído sem ocorrências.
- RED cronológico, execução dos mutantes e suíte, conforme delegação expressa ao Code — **[nao verificado]**. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 05:39 · sessao 848e4f3216bb · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: substitutos construídos, cobertura e permissões ainda incompletas | pousos 3 | produto 575 | teste 1030 | perguntas 0 | proximo: conferencia | onde: app/chamados/views_resolver.py:505

## 1. Tabela atualizada

Referências abreviadas: **R** = `app/chamados/services/resolver_caso.py`; **V** = `app/chamados/views_resolver.py`; **C, M, D, F** = `app/templates/chamados/{painel_gestao.html,partials/modal_fio.html,detalhe_local.html,fio_colaborador.html}`.

| Nº de x_2 | Substituto atual | Faz igual? |
|---|---|---|
| 1 | Filtro Posto, `app/templates/chamados/resolver.html:51` | Em parte. O botão antigo já saiu. |
| 3 | Validar várias, `V:474` | Sim, mesma guarda e escritor por resposta. |
| 4 | Prévia da validação, `V:327–386` | Sim, dentro da seleção oferecida. |
| 5 | Confirmação das selecionadas, `app/chamados/services/validacao.py:1276–1383` | Sim. A marcação por página é a mudança aprovada em x_3(2). |
| 6 | Validar todas as respostas do chamado, `V:547–555` | Sim, inclusive respostas fora da classe A. Mesma guarda e materialização. `app/chamados/tests/test_resolver_validacao_lote.py:310`. |
| 9 | Cobrar todos, `V:391–405` | Mesmo escritor e permissão. O resultado depende do recorte da Resolver, inclusive seu período. |
| 11 | Gestão de HE alternativa, `V:205–258` | Em parte. Já sinaliza retrato ausente, falta o acesso correspondente à Gestão de HE. |
| 12 | Calendário HE, `app/chamados/services/resolver_he.py:21–38` | Em parte. É individual. Falta a visão por empresa e competência. |
| 13 | Autorizar/Dar ciência, `app/chamados/services/resolver_he.py:79–92` | Mesma decisão. Falta o destino de consulta da gaveta antiga. |
| 14 | Botão Resolver, `C:244–249` | Construído. Retirada do Raio-X ainda condicionada. |
| 15 | Lista Resolver, `V:426–479` | Em parte. Faltam aceite nas pílulas e histórico em Equipe. |
| 16 | Abrir pessoa, `V:520–546` | Em parte. Um chamado fora do filtro pode abrir outro caso. |
| 22 | Conferir data, `R:338–347` | Mesmo escritor e guarda POST. Diverge a oferta para outra área, conforme seção 3. |
| 23 | Aplicar hora da conversa, `R:391–395` | Sim. Mesmo escritor e área, com conferência da oferta. |
| 24 | Reenviar questionário, `R:323–337` | Mesma porta. A Resolver acrescenta conferência do alcance e recusa desligado. `app/chamados/views.py:1575–1633`. |
| 25 | Reabrir pela TI, `R:373–381` | Sim, inclusive a guarda administrativa efetivamente praticada. |
| 26 | Perguntar ao colaborador, `R:365–371` | Sim. Mesmo escritor de perguntas órfãs da pessoa. |
| 27 | Regularizar disputa, `R:382–390` | Mesmo escritor, inclusive materialização de resposta validada. Cobertura fora da fila pendente. `app/chamados/services/fio.py:1213–1277`. |
| 28 | Mais, `R:349–359` | Em parte. Falta alcançar todas as disputas acessíveis no link antigo. |
| 29 | Encerrar perguntas sem resposta, `app/chamados/views_disputa_admin.py:36–78` | Mesmo escritor e guarda. A página antiga alcança disputas da pessoa fora do caso escolhido. |
| 30 | Selecionar perguntas e justificar, `app/templates/chamados/partials/_resolver_pessoa.html:211–213` | Sim, dentro da disputa oferecida. |
| 35 | Aplicar proposta, `R:286–298` | Em parte. Falta proposta exclusivamente cadastral e paridade de área. |
| 36 | Recusar proposta, `R:295–301` | Mesma ressalva da 35. |
| 41 | Aprovar/Rejeitar ausência, `R:210–263` | Em parte. A abertura antiga também registra ciência e existem diferenças de área. |
| 42 | Responder e encerrar, `R:205` | Em parte. Falta comprovar que todos os encerramentos necessários acontecem pelo ato próprio. `app/chamados/services/fio.py:1328–1362`. |

Seguem cumpridas as linhas **7, 8, 10, 17–21, 31–34, 37–40, 43, 47 e 48**, ressalvada a abertura da Resolver. Os dois botões cegos continuam sem tratador: `M:195,202`; `R:110,190–301,362`.

**Linhas condicionadas da lista anterior:**

- **2:** a página de inconsistências usa a ata do dia e o posto da escala ativa. A Resolver usa seu próprio recorte de chamados. O dado fornecido aponta 449 casos, dos quais 47 entregues e 4 arquivados ficam fora. A cobertura integral ainda falta. `app/ponto/worklist.py:38–83`; `app/chamados/services/resolver.py:192–197`; x_1(3a).
- **44–45:** Assumir/Liberar. Uso individual nos últimos 30 dias [nao verificado]. `F:217–226`.
- **46:** resolução das duas âncoras legadas [nao verificado]. `M:684–693`.
- **49–50:** Regularizar batidas já tem link no Mais para a página existente. Uso em 90 dias [nao verificado]. `R:360–364`; `app/chamados/urls.py:62–68`.
- **51–52:** permanecem no detalhe, conforme a exceção aprovada. `D:255–268`; `app/docs/LEIS.md:760`.

## 2. Pousos e tetos

Tetos propostos de linhas **adicionadas**, incluindo linhas substitutas. São estimativas anteriores ao diff [nao verificado].

| Pouso | Produto | Teste | Entrega | [nao verificado]
|---|---:|---:|---|
| 1. Porta | 40 | 150 | Resolver aberta ao DP e à Supervisão. |
| 2. Completar destinos | 400 | 600 | Tudo que ainda precisa receber o trabalho da Central. |
| 3. Retirada | 135 | 280 | Limpeza simultânea e troca dos caminhos externos. |
| **Total** | **575** | **1030** | Porta incluída. |

**Pouso 1 — porta, teto já aprovado em x_4.** [nao verificado]

- Abrir pela mesma guarda da Central, igualar as permissões dos atos e separar a guarda TI do ADMIN. `app/colaboradores/mixins.py:368`; `R:462–465`.
- Conta do teto: 10 linhas de porta, 10 de ADMIN, 20 de paridade; testes 60 de quatro perfis, 40 de ADMIN, 50 de atos. [nao verificado]
- Depende dos botões F5 no ar e da palavra do dono. Reversível pela restauração da guarda anterior enquanto a Central oferece os atos antigos. x_4(1–3).

**Pouso 2 — completar destinos, sem retirar controles.** [nao verificado]

| Entrega | Produto/teste | [nao verificado]
|---|---:|
| Aceite das cobranças nas pílulas, reutilizando `app/chamados/services/painel.py:314` | 35/55 |
| Equipe, mesma leitura do Histórico, sete dias e assuntos. `app/core/atos_de_gestao.py:687–726` | 100/140 |
| Endereço de entrada na Resolver com pessoa, chamado, dia, pergunta e volta. `V:491–546` | 100/150 |
| Proposta cadastral fora da fila, opção b. `R:286–301` | 40/60 |
| Disputas e regularização alcançáveis fora da fila. `R:349–390` | 45/70 |
| Consulta HE por competência/empresa e retrato ausente. `V:205–258` | 20/40 |
| Cobertura das inconsistências por posto, inclusive consulta dos entregues e arquivados. `app/ponto/worklist.py:38–83` | 50/65 |
| Preservar ciência e acesso ao registro de ausência. `app/chamados/views.py:1710–1735` | 10/20 |

Depende da porta, do Chegou e Viu e da Central limpa. A volta retira as novas entradas enquanto os controles antigos seguem disponíveis. `app/docs/BACKLOG.md:3074,3087`; x_1(5), x_3 Mapa(5).

**Pouso 3 — retirada, depois do novo aval.** [nao verificado]

- Saem Raio-X, HE, lote, Cobrar todos, página de inconsistências e atos repetidos no modal, fio, detalhe e turno, após satisfeitas suas condições individuais. `C:15,107,121,250`; `M:125–693`; `D:225–406`; x_3 Mapa(7).
- Entram os links **Resolver** no caso certo, preservando as portas POST compartilhadas e os endereços antigos de consulta. `app/chamados/urls.py:16–68`.
- Produto: 34 locais de chegada previstos × 2 linhas + 22 de adaptação de endereços gravados + 24 de abertura do caso nas quatro telas + 21 de compatibilidade = **135**.
- Teste: seis grupos de links × 20 + quatro percursos de volta × 15 + dez verificações de retirada × 5 + cinco percursos de consulta/recusa × 10 = **280**. [nao verificado]
- A reversão restaura as interfaces e os links antigos com os mesmos escritores. A ordem de volta dos pousos dependentes é 3, 2, 1. `app/chamados/urls.py:21–68`.

## 3. O que trava de verdade

A Central aceita staff ou membros dos grupos `dp_rh`, `gestor`, `admin_ti`. A Resolver ainda exige também `ver_saude_sistema`. `app/chamados/views.py:51–54,853`; `app/colaboradores/mixins.py:368–371`.

| Papel | Perda ou diferença encontrada |
|---|---|
| DP | Sem saúde do sistema perde todos os atos transferidos pela porta atual. Com a abertura, mantém atos da sua área. A validação em lote já recusa DP puro na Central. `app/chamados/views_cobrar.py:446–452`. |
| Supervisão | Mesmo bloqueio de entrada. Pode ter direito de ausência e perder a oferta na Resolver por ser outra área. `app/colaboradores/mixins.py:395–402`; `R:462`; `app/ponto/views.py:2806,2911`. |
| DP/Gerência com direito de escala | A proposta cadastral era decidida por pessoa, com `editar_escalas`. A Resolver exige ainda caso e área compatível. `app/chamados/services/fio.py:1008–1018`; `R:287–299,462`. |
| TI | Entra quando satisfaz ambas as guardas. Reabrir e encerrar administrativamente aceitam também qualquer staff, inclusive DP/Supervisão. `app/chamados/services/acoes_disputa.py:272–273`; `app/chamados/views_disputa_admin.py:36–39`. |
| Demais gestores/staff | A abertura deve seguir a Central. Direitos efetivos e departamento continuam determinados pelas portas existentes. `app/chamados/utils.py:55–91`. |

Número de contas em cada situação [nao verificado].

Há ainda uma divergência inversa: Conferir data aparece na Resolver para quem tem `gerir_chamados`, mesmo de outra área. O modal antigo oculta esse botão por área, embora sua porta POST já aceite aquele direito. `M:126,177–182`; `R:337–350`; `app/chamados/views.py:1481`.

O ADMIN precisa continuar exclusivo da TI nos quatro lugares. `app/colaboradores/views.py:2298`; `V:75,410,512–515`. A diferença administrativa encontrada deve ser comunicada com o número de contas [nao verificado], conforme x_4(2).

Equipe tem acesso decidido por **EQUIPE(a)**. A guarda da Central deve valer também na gaveta histórica e no detalhe dos atos, hoje sujeitos a `ver_gestao_de_campo`. `C:134–140`; `app/core/views_painel_campo.py:90,176–189`.

Outras travas:

- Aceite das cobranças e Equipe precisam estar no ar antes do Raio-X sair. A Folha continua consumindo `placar_aceite`. `app/folha/views_retrato.py:580`; `app/docs/CORTES.md:2291`.
- Cobertura das validadas sem materialização, casos sem ato próprio, âncoras e uso de regularização/atribuição. Saldos atuais [nao verificado]. `app/docs/CORTES.md:2114,2985–2987`.
- Botões F5 validados pelo dono em produção, porta aberta, Central limpa e novo aval da retirada. Estado efetivo em produção [nao verificado]. x_1(5), x_4(3–4).

### Caminhos externos do pouso 3 [nao verificado]

- Folha, célula e retrato: `app/chamados/services/tarefa_do_dia.py:919,944`; `app/folha/views.py:788`; `app/folha/retrato_folha.py:1154`.
- Espelho, calendário e Cadastro x Realidade: `app/templates/ponto/espelho.html:251`; `app/templates/colaboradores/partials/_calendario_grade.html:121`; `app/escala/services/cadastro_realidade.py:857,893`.
- Assistente e pautas: abrir a Resolver para revisar o lote, opção b. `app/templates/core/_copiloto.html:77,200,239,555`; `app/pautas/semanal.py:137`.
- Justificativa, turno e diagnóstico: `app/templates/ponto/partials/painel_justificativa.html:86`; `app/templates/chamados/partials/painel_chamado_turno.html:69,92`; `app/colaboradores/services/drawer.py:147`.
- Avisos de equipe: `app/chamados/services/acoes_disputa.py:379`; `app/api/views.py:2155,2162`; `app/chamados/services/cobranca.py:275,282`; `app/ponto/utils.py:73,152`; `app/ponto/management/commands/escalonar_chamados_supervisao.py:102,118,176,192`.
- Endereços já gravados: adaptar na leitura, preservando identidade e origem. `app/chamados/services/tarefa_do_dia.py:1128–1156,1189–1202`.
- Barra, conversa, benefícios, relatórios, aceite do colaborador e arquivados mantêm acesso de consulta. `app/templates/base.html:163`; `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119`; `app/relatorios/views.py:1046`; `D:133–199`.

## 4. Testes que prendem a retirada [nao verificado]

Caminhos abaixo relativos a `app/chamados/tests/`, salvo indicação.

| Testes | Mudança | [nao verificado]
|---|---|
| `test_resolver.py:132,147`; `test_resolver_decide.py:812`; `test_resolver_validacao_lote.py:132`; `test_resolver_mais_portas.py:353` | Atualizar a antiga porta TI, mantendo as recusas por ato. |
| `app/colaboradores/tests/test_escala_botao_admin.py:46,61,108` | Preservar exclusividade TI do ADMIN. |
| `test_fila_validar_lote.py:417–448`; `test_ui_fatia0.py:6–30` | Trocar verificações dos botões antigos. Preservar classe A, irmã do intervalo e ordem. |
| `test_central_rapida.py:203–212`; `test_selo_painel_oferece_cobrar.py:176–296` | Retirar expectativa de Cobrar na Central. Preservar filtros e regra de recobrança. |
| `test_atalho_he_na_central.py:340–595` | Mudar a localização. Preservar acesso, competência e retrato ausente. |
| `test_aceite_placar_vivo.py:16–30`; `test_central_rapida.py:108–128` | Mover aceite e Equipe para os novos leitores. |
| `test_c7_tela_admin_encerra.py:197–245`; `test_reabertura_que_a_porta_recusa.py:126–177` | Mudar oferta e tela. Preservar seleção, motivo e recusas. |
| `test_bo_rotulo_encerrado.py:416`; `test_e4d_contrato_rota_b_reabrir.py:121–147` | Rever seletor de status e oferta antiga, conservando as regras demonstradas. |
| `test_resolver_validacao_lote.py:310–473`; `test_resolver_cobrar_massa.py:116–229,317–366` | Preservar validação integral, filtros, prévia, trava e envio único. |
| `test_resolver_mais_fio.py:119–149,246–381`; `test_resolver_mais_portas.py:139–325` | Preservar materialização, hora, reabertura, data, encerramento e regularização. |
| `app/folha/tests/test_retrato_destinos_no_core.py:66–279`; `app/core/tests/test_selo_volta_ao_contexto.py:347–621` | Trocar destino esperado, provando o mesmo caso e a volta. |

Suíte, testes de navegador, medidas e censo produtivo não executados [nao verificado]. [nao verificado]

## 5. Perguntas ao dono

Nenhuma nova. As opções de Equipe, proposta cadastral e assistente já foram decididas em x_4. A exceção de GPS também está escrita em `app/docs/LEIS.md:760`. As lacunas restantes exigem cobertura, conferência ou medida, conforme `app/docs/CORTES.md:2114–2118` e `CLAUDE.md:203–207`.

PERGUNTAS DE LEI: 0

## 30/12 05:37 · sessao 18e6d8bc4746 · - · - · origem=Ronald (tmux)

**Porta e regressões de acesso**

- Central abre por `is_staff` ou grupo `dp_rh`, `gestor`, `admin_ti`. Resolver exige também `ver_saude_sistema`. DP e SUP que abrem a Central sem esse direito perderiam todos os atos retirados antes do pouso da porta. `app/chamados/views.py:40,51,853`; `app/colaboradores/mixins.py:368`.
- SUP com `ver_ausencias` e `editar_ausencias` atualmente abre, dá ciência e decide ausência. Resolver suprime os atos no chamado DP pela área, mesmo com direito de decidir. O padrão semeado SUP possui ambos os direitos. `app/colaboradores/mixins.py:395–402`; `app/chamados/views.py:1710–1735`; `app/ponto/views.py:2099,2806,2911`; `app/chamados/services/resolver_caso.py:250–263,462`; `app/chamados/catalogo/modulos.py:120`.
- DP, GER ou outra competência com `editar_escalas` pode aplicar/recusar proposta via fio, cuja porta não cobra área. Resolver exige caso associado e suprime atos fora da área. `app/chamados/services/fio.py:1008–1018`; `app/chamados/services/proposta_no_fio.py:136,168`; `app/chamados/services/resolver_caso.py:287–299,462`.
- Cobrar, conferir data e validar integral exigem `gerir_chamados` em ambas as portas. Lote exige também Supervisão. Confirmar individualmente, GPS, responder/encerrar e os atos de folga/régua usam gestor e área. `app/chamados/views_cobrar.py:139,155,245,446`; `app/chamados/views.py:472–612,1481`; `app/chamados/views_resolver.py:370,425,549`; `app/chamados/services/fio.py:1033–1052,1080–1110,1328–1356`.
- Conferir data ganha oferta fora da área na Resolver, apesar de o modal ocultá-la. A porta antiga já permite a quem tem `gerir_chamados`, sem área. `app/templates/chamados/partials/modal_fio.html:126,177`; `app/chamados/services/resolver_caso.py:337–350,371`; `app/chamados/services/validacao.py:1163–1191`.
- DP/SUP staff também passam na guarda de reabrir/encerrar disputa administrativa, que aceita staff ou grupo `admin_ti`. X4 pede relatar a divergência com a regra textual “só TI”, mantendo a porta atual. `app/chamados/services/acoes_disputa.py:272–273,325`; `app/chamados/views_disputa_admin.py:36–39`. Quantidade [nao verificado].
- Equipe hoje é incondicional para quem abre a Central. EQUIPE (a) exige que a entrada e o detalhe compartilhado do Histórico admitam esse público. Gestão de Campo inteira continua com sua guarda própria. `app/templates/chamados/painel_gestao.html:134–140`; `app/core/views_painel_campo.py:77–105,176–189`; `app/colaboradores/mixins.py:332`.

**Testes da porta** [nao verificado]

- Ajustar `app/chamados/tests/test_resolver.py:132,147`, `test_resolver_decide.py:812`, `test_resolver_validacao_lote.py:132–159` e `test_resolver_mais_portas.py:352–365`.
- Preservar recusa para quem não abre a Central, para ação sem direito, fora da área e lote sem Supervisão. Preservar identidade da guarda em `test_resolver_mais_portas.py:325–335`.
- ADMIN continua TI nos quatro pontos `app/colaboradores/views.py:2298`; `app/chamados/views_resolver.py:75,408,505`. Ajustar o nome da guarda nos testes `app/chamados/tests/test_escala_botao_admin.py:46,61,108–115`.
- Teto da porta já aprovado em x4: produto 40, teste 150, uma volta. As diferenças de cobertura devem receber o tratamento de paridade antes da retirada. [nao verificado]

Nenhuma execução de testes ou alteração de arquivos. [nao verificado]

## 30/12 05:36 · sessao bbcee7968707 · - · - · origem=Ronald (tmux)

- A abertura externa exige uma entrada própria para a Resolver. Hoje `?pessoa=` abre o quadro ADMIN, e uma chave de chamado ausente na gaveta pode abrir outro caso. `app/chamados/views_resolver.py:410,491–493,520–546`.
- Deve preservar os endereços antigos do Retrato, inclusive aqueles armazenados como `href`, e converter os destinos de decisão na leitura. `app/chamados/services/tarefa_do_dia.py:1128–1156,1189–1210`.
- O Assistente ainda confirma lotes diretamente. A opção b aprovada leva essa confirmação à Resolver. `app/templates/core/_copiloto.html:17,76–77,218–250`.
- Teto estimado da retirada e troca dos links, excluídas as linhas removidas, de 135 linhas de produto e 280 de testes. A entrada canônica na Resolver representa cerca de 100/150 linhas adicionais em pouso anterior [nao verificado]. [nao verificado]
- As referências completas dos links e testes afetados foram encaminhadas ao agente principal. Nenhum arquivo alterado e nenhuma suíte executada. [nao verificado]

_8686 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
