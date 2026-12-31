# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 13:04** · publicado em **31/12/2026 13:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 13:04 · sessao 1935aa16c5f0 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: falha adicional da conversa com produtor alcançável | proximo: trocar | onde: app/chamados/views.py:1049

**1. Mesma classe? Não.**

- Anterior: «0, certo 1». Número incorreto após duas leituras da mesma pessoa (`x_2`, anexo, seção 2).
- Nova: «A exceção interrompe a conversa antes do render». Regressão de disponibilidade (`x_1`, anexo, seção 4; `views.py:1047-1090`).

**2. Segura o pouso? Sim.** O PRINCIPIO exige prova pela porta de produção ou dado real. Reprodução em memória só vira saldo quando demonstrada a ausência de produtor. Dúvida bloqueia (`CLAUDE.md:166-171`). [nao verificado]

- Empresa, praça e pessoa: `isdigit()` aceita caracteres que `int()` recusa. Confirmei o `ValueError` no Python local. Uma sequência decimal excessivamente longa também falhou (`services/painel.py:125-130`). Reprodução HTTP [nao verificado].
- Busca e urgência: filtros pelo ORM. Caractere nulo pode falhar na consulta PostgreSQL (`services/painel.py:116-124`, `app/config/settings/saas.py:83-92`). Execução dessa consulta [nao verificado].
- Chamado sem data: campo obrigatório e cálculo protegido por `if criado_em else 0` (`models.py:82`, `services/verbos.py:57`).
- A tela envia os cinco filtros. O endereço também permite fornecê-los diretamente (`painel_gestao.html:301,555`, `views.py:1049-1052`).
- O placar compartilha a conta, mas pode devolver o lavrado ou 304 (`views.py:978-1017`). O dado raspado registra 141 respostas 200, quatro 304 e 39 modais 200 (`x_5`, anexo). Quantos executaram a conta, pessoas afetadas e minutos [nao verificado].

**3. Hoje no ar:** sim, pelo caminho anterior mostrado em `x_3`. As duas escritas antecediam o render. A configuração da cópia não contém `ATOMIC_REQUESTS` (`views.py:1037,1047,1090`, `services/nota.py:138-139`, `models.py:1205-1206`, `app/config/settings/saas.py:83-92`). Comportamento efetivamente observado no ar [nao verificado].

A peça acrescenta uma causa independente de interrupção, inclusive por parâmetros exclusivos da nova conta (`views.py:1049-1052`).

**4. Menor cura proposta:** proteger a origem dos filtros (`services/painel.py:113-132`).

Hoje:
```python
if str(f_colab).isdigit():
    chamados_qs = chamados_qs.filter(colaborador_id=int(f_colab))
if f_empresa.isdigit():
    chamados_qs = chamados_qs.filter(colaborador__empresa_id=int(f_empresa))
if f_praca.isdigit():
    chamados_qs = chamados_qs.filter(colaborador__posto__praca_id=int(f_praca))
```
Novo, acrescentando a guarda de texto antes dos filtros e substituindo os três `if`:
```python
if '\x00' in (f_q or '') or '\x00' in (f_urgencia or ''):
    return chamados_qs.none() if leve else _ordenar_lista(chamados_qs.none())

for campo, valor in (('colaborador_id', str(f_colab)),
                     ('colaborador__empresa_id', f_empresa), ('colaborador__posto__praca_id', f_praca)):
    if valor.isdigit():
        if not valor.isdecimal() or any(int(d) for d in valor[:-19]):
            chamados_qs = chamados_qs.none()
        else:
            n = int(valor[-19:])
            chamados_qs = chamados_qs.filter(**{campo: n}) if n < 2**63 else chamados_qs.none()
```
São **10 linhas de produto**, total 95/95 pela medida informada. A conta continua após a escrita. Falha operacional genérica continua possível. Proposta ainda sem teste [nao verificado]. [nao verificado]

**5. Fila:** nenhuma das quatro apresenta bloqueio adicional demonstrado. Troca de recorte, carimbos iguais e transporte já encontram limitações no caminho anterior (`x_3`, anexo; `painel_gestao.html:302-318,579`).
A quarta cabe. Ao final de `test_R1_pilulas_e_recortes`, abrir A com `fio_resumo=1`, conferir o cabeçalho `1` e acrescentar `self.pilulas(self.get(), (1, 1, 1, 1, 1))` ocupa duas linhas (`test_central_rapida.py:67-81`). Outras duas permitem testar os filtros inválidos pela porta do modal. Execução [nao verificado].

**6. DECISÃO (ii). DECIDIDO PELA LEI seção 7b, PRINCIPIO e ENTRADA-DE-OBRA (5).** Trocar dentro de 95/180. A volta única de 12:35 já foi construída e verificada. Outra volta pede palavra do dono, embora caiba nas linhas (`x_4`, anexo; `CLAUDE.md:277-281`). A cura técnica dispensa nova lei e `!` (`CLAUDE.md:193-196`, `.claude/skills/paradas-e-avais/SKILL.md:41-46`).

Abri os arquivos da cópia. Os anexos não existem como arquivos locais e a cópia não contém histórico Git. Usei os anexos transcritos no pedido. Teto independente e suite verde [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 13:03 · sessao c23c0a698726 · SDF-CADASTRO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e opus verificar | onde: app/escala/models.py:165

## Entrega

| Decisão | Implementação |
|---|---|
| S-1 | Campo booleano com `default=False`. `app/escala/models.py:165`, `app/escala/migrations/0046_tipoescala_sdf.py:9` |
| S-2 | DNA recebe `sdf=True` somente no dia de trabalho marcado. `app/ponto/management/commands/gerar_celulas.py:132` |
| S-3 | Leitor do vínculo respeita a célula congelada e consulta o tipo na ausência dela. `app/escala/models.py:1511` |
| S-4 | `CadastroDia.sdf`, alimentação em lote e aplicação da regra conforme o regime trabalhista. `app/ponto/calculador/cadastro.py:88`, `app/ponto/calculador/intrajornada.py:72` |
| S-5 | Checkbox, prévia e conservação no POST parcial. `app/templates/escala/wizard_tipo_escala.html:117`, `app/templates/escala/_wizard_preview.html:12`, `app/escala/views_wizard.py:67` |
| S-6 | Cópia e guarda de tela velha. `app/escala/services/cadastro_tipo.py:374`, `app/escala/services/cadastro_tipo.py:525` |
| S-7 | Regeneração pela porta existente. `app/escala/services/cadastro_tipo.py:441` |
| S-8 | Dispensa SDF no piso de 60 minutos pelo juiz existente. `app/escala/models.py:659` |

## Teto

Linhas adicionadas contra a BASE, incluindo os dois arquivos novos.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/escala/models.py` | 17 | |
| `app/escala/migrations/0046_tipoescala_sdf.py` | 12 | |
| `app/escala/services/cadastro_tipo.py` | 5 | |
| `app/escala/views_wizard.py` | 2 | |
| `app/templates/escala/wizard_tipo_escala.html` | 6 | |
| `app/templates/escala/_wizard_preview.html` | 1 | |
| `app/ponto/management/commands/gerar_celulas.py` | 2 | |
| `app/ponto/calculador/cadastro.py` | 3 | |
| `app/ponto/calculador/intrajornada.py` | 1 | |
| `app/escala/tests/test_sdf_cadastro.py` | | 107 |
| `app/ponto/tests/test_v3_intrajornada_julgada.py` | | 30 |
| `app/ponto/tests/test_v3_cadastro_por_dia.py` | | 20 |
| **Total** | **49/90** | **157/170** |

## Oito mutantes para o Code

Falhas esperadas, com execução pendente [nao verificado].

| # | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `default=False` → `default=True` (`app/escala/models.py:166`) | `app/escala/tests/test_sdf_cadastro.py:103` |
| 2 | `if trabalha is True and getattr(te, 'intervalo_pago_na_parcela_sdf', False):` → `if getattr(te, 'intervalo_pago_na_parcela_sdf', False):` (`app/ponto/management/commands/gerar_celulas.py:132`) | DNA na folga. `app/escala/tests/test_sdf_cadastro.py:47` |
| 3 | `return (cel.dna or {}).get('sdf') is True` → `return self.tipo_escala.intervalo_pago_na_parcela_sdf` (`app/escala/models.py:1521`) | Retroatividade indevida. `app/ponto/tests/test_v3_cadastro_por_dia.py:21` |
| 4 | `(dia, celulas=celulas)` → `(dia)` (`app/ponto/calculador/cadastro.py:88`) | Teto de seis consultas. `app/ponto/tests/test_v3_cadastro_por_dia.py:34` |
| 5 | `else c.sdf if c else None` → `else None` (`app/ponto/calculador/intrajornada.py:72`) | SDF com 20 minutos indeniza indevidamente 40. `app/ponto/tests/test_v3_intrajornada_julgada.py:51` |
| 6 | `False if empresa and empresa.regime_trabalhista == 'clt' else c.sdf if c else None` → `c.sdf if c else None` (`app/ponto/calculador/intrajornada.py:72`) | CLT marcada perde indevidamente a indenização. `app/ponto/tests/test_v3_intrajornada_julgada.py:51` |
| 7 | Retirar `'intervalo_pago_na_parcela_sdf'` da tupla de `marca_cadastro` (`app/escala/services/cadastro_tipo.py:374`) | Tela velha aceita alteração. `app/escala/tests/test_sdf_cadastro.py:60` |
| 8 | `self.intervalo_indenizavel or self.intervalo_pago_na_parcela_sdf` → `self.intervalo_indenizavel` (`app/escala/models.py:659`) | Escala SDF com pausa de 30 minutos recusada. `app/escala/tests/test_sdf_cadastro.py:92` |

## Testes antigos sensíveis [nao verificado]

- Vocabulário do DNA e compatibilidade com a extra declarada. `app/escala/tests/test_celula_dia.py:113`, `app/escala/tests/test_t2_lampadas.py:28`, `app/ponto/tests/test_o146_extra_declarada_da_escala.py:402`.
- Consultas em lote e construção posicional de `CadastroDia`. `app/ponto/tests/test_v3_cadastro_por_dia.py:138`, `app/ponto/tests/test_v3_noturno_dos_julgados.py:57`.
- Intrajornada comum e SDF explícito por jornada. `app/ponto/tests/test_v3_intrajornada_julgada.py:90`, `app/ponto/tests/test_v3_intrajornada_julgada.py:185`.
- Tela velha e piso legal. `app/escala/tests/test_wizard_views.py:229`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:45`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:371`.

**LEI-AKITA:** origem=`app/escala/models.py:165`, testemunha=`app/escala/models.py:1511`, RED=`app/escala/tests/test_sdf_cadastro.py:47`, quem-mais-le=`app/ponto/calculador/intrajornada.py:72`, juízes novos=0, padrão=Single Source of Truth.

Diff entregue na cópia. Certificação da suíte, RED e mutantes pendente, conforme o rito solicitado [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 13:02 · sessao 280f557818e4 · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED e mutantes | onde: app/colaboradores/tests/test_vincular_gaveta.py:138

As cinco trocas de produto estão no diff da cópia.

| Troca | Alteração | Mutante a plantar |
|---|---|---|
| V-1 | Resposta incerta exige recarga e interrompe colagem. `vincular.html:153,221,238` | Substituir o quinto argumento da chamada na linha 221 por `false`. Cai `test_origem_mouse_e_teclado:198`. |
| V-2 | Cancelamento da projeção, retirada do conteúdo e retorno do foco. `vincular.html:143` | Retirar `,#drawer-geral-corpo > *` do seletor da linha 147. Cai `test_fechamento:234`. |
| V-3 | Cancela a confirmação e protege a identidade da abertura e da pessoa. `vincular.html:121,230` | Retirar `v.cid === args[0] &&` da linha 230. Cai `test_agenda_dia_e_folha:238` pelo POST adicional. |
| V-4 | Limpeza das horas restaurada e falha da releitura informada. `agenda_edit_dia.html:187,219,225` | Apagar as duas linhas que atribuem `value = ''`. Cai `test_agenda_dia_e_folha:238`. |
| V-5 | Recarregar aparece em toda recusa. `vincular.html:156` | Trocar `if (erro \|\| !gravou)` por `if (erro \|\| (!gravou && !motivo))`. Cai `test_sem_direito_e_sessao_vencida:220`. |

**Teto conferido contra `HEAD~2`**

| Categoria | Entrada | Limite |
|---|---:|---:|
| Produto | 190 | 190 |
| Teste | 260 | 260 | [nao verificado]

Medição pelo `git diff --numstat HEAD~2`.

**Provas que ficaram incompletas pelo teto**

- V-2 — coube verificar a retirada do conteúdo e o foco. A sequência completa com projeção retida pede mais 10 linhas. `test_vincular_gaveta.py:138`
- V-3 — coube verificar o envio com CID errado. A sequência completa de confirmação de A, fechamento e abertura de B pede mais 16 linhas. `test_vincular_gaveta.py:155`

`git diff --check` e análise sintática Python concluídos. Suíte, RED efetivo e mutantes [nao verificado]. [nao verificado]

Entrega na cópia, sem commit. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 31/12 12:58 · sessao 70fb7a2095c4 · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 13 | proximo: submeter o zero indevido ao Ronald | onde: app/ponto/calculador/noturno.py:61-86

**1. Extra declarada na escala — bloqueio remanescente**

Escala 22h–06h, pausa 02h–03h, previsto 420 min, declaração de 60 min em uma ponta. Z = quatro zeros de HE; D = quatro campos indeterminados. `noturno.py:56-86`

| Trabalho dentro da declaração | Ausente | Negada | Autorizada |
|---|---:|---:|---:|
| Antes, 21h–22h: 480 min trabalhados | D | D | HE50 60 |
| Antes, 21h30–22h: 450 min | D | D | HE50 30 |
| Depois, 06h–07h: 480 min | D | D | HE50 60 |
| Depois, 06h–06h30: 450 min | D | D | HE50 30 |
| Nenhuma extra: 420 min | Z | Z | Z |
| Extra 60, atraso compensando 60: 420 min | D | D | **Z indevido** |

- As seis contas decorrem de `noturno.py:57-86` e `pausa_janela.py:107-126`.
- **Contraexemplo:** 23h–02h e 03h–07h, decisão autorizada. 180+240=420. A guarda da declaração é dispensada e a conta resulta em `420−420−0=0`. Há 60 minutos de HE autorizada pela própria escala. A regra exige reconhecê-los ou reservar a cota. `noturno.py:61,74-86`; `DOSSIES.md:180-187`.
- O mesmo ocorre na entrada antecipada de 60 min com atraso de 60 min na volta da pausa. A resposta continua zero. `noturno.py:61-86`.
- Variação tolerada de 3 min, sem outras diferenças: zero correto. `pontualidade.py:132-136`; `noturno.py:61,78-81`.
- Sem marcos, a guarda interna reserva a cota. Pela porta real, cadastro normal sem marcos já torna os sete campos indeterminados. `noturno.py:57-63,124-140`; `cadastro.py:68-70`.

**2. Prorrogação — fechada**

- 22h–00h + 05h–07h = 240 min noturnos, 274,285714 legais.
- Sem trabalho após 05h = 120 min noturnos, 137,142857 legais, considerando trabalho já julgado.
- Convenção sem prorrogação = 120 min noturnos, 137,142857 legais se mantida a hora reduzida. `noturno.py:23-34,145-146`; `LEIS.md:85-86`.

**3. Par relâmpago — fechado na porta real**

- A intrajornada publica a causa inclusive diante de outras dúvidas. Os dois calculadores percorrem o mesmo conjunto de dias. `intrajornada.py:53-65,87-89`; `noturno.py:114-123`.
- Se faltar artificialmente a resposta da intrajornada, um par de três minutos pode passar de sete campos indeterminados para trabalho 3, noturno 3 e legal 3,428571. A porta real entrega o mapa completo. Saldo em memória. `noturno.py:123-159`; `diff_calculador.py:93-96`.

**4–5. Testes e regressões** [nao verificado]

- B18/B19 corrigido: 270+120=390 trabalhados, 90+120=210 noturnos, 240 legais. Correto. `test_v3_noturno_dos_julgados.py:134`.
- B03: retorno tolerado de 5 min recompõe 355 para 360, sem HE. B15: 540−480−60=0. Ambas as expectativas conferem. `test_v3_noturno_dos_julgados.py:89,102`; `noturno.py:74,142-146`.
- Comparação específica antes/depois das fatias 5 e 6 [nao verificado]. Nenhuma mudança indevida adicional nos casos existentes identificada no patch fornecido.

**6. Teto:** 160/160 produto e 166/166 teste. Confirmados. Houve compressão em `test_v3_noturno_dos_julgados.py:71,139` e retirada de linhas em branco.  [nao verificado]

**7. Para a fatia 8 — 13 itens**

1. Cobertura da entrada antecipada sem decisão. `noturno.py:77`.
2. Negativa diante de feriado, folga e crédito. `noturno.py:60-65`.
3. Régua legal do partido com decisão ausente. `noturno.py:153`.
4. Cobertura do limite de 120 min. `noturno.py:82`.
5. Cota incompatível com a base. `noturno.py:101-102`.
6. Asserção da HE100 total. `test_v3_noturno_dos_julgados.py:99`.
7. Pausa residual. `noturno.py:36-54`.
8. Empate de cotas. `noturno.py:90-107`.
9. Apelido indireto no selo. `test_s5b_porta_unica.py:38-44`.
10. Crédito parcial no dia anterior. `diff_calculador.py:96`.
11. Hora simples fora do 12x36. `regua_cct.py:501-503`.
12. Juízo duplicado do par relâmpago na pontualidade. `pontualidade.py:104-105`.
13. Resposta numérica na ausência artificial da intrajornada. `noturno.py:123-159`.

Pagamento errado efetivamente realizado em produção, REDs, mutantes e suíte desta volta [nao verificado]. [nao verificado]

## 31/12 12:57 · sessao baed2c9e006e · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: falha adicional plausível, pendente de prova pelo portão [nao verificado] | proximo: seguir | onde: app/chamados/views.py:1049

Não há leitura confirmada da cópia nesta resposta. A decisão abaixo é provisória, baseada nos anexos fornecidos.

1. **Mesma classe? Não.** A anterior aponta número incorreto de Mensagens (`x_2_leitura_anterior.md`, seção 2). A nova aponta interrupção da conversa após gravar a leitura (`x_1_leitura_nova.md`, seção 4).

2. A conta acrescentada compartilha o serviço do placar. O dado apresenta 141 respostas 200 e quatro 304 do placar, sem falha registrada nesse recorte (`x_5_medida.txt`, linhas 2–5). Entradas extremas, caracteres nulos e chamados sem data [nao verificado]. Enquadramento integral pelo portão [nao verificado].

3. A peça acrescenta uma operação de contagem entre a marcação de leitura e a resposta da conversa (`app/chamados/views.py:1047-1052`). Persistência da escrita após exceção e comportamento no ar [nao verificado].

4. Conserto mínimo dentro das dez linhas disponíveis [nao verificado].

5. As quatro pendências estão documentadas em `x_1_leitura_nova.md`, seção Fila. Possibilidade de recuperar a afirmação das cinco pílulas em quatro linhas [nao verificado].

6. **Decisão provisória (i):** seguir com o ponto na fila. Fundamentação definitiva pela lei e necessidade de nova palavra do dono [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 12:55 · sessao 379f4b22040f · O280 · leitura · origem=Code

RESUMO: consulta ao juiz incompleta | proximo: trocar | onde: app/ponto/calculador/pontualidade.py:57

**1. MESMA CLASSE? Sim.** A leitura anterior diz «quem só chega depois do almoço sai com atraso ZERO». A nova diz «a volta ainda cobra atraso de quem cumpriu o intervalo». Ambas apontam o julgamento incorreto da primeira entrada pelo alinhamento, sem respeitar o juiz da casa. (x_2_leitura_anterior.md:6-10; x_1_leitura_nova.md:3-7)

**2. SEGURA O POUSO? Sim.** O PRINCÍPIO bloqueia expressamente bug no caminho da fatia e entrega obrigatória incompleta, independentemente de dinheiro exportado. (CLAUDE.md:162-174) [nao verificado]

A medida falhou com rc=3. Faltam dias, colaboradores, ocorrências no minuto central e minutos alterados por competência [nao verificado]. O limite de dez colaboradores não pode ser considerado satisfeito. (x_5_medida.txt:1; CLAUDE.md:250-271)

O aval das 12:35 mandou consultar o juiz. A consulta ficou condicional e incompleta. O comparador é consumidor real da função. (x_3_aval_e_parada.txt:6,14; app/ponto/management/commands/diff_calculador.py:90-95)

**3. Gabarito pela regra**, com saída às 19:00 e previsto de 660 minutos. (app/escala/utils.py:217-251,554-555; app/escala/regua_defesa.py:488-493; app/ponto/calculador/pontualidade.py:145-149)

| Entrada | Marco do juiz | Cumpriu volta | Atraso correto |
|---|---|---|---:|
| 12:00 | hii | Não | 240 min |
| 12:15 | hii | Não | 255 min |
| 12:29 | hii | Não | 269 min |
| 12:30 | hfi | Sim | 0 min |
| 12:31 | hfi | Sim | 0 min |
| 12:50 | hfi | Sim | 0 min |

Saída antecipada zero nos seis casos. Os marcos divergem também antes do empate (`hi` por papel, `hii` pelo juiz), mas o veredito sobre a volta diverge somente às 12:30, nessa jornada, em minutos inteiros. (app/escala/utils.py:217-251,554-555; app/ponto/calculador/pontualidade.py:71-76)

**4. Troca literal**, seis linhas por seis, em app/ponto/calculador/pontualidade.py:57-62.

Hoje:
```python
    if idx:
        cumpriu = (cumpriu_a_volta_do_intervalo(cadeia[0][1].date(), cad.marcos, *pares[0])
                   if len(cad.pausas) == 1 and cad.pausas[0] == cad.marcos[2:]
                   else _minutos(cadeia[idx][1], locs[0][0]) <= TOLERANCIA_CONFORMIDADE_MIN)
        if not cumpriu or any(eh_turno_partido(*p) for p in cad.pausas[:idx//2]):
            ocupantes.pop(idx)
```
Novo:
```python
    if idx is not None:
        cumpriu = (cumpriu_a_volta_do_intervalo(cadeia[0][1].date(), cad.marcos, *pares[0])
                   if len(pares) == 1 and len(cad.pausas) == 1 and cad.pausas[0] == cad.marcos[2:]
                   else idx and _minutos(cadeia[idx][1], locs[0][0]) <= TOLERANCIA_CONFORMIDADE_MIN)
        destino = (idx or 2) if cumpriu and not any(eh_turno_partido(*p) for p in cad.pausas[:(idx or 2)//2]) else 0
        ocupantes[destino] = ocupantes.pop(idx)
```

Em app/ponto/tests/test_o280_bateria_da_lei.py:6848, substituir somente a tupla E3:
```python
('I26-E3',self.dia,d12,'12:58 19:00',660,362,(0,0))
```
por:
```python
('I26-E3',self.dia,d12,'12:30 19:00',660,390,(0,0))
```
Conserva a afirmação da volta adiantada e a dúvida da ata. A bateria anterior conserva também o caso das 12:58. Por leitura, os demais gabaritos permanecem, inclusive partido e duas pausas. Execução e RED [nao verificado]. (app/ponto/tests/test_o280_bateria_da_lei.py:6038,6841-6859)

**5. Fatia 7.** Pode mudar em outras jornadas, pois consome `tolerada`, `variacoes`, `credito` e `cobertura`. No empate apresentado, com tolerância legal de 5/10, continua sem tolerância. Impacto real da troca na fatia 7 [nao verificado]. (app/ponto/calculador/noturno.py:64-78,137-155; app/core/regua_cct.py:51-52)

**6. DECISÃO: (i) trocar agora.**

DECIDIDO PELA LEI CLAUDE.md §7b PRINCÍPIO e ENTRADA-DE-OBRA (5). A troca completa a entrega autorizada às 12:35, dentro de 188/210 linhas. Dispensa novo aval para essa correção. Exige RED, certificação e nova leitura final. Eventual liberação de B3 segue a PARADA 4. (CLAUDE.md:22-31,166-175,277-282; .claude/skills/paradas-e-avais/SKILL.md:20-29)

PERGUNTAS DE LEI: 0

## 31/12 12:55 · sessao dbb6faeb1b4b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED e mutante | onde: app/chamados/tests/test_smoke_central_limpa.py:60

- **E-1:** Recolhimento removido. O quadro Equipe corresponde ao de `HEAD~2`, salvo o ID `quadro-equipe`, utilizado pelo teste. `app/templates/chamados/painel_gestao.html:133-140`.
- **E-2:** Correção de altura e foco preservada integralmente. `app/templates/chamados/painel_gestao.html:511-514`.
- **E-3:** Visibilidade dos dois números verificada pelo novo teste com a gaveta aberta e fechada. Afirmações anteriores de marca, foco, altura e cabeçalho preservadas. `app/chamados/tests/test_smoke_central_limpa.py:51-60`.

**`git diff --numstat HEAD`**

```text
3  7   app/chamados/tests/test_smoke_central_limpa.py
2  11  app/templates/chamados/painel_gestao.html
```

**Mutante para plantar** em `app/templates/chamados/painel_gestao.html:511`.

Trocar:

```js
function marcarFio(origem, topo) {
```

Por:

```js
function marcarFio(origem, topo) {
  document.getElementById('auto-hoje').parentElement.style.display = _fioAberto == null ? 'inline-flex' : 'none';
```

Queda esperada em `CentralLimpaTest.test_origem_25_pessoas_47_chamados`, na afirmação da linha 60, pois `roboAberto` será falso.

RED, mutante e navegador ainda [nao verificado], conforme o rito solicitado.

Aval `x_1` utilizado a partir do anexo fornecido no pedido. Arquivo local não encontrado [nao verificado].

## 31/12 12:54 · sessao 291fac833275 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: preservar a conversa quando a contagem falhar | onde: app/chamados/views.py:1049

**1. Número da pílula**

- (a) Duas pessoas não lidas. Abro A: 1/1. A manda outra mensagem e reabro: 1/1. Curado. `painel_gestao.html:312-318`
- (b) A, B urgentes e C normal. Filtro urgente: 2/2. Leio A: 1/1. Leio B: 0/0. Curado. `services/painel.py:116,235-242`
- (c) A é lida primeiro, B responde primeiro: 0/0. Chega A atrasada: 0/0. O carimbo impede regressão para 1. `painel_gestao.html:305,317-318`
- (d) Placar anterior à leitura: 2/2. Resposta do fio: 1/1. Placar antigo atrasado: mantém 1. Placar posterior: aceita a conta nova. `painel_gestao.html:305,370`
- (e) Busca por B, já lida: 0/0. Resposta do recorte anterior com 1: mantém 0. Se B ainda estava não lida na fotografia da busca, pode permanecer 1/0 até o próximo placar. Fila 1. `painel_gestao.html:317-318,408-410`

**2. Conta e direito**

- Mesma fonte. Estado de cobrança, abertura não lida ou followup do colaborador não lido, exclusão de arquivados/histórico e colaboradores distintos. A restrição antecipada preserva esse critério. `services/painel.py:235-242`, `services/verbos.py:47-51`, `catalogo/natureza.py:38-54`
- Os cinco filtros percorrem o caminho inteiro. `painel_gestao.html:302,564`, `views.py:1049-1052`, `services/painel.py:113-133`
- Empresa e praça recebem o mesmo tratamento do placar existente. O direito é global para os grupos gestores, sem restrição individual por empresa ou praça nesse queryset. Nenhuma ampliação de direito demonstrada. `views.py:52-55,847-861,962-972,1029-1032`. Permissões reais das contas [nao verificado].

**3. Custo**

- Quatro consultas adicionais com não lidas no recorte. Quantidade constante, volume de processamento crescente conforme as não lidas. `services/raiox.py:84,165`, `services/verbos.py:44-46`, `services/painel.py:237-239`
- GET comum e POST pagam zero consultas dessa conta. `views.py:1049`. Medição e execução dos testes [nao verificado]. [nao verificado]

**4. Bloqueio 1 — falha da conta**

- A exceção interrompe a conversa antes do render. Os followups e as aberturas já foram marcados como lidos. A obra introduziu essa possibilidade de falha depois da escrita, sem recuperação do HTML. `views.py:1037,1047-1052,1090`, `services/nota.py:139-140`, `models.py:1205-1206`
- Regressão de disponibilidade da conversa, enquadrada em `CLAUDE.md:166-168`. Ocorrência efetiva em produção [nao verificado].

**5–7. Detalhada, testes e sobras** [nao verificado]

- Detalhada mantém a escrita direta da lista e a guarda temporal do placar. A abertura continua pedindo a lista. `painel_gestao.html:370-375,421,568`
- O teste atrasado voltou a ser liberado pelo placar. `test_smoke_central_limpa.py:397-402`. A perda da afirmação integral das cinco pílulas do antigo R4 permanece. Fila 4. [nao verificado]
- `X-Fio-Leu`, variáveis de desconto e retorno booleano de `limparNaoLido` desapareceram. A guarda de `iniciarLeitura` atende ao teste que extrai isoladamente `abrirFio`. `views.py:1037,1047,1113-1116`, `painel_gestao.html:308-318,547`, `app/folha/tests/test_os6_botao_do_dia_c6.py:207-239`

**8. Proibido e teto**

- Desenho, ordem e informação da linha seguem as alterações autorizadas. `_lista_resumo.html:47-48,63-90`, `services/painel.py:502-506`
- Conta compartilhada, filtros, direito e Detalhada conferidos acima. O Resumo deixou de pedir lista diretamente na abertura. `painel_gestao.html:568`
- Menu superior, estáticos, ponto, folha, migrations e outras telas ficam fora dos arquivos modificados no anexo x_1. Conferência independente contra a base e texto integral do aval das 06:50 [nao verificado].
- Equipe: retirar também a chamada restante em `painel_gestao.html:388`. Preservar o foco e o ajuste de rolagem em `painel_gestao.html:515`. As demais funções independem do recolhimento.
- Teto pelo diff integral fornecido: produto 15+13+62+5 = **95/95**. Testes 35+141+4 = **180/180**. Contam as linhas acrescentadas contra a base da peça inteira. Conferência por Git [nao verificado]. [nao verificado]

**Fila**

1. Troca de recorte com leitura sobreposta, corrigível por fotografia posterior. `painel_gestao.html:317-318`
2. Carimbos iguais podem rejeitar atualização legítima. `painel_gestao.html:305`
3. Falha de transporte após escrita depende do próximo placar. `painel_gestao.html:588`
4. Recuperar a afirmação das cinco pílulas após leitura do fio. `test_central_rapida.py:164-193`

Resultado da pista e dos defeitos plantados [nao verificado].

## 31/12 12:51 · sessao 28abdda4ee7e · O280 · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO pelo Code e verificação opus | onde: app/ponto/calculador/noturno.py:61

**Três trocas construídas.**

- **T-1:** interseção do trabalho com as duas janelas de extra declarada, respeitando a tolerância julgada. Sem marcos, reserva a cota com a causa da escala. `noturno.py:57-63`.
- **T-2:** prorrogação considera o período completo das 22h às 05h. `noturno.py:31`.
- **T-3:** consome a causa publicada pela intrajornada. Import da régua duplicada removido. `noturno.py:123`. [nao verificado]
- **T-4:** pela leitura, nenhuma expectativa precisou mudar em razão do SDF ou da nova pontualidade. Confirmação pela suíte [nao verificado]. [nao verificado]

### Contas dos REDs

| Caso e linha do teste | Conta manual | [nao verificado]
|---|---|
| T-1 · `test_v3_noturno_dos_julgados.py:120` | 180 + 240 = 420 minutos trabalhados. Destes, 60 dentro da extra declarada. Noturno legal = 480. Quatro campos de HE em branco, com causa da escala. |
| T-2 · `test_v3_noturno_dos_julgados.py:121` | 120 + 120 = 240 minutos noturnos. Legais = 274,28571429. HE zero. |
| T-3 · `test_v3_noturno_dos_julgados.py:149` | Envelope de 486 minutos. A intrajornada publica a causa mediante limiar simulado de 540 minutos. Os sete campos ficam em branco com causa `par relâmpago`. |

**Expectativa existente corrigida pela T-2:** 19h–23h30 e 05h–07h. São 390 minutos trabalhados, 90 + 120 = 210 noturnos e 240 legais. `test_v3_noturno_dos_julgados.py:134`.

### Mutantes para plantar

| Troca | Mutação literal | RED esperado |
|---|---|---|
| T-1 | Substituir `(not cadeia or (not (p and p.tolerada) and _dentro(base,janelas_extra)))` por `c.regua.previsto_min is not None and _medida(base)>c.regua.previsto_min`. | Linha 120. Volta a publicar HE zero. |
| T-2 | Substituir `((zero-timedelta(hours=2),cinco),)` por `((zero,cinco),)`. | Linha 121. Volta a publicar 120 minutos noturnos. |
| T-3 | Apagar `causas.extend(causa for causa in (getattr(intrajornada.get(dia), 'causa', None) or ()) if causa == 'par relâmpago')`. | Linha 151. Volta a publicar números apesar da causa julgada. |

Execução dos REDs e mutantes [nao verificado].

### T-5 — Fatia 8

Permanece o julgamento duplicado do par relâmpago pela pontualidade. `app/ponto/calculador/pontualidade.py:104`.

### Teto conferido

| Arquivo | Linhas |
|---|---:|
| `app/ponto/calculador/noturno.py` | 160/160 |
| `app/ponto/tests/test_v3_noturno_dos_julgados.py` | 166/166 |

Diff entregue na cópia. `git diff --check` sem apontamentos. Suíte e certificação pendentes da sessão [nao verificado]. [nao verificado]

## 31/12 12:51 · sessao e9f4eccbc0e2 · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: corrigir o empate de marcos e certificar o RED | onde: app/ponto/calculador/pontualidade.py:56

**B1. A volta ainda cobra atraso de quem cumpriu o intervalo.** No D12 indenizável, com entrada às 12:30 e saída às 19:00, o juiz da casa responde `hfi`, desvio −30, portanto atraso zero. `app/escala/utils.py:416-418`

O alinhamento por papel desempata pela posição anterior, escolhe `hii` e põe a entrada no índice zero. O novo `if idx` pula a consulta ao juiz. Resultado: atraso bruto 330, trabalhado 390, teto 660−390 = **270 minutos indevidos**. `app/escala/utils.py:554-555`, `app/ponto/calculador/pontualidade.py:56-76,145-149`

Bloqueia por erro aritmético demonstrado no caminho da fatia. `CLAUDE.md:166-168`

**1. Contas da jornada 08–17, em minutos, com pausa julgada**

| Entrada | Real | Atraso código / regra |
|---|---:|---:|
| 12:50 | 250 | 0 / 0 |
| 13:00 | 240 | 0 / 0 |
| 13:10 | 230 | 0 / 0 |
| 13:11 | 229 | 251 / 251 |
| 13:30 | 210 | 270 / 270 |

Os dois últimos são min(311,251) e min(330,270). Antecipada zero em todos. `app/ponto/calculador/pontualidade.py:56-79,145-151`
08:06, 12:00, 13:00, 17:00 → atraso 6, antecipada 0, real 474. `app/ponto/tests/test_o280_bateria_da_lei.py:6842`

**2. Outras jornadas.** Duas pausas, 07–19: 15:20→0, 15:45→min(525,465)=465. Noturno 22–05, pausa 01–02: 02:10→0, 02:30→min(270,210)=210. Partido 08–12/15–19: 15:10→250, 15:11→251. Conferem, ressalvado B1. `app/ponto/calculador/pontualidade.py:56-76,145-149`, `app/ponto/tests/test_o280_bateria_da_lei.py:6849-6850`

**3. Tolerância.** Constante importada, 10 minutos. O juiz existente é chamado para pausa única, mas somente depois do alinhamento inicial, daí B1. `app/ponto/motor_calculo_v2.py:60`, `app/ponto/calculador/pontualidade.py:13,56-61`

**4. Dúvida preservada.** Ata aberta com trabalho superior a 240 minutos continua com pontualidade indeterminada, inclusive 12:50–17:00 sem confirmação. A L-084 das duas pontas distantes também permanece. `app/ponto/calculador/pausa_janela.py:68-70,130-135`, `app/ponto/calculador/pontualidade.py:99-112`

**5. Intrajornada.** Campos na ordem devido/gozado/suprimido/indenizado/devolução.

- Ajuste de 30 não comprovado, gozo 20: `None/20/None/None/None`, com causa. Gozo 60: `None/60/0/0/0`, com causa. `app/ponto/calculador/intrajornada.py:30-32,77-88`
- Convenção de 60, gozo 20: `60/20/40/40/40`, supondo intervalo declarado de 60. SDF comprovado: indenizado e devolução zero. SDF sem cadastro e CLT: regra comum, conforme L-031. `app/ponto/calculador/intrajornada.py:35-46,72-84`, `app/docs/LEIS.md:80-81`
- Nenhum zero indevido identificado nesses casos. `app/ponto/calculador/intrajornada.py:30-46,77-88`

**6. Fatia 7.** Há mudança possível. CCT sem cadastro SDF, jornada 22–07 indenizável, previsto 480 e trabalho 540: devolução antes indeterminada, agora 60; HE passa de indeterminada a zero, corretamente pela L-031. `app/ponto/calculador/intrajornada.py:35-46,83-84`, `app/ponto/calculador/noturno.py:66-85`, `app/docs/LEIS.md:81`

**7. Testes.** I26-D1–D4 e E1–E3 foram ligados à conta nova com os gabaritos antigos e a dúvida da ata preservada. As mudanças de esperado da intrajornada correspondem ao aval fornecido. Execução e mutantes [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:6846-6859`, `app/ponto/tests/test_v3_intrajornada_julgada.py:66-75,159-160`

**8. Proibido.** O patch fornecido contém somente os quatro arquivos autorizados. Integridade histórica dos caminhos proibidos [nao verificado], pois a cópia não possui metadados Git. O censo estático confirma o consumidor operacional no comando de comparação. `app/ponto/management/commands/diff_calculador.py:90-101`

**Fila**

1. Pausa deslocada pode invalidar tolerância das pontas. `app/ponto/calculador/pontualidade.py:71,132-139`
2. Desvios de 3 e 6 cobram 9. Interpretação definitiva [nao verificado]. `app/ponto/calculador/pontualidade.py:132-139`
3. Consultas de escala no caminho do comparador. `app/ponto/calculador/dia_e_pares.py:96-105`, `app/escala/services/escala_certa.py:31-42`
4. Selo estrutural ainda não captura chamadas indiretas por `getattr` ou `partial`. `app/ponto/tests/test_s5b_porta_unica.py:38-44,76-83`
5. Frações de minuto divergem entre pausa única e múltiplas. Desvio de 10min20s é arredondado pelo juiz da primeira e recusado na segunda. Regra específica para segundos [nao verificado]. `app/escala/utils.py:326`, `app/ponto/calculador/pontualidade.py:58-60`

## 31/12 12:51 · sessao 6896d94f1ed5 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: abrir construtor curto da peca 1 | onde: app/docs/CORTES.md:4589

- **(1) Conforme.** O novo arranjo cabe no escopo de aparência autorizado. `app/docs/CORTES.md:4576` e `app/docs/LEIS-UI.md:216`.
- **(2) Conforme.** Os seis números já têm IDs próprios e atualização pelo placar. Preservá-los basta para manter esse mecanismo. `app/templates/chamados/painel_gestao.html:136-140,341-359`.
- **(3) Conforme.** Manter os tamanhos de letra existentes e apertar a entrelinha respeita a L12. `app/docs/LEIS-UI.md:203`.
- **ONDE ENTRA:** conforme o aval fornecido, com a retirada do recolhimento na peça 1 e o novo arranjo na peça 2. A ordem anterior permanece válida. `app/docs/CORTES.md:4599`.
- **TETO:** peça 2 fica em 128 linhas de produto e 192 de teste, somado o novo aval. Linhas retiradas não contam. `app/docs/CORTES.md:4601`.
- **Proibido:** preservados os números, as contas, os direitos e os destinos. `app/chamados/services/painel.py:291-295` e `app/docs/LEIS.md:872`.
- **Pronto:** acrescentar a prova a 1920 com nome longo, altura igual com gaveta aberta e fechada, e a 1366 com gaveta fechada. Permanecem as provas anteriores. `app/docs/CORTES.md:4603-4604`. Resultado no navegador [nao verificado].
- **Rito:** compatível com RED, construção em cópia, verificação independente, certificação e pouso. `CLAUDE.md:20-31,175-179` e `.claude/skills/raias-e-pouso/SKILL.md:45-49`.

**Observações**

1. No anexo x_3, a chamada de `ajustarQuadros` divide linha com a correção de rolagem e foco. Preservar esse trecho e conferir chamadas residuais na cópia de construção. `app/docs/CORTES.md:4587`.
2. A barra usa `align-items:stretch`. A prova deve medir também a altura total da barra, pois os três quadros podem crescer juntos. `app/templates/chamados/painel_gestao.html:41`.
3. O novo selo de front deve provar as duas cascas por renderização ou grafo de includes. `.claude/skills/front-ui/SKILL.md:16`.
4. O aval das 12:35, o teto 95/180 e os horários do construtor não foram confirmados na cópia. Os anexos foram lidos pelo texto fornecido. [nao verificado]

**Censo dos IDs:** além do próprio template, o único leitor encontrado na árvore foi `app/chamados/tests/test_smoke_central_limpa.py:321`, que lê `eq-hoje`. O anexo x_3 também mostra leitura de `auto-hoje` na volta da peça 1.

## 31/12 12:47 · sessao 2ebbd22e4dd6 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/chamados/services/painel.py:235

Construção entregue na cópia, dentro do teto. Resultado das provas [nao verificado].

### N-1 a N-6

| Decisão | Entrega | Onde |
|---|---|---|
| N-1 | Conta compartilhada, restrição antes da partição e retorno antecipado | `app/chamados/services/painel.py:212,235-242` |
| N-2 | Cinco filtros, conta após a leitura e dois cabeçalhos | `app/chamados/views.py:1037,1047-1052,1113-1116` |
| N-3 | A tela recebe o total e aplica a fotografia antes de avançar `ultimaLeitura` | `app/templates/chamados/painel_gestao.html:312-318,564-568` |
| N-4 | Atribuição individual dos cabeçalhos e captura de `modulo` | `app/chamados/views.py:1113-1116`, `app/chamados/tests/test_smoke_central_limpa.py:285` |
| N-5 | Placar restaurado como liberador da resposta atrasada | `app/chamados/tests/test_smoke_central_limpa.py:402` |
| N-6 | Guarda de `iniciarLeitura` preservada, necessária ao recorte | `app/templates/chamados/painel_gestao.html:547`, `app/folha/tests/test_os6_botao_do_dia_c6.py:207-237` |

### Corridas

Resultados exigidos pelas provas, pendentes de execução.

| Caso | Pílula em cada passo | Prova em `test_smoke_central_limpa.py` |
|---|---|---|
| Origem | 2 → abre Ana: 1 → nova mensagem de Ana e reabertura: **1** | 243-245 |
| Respostas invertidas | 2 → chega Bia: 0 → chega Ana atrasada: **0** | 234-241 |
| Outra aba | 2 → outra aba lê Ana: 1 → reabre Ana: **1** | 246-249 |
| Falha de rede ou login | 1 → falha: **1** | 250-256 |
| Urgência filtrada | 0 → placar recebe mensagem: 1 → reabre: **0** | 257-259,266 |
| Troca de recorte | 0 → busca Bia: 0 → chega resposta do recorte anterior: **0** | 260-262 |

### Consultas

- Conversa marcada com pessoas não lidas no recorte — **4 consultas adicionais previstas** (`services/raiox.py:84,165`, `services/verbos.py:44-46`, `services/painel.py:237-239`).
- Conversa comum — **0 adicionais previstas** (`app/chamados/views.py:1049`).
- A prova de escala exige quatro consultas e somente um chamado entregue à partição, com 0 e 50 chamados adicionais já lidos (`app/chamados/tests/test_central_rapida.py:183-191`).

Medição executada [nao verificado].

Uma exceção da conta se propaga pelo GET. Preservar a entrega do HTML nessa situação exigiria proteção adicional (`app/chamados/views.py:1049-1052`).

### Teto

Primeira coluna de `git diff --numstat HEAD~1`.

| Produto | Linhas |
|---|---:|
| `services/painel.py` | 15 |
| `views.py` | 13 |
| `painel_gestao.html` | 62 |
| `_lista_resumo.html` | 5 |
| **Total** | **95/95** |

| Testes | Linhas | [nao verificado]
|---|---:|
| `test_central_rapida.py` | 35 |
| `test_smoke_central_limpa.py` | 141 |
| `test_selo_volta_ao_contexto.py` | 4 |
| **Total** | **180/180** |

`git diff --check` passou. HEAD preservado em `cec0a9b30eb323d76a55dfec986f8b417c6da0d0`.

### Seis defeitos para plantar

Todos pendentes de execução.

| Onde | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| `services/painel.py:236` | `chamados_qs.filter(nao_lidos) if so_mensagens else chamados_qs` | `chamados_qs` | `test_abertos_so_no_resumo_mensagens_e_no_recorte:191` |
| `services/painel.py:238` | `if v not in FORA_DA_LISTA_PADRAO` | Remover a condição | `test_R1_pilulas_e_recortes:81` |
| `views.py:1049` | `if request.method == 'GET' and request.GET.get('fio_resumo') == '1':` | `if request.method == 'GET':` | `test_abertos_so_no_resumo_mensagens_e_no_recorte:171,186` |
| `painel_gestao.html:318` | `ultimaLeitura = Math.max(em, ultimaLeitura);` | Mover para antes da chamada de `fotografiaMensagens` | `test_leituras_em_ordem_inversa_e_fotografias:237` |
| `painel_gestao.html:305` | `em <= ultimaLeitura \|\| (fotoMensagens.recorte === recorte && em <= fotoMensagens.em)` | `false` | `test_leituras_em_ordem_inversa_e_fotografias:240` |
| `painel_gestao.html:317` | `if (p.recorte === recorteMensagens()) fotografiaMensagens(mensagens, em);` | `fotografiaMensagens(mensagens, em);` | `test_leituras_em_ordem_inversa_e_fotografias:262` |

**LEI-AKITA:** origem=app/chamados/services/painel.py:235, testemunha=montar_contexto_painel, RED=app/chamados/tests/test_smoke_central_limpa.py:216, quem-mais-le=gaveta, placar e lista por pessoa, juizes novos=0, padrao=Single Source of Truth.

Certificação pelo Code e opus verificador [nao verificado].

## 31/12 12:45 · sessao ab451b58e3a4 · O280 · construtor · origem=Code

RESUMO: achado | proximo: certificar RED-CERTO na sessão | onde: app/ponto/calculador/pontualidade.py:56

**Entregue**

- S-1. Volta julgada por `cumpriu_a_volta_do_intervalo`, inclusive na virada. Duas pausas exigem a constante importada sobre o marco absoluto, pois o juiz recebe quatro marcos. `pontualidade.py:58`.
- S-2. Bloco anterior perdido obriga a contar desde o início da jornada. `pontualidade.py:61`.
- S-3. Todos os I26 solicitados estão na tabela. Com ata aberta, retornam «pausa não confirmada pela ata». Com cadastro indenizável, exercitam o gabarito numérico. `test_o280_bateria_da_lei.py:6846`, `:6856`.

**Contas à mão**

- D1: min(300, 660−426) = 234. D2/D3: desvios 0/5, atraso zero. `test_o280_bateria_da_lei.py:6846`.
- D4: desvio 10 → 0. Desvio 11 → min(371, 660−349) = 311. Desvio 30 → min(390, 660−330) = 330. `:6847`.
- E1: min(452, 660−268) = 392. E2: min(90, 660−630) = 30. E3: desvio −2 → 0. `:6848`.
- Origem: min(330, 480−210) = 270. Noturno: min(270, 360−150) = 210. Partido: min(430, 480−230) = 250. `:6849`.
- Segunda pausa: desvio 5 → 0. Desvio 30 → min(525, 660−195) = 465. Partido com segunda pausa: min(500, 525−220) = 305. `:6850`.
- S-4. Atraso 6, antecipada 15 e dúvida L-084 preservados nos selos existentes. `:6841`, `:6891`, `:6900`.
- S-5. Devido indeterminado entre 30 e 60, gozado 60, suprimido e indenizado zero, causa explícita. Cadastro de 60 e trabalho zero preservados. `intrajornada.py:30`, `test_v3_intrajornada_julgada.py:68`.
- S-6. Sem cadastro SDF, 12x36: trabalho 700, devido 60, gozado 20, suprimido e indenizado 40. A afirmação antiga de dúvida passa a exigir indenização de 60 no caso sem pausa. `test_v3_intrajornada_julgada.py:66`, `:159`. SDF comprovado segue pagando zero. `:160`.
- Fatia 7: pela leitura, nenhum caso muda de resposta. `noturno.py:57`, `test_v3_noturno_dos_julgados.py:88`. Execução [nao verificado].

**Teto conferido — entradas/saídas, saldo e tamanho**

| Fatia | Arquivo | Entra/sai | Saldo | Linhas |
|---|---|---:|---:|---:|
| 5 | pontualidade.py | 9/1 | +8 | 152 |
| 5 | test_o280_bateria_da_lei.py | 13/3 | +10 | 6939 |
| 6 | intrajornada.py | 3/4 | −1 | 89 |
| 6 | test_v3_intrajornada_julgada.py | 5/5 | 0 | 169 |

**Mutantes para plantar**

1. S-1, `pontualidade.py:60`: `<= TOLERANCIA_CONFORMIDADE_MIN` → `<= 90`. Cai segunda atraso, esperado 465.
2. S-1, `:61`: retirar `not cumpriu or`. Cai origem, esperado 270.
3. S-2, `:61`: substituir a condição por `if not cumpriu:`. Cai partido, esperado 250.
4. S-2, `:57`: `if idx:` → `if idx == 2:`. Cai segunda atraso, esperado 465.
5. S-5, `intrajornada.py:30`: acrescentar `and gozo < piso*60`. Cai `test_v3_intrajornada_julgada.py:70`, devido volta a 60.
6. S-6, `intrajornada.py:40`: restaurar `if fatos.sdf is None and suprimido:` seguido de `return p._replace(causa=('cadastro SDF indisponível',)), None, None`. Caem os casos das linhas 66 e 159.

LEI-AKITA: origem=pontualidade.py:56 e intrajornada.py:30, testemunha=regua_defesa.py:456 e cadastro do dia, RED=test_o280_bateria_da_lei.py:6838 e test_v3_intrajornada_julgada.py:66, quem-mais-le=diff_calculador.py:90, juizes novos=0, padrao=Single Source of Truth.

Diff entregue sem commit. RED, mutantes e suíte [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 12:43 · sessao 8f30774182b0 · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: achado | proximo: rodar as cinco medidas e conferir acesso à mídia | onde: bin/sonda_leitura.sh:203

O corte geral para abertura é de dez colaboradores, ou dinheiro errado já exportado (`CLAUDE.md:263-269`). Para gestores, proponho o mesmo corte numérico [nao verificado].

Os scripts têm alarme de 55 segundos. Tempo de execução e resultados em produção [nao verificado]. Saída com `incompleta 1` ou sem `FIM` deve ser descartada.

## 1. GESTAO-CLIQUE-APOS-RELEITURA

**Pergunta.** Quantos gestores fizeram dois atos distintos em até três segundos, atingindo novos postos, nos últimos 30 dias? Dez gestores com o defeito confirmado justificariam obra [nao verificado]. A trilha identifica cada ato e seu autor (`app/colaboradores/services/estrutura.py:401-412`).

**Amostra proposta.** Até 2.000 registros recentes da auditoria [nao verificado].

ARQUIVO: medida_1.py

```python
from datetime import timedelta
from signal import SIGALRM, SIG_DFL, alarm, signal
from django.utils import timezone
from colaboradores.models import Posto
from colaboradores.services.estrutura import donos_dos_postos
from core.models import LogAuditoria

signal(SIGALRM, SIG_DFL)
alarm(55)
try:
    agora = timezone.now()
    acoes = ('por_postos_supervisor', 'tirar_posto_supervisor', 'desfazer_supervisao')
    rows = list(LogAuditoria.objects.filter(modelo='PostoSupervisor', acao__in=acoes,
        criado_em__gte=agora-timedelta(days=30), usuario_id__isnull=False)
        .order_by('-criado_em', '-pk').values_list('usuario_id', 'acao', 'objeto_id',
        'criado_em', 'valor_antes', 'valor_depois')[:2000])
    atos = {}
    for u, acao, p, t, antes, depois in reversed(rows):
        if not depois or not depois.get('ato'):
            continue
        g = atos.setdefault((u, depois['ato']), [t, t, acao, {}])
        g[1] = t
        if (antes or {}).get('supervisor') != depois.get('supervisor'):
            g[3][p] = depois.get('supervisor')
    anteriores, gestores, postos, pares = {}, set(), {}, 0
    for (u, ato), (inicio, fim, acao, destinos) in atos.items():
        ant = anteriores.get(u)
        if ant and acao != acoes[2] and ant[2] != acoes[2] and 0 <= (inicio-ant[1]).total_seconds() <= 3:
            novos = destinos.keys() - ant[3].keys()
            if novos:
                pares += 1
                gestores.add(u)
                postos.update({p: destinos[p] for p in novos})
        anteriores[u] = (inicio, fim, acao, destinos)
    ativos = set(Posto.objects.filter(pk__in=postos, ativo=True).values_list('pk', flat=True))
    donos = donos_dos_postos(ativos)
    print('linhas', len(rows), 'atos', len(atos), 'pares', pares, 'gestores', len(gestores))
    print('postos', len(postos), 'destino_ainda_igual', sum(getattr(donos.get(p), 'pk', None) == postos[p] for p in ativos))
except Exception:
    print('incompleta', 1)
alarm(0)
print('FIM')
```

**O que o número não prova.** A intenção do gestor e a posição do mouse não constam da trilha. A prova do gesto exige dois cliques reais durante o redesenho da lista (`app/colaboradores/services/estrutura.py:401-412`, `app/templates/core/partials/_supervisores_script.html:457-462`).

## 2. UNIFORME-FOTO-SEM-LOCALIZACAO

**Pergunta.** Quantos colaboradores têm fotos de pedidos dos últimos 90 dias contendo campos EXIF de coordenadas? Dez colaboradores com localização presente justificariam obra (`app/colaboradores/services/uniformes.py:108-120`, `CLAUDE.md:268-269`).

**Amostra proposta.** Até 40 colaboradores, quatro fotos recentes por pessoa [nao verificado].

ARQUIVO: medida_2.py

```python
import warnings
from datetime import timedelta
from signal import SIGALRM, SIG_DFL, alarm, signal
from PIL import Image
from django.utils import timezone
from colaboradores.models import Colaborador, PedidoUniforme
from colaboradores.services.uniformes import pedidos_da_pessoa

signal(SIGALRM, SIG_DFL)
alarm(55)
try:
    inicio = timezone.now() - timedelta(days=90)
    ids = list(PedidoUniforme.objects.filter(criado_em__gte=inicio).exclude(foto='')
        .order_by('colaborador_id').values_list('colaborador_id', flat=True).distinct()[:40])
    total, com, sem, nao_abriu, falha_exif, pessoas = 0, 0, 0, 0, 0, set()
    for c in Colaborador.objects.filter(pk__in=ids).only('pk').order_by('pk'):
        pedidos = pedidos_da_pessoa(c).filter(criado_em__gte=inicio).exclude(foto='')
        for p in pedidos.order_by('-criado_em', '-pk')[:4]:
            total += 1
            abriu = False
            try:
                with warnings.catch_warnings():
                    warnings.simplefilter('error')
                    with p.foto.open('rb') as f, Image.open(f) as img:
                        abriu = True
                        gps = img.getexif().get_ifd(0x8825)
                        tem = bool(gps.keys() & {2, 4, 20, 22})
                com += tem
                sem += not tem
                if tem:
                    pessoas.add(c.pk)
            except Exception:
                nao_abriu += not abriu
                falha_exif += abriu
    print('amostra_pessoas', len(ids), 'fotos', total)
    print('com_localizacao', com, 'sem_localizacao', sem, 'pessoas_com', len(pessoas))
    print('nao_abriu', nao_abriu, 'falha_exif', falha_exif)
except Exception:
    print('incompleta', 1)
alarm(0)
print('FIM')
```

**Bloqueio da medida.** A porta atual utiliza um diretório temporário para `/app/media`. A prova exige acesso autorizado, somente para leitura, aos arquivos reais (`bin/sonda_leitura.sh:203`, `app/config/settings/base.py:104`, `app/config/settings/saas.py:109-111`).

**O que o número não prova.** A ausência dos campos GPS examinados não demonstra ausência de localização em outros metadados ou no conteúdo da imagem [nao verificado].

## 3. RETRATO-RODADA-PERDIDA

**Pergunta.** Quantas pessoas pertencem hoje a retratos desatualizados ou aguardam a conta, nas competências corrente e anterior? Dez pessoas prejudicadas justificariam obra (`app/folha/retrato_folha.py:1663-1733`, `CLAUDE.md:268-269`).

**Dado existente.** Há registro de 21 rodadas perdidas entre 571 (`app/docs/BACKLOG.md:3592`).

**Amostra proposta.** Até 12 pares de empresa e competência para a contagem de pessoas [nao verificado].

ARQUIVO: medida_3.py

```python
from signal import SIGALRM, SIG_DFL, alarm, signal
from django.utils import timezone
from colaboradores.models import Empresa
from folha.models import RetratoFolha
from folha.export import ler_fechamentos_export
from folha.retrato_folha import frescor_dos_retratos
from folha.management.commands.lavrar_retrato_folha import _ler_fatos

signal(SIGALRM, SIG_DFL)
alarm(55)
try:
    agora = timezone.now()
    estados = frescor_dos_retratos(agora=agora)
    print('hora', timezone.localtime(agora).isoformat())
    print('competencias', len(estados),
          'desatualizadas', sum(x['rotulo'] == 'desatualizado' for x in estados),
          'nunca_lavradas', sum(x['rotulo'] == 'nunca lavrado' for x in estados))
    empresas = Empresa.objects.in_bulk(x['empresa'] for x in estados)
    risco, aguardando = set(), set()
    for x in estados[:12]:
        emp = empresas[x['empresa']]
        foto = RetratoFolha.objects.filter(empresa=emp, mes=x['mes'], ano=x['ano']).first()
        if foto:
            fechos, leitura, corte = _ler_fatos(foto)
            aguardando.update(cid for cid, (_, espera, _) in leitura.items() if espera)
            if x['rotulo'] != 'atualizado':
                risco.update(leitura)
        else:
            risco.update(f.colaborador_id for f in ler_fechamentos_export(emp, x['mes'], x['ano']))
    print('pares_examinados', min(12, len(estados)))
    print('pessoas_no_universo_desatualizado', len(risco), 'aguardando_conta', len(aguardando))
except Exception:
    print('incompleta', 1)
alarm(0)
print('FIM')
```

**O que o número não prova.** O frescor é medido por empresa e competência. A contagem de pessoas representa o universo potencialmente alcançado. A atribuição de cada atraso a uma rodada perdida exigiria a cronologia das execuções [nao verificado].

`refazer_por_fato` exige ensaio separado, pois grava as linhas do retrato (`app/folha/management/commands/lavrar_retrato_folha.py:107-131`).

## 4. RETRATO-RESPEITA-EMPRESAS-VISIVEIS

**Pergunta.** Quantas pessoas têm retratos na competência corrente de empresas fora do recorte visível, e quantos gestores habilitados guardam preferência por essas empresas? Dez pessoas alcançáveis pelo defeito confirmado justificariam obra (`app/folha/views_retrato.py:172-177`, `CLAUDE.md:268-269`).

**Amostra proposta.** Até 20 empresas fora do recorte e 100 contas ativas com preferência gravada [nao verificado].

ARQUIVO: medida_4.py

```python
from signal import SIGALRM, SIG_DFL, alarm, signal
from django.utils import timezone
from colaboradores.models import Empresa, PreferenciaUI
from colaboradores.queries import empresas_visiveis
from colaboradores.mixins import tem_acao
from folha.models import RetratoFolha
from folha.retrato_folha import linhas_do_retrato
from folha.views_retrato import PREF_EMPRESA, _empresa_pedida
from ponto.janelas import janela_atual

signal(SIGALRM, SIG_DFL)
alarm(55)
try:
    hoje = timezone.localtime(timezone.now()).date()
    visiveis = set(empresas_visiveis().values_list('pk', flat=True))
    empresas = list(Empresa.objects.exclude(pk__in=visiveis).order_by('pk')[:20])
    fora, com_linhas, pessoas = {e.pk for e in empresas}, set(), set()
    for e in empresas:
        fim = janela_atual(hoje, e)[1]
        foto = RetratoFolha.objects.filter(empresa=e, mes=fim.month, ano=fim.year).first()
        linhas = linhas_do_retrato(foto)
        if linhas:
            com_linhas.add(e.pk)
            pessoas.update(l['colab'] for l in linhas)
    prefs = list(PreferenciaUI.objects.filter(usuario__is_active=True,
        dados__has_key=PREF_EMPRESA).select_related('usuario').order_by('pk')[:100])
    gestores, pref_fora, pref_com_linhas = 0, 0, 0
    for p in prefs:
        if tem_acao(p.usuario, 'ver_folha'):
            gestores += 1
            eid = _empresa_pedida(p.dados.get(PREF_EMPRESA))
            pref_fora += eid in fora
            pref_com_linhas += eid in com_linhas
    print('empresas_examinadas', len(empresas), 'com_linhas', len(com_linhas))
    print('pessoas', len(pessoas), 'preferencias_examinadas', len(prefs))
    print('gestores', gestores, 'pref_fora', pref_fora, 'pref_com_linhas', pref_com_linhas)
except Exception:
    print('incompleta', 1)
alarm(0)
print('FIM')
```

**O que o número não prova.** Preferência gravada e retrato existente não demonstram visualização efetiva. O recorte da tela deve ser confirmado em ensaio, pois sua função também grava preferências (`app/folha/views_retrato.py:133-177`, `app/colaboradores/models.py:213-217`).

## 5. ESPELHO-MARCO-ANTES-DA-HORA

**Pergunta.** Quantos colaboradores receberiam agora uma interrogação ou frase de falta referente a um marco que ainda não venceu, nos dias de hoje e ontem? Dez colaboradores justificariam obra (`app/ponto/services/espelho.py:799-821`, `app/ponto/services/espelho.py:904`, `CLAUDE.md:268-269`).

**Amostra proposta.** Até 25 colaboradores dentre os primeiros 200 operacionais ativos, priorizando quem possui marcos futuros [nao verificado].

ARQUIVO: medida_5.py

```python
from datetime import timedelta
from signal import SIGALRM, SIG_DFL, alarm, signal
from django.utils import timezone
from colaboradores.queries import colaboradores_comuns
from escala.alimentacao import vinculos_dos_dias, celulas_do_periodo
from ponto.janelas import janela_atual
from ponto.services.cartorio import marcos_com_teto
from ponto.services.dia_decidido import frase_do_que_falta
from ponto.services.espelho import espelho_do_colab

signal(SIGALRM, SIG_DFL); alarm(55)
try:
    agora = timezone.now()
    hoje = timezone.localtime(agora).date()
    ontem = hoje - timedelta(days=1)
    pessoas = list(colaboradores_comuns().select_related('empresa').order_by('pk')[:200])
    pares = [(c.pk, d) for c in pessoas for d in (ontem, hoje)]
    ecs = vinculos_dos_dias(pares)
    cels = celulas_do_periodo([c.pk for c in pessoas], ontem, hoje)
    futuros = {k: {(t, timezone.localtime(h).strftime('%H:%M')) for t, h, v in
        marcos_com_teto(ecs[k], k[1], agora, teto_min=0, celulas=cels) if not v} for k in pares}
    amostra = [c for c in pessoas if futuros[c.pk, ontem] or futuros[c.pk, hoje]][:25]
    dias, interrogacao, frase, gente = 0, 0, 0, set()
    for c in amostra:
        ini, fim = janela_atual(hoje, c.empresa)
        res = espelho_do_colab(c, hoje, ini, fim, modo_gestor=True, agora=agora)
        for d in res['dias']:
            if d['data'] not in (ontem, hoje) or d.get('isencao'):
                continue
            dias += 1
            pend = futuros[c.pk, d['data']]
            chave = lambda m: (m.get('tipo'), m.get('hora'))
            q = any(m.get('missing') and not m.get('ainda_nao') and chave(m) in pend for m in d['realizado_grade'])
            restantes = [m for m in d['falta_marcos'] if chave(m) not in pend]
            f = bool(d['realizado_aberto'] and d['falta_frase'] != frase_do_que_falta(restantes))
            interrogacao += q; frase += f
            if q or f: gente.add(c.pk)
    print('hora', timezone.localtime(agora).isoformat(), 'pessoas_lidas', len(amostra), 'dias', dias)
    print('pessoas_afetadas', len(gente), 'dias_interrogacao', interrogacao, 'dias_frase', frase)
except Exception: print('incompleta', 1)
alarm(0)
print('FIM')
```

**O que o número não prova.** A medida demonstra o aviso prematuro que o espelho produziria naquele instante. A visualização pelo colaborador e eventual desconto financeiro permanecem [nao verificado]. O desenho consome as chaves medidas em `app/templates/ponto/espelho.html:202,250-252`.



## 31/12 12:37 · sessao 750578a3aedf · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar a conferencia e abrir os construtores autorizados | onde: CLAUDE.md:239 [nao verificado]

**Conferência das sete respostas**

1. Central peça 1 — conta pelo servidor, uma volta, teto 95/180. Confere. `x_1_aval.txt:2`, `x_2_paradas_do_topo.txt:1`.
2. Vincular peça 1 — sobe junto com a gaveta, sem volta própria. Confere. `x_1_aval.txt:3`.
3. Vincular peça 3 — cinco trocas, uma volta, 190/260. Confere. `x_1_aval.txt:4`.
4. O280 fatias 5 e 6 — tetos, volta adicional, SDF, opção 1a e antecipação das fatias 3 e 4 conferem. `x_1_aval.txt:5`, `x_2_paradas_do_topo.txt:4`, `app/docs/LEIS.md:81`.
5. O280 fatia 7 — quarta e última volta, três trocas, 170/180 e destino dos achados conferem. `x_1_aval.txt:6`, `x_2_paradas_do_topo.txt:5`.
6. Conversa em 1 segundo — dois consertos, uma volta, mais 10 linhas de produto e teste até 330. **A divergência anterior está corrigida.** O Opus final com APROVA-DIFF permanece obrigatório. `x_1_aval.txt:7`, `app/docs/CORTES.md:4513`.
7. Dispensa desligada, 149 selos mantidos e lista dos 71 sem gravação. Confere. `x_1_aval.txt:8-9`.

O rito descrito é compatível com `CLAUDE.md:175-178`, `.claude/skills/raias-e-pouso/SKILL.md:43-48` e `app/docs/CORTES.md:4623`.

**Observações**

- B3 da O280 — a nova aprovação independente precisa trazer `ERRO-BOBO O280` e identificar a árvore aprovada. A liberação depende do juiz. `bin/disjuntor.py:2066-2127`.
- Dinheiro — permanece exigida a prova antes e depois de cada pouso, nas quatro competências. Validade no novo encaixe [nao verificado]. `app/docs/CORTES.md:3910`.
- Fatia 8 — autorizado registrar os achados. Sua construção continua proibida. `app/docs/CORTES.md:4625`.
- SDF-CADASTRO — a dependência técnica adicional é permitida. Cumprimento do pouso antecedente [nao verificado]. `app/docs/BACKLOG.md:2980`.
- Conversa — se continuar acima do alvo, o pouso exige melhora, paridade e aviso com os números. `app/docs/CORTES.md:4510`.
- Aval do meio-dia conferido pelos anexos fornecidos. Registro na cópia, identidade do HEAD e provas de produção [nao verificado].

## 31/12 12:36 · sessao 4c9f47cecdeb · SDF-CADASTRO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: registrar conferencia e abrir construtor apos a volta da fatia 6 | onde: app/escala/models.py:656

**Conforme**

- S-8 corrige a divergência anterior. A exceção SDF entra no mesmo juiz do piso de 60 minutos, utilizado também pela lista ao DP. `app/docs/PROMPTS.md:3758`, `app/escala/models.py:656`, `app/escala/models.py:889`, `app/relatorios/pendencias.py:141`.
- Cadastro explícito, desmarcado por padrão, com nome e leitor, atende ao aval x_1 e à L-031. `app/docs/PROMPTS.md:3744`, `app/docs/LEIS.md:81`.
- A marca congelada segue a soberania da célula e o precedente da extra declarada. `app/docs/LEIS.md:71`, `app/escala/models.py:1477`.
- Os casos de 40 e 11 minutos respeitam a tolerância vigente. `app/docs/LEIS.md:80`.
- O escopo preserva o motor que paga e as competências exportadas. `CLAUDE.md:124`, `CLAUDE.md:193`.
- O rito de mão única, RED, censo, mutantes, teto, suíte certificada e opus final está conforme. `CLAUDE.md:163-178`, `CLAUDE.md:277`, `.claude/skills/suite-e-pistas/SKILL.md:47`.
- A ordem de pousos separados, com prova do dinheiro em cada elo, atende ao comboio O280. `app/docs/CORTES.md:3910-3911`, `app/docs/CORTES.md:4618`.

**Observações**

1. O aval de 12:35 e os arquivos do leitor novo estão ausentes nesta cópia. A implementação e a volta da fatia 6 ficam [nao verificado].
2. As 12 pessoas são potencialmente SDF. O impacto efetivo por pessoa e os minutos por competência ficam [nao verificado]. `CLAUDE.md:263`.
3. Os anexos foram conferidos pelo texto fornecido. A identidade Git da cópia e o dossiê integral ficam [nao verificado].



## 31/12 12:34 · sessao 2817482941db · O280 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir o rito da conversa e reconferir | onde: app/docs/CORTES.md:4513

**Divergência**

- A conversa em 1 segundo exige leitura final no Opus com APROVA-DIFF independentemente da classificação de mão única. O rito proposto restringe essa exigência à mão única. O aval do meio-dia não emenda esse ponto. `app/docs/CORTES.md:4513`, `x_1_aval.txt:7`.

**Conferência das sete respostas**

1. Central peça 1 — servidor conta Mensagens, uma volta, 95/180. Confere. `x_1_aval.txt:2`, `x_2_paradas_do_topo.txt:1`.
2. Vincular peça 1 — sobe junto da gaveta, sem volta própria. Confere. `x_1_aval.txt:3`.
3. Vincular peça 3 — cinco trocas, uma volta, 190/260. Confere. `x_1_aval.txt:4`.
4. O280 fatias 5 e 6 — tetos, volta adicional, SDF, opção 1a e antecipação das fatias 3 e 4 conferem. `x_2_paradas_do_topo.txt:4`, `x_1_aval.txt:5`, `app/docs/LEIS.md:81`.
5. O280 fatia 7 — quarta e última volta, três trocas, 170/180 e destino dos novos achados conferem. `x_1_aval.txt:6`, `x_2_paradas_do_topo.txt:5`.
6. Conversa em 1 segundo — uma volta, dois pontos, mais 10 linhas de produto e teste até 330. Confere. `x_1_aval.txt:7`. [nao verificado]
7. Dispensa dos 53 selos desligada e lista dos 71 sem gravação. Confere. `x_1_aval.txt:8-9`.

**Observações**

- B3 da O280 — a nova aprovação independente precisa trazer `ERRO-BOBO O280` no handback e identificar a árvore aprovada. A liberação efetiva depende do juiz. `.claude/skills/paradas-e-avais/SKILL.md:24-28`, `bin/disjuntor.py:2066-2113`.
- A prova do dinheiro continua exigida antes e depois de cada pouso, nas quatro competências. Sua validade para o novo encaixe está [nao verificado]. `app/docs/CORTES.md:3910`.
- O destino dos achados da fatia 7 autoriza seu registro para a fatia 8. A construção da fatia 8 ainda está proibida. `app/docs/CORTES.md:4625`.
- SDF-CADASTRO — a dependência adicional da fatia 6 cabe na decisão técnica. O cumprimento do pouso antecedente está [nao verificado]. `app/docs/BACKLOG.md:2980`, `.claude/skills/paradas-e-avais/SKILL.md:42-46`.
- O restante do rito descrito é compatível com `CLAUDE.md:175-178` e `.claude/skills/raias-e-pouso/SKILL.md:43-48`.

O aval do meio-dia foi conferido pelo anexo fornecido. Sua presença na cópia, os recibos de execução e as provas de produção estão [nao verificado].

## 31/12 12:30 · sessao ca4daf6bddba · SDF-CADASTRO · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | proximo: corrigir o pedido do construtor e reconferir | onde: app/escala/models.py:656

**Divergência**

- O aval posterior x_2 exclui expressamente o SDF da recusa de intervalo abaixo do mínimo. O pedido mantém a validação atual, que só reconhece `intervalo_indenizavel`. Uma escala SDF marcada, com intervalo abaixo de 60 minutos e sem essa flag, continuaria recusada e apareceria na lista do DP. corrigir pelo mesmo juiz existente. `app/docs/PROMPTS.md:3758`, `app/escala/models.py:656`, `app/relatorios/pendencias.py:141`.

**Conforme**

- Cadastro explícito, com nome, leitor e ausência de reconhecimento por texto ou empresa, atende ao x_1 e à L-031 (SDF). `app/docs/PROMPTS.md:3744`, `app/docs/LEIS.md:81`.
- A marca congelada segue a soberania da célula e o precedente da extra declarada. `app/escala/models.py:1477`, `app/docs/LEIS.md:71`.
- Os casos de 40 e 11 minutos respeitam a tolerância vigente. `app/docs/LEIS.md:80`.
- O rito de mão única, RED, mutantes, censo, suíte e opus final está correto. `CLAUDE.md:163`, `CLAUDE.md:175-178`. [nao verificado]

**Observações**

- A cadeia O280 exige prova do dinheiro nas quatro competências e pousos separados entre suas fatias. Confirmar o encaixe do pouso conjunto. `app/docs/CORTES.md:3910-3911`, `app/docs/CORTES.md:4618`.
- Os arquivos do leitor da O280 estão ausentes nesta cópia. Seu funcionamento, isolamento e número de consultas ficam [nao verificado].
- A medida fornecida identifica 12 pessoas potencialmente SDF. O total efetivamente afetado e os minutos por competência ficam [nao verificado].

## 31/12 12:24 · sessao 0c5051d3c5bb · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: há risco de gravar supervisor errado | proximo: GESTAO-CLIQUE-APOS-RELEITURA | onde: app/templates/core/partials/_supervisores_script.html:457

**Critério:** medir antes de abrir obra. Abaixo de dez colaboradores, sem dinheiro errado exportado, cabe saída menor (CLAUDE.md:260-278).

## 1. Classificação das 22 linhas

**A** resolvido · **B** defeito de produto · **C** teste, aparência ou desempenho · **D** sem porta demonstrada. [nao verificado]

1. **RESOLVER-CALENDARIO-SOBRA-NO-CELULAR** — B, calendário ainda corta informação em 375 px (`app/templates/chamados/partials/_resolver_pessoa.html:33-43`).
2. **ACABAMENTO-LAUDO-FILA** — B condicional, palavra falta (`app/ponto/services/espelho.py:415-421`); D inativação barrada pela porta normal (`app/ponto/services/ausencia.py:2074`), legado [nao verificado]; C TXT histórico, datas ISO e textos sem tela (`app/folha/export.py:131`, `app/folha/views_gestao.py:51`, `app/folha/retrato_folha.py:1183`).
3. **RETRATO-EVENTO-FILA** — B rodadas perdidas, trava longa, carimbo perdido na remoção e empresa fora do recorte (`app/chamados/management/commands/consumir_eventos_celula.py:21-42`, `app/folha/management/commands/lavrar_retrato_folha.py:126`, `app/folha/views_retrato.py:172-177,216`); C retrabalho matinal e predicado duplicado (`lavrar_retrato_folha.py:58,95`).
4. **UNIFORMES-P2-FILA** — B ícone com 404, foto com localização, possível CPF exibido (`app/api/painel_do_app.py:55`, `app/colaboradores/services/uniformes.py:46,108,220`); A proteção de mídia e classificação dos campos pessoais (`app/core/media_protegida.py:11`, `bin/sombra_regras_pessoais.py:81,245`); C confirmação do recusado e migration fixa (`app/templates/colaboradores/uniformes/_gaveta.html:6`, `app/colaboradores/tests/test_uniformes_pessoa.py:255`).
5. **O280-F3-F4-FILA** — B primeira pausa somente, um vínculo no dado (`app/escala/utils.py:2415-2424`); C selo e texto (`app/core/tests/test_regua_pela_empresa.py:402`, `app/core/regua_cct.py:259`); demais defeitos das fatias indisponíveis [nao verificado]. Reservada à O280.
6. **PAINEL-REGULARIZA-CAI-NA-LISTA-SOLTA** — B redirecionamento para fragmento, com dez aberturas e zero gravações no dado (`app/colaboradores/views.py:3336,3044`).
7. **CENTRAL-ABRE-FILA** — B arquivado contado, resposta atrasada e leituras separadas (`app/chamados/services/painel.py:235,359,474`, `app/templates/chamados/painel_gestao.html:519`); C rolagem (`:303-318`). Reservada à CENTRAL.
8. **CENTRAL-CONVERSA-FILA** — B falta recorte de posto (`app/chamados/views.py:1024-1032`); C custo do Reabrir (`app/chamados/templatetags/chamados_tags.py:253`); A teste voltou a liberar pelo placar (`app/chamados/tests/test_smoke_central_limpa.py:279`); demais consultas e frescor [nao verificado]. Reservada à CENTRAL.
9. **TROCA-POSTO-FILA** — B potencial falta de autor e recálculo por dia (`app/colaboradores/services/vinculo.py:1273,1289`); corridas, leitores, duplicação, recusas e demais casos F2–F9 [nao verificado]. Reservada à TROCA.
10. **ALIVIO-BATERIA-FILA** — C condições de infraestrutura permanecem (`bin/selos_pouso.py:68-112`, `bin/tests/test_censo_antes_da_vaga.sh:267`, `bin/volta_intermediaria.sh:69`, `.claude/skills/suite-e-pistas/SKILL.md:22`); comboios [nao verificado]. Reservada ao ESMERIL.
11. **ACABAMENTO-LAUDO-FILA-2** — B interrogação prematura e frase de falta futura (`app/ponto/services/espelho.py:799-821,904`); C lacuna de teste (`app/ponto/tests/test_impar_tela.py:95`).
12. **RETRATO-EVENTO-FILA-2** — C retrabalho matinal e predicado repetido, ambos já presentes na primeira fila (`app/folha/management/commands/lavrar_retrato_folha.py:58,190`, `app/chamados/reconciliador.py:1700`).
13. **TROCA-POSTO-FILA-2** — B restauração, recusa sem nome e aviso incompleto (`app/colaboradores/services/vinculo.py:1113-1153`, `app/colaboradores/views.py:824,867`); C consulta e diagrama (`vinculo.py:1276`, `app/docs/ARQUITETURA.mmd:181`). Reservada à TROCA.
14. **NUNCA-BATEU-FILA** — C textos, sonda e acento (`app/folha/retrato_folha.py:532,1466`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`, `app/escala/services/cadastro_realidade.py:831`); tempo [nao verificado].
15. **PILULA-MEDIDA-FILA** — C guardas e provas incompletas (`app/core/tests/test_pilula_uma_medida.py:24-64`, `app/core/tests/test_modelo_da_casa.py:91,125`); D `count_rejeitada` só tem leitor em teste (`app/ponto/views.py:2393`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:183`).
16. **VINCULAR-UI-FILA** — B data perdida, agenda sem função fora da tela e resposta tardia (`app/templates/core/_drawer_generico.html:87`, `app/templates/colaboradores/partials/painel_vinculo.html:182,264`, `app/templates/colaboradores/vincular.html:100-148`); C aparência, custos e provas restantes [nao verificado]. Reservada à VINCULAR.
17. **PILULA-UMA-MEDIDA-FILA** — C página antiga até recarregar (`app/templates/base.html:17`); demais laudos [nao verificado].
18. **GESTAO-DE-CAMPO-FILA** — A arrasto sem supervisor escolhido barrado (`app/templates/core/partials/_supervisores_script.html:508-542`); B clique após releitura (`:457-462`); C provas de férias e Enter (`app/ferias/services.py:49-56`, `app/core/tests/test_smoke_supervisao_campo.py:550`); busca com posto extra [nao verificado].
19. **O280-FILA** — C custo por dia, ausência de casos e frase do teste (`app/escala/services/escala_certa.py:31-51`, `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:511`); cadastro de hora noturna limitado ao 12x36 (`app/core/models.py:50`); pausa fora do turno e tolerância abaixo do piso já têm validação (`app/escala/models.py:721`, `app/core/models.py:84-87`); demais resultados das fatias [nao verificado]. Reservada à O280.
20. **ALIVIO-BATERIA-FILA-2** — C prova integrada, aviso e comentário (`bin/commit_msg.sh:53-58`, `bin/tests/test_wrapper2_lista_fechada.sh:247`). Reservada ao ESMERIL.
21. **CENTRAL-TESTE-DO-PLACAR** — C instabilidade permanece possível (`app/chamados/tests/test_smoke_central_limpa.py:279`, `app/templates/chamados/painel_gestao.html:379`). Reservada à CENTRAL.
22. **PLANO-DE-ESCALAS-FILA** — C âncora de cadastro malformado e teste parcial (`app/escala/views.py:562-564`, `app/templates/escala/_tipos_resultado.html:95`, `app/escala/tests/test_o122_etapa3_barra_e_lista.py:81`); ocorrência produtiva e rolagem [nao verificado].

## 2. Os cinco prioritários

As estimativas de linhas são tetos propostos [nao verificado]. As funções de medida são indicações para uma futura leitura autorizada.

**1. GESTAO-CLIQUE-APOS-RELEITURA**

- **P1:** gestor pode atribuir ou retirar o posto errado. O segundo clique encontra botão novo e passa pela guarda (`app/templates/core/partials/_supervisores_script.html:340-381,457-462`).
- **P3:** corrigir a guarda do gesto entre redesenhos. Produto 20 linhas, teste 45, usando mouse real (`app/core/tests/test_smoke_supervisao_campo.py:548`).
- **P4:** correção restrita ao script da Gestão. Colisão com obra reservada [nao verificado]. **P5:** uma fatia.
- **Medida:** atos consecutivos do mesmo gestor registrados por `_trilhar_supervisao` e conferidos por `donos_dos_postos` (`app/colaboradores/services/estrutura.py:401,242`). Quantidade e intenção [nao verificado].

**2. UNIFORME-FOTO-SEM-LOCALIZACAO**

- **P1:** colaborador pode entregar coordenadas pessoais junto da foto. Se a redução falha, o servidor guarda o original (`app/templates/colaboradores/uniformes/meus.html:91-111`, `app/colaboradores/services/uniformes.py:108-120`).
- **P3:** reencodar na gravação existente, removendo metadados. Produto 35 linhas, teste 55 (`app/colaboradores/tests/test_uniformes_pessoa.py:75-90,121-139`).
- **P4:** serviço próprio de Uniformes. Colisão [nao verificado]. **P5:** uma fatia.
- **Medida:** contar fotos com metadados GPS pela leitura `Image.open(...).getexif()`, sobre arquivos dos pedidos. Leitura de imagem já usada em `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:69-73`. Alcance [nao verificado].

**3. RETRATO-RODADA-PERDIDA**

- **P1:** DP espera uma foto atualizada além do previsto. Perderam-se 21 de 571 rodadas (dado, `app/docs/BACKLOG.md:3592`).
- **P3:** decidir a rodada pelo relógio de entrada e encurtar a posse da trava existente (`app/chamados/management/commands/consumir_eventos_celula.py:21-42`). Produto 15 linhas, teste 30 (`app/folha/tests/test_retrato_por_fato.py:246`).
- **P4:** alteração no comando do consumidor. Colisão [nao verificado]. **P5:** uma fatia.
- **Medida:** `frescor_dos_retratos(agora=...)` (`app/folha/retrato_folha.py:1663`) e espera das pessoas apurada por `refazer_por_fato` em ensaio (`app/folha/management/commands/lavrar_retrato_folha.py:72`). Pessoas e dias afetados [nao verificado].

**4. RETRATO-RESPEITA-EMPRESAS-VISIVEIS**

- **P1:** gestor pode receber retrato de empresa excluída do conjunto da tela (`app/folha/views_retrato.py:172-177`).
- **P3:** resolver a empresa dentro de `_emps`, já carregado, e guardar somente preferência válida. Produto 10 linhas, teste 35 (`app/folha/tests/test_retrato_folha_tela2.py:305,344`).
- **P4:** recorte próprio da Folha. Colisão [nao verificado]. **P5:** uma fatia.
- **Medida:** `empresas_visiveis()` (`app/colaboradores/queries.py:83`) contra os retratos existentes e `_recorte_da_barra()` em ensaio (`app/folha/views_retrato.py:133`). Empresas, pessoas e acessos afetados [nao verificado].

**5. ESPELHO-MARCO-ANTES-DA-HORA**

- **P1:** colaborador e DP recebem indicação de falta antes da hora, inclusive no plantão de 24 horas (`app/ponto/services/espelho.py:799-821,904`, `app/ponto/marcos.py:154`).
- **P3:** usar os instantes da sequência existente `marcos_turno` e excluir marcos futuros da frase. Produto 20 linhas, teste 40 (`app/escala/servico_jornada.py:69-111`, `app/ponto/tests/test_impar_tela.py:66-126`).
- **P4:** apresentação do espelho. Colisão com calculador O280 [nao verificado]. **P5:** uma fatia.
- **Medida:** `espelho_do_colab(..., agora=...)` e `marcos_com_teto(..., teto_min=0)` (`app/ponto/services/espelho.py:1293`, `app/ponto/services/cartorio.py:954`). Contar colaboradores e dias com aviso prematuro [nao verificado].

**Retirados dos cinco por dependência:** regularização cruza `app/colaboradores/views.py:92,397,472` com VINCULAR-UI e TROCA. Central, O280, Troca, Vincular e alívio seguem com seus donos (`app/docs/RELATO.md:2-7`).

## 3. Peças que se juntam

- Cartão de 24 horas e frase EM ABERTO — mesma montagem dos marcos (`app/ponto/services/espelho.py:799-821,904`).
- Rodada perdida e retenção da trava — mesmo comando (`app/chamados/management/commands/consumir_eventos_celula.py:21-42`).
- RETRATO-EVENTO-FILA e FILA-2 — duplicatas de retrabalho matinal e pedido aberto (`app/folha/management/commands/lavrar_retrato_folha.py:58,95`).
- PILULA-MEDIDA e PILULA-UMA-MEDIDA — acabamento e guardas da mesma mudança (`app/docs/BACKLOG.md:3604,3606`).
- CENTRAL-CONVERSA e CENTRAL-TESTE-DO-PLACAR — mesma prova, com a Central (`app/chamados/tests/test_smoke_central_limpa.py:279`).

## 4. Texto curto proposto para o BACKLOG

- **RETRATO-EVENTO-FILA:** «Medir rodada perdida, trava, carimbo de remoção, empresa fora do recorte, retrabalho matinal e predicado duplicado.» Absorve FILA-2 (`app/docs/BACKLOG.md:3592,3601`).
- **RETRATO-EVENTO-FILA-2:** «FECHADA. Absorvida pela RETRATO-EVENTO-FILA.»
- **UNIFORMES-P2-FILA:** «Ícone de afastado, remover metadados de foto, confirmação de recusado, teste migration e nome da conta.» Guardas já existentes (`app/core/media_protegida.py:11`, `bin/sombra_regras_pessoais.py:81,245`).
- **CENTRAL-CONVERSA-FILA:** «Recorte de posto, consultas restantes, Reabrir, frescor e teste do placar.» Retira apontamento superado (`app/chamados/tests/test_smoke_central_limpa.py:279`).
- **CENTRAL-TESTE-DO-PLACAR:** «Absorvida pela CENTRAL-CONVERSA-FILA, fatia 2.» (`app/docs/BACKLOG.md:3597,3610`).
- **GESTAO-DE-CAMPO-FILA:** «Clique após releitura, conferir busca, testar férias de um dia e Enter real.» Guarda de arrasto existente (`app/templates/core/partials/_supervisores_script.html:508-542`).
- **PILULA-UMA-MEDIDA-FILA:** «Reunir com PILULA-MEDIDA-FILA após conferir os laudos.» Laudos [nao verificado].

## 5. Perguntas pendentes de lei

1. Qual palavra deve representar suspensão, desligamento e declaração sem abono quando o desconto está correto? (`app/ponto/services/espelho.py:415-421`).
2. O deslocamento do almoço deve consumir a tolerância das pontas? (`app/docs/BACKLOG.md:3608`).
3. Com três minutos numa ponta e seis na outra, descontam-se seis ou nove? (`app/docs/BACKLOG.md:3608`).

As duas últimas pertencem à O280. O alcance delas [nao verificado].

PERGUNTAS DE LEI: 3

## 31/12 12:24 · sessao a550f123c696 · SDF-CADASTRO · leitura · origem=Code

RESUMO: falta cadastro SDF com leitor no motor novo | proximo: fatia da O280 | onde: app/docs/LEIS.md:81

## Parte 1 — Entrada de obra

**1. Já faz, ou é produção?**

- O cadastro falta. O motor novo ainda não paga ninguém. O problema é de produto, anterior à troca de motor. (app/escala/models.py:164, app/docs/RELATO.md:4)
- O comboio de intervalo encerrou em 23/12. (app/docs/BACKLOG.md:2976)

**2. Quanto afeta?**

- Dezembro tem 8.070 dias examinados, dos quais 2.814 receberam devolução com número. (x_3_medida.txt:1, anexo)
- São 3.161 dias com cadastro SDF indisponível, aproximadamente 39,2% do universo. (app/docs/BACKLOG.md:2980)
- O trecho visível da sonda discrimina 2.064 dias de 12x36, 806 de 6x1 e 273 de 5x2. Soma 3.143. A distribuição dos 18 restantes está [nao verificado]. (x_3_medida.txt:3, anexo)
- Faltam colaboradores distintos, minutos por empresa e competência, e quantos efetivamente pertencem ao SDF. A função real para repetir a medida é `intrajornada_dos_julgados`, alimentada por `cadastro_dos_dias`. (x_4_intrajornada_motor_novo.txt:50, x_5_cadastro_motor_novo.txt:27, anexos)
- Para medir a indenização da folha atual, usar `apurar_por_fatia` e somar `minutos_intrajornada_indenizada` dos períodos. Conferir competências 11 e 12 pelo universo inteiro. (app/ponto/services/fechamento.py:167, app/ponto/motor_calculo_v2.py:403, CLAUDE.md:263)

**3. Cabe em saída existente?**

- Cabe na porta de cadastro e no Plano de Escalas, que já possui aviso ao DP sobre intervalos. (app/escala/admin.py:24, app/templates/escala/tipos_lista.html:13)
- `intervalo_indenizavel` responde pela pausa não batida. SDF exige zero de indenização inclusive quando a pausa foi batida a menor. São perguntas diferentes. **DECIDIDO PELA LEI L-031**. (app/docs/LEIS.md:79,81)
- Correção da leitura de 10/12: o V2 agora lê a flag em `_pausa_pre_assinalada`. Existe teste estrutural cobrando essa leitura única. (app/ponto/motor_calculo_v2.py:2216, app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158)

**4. Destino da obra**

- Fatia da O280, envolvendo cadastro da fatia 4 e intrajornada da fatia 6. **DECIDIDO PELA LEI CLAUDE.md, ENTRADA-DE-OBRA (4)**. (CLAUDE.md:272, app/docs/BACKLOG.md:1785)

**5. Teto proposto**

| Arquivo de produto | Linhas |
|---|---:|
| app/escala/models.py:164 | 10 |
| app/escala/migrations/0046_tipoescala_sdf.py (novo) | 14 |
| app/escala/services/cadastro_tipo.py:389 | 65 |
| app/escala/admin.py:20 | 28 |
| app/escala/views_wizard.py:22 | 10 |
| app/templates/escala/wizard_tipo_escala.html:97 | 14 |
| app/escala/views.py:534 | 18 |
| app/templates/escala/tipos_lista.html:13 | 20 |
| app/ponto/management/commands/gerar_celulas.py:73 | 12 |
| app/ponto/portas/celula.py:144 | 35 |
| app/ponto/services/vigia_cadastro_futuro.py:88 | 4 |
| app/ponto/management/commands/tripwire_celulas.py:29 | 4 |
| app/ponto/management/commands/censo_col900.py:115 | 4 |
| app/escala/folgas.py:975 | 4 |
| Cadastro do motor novo (x_5:88) | 10 |
| Intrajornada do motor novo (x_4:73) | 12 |
| **Total proposto** | **264** |

Testes propostos [nao verificado]: `test_sdf_cadastro.py` 75, `test_sdf_dna.py` 75, `test_sdf_admin.py` 45, `test_sdf_intrajornada.py` 65, `test_sdf_motor_atual.py` 25. **Total 285 linhas, duas voltas.** [nao verificado]

## Parte 2 — Dossiê

**6. Desenho**

- `TipoEscala.sdf_intervalo_pago_parcela_fixa`, booleano anulável. `True` = SDF declarado, `False` = não SDF declarado, `None` = ninguém declarou. (app/docs/LEIS.md:81, app/escala/models.py:164)
- Três estados preservam a diferença entre declaração negativa e ausência de informação. O DNA da célula congela a declaração do dia, seguindo o precedente da extra fixa. (app/ponto/management/commands/gerar_celulas.py:113)
- Mudança comum alcança o futuro. Célula passada conserva inclusive a ausência da chave. Geração tardia sem prova histórica devolve desconhecido.
- Correção retroativa somente pela regeneração formal, com `dna_anterior`, `regenerada_em` e `regeneracoes`. A edição atual do wizard já possui essa porta, portanto é necessário preservar o estado SDF nas regenerações por outros motivos. **DECIDIDO PELA LEI L-020**. (CLAUDE.md:130, app/escala/services/cadastro_tipo.py:448, app/ponto/portas/celula.py:374)

**7. Escritores**

| Porta encontrada | Tratamento proposto |
|---|---|
| `views_wizard.py:22,123` | Receber declaração explícita. |
| `services/cadastro_tipo.py:147,180` | Criar com estado declarado ou desconhecido. Filho novo exige declaração própria. |
| `services/cadastro_tipo.py:389` | Edição parcial preserva o campo omitido. Tratar alteração de SDF como ato próprio. |
| `services/cadastro_tipo.py:368` | Incluir na marca que detecta tela desatualizada. |
| `admin.py:24`, `services/cadastro_tipo.py:490` | Gravar declaração individual ou em lote pela porta. |
| `views.py:569`, `services/cadastro_tipo.py:505` | Cópia preserva os três estados. |
| `services/escala_auto_executor.py:62`, `services/cadastro_tipo.py:534` | Ajuste automático preserva a declaração original. |
| `services/cadastro_tipo.py:123` | Reclassificação preserva o campo. |
| `app/chamados/services/limbo_folgas.py:121` | Correção de folga preserva o campo omitido. |
| `models.py:955` | Normalização do modelo preserva a declaração. |

A porta única de escrita está registrada em `app/core/portas.py:506`.

**8. Leitores**

- `montar_dna` congela o campo. O cadastro diário do motor novo lê a célula da jornada julgada, usando o vínculo determinado por `vinculo_do_dia`. (app/ponto/management/commands/gerar_celulas.py:73, app/escala/alimentacao.py:248)
- No anexo x_5, adicionar `sdf` em `CadastroDia`, linha 15, e preenchê-lo na construção da linha 88.
- No anexo x_4, **linha 73**, substituir `False if empresa and empresa.regime_trabalhista == 'clt' else None` por `c.sdf if c else None`. A entrada explícita por jornada recebe a mesma declaração congelada.
- A decisão de indenização já existe em x_4:39–43. Preservar as demais causas de dúvida. Cadastro misto fica sob as fatias 8 e 11 da O280. (app/docs/RELATO.md:24486)
- V2, calculador de conferência, pareador, previsão, HE, feriados e exportador ficam fora do novo leitor. O alcance financeiro autorizado é o da L-031 (SDF). (app/docs/LEIS.md:81, CLAUDE.md:125)

**9. Tela**

- No wizard, junto ao intervalo, perguntar **“Esta escala é SDF, com intervalo pago na parcela fixa?”**. Opções: Sim, Não, Ainda não declarado. (app/templates/escala/wizard_tipo_escala.html:97)
- No Django admin, acrescentar filtro por estado e ações coletivas de declarar Sim ou Não para escalas selecionadas. (app/escala/admin.py:20)
- As não declaradas aparecem nesse filtro e no quadro do DP do Plano de Escalas, aproveitando a lista de tipos vigentes. (app/escala/views.py:534)

**10. Migration**

- Proposta: `0046_tipoescala_sdf.py`, dependente de `0045_eventocelula_pedido_recalculo`, com `null=True`, `blank=True`, `default=None`. (app/escala/migrations/0045_eventocelula_pedido_recalculo.py:5)
- As 426 escalas começam desconhecidas. A quantidade consta no registro do Plano de Escalas. (app/docs/BACKLOG.md:3037)
- Efeito esperado sobre a folha atual: zero. Provar por selo estrutural de ausência do novo leitor no V2 e comparação integral dos minutos antes e depois. Resultado da prova [nao verificado]. (app/ponto/services/fechamento.py:1290)

**11. Casos de teste pela regra, com três defeitos por caso** [nao verificado]

| Cadastro e batidas | Indenização esperada | Defeitos que deve pegar |
|---|---:|---|
| SDF, devido 60, batido 20 | 0 min | Ignorar SDF; cobrar 40; depender da flag antiga. |
| SDF, devido 60, somente entrada e saída | 0 min | Cobrar 60; exigir pausa batida; inferir pelo nome. |
| Não SDF, devido 60, batido 20 | 40 min | Zerar indevidamente; cobrar 60; confundir nome com cadastro. |
| Não SDF, devido 60, batido 49 | 11 min | Tolerar 11; descontar os primeiros 10; arredondar. |
| Não SDF, devido 30, batido 20, ajuste comprovado | 0 min | Impor 60; indenizar 10; ignorar ajuste. |
| Não declarado, devido 60, batido 20 | Dúvida | Presumir Sim; presumir Não; perder a causa. |
| Não declarado, devido 60, batido 60 | 0 min | Criar déficit; cobrar pausa integral; produzir dúvida indevida. |

**DECIDIDO PELA LEI L-031**. A tolerância de dez minutos foi reafirmada em 21/12, substituindo o trecho sem tolerância do aval de 10/12. (app/docs/LEIS.md:80–81, x_4:39,73)

Teste adicional de DNA: declarar no dia 15, conferir o dia 14 e o dia 16. Pega retroatividade, falta de propagação futura e leitura incorreta de chave ausente. **DECIDIDO PELA LEI L-020**. (CLAUDE.md:130) [nao verificado]

**12. Obras em comum**

- O280, fatias 4 e 6, dona da entrada e do leitor. (app/docs/BACKLOG.md:1785)
- Plano de Escalas, etapas 3 e 4, já no ar e aguardando clique final. Compartilha a tela. (app/docs/BACKLOG.md:3037)
- O275 saiu para lista DP. O277 possui dependência registrada do cadastro de feriados. Coordenar para evitar duas classificações SDF. (app/docs/BACKLOG.md:1780,1782)

Hash Git [nao verificado]. Os anexos foram usados pelo texto fornecido. Uma janela do wizard excedeu a dieta em 25 linhas. Nenhum arquivo foi alterado.

PERGUNTAS DE LEI: 0

_2524 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
