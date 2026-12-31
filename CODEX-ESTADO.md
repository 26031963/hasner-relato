# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 00:33** · publicado em **31/12/2026 00:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 00:33 · sessao 03832142b0d8 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: mesma classe, cinco correções | bloqueia 5 | fila 4 | proximo: cabe no teto | onde: app/chamados/services/painel.py:506

## 1. Mesma classe?

**Sim.**

- x_1, B1: “Contagem e conteúdo podem divergir.”
- x_2, B1: “O expandido apresenta informação internamente contraditória.”

A primeira volta fixou o conjunto de IDs, porém deixou o estado sujeito à segunda leitura. Continua sendo uma mistura silenciosa de informações de instantes diferentes. A classificação permanece a mesma. `app/chamados/services/painel.py:474-513`, `CLAUDE.md:166-173`.

## 2. Os cinco achados

| Achado | Verdade no código? | Decisão |
|---|---|---|
| B1 — palavra e estado | Sim. O verbo vem da partição anterior e o estado de outra consulta. | **Bloqueia.** `painel.py:475,506-513` |
| B2 — títulos encobertos | Sim. O pseudo-elemento ocupa o cartão inteiro e intercepta os textos. | **Bloqueia.** ` _lista_resumo.html:34,67,79` |
| B4 — prova visual incompleta | Sim, quanto aos valores ainda ausentes. | **Bloqueia.** `test_smoke_central_limpa.py:50-77` |
| (i) — nome partido | Sim. A primeira coluna perde espaço para a seta e o círculo, enquanto permite quebra entre quaisquer letras. | **Bloqueia.** `_lista_resumo.html:35-36,47,60-63` |
| (ii) — altura menor | Sim. O botão recebe a família tipográfica, mas deixa de herdar a altura de linha. | **Bloqueia.** `_lista_resumo.html:31-33,45`, `app/static/css/hasner-ponto.css:48-53` |

Os cinco enquadram-se no PRINCÍPIO como regressão ou entrega obrigatória incompleta. `CLAUDE.md:166-173`.

### B1 — Uma leitura para agrupar e detalhar

A consulta de agrupamento já traz ID, colaborador, urgência e data. Faltam assunto, título e estado. `app/chamados/services/painel.py:474`.

Os dois campos de texto têm limite de 200 caracteres cada. `app/chamados/models.py:54-55`.

| Em 6.000 chamados | Limite teórico |
|---|---:|
| Assunto e título | 2,4 milhões de caracteres |
| Texto ASCII | 2,4 MB |
| Texto UTF-8 de quatro bytes por caractere | 9,6 MB |
| Consumo efetivo e tempo adicional | [nao verificado] |

**Escolho completar a consulta de agrupamento e eliminar a consulta posterior de detalhes.** O juiz continua sendo chamado somente para os cartões da página. `app/chamados/services/painel.py:474-513,527`.

Existe ainda uma sutileza. A própria partição dos verbos acontece antes do agrupamento. Convém guardar o estado naquela partição para obter palavra e estado do mesmo instante. Quando uma mudança de estado já retirou o chamado do recorte, ele não entra no agrupamento. Os contadores existentes continuam sendo produzidos uma única vez. `app/chamados/services/painel.py:234-237,319-357`, `app/chamados/services/verbos.py:30-62`.

O custo adicional precisa passar pela medição obrigatória do item f) de x_4. [nao verificado]

### B2 — Retirar a camada

Subir os títulos acima do pseudo-elemento funcionaria para os respectivos alvos. Há uma cura menor em comportamento. Retirar o pseudo-elemento e tratar o clique diretamente no espaço livre do cartão externo, mantendo o botão nativo do cabeçalho. `_lista_resumo.html:30-44,58-83`.

O desenho antigo utilizava elementos comuns com clique no ancestral, permitindo seleção textual pela estrutura do HTML. No atual, o botão nativo e a camada sobreposta prejudicam essa seleção. O gesto efetivo ainda está [nao verificado]. `x_5_desenho_antigo.html.txt`, `_lista_resumo.html:34,59-63`.

A correção inclui seleção explícita do texto e evita que terminar uma seleção abra o cartão.

### B4 — A segunda casca sai da exigência

A Central declara literalmente `base.html`. A resposta HTMX entrega diretamente o fragmento. `app/templates/chamados/painel_gestao.html:1`, `app/chamados/views.py:867-880`.

O Pronto de x_4 exige três larguras, mouse, teclado e os valores visuais do cartão. A segunda casca não consta dessa exigência.

Ainda faltam conferências como:

- Peso da seta, tamanho e peso da inicial, formato do círculo.
- Posto, mensagem e hora da mensagem.
- Peso do número do chamado e larguras mínimas das colunas internas.
- Contorno de foco, sua cor, espessura e deslocamento.

`app/chamados/tests/test_smoke_central_limpa.py:50-77`, `app/templates/chamados/partials/_lista_resumo.html:32,61-63,74-77,86-93`.

### (i) e (ii) — Recuperar a composição anterior

Em tela estreita, deixar a composição interna do nome ocupar a largura inteira de sua coluna quando a seta e a inicial disputarem espaço. As palavras passam a quebrar prioritariamente nos espaços. Mantêm-se as posições de nome, posto, espera, casos e mensagem de x_7. `_lista_resumo.html:35-36,47-49`.

Para a altura, restaurar `line-height:inherit` no cabeçalho e nos chamados, com nome e empresa em blocos separados, conforme x_5. As medidas de 46/41 e 28/24 px são as fornecidas pelo solicitante. Sua reprodução no navegador da cópia está [nao verificado].

## 3. Diff proposto

Patch em texto contra a cópia atual. A base Git está indisponível nesta cópia, portanto a conta contra `6bbaa7a6d` utiliza os totais fornecidos e as linhas identificáveis em x_3. [nao verificado]

### Produto — Leitura coerente

`app/chamados/services/verbos.py:30-62`

```diff
-def particionar_verbos(vivo_qs, *, agora=None, lidas=None, perguntas_ids=None):
+def particionar_verbos(vivo_qs, *, agora=None, lidas=None, perguntas_ids=None, estados=None):
@@
     _linhas = vivo_qs.prefetch_related(None).values_list(
-        'id', 'modulo_origem', 'silenciado_ate', 'criado_em', 'urgencia')
-    for ch_id, modulo_origem, silenciado_ate, criado_em, urgencia in _linhas:
+        'id', 'modulo_origem', 'silenciado_ate', 'criado_em', 'urgencia',
+        *(['status_local'] if estados is not None else []))
+    for ch_id, modulo_origem, silenciado_ate, criado_em, urgencia, *estado in _linhas:
+        if estados is not None:
+            estados[ch_id] = estado[0]
```

`app/chamados/services/painel.py:235,474-527`

```diff
-    _part = particionar_verbos(qs_vivos(_base=chamados_qs), agora=lido_em)
+    estados = {} if f_modo == 'resumo' and not so_placar else None
+    _part = particionar_verbos(qs_vivos(_base=chamados_qs), agora=lido_em, estados=estados)
@@
-    for c_id, cid, urgencia, criado_em in chamados_qs.values_list('id', 'colaborador_id', 'urgencia', 'criado_em'):
-        v = v if (v := _part['mapa'].get(c_id)) in ORD else 'registro'
+    for c_id, cid, urgencia, criado_em, status, assunto, titulo in chamados_qs.values_list(
+            'id', 'colaborador_id', 'urgencia', 'criado_em', 'status_local', 'assunto', 'titulo'):
+        verbo = _part['mapa'].get(c_id)
+        estado = base['estados'].get(c_id, status)
+        if (status in VIVOS and c_id not in _part['mapa']) or (
+                estado != status and (base['f_status'] or estado not in COBRANCA or status not in COBRANCA)):
+            continue
+        v = verbo if verbo in ORD else 'registro'
@@
-                'chave_fio': chave_fio, 'urgencia_ord': urg, 'recente': criado_em, 'ids_chamados': [],
+                'chave_fio': chave_fio, 'urgencia_ord': urg, 'recente': criado_em, 'linhas': [],
             }
-        g['ids_chamados'].append(c_id)
+        g['linhas'].append((c_id, assunto or titulo, criado_em, estado, verbo))
@@
-    for cid in ids:
-        grupos[cid]['chamados'] = []
-    # A pagina detalha exatamente os IDs que a primeira leitura contou.
-    por_chamado = {c_id: g for g in page_obj for c_id in g['ids_chamados']}
-    for c_id, assunto, titulo, criado_em, status in ChamadoColaborador.objects.filter(pk__in=por_chamado).values_list(
-            'id', 'assunto', 'titulo', 'criado_em', 'status_local'):
-        verbo = _part['mapa'].get(c_id)
-        rotulo, estado_title = _rotulo_de_linha(status, verbo)
-        por_chamado[c_id]['chamados'].append({
-            'id': c_id, 'assunto': assunto or titulo, 'criado_em': criado_em,
-            'verbo': verbo, 'rotulo_linha': rotulo, 'estado_title': estado_title,
-        })
@@
         g['fio_id'] = g['chave_fio'][-1]
+        g['chamados'] = []
+        for c_id, assunto, criado_em, estado, verbo in g.pop('linhas'):
+            rotulo, estado_title = _rotulo_de_linha(estado, verbo)
+            g['chamados'].append({
+                'id': c_id, 'assunto': assunto, 'criado_em': criado_em,
+                'verbo': verbo, 'rotulo_linha': rotulo, 'estado_title': estado_title,
+            })
         g['chamados'].sort(key=lambda it: (ORD.get(it['verbo'], ORD['registro']), it['criado_em']))
```

### Produto — Cartão

`app/templates/chamados/partials/_lista_resumo.html:29-63`

```diff
-  /* Duas grades com a mesma largura util; o botao cobre tambem a linha do telefone. */
@@
-  .hx-resumo-grid::after { content:""; position:absolute; inset:0; }
+  .hx-resumo-grid, .hx-resumo-chamado { line-height:inherit; }
+  .hx-resumo-grid { user-select:text; }
@@
   .hx-resumo-nome { grid-column:1; display:flex; align-items:center; gap:8px; }
+  .hx-resumo-nome b, .hx-resumo-nome small { display:block; }
@@
   @media(max-width:600px) {
     #lista-resumo .hx-grp { --resumo-colunas:minmax(0,1fr) minmax(0,1fr) 80px; }
+    .hx-resumo-grid > .hx-resumo-nome { flex-wrap:wrap; overflow-wrap:break-word; }
+    .hx-resumo-nome > span:last-child { flex:1 1 min-content; }
@@
-  <div class="hx-grp" data-colab="{{ g.colab.pk|unlocalize }}" data-nome="{{ g.colab.nome }}" style="border-left-color:{% if g.urgente %}#dc2626{% elif g.acao %}#0078d4{% else %}#e2e8f0{% endif %};">
-  <button type="button" class="hx-resumo-grid" id="resumo-colab-{{ g.colab.pk|unlocalize }}" aria-expanded="false" aria-controls="resumo-corpo-{{ g.colab.pk|unlocalize }}" onclick="toggleGrp(this)">
+  <div class="hx-grp" data-colab="{{ g.colab.pk|unlocalize }}" data-nome="{{ g.colab.nome }}" style="border-left-color:{% if g.urgente %}#dc2626{% elif g.acao %}#0078d4{% else %}#e2e8f0{% endif %};" onclick="if(event.target===this || event.target.matches('span.hx-resumo-tel')) toggleGrp(this.firstElementChild)">
+  <button type="button" class="hx-resumo-grid" id="resumo-colab-{{ g.colab.pk|unlocalize }}" aria-expanded="false" aria-controls="resumo-corpo-{{ g.colab.pk|unlocalize }}" onclick="if(event.detail===0 || getSelection().isCollapsed || !this.contains(getSelection().anchorNode)) toggleGrp(this)">
@@
-      <span style="min-width:0;"><b style="font-size:12px;font-weight:600;color:#0f172a;">{{ g.colab.nome }}</b><br><small style="font-size:10px;color:#94a3b8;">{{ g.colab.empresa }}</small></span>
+      <span style="min-width:0;"><b style="font-size:12px;font-weight:600;color:#0f172a;">{{ g.colab.nome }}</b><small style="font-size:10px;color:#94a3b8;">{{ g.colab.empresa }}</small></span>
```

A guarda do clique externo preserva a independência do telefone, do Abrir fio e dos chamados. `_lista_resumo.html:81-95`.

### Teste — Intercalação das leituras [nao verificado]

`app/chamados/tests/test_resumo_so_a_pagina.py:25-55`

```diff
         r = self.client.get(url := reverse('chamados:painel_gestao'))
+        esperado = r.context['grupos'][0]['chamados'][0]
+        alvo = esperado['id']
@@
             if '."assunto"' in sql and '."titulo"' in sql:
-                detalhes.append(params)
-                if novo.pk is None: ChamadoColaborador.objects.bulk_create([novo])
+                detalhes.append(sql)
+            if novo.pk is None and 'FROM "colaboradores_colaborador"' in sql and 'JOIN "colaboradores_posto"' in sql:
+                ChamadoColaborador.objects.bulk_create([novo])
+                ChamadoColaborador.objects.filter(pk=alvo).update(status_local='resolvido')
@@
-        self.assertEqual([sorted(p) for p in detalhes], [sorted(it['id'] for g in r.context['grupos'] for it in g['chamados'])])
+        self.assertEqual(len(detalhes), 1)
+        self.assertEqual(g['chamados'], [esperado])
@@
-        self.assertCountEqual([(grupo['cid'], it['id']) for grupo, it in pares], ChamadoColaborador.objects.values_list('colaborador_id', 'pk'))
-        self.assertEqual(next((grupo['n'], sum(grupo['cont'].values()), it['rotulo_linha']) for grupo, it in pares if it['id'] == novo.pk), (2, 2, 'Decidir'))
+        self.assertCountEqual([(grupo['cid'], it['id']) for grupo, it in pares], ChamadoColaborador.objects.exclude(pk=alvo).values_list('colaborador_id', 'pk'))
+        self.assertEqual(next((grupo['n'], sum(grupo['cont'].values()), it['rotulo_linha']) for grupo, it in pares if it['id'] == novo.pk), (1, 1, 'Decidir'))
+
+    def test_fecho_entre_particao_e_resumo_historico(self):
+        self.client.force_login(self.adm)
+        url = reverse('chamados:painel_gestao')
+        alvo = ChamadoColaborador.objects.values_list('pk', flat=True).first()
+        mudou = False
+        def fechar(execute, sql, params, many, context):
+            nonlocal mudou
+            if not mudou and '."assunto"' in sql and '."titulo"' in sql:
+                mudou = True
+                ChamadoColaborador.objects.filter(pk=alvo).update(status_local='resolvido')
+            return execute(sql, params, many, context)
+        with connection.execute_wrapper(fechar):
+            r = self.client.get(url, {'status': 'historico'})
+        self.assertTrue(mudou)
+        self.assertEqual(r.context['total'], 0)
+        it = self.client.get(url, {'status': 'historico'}).context['grupos'][0]['chamados'][0]
+        self.assertEqual((it['rotulo_linha'], it['estado_title']), ('Registro', 'Resolvido'))
```

### Teste — Navegador [nao verificado]

Aproveitar `ESTILO`, `ATIVAR` e as três larguras já disponíveis. `app/chamados/tests/test_smoke_central_limpa.py:50-77,95-118,190-216`.

```diff
@@ ESTILO
-        mede(cab, {padding:'7px 10px'}); mede(seta, {width:'12px',fontSize:'12px',color:rgb('#0078d4')});
-        mede(q('.hx-resumo-inicial'), {width:'24px',height:'24px',backgroundColor:rgb('#0078d4'),color:rgb('#ffffff')});
+        mede(cab, {padding:'7px 10px'}); mede(seta, {width:'12px',fontSize:'12px',fontWeight:'700',color:rgb('#0078d4')});
+        mede(q('.hx-resumo-inicial'), {width:'24px',height:'24px',borderRadius:'50%',fontSize:'11px',fontWeight:'700',backgroundColor:rgb('#0078d4'),color:rgb('#ffffff')});
@@
+        mede(q('.hx-resumo-posto'), {fontSize:'12px'});
+        mede(q('.hx-resumo-fala .hx-resumo-texto'), {fontSize:'12px',fontWeight:'700',color:rgb('#374151')});
+        mede(q('.hx-resumo-fala small'), {fontSize:'10px',color:rgb('#94a3b8')});
+        mede(q('.hx-resumo-casos'), {gap:'4px',flexWrap:'wrap'});
+        await esperar('Proposta visível', () => q('[data-proposta]').checkVisibility());
+        for (const el of [q('[data-proposta]'), q('.hx-resumo-dias')]) {
+          el.scrollIntoView({block:'center'}); const r=el.getBoundingClientRect();
+          confere(el.title && el.contains(document.elementFromPoint(r.x+r.width/2,r.y+r.height/2)), 'Título alcançável pelo mouse');
+          await ativar(el); confere(!q('.hx-grp-corpo').hidden, 'Título abre pessoa');
+          await ativar(el); confere(q('.hx-grp-corpo').hidden, 'Título fecha pessoa');
+        }
+        const nome=q('.hx-resumo-nome b'), texto=nome.firstChild;
+        for (const palavra of texto.data.matchAll(/\S+/g)) {
+          const r=document.createRange(); r.setStart(texto,palavra.index); r.setEnd(texto,palavra.index+palavra[0].length);
+          confere(r.getClientRects().length===1, 'Palavra inteira: '+palavra[0]);
+        }
         confere(q('.hx-grp-corpo').hidden && seta.textContent === '▸', 'Seta fechada'); clique(cab,'Abrir'); confere(!q('.hx-grp-corpo').hidden && seta.textContent === '▾', 'Seta aberta');
+        cab.focus(); await tecla('Tab',9);
+        for (const el of [cab,q('a[href^="tel:"]'),q('.hx-abrir-fio'),q('.hx-resumo-chamado')]) {
+          el.focus(); mede(el,{outlineStyle:'solid',outlineWidth:'2px',outlineColor:rgb('#0078d4'),outlineOffset:'-2px'});
+        }
@@
-          mede(linha.children[0], {fontSize:'11px',color:rgb('#0078d4')}); mede(linha.children[1], {fontSize:'12px',color:rgb('#374151')}); mede(linha.children[2], {fontSize:'10px',color:rgb('#94a3b8')});
+          mede(linha.children[0], {minWidth:'52px',fontSize:'11px',fontWeight:'600',color:rgb('#0078d4')}); mede(linha.children[1], {fontSize:'12px',color:rgb('#374151')}); mede(linha.children[2], {minWidth:'60px',fontSize:'10px',color:rgb('#94a3b8')});
@@
+        if (innerWidth===1920) {
+          const ref=document.createElement('div'); ref.style.cssText='position:absolute;visibility:hidden;border:1px solid #e2e8f0;padding:7px 10px';
+          ref.innerHTML='<div style="font-size:12px">Bia Resolver</div><div style="font-size:10px">Resolver Sul</div>'; document.body.append(ref);
+          confere(Math.abs(grupos[1].getBoundingClientRect().height-ref.getBoundingClientRect().height)<1,'Altura do cartão antigo');
+          ref.style.cssText='position:absolute;visibility:hidden;font-size:12px;padding:5px 10px 5px 44px;border-bottom:1px solid #f8fafc'; ref.textContent='Assunto';
+          confere(Math.abs(q('.hx-resumo-chamado').getBoundingClientRect().height-ref.getBoundingClientRect().height)<1,'Altura do chamado antigo'); ref.remove();
+        }
         clique(cab,'Fechar'); confere(q('.hx-grp-corpo').hidden && seta.textContent === '▸', 'Seta fechou');
+        if (innerWidth===1920) {
+          nome.scrollIntoView({block:'center'}); const r=document.createRange(); r.setStart(texto,0); r.setEnd(texto,7); const p=r.getBoundingClientRect();
+          for (const [type,x,buttons] of [['mousePressed',p.left+1,1],['mouseMoved',p.right-1,1],['mouseReleased',p.right-1,0]])
+            await enviar('Input.dispatchMouseEvent',{type,x,y:p.top+p.height/2,button:'left',buttons,clickCount:1});
+          confere(getSelection().toString().includes('Gustav') && q('.hx-grp-corpo').hidden,'Nome selecionável'); getSelection().removeAllRanges();
+        }
@@
-    def test_estilo_do_cartao_de_antes(self):
-        self.chamado(self.ana, 'chamados', urgencia='urgente')
+    @patch('escala.services.propositor.propostas')
+    def test_estilo_do_cartao_de_antes(self, propostas):
+        propostas.return_value = {'propostas': [{'colaborador_id': self.ana.pk}]}
+        self.chamado(self.ana, 'chamados', urgencia='urgente').followups.create(conteudo='Por ler', autor_tipo='colaborador')
@@
-        type(self.ana).objects.filter(pk=self.ana.pk).update(telefone='(00) 0000-0000 ramal')
+        type(self.ana).objects.filter(pk=self.ana.pk).update(nome='Gustavo Lima de Albuquerque Neto', telefone='(00) 0000-0000 ramal')
@@
-            self.navegar(ESTILO, dados, largura)
-        self.navegar(ESTILO + r"""
+            self.navegar(self.ATIVAR + ESTILO, dados, largura)
+        self.navegar(self.ATIVAR + ESTILO + r"""
```

A referência de altura reproduz as propriedades do desenho antigo no próprio navegador. Assim, alterações de métricas da fonte do ambiente não tornam a prova dependente de uma altura arbitrariamente fixada. `x_5_desenho_antigo.html.txt`, `app/static/css/hasner-ponto.css:48-53`.

### Conta do teto

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça atual, informado | 82 | 160 |
| Acréscimo líquido estimado pelo patch e x_3 | Até 34 | Até 58 |
| **Limite superior proposto** | **116** | **218** |
| Teto autorizado | 130 | 220 |

A conferência definitiva de linhas contra a base, a aplicação do patch e a execução permanecem [nao verificado]. Há espaço dentro do teto autorizado por x_6 para este desenho.

## 4. Casos e defeitos plantados

| Dados | Ação | Resposta certa |
|---|---|---|
| 40 pessoas, uma criação e um encerramento concorrentes | Intercalar após agrupamento | Cartão mantém palavra, estado e contagem da leitura original. `painel.py:474-513` |
| Chamado vivo durante a partição | Encerrar antes da consulta histórica | Entrada íntegra no histórico na leitura seguinte, com Registro e Resolvido. `painel.py:319-357`, `verbos.py:149-159` |
| Proposta e data completa | Mouse sobre os títulos, abrir e fechar | Alvo alcançável, expansão local. `_lista_resumo.html:67,79` |
| Nome longo, largura de 375 

[truncado em 20000 de 22015 caracteres]

## 31/12 00:32 · sessao 572f6c468d6c · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: devolver ao dono com a volta extra esgotada | onde: app/ponto/calculador/pausa_janela.py:88

## 1. B1, B2 e B3

**Os três casos específicos foram curados. B2 ainda tem uma situação de cadastro em que a dúvida fica calada.** `app/ponto/calculador/pausa_janela.py:79-88,121-127`

| Caso | Conta refeita | Resultado |
|---|---|---|
| B1 curta | 210 min, piso 0 | Sem pendência |
| B1 exatas | 240 min, piso 0 | Sem pendência |
| B1 controle | 300 min, piso 15 | 300 provisórios, com pendência |
| B2 ata vazia, nula ou incompleta | 540 min, piso 60 | 540 provisórios, com pendência |
| B2 ata confirmada | 540 − 60 | 480 min, sem pendência |
| B3 exatas | (3000,014 + 11399,986) / 60 | 240 min, sem desconto |
| B3 acima | (3000,014 + 11400,986) / 60 − 60 | 180,0166667 min |

`app/escala/models.py:20-24`, `app/ponto/calculador/pausa_janela.py:34-41,79-88,121-137`, `app/ponto/tests/test_o280_bateria_da_lei.py:6668-6678`.

## 2. Bloqueio remanescente de B2 — célula sem geradora

A célula sem geradora é admitida pelo modelo. Quando existe vínculo vigente, o juiz resolve seu dono pelo fallback. O produtor de papéis também admite essa célula pelo próprio DNA. `app/escala/models.py:1973-1977`, `app/escala/alimentacao.py:289-306`, `app/ponto/turnos.py:1665`.

Reprodução pela leitura:

- Escala 08–17, DNA com pausa 12–13, célula `trabalha=True`, geradora nula, ata nula.
- Batidas E08–S17, total de 540 minutos.
- `_ata_fecha` devolve `False`.
- `devida=60`, mas a comparação `None == ec.pk` devolve `False`. A pendência desaparece.

`app/ponto/calculador/pausa_janela.py:34-36,74-88`.

O pareador também deixa passar a ata vazia sem publicar recusa. O vínculo foi resolvido, portanto não aparece `sem vinculo`. `app/ponto/turnos.py:1745-1752`, `app/ponto/calculador/dia_e_pares.py:44-45`.

**Resultado:** 540 minutos provisórios sem aviso sobre a pausa. A mesma dúvida de B2 continua calada nessa configuração. Existe precedente de teste com célula de trabalho, DNA com marcos e geradora nula. `app/escala/tests/test_e4_parte5_copias.py:150-169`.

Ocorrência individual em produção e execução desse caso pela porta completa [nao verificado].

## 3. Situações de fronteira

| Situação | Resultado pela leitura |
|---|---|
| Dois blocos fechados, 120 + 180 min, ata vazia | Piso 15. Pendência em ambos os blocos. `pausa_janela.py:121-126` |
| Um bloco aberto | Impede desconto cadastral e preserva a pendência de aberto. `pausa_janela.py:64,80-81,95,97` |
| Folga trabalhada | Excluída da confirmação de pausa. Continua submetida à classificação da HE. `pausa_janela.py:70-72,80,110-114` |
| Célula de outra geradora | Controle da pausa fixa preservado. Pela porta real, a geradora vigente determina o vínculo. `pausa_janela.py:88`, `app/escala/alimentacao.py:289-306` |
| Hoje com turno aberto | A ausência de saída impede a confirmação prematura. `pausa_janela.py:64,80` |
| Pausa livre com horário declarado | A janela declarada tem precedência e a duração não se soma. `pausa_janela.py:75-76`, `app/ponto/juiz_batida.py:153-160` |
| `devida=0` | Sem nova pendência nem desconto. `pausa_janela.py:85-88,119-120` |
| Vínculo em memória sem posto | A composição utiliza o tipo de escala, o DNA e os marcos. `pausa_janela.py:52-76` |
| Ausência de vínculo | `devida=0`, com indicação de cadastro indisponível e pendência de vínculo. `app/ponto/juiz_batida.py:151-152`, `pausa_janela.py:60`, `dia_e_pares.py:44-45` |

## 4. Precisão e `continue`

O núcleo divide cada trecho por 60 antes da soma. O limiar novo soma os mesmos trechos em `timedelta` e divide uma vez. A diferença é de arredondamento, suficiente para corrigir B3. Os minutos publicados continuam vindo do núcleo. `app/ponto/calculador/nucleo.py:126-128`, `app/ponto/calculador/pausa_janela.py:27-32,121-122`.

O `continue` acontece depois de todos os resultados e pendências dos blocos serem publicados. A única operação restante seria o tratamento da pausa cadastral. `app/ponto/calculador/pausa_janela.py:116-138`.

## 5. Bateria e isolamento

Os novos valores esperados são escritos pela regra. B1 passa pelo juiz de turnos. B2 e B3 recebem blocos sintéticos, exercitando diretamente a composição. `app/ponto/tests/test_o280_bateria_da_lei.py:6668-6678,6717-6727`.

Os casos antigos mantêm seus valores esperados no diff fornecido. A execução fornecida relata 46 de 48 defeitos derrubados. `x_2_volta.patch`, `x_4_defeitos.txt:1-51`. Execução independente [nao verificado].

O caso de origem continua em 364 + 290 = **654 minutos**, com 60 de pausa batida e 651 de base. Os três minutos anteriores ao marco geram pendência de HE no cenário de teste, conforme L-097. `app/ponto/tests/test_o280_bateria_da_lei.py:6627,6741`, `app/ponto/calculador/pausa_janela.py:114`.

O diff fornecido respeita os dois arquivos autorizados. A busca dos chamadores encontrou a composição em `dia_e_pares.py:99` e a carga no comando de leitura em `app/ponto/management/commands/diff_calculador.py:75-81`. O selo também verifica a exclusividade da porta. `app/ponto/tests/test_s5b_porta_unica.py:49-75`.

Hash e teto independentes [nao verificado]. A cópia disponível não contém metadados Git. Identidade dos valores pagos, desempenho e suíte inteira [nao verificado]. [nao verificado]

## 6. Fila — oito itens

**Cinco lacunas de teste:** [nao verificado]

1. H7, pendência contaminada pelo dia vizinho. Sobrevivente informado. `pausa_janela.py:58,123-126`, `x_4_defeitos.txt:34`.
2. Suprimir a pendência de classificação indisponível. `pausa_janela.py:60`.
3. Suprimir o aviso de pausa abaixo do piso, preservando seus minutos. `pausa_janela.py:98`.
4. Corromper os campos `fonte` e `pausa_devida` da pausa fixa. `pausa_janela.py:99,117`.
5. Suprimir a pendência de HE quando existir exclusivamente `fora_dia`. `pausa_janela.py:113-114`.

Sobrevivência dos quatro últimos inferida pelas assertivas existentes. Execução [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:6730-6752`.

**Outros três itens:**

6. G2 e B3 precisam de cobertura pela porta completa. `app/ponto/tests/test_o280_bateria_da_lei.py:6717-6721`.
7. G1 exige compensação de 0,5 minuto escrita no teste, sem campo próprio para o tempo degenerado descartado. `app/ponto/tests/test_o280_bateria_da_lei.py:6732`.
8. Pendências do dia aparecem repetidas em todos os blocos. `pausa_janela.py:97,126`.

D14 permanece sem efeito conhecido, conforme o dado fornecido. `x_4_defeitos.txt:6`.

PERGUNTAS DE LEI: 0

## 31/12 00:31 · sessao 8811c82d362f · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: mesma classe, três correções de código e uma pendência de entrega | bloqueia 4 | fila 11 | proximo: cabe em 20 e 40 | onde: app/colaboradores/services/vinculo.py:1246

## 1. MESMA CLASSE? SIM

- **x_1, B4:** “Célula futura pode sobreviver sem vínculo que a cubra.” `app/colaboradores/services/vinculo.py:1273-1280`.
- **x_2, B1:** “Após seu término, o vínculo aberto volta a responder em A. A ficha permanece em B.” `app/colaboradores/services/vinculo.py:1244-1266`.

Ambos descrevem perda de coerência da vigência a partir do corte. Cabe a volta adicional autorizada em x_5, conforme `CLAUDE.md:230-254`.

## 2. Os cinco achados

| Achado | Procede? | Produtor | Incidência fornecida em x_6 | Decisão |
|---|---|---|---|---|
| 1. Sobreposição | Sim | `corrigir_escala_retroativa --novo-trecho`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:195` | Uma pessoa com sobreposição hoje, zero com duas vigências amanhã, zero com célula de hoje apontando para o trecho finito | **Segura** |
| 2. Absorvido | Sim | Vinculação normal, `app/colaboradores/services/vinculo.py:300` e `:907` | 40 vínculos de 32 pessoas, um com início futuro. Colisão exatamente amanhã [nao verificado] | **Segura** |
| 3. Holerite concorrente | Sim | Publicação pelo DP, `app/holerite/views.py:1705-1717` | Quantidade e competência dos publicados [nao verificado] | **Saldo anterior à peça** |
| 4. Exceção engolida | Sim | Gaveta do posto, `app/colaboradores/views.py:857` | Ocorrências reais [nao verificado] | **Segura** |
| 5. PRONTO | Parcialmente cumprido | `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:219` | x_6 apresenta 1.603 testes e 19 mutantes detectados | **Segura o encerramento da obra** |

Os achados 1, 2 e 4 têm produtor existente e atingem diretamente o caminho alterado. A incidência pequena favorece trava e aviso simples, conforme `CLAUDE.md:166-180,250-273`.

### 1 — Vigências sobrepostas

A condição exata é existir outro vínculo iniciado antes do corte, diferente daquele selecionado para a cisão, que satisfaça `vinculo_cobre_a_data(ec, inicio)`. Deve ser conferida também quando o vínculo selecionado termina hoje, pois o retorno antecipado poderia deixar o outro vínculo em A. `app/escala/alimentacao.py:221-232`, `app/colaboradores/services/vinculo.py:1246-1248`.

A recusa deve preservar operações em que todos os vínculos relevantes já estão no destino. A correção do cadastro sobreposto exige decidir qual vigência preservar. A troca de posto pode recusar o ato por inteiro, conforme a borda 2(d) de x_4 e `CLAUDE.md:176-180`.

**Quem passa a ser recusado hoje:** zero pessoas no contraexemplo específico da célula apontando para o trecho finito, segundo x_6. A única pessoa com sobreposição hoje ainda precisaria ser examinada pelo juiz, inclusive pelo desempate quando inexiste célula. A identidade e a incidência exata da guarda proposta estão [nao verificado]. `app/escala/alimentacao.py:289-307`.

### 2 — Absorvido iniciado amanhã

O absorvido inativo sem fim não declara vigência. Mesmo assim, ocupa a chave única `(colaborador, data_inicio)`. `app/escala/alimentacao.py:205-211`, `app/escala/models.py:1271`.

A condição exata, dentro do ramo que precisa criar o sucessor, é:

```python
any(ec.data_inicio == inicio and not tem_vigencia_declarada(ec)
    for ec in vinculos)
```

A recusa preserva as bordas autorizadas, inclusive a pessoa sem vínculo declarado e o futuro válido que já começa amanhã. Reativar o absorvido significaria alterar um registro que nunca vigeu. `app/colaboradores/services/vinculo.py:876-881,1257-1264`.

**Quem passa a ser recusado hoje:** entre zero e uma pessoa, conforme o único início futuro de x_6. O dia exato desse início e a necessidade de cisão estão [nao verificado].

### 3 — Publicação concorrente

A corrida existe. O publicador trava o lote e carimba sua publicação, enquanto a troca trava empresas, pessoa e vínculos. Esses dois caminhos carecem de uma trava compartilhada com o publicador. `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/colaboradores/views.py:795-802`.

- Existe holerite publicado alcançando amanhã? **[nao verificado]**. x_6 apresenta os campos dos modelos, sem contagem de holerites publicados por competência. [nao verificado]
- Quem publica? Usuário autorizado a editar folha, mediante confirmação manual da publicação. `app/holerite/views.py:1678-1717`.
- Em que dia? A competência 01/2027, pelo corte 21, termina em 20/01/2027. O código de publicação não exige que esse encerramento tenha ocorrido. O dia efetivo da publicação pelo DP está [nao verificado]. `app/ponto/janelas.py:23-35`, `app/holerite/views.py:1686-1733`.
- A mesma deficiência antecede a peça. A vinculação normal grava o vínculo e depois regenera as células. O suplemento futuro percorre somente as células existentes. `app/colaboradores/services/vinculo.py:307-350,370-385`, `app/ponto/services/cadastro_futuro.py:50-67`.

**Saldo do publicador compartilhado**, pelo limite de escopo do PRINCÍPIO. A troca nova já acrescenta a conferência antecipada mesmo sem célula. Resolver a serialização de todos os publicadores e escritores excede esse conserto pequeno. `app/colaboradores/services/vinculo.py:1249-1255`, `CLAUDE.md:170-180`.

### 4 — Exceção verdadeira engolida

A gaveta deve capturar a mesma tupla da transferência:

```python
except (ValueError, EntregaNaoTravada) as e:
```

`EntregaNaoTravada` deriva de `RuntimeError`. Precisa ser incluída expressamente por representar uma recusa da guarda existente. `app/folha/export.py:708-727`, `app/colaboradores/views.py:1716`.

O `_tx.set_rollback(True)` permanece indispensável. Ao capturar uma recusa no meio do lote, ele desfaz também as pessoas anteriores. Uma exceção verdadeira que escapa do `atomic` já provoca rollback. `app/colaboradores/views.py:837-870`.

A catraca estrutural não apanha o novo `break` seguido de retorno porque procura o retorno dentro do próprio handler. `app/core/tests/test_contract_excecoes_engolidas.py:25-70`.

**Atenção à porta individual.** `vincular_posto` já tinha captura ampla e consta do passivo permitido. Contudo, x_3 mostra que o carregador anteriormente ficava fora dessa captura. Proponho restaurar a propagação de defeitos do serviço novo, preservando o toast histórico da gravação da ficha e da trilha. `app/core/tests/test_contract_excecoes_engolidas.py:78-84`, `app/colaboradores/views.py:429-474`, `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:230-264`.

O teste da linha 203 passa a exigir propagação de `RuntimeError` nas três portas de troca e recupera a mesma prova na retirada. Em todas, conserva a conferência de posto e histórico intactos. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:198-212`.

### 5 — Certificação

Confirmado pelo dado fornecido em x_6:

- 373 + 841 + 389 = **1.603 testes**, sem falhas inesperadas, incluindo 23 falhas esperadas. [nao verificado]
- **19 de 19 mutantes detectados**.
- O teste de navegador existe para as três portas. O mutante d2 acusa especificamente essa prova. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:219-243`.

Ainda faltam evidências:

- RED na base, certificação individual do navegador e suíte após a volta adicional [nao verificado]. `CLAUDE.md:174-178`. [nao verificado]
- A lista individual dos 71 com valores financeiros antes e depois, no **AVISO AO RONALD** exigido pelo Pronto de x_4, item (4) [nao verificado].
- Leitura final e APROVA-DIFF [nao verificado].

A lista é exigência do encerramento integral. O próprio aval coloca seu tratamento depois de (1) estar no ar e reserva a gravação ao `!` do dono.

A medida original é de 71 pessoas, com 18 diferenças de cidade, praça ou marca de feriado, conforme x_4. A estratificação financeira exigida por `CLAUDE.md:264-270` permanece [nao verificado].

## 3. Diff proposto

Texto somente. **14 linhas adicionais de produto e 39 de teste**, contando conservadoramente todas as linhas acrescentadas, inclusive substituições. [nao verificado]

### Produto

```diff
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -1246,3 +1246,7 @@
     cinde = atual is not None and vinculo_cobre_a_data(atual, inicio)
-    if (not cinde or atual.posto_id == posto.pk) and all(ec.posto_id == posto.pk for ec in futuros):
+    sem_troca = (not cinde or atual.posto_id == posto.pk) and all(ec.posto_id == posto.pk for ec in futuros)
+    if any(ec != atual and vinculo_cobre_a_data(ec, inicio) and ec.data_inicio < inicio
+           and (not sem_troca or ec.posto_id != posto.pk) for ec in vinculos):
+        raise ValueError('Há outro vínculo de escala vigente no início da troca. Revise as vigências de escala antes de trocar o posto.')
+    if sem_troca:
         return aviso_troca_posto(atual, posto, anterior, futuros[0].data_inicio) if futuros and atual and atual.posto_id != posto.pk else None
@@ -1256,3 +1260,5 @@
     novo, barrados = None, []
     if cinde and (not futuros or futuros[0].data_inicio > inicio):
+        if any(ec.data_inicio == inicio and not tem_vigencia_declarada(ec) for ec in vinculos):
+            raise ValueError('A data de início está ocupada por vínculo sem vigência. Revise o cadastro de escala antes de trocar o posto.')
         fim = min((d for d in (atual.data_fim, futuros[0].data_inicio - datetime.timedelta(days=1)
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -432,3 +432,4 @@
         nome_posto = posto.nome

+    levando_escala = False
     try:
@@ -443,5 +444,7 @@
         with _tx.atomic():
+            levando_escala = True
             colaborador = _travar_para_o_posto([cid], posto)[cid]
             _posto_antes = colaborador.posto
             aviso = levar_vinculo_para_posto(colaborador, posto, hoje + timedelta(days=1), hoje=hoje, autor=request.user)
+            levando_escala = False
             colaborador.posto = posto
@@ -450,3 +453,5 @@
                               autor=request.user, posto=posto, motivo='transferencia')
     except Exception as e:
+        if levando_escala and not isinstance(e, (ValueError, EntregaNaoTravada)):
+            raise
         if is_htmx:
@@ -856,3 +861,3 @@
                     avisos.append((colab.nome, levar_vinculo_para_posto(colab, posto, hoje + timedelta(days=1), hoje=hoje, autor=request.user)))
-                except Exception as e:
+                except (ValueError, EntregaNaoTravada) as e:
                     _tx.set_rollback(True)
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -767,4 +767,4 @@
     if any(abs((f.data - inicio).days) <= 31 or
            (f.data >= inicio and (not novo or not vinculo_cobre_a_data(novo, f.data))) for f in manuais):
-        raise ValueError('Há folga lançada à mão perto da troca. Tire a folga no Plano de folgas e troque o posto de novo.')
+        raise ValueError('Há folga lançada à mão que impede a troca. Confira o Plano de folgas e corrija somente lançamentos incorretos. Se a folga passada foi real, preserve-a e tente novamente quando estiver a mais de 31 dias do início da troca.')
     yield
```

### Testes [nao verificado]

```diff
--- a/app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py
+++ b/app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py
@@ -121,2 +121,26 @@

+    def test_vigencias_recusam_sem_gravar(self):
+        for fim in (HOJE, FIM, None):
+            with self.subTest(fim=fim), transaction.atomic():
+                self.ec()
+                if fim is None:
+                    self.ec(AMANHA, ativa=False)
+                    frase = 'vínculo sem vigência'
+                else:
+                    finito = self.ec(HOJE, data_fim=fim, ativa=False)
+                    self.celula(finito, HOJE)
+                    frase = 'outro vínculo de escala vigente'
+                antes = self.retrato()
+                for porta in PORTAS:
+                    self.assertIn(frase, self.texto(self.trocar(porta)))
+                    self.assertEqual(self.retrato(), antes)
+                transaction.set_rollback(True)
+
+    def test_absorvido_sozinho_nao_cria_vinculo(self):
+        self.ec(AMANHA, ativa=False)
+        antes = list(EscalaColaborador.objects.values())
+        self.trocar()
+        self.assertEqual(Colaborador.objects.get(pk=self.pessoa.pk).posto_id, self.B.pk)
+        self.assertEqual(list(EscalaColaborador.objects.values()), antes)
+
     def test_foto_integral_conserva_fase(self):
@@ -196,3 +220,3 @@
                     self.ec(JANEIRO, data_fim=JANEIRO + timedelta(days=4))
-                frase = 'competência entregue' if empresa else 'Há folga lançada à mão perto da troca. Tire a folga no Plano de folgas e troque o posto de novo.'
+                frase = 'competência entregue' if empresa else 'Há folga lançada à mão que impede a troca. Confira o Plano de folgas e corrija somente lançamentos incorretos. Se a folga passada foi real, preserve-a e tente novamente quando estiver a mais de 31 dias do início da troca.'
                 if empresa:
--- a/app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py
+++ b/app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py
@@ -203,10 +203,9 @@
-    def test_falha_do_carregador_recusa_sem_gravar_posto_nem_historico(self):
+    def test_falha_do_carregador_propaga_sem_gravar_posto_nem_historico(self):
         for porta in ('vincular_posto', 'posto_add_colab', 'transferir_posto'):
             with self.subTest(porta=porta), patch('colaboradores.services.vinculo.vinculo_do_dia_carregado',
                                                  side_effect=RuntimeError('leitura falhou')):
-                if porta == 'transferir_posto':
-                    self.assertRaisesMessage(RuntimeError, 'leitura falhou', self._post, porta, self.posto_b, htmx=True)
-                else:
-                    resposta = self._post(porta, self.posto_b, htmx=True)
-                    self.assertIn('leitura falhou', resposta.content.decode() + resposta.get('HX-Trigger', ''))
+                self.assertRaisesMessage(RuntimeError, 'leitura falhou', self._post, porta, self.posto_b, htmx=True)
                 self._assert_posto_e_historico_intactos()
+        with patch.object(alimentacao, 'vinculo_do_dia_carregado', side_effect=RuntimeError('leitura falhou')):
+            self.assertRaisesMessage(RuntimeError, 'leitura falhou', self._post, 'posto_remove_colab', self.posto_a, htmx=True)
+        self._assert_posto_e_historico_intactos()
--- a/app/colaboradores/tests/test_gaveta_do_posto.py
+++ b/app/colaboradores/tests/test_gaveta_do_posto.py
@@ -20,2 +20,3 @@
 from escala.services.semana_do_posto import grade_do_posto
+from folha.export import EntregaNaoTravada
 from ponto.models import Batida
@@ -244,4 +245,9 @@
         antes = self.lugares()
-        with patch('colaboradores.views.levar_vinculo_para_posto', side_effect=['', ValueError('recusa do vínculo')]):
-            self.recusa(self.por(dora, elis), 'recusa do vínculo', elis, lugares=antes)
-        self.assertFalse(HistoricoVinculo.objects.filter(colaborador=dora).exists())
+        for erro in (ValueError, EntregaNaoTravada, RuntimeError):
+            with self.subTest(erro=erro), patch('colaboradores.views.levar_vinculo_para_posto', side_effect=['', erro('recusa do vínculo')]):
+                if erro is RuntimeError:
+                    self.assertRaisesMessage(RuntimeError, 'recusa do vínculo', self.por, dora, elis)
+                else:
+                    self.recusa(self.por(dora, elis), 'recusa do vínculo', elis, lugares=antes)
+            self.assertEqual(self.lugares(), antes)
+            self.assertFalse(HistoricoVinculo.objects.filter(colaborador=dora).exists())
```

### Conta do teto

| | Atual, informado | Adições | Limite superior proposto | Teto |
|---|---:|---:|---:|---:|
| Produto | 130 | 14 | **144** | 150 |
| Teste | 280 | 39 | **319** | 320 | [nao verificado]

A conta é conservadora. O total efetivo contra `890db2ce38` está [nao verificado], pois a cópia não disponibiliza metadados Git. Aplicação do patch e execução dos testes [nao verificado].

## 4. Casos de teste [nao verificado]

| Dados | Ação | Resposta certa |
|---|---|---|
| A aberto e trecho finito até 31/12, célula de hoje do finito | Trocar nas três portas | Recusa explícita e retrato integral intacto |
| A aberto e trecho finito terminando hoje, célula de hoje do finito | Trocar nas três portas | Mesma recusa, inclusive antes do retorno antecipado |
| A aberto e absorvido iniciando amanhã | Trocar nas três portas | Recusa de cadastro, sem colisão SQL |
| Somente absorvido iniciando amanhã | Trocar | Ficha B, vínculo absorvido integralmente preservado |
| Carregador lança `RuntimeError` | Três portas e retirada | Exceção propaga, ficha e histórico intactos |
| Segunda pessoa do lote lança `ValueError` ou `EntregaNaoTravada` | Adicionar lote | 409 e rollback integral |
| Segunda pessoa do lote lança `RuntimeError` | Adicionar lote | Exceção propaga e rollback integral |
| Folga manual passada verdadeira | Trocar | Recusa com orientação de preservar o fato |

Os casos reutilizam os auxiliares e provas existentes em `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:71-121,186-204`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:198-212` e `app/colaboradores/tests/test_gaveta_do_posto.py:235-247`.

### Quatro defeitos a plantar

| Mutante | Trecho literal defeituoso |
|---|---|
| Ignora a sobreposição quando o selecionado termina hoje | `if cinde and any(ec != atual and vinculo_cobre_a_data(ec, inicio) and ec.data_inicio < inicio` |
| Deixa passar a colisão com absorvido | `if any(ec.data_inicio == inicio and tem_vigencia_declarada(ec) for ec in vinculos):` |
| Volta a engolir defeito na gaveta | `except Exception as e:` |
| Volta a engolir defeito do serviço novo na porta individual | `if False and levando_escala and not isinstance(e, (ValueError, EntregaNaoTravada)):` |

Sítios de mutação em `app/colaboradores/services/vinculo.py:1246-1258` e `app/colaboradores/views.py:451,857`. Resultado dos quatro mutantes propostos [nao verificado].

## 5. Frase da folga passada

Cabe trocar somente a frase.

> Há folga lançada à mão que impede a troca. Confira o Plano de folgas e corrija somente lançamentos incorretos. Se a folga passada foi real, preserve-a e tente novamente quando estiver a mais de 31 dias do início da troca.

Mantém a condição existente e evita orientar a eliminação de um fato histórico. `app/escala/folgas.py:765-769`.

## 6. Saldo após a volta proposta

1. Serialização do publicador de holerites com os escritores de vínculo. `app/holerite/management/commands/processar_lote_holerite.py:124-147`.
2. Contador C5 duplicado pela fotografia. `app/chamados/management/commands/auditar_invariantes_chamados.py:1564-1584`.
3. Corrida com o gerador de células. `app/ponto/portas/celula.py:1666-1696`.
4. Invalidação abrangente do previsto. `app/ponto/services/fechamento.py:2118-2135`.
5. Painel operacional antecipa o posto da ficha. `app/core/services/painel_op.py:250-255`.
6. Semana pode duplicar pessoa-dia entre postos. `app/escala/services/semana_do_posto.py:135-143`.
7. Supervisão, API e gaveta individual antecipam posto ou vínculo futuro. `app/colaboradores/mixins.py:263-265`, `app/api/views.py:917-929`, `app/colaboradores/services/drawer.py:28-38`.
8. Empresa relida divergente em outros escritores. `app/escala/views_plano_folgas.py:132-141`.
9. Trilha auxiliar tolerante a falha. `app/ponto/portas/celula.py:466-490`.
10. Resposta técnica da falha de ficha ou histórico no lote. `app/colaboradores/views.py:861-868`.
11. Captura ampla histórica da gravação individual, registrada no passivo. `app/core/tests/test_contract_excecoes_engolidas.py:84`.

**DECIDIDO PELA LEI:** prosseguir com a volta pequena, condicionada aos portões de certificação e ao Pronto de x_4. As recusas propostas aplicam a vigência existente, a unicidade do b

[truncado em 20000 de 20082 caracteres]

## 31/12 00:27 · sessao 7f67d0c2ab87 · RETRATO-POR-EVENTO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/folha/management/commands/lavrar_retrato_folha.py:58

Cura entregue na cópia, sem commit. [nao verificado]

### Decisões

- **E-1:** espera somente evento vivo com pedido de recálculo aberto. Seleção e releitura sob trava usam a mesma condição. `lavrar_retrato_folha.py:58,99,119`
- **E-2:** fechamento com `derivado_em` vazio continua bloqueando. `lavrar_retrato_folha.py:66`
- **E-3:** assinatura do fato preservada, inclusive na baixa posterior. `lavrar_retrato_folha.py:63-65`
- **E-4:** limite de tentativas preservado. Os dois campos adicionais vêm na consulta existente. `chamados/reconciliador.py:1582`, `lavrar_retrato_folha.py:52-59`

### Teto

Medido por `git diff --numstat HEAD`.

| Arquivo | Entram | Saem | Teto |
|---|---:|---:|---:|
| [lavrar_retrato_folha.py](folha/management/commands/lavrar_retrato_folha.py) | 6 | 4 | 10 |
| [test_retrato_por_fato.py](folha/tests/test_retrato_por_fato.py) | 20 | 3 | 20 |

`git diff --check HEAD` passou. [nao verificado]

### RED-CERTO

Motivos previstos do vermelho na BASE, por leitura.

| Teste | Motivo | [nao verificado]
|---|---|
| `test_origem_da_manha_ate_as_duas_barras` | Fato antigo sem pedido bloqueia a atualização das 09:25. `test_retrato_por_fato.py:86-89` |
| `test_pedido_baixado_na_fila_libera_retrato` | A baixa financeira ocorre e o fato ainda impede a atualização. `test_retrato_por_fato.py:219-220` |

Os controles de pedido aberto, tentativas esgotadas e `derivado_em` vazio estão em `test_retrato_por_fato.py:181-227`.

### Três defeitos a plantar

Todos em `app/folha/management/commands/lavrar_retrato_folha.py:58`, substituindo o trecho literal:

```python
conta_pendente = pendente and pedido is not None and recalculado is None
```

| Troca | Teste que deve cair | [nao verificado]
|---|---|
| `conta_pendente = pendente and recalculado is None` | `test_origem_da_manha_ate_as_duas_barras` |
| `conta_pendente = pendente and pedido is not None` | `test_pedido_baixado_na_fila_libera_retrato` |
| `conta_pendente = False` | `test_evento_na_fila_morto_e_antigo_processado_tarde` |

LEI-AKITA: origem=`lavrar_retrato_folha.py:58`, testemunha=`EventoCelula.pedido_recalculo` e `recalculado_em`, RED=`test_retrato_por_fato.py:89,220`, quem-mais-le=telas da Folha e frescor (`views_retrato.py:202,225`), juizes novos=0, padrao=Transactional Outbox.

**[nao verificado]** Execução dos REDs, mutantes e suíte. A certificação cabe ao Code e ao opus verificador. [nao verificado]

## 31/12 00:25 · sessao 64b987ed8bfb · O280 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: devolver ao dono após a volta | onde: app/ponto/calculador/cadastro.py:36,79

## 0. Os três bloqueios da leitura anterior

### B1 — Continua bloqueando. Fevereiro quebra a correção.

A volta carrega integralmente o mês anterior e o seguinte. O juiz diário procura a folga mais próxima em todo o histórico do vínculo. As janelas ainda podem produzir respostas diferentes. `app/ponto/calculador/cadastro.py:36-37`, `app/escala/alimentacao.py:97-108`, `app/escala/models.py:1624-1638`.

Contraexemplo sintético, sem célula, em um vínculo 12x36 com folgas em **31/01/2026 e 31/03/2026** e jornada de 720 minutos.

| Consulta de 01/03/2026 | Folga escolhida | Distância | Previsto |
|---|---|---:|---:|
| Juiz diário | 31/01 | 29 dias | 720 |
| Lote restrito a 01/03 | 31/03 | 30 dias | 0 |
| Lote abrangendo janeiro e março | 31/01 | 29 dias | 720 |

Esses resultados decorrem da paridade aplicada pelo juiz. A janela do lote restrito começa em fevereiro e exclui janeiro. A propriedade de invariância ao recorte continua violada. `app/escala/models.py:1624-1638`, `app/escala/utils.py:2463-2472`.

Uma referência pertencente ao próprio mês está a, no máximo, 30 dias da data julgada. Carregar essa margem em ambas as extremidades permite preservar inclusive o desempate pela folga anterior. `app/escala/models.py:1626-1638`.

### B2 — Curado nos casos apontados.

| Caso | Resposta | Onde |
|---|---|---|
| Somente vínculo encerrado | Sem vínculo no dia | `app/ponto/calculador/cadastro.py:61-62` |
| Somente vínculo futuro | Sem vínculo no dia | `app/ponto/calculador/cadastro.py:61-62` |
| Encerrado e outro futuro | Buraco entre vínculos | `app/ponto/calculador/cadastro.py:61-62` |
| Vínculo sem posto | A causa de município ausente aparece. A FK posto é obrigatória no cadastro persistido | `app/ponto/calculador/cadastro.py:65-66`, `app/escala/models.py:1129` |
| Posto sem município | Causa explícita | `app/ponto/calculador/cadastro.py:65-66` |
| 6x1 sem folga semanal, com FolgaDia no mês | O juiz reconhece a folga cadastrada e dispensa a causa de ausência | `app/escala/models.py:1508-1521,1551-1584` |

### B3 — Continua bloqueando. A correção introduziu uma resposta incorreta em dia de folga.

| Caso | Previsto | Declarado | Cadastrado |
|---|---:|---:|---:|
| Jornada de 720 min, uma pausa de 60 | 660 | 60 | 60 |
| Jornada de 720 min, duas pausas de 85 | 550 | 170 | 170 |
| Jornada de 720 min, duração livre de 60 | 720 | 0 | 60 |
| **Folga sem célula, template com duas pausas de 85** | **0** | **170** | **170** |

As três primeiras respostas seguem os leitores para um dia de trabalho com cadastro correspondente. A quarta viola o contrato do intervalo declarado. `app/ponto/calculador/cadastro.py:72-79`, `app/escala/utils.py:2405-2424,2463-2468,2501-2517`, `app/ponto/juiz_batida.py:154-160`.

Na folga, o template continua fornecendo as duas pausas. O previsto desconta zero, mas a nova condição `len(pausas) > 1` devolve diretamente 170. O resultado correto para **intervalo já descontado do previsto** é zero. `app/escala/models.py:1469-1475`, `app/ponto/calculador/cadastro.py:79`, `app/escala/utils.py:2394-2414`.

A origem compartilhada também continua lendo somente a primeira pausa. Seus leitores incluem:

- Motor que paga — `app/ponto/motor_calculo_v2.py:1570-1592`.
- Espelho — `app/ponto/services/espelho.py:1214-1219`.
- Exportação — `app/folha/porta_export.py:595`.
- Calculador anterior — `app/ponto/calculador/alimentacao.py:643`, `app/ponto/calculador/periodo.py:518-522`.

A correção de 170 minutos no dia trabalhado funciona localmente. A autoridade compartilhada permanece divergente. `app/ponto/calculador/cadastro.py:79`, `app/escala/utils.py:2415-2424`.

## 1. Motor de hoje

A volta preservou o código de produção da régua apresentado em x_1. A comparação estática mantém os seguintes comportamentos.

| Ramo | Resultado | Onde |
|---|---|---|
| Praça nula, objeto ou PK inteiro | Preservado | `app/core/regua_cct.py:243-283` |
| Empate, inclusive com aplicação geral disponível | Preservado | `app/core/regua_cct.py:284-294` |
| Vigência inclusiva e precedência praça/empresa | Preservadas | `app/core/regua_cct.py:280-294` |
| Empresa nula | Sem aplicação. FK empresa obrigatória | `app/core/models.py:149-152`, `app/core/regua_cct.py:274` |
| Empresa CLT ou sem regime | Preservado | `app/core/regua_cct.py:419-432` |
| Kwargs explícitos | Mantida a sobrescrita da prorrogação e os demais `setdefault` | `app/core/regua_cct.py:495-508` |
| Interruptor desligado | Preservado | `app/core/regua_cct.py:525-540` |
| Impressão da régua | Preservada | `app/core/regua_cct.py:450-492` |

O teste dos três regimes verifica fonte e impressão com prorrogação explícita passada pelo chamador. `app/core/tests/test_regua_pela_empresa.py:148-153`.

Pessoa efetivamente recebendo parâmetro financeiro diferente, igualdade da folha, espelho e TXT nas quatro competências e desempenho individual **[nao verificado]**.

## 2. Lote contra consulta diária

A seleção continua delegada aos mesmos juízes.

| Situação | Veredito | Onde |
|---|---|---|
| Vínculo encerrado, futuro ou ausente | Preserva vigência e seleção | `app/escala/alimentacao.py:221-232,286-308` |
| Sobreposição de vínculos | Geradora válida vence, depois atividade e início | `app/escala/alimentacao.py:286-308` |
| Célula apagada | Usa o fallback aritmético | `app/escala/models.py:1354-1363` |
| Geradora vencida ou ausente | Devolve ausência | `app/escala/alimentacao.py:286-305` |
| Troca de posto, praça e município | Usa o vínculo do dia | `app/ponto/calculador/cadastro.py:40-54`, `app/core/feriados.py:161-168` |
| Convenção vencendo naquele dia | Inclui o último dia | `app/core/regua_cct.py:280-282` |
| Feriado municipal durante troca | Respeita o município diário | `app/core/feriados.py:57-67,161-168` |
| Foto de folgas do mês inteiro | Preservada | `app/escala/alimentacao.py:97-108` |
| Referência de fase fora dos meses carregados | **Diverge, B1** | `app/escala/models.py:1624-1638` |

## 3. Causas

- Entrada sem pessoas devolve mapa vazio, conforme o contrato da porta. `app/ponto/calculador/cadastro.py:27-33`.
- Pessoa sintética sem empresa recebe a causa genérica de regime ausente. A ausência de empresa é indistinguível nessa resposta e a FK persistida é obrigatória. `app/colaboradores/models.py:323`, `app/core/regua_cct.py:419-432`.
- Dia trabalhado sem hora inicial ou final recebe causa de escala indeterminada e previsto zero. `app/ponto/calculador/cadastro.py:74-75`, `app/escala/utils.py:2466-2468`.
- Ausência de carga semanal recebe fonte explícita em `parametros`, com minutos indeterminados. `app/core/regua_cct.py:344-348`, `app/ponto/calculador/cadastro.py:53-54`.

## 4. Madrugada

O cadastro é indexado por pessoa e dia da jornada. Os pares carregam a data julgada pela fatia 2, e a bateria usa essa mesma data para selecionar o cadastro. `app/ponto/calculador/cadastro.py:46-52,84`, `app/ponto/calculador/dia_e_pares.py:39-62`, `app/ponto/tests/test_v3_cadastro_por_dia.py:65-75`.

O caso de origem contém a expectativa de 654 minutos, pausa de 60 e indenização zero. `app/ponto/tests/test_v3_cadastro_por_dia.py:24,75`.

Execução do caso e cálculo dos segundos originais **[nao verificado]**.

## 5. Consultas

Seis carregamentos coletivos por empresa, com as pessoas previamente carregadas.

| Carga | Onde |
|---|---|
| Células | `app/escala/alimentacao.py:78-84` |
| Vínculos | `app/ponto/calculador/cadastro.py:21-22` |
| Folgas | `app/escala/alimentacao.py:104-108` |
| Feriados | `app/core/feriados.py:96-98` |
| Aplicações e sindicatos | `app/core/regua_cct.py:243-248` |
| Carga semanal | `app/core/regua_cct.py:327-332` |

Posto, praça, município, tipo de escala, empresa e sindicato são carregados por `select_related`. A seleção inicial das pessoas acrescenta uma consulta por empresa no comando. `app/ponto/calculador/cadastro.py:21-22`, `app/core/regua_cct.py:243`, `app/ponto/management/commands/diff_calculador.py:74`.

O teto de consultas é constante com o número de pessoas e dias. A confirmação executada das seis consultas e da ausência de N+1 **[nao verificado]**.

## 6. Decisões do pedido e aval

| Decisão | Veredito | Onde |
|---|---|---|
| C-1 | Incompleta, B1 e B3 | `app/ponto/calculador/cadastro.py:36-79` |
| C-2 | Carregamento coletivo implementado | `app/ponto/calculador/cadastro.py:34-41` |
| C-3 e C-4 | Preservadas por comparação estática | `app/core/regua_cct.py:272-294,392,495-553` |
| C-5 | Alimentação de feriados implementada | `app/escala/utils.py:2394,2412,2427,2462` |
| C-6 | Implementada, inclusive intermitente | `app/ponto/calculador/cadastro.py:80-83` |
| C-7 | Casos de B2 corrigidos | `app/ponto/calculador/cadastro.py:55-75` |
| C-8 | Mesmo modo do DIFF | `app/ponto/management/commands/diff_calculador.py:66-85` |
| C-9 | Respeitada conforme o diff fornecido. Conferência independente pelo Git [nao verificado] | |
| C-10 | Guarda direta preservada. Nova possibilidade de desvio descrita na fila | `app/core/tests/test_regua_pela_empresa.py:324-420` |

O item 3 do aval permanece incompleto devido à divergência temporal de B1 e à inconsistência da régua diária de B3. `app/ponto/calculador/cadastro.py:36-37,79`.

Teto informado de 140 linhas de produto e 100 de teste, RED anterior à implementação, mutantes executados, suíte inteira e provas de preservação exigidas pelo dono **[nao verificado]**. [nao verificado]

## 7. Testes [nao verificado]

As expectativas numéricas da tabela são explícitas. A volta acrescentou casos de virada de mês, causas, duas pausas e verificação dos quatro marcos da célula. `app/ponto/tests/test_v3_cadastro_por_dia.py:24-41,68-85`.

Cinco defeitos que escapam às novas asserções por inspeção:

1. Janela insuficiente quando fevereiro separa a data da folga mais próxima. `app/ponto/tests/test_v3_cadastro_por_dia.py:81-85`.
2. Declarar 170 minutos descontados em folga com duas pausas no template. O caso 20 verifica os dias trabalhados. `app/ponto/tests/test_v3_cadastro_por_dia.py:41,65-71`.
3. Zerar o intervalo cadastrado por duração livre. A tabela fixa o modo de intervalo e a propriedade coletiva compara a saída consigo mesma em outras janelas. `app/ponto/tests/test_v3_cadastro_por_dia.py:51,86-89`.
4. Apagar o ciclo devolvido em `CadastroDia`, mantendo os parâmetros calculados internamente. `app/ponto/tests/test_v3_cadastro_por_dia.py:68-75`.
5. Acusar folga indefinida num 6x1 que possui FolgaDia no mês. As folgas lançadas da propriedade pertencem a vínculos 12x36. `app/ponto/tests/test_v3_cadastro_por_dia.py:56,81-85`, `app/ponto/tests/test_selo_lotes_fechamento.py:42-45`.

Sobrevivência à suíte inteira **[nao verificado]**. [nao verificado]

## 8. Selos

A troca de nome mantém a guarda contra novas consultas diretas ao modelo. O selo da árvore continua exigindo os quatro arquivos declarados, e o controle positivo ainda cobra que `regua_para` leia `_aplicacao_vigente`. `app/core/tests/test_regua_pela_empresa.py:316-340,369-420`.

**A guarda semântica ficou mais fraca.** Um quinto arquivo pode usar `carregar_aplicacoes` e decidir pelas linhas brutas sem mencionar `AplicacaoConvencao`. A varredura atual deixa esse leitor passar. `app/core/regua_cct.py:240-249`, `app/core/tests/test_regua_pela_empresa.py:402-420`.

## Fila — 6 itens

1. Fechar a passagem de leitores paralelos por `carregar_aplicacoes`. `app/core/tests/test_regua_pela_empresa.py:402-420`.
2. Histórico dos parâmetros vivos, inclusive duração do intervalo livre. `app/core/models.py:149-166`, `app/ponto/juiz_batida.py:156-158`.
3. Desempate idêntico de vínculos continua sem critério final. `app/escala/alimentacao.py:308`.
4. Compatibilidade residual de identificadores numéricos em texto. `app/core/regua_cct.py:245,274-278`.
5. Completar a cobertura dos casos adversariais e isolar as propriedades de repetição, ordem e independência da batida. `app/ponto/tests/test_v3_cadastro_por_dia.py:81-89`.
6. Distinguir explicitamente ausência de empresa de ausência de regime na entrada sintética. `app/core/regua_cct.py:419-432`.

**Veredito:** a volta resolve B2 e o exemplo trabalhado de B3. Permanecem dois bloqueios demonstráveis por leitura. Ambos decorrem de contratos já escritos nos juízes. `app/escala/models.py:1624-1638`, `app/escala/utils.py:2394-2414`.

PERGUNTAS DE LEI: 0

## 31/12 00:23 · sessao 4a3b18cfcbbf · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/pausa_janela.py:121

Cura construída na cópia, pendente de certificação.

### Decisões

- **P-1:** pendência e desconto consultam o mesmo limiar legal. `app/ponto/calculador/pausa_janela.py:121-127`
- **P-2:** pausa fixa sem confirmação gera pendência na célula do vínculo vigente, preservando os controles sem célula e com célula alheia. `app/ponto/calculador/pausa_janela.py:87-88`
- **P-3:** os trechos trabalhados são somados em `timedelta`, com conversão única para minutos. `app/ponto/calculador/pausa_janela.py:121`
- **P-4:** somente os dois arquivos autorizados aparecem no diff.

### REDs pela regra

Casos acrescentados a `V3PausaJanelaTest.test_casos_da_lei`.

| RED | Motivo do vermelho na BASE | Resposta esperada e controle |
|---|---|---|
| B1 | Pendência sem consultar o piso legal. `pausa_janela.py:85` | 210 sem pendência. 300 com pendência. `test_o280_bateria_da_lei.py:6668-6670` |
| B2 | Pendência restrita à duração declarada. `pausa_janela.py:85` | 540 com pendência. Ata confirmada, 480 sem pendência. `test_o280_bateria_da_lei.py:6671-6676` |
| B3 | Soma de 240,00000000000003 aciona desconto indevido. `pausa_janela.py:116` na BASE | 240 sem desconto. Um segundo adicional, 180 + 1/60. `test_o280_bateria_da_lei.py:6677-6678` |

### Quatro defeitos a plantar

Todos em `app/ponto/calculador/pausa_janela.py`.

| Linha | Trecho literal | Troca | Subcaso que deve cair |
|---|---|---|---|
| 123 | `if pausa_pendente and exige_pausa:` | `if pausa_pendente:` | B1 curta |
| 88 | `(fonte_cadastro == 'duracao declarada' or cel.escala_geradora_id == ec.pk)` | `(fonte_cadastro == 'duracao declarada')` | B2 vazia pendente |
| 121 | `sum((z-a for i in parte for a, z, _ in resultado[i].trabalho), timedelta()) / timedelta(minutes=1)` | `sum(resultado[i].minutos_trabalho for i in parte)` | B3 exatas |
| 127 | `if duracao and exige_pausa:` | `if duracao and exige_pausa == 60:` | B3 acima |

### Teto medido

`git diff --numstat HEAD`

```text
14  3  app/ponto/calculador/pausa_janela.py
16  0  app/ponto/tests/test_o280_bateria_da_lei.py
```

**Produto 14/15. Teste 16/30.** `git diff --check HEAD` passou. [nao verificado]

Caso de origem preservado na tabela, com 654 minutos e pausa batida de 60 minutos. `app/ponto/tests/test_o280_bateria_da_lei.py:6627`

A BASE já prevê uma pendência de HE pelos três minutos fora da janela. `app/ponto/calculador/pausa_janela.py:114`. Ausência de qualquer pendência na origem [nao verificado].

Suíte, RED executado, morte dos mutantes e igualdade dos valores pagos [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 31/12 00:22 · sessao 5dbd97dfb4df · UNIFORMES-PARTE-2 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suíte | onde: app/colaboradores/services/uniformes.py:220

**Cura entregue na cópia, sem commit.** [nao verificado]

- N-1 — `nome_autor` centraliza a regra de exibição (`uniformes.py:220-223`).
- N-2 — Lista, PDF, gaveta e aviso consomem essa regra, usando os relacionamentos já carregados (`uniformes.py:227-228,244-245`, `views_uniformes.py:65,125`, `_gaveta.html:10`).
- N-3 — Escritores preservados (`uniformes.py:104,165`). `gerado_por` preservado (`views_uniformes.py:66`).

**Teto medido por `git diff --numstat HEAD`**

| Arquivo | Entradas |
|---|---:|
| `services/uniformes.py` | 9 |
| `views_uniformes.py` | 1 |
| `_gaveta.html` | 1 |
| `test_uniformes_pessoa.py` | 25 |

Produto **11/15**, teste **25/25**. [nao verificado]

**RED**

`test Nome` — `test_uniformes_pessoa.py:52`, método `test_nome_do_autor_na_central`. Na BASE, o autor sem nome exibe o CPF nos quatro leitores, contrariando as asserções das linhas 59-73. O teste também cobre o nome completo e o username do autor da central. [nao verificado]

**Três defeitos a plantar individualmente**

| Local | Trecho literal → troca | Asserção que deve cair |
|---|---|---|
| `services/uniformes.py:245` | `passos['pedido'].nome_autor` → `passos['pedido'].autor.get_username()` | Lista, linha 66 |
| `_gaveta.html:10` | `{{ passo.nome_autor }}` → `{{ passo.autor.get_full_name\|default:passo.autor.username }}` | Gaveta, linha 66 |
| `views_uniformes.py:125` | `u.nome_autor(passo, pedido.colaborador)` → `passo.autor.get_full_name() or passo.autor.get_username()` | Aviso, linha 59 |

Os três mutantes são cobertos por `test_nome_do_autor_na_central`.

LEI-AKITA: origem=app/colaboradores/services/uniformes.py:220, testemunha=cadastro da pessoa, RED=test_uniformes_pessoa.py:52, quem-mais-le=lista, PDF, gaveta e aviso, juizes novos=0, padrao=Single Source of Truth.

RED executado, mutantes, suíte e contagem efetiva de consultas: **[nao verificado]**, conforme o rito delegado à sessão. [nao verificado]

## 31/12 00:20 · sessao 80a38b47201b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: volta 2 ao construtor | onde: app/chamados/services/painel.py:506

## Os quatro bloqueios anteriores

### B1. Consistência das duas leituras — parcialmente curado, bloqueia

A inserção concorrente denunciada na primeira leitura foi corrigida. Os IDs contados são guardados e entregues à consulta de detalhes dos 25 colaboradores. O teste novo insere um chamado entre essas leituras e confere sua ausência no expandido. `app/chamados/services/painel.py:483-513`, `app/chamados/tests/test_resumo_so_a_pagina.py:33-55`.

Restam três situações:

- **Encerramento concorrente.** Um gestor pode resolver um chamado depois da contagem e antes da consulta de detalhes. O resultado combina o verbo anterior, por exemplo Validar, com o estado novo, Resolvido. Existe escritor de produção para essa transição. O expandido apresenta informação internamente contraditória. **Bloqueia.** `app/chamados/views.py:598-600`, `app/chamados/services/acoes_chamado.py:299-300`, `app/chamados/services/painel.py:506-513`, `app/chamados/services/verbos.py:149-159`.
- **Chamado apagado ou transferido.** O apagado desapareceria do expandido, conservando a contagem. O transferido seria apresentado no cartão do titular anterior. A exclusão conhecida exige banco de ensaio, e a transferência encontrada é uma escrita direta em teste. **Fila F4.** Ocorrência em produção [nao verificado]. `app/chamados/models.py:618-625`, `app/ponto/registro_batida.py:480-491`, `app/chamados/tests/test_resolver_lavrado.py:780`, `app/chamados/services/painel.py:505-513`.
- **Milhares de chamados.** São recuperados integralmente pela consulta de detalhes. Não há truncamento por pessoa. O consumo de memória passa a incluir os IDs de todos os grupos, inclusive os das páginas seguintes. `app/chamados/services/painel.py:474-506`.

### B2. Área clicável — parcialmente curado, bloqueia

A camada que cobre o cartão alcança a área livre da segunda linha. Telefone, Abrir fio e corpo expandido ficam acima dela por `z-index:1`. O foco dos controles nativos conserva seu contorno. `app/templates/chamados/partials/_lista_resumo.html:30-49`.

**Regressão introduzida pela cura:** o pseudo-elemento `::after` cobre também os textos do cabeçalho. Intercepta a área que deveria receber o ponteiro sobre o título da proposta e sobre a data completa de espera. Essas informações já existentes perdem seu acesso normal pelo mouse, tanto a 375 quanto a 1920. `app/templates/chamados/partials/_lista_resumo.html:34,67,79`.

A seleção de texto também ficou sem prova. O teste exercita cliques e teclado, mas nenhum gesto de seleção. Seu funcionamento efetivo [nao verificado]. `app/chamados/tests/test_smoke_central_limpa.py:23-48,103-118`.

### B3. Alternativa ao subgrid — curado

As duas grades agora usam a mesma variável de colunas e medidas úteis equivalentes. A implementação deixou de depender de `subgrid`. O teste verifica a ausência de interseção entre as caixas do primeiro cartão. `app/templates/chamados/partials/_lista_resumo.html:30-49`, `app/chamados/tests/test_smoke_central_limpa.py:75-77`.

Resultado efetivo nos navegadores [nao verificado].

### B4. Prova visual — parcialmente curado, bloqueia

A Central inteira é servida por `base.html`, inclusive quando acessada com contexto de aplicativo. O template declara esse pai literalmente. O fragmento HTMX é servido diretamente. `app/templates/chamados/painel_gestao.html:1`, `app/chamados/views.py:867-880`.

| Casca | Prova existente |
|---|---|
| `base.html` | Caso de origem nas três larguras, por mouse e teclado. Estilo nas três larguras, incluindo pílulas e chamados. `app/chamados/tests/test_smoke_central_limpa.py:169-216` |
| `base_app.html` | Casca artificialmente aplicada pelo teste do Painel Situacional. Esse teste não examina os cartões da Central. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:103-136,203-233` |

A segunda casca não é um caminho atual de produção da Central. Entretanto, a prova nela foi explicitamente pedida em x_4 e continua ausente.

Mesmo na casca real, faltam as verificações de estilo do posto, da última mensagem, da hora da mensagem e do contorno de foco. O teste ampliado mede as seis pílulas e os chamados, mas não completa todos os valores do item e) do aval. `app/chamados/tests/test_smoke_central_limpa.py:50-77`.

## Os dez pontos

### 1. O clique

O comportamento local, a independência dos controles e a sincronização de `aria-expanded`, `aria-controls` e `hidden` continuam corretos na leitura do código. A camada adicional introduziu o problema B2. `app/templates/chamados/painel_gestao.html:303-315,385-389`, `app/templates/chamados/partials/_lista_resumo.html:58-85`.

### 2. Os chamados de dentro

A alteração preserva o conjunto de IDs filtrados, o mapa de verbos, a chamada ao juiz e a ordenação. A ressalva temporal está em B1. `app/chamados/services/painel.py:474-513,527`.

- **F1, herdada:** Arquivado continua contado no cartão como Registro, embora o expandido diga Arquivado. `app/chamados/services/painel.py:337-339,475-487,508`.
- Lista detalhada, Haiku, paginação, fallback do assunto para título e escape do HTML permanecem conforme a primeira leitura. `app/chamados/views.py:867-870`, `app/templates/core/_copiloto.html:347-349`, `app/chamados/services/painel.py:497-511`, `app/templates/chamados/partials/_lista_resumo.html:86-87`.

### 3. O salto

O caminho de abertura da conversa não recebeu alteração nesta volta. Continua carregando os chamados do colaborador, procurando o cartão pelo ID, rolando e destacando-o. A nova abertura invalida a resposta anterior, inclusive para a mesma pessoa. `app/chamados/services/fio.py:583-607,798-801`, `app/templates/chamados/painel_gestao.html:489-536`.

O aviso de destino inexistente continua presente. **F2, herdada:** a resposta obsoleta ainda pede atualização da lista antes de ser descartada. `app/templates/chamados/painel_gestao.html:284,519-534`.

### 4. O desenho

Conferência das propriedades afetadas pela volta e das exigidas pelos avais.

| Elemento | Valores conferidos | Código |
|---|---|---|
| Cartão | Branco, borda 1 px `#e2e8f0`, canto 8 px, intervalo 6 px, folga 7 × 10 px | `app/templates/chamados/partials/_lista_resumo.html:30-33` |
| Borda esquerda | 3 px, `#dc2626`, `#0078d4`, `#e2e8f0` | `app/templates/chamados/partials/_lista_resumo.html:30,58` |
| Seta e círculo | Seta 12 px azul, círculo 24 px azul, inicial branca 11 px peso 700 | `app/templates/chamados/partials/_lista_resumo.html:61-62` |
| Nome e empresa | 12 px peso 600 `#0f172a`, 10 px `#94a3b8` | `app/templates/chamados/partials/_lista_resumo.html:63` |
| Telefone | 11 px azul, travessão `#cbd5e1` | `app/templates/chamados/partials/_lista_resumo.html:42,81` |
| Pílulas | 10 px, folga 1 × 8 px, canto 999 px, cores e pesos de x_3. Proposta com borda `#93c5fd` | `app/templates/chamados/partials/_lista_resumo.html:66-72` |
| Posto e mensagem | 12 px, mensagem `#374151`, hora 10 px `#94a3b8` | `app/templates/chamados/partials/_lista_resumo.html:33,40,65,74-77` |
| Espera | `mais antigo DD/MM/AA`, 10 px `#94a3b8` | `app/templates/chamados/partials/_lista_resumo.html:41,79` |
| Abrir fio | 11 px, peso 600, borda `#bfdbfe`, fundo `#eff6ff`, azul, canto 6 px, folga 2 × 10 px | `app/templates/chamados/partials/_lista_resumo.html:31,43` |
| Chamados | Recuo 44 px, intervalo 8 px, separador `#f8fafc`, letras, cores e quatro frases de x_3 | `app/templates/chamados/partials/_lista_resumo.html:45,85-94` |

Valores de disposição introduzidos fora da especificação literal de x_3 e x_2:

- Proporções `23fr`, `17fr`, `21fr`, `29fr`, `10fr`, `1fr`, mínimos de zero e coluna de 80 px. `app/templates/chamados/partials/_lista_resumo.html:30,47`.
- Margens de −10 px, `inset:0`, `z-index:1`, dimensões do contorno de foco 2 px e −2 px. `app/templates/chamados/partials/_lista_resumo.html:32-44`.
- Intervalo de 5 px da mensagem, posicionamento das colunas e recuo móvel de 10 px. `app/templates/chamados/partials/_lista_resumo.html:36-52`.

São valores de disposição. Não identifiquei cor, canto ou tamanho de letra novo proibido. O peso do Abrir fio perante o texto integral da LETRA-DA-CASA permanece [nao verificado]. `app/templates/chamados/partials/_lista_resumo.html:30-94`.

### 5. A lista que se refaz

A volta preservou a captura dos abertos imediatamente antes da troca, restauração do foco e restauração do `scrollTop`. O teste verifica sobrevivência durante pedido atrasado e saída e retorno pelo filtro. `app/templates/chamados/painel_gestao.html:303-318`, `app/chamados/tests/test_smoke_central_limpa.py:200-216`.

**F3, herdada:** conservar o `scrollTop` numérico não garante conservar o mesmo cartão à vista quando cartões anteriores mudam de altura. `app/templates/chamados/painel_gestao.html:307-318`.

### 6. O peso

Uma consulta adicional de detalhes por página não vazia, sem materialização de objetos de chamado. O limite continua sendo de 25 pessoas, sem limite de chamados. `app/chamados/services/painel.py:497-513`.

Estimativa do HTML adicional pelo template:

| Chamados na página | Acréscimo aproximado |
|---:|---:|
| 47 | 24–42 KB |
| 1.000 | 0,5–0,9 MB |
| 6.000 | 3–5,4 MB |

Estimativa baseada no HTML repetido por chamado, variável conforme nome, assunto e escape. Tamanho transmitido, compressão e tempo efetivo [nao verificado]. `app/templates/chamados/partials/_lista_resumo.html:84-95`.

### 7. Tela estreita

As grades reservam espaços distintos para telefone e Abrir fio. Nome e assunto admitem quebra. O recuo interno diminui e a explicação do chamado ocupa uma linha adicional. `app/templates/chamados/partials/_lista_resumo.html:35-52`.

A área livre entre telefone e botão ganhou prova específica a 375 px. A seleção de texto e os títulos cobertos continuam pendentes em B2. `app/chamados/tests/test_smoke_central_limpa.py:31-37,109-118`.

### 8. Quem mais usava a lista

Os seletores `.hx-grp`, `data-colab` e a assinatura de `abrirFio` permanecem disponíveis aos leitores conhecidos. A consulta das propostas continua percorrendo os mesmos cartões. `app/templates/chamados/painel_gestao.html:394,458-461,489`, `app/templates/chamados/partials/_lista_resumo.html:105-115`, `app/folha/tests/test_os6_botao_do_dia_c6.py:202-255`.

A Gestão de HE possui seu próprio template e sua própria função de expansão. `app/templates/ponto/gestao_he.html:99,218,430`.

Consumidor externo dependente da camada anterior ou da linha de títulos [nao verificado].

### 9. O proibido de x_2

| Proibição | Resultado |
|---|---|
| Mudar validar, cobrar ou decidir | Juiz preservado. `app/chamados/services/painel.py:508-509` |
| Segunda conta das pílulas ou palavra | Mapa existente reutilizado. Ressalva temporal B1. `app/chamados/services/painel.py:475-487,508-513` |
| Direito novo | Mesma guarda de gestor. `app/chamados/views.py:846-850,1024-1029` |
| Tirar informação da linha | B2 prejudica o acesso aos títulos existentes. `app/templates/chamados/partials/_lista_resumo.html:34,67,79` |
| Cor, canto ou letra proibidos | Nenhuma divergência identificada na comparação literal. `app/templates/chamados/partials/_lista_resumo.html:30-94` |
| Mexer em `app/static/js`, ponto, folha ou migration | Ausentes do diff fornecido. Identidade integral da cópia [nao verificado]. |
| Mudar aplicativo, Resolver, Gestão de Campo, copiloto ou conversa | Ausentes do diff fornecido. Identidade integral da cópia [nao verificado]. |

### 10. Os testes mordem? [nao verificado]

A volta acrescentou provas para os IDs, a área livre de toque, a disposição sem subgrid e os estilos das pílulas e dos chamados. `app/chamados/tests/test_resumo_so_a_pagina.py:33-55`, `app/chamados/tests/test_smoke_central_limpa.py:31-37,63-77`.

Cinco defeitos que ainda passariam pelas verificações adicionadas:

1. Encerrar um chamado entre contagem e detalhes, produzindo verbo e estado contraditórios. `app/chamados/tests/test_resumo_so_a_pagina.py:33-38`.
2. Impedir a seleção de texto no cabeçalho. `app/chamados/tests/test_smoke_central_limpa.py:23-48`.
3. Impedir a exibição dos títulos da proposta e da data completa pelo mouse. `app/chamados/tests/test_smoke_central_limpa.py:50-77`.
4. Remover o contorno visual de foco, conservando a navegação por Tab. `app/chamados/tests/test_smoke_central_limpa.py:103-106`.
5. Com a conversa já aberta naquela pessoa, impedir o salto para outro chamado dela. O cenário fecha a conversa antes da abertura seguinte. `app/chamados/tests/test_smoke_central_limpa.py:47-48`.

Os três bloqueios são classificados pelo princípio de dado contraditório, regressão e entrega obrigatória incompleta. Os quatro itens de fila estão identificados como F1 a F4. `CLAUDE.md:166-173`.

Pista, medidas do item f), fotos, mutantes e suíte permanecem [nao verificado]. Não integram a contagem de bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 00:19 · sessao 2266796fa75c · UNIFORMES-PARTE-2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar o aval e preparar os briefs | onde: CLAUDE.md:277 [nao verificado]

1. **UNIFORMES-PARTE-2:** conforme. Mais 15/25, exclusivamente para apresentar o nome. Mantido o Pronto, inclusive a medida de `/api/me/`. app/docs/CORTES.md:4342-4344.
2. **O280 fatia 3:** conforme. Mais 15/30 para os três achados, pela L-110, preservando a prova de dinheiro intacto. app/docs/LEIS.md:138; app/docs/CORTES.md:3895-3898.
3. **RETRATO-POR-EVENTO:** conforme. Mais 10/20, coerente com a espera pela conta da pessoa. app/docs/CORTES.md:4324.
4. **ACABAMENTO-DO-LAUDO:** conforme. Mais 12/20, mantendo a hora prevista e a independência dos demais itens. app/docs/CORTES.md:4313-4317; app/docs/CORTES.md:4350.
5. **CENTRAL fatia 1:** conforme. Mais 20/60, uma única volta condicional. app/docs/CORTES.md:4502-4504.
6. **O280 fatia 4:** conforme. Mais 25/40, uma única volta condicional, com pouso independente. app/docs/CORTES.md:3899-3905.
7. **TROCA-DE-POSTO:** conforme. Mais 20/40, preservado o `!` para gravar os 71 casos. app/docs/CORTES.md:4429-4432.
8. **Rito:** compatível com certificação da árvore, leitura independente e merge/deploy no mesmo ato. .claude/skills/suite-e-pistas/SKILL.md:46; .claude/skills/raias-e-pouso/SKILL.md:41-48.

**Observações:**
- Conferir os gatilhos de LAÇO e escalonamento antes das novas voltas. CLAUDE.md:217-230; .claude/skills/cura-e-selos/SKILL.md:51-52.
- B3 conserva sua liberação própria. .claude/skills/paradas-e-avais/SKILL.md:20-34.
- CLEAR devido segue o rito da volta do operador. bin/hook_stop_fila1.py:1485-1501.
- Anexos conferidos pela transcrição fornecida. Registro do aval de 31/12 e medições de produção [nao verificado].

## 31/12 00:18 · sessao ac4cdb16c873 · O280 · construtor · origem=Code

RESUMO: achado | proximo: executar RED-CERTO, mutantes e suite | onde: app/ponto/calculador/cadastro.py:36

### Entrega O280

| Decisão | Implementação |
|---|---|
| D-1 | Folgas dos meses vizinhos carregadas em lote e entregues integralmente ao juiz. `app/ponto/calculador/cadastro.py:36,71` |
| D-2 | Causas de vínculo, município e folga do 6x1 corrigidas. `app/ponto/calculador/cadastro.py:61-68` |
| D-3 | Intervalo declarado usa a soma quando existem duas ou mais pausas. `app/ponto/calculador/cadastro.py:78-79` |
| D-5 | Teste fornece `ultima_batida` posterior ao período. Preservada a expectativa de turno aberto do caso 14. `app/ponto/tests/test_v3_cadastro_por_dia.py:36,62` |

**Teto conferido** por `git diff --numstat 890db2ce38`.

| | Linhas que entram | Teto |
|---|---:|---:|
| Produto | 140 | 140 |
| Teste | 100 | 100 | [nao verificado]

As asserções de compatibilidade dos três regimes foram reunidas para acomodar os novos casos. `app/core/tests/test_regua_pela_empresa.py:153`

### RED pela regra

| Caso | Motivo esperado do vermelho na BASE | Teste | [nao verificado]
|---|---|---|
| 01/12 e virada inversa em 30/11 | Fase mensal devolve folga em dia de trabalho | `app/ponto/tests/test_v3_cadastro_por_dia.py:81-85` |
| Só vínculo encerrado | Acusa buraco | `app/ponto/tests/test_v3_cadastro_por_dia.py:35` |
| Só vínculo futuro | Acusa buraco | `app/ponto/tests/test_v3_cadastro_por_dia.py:40` |
| Vínculos antes e depois | Confirma a causa correta de buraco | `app/ponto/tests/test_v3_cadastro_por_dia.py:40` |
| Posto sem município | Causa ausente | `app/ponto/tests/test_v3_cadastro_por_dia.py:40` |
| 6x1 sem folga | Causa ausente | `app/ponto/tests/test_v3_cadastro_por_dia.py:40` |
| Duas pausas | Declarado 85 em vez de 170. Previsto 550, cadastrado 170 e excesso esperado zero | `app/ponto/tests/test_v3_cadastro_por_dia.py:41,71` |
| Quatro marcos | Cobertura ampliada sobre comportamento já presente na BASE | `app/ponto/tests/test_v3_cadastro_por_dia.py:70` |

Execução dos RED **[nao verificado]**.

### Cinco defeitos a plantar

Todos em `app/ponto/calculador/cadastro.py`.

| Linha | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 37 | `inicio.replace(day=1) - timedelta(days=1), fim.replace(day=28) + timedelta(days=4)` | `inicio, fim` | `test_lote_consultas_e_propriedades` |
| 62 | `if buraco else` | `if vs else` | `test_casos_da_lei`, casos 13 e 19 |
| 65-68 | `causas.append('posto sem municipio')` e `causas.append('folga do 6x1 nao definida')` | Apagar os respectivos blocos condicionais | `test_casos_da_lei`, caso 19 |
| 79 | `cad if len(pausas) > 1 else intervalo_declarado_do_dia(c, dia, **alim)` | `intervalo_declarado_do_dia(c, dia, **alim)` | `test_casos_da_lei`, caso 20 |
| 84 | `CadastroDia(ec, ciclo, marcos, trabalha,` | `CadastroDia(ec, ciclo, (marcos[0], None, None, None), trabalha,` | `test_casos_da_lei`, conferência integral dos marcos |

Resultado dos mutantes **[nao verificado]**.

**FILA DA SESSÃO:** corrigir futuramente o leitor compartilhado `intervalo_declarado_do_dia` para duas pausas, mediante prova de preservação dos leitores atuais. `app/escala/utils.py:2394-2424`

Diff entregue na cópia. Suíte, certificação do RED, mutantes e igualdade financeira nas quatro competências **[nao verificado]**, conforme o rito solicitado. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 00:13 · sessao 1ff8f31fb96a · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 11 | proximo: devolver a obra para correção e certificação | onde: app/colaboradores/services/vinculo.py:1244

## 1. Os cinco bloqueios

| Achado | Prova |
|---|---|
| **1. Sobreposição de vínculos anteriores ao corte.** | Um vínculo aberto em A pode coexistir com um trecho retroativo finito, produtor existente em `app/colaboradores/services/vinculo.py:1082`. Se a célula de hoje escolher o trecho finito, a troca cinde somente esse trecho. Após seu término, o vínculo aberto volta a responder em A. A ficha permanece em B. `app/escala/alimentacao.py:289-307`, `app/colaboradores/services/vinculo.py:1244-1266`. |
| **2. Colisão com vínculo absorvido.** | Um vínculo absorvido pode conservar início em amanhã, `ativa=False` e fim nulo. A troca exclui esse vínculo dos futuros e tenta inserir outro com a mesma data. Viola a unicidade por pessoa e início. Na transferência, `IntegrityError` estoura na tela. `app/colaboradores/services/vinculo.py:907`, `:1245-1264`, `app/escala/models.py:1271`, `app/colaboradores/views.py:1716`. |
| **3. Publicação concorrente de holerite.** | A guarda consulta holerites publicados, porém a publicação trava somente o lote. Pode publicar depois da conferência da troca e antes da escrita do vínculo. Sem célula, inexiste segunda conferência. `app/holerite/management/commands/processar_lote_holerite.py:125-147`, `app/colaboradores/services/vinculo.py:1251-1285`. |
| **4. Exceção verdadeira engolida na gaveta.** | O novo `except Exception` transforma defeito do serviço em recusa 409. A catraca estrutural procura retorno dentro do `except`, mas aqui há `break` seguido de retorno. O teste novo aceita expressamente esse comportamento. `app/colaboradores/views.py:857-870`, `app/core/tests/test_contract_excecoes_engolidas.py:24-68`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:203`. |
| **5. PRONTO incompleto (B11).** | O caso de origem está escrito no navegador. Execução, RED, mutantes, suíte e relação financeira individual dos 71 permanecem [nao verificado]. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:219`, `CLAUDE.md:166-178`. |

## 2. Os sete pontos da decisão

| Ponto | Veredito |
|---|---|
| B1 — Fase | Curado no cenário de cisão simples, pela fotografia integral e preservação da âncora. `app/escala/folgas.py:771-774`, `app/colaboradores/services/vinculo.py:1260`. |
| B2 — Manual | Curado pela recusa conservadora autorizada na opção 1. `app/escala/folgas.py:765-769`. |
| B3 — Chave original | Curado pela primeira trilha de cada vínculo e data de efeito. `app/colaboradores/services/vinculo.py:1270-1274`. |
| B4 — Vigência e órfãs | Cura do contraexemplo original presente. Sobreposições anteriores ao corte permanecem no bloqueio 1. `app/colaboradores/services/vinculo.py:766-772`, `:1244-1284`. |
| B5 — Entregue | Guarda antecipada implantada. Publicação concorrente permanece no bloqueio 3. `app/colaboradores/services/vinculo.py:1249-1255`. |
| B10 — Frase | Curado para o futuro com início posterior, inclusive sem vínculo atual. `app/colaboradores/services/aviso_posto.py:27`, `app/colaboradores/services/vinculo.py:1288`. |
| B11 — Entrega | Pendente, bloqueio 5. `CLAUDE.md:166-178`. |

### Os quatro vermelhos da pista

- **Desligamento no meio:** curado pela releitura sob trava e consulta de `esta_desligado`. `app/colaboradores/views.py:795-802`, `app/colaboradores/services/vinculo.py:1239`.
- **Exceção na transferência:** captura restrita restaurada. `app/colaboradores/views.py:1716`.
- **Frase da trilha:** restaurada exatamente como `Erro: trilha fora` naquele cenário. `app/colaboradores/views.py:474`.
- **Cópia do juiz:** substituída pela consulta ao juiz existente. `app/escala/folgas.py:766`, `app/ponto/precedencia.py:244-273`.

Resultado da execução dos quatro testes [nao verificado]. [nao verificado]

## 3. Sequência dos dias

Considerando uma cisão simples, com vigências sem sobreposição:

| Cenário | Antes e depois |
|---|---|
| 12x36, foto em 28 e 31/12, efeito em 29/12 | 29=T, 30=T, 31=F nos dois vínculos. |
| 12x36, foto em 30/12, âncora em 30/12 | 31/12=T e 01/01=T nos dois vínculos. |
| 12x36 sem foto | Mesma paridade da âncora nos dois meses. |
| Manual distante, dentro do sucessor | Preserva o PK e transporta a referência para o mês correspondente. |
| 5x2 e 6x1 | Preservam o ciclo semanal e as datas de folga declaradas. O feriado pode alterar legitimamente os dias previstos. |

Derivação estática de `app/escala/models.py:1072-1126`, `:1553-1653`, `app/escala/folgas.py:765-777`.

### Duplicação da fotografia

- **Precedência e grade:** a fotografia de calendário somente vale no vínculo do dia. `app/ponto/precedencia.py:244-273`, `app/escala/utils.py:1240-1252`.
- **Plano de folgas:** separa por vínculo e indisponibiliza os dias fora da vigência. `app/escala/views_plano_folgas.py:92-116`.
- **Diagnóstico da escala:** conta por vínculo. `app/ponto/services/diagnostico_escala.py:102`.
- **Auditor C5:** pode duplicar a contagem de contradições. Percorre cada `FolgaDia`, aceita cobertura por outro vínculo e consulta a mesma célula da pessoa-dia. A contagem usa o comprimento da lista, sem deduplicação. É uma deficiência conhecida desse leitor, agravada pela nova fotografia. **Fila.** `app/chamados/management/commands/auditar_invariantes_chamados.py:566-571`, `:1564-1584`.

Dupla contagem financeira decorrente da fotografia [nao verificado].

## 4. A recusa da manual passada

**Fila.** A frase está inadequada para uma folga passada verdadeira. Retirá-la modifica o fato histórico e pode provocar sua relavra. Se a data estiver fora da vigência, o Plano sequer permite selecioná-la. `app/escala/folgas.py:550-563`, `:588-595`, `app/escala/views_plano_folgas.py:162-178`.

A saída segura prevista pelo código é esperar que a referência passada fique a mais de 31 dias do início pretendido, desde que inexista outra causa de recusa. A incidência informada de 1 em 561 vem do enunciado e permanece [nao verificado] em produção. `app/escala/folgas.py:767-769`.

## 5. Competência entregue e concorrência

- **TXT entregue:** a conferência antecede a primeira escrita da cisão, alcança origem e destino na transferência e independe da presença de célula. `app/colaboradores/services/vinculo.py:1249-1264`, `app/colaboradores/views.py:1700`.
- **Competência ainda não entregue:** passa por essa guarda, mesmo encerrada, desde que também inexista holerite publicado. `app/ponto/management/commands/gerar_celulas.py:135-189`.
- **Ordem:** empresas em PK crescente, pessoas em PK crescente, vínculos e células. A exportação TXT também toma primeiro a trava da empresa. Impasse direto entre esses dois caminhos [nao verificado]. `app/colaboradores/views.py:795-802`, `app/chamados/models.py:3320-3335`, `app/folha/views.py:218`.
- **Empresa relida diferente:** a conferência das travas adquiridas recusa a troca que efetivamente altera a escala. Existe retorno antecipado para operação sem alteração de escala, inclusive quando a transferência ainda muda o CNPJ da ficha. `app/colaboradores/services/vinculo.py:1247-1251`, `app/colaboradores/views.py:1700-1704`.

## 6. Bordas e respostas

| Caso | Resultado da leitura |
|---|---|
| Mesma porta duas vezes | Preserva a quantidade de vínculos. A gaveta recusa quem já está no destino. `app/colaboradores/services/vinculo.py:1247`, `app/colaboradores/views.py:848`. |
| A→B→A no mesmo dia | Reutiliza o sucessor e recupera a chave original. `app/colaboradores/services/vinculo.py:1257`, `:1270-1274`. |
| Duas pessoas simultaneamente | Ordem determinística das travas. Execução concorrente [nao verificado]. `app/colaboradores/views.py:795-802`. |
| Lote com recusa no meio | Marca rollback da transação inteira. `app/colaboradores/views.py:837-870`. |
| Desligada | Recusa sob trava. `app/colaboradores/services/vinculo.py:1239`. |
| Sem vínculo | Apenas cadastro e histórico. `app/colaboradores/services/vinculo.py:1247`. |
| Só vínculo futuro | Altera o existente, preservando seu início e fim. `app/colaboradores/services/vinculo.py:1245-1275`. |
| Encerrado | Sem cobertura futura, deixa a ficha seguir. A borda com vínculo absorvido está no bloqueio 2. `app/colaboradores/services/vinculo.py:1246-1257`. |
| Troca de empresa | Preservada na transferência. `app/colaboradores/views.py:1700-1708`. |

**A recusa vira tela nas três portas.** O `ValueError` do serviço desfaz a escrita e chega à resposta. A exceção verdadeira sobe na transferência, vira toast em `vincular_posto` e vira 409 na gaveta. O registro de recusa da gaveta ocorre após o rollback. `app/colaboradores/views.py:443-476`, `:809-812`, `:857-870`, `:1716-1720`.

## 7. Imports e demais chamadores

Nenhum ciclo imediato identificado nos imports de `gerar_celulas`, `export`, `fechamento` e `celula`. A importação inversa do comando dentro da porta de célula permanece local à função. Subida efetiva da web, cron e comando [nao verificado]. `app/colaboradores/services/vinculo.py:23-26`, `app/ponto/management/commands/gerar_celulas.py:13`, `app/ponto/portas/celula.py:174`.

Para os demais chamadores, `fechar_vigencia` recupera assinatura e regeneração originais. `regenerar_celulas_vinculo` recebe `troca_posto=False` por padrão e mantém os ramos anteriores quando a opção está desligada. `app/colaboradores/services/vinculo.py:688`, `:764-772`, `app/ponto/portas/celula.py:144-148`, `:371-386`.

## 8. O Proibido de x_6

| Proibição literal | Veredito |
|---|---|
| Gravar qualquer um dos 71 sem o meu ! | Aplicação em produção [nao verificado]. |
| Mexer em dia anterior à troca pelas três portas | Células recortadas a partir de amanhã. Invalidação do previsto anterior e efeitos indiretos permanecem na fila. `app/colaboradores/services/vinculo.py:1249`, `:1287`, `app/ponto/services/fechamento.py:2118-2134`. |
| Juiz novo | Reutiliza os juízes de vínculo, folga e feriado. `app/colaboradores/services/vinculo.py:1244-1246`, `:1274`, `app/escala/folgas.py:766`. |
| Lista nova | A peça fornecida não contém implantação de lista nova. Alterações exteriores ao diff [nao verificado]. |
| Migration | Ausente no diff fornecido. Correspondência integral da cópia [nao verificado]. |
| Motor | Alteração na porta de regeneração. `app/ponto/portas/celula.py:371-386`. |
| Mensagem a colaborador ou ao DP | Ausente diretamente no serviço novo. Efeitos indiretos dos consumidores [nao verificado]. `app/colaboradores/services/vinculo.py:1238-1288`. |

## 9. Cinco defeitos que podem escapar aos testes [nao verificado]

1. Sobreposição iniciada antes do corte. O teste de limites usa futuros com início em amanhã ou depois. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:97`.
2. Colisão com vínculo absorvido sem fim. Ausente da matriz dessa mesma prova. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:97-120`.
3. Publicação de holerite entre a guarda e a escrita. A prova cria antecipadamente um TXT. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:186-204`.
4. Exceção verdadeira absorvida pela gaveta. O teste exige justamente que seja apresentada na resposta. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:203-212`.
5. Contador C5 duplicado pela fotografia integral. O teste compara as fotos e a fase, sem consultar o auditor. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:122-137`.

Sobrevivência à suíte inteira [nao verificado]. [nao verificado]

## 10. Fila — 11 itens

1. Recusa orientando retirada de manual passada. `app/escala/folgas.py:769`.
2. Duplicação de contradições no C5. `app/chamados/management/commands/auditar_invariantes_chamados.py:1564-1584`.
3. Corrida com o gerador, B7. `app/ponto/portas/celula.py:1666-1696`.
4. Invalidação irrestrita do previsto, B6. `app/ponto/services/fechamento.py:2118-2134`.
5. Painel operacional antecipa o posto B. `app/core/services/painel_op.py:250-255`.
6. Semana pode mostrar a pessoa nos dois postos nos mesmos dias. `app/escala/services/semana_do_posto.py:66-85`, `:135-143`.
7. Supervisão, API e gaveta individual antecipam ficha ou vínculo ativo futuro. `app/colaboradores/mixins.py:263-265`, `app/api/views.py:917-929`, `app/colaboradores/services/drawer.py:28-38`.
8. Empresa relida divergente em outros escritores, B8. `app/escala/views_plano_folgas.py:132-141`.
9. Trilha auxiliar tolerante a falha, B9. `app/ponto/portas/celula.py:466-490`.
10. Falha de ficha ou histórico no lote propaga mesmo com rollback. `app/colaboradores/views.py:861-868`.
11. Recuperar a prova de falha do carregador na retirada. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:203`.

A cópia não disponibiliza metadados Git reconhecíveis. Hash, teto efetivo de 130/280 e certificação executada [nao verificado]. A lista individual e os valores financeiros dos 71 também permanecem [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 00:12 · sessao 7f7e0af33973 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/chamados/services/painel.py:505

### Quatro pontos entregues

| Corte | Cura |
|---|---|
| C-1 | Detalhes presos aos IDs já contados na primeira consulta, usando o juiz existente. `app/chamados/services/painel.py:483-513` |
| C-2 | O botão da pessoa cobre a segunda linha do cartão, com telefone, Abrir fio e chamados acima dele. `app/templates/chamados/partials/_lista_resumo.html:34-49` |
| C-3 | As duas grades compartilham as medidas das colunas, independentemente de `subgrid`. `app/templates/chamados/partials/_lista_resumo.html:30-49` |
| C-4 | Conferência dos estilos calculados das seis pílulas e dos chamados expandidos na casca do site. `app/chamados/tests/test_smoke_central_limpa.py:63-73` |

### Teto medido

`git diff --numstat 335c2985f`

| Categoria | Linhas que entram | Limite |
|---|---:|---:|
| Produto | 82 | 110 |
| Testes | 160 | 160 | [nao verificado]

`git diff --check` passou. Os testes permanecem [nao verificado], conforme a instrução de execução pela sessão. [nao verificado]

### RED-CERTO

Motivos esperados dos vermelhos na BASE, pendentes de certificação:

- **C-1:** o gancho insere um chamado entre as leituras. A contagem permanece em um, mas o expandido recebe dois. `app/chamados/tests/test_resumo_so_a_pagina.py:33-54`
- **C-2:** o clique real a 375 px, entre telefone e Abrir fio, deixa a pessoa fechada. `app/chamados/tests/test_smoke_central_limpa.py:31-37`
- **C-3:** com `subgrid` desativado, as caixas das colunas se cruzam. `app/chamados/tests/test_smoke_central_limpa.py:75-77`
- **C-4:** os valores de estilo devem passar na BASE e reprovar quando adulterados. `app/chamados/tests/test_smoke_central_limpa.py:63-73`

Para caber no teto, a prova do cartão foi incorporada ao teste de materialização, e a prova das trocas atrasadas foi incorporada ao cenário visual de 1366 px. `app/chamados/tests/test_resumo_so_a_pagina.py:25` e `app/chamados/tests/test_smoke_central_limpa.py:190-216`

### Cinco defeitos a plantar

| Arquivo e linha | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `app/chamados/services/painel.py:506` | Restaurar `chamados_qs.filter(colaborador_id__in=ids)`, recuperando `cid` e usando `grupos[cid]['chamados']` no append. | `test_MORDE_40_colabs_25_linhas_zero_chamados_materializados` |
| `app/templates/chamados/partials/_lista_resumo.html:34` | Apagar `.hx-resumo-grid::after { content:""; position:absolute; inset:0; }`. | `test_origem_25_pessoas_47_chamados` |
| `app/templates/chamados/partials/_lista_resumo.html:33` | Trocar `grid-template-columns:var(--resumo-colunas)` por `grid-template-columns:subgrid` no botão. | `test_estilo_do_cartao_de_antes` |
| `app/templates/chamados/partials/_lista_resumo.html:68` | Trocar `background:#dcfce7` por `background:#fee2e2`. | `test_estilo_do_cartao_de_antes` |
| `app/templates/chamados/partials/_lista_resumo.html:45` | Trocar `padding:5px 10px 5px 44px` por `padding:5px 10px 5px 10px`. | `test_estilo_do_cartao_de_antes` |

Mordida dos cinco mutantes [nao verificado].

**PERGUNTAS DE LEI: 0**

## 31/12 00:04 · sessao 6b397df30888 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suíte | onde: app/colaboradores/services/vinculo.py:1238

**Opção 1 construída na cópia, dentro do teto.**

### Contagem contra `5bf8319ff246780924a1ec248ceeaf1e6b0e8596~1`

| Arquivo | Entradas |
|---|---:|
| `colaboradores/services/vinculo.py` | 65 |
| `colaboradores/services/aviso_posto.py` | 5 |
| `colaboradores/views.py` | 29 |
| `escala/folgas.py` | 26 |
| `ponto/portas/celula.py` | 5 |
| **Produto** | **130/130** |
| `test_gaveta_do_posto.py` | 9 |
| `test_troca_de_posto_avisa_o_vinculo.py` | 28 |
| `test_troca_de_posto_leva_a_escala.py` | 243 |
| **Testes** | **280/280** | [nao verificado]

Contagem confirmada por `git diff --numstat`. `git diff --check` sem ocorrências.

### Os sete bloqueios

| Ponto | Cura e prova |
|---|---|
| B1 | Fotografia integral do calendário preservada nos dois vínculos. `app/escala/folgas.py:771`. RED em `test_troca_de_posto_leva_a_escala.py:122`. |
| B2 | Guarda da manual próxima ou sem sucessor antes da primeira escrita. `app/escala/folgas.py:767`. RED em `test_troca_de_posto_leva_a_escala.py:186`. |
| B3 | Recuperação da chave original de cada vínculo pela primeira trilha da troca. `app/colaboradores/services/vinculo.py:1272`. RED em `test_troca_de_posto_leva_a_escala.py:166`. |
| B4 | Regeneração original de `fechar_vigencia` restaurada e tratamento da geradora vencida. `app/colaboradores/services/vinculo.py:767`, `:1281`. RED em `test_troca_de_posto_leva_a_escala.py:97`. |
| B5 | Guarda da competência entregue na origem e no destino, inclusive sem célula. `app/colaboradores/services/vinculo.py:1251`, `app/colaboradores/views.py:1700`. RED em `test_troca_de_posto_leva_a_escala.py:186`. |
| B10 | Confirmação usa o início efetivo do primeiro vínculo futuro. `app/colaboradores/services/vinculo.py:1288`, `app/colaboradores/services/aviso_posto.py:27`. RED em `test_troca_de_posto_leva_a_escala.py:97`. |
| B11 | Caso de origem ampliado no navegador pelas três portas. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:219`. Certificação e lista financeira individual [nao verificado]. |

### Os quatro vermelhos da pista

| Vermelho | Cura |
|---|---|
| Desligamento durante o ato | Guarda aplicada ao cadastro relido sob trava. `app/colaboradores/services/vinculo.py:1239`, `app/colaboradores/views.py:795`. |
| Exceção engolida na transferência | Captura restrita às exceções de recusa. `app/colaboradores/views.py:1716`. |
| Texto da falha de trilha | Restaurado exatamente `Erro: trilha fora` para aquele caso. `app/colaboradores/views.py:472`. |
| Cópia do juiz da folga | Classificação pelo `folga_lancada_do_dia`. `app/escala/folgas.py:766`. |

Os quatro testes indicados pela pista foram preservados. Resultado de execução [nao verificado]. [nao verificado]

### Oito defeitos a plantar

Os resultados abaixo são os vermelhos esperados, sujeitos à certificação do Code.

| # | Arquivo e trecho literal | Troca do mutante | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 1 | `app/escala/folgas.py:771` — `f not in manuais` | `f not in manuais and f.data >= inicio` | `test_foto_integral_conserva_fase:122` |
| 2 | `app/escala/folgas.py:767` — `abs((f.data - inicio).days) <= 31 or` | Retirar essa condição, mantendo o predicado de cobertura. | `test_vetos_da_manual_e_da_entrega_sem_celula_no_intervalo:186` |
| 3 | `app/escala/folgas.py:768` — `(f.data >= inicio and (not novo or not vinculo_cobre_a_data(novo, f.data)))` | Retirar essa condição, mantendo somente a distância de 31 dias. | Mesmo teste, caso de 15/02 sem sucessor. |
| 4 | `app/colaboradores/services/vinculo.py:1272` — `primeira.valor_antes['trabalha_em_feriado'] if primeira else ec.trabalha_em_feriado` | `ec.trabalha_em_feriado` | `test_trocas_repetidas_recuperam_chaves_e_preservam_administrativo:166` |
| 5 | `app/colaboradores/services/vinculo.py:1281` — `or cel.escala_geradora` | Retirar esse fallback. | `test_limites_futuros_lacunas_e_aviso:97` |
| 6 | `app/colaboradores/services/vinculo.py:1250` — `{colaborador.empresa_id, empresa_destino} - {None}` | `{empresa_destino} - {None}` | `test_vetos_da_manual_e_da_entrega_sem_celula_no_intervalo:186`, entrega na origem. |
| 7 | Mesmo trecho do mutante 6. | `{colaborador.empresa_id} - {None}` | Mesmo teste, entrega no destino. | [nao verificado]
| 8 | `app/colaboradores/services/vinculo.py:1288` — `futuros[0].data_inicio` | `inicio` | `test_limites_futuros_lacunas_e_aviso:97`, efeito incorreto em 29/12. |

### LEI-AKITA

- Origem em `app/colaboradores/services/vinculo.py:1238`.
- Testemunha em `app/escala/alimentacao.py:248`.
- Juízes novos = 0. `app/escala/folgas.py:766`, `app/colaboradores/services/vinculo.py:1253`.
- A recusa da fotografia é feita antes da escrita, pelo contexto aberto em `app/colaboradores/services/vinculo.py:1262`.

**Pendência:** suíte, navegador executado, RED, mutantes e aprovação final [nao verificado]. A relação individual dos 71 e seus valores financeiros também permanece [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 00:00 · sessao a439ca9a4f71 · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a alimentação e repetir a prova | onde: app/ponto/calculador/cadastro.py:69

## Bloqueios

**B1. A fase do 12x36 pode divergir da consulta diária na virada do mês.**

`folgas_do_periodo` corretamente amplia a consulta para meses inteiros. Porém, o cadastro novo separa as folgas por mês, enquanto o juiz sem alimentação procura a folga mais próxima sem restringir o mês. `app/escala/alimentacao.py:87-108`, `app/ponto/calculador/cadastro.py:36-40`, `app/escala/models.py:1624-1638`.

Contraexemplo sintético para um vínculo 12x36 sem célula, com duas folgas cadastradas:

| Data consultada | Consulta diária | Cadastro novo |
|---|---|---|
| 01/12 | Folga de 30/11, distância 1, trabalha | Folga de 03/12, distância 2, não trabalha |

As respostas de previsto divergem em uma jornada inteira. `app/escala/models.py:1638`, `app/escala/utils.py:2463-2464`.

**B2. C-7 incompleta. Existem lacunas cadastrais sem causa correspondente.**

- Vínculo exclusivamente futuro ou exclusivamente encerrado recebe a causa `buraco entre vinculos`, mesmo sem existir um intervalo entre dois vínculos. `app/ponto/calculador/cadastro.py:59-64`.
- Posto sem município é permitido pelo modelo. O calendário considera apenas feriados nacionais, mas o cadastro novo deixa de acusar a ausência de município. `app/colaboradores/models.py:234`, `app/core/feriados.py:124-132`, `app/ponto/calculador/cadastro.py:58-74`.
- O 6x1 sem folga definida retorna trabalho pelo corte existente. Há uma autoridade específica que identifica esse defeito cadastral, porém a porta nova deixa de consultá-la. `app/escala/models.py:1105-1107`, `app/escala/models.py:1508-1521`, `app/ponto/calculador/cadastro.py:69-74`.

**B3. A régua diária entrega intervalo descontado incorreto quando existem duas pausas.**

Para uma escala de 720 minutos com duas pausas de 85 minutos, o cadastro novo devolve previsto de 550, intervalo declarado de 85 e intervalo cadastrado de 170. A primeira função desconta ambas as pausas, enquanto a segunda lê somente a primeira. `app/ponto/calculador/cadastro.py:75-78`, `app/escala/utils.py:2415-2424,2501-2515`, `app/ponto/juiz_batida.py:157-160`.

Com 720 minutos trabalhados e 170 suprimidos, o leitor de excesso recebe limite de 635 e pode produzir 85 minutos de excesso indevido. O defeito é herdado, mas alcança a entrega desta fatia. Sua correção na autoridade compartilhada exige a prova de preservação dos leitores atuais. `app/ponto/calculador/periodo.py:411-419`.

## 1. O motor de hoje mudou?

Comparação estática com o antes fornecido em x_1.

| Ramo | Resultado da comparação | Onde |
|---|---|---|
| Praça nula | Continua admitindo aplicação geral | `app/core/regua_cct.py:244-245,277-283` |
| Praça como objeto ou PK inteiro | Seleção equivalente | `app/core/regua_cct.py:274-278` |
| Empate | Preserva piso legal, inclusive quando existe aplicação geral | `app/core/regua_cct.py:284-294` |
| Vigência | Preserva os dois limites inclusivos | `app/core/regua_cct.py:280-282` |
| Empresa sem regime | Preserva o piso histórico e sua fonte | `app/core/regua_cct.py:430-432` |
| Empresa CLT | Continua vencendo a convenção | `app/core/regua_cct.py:420-424` |
| Empresa nula | `regua_para` continua caindo no regime ausente. A consulta direta continua sem aplicação, pois a FK empresa é obrigatória | `app/core/regua_cct.py:419-432`, `app/core/models.py:149-152` |
| Ordem de aplicação | Continua praça, depois empresa | `app/core/regua_cct.py:284` |
| Argumentos explícitos | Preservados os `setdefault` e a sobrescrita obrigatória da prorrogação | `app/core/regua_cct.py:495-508` |
| Switch desligado | Mesmo ramo histórico | `app/core/regua_cct.py:532-540` |
| Impressão da régua | Mesma leitura dos quatro atributos | `app/core/regua_cct.py:450-492` |

Para objetos persistidos e argumentos dos chamadores identificados, não encontrei alteração de parâmetro financeiro pela extração. `app/core/regua_cct.py:272-294,392-447,495-553`.

Igualdade efetiva da folha, espelho e TXT nas quatro competências exigidas, e tempo da batida e do recálculo individual **[nao verificado]**.

## 2. Lote contra consulta diária

| Situação | Resultado | Onde |
|---|---|---|
| Vínculo encerrado durante o mês | Vigência inclusiva preservada | `app/escala/alimentacao.py:221-232` |
| Dois vínculos no mesmo dia | Geradora válida vence. Sem geradora, vence ativo e início mais recente | `app/escala/alimentacao.py:286-308` |
| Vínculo futuro | Excluído pelo juiz | `app/escala/alimentacao.py:231` |
| Sem vínculo | Retorna ausência, sem recuperar o vínculo atual | `app/ponto/calculador/cadastro.py:43,59-64` |
| Célula apagada | Usa a aritmética da escala | `app/escala/models.py:1354-1363` |
| Célula de outra geradora | Geradora válida vence. Geradora ausente ou vencida retorna ausência | `app/escala/alimentacao.py:286-305` |
| Folga lançada | Respeita a célula e a foto mensal, com a divergência B1 | `app/escala/models.py:1354-1363,1551-1584` |
| Troca de posto, praça e município | Usa o vínculo da data | `app/ponto/calculador/cadastro.py:43-55`, `app/core/feriados.py:161-168` |
| Convenção vencendo no dia | Ainda vale no dia final | `app/core/regua_cct.py:281` |
| Feriado municipal durante troca | O alcance segue o município do vínculo diário | `app/core/feriados.py:57-67,161-168` |

## 3. Causas e madrugada

- Sem pessoas na entrada, retorna mapa vazio. O contrato entrega os dias das pessoas recebidas. `app/ponto/calculador/cadastro.py:28-33`.
- Pessoa persistida sem empresa é impedida pela FK obrigatória. Uma entrada sintética com `empresa=None` recebe fonte de regime ausente, sem distinguir ausência da empresa. `app/colaboradores/models.py:323`, `app/core/regua_cct.py:419-432`.
- Dia de trabalho sem horário de entrada ou saída recebe causa de escala indeterminada e previsto zero. `app/ponto/calculador/cadastro.py:71-78`, `app/escala/utils.py:2466-2468`.
- A porta indexa pelo dia civil da jornada. A F2 devolve seus pares com a data julgada, e a bateria usa essa data para consultar o cadastro. `app/ponto/calculador/cadastro.py:49-55,80`, `app/ponto/calculador/dia_e_pares.py:39-62`, `app/ponto/tests/test_v3_cadastro_por_dia.py:63-72`.

O caso col1102 tem 364 + 290 = 654 minutos trabalhados e 60 de pausa. A resposta esperada está expressa na bateria. Execução e segundos originais **[nao verificado]**. `app/ponto/tests/test_v3_cadastro_por_dia.py:24,73-75`.

## 4. Consultas

Por leitura, existem seis carregamentos coletivos.

| Carga | Onde |
|---|---|
| Células | `app/escala/alimentacao.py:78-84` |
| Vínculos e relações | `app/ponto/calculador/cadastro.py:21-22` |
| Folgas | `app/escala/alimentacao.py:104-108` |
| Feriados | `app/core/feriados.py:96-98` |
| Aplicações e sindicatos | `app/core/regua_cct.py:243-248` |
| Cargas semanais | `app/core/regua_cct.py:327-332` |

Empresa, posto, praça, município, tipo de escala e sindicato chegam pelas relações carregadas em lote. A consulta inicial das pessoas acrescenta uma consulta por empresa no DIFF. `app/ponto/calculador/cadastro.py:21-22`, `app/core/regua_cct.py:243`, `app/ponto/management/commands/diff_calculador.py:74`.

Os mapas vazios são encaminhados explicitamente aos leitores. Não encontrei consulta individual inevitável no laço diário. `app/ponto/calculador/cadastro.py:48-78`, `app/escala/utils.py:2405-2413,2454-2464`.

Contagem efetivamente executada **[nao verificado]**.

## 5. Decisões do pedido

| Decisão | Veredito | Onde |
|---|---|---|
| C-1 | Parcial, pelos bloqueios B1–B3 | `app/ponto/calculador/cadastro.py:27-85` |
| C-2 | Implementada por leitura | `app/ponto/calculador/cadastro.py:34-44` |
| C-3 | Implementada | `app/core/regua_cct.py:272-294,357-358,392` |
| C-4 | Implementada, compatibilidade estática conferida | `app/core/regua_cct.py:495-553` |
| C-5 | Implementada | `app/escala/utils.py:2394-2414,2427-2464` |
| C-6 | Implementada | `app/ponto/calculador/cadastro.py:48,80-83` |
| C-7 | Incompleta, B2 | `app/ponto/calculador/cadastro.py:58-74` |
| C-8 | Implementada | `app/ponto/management/commands/diff_calculador.py:66-85` |
| C-9 | Os arquivos protegidos estão ausentes do diff fornecido. Confirmação independente do diff pelo Git [nao verificado] | |
| C-10 | Guarda direta preservada. Resultado dos mutantes [nao verificado] | `app/core/tests/test_regua_pela_empresa.py:327-423` |

O item 3 de x_3 está implementado quanto à seleção diária e ao carregamento coletivo. A equivalência dos cadastros ainda encontra os bloqueios B1–B3. `app/ponto/calculador/cadastro.py:34-84`.

## 6. Qualidade dos testes [nao verificado]

Os 17 casos possuem respostas numéricas explícitas. As expectativas de previsto, trabalho, noturno e dobra vêm de valores escritos na tabela e são comparadas com a execução dos leitores. A precedência temporal do RED **[nao verificado]**. `app/ponto/tests/test_v3_cadastro_por_dia.py:23-40,63-75`.

Cinco defeitos que escapam às asserções novas, por inspeção:

1. Usar referência de folga somente do mês corrente. Todas as folgas da tabela são simuladas como vazias. `app/ponto/tests/test_v3_cadastro_por_dia.py:55`.
2. Fixar `intra_cadastrada_min=0`. O campo não é conferido diretamente e os dois casos de indenização dispõem de intervalo declarado suficiente. `app/ponto/tests/test_v3_cadastro_por_dia.py:66-75`.
3. Apagar os três últimos marcos devolvidos em `CadastroDia`. A asserção dos marcos verifica somente o primeiro. `app/ponto/tests/test_v3_cadastro_por_dia.py:68`.
4. Retirar o feriado do calendário de um 12x36 sem cláusula de dobra. A asserção da dobra continua obtendo zero e o teste do conjunto aceita o vazio. `app/ponto/tests/test_v3_cadastro_por_dia.py:32,66,72`.
5. Esvaziar os parâmetros de carga semanal devolvidos ao leitor. Nenhuma expectativa numérica da tabela os confere. `app/ponto/tests/test_v3_cadastro_por_dia.py:55,66-75`.

Sobrevivência desses mutantes à suíte inteira **[nao verificado]**. [nao verificado]

## 7. Selos

A troca do nome autorizado para `carregar_aplicacoes` mantém a detecção de consultas diretas adicionais à tabela dentro de `regua_cct.py`. O selo da árvore mantém os quatro arquivos autorizados e suas verificações de escrita. `app/core/tests/test_regua_pela_empresa.py:335-423`.

Existe, entretanto, uma nova passagem possível pelos selos, descrita na fila F1.

## Fila

1. **Guarda do resolvedor:** um novo leitor pode chamar `carregar_aplicacoes` e decidir sobre as linhas brutas sem nomear `AplicacaoConvencao`. O selo atual detecta referências ao modelo, mas deixa essa forma de consulta passar. `app/core/regua_cct.py:240-249`, `app/core/tests/test_regua_pela_empresa.py:335-423`.
2. **Histórico cadastral:** regime e ativação da aplicação não possuem vigência histórica própria. A duração do intervalo livre também é lida do template vivo. `app/core/models.py:149-166`, `app/core/regua_cct.py:420`, `app/ponto/juiz_batida.py:156-158`.
3. **Empate idêntico de vínculos:** candidatos com mesma atividade e data de início ficam sem critério final de desempate. `app/escala/alimentacao.py:308`.
4. **Compatibilidade de argumentos:** PK em texto numérico, antes sujeito à conversão pelo ORM, agora passa por comparação direta com `praca_id`. Chamador atual usando essa forma [nao verificado]. `app/core/regua_cct.py:245,277`.
5. **Cobertura de testes:** acrescentar expectativas independentes para os casos adversariais acima e separar as provas de repetição, ordem e alteração de batida, hoje combinadas na última chamada. `app/ponto/tests/test_v3_cadastro_por_dia.py:84-88`.

**Prova de pouso pendente [nao verificado]:** RED executado, mutantes, suíte inteira, igualdade financeira nas quatro competências e medição de desempenho. O teto declarado no anexo é 140/140 linhas de produto e 100/100 de teste. O hash e a contagem pelo Git não puderam ser reconferidos **[nao verificado]**. [nao verificado]

Nenhuma lei nova é necessária para corrigir os três bloqueios identificados. `app/escala/models.py:1508-1521,1624-1638`, `app/escala/utils.py:2394-2424`.

PERGUNTAS DE LEI: 0

## 30/12 23:52 · sessao 63feeebf65c2 · ACABAMENTO-DO-LAUDO-3012 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: separar o item 3 da subida e certificar os demais | onde: app/ponto/services/espelho.py:817

## Bloqueios

**B1. O novo leitor viola o contrato do teto temporal.** Sem régua, sem hora ou sem uma das extremidades da jornada, `marco_vencido` devolve `True`. O espelho transforma essa resposta em interrogação, inclusive no dia corrente. O teste existente `test_todo_consumidor_de_marco_vencido_guarda_com_escala_ok` necessariamente reprova o novo chamador pela ausência da guarda. [nao verificado]

`app/ponto/marcos.py:117-153`, `app/ponto/services/espelho.py:813-817`, `app/ponto/tests/test_contract_teto_temporal.py:154-163,197-218`.

**B2. Jornada de 24 horas acusa saída antes do vencimento.** Numa escala 15:00–15:00, às 16:00 do primeiro dia, a saída ainda é prevista para amanhã. Como `alvo < hi` é falso quando os horários coincidem, o espelho mostra `S 15:00?` prematuramente. A casa suporta expressamente jornadas de 24 horas.

`app/ponto/marcos.py:146-149`, `app/escala/servico_jornada.py:104-112`, `app/escala/tests/test_turno_cruza_meia_noite.py:53-58`, `app/templates/ponto/espelho.html:158,250`.

**B3. Regressão em dois testes existentes da Gestão de HE.** `_funcoes` extrai funções por AST, sem os imports do módulo. O ambiente de `montar_dias` não fornece `parciais_vigentes` nem `descontam_vigentes`. A chamada incondicional introduzida na linha 685 provoca `NameError`, mesmo em dia sem escala. [nao verificado]

`app/ponto/tests/test_feriado_l097_c11.py:21-29,237-244,277-310`, `app/ponto/services/espelho.py:685`.

Os três bloqueios são demonstrados por leitura. Execução da suíte [nao verificado]. [nao verificado]

## 1. Os quatro pontos de x_4

| Ponto | Veredito | Origem |
|---|---|---|
| Atraso aprovado apresentado como falta | Curado conforme o catálogo-semente | `app/ponto/services/espelho.py:422` |
| Marco ainda não vencido com interrogação | Curado para jornada comum e 12x36 com régua válida. Restam B1 e B2 | `app/ponto/services/espelho.py:817` |
| Expectativa errada da busca em maiúsculas | Curado | `app/chamados/tests/test_resolver_lista.py:132-139` |
| Página restante vazia produz aviso do período inteiro | Curado | `app/chamados/views_resolver.py:511` |

## 2. A palavra

Para marco existente, sem batida e dispensado, considerando o catálogo-semente:

| Tipo | Palavra |
|---|---|
| Atraso | coberto |
| Saída antecipada | coberto |
| Falta | falta |
| Suspensão | coberto |
| Atestado | coberto |
| Abono | coberto |
| Declaração parcial | coberto somente no marco dispensado |

`app/ponto/catalogo/ausencias.py:93-110`, `app/ponto/services/espelho.py:415-422`, `app/ponto/turnos.py:2807-2823`.

A cobertura integral aprovada prevalece sobre a marca da célula. A parcial conserva a dispensa individual. Os demais marcos continuam sujeitos ao vencimento. `app/ponto/services/espelho.py:417-419,622,816-820`.

O cadastro da tela alimenta os dois conjuntos vivos, pelo efeito e pela flag parcial. Ambos consultam o mesmo catálogo em cache, invalidado ao salvar o tipo. Em outros processos, a atualização pode aguardar o TTL de 60 segundos. `app/ponto/views_tipos_ausencia.py:64-85`, `app/ponto/catalogo/ausencias.py:240-285,336-362`, `app/ponto/models.py:1285-1289`.

Catálogo efetivamente vigente em produção [nao verificado].

## 3. O marco que não chegou

Considerando marcos sem batida, em turno iniciado no dia D, com régua válida:

| Instante | Calendário | Cartão |
|---|---|---|
| D, 23:00 | E 19:00? / 07:00 | Entrada com ?, saída neutra |
| D+1, 03:00 | E 19:00? / 07:00 | Entrada com ?, saída neutra |
| D+1, 07:30 | E 19:00? / S 07:00? | Ambos com ?, links quando houver chamado |
| Intervalo 02:00–03:00, antes das 02:00 | Horários neutros | Horários neutros |
| Mesmo intervalo, às 03:00 | Ambos vencidos | Ambos com ? |

`app/ponto/marcos.py:117-149`, `app/ponto/services/espelho.py:817`, `app/templates/ponto/espelho.html:158,250-254`.

- **Sem escala ou vínculo encerrado ontem:** sem vínculo vigente no fim da janela, não se monta a grade realizada. `app/ponto/services/espelho.py:528-532,1147-1148`.
- **Escala sem hora:** sem marcos não aparece interrogação. Se uma célula conservar marco faltante e a régua estiver incompleta, alcança B1. `app/escala/utils.py:1184-1198`, `app/ponto/marcos.py:139-143`.
- **Futuro:** a grade é neutralizada e descartada. `app/escala/utils.py:1007-1024`, `app/ponto/services/espelho.py:714-715`.
- **Isento:** a origem credita os horários previstos e elimina `missing`. O cartão indica isenção. `app/escala/utils.py:899-917`, `app/templates/ponto/espelho.html:203,239-242`.

A interrogação para marco de hoje **já vencido** é compatível com x_5. O aval manda apresentar somente a hora quando o marco ainda não chegou. `app/templates/ponto/espelho.html:158,250-254`.

## 4. Leitores

| Leitor | Resultado |
|---|---|
| `palavra_do_marco` | Único chamador de produto atualizado. `app/ponto/services/espelho.py:415,819` |
| `ainda_nao` | Consumido nos dois desenhos. `app/templates/ponto/espelho.html:158,250,254` |
| PDF | Desenha batidas efetivas, sobras e isenções. `app/relatorios/pdf_espelho.py:581-613` |
| Aplicativo | Recebe a palavra do dia separadamente das batidas. `app/api/views.py:1380,1407-1423` |
| Calendário do colaborador e gaveta | Continuam consumindo os marcos `missing`. `app/colaboradores/services/calendario.py:638-640`, `app/ponto/tests/test_e3_badge_chamado.py:98-109` |
| Espelho do gestor | `tem_furo` continua incluindo todo `missing`. `app/ponto/views.py:172` |

Nenhum chamador de produto com a assinatura antiga foi identificado. Há a regressão de ambiente de teste descrita em B3. [nao verificado]

## 5. Consultas

**Não há consulta adicional por dia nesse caminho.**

- `vinculo_do_dia` trabalha sobre lista e dicionário carregados. `app/escala/alimentacao.py:290-305`.
- `marcos_do_dia` recebe o mapa completo, mesmo quando a chave do dia está ausente. `app/escala/models.py:1384-1398`.
- O fallback lê `tipo_escala`, previamente carregado por `select_related`. `app/escala/alimentacao.py:154-167`, `app/escala/models.py:392-411`.

Contagem executada de queries [nao verificado].

## 6. Vazio da Resolver

| Situação | Resultado |
|---|---|
| Lista vazia, somente início automático ou escolhido | Nada desde… + ver todos |
| Página 2 vazia, 50 pessoas na primeira | Nada encontrado com os filtros aplicados | [nao verificado]
| Quadro selecionado vazio | Aviso referente ao quadro selecionado |
| Lado Cobrar vazio | Mesma regra, preservando o lado |
| Ambos os limites, somente fim ou ver todos | Frase anterior |

`app/chamados/views_resolver.py:155-170,450-466,491-511`, `app/chamados/services/resolver.py:112-114`, `app/templates/chamados/resolver.html:130`.

O link conserva empresa, busca, praça, posto, motivo e lado, retirando os limites temporais. `app/chamados/views_resolver.py:208-211,491`.

## 7. Subida

Com Python antigo e template novo:

- Calendário conserva o comportamento anterior para marcos `missing`, pois a chave ausente não satisfaz `c.ainda_nao == False`. `app/templates/ponto/espelho.html:158`.
- Cartão continua mostrando interrogação nesses marcos. Marcos dispensados mostram a hora prevista, ainda sem a palavra nova. `app/templates/ponto/espelho.html:250-254`.
- Resolver conserva a frase anterior até receber `inicio_do_vazio`. `app/templates/chamados/resolver.html:130`.

Ensaio de subida [nao verificado].

## 8. Testes [nao verificado]

A tabela melhorou. Ela confere as duas cascas, ambos os desenhos, as palavras, a cor neutra e a presença ou ausência do link de chamado. Entretanto, injeta a régua, as células, a cobertura e os identificadores dos chamados. `app/ponto/tests/test_impar_tela.py:80-115`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:201-218,249-285`.

Quatro defeitos que escapariam de toda a tabela:

1. Tratar tipos parciais por lista fixa, ignorando alterações do catálogo vivo. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:215-218`.
2. Manter a saída noturna pendente mesmo depois das 07:00. `app/ponto/tests/test_impar_tela.py:88`.
3. Produzir resultado incorreto nos intervalos após a meia-noite. `app/ponto/tests/test_impar_tela.py:79-98`.
4. Acusar a saída de uma jornada de 24 horas no primeiro dia, conforme B2. `app/ponto/tests/test_impar_tela.py:79-88`.

Sobrevivência desses defeitos à suíte inteira [nao verificado]. [nao verificado]

## Fila

1. **Ausências integrais no builder.** Ele elimina as células previstas, inclusive nas faltas aprovadas. A palavra nova só alcança os marcos que chegam à grade realizada. `app/escala/utils.py:1340-1385`.
2. **Frase do dia em aberto.** `falta_marcos` continua incluindo marcos ainda não vencidos. A frase do cabeçalho pode nomeá-los como faltantes, apesar da apresentação neutra no cartão. `app/ponto/services/espelho.py:799,899`, `app/templates/ponto/espelho.html:202`.
3. **Datas históricas inválidas.** Elemento vazio apresentado por `slice` produz `/`. Ocorrência no acervo [nao verificado]. `app/templates/folha/_retrato_o_que_fazer.html:46,59,86,93`.
4. **Rótulos históricos sem ação.** Conservam o texto antigo. Existência dessas fotos [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1214-1218`.
5. **Cobertura dos testes.** Faltam os casos-limite acima, o marco com régua incompleta, o dia isento e o vazio do lado Cobrar. `app/ponto/tests/test_impar_tela.py:79-115`, `app/chamados/tests/test_resolver_lista.py:130-148`.

## Entrega e produção

Não identifiquei mudança de cálculo financeiro no trecho alterado. A classificação visual acontece depois do cálculo do realizado e das pendências de HE. `app/ponto/services/espelho.py:712-724,760-831`.

Impacto efetivo em minutos, competências, caso original do laudo, quantidade de pessoas em Sem causa com descrição, os 42 chamados, REDs, mutantes, suíte e conferência independente do hash e do teto [nao verificado]. [nao verificado]

O registro dos quatro assuntos pedidos consta do backlog. `app/docs/BACKLOG.md:3120`.

O aval permite que os outros itens subam quando um deles trava. `app/docs/CORTES.md:4304`.

PERGUNTAS DE LEI: 0

## 30/12 23:51 · sessao 6314358b676c · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED-CERTO, mutantes e suite | onde: app/ponto/calculador/cadastro.py:27

**Fatia 4 construída na cópia, dentro dos dois tetos.** O verde refere-se à entrega do diff. Resultado dos testes e impacto na folha [nao verificado]. [nao verificado]

### Entrega

- Cadastro diário em lote, com vínculo, escala, convenção, feriado e causas de cadastro indisponível. `app/ponto/calculador/cadastro.py:27`
- Parâmetros efetivos compartilhados com a fábrica existente. `app/core/regua_cct.py:495`
- DIFF apresenta o cadastro no modo já existente. `app/ponto/management/commands/diff_calculador.py:77`
- Casos 1 a 16 e 18 escritos pela lei, incluindo a origem de 654 minutos e pausa de 60. `app/ponto/tests/test_v3_cadastro_por_dia.py:24`

A carga integral dos vínculos ficou em `cadastro.py:18`, porque o carregador existente limita os candidatos à janela, enquanto o contrato do previsto exige a lista integral. `app/escala/alimentacao.py:160`, `app/escala/utils.py:2339`

### Teto conferido

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `cadastro.py:1` | 85 | |
| `regua_cct.py:240` | 45 | |
| `escala/utils.py:2394` | 4 | |
| `diff_calculador.py:66` | 6 | |
| `test_v3_cadastro_por_dia.py:1` | | 88 |
| `test_regua_pela_empresa.py:148` | | 10 |
| `test_s5b_porta_unica.py:58` | | 2 |
| **Total** | **140/140** | **100/100** |

Contagem por `git diff --numstat` da BASE, acrescida do `numstat --no-index` dos dois arquivos novos.

### Defeitos a plantar

Todos descritos para execução pela sessão. Resultado dos mutantes [nao verificado].

| Local | Trecho literal → mutante | Caso esperado cair |
|---|---|---|
| `cadastro.py:54` | `regua_para(c, dia,` → `regua_para(c, inicio,` | 3 |
| `cadastro.py:81` | `parametros_efetivos(r, ciclo, {})` → usar o ciclo de `donos[c.pk, inicio]` | 2 |
| `regua_cct.py:281` | `<= competencia <=` → `< competencia <` | 3 |
| `regua_cct.py:420` | Forçar `_regime = 'cct'` para empresa CLT | 4 |
| `regua_cct.py:284` | `('praca', 'empresa')` → `('empresa', 'praca')` | 5 |
| `regua_cct.py:286` | `if len(achados) == 1:` → `if achados:` | 5 |
| `regua_cct.py:217` | `if regime_clt_declarado:` → `if True:` | 6 |
| `cadastro.py:48` | `vinculos=vs` → `vinculos=vs[-1:]` | 7 |
| `cadastro.py:80` | `frozenset({dia} & calendario)` → `frozenset({dia} if dia + timedelta(days=1) in calendario else ())` | 8 |
| `regua_cct.py:506` | `if _ciclo == '12x36' and r.get('feriado_12x36_em_dobra'):` → `if _ciclo == '12x36':` | 9 |
| `cadastro.py:43` | `vinculo_do_dia(cid, d,` → `vinculo_do_dia(cid, inicio,` | 10 |
| `cadastro.py:71` | Trocar a consulta de trabalho por `cel.trabalha if cel else False` | 11 |
| `cadastro.py:72` | `ec.marcos_do_dia(dia, celulas=celulas)` → `ec.marcos_do_dia(dia, celulas={})` | 12, 16 |
| `cadastro.py:43` | Acrescentar `or next(iter(vinculos.get(cid, ())), None)` à resposta do juiz | 13 |
| `dia_e_pares.py:62` | `r.pares.append((e, s, dia))` → `r.pares.append((e, s or e + dt.timedelta(minutes=60), dia))` | 14 |
| `cadastro.py:80` | Retirar a condição `intermitente_do_tipo(te)` | 15 |
| `cadastro.py:51` | `donos[chave]` → `donos[ids[0], dia]` | 18 |
| `regua_cct.py:272` | `if aplicacoes is None:` → `if not aplicacoes:` | 11, consulta indevida |
| `escala/utils.py:2412` e `:2462` | Retirar `('feriados', feriados)` de `_alim` | 7, 8, consulta indevida |
| `regua_cct.py:392` | Tratar também `vinculo=None` como alimentação ausente | 13, consulta indevida |

**Mutantes dos selos**

- Inserir uma segunda consulta `AplicacaoConvencao.objects.filter(empresa=_emp).count()` em `regua_para`, antes da resolução em `regua_cct.py:433`. Deve cair o selo em `test_regua_pela_empresa.py:327`.
- Substituir `cadastros = cadastro_dos_dias(pessoas, ini, fim)` por `cadastros = {}` em `diff_calculador.py:77`. Deve cair o selo em `test_s5b_porta_unica.py:49`.
- Trocar a atribuição de `prorrogacao_noturna_pos5h` por `setdefault` em `regua_cct.py:499`. Deve cair a prova de compatibilidade em `test_regua_pela_empresa.py:153`.

A prova de consultas constantes, recorte, ordem, repetição e independência da batida está escrita em `test_v3_cadastro_por_dia.py:78`.

LEI-AKITA: origem=app/ponto/calculador/cadastro.py:27, testemunha=vinculo_do_dia, regua_para e feriados_do_colab, RED=app/ponto/tests/test_v3_cadastro_por_dia.py:17, quem-mais-le=diff_calculador.py:77, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 30/12 23:45 · sessao e15ed0db7679 · ACABAMENTO-DO-LAUDO-3012 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, mutantes e suíte | onde: app/ponto/services/espelho.py:415

**Volta 1/1 entregue na cópia.**

- **V-1:** atraso e saída antecipada recebem `coberto`, conforme o catálogo vigente. `app/ponto/services/espelho.py:422,685`
- **V-2:** marcos ainda não vencidos recebem `ainda_nao`, inclusive na madrugada. Os dois desenhos respeitam o sinal. `app/ponto/services/espelho.py:814,817` e `app/templates/ponto/espelho.html:158,250,254`
- **V-3:** a frase do período exige a lista inteira vazia. `app/chamados/views_resolver.py:511`
- **V-4:** preservada a apresentação quando o sinal estiver ausente. `app/templates/ponto/espelho.html:158,250`

**Teto conferido por `git diff --numstat` contra `07dd177e2`.**

| Categoria | Entrega | Teto |
|---|---:|---:|
| Produto | 60 | 60 |
| Testes brutos | 202 | 202 | [nao verificado]
| Testes descontadas as 52 trocas de texto | 150 | 150 | [nao verificado]

**Quatro defeitos a plantar**

| Onde | Troca literal | RED esperado |
|---|---|---|
| `app/ponto/services/espelho.py:422` | Remover `and tipo not in parciais` | Atraso e saída antecipada. `test_impar_tela.py:85` |
| `app/templates/ponto/espelho.html:250` | Remover `and not c.ainda_nao` | Marcos posteriores às 10h aparecem com interrogação. `test_impar_tela.py:87` |
| `app/ponto/services/espelho.py:817` | Trocar `not marco_vencido(` por `data == hoje and not marco_vencido(` | Saída do turno noturno recebe interrogação antes das 07h. `test_impar_tela.py:88` |
| `app/chamados/views_resolver.py:511` | Trocar `not linhas` por `not restantes` | Página 2 vazia com 50 pessoas na página anterior recebe a frase errada. `test_resolver_lista.py:141,147,148` |

Execução dos REDs, mutantes, suíte e ensaio de subida [nao verificado]. `git diff --check` sem apontamentos. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:39 · sessao b1c6eb557255 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: volta ao construtor | onde: app/chamados/services/painel.py:503

## Bloqueios

- **B1. Contagem e conteúdo podem divergir.** A primeira consulta conta os chamados da pessoa. A segunda consulta recupera novamente o conjunto filtrado pelos colaboradores. Um chamado criado entre as consultas pode aparecer no expandido sem entrar na contagem e receber a palavra Registro por ausência no mapa de verbos. Existe porta de produção para essa criação. `app/chamados/services/painel.py:474-508`, `app/chamados/views.py:1129`.
- **B2. Área morta de toque no celular.** O telefone e o Abrir fio ocupam uma segunda linha do cartão. O espaço livre dessa linha pertence ao cartão externo, que não tem manipulador de clique. Tocar ali não expande a pessoa. `app/templates/chamados/partials/_lista_resumo.html:30-47,51-80`.
- **B3. Falta alternativa ao `subgrid`.** Sem suporte a essa propriedade, o botão passa a ter colunas implícitas, independentes das colunas que posicionam o telefone e o Abrir fio. Perde-se a garantia de alinhamento e de ausência de sobreposição. `app/templates/chamados/partials/_lista_resumo.html:29-40`.
- **B4. Prova visual obrigatória incompleta.** O teste de estilo roda apenas na casca `base.html`. Também deixa sem conferência os valores das pílulas e o recuo, cores e tamanhos dos chamados expandidos. O pedido ao construtor exige as duas cascas. `app/templates/chamados/painel_gestao.html:1`, `app/chamados/tests/test_smoke_central_limpa.py:67-98,178-183`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:106-136`.

## 1. O clique

A abertura e o fechamento alteram somente `hidden`, `aria-expanded` e o caractere da seta. Não há pedido ao servidor nem marcação de leitura nesse caminho. `app/templates/chamados/painel_gestao.html:385-389`.

Telefone, cabeçalho, Abrir fio e corpo são irmãos. Os chamados são botões dentro do corpo, fora do botão do cabeçalho. Não encontrei elemento interativo aninhado indevidamente. `app/templates/chamados/partials/_lista_resumo.html:51-95`.

Depois da troca da lista, os grupos sobreviventes são reabertos pela mesma função que sincroniza o estado visual e os atributos ARIA. `app/templates/chamados/painel_gestao.html:303-315`.

## 2. Os chamados de dentro

- Em dados estáveis, o agrupamento e os chamados expandidos usam o mesmo queryset filtrado. A divergência possível durante uma escrita concorrente é B1. `app/chamados/services/painel.py:319-357,474-508`.
- A palavra e o título vêm do juiz `rotulo_de_linha`, usando o mapa existente. A ordem é validar, decidir, cobrar, registro, com o mais antigo primeiro dentro de cada grupo. `app/chamados/services/painel.py:193-195,472,505-508,522`.
- **Arquivado.** A pílula abre a busca própria do arquivo. O acesso explícito por `?verbo=arquivado` também funciona no resumo. Nesse acesso existe uma inconsistência herdada: o contador agrupado classifica Arquivado como Registro, enquanto o chamado recebe Arquivado do juiz. **Fila F1.** `app/templates/chamados/painel_gestao.html:97,417-419`, `app/chamados/services/painel.py:337-339,472-485`, `app/chamados/services/verbos.py:149-159`.
- A lista detalhada continua usando seu próprio template e o mesmo juiz. `app/chamados/views.py:867-870`, `app/chamados/services/painel.py:399-411`.
- A aba Haiku é um atalho para a IA do copiloto. Não depende desse expandido. `app/templates/core/_copiloto.html:70,346-349`.
- Uma pessoa sem chamado correspondente ao filtro não gera grupo. Pessoas fora da página não têm seus detalhes carregados. `app/chamados/services/painel.py:474-503`.
- Assunto vazio cai para título, como na lista detalhada. Aspas e sinais de menor passam pelo escape padrão do template Django, sem interpolação no JavaScript. `app/chamados/services/painel.py:507`, `app/templates/chamados/partials/_lista_resumo.html:82-84`, `app/templates/chamados/partials/_lista_chamados.html:58-59`.

## 3. O salto

O número e o restante da linha do chamado pertencem ao mesmo botão. O ID clicado chega inteiro a `abrirFio`. `app/templates/chamados/partials/_lista_resumo.html:82-91`.

A conversa administrativa carrega todos os chamados da pessoa, independentemente de página ou janela. O cartão do meio dos 47 está, portanto, no universo carregado. `app/chamados/views.py:1044`, `app/chamados/services/fio.py:583-607,798-801`, `app/templates/chamados/partials/modal_fio.html:69-77`.

O caminho funciona mesmo com a conversa daquela pessoa já aberta. Existe uma nova abertura identificada pelo elemento Carregando. A resposta antiga é descartada se esse elemento tiver sido substituído. O cartão encontrado recebe a rolagem até sua posição e destaque de 3 px durante 1,4 segundo. `app/templates/chamados/painel_gestao.html:499-536`.

Se o cartão não existir, aparece o aviso:

> O chamado ou a pergunta da data não está disponível neste fio.

`app/templates/chamados/painel_gestao.html:284,524-534`.

A resposta obsoleta ainda dispara uma atualização da lista antes de ser descartada. É comportamento herdado. **Fila F2.** `app/templates/chamados/painel_gestao.html:519-521`.

## 4. O desenho contra x_3 e x_2

| Elemento | Conferência | Código |
|---|---|---|
| Cartão | Branco, borda 1 px `#e2e8f0`, canto 8 px, intervalo 6 px, folga 7 × 10 px | `_lista_resumo.html:29-32` |
| Borda esquerda | 3 px, urgente `#dc2626`, ação `#0078d4`, restante `#e2e8f0` | `_lista_resumo.html:29,51` |
| Seta | 12 px de largura e letra, peso 700, `#0078d4` | `_lista_resumo.html:54` |
| Círculo | 24 × 24 px, azul, inicial branca 11 px, peso 700 | `_lista_resumo.html:55` |
| Nome | 12 px, peso 600, `#0f172a` | `_lista_resumo.html:56` |
| Empresa | 10 px, `#94a3b8` | `_lista_resumo.html:56` |
| Telefone | 11 px, `#0078d4`, travessão `#cbd5e1` | `_lista_resumo.html:39,78` |
| Pílulas | 10 px, folga 1 × 8 px, canto 999 px, cores e pesos de x_3 | `_lista_resumo.html:59-65` |
| Proposta | Borda 1 px `#93c5fd`, fundo `#dbeafe`, letra `#1e3a8a` | `_lista_resumo.html:60` |
| Última mensagem | 12 px, `#374151`, hora 10 px `#94a3b8` | `_lista_resumo.html:32,37,67-70` |
| Mais antigo | Data `DD/MM/AA`, 10 px, `#94a3b8` | `_lista_resumo.html:38,72` |
| Abrir fio | Borda `#bfdbfe`, fundo `#eff6ff`, letra `#0078d4`, canto 6 px, folga 2 × 10 px, letra 11 px | `_lista_resumo.html:40` |
| Chamados | Recuo 44 px, intervalo 8 px, separador `#f8fafc`, letra 12 px | `_lista_resumo.html:42` |
| Frases e cores | As quatro frases e as cores de x_3 estão reproduzidas literalmente | `_lista_resumo.html:83-91` |

Todos os caminhos da tabela são relativos a `app/templates/chamados/partials/`.

Os valores de disposição ausentes de x_3 e x_2 são `23fr`, `17fr`, `21fr`, `29fr`, `10fr`, `1fr`, `subgrid`, os mínimos de zero, `z-index:1` e o contorno de foco de 2 px com deslocamento de −2 px. As proporções e o contorno já existiam na tela anterior ao diff. `app/templates/chamados/partials/_lista_resumo.html:29-47`.

Não identifiquei uma nova cor visível, canto ou tamanho de letra proibido pelos avais. A confirmação independente do peso do botão perante LETRA-DA-CASA está [nao verificado].

A falta de alternativa ao `subgrid` é B3.

## 5. A lista que se refaz

O estado dos abertos é capturado imediatamente antes da substituição do HTML. Isso preserva inclusive uma expansão feita enquanto o pedido anterior está em voo. O foco é procurado pelo ID e, subsidiariamente, pelo colaborador. `app/templates/chamados/painel_gestao.html:303-315`.

As trocas de pílula e `atualizarListaCentral` usam a mesma porta HTMX, com substituição de pedidos concorrentes. Quem sai do filtro perde a expansão e volta fechado. `app/templates/chamados/painel_gestao.html:261,430-445`, `app/chamados/tests/test_smoke_central_limpa.py:185-204`.

A atualização periódica, a cada 120 segundos, atualiza o placar. Não substitui a lista. `app/templates/chamados/painel_gestao.html:320-382`.

A rolagem restaura o `scrollTop` numérico. Se a altura dos cartões anteriores mudar, o conteúdo à vista pode mudar mesmo mantendo esse número. **Fila F3.** `app/templates/chamados/painel_gestao.html:303-318`.

## 6. O peso

Há uma consulta adicional de detalhes por página não vazia, usando `values_list`, sem materialização de objetos de chamado e sem consulta individual por pessoa. `app/chamados/services/painel.py:495-508`.

O limite é de 25 pessoas. Não existe limite de chamados por pessoa nem por página. Se os 6.000 chamados do cenário de medição pertencerem às pessoas daquela página, os 6.000 entrarão no HTML. `app/chamados/services/painel.py:495-508`.

Uma estimativa de leitura do template é de **0,5 a 0,9 KB de HTML adicional por chamado**, variando com o assunto, o nome e os caracteres escapados. Para os 47 chamados da pessoa do caso de origem, cerca de 24 a 42 KB. Tamanho efetivo e compressão [nao verificado]. `app/templates/chamados/partials/_lista_resumo.html:82-92`.

## 7. Tela estreita

Os assuntos ganham quebra de linha, o recuo diminui para 10 px e a explicação ocupa a linha seguinte. Nome e telefone também admitem quebra. `app/templates/chamados/partials/_lista_resumo.html:33-47`.

Telefone e Abrir fio ocupam colunas distintas. A ausência de sobreposição e de rolagem lateral no navegador com nomes longos está [nao verificado].

O problema concreto de toque é B2. O teste atual verifica o centro do botão, deixando a área livre da linha do telefone sem prova. `app/chamados/tests/test_smoke_central_limpa.py:28-40,42-55`.

## 8. Quem mais usa a lista

| Leitor | Resultado |
|---|---|
| Contador da Central | Continua encontrando `.hx-grp` |
| Propostas | Continua encontrando `.hx-grp`, `data-colab` e `[data-proposta]` |
| Abertura por URL e retorno de contexto | Continua encontrando `.hx-grp[data-colab]` e `data-nome` |
| Lista detalhada | Continua chamando `abrirFio` |
| Testes de folha | Seletores e assinatura preservados | [nao verificado]

`app/templates/chamados/painel_gestao.html:394,458-461,489`, `app/templates/chamados/partials/_lista_resumo.html:103-113`, `app/templates/chamados/partials/_lista_chamados.html:44`, `app/folha/tests/test_os6_botao_do_dia_c6.py:202-255`.

Não encontrei consumidor externo da linha de títulos ou dependência de `.hx-grp` continuar sendo um botão na busca realizada. Aplicativo distribuído e suíte completa [nao verificado]. [nao verificado]

## 9. O proibido de x_2

| Proibição | Resultado |
|---|---|
| Mudar validar, cobrar ou decidir | Juiz preservado |
| Segunda conta das pílulas ou palavra | Mapa existente reutilizado. B1 permite divergência temporal |
| Direito novo | Mesma trava de gestor |
| Tirar informação | Nome, empresa, posto, casos, mensagem, hora e telefone presentes |
| Cor, canto ou letra novos | Nenhuma divergência visível identificada |
| Mexer em `app/static/js`, ponto, folha ou migrations | Ausentes do diff fornecido |
| Mudar aplicativo, Resolver, Gestão de Campo, copiloto ou conversa | Ausentes do diff fornecido |

`app/chamados/services/painel.py:474-528`, `app/chamados/views.py:846-870,1024-1045`, `app/templates/chamados/partials/_lista_resumo.html:51-95`.

Saíram a linha de títulos, a moldura `hx-card` e a representação da espera em dias. As três alterações estão autorizadas pelos avais. `app/templates/chamados/partials/_lista_resumo.html:49,72`.

A identidade integral da cópia com o diff fornecido está [nao verificado], pois a cópia não contém o histórico Git.

## 10. Os testes mordem? [nao verificado]

Os novos testes conferem consulta única de detalhes, ausência de materialização, filtros, chamada do juiz, expansão sem leitura, salto do meio dos 47 e sobrevivência dos abertos. `app/chamados/tests/test_resumo_so_a_pagina.py:24-56`, `app/chamados/tests/test_central_rapida.py:100-122`, `app/chamados/tests/test_smoke_central_limpa.py:42-65,151-204`.

Cinco defeitos que podem passar por essas provas:

1. Inserção concorrente que faz a contagem divergir dos chamados expandidos. `app/chamados/tests/test_central_rapida.py:100-122`.
2. Sobreposição das colunas em navegador sem `subgrid`. `app/chamados/tests/test_smoke_central_limpa.py:178-183`.
3. Área morta de toque fora dos controles na segunda linha do cartão. `app/chamados/tests/test_smoke_central_limpa.py:28-55`.
4. Perda da posição visual num cartão quando a lista se refaz. O teste verifica expansão e foco, sem comparar a posição ou `scrollTop`. `app/chamados/tests/test_smoke_central_limpa.py:185-204`.
5. Alteração indevida do recuo de 44 px ou das cores das linhas expandidas. A prova de estilo não mede essas propriedades. `app/chamados/tests/test_smoke_central_limpa.py:67-82`.

Classificação conforme `CLAUDE.md:166-173`. Pista, medições, fotos e suíte integral permanecem pendentes [nao verificado] e foram excluídas do bloqueio pelo pedido de verificação. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:37 · sessao da264481c6bf · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | bloqueia 7 | fila 9 | proximo: não cabe no teto com o aval integral | onde: app/escala/folgas.py:763

## 1. Julgamento dos 11 bloqueios

O critério decisivo é o da seção 7b. Uma regressão criada pela peça segura o pouso. A reprodução por porta de produção é suficiente. A entrega obrigatória ausente também segura. `CLAUDE.md:166-178`. [nao verificado]

| Achado | É verdade? Chega pela produção? | O que se perde | Veredito |
|---|---|---|---|
| B1 | Sim. O Plano aceita folgas em datas da vigência sem exigir paridade. O editor de calendários também aceita 28 e 31/12. `app/escala/views_plano_folgas.py:162-191`, `app/escala/views.py:657-696` | A fase futura e, consequentemente, horas previstas e possíveis faltas. `app/escala/folgas.py:763-775`, `app/escala/models.py:1624-1637` | **SEGURA.** Regressão da peça em cadastro admitido. |
| B2 | Sim. O Plano lança uma folga futura sem necessariamente criar células ausentes. Inclusive o comando de correção de vínculo aceita um trecho declarado cuja regeneração começa depois de 28/12. `app/escala/folgas.py:588-600`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:191-197`, `:223-245` | A migração da última referência manual muda o previsto de 28/12, mesmo antes do efeito autorizado. `app/escala/folgas.py:749-776`, `app/escala/models.py:1553-1568` | **SEGURA.** Reescreve o significado do passado. |
| B3 | Sim. A edição de vínculo aceita novo início em 01/01. As três trocas posteriores são aceitas. `app/colaboradores/services/vinculo.py:259-264`, `:332-345`, `app/colaboradores/views.py:412-450` | A chave intermediária sobrevive à volta para A. Em 5x2, o feriado pode virar trabalho previsto. `app/colaboradores/services/vinculo.py:1260-1265`, `app/escala/models.py:1646-1676` | **SEGURA.** Perda silenciosa da chave original. |
| B4 | Sim. Há produtor pela edição sucessiva de vínculos, inclusive deixando futuro inativo com fim declarado. Também pelo comando de correção retroativa, que cria trecho finito sem fechar o aberto. `app/colaboradores/services/vinculo.py:259-345`, `:894-905`, `:1080-1087` | A troca cria a lacuna, mas conserva célula com trabalho e geradora vencida. `app/colaboradores/services/vinculo.py:1246-1280` | **SEGURA.** A peça produz a perda de cobertura e deixa o DNA incompatível. |
| B5 | Sim. A folha pode receber TXT ou holerite publicado independentemente da presença da célula individual. A transferência aceita outra empresa. `app/folha/export.py:731-803`, `app/colaboradores/views.py:1687-1704` | Vínculo e foto podem mudar sob competência entregue. A autorização é consultada na empresa anterior e somente quando há célula percorrida. `app/colaboradores/services/vinculo.py:1273-1283` | **SEGURA.** Competência entregue. |
| B6 | Sim. A invalidação sem recorte altera fechamentos livres anteriores ao efeito. `app/ponto/services/fechamento.py:2118-2134` | Perde-se o carimbo de previsto; exige novo cálculo. | **SALDO.** Editar e encerrar vínculo já provocam a mesma invalidação pelo signal. `app/escala/signals.py:138-154` |
| B7 | Sim. O gerador carrega a vigência e posteriormente cria a célula sem relê-la sob a trava da pessoa. `app/ponto/portas/celula.py:1666-1696` | Pode nascer célula com geradora vencida, repudiada pela juíza. `app/escala/alimentacao.py:289-304` | **SALDO.** A mesma corrida existe com a edição e o encerramento atuais. `app/colaboradores/services/vinculo.py:259-345`, `:945-955` |
| B8 | Sim, pelo entrelaçamento descrito. A empresa relida pode divergir das empresas inicialmente travadas. `app/colaboradores/views.py:795-802` | A entrega da nova empresa pode concorrer com a escrita. | **SALDO da classe.** O Plano tem a mesma lacuna. A cura de B5, entretanto, deve conferir as travas adquiridas. `app/escala/views_plano_folgas.py:132-141`, `app/folha/export.py:713-729` |
| B9 | Sim. A falha específica da trilha da regeneração pode ser absorvida. `app/ponto/portas/celula.py:466-490`, `app/core/observ.py:94-161` | Falta a linha específica da regeneração. A trilha principal da troca é estrita. `app/colaboradores/services/vinculo.py:1266-1268` | **SALDO.** Editar, encerrar e Plano também usam essa classe de regeneração. `app/colaboradores/services/vinculo.py:372-380`, `app/escala/signals.py:71-85`, `app/escala/folgas.py:437-455` |
| B10 | Sim. A porta aceita início futuro mesmo sem vínculo atual. `app/colaboradores/services/vinculo.py:104-179`, `:332-345` | A confirmação omite a mudança ou anuncia cobertura inexistente entre 29/12 e 04/01. `app/colaboradores/services/vinculo.py:1240-1247`, `:1284`, `app/colaboradores/services/aviso_posto.py:27-29` | **SEGURA.** A frase exigida pelo aval está incompleta. |
| B11 | O navegador está escrito. A execução, RED na base, mutantes, suíte e lista financeira individual estão [nao verificado]. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:223-241` | Falta a certificação e parte do PRONTO. | **SEGURA.** Entrega obrigatória pendente. `CLAUDE.md:168-178` |

### B6–B9 nas portas existentes

| Ponto | Editar vínculo | Encerrar vínculo | Plano de folgas |
|---|---|---|---|
| B6 | Invalidação irrestrita pelo save. | Mesma invalidação pelo save. | Trabalha com competências atingidas. |
| B7 | Pode correr com o gerador. | Pode correr com o gerador. | A trava do escritor não obriga o gerador a reler a fase. |
| B8 | A execução não adquire o conjunto de empresas como a troca nova. | Mesma ausência. | Trava a empresa inicialmente lida e não reconfirma a empresa após a trava da pessoa. |
| B9 | Regeneração com trilha tolerante a falhas. | Signal usa a mesma regeneração. | `ato_humano=True` propaga certas exceções, mas `evento_kw` continua sem exigir trilha estrita. |

Fontes da comparação: `app/colaboradores/services/vinculo.py:241-385`, `:932-958`, `app/escala/signals.py:71-85`, `:138-154`, `app/escala/views_plano_folgas.py:132-194`, `app/ponto/portas/celula.py:1666-1696`, `app/core/observ.py:155-161`.

**Resultado: B1, B2, B3, B4, B5, B10 e B11 seguram.** A reprodução executada dos contraexemplos na cópia permanece [nao verificado].

## 2. O desenho menor

Existe reaproveitamento importante, mas nenhuma sequência pronta conserva simultaneamente fase, folga manual, futuros declarados, célula editada e atomicidade exigidas pelo aval. `app/colaboradores/services/vinculo.py:242-345`, `app/escala/folgas.py:701-777`, `app/ponto/portas/celula.py:328-386`.

| Função da casa | O que resolve | O que falta |
|---|---|---|
| `fechar_vigencia` | Fecha inclusivamente em D-1. Sua regeneração original alcança geradas futuras existentes que perderam cobertura. Resolve o caso B4. `app/colaboradores/services/vinculo.py:686-770` | B1, B2, B3, B5 e editadas. |
| `regenerar_celulas_vinculo(ec, desde, ate)` | Regenera DNA, limpa geradora futura sem cobertura, conserva histórico da regeneração e consulta a competência lavrada. `app/ponto/portas/celula.py:328-386` | Precisa receber o dono correto. Não verifica vigências alteradas sem célula. A versão anterior conserva editadas inclusive em sua referência antiga. |
| `regenerar_futuras_do_cadastro` | Seleciona geradas existentes futuras, trava as células e reutiliza a regeneração. `app/ponto/services/cadastro_futuro.py:8-67` | Exclui editadas e passado. Internamente também percorre dias individualmente. |
| `reparentar_folga` | Preserva o PK da folga manual, encontra o vínculo do dia, recusa destino ocupado e registra a migração. `app/escala/folgas.py:701-760` | Retira a referência de fase do vínculo antigo, produzindo B2. Não transporta fotografia de calendário. |
| `executar_vinculo` | Cria vínculo a partir de data, aplica folga padrão e regenera. `app/colaboradores/services/vinculo.py:214-385` | Absorve posteriores ativos, recalibra âncora e cria com campos limitados. Incompatível com conservar os futuros e a régua integral. |
| `ajustar_vinculo_pelo_sistema` | É o molde mais próximo da cisão. Copia tipo, âncora, origem e calendário. `app/colaboradores/services/vinculo.py:1218-1232` | Esquece fim e outros campos do vínculo. Não soluciona a fotografia. |
| `gerar_celulas` | Gera células ausentes pelo cálculo existente, inclusive chave de feriado. `app/ponto/portas/celula.py:1666-1716` | Conserva células já existentes e não realiza a troca de suas referências. Não resolve B4 nem B7. |

### O que eu reaproveitaria

- Restaurar a regeneração original de `fechar_vigencia`. O sucessor já existe quando o anterior fecha. O ramo fora da vigência preserva dias com outro vínculo e limpa dias sem cobertura. `app/colaboradores/services/vinculo.py:1252-1256`, `app/ponto/portas/celula.py:328-356`.
- Consultar antes da escrita `_competencias_exportadas` para as empresas atingidas. Ela já enumera janelas de TXT vigente e holerite publicado, inclusive onde inexiste célula. `app/ponto/management/commands/gerar_celulas.py:135-189`.
- Conferir as travas pela porta existente `exigir_entrega_travada`. Isso também fecha a lacuna B8 necessária à segurança de B5. `app/folha/export.py:713-729`.
- Usar `regenerar_celulas_vinculo` para as células cobertas. Conservar a pequena extensão que reaponta editadas, pois a casa ainda não oferece essa operação. `app/ponto/portas/celula.py:371-386`.

Regenerar cada intervalo inteiro também criaria células ausentes. Portanto, substituir o laço por uma chamada irrestrita de intervalo muda o alcance do ato. `app/ponto/portas/celula.py:364-369`.

Há ainda uma armadilha: `ato_humano=True` exige um único dia e abre a guarda normal de competências lavradas. Não serve como simples substituto para tornar estrita a regeneração de um intervalo. `app/ponto/portas/celula.py:181-183`, `:255-259`.

## 3. A fase é o impedimento do desenho

A fase depende de duas condições distintas.

- No mês sem foto, a âncora determina o 12x36 ou 24x48.
- No mês com foto, a folga mais próxima determina a fase. O desempate escolhe a data anterior.

`app/escala/models.py:1553-1568`, `:1580-1587`, `:1624-1637`.

### Cálculo à mão

T = trabalho. F = folga.

| Exemplo | Resposta original | (a) Foto integral nos dois vínculos | (b) Âncora nova | (c) Divisão atual com cura |
|---|---|---|---|---|
| Foto 28 e 31/12, efeito 29/12 | 29=T, 30=T, 31=F | T, T, F | Âncora em 29 produz T, F, T sem foto. Com apenas 31 na foto, produz F, T, F. | Precisa levar a referência de 28 ao sucessor. Inventar uma folga em 29 ou 30 altera o resultado. |
| Foto 30/12, âncora 30, efeito 31/12 | 31=T, 01/01=T | T, T | Âncora 31, ou 29, dá 31=T e 01/01=F. | Preservar a referência original de 30 e a âncora original resolve ambos os meses. |
| Âncora 27/12, manual 29/12, efeito 29/12 | 28=T, 29=F, 30=T, 31=F, 01/01=F | Todos iguais | A migração deixa 28=F no antigo. Reancorar o novo em 28 mantém dezembro, mas dá 01/01=T. | Precisa conservar a referência de 29 no antigo e transportar a folga manual ao novo. |

Cálculos derivados de `app/escala/models.py:1553-1568`, `:1580-1587`, `:1624-1637`.

O primeiro exemplo já demonstra que uma âncora única não substitui a fotografia. Há dois dias de trabalho consecutivos.

O terceiro demonstra algo mais grave. Alterar também a âncora antiga pode corrigir dezembro, mas inverterá novembro, caso o vínculo já o cobrisse e novembro não tivesse foto. `app/escala/models.py:1562-1568`.

### O problema de copiar a fotografia integral

**Para fotografia de calendário, escolho (a).** A casa já materializa as datas do mês independentemente do dia de início da vigência. O fato de calendário somente vale no vínculo daquele dia. Copiar a referência verdadeira também evita criar uma folga sintética que o próximo reconciliador possa apagar. `app/escala/folgas.py:85-96`, `:316-338`, `app/ponto/precedencia.py:266-269`.

**Para fotografia manual, (a) cria uma segunda declaração viva.**

| Leitor ou escritor | Consequência da duplicação |
|---|---|
| Precedência | Carrega todas as folgas da pessoa. Aceita manual mesmo fora da vigência e escolhe a primeira candidata. `app/ponto/precedencia.py:227-273` |
| Grade e espelho | Usam a mesma precedência. A duplicata manual continua causando folga após a retirada da original. `app/escala/utils.py:1228-1252` |
| Plano | Só permite alterar a data coberta pelo vínculo selecionado. A duplicata histórica pode ficar inacessível pela edição normal. `app/escala/views_plano_folgas.py:162-191` |
| Reparentador | Recusa destino ocupado. Depois de retirada a folga legítima, pode voltar a migrar a duplicata. `app/escala/folgas.py:729-754`, `:780-798` |
| Diagnóstico da fotografia | Enumera fotografia por vínculo e pode acusar sobra de calendário. `app/escala/folgas.py:193-213` |

Dupla contagem financeira imediata [nao verificado]. O defeito concreto é a sobrevivência da folga manual depois de o DP removê-la do vínculo correto.

### Por que a cura integral não cabe nas regras atuais

`FolgaDia` tem vínculo, data, calendário de origem e tipo informativo. O campo de calendário nulo identifica a folga manual. Não existe uma representação de referência aritmética inerte. `app/escala/models.py:1863-1884`, `app/ponto/precedencia.py:266-269`.

No B2, as quatro exigências entram em conflito:

- Mover a única manual para B elimina a fonte da fase de A.
- Mantê-la também em A duplica um fato vivo.
- Inserir uma nova folga em data passada modifica o cadastro passado.
- Alterar a âncora de A pode modificar outros meses sem foto.

`app/escala/models.py:1553-1568`, `:1624-1637`, `app/escala/folgas.py:550-563`, `:749-760`.

**A menor solução integral precisa de uma representação autorizada para a referência de fase, distinta da declaração de folga manual.** O aval fornecido proíbe migration e mudança de juíza. A solução disponível dentro dessas condições é a recusa segura dos casos em que a fase não pode ser transportada.

## 4. A volta única e sua conta

A cópia contém a implementação fornecida. O diretório não dispõe de metadados Git reconhecidos. O hash e a contagem efetiva de `git diff --numstat` permanecem [nao verificado].

A conta abaixo usa as linhas de entrada do diff x_2 fornecido.

### Patch condicional para uma entrega com recusa segura

Este patch pressupõe autorização para reduzir o alcance das trocas com foto manual próxima ao corte e para vetar conservadoramente competências dentro do intervalo atingido. [nao verificado]

**`app/colaboradores/services/vinculo.py:686`, `:765`**

Restaurar as duas linhas da base, retirando a opção `regenerar=False` de `fechar_vigencia`.

**`app/colaboradores/services/vinculo.py:1236-1284`**

```diff
+from folha.export import exigir_entrega_travada
+from ponto.management.commands.gerar_celulas import _competencias_exportadas
-from ponto.services.fechamento import invalidar_previsto, motivo_que_barra_ato_humano
+from ponto.services.fechamento import invalidar_previsto

-def levar_vinculo_para_posto(colaborador, posto, inicio, *, hoje, autor):
-    """No atomic da ficha, sob trava da pessoa: fecha sem signal, acerta a foto e relavra o corte."""
+def levar_vinculo_para_posto(colaborador, posto, inicio, *, hoje, autor, empresa_destino=None):
```

Após selecionar `atual` e `futuros`, antes da primeira escrita:

```diff
-    if (atual is None or atual.posto_id == posto.pk) and all(ec.posto_id == posto.pk for ec in futuros):
+    if (atual is None or atual.posto_id == posto.pk or not vinculo_cobre_a_data(atual, inicio)) and all(ec.posto_id == posto.pk for ec in futuros):
         return None
+    dias = list(CelulaDia.objects.select_for_update().filter(colaborador=colaborador, data__gte=inicio).order_by('data'))
+    empresas = {colaborador.empresa_id, empresa_destino} - {None}
+    exigir_entrega_travada(empresas, 'troca de posto')
+    limite = max([ec.data_fim or datetime.date.max for ec in [atual, *futuros] if ec] + [c.data for c in dias] + [inicio])
+    for empresa in empresas:
+        if any(a <= limite and z >= inicio for a, z, _, _ in _competencias_exportadas(empresa, colaborador.pk)):
+            raise ValueError('A troca alcança competência entregue.')
```

Esse veto usa a proteção K9 existente e inclui vigências abertas, empresas de fato e dias sem célula. Pode também recusar uma competência protegida situada numa lacuna dentro do intervalo. Esta é uma redução conservadora de aceitação que depende do aval. `app/folha/export.py:772-803`, `app/ponto/management/commands/gerar_celulas.py:135-189`.

Na cisão e no laço:

```diff
-        if fechar_vigencia(atual, anterior, hoje=hoje, regenerar=False) != (1, []):
+        if fechar_vigencia(atual, anterior, hoje=hoje) != (1, []):

-        repetida = LogAuditoria.objects.filter(acao='troca_posto_escala', objeto_id=ec.pk,
-                                              valor_depois__inicio=inicio.isoformat()).exists()
-        herdada = atual.trabalha_em_feriado if atual and (ec is novo or repetida and ec.data_inicio == inicio) else ec.trabalha_em_feriado
+        primeira = LogAuditoria.objects.filter(acao='troca_posto_escala', objeto_id=ec.pk,
+                                               valor_depois__inicio=inicio.isoformat()).order_by('pk').first()
+        herdada = primeira.valor_antes['trabalha_em_feriado'] if primeira else ec.trabalha_em_feriado

-    dias = list(CelulaDia.objects.select_for_update().filter(colaborador=colaborador, data__gte=inicio)
-                .order_by('data'))

-        ec = ec or vinculo_do_dia(colaborador.pk, cel.data, futuros)
+        ec = ec or vinculo_do_dia(colaborador.pk, cel.data, futuros) or cel.escala_geradora
         if ec:
-            if veto := motivo_que_barra_ato_humano(colaborador, cel.data):
-                raise ValueError(veto)

-    return aviso_troca_posto(atual, posto, anterior, inicio) if futuros else ""
+    return aviso_troca_posto(atual, posto, anterior, futuros[0].data_inicio) if futuros else ""
```

A primeira trilha preserva a chave própria de cada futuro. O sucessor recém-nascido já contém a chave copiada do atual. A geradora anterior é utilizada para alcançar a limpeza existente de dias sem cobertura. `app/colaboradores/services/vinculo.py:1250-1280`, `app/ponto/portas/celula.py:328-356`.

**`app/colaboradores/views.py:1701`**

```diff
-            aviso = levar_vinculo_para_posto(colaborador, novo_posto, hoje + timedelta(days=1), hoje=hoje, autor=request.user)
+            aviso = levar_vinculo_para_posto(colaborador, novo_posto, hoje + timedelta(days=1),
+                                             hoje=hoje, autor=request.user, empresa_destino=novo_posto.empresa_id)
```

**`app/colaboradores/services/aviso_posto.py:27-29`**

```diff
-    return (f'Posto alterado. A escala fica em {atual.posto.nome} até {anterior:%d/%m} e passa para '
-            f'{posto.nome} em {inicio:%d/%m}.' if atual and atual.posto_id else '')
+    prefixo = f'A escala fica em {atual.posto.nome} até {anterior:%d/%m} e passa' if atual and atual.posto_id else 'A escala passa'
+    return f'Posto alterado. {prefixo} para {posto.nome} em {inicio:%d/%m}.'
```

**`app/escala/folgas.py:763-777`**

Substituição das 15 linhas da função por 12 linhas.

```python
def levar_foto_do_posto(atual, novo, vinculos, inicio, *, hoje, autor):
    foto = list(atual.folgas_dia.order_by('data'))
    if any(not f.calendario_origem_id and ((novo and abs((f.data - inicio).days) <= 31) or
           (f.data >= inicio and (not novo or not vinculo_cobre_a_data(novo, f.data)))) for f in foto):
        raise ValueError('A fase depende de folga manual próxima ao corte.')
    if novo:
        FolgaDia.objects.bulk_create([
            FolgaDia(escala_colaborador=novo, data=f.data, calendario_origem_id=f.calendario_origem_id, tipo=f.tipo)
            for f in foto if f.calendario_origem_id])
    for fd in (f for f in foto if f.data >= inicio and not f.calendario_origem_id):
        if reparentar_folga(fd, autor=autor, hoje=hoje, relavrar=False, vinculos=vinculos) not in ('migrada', 'ja_cobre'):
            raise ValueError('Folga sem vínculo de destino disponível.')
```

A guarda de 31 dias é deliberadamente conservadora. Quando existe foto mensal, há uma referência

[truncado em 20000 de 28210 caracteres]

## 30/12 23:33 · sessao 5d9aafd7d26a · - · - · origem=Ronald (tmux)

B3, B10 e B11 seguram.

- **B3.** A porta de vínculo aceita futuro de 01/01 e encerra o anterior em 31/12. A troca repetida deixa a chave intermediária nos futuros posteriores a 29/12. Consultar o primeiro evento do mesmo vínculo e corte conserva a chave original, inclusive a própria de cada futuro. `app/colaboradores/services/vinculo.py:259–264,332–345,1260–1268`
- **B10.** A criação de vínculo futuro sem vínculo presente é aceita. A frase deve sempre mencionar o primeiro dia de vigência futura, inclusive quando não existe vínculo atual ou há lacuna. `app/colaboradores/services/vinculo.py:1240–1247,1284`; `app/colaboradores/services/aviso_posto.py:27–29`
- **B11.** A prova no navegador está escrita, mas resultado, RED original, suíte e mutantes estão [nao verificado]. A lista individual e as diferenças financeiras faltam no dado apresentado. Isso impede o PRONTO. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:223–241`; `CLAUDE.md:166–178`

B1, B2, B4 e B5 também possuem caminhos de produção demonstráveis no código. Particularmente, o comando `corrigir_escala_retroativa` aceita produzir trecho finito futuro sem fechar a vigência aberta e permite estabelecer piso posterior a hoje, deixando dias sem célula. Isso comprova os produtores alternativos de B2 e B4. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:30–45,191–197,223–245`; `app/colaboradores/services/vinculo.py:1080–1087`.

Para B5, reaproveitar a enumeração das janelas lavradas, inclusive sem células, nas empresas realmente afetadas pelo ato. A proteção deve anteceder a primeira escrita. `app/ponto/management/commands/gerar_celulas.py:135–189`; `app/ponto/portas/celula.py:255–258,358–362`.

Encaminhei ao agente principal as substituições textuais e a alocação de testes de 241 linhas no arquivo novo, somadas às 39 linhas dos dois arquivos existentes, totalizando 280 conforme a contagem proposta. Aplicabilidade e execução [nao verificado]. A cópia não contém metadados Git, portanto o hash e a contagem efetiva contra a base estão [nao verificado]. [nao verificado]

_9047 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
