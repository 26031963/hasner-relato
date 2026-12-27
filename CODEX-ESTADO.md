# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 07:40** · publicado em **27/12/2026 07:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 07:40 · sessao 8365f3110503 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/chamados/tests/test_creditos_perguntas_recorte.py:111

### Decisões

- **C-1.** Consulta única com duas condições `ANY(ARRAY(...))`. `app/chamados/services/raiox.py:78`
- **C-2.** Recorte recebido utilizado nas duas subconsultas. `app/chamados/services/raiox.py:78`
- **C-3.** Expressão centralizada em `_qualquer`, com justificativa sobre índices e compilação. `app/chamados/services/raiox.py:66`
- **C-4.** Preservados os dois instantes de leitura, os filtros externos, as cinco colunas e os juízes. `app/chamados/services/raiox.py:82,98,159,173`

### REDs

- **R1.** Para todos os vivos, a união da BASE examina perguntas em ambas as pernas e na consulta externa, excedendo o tamanho da tabela. `app/chamados/tests/test_creditos_perguntas_recorte.py:111` — execução [nao verificado].
- **R2.** Preservado o teto de 200 linhas e duas consultas para uma pessoa. `app/chamados/tests/test_creditos_perguntas_recorte.py:102` — execução [nao verificado].
- **B-R2 a B-R5.** Corpos dos testes preservados. `app/chamados/tests/test_creditos_perguntas_recorte.py:119` — execução [nao verificado].

### Mutantes para o Code plantar individualmente

**1. Restaurar a união.** R1 deve cair. `app/chamados/services/raiox.py:78`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

Depois:

```python
    _por_destino = PerguntaDisputa.objects.filter(chamado_destino__in=vivo).order_by().values('pk')
    _por_pai = PerguntaDisputa.objects.filter(disputa__chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(pk__in=_por_destino.union(_por_pai))
```

**2. Restaurar o OU por IN.** R2 deve cair. `app/chamados/services/raiox.py:80`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        Q(chamado_destino__in=vivo) | Q(disputa__chamado__in=vivo)
```

**3. Retirar a segunda condição.** B-R2 deve cair pela ausência do crédito via pai. `app/chamados/tests/test_creditos_perguntas_recorte.py:119`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        _qualquer('chamado_destino_id', vivo.values('pk'))
```

**4. Retirar a primeira condição.** B-R2 deve cair pela ausência do crédito via destino. `app/chamados/tests/test_creditos_perguntas_recorte.py:119`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        _qualquer('disputa_id', _disputas)
```

**5. Perder o corte.** B-R3 deve cair pela ampliação da página. `app/chamados/tests/test_creditos_perguntas_recorte.py:174`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

Depois:

```python
    _recorte = vivo.all()
    _recorte.query.clear_limits()
    _disputas = DisputaSupervisao.objects.filter(chamado__in=_recorte).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', _recorte.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

**6. Congelar a primeira leitura.** B-R5 deve cair pela ausência dos chamados admitidos no segundo instante. `app/chamados/tests/test_creditos_perguntas_recorte.py:244,258`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
    _vivo_ids = set(vivo.values_list('id', flat=True))
```

Depois:

```python
    _vivo_ids = set(vivo.values_list('id', flat=True))
    _congelados = vivo.model.objects.filter(pk__in=_vivo_ids)
    _disputas = DisputaSupervisao.objects.filter(chamado__in=_congelados).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', _congelados.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

### Diff e conferência

| Arquivo | Adições | Remoções | Teto |
|---|---:|---:|---:|
| `raiox.py:5,66` | 14 | 6 | 20 |
| `test_creditos_perguntas_recorte.py:53,111` | 21 | 4 | 40 |

Sintaxe AST e `git diff --check` conferidos nos dois arquivos. RED, GREEN, mutantes, planos e desempenho efetivo [nao verificado]. Certificação reservada ao Code e ao opus verificador.

LEI-AKITA: origem=app/chamados/services/raiox.py:72, testemunha=app/chamados/models.py:4239, RED=app/chamados/tests/test_creditos_perguntas_recorte.py:111, quem-mais-le=verbos.py:34 fio.py:756 medir_passivo_slot_celula.py:206, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:39 · sessao 32cfc28a40fa · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/services/gestao_he.py:428-435

### Decisões

- **A-1:** recorte antecipado em cópia rasa do retrato. `app/ponto/services/gestao_he.py:429-432`
- **A-2:** normalização e igualdade textual preservadas, incluindo cadastro ausente. `app/ponto/services/gestao_he.py:429-435`
- **A-3:** metadados, janela e dias preservados. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:191-208`
- **A-4:** leitura das decisões, lavratura e cobertura restrita à seleção. `app/ponto/services/gestao_he.py:267-279,431-432`
- **A-5:** ordenação estável, minutos e repetições preservados. `app/ponto/services/gestao_he.py:379,433-435`
- **A-6:** representação reserva avaliada somente quando falta o atributo `nome`. `app/ponto/services/gestao_he.py:291-293`
- **A-7:** opções e filtros de `enriquecer` preservados. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:237-296`
- **A-8:** cura com seis linhas adicionadas e cinco retiradas. Ganho efetivo [nao verificado].

### REDs e caracterizações

| Selo | Falha esperada na BASE, por inspeção |
|---|---|
| A-R1 | SQL de cadastro recebe também o ID alheio. Testa crescimento de 2 para 22 pessoas e seis consultas com escopo individual. `test_selo_gestao_he_leitura_individual.py:93-136` |
| A-R2 | `getattr` avalia antecipadamente `str` das relações. Testa nomes normais, vazios, nulos e atributos ausentes. `test_selo_gestao_he_leitura_individual.py:138-164` |
| A-R3 | Caracterização com listas literais, entradas de seleção, busca, limite, empate e repetição. `test_selo_gestao_he_leitura_individual.py:166-189` |
| A-R4 | O teste de recorte acusa o retrato inteiro entregue a `enriquecer`. O teste direto caracteriza campos, opções, calendário, decisões, totais e filtros. `test_selo_gestao_he_leitura_individual.py:191-296` | [nao verificado]

Execução dos REDs e caracterizações [nao verificado].

### Mutantes para o Code plantar

**1. Devolver o retrato inteiro ao enriquecimento.** `gestao_he.py:429-435`

Antes:

```python
    _so = str(colab or '').strip()
    if _so and _ret:
        _ret = dict(_ret, colabs=[c for c in (_ret.get('colabs') or []) if str(c['colab']) == _so])
    _vis = enriquecer(_ret, limite=limite, busca=(busca or '').strip())
    return ['%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
            for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
            and (d.get('acima') or not so_acima)]
```

Depois:

```python
    _so = str(colab or '').strip()
    _vis = enriquecer(_ret, limite=limite, busca=(busca or '').strip())
    return ['%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
            for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
            and (d.get('acima') or not so_acima)
            and (not _so or str(c['colab']) == _so)]
```

Queda esperada em A-R1 e A-R4. `test_selo_gestao_he_leitura_individual.py:124,191`

**2. Restaurar a avaliação antecipada do nome reserva.** `gestao_he.py:291-293`

Antes:

```python
            pracas[_pr.pk] = _pr.nome if hasattr(_pr, 'nome') else str(_pr)
            postos[_po.pk] = _po.nome if hasattr(_po, 'nome') else str(_po)
```

Depois:

```python
            pracas[_pr.pk] = getattr(_pr, 'nome', str(_pr))
            postos[_po.pk] = getattr(_po, 'nome', str(_po))
```

Queda esperada em A-R2. `test_selo_gestao_he_leitura_individual.py:138`

**3. Normalizar o filtro como inteiro.** `gestao_he.py:429`

Antes:

```python
    _so = str(colab or '').strip()
```

Depois:

```python
    _so = str(colab or '').strip()
    if _so.isdigit():
        _so = str(int(_so))
```

Queda esperada em A-R3, seleção com zero à esquerda. `test_selo_gestao_he_leitura_individual.py:166`

**4. Reduzir a janela ou modificar o retrato original.** `gestao_he.py:431`

Trecho antes:

```python
        _ret = dict(_ret, colabs=[c for c in (_ret.get('colabs') or []) if str(c['colab']) == _so])
```

Mutante da janela:

```python
        _ret = dict(_ret, data_ref=_ret['data_ini'],
                    colabs=[c for c in (_ret.get('colabs') or []) if str(c['colab']) == _so])
```

Mutante da foto:

```python
        _ret['colabs'] = [c for c in (_ret.get('colabs') or []) if str(c['colab']) == _so]
```

Queda esperada em A-R4, pela conferência dos metadados e da integridade da foto compartilhada. `test_selo_gestao_he_leitura_individual.py:191-208`

**5. Deduplicar ocorrências.** `gestao_he.py:433-435`

Antes:

```python
    return ['%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
            for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
            and (d.get('acima') or not so_acima)]
```

Depois:

```python
    return list(dict.fromkeys('%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
                              for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
                              and (d.get('acima') or not so_acima)))
```

Queda esperada em A-R3 pela perda da ocorrência repetida. `test_selo_gestao_he_leitura_individual.py:166-189`

**6. Inverter a ordem das pessoas.** `gestao_he.py:379`

Antes:

```python
    saida.sort(key=lambda x: (-x['maior'], x['nome']))
```

Depois:

```python
    saida.sort(key=lambda x: (-x['maior'], x['nome']), reverse=True)
```

Queda esperada em A-R3 e A-R4. `test_selo_gestao_he_leitura_individual.py:166,237`

**7. Excluir cadastro ausente.** `gestao_he.py:287`

Antes:

```python
        obj = cad.get(c['colab'])
```

Depois:

```python
        obj = cad.get(c['colab'])
        if obj is None:
            continue
```

Queda esperada em A-R3. `test_selo_gestao_he_leitura_individual.py:166`

**8. Cortar dentro de `enriquecer`, antes das opções.** `gestao_he.py:286`

Antes:

```python
    for c in colabs:
```

Depois:

```python
    for c in colabs:
        if _colab and str(c['colab']) != _colab:
            continue
```

Queda esperada em A-R4 pela perda das opções das outras pessoas. `test_selo_gestao_he_leitura_individual.py:285-286`

**9. Substituir nomes vazios ou nulos pela reserva.** `gestao_he.py:291-293`

Antes:

```python
            pracas[_pr.pk] = _pr.nome if hasattr(_pr, 'nome') else str(_pr)
            postos[_po.pk] = _po.nome if hasattr(_po, 'nome') else str(_po)
```

Depois:

```python
            pracas[_pr.pk] = getattr(_pr, 'nome', None) or str(_pr)
            postos[_po.pk] = getattr(_po, 'nome', None) or str(_po)
```

Queda esperada em A-R2. `test_selo_gestao_he_leitura_individual.py:138-164`

### Entrega e pendências

- Produção: +6/-5 linhas. `app/ponto/services/gestao_he.py:291-293,428-435`
- Testes: cinco testes novos, 296 linhas. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:1-296`
- Diff total: +302/-5, dois arquivos.
- Sintaxe AST e espaços conferidos nos dois arquivos.
- RED executado, mutantes mortos, suíte, desempenho em produção e entrega da competência 12/2026 [nao verificado]. Essas certificações ficam com os responsáveis indicados no brief. [nao verificado]

LEI-AKITA: origem=app/ponto/services/gestao_he.py:291-293,428-435, testemunha=app/ponto/services/he_pendente_lavrado.py:313-319 e app/ponto/services/dia_pago.py:836-914, RED=app/ponto/tests/test_selo_gestao_he_leitura_individual.py:124,138, quem-mais-le=app/chamados/services/resolver.py:68 e app/chamados/services/resolver_he.py:32 e app/ponto/views.py:600,671,817,966, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:39 · sessao 03c2cdf82f5a · RETRATO-PDF-CORTA-POR-QUE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 12 | proximo: corrigir Proibido no chat; seguir censo | onde: app/relatorios/pdf_base.py:164
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | prova vermelho | vez verde [nao verificado]

### DIVERGENCIA

- **D1 — Proibido × PROVA.** «Gravar qualquer dado» impede literalmente a emissão auditável exigida pelos testes. A porta grava `RegistroPDFAuditavel` em toda emissão, inclusive na sombra. O PRINCIPIO bloqueia regressões. Correção mínima: «Proibido gravar dados de negócio; preservar o registro auditável normal da emissão». `app/relatorios/pdf_base.py:95` · `app/folha/tests/test_retrato_pdf.py:105` · `CLAUDE.md:167`

### OBSERVACAO

1. **Reabertura.** A obra está arquivada como FEITA. O aval autoriza reabertura, BACKLOG aberto e PROXIMO.md. Registrar também o corte, o prompt e o DESPACHO no RELATO, preservando a história anterior. `app/docs/BACKLOG.md:2213` · `app/docs/CORTES.md:936` · `CLAUDE.md:322-327`

2. **Item 1 — largura.** A4 paisagem, 297 mm menos duas margens de 8 mm = 281 mm nominais. A tabela atual soma 264 mm. Sobram 17 mm antes dos paddings da área interna. Pode-se ampliar Depende de usando essa folga. Se insuficiente, redistribuir as demais larguras, cuja escolha ficou para o construtor. `app/relatorios/pdf_base.py:153-155` · `app/folha/views_retrato.py:488` · anexo `x_3`, linha 494.

3. **Dois donos.** O juiz já fornece rótulos com contagem separados por `\n`. A string simples aceita essa quebra explícita, preservando a cor do LED. Medir o maior segmento individual, inclusive com o vocabulário da Gestão. A hora permanece na obra própria. `app/folha/retrato_folha.py:640-646` · `app/folha/retrato_folha.py:679-680` · `app/docs/BACKLOG.md:1713`

4. **Item 2.** Férias já carrega `colaborador__posto` por `select_related`. Usar `posto.nome` evita a empresa acrescentada por `Posto.__str__`. As cores das linhas vivem em `row_styles`, vermelho `#c0392b` e âmbar `#b9770e`. Na HE, TOTAL recebe Helvetica-Bold pela última linha do `TableStyle`. `app/relatorios/services.py:314,343-353` · `app/colaboradores/models.py:276-277` · `app/ponto/views.py:862-872`

5. **Item 3.** Três chamadas a `tabela`: Top Faltosos, Melhores Scores e Férias Vencidas. Todas recebem nome e empresa inteiros, sem truncamento prévio. O limite de registros das consultas deve permanecer. A tabela de KPIs é independente e soma 210 mm para uma página com 180 mm nominais úteis. `app/inteligencia/views.py:541-553,593,614-632`

6. **Item 4 — inventário estático.** Encontrei 14 arquivos de produção que instanciam `Table`, distribuídos conforme o aval abaixo. A conferência dimensional de cada célula fica para o censo. `app/relatorios/views.py:1465` · `app/core/relatorio_pdf.py:86`

   - **Cinco PDFs da fatia:** retrato (`app/folha/views_retrato.py:487`), férias (`app/relatorios/services.py:356`), HE (`app/ponto/views.py:865`), inteligência (`app/inteligencia/views.py:577`) e histórico de chamados, suas duas tabelas superiores (`app/relatorios/pdf_chamados.py:72,91`). Os cortes de assunto, descrição e mensagem deste último ficam no BACKLOG. `app/relatorios/pdf_chamados.py:118-148`
   - **Somente BACKLOG:** espelho (`app/relatorios/pdf_espelho.py:427,715`), PDF do TXT (`app/folha/pdf_export.py:219,246,266`) e seleção de holerites, que delega ao gerador compartilhado (`app/holerite/views.py:1038` · `app/core/relatorio_pdf.py:86`).
   - **Não citados:** propostas de escala (`app/escala/proposta_pdf.py:139`), cadastro × realidade (`app/escala/services/cadastro_realidade.py:1502`), validação do export (`app/folha/validacao_pdf.py:121`), retidos (`app/folha/retidos_pdf.py:106`), furos (`app/relatorios/furos_pdf.py:70,114`) e relatório de colaboradores (`app/relatorios/views.py:1465`).
   - O gerador compartilhado do holerite também atende Gestão de Campo. Censar esse consumidor; eventual cura adicional exige destino conforme o escopo literal. `app/core/views_painel_campo.py:159` · `CLAUDE.md:28-29`

7. **Reuso.** Já existem `_p_txt` e `_p`, locais a `_pdf_colaboradores`, com escape de `&`, `<`, `>` e retorno de `Paragraph`. O gerador comum também usa `Paragraph(escape(...))`. Duas implementações seriam duplicação de apresentação; a regra de autoridade incide sobre derivação de negócio. O aval pede expressamente reutilização. `app/relatorios/views.py:1456-1460` · `app/core/relatorio_pdf.py:80` · `app/docs/GLOSSARIO.md:26`

8. **Sombra.** Nome e CPF do colaborador são mascarados por PK. O nome do posto está expressamente isento como estabelecimento. A imagem pode mostrar o posto verdadeiro com a pessoa mascarada. O laudo também deve preservar a máscara e omitir dados pessoais identificáveis. `bin/sombra_mascara.py:65-69` · `bin/sombra_regras_pessoais.py:193-198` · `CLAUDE.md:159`

9. **Caso de origem e prova.** Completar o identificador mascarado e a competência no PRONTO antes da construção, indicando dia inaplicável ao caso de lista. O RED dimensional, os contraexemplos e a imagem devem integrar o laudo. `CLAUDE.md:21-22,46-49` · `app/docs/CORTES.md:891`

10. **Auditoria.** A mudança visual altera os bytes canônicos e consequentemente o SHA-256 da nova emissão, registrado e impresso no rodapé. A emissão cria registro novo. Os anteriores não são reescritos por essa porta. `app/relatorios/pdf_base.py:159-186`

11. **Dinheiro e exportada.** Nenhuma relavratura ou regeneração de retidos, espelho, holerite ou TXT decorre dessa cura visual. O PDF de retidos é gerado pela porta própria sob demanda, e o PDF do TXT lê o conteúdo gravado. `app/folha/views.py:860-902` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-33` · `app/docs/LEIS.md:144`

12. **VEZ e rito.** A ordem expressa é compatível com construção encadeada, vaga livre e pouso em comboio certificado. Reabrir somente após encerrar a construção que toca o mesmo arquivo. Comboio segue os limites de 30 minutos, certificação da mesma árvore e deploy imediato. Mão única dispara por `app/folha/views_retrato.py` e `app/ponto/views.py`; o restante do rito permanece devido, inclusive padrão nomeado, censo, mutantes e opus final. `.claude/skills/raias-e-pouso/SKILL.md:36-49` · `bin/mao_unica.py:26-27,233-248` · `CLAUDE.md:65-69,176-178`

### NAO VERIFICADO

- Identidade raspada, competência e presença efetiva do caso de origem na sombra. Quantidade de nomes/postos excedentes e confirmação de que o posto cabe em duas linhas. [nao verificado]
- Commit da parte A `7c6f90bd4`, coincidência integral com o anexo, estado das vagas e avais TABELA-PRONTA-JA e RESOLVER-ESPERA-VISIVEL de 27/12. [nao verificado]
- Execução dos testes, renderização, impacto efetivo zero e publicações anteriores. [nao verificado] [nao verificado]

## 27/12 07:37 · sessao ade995d6fe9f · CENTRAL-DE-ACAO-LISTA-F2 · leitura · origem=Code

RESUMO: achado | proximo: abrir o construtor B1 da CENTRAL-DE-ACAO-LISTA-F2 sobre a arvore da lista | onde: app/chamados/services/resolver.py:139

O censo encontrou três ajustes importantes para a construção: conservar os casos entregues antes da contagem, obter as referências das perguntas escolhidas pelos leitores atuais e impedir que os ramos de frase com texto livre sejam materializados. `app/chamados/services/resolver.py:139-145,177-205`, `app/chamados/services/resolver_caso.py:151-169,414-433`.

A cópia fornecida foi examinada somente em leitura. A identificação de HEAD e a limpeza pelo Git estão [nao verificado], pois a cópia veio sem metadados Git.

# PARTE A — Censo refeito

## A1. O que mudou no dossiê

| Assunto | Situação na árvore atual |
|---|---|
| Universo | `chamados_por_lado` continua dependendo de `qs_vivos` e `particionar_verbos`, mas devolve somente o lado. Para guardar o verbo original será necessário expor o resultado da mesma partição. `app/chamados/services/resolver.py:41-44` |
| `fila` | Passou da linha 99 para 119. Recorta localização e pessoa antes do juiz do dia, depois recorta por data e consulta folha paga. Recebe os mapas `julgadas` e `dias_batidas`. `app/chamados/services/resolver.py:119-145` |
| Entregues | A perda de identidade continua. As linhas dos chamados pagos existem até 140 e viram contador na 141. A extração deve ocorrer nesse ponto. `app/chamados/services/resolver.py:139-143` |
| Posto e praça | Um posto ou praça existente permanece selecionado mesmo depois de sair seu último caso. ID inválido é retirado do filtro. `app/chamados/services/resolver.py:104-116,126-133` |
| Dia | `dia_do_fato` e dia apresentado passaram a existir separadamente. Pedido apresenta a abertura. O histórico das batidas é compartilhado pelo mapa da consulta. `app/chamados/services/resolver.py:82-89`, `app/chamados/juizes.py:179-215` |
| Competência HE | `casos_de_he` já fornece `competencia_he=(mes, ano)`. A chave usada pela gaveta continua sendo `he` mais a data. `app/chamados/services/resolver.py:61-79` |
| Enriquecimento | `enriquecer_casos` passou para 381. Julga primeiro as perguntas que podem aparecer na linha, reaproveita julgamentos positivos e negativos, e completa a competência em separado. `app/chamados/services/resolver_caso.py:365-433` |
| C14 | `perguntas_da_competencia_da_pagina` decide quais perguntas adicionais precisam ser julgadas para responder mês e ano. A otimização pode dispensar fatos posteriores da mesma competência. Guardar mês e ano é suficiente para a coluna Folha. `app/chamados/juizes.py:2742-2790` |
| C6 | Cargas por mês, tarefa reduzida aos insumos da vida da pergunta e histórico de turnos seletivo. `app/chamados/juizes.py:2717-2731,2865-2887`, `app/chamados/services/tarefa_do_dia.py:1284-1297`, `app/chamados/services/carga_pergunta_viva.py:163` |
| Última resposta | `com_resposta` usa `DecisaoPergunta.composta` no instante recebido, confirma o juiz da resposta válida e escolhe por `(respondida_em, pk)`. Já devolve a data, mas ainda perde a PK vencedora. `app/chamados/services/resolver.py:177-205` |
| Apresentação | A página agora chama efetivamente o enriquecedor e `apresentar_linhas`. A gaveta também enriquece seu primeiro caso para atualizar a linha da lista após o ato. `app/chamados/views_resolver.py:110-115,268-270,317-320` |
| Período | A abertura começa no menor início da competência anterior entre as empresas visíveis. Filtro explícito prevalece. Ver todos inclui antigos e sem dia. O dia interno da gaveta tem finalidade própria. `app/chamados/views_resolver.py:65-80` |
| Paginação | Conjunto de PKs em mapa de bits assinado, com salt próprio. Próxima seleciona os inéditos e Anterior desempilha os últimos vistos pela ordem atual. `app/chamados/views_resolver.py:83-107,253-267` |
| HE não medida | Há tratamento por empresa e período para `medida`, `mista`, `ausente`, `sem_recorte` e `sem_permissao`. Zero casos sozinho não responde essa informação. `app/chamados/views_resolver.py:140-171,202-214` |
| Fotografia da tela | A página assina as chaves, lados e motivos de todos os casos das pessoas mostradas. A gaveta devolve diferenças e os dados do primeiro caso atualizado. `app/chamados/views_resolver.py:124-137,280-286,360-365`, `app/templates/chamados/partials/_resolver_pessoa.html:4-9` |

**Estimativas do dossiê envelhecidas.** Os custos antigos de julgamento por pessoa e pergunta não servem como medida da reconstrução sobre esta árvore, que já contém as cargas compartilhadas. Os 25,0 s e 15,5 s são os números informados em x_1 e x_5. A duração atual da reconstrução permanece [nao verificado]. `app/chamados/juizes.py:179-215,2717-2731,2865-2887`.

## A2. Colunas definitivas dos casos

Nome proposto `CasoResolverLavrado`. Uma linha por caso, incluindo chamado de folha entregue. A tabela da tela permanece agrupada por pessoa. `app/chamados/services/resolver.py:139-164`.

| Coluna | Fonte e unidade | Leitor atual |
|---|---|---|
| `id` | PK técnica, inteiro | Identificação física da projeção proposta. |
| `tipo` | Código fechado `chamado/he` | Distinção das duas fontes. `app/chamados/services/resolver.py:53-79` |
| `chamado_id` | PK original, nulo para HE | Chave e abertura da gaveta. `app/chamados/services/resolver.py:57,150`, `app/templates/chamados/resolver.html:63` |
| `colaborador_id` | PK da pessoa | Agrupamento, ordem, busca e paginação. `app/chamados/services/resolver.py:153-164`, `app/chamados/views_resolver.py:255-266` |
| `empresa_id` | PK da empresa atual no chamado e do recorte na HE | Filtro e chave HE. `app/chamados/services/resolver.py:58,78,94-96` |
| `posto_id`, `praca_id` | PKs cadastrais anuláveis | Filtros e duas colunas da tela. `app/chamados/services/resolver.py:47-50,126-133`, `app/templates/chamados/resolver.html:64-65` |
| `verbo` | Código original da partição, nulo para HE | Autoridade da classificação. `app/chamados/services/verbos.py:30-62` |
| `lado` | Código `resolver/cobrar` | Pílulas e agrupamento. `app/chamados/services/resolver.py:31,99-101`, `app/chamados/views_resolver.py:224-233` |
| `motivo` | Código do catálogo | Coluna e pílulas de motivo. `app/chamados/catalogo/modulos.py:219`, `app/chamados/services/resolver.py:167-169`, `app/templates/chamados/resolver.html:67` |
| `dia_fato` | Data do juiz, anulável | Distinção do fato, inclusive no Pedido. `app/chamados/services/resolver.py:82-89` |
| `dia` | Data apresentada, anulável | Período, ordem e coluna Dia. `app/chamados/services/resolver.py:92-96,148-155`, `app/templates/chamados/resolver.html:70` |
| `abertura` | Data local da criação ou dia da HE | Desempate, indicação de caso sem dia e idade. `app/chamados/services/resolver.py:57-58,77,150,216-220` |
| `competencia_mes`, `competencia_ano` | Inteiros, ambos nulos quando C14 não tem fato | Folha. `app/chamados/services/resolver_caso.py:399-403,418-427`, `app/chamados/services/resolver.py:221-222` |
| `folha_paga` | Booleano K10 para chamado | Contador Folha já entregue. `app/chamados/services/resolver.py:139-143`, `app/chamados/views_resolver.py:231-233` |
| `minutos_he` | Minutos inteiros, nulo para chamado | Frase da HE. `app/ponto/services/gestao_he.py:428-434`, `app/chamados/services/resolver_caso.py:154-155` |
| `estado_he` | Código `sem_decisao`, nulo para chamado | Testemunha do universo selecionado. `app/ponto/services/gestao_he.py:431-434` |
| `resposta_pergunta_id` | PK da pergunta vencedora, anulável | Leitura em lote da Resposta. `app/chamados/services/resolver.py:182-198` |
| `resposta_em` | Instante da resposta composta vencedora | Esperando há e eleição da resposta. `app/chamados/services/resolver.py:187-198,216-220` |
| `pergunta_exibida_id` | PK da pergunta padrão escolhida, anulável | Chegou e viu. `app/chamados/services/resolver_caso.py:66-73,407-432` |
| `frase_calculada` | Frase derivada exclusivamente de fatos estruturados seguros, anulável | O que falta. `app/chamados/services/resolver_caso.py:83-93,151-169`, `app/templates/chamados/resolver.html:68` |
| `frase_origem` | Código fechado do ramo que exige leitura da origem | Assunto/título, ausência ou contexto de exceção. `app/chamados/services/resolver_caso.py:151-169` |
| `frase_ausencia_id` | PK da ausência validada pelo apresentador, anulável | Rótulo da ausência lido na origem. `app/chamados/services/resolver_caso.py:136-159` |
| `versao_lista` | Código da versão das autoridades | Compatibilidade da projeção. `app/docs/PLANO-PADROES.md:11,28-34` |
| `lista_lavrada_em` | Instante da fotografia | Frescor e diagnóstico. `app/folha/models.py:375-403` |

### Ajustes à proposta do x_2

- `verbo` e `estado_he` têm utilização estrutural, sem leitor visual independente. O primeiro deve ser colhido da partição original, pois Resolver agrega Validar e Decidir. O segundo conserva a condição de entrada da HE. `app/chamados/services/resolver.py:31,41-44`, `app/ponto/services/gestao_he.py:431-434`.
- A coluna Resposta apresenta `resposta_lista`. Pedido e HE mostram traço nessa coluna. A gaveta usa ainda `resposta`, com apresentação diferente. `app/chamados/services/resolver.py:195-204`, `app/templates/chamados/resolver.html:69`, `app/templates/chamados/partials/_resolver_pessoa.html:43`.
- `abertura` em data local é suficiente para reproduzir a idade em dias e a apresentação atual. A idade muda com o relógio da leitura. `app/chamados/services/resolver.py:208-225`.
- **Achado novo de sigilo:** além do residual assunto/título, a frase de exceção interpola `hora_tentativa`, proveniente inclusive de POST. O cadastro de ausência também admite nomes e códigos introduzidos administrativamente. Esses ramos exigem referência à origem. `app/chamados/services/resolver_caso.py:157-169`, `app/ponto/services/triagem_batida.py:330,364,376`, `app/ponto/models.py:567-585`.
- A medição de HE por recorte, inclusive ausência de retrato, permanece na autoridade atual. Escolha técnica para a F4: obter essa informação em separado pela fonte vigente, pois um recorte sem casos pode estar medido ou ausente. `app/chamados/views_resolver.py:140-171`, `app/ponto/services/gestao_he.py:477-509`.

Nome, CPF, posto, praça, supervisor, texto da resposta, texto residual, Chegou e viu e idade da espera são resolvidos na leitura. Pílulas, total de pessoas e outros casos são agregações das linhas do recorte. `app/core/filtro.py:159-205`, `app/chamados/services/resolver.py:158-169,208-225`, `app/chamados/services/pergunta_no_aparelho.py:59-87`.

**Chaves idempotentes propostas**

- Chamado: `chamado_id`.
- HE: `empresa_id + competencia_ano + competencia_mes + colaborador_id + dia`.

A primeira preserva chamados distintos do mesmo dia. A segunda preserva a empresa e a competência de cada fotografia, mesmo quando o cadastro da pessoa mudou. `app/chamados/services/resolver.py:53-79`, `app/chamados/tests/test_resolver.py:461-470`.

## A3. Escritores e leitores

### Escritores das fontes

O inventário nominal está consolidado pelos 41 itens de A5, que incluem as portas de chamado, disputa, pergunta, batida, célula, HE, ausência, cadastro, escala e folha. A declaração estrutural correspondente encontra-se em `app/core/portas.py:198-246,401-408,451-517`.

Complementos de escrita que precisam entrar no censo da F3:

| Fonte | Escritores e testemunhas |
|---|---|
| Estado do chamado, contexto e texto | `app/chamados/models.py:143,505,866,929,1157,1468,1830,1848`, `app/chamados/services/contexto.py:62-131`, `app/chamados/services/texto.py:21`, `app/chamados/tests/test_porta_contexto.py:220,227,290,294` |
| Estado e decisão da pergunta | `app/chamados/models.py:3731,3751,3809,3957,4003,4074,5303`, `app/chamados/services/disputa_emissao.py:1636,1801,1896,1944,1987`, `app/chamados/services/fio.py:1268,1467,1982,2008`, `app/chamados/veredito_lavrado.py:263`, `app/chamados/services/relavra_via.py:106,142,188` |
| HE | `app/ponto/services/he_pendente_lavrado.py:238-311`, `app/ponto/portas/he.py:66,84,178,317,443,461` |
| Batida e célula | `app/ponto/tests/test_chokepoint_batida_gate.py:42,72`, `app/ponto/tests/test_chokepoint_celula_gate.py:50,59,70`, `app/ponto/tests/test_porta_batida.py:90`, `app/ponto/tests/test_porta_retratar_batida.py:112` |
| Cadastro, escala e ausência | `app/colaboradores/tests/test_porta_colaborador.py:28,40`, `app/colaboradores/tests/test_porta_cadastro.py:26`, `app/escala/tests/test_porta_escala.py:43,52,58,69,95,105`, `app/ponto/tests/test_porta_ausencia_ferias.py:85,106,144` |
| Folha | `app/folha/tests/test_porta_folha.py:33,49,74,81` |
| Nota e aparelho | `app/chamados/tests/test_porta_nota_do_fio.py:44,49,65`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:145,412,492` |

O censo das escritas ORM é cobrado em `app/core/tests/test_censo_escritas.py:298-358` e `app/chamados/tests/test_chokepoint_chamado_gate.py:350-418`. Cobertura das chamadas dinâmicas e execução efetiva dos selos [nao verificado].

### Leitores das funções tocadas pela F2

| Função | Chamadores atuais |
|---|---|
| `chamados_por_lado`, `casos_de_chamado`, `casos_de_he`, `_com_dia` | `app/chamados/services/resolver.py:124-142,234-243` |
| `fila`, `por_pessoa`, `do_quadro` | `app/chamados/views_resolver.py:251-253` |
| `locais_selecionados` | `app/chamados/services/resolver.py:129`, `app/chamados/views_resolver.py:314` |
| `por_motivo` | `app/chamados/views_resolver.py:218` |
| `com_resposta` | `app/chamados/views_resolver.py:268`, `app/chamados/services/resolver.py:253` |
| `apresentar_linhas`, `enriquecer_casos` | `app/chamados/views_resolver.py:110-115,269,320` |
| `da_pessoa`, `no_recorte` | `app/chamados/views_resolver.py:317,330` |
| `diferenca` | `app/chamados/views_resolver.py:137` |
| `frase_do_caso` | `app/chamados/services/resolver_caso.py:328,420,425`, `app/chamados/services/resolver_he.py:70` |

Testes que chamam, interceptam ou enumeram essas funções: [nao verificado]

- `app/chamados/tests/test_resolver_decide.py:335-355,1102` — montagem única, custo e contrato do mapa de lados.
- `app/chamados/tests/test_resolver_lista.py:345-412` — enriquecimento somente dos principais, supervisor em lote, leitura sem escrita.
- `app/chamados/tests/test_resolver_lista_autoridades.py:39-59,204-209,284-326,348-352,402-404,526,606-610,633-637,652-673,730-755,789-799,821-833` — chamadas diretas às autoridades da montagem e da frase.
- `app/core/tests/test_medida_turno_do_par.py:347,355` — enumeração da abertura do chamado e da view da gaveta.
- `app/chamados/tests/test_resolver.py:154-379,384-613` — comportamento integrado.
- `app/chamados/tests/test_resolver_lista.py:102-320,412-462` — período, resposta, fotografia, HE e paginação.
- `app/core/tests/test_smoke_resolver_lista.py:66,170,228,265,355,445` — contrato no navegador.

### Autoridades compartilhadas consumidas pela F2

| Autoridade | Outros leitores |
|---|---|
| Universo e partição | `app/chamados/services/painel.py:188,230`, `app/chamados/services/fila.py:55,117`, `app/chamados/services/na_fila.py:19`, `app/chamados/services/verbos.py:205`, `app/chamados/juizes.py:1837`, `app/chamados/views_arquivar.py:137`, `app/chamados/views_cobrar.py:85`, `app/api/views_mensageria.py:406-408,465-466,1057,1167-1168`, `app/core/context_processors.py:90`, `app/colaboradores/services/ficha.py:154-155`, `app/colaboradores/services/feriado_do_posto.py:254` |
| Créditos | `app/chamados/services/verbos.py:34`, `app/chamados/management/commands/medir_passivo_slot_celula.py:206` |
| Dia do fato | `app/chamados/services/juizes_do_dia.py:95`, `app/chamados/services/fila_por_causa.py:162,319,367`, `app/escala/services/propositor.py:633`, `app/colaboradores/services/feriado_do_posto.py:255`, `app/chamados/juizes.py:2775` |
| C6 e C14 em lote | `app/chamados/juizes.py:2777-2780,2860`, `app/chamados/services/resolver_caso.py:53,361,372-376,395-403` |
| K10 | `app/chamados/juizes.py:2821`, `app/chamados/services/cobranca_folha.py:78`, `app/ponto/services/fechamento.py:1920`, `app/folha/services/competencia_paga.py:30` |
| Resposta válida | `app/chamados/services/resolver.py:182,298`, `app/chamados/services/verbos.py:345`, `app/chamados/services/materializacao.py:2456`, `app/chamados/juizes.py:1989,1997`, `app/chamados/models.py:4268` |
| HE | `app/ponto/views.py:600,671`, `app/chamados/views.py:858`, `app/relatorios/views.py:52`, `app/chamados/services/resolver_he.py:121-122,152-153`, `app/folha/export.py:1137`, `app/folha/porta_export.py:720` |
| Supervisor | `app/core/views_supervisao_campo.py:29,184`, `app/escala/services/furos_diarios.py:144`, `app/colaboradores/views.py:718`, `app/colaboradores/services/estrutura.py:214,286` |
| Aparelho | `app/chamados/services/resolver_caso.py:429`, `app/chamados/services/fio.py:713`, `app/chamados/services/acoes_chamado.py:422`, `app/chamados/views.py:429` |

Comandos adicionais que dependem dessas autoridades:

- Universo: `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:58`, `arquivar_competencia_encerrada.py:100`, `arquivar_prescritos.py:50`.
- Dia: `app/chamados/management/commands/nomear_marco_por_lampada.py:51`, `arquivar_competencia_encerrada.py:102`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:142`, `app/ponto/management/commands/curar_residuo_bug115.py:77`.
- Resposta: `app/chamados/management/commands/bug_par_103.py:73`, `auditar_invariantes_chamados.py:1605`, `app/ponto/management/commands/reconciliar_grade.py:460`.

Nos dois últimos grupos, os caminhos abreviados pertencem ao diretório explicitado imediatamente antes.

**Cuidado do escritor individual:** o crédito depende do universo vivo entregue à função. A âncora do fio prefere o destino quando existe; o crédito prefere o destino quando está vivo. O escritor deve obter a partição global e depois recortar a pessoa, conservando pai e destinos atingidos. `app/chamados/services/raiox.py:65-82`, `app/chamados/services/fio.py:98-118`, `app/chamados/services/resolver.py:41-44`.

## A4. Selos das duas tabelas

| Selo | Exigência |
|---|---|
| `app/core/tests/test_contract_escritores_estado.py:15-39,179-219` | Campos de estado e carimbo com escritores declarados e existentes. Campos dormentes do aviso têm censo vazio até F3. |
| `app/core/portas.py:40-100,123` | Cadastrar os dois modelos e a porta canônica em `FAMILIA_DE` e `PORTAS`. |
| `app/core/tests/test_censo_escritas.py:298-358` | Entidades registradas, portas reais e censo das escritas. |
| `app/chamados/tests/test_chokepoint_chamado_gate.py:350-418` | Zero escritores fora da porta, teto e allowlist vazios. |
| `app/core/contratos_estruturais.py:501-506` | Célula verde de escritor único, incluindo prova real de idempotência. |
| `app/core/tests/test_selo_contratos_estruturais.py:67-105,133-168` | Testes existentes, exceções vazias e prova de idempotência. |
| `app/chamados/tests/test_porta_chamado_e3.py:42-91` | Integrar a prova dos novos modelos à idempotência da família. |
| `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:69-76,141-213` | Coerência dos carimbos nas operações individuais e em lote. |
| `app/chamados/tests/test_contract_left_join.py:12-36` | Respeitar a regra das consultas por relações reversas. |
| `app/chamados/tests/test_e4b_c12_selo.py:121-169` | Conservar inventário de migrations que escrevem estado de chamado. |
| `app/chamados/tests/test_contract_crons.py:229-255` | Declarar o novo comando manual em `FORA_DE_PIPELINE`. A declaração cabe à sessão. `app/config/crons.py:843`, `CLAUDE.md:331-334` |
| `bin/sombra_regras_pessoais.py:82-99,162-180,234-239` | Inventariar colunas novas e justificar isenções de códigos, referências e carimbos. |
| `bin/inventario_pessoal_dos_modelos.py:46-93`, `bin/tests/test_inventario_pessoal_no_commit.sh:43-65` | Conferência dos modelos e colunas efetivamente existentes. |
| `bin/sombra_selo_pessoal.py:23-36`, `bin/sombra.sh:396-439` | Conferência do banco efetivamente mascarado. |
| `bin/deploy.sh:166-187,287-295`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:19-25,115-119` | Plano da migration e portões anteriores à execução. |

A

[truncado em 20000 de 55962 caracteres]

## 27/12 07:37 · sessao 128fd9208bb3 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO dos cinco mutantes | onde: app/folha/tests/test_gestao_txt.py:251

- **T-1 — a22_m03:** substituir `empresas_visiveis()` por `Empresa.objects` faz cair `porta.assert_not_called()`. `app/folha/tests/test_gestao_txt.py:251`.
- **T-2 — a22_m05:** remover a guarda do caminho permite vazar `pagina=3`, quebrando a igualdade dos parâmetros. `app/folha/tests/test_gestao_txt.py:468`.
- **T-3 — a22_m06:** remover a filtragem dos campos permite vazar `estranho=1`, quebrando a igualdade da volta canônica. `app/folha/tests/test_gestao_txt.py:473`.
- **T-4 — a22_m09:** apagar o cabeçalho faz a asserção receber `None` em vez de `he`. `app/folha/tests/test_gestao_txt.py:490`.
- **T-5:** alterações restritas aos dois arquivos de teste autorizados. [nao verificado]
- **T-6 — a22_m16:** acrescentar o `count()` em `_atalhos` quebra a igualdade das consultas mensais. O teste confirma acesso ao atalho e exclui especificamente a consulta legítima de frescor. `app/folha/tests/test_gestao_folha.py:1017`, `app/folha/tests/test_gestao_folha.py:1041`, `app/folha/retrato_folha.py:1646`.

**Diff:** 24 linhas (21 inserções e 3 remoções), dentro do teto de 32. AST e `git diff --check` aprovados.

**[nao verificado]** Resultado da suite e execução individual dos cinco mutantes, reservados ao Code. [nao verificado]

LEI-AKITA: origem=folha/views.py:135 e folha/views_gestao.py:127, testemunha=respostas HTTP e SQL capturado, RED=cinco mutantes descritos, quem-mais-le=templates/folha/gestao.html:81, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:36 · sessao 70c26206ae5e · SMOKE-NAVEGADOR-NAO-FECHA · verificador · origem=Code

RESUMO: bloqueia 8 | fila 5 | commit 61525a7e546786f4b8bcd44e893abce6aa8c42c2 | proximo: corrigir os bloqueios e certificar os novos REDs | onde: app/escala/tests/test_o122_etapa2_clique.py:183

## Bloqueios

### B1 — Três portas ficaram fora da cura

O lote 2D continua por construir. Os três testes ainda esperam a saída do Chromium com `--dump-dom` e `--virtual-time-budget=4000`. [nao verificado]

- O122 — `app/escala/tests/test_o122_etapa2_clique.py:183-192`.
- Folga calendário — `app/escala/tests/test_smoke_clique_folga_calendario.py:192-205`.
- Wizard preview — `app/escala/tests/test_smoke_clique_wizard_preview.py:114-117`.

**Bloqueia:** permanecem 24 aberturas sujeitas ao caso de origem, conforme o censo x_2.

**Menor correção:** entregar 2D preservando a recarga do O122, os quatro resultados da folga e o último POST do wizard, respectivamente cobrados nas linhas `221`, `389-392` e `167` dos arquivos citados.

### B2 — O selo do lote 2G não foi entregue

O selo reconhece `executa_com_prazo` para selecionar arquivos do censo, mas fiscaliza somente as APIs de lançamento direto. Qualquer argv de Chromium entregue ao helper antigo continua permitido.

- `app/core/tests/test_selo_smoke_processo.py:18,95,1345-1351,1483-1496`.
- A asserção final ainda manda usar `executa_com_prazo`. `app/core/tests/test_selo_smoke_processo.py:2520-2523`.

**Bloqueia:** a própria permanência das três portas de escala demonstra a brecha.

**Menor correção:** fiscalizar a chamada resolvida ao helper, incluindo aliases, argv em variável e comandos sem flags de dump. Preservar os chamadores legítimos do driver CDP.

### B3 — O primeiro sinal autoriza devolver documento ainda incompleto

O observador exige documento completo, texto presente e ausência de marca pendente. A leitura final ignora essas três condições. `app/core/tests/smoke_feriado_chromium.js:73-80,315-328`.

Dois caminhos problemáticos:

- Uma página publica `OK`, navega e a nova página apresenta texto provisório. O driver devolve esse texto como veredito concluído. O próprio R10 exige aceitar um documento ainda em estado `interactive`. `app/core/tests/test_smoke_veredito_encerra.py:100-102,224-228`.
- Qualquer contexto da sessão pode chamar diretamente `smokeRegistra`. O receptor aceita o binding sem conferir o contexto principal. Um iframe pode iniciar o encerramento enquanto a página principal continua pendente. `app/core/tests/smoke_feriado_chromium.js:226-229,295`.

**Bloqueia:** o leitor pode receber uma medição incompleta como conclusão válida.

**Menor correção:** autenticar o contexto do binding e exigir conclusão do documento final. Preservar explicitamente o caso legítimo de navegação sem nó, cobrado em `app/core/tests/test_smoke_chromium_fio_geofence.py:187-194`.

### B4 — Pedido necessário sem resposta ou com erro pode ficar verde [nao verificado]

O modo DOM geralmente nem habilita `Network`. A conclusão depende do nó publicado, sem acompanhar pedidos necessários pendentes ou seus códigos HTTP. `app/core/tests/smoke_feriado_chromium.js:120-126,297-303`.

O R7 simula ausência da resposta ao comando CDP `Page.navigate`. Ele não simula um fetch necessário da aplicação que fica pendente depois da publicação. `app/core/tests/test_smoke_veredito_encerra.py:132,213-215`.

Há caminhos concretos adicionais.

- A busca de pautas transforma HTTP malsucedido em lista vazia. A sonda aceita a limpeza do datalist como conclusão e o teste negativo aceita nenhum POST. `app/templates/core/_copiloto.html:513-525`; `app/pautas/tests/test_smoke_clique_pauta_escrever.py:87-105,183-187`.
- Cancelar pauta aceita `SEM-BOTAO` quando a lista apresenta mensagem de falha da carga. `app/templates/core/_copiloto.html:360-364`; `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77-86,158-165`.
- Erros de conexão externa classificados como bloqueios são retirados de `errosConsole`, e o leitor Python descarta `recursosBloqueados`. A classificação independe da necessidade daquele recurso. `app/core/tests/smoke_feriado_chromium.js:102-112,194-198`; `app/core/tests/test_smoke_chromium.py:181`.
- A resposta artificial de `/hora/` confere apenas a URL, podendo devolver sucesso inclusive a um POST incorreto. `app/core/tests/test_smoke_chromium.py:109-120`.

**Bloqueia:** a garantia expressa do contrato sobre pedidos necessários não está implementada integralmente.

**Menor correção:** distinguir pedidos necessários, respostas intencionalmente retidas e recursos acessórios. Acrescentar RED de pedido real pendente e de 4xx/5xx com veredito aparentemente positivo.

### B5 — A observação abreviada enfraquece provas de ausência de ação

Os leitores continuam cobrando os mesmos valores, porém várias sondas terminam imediatamente depois do clique. Antes, o valor do nó podia continuar mudando até o fim do orçamento virtual.

Exemplo determinante: uma regressão que agenda um POST indevido 100 ms depois de Cancelar pode escapar da nova leitura. O checkpoint atual é um timer de zero, seguido de observação zero. `app/core/tests/test_smoke_clique_excluir_feriado.py:64-67,80-83,130`.

O mesmo vale para o campo proibido ou vazio nos testes que escrevem `SEM-POST` e encerram imediatamente. O resultado efetivo desse mutante permanece [nao verificado]. [nao verificado]

**Bloqueia:** perde-se a capacidade anterior de observar uma postagem tardia indevida.

**Menor correção:** conservar o checkpoint necessário nos caminhos negativos e plantar mutante de POST atrasado. Nos positivos, concluir a captura de todos os pedidos que a asserção pretende contar.

O censo individual está abaixo.

### B6 — Os observadores de pautas confundem primeira mutação com carga concluída

Cancelar e Feita desligam o observador na primeira alteração de filhos da lista. Uma renderização intermediária pode fazê-los concluir antes da lista definitiva.

- `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:73-86`.
- `app/pautas/tests/test_smoke_clique_pauta_feita.py:75-90`.

No Cancelar, uma lista provisória sem botão satisfaz precisamente o MORDE da pauta já feita. `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:158-165`.

Feita possui uma defesa adicional, exigindo que o botão `cancelar` tenha sido desenhado. `app/pautas/tests/test_smoke_clique_pauta_feita.py:169-175`.

**Bloqueia:** a nova conclusão pode antecipar a medição negativa.

**Menor correção:** observar evidência da aplicação da resposta íntegra e preservar a identidade da pauta medida.

### B7 — Os erros esperados têm quantidade exata e identidade parcial

`confere_erros_console` exige quantidade, ordem, trechos distintos e não vazios. A comparação efetiva é `assertIn`. `app/core/tests/test_smoke_chromium.py:184-192`.

- Supervisores declara os erros HTTP 500 e 502 que efetivamente provoca. `app/core/tests/test_smoke_supervisao_campo.py:466-484`.
- Gaveta do posto provoca o HTTP 500 declarado. `app/core/tests/test_smoke_supervisao_campo.py:525-541`.
- Perda da resposta da troca provoca fechamento do socket, mas aceita qualquer `htmx:afterRequest`, `htmx:sendError` e `ERR_EMPTY_RESPONSE` na sequência prevista, independentemente da rota. `app/core/tests/test_smoke_resolver_portas.py:1155-1158,1208-1212`.

Nenhuma declaração comprovadamente inventada foi encontrada nesses três sítios. A correspondência individual entre evento, pedido e endereço permanece [nao verificado].

**Bloqueia:** outro erro com o mesmo trecho pode substituir aquele provocado pelo cenário e satisfazer a comparação.

**Menor correção:** comparar origem, mensagem e localização, incluindo método e rota nos erros de transporte. Acrescentar mutante de erro correto no endereço errado.

### B8 — O chamador pode sair antes do recolhimento

Quando a construção do processo excede o prazo, o chamador lança a exceção imediatamente. A thread daemon continua responsável por eventual filho tardio. `app/core/tests/smoke_processo.py:23-34,130-148`.

O teste existente exige precisamente que a chamada termine enquanto o construtor ainda está bloqueado. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:25-54`.

Agora o perfil temporário pertence ao contexto do chamador e pode ser removido antes de o lançamento tardio ocorrer. `app/core/tests/test_smoke_chromium.py:167-175`. A ocorrência real de perfil recriado ou processo remanescente permanece [nao verificado].

Além disso, se `NavegadorComPortas` tiver resposta retida, sua asserção pode encobrir a falha original antes de consultar o resultado do processo. `app/core/tests/navegador_com_portas.py:177-178`.

**Bloqueia:** não existe garantia de recolhimento concluído em todos os caminhos de saída.

**Menor correção:** vincular a duração do perfil à thread proprietária do processo e tratar explicitamente o lançamento tardio. Preservar a exceção original ao diagnosticar respostas retidas.

## Conferência dos oito caminhos de término

| Caminho | Resultado pela leitura |
|---|---|
| Página nunca escreve | Vermelho pelo prazo externo. `app/core/tests/smoke_feriado_chromium.js:320-321`; `app/core/tests/smoke_processo.py:73-77`. |
| Publica e depois ocorre erro JS | O evento é coletado enquanto a sessão está aberta. Depois do encerramento é descartado. Os leitores precisam cobrar a lista. `app/core/tests/smoke_feriado_chromium.js:163-198`; `app/core/tests/test_smoke_chromium.py:181`. B5. |
| Veredito de erro | `motivo` e `pronto=false` derrubam a porta. O texto `ERRO: ...` é entregue ao leitor. `app/core/tests/test_smoke_chromium.py:179-181`; `app/core/tests/test_smoke_veredito_encerra.py:201-204`. |
| Pedido necessário sem resposta ou 4xx/5xx | B4. |
| Página navega | Pode devolver `None`, texto novo ou texto provisório. `app/core/tests/smoke_feriado_chromium.js:73-80`. B3. |
| Processo sai antes | Vermelho pelo evento `exit` ou retorno inválido. `app/core/tests/smoke_feriado_chromium.js:159-162`; `app/core/tests/test_smoke_chromium.py:176-180`. |
| Saída parcial | Saída vazia causa `AssertionError`. JSON incompleto causa erro de decodificação. `app/core/tests/test_smoke_chromium.py:176-178`. |
| Resultado de rodada anterior | Perfil, processo e stdout próprios por chamada. Não encontrei caminho de reutilização entre chamadas independentes. `app/core/tests/test_smoke_chromium.py:167-181`. Documento anterior na mesma chamada é B3. |

## Censo individual do x_5

As alterações de x_5 preservam as asserções Python de negócio dos 28 lançadores migrados. As perdas identificadas estão principalmente no momento da medição, conforme B5 e B6. Execução dos contraexemplos adicionais [nao verificado].

| Teste | Cobrança preservada e diferença | [nao verificado]
|---|---|
| `app/core/tests/test_smoke_clique_comunicado_confirmar.py:71,119-147` | POST, ciência, `app=1`, retorno. Termina após captura síncrona. |
| `app/core/tests/test_smoke_clique_comunicado_criar.py:70,111-113` | Publicação e título vazio. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_comunicado_encerrar.py:71,97-117` | Encerra somente o escolhido e ausência de botão. Leitura antecipada. |
| `app/core/tests/test_smoke_clique_console_sininho.py:74,107-126` | Texto, retorno e bloqueio por título vazio. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_criar_setor_ad.py:75,120-134` | Empresa, competência, auditoria e nome vazio. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_criar_usuario_ad.py:76,118-146` | Perfil, grupo, senha e impedimentos. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_feriado_form.py:74,116-137` | Criação, edição e base legal. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_grupo_criar.py:77,116-129` | Nome e membro. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_grupo_salvar.py:84,137-148` | Membros alterados e preexistentes. Captura síncrona preservada. |
| `app/core/tests/test_smoke_clique_sindicato_p5h.py:86,134-177` | Checkbox e trilha. Captura síncrona preservada. |
| `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:70,116-122` | Vínculo e impedimentos. Janela negativa reduzida. |
| `app/core/tests/test_selo_popover_acao.py:162-192` | Visibilidade e geometria. Presença cobrada; evento de medição preservado. |
| `app/core/tests/test_smoke_clique_excluir_feriado.py:67,130-135` | Escolha, confirmação e cancelamento. B5. |
| `app/core/tests/test_smoke_clique_ficha_setor_acao.py:71-80,152-177` | Renomear, ativo, excluir e cancelar. B5. |
| `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:71-80,151-172` | Dados, senha e ativo. B5. |
| `app/core/tests/test_smoke_clique_ia_perguntar.py:47-55,99-100,137-141,230-239` | Bolhas, trava e segundo Enter. A conclusão passa a depender da primeira reabilitação do botão. B5. |
| `app/core/tests/test_smoke_clique_quadro_setores_api.py:62-70,140-145` | Concessão, revogação e ausência de setor inativo. Mede a primeira tabela encontrada; possível leitura intermediária. |
| `app/core/tests/test_smoke_retratar_1366.py:55-85,166-181` | Painéis, ações, bordas e scroll. Mede no `toggle`, anteriormente após 30 ms. |
| `app/core/tests/test_tela_do_colab_navegador_chromium.py:28-32,201-213,397-410` | Submissão única, recuperação e onboarding. Escritores e asserções preservados. |
| `app/core/tests/test_volta_ao_contexto_chromium.py:70-87` | Scroll e três envelopes. Escritor e asserções preservados. |
| `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:83,120-141` | Inclusão, required e lote fechado. Janela negativa reduzida. |
| `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:76,109-125` | Criação e motivo obrigatório. Janela negativa reduzida. |
| `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:73,125-136` | Remoção exclusiva do dia e lote fechado. Leitura antecipada. |
| `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77-86,158-165` | POST e proibição de cancelar pauta feita. B4–B6. |
| `app/pautas/tests/test_smoke_clique_pauta_escrever.py:87-105,169-187` | Âncora e ausência de POST. B4–B5. |
| `app/pautas/tests/test_smoke_clique_pauta_feita.py:79-90,152-178` | Destinatária e ausência da ação da remetente. B6. |
| `app/pautas/tests/test_smoke_clique_pauta_lida.py:101-112,238-265` | Rótulo, POST e clique no texto sem POST. Janela negativa reduzida. |
| `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:63-73,136-163` | Criação, edição e nome obrigatório. Janela negativa reduzida. |
| As três portas de escala | Continuam antigas. B1. |

Demais alterações do x_5:

- Geofence, círculo de bater e raiz da disputa ganharam marca pendente. `app/core/tests/test_smoke_chromium_fio_geofence.py:58-93`; `app/core/tests/test_circulo_de_bater_geometria.py:73-81`; `app/folha/tests/test_raiz_disputa_col476.py:41-96`.
- Vínculo/calendário ganhou cobrança do pedido e fragmento da fase. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:417-445`.
- Resolver ganhou barreiras para as respostas concorrentes. `app/core/tests/test_smoke_resolver_portas.py:959-981,1086-1110`.
- Troca de plantão ganhou verificações de trava e recusa. `app/ponto/tests/test_o10d_troca_no_navegador.py:98-165`.
- Drawer atrasado preserva asserções e utiliza o montador comum. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:14,115,140`.

## Protocolo e encerramento

- `renderiza` prepara arquivo, relógio e sonda. `app/core/tests/test_smoke_chromium.py:101-128`.
- `abre` encaminha para a porta comum. Esta recebe arquivo, URI ou HTTP e cria perfil exclusivo. `app/core/tests/test_smoke_chromium.py:131-175`.
- No modo DOM, a página publica pelo observador e o driver lê `innerHTML` do documento principal. A divergência entre condição de publicação e leitura final é B3. `app/core/tests/smoke_feriado_chromium.js:73-80,315-328`.
- A página servida injeta a sonda nas respostas HTML e atende pedidos pelo Client. `app/core/tests/navegador_com_portas.py:111-137`.
- O modo CDP antigo publica o objeto enviado diretamente pelo binding, com prazo interno de 30 s. `app/core/tests/smoke_feriado_chromium.js:128-134,226-229,332-337`.
- No caminho normal, Python cria sessão própria, sinaliza o grupo com SIGKILL e consulta `/proc` até a morte dos membros vivos. `app/core/tests/smoke_processo.py:43-65,79-127`; `app/core/processo_grupo.py:7-9`.
- Chamadas simultâneas recebem perfis e grupos distintos. O servidor HTTP escolhe porta livre e fecha servidor e executor em `finally`. `app/core/tests/test_smoke_chromium.py:167`; `app/core/tests/smoke_processo.py:53`; `app/core/tests/navegador_com_portas.py:141-147,179-193`.
- Processos que tenham saído do grupo, concorrência real e limpeza física de todas as pastas e portas permanecem [nao verificado].

## Fila

### F1 — Prazos curtos remanescentes

Supervisores ainda possui 200 tentativas de 10 ms, vínculo/calendário aproximadamente 2 s, tipo de ausência aproximadamente 1 s e os três cliques de confirmação 50 ms.

`app/core/tests/test_smoke_supervisao_campo.py:46-52`; `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:345-352`; `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:63-65`; `app/core/tests/test_smoke_clique_excluir_feriado.py:61-68`; `app/core/tests/test_smoke_clique_ficha_setor_acao.py:74-81`; `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:74-81`.

**Destino:** construtor dos respectivos testes, distinguindo espera comportamental de prazo de infraestrutura. [nao verificado]

Os 120 s e os dois prazos de 60 s foram preservados. Não há reabertura automática na porta comum. `app/core/tests/smoke_processo.py:14-16`; `app/core/tests/test_smoke_chromium.py:172-175`; `app/core/tests/test_tela_do_colab_navegador_chromium.py:29`; `app/core/tests/test_volta_ao_contexto_chromium.py:72`.

### F2 — Selo não fiscaliza JavaScript

Uma chamada direta a `child_process.spawn` em outro arquivo JS permanece fora do censo, restrito a `.py`. `app/core/tests/test_selo_smoke_processo.py:1443-1448`.

Essa pendência está explicitamente registrada em x_2, na seção **Tempo, ordem e limites do censo**.

**Destino:** extensão do selo existente para JavaScript.

### F3 — Troca de plantão: falta provar respostas invertidas e acessibilidade

O fieldset permanece fora do alvo substituído. A contagem de pedidos do HTMX trava seus controles e remove a trava em `onload`, `onerror`, `onabort` e `ontimeout`. `app/templates/ponto/partials/_troca_de_plantao.html:24,28,35,43`; `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

Os campos de pessoa, data e arquivos ficam fora do alvo. A recusa preserva o formulário e o sucesso substitui deliberadamente a gaveta inteira. `app/templates/ponto/partials/_troca_de_plantao.html:26-43`; `app/ponto/views_troca_de_plantao.py:134-148`.

O teste libera as duas conferências na ordem de chegada. Falta inverter a entrega. Uma resposta antiga entregue por último pode substituir as frases recentes. O servidor protege a gravação comparando `conferida` novamente. `app/ponto/tests/test_o10d_troca_no_navegador.py:121-137`; `app/ponto/views_troca_de_plantao.py:98-100`.

O botão continua nativo, dentro do fieldset, e as recusas conservam `role="alert"`. A navegação efetiva pelo teclado e leitor de tela permanece [nao verificado]. `app/templates/ponto/partials/_troca_de_plantao_conferencia.html:2-8`.

**Destino:** bateria da troca, com resposta invertida, erro de rede na gaveta ainda aberta e teste de foco. Não foi demonstrada regressão nova no template. [nao verificado]

### F4 — Consumidores e comentários antigos

Os consumidores encontrados de `#troca-conferencia`, `#troca-trava`, botão e frases estão no próprio template, na parcial de conferência e nos testes abaixo. [nao verificado]

- `app/templates/ponto/partials/_troca_de_plantao.html:12-43`.
- `app/templates/ponto/partials/_troca_de_plantao_conferencia.html:5-8`.
- `app/ponto/tests/test_o10d_troca_no_navegador.py:99-158`.
- `app/core/tests/test_smoke_resolver_portas.py:1128-1191`.
- `app/ponto/tests/test_o10d_troca_na_tela.py:192,248,273,280,305,326`.

Nenhum consumidor adicional desses seletores foi localizado em `app/static` na busca efet

[truncado em 20000 de 21273 caracteres]

## 27/12 07:34 · sessao 452e5699c388 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs e mutantes | onde: bin/atomicidade_da_porta.py:97

**Selo medido:** total=70 sob_atomic=70 arquivos=28 VIOLACAO=0.

### Decisões

- S-1. Recusa explícita antes da leitura e trava sob `atomic(savepoint=False)`. `app/colaboradores/services/estrutura.py:378`
- S-2. Preservados retorno vazio, ordem das travas, releitura e texto da recusa. `app/colaboradores/services/estrutura.py:376`
- S-3. Docstring declara a duração da trava. `app/colaboradores/services/estrutura.py:371`

### REDs

- R1. Na BASE, espera-se `TransactionManagementError` em vez do `RuntimeError` exigido. `app/colaboradores/tests/test_ligacao_conta.py:248` [nao verificado]
- R2. Verifica a recusa `55P03` durante a transação externa e o sucesso após seu término. Na BASE, a asserção da chamada explícita ao `atomic(savepoint=False)` falha. `app/colaboradores/tests/test_ligacao_conta.py:253` [nao verificado]

### Mutantes para o Code

**M1 — retirar a recusa.** R1 deve capturá-lo. `app/colaboradores/services/estrutura.py:378`

Antes:

```python
    if not transaction.get_connection().in_atomic_block:
        raise RuntimeError('A trava das ligações exige uma transação aberta.')
    linhas = LigacaoConta.objects.filter(colaborador_id__in=pessoas_ids)
```

Depois:

```python
    linhas = LigacaoConta.objects.filter(colaborador_id__in=pessoas_ids)
```

**M2 — retirar o atomic.** R2 deve capturá-lo. `app/colaboradores/services/estrutura.py:384`

Antes:

```python
        with transaction.atomic(savepoint=False):
            travadas.update(ligacoes_vivas(pendentes.select_for_update(of=('self',), no_key=True))
                            .order_by('pk').values_list('pk', flat=True))
            vivas = list(ligacoes_vivas(linhas).order_by('pk'))
```

Depois:

```python
        travadas.update(ligacoes_vivas(pendentes.select_for_update(of=('self',), no_key=True))
                        .order_by('pk').values_list('pk', flat=True))
        vivas = list(ligacoes_vivas(linhas).order_by('pk'))
```

### Diff

- Código +7/−3 linhas. `app/colaboradores/services/estrutura.py:369`
- Testes +25/−1 linhas. `app/colaboradores/tests/test_ligacao_conta.py:9`
- Pendentes de certificação pelo Code: execução dos REDs, mutantes, suite e número de consultas. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:369, testemunha=app/ponto/services/ausencia.py:128, RED=app/colaboradores/tests/test_ligacao_conta.py:248, quem-mais-le=estrutura.py:219 e :438; app/core/views_supervisao_campo.py:235, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:32 · sessao 3c3f092b266a · - · - · origem=Ronald (tmux)

A3 e A6 enviados ao agente principal, incluindo chamadas diretas, testes, autoridades compartilhadas e choques de arquivos. [nao verificado]

Achado crítico para B2: a fotografia em `REPEATABLE READ` não cobre automaticamente o cache de 60 segundos do catálogo de ausências. O comando deve usar processo dedicado, invalidar o cache pela porta existente após iniciar a fotografia e conservar o mesmo relógio nas leituras. `app/ponto/catalogo/ausencias.py:263-289`, `app/ponto/turnos.py:2678-2696`, `app/escala/servico_jornada.py:348-354`.

A extração exige ajustes pequenos em `resolver.py::fila`, `com_resposta`, `resolver_caso.py::enriquecer_casos` e no apresentador compartilhado. `raiox.py` e `gestao_he.py` podem ser somente consumidos. `app/chamados/services/resolver.py:119-146,177-205`, `app/chamados/services/resolver_caso.py:151-169,381-433`.

Execução dos testes e estado das obras paralelas [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 27/12 07:31 · sessao 1fc1e0e67582 · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: verde | proximo: integrar 1D e certificar RED-CERTO pelo Code | onde: bin/disjuntor.py:1289

**Decisões**

- I-0. DESPACHO preservado integralmente. `bin/disjuntor.py:4153-4166`
- I-1. Restaurados os cinco trechos da main e retirado `_historico_b3_relato`. `bin/disjuntor.py:1228-1406`
- I-2. Registrada a dependência da rotação de conservar a resposta vigente. `bin/disjuntor.py:1289`
- I-3. Adaptado o selo, conservando as cobranças de fotografia, consumo, reprovação posterior, APROVA independente e topo ilegível. `bin/tests/test_b3_solta_sozinho.sh:411-493,2357-2358`

## RED-CERTO

Os motivos e as mortes abaixo são previsões por leitura estática. Execução e certificação pelo Code [nao verificado].

| RED | Caso | Motivo da queda na BASE |
|---|---|---|
| R1 | `c_disparo_alarme` | A escrita intercalada invalida o histórico e deixa `respondidas_no_disparo=None`. Cai no passo 2. `bin/tests/test_b3_solta_sozinho.sh:426-432` |
| R2 | `c_consulta_alarme` | O veto histórico mantém PARADA uma obra com resposta e APROVA elegíveis. Cai no passo 2. `bin/tests/test_b3_solta_sozinho.sh:425,434-437` |
| R3 | `c_resposta_diario` | A resposta presente exclusivamente no diário é reconhecida e libera a obra. Cai no passo 2. `bin/tests/test_b3_solta_sozinho.sh:438-444` |

### Mutantes a plantar pelo Code

Para os três mutantes, restaurar esta costura comum da BASE em `bin/disjuntor.py:1314,1352`. As linhas de contexto são o trecho anterior e as adições constituem o trecho mutado.

```diff
     inteiro = None
+    historico = None
+
+
+def _historico_b3_relato(cam, dados, stat_vivo, chave):
+    """Resposta arquivada so vale em duas leituras iguais, ligadas aos bytes do topo vivo.
+    Fatia 2: resposta retirada do topo vai para o bloco do topo do diario do dia em que saiu.
+    Cada diario conserva a data do nome e o recorte unico do topo."""
+    import io
+    import hook_stop_fila1 as H
+    try:
+        ler = _no_relato().ler_relato
+        f1, f2 = ler(cam), ler(cam)
+    except (OSError, UnicodeError) as erro:
+        print('B3: historico do RELATO: %s' % erro, file=sys.stderr)
+        return None
+    foto = lambda fontes: [(p, linhas, chave(st)) for p, linhas, st in fontes]
+    if (foto(f1) != foto(f2) or chave(f1[0][2]) != chave(stat_vivo)
+            or ''.join(f1[0][1]).encode('utf-8') != dados):
+        print('B3: historico do RELATO instavel: %s' % cam, file=sys.stderr)
+        return None
+    return [(datetime.date.fromisoformat(p.stem), H.bloco_do_topo(io.StringIO(''.join(linhas), newline=None)))
+            for p, linhas, _ in f1[1:]]
```

```diff
+        if b is not None:
+            b.historico = _historico_b3_relato(H.RELATO, d1, s2, chave)
         return (None, None) if b is None else (b, s2.st_mtime_ns / 1e9)
```

**R1 — reintroduzir a exigência histórica na fotografia.** `bin/disjuntor.py:1388-1390`

```diff
-    inteiros = [getattr(o[0], 'inteiro', None) for o in (obs1, obs2)]
-    resp = (lambda ob: sorted({sha for i in inteiros for sha, _a in _resposta_b3(ob, i)[0]})
-            if all(i is not None for i in inteiros) else None)
+    inteiros = [(getattr(o[0], 'inteiro', None), getattr(o[0], 'historico', None)) for o in (obs1, obs2)]
+    resp = (lambda ob: sorted({sha for i, h in inteiros for sha, _a in _resposta_b3(ob, i)[0]})
+            if all(i is not None and h is not None for i, h in inteiros) else None)
```

Morte esperada na cobrança da fotografia vazia `[]`. `bin/tests/test_b3_solta_sozinho.sh:426`

**R2 — reintroduzir o veto histórico na consulta.** `bin/disjuntor.py:1290-1293`

```diff
     inteiro = getattr(topo, 'inteiro', None)
+    historico = getattr(topo, 'historico', None)
     foto = r.get('respondidas_no_disparo')
-    if inteiro is None or not isinstance(foto, list):
+    if inteiro is None or historico is None or not isinstance(foto, list):
         return None
```

Morte esperada na cobrança de LIVRE. `bin/tests/test_b3_solta_sozinho.sh:425,436`

**R3 — reincorporar os diários ao reconhecimento da resposta.** `bin/disjuntor.py:1294`

```diff
     resp, aberta = _resposta_b3(obra, inteiro)
+    dia = datetime.datetime.fromtimestamp(float(r.get('disparado_em') or 0)).date()
+    for d, bloco in getattr(topo, 'historico', None) or ():
+        if d >= dia:
+            resp.extend(_resposta_b3(obra, bloco)[0])
```

Morte esperada na cobrança de PARADA com resposta exclusivamente arquivada. `bin/tests/test_b3_solta_sozinho.sh:443-444`

## Diferença restante contra a main

Conferida contra `442d1ab8ed296112d676beeaeb94643c8ef562e7`, em `bin/disjuntor.py`.

| Linha | Diferença | Motivo para conservar |
|---|---|---|
| 1289 | Comentário da fatia 2 | I-2 |
| 4156 | Recusa de link simbólico | I-0, proteção do leitor |
| 4158 | `try:` | I-0, leitura comum |
| 4159 | `_no_relato().ler_relato(cam)` | I-0, DESPACHO histórico |
| 4160 | Tratamento de erro de leitura | I-0 |
| 4161 | Registro do erro | I-0 |
| 4162 | `return False` | I-0 |
| 4163 | União dos textos das fontes | I-0 |

Foram substituídas as três linhas antigas da main referentes à validação e leitura do DESPACHO. Total restante contra a main: **+8/−3**. `bin/disjuntor.py:1289,4156-4163`

## Inventário e diff

- 84 casos, 84 controles, 102 mutantes e 26 autoprovas.
- Partes com 27, 30 e 27 casos reais.
- Inventário, autoprovas de agregação e registro dos casos atualizados. `bin/tests/test_b3_solta_sozinho.sh:44,202-209,1646,1931-1955`
- Retirados os dois mutantes exclusivos da funcionalidade histórica extinta. Conservado o mutante de consumo, que continua cobrando o passo 4. `bin/tests/test_b3_solta_sozinho.sh:457-458,2357`

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `bin/disjuntor.py` | 21 | 48 |
| `bin/tests/test_b3_solta_sozinho.sh` | 45 | 33 |
| **Total** | **66** | **81** |

Teto desta volta respeitado, conforme `CLAUDE.md:277-281`. Saldo global de adições da fatia [nao verificado].

## Saldo para a fatia 2

- Conservar a resposta vigente até liberação ou consumo pelo B3. `bin/disjuntor.py:1289,1990`
- Resolver a identidade temporal dos avais antes de retirar respostas do topo. `bin/disjuntor.py:1248-1280`
- Permanecem os demais itens da fila do laudo x_2, inclusive proveniência dos RCs, estabilidade dos diários, higiene pública, PROVA e retenção. Aceite da rotação e leitores externos [nao verificado].

## Conferência

HEAD confirmado em `5adb8b016a1083314b12211232faa32c0790643f`. Diff limpo de erros de whitespace, sintaxe Bash e AST conferidas. Alterações restritas aos dois arquivos autorizados.

Execução dos REDs, mutantes, selo, suíte, integração 1D e aceite final [nao verificado]. [nao verificado]

LEI-AKITA: padrao=n/a (instrumento). `bin/disjuntor.py:1282-1300`

## 27/12 07:30 · sessao 895f935721f8 · - · - · origem=Ronald (tmux)

**A4 — selos e portões.**

- `app/core/tests/test_contract_escritores_estado.py:15-39,179-219` — declarar carimbos e estados exclusivos em `ESCRITORES`, usando nomes específicos da projeção. O varredor cobra escritor efetivamente existente e ausência de terceiros.
- `app/core/portas.py:40-100,123` — cadastrar ambas as entidades em `FAMILIA_DE` e `PORTAS`.
- `app/core/tests/test_censo_escritas.py:298-358` — modelos registrados no Django, portas existentes no disco e censo real.
- `app/chamados/tests/test_chokepoint_chamado_gate.py:350-418` — zero escritas fora da porta, teto e allowlist vazios.
- `app/core/contratos_estruturais.py:501-506` — conservar a célula verde de escritor único da família chamado, incorporando provas novas à idempotência existente de `app/chamados/tests/test_porta_chamado_e3.py:42-91`. `app/core/tests/test_selo_contratos_estruturais.py:67-105,133-168` cobra testes existentes, exceções vazias e prova de idempotência.
- `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:69-76,141-213` — coerência de carimbos nas escritas em lote.
- `app/chamados/tests/test_contract_left_join.py:12-36` — consultas respeitam o contrato de relações reversas.
- `app/chamados/tests/test_e4b_c12_selo.py:121-169` — inventário nominal das migrations que escrevem estado do chamado. Migration puramente aditiva conserva esse inventário.
- `app/chamados/migrations/0062_pergunta_no_aparelho.py:5-20` — precedente de tabela nova sem restrição FK na origem. Próxima migration proposta `0063_lista_resolver`, com as duas tabelas e seus próprios índices.
- `app/chamados/tests/test_contract_crons.py:229-255` — comando manual declarado no `FORA_DE_PIPELINE`, em `app/config/crons.py:843`, pela sessão, conforme `CLAUDE.md:331-334`.
- `bin/sombra_regras_pessoais.py:162-180,234-239` — nomes contendo motivo, resposta ou pergunta entram no inventário. Isenção documentada somente para códigos, referências e carimbos. Texto livre e erro arbitrário exigem máscara, conforme linhas 82-99,123-129.
- `bin/inventario_pessoal_dos_modelos.py:46-93`, `bin/tests/test_inventario_pessoal_no_commit.sh:43-65`, `bin/sombra_selo_pessoal.py:23-36`, `bin/sombra.sh:396-439` — cobertura estrutural e efetiva da máscara.
- `app/chamados/services/foto_e4b.py:18-29,281,320`, `app/chamados/tests/test_e4b_c4v7_memoria.py:434-441` — incluir avisos na fotografia fechada quando a fatia 3 ligar escritores reais.

**Molde da reconstrução.** Trava advisory de sessão por schema, com chave própria, obtida antes da fotografia e liberada em `finally`, conforme `app/chamados/reconciliador.py:1548-1577`. Fotografia por transação durável e `REPEATABLE READ`, seca com `READ ONLY`, seguindo `app/chamados/management/commands/medir_ramo_slot_celula.py:264-279`. Aplicação e publicação única na mesma transação. `app/ponto/services/he_pendente_lavrado.py:238-311` oferece o molde da substituição individual, retirada e serialização. `app/folha/management/commands/lavrar_retrato_folha.py:33-81` fornece o molde da simulação padrão e aplicação explícita.

O escritor deve ler os retratos da HE, porque `apurar_lote` pode revogar decisões pelas portas originais. `app/ponto/services/he_pendente_lavrado.py:186-214`. O relógio precisa chegar inclusive à HE, pois `app/chamados/views.py:846-860` hoje usa `localdate()` próprio. A autoridade aceita `hoje` externo em `app/ponto/services/gestao_he.py:459-493`.

**Concorrência.** `TransactionTestCase`, conexão própria e sincronização por eventos, conforme `app/ponto/tests/test_o10d_troca_duas_conexoes.py:28-86`; prova de trava real com `NOWAIT`, conforme `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:399-438`. Verificação da fotografia seca e ausência de DML em `app/chamados/tests/test_medir_ramo_slot_celula.py:94-105`.

**Perguntas de lei: zero.**

1. Autoridade e versão respondidas pela L-121, L-123 e O-PROJECOES. `app/docs/LEIS.md:144,146`, `app/docs/PLANO-PADROES.md:11,28-34`.
2. Caso entregue permanece identidade de leitura, conforme o aval anexado e as regras sobre folha. `app/docs/LEIS.md:127,160-161`.
3. Permissão de HE já definida. `app/chamados/views.py:846-860`, `app/chamados/views_resolver.py:40-43`.
4. Última resposta obedece à L-130, com referência e instante. `app/docs/LEIS.md:153`, `app/docs/PLANO-PADROES.md:44-50`, `app/docs/CORTES.md:2504`.
5. Falha de aviso e preservação do fato respondidas pela L-030 e pelo aval. `app/docs/LEIS.md:78`, `app/docs/PLANO-PADROES.md:10`, `app/docs/CORTES.md:2481`.
6. Limites de dados, escopo e atos definidos pelo estudo e pela emenda. `app/docs/CORTES.md:2498-2507`.
7. Ordem dada em x_1, compatível com o rito de mão única e dossiê. `CLAUDE.md:163-177,203-207,331-334`, `.claude/skills/fila-e-dossie/SKILL.md:34`, `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

**Produção.** Conferir tamanho lógico e físico, duração da reconstrução, planos da migration, travas nas tabelas existentes e reversibilidade, sem dados individuais. Os números reais permanecem [nao verificado]. Reversão pelo deploy de código anterior com tabelas novas isoladas, preservando a possibilidade de reconstrução. Reversão física da migration apenas após cessar seus leitores e escritores, com ensaio em sombra. Precedentes `CLAUDE.md:170-177`, `bin/deploy.sh:166-187,287-295`.

## 27/12 07:30 · sessao a5c19657e1a0 · - · - · origem=Ronald (tmux)

A3 e A5 conferidos e enviados ao agente principal, com 40 atos distintos mais o relógio, preservando 1–37 e consolidando empresa e tipos de ausência.

Achado adicional relevante para B1: a frase de exceção pode copiar entrada livre proveniente do POST, além do assunto/título residual e do nome editável de tipo de ausência. Esses ramos devem permanecer na origem, com referência, e ganhar RED de privacidade específico. `app/chamados/services/resolver_caso.py:151-169`, `app/ponto/services/triagem_batida.py:330,364,376`, `app/ponto/models.py:567-585`.

Censo nominal das portas, selos e testes enviado. Execução dos testes e cobertura dinâmica em produção [nao verificado]. Nenhuma alteração realizada. [nao verificado]

## 27/12 07:27 · sessao 51b4df63cdd7 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 11 | proximo: refazer censo da F2 sobre c3c727e95a904ca64059f86c3196efcdc801af0e | onde: .claude/skills/fila-e-dossie/SKILL.md:34
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem emenda ou autorização expressa. CLAUDE.md:212-215.

**OBSERVACAO**

- **O1 — Item (1).** A antecipação da construção aplica literalmente a TUDO-ANDA-1012-1745. O pouso continua condicionado. Dependência efetiva continua exigindo `PUXA` no RELATO. app/docs/PROMPTS.md:3677, .claude/skills/fila-e-dossie/SKILL.md:35.
- **O2 — Portão do dossiê.** A emenda substitui a exigência de lista e fatia 1 no ar pela árvore integrada da lista e pelo censo refeito. Continuam mapa, censo fechado, leis herdadas, contrato de entrada, matriz RED, padrão, confronto de arquivos com obras em voo e zero perguntas de lei. Igualdade na sombra e produção e aprovação dos REDs continuam como provas da entrega. x_1_aval.txt:5, .claude/skills/fila-e-dossie/SKILL.md:32-34, app/docs/CORTES.md:2478.
- **O3 — Dois blocos.** Podem ser dois construtores sucessivos, cada qual com seu commit, na mesma volta 0. Um pouso e duas voltas de cura contadas depois do primeiro verificador da fatia inteira. app/docs/CORTES.md:2484, app/docs/CORTES.md:2464.
- **O4 — Itens (3) e (4).** Sim. O verificador sem bloqueio autoriza a abertura da sucessora mesmo com suite inteira ou opus final da anterior pendentes. Se a anterior reprovar, guarda-se a cópia dependente, cura-se a anterior e recompõe-se a sucessora, renovando as provas afetadas. Se a anterior encerrar, o pouso dependente fica retido. x_1_aval.txt:7-8, .claude/skills/cura-e-selos/SKILL.md:50-54, .claude/skills/raias-e-pouso/SKILL.md:41-45.
- **O5 — Item (5).** O aval das 07:00 já autoriza duas curas que beneficiam a leitura da lista: HE em `itens_sem_decisao`, incluindo a busca desnecessária do nome reserva, e prazo das perguntas em `creditos_perguntas`. A F1 mede e cura o saldo, respeitando essas autorizações. x_6_aval_da_gaveta_e_da_rescisao.txt:5-8, app/docs/CORTES.md:2176.
- **O6 — Item (6), vez.** Pelo trecho «Nao passa na frente de conserto de obra que esta para subir […] nem do item (1)», precedem a F2, quando andáveis:
  - Consertos de SMOKE, LISTA, FOLHA, GESTAO e EC141.
  - Item (1) do aval das 07:00, PILHA e SIGILO (B).
  - Depois F2, depois RESOLVER-ESPERA-VISIVEL-2712-0715 na vaga seguinte. As prioridades relativas das obras anteriores seguem a ordem vigente. x_1_aval.txt:10.
  - Uma volta de conserto da RELATO-ENXUTO, caso seja de obra em voo para subir, também precede a F2 pela regra geral de conserto. A cópia disponível registra sua espera atrás das obras de produto. Estado atual [nao verificado]. app/docs/CORTES.md:2084, app/docs/RELATO.md:24824.
- **O7 — LACO e B3.** Os três IDs individualizam contagem e gatilhos. O LACO geral vale dentro do teto. No bloqueio da segunda volta, prevalece a exceção expressa do aval anterior: guardar código e devolver ao Ronald, sem LACO. B3 continua próprio de cada obra. app/docs/CORTES.md:2484, CLAUDE.md:216-233, .claude/skills/paradas-e-avais/SKILL.md:20-34.
- **O8 — Item (2).** Identidade do entregue e chave completa da HE são referências aos fatos existentes. A leitura atual reduz entregues a contadores e usa empresa/competência no recorte da HE. app/chamados/services/resolver.py:49-75,115-120.
  - Texto livre fica na origem, permissões na leitura e escritor único da projeção. As novas tabelas devem entrar no inventário, máscara e selo na F2. app/chamados/services/resolver_caso.py:243, bin/sombra_regras_pessoais.py:1-12,162-180, app/docs/CORTES.md:2478,2499-2504.
- **O9 — Item (7).** Arquivo em comum continua exigindo coordenação, cópias próprias e recomposição antes da prova da árvore definitiva. O custo foi expressamente aceito. app/docs/PROMPTS.md:3677, app/docs/CORTES.md:2520, .claude/skills/raias-e-pouso/SKILL.md:36-45.
- **O10 — Proibido e Pronto.** Compatíveis. O Pronto deste aval é o despacho. Os portões de entrega anteriores continuam válidos, incluindo as 24 comparações, passagens pelos turnos e crons, RED, suite certificada, selos, opus final com APROVA-DIFF e deploy. app/docs/CORTES.md:2484-2487,2505-2508, .claude/skills/codex-e-agentes/SKILL.md:28-35.
- **O11 — Registros.** Antes da abertura, registrar os três IDs no BACKLOG, atualizar `contrato_lotes.md`, registrar despacho, puxada e esperas no RELATO, o aval no PROMPTS e no CORTES.json/MD e seu ato no índice de LEIS, sem nova L-NNN. CLAUDE.md:322-327, app/docs/LEIS.md:54-55, app/docs/CORTES.md:3, .claude/skills/fila-e-dossie/SKILL.md:19.

**NAO VERIFICADO**

- Registro efetivo do aval das 07:20, do das 07:00, dos três IDs novos e das emendas contratuais. Ausentes na cópia ou disponíveis apenas nos anexos. [nao verificado].
- Estado atual das obras, entrega de 12/2026, conteúdo de c3c727e95a904ca64059f86c3196efcdc801af0e e ganhos efetivos do lote 4. [nao verificado].

Limitação desta conferência: a janela CLAUDE.md:145-285 excedeu o tamanho de leitura solicitado. Nenhum arquivo foi alterado.

## 27/12 07:25 · sessao f9a3c65ef609 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes, suite e verificador | onde: app/chamados/services/raiox.py:69-74

Construção concluída na cópia, sobre a BASE `61525a7e546786f4b8bcd44e893abce6aa8c42c2`. Verde de entrega da construção. Certificação pelo Code [nao verificado].

## Decisões

- **B-1.** Preservada a prioridade do destino, o crédito ao pai e os dois conjuntos independentes. `app/chamados/services/raiox.py:167-176`.
- **B-2.** Caso de origem contemplado pela fixture de 20 perguntas pertinentes e 600 alheias. Ganho efetivo em produção [nao verificado]. `app/chamados/tests/test_creditos_perguntas_recorte.py:54-100`.
- **B-3.** Implementada união SQL das PKs candidatas, com ordenação limpa exclusivamente nas duas pernas. `app/chamados/services/raiox.py:69-90`.
- **B-4.** Captura do SQL real e `EXPLAIN (ANALYZE, FORMAT JSON)` do plano completo. Índice da FK do pai em produção e plano executado [nao verificado]. `app/chamados/models.py:1991-1997`; `app/chamados/tests/test_creditos_perguntas_recorte.py:74-100`.
- **B-5.** Preservado o queryset recebido, incluindo anotações, janela, ordenação, offset e limite. `app/chamados/services/raiox.py:71-74`; `app/chamados/tests/test_creditos_perguntas_recorte.py:128-157`.
- **B-6.** Conservadas as duas leituras, inclusive quando a primeira encontra universo vazio. `app/chamados/services/raiox.py:71-74,150-156`; `app/chamados/tests/test_creditos_perguntas_recorte.py:210-244`.
- **B-7.** Conservado o fluxo do fio com queryset previamente avaliado e novo recorte por `filter`. `app/chamados/services/fio.py:591-600,755-786`; `app/chamados/tests/test_creditos_perguntas_recorte.py:143-147`.
- **B-8.** Conservados `q_vivas`, exclusão conjunta, cinco colunas, juiz da resposta, conferência de vitalidade, ato composto e processamento em lotes. `app/chamados/services/raiox.py:49-60,90,150-176`.

## REDs e contraprovas

| RED | Mordida esperada |
|---|---|
| B-R1 | Na BASE, o OR entre relações distintas permite a varredura das 620 perguntas. O teto de 200 linhas deve falhar. `test_creditos_perguntas_recorte.py:54-100`. Plano efetivo [nao verificado]. |
| B-R2 | Expectativas literais para prioridade, repetição, destino ausente, morto, fora do recorte e pertencimento simultâneo. `test_creditos_perguntas_recorte.py:102-126`. |
| B-R3 | Expectativas literais para filtros, vazio, anotação, janela e página com offset. `test_creditos_perguntas_recorte.py:128-157`. |
| B-R4 | Expectativas distintas para leitura lavrada e conferência pelo juiz vivo, incluindo testemunha de retratação e revogação pelo ato. `test_creditos_perguntas_recorte.py:159-208`. |
| B-R5 | Alteração efetiva da vitalidade entre leituras, incluindo universo inicialmente vazio. `test_creditos_perguntas_recorte.py:210-244`. |

B-R2 a B-R5 são selos de conservação, cuja passagem na BASE é esperada pelo contrato. Execução [nao verificado].

## Mutantes a plantar

**M1 — restaurar o OR.** `raiox.py:71-73`.

Antes:

```python
_por_destino = PerguntaDisputa.objects.filter(chamado_destino__in=vivo).order_by().values('pk')
_por_pai = PerguntaDisputa.objects.filter(disputa__chamado__in=vivo).order_by().values('pk')
_pq = PerguntaDisputa.objects.filter(pk__in=_por_destino.union(_por_pai))
```

Depois, restaurando também a importação de `Q`:

```python
_pq = PerguntaDisputa.objects.filter(
    Q(chamado_destino__in=vivo) | Q(disputa__chamado__in=vivo))
```

Cai B-R1 pelo teto de linhas [nao verificado].

**M2 — alterar prioridade ou cardinalidade.** `raiox.py:168-175`. Cada substituição constitui um mutante independente.

| Antes | Depois |
|---|---|
| `if _cd and _cd in _vivo_ids:` | `if _dc:` com a ordem dos dois ramos invertida |
| `elif _dc:` | `if _dc:` |
| `if _cd and _cd in _vivo_ids:` | `if _cd:` |
| `out = set()` e `out.add(...)` | `out = []` e `out.append(...)` |

Cai B-R2 [nao verificado].

**M3 — perder o recorte original.** `raiox.py:71`. Antes:

```python
_por_destino = PerguntaDisputa.objects.filter(chamado_destino__in=vivo).order_by().values('pk')
```

Plantar, independentemente, imediatamente antes dessa linha, conservando-a:

```python
vivo = vivo.order_by()
```

```python
vivo = vivo.all()
vivo.query.annotations.clear()
```

```python
vivo = vivo.all()
vivo.query.clear_limits()
```

```python
vivo = vivo.model.objects.filter(status_local__in=('aberto', 'em_analise', 'registrado'))
```

Cai B-R3 [nao verificado].

**M4 — retirar as autoridades da leitura.** Cada substituição constitui um mutante independente.

| Antes | Depois | Onde |
|---|---|---|
| `_vivas = _pq.filter(PerguntaDisputa.q_vivas())` | `_vivas = _pq` | `raiox.py:90` |
| `if pergunta_viva(p):` | `if True:` | `raiox.py:57` |
| `lido.respondida_em, lido.resposta_colab` | `p.respondida_em, p.resposta_colab` | `raiox.py:60` |
| `pergunta_respondida(SimpleNamespace(respondida_em=p[3], resposta_colab=p[4]))` | `p[3] is not None` | `raiox.py:165` |
| `_vivas = _vivas.exclude(materializada_em__isnull=False, veredito_lavrado=PerguntaDisputa.VL_SIM)` | `_vivas = _vivas` | `raiox.py:151` |

Cai B-R4 [nao verificado].

**M5 — congelar a seleção.** `raiox.py:71-74`. Substituir as quatro linhas da seleção por:

```python
_vivo_ids = set(vivo.values_list('id', flat=True))
_por_destino = PerguntaDisputa.objects.filter(chamado_destino__in=_vivo_ids).order_by().values('pk')
_por_pai = PerguntaDisputa.objects.filter(disputa__chamado__in=_vivo_ids).order_by().values('pk')
_pq = PerguntaDisputa.objects.filter(pk__in=_por_destino.union(_por_pai))
```

Caem os dois testes B-R5 [nao verificado]. [nao verificado]

## Entrega

| Arquivo | Adições | Remoções |
|---|---:|---:|
| [raiox.py](chamados/services/raiox.py:69) | 5 | 4 |
| [test_creditos_perguntas_recorte.py](chamados/tests/test_creditos_perguntas_recorte.py:54) | 244 | 0 |
| **Total** | **249** | **4** |

Seis testes novos. Sintaxe conferida por AST e diff conferido com `git diff --check`. Apenas os dois arquivos autorizados constam da alteração. [nao verificado]

**Pendente de certificação:** RED na BASE, mutantes, plano PostgreSQL, suite inteira, selos existentes, medição em produção e opus final [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/raiox.py:69-90, testemunha=app/chamados/models.py:4239-4288 e app/chamados/juizes.py:1745-1755, RED=app/chamados/tests/test_creditos_perguntas_recorte.py:54-244, quem-mais-le=verbos.py:34, fio.py:756, medir_passivo_slot_celula.py:206 e leitores indiretos do censo do brief, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:20 · sessao ad37c13496cd · RELATO-ENXUTO-1212-1305 · leitura · origem=Code

RESUMO: achado | proximo: reduzir B3 ao topo vivo na volta 2 | onde: bin/disjuntor.py:1378  
DECISAO: reduzir | classe B1 sim | classe B2 sim | lei: CLAUDE.md:166-174,222-234,277-281

## 1. Mesma classe

**B1 — sim.** Corresponde ao bloqueio 3 do primeiro laudo.

- x_1: «Além disso, o ano do aval é inferido pelo instante do disparo. Uma resposta arquivada de outro ano pode adquirir um instante novo» (`bin/disjuntor.py:1250-1280,1291-1303`).
- x_2: «Entretanto, a data do diário desaparece antes da interpretação do ano do aval.» (`bin/disjuntor.py:1237-1247,1296-1303`).

**B2 — sim.** Corresponde ao bloqueio 1 do primeiro laudo.

- x_1: «B3: duas leituras adicionais podem invalidar uma resposta que passou pela fotografia anterior, mesmo sem diários.» (`bin/disjuntor.py:1319-1372`).
- x_2: «A fotografia adicional pode prender resposta legítima mesmo com a pasta ausente.» (`bin/disjuntor.py:1327-1430`).

O gatilho por classe dispara independentemente da queda de oito para dois bloqueios e da mudança do arquivo indicado no RESUMO. `CLAUDE.md:222-227`

## 2. B2 — confirmado

| Passagem | Main, conforme x_7 | Árvore julgada |
|---|---|---|
| Fotografia consistente | `bin/disjuntor.py:1335-1348` | `bin/disjuntor.py:1361-1374` |
| Leituras adicionais | Retorna a observação válida em `bin/disjuntor.py:1351` | Chama `_historico_b3_relato` em `bin/disjuntor.py:1378` |
| Pasta ausente | Independente da pasta | O leitor devolve o vivo recém-lido. `app/core/esteira_vigia.py:130-139` |
| Corpo alterado após a primeira fotografia | A fotografia anterior permanece válida. `bin/disjuntor.py:1351` | A divergência de bytes ou metadados devolve `None`. `bin/disjuntor.py:1333-1337` |
| União das fotografias | Exige somente os dois `inteiro` válidos. `bin/disjuntor.py:1387-1389` | Exige também os dois `historico` válidos. `bin/disjuntor.py:1415-1417` |
| Gravação no disparo | Lista de SHAs, inclusive `[]`. `bin/disjuntor.py:1401-1402` | `respondidas_no_disparo=None`. `bin/disjuntor.py:1429-1430` |

O vigia é produtor real desse intercalamento. Escreve alarmes no corpo, sob a trava do diretório do RELATO, mediante `os.replace`. A trava do B3 protege outro arquivo. `app/core/esteira_vigia.py:893-910,942-974`; `bin/disjuntor.py:140,365-389`

A fotografia tardia pode incorporar uma resposta legítima chegada depois do disparo. Seu SHA passa a integrar o conjunto de respostas inelegíveis. `bin/disjuntor.py:2002-2003,1420-1422,1300-1302`

**Também afeta quem consulta.** Uma obra já disparada, com fotografia válida e resposta elegível, perde temporariamente a candidatura à soltura quando `historico=None`. A consulta por `estado_b3` passa pelo mesmo juiz. `bin/disjuntor.py:1291-1295,2110-2114,2170-2219`

Ocorrência efetiva em produção [nao verificado].

## 3. B1 — risco futuro

O contraexemplo exige cumulativamente

- Uma resposta posterior ao disparo original, ainda fora dos SHAs fotografados e consumidos, arquivada em diário elegível. `bin/disjuntor.py:1296-1302`
- A obra permanecer disparada e receber reprovação DESENHO posterior, usada como nova referência temporal. `bin/disjuntor.py:1990-2005,2110`
- A inferência atribuir ao aval antigo o ano seguinte, tornando seu carimbo elegível. `bin/disjuntor.py:1251-1281`
- Um novo APROVA satisfazer as demais exigências de soltura. `bin/disjuntor.py:2123-2134`

O exemplo do x_2 exige um ano de prisão. O limite mais curto é de aproximadamente seis meses, pois o carimbo anual seguinte precisa entrar na janela de 183 dias da referência. `bin/disjuntor.py:1259-1267`

**A mesma ambiguidade já existe na main**, caso a resposta antiga permaneça no topo vivo, fora da fotografia e do consumo. A main também infere o ano pela última reprovação. `bin/disjuntor.py:1249-1279,1293-1299` (x_7, main).

A escritura vigente arquiva em `RELATO-ARQUIVO.md`. O produtor dos novos diários pertence à fatia 2, conforme x_5 e `app/docs/BACKLOG.md:2477`; `.claude/skills/relato-e-pendentes/SKILL.md:18`.

**B1 segue o destino do saldo nesta fatia.** A reprodução depende do diário sintético, cujo produtor ainda não existe no caminho examinado. `bin/tests/test_b3_solta_sozinho.sh:411-448`; `CLAUDE.md:169-170`. Existência desse estado ou de produtor externo em produção [nao verificado].

## 4. Decisão pela lei viva

Impacto da ENTRADA-DE-OBRA (2): pelo escopo fornecido, zero colaboradores, zero dias-colaborador e zero minutos de competência. Trata-se de instrumento da esteira, sem incidência da saída DP por impacto de folha. `bin/disjuntor.py:1284-1303,1403-1433`; `CLAUDE.md:250-269`.

- **Continuar integralmente:** corrigir B2 mantendo o leitor histórico preservaria uma complexidade cujo produtor e contrato temporal ainda faltam. B1 continuaria exigindo solução antes da rotação. `bin/disjuntor.py:1236,1296-1302,1321-1339`
- **Reduzir:** retirar a extensão histórica especificamente do B3 recupera o comportamento da main, elimina B2 e impede a nova manifestação arquivada de B1. É a menor cura dentro do teto. `CLAUDE.md:166-174,231-234,277-281`
- **Redesenhar:** introduzir identidade temporal nova para aval, fotografia e consumo exigiria decidir o contrato do escritor futuro e a compatibilidade dos estados existentes. Esse trabalho pertence ao marco da rotação. `bin/disjuntor.py:1251-1281,1300-1302,2017`

O aval x_4 exige adaptação dos **leitores de histórico**. O B3 da main lê declarações vigentes do topo, conforme x_7 e a PARADA 4. `.claude/skills/paradas-e-avais/SKILL.md:20-38`

Consequência obrigatória para a fatia 2: preservar no topo a resposta de desenho ainda necessária à soltura, até consumo ou liberação da obra, ou demonstrar mecanismo equivalente antes de retirá-la. Se a resposta sair antes, perde-se a via de soltura por RESPONDIDA seguida de APROVA legítimo. `bin/disjuntor.py:1291-1303,2110-2134`

Isso condiciona a movimentação prevista no aval, que manda a linha respondida acompanhar seu dia. `app/docs/BACKLOG.md:2477`. O aceite final da rotação permanece pendente.

**DECIDIDO PELA LEI CLAUDE.md:231-234 — reduzir o escopo da fatia 1, gastando somente a volta 2 | contestavel.**

## 5. Pedido da volta 2

PAPEL: construir  
OBRA: RELATO-ENXUTO-1212-1305, lote 1I, volta 2 de 2: B3 volta ao topo vivo.  
APETITE: 1 passada curta, última volta. Teto 45 adições de código e 45 de testes, dentro do teto global da fatia. `CLAUDE.md:277-281`   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: fotografia válida do topo -> escrita de alarme no corpo invalida as leituras adicionais e prende resposta legítima -> restaurar o julgamento exclusivo pelo topo vivo. `bin/disjuntor.py:1333-1337,1378,1415-1430`

ARQUIVOS: bin/disjuntor.py, bin/tests/test_b3_solta_sozinho.sh

decisoes:
- I-1. Restaurar os trechos correspondentes da main em x_7: `_resposta_b3`, `_desenho_respondido`, `TopoB3`, `_topo_consistente` e `_fotografa`. Retirar `_historico_b3_relato`. `bin/disjuntor.py:1228-1433`
- I-2. Documentar a dependência da fatia 2 de conservar a resposta vigente até sua liberação ou consumo. `bin/disjuntor.py:1284-1303,2017`
- I-3. Conservar as cobranças de fotografia, consumo, reprovação posterior, aprovação independente e topo verdadeiramente ilegível. Adaptar exclusivamente os casos e mutantes da funcionalidade histórica retirada pelo corte de escopo. `bin/tests/test_b3_solta_sozinho.sh:403-480,2343-2354`

leitores:
- bin/disjuntor.py:1284,1347,1403,2110,2207
- bin/hook_stop_fila1.py:585

escritores:
- bin/disjuntor.py:1420-1430,2002-2003
- app/core/esteira_vigia.py:942-974

RED:
- R1. Pasta ausente, alarme escrito pela porta `no_relato` após a leitura válida do topo. A fotografia do disparo permanece lista e a resposta posterior solta com APROVA. Defeito a plantar: reintroduzir a leitura adicional e a exigência de `historico` na fotografia. `bin/disjuntor.py:1378,1415-1417`
- R2. Mesmo intercalamento numa consulta de obra já disparada com resposta e APROVA elegíveis. Defeito a plantar: reintroduzir o veto por `historico=None`. `bin/disjuntor.py:1294-1295`
- R3. Resposta elegível exclusivamente no diário permanece PARADA. A mesma resposta no topo vivo solta, inclusive com pasta histórica ilegível. Defeito a plantar: reincorporar os diários ao reconhecimento da resposta. `bin/disjuntor.py:1236,1297`

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, mudança em DESPACHO, leitor comum, RC, escrituras reais, identidade do aval, estado gravado, novo juiz, relógio solto em teste, afrouxar selos vigentes, bytecode, rodar suite, commit. `CLAUDE.md:175-183`; `bin/disjuntor.py:4152-4189`

ENTREGA: r.md com RESUMO, decisões com arquivo:linha, cada RED na BASE pelo motivo certo, defeitos plantados com antes/depois literal, contagem do diff e saldo para a fatia 2. LEI-AKITA com padrao=n/a (instrumento). Seguem integração 1D, RED-CERTO, Opus final, APROVA-DIFF, bateria e suíte inteira. `CLAUDE.md:63,175-178,352-358` [nao verificado]

## 6. Verordem e vercode

- **verordem:** há registros de seu uso para verificar a ordem viva. Implementação na cópia, localização externa e leitura direta do RELATO [nao verificado]. `app/docs/RELATO.md:8843`; `app/docs/PROMPTS.md:3650`.
- **vercode:** reconhecido como variante de `vercodex`. O código documenta o comando externo `~/.local/bin/vercodex`, consumidor do juiz RC, e há registro de instalação de `~/vercodex.py`. `bin/disjuntor.py:4085,4282`; `bin/rc_sem_colher.py:6-9`; `app/docs/RELATO.md:16658`.
- A leitura histórica **indireta** pelo juiz RC está coberta por 1F. `bin/rc_sem_colher.py:895-909`. Leitura direta pelo painel externo [nao verificado].
- Nenhum lote de x_5 cobre explicitamente a implementação dos dois comandos externos. A conferência deles continua obrigação do aval x_4 antes da rotação. `app/docs/BACKLOG.md:2477`.

A leitura foi estática e nenhum arquivo foi alterado. Execução dos selos, identidade independente do HEAD e aceite em produção [nao verificado].

## 27/12 07:17 · sessao 4492b52f0ba5 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 13 | proximo: construir em vaga livre, com RED antes | onde: CLAUDE.md:24 [nao verificado]
ITENS: espera verde | textos verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada pelo aval. O escopo permanece autorizado nos termos da LEI-AKITA 9 (CLAUDE.md:32).

**OBSERVACAO**

1. **Itens (1), (2) e (3).** Compatíveis com a L5. Os 300 ms atrasam a exibição do símbolo. A trava dos controles continua imediata. O desligamento deve cobrir sucesso e erro (app/docs/LEIS-UI.md:56-65; x_3/_js_resolver.html:111,164-175).

2. **Navegação explícita.** Filtro e período passam por `enviarFiltro`; Limpar, ver todos e paginação passam pelo seletor de navegação; voltar do navegador passa pelo `popstate`. Todos chegam a `travarNavegacao(true)` (x_3/_js_resolver.html:107-111,182-205,699-706; x_3/resolver.html:37,45,84-86).
   Lado e motivo seguem esse mesmo contrato quando possuem `data-navegar-lista` (x_3/_js_resolver.html:21,705). A marcação efetiva das pílulas na árvore nova não consta dos anexos [nao verificado].

3. **Troca que escapa da trava.** Atualizar a lista manualmente e a atualização automática após decisão coletiva chamam `atualizarListaCompleta()` sem destino. Entram pelo ramo `buscandoLista`, sem ligar `travarNavegacao(true)` (x_3/_js_resolver.html:100-115,535-538,704). A expressão “toda troca da lista” permite cobrir essas substituições completas pelo mesmo indicador.

4. **Releitura individual após decidir.** Atualiza a gaveta, a linha e os contadores por diferença. O aval anterior expressamente evita recarregar a lista inteira a cada decisão. Portanto, o símbolo central não é exigido para essa releitura (x_3/_js_resolver.html:345-410,413-448; x_2_aval_que_ele_completa.txt:14).

5. **Posição do símbolo.** Deve acompanhar o centro da interseção entre a caixa da lista e a área visível da página. Centralizar na tabela inteira pode deixá-lo fora da tela. Na lista vazia, continua sobre a caixa que contém o cabeçalho e a mensagem de vazio (x_1_aval.txt:5; x_3/resolver.html:50-81).

6. **Item (4).** O componente existente já usa `hx-disabled-elt`, `hx-indicator`, `.rot-parado`, `.rot-correndo` e `role="status"`. O símbolo deve integrar esse indicador. A L10 exige ícone SVG inline, `currentColor` e `title` (app/docs/LEIS-UI.md:56-65,120-124; x_3/resolver.html:16,40).

7. **Item (5).** Há tokens de cores da casa em app/static/css/hasner-ui.css:6-12. O estilo pode morar no template, como ocorre com o próprio componente de espera dos holerites (app/templates/holerite/_drawer_celula.html:56-62). O movimento reduzido e o aviso textual são exigências expressas do aval (x_1_aval.txt:8).

8. **Item (6)a, origem de I1.** O rótulo real é `·I1`, da régua posicional do intermitente, cuja jornada não tem hora fixa (app/escala/utils.py:1504-1515,1540-1548). O cartório grava os marcos em `ata.lampadas`, pela porta da célula (app/ponto/services/cartorio.py:751-780; app/ponto/portas/celula.py:1921,1948). O leitor entrega `lampada.hora` como `hora_prevista` (app/escala/services/leitor_celula.py:177-188).

9. **Outros rótulos.** Existem `·I2` até `·I6`, conforme os intervalos declarados, e `·S`/`·E` para intervalo livre (app/escala/utils.py:1504-1515,1538-1548). “Sem horário previsto” cobre os marcos sem hora real. A ata agregada tem `None`, significando horário desconhecido, e já cai no estado vazio (app/escala/services/leitor_celula.py:211-235; x_3/resolver.py:278-282). Preservar as marcações, pois `_com_excesso` usa a primeira e a última do mesmo relógio (app/chamados/services/resolver_he.py:56-69).

10. **Item (6)b, quantidade de batidas.** `verificar_geofence` abre ambos os módulos com `contexto_json.ocorrencias`, incluindo `batida_id` e `alerta_geofence_id`, e agrega novas ocorrências ao chamado vivo (app/ponto/services/geofence.py:344-386; app/chamados/services/contexto.py:131-155).
   - A gaveta já conta `len(ocorrencias)` para GPS fora do posto (x_3/resolver_caso.py:330-332).
   - A porta já identifica as batidas distintas pela união do `batida_id` principal e dos agregados, abrangendo também o formato legado (x_3/acoes_chamado.py:294-298). É a autoridade adequada para o número de batidas prometido pelo botão.
   - `AlertaGeofence.batida_id` identifica a batida de cada alerta vinculado (app/ponto/models.py:232-247). Contar todos os alertas da pessoa ampliaria o universo do chamado, contrariando L1 (app/docs/LEIS-UI.md:12-16).

11. **Disputas e advertência.** `PerguntaDisputa.batida_origem_id` identifica episódios das perguntas; `contexto.ultima_batida` pode mudar a cada emissão. São fontes de outro universo (app/chamados/models.py:3047-3051,4412-4427). GPS sem localização permanece fora da Resolver por corte posterior (app/docs/CORTES.md:2212).
   Ambos os tipos de Aceitar encerram o chamado inteiro (x_3/acoes_chamado.py:236-279). O aval pede número apenas em “Aceitar a batida”, deixando “Aceitar com advertência” e Recusar nos rótulos atuais (x_1_aval.txt:10; x_3/resolver_caso.py:172-182).

12. **VEZ, TETO e Proibido.** Válidos. Há autorização expressa para construir em cópia dependente e commit próprio. Comboio exige certificação da árvore efetivamente pousada (.claude/skills/raias-e-pouso/SKILL.md:36-49). Se a única volta bloquear, encerra sem pouso e devolve o achado ao Ronald (CLAUDE.md:165-170,277-283).

13. **Pronto e registros.** Compatíveis com RED, defeito plantado e teste de navegador. Valem a volta do meio, inteira certificada, bateria e classificação pelo diff (CLAUDE.md:150-177; .claude/skills/suite-e-pistas/SKILL.md:22-23; bin/mao_unica.py:254).
   Bastam os dois registros de produto nas entradas existentes CENTRAL-DE-ACAO-LISTA e CENTRAL-DE-ACAO-DEPOIS (app/docs/BACKLOG.md:3053-3054). Seguem os registros normais de RELATO, commit e clique pendente (.claude/skills/relato-e-pendentes/SKILL.md:15-22).

**NAO VERIFICADO**

- Componente giratório preexistente ou regra específica de contraste, animação e `prefers-reduced-motion` além do aval [nao verificado].
- Caso real de 16/11, quantidade de batidas nele e tempos de 15–18 s [nao verificado].
- Eventuais cortes posteriores ao conteúdo disponível na cópia [nao verificado].

## 27/12 07:15 · sessao 9d011e36e0b3 · RELATO-ENXUTO-1212-1305 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 9 | commit 5adb8b016a1083314b12211232faa32c0790643f | proximo: corrigir bloqueios, integrar 1D, volta 2, suite inteira e bateria completa de selos | onde: bin/disjuntor.py:1296

## BLOQUEIOS

**B1. A resposta de outro ano ainda pode soltar a trava. Bloqueio 3 do x_3 parcialmente resolvido.**

O recorte do corpo e a exclusão dos diários anteriores ao dia do disparo estão corretos. Entretanto, a data do diário desaparece antes da interpretação do ano do aval. `bin/disjuntor.py:1237-1247,1296-1303,1338-1339`

Contraexemplo estático:

- B3 dispara em 27/12/2026 às 10:00.
- Resposta com aval `AVAL-2712-1010` é arquivada em `2026-12-27.md`, sem ter sido consumida.
- A obra continua parada e recebe outra reprovação DESENHO em 27/12/2027 às 10:05.
- A resposta antiga passa pelo corte do diário. O reconhecedor interpreta seu aval como 27/12/2027 às 10:10. Um APROVA posterior pode soltar a trava.

O disparo original permanece enquanto a obra estiver disparada. O ano do aval é inferido pela reprovação mais recente. `bin/disjuntor.py:1990-2005,1251-1281,2110-2134`

Bloqueia porque uma resposta arquivada anterior à última reprovação pode ganhar elegibilidade temporal.

Menor correção: conservar a proveniência temporal até o julgamento do aval. Exigir que a fatia 2 preserve o ano original da resposta quando a data de arquivamento for insuficiente para determiná-lo.

**B2. A fotografia adicional pode prender resposta legítima mesmo com a pasta ausente. Bloqueio 1 do x_3.**

Existe escritor de produção que altera o RELATO atomicamente, independentemente da trava do estado B3. `app/core/esteira_vigia.py:893-910,942-974`, `bin/disjuntor.py:365-389`

Caminho concreto:

1. `_topo_consistente` obtém uma fotografia válida do vivo.
2. O vigia acrescenta um alarme no corpo antes das duas leituras adicionais.
3. `_historico_b3_relato` devolve `None` pela divergência com a fotografia inicial.
4. No disparo, `_fotografa` grava `respondidas_no_disparo=None`, embora tenha lido corretamente o topo.
5. Uma resposta legítima chega depois do disparo.
6. A próxima chamada preenche a fotografia pendente incluindo essa resposta. Seu SHA passa a impedir a soltura permanentemente.

`bin/disjuntor.py:1327-1337,1363-1380,1415-1430,2002-2005,1300-1303`

Na implementação anterior, as duas observações válidas do topo bastavam. O caminho adicional existe sem nenhum diário. Ocorrência efetiva em produção [nao verificado].

Menor correção: aproveitar a fotografia já validada do vivo quando a pasta estiver ausente e preservar a reconfirmação necessária quando houver acervo.

## FILA

**F1. Chave V6 sem dia — fatia 2, item 2 do x_3.**

A união dos diários descarta a data da origem. Permanece possível uma marca antiga colher outro RC de mesmo caminho e HH:MM. `bin/rc_sem_colher.py:190-203,487-502,576-599`, `bin/colher_rc.py:99-119`

Com a pasta ausente, o universo de marcas permanece o anterior. A colisão já existente no vivo foi reconhecida em x_4.

Correção: preservar a origem temporal das marcas, inclusive `superado` e recibos de aval, e testar colisões entre dias antes da rotação.

**F2. Regularidade e estabilidade do diário — fatia 2, item 4 do x_3.**

O leitor segue links, pode abrir FIFO e registra somente o `fstat` posterior à leitura. A colheita reconfirma o vivo e o RC, mas descarta as versões dos diários. `app/core/esteira_vigia.py:122-155`, `bin/colher_rc.py:113-114,163-173`

Com a pasta ausente, os problemas específicos dos diários ficam inalcançáveis. A concorrência adicional sobre o vivo está coberta por B2.

A fatia 2 deve exigir arquivos regulares, publicação atômica, estabilidade da fotografia e reconfirmação antes de decisões irreversíveis. A resposta arquivada deve conservar o bloco genuíno do topo. O recorte comum encerra o segundo cabeçalho quando já encontrou linha útil. `bin/hook_stop_fila1.py:540-569`

**F3. Higiene das cópias públicas — fatia 2, item 7 do x_3.**

No ciclo válido, são raspados apenas os diários da fotografia de origem. Um diário desaparecido pode permanecer publicado sem nova higiene. `bin/relato.sh:209-235,249-284`

O caminho depende da existência de diário anteriormente publicado. Sua existência em produção [nao verificado]. [nao verificado]

Correção: incluir todas as cópias públicas anteriores na higiene e conservar o histórico quando um caminho mudar.

**F4. Renomeação que retira a PROVA — fatia 2, item 8 do x_3.**

A alteração dispara o checador, mas o novo nome fora do formato diário é descartado da fiscalização. `bin/relato_prova_no_commit.sh:8-29`, `app/core/esteira_vigia.py:143-153`

Com a pasta ausente, inexiste diário válido a renomear. Antes de introduzir o escritor, recusar renomes que retirem histórico do universo fiscalizado e testar exclusões e mudanças de nome.

**F5. Fotografia sem corte pode prender uma resposta legítima — fatia 2.**

A fotografia inclui SHA de respostas de qualquer data. O SHA identifica somente o texto normalizado, sem ano ou origem. `bin/disjuntor.py:1067-1069,1415-1417`

Se um aval de outro ano repetir exatamente o identificador e a linha antiga, a resposta nova terá SHA já fotografado. Mesmo com APROVA legítimo, aquela linha permanecerá inelegível. `bin/disjuntor.py:1155,1300-1303`

A repetição efetiva de identificadores em produção [nao verificado].

Correção: preservar a identidade temporal da resposta, inclusive na fotografia e no consumo, mantendo a proteção contra respostas anteriores ao disparo.

**F6. Custo das leituras — fatia 2.**

B3 lê o acervo inteiro duas vezes por observação. O Stop também fiscaliza todo o acervo, com timeout de 60 segundos. `bin/disjuntor.py:1327-1333`, `bin/hook_stop_fila1.py:1834`

Correção: medir o custo com o acervo real e evitar leituras redundantes. Tempos futuros [nao verificado].

**F7. Retenção de logs — fatia 2.**

O leitor recursivo já encontra diários, mas ignora fontes ilegíveis e links. Uma citação exclusiva de fonte ignorada pode deixar de proteger o log. `bin/retencao_disco.py:354-382,403-406`

Correção: impedir exclusão quando uma fonte histórica necessária estiver ilegível.

**F8. Espelho do gist — fatia 2.**

O gist incorpora o acervo integral pelo leitor comum. `bin/deploy_agendado.sh:49-59`

A privacidade e o contrato de PROVA desse espelho permanecem [nao verificado]. Confirmá-los antes de ampliar o conteúdo histórico publicado. [nao verificado]

**F9. Rotação e aceite do aval — fatia 2.**

Faltam a movimentação conservativa, saneamento do topo, lista única das perguntas antigas, reendereçamento da GRADE e commits documentais em lote. A instrução vigente ainda prevê arquivamento após três dias. `app/docs/BACKLOG.md:2477`, `.claude/skills/relato-e-pendentes/SKILL.md:15-18`, `app/docs/LEIS.md:137`

Aceite abaixo de 200 KB, comparação dos commits diários e 24 horas sem falso positivo [nao verificado]. [nao verificado]

## CONFERÊNCIA DOS TRÊS CONSERTOS

**3 — B3:** corpo após primeira seção ou cabeçalho de encerramento excluído. Diário anterior ao disparo excluído. Permanece a falha de ano descrita em B1. `bin/hook_stop_fila1.py:555-569`, `bin/disjuntor.py:1296-1303,1338-1339`

**5 — Colheita do pouso:** resolvido. O selo resolve `main` uma vez, lê o vivo e enumera os diários pelo mesmo SHA. Os blobs são lidos pelo OID. Recibos e vínculo com a árvore continuam exigidos. `bin/tests/test_censo_antes_da_vaga.sh:274-339`

- Arquivo grande: leitura integral, sem limite explícito de tamanho, com timeout Git de 15 segundos. Erro ou timeout perde a reutilização da certificação. `bin/tests/test_censo_antes_da_vaga.sh:146-151,343-354,966-969`
- Nome estranho ou data inválida: descartado pela expressão exata e validação do calendário.
- Link ou submódulo: descartado pelo requisito de modo `100644` ou `100755` e tipo `blob`.

`bin/tests/test_censo_antes_da_vaga.sh:285-291`

**6 — Crons:** resolvido. A isenção nova alcança `docs/relato/`. O mesmo horário antigo fora dessa pasta continua fiscalizado. `app/core/tests/test_crons_na_documentacao.py:104-106,126-134`

## RESPOSTAS LEGÍTIMAS E COMPATIBILIDADE

- Disparo perto da meia-noite e resposta no dia seguinte são admitidos pelo corte inclusivo. A virada de ano também é contemplada pela interpretação do aval. `bin/disjuntor.py:1251-1281,1296-1303`
- O dia do disparo e o carimbo do aval usam o relógio local do processo. A coincidência com o fuso do futuro escritor dos diários está [nao verificado].
- Disparo ausente ou zero continua impedindo soltura por resposta. Disparo malformado pode agora levantar exceção antes mesmo de existir resposta candidata, levando ao `NAO_SEI` geral. Corrigir junto de B2. Estado malformado em produção [nao verificado]. `bin/disjuntor.py:1276-1278,1296,2177-2182`
- As recusas mais estritas de UTF-8, base de dívida ausente, vivo ausente ou simbólico permanecem. O caso concreto dessas condições em produção [nao verificado]. `app/core/esteira_vigia.py:123-127`, `bin/gerar_inventario.py:385-393`, `bin/relato_afirma_com_prova.py:95-106`, `bin/disjuntor.py:4183-4189`

## TESTES [nao verificado]

O `c_resposta_diario` conserva as cobranças anteriores:

- Soltura legítima e registro de LIBERA.
- Consumo do SHA e reprovação posterior.
- União das fotografias e resposta já fotografada.
- Instabilidade, fonte ilegível e aceitação com pasta vazia.

`bin/tests/test_b3_solta_sozinho.sh:411-475`

Os três mutantes anteriores permanecem associados aos passos 8, 2 e 4. `bin/tests/test_b3_solta_sozinho.sh:2343-2345`

O teste agora usa o disparo efetivamente gravado. Os REDs R1/R2 usam uma resposta cuja elegibilidade positiva já foi cobrada. `bin/tests/test_b3_solta_sozinho.sh:413-448`

O x_7 registra as mortes pelo motivo esperado de H1, H2, H3, H5 e das duas deformações de H6, além dos selos vizinhos verdes. A execução independente desses resultados está [nao verificado].

Não identifiquei caso anterior removido ou tornado tautológico no conserto. A cobertura das duas falhas B1/B2 ainda falta. `bin/tests/test_b3_solta_sozinho.sh:411-475`

## ENTREGA DA FATIA 1

Fora o 1D, permanecem os dois bloqueios acima. `bin/disjuntor.py:1296-1303,1327-1430`

A adaptação de `verordem` e `vercode`, expressamente nomeados no aval, está [nao verificado].

A cópia não possui metadados Git acessíveis. A identidade independente do HEAD está [nao verificado]. A leitura foi exclusivamente estática, sobre a árvore disponível e os anexos fornecidos. Nenhum selo ou suíte foi executado. [nao verificado]

## 27/12 07:11 · sessao af0d6c5307a3 · CENTRAL-DE-ACAO-LISTA · leitura · origem=Code

RESUMO: achado | proximo: construir A e B em copias independentes | onde: app/ponto/services/gestao_he.py:429 e app/chamados/services/raiox.py:71

### PARTE A

PAPEL: construir
OBRA: CENTRAL-DE-ACAO-LISTA — GAVETA-E-RESCISAO-2712-0700, item (1a).
APETITE: 1 fatia, 2 voltas depois da primeira leitura do verificador. Mao unica. Bloqueio na segunda guarda o codigo e volta ao Ronald, sem LACO. (Aval x_1, item 1d.)
BASE: @H@ = 442d1ab8ed296112d676beeaeb94643c8ef562e7. COPIA: @W@ (HEAD = BASE, limpa).
CASO-DE-ORIGEM: abro uma pessoa na Resolver em 27/12/2026 -> a mesma HE, nos mesmos dias e minutos, com leitura restrita à pessoa. (app/ponto/services/gestao_he.py:397-434)

ARQUIVOS:

- app/ponto/services/gestao_he.py
- app/ponto/tests/test_selo_gestao_he_leitura_individual.py (novo).

decisoes:

- **A-1.** Em `itens_sem_decisao`, antecipar a normalização de `colab` e a seleção das linhas do retrato para antes da chamada a `enriquecer`. Fazer cópia rasa do retrato, conservando os metadados e a ordem original de `colabs`. Usar a mesma igualdade textual de hoje, `str(c['colab']) == _so`. O corte fica exclusivamente nessa função. (app/ponto/services/gestao_he.py:428-434)
- **A-2.** Conservar a semântica de `str(colab or '').strip()`. `None`, vazio, espaços e zero significam todas as pessoas. `" 17 "` seleciona 17. `"017"`, texto ilegível e pessoa ausente do retrato devolvem lista vazia. Preservar dias de pessoa presente no retrato mesmo quando seu cadastro não for encontrado. (app/ponto/services/gestao_he.py:258-315,430-434)
- **A-3.** Conservar `data_ini`, `data_ref` e toda a janela da competência. Cada dia da pessoa continua vindo da foto, inclusive aquele que nenhuma outra pessoa possui. Na chamada sem pessoa, continuam entrando os dias exclusivos das demais. Dia sem ponta pode aparecer no calendário, mas não na lista de pendências. (app/ponto/services/he_pendente_lavrado.py:98-117,156-183; app/ponto/services/gestao_he.py:167-177,268-279,431-434)
- **A-4.** Preservar a leitura de decisões, soma lavrada e cobertura da competência por empresa, usando exclusivamente os cadastros da seleção quando houver pessoa. A cobertura pode depender de linha lavrada fora da janela de dias exibida. (app/ponto/services/gestao_he.py:267-279; app/ponto/services/dia_pago.py:836-914)
- **A-5.** Preservar a ordenação estável por maior excedente e nome, inclusive empates, a ordem dos dias de cada pessoa e eventuais repetições. O retorno permanece uma lista de strings `colab:data:minutos`. (app/ponto/services/gestao_he.py:302-304,379,430-434)
- **A-6.** Nas linhas 291 e 293, calcular `str(posto)` e `str(praca)` somente quando faltar o atributo `nome`. Nome presente igual a `''` ou `None` conserva seu valor. Relação ausente continua sem opção no filtro. `Posto.__str__` acessa a empresa, origem do custo evitável. (app/ponto/services/gestao_he.py:287-315,383-384; app/colaboradores/models.py:193-194,276-277)
- **A-7.** Manter `enriquecer` com seu universo, filtros e opções de praça e posto atuais. A tela de Gestão de HE aplica seu próprio filtro de pessoa depois da formação das opções. (app/ponto/services/gestao_he.py:282-293,341-394)
- **A-8.** Tamanho estimado da cura: 6–8 linhas de produção. O estudo x_2 mediu 6 retratos, 6.557 dias, 895 cadastros e 922 consultas, com 0,942–1,447 s no enriquecimento. O corte elimina enriquecimento alheio; a avaliação preguiçosa do nome elimina acessos inúteis à empresa. O JSON do retrato ainda é lido inteiro pela porta atual. (app/ponto/services/he_pendente_lavrado.py:313-319; app/ponto/services/gestao_he.py:291-293,428-434; ganho efetivo [nao verificado].)

**REDs e contraprovas**

- **A-R1.** Criar retrato com pessoa-alvo e muitas outras, em postos distintos. Pela função real, exigir exatamente os itens literais esperados da pessoa e teto de um ID de colaborador nas consultas de cadastro, decisões, soma, cobertura e lavratura. Capturar SQL e parâmetros; aumentar os demais colaboradores sem aumentar o trabalho dessas consultas. Nasce vermelho. Mutante: devolver o retrato inteiro a `enriquecer`. (app/ponto/services/gestao_he.py:61-66,92-95,123-128,267-279; app/ponto/services/dia_pago.py:869-897)
- **A-R2.** Com nomes presentes, exigir zero chamadas a `__str__` de posto e praça, inclusive nome vazio. Com atributo ausente, exigir o nome reserva esperado. Usar dublê também para `None`, pois os campos reais são não nulos. Nasce vermelho. Mutante: restaurar o terceiro argumento de `getattr` com avaliação antecipada de `str`. (app/ponto/services/gestao_he.py:291-293; app/colaboradores/models.py:178,220)
- **A-R3.** Escrever pela regra, antes da cura, a lista completa esperada: dias de duas pessoas, empate de ordenação, dia decidido, dia abaixo e acima do limite, dia exclusivo de cada pessoa, cobertura fora da janela e cadastro ausente. Comparar cada string, posição e repetição para `so_acima=True/False` e todas as entradas de A-2. Mutantes: converter o filtro para inteiro, reduzir a janela, deduplicar, inverter ordem ou excluir cadastro ausente. (app/ponto/services/gestao_he.py:258-340,379-434; app/ponto/services/dia_pago.py:852-914)
- **A-R4.** Conferir campo a campo as opções, linhas, totais, dias, decisões e pontas do `enriquecer` direto. Executar leitura individual seguida da completa sobre a mesma foto. Mutantes: cortar dentro de `enriquecer`, mutar a foto original ou substituir nome vazio/None pelo reserva. (app/ponto/services/gestao_he.py:285-394)
- A-R3 e A-R4 são caracterizações que podem nascer verdes; devem derrubar seus mutantes. A-R1 e A-R2 comprovam o defeito antes da cura. (CLAUDE.md:25-26,38-46; .claude/skills/cura-e-selos/SKILL.md:16-17)

leitores:

- `app/chamados/services/resolver.py:63-75` — chama `itens_sem_decisao` com empresa, competência, limite, `so_acima=True` e `colab_id` opcional. Desmembra cada string e monta um caso por ocorrência.
- `app/chamados/services/resolver.py:104-144,175-193` — lista geral sem pessoa; gaveta com PK. Agrupa, conta e reordena os casos; na gaveta há mapa por chave de caso.
- `app/chamados/services/resolver_he.py:25-36,44-87` — já recorta uma cópia do retrato para a pessoa, chama `enriquecer` com `dono='admin'`, lê a primeira linha, semanas, estados, mapa de dias e itens do lote.
- `app/ponto/views.py:579-635` — ciência em lote, com busca e pessoa opcionais, `so_acima=False`. Deduplica IDs para carregar cadastros, preserva itens e sua ordem para o ato; exibe contadores e erros.
- `app/ponto/views.py:655-679,709-730,751-765` — autorização por período, com pessoa obrigatória, busca e `so_acima=True`. Converte cada item em tupla na ordem recebida; prévia e confirmação releem o servidor.
- `app/ponto/views.py:814-823,849-891` — PDF chama `enriquecer` com busca, praça, posto, estado e dono; utiliza ordem, totais e quantidade das linhas.
- `app/ponto/views.py:962-988` — Gestão de HE chama `enriquecer` com os filtros, inclusive pessoa; entrega catálogo de opções, linhas, totais e calendário.
- `app/templates/ponto/gestao_he.html:57-100,144-155,171-182,222` — contadores, botões de ciência, linhas e formulário de prévia.
- `app/templates/ponto/gestao_he_periodo_previa.html:79-94` — itens exibidos e preservados em ordem no formulário para o selo.
- `app/ponto/services/dia_pago.py:806-914` — fonte da soma e lavratura consumidas pelo enriquecimento.

**Testes existentes que permanecem intactos** [nao verificado]

- `app/ponto/tests/test_o214_item2_autorizar_periodo.py:553-642` — DIFF de 100 minutos, prévia sem gravação, cinco itens, confirmação e adulteração recusada.
- `app/ponto/tests/test_o214_item4_dia_do_admin.py:164-217` — limites, dono, contadores e universo de três itens acima do limite contra cinco no total.
- `app/ponto/tests/test_o214_ponta_pequena.py:393-421` — nove minutos recusados; dia entra no denominador e sai das pendências.
- `app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:26-61` — conjunto esperado dos itens e nenhuma chamada da leitura/ato sem permissão.
- `app/ponto/tests/test_tela_gestao_he_filtros.py:146-207` — opções do retrato, filtros e decisão vigente.
- `app/ponto/tests/test_tela_gestao_he_calendario.py:602-641` — estados e calendário lidos do serviço.
- `app/ponto/tests/test_feriado_um_juiz_porta.py:828-834,863-889,900-924` — pontas, minutos, recusa vigente e revogada.
- `app/core/tests/test_volta_ao_contexto.py:125-150` — lista literal simulada e volta à confirmação.
- `app/chamados/tests/test_resolver.py:286-289,383-404` — pessoa sem HE, dias e ordem dos casos.
- `app/chamados/tests/test_resolver_decide.py:337-357,616-663` — teto de 75 consultas constante entre um e nove casos, calendário e atos HE.

escritores:

- `app/ponto/services/he_pendente_lavrado.py:238-258,297-310` — grava e atualiza a foto.
- `app/ponto/portas/he.py:178-251,254-294,642` — decisão individual, ciência em lote e autorização pelos caminhos existentes.
- `app/ponto/services/autorizacao_he_periodo.py:249-277,306-357` — prévia transacional e confirmação por DIFF.
- A fatia altera exclusivamente os leitores nomeados em ARQUIVOS. (app/ponto/services/gestao_he.py:234,397)

leis lidas: LEI-AKITA 1, 2, 5, 9, 10 e 13 (CLAUDE.md:11-46); SELO ANTI-VACUIDADE (.claude/skills/cura-e-selos/SKILL.md:16-17); autorização específica do x_1 emenda app/docs/CORTES.md:2170,2472-2481.

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; mudar conta, minutos, limite, veredito, permissão, ordem ou universo dos atos; alterar motor, porta de escrita, retrato gravado, matriz ou antecipação da próxima pessoa; migration; tocar competência guardada (app/ponto/services/fechamento.py:39); afrouxar selos; commit pela mão do construtor.

ENTREGA: RED evidenciado, GREEN, mutantes, verificador, suite inteira e opus final com APROVA-DIFF. Construir já; pousar somente após `competencia_entregue` confirmar 12/2026 nas três empresas (app/folha/export.py:670-710; aval x_1, item 1d). Se a lista tocar o mesmo arquivo, reaplicar sobre ela.

---

### PARTE B

PAPEL: construir
OBRA: CENTRAL-DE-ACAO-LISTA — GAVETA-E-RESCISAO-2712-0700, item (1b).
APETITE: 1 fatia, 2 voltas depois da primeira leitura do verificador. Mao unica. Bloqueio na segunda guarda o codigo e volta ao Ronald, sem LACO. (Aval x_1, item 1d.)
BASE: @H@ = 442d1ab8ed296112d676beeaeb94643c8ef562e7. COPIA: @W@ (HEAD = BASE, limpa).
CASO-DE-ORIGEM: consulto os créditos das perguntas de uma pessoa na Resolver -> os mesmos dois conjuntos, sem examinar perguntas de toda a empresa. (app/chamados/services/raiox.py:65-176)

ARQUIVOS:

- app/chamados/services/raiox.py
- app/chamados/tests/test_creditos_perguntas_recorte.py (novo).

decisoes:

- **B-1.** A resposta é o par de conjuntos `(com_resposta, com_pergunta_viva)`. O destino pertencente ao recorte vence o pai; caso contrário, credita-se o pai elegível pela seleção. Perguntas repetidas para o mesmo chamado contam uma vez em cada conjunto. Um chamado pode pertencer aos dois. (app/chamados/services/raiox.py:150-176)
- **B-2.** Medida anexa, medianas de três voltas, em segundos:

| Universo | Hoje | Duas buscas por lista de IDs | Igualdade |
|---|---:|---:|---|
| Todos | 0,687 | 1,183 | Sim, 1298/3857 |
| Pessoa, 104 casos | 0,559 | 0,042 | Sim, 0/104 |
| Pessoa, 5 casos | 0,617 | 0,015 | Sim, 1/1 |
| Pessoa, 1 caso | 0,585 | 0,013 | Sim, 0/0 |

- A sonda mostra que, para 104 casos, a consulta retorna 416 linhas depois de examinar 70.937 perguntas e descartar 30.621 linhas no filtro da junção. A busca por listas melhora os recortes pequenos e piora o universo completo. (sonda.py, hash 4324db24920f28dc, anexo; confirmação independente [nao verificado].)
- **B-3.** Desenho recomendado: substituir o `OR` entre destino e pai por uma união SQL de PKs candidatos. Uma perna seleciona perguntas pelo destino no `vivo`; a outra, pelo chamado pai no mesmo `vivo`. Cada perna projeta exclusivamente PK e limpa sua própria ordenação. Usar `.union()` e selecionar as perguntas por `pk__in` dessa união. Aplicar os predicados caros uma vez, na consulta externa. Estimativa de 5–10 linhas de produção. (app/chamados/services/raiox.py:71-89,150-176; ganho [nao verificado].)
- **B-4.** A sonda confirma índices de destino e disputa. A relação do pai também é FK no modelo; seu índice em produção precisa ser confirmado. Provar o plano das duas pernas e da consulta externa. Se o ganho depender de índice novo ou migration, devolver essa necessidade ao Ronald com a medida. (app/chamados/models.py:1991-1997,3022-3026,4311-4317; índice do pai [nao verificado].)
- **B-5.** Conservar o queryset recebido com seus filtros, anotações, janelas, ordenação, offset e limite. A limpeza de ordenação de B-3 é exclusivamente nas pernas de perguntas. O painel usa `Window` por colaborador e ordenação anotada. (app/chamados/services/painel.py:97-155)
- **B-6.** Conservar a primeira leitura do conjunto de IDs vivos e a segunda leitura SQL que admite as perguntas. Hoje elas podem observar instantes distintos. Reutilizar uma lista materializada de IDs mudaria esse comportamento sob concorrência, inclusive no universo inicialmente vazio. O desenho recomendado preserva os dois instantes. (app/chamados/services/raiox.py:71-89,161-176)
- **B-7.** No fio, o queryset de chamados já foi avaliado em objetos, mas `_vivos` é um queryset novo, resultante de `filter`. A conversão final em lista ocorre depois do crédito. Preservar esse fluxo e seu instante de seleção; lista literal não é entrada suportada pela função atual. (app/chamados/services/fio.py:575-600,753-786; app/chamados/services/raiox.py:73)
- **B-8.** Conservar `q_vivas`, exclusão conjunta de materialização e veredito lavrado `sim`, as cinco colunas projetadas no caminho normal e a chamada única ao juiz `pergunta_respondida`. Com `conferir_vitalidade=True`, conservar a conferência pelo juiz vivo, o ato composto, cargas relacionadas e processamento em lotes. (app/chamados/models.py:4239-4288; app/chamados/services/raiox.py:52-62,85,150-176)

**REDs e contraprovas**

- **B-R1.** Fixture PostgreSQL com 20 perguntas candidatas e pelo menos 2.000 alheias. Capturar SQL e `EXPLAIN ANALYZE`: no caminho normal, teto de duas consultas e 200 linhas examinadas em `PerguntaDisputa`, contando linhas descartadas e multiplicando por loops nos nós de leitura. Provar que o original excede esse teto. Mutante: restaurar o `OR` caro entre as tabelas. O teto de linhas proposto ainda precisa de confirmação na fixture. (app/chamados/services/raiox.py:71-89; app/core/tests/test_selo_performance.py:557-570; [nao verificado].)
- **B-R2.** Escrever literalmente os dois conjuntos esperados para destinos ausentes, mortos, vivos fora do recorte, pais vivos, ambos vivos, várias perguntas do mesmo chamado e pertencimento simultâneo aos dois conjuntos. Mutantes: inverter prioridade, creditar ambos, multiplicar crédito ou incluir destino fora do recorte. (app/chamados/services/raiox.py:150-176)
- **B-R3.** Repetir a expectativa com queryset filtrado, vazio, anotado, com janela e com corte ordenado. Incluir destino fora da página e pai dentro. Mutantes: limpar a ordenação do vivo, perder anotação, ampliar o corte ou reconstruir o universo pelo status global. (app/chamados/services/painel.py:97-155; app/chamados/services/raiox.py:71-89)
- **B-R4.** Casos pela regra: instante e texto válido, instante sem texto, espaços Unicode, texto sem instante, materialização com e sem testemunha, validação pelo ato, vias de encerramento e revogação. Comparar os conjuntos nos dois modos, inclusive uma pergunta admitida pelo superconjunto SQL que o juiz vivo recusa. Mutantes: ler carimbo cru, retirar `q_vivas`, ignorar o ato composto ou retirar a exclusão materializada+VL_SIM. (app/chamados/models.py:4239-4288; app/chamados/juizes.py:1745-1755; app/chamados/services/raiox.py:52-62,150-176)
- **B-R5.** No banco de teste, alterar controladamente a vitalidade entre as duas leituras e escrever a resposta esperada pela sequência atual, incluindo o universo inicialmente vazio. Mutante: congelar os IDs na primeira leitura e reutilizá-los na segunda. (app/chamados/services/raiox.py:71-89,161-176)
- B-R1 nasce vermelho. B-R2 a B-R5 preservam o contrato e derrubam os mutantes correspondentes. (CLAUDE.md:25-26,38-46; .claude/skills/cura-e-selos/SKILL.md:16-17)

leitores:

- `app/chamados/services/verbos.py:25-61` — recebe queryset e relógio; usa presença nos dois conjuntos para produzir mapa por chamado e contagens, incluindo atrasados e urgentes. Preserva a multiplicidade da entrada.
- `app/chamados/services/fio.py:750-786` — consulta vivos do fio, usa pertinência como booleanos e organiza a lista de filhos em partição estável.
- `app/chamados/management/commands/medir_passivo_slot_celula.py:186-230` — vivos globais, `conferir_vitalidade=True`, transação somente leitura com fotografia repetível; determina dono e imprime por PK.
- `app/chamados/services/painel.py:135-155,230-232`; `app/chamados/views.py:812-829,945-964,1598-1625` — Central, placar e lentes; contagens, mapas e agrupamentos.
- `app/chamados/services/resolver.py:39-55` — vivos por pessoa ou gerais, mapa de verbos e casos por chamado.
- `app/api/views_mensageria.py:406-435,465-482,685,704,1167-1187`; `app/chamados/services/fila.py:53-68,117-141` — Copiloto: grupos, contadores, ordenação, idade máxima e seleção dos primeiros resultados.
- `app/core/context_processors.py:70-92` — balão do topo, soma Validar+Decidir.
- `app/chamados/services/na_fila.py:10-26`; `app/colaboradores/services/ficha.py:154-164`; `app/chamados/juizes.py:1804-1826` — contagens por pessoa/empresa, pendências ordenadas e conjuntos de IDs da fila.
- `app/chamados/views_arquivar.py:128-157`; `app/chamados/views_cobrar.py:78-107`; `app/chamados/management/commands/arquivar_prescritos.py:49-67` — recortes que consomem o mapa para atos, inclusive primeira cobrança por pessoa em ordem de abertura.

**Selos existentes que permanecem intactos**

- `app/core/tests/test_selo_performance.py:19,280,557-570` — teto de 12 consultas. Contagem isolada não detecta a varredura medida.
- `app/chamados/tests/test_e3_catraca_respondedores.py:517-529` — impede leitura crua do carimbo em raiox.
- `app/chamados/tests/test_contract_leitores_vitalidade.py:25-34,56-57,345-367` — exclusão conjunta carimbo+veredito autorizada no sítio `creditos_perguntas`.
- `app/chamados/tests/test_e4c_f5_selo_chamada.py:23-28,134-153,189-194` — uma chamada identificada ao juiz `pergunta_respondida`.
- `app/chamados/tests/test_selo_defer_json_creditos.py:75-107` — máximo de 60 desserializações JSON para 60 perguntas; prova dos conjuntos com JSON gordo.
- `app/chamados/tests/test_creditos_perguntas_invariantes.py:28-65,97-108` — prioridade destino/pai e ausência de resposta textual.
- `app/chamados/tests/test_selo_get_nao_escreve.py:68-108` — placar e fio sem escrita, perguntas stale conservadas.
- `app/chamados/tests/test_o261e_f5b_juiz_porta.py:232-258` — destino vivo, inclusive registrado ou silenciado, vence pai.
- `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:607-642` — exige literalmente `IN (SELECT` e duas consultas em `_ancoradas`, outra porta. Nenhum selo literal de `IN` específico de raiox foi localizado.
- `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:141-152`; `app/chamados/tests/test_e4c_f5_volta2_juizes.py:173-187` — custo do fio com créditos simulados. B-R1 deve usar a função real.

escritores:

- `app/chamados/models.py:143-170,249-280` — transições de estado dos chamados.
- `app/chamados/models.py:3803-3821,5303-5361` — carimbo, decisões e projeção dos atos.
- `app/chamados/veredito_lavrado.py:240-289`; `app/chamados/management/commands/lavrar_perguntas_stale.py:54-89` — lavratura do veredito.
- `app/core/management/commands/lavrar_badge_navbar.py:39-41,72-94` — consome a partição e grava o placar.
- `creditos_perguntas` permanece leitura. (app/chamados/services/raiox.py:124-138)

leis lidas: LEI-AKITA 1, 2, 5, 9, 10 e 13 (CLAUDE.md:11-46); SELO ANTI-VACUIDADE (.claude/skills/cura-e-selos/SKILL.md:16-17).

perguntas de lei: 0

PROIBIDO: arquivo for

[truncado em 20000 de 21562 caracteres]

## 27/12 07:09 · sessao 8bb7423a91fd · - · - · origem=Ronald (tmux)

**PARTE B.** Recomendo substituir o `OR` entre destino e pai pela união SQL dos PKs candidatos, mantendo `q_vivas`, o filtro de lavra, o juiz de resposta e a confirmação opcional intactos. Estimativa de 5–10 linhas em `app/chamados/services/raiox.py:71-89`. A sonda comprova vantagem das buscas independentes para pessoas, mas essa união ainda precisa ser medida, criticamente no universo completo [não verificado].

Preservar as duas leituras SQL atuais, inclusive seu instante relativo. O queryset do painel usa anotações, janelas e ordenação em `app/chamados/services/painel.py:97-155`. O fio passa queryset em `app/chamados/services/fio.py:755-756`, convertendo o resultado em lista só na linha 783. A função atual não aceita lista pura, pela chamada a `values_list` em `app/chamados/services/raiox.py:73`.

Os três chamadores diretos, seus consumidores transitivos, os escritores relacionados e os riscos de concorrência foram encaminhados ao agente principal com referências lidas na cópia.

## 27/12 07:09 · sessao 8fb0e96af1cf · - · - · origem=Ronald (tmux)

**PARTE B — selos e casos**

- `app/core/tests/test_selo_performance.py:19,280,557-570`: teto de 12 consultas, captura após aquecimento. A magnitude da leitura não está protegida.
- `app/chamados/tests/test_e3_catraca_respondedores.py:517-529`: raiox deve permanecer fora do censo de leitura crua do carimbo.
- `app/chamados/tests/test_contract_leitores_vitalidade.py:25-34,56-57,345-367`: permite a exclusão conjunta carimbo + veredito lavrado dentro de `creditos_perguntas`.
- `app/chamados/tests/test_e4c_f5_selo_chamada.py:23-28,134-153,189-194`: uma chamada identificada a `pergunta_respondida` em `creditos_perguntas`. Preservá-la.
- `app/chamados/tests/test_selo_defer_json_creditos.py:75-107`: máximo 60 desserializações JSON para 60 perguntas, sets e fixture gorda.
- `app/chamados/tests/test_creditos_perguntas_invariantes.py:28-65,97-108`: destino ausente/morto credita pai, ambos vivos creditam destino, carimbo sem texto continua cobrança.
- `app/chamados/tests/test_selo_get_nao_escreve.py:68-108`: placar e fio sem escrita, mantendo 20 perguntas stale.
- `app/chamados/tests/test_o261e_f5b_juiz_porta.py:232-258`: destino vivo mesmo silenciado/registrado vence pai no universo do painel.
- `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:607-642`: selo literal `IN (SELECT` e duas consultas em `_ancoradas`. É precedente para o novo RED de forma. Nenhuma asserção literal IN específica de raiox encontrada.
- `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:141-152` e `test_e4c_f5_volta2_juizes.py:173-187`: custos do fio com crédito mockado, insuficientes para provar esta cura.
- `app/chamados/services/fio.py:575-597,753-786`: QuerySet pai materializado, `_vivos` novo QuerySet. Lista literal aparece posteriormente. Os doubles de `app/folha/tests/test_os6_botao_do_dia_c2.py:156-169` e `test_os6_botao_do_dia_c5.py:115-133` usam listas e mocks.

Novo teste `app/chamados/tests/test_creditos_perguntas_recorte.py`: igualdade literal dos dois conjuntos, matriz de destino/pai ausente, morto, ambos vivos, destino fora do recorte, múltiplas perguntas, sobreposição dos sets, resposta em branco Unicode, materializada com/sem testemunha, validada pelo ato, queryset filtrado/sliced/anotado, vazio e modo `conferir_vitalidade=True` com divergência ato/projeção e SQL/juiz. Regra em `app/chamados/models.py:4239-4288`, `app/chamados/juizes.py:1745-1755`, `app/chamados/services/raiox.py:51-62,150-175`.

RED de performance deve assegurar candidatos limitados antes da face cara, com fixture de outras pessoas e teto medido de linhas candidatas/examinadas mais teto de consultas. O original já usa duas consultas, portanto teto isolado falha como proteção. Mutante restaura o OR caro no WHERE da face. Casos de igualdade devem ficar verdes no original e derrubar mutantes semânticos. Novo suporte a lista literal, se adotado, nasce vermelho pois o original exige `.values_list` (`raiox.py:73`).

ARQUIVOS sugeridos: `app/chamados/services/raiox.py`, `app/chamados/tests/test_creditos_perguntas_recorte.py`.

## 27/12 07:09 · sessao a6240e88109e · GAVETA-CARREGA-UMA-VEZ-SO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suite e os mutantes | onde: app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:71

H-1. Removido o `scrollIntoView`, com comentário explicativo. O clique e a digitação continuam na primeira resposta, antes do settle (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:282-301`).

H-2. Igualdade integral da lista de erros, vazia por padrão. Somente o Painel Situacional declara os dois avisos literais (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:71,100,197`).

H-3. As imagens de `pf-src` e `LiveCell` compartilham a mesma URL inválida. O navegador pode reutilizar a falha, enquanto o coletor registra cada evento recebido. Isso explica a possibilidade de dois avisos em duas aberturas. A contagem pode variar conforme a reutilização do recurso [nao verificado]. (`app/templates/colaboradores/partials/painel_situacional.html:217,327`, `app/core/tests/smoke_feriado_chromium.js:194-198`).

H-4. O mutante `o_volta_menu`, ao provocar a segunda substituição do calendário, deve derrubar a primeira condição do `confere`, `det.isConnected`. A execução do mutante permanece [nao verificado] (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:301`).

RED de x_1. Mutantes descritos para conferência pelo Code — recolocar o scroll antes do clique e restaurar a expectativa de console vazio no Painel Situacional (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:288,197`).

DIFF: +8/-4, 12 linhas de alteração, um único arquivo. `git diff --check` limpo.

PENDENTE: suite, navegador e execução dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=gesto do teste e expectativa de console, testemunha=DOM e console reais, RED=x_1, quem-mais-le=quatro testes nas_cascas, juizes novos=0, padrao=Single Source of Truth (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:71-101`).

_7416 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
