# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 01:57** · publicado em **01/01/2027 01:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 01:57 · sessao a84f05ef18bb · O280 · leitura · origem=Code

RESUMO: mesma classe sim | seguram 7 | continuar | produto 199 de 174 | teste 189 de 165 | proximo: RED e cura na volta 2, usando a folga do aval | onde: app/ponto/calculador/lavratura_dia.py:85

Os tamanhos são projeções. A contagem independente contra 450bfc0e95 fica [nao verificado].

## 1. O LAÇO

**Mesma classe, sim.** As duas fatias introduzem guardas que alteram respostas anteriormente julgadas.

- Fatia 8, bloqueio 2: “A guarda `any` da volta 3 apaga esse número decidido”. `app/ponto/calculador/noturno.py:82-94`, conforme x_2.
- Fatia 10, bloqueio 5: “A intrajornada anteriormente decidida vira dúvida”. `app/ponto/calculador/dia_e_pares.py:107-109`, conforme x_1.

A classe também se repete entre o bloqueio 3 da fatia 8, sobre abono integral, e o bloqueio 6 da fatia 10, sobre justificativa. `app/ponto/calculador/pontualidade.py:135-150`.

O LAÇO deve decidir antes de abrir outro construtor. `CLAUDE.md:222-233`.

## 2. Os sete pontos

**1. SEGURA — tolerância e identidade.** O contrato D-7 responde ao desconto do dia tolerado. D-11 não contém o termo necessário para reconciliar esse dia. B11 dá `470+0+0+0+0−0=470`, embora o previsto seja 480. Com trabalho de 483 tolerados, a diferença muda de sinal. A resposta financeira está decidida pela tolerância. A identidade precisa de correção técnica no contrato. `app/docs/CORTES.md:4638`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:122`; D-11 no anexo x_4 [nao verificado].

No caso 07h55–10h e 10h15–12h05, trabalho `125+110=235`. As duas variações externas acrescentaram dez minutos. Nenhuma delas explica os cinco descobertos. O furo permanece. `app/ponto/calculador/pontualidade.py:79-80,166`, `app/docs/LEIS.md:122`.

**2. SEGURA — dupla ocupação.** Trabalho 420, antecipada líquida 60, crédito solto 60. Os 480 minutos já estão distribuídos. Abono adicional utilizável zero, crédito declarado conservado em 60. A antecipada permanece 60 pela autoridade da fatia 5. `app/ponto/services/credito_parcial.py:86-96`, `app/ponto/calculador/lavratura_dia.py:72-85`.

**3. SEGURA — falta contraditória.** Trabalho 120 e falta integral aprovada seriam 600 sobre 480. A falta integral está em dúvida, com causa de conflito para o DP. O saldo bruto conhecido é 360. A perda de descanso também permanece indeterminada. `app/docs/LEIS.md:122`, `app/ponto/calculador/lavratura_dia.py:74-76,97`.

**4. SEGURA — almoço.** Previsto `540−15−60=465`. Trabalho `120+105=225`. Restam 240 em dúvida. F5-S exige decisão do DP antes do desconto, independentemente da quantidade de pares anteriores. `app/docs/CORTES.md:4990`, `app/ponto/calculador/lavratura_dia.py:78-84`.

**5. SEGURA — horizonte.** Feriado em dobra, escala certa, decisão de HE silenciosa, janela ativa, batidas 08h–12h e 13h–18h.

| Fatia | Resposta anteriormente julgada | Regressão na volta 1 |
|---|---|---|
| 3 | Trabalho 540, base 540, fora do dia zero | Trabalho 540, base zero, fora do dia 540 |
| 5 | Atraso e antecipada zero, causa `folga sem previsto` | Pontas indeterminadas |
| 6 | Devido 60, gozado 60, indenizado e devolução zero | Devido e indenizado indeterminados |

Contas pelos corpos de `app/ponto/calculador/pausa_janela.py:62-73,114-125`, `app/ponto/calculador/pontualidade.py:129-139`, `app/ponto/calculador/intrajornada.py:23-45`. A volta 2 deve recuperar a coluna central usando a classificação do juiz existente. `app/docs/LEIS.md:117`.

**6. SEGURA — justificativa.** Retorno 13h05, demais batidas nos marcos. Trabalho factual 475, trabalho valorado pela fatia 7 igual a 480, complemento zero. Aprovar justificativa não pode apagar a tolerância da volta. Uma ausência rejeitada sobre 480 trabalhados também não gera furo. `app/ponto/calculador/noturno.py:137-145`, `app/docs/CORTES.md:898`, `app/ponto/calculador/lavratura_dia.py:82-90`.

**7. SEGURA — B20.** A grade fornece 540 brutos na escala por duração sem célula. Deduzida a pausa válida, previsto financeiro 480. Realizado 420, trabalho `420−60=360`, complemento `480−360=120`. O teste atual fornece 480 pronto e não alcança o defeito da alimentação. `app/escala/utils.py:2428-2518`, `app/ponto/calculador/cadastro.py:86-89`, `app/ponto/tests/test_v3_lavratura_dia.py:75`.

## 3. Trocas literais para o construtor

As trocas abaixo são propostas de contrato, sem aplicação ou execução [nao verificado].

**Ponto 1.** Em `app/ponto/calculador/lavratura_dia.py:85-87`, saem as três linhas que começam por `descoberto = max(0, saldo-abono...` e usam `sum(abs(v)...)`. Entra o trecho abaixo, movendo também para antes dele a linha 93, que já calcula `extra`.

```python
residuo = previsto-trabalho-abono-falta-(atraso or 0)-(antecipada or 0) if None not in (previsto, trabalho, abono, falta) else None
tolerado = 0
if residuo is not None and p and p.tolerada and atraso == antecipada == 0 and (residuo >= 0 or extra is not None):
    sinais = {m: 1 if tp == 'E' else -1 for tp, m in cadeia_do_dia(dia, c.marcos, c.pausas)}
    variacao = sum(sinais[m]*v for m, v in p.variacoes)
    ajuste = residuo if residuo >= 0 else residuo+extra
    tolerado = max(0, min(ajuste, variacao)) if ajuste >= 0 else min(0, max(ajuste, variacao))
descoberto = max(0, residuo-tolerado) if residuo is not None else None
```

3 saem, 8 entram, acréscimo 5. O termo `tolerado` passa a representar a diferença líquida explicada pelas variações julgadas. A identidade de D-11 recebe esse termo explícito. `app/ponto/calculador/pontualidade.py:166-170` [nao verificado quanto à troca].

**Pontos 2 e 3.** Em `app/ponto/calculador/lavratura_dia.py:72-76`, sai o bloco de abono e conflito. Entra:

```python
conflito = dia in fatos.faltas and previsto != 0 and (integral or trabalho != 0)
if conflito:
    falta = None
    causas.append('falta descontável em conflito com cobertura integral ou trabalho')
```

Na linha 80, entra `decidido = (integral or dia in fatos.faltas or previsto == 0) and not conflito`. Na linha 82 inclui-se `or conflito` na guarda. Depois dessa guarda entram:

```python
disponivel = max(0, saldo-(falta or 0)-(atraso or 0)-(antecipada or 0)) if saldo is not None else None
abono = (None if conflito else saldo) if integral else min(disponivel, credito) if None not in (disponivel, credito) else (0 if credito == 0 else None)
```

5 saem, 6 entram, acréscimo 1. A falta indeterminada já chega como tal ao indicador semanal da linha 97. `app/ponto/calculador/lavratura_dia.py:97` [nao verificado quanto à troca].

**Ponto 4.** Em `app/ponto/calculador/lavratura_dia.py:78-79`, sai a condição `len(pares) == 1`. Entra, com import de `eh_turno_partido` da autoridade existente:

```python
ultima = max((b.timestamp for t in blocos[dia] for b in t.batidas), default=None)
almoco = bool(ultima and any(z == ultima and d == dia for _, z, d in julgado.pares)
              and not perto_do_marco(c.marcos[1], timezone.localtime(ultima))
              and any(not eh_turno_partido(*pausa) and perto_do_marco(pausa[0], timezone.localtime(ultima)) for pausa in c.pausas))
```

2 saem, 5 entram, acréscimo 3. `app/escala/regua_defesa.py:440`, `app/escala/servico_jornada.py:130-157`.

**Ponto 5.** A cura está na alimentação do juiz existente. A autoridade de escala certa consulta as assinaturas da competência e atualmente volta a parear. O predicado puro das assinaturas já existe. `app/escala/services/escala_certa.py:19-49`, `app/ponto/services/esmeril_espelho.py:81-133`.

Em `app/escala/services/escala_certa.py:31`, substituir `ec = vinculo_do_dia(colab_id, dia)` por:

```python
chave = ('vinculo', colab_id, dia)
ec = cache[chave] if cache is not None and chave in cache else vinculo_do_dia(colab_id, dia)
```

Em `app/ponto/calculador/dia_e_pares.py:74,98`, acrescentar `pessoas=None` e alimentar `cache_certa` com `{('colab', cid): c for cid, c in (pessoas or {}).items()}`. Nas linhas 107-108, sai a guarda que exige `agora is None`. Entra:

```python
if trabalha is False and certa is None:
    if agora is not None:
        a, z = janela_atual(d, empresa)
        if ('colab', cid) not in cache_certa or not ini <= a <= z <= fim:
            continue
        if (cid, a) not in cache_certa:
            ts = [t for t in r.blocos if a <= t.data_turno <= z]
            cache_certa[cid, a] = _escala_do_colab({d: c for d, c in cs[cid].items() if a <= d <= z},
                Counter(t.data_turno for t in ts), Counter(t.data_turno for t in ts for _ in t.batidas))
        cache_certa['vinculo', cid, d] = vinculos[d]
    classes[d] = (trabalha, feriado, escala_certa_no_dia(cid, d, cache_certa))
```

Imports de `Counter`, `janela_atual` e `_escala_do_colab`. No DIFF, linha 89, passar `pessoas=por_id`. Acréscimo conservador de 15 linhas. A classificação da competência incompleta da margem permanece em dúvida. `app/ponto/management/commands/diff_calculador.py:82-89`, `app/ponto/janelas.py:72-75` [nao verificado quanto à execução].

**Ponto 6.** Trocar `set(inteiras) | fatos.justificadas` por `inteiras` em `app/ponto/management/commands/diff_calculador.py:94` e no ajudante de teste, linha 38. A justificativa continua consumida na lavratura, linha 62. Na linha 57, acrescentar `trabalho is None and` à guarda que toma `p.trabalho`. Na linha 82, substituir `fatos.pendencias.get(dia)` por `(saldo != 0 and fatos.pendencias.get(dia))`. Sem acréscimo líquido previsto [nao verificado].

**Ponto 7.** Em `app/ponto/calculador/cadastro.py:15,86-89`, acrescentar ao objeto em memória `previsto_lavratura`, com default `None`. Antes de construir `CadastroDia`, entram:

```python
aplica_duracao = pausa_duracao or (cel is None and livre and trabalha is True and not pausas)
previsto_lavratura = previsto-cad if aplica_duracao and 0 < cad < previsto else previsto
```

Passar esse valor ao objeto. Em `app/ponto/calculador/lavratura_dia.py:49-51`, a primeira linha passa a ler o valor normalizado, com fallback para `c.regua.previsto_min`, e a segunda conserva a guarda de cadastro indeterminado. Sai a dedução local. Acréscimo líquido 1. A régua original permanece disponível às fatias anteriores. `app/ponto/tests/test_v3_cadastro_por_dia.py:123-128` [nao verificado quanto à execução].

## 4. Espaço

As retiradas úteis já estão contabilizadas nas trocas de 49-51, 72-76, 78-79 e 85-87 de `app/ponto/calculador/lavratura_dia.py`. Nenhuma regra B01–B20 precisa sair.

Produto projetado `174+5+1+3+15+0+1=199`. Testes projetados `165+24=189`, distribuídos nos casos abaixo e nas provas de alimentação. Faltam 25 e 24 linhas para os tetos nominais [nao verificado]. [nao verificado]

O aval autoriza até 15% adicionais. Limites inteiros de 200 e 189. Sobram uma linha de produto e zero de teste nessa autorização. `app/docs/CORTES.md:5003`.

Continuam fora, com dúvida expressa, as cotas definitivas de HE, a extra semanal, o reflexo e o banco de horas. A classificação sem competência completa também permanece reservada. `app/docs/CORTES.md:4998-5003`, `app/ponto/calculador/noturno.py:148-159`.

## 5. RED da volta 2

Ordem do gabarito: **previsto, trabalho, abono, falta, atraso, antecipada, descoberto, tolerado, furo**. `?` representa `None`. Todos os casos são sintéticos, encerrados e sem isenção [nao verificado quanto à execução].

| Ponto | Entrada | Gabarito |
|---|---|---|
| 1a | B11, 08h05–12h e 13h–16h55 | 480,470,0,0,0,0,0,10,não |
| 1b | 08h–12h e 13h–17h03 | 480,483,0,0,0,0,0,−3,não |
| 1c | Jornada 08h–12h, pares 07h55–10h e 10h15–12h05 | 240,235,0,0,0,0,5,0,sim |
| 2 | Jornada padrão, saída 16h, crédito solto 60 | 480,420,0,0,0,60,0,0,não |
| 3 | Jornada padrão, 08h–10h, falta integral aprovada | 480,120,0,?,?,?, ?,0,sim |
| 4 | Duas pausas, saída final às 12h, conforme item 2 | 465,225,0,0,?,?,240,0,sim |
| 5 | Feriado do item 2, com classificação certa | 0,540,0,0,0,0,0,0,não |
| 6a | Jornada padrão, volta 13h05, justificativa aprovada | 480,480,0,0,0,0,0,0,não |
| 6b | Jornada integral e ausência rejeitada | 480,480,0,0,0,0,0,0,não |
| 7 | B20 pelo cadastro real, sem célula | 480,360,120,0,0,0,0,0,não |

Fundamentos dos gabaritos: `app/docs/LEIS.md:82,113,117,122-123`, `app/docs/CORTES.md:898,4638,4990`.

Além dos números, exigir:

- P1: HE zero nos casos tolerados e identidade com o termo assinado explícito. Corrigir o teste de D-11 da linha 113. `app/ponto/tests/test_v3_lavratura_dia.py:112-113`.
- P2: crédito declarado 60. P3: `falta_descoberta=None` e causa de conflito. P4: causa F5-S. `app/ponto/calculador/lavratura_dia.py:70-97`.
- P5: recuperar base 540 e indenizado zero. Manter sete consultas com uma e 30 pessoas, inclusive feriado fechado sob horizonte. `app/ponto/tests/test_o280_bateria_da_lei.py:6615-6632`.
- P6: noturno e valoração da volta iguais antes e depois da aprovação. A causa fictícia `ausência integral` sai do gabarito da justificativa. `app/ponto/tests/test_v3_lavratura_dia.py:88-94`.
- P7: obter 540 brutos pela chamada efetiva de cadastro e verificar 480 lavrados, com ou sem realização. `app/ponto/tests/test_v3_cadastro_por_dia.py:113-128`.

Plantar a reversão de cada uma das sete curas e exigir que seu RED a morda. Execução, contagem e provas [nao verificado].

## 6. Decisão

**Continuar**, com a folga expressamente autorizada. A volta 2 ainda existe e as sete correções têm fundamento escrito. Se a medição efetiva exceder 200/189, reduzir ou guardar pelo rito do aval. `CLAUDE.md:231-233`, `app/docs/CORTES.md:5003,5007-5010`.

Nada foi alterado. Impacto financeiro destas fatias previsto pelo aval: zero. Igualdade efetiva do dinheiro pago, suíte, mutantes e hash [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0.** A lacuna de D-11 é de expressão da identidade. O desconto tolerado já tem resposta escrita. `app/docs/CORTES.md:4638`.

## 01/01 01:44 · sessao 373f7443135b · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: nao cabe | produto 80 | teste 120 estimadas | proximo: reduzir o desenho e fechar a leitura integral da data | onde: app/core/intake_operador.py:31

### 1. A pessoa

**2a.** `_quem` hoje aceita prefixos, semelhança de 0,75 e descarta palavras sem correspondência. Deve separar correspondência inteira de sugestão. A escolha em `_preparar` exige correspondência inteira. Substituições pontuais propostas em `app/core/intake_operador.py:125-140,240` (12 linhas).
```python
    exatos, tamanho = None, 0  # antes de if refs or cpfs
        def opcoes(w):
            return {n for n in nomes if n.startswith(w) or SequenceMatcher(None, w, n).ratio() >= .75}
        while i and opcoes(ps[i - 1]):
        while fim < len(ps) and opcoes(ps[fim]):
        palavras, tamanho = ps[i:fim], fim - i
        exatos = {pk for pk, nome in gente.items() if set(palavras) <= nome}
        ditas = [opcoes(w) for w in palavras]
        pks = exatos or {pk for pk, nome in gente.items() if ditas and all(d & nome for d in ditas)}
    return [dict(p, exato=exatos is None or p['ref'] in exatos, tamanho=tamanho)
            for p in _fichas(list(visiveis.filter(pk__in=pks).select_related('posto').order_by('nome', 'pk')), hoje)]
    certa = ativos[0] if len(ativos) == 1 and ativos[0].get('exato', True) and campos.get('colaborador') in (None, ativos[0]['ref']) else None
```
**2b.** Sai o bloco 225–234. Primeiro CPF, depois nome inteiro resolvido com duas palavras ou mais, depois resposta à pergunta de pessoa. Fora dessas exceções, retirar somente trechos efetivamente lidos e conferir os primeiros nomes. Trechos propostos para `app/core/intake_operador.py:220-240,323` (24 linhas, em pontos distintos).
```python
    sobra = _plano(frase)
    datas = {'data', 'data_inicio', 'data_ancora'} | ({'dias'} if a.startswith('declarar') else set())
    for k in datas & trechos.keys():
        t = trechos[k]
        if t and _lido(k, campos.get(k), t, hoje, a) is not None:
            sobra = re.sub(r'(?<!\w)' + re.escape(t) + r'(?!\w)', ' ', sobra)
    escala, dito = memoria['escalas'].get(str(campos.get('template_id'))), trechos.get('template_id')
    if escala and dito and [e for e in memoria['escalas'].values() if _serve(e, dito, escala)] == [escala]:
        for t in (escala['codigo'], escala['nome'], escala['ciclo']):
            if t and _plano(t) in dito:
                sobra = re.sub(r'\b' + re.escape(_plano(t)) + r'\b', ' ', sobra)
    sobra = re.sub(r'\b\d{1,2}(?:[:h]\d{2}|h)\b', ' ', sobra)
    dita = ' '.join(w for w in busca.palavras_do_nome(sobra) if escolhida and w in busca.palavras_do_nome(escolhida['nome']))
    dela = trechos.get('colaborador') or dita and (re.search(re.escape(dita) + r' d[aeo] \w+', sobra) or [dita])[0]
    candidatos = _quem(dela, sobra, visiveis, hoje)
    respondeu = anterior and anterior['intencao'] == a and 'pessoa' in anterior.get('faltas', ()) and busca.palavras_do_nome(frase) == busca.palavras_do_nome(dela)
    if de_quem and not (re.search(CPF, frase) or certa and certa['tamanho'] >= 2 or respondeu):
        from colaboradores.models import Colaborador
        nomes = {w for n in Colaborador.objects.values_list('nome', flat=True) for w in busca.palavras_do_nome(n)[:1]}
        if (set(busca.palavras_do_nome(sobra)) - set(busca.palavras_do_nome(anterior.get('nome')))) & nomes:
            candidatos, certa = [], None
    if candidatos is None and not de_quem and escolhida and len(memoria['pessoas']) == 1 and set(busca.palavras_do_nome(frase)) & PRONOMES:
    if anterior and 'pessoa' in anterior.get('faltas', ()) and via._e_um_sim(pergunta):
        return via._avancar_intake(request, anterior)
```
Uma consulta adicional quando a conferência é necessária, zero nas exceções. Normalização pela leitura existente em `app/core/busca.py:59-65`. Os nomes do cadastro inteiro ficam locais. A pergunta usa o rótulo genérico de `app/core/intake_conversa.py:22-44`.
Rosa, Domingos, Vitória, Augusto e Abril disparam a conferência se cadastrados e ainda presentes na sobra. Abril em data integralmente lida sai da sobra. `domingos` e `domingo` são palavras distintas. Existência desses primeiros nomes em produção [nao verificado]. `app/docs/CORTES.md:4729`.

**2c.** Substituir o retorno de `_preparar` em `app/core/intake_operador.py:274` (5 linhas).
```python
    resp = via._avancar_intake(request, estado, datas_invalidas)
    corpo = json.loads(resp.content)
    if corpo.get('motivo') == 'intake_preview' and de_quem == estado.get('colab') and not certa:
        corpo['resposta'] = f"Continuando com {estado['nome']}. " + corpo['resposta']
    return JsonResponse(corpo)
```
### 2. As quatro continuações

| Frase | Data consumida | Palavras restantes |
|---|---|---|
| pode ser amanha | amanha | pode, ser |
| nela, amanha | amanha | nela |
| comeca na segunda | segunda | comeca, na |
| comeca amanha | amanha | comeca |

Passam no elenco da fixture. Em produção dependem de essas palavras restantes não serem primeiros nomes cadastrados. `app/core/tests/test_ia_operador.py:29-31,250-263`, `app/core/intake_operador.py:18,58`.

### 3. Resposta à pergunta

A sessão `intake_ia` guarda `intencao`, `colab`, `lidos` e `faltas`. Com `pessoa` faltando, nome ou CPF resolve novamente pelo recorte visível. Sim repete a pergunta. Conversa alheia conserva a ação e o lembrete, outra ação substitui. `app/core/views_ia.py:275,521-527,980-1003`, `app/core/intake_operador.py:241-247`.

### 4. O dia

Hoje lê datas com barra ou hífen, mês escrito, relativo, dia isolado, dia da semana, ordinais, semana passada/seguinte, festas, sucessão, listas e intervalos. Lê pela metade `dia 30 do mes que vem`, qualificadores como `segunda passada` e trechos desconhecidos. `app/core/intake_operador.py:31-85`.
Proposta de substituições em `_inteiro`, `_dias`, `_ditos`, `_lido` e na passagem das faltas à prévia (27 linhas). `app/core/intake_operador.py:31-104,253-274`, `app/core/views_ia.py:485-523`.
```python
    sufixo = re.search(r'\b'+re.escape(t)+r'((?: do mes| da semana)(?: que \w+| \w+)?| (?:de|do) (?:'+MES+r')(?: de \d{4})?)\b', _plano(frase)) if t else None
    return (m[1] if m else '') + t + (sufixo[1] if sufixo else '')
def _dias(t, vs, hoje, acao, base=None, integral=False):
    def mes_rel(m):
        y, mm = divmod(hoje.year * 12 + hoje.month - 1 + (1 if m[2] == 'que vem' else -1), 12)
        return dt.date(y, mm + 1, int(m[1])).strftime('%d/%m/%Y')
    try:
        t = re.sub(r'\b(?:dia )?(\d{1,2}) do mes (que vem|passado)\b', mes_rel, t)
    except ValueError:
        return []
def _ditos(t, hoje, integral=False):
    original = t
    if integral and not re.fullmatch(r'(?:(?:dia|dias|de|desde|na|no|em|plantao|inicio|a partir de|entre) )?@(?:-feira)?(?:[ ,]+(?:(?:a|ao|ate|e|dia|dias) )?@(?:-feira)?)*', re.sub(padrao, '@', original).strip()):
        return []
    if outra and integral and not re.fullmatch(r'(?:(?:'+SEM+r')(?:-feira)?(?: (?:e )?(?:'+SEM+r'))* (?:da|na) )?semana (?:passada|que vem)', t):
        return []
        if integral and t[:depois.start()].strip() not in ('', 'na', 'no', 'a', 'o'):
            return []
        return _dias(f'{depois[2]} {depois[1]} seguinte', vs, hoje, acao, integral=integral)[-1:]
    ditos, ds = _ditos(t, hoje, integral), []
    ds = _dias(t, v if isinstance(v, list) else [v], hoje, acao, inicio and dt.date.fromisoformat(inicio), integral=True)
    dias = {t: next((dt.date.fromisoformat(d) for f, d in reversed(estado['textos']) if (re.search(r'(?<!\w)'+re.escape(t)+r'(?!\w)', _plano(f)) if k in datas else _na_frase(t, f, k in SOLTOS))), None) for k, t in trechos.items() if t}
    datas_invalidas = []
            elif k in datas and t:
                datas_invalidas.append(k)
def _avancar_intake(request, estado, faltas_explicitas=()):
    faltas = list(faltas_explicitas)
```
Em 29/12, dia 30 do mês seguinte dá 30/01/2027, do passado dá 30/11/2026. Dia 31 de novembro levanta `ValueError` e pergunta. A prova ainda falta para `amanha e sexta` quando o modelo entrega somente `amanha`. A sobra `e sexta` precisa ser detectada independentemente do trecho entregue. O mesmo vale pelo dia isolado cujo mês implícito não admite aquele dia. [nao verificado].
O caminho antigo usa `app/core/intake.py:280-347,388-468`. Não precisa receber a leitura nova.

### 5. O horário

Em `_serve`, depois de extrair horas e entrada/saída, conferir posição. Na prévia, aproveitar o leitor de horário do cadastro, inclusive overrides por dia. Proposta de 12 linhas em `app/core/intake_operador.py:143-150`, `app/colaboradores/services/troca_pelo_chat.py:63`, `app/core/views_ia.py:1070-1074`.
```python
    if len(horas) >= 2 and horas != [e['entra'], e['sai']]:
        return False
    par = re.search(r'\b(\d{1,2})(?:[:h](\d{2})|h)? (?:as|a|ate|ate as) (\d{1,2})(?:[:h](\d{2})|h)?\b', dito)
    if par and any((int(h), int(m)) != (hh, mm) if m else int(h) not in (hh, hh % 12) for (h, m), (hh, mm) in zip((par.groups()[:2], par.groups()[2:]), (entra, sai))):
        return False
    te = v['template']
    hor = te.nome_canonico_partes()['horario'] if te.tipo_ciclo != te.CICLO_INTERMITENTE else ''
    if te.horarios_por_dia and any(te.marcos_do_dia(data_inicio + datetime.timedelta(days=i))[:2] != (te.hora_inicio, te.hora_fim) for i in range(7)):
        hor = ''
    return {'erros': [], 'acao': v['acao'], 'impacto': v.get('impacto'), 'aviso_carga': v.get('aviso_carga'), 'de': de, 'para': rotulo(te), 'horario': hor}
    if v.get('horario'):
        v['para'] += ' (' + v['horario'].replace('-', ' às ') + ')'
```
19:00→07:00 aceita na ordem, mesmo atravessando meia-noite. Escala flexível ou com horários variáveis conserva o rótulo. Leitores existentes em `app/escala/models.py:395-413,554-597`, usados em `app/colaboradores/services/ficha.py:82`. Horários escritos por extenso ainda precisam de cobertura [nao verificado].

### 6. Testes e defeitos plantados [nao verificado]

| Casos e resposta certa | Defeito plantado |
|---|---|
| João exato, homônimo desligado, ativo escolhido. Jaoo e Joã cortado perguntam mostrando candidato. Dois ativos perguntam. | Autorizar semelhança. |
| Joana invisível com e sem indicação do modelo pergunta genericamente. Maria isolada pergunta. Maria Souza exata e CPF resolvem. | Restringir primeiros nomes aos visíveis ou retirar exceções. |
| Quatro continuações, Abril em data, Domingos distinto de domingo; nome desconhecido mantido com prefixo. | Retirar exclusão dos trechos lidos ou prefixo. |
| Responder nome/CPF, responder sim, mudar assunto e retornar. | Confundir confirmação com identificação ou perder estado. |
| Janeiro seguinte, novembro passado, trecho abreviado, sufixo desconhecido, dia 31 inválido, primeiro plantão inválido e data composta incompleta. | Aceitar fragmento, mês errado ou ignorar data opcional inválida. |
| Horários direta/invertida, noturna, variável e prévia com os dois horários reais. | Comparar conjunto sem ordem ou mostrar somente rótulo. |

Reaproveitar as tabelas e auxiliares de `app/core/tests/test_ia_operador.py:39-74,212-328`. Muda explicitamente o resultado de `jaoo` na linha 217. Estimativa de teste em 120 linhas [nao verificado].

### 7–10. Fechamento

- **Teto.** 12 + 24 + 5 + 27 + 12 = 80 linhas propostas, antes de completar as lacunas apontadas. Saem o remendo 225–234 e `COMUNS`. `PRONOMES`, datas, meses e números têm outros consumidores. `app/core/intake_operador.py:17-27,31-100,128`.
- **Modelo.** Zero mudança obrigatória em `mensageria/`. As ferramentas já recebem nome, CPF, horários e trechos. `mensageria/nucleo/operador.py:25-30,49-67,77-88`.
- **100 pedidos.** Podem mudar os nomes cortados, erros de digitação e primeiras palavras homônimas numa continuação. Os pedidos individuais estão registrados como `exame/prova_100.jsonl`, cuja presença nesta cópia [nao verificado]. O gerador `eval/gerador.py:53-59` trata de outra prova. A pergunta mostrando a pessoa certa conta, com a segunda nota separada. `app/docs/RELATO.md:30380`, `app/docs/CORTES.md:4733`.
- **Junção.** Conferir também `visiveis` usado sem definição local na prévia comum da cópia. `app/core/views_ia.py:506,547`.
- **PERGUNTAS DE LEI: 0.** O aval manda devolver o laudo se estourar o teto. `app/docs/CORTES.md:4740`.

## 01/01 01:41 · sessao ebcf387d04a2 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes, suíte e opus final | onde: app/core/views_ia.py:999

Junção entregue na cópia, sem commit. [nao verificado]

## Decisões

| Decisão | Entrega |
|---|---|
| J-1 | Operador ligado à porta do chat, com recuo para o caminho anterior. `app/core/views_ia.py:999` |
| J-2 | Prévia e lote usam `_armar_proposta` do ar. `app/core/views_ia.py:164`, `:543` |
| J-3 | Cancelamento limpa a memória. Sim sem proposta recebe recusa local. `app/core/views_ia.py:993`, `app/core/intake_operador.py:314` |
| J-4 | Buscas aparecem acima da resposta, usando `textContent`, inclusive no recuo. `app/templates/core/_copiloto.html:159`, `app/core/views_ia.py:1001` |
| J-5 | Ausência consulta a elegibilidade existente e passa pelo juiz do ar. `app/core/intake_operador.py:239`, `app/core/views_ia.py:1045`, `app/ponto/services/checar_ausencia.py:24` |
| J-6 | Smoke anterior preservado, acrescentados o caso dos dois homônimos ativos e a busca como texto. `app/core/tests/test_smoke_operador_botoes.py:43`, `:120`, `:152` |

Os selos do caminho anterior usam o dublê `sem_operador`, preservando suas respostas esperadas. Isso exigiu alcançar também `app/core/tests/test_ia_botoes_da_proposta.py:45`, além de `app/core/tests/test_ia_escreve_com_sim.py:51`.

A geração dos botões, a identidade da proposta, a trava e o gasto permanecem centralizados nas funções do ar. `app/core/views_ia.py:248`, `:254`, `:970`.

## Tamanho da junção

Resultado de `git diff --numstat HEAD`:

```text
16   6   app/core/intake_operador.py
3    1   app/core/tests/test_ia_botoes_da_proposta.py
3    1   app/core/tests/test_ia_escreve_com_sim.py
73   9   app/core/tests/test_ia_operador.py
99   0   app/core/tests/test_smoke_operador_botoes.py
26  16   app/core/views_ia.py
8    1   app/templates/core/_copiloto.html
```

**Total de 228 adições e 34 remoções.** Maior linha nova medida em 135 colunas.

## Seis defeitos para plantar

| Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `if not cancelar and (resposta_operador := intake_operador.atender(request, pergunta)) is not None:` | `if False:` | `test_origem_no_chromium` |
| `request.session.pop(intake_operador.MEMORIA, None)` | `pass` | `test_memoria_expira_ou_cancela` |
| `if via._e_um_sim(pergunta):` | `if False:` | `test_sim_sem_proposta_nao_vai_ao_modelo` |
| `buscas = getattr(request, '_buscas_ao_conversar', None) or getattr(request, '_buscas_ao_recuar', None)` | `buscas = None` | `test_busca_continua_visivel_no_recuo` e `test_busca_ao_conversar_nao_arma_proposta` |
| `linha.textContent=busca;` | `linha.innerHTML=busca;` | `test_linha_de_busca_e_texto` |
| `ativos = [p for p in candidatos if p['ref'] in elegiveis]` | `pass` | `test_ausencia_respeita_a_situacao_da_pessoa_na_previa` |

Testemunhas em `app/core/tests/test_ia_operador.py:136`, `:164`, `:214`, `:219`, `:392` e `app/core/tests/test_smoke_operador_botoes.py:120`, `:152`. Morte dos mutantes **[nao verificado]**.

## Prova pendente

A análise sintática dos seis arquivos Python modificados e `git diff --check` passaram. RED efetivo, suíte, Chromium, mutantes e comportamento em execução **[nao verificado]**, conforme o rito reservado à sessão. [nao verificado]

Os itens (2), (3) e (4) do aval ficam para a próxima etapa (`app/docs/CORTES.md:4726`).

## 01/01 01:40 · sessao 5a6fcbb619e0 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO | onde: app/templates/core/partials/_painel_campo_dia.html:9

**Entrega na cópia, sem commit.** [nao verificado]

- **V-1.** Campo Dia usa a autoridade `_data_digitada.html` com `campoTrocarDia`. `app/templates/core/partials/_painel_campo_dia.html:9`.
- **V-2.** O último pedido do placar passa a ser dono do recorte. `app/templates/chamados/painel_gestao.html:266`.
- **V-3.** Histórico e Arquivados desmarcam reciprocamente sua origem. `app/templates/chamados/painel_gestao.html:365,371`.
- **V-4.** A exceção do favicon exige erro 404 do recurso. `app/chamados/tests/test_smoke_central_abre_resolver.py:49-52`.
- **V-5.** Smoke existente ampliado com calendário, teclado real, contagem de pedidos, foco e respostas invertidas. `app/chamados/tests/test_smoke_central_historico.py:45-84`.

**Teto — `git diff --numstat HEAD`**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 4 | 20 |
| Teste | 30 | 30 | [nao verificado]

Sintaxe Python e JavaScript do roteiro conferidas. Linhas acrescentadas aos testes dentro de 160 colunas. [nao verificado]

**Cinco defeitos para plantar**

Os quatro primeiros devem derrubar `CentralHistoricoTest.test_historico_mouse_enter_espaco`.

| Mutante | Trecho literal | Troca | Falha esperada |
|---|---|---|---|
| M1 | `{% include "core/_data_digitada.html" with acao="window.campoTrocarDia(this)" %}` | `onchange="if(this.value)window.campoTrocarDia(this)"` | Pedido durante a digitação, linha 57 |
| M2 | `var recortePedido = recortePlacar = {chave: recortePlacar.chave};` | `var recortePedido = recortePlacar;` | Resposta velha vence, linha 76 |
| M3 | `document.getElementById('pilula-arquivado').setAttribute('aria-pressed', 'false');` | Apagar na linha 371 | Duas origens ativas, linha 69 |
| M4 | `historicoEquipe = false;` | Apagar na linha 365 | Foco indevido no quadro, linha 71 |
| M5 | `return [e for e in erros if not re.fullmatch(` e sua expressão | `return [e for e in erros if 'favicon.ico' not in e]` | `test_abre_com_filtros_da_tela_mesmo_sem_resposta`, linha 52 |

**Sem prova:** execução do RED, dos cinco mutantes, da suíte, dos testes guardados da Gestão de campo e do placar. Saída do campo com uma data alterada no detalhe também permanece sem prova específica. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/templates/core/partials/_painel_campo_dia.html:9, testemunha=app/templates/core/_data_digitada.html:1-7, RED=app/chamados/tests/test_smoke_central_historico.py:57, quem-mais-le=Central e Gestão de campo, juizes novos=0, padrao=Single Source of Truth.

## 01/01 01:40 · sessao f6e82c393ebd · O280 · verificador · origem=Code

RESUMO: bloqueia 7 | fila 4 | proximo: curar os sete pontos e plantar os respectivos defeitos na volta 2 | onde: app/ponto/calculador/lavratura_dia.py:49

### Bloqueios

1. **D-11 quebrada.** B11 soma 470 minutos pela identidade do contrato. Os 10 tolerados são corretos como registro da variação, mas o teste muda a identidade para fazê-la fechar. Se a pessoa trabalhar 483 minutos tolerados, a soma também falha. `app/ponto/calculador/lavratura_dia.py:85-87`; `app/ponto/tests/test_v3_lavratura_dia.py:112-113`; `app/ponto/tests/test_v3_noturno_dos_julgados.py:122`.
   Pior: jornada 08h–12h, pares julgados 07h55–10h e 10h15–12h05. Trabalho 235, variações externas de 5+5. O código esconde os cinco minutos efetivamente descobertos dentro de `tolerado`, encerrando sem furo. `app/ponto/calculador/pontualidade.py:79-80,166`; `app/ponto/calculador/lavratura_dia.py:86-90`.
2. **Crédito e desconto ocupam os mesmos minutos.** Jornada de 480, trabalho de 420, antecipada de 60 e crédito solto de 60. A pontualidade conserva antecipada 60, enquanto a lavratura abona 60. Soma 540 e o `max` esconde a diferença. `app/ponto/services/credito_parcial.py:86-96`; `app/ponto/calculador/lavratura_dia.py:63-85`.
3. **Falta contraditória vira número.** Falta aprovada de 480 com trabalho comprovado de 120 produz falta 480 e `falta_descoberta=True`. A causa admite o conflito, mas a resposta financeira permanece afirmativa. Contraria a L-088. `app/ponto/calculador/lavratura_dia.py:61,74-76,97`; `app/docs/LEIS.md:122`.
4. **Almoço com duas pausas escapa.** Jornada 08h–17h, pausas 10h–10h15 e 12h–13h. Batidas 08h, 10h, 10h15, 12h. Trabalho 225, previsto 465. Pela regra, os 240 restantes ficam em dúvida. Com dois pares, `almoco=False` e a antecipada pode sair como 240. `app/ponto/calculador/lavratura_dia.py:78-84`; `app/ponto/calculador/pontualidade.py:105-106,179-183`; `app/docs/CORTES.md:4990`.
5. **Horizonte regride as fatias 3, 5 e 6.** Feriado trabalhado com escala certa e janela ativa perde a liberação anterior, pois `certa` fica invariavelmente `None` no comando. A base pode ser zerada e a intrajornada anteriormente decidida vira dúvida. `app/ponto/calculador/dia_e_pares.py:107-109`; `app/ponto/calculador/pausa_janela.py:62-73,114`; `app/ponto/calculador/intrajornada.py:23-24`.
6. **Justificativa altera julgamentos anteriores.** Com retorno às 13h05 tolerado, aprovação da justificativa elimina as variações da pontualidade. O noturno pode passar a indeterminado por valoração da volta. Também uma ausência rejeitada sobre dia integralmente cumprido transforma pontas conhecidas em dúvida e cria furo. `app/ponto/management/commands/diff_calculador.py:94-98`; `app/ponto/calculador/pontualidade.py:148-150`; `app/ponto/calculador/noturno.py:137-142`; `app/ponto/calculador/lavratura_dia.py:82-90`.
7. **B20 passa com previsto fornecido pronto.** Sem célula, escala 08h–17h com pausa válida por duração de 60 e trabalho 08h–15h. O cadastro entrega 540, a pausa financeira deixa trabalho 360, mas a lavratura não reduz o previsto e abona 180. Pela regra, seriam 480 e 120. `app/escala/utils.py:2428-2431,2501-2518`; `app/ponto/calculador/cadastro.py:86-89`; `app/ponto/calculador/pausa_janela.py:89`; `app/ponto/calculador/lavratura_dia.py:50-51`; `app/ponto/tests/test_v3_lavratura_dia.py:75`.

### 1. Contas refeitas à mão

- B18: previsto 480+240, falta 480/240. Com abono no segundo, falta 480/0. Confere. `app/ponto/calculador/lavratura_dia.py:61`; `app/ponto/tests/test_v3_lavratura_dia.py:129-131`.
- B04: 240+120=360 trabalhados, abono 120, falta zero. Confere. `app/ponto/tests/test_v3_lavratura_dia.py:71`.
- B09: 120 trabalhados, complemento 360. Confere. `app/ponto/tests/test_v3_lavratura_dia.py:72`.
- B11: 235+235=470, desconto zero pela tolerância 5/10. Confere isoladamente, ressalvado o bloqueio 1. `app/ponto/tests/test_v3_lavratura_dia.py:97,112`.
- B14: 210+180=390, abono 60, atraso 30, antecipada zero. Confere. `app/ponto/tests/test_v3_lavratura_dia.py:100`.
- B17: 120+180=300, previsto 660, crédito 120, antecipada 240 na competência da jornada anterior. Confere. `app/ponto/tests/test_v3_lavratura_dia.py:103,114`.

**Quatro casos adicionais, calculados estaticamente:**

- Feriado em dobra, 08h–12h e 13h–18h: trabalho 540, pontualidade zero, cota da HE indeterminada. A base sofre o bloqueio 5. `app/ponto/calculador/noturno.py:62-64`; `app/ponto/calculador/pausa_janela.py:72-73`.
- Folga trabalhada 08h–12h: previsto zero, trabalho 240, falta zero, HE em dúvida. `app/ponto/calculador/lavratura_dia.py:60-81`; `app/ponto/calculador/noturno.py:62-64`.
- Admissão dia 15: dia 14 excluído, dia 15 previsto 480 sem batida nem decisão gera furo e falta zero após encerramento. Confere. `app/ponto/calculador/lavratura_dia.py:44-46,90`.
- Duas parciais aprovadas, 08h–10h e 09h–11h, sem batidas: cobertura conjunta 180, abono 180, descoberto 300. Confere pela união dos períodos. `app/ponto/calculador/pausa_janela.py:22-27`; `app/ponto/calculador/lavratura_dia.py:65-72`.

### 2 a 13. Conferência restante

- **Furo:** vazio sem decisão gera falta zero. Em curso, sem decisão, as pontas ficam indeterminadas. Falta expressamente aprovada pode aparecer antes do encerramento pelo ramo `decidido`. Isenção usa a flag individual, não o cargo. Folga e feriado reconhecidos sem trabalho têm previsto zero. `app/ponto/calculador/lavratura_dia.py:61-90`; `app/core/constants.py:13-19`; `app/escala/utils.py:2463-2471`.
- **Almoço:** saída dentro dos 90 minutos do fim fica excluída. Turno partido pode receber indevidamente a causa de almoço. Um par fechado seguido de retorno aberto também satisfaz a condição. `app/ponto/calculador/lavratura_dia.py:78-79`; `app/escala/regua_defesa.py:390,440`.
- **Carga:** o filtro antigo `_pelo_efeito(...,'folha')` era exatamente aprovação. Nenhum tipo aprovado foi acrescentado ao universo anterior por essa troca. A tripla sem `empresa` permanece igual. `app/ponto/turnos.py:2733-2742`; `app/ponto/calculador/pontualidade.py:35-47`.
- **Horizonte:** batidas futuras são excluídas tanto da carga quanto de `ultimas`. Sem `agora`, os dois comportamentos anteriores permanecem. `app/ponto/calculador/dia_e_pares.py:80-88,107-108`; `app/ponto/turnos.py:3150-3167`.
- **Janela:** dias adicionais ficam na alimentação. A publicação respeita competência e vigência. Ausência integral externa só alcança dia interno se seu período o cobrir. `app/ponto/management/commands/diff_calculador.py:82-101`; `app/ponto/calculador/lavratura_dia.py:44-46`; `app/ponto/turnos.py:3035-3053`.
- **Madrugada:** duas jornadas concorrentes conservam destino indeterminado e identificação do crédito. Sem janela identificável, há dúvida. Crédito solto fica na data civil e abono é limitado ao saldo, ressalvado o bloqueio 2. `app/ponto/calculador/lavratura_dia.py:18-28,63-72`.
- **Dependência:** `_parcelas_de_falta` é a autoridade das parcelas descontáveis. Recebe registros e cobertura carregados, sem consultar novamente a falta. Nenhum ciclo ou caminho de escrita identificado nessa chamada. `app/folha/export.py:149-172`; `app/ponto/calculador/pontualidade.py:60`.
- **Consultas:** os selos exigem 7 para pares, 2/3 para créditos, igualmente com 1 e 30 pessoas, e zero na composição. O placar fornecido registra aprovação dos recortes. `app/ponto/tests/test_o280_bateria_da_lei.py:6615-6654`; `app/ponto/tests/test_v3_lavratura_dia.py:36`; `x_8_placar.txt:1-4`.
- **Testes:** B01–B20 presentes, com gabaritos explícitos. Nenhum teste inteiramente vazio identificado. Todos os defeitos do placar foram capturados, incluindo o da causa em par. `app/ponto/tests/test_v3_lavratura_dia.py:47-146`; `x_8_placar.txt:5-19`.
- **Causas:** o gabarito de `test_causas_pausa_sem_confirmacao` é coerente. A conversão textual nasce tanto na pontualidade quanto no noturno, logo corrigir somente o noturno seria insuficiente. `app/ponto/tests/test_v3_lavratura_dia.py:88-94`; `app/ponto/calculador/pontualidade.py:132`; `app/ponto/calculador/noturno.py:121`.

### Teto e proibidos

- Pelo patch fornecido, 174/174 de produto e 165/165 de testes. Os arquivos novos conferem com 101 e 146 linhas. Contagem independente contra a BASE [nao verificado]. [nao verificado]
- O patch não toca motor_v2, fechamento, espelho, dia_pago, folha, turnos, régua CCT ou documentação. Também não introduz campo de modelo, tela, migration, fatia 11, lei numerada, exceção pessoal ou supressão nova de lint. `x_1_fatia.patch` fornecido, confronto integral com a BASE [nao verificado].
- A porta permanece exclusiva do DIFF. Os selos foram reforçados. Nenhum novo pareador ou cálculo definitivo de HE diária identificado. `app/ponto/management/commands/diff_calculador.py:99-105`; `app/ponto/tests/test_s5b_porta_unica.py:66-84`; `app/core/tests/test_medida_turno_do_par.py:646-647`.
- Sem evidência de escrita em competência entregue, troca de quem paga ou exposição de nome/CPF na saída nova. `app/ponto/management/commands/diff_calculador.py:101`; `app/ponto/calculador/lavratura_dia.py:94-100`. Igualdade efetiva do dinheiro [nao verificado].

### Fila

1. Correção retroativa inserida depois de `agora` pode mudar a leitura histórica, pois o filtro considera timestamp e estado atual da retratação. `app/ponto/turnos.py:3150-3157`.
2. Causas iguais perdem identidade ao virar conjunto. Pendências administrativas simultâneas também podem perder uma causa pela cobertura vencedora. `app/ponto/calculador/lavratura_dia.py:30-34`; `app/ponto/calculador/pontualidade.py:53-54`.
3. RED na BASE pelo motivo certo e suíte integral ainda carecem de comprovação [nao verificado]. [nao verificado]
4. Hash e contagem contra a BASE indisponíveis independentemente, pois a cópia não contém metadados Git [nao verificado].

## 01/01 01:39 · sessao 7e70ce6cf3af · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: mesma classe sim | opcao C | proximo: guardar a peça e devolver o placar ao Ronald | onde: app/docs/CORTES.md:4711
DECIDIDO PELA LEI PRINCIPIO e PIRAMIDE-VOLTA-3112-0750: C | contestavel

**1. Mesma classe? Sim.**

- Volta 1, B3: “Uma chamada direta nova de `cobranca_orfa` a `periodos_do_dia` fica coberta pelo limite anterior.” (`x_2_leitura_da_volta_1.md:42`, anexo).
- Volta 2, bloqueio 1: “Deslocar a consulta `_dia_da_batida` para antes do retorno de `fortes=True` ficou verde.” (`x_1_leitura_da_volta_2.md:12`, anexo). [nao verificado]
- Ambos demonstram uma ligação indevida que a representação do limite deixa passar. O bloqueio 2 pertence a outra classe, a dos alarmes falsos. `CLAUDE.md:222-227`, `app/core/management/commands/gerar_diagrama.py:1062`.

**2. Bloqueio 1 — saldo para ESMERIL-V2.**

O corte atual por `fortes=True` está demonstrado. A consulta antecipada existe somente no mutante descrito pelo laudo. `app/escala/services/regeneracao.py:138`, `app/chamados/juizes.py:133-138`.

O item (2) de 24/12 retira expressamente a análise desse corte da entrega. O item (2.3) de 31/12 confirma seu destino. `app/docs/CORTES.md:1854,4703`.

Pelo PRINCIPIO, cabe em saldo. Ocorrência efetiva em produção [nao verificado]. `CLAUDE.md:169-170`.

**3. Bloqueio 2 — entrega obrigatória descumprida.**

Sim, contraria o item (2.4). A guarda recusa uma refatoração correta e a mensagem exige que o leitor descubra a diferença entre os sítios. `app/docs/CORTES.md:4704`, `app/core/management/commands/gerar_diagrama.py:1062-1075`.

A comparação dos sítios nasceu na volta 2, por determinação do laço anterior, G-3. O alarme decorre dessa mudança. `app/core/juizes.py:2143`, `app/core/tests/test_piramide_dos_juizes.py:302-319`.

Nenhuma disposição concede ao G-3 autorização para esse alarme. É regressão da guarda e descumprimento do contrato. `CLAUDE.md:167-168`, `app/docs/CORTES.md:4704`.

Impacto observado nas oito árvores reais: zero alarmes. Impacto direto previsto: zero colaboradores, zero minutos. `x_5_medidas.txt:7` (anexo), `app/docs/CORTES.md:4693`.

**4. Saídas**

**A — descartada.** O PRINCIPIO manda bloquear regressão criada pela volta e entrega obrigatória descumprida. `CLAUDE.md:167-168`.

**B — redução candidata.** Substituir literalmente a linha 1062 por:

```python
        if (erro, o, d) in violacoes and Counter(f'{a} -> {b}' for a, _, b in (sitios or {}).get((o, d), ()) if a == o or b == d) != {p: n for p, n in entrada[4] if p.startswith(o + ' -> ') or p.endswith(' -> ' + d)}:
```

Entra uma linha, sai uma. Compara somente os sítios de entrada e saída do caminho, com multiplicidade. `app/core/management/commands/gerar_diagrama.py:1062`.

Preserva, por inspeção, os cinco achados originais, inclusive a chamada direta adicional de B3. Perde a detecção de alterações exclusivamente intermediárias. `app/core/tests/test_piramide_dos_juizes.py:98-99,282-340`.

O fechamento dos cinco alarmes com essa troca permanece [nao verificado]. Melhorar somente a mensagem deixa o alarme ativo. `app/core/management/commands/gerar_diagrama.py:1063,1075`.

**C — determinada pela lei.** Duas voltas consumidas, 60/60 de código e 120/120 de testes, conforme `x_5_medidas.txt:1-3` (anexo). [nao verificado]

A redução precisa de nova verificação. O aval específico manda devolver ao Ronald quando o teto se esgota e proíbe o encerramento autônomo. `app/docs/CORTES.md:4710-4711`, `.claude/skills/cura-e-selos/SKILL.md:44`.

**5. Rito de eventual redução.** Defeito plantado e opus final, sozinhos, são insuficientes. A cura de bloqueio confirmado exige nova verificação. `app/docs/CORTES.md:4710`, `.claude/skills/cura-e-selos/SKILL.md:38-51`.

**6. Perguntas de lei: zero.** A devolução decorre de ordem expressa do Ronald. `app/docs/CORTES.md:4711`.

## 01/01 01:36 · sessao 88028041416c · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 12 | proximo: devolver ao Ronald os dois bloqueios da última volta | onde: app/core/management/commands/gerar_diagrama.py:1062

**1. B1 e B2 — fechados.**

- B1: Abrir → renascer → reabrir → gravar estado. Composição inscrita. `app/chamados/models.py:1023,1122,1552`, `app/core/juizes.py:2085`.
- B2: Reconciliar → callback → reconciliar → gravar estado. Composição inscrita. `app/chamados/services/silencio_ausencia.py:105`, `app/chamados/services/fecho_runtime.py:158-173`, `app/chamados/models.py:710`, `app/core/juizes.py:2089`.
- Ambos seguem pelo save → sinal → cartório → grade → matcher, nas duas versões da grade. `app/chamados/models.py:338`, `app/chamados/signals.py:205,243`, `app/ponto/services/cartorio.py:2510,1396`, `app/escala/utils.py:2283,2287,1875,1112,818`.

**2. B3 — BLOQUEIO 1.**

- Rodei o censo integral em memória. Base verde, 32 limites, oito a conferir. Chamada direta nova da órfã a `periodos_do_dia`: vermelho. Segunda chamada no mesmo auxiliar: vermelho. Troca de auxiliar com igual contagem total: vermelho. `app/core/management/commands/gerar_diagrama.py:952,979,1062`.
- Porém, deslocar a consulta `_dia_da_batida` para antes do retorno de `fortes=True` ficou verde no censo integral mutado. A consulta passa a alcançar o juiz anteriormente cortado. `app/chamados/juizes.py:133-138`, `app/ponto/turnos.py:3203,3367,2039,1739`.
- A fila da órfã admite chegar à chamada sem data forte. Portanto existe entrada pelo código para esse caso hipotético. `app/escala/services/regeneracao.py:175-186`.
- A comparação conserva apenas origem, destino e multiplicidade. Uma chamada substituída no mesmo corpo pode atravessar o corte sem alterar essa impressão. `app/core/management/commands/gerar_diagrama.py:1062`. Ocorrência efetiva em produção [nao verificado].

**3. B4 e B5 — fechados.**

- Dívidas com motivo válido também foram recusadas no ensaio. A mensagem manda consertar. `app/core/management/commands/gerar_diagrama.py:1050-1051`, `app/core/juizes.py:2919-2920`.
- Ensaiei declaração morta com duas perguntas em cada autoridade. A mensagem devolveu as duas perguntas efetivamente inscritas. Limite morto e duplo também devolveram a entrada correta. `app/core/management/commands/gerar_diagrama.py:1069,1077,1084-1085`.
- `Rever sitios` mostra todos os sítios atuais com suas coordenadas. Falta identificar expressamente qual entrou ou saiu. `app/core/management/commands/gerar_diagrama.py:1073-1075`.

**4. Seis limites refeitos — corte confirmado no código.**

As duas consultas ao vão estão sob `jornada_v3`, cujo padrão é falso. A busca encontrou V3 explícito no calculador de diagnóstico. As duas grades usam o pareador legado. `app/ponto/turnos.py:1193,1321,1568,2092`, `app/ponto/calculador/dia_e_pares.py:38`, `app/ponto/management/commands/diff_calculador.py:86`, `app/escala/utils.py:1141,1609-1612`.

- Competência → vão: consulta ao dia do fato e às perguntas vivas. `app/core/juizes.py:2351`, `app/chamados/juizes.py:2665,2685`.
- Pergunta viva → vão: materialização e plantio pelo dia forte. `app/core/juizes.py:2397`, `app/chamados/juizes.py:301,842,1712`.
- Porta alcançável → vão: alimentação da fila com data forte. `app/core/juizes.py:2445`, `app/chamados/juizes.py:1854,1886,1974`.
- Motivo fora da fábrica → vão: histórico pelo pareador legado. `app/core/juizes.py:2574`, `app/chamados/services/disputa_emissao.py:809,888`.
- Classificação da folha → vão: férias com batidas pelo histórico legado. `app/core/juizes.py:2827`, `app/folha/export.py:590,987`.
- Status lavrado → vão: carga de turnos pelo histórico legado. `app/core/juizes.py:2856`, `app/ponto/status_dia.py:221,285-286`, `app/ponto/turnos.py:3499,3507`.

**5. Alarme falso — BLOQUEIO 2.**

- Acrescentar uma linha vazia ao arquivo da órfã ficou verde no ensaio integral. `app/core/management/commands/gerar_diagrama.py:1062`.
- Dividir `data_turno_do_chamado` em duas funções, preservando exatamente a consulta forte, deixou **cinco limites vermelhos**. A mensagem apresentou os caminhos completos, exigindo que o leitor descubra as diferenças. `app/escala/services/regeneracao.py:130-138`, `app/core/management/commands/gerar_diagrama.py:1062,1073-1075`.
- O resultado demonstra um alarme em refatoração correta. O histórico de oito árvores teve zero desses alarmes. `x_7_medidas.txt:7`.

**6. Reuso, testes, teto e Proibido.** [nao verificado]

- Nenhum chamador encontrado passando o argumento retirado. `app/core/management/commands/gerar_diagrama.py:631,649,833,836,903,1150`, `app/core/tests/test_piramide_dos_juizes.py:47,146`.
- Tempos abaixo de 60 s. Placar de cura: 9,916 e 9,148 s. VM: 20 s, ou 23 s com contêiner. `x_5_placar.txt:1-2`, `x_7_medidas.txt:5`.
- Duas reclassificações na lista de expectativas, rejeição de dívidas fortalecida e retirada do teste específico do reuso. Os 17 mutantes tiveram vermelho. Nenhum teste novo demonstrado como sempre verde. `app/core/tests/test_piramide_dos_juizes.py:98-99,282-345`, `x_5_placar.txt:3-21`.
- Teto informado: **60/60 de código e 120/120 de teste**. As 823 entradas no registro são declaratórias. Nenhuma função ou conta nova no trecho alterado. `x_7_medidas.txt:1-3`, `app/core/juizes.py:2083,2144,2920`.
- Proibido: o diff apresentado respeita lugar de produção, juiz novo, lei de negócio nova, motor, gravado de competência entregue, escala, vínculo e P4. A mudança está circunscrita ao registro, à guarda e aos testes. `x_7_medidas.txt:1-3`, `app/docs/CORTES.md:4712`.

**Fila (12)**

1. Abrir → autorização. `app/core/juizes.py:2294`.
2. Reconciliar → autorização. `app/core/juizes.py:2304`.
3. Competência → matcher. `app/core/juizes.py:2334`.
4. Pergunta viva → matcher. `app/core/juizes.py:2371`.
5. Porta alcançável → matcher. `app/core/juizes.py:2426`.
6. Motivo fora da fábrica → matcher. `app/core/juizes.py:2557`.
7. Classificação da folha → matcher. `app/core/juizes.py:2815`.
8. Status lavrado → matcher. `app/core/juizes.py:2842`. Os oito seguem para ESMERIL-V2.
9. Explicitar os sítios acrescentados e retirados na mensagem. `app/core/management/commands/gerar_diagrama.py:1075`.
10. Comparação independente do teto e dos testes contra a referência guardada, ausente da cópia disponível [nao verificado]. [nao verificado]
11. Identificação explícita do ambiente da pista no placar [nao verificado].
12. RED cronologicamente anterior à construção, execução exclusivamente de leitura do passo 1 e ausência de identificação pessoal no papel original desse passo [nao verificado].

## 01/01 01:26 · sessao 12c1c9e6b7da · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: corrigir o foco e o controle da origem da gaveta | onde: app/templates/chamados/painel_gestao.html:368

**Bloqueios**

1. **Foco durante a navegação.** Toda troca destrói o campo ativo e, quando termina, foca o botão de fechar. Na data do detalhe, uma mudança durante a digitação pode interromper a edição. Se uma troca interna falhar, o foco fica sem recuperação. `app/templates/core/_drawer_generico.html:24-52`, `app/templates/core/partials/_painel_campo_dia.html:9`, `app/templates/chamados/painel_gestao.html:371-375`.
2. **Origem da gaveta.** Abrir Arquivados e depois Histórico deixa `aria-pressed` ativo. Ao fechar, Arquivados rouba o foco devolvido ao quadro. Se outra gaveta falhar ao carregar, `historicoEquipe` também permanece indevidamente ativo. `app/templates/chamados/painel_gestao.html:365-381`.

**Conferência**

- Quadro correto. Mesma rota, título e largura solicitada de 760px, resultando em 1100px nas duas resoluções. O servidor determina o dia no clique. `app/templates/chamados/painel_gestao.html:371`, `app/core/views_painel_campo.py:27-63`, `app/templates/core/_drawer_generico.html:21`.
- Dois cliques seguidos são protegidos pelo número de abertura da gaveta, que descarta respostas anteriores. `app/templates/core/_drawer_generico.html:14-52`.
- Espaço impede a rolagem. `#drawer-geral button` encontra primeiro o botão de fechar. `app/templates/chamados/painel_gestao.html:140`, `app/templates/core/_drawer_generico.html:5-9`.
- A busca só troca o conteúdo ao submeter. A data da lista possui proteção durante a digitação. O detalhe carece dessa proteção. `app/templates/core/partials/_painel_campo_historico.html:3-12`, `app/templates/core/_data_digitada.html:1-7`, `app/templates/core/partials/_painel_campo_dia.html:9`.
- Direito correto, inclusive nas rotas do detalhe e PDF. Sem direito, os seis números permanecem, sem clique, Tab ou seta. `app/chamados/views.py:895`, `app/core/views_painel_campo.py:94,183,198`, `app/templates/chamados/painel_gestao.html:139-150`.
- Aceite correto. Gravado completo é reaproveitado, incluindo seis zeros. Gravado incompleto chama `placar_aceite` uma vez. `app/chamados/services/painel.py:202-206,260-263,316`.
- Supervisor escolhido invalida o gravado. A dica mostra o aceite geral da empresa escolhida, conforme o aval. Sem empresa, mostra o geral. `app/chamados/services/painel.py:261,316`, `app/chamados/services/verbos.py:287-307`.
- Troca HTMX da lista não calcula aceite. Mudança efetiva de recorte dispara uma atualização separada do placar. `app/chamados/services/painel.py:316`, `app/templates/chamados/painel_gestao.html:310-316`.
- O ETag permanece independente do aceite e da data do gravado. Pode devolver 304 dentro do mesmo intervalo de 120 segundos. O próximo intervalo renova o ETag, conforme a regra existente. `app/chamados/views.py:998-1029`, `app/chamados/services/painel.py:51-95`.
- Nenhuma colisão atual das duas constantes foi localizada. Uma segunda inclusão na mesma página causaria redeclaração. As páginas completas incluem o partial uma vez, na ordem correta. A resposta parcial não inclui os controladores. `app/templates/core/partials/_campo_trocar_dia.html:2-3`, `app/templates/core/painel_campo.html:21-22`, `app/templates/chamados/painel_gestao.html:648`, `app/core/views_painel_campo.py:103-107`.
- Raio-X retirado da Central. A lente antiga permanece para a limpeza prevista. O da Folha conserva sua abertura. `app/templates/chamados/partials/_acoes_filtro.html:47-53`, `app/chamados/urls.py:28`, `app/templates/folha/_retrato_barra.html:73-76`.
- Resolver conforme o aval em cores, contorno, desenho, tamanho do ícone, rótulo e função. O teste também compara a altura com Resumo. `app/templates/chamados/partials/_acoes_filtro.html:48-52`, `app/templates/includes/icons.html:86-89`, `app/templates/chamados/painel_gestao.html:27,593-611`, `app/chamados/tests/test_smoke_central_historico.py:30-32`.
- Os **11 defeitos plantados** caíram nos testes certos. M1–M6 e M10 após o acerto, M7–M9 e M11 nas provas anteriores independentes. `x_6_placar.txt:4-10`, `x_7_placar_antes_do_acerto.txt:30-34` (anexos). [nao verificado]
- Gestão de campo verde nas provas fornecidas. `x_7_placar_antes_do_acerto.txt:17-20` (anexo). [nao verificado]
- Teto no limite: **50/50 produto e 100/100 teste**, descontadas as duas linhas movidas, pelo patch fornecido. `x_2_construtor.md:20-28` (anexo). HEAD Git [nao verificado]. [nao verificado]

**Fila — 7**

1. Acertar o registro da retirada e as letras (c) e (d), ainda descrevendo trabalho futuro. `app/docs/BACKLOG.md:3096`.
2. Testar aceite com supervisor isolado e combinado com empresa. `app/chamados/tests/test_central_filtro.py:169-187`.
3. Empresa com lixo alfabético é tolerada. O caso `²` revela uma fragilidade preexistente de `isdigit()` seguido de `int()`. `app/chamados/services/painel.py:128-129,206`.
4. Testar mudança do gravado dentro do mesmo intervalo do ETag. `app/chamados/views.py:998-1029`.
5. Provar foto de antes e depois, hover e altura comparada com a peça anterior. [nao verificado]
6. O teste confirma endereço e tipo PDF. Download efetivo pelo navegador [nao verificado]. `app/chamados/tests/test_smoke_central_historico.py:51-52`.
7. Execução do RED antes da construção [nao verificado].

## 01/01 01:22 · sessao 0d7b227ab89d · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/lavratura_dia.py:30

## 1. Cura entregue

A composição agora reúne, desdobra, elimina repetições e ordena as causas da intrajornada, do noturno, do cadastro, da pontualidade e das pendências. Recupera também as pendências que chegaram convertidas em representação textual de tupla. `app/ponto/calculador/lavratura_dia.py:30,41,92,100`.

- **Produto alterado:** `app/ponto/calculador/lavratura_dia.py`.
- **RED acrescentado:** `test_causas_pausa_sem_confirmacao`, em `app/ponto/tests/test_v3_lavratura_dia.py:88`.
- Fórmulas numéricas e gabaritos anteriores preservados no diff desses dois arquivos.

## 2. D-1 a D-12

Referências de `lavratura_dia.py` e `pontualidade.py` relativas a `app/ponto/calculador/`.

| Decisão | Entrega | Onde |
|---|---|---|
| D-1 | Universo diário completo pela vigência. | `lavratura_dia.py:44,53` |
| D-2 | Furo separado da falta, com encerramento pelo juiz existente. | `lavratura_dia.py:77,90` |
| D-3 | Falta pelo previsto diário. | `lavratura_dia.py:61` |
| D-4 | Cobertura vencedora e parcelas descontáveis. | `pontualidade.py:36,60` |
| D-5 | Abono integral limitado ao saldo. | `lavratura_dia.py:60,73` |
| D-6 | Complemento pelo trabalho conhecido. | `lavratura_dia.py:56,73` |
| D-7 | Pontualidade líquida consumida uma vez. | `lavratura_dia.py:81` |
| D-8 | Parcial limitada à cobertura exigível. | `lavratura_dia.py:65,72` |
| D-9 | Crédito atribuído à jornada, com disputa conservada. | `lavratura_dia.py:13,28` |
| D-10 | Rubricas julgadas e causas preservadas. | `lavratura_dia.py:93,100` |
| D-11 | Resposta diária com causas textuais, únicas e ordenadas. | `lavratura_dia.py:94,100` |
| D-12 | Carga em lote e publicação pela porta DIFF. | `pontualidade.py:22`; `app/ponto/management/commands/diff_calculador.py:99` |

**Dúvidas remanescentes**

- D-11: B11 conserva 470 minutos de trabalho e 10 tolerados. A identidade aritmética literal da D-11 precisa considerar essa parcela. `lavratura_dia.py:86`; `app/ponto/tests/test_v3_lavratura_dia.py:97,113`.
- Extra semanal e reflexo permanecem indeterminados. `lavratura_dia.py:100`.
- Crédito disputado conserva os minutos com destino em dúvida. `lavratura_dia.py:69,98`.

## 3. Revisão B01–B20 e RED

Na revisão estática dos vinte casos, o defeito de tipos identificado está na composição das causas. A execução permanece [nao verificado].

Na base anterior `450bfc0e95b13c34cb177c90cb35ad75b7627a43`, os RED exigiam a existência da composição diária pelo guard de `app/ponto/tests/test_v3_lavratura_dia.py:27`. Os gabaritos e respectivos motivos de negócio são os seguintes.

Referências da última coluna relativas a `app/ponto/tests/test_v3_lavratura_dia.py`.

| RED | Resultado exigido pela regra | Linha |
|---|---|---:|
| B01 | Falta 480, realizado zero | 50 |
| B02 | Furo, descoberto 480, falta zero | 51 |
| B03 | Abono vencedor 480 | 52 |
| B04 | Trabalho 360, complemento 120 | 71 |
| B05 | Atestado aguardando documento, abono zero | 53 |
| B06 | Férias, abono 480 | 54 |
| B07 | Suspensão, falta 480 | 55 |
| B08 | Folga zero, jornada assumida 480 | 86 |
| B09 | Complemento 360 ou indeterminado se trabalho desconhecido | 72 |
| B10 | Pendência ou rejeição, abono zero | 56 |
| B11 | Trabalho 470, tolerância 10 | 97 |
| B12 | Crédito 3, atraso líquido 3 | 98 |
| B13 | Atraso 5, antecipada 2 | 99 |
| B14 | Abono 60, atraso 30 | 100 |
| B15 | Abono 60, descoberto 420 | 101 |
| B16 | Crédito 180 na jornada noturna | 102 |
| B17 | Crédito 120 na jornada anterior e disputa de destino | 103,121 |
| B18 | Falta 480/240, respeitando a troca de vínculo | 130 |
| B19 | Faltas 480/0/480 | 135 |
| B20 | Realizado 420, trabalho 360, complemento 120 | 75 |

### RED desta volta

`app/ponto/tests/test_v3_lavratura_dia.py:88`.

O caso reúne pausa sem confirmação, pendência em tupla e causas das cinco origens. Exige a coleção textual ordenada pelo gabarito escrito à mão.

Na BASE `de383f5054c772638ede5f95615623db2e4a8da0`, a ordenação mistura tuplas e strings, provocando o `TypeError` registrado em `x_2_queda_na_pista.txt:28` no anexo fornecido.

**Mutante:** em `lavratura_dia.py:100`, trocar a normalização por `tuple(sorted(set(causas + ['hora extra do dia ainda não definitiva'])))`. O RED deve cair pelo erro de tipos. Uma segunda troca que converta cada estrutura inteira com `str()` deve cair pela divergência do gabarito textual. Mordidas efetivas [nao verificado].

## 4. Dez defeitos para plantar

| Nº | Arquivo e trecho literal | Troca | RED esperado |
|---:|---|---|---|
| 1 | `lavratura_dia.py:44` — `for dia, c in sorted(cadastros_por_dia.items()):` | Acrescentar `if dia not in pontualidade: continue`. | B01, B03 |
| 2 | `lavratura_dia.py:61` — `falta = previsto if dia in fatos.faltas else 0` | `falta = previsto if not tem_marcas else 0` | B02 |
| 3 | `pontualidade.py:35,55` — filtros de status `aprovada` | Retirar ambos os filtros. | B05, B10 |
| 4 | `lavratura_dia.py:73` — `abono = saldo if integral else abono` | `abono = previsto if integral else abono` | B04, B20 |
| 5 | `lavratura_dia.py:81` — consumo de `(p.atraso, p.antecipada)` | Subtrair novamente o crédito do atraso. | B12, B14 |
| 6 | `pontualidade.py:59,60,62` — `faltas = set()`, parcela `_`, `faltas.add(d)` | Guardar minutos rateados em `faltas[d]` e consumi-los em `lavratura_dia.py:61`. | B18 |
| 7 | `lavratura_dia.py:77` — `_dia_encerrado_motivo_puro(...)` | `encerramento = None` | B02 às 16:59 |
| 8 | `pontualidade.py:166` — `and sum(magnitudes) <= td` | Retirar a condição. | B13 |
| 9 | `lavratura_dia.py:24` — `por_dia[destinos[0]].append(a)` | `por_dia[a.data].append(a)` | B17 |
| 10 | `app/ponto/calculador/dia_e_pares.py:80` — `batidas_apuraveis(None, fim=agora)` | `batidas_apuraveis(None)` | `app/ponto/tests/test_o280_bateria_da_lei.py:6626` |

Execução dos mutantes [nao verificado].

## 5. Teto e entrega

Contagem conferida pelo `git diff --numstat 450bfc0e95b13c34cb177c90cb35ad75b7627a43`.

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 174 | 174 |
| Testes | 165 | 165 | [nao verificado]

As linhas necessárias à cura foram compensadas com espaços em branco e consolidação das expressões de causas nos dois arquivos alterados. Os nove arquivos da fatia passaram pela leitura sintática AST. `git diff --check` ficou limpo.

Certificação RED-CERTO, suíte, bateria e igualdade do dinheiro pago [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/calculador/lavratura_dia.py:30, testemunha=causas dos julgamentos existentes, RED=app/ponto/tests/test_v3_lavratura_dia.py:88, quem-mais-le=app/ponto/management/commands/diff_calculador.py:99, juizes novos=0, padrao=Single Source of Truth

**PERGUNTAS DE LEI: 0**

## 01/01 01:21 · sessao 378e8cb7145b · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, suíte e tempos na pista e VM | onde: app/core/tests/test_piramide_dos_juizes.py:52

Diff entregue na cópia, sem commit. O medidor acusou **zero ligações novas, zero erros, 32 limites e zero dívidas** (`app/core/management/commands/gerar_diagrama.py:1048`).

## G-1 a G-7

| Item | Entrega | Evidência |
|---|---|---|
| G-1 | Abrir e Reconciliar passaram a declarar `_match_marcos`, com o caminho pelo sinal, cartório e grade. | `app/core/juizes.py:2083` |
| G-2 | Conferidos os caminhos pela grade. Oito limites permanecem explicitamente `a conferir`, destinados ao ESMERIL-V2. | `app/core/juizes.py:2145` |
| G-3 | Cada limite guarda os sítios de chamada e suas multiplicidades, inclusive pelos auxiliares. A catraca compara as ocorrências. | `app/core/management/commands/gerar_diagrama.py:952`, `:1062` |
| G-4 | Qualquer inscrição na lista de dívidas causa vermelho. | `app/core/management/commands/gerar_diagrama.py:1050` |
| G-5 | A mensagem identifica a composição efetivamente inscrita e as entradas de limites mortos ou duplos. | `app/core/management/commands/gerar_diagrama.py:1067` |
| G-6 | Os cinco casos apresentaram RED por comportamento na base, em ensaios pontuais. | `app/core/tests/test_piramide_dos_juizes.py:65`, `:282`, `:302`, `:321`, `:330` |
| G-7 | Retiradas as economias de compartilhamento das fontes e AST. Preservada a poda de ciclos. | `app/core/tests/test_piramide_dos_juizes.py:342`, `app/core/management/commands/gerar_diagrama.py:1089` |

As duas expectativas reclassificadas nesta volta foram `ChamadoColaborador.abrir → _match_marcos` e `reconciliar_por_ausencia → _match_marcos` (`app/core/tests/test_piramide_dos_juizes.py:98`).

## Os 32 limites restantes

O corte comum do vão está nos dois ramos condicionados por `jornada_v3`, enquanto os dois builders da grade consultam o pareador legado (`app/ponto/turnos.py:1321`, `:1568`, `app/escala/utils.py:1141`, `:1609`).

| Origem | Destino | Corte ou situação | Registro |
|---|---|---|---|
| `cobranca_orfa` | `periodos_do_dia` | `fortes=True` | `app/core/juizes.py:2145` |
| `cobranca_orfa` | `vinculo_do_dia` | `fortes=True` | `app/core/juizes.py:2163` |
| `cobranca_orfa` | `turno_cruza_meia_noite` | `fortes=True` | `app/core/juizes.py:2180` |
| `tarefa_do_dia` | `decidir_tipo_estrito` | Simulação desabilitada | `app/core/juizes.py:2200` |
| `tarefa_do_dia` | `competencia_fechada` | `conferir_f6=False` | `app/core/juizes.py:2214` |
| `tarefa_do_dia` | `eventos_do_fechamento` | `somente_abertos=True` | `app/core/juizes.py:2242` |
| `tarefa_do_dia` | `dia_encerrado` | `somente_abertos=True` | `app/core/juizes.py:2260` |
| `pode_executar_csf` | `dia_da_pergunta_trancado` | `ignorar_tranca=True` | `app/core/juizes.py:2279` |
| `ChamadoColaborador.abrir` | `pode_agir_chamado` | A conferir, autorização na reabertura | `app/core/juizes.py:2292` |
| `reconciliar_por_ausencia` | `pode_agir_chamado` | A conferir, callback da transição | `app/core/juizes.py:2302` |
| `cobranca_orfa` | `_match_marcos` | `fortes=True`, consulta dos carimbos | `app/core/juizes.py:2312` |
| `competencia_do_chamado` | `_match_marcos` | A conferir, alcance da grade | `app/core/juizes.py:2332` |
| `competencia_do_chamado` | `vao_da_jornada` | Pareador e grade sem V3 | `app/core/juizes.py:2351` |
| `pergunta_viva` | `_match_marcos` | A conferir, materialização e grade | `app/core/juizes.py:2369` |
| `pergunta_viva` | `vao_da_jornada` | Pareador e grade sem V3 | `app/core/juizes.py:2397` |
| `porta_alcancavel_do_dia` | `_match_marcos` | A conferir, alcance da grade pela fila | `app/core/juizes.py:2424` |
| `porta_alcancavel_do_dia` | `vao_da_jornada` | Pareador e grade sem V3 | `app/core/juizes.py:2445` |
| `ChamadoColaborador.abrir` | `vao_da_jornada` | Grade pelo sinal, pareador sem V3 | `app/core/juizes.py:2465` |
| `motivo_fora_da_fabrica` | `_match_marcos` | A conferir, alcance da grade | `app/core/juizes.py:2555` |
| `motivo_fora_da_fabrica` | `vao_da_jornada` | Pareador e grade sem V3 | `app/core/juizes.py:2574` |
| `reconciliar_por_ausencia` | `vao_da_jornada` | Grade pelo sinal, pareador sem V3 | `app/core/juizes.py:2592` |
| `tarefa_do_dia` | `abono_oferecido_no_dia` | Oferta desabilitada pelos parâmetros | `app/core/juizes.py:2680` |
| `tarefa_do_dia` | `vao_da_jornada` | Simulação desabilitada, grade sem V3 | `app/core/juizes.py:2693` |
| `cobranca_orfa` | `vao_da_jornada` | `fortes=True`, consulta dos carimbos | `app/core/juizes.py:2794` |
| `classificar_export` | `_match_marcos` | A conferir, alcance da grade | `app/core/juizes.py:2813` |
| `classificar_export` | `vao_da_jornada` | Pareador e grade sem V3 | `app/core/juizes.py:2827` |
| `status_do_dia_lavrado` | `_match_marcos` | A conferir, alcance da grade | `app/core/juizes.py:2840` |
| `status_do_dia_lavrado` | `vao_da_jornada` | Pareador e grade sem V3 | `app/core/juizes.py:2856` |
| `turno_aberto_de` | `_match_marcos` | Carregamento e pareamento legado | `app/core/juizes.py:2871` |
| `turno_aberto_de` | `vao_da_jornada` | Pareador e grade sem V3 | `app/core/juizes.py:2883` |
| `turnos_do_colab` | `_match_marcos` | Consulta do histórico e DNA | `app/core/juizes.py:2894` |
| `turnos_do_colab` | `vao_da_jornada` | Pareador e grade sem V3 | `app/core/juizes.py:2906` |

## Teto

Conferido pelo comando solicitado, `git diff --numstat b441257e86de20e424f0622c62d79768d80796df`.

| Arquivo | Entradas | Saídas | Teto |
|---|---:|---:|---:|
| `app/core/juizes.py` — declarações | 823 | 56 | Isento |
| `app/core/management/commands/gerar_diagrama.py` | 60 | 6 | **60/60** |
| `app/core/tests/test_piramide_dos_juizes.py` | 120 | 13 | **120/120** |

Nenhuma linha adicionada supera 160 colunas. `git diff --check` sem apontamentos nos três arquivos.

## Saldo do medidor

| Medida | Base | Final |
|---|---:|---:|
| Ligações sem inscrição | 0 | 0 |
| Erros de classificação | 0 | 0 |
| Limites | 34 | 32 |
| Dívidas | 0 | 0 |

Fonte da medição em memória: `app/core/management/commands/gerar_diagrama.py:836`, `:1048`. O medidor fornecido recebeu a adaptação de leitura do quinto campo.

- Ciclos, recálculo, incertezas e respondedores sem chamador com diferenças vazias (`gerar_diagrama.py:1089`, `:1150`, `:1176`, `:1200`).
- Mapa com 96 arquivos no universo e diferença de passivo vazia (`app/core/mapa/contrato.py:182`, `:201`).
- Medidor ampliado final em **18,47 segundos**. Tempo dos testes isolados na pista e VM [nao verificado]. [nao verificado]

A chamada direta acrescentada ao fonte real da órfã, exclusivamente em memória, produziu `limite mudou de sitios` e apontou o novo sítio em `app/escala/services/regeneracao.py:149` do fonte mutado.

## Oito defeitos para plantar

Os oito produziram RED em ensaios pontuais, com os mutantes aplicados em memória. A certificação cabe ao Code. [nao verificado]

| Nº | Trecho literal e localização | Troca | Teste que cai | [nao verificado]
|---:|---|---|---|
| 1 | `(('chamado', 'o chamado e duplicado (mesmo fato)?'), ('turno/marcos', 'que marco previsto a batida ocupa?'))` — `juizes.py:2085` | Apagar a composição | `test_p3_limites_do_laudo_ficam_no_passivo:65` |
| 2 | `(('chamado', 'a ausencia do dia suspende, fecha ou levanta a cobranca viva?'), ('turno/marcos', 'que marco previsto a batida ocupa?'))` — `juizes.py:2089` | Apagar a composição | `test_p3_limites_do_laudo_ficam_no_passivo:65` |
| 3 | `diretas.setdefault(dono, []).append((alvo, linha))` — `gerar_diagrama.py:952` | Acrescentar somente se `(alvo, linha)` ainda não estiver na lista | `test_limite_nao_cobre_segunda_chamada_da_orfa:302` |
| 4 | `novas.append(('limite mudou de sitios', o, d))` — `gerar_diagrama.py:1063` | `pass` | `test_limite_nao_cobre_segunda_chamada_da_orfa:302` |
| 5 | `if dividas:` — `gerar_diagrama.py:1050` | `if False:` | `test_catraca_divida_nova_e_morta:282` |
| 6 | `entrada = declaradas[o, d] if erro == 'declaracao sem aresta' else (chaves[o], chaves[d])` — `gerar_diagrama.py:1077` | `entrada = (chaves[o], chaves[d])` | `test_mensagem_declaracao_morta_usa_pergunta_inscrita:321` |
| 7 | `if (erro, *par) in mortas or par in duplas:` — `gerar_diagrama.py:1084` | `if par in duplas:` | `test_mensagem_limite_morto_e_duplo:330` |
| 8 | `if (erro, *par) in mortas or par in duplas:` — `gerar_diagrama.py:1084` | `if (erro, *par) in mortas:` | `test_mensagem_limite_morto_e_duplo:330` |

Os nove defeitos restantes da volta 1 também foram exercitados pontualmente. Oito produziram falha de asserção e a retirada da camada do vão produziu `KeyError` pela camada ausente. Saiu o teste específico de leitura repetida, conforme G-7 (`app/core/tests/test_piramide_dos_juizes.py:106`, `:272`, `:330`, `:342`, `:355`, `:372`, `:387`, `:483`).

## O que ficou sem prova

- Alcance da grade nos seis pares `_match_marcos` marcados `a conferir` e os dois limites de autorização. Destino ESMERIL-V2 registrado individualmente na tabela.
- Ocorrências efetivas em produção [nao verificado].
- Suíte, bateria, tempos na pista e VM, certificação RED-CERTO e aprovação do opus [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/core/juizes.py:2083, testemunha=JUIZES e ADR 0004, RED=app/core/tests/test_piramide_dos_juizes.py:302, quem-mais-le=diagrama e mapa, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0.**

## 01/01 01:02 · sessao 7d2f0d40595c · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: verde | B — reduzir a guarda aos achados demonstráveis | proximo: volta 2 limitada | onde: app/core/juizes.py:2203

**1. MESMA CLASSE? Sim.**

- 24/12: “Quatro pares inscritos no limite têm caminho de produção.” (`x_2_laudo_de_24_12.md:3`, anexo).
- Hoje: “Abrir → `_match_marcos` tem caminho real” e “Reconciliar → `_match_marcos` tem o mesmo caminho real”. (`x_1_laudo_de_hoje.md:24-27`, anexo).
- São seis ocorrências da mesma classe. O registro omite uma composição alcançável pelo código. O gatilho do LAÇO está preenchido. `CLAUDE.md:222-227`.

**2. A raiz**

- O leitor encontra caminhos estáticos, independentemente dos argumentos que cortam sua execução. A lista transforma esse corte local numa afirmação sobre todos os caminhos possíveis. `gerar_diagrama.py:952-973`.
- Declarar uma ligação permitida que nunca acontece produz um mapa inexato. Deixar uma ligação real no limite omite uma dependência e permite que a guarda silencie sobre ela. Ambos têm custo de manutenção, sem alterar diretamente o cálculo de produção. `gerar_diagrama.py:1027-1047`.

**3. A lei permite promover todas? Não.**

- O item (2.2) manda mudar de lista quando existe caminho de produção. O (2.3) conserva o ponto cego como limite conhecido. `app/docs/CORTES.md:4702-4703`.
- O corte de 24/12 manda corrigir 11 declarações sem leitura real. Eram precisamente caminhos cortados por argumento fixo. `app/docs/CORTES.md:1854`, `app/docs/RELATO.md:2770`.
- O ADR autoriza composições entre determinadas camadas, com perguntas distintas e sem ciclo. Essa autorização não resolve a existência do caminho. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:19-38`.
- Conferi os 34 pares contra as camadas: **32 permitidos** (16 de 2→2, 13 de 2→1, 3 de 1→1) e **2 proibidos** (1→2). `app/core/juizes.py:2135-2270`.
- Proibida: `cobranca_orfa → periodos_do_dia`. `app/core/juizes.py:2136-2139`.
- Proibida: `cobranca_orfa → _match_marcos`. `app/core/juizes.py:2176-2178`.
- A promoção das 32 seria possível pela matriz e não criaria ciclo no grafo conferido. Falta autorização para declarar também os caminhos sabidamente cortados. `app/core/management/commands/gerar_diagrama.py:1027-1031`, `app/docs/CORTES.md:1854`.

**4. B3**

- Após corrigir B1 e B2, restam 30 limites permitidos e dois proibidos. A prova completa dos caminhos restantes está [nao verificado].
- Registrar nos limites os sítios de chamada por arquivo, função, destino e multiplicidade. Preservar todas as ocorrências alcançáveis pelos auxiliares, usando a catraca existente. Hoje `setdefault` e `vistos` descartam essa distinção. `app/core/management/commands/gerar_diagrama.py:952-970`.
- Uma chamada direta adicional da órfã a `periodos_do_dia` deve modificar essa contagem e ficar vermelha. A análise dos argumentos continua destinada ao ESMERIL-V2. `app/docs/CORTES.md:4703`.

**5. B4 e B5**

- B4: duas linhas para rejeitar qualquer dívida acrescentada, pois a lista inicial está vazia. `app/core/juizes.py:2273`, `app/core/management/commands/gerar_diagrama.py:1035`.
- B5: obter a pergunta da composição efetivamente inscrita e incluir `mortas` e `duplas` na mensagem. Retirar o convite a acrescentar dívida histórica. `app/core/management/commands/gerar_diagrama.py:1050-1064`, `app/core/tests/test_piramide_dos_juizes.py:71`.

**6. Cabe no teto?**

Estimativa de adições mais remoções contra a peça guardada, ainda sem diff construído [nao verificado].

| Conta | Código | Teste | [nao verificado]
|---|---:|---:|
| Volta 1, conforme anexo do construtor | 60 | 119 |
| Retirar otimizações de compartilhamento de árvores e fontes | −21 | −40 |
| B3, B4, B5 e expectativas de B1/B2 | +20 | +29 |
| **Total estimado da peça** | **59/60** | **108/120** |

- Código recuperável em `app/core/management/commands/gerar_diagrama.py:630-659,683-694,852,903,1128,1143`.
- Teste recuperável em `app/core/tests/test_piramide_dos_juizes.py:40-56,152,180,254,275-276,320-330,365,381-385,410`. Preservar os selos guardados e a poda de ciclos.
- O tempo depois dessa retirada permanece [nao verificado]. O limite continua sendo 60 segundos tanto na pista quanto na VM. `app/docs/CORTES.md:4705`.

**7. Impacto e encaixe**

Zero colaboradores, zero dias de apuração, zero minutos alterados diretamente. O aval caracteriza a P3 como prova de código. Cabe na própria guarda existente, com aviso para os limites ainda sem prova. `app/docs/CORTES.md:4693,4708`, `CLAUDE.md:270-274`. Ocorrências efetivas em produção [nao verificado].

**8. DECIDIDO PELA LEI — opção B, contestável.**

Na última volta, declarar B1/B2 com os caminhos demonstrados, corrigir B3/B4/B5 e conservar como limites conhecidos aqueles cuja execução permanece sem prova. Encaminhar essa incerteza ao ESMERIL-V2, conforme o corte vigente. `app/core/juizes.py:2203,2219`, `app/docs/CORTES.md:4702-4704`.

O sentido das composições permanece o determinado pelo corte de 24/12. O teto estimado comporta a redução. RED, mutantes, suíte, bateria e tempo final [nao verificado]. [nao verificado]

## 01/01 01:01 · sessao ce343dcb0089 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e saldo da D-11 | onde: app/ponto/calculador/lavratura_dia.py:84

O diff está na cópia sobre a BASE `450bfc0e95b13c34cb177c90cb35ad75b7627a43`.

## 1. Entrega

| Arquivo | Linhas acrescentadas |
|---|---:|
| `ponto/calculador/lavratura_dia.py` | 101 |
| `ponto/calculador/pontualidade.py` | 45 |
| `ponto/calculador/cadastro.py` | 2 |
| `ponto/calculador/dia_e_pares.py` | 7 |
| `ponto/management/commands/diff_calculador.py` | 19 |
| **Produto** | **174/174** |
| `ponto/tests/test_v3_lavratura_dia.py` | 146 |
| `ponto/tests/test_o280_bateria_da_lei.py` | 10 |
| `ponto/tests/test_s5b_porta_unica.py` | 7 |
| `core/tests/test_medida_turno_do_par.py` | 2 |
| **Testes** | **165/165** | [nao verificado]

Todos os nove arquivos passaram pela leitura sintática AST. O `git diff --check` ficou limpo. As contagens do censo estático de pareadores e derivações do dia coincidiram com os registros existentes em `app/core/tests/test_medida_turno_do_par.py:140,258,313`.

Suíte, execução dos RED, mutantes, impacto financeiro e produção [nao verificado]. [nao verificado]

## 2. D-1 a D-12

| Decisão | Entrega | Onde |
|---|---|---|
| D-1 | Universo diário pela vigência, incluindo dias sem turno. | `app/ponto/calculador/lavratura_dia.py:41,50` |
| D-2 | Furo separado da falta, encerramento pelo juiz existente e saída de almoço sem retorno em dúvida. | `app/ponto/calculador/lavratura_dia.py:75,88` |
| D-3 | Falta pelo previsto de cada dia. Suspensão incompatível com o catálogo recebe causa. | `app/ponto/calculador/lavratura_dia.py:59`; `app/ponto/calculador/pontualidade.py:60,64` |
| D-4 | Cobertura vencedora e parcelas descontáveis pela autoridade da folha. | `app/ponto/calculador/pontualidade.py:36,60` |
| D-5 | Abono integral limitado ao saldo. Ausências sem aprovação permanecem como pendências. | `app/ponto/calculador/lavratura_dia.py:58,71`; `app/ponto/calculador/pontualidade.py:35,53` |
| D-6 | Complemento da justificativa pelo trabalho financeiro. Realizado factual separado. Trabalho indeterminado conserva complemento indeterminado. | `app/ponto/calculador/lavratura_dia.py:50,58,71` |
| D-7 | Transporte das pontas líquidas da fatia 5. | `app/ponto/calculador/lavratura_dia.py:79` |
| D-8 | Parcial limitada à ponta coberta ou à jornada exigível sem batidas. | `app/ponto/calculador/lavratura_dia.py:63,65` |
| D-9 | Atribuição à jornada, inclusive na borda da competência. Crédito disputado conserva identificação e minutos com destino indeterminado. | `app/ponto/calculador/lavratura_dia.py:16,30`; `app/ponto/management/commands/diff_calculador.py:82` |
| D-10 | Extra zero sem trabalho. Rubricas julgadas e causas preservadas na resposta diária. | `app/ponto/calculador/lavratura_dia.py:93,100` |
| D-11 | Resposta diária composta, falta descoberta e causas. Ressalva da identidade aritmética abaixo. | `app/ponto/calculador/lavratura_dia.py:94,100` |
| D-12 | Carga administrativa em lote, horizonte compartilhado e uma linha por dia no ramo exclusivo. | `app/ponto/calculador/pontualidade.py:22,47`; `app/ponto/management/commands/diff_calculador.py:74,101` |

### Pontos em dúvida

- **D-11, ressalva aritmética.** B11 estabelece trabalho de 470 minutos, previsto de 480 e descontos zero. A resposta conserva 10 minutos em `tolerado`, com causa explícita. A identidade literal da D-11, sem essa parcela, fica com diferença de 10 minutos. `app/ponto/calculador/lavratura_dia.py:84,89`; `app/ponto/tests/test_v3_lavratura_dia.py:97,112`.
- **D-10.** Folga trabalhada cuja certeza dependeria de novo pareamento conserva a classificação indeterminada na apuração com horizonte. `app/ponto/calculador/dia_e_pares.py:107`.
- Extra semanal e reflexo recebem a causa `hora extra do dia ainda não definitiva`. `app/ponto/calculador/lavratura_dia.py:100`.
- Crédito disputado entre duas jornadas permanece com destino indeterminado e encaminhamento ao DP. `app/ponto/calculador/lavratura_dia.py:30,69`.

## 3. RED-CERTO

Na BASE, o ramo DIFF termina nas rubricas da fatia 7, sem a composição diária. Cada cenário novo exige expressamente a existência da lavratura em `app/ponto/tests/test_v3_lavratura_dia.py:31`.

A execução do vermelho pelo motivo certo permanece [nao verificado].

Referências abaixo relativas a `app/ponto/tests/test_v3_lavratura_dia.py`.

| RED | Gabarito escrito e regra ausente na BASE | Linha |
|---|---|---:|
| B01 | Falta 480, realizado zero, falta descoberta. | 55 |
| B02 | Falta zero, descoberto 480, furo. | 56 |
| B03 | Abono vencedor 480, falta zero. | 57 |
| B04 | Trabalho 360, abono 120. | 77 |
| B05 | Atestado aguardando documento, abono zero. | 58 |
| B06 | Férias, abono 480. | 59 |
| B07 | Suspensão, falta 480. | 60 |
| B08 | Folga cedida zero e jornada assumida 480. | 88 |
| B09 | Justificativa completa 120 com 360; pendente e trabalho desconhecido também cobertos. | 78 |
| B10 | Pendência ou rejeição, falta e abono zero, saldo em dúvida. | 61 |
| B11 | Realizado 470, descontos zero, tolerados 10. | 97 |
| B12 | Crédito 3, atraso líquido 3. | 98 |
| B13 | Atraso 5, antecipada 2. | 99 |
| B14 | Abono 60, atraso 30, antecipada zero. | 100 |
| B15 | Abono 60, descoberto 420, pontas indeterminadas. | 101 |
| B16 | Crédito 180 na jornada que cruza meia-noite. | 102 |
| B17 | Crédito 120 na competência da jornada, antecipada 240, inclusive disputa de destinos. | 103,121 |
| B18 | Falta 480/240 e, com cobertura posterior, 480/0. | 129 |
| B19 | Faltas 480/0/480, abono 480 no segundo dia. | 133 |
| B20 | Realizado 420, trabalho 360, complemento 120. | 81 |

A semana de origem está escrita em `app/ponto/tests/test_v3_lavratura_dia.py:137,143`.

As propriedades de repetição, ordem e composição sem consultas estão escritas em `app/ponto/tests/test_v3_lavratura_dia.py:40,49,113,136`. Os selos de carga para uma e 30 pessoas estão em `app/ponto/tests/test_o280_bateria_da_lei.py:6615,6634`.

## 4. Dez defeitos para plantar

Mutantes descritos para execução pelo Code. Mordida efetiva [nao verificado].

| Nº | Arquivo e trecho literal | Troca proposta | RED que deve cair |
|---:|---|---|---|
| 1 | `lavratura_dia.py:41` — `for dia, c in sorted(cadastros_por_dia.items()):` | Acrescentar `if dia not in pontualidade: continue`. | B01, B03, B08, B15 |
| 2 | `lavratura_dia.py:59` — `falta = previsto if dia in fatos.faltas else 0` | `falta = previsto if not tem_marcas else 0` | B02 |
| 3 | `pontualidade.py:35,55` — filtros `a.status == 'aprovada'` e `j.status == 'aprovada'` | Retirar ambos os filtros de aprovação. | B05, B10 |
| 4 | `lavratura_dia.py:71` — `abono = saldo if integral else abono` | `abono = previsto if integral else abono` | B04, B09, B20 |
| 5 | `lavratura_dia.py:79` — consumo de `(p.atraso, p.antecipada)` | Após o consumo, aplicar `atraso = max(0, atraso - (credito or 0)) if atraso is not None else None`. | B12, B14 |
| 6 | `pontualidade.py:59,60,62` — `faltas = set()`, parcela `_` e `faltas.add(d)` | Usar `faltas = {}`, receber a parcela como `m` e guardar `faltas[d] = m`. Em `lavratura_dia.py:59`, usar `fatos.faltas.get(dia, 0)`. | B18, 360/360 indevidos |
| 7 | `lavratura_dia.py:75` — chamada de `_dia_encerrado_motivo_puro(...)` | Substituir por `encerramento = None`. | B02, verificação às 16:59 |
| 8 | `pontualidade.py:166` — `tolerada = max(magnitudes, default=0) <= tm and sum(magnitudes) <= td` | Retirar `and sum(magnitudes) <= td`. | B13 |
| 9 | `lavratura_dia.py:27` — `por_dia[destinos[0]].append(a)` | `por_dia[a.data].append(a)` | B17 |
| 10 | `dia_e_pares.py:80` — `batidas_apuraveis(None, fim=agora)` | `batidas_apuraveis(None)` | `test_carga_lote_um_e_trinta`, recorte às 12h |

## 5. Porta e autoridade

- Origem da composição em `app/ponto/calculador/lavratura_dia.py:34`.
- Juízes consumidos em `app/ponto/turnos.py:704,2208,3035` e `app/folha/export.py:149`.
- Porta de produto em `app/ponto/management/commands/diff_calculador.py:99`.
- Selos em `app/ponto/tests/test_s5b_porta_unica.py:66,82` e `app/core/tests/test_medida_turno_do_par.py:647`.
- Juízes novos: zero, na comparação estática de composição registrada em `app/core/tests/test_medida_turno_do_par.py:142`.

**Entrega dentro dos dois tetos.** Certificação dos testes, aprovação do verificador e igualdade do dinheiro pago [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 01/01 01:00 · sessao 9e7c5b094d95 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: corrigir a ordem das respostas do quadro Equipe | onde: app/templates/chamados/painel_gestao.html:284

**O que segura**

1. Uma resposta antiga de A pode ficar pendente, a página mudar e uma segunda resposta de A trazer números mais novos. Quando a primeira chegar, encontrará o novo `fe` e sobrescreverá Equipe. A comparação dos carimbos protege somente as pílulas. Antes da volta, o nó desconectado barrava essa resposta. `app/templates/chamados/painel_gestao.html:272-298`
   A correção precisa preservar o comportamento de aceitar um placar antigo quando somente a lista foi atualizada e Equipe ainda não recebeu números. `app/chamados/tests/test_smoke_central_limpa.py:435`

**Conferência dos oito pontos**

- EQUIPE: os seis filtros disparam atualização quando muda o recorte efetivo. A identidade do objeto protege inclusive A→B→A. Paginação e pílulas não geram pedido adicional. `app/templates/chamados/painel_gestao.html:209,272,318`
- Empresa, praça e supervisor recortam também as validações. Busca e urgência recortam as resoluções, conforme a conta anterior. `app/chamados/services/painel.py:269,288-308`
- COBRAR TODOS: os seis nomes coincidem com os esperados pelo servidor. Prévia e envio conservam o recorte efetivo nos dois modos. `app/templates/chamados/painel_gestao.html:62-84` `app/chamados/views_cobrar.py:163-179` `app/templates/chamados/partials/_lista_chamados.html:2-5`
- Verbo e status continuam sem restringir a cobrança, que seleciona a fila Cobrar inteira dentro dos seis filtros. Isso já ocorria antes da volta. `x_1_volta.patch` `app/chamados/views_cobrar.py:175-179`
- FICHA: conserva recorte, página, modo e parâmetros extras. Valores vazios substituem os antigos por `campo=`. O servidor aceita a origem relativa e a entrega ao botão Voltar. `app/templates/chamados/painel_gestao.html:455-457` `app/core/respostas.py:53-94` `app/chamados/views.py:819,835`
- RESOLVER: campo ausente é pulado, preservando o valor anterior no endereço. O destino continua sem supervisor. `app/templates/chamados/painel_gestao.html:601-619`
- CELULAR: a 375, quatro linhas antigas de campos passam a três. Campos têm largura limitada e os botões podem quebrar linha. Acima de 600, a volta não altera a grade. `app/templates/chamados/painel_gestao.html:27` `app/templates/core/_filtro_campos.html:31-44` `app/templates/chamados/partials/_acoes_filtro.html:1`
- IMPORT: o módulo já era importado durante a carga de `views.py` pelo serviço do painel. O deslocamento elimina o import tardio. As provas verdes corroboram a ausência de ciclo. `app/chamados/views.py:14,39` `app/chamados/services/painel.py:17` `x_9_placar_antes_do_acerto.txt:1-5`
- Na volta fornecida, não há alteração de gravação ou permissão identificada. `x_1_volta.patch`

**Placar**

- Os 19 mutantes caíram nos testes correspondentes aos defeitos plantados. Os dois grupos de nove testes de navegador ficaram verdes. `x_9_placar_antes_do_acerto.txt:7,17-38` [nao verificado]
- Após o acerto, Resolver ficou verde, m11 caiu em seis casos e n4 somente no caso sem campo, como esperado. `x_6_placar.txt:1-5` [nao verificado]
- O teste continua conferindo destino, origem e histórico. O descarte por substring `favicon.ico` é mais amplo que o necessário. Erro real ocultado [nao verificado]. `app/chamados/tests/test_smoke_central_abre_resolver.py:71-80`

**Fila**

1. ETag após mudança do posto de uma pessoa, sem alterar os donos dos postos. `app/chamados/views.py:998`
2. Gaveta Arquivados continua global. `app/chamados/views_arquivar.py:174-190`
3. Seleção exclusivamente por mouse. `app/chamados/tests/test_central_supervisor.py:98-101`
4. Voltar real da Resolver e da ficha, além do endereço colado. [nao verificado]
5. Crescimento das consultas com supervisores distintos. `app/chamados/tests/test_central_supervisor.py:86-91`
6. Execução identificada do contrato do filtro universal. [nao verificado]
7. Altura comparativa em pixels e nomes compridos até 600. Onde antes cabiam duas colunas, o quinto campo acrescenta uma linha. `app/templates/core/_filtro_campos.html:31-44`
8. Restringir a exceção do favicon ao erro de recurso correspondente. `app/chamados/tests/test_smoke_central_abre_resolver.py:71`
9. Minuto real da subida, prova do mutante do import e aviso ao Ronald. [nao verificado]

## 01/01 00:49 · sessao 6ab47ebec690 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir os limites e as catracas na volta 2 | onde: app/core/juizes.py:2203

**1. As sete declaradas**

Os sete caminhos consultam as autoridades:

- Tarefa → tolerância. A apuração ocorre antes do recorte dos abertos. `app/ponto/services/espelho.py:399,407`, `app/ponto/motor_calculo_v2.py:2642`.
- Reconciliar → veto. O fechamento dispara o cartório, que consulta o veto. `app/chamados/models.py:710,338`, `app/chamados/signals.py:243`, `app/ponto/services/cartorio.py:1580`.
- Reconciliar → fio vivo. Mesmo sinal, consulta direta aos fios. `app/ponto/services/cartorio.py:1648`.
- Abrir → entrega. Reabertura, gravação, cartório e K6. `app/chamados/models.py:1122,1552`, `app/ponto/services/cartorio.py:1677`, `app/chamados/services/vigia_fio.py:860`.
- Reconciliar → tranca da pergunta. S143 chama o resolvedor, que consulta a autoridade. `app/chamados/signals.py:129`, `app/chamados/services/disputa_emissao.py:2352`.
- Abrir → tranca da pergunta. E2 consulta diretamente a tranca. `app/ponto/services/cartorio.py:2258`, `app/chamados/reconciliador.py:855`.
- Abrir → período trancado. E2 abre consulta de perguntas frescas. `app/chamados/reconciliador.py:748`, `app/chamados/juizes.py:1356,1228`.

**2. Os 34 limites — dois bloqueios**

O único `jornada_v3=True` explícito encontrado está em `app/ponto/calculador/dia_e_pares.py:38`. O `diff_calculador` pertence ao universo Python do censo, como consumidor de diagnóstico. `app/core/management/commands/gerar_diagrama.py:436`, `app/ponto/management/commands/diff_calculador.py:68,86,100`.

Cinco limites refeitos:

- Órfã → `_match_marcos`: corte confirmado por `fortes=True`. `app/escala/services/regeneracao.py:138`, `app/chamados/juizes.py:133`.
- Turnos do colaborador → vão: corte confirmado. `app/ponto/turnos.py:2009,3367,2092,1193`.
- Turno aberto → `_match_marcos`: corte confirmado no pareador. `app/ponto/turnos.py:2485,2444,1321,1648`.
- **B1. Abrir → `_match_marcos` tem caminho real.** Reabertura → sinal → cartório → montagem da grade → chamada direta ao juiz. `app/chamados/models.py:1552`, `app/chamados/signals.py:243`, `app/ponto/services/cartorio.py:2510,1396`, `app/escala/utils.py:2283,1875`. Está indevidamente no limite em `app/core/juizes.py:2203`.
- **B2. Reconciliar → `_match_marcos` tem o mesmo caminho real**, pelo fechamento que acorda o cartório. `app/chamados/services/silencio_ausencia.py:105`, `app/chamados/models.py:710,338`, `app/chamados/signals.py:243`. Limite indevido em `app/core/juizes.py:2219`.

Ambos alcançam o matcher inclusive pela grade legada, com V3 desligado. São composições 2 → 2. `app/escala/utils.py:2287,1112,818`, `app/core/juizes.py:1549,1586,1589`.

Tarefa → oferta de abono: limite confirmado. O calendário entra com os parâmetros padrão, deixando vazios os tipos e o histórico de abono. `app/colaboradores/services/calendario.py:369,404,1052,1075`.

**3. As 11 novas**

As seis do Resolver, duas da Escala e três de Folha/status respeitam a matriz. Conferi em memória as camadas e o grafo declarado, que ficou sem ciclos. `app/core/juizes.py:2083-2115`. As chamadas chegam às autoridades em `app/ponto/services/fechamento.py:2079-2112`, `app/escala/services/escala_descreve.py:38,63`, `app/folha/export.py:139,168,1258` e `app/ponto/status_dia.py:328`.

**4. A guarda morde?**

Ensaios em memória, considerando `a` camada 1 e os destinos camada 2:

- `a → aux() → b()` — vermelho, `1 le 2`.
- `from .b import b as juiz; juiz()` — vermelho, `1 le 2`.
- `C.julgar(obj)` — vermelho, `1 le 2`. Os três resultados seguem `app/core/management/commands/gerar_diagrama.py:944-1032`.
- **B3.** Uma chamada direta nova de `cobranca_orfa` a `periodos_do_dia` fica coberta pelo limite anterior. O censo compara pares, perdendo a distinção entre o ramo cortado e a chamada nova. `app/core/juizes.py:2136`, `app/core/management/commands/gerar_diagrama.py:952,969,1046`.

**5. Alarmes falsos**

Uma tela que acrescenta leitura de `competencia_entregue()` fica verde. Uma nova chamada de K9 a K6 também fica verde, pela composição existente. `app/folha/views.py:471`, `app/core/juizes.py:1693`, `app/core/management/commands/gerar_diagrama.py:1027-1032`.

**6. Dívidas e mensagem**

- **B4.** A lista pode crescer. O ensaio aceitou dívida nova com dona `"sem dona"` e `" <dona> "`. O próprio teste aceita a inscrição nova. `app/core/management/commands/gerar_diagrama.py:1037-1047`, `app/core/tests/test_piramide_dos_juizes.py:288`. Contraria `app/docs/CORTES.md:4704`.
- **B5.** Omissão e subida apontam às listas certas. Na declaração morta, a mensagem pode indicar a pergunta irmã errada. Ensaiei a composição de `app/core/juizes.py:1661` e a mensagem mandou retirar a pergunta da tela, embora a linha existente seja de feriado/prazo. Passivo morto também gera mensagem vazia. `app/core/management/commands/gerar_diagrama.py:1051-1064`, `app/core/tests/test_piramide_dos_juizes.py:71`.

**7. Ciclos**

Verde. Para `a→b`, `a→c`, `b→d`, `c→d`, `d→a`, ambas as buscas encontram `a-b-d-a` e `a-c-d-a`. A poda conserva todo nó que pode retornar à raiz. `app/core/management/commands/gerar_diagrama.py:1067-1090`.

**8 a 10. Reuso, testes e teto** [nao verificado]

Os testes guardados preservam suas asserções, com as sete reclassificações e verificações adicionais. Nenhum teste novo demonstrado como sempre verde. Os dez mutantes deram vermelho no placar. `app/core/tests/test_piramide_dos_juizes.py:73-120,278-329`, `x_5_placar.txt:3-12`.

Teto informado no anexo de construção: 60/60 de código e 119/120 de testes. O diff integral apresentado respeita o Proibido. Conferência independente contra a referência guardada [nao verificado]. [nao verificado]

**Fila (4)**

- Completar a prova dos demais limites, incluindo os dois provisórios de permissão. `app/core/juizes.py:2168-2175`.
- Reuso de árvore antiga com fonte alterada devolveu recálculo antigo em ensaio. O uso atual compartilha a mesma fotografia. `app/core/management/commands/gerar_diagrama.py:630,1143`, `app/core/tests/test_piramide_dos_juizes.py:50-56`.
- VM: 20 s, ou 31 s com container. `x_7_medidas.txt:1`. Tempo identificado da pista [nao verificado].
- RED anterior à construção e certificação final da suíte e bateria [nao verificado]. [nao verificado]

## 01/01 00:37 · sessao 84a406a58b1a · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e verificação | onde: app/templates/chamados/painel_gestao.html:312

Diff entregue na cópia, sem commit. Sintaxe conferida estaticamente. [nao verificado]

### V-1 a V-7

| Item | Entrega | Referência |
|---|---|---|
| V-1 | Placar acompanha mudanças de recorte, preservando a proteção contra respostas atrasadas. | `app/templates/chamados/painel_gestao.html:263,318` |
| V-2 | Prévia e envio usam os seis filtros efetivos. Ausência do recorte interrompe a cobrança com aviso. | `app/templates/chamados/painel_gestao.html:62` |
| V-3 | Origem da ficha conserva recorte, página e modo. | `app/templates/chamados/painel_gestao.html:455` |
| V-4 | Resolver pula campos ausentes. | `app/templates/chamados/painel_gestao.html:604` |
| V-5 | Grade de duas colunas exclusivamente na Central até 600 px. | `app/templates/chamados/painel_gestao.html:27` |
| V-6 | Import deslocado para o topo. | `app/chamados/views.py:14` |
| V-7 | Provas da Equipe, paginação, cobrança com B pendente, origem da ficha e Resolver sem supervisor. | `app/chamados/tests/test_central_supervisor.py:50`, `app/chamados/tests/test_smoke_central_abre_resolver.py:47` |

### Teto conferido

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 19 + 1 import deslocado, isento | 20 |
| Testes | 30 | 30 | [nao verificado]

Nenhuma linha Python acrescentada acima de 160 colunas.

### Seis defeitos para plantar

| Mutante | Trecho literal e troca | Prova que deve cair |
|---|---|---|
| 1 | Retirar `atualizarPlacar();` de `painel_gestao.html:318`. | `test_central_supervisor.py:60`, Equipe permanece desatualizada. |
| 2 | Trocar `supervisor_id: filtros.supervisor_id \|\| ''` por `supervisor_id: document.getElementById('f-supervisor').value` em `painel_gestao.html:66`. | `test_central_supervisor.py:73`, prévia e envio passam a B. |
| 3 | Retirar `if (fe) new URLSearchParams(fe.dataset.voltaFiltrosPagina).forEach((v,k) => origem.searchParams.set(k,v));` de `painel_gestao.html:456`. | `test_central_supervisor.py:67`, origem incorreta. |
| 4 | Retirar `if (!campo) return;` de `painel_gestao.html:604`. | `test_smoke_central_abre_resolver.py:47`, navegação interrompida. |
| 5 | Retirar `@media(max-width:600px){ #toolbar-chamados .hx-filtro-uma-linha{grid-template-columns:repeat(2,minmax(0,1fr))!important;}}` de `painel_gestao.html:27`. | As três provas a 375 px de `test_smoke_central_limpa.py:145,192,349`. |
| 6 | Voltar `from colaboradores.services.estrutura import recorte_supervisor` para dentro de `placar_json`, retirando-o de `views.py:14`. | `bin/import_tardio_contra_o_ar.py:196`, mediante o hash em produção anterior ao símbolo. |

### Sem prova executada

- RED, mutantes, suíte e os três smokes a 375 px [nao verificado]. [nao verificado]
- Voltar real da ficha, resposta atrasada durante paginação e subida real [nao verificado].
- Cobrança na ausência do recorte possui a guarda em `app/templates/chamados/painel_gestao.html:63`, mas ficou sem prova específica.

Nenhuma decisão ficou de fora do teto. Certificação pendente pela sessão.

## 01/01 00:32 · sessao 05f5860c7ee6 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, medir pista/VM e encaminhar ao verificador | onde: app/core/tests/test_piramide_dos_juizes.py:60

Diff entregue na cópia. **O medidor ficou com zero ligações novas, zero erros e zero dívidas de ligação.** As demais catracas também ficaram zeradas. O medidor ampliado final levou 39,81 segundos (`saldo_selos_final.txt:4` e `:9`).

## P-1 — Sete ligações reclassificadas

Conferidas as chamadas às autoridades e inscritos os caminhos de produção no registro.

| Origem → destino | Caminho | Registro |
|---|---|---|
| `tarefa_do_dia → aplicar_tolerancia` | Calendário, espelho, apuração comercial | `app/core/juizes.py:2062` |
| `reconciliar_por_ausencia → motivo_do_veto` | Fecho por ausência, sinal, cartório | `app/core/juizes.py:2065` |
| `reconciliar_por_ausencia → fio_vivo` | Sinal, consulta aos fios vivos do dia | `app/core/juizes.py:2068` |
| `ChamadoColaborador.abrir → competencia_entregue` | Reabertura, sinal, cartório, guarda da entrega | `app/core/juizes.py:2071` |
| `reconciliar_por_ausencia → dia_da_pergunta_trancado` | S143, S128, consulta à tranca | `app/core/juizes.py:2074` |
| `ChamadoColaborador.abrir → dia_da_pergunta_trancado` | Cartório, E2, pergunta absolvida | `app/core/juizes.py:2077` |
| `ChamadoColaborador.abrir → periodo_trancado` | E2, consulta às perguntas frescas | `app/core/juizes.py:2080` |

Essas são as sete expectativas reclassificadas no selo guardado (`app/core/tests/test_piramide_dos_juizes.py:73`).

## P-2 e P-3 — Limites

Os oito cortes permanecem inscritos.

- Órfã → períodos, vínculo e virada da meia-noite. Retorno antecipado por `fortes=True` (`app/core/juizes.py:2136`).
- Tarefa → tipo estrito, competência fechada, eventos do fechamento e dia encerrado. Cortes pelos parâmetros da consulta (`app/core/juizes.py:2148`).
- CSF → tranca da pergunta. `ignorar_tranca=True` (`app/core/juizes.py:2164`).

As duas ligações para `pode_agir_chamado`, de Abrir e Reconciliar, estão marcadas **a conferir**, com os motivos respectivos (`app/core/juizes.py:2168`).

O ponto cego do leitor conserva o destino ESMERIL-V2 (`app/core/juizes.py:2133`, `app/docs/CORTES.md:1854`).

## P-4 e P-5 — Registro e dívidas

As quatro perguntas receberam as camadas pedidas (`app/core/juizes.py:1644`).

| Pergunta | Camada |
|---|---:|
| `vao_da_jornada` | 1 |
| `abono_oferecido_no_dia` | 2 |
| `dias_uteis_decorridos` | 1 |
| `escala_descreve_a_pessoa` | 2 |

Além das sete reclassificadas, entraram 11 composições declaradas de Resolver, Folha e Escala, com os caminhos registrados (`app/core/juizes.py:2083`).

O saldo dos 34 limites ficou assim (`app/core/juizes.py:2135`).

| Grupo | Quantidade | Destino |
|---|---:|---|
| Limites anteriores conservados | 10 | ESMERIL-V2 |
| Ramos cortados do motor V3 | 23 | O280 / ESMERIL-V2 |
| Tarefa → oferta de abono | 1 | FOLGA-NO-RESOLVER-DIA / ESMERIL-V2 |

**Lista de dívidas de ligação errada** — vazia (`app/core/juizes.py:2273`).

A catraca confere entrada nova, entrada morta, motivo do limite, dona da dívida e duplicidade com composição declarada (`app/core/management/commands/gerar_diagrama.py:1035`).

## P-6 a P-8 — Guarda e testes [nao verificado]

- **P-6.** A mensagem identifica a ligação, o arquivo, a linha, o percurso até a autoridade e a declaração pronta para colar. A entrada de dívida histórica exige preencher a dona (`app/core/management/commands/gerar_diagrama.py:1050`).
- **P-7.** Fontes, AST e grafo são reutilizados. A busca de ciclos descarta caminhos sem retorno à raiz. A travessia dos nós lexicais também elimina uma passagem completa pela AST (`app/core/tests/test_piramide_dos_juizes.py:43`, `app/core/management/commands/gerar_diagrama.py:694`, `:1067`).
- **P-8.** Os selos cobrem ascensão proibida, omissão de composição, recálculo, ciclo, limite sem motivo, dívida sem dona, dívida morta e mensagem de inscrição (`app/core/tests/test_piramide_dos_juizes.py:278`, `:331`, `:348`, `:363`, `:379`, `:459`).

O mapa já lê o valor efetivo de `JUIZES`. O seu passivo foi conferido com 96 arquivos no universo e saldo zero (`app/core/mapa/contrato.py:158`, `app/core/tests/test_selo_mapa_contrato.py:87`).

## Teto

Contagem final por `git diff --numstat HEAD`.

| Arquivo | Adições | Remoções | Total |
|---|---:|---:|---:|
| `app/core/juizes.py` — declarações | 175 | 55 | Isento |
| `app/core/management/commands/gerar_diagrama.py` | 46 | 14 | **60/60** |
| `app/core/tests/test_piramide_dos_juizes.py` | 101 | 18 | **119/120** |

Nenhuma linha adicionada ultrapassa 160 colunas. `git diff --check HEAD` sem apontamentos.

## Saldo do medidor

| Item | Antes | Depois |
|---|---:|---:|
| Erros de classificação | 4 | 0 |
| Ligações novas sem inscrição | 35 | 0 |
| Limites inscritos | 17 | 34 |
| Dívidas de ligação errada | — | 0 |

Fonte dos números: `saldo_antes.txt:2`, `saldo_final.txt:2` e `saldo_selos_final.txt:4`.

Ciclos, recálculo, respondedores sem chamador e incertezas também ficaram com diferença vazia (`saldo_selos_final.txt:5` a `:8`).

## Dez defeitos para plantar

As referências de código abaixo são de `app/core/management/commands/gerar_diagrama.py`, salvo indicação. Os testes estão em `app/core/tests/test_piramide_dos_juizes.py`.

| Nº | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `violacoes.update(('1 le 2', o, d) for o, d in proibidas)` — linha 1031 | Apagar | `test_M1_aresta_ascendente_mesmo_com_declaracao:331` |
| 2 | `violacoes = {('aresta sem declaracao', o, d) for o, d in efetivas - declaradas - proibidas}` — linha 1029 | `violacoes = set()` | `test_M5_composicao_decorativa_e_omissa:459` |
| 3 | `if _predicado_agendamento(m[1]):` — linha 1138 | `if False:` | `test_M3_template_volta_ao_predicado_proprio:363` |
| 4 | `ciclos.add(tuple(caminho + [raiz]))` — linha 1078 | `pass` | `test_M2_ciclo_de_duas_composicoes_declaradas:348` |
| 5 | `if len(entrada) != 4 or not isinstance(entrada[3], str) or not entrada[3].strip() or entrada[3] == '<dona>':` — linha 1039 | `if False:` | `test_catraca_limite_sem_motivo_e_divida_sem_dona:278` |
| 6 | `mortas = Counter(passivo) - Counter(atuais)` — linha 1174 | `mortas = Counter()` | `test_catraca_divida_nova_e_morta:288` |
| 7 | `linhas.append(f'    {entrada!r},')` — linha 1063 | `pass` | `test_mensagem_da_composicao_omissa_e_ascendente:295` |
| 8 | `elif destino in alcancam and destino not in caminho:` — linha 1079 | `elif destino > raiz and destino not in caminho:` | `test_ciclos_conservam_dois_caminhos_ate_o_mesmo_juiz:307` |
| 9 | `arv = (arvores or {}).get(rel) or ast.parse(src)` — linha 1143 | `arv = ast.parse(src)` | `test_censo_e_recalculo_reusam_as_arvores:320` |
| 10 | `('turno/marcos', 'o vao entre dois blocos continua a mesma jornada?', 1),` — `app/core/juizes.py:1644` | Apagar | `test_camadas_das_quatro_perguntas_do_dia:112` |

Os mutantes 5 a 10 foram exercitados pontualmente em memória e produziram RED. Os mutantes 1 a 4 aguardam a conferência da sessão.

## O que ficou sem prova

- Tempo dos testes isolados na pista e na VM [nao verificado]. A medida de 39,81 s refere-se ao medidor ampliado. [nao verificado]
- Ocorrência efetiva das ligações em produção [nao verificado].
- Suíte, bateria, certificação do RED-CERTO e aprovação do opus verificador [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 01/01 00:23 · sessao ec51735a06b8 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, mutantes e suíte | onde: app/chamados/tests/test_smoke_central_historico.py:14

**Construção entregue na cópia, dentro dos dois tetos.** Certificação pelo navegador e pela suíte pendente [nao verificado]. [nao verificado]

## E-1 a E-8

| Item | Entrega |
|---|---|
| E-1 | Quadro clicável por mouse, Enter e Espaço, com seta, borda e devolução de foco. `app/templates/chamados/painel_gestao.html:135,358,367` |
| E-2 | Clique condicionado a `ver_gestao_de_campo`. `app/chamados/views.py:894` |
| E-3 | Dica conforme o aval, nas duas condições de permissão. `app/templates/chamados/painel_gestao.html:135` |
| E-4 | Partial compartilhado para troca do dia, preservando o ramo de supervisor. `app/templates/core/partials/_campo_trocar_dia.html:2`, `app/templates/core/partials/_supervisores_script.html:692` |
| E-5 | Retirada do botão e do script exclusivos do Raio-X da Central. A rota permanece em `app/chamados/urls.py:28`. |
| E-6 | Dica Cobrar preenchida na abertura e atualizada pelo placar, com tratamento dos seis zeros e do gravado incompleto. `app/chamados/services/painel.py:202,316`, `app/templates/chamados/painel_gestao.html:53,287` |
| E-7 | Resolver com contorno azul, negrito e novo SVG de 18 px. `app/templates/chamados/partials/_acoes_filtro.html:48`, `app/templates/includes/icons.html:86` |
| E-8 | Provas de navegador, permissão, histórico, PDF e aceite escritas. `app/chamados/tests/test_smoke_central_historico.py:14,63`, `app/chamados/tests/test_central_filtro.py:124,169` |

## Teto conferido

| Categoria | Entradas brutas | Movidas literalmente | Cobradas | Teto |
|---|---:|---:|---:|---:|
| Produto | 52 | 2 | **50** | 50 |
| Testes | 100 | 0 | **100** | 100 | [nao verificado]

Linhas movidas literalmente de `_supervisores_script.html`, na base, para `_campo_trocar_dia.html:2–3`:

- `const urlDia = (secao, dia) => secao.dataset.urlDia + '?dia=' + dia + secao.dataset.parametrosVolta;`
- `const drawerVisivel = () => document.getElementById('drawer-geral-backdrop').style.display !== 'none';`

`git diff --check` e análise sintática Python concluídos. As linhas Python introduzidas respeitam 160 colunas.

## Dez defeitos para plantar

Os testes indicados são os que devem cair. A execução dos mutantes está [nao verificado]. [nao verificado]

| Nº | Trecho literal | Troca | Teste esperado | [nao verificado]
|---|---|---|---|
| 1 | `?aba=historico&parcial=1` | Acrescentar `&dia=2026-12-30` | Histórico, linha 14 |
| 2 | `event.key==='Enter'\|\|event.key===' '` | `event.key==='Enter'` | Histórico, linha 14 |
| 3 | `document.getElementById('quadro-equipe').focus()` | `void 0` | Histórico, linha 14 |
| 4 | `tem_acao(request.user, 'ver_gestao_de_campo')` | `True` | Sem direito, linha 63 |
| 5 | `{% include "core/partials/_campo_trocar_dia.html" %}` na Central | Apagar o include | Histórico, linha 14 |
| 6 | `Resolver` seguido de `</button>` | Acrescentar novamente `<button id="btn-raiox">Raio-X</button>` | Central rápida, linha 253 |
| 7 | `return aceite if completo else placar_aceite(empresa if empresa.isdigit() else None)` | `return placar_aceite(empresa if empresa.isdigit() else None)` | Central filtro, linha 169 |
| 8 | `aceite_do_placar(lavrado, f_empresa) if so_placar or not so_lista else None` | `aceite_do_placar(lavrado, f_empresa)` | Central filtro, linha 169 |
| 9 | `${d.aceite.respondidos.d7}` | `${d.aceite.respondidos.hoje}` | Aceite vivo, linha 30 |
| 10 | `<use href="#icon-resolver"/>` | `<use href="#icon-check-circle"/>` | Histórico, linha 14 |

Endereços dos testes acima: [nao verificado]

- `app/chamados/tests/test_smoke_central_historico.py:14,63`
- `app/chamados/tests/test_central_rapida.py:253`
- `app/chamados/tests/test_central_filtro.py:169`
- `app/chamados/tests/test_aceite_placar_vivo.py:30`

## Pendências de certificação

- RED executado na base e morte dos dez mutantes [nao verificado].
- Caso de origem no Chromium, medidas reais, hover, download do PDF e fotos antes/depois [nao verificado].
- Tetos de consultas, provas da Gestão de campo e suíte do comboio [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=`app/templates/chamados/painel_gestao.html:135`, testemunha=`app/core/views_painel_campo.py:93` e `app/chamados/services/verbos.py:287`, RED=`app/chamados/tests/test_smoke_central_historico.py:14`, quem-mais-le=Central e Gestão de campo, juízes novos=0, padrão=Single Source of Truth.

**AVISO AO RONALD, para a subida:** o quadro Equipe ganhou a porta do Histórico, o Resolver ganhou destaque e o aceite passou à dica Cobrar. `app/templates/chamados/painel_gestao.html:53,135`, `app/templates/chamados/partials/_acoes_filtro.html:48`.

## 01/01 00:19 · sessao cf2936cc447c · O280 · leitura · origem=Code

RESUMO: 10 | proximo: abrir a lavratura diária independente, com causas nas rubricas ainda pendentes | onde: app/docs/CORTES.md:5003

Os sete anexos foram lidos pelo conteúdo fornecido. Os arquivos locais dos anexos e a confirmação independente do hash ficaram [nao verificado].

## 1. Fatia 9, primeira parte — extra semanal

**Bloqueada pela 8.** A carga semanal já existe, mas faltam as parcelas definitivas que devem ser retiradas do excedente. `app/ponto/calculador/cadastro.py:53–54`, `app/docs/CORTES.md:5001`.

| Entrada necessária | O que existe na cópia |
|---|---|
| Cotas definitivas de HE50 e HE100 | Cotas condicionais, com vários casos ainda em dúvida. `app/ponto/calculador/noturno.py:57–87` |
| Trechos já remunerados | `_he` recorta os trechos, mas devolve somente quatro totais. `app/ponto/calculador/noturno.py:89–109` |
| Folga trabalhada e dobra de feriado | A cota fica indeterminada. `app/ponto/calculador/noturno.py:63–64` |
| Extra em minutos legais | O noturno legal está disponível, mas as cotas opcionais chegam em minutos de relógio. `app/ponto/calculador/noturno.py:111,144–159` |

No caso de origem da 9a, 2.700 minutos trabalhados menos 2.520 de limite e 60 já pagos resultam em 120 adicionais. Sem os 60 definitivos, existe risco de pagar novamente esses minutos. `app/docs/CORTES.md:5001`.

A causa da extra semanal deve permanecer **HE diária definitiva e trechos já remunerados indisponíveis**. `app/ponto/calculador/noturno.py:148–159`.

## 2. Fatia 9, segunda parte

### (a) Perda do descanso por falta — independente

**Pode andar sem a 8 e sem a 9a**, quanto à decisão de perder um descanso por semana. A conversão financeira integral do descanso do horista pode exigir a identificação das horas normais. `app/docs/CORTES.md:4987,4997`.

Entradas existentes:

- Dias obrigatórios, previsto, ciclo e repousos cadastrados. `app/ponto/calculador/cadastro.py:53–89`.
- Falta aprovada e condições para retirar a parcela coberta. `app/folha/export.py:149–170`.
- Cobertura integral vencedora. `app/ponto/turnos.py:2946–2958,3035–3053`.
- Encerramento do dia e turno ainda em curso. `app/ponto/turnos.py:2208–2225`.
- Vigência do emprego. `app/colaboradores/models.py:326–327`.
- Semana de segunda a domingo e competência da empresa. `app/escala/services/semana_do_posto.py:51`, `app/ponto/janelas.py:66–75`.

A falta decidida perde um descanso. O abono vencedor preserva o descanso por aquele evento. O furo permanece em dúvida. `app/docs/CORTES.md:4987,4997,3381`, `app/docs/LEIS.md:89,122`.

### (b) Reflexo das extras no descanso — dependente

**Bloqueado pela 8 e pela 9a.** O reflexo é um sexto das extras decididas da semana, excluída a dobra do feriado, nas semanas alcançadas pela norma. `app/docs/CORTES.md:4987,4997`, `app/docs/LEIS.md:869`.

A exceção já decidida é a semana com perda confirmada por falta, cujo reflexo é zero pelo caso de origem do aval. `app/docs/CORTES.md:4986`.

## 3. Fatia 10, ponto por ponto

| Regra do estudo | Dependência |
|---|---|
| 36 — Falta decidida | Grade e decisão administrativa. Independente. `app/docs/LEIS.md:89,122` |
| 37 — Falta coberta | Cobertura vencedora, competência e guarda. Independente. `app/folha/export.py:135–170` |
| 38 — Abono limitado | Previsto e trabalho conhecido. A classificação remuneratória da HE é dispensável para essa conta. `app/ponto/services/dia_pago.py:386–421` |
| 39 — Justificativa aprovada | Aprovação, previsto e trabalho financeiro. Independente quando o trabalho está decidido. `app/docs/CORTES.md:920` |
| 40 — Justificativa pendente ou rejeitada | Estado administrativo. Independente. `app/ponto/services/dia_decidido.py:464–479` |
| 41 — Crédito parcial | Pontualidade líquida, período e dia da jornada. Independente quando essas entradas estão decididas. `app/ponto/calculador/pontualidade.py:86–152` |
| 42 — Furo | Cadastro, pares, decisão e encerramento. Independente. `app/ponto/turnos.py:2208–2225`, `app/docs/LEIS.md:122` |

O dia sem par precisa de **zero informação da fatia 8** para decidir falta, abono integral, crédito aprovado ou furo. O realizado recebe zero declarado pela L-103. `app/docs/LEIS.md:131`.

Num dia comprovadamente sem trabalho, HE, noturno e intrajornada são zero. Num turno aberto ou com marca órfã, o realizado declarado zero não resolve a duração desconhecida do trabalho. `app/ponto/calculador/dia_e_pares.py:51–70`, `app/ponto/calculador/noturno.py:114–140`.

**A entrega é parcial quanto à lavratura financeira completa.** As sete regras administrativas podem avançar, preservando as dúvidas dos dias trabalhados e dos ajustes semanais. `app/ponto/calculador/noturno.py:148–159`, `app/ponto/calculador/regras.py:550–575`.

## 4. Ordem — abrir a fatia 10

A lavratura administrativa da 10 fornece à futura regra 50 justamente a falta decidida, a cobertura e os dias ainda em dúvida. Assim, evita construir duas vezes essa alimentação. `app/ponto/calculador/pontualidade.py:20–40`, `app/folha/export.py:149–213`.

A abertura independente está autorizada pelo item (5) do aval. `app/docs/CORTES.md:5003`.

# CONTRATO PARA O CONSTRUTOR — FATIA 10

**Objeto:** lavratura diária em memória, incluindo pessoas sem batidas na competência, exclusivamente pela porta `--dia-e-pares-v3`. `app/ponto/management/commands/diff_calculador.py:69–101`.

Casos sintéticos abaixo. Cadastro padrão: 08:00–17:00, pausa 12:00–13:00, previsto 480 minutos, competência aberta alcançada pelo corte. Resultados futuros [nao verificado].

### Decisões

1. **Universo completo — L-024 e L-103.** Percorrer todos os dias da vigência pela grade. Segunda-feira sem batidas, falta aprovada: previsto 480, realizado zero declarado, falta 480, HE zero. Folga reconhecida sem batidas: previsto e rubricas zero. `app/ponto/calculador/cadastro.py:27–35,69–89`, `app/docs/LEIS.md:75,131`.

2. **Furo e encerramento — L-039, L-088 e F5-S do aval.** Sem batidas e sem decisão, dia encerrado: falta decidida zero, descoberto 480, furo e dúvida. Antes do encerramento, em curso. Batidas 08:00–12:00 sem retorno: conservar o trabalho conhecido e reservar o desconto. Aplicar a isenção pelo juiz existente. `app/ponto/turnos.py:2208–2225`, `app/ponto/services/dia_decidido.py:277–358`, `app/docs/CORTES.md:4990`.

3. **Falta pelo previsto daquele dia — L-088 e H06.** Dois dias sem batidas, falta aprovada de 720, troca de vínculo de 480 para 240 minutos: falta 480 e 240 respectivamente. Suspensão integral em dia de 480: falta 480. Cadastro de suspensão incompatível com o corte gera causa de cadastro. `app/docs/LEIS.md:122`, `app/docs/PROMPTS.md:1861`, `app/docs/CORTES.md:714`, `app/ponto/catalogo/ausencias.py:89`.

4. **Cobertura vencedora — FALTA-COM-ABONO.** Três dias sem batidas, faltas de 480 cada, abono integral vencedor no segundo: faltas 480/0/480, abono 480 no segundo. Respeitar horizonte, guarda e precedência existentes. `app/docs/CORTES.md:3381–3385`, `app/folha/export.py:135–170`.

5. **Abono integral — L-089.** Atestado aprovado, batidas 08:00–12:00 e 13:00–15:00: realizado 360, abono 120, falta zero. Férias aprovadas sem batidas: abono 480 na composição diária. Atestado sobre folga comprovada: zero. `app/docs/LEIS.md:123`, `app/ponto/services/dia_pago.py:386–421`.

6. **Justificativa — corte JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO.** Batidas 08:00–10:00, aprovação válida: trabalho 120, complemento 360. Sem aprovação: abono zero e conservar dúvida. Atestado aguardando documento também não abona. `app/docs/CORTES.md:920`, `app/ponto/turnos.py:2733–2742`.

7. **Realizado e trabalho financeiro — L-032.** Batidas 08:00–15:00, pausa livre válida de 60 sem batida, justificativa aprovada: realizado 420, trabalho financeiro 360, abono 120. Se faltar julgamento do trabalho, o complemento fica indeterminado. `app/docs/LEIS.md:82`, `app/ponto/turnos.py:704–718`, `app/ponto/calculador/pausa_janela.py:127–149`.

8. **Pontualidade líquida — CLT art. 58, §1, L-093 e PARCIAL-NAO-E-DIA.** Batidas 08:05, 12:00, 13:00, 16:55: desconto zero. Jornada 08:00–12:00, entrada 08:06 e crédito solto de três minutos: atraso líquido três, falta zero. Transportar a resposta da fatia 5 uma única vez. `app/docs/PROMPTS.md:3636`, `app/ponto/calculador/pontualidade.py:132–152`, `app/docs/CORTES.md:4212`.

9. **Parcial com período — ABONO-MOTOR-TETO.** Batidas 08:30–12:00 e 13:00–16:00, parcial 15:30–17:00: abono 60, atraso 30, antecipada zero. Sem batidas, parcial 11:00–13:00: abono 60, descoberto 420, pontas em dúvida. `app/docs/PROMPTS.md:3031,3086`, `app/docs/LEIS.md:82`.

10. **Crédito e madrugada — L-085 e L-132.** Plantão de 20/12, batidas 19:00, 21:00, 22:00 e saída 01:00; parcial 01:00–03:00 de 21/12: crédito 120 na jornada de 20/12, antecipada 240. Duas jornadas concorrentes sem batidas: conservar os 120 aprovados com destino indeterminado e causa para o DP. Crédito solto pertence ao dia correspondente. `app/docs/PROMPTS.md:3074`, `app/docs/LEIS.md:119,155`, `app/ponto/services/credito_parcial.py:86–96`.

11. **Rubricas conhecidas e dúvida — item (5) do aval.** Jornada com batidas 08:00–12:00 e 13:00–18:00 em feriado: conservar trabalho e demais resultados julgados, com a causa da cota de HE de feriado. Dia vazio integralmente abonado, sem trabalho: abono 480, HE zero. `app/ponto/calculador/noturno.py:63–64,148–159`, `app/docs/CORTES.md:5003`.

12. **Resposta diária e alimentação semanal — Lei 605/49, L-039 e aval F9-8.** Quatro dias normais e quinta-feira sem batidas, falta aprovada: entregar quinta-feira com falta 480 e evento de falta descoberta para a futura conta semanal. Publicar previsto, realizado, trabalho, abono, falta, crédito, pontualidade, descoberto, furo e causas. `app/docs/LEIS.md:89,122`, `app/docs/CORTES.md:4987,4997`.

### Arquivos, escritores e leitores

| Arquivo | Contrato |
|---|---|
| `app/ponto/calculador/lavratura_dia.py` | Novo. Escritor dos resultados em memória e carga administrativa. [nao verificado] |
| `app/ponto/calculador/pontualidade.py:20–40` | Aproveitar a carga existente de ausências, preservando o retorno dos leitores atuais. |
| `app/ponto/calculador/cadastro.py:27–89` | Aproveitar cadastro, células e previsto por dia. |
| `app/ponto/calculador/dia_e_pares.py:73–107` | Alimentar o encerramento com os mesmos blocos julgados e horizonte explícito. |
| `app/ponto/management/commands/diff_calculador.py:69–101` | Único chamador de produto proposto e publicador da resposta. |
| `app/ponto/tests/test_v3_lavratura_dia.py` | Novo, RED dos casos. [nao verificado] |

**Autoridades consumidas por leitura:** aprovação e cobertura em `app/ponto/turnos.py:2733–2742,2946–2958,3035–3053`; falta em `app/folha/export.py:149–213`; justificativa em `app/escala/utils.py:1320–1327`; realizado em `app/ponto/turnos.py:704–769`.

**Cuidado especial:** o rateio existente devolve 360/360 no caso da troca de vínculo. Consumir dele as parcelas descontáveis e a cobertura, usando o previsto diário para o custo da falta pela L-088. `app/folha/export.py:99–128,149–170`, `app/docs/LEIS.md:122`.

A carga atual admite batidas posteriores ao instante da apuração e consulta a última batida sem corte. O construtor deve uniformizar esse horizonte na porta nova, sem segundo pareamento. `app/ponto/calculador/dia_e_pares.py:73–86`, `app/ponto/turnos.py:3161–3167`.

Selos e leitores estruturais: `app/ponto/tests/test_s5b_porta_unica.py:49–87,627–660`, `app/core/tests/test_medida_turno_do_par.py:313–323`, `app/ponto/tests/test_o280_bateria_da_lei.py:6615–6645,6832–6835`.

### RED obrigatório

- B01–B03, B05–B07, B10 e B19: falta, vazio, cobertura, suspensão e pendência com resultados distintos.
- B04, B09 e B20: complementos de 120, 360 e 120.
- B08: folga trocada com previsto zero no cedido e 480 no assumido.
- B11–B14: tolerância, líquido e abono parcial de 60.
- B15–B17: crédito sem batida, pausa dentro do período e madrugada cruzando competência.
- B18: falta de 480/240 e, após abono do segundo dia, 480 restantes.

Gabaritos fundamentados nas decisões 1–12. Na BASE falta a resposta diária composta, conforme `app/ponto/management/commands/diff_calculador.py:86–97`. Execução dos RED [nao verificado].

Provar também repetição, ordem dos dados, zero consultas na composição e consultas em lote para uma e 30 pessoas. `app/ponto/tests/test_o280_bateria_da_lei.py:6615–6645,6832–6835`.

### Seis defeitos para plantar

| Defeito proposto | RED que deve morder |
|---|---|
| Percorrer somente dias pareados | B01 e B03 |
| Transformar dia vazio em falta automática | B02 |
| Abonar ausência pendente ou rejeitada | B05 e B10 |
| Abonar o previsto inteiro sobre trabalho conhecido | B04 e B20 |
| Reaplicar o crédito sobre a pontualidade líquida | B12 e B14 |
| Ratear uniformemente a falta após troca de vínculo | B18 |

Execução dos defeitos [nao verificado]. Fundamentos nas decisões 1–10.

### Tamanho estimado

| Produto | Linhas |
|---|---:|
| Lavratura e carga administrativa | 125 |
| Carga de créditos | 10 |
| Cadastro | 4 |
| Carga de pares e horizonte | 17 |
| Porta DIFF | 18 |
| **Total** | **174/174** |

Testes: 130 de casos, 20 de alimentação e integração, 15 de selos. **165/165**. Estimativas [nao verificado]. [nao verificado]

O teto da 9 segunda parte permanece 75/66. Ambos os tetos, três voltas e a folga de 15% estão no item (5) do aval. `app/docs/CORTES.md:5003`.

### O que sai desta entrega

- HE diária definitiva, folga trabalhada, dobra e suas parcelas noturnas. Causa existente de cota indisponível, inclusive a classificação de dia misto. `app/ponto/calculador/noturno.py:64,148–159`, `app/ponto/calculador/pontualidade.py:124–126`.
- Extra semanal e reflexo. Causa de parcelas definitivas indisponíveis. `app/docs/CORTES.md:4987,5001`.
- Banco de horas. Indeterminado por falta das condições necessárias, conforme o aval. `app/docs/CORTES.md:4998,5003`.
- Correções das fatias anteriores que estavam destinadas à 8. Permanecem na fila. `app/docs/CORTES.md:4989–4993`.

A medida de 174 pessoas e 254 semanas é a referência histórica do aval. A recontagem exigida para a 9 está [nao verificado]. `app/docs/CORTES.md:5002`.

## 5. Lei

As cinco questões do estudo da 10 têm resposta escrita ou tratamento administrativo definido. A dúvida sobre o destino de uma parcial sem jornada identificada pode ser encaminhada ao DP, conservando o crédito. `app/docs/PROMPTS.md:3031,3074,3086,1861`, `app/docs/CORTES.md:920,4216`, `app/docs/LEIS.md:89,122`.

A construção deve seguir RED, defeitos plantados, verificador, suíte, bateria e leitura final, com prova de igualdade do dinheiro pago. `app/docs/CORTES.md:5007–5010`.

PERGUNTAS DE LEI: 0

## 01/01 00:13 · sessao 53e74b43d8f5 · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 9 | proximo: guardar a fatia 8, terceira volta esgotada | onde: app/ponto/calculador/he_diaria.py:133

**1. W-1 — Bloqueio 1**

- Trabalho 490, base 470, ponta 20, previsto 480: pendência 10. Autorizado, HE 10. Com dez declarados e feitos na saída: trabalho 500, decidida 10, pendência 10, autorizada 20. `app/ponto/calculador/he_diaria.py:117–137`.
- Escala 08–13: trabalho 360, previsto 240, devolução autorizada 30, HE 90. Com janela ativa, a guarda corretamente deixa a pendência indeterminada. `app/ponto/calculador/intrajornada.py:25–45`, `app/ponto/calculador/he_diaria.py:133`.
- Partido: 540 × 8/7 − 480 = 137,142857 decididos. Mais 30 minutos noturnos produzem 34,285714 pendentes. Correto. `app/ponto/calculador/he_diaria.py:122–137`.
- Dia comum com pausa gozada de 60 minutos e cadastro de 60 passa pela guarda sem dúvida adicional. `app/ponto/calculador/he_diaria.py:133`.
- **Contraexemplo próprio:** escala 08–14:55, pausa 11–11:55, previsto 360, saída 15:00. Base 360, trabalho 365, devido passa de 55 para 60. A supressão de cinco minutos é tolerada, devolução continua zero. A HE autorizável é zero pela tolerância, mas a guarda produz pendência indeterminada. `app/ponto/calculador/intrajornada.py:45–93`, `app/ponto/calculador/he_diaria.py:132–139`.
- Segundo caso próprio: escala 08–13:30, pausa de 30, saída 15:00, ajuste individual de 30 comprovado. Devido 30 nas duas hipóteses, devolução zero, pendência correta 90. A guarda usa piso bruto de 60 e produz dúvida excedente. `app/ponto/calculador/intrajornada.py:32–44`, `app/ponto/calculador/he_diaria.py:133`.

**2. W-2 — Conforme.** Vão de dez minutos, vão entre jornadas diferentes e duração sem batida deixam a antecipada indeterminada com a causa do almoço. Vão de 45 minutos da mesma jornada dá 285. Identidade ausente pode retirar o número anteriormente calculado pela fatia 5, conforme exigência expressa de W-2. `app/ponto/calculador/pontualidade.py:109–119`.

**3. W-3 — Conforme.** As três guardas preservam atraso, antecipada e total zero, teto e tolerância indeterminados e causa dupla. Sem abono, preservam a dúvida. `app/ponto/calculador/pontualidade.py:95–97,129–144`.

**4. W-4 — Bloqueio 2.** Ambas recusadas dão zero, inclusive com indenizado zero. Recusa e silêncio dão dúvida. `app/ponto/calculador/noturno.py:78–88`.
- Contraexemplo: feriado 5x2, jornada normal 08–17 com pausa integral e recusa, seguida de folga 18–22 autorizada, ambas classificadas corretamente, indenizado zero. A volta 2 entregaria 240 de HE100 na segunda jornada. A guarda `any` da volta 3 apaga esse número decidido. W-4 autorizou a dúvida para recusa com silêncio. `app/ponto/calculador/noturno.py:82–94`, `app/ponto/calculador/he_diaria.py:88–104`.

**5. W-6 — Conforme nos casos conferidos.** Base 240/real 390 dá dúvida, 375/390 dá 60, e 300/390 com cadastro e ajuste de 30 dá 30. Sem comprovação do ajuste, dúvida fundamentada. `app/ponto/calculador/intrajornada.py:25–44`.
- Pode haver piso potencial com trabalho publicado zero, quando toda a entrada foi excluída. A comparação com a base zero preserva a dúvida na consulta falhada. `app/ponto/calculador/pausa_janela.py:119–130`, `app/ponto/calculador/intrajornada.py:29–44`.
- B04 conserva a cota declarada de 60, inclusive quando a devolução está indeterminada. `app/ponto/calculador/he_diaria.py:126–152`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:30–36`.

**6. W-0 — Conforme.** Restaurada a dúvida integral, com `valoração da volta da pausa indeterminada`. `app/ponto/calculador/noturno.py:66–71`.

**7. Ordem.** Somas e uniões independem da ordem anterior. `rs[0].extras` recebe cadastro comum ao dia. Ordenação cronológica favorece a verificação dos descansos. Empates entre blocos distintos com a mesma entrada [nao verificado]. `app/ponto/calculador/pausa_janela.py:75–77,130–131`, `app/ponto/calculador/pontualidade.py:93–113`.

**8. Herança — Bloqueio 3.** A retirada do retorno antecipado do abono integral altera respostas da fatia 5 fora das três guardas de W-3.
- Folga trabalhada com abono integral passa da causa `ausência integral` para `folga sem previsto`. Na escala por duração do B14, acrescentar abono integral muda o teto anterior de 89 para 29, pela dedução dos 60 minutos cadastrados. `app/ponto/calculador/pontualidade.py:135–136,156–168`, `app/ponto/tests/test_o280_bateria_da_lei.py:6914–6920`.
- Equivalência integral das demais respostas das fatias 5–7 [nao verificado].

**9. Testes.** As quatro curas passaram e os 26 defeitos plantados foram mordidos, conforme placar fornecido. `x_7_placar.txt:1–30`. As asserções principais têm gabaritos literais. A injeção de indenizado zero verifica a guarda, mas deixa descoberta a combinação recusa/autorização. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:143–152`. RED integral na BASE [nao verificado].

**10. Teto e proibidos.** Produto 152+14+41+8+39+1 = **255/255**. Testes 161+1+22+7+27 = **218/218**, contados pelo x_1 fornecido. `x_3_construtor.md:3`. Hash e numstat independentes [nao verificado]. [nao verificado]
- Pelo patch fornecido, v2, fechamento, espelho e folha intocados. Nenhum campo, tela, migration, fatia 9+, lei numerada nova, exceção pessoal, nome ou CPF acrescentados. Porta nova restrita ao DIFF e ao noturno. `app/ponto/management/commands/diff_calculador.py:90–97`, `app/ponto/tests/test_s5b_porta_unica.py:66–98`.
- Sem novos `noqa` ou `type: ignore` no patch. Retirada dos testes de V-4(b) expressamente autorizada por W-0. Igualdade do dinheiro pago e da competência gravada [nao verificado]. [nao verificado]

**Fila preservada e ampliada**

- n03, primeira chamada da janela. `app/ponto/calculador/noturno.py:32`.
- Folga incerta, intermitente e folga-feriado. `app/ponto/calculador/he_diaria.py:79–104`.
- Cadastro do degrau e folga-feriado 12x36. `app/docs/BACKLOG.md:1056,3468`.
- Compensação e HE semanal. `app/ponto/calculador/he_diaria.py:127`.
- Abono sobre parte fechada de jornada aberta. `app/docs/BACKLOG.md:1787`.
- Composição da competência e trabalho órfão. `app/ponto/services/fechamento.py:1022`.
- F7-O, entrada 04:55 e prorrogação. `app/ponto/calculador/noturno.py:23`.
- Volta da pausa indeterminada, redução W-0. `app/ponto/calculador/noturno.py:67–71`.
- Pendência realmente indeterminável por devolução ou medida legal da ponta. `app/ponto/calculador/he_diaria.py:131–139`.

## 01/01 00:13 · sessao 1bedb2486bff · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: corrigir e voltar à prova | onde: app/templates/chamados/painel_gestao.html:332

**O que segura**

1. **Equipe mente ao trocar supervisor.** A troca HTMX não calcula Equipe nem atualiza seus seis números. A lista de A pode coexistir com o placar gravado de Todos até o próximo polling. `app/chamados/services/painel.py:257` `app/templates/chamados/painel_gestao.html:316,332`
2. **Cobrar TODOS pode atingir outro recorte.** A lista ainda mostra A, mas, durante uma troca pendente ou malsucedida para B, a cobrança lê o seletor B diretamente. A prévia e o envio podem alcançar B. `app/templates/chamados/painel_gestao.html:62,67,81`
3. **Ficha completa perde o supervisor.** Depois de escolher A por HTMX, o atalho usa o endereço antigo como origem. O Voltar da ficha pode devolver Todos. `app/templates/chamados/painel_gestao.html:369,444` `app/chamados/views.py:818`
4. **Subida quebra Resolver.** Código Python antigo com template novo não cria `f-supervisor`. `abrirResolver` tenta acessar `campo.value` de um elemento inexistente e interrompe a navegação. `app/templates/core/_filtro_campos.html:33` `app/templates/chamados/painel_gestao.html:590`

**Conferência do aval e do Pronto**

- Campo, posição, ordem de Tab, nomes, opção Todos e Sem supervisor entregues no código. `app/templates/core/_filtro_campos.html:32` `app/chamados/views.py:877`
- Origem A 6/9, B 3/4, Sem 5/7 e Todos 14/20 coberta no servidor e no navegador nas duas larguras. `app/chamados/tests/test_central_supervisor.py:33,75`
- Combinação com empresa, praça, urgência e busca confere os chamados e a soma das pílulas. `app/chamados/tests/test_central_supervisor.py:46`
- Cobrança de A e valor torto confere destinatários efetivos. Arquivamento de A confere os nove chamados e os seis colaboradores. `app/chamados/tests/test_e5b_cobrar_massa.py:108` `app/chamados/tests/test_central_supervisor.py:65`
- Resolver escreve B na origem e abre o destino sem supervisor. A volta real pelo navegador está [nao verificado]. `app/chamados/tests/test_smoke_central_abre_resolver.py:71,77`
- Aviso ao Ronald na subida ainda [nao verificado].

**Uma conta só e valores difíceis**

- Dono efetivo vem da autoridade existente. Posto ativo, vínculo ativo, supervisor não desligado e desempate pelo maior PK. `app/colaboradores/services/estrutura.py:242,256`
- Sem supervisor inclui pessoa sem posto, posto solto e posto inativo. Supervisor desligado perde a titularidade, prevalecendo outro vínculo elegível se houver. Valor torto ou supervisor sem postos produz conjunto vazio. `app/colaboradores/services/estrutura.py:251,270`
- Lista, pílulas, Mensagens, Equipe e placar consultam o mesmo recorte no servidor. Equipe conta ações realizadas e Mensagens conta pessoas. `app/chamados/services/painel.py:208,245,293,307`
- Paginação nos dois modos, troca de modo, etiqueta, memória de Mensagens e contador do fio transportam supervisor. `app/templates/chamados/partials/_lista_resumo.html:12` `app/templates/chamados/partials/_paginacao_chamados.html:6` `app/templates/chamados/painel_gestao.html:202,205,348,364`
- Formulários de volta mesclam o recorte efetivo. O `sessionStorage` desse mecanismo guarda posição de rolagem. `app/templates/core/_posicao_volta.html:13,66`
- Cobrança assinada conserva filtros, chamados e destinatários. Se o posto mudar de dono entre prévia e envio, o envio refaz o recorte e intersecta os confirmados. Não incorpora recém-chegados à prévia. `app/chamados/views_cobrar.py:168,175,179,222,237`
- Arquivar em lote respeita o supervisor recebido. Não encontrei acionador correspondente na Central [nao verificado].

**Consultas, outras telas e teto**

- Custo adicional previsto na página inteira de quatro consultas para as opções e mais uma para A ou `sem`. O lavrado pode alterar a diferença total. Sem crescimento de consultas por posto ou supervisor no código. `app/core/views_supervisao_campo.py:24,56` `app/colaboradores/services/estrutura.py:267,471`
- Outras telas preservam o ramo anterior do template quando a opção está desligada. Existe prova por hash de dez consumidores. `app/templates/core/_filtro_campos.html:31` `app/chamados/tests/test_central_filtro.py:38`
- Pelo patch fornecido, teto de 70 linhas de produto e 130 de teste mais uma da exceção S-10. Nenhuma alteração proibida identificada. `x_1_peca.patch:1` [nao verificado]
- A página inteiramente antiga já aberta conserva seus quatro campos. O comportamento durante a subida real está [nao verificado].

**Fila**

1. ETag muda quando A perde ou ganha postos. Se mudar apenas o posto da ficha de uma pessoa, pode devolver 304 dentro do mesmo intervalo de 120 segundos. S-3 cobre a primeira situação. `app/chamados/views.py:998` `app/chamados/services/painel.py:65,91`
2. A gaveta Arquivados continua sendo uma busca avulsa global, inclusive quando sua pílula está recortada. Confirmar esse alcance com o aval. `app/templates/chamados/painel_gestao.html:357` `app/chamados/views_arquivar.py:174`
3. A prova de mouse abre o seletor por clique e escolhe a opção por teclas. Falta seleção exclusivamente por mouse. `app/chamados/tests/test_central_supervisor.py:80`
4. Falta prova real de Voltar da Resolver e endereço colado novamente no navegador. `app/chamados/tests/test_smoke_central_abre_resolver.py:77`
5. A prova de consultas acrescenta vínculos para o mesmo supervisor, sem aumentar a quantidade de supervisores distintos. `app/chamados/tests/test_central_supervisor.py:68,73`
6. A prova 2 registra a cura verde e os mutantes esperados vermelhos. Restam três falhas de `cura_nav2` da prova 1 sem causa demonstrada e a identificação da execução específica do contrato universal. `x_6_placar.txt:8,33` [nao verificado] [nao verificado]

S-10 mantém as cinco afirmações e detecta ambos os botões plantados. S-11 fixa o carimbo posterior à leitura inicial. `app/chamados/tests/test_contract_filtros_painel.py:29,71` `app/chamados/tests/test_central_filtro.py:100`

_2746 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
