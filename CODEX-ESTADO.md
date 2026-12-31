# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 08:48** · publicado em **31/12/2026 08:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 08:48 · sessao 241720d36191 · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: corrigir a identificação do par relâmpago na intrajornada | onde: app/ponto/calculador/intrajornada.py:65

**BLOQUEIO**

- **B1. Período curto legítimo confundido com turno relâmpago.** A nova guarda examina cada período trabalhado, inclusive dentro de jornada longa. Exemplo, 08:00–12:00 e 12:20–12:25, com pausa cadastrada de 60: trabalho 245, gozado 20, indenização devida 40. O código devolve dúvida pelo último período de cinco minutos. O detector existente julga o turno completo. O produtor admite períodos superiores a 60 segundos. `intrajornada.py:65-74`, `dia_e_pares.py:50-60`, `detectar_par_relampago.py:27-34,65-73`, `LEIS.md:80`. Bloqueia pela entrega incorreta de caso abrangido pela fatia, `CLAUDE.md:166-170`.

**1. Contas à mão**

Ordem das parcelas: trabalho, devido, gozado, suprimido, indenizado, devolvido. Minutos de relógio. Assumo regime CLT, trabalho autorizado e cadastro confirmado, salvo indicação contrária. `LEIS.md:79-82`, `PROMPTS.md:215,1221-1222`.

- **(a)** 360, 15, 0, 15, 15, 0. Código igual. `escala/models.py:20-24`, `intrajornada.py:25-47,84-85`.
- **(b)** 360min01s, 60, 0, 60, 60, 0. Código igual. Se o segundo excedente estiver cortado pela janela, devido 15. `LEIS.md:117`, `intrajornada.py:25-35`.
- **(c)** 540, 60, 0, 60, 60, 60. Código igual. `LEIS.md:79-80`, `pausa_janela.py:80-89`, `intrajornada.py:34-47,84-85`.
- **(d)** No envelope 08:00–17:00, 540 − 25 − 24 = 491. Resultado 491, 60, 49, 11, 11, 11. Código igual. `LEIS.md:80,154`, `intrajornada.py:25-35,75-85`.
- **(e)** Primeiro bloco 365, 60, 55, 5, 5, 5. Segundo 396, 30, 24, 6, 6, 6. Total 761, 90, 79, 11, 11, 11. Código igual com identidades, cadastros e ajuste comprovados. A porta real ainda declara dúvida. `LEIS.md:80,961`, `intrajornada.py:28-35,60-85`, `diff_calculador.py:92`.
- **(f)** Duração declarada de 60, elegível e não indenizável: 720 − 60 = 660. Resultado 660, 60, 60, 0, 0, 0. Código igual. `CORTES.md:1069`, `pausa_janela.py:135-149`, `intrajornada.py:25-43`.

**2. Tolerância**

- Pelo dia inteiro. O corte diz expressamente que interessa o dia com mais de dez minutos. O código soma os candidatos de todas as jornadas identificadas do colaborador e indeniza integralmente acima de 600 segundos. Sem atribuição dos vínculos ou blocos, propaga a dúvida. `CORTES.md:1209`, `LEIS.md:80`, `intrajornada.py:60-85`.

**3. AVISOS**

- `HE fora da janela`: pode ignorar na conta da pausa, cuja duração autorizada vem de `trabalho_base`. `LEIS.md:117`, `intrajornada.py:25`.
- `teto da janela de HE`: idem, com a base já recortada. `pausa_janela.py:104-114`.
- `pausa por duração sem instante`: pode ignorar para esta quantidade, pois o desconto escalar está disponível. `pausa_janela.py:135-149`, `intrajornada.py:25-26`.
- `pausa abaixo do piso`: pode ignorar financeiramente. O juiz já excluiu esse gozo. `turnos.py:499-545`.
- As demais causas impedem a conta e ficam escritas. A exceção legítima é SDF comprovado com ajuste individual desconhecido, cuja indenização continua zero pela isenção. `intrajornada.py:17-24,29-31,69,78-89`, `LEIS.md:81`.

**4–7. Período, dúvidas, cadastro e consultas**

- `max` compara a tupla pelo instante inicial, incluindo a data após meia-noite. Sem segmento, devolve `None`. `intrajornada.py:14`, `periodo.py:288-304`.
- Só pendência sem bloco: seis campos `None`, causa escrita. Aberto: conserva trabalho fechado, demais campos indeterminados. Relâmpago de seis minutos: trabalho 6, indenização indeterminada, ressalvado B1. `intrajornada.py:55-90`, `test_v3_intrajornada_julgada.py:135-148`.
- CCT sem SDF: conserva trabalho, devido, gozado e suprimido quando determinados. Indenização e devolução ficam `None`. `intrajornada.py:36-40,73`.
- **F1.** A guarda SDF alcança todo `regime_trabalhista != 'clt'`, inclusive CCT com supressão zero. É dúvida explícita, excessivamente abrangente nesses casos. Quantidade de pessoas e proporção da casa [nao verificado]. O anexo carece do efetivo por regime. `intrajornada.py:39-40,71-73`.
- L-034 determina piso legal para empresa CLT. A isenção SDF vem da cláusula 25 da CCT. Isso fundamenta a inaplicabilidade da isenção convencional nesse regime. Inexistência da modalidade SDF em empresa CLT [nao verificado]. `LEIS.md:81,84,954`.
- **F2.** `ajuste_individual` hoje chega exclusivamente por argumento explícito. O mínimo sindical existe, mas a prova individual exigida pela cláusula 35 não está demonstrada. Mesmo quando o cadastrado já é 60, a guarda do ajuste produz dúvida desnecessária. `core/models.py:66-67`, `LEIS.md:961`, `intrajornada.py:7,28-34,72-73`.
- **F3.** A identidade e a atribuição por jornada seguem pendentes na alimentação real, dentro do adiamento autorizado. `dia_e_pares.py:41-49`, `cadastro.py:40-48`, `diff_calculador.py:92`.
- **F4.** Trabalho vazio com cadastro de 60 e marca indenizável pode produzir indenização de 60 com `periodo=None`. Falta provar o tratamento dessa fronteira. Ocorrência real [nao verificado]. `intrajornada.py:13-14,25-47,84-85`.
- Consultas adicionais esperadas no DIFF: **zero**. O cadastro carrega antecipadamente `tipo_escala` e `colaborador__empresa`, e o juiz devolve objetos da lista carregada. Tempo em segundos [nao verificado]. `cadastro.py:18-24,40-48`, `escala/alimentacao.py:300-306`.

**8. Decisões de x_5**

- I-1 cumprida. Porta exclusiva e relações carregadas. `diff_calculador.py:92-97`, `cadastro.py:21-22`.
- I-2 cumprida. Piso, segundos, máximo cadastral e ajuste. `intrajornada.py:25-35`.
- I-3 cumprida. Agrupa pela identidade e declara falta dela. `intrajornada.py:17-18,56-61`.
- I-4 cumprida. Tolerância diária. `intrajornada.py:75-85`.
- I-5 cumprida. Marca, pausa batida e pré-assinalação. `intrajornada.py:37-47`.
- I-6 cumprida. Devolução limitada. `intrajornada.py:47,85`.
- I-7 em parte. Último período e SDF implementados, com F1 e F4. `intrajornada.py:14,39-43`.
- I-8 cumprida no recorte autorizado, com F3. `intrajornada.py:60-89`.
- I-9 em parte. Causas expressas, mas B1 classifica indevidamente período legítimo. `intrajornada.py:62-74`.
- I-10 cumprida. Lacunas explicitadas no código e no anexo do construtor. `intrajornada.py:17-24,30-40`.
- I-11 cumprida. Selo inclui apelidos e varre o calculador. `test_s5b_porta_unica.py:77-95`.
- I-12 em parte. Reutiliza o piso existente, porém B1 cria classificação inadequada do relâmpago. `intrajornada.py:4-5,27,65`.

**Proibido dos avais:** v2, fechamento, espelho, folha, migrations, DIA e fatias futuras sem alterações no patch fornecido. Porta sem escrita, sem troca de pagador, sem exceção por pessoa, nome ou CPF. A ressalva de autoridade é B1. `intrajornada.py:1-90`, `diff_calculador.py:92-97`. Teto informado 93/120 e 164/170, dentro do autorizado. Identidade Git da cópia [nao verificado].

**9. Provas**

- **F5.** Faltam SDF com pausa batida e o caso exato 12x36 noturno por duração. B16 usa 6x1 e oito horas brutas. `test_v3_intrajornada_julgada.py:126-128,150-154`.
- **F6.** Faltam pendência sem bloco, jornada sem trabalho e exercício explícito dos avisos da janela. `test_v3_intrajornada_julgada.py:47-59,135-148`.
- **F7.** As respostas principais são literais da regra. A soma das parcelas repete a agregação como propriedade autorizada. O teto da devolução está fixado em 60 e as consultas são testadas em objetos construídos em memória, não na carga real. `test_v3_intrajornada_julgada.py:155-163`.

RED na base, mutantes, suíte, bateria e prova do dinheiro [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:46 · sessao 3ffb3bacc2ea · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suíte | onde: app/ponto/calculador/pontualidade.py:100

**Entregue na cópia, sem commit.** [nao verificado]

- V-1. A dispensa exige que todas as pausas sejam vãos partidos. Gabarito de 591 minutos reais, desconto indeterminado e causa explícita. `app/ponto/calculador/pausa_janela.py:84`
- V-2. Pontas unidas antes do bruto e da cobertura. Gabarito de 480, 10, 210, 270 e 270 minutos. `app/ponto/calculador/pontualidade.py:71`
- V-3. Ausência integral com turno aberto conserva desconto zero, teto `None` e ambas as causas. B15 conserva teto 30. `app/ponto/calculador/pontualidade.py:100-107`
- V-4. As quatro ausências recebem `self.admin`. Demais campos obrigatórios conferidos. `app/ponto/tests/test_o280_bateria_da_lei.py:6632` e `app/ponto/models.py:756-837`
- V-5. Variável `dna` eliminada, B01–B20 preservados e varreduras do selo reunidas, incluindo apelidos, calculador antigo e classificação. `app/ponto/calculador/cadastro.py:86`, `app/ponto/tests/test_o280_bateria_da_lei.py:6837`, `app/ponto/tests/test_s5b_porta_unica.py:66`

**Teto medido contra `2a34fcc9f1`**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 180 | 180 |
| Testes | 200 | 200 | [nao verificado]

**Três mutantes para plantar**

1. `pausa_janela.py:84` — trocar `(len(blocos)>1 and declaradas and all(eh_turno_partido(*p) for p in declaradas))` por `(len(blocos)>1 and eh_turno_partido(*marcos[2:]))`. Cai o subcaso da segunda pausa em `test_o280_bateria_da_lei.py:6893`, pela perda da causa e da indeterminação.
2. `pontualidade.py:71` — trocar `return variacoes, _unir(atrasos), _unir(antecipadas)` por `return variacoes, atrasos, antecipadas`. Cai `test_o280_bateria_da_lei.py:6879`: bruto 490 e cobertura 20, contra 480 e 10.
3. `pontualidade.py:103` — trocar `base._replace(teto=None, causa=('ausência integral', *causa) if base is zeros else causa)` por `base._replace(teto=max(0,c.regua.previsto_min-real), causa='ausência integral') if base is zeros else pendente._replace(causa=causa)`. Cai o subcaso de ausência integral aberta em `test_o280_bateria_da_lei.py:6894`: teto 240 e dúvida omitida.

Usei o plano anexado e reuni os casos V-1 e V-3 em subtestes independentes, cobrando também o desconto final.

REDs executados, mutantes e suíte [nao verificado]. Certificação a cargo do Code e do opus. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:41 · sessao 1a6cb9068a49 · O280 · leitura · origem=Code

RESUMO: três bloqueios de conta confirmados, consulta com cura de outro dono | proximo: volta de 180 linhas de produto e 200 de teste | onde: app/ponto/calculador/pontualidade.py:90-129

### 1. Julgamento dos quatro bloqueios

- **B1 — Consulta.** A fatia 5 introduziu o chamador. O custo já existia no juiz: consulta de vínculo por dia, colaborador por pessoa e assinaturas por competência. O cache evita repetir assinaturas, mas conserva a consulta diária. `app/ponto/calculador/dia_e_pares.py:95-105`, `app/escala/services/escala_certa.py:31-47`.
- Para 30 pessoas com uma folga trabalhada cada, são pelo menos 30 consultas de vínculo, contra uma para uma pessoa. O teste substitui justamente essa autoridade por um mock. `app/escala/servico_jornada.py:41-64`, `app/ponto/tests/test_o280_bateria_da_lei.py:6625-6628`.
- **Fila pelo critério de desempenho do aval.** O chamador exclusivo é o comando de comparação. O aval protege a velocidade da batida e do recálculo. Entretanto, o RED de `x_3_decisoes.md:16` exige carga em lote por fonte. Essa exigência precisa de ressalva expressa para o pouso com a consulta em fila. `app/docs/CORTES.md:3902`, `CLAUDE.md:166-171`, `app/ponto/management/commands/diff_calculador.py:67-94`.
- **B2 — Verdadeiro.** Vão 12h–16h = 240 min, segunda pausa 18h–19h = 60 min. A guarda reconhece o primeiro vão como partido e pula a confirmação inteira. Real = 231 + 360 = 591. A segunda pausa fica sem causa de dúvida. `app/ponto/calculador/pausa_janela.py:78-92,130-135`.
- **B3 — Verdadeiro.** O alinhamento ocupa as entradas de 08h e 15h com 15h10 e 16h. Pontas de atraso de 430 e 60 min, cuja união mede 480. A parcial de 15h–15h10 cobre atualmente 20 min, embora tenha apenas 10. `app/escala/utils.py:556-605`, `app/ponto/calculador/pontualidade.py:46-75`.
- Nesse exemplo, real = 210 e teto = 270. A conta atual e a corrigida chegam ao mesmo desconto final de 270, mas publicam brutos e cobertura diferentes. O RED precisa cobrar esses campos. `app/ponto/calculador/pontualidade.py:128-142`.
- **B4 — Verdadeiro.** Previsto 480, fechado 240 e entrada ainda aberta. O retorno antecipado escreve teto 240 e esconde a dúvida. A dispensa do desconto continua determinada pela ausência integral. `app/ponto/calculador/pontualidade.py:87-106`, `app/docs/CORTES.md:890`.

### 2. Menor cura em produto

**B2 — substituir a linha 84 de `app/ponto/calculador/pausa_janela.py`:**

```python
(len(blocos)>1 and eh_turno_partido(*marcos[2:])) or
```

por:

```python
(len(blocos)>1 and declaradas and all(eh_turno_partido(*p) for p in declaradas)) or
```

A dispensa da confirmação fica restrita ao cadastro composto por vãos partidos. Com pausa comum adicional, a guarda da ata volta a funcionar. Real 591, causa de pausa não confirmada, desconto indeterminado. **+0 linha.** `app/ponto/calculador/pausa_janela.py:84-92,132-135`.

**B3 — substituir** `return variacoes, atrasos, antecipadas` **por** `return variacoes, _unir(atrasos), _unir(antecipadas)`. Reutiliza a união existente, antes dos brutos e da cobertura. **+0 linha.** `app/ponto/calculador/pontualidade.py:71,128-129`, `app/ponto/calculador/pausa_janela.py:22-27`.

**B4 — retirar o retorno integral das linhas 90–93 e substituir as linhas 104–106 de `app/ponto/calculador/pontualidade.py` pelo trecho:**

```python
if causas or not rs or not pares:
    causa = tuple(dict.fromkeys(causas)) or ('sem par ou pausa julgada',)
    base = zeros if dia in ausencias_inteiras_por_dia else pendente
    resposta[dia] = base._replace(teto=None, causa=('ausência integral', *causa) if base is zeros else causa)
    continue
if dia in ausencias_inteiras_por_dia:
    resposta[dia] = zeros._replace(causa='ausência integral', teto=max(0, c.regua.previsto_min-real))
    continue
```

**+1 linha líquida.** No aberto, desconto zero, teto `None` e ambas as causas. No B15 fechado, permanece teto 30. `app/ponto/tests/test_o280_bateria_da_lei.py:6900-6903`.

### 3. O que entra e o que sai

| Alteração proposta | Linhas |
|---|---:|
| Eliminar a variável `dna` e usar `(cel.dna or {}).get('marcos')` diretamente, pois `cel.dna` já é lido anteriormente. `app/ponto/calculador/cadastro.py:72,86-88` | −1 produto |
| B2, inserir caso `B2 partido segunda pausa pendente`, real 591, aproveitando o verificador de pendência existente. `app/ponto/tests/test_o280_bateria_da_lei.py:6704-6710,6788-6789` | +1 teste |
| B3, acrescentar cenário, parcial, chamada e afirmação de brutos 480, cobertura 10, real 210, atraso 270 e teto 270. `app/ponto/tests/test_o280_bateria_da_lei.py:6873-6878` | +4 testes |
| B4, parametrizar B12/B13 com terceiro caso, ausência integral, teto `None`, desconto zero e ambas as causas. Duas linhas de tabela e uma de iteração das causas. `app/ponto/tests/test_o280_bateria_da_lei.py:6888-6893` | +3 testes |
| Eliminar `setUp` que apenas cria o apelido `self.porta`. Usar a função diretamente nos quatro sítios. `app/ponto/tests/test_o280_bateria_da_lei.py:6797-6798,6834-6836,6859` | −2 testes |
| Unificar as duas varreduras do selo. Preservar a exclusão antiga para o teste antigo e aplicar o teste de pontualidade a toda a árvore. São 15 adições contra as atuais 21, incluindo a prova de apelido e classificação. `app/ponto/tests/test_s5b_porta_unica.py:66-96` | −6 testes |

Não retiraria nenhum B01–B20. B02 e B06 têm gabarito de seis minutos em comum, mas provam respectivamente a régua padrão e a vigência da régua. `app/ponto/tests/test_o280_bateria_da_lei.py:6842,6854-6860`.

### 4. Conta contra a base

- **Produto:** 180 + 1 − 1 = **180/180**.
- **Teste:** 200 + 8 − 8 = **200/200**. [nao verificado]
- As três curas cabem. A cura do carregamento do juiz permanece na fila indicada no B1. Teto adicional para essa obra [nao verificado].
- Contagem projetada sobre o patch fornecido. A cópia está sem metadados Git, portanto identidade do commit, `numstat` final e execução dos REDs [nao verificado]. [nao verificado]

### 5. Fatia 6

- Reaplicar a guarda corrigida de `pausa_janela.py:84` na árvore da fatia 6 e rever os casos de turno partido com segunda pausa. Os 591 minutos de pares fechados continuam disponíveis, agora acompanhados da pendência.
- Se a fatia 6 consumir pontualidade, deve considerar teto `None` mesmo com desconto zero por ausência integral e os brutos unidos. `app/ponto/calculador/pontualidade.py:71,90-106`.
- Nenhuma alteração proposta em `dia_e_pares.py`. A construção efetiva da fatia 6 [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 08:40 · sessao 55e52c9c9d24 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: devolver à sessão o defeito da seleção após o swap real | onde: app/templates/colaboradores/vincular.html:146

Conferência pelo código da cópia e pelo patch fornecido. Hash independente, execução dos testes, mutantes e fotos [nao verificado]. [nao verificado]

**1. Aval, item por item**

- **1.1 Cumprido.** “bolinha azul com a inicial, nome em negrito 12, empresa pequena e cinza embaixo; so o nome pesa. O alfinete de quem tem local fica ao lado do nome, so o icone, sem a pilula.” `app/templates/colaboradores/partials/vinculo_row.html:10-21`, `app/templates/colaboradores/vincular.html:18-23`.
- **1.2 Cumprido.** “matricula em letra 11, cinza, sem negrito; posto em letra 12, sem negrito, com a praca pequena e cinza embaixo; Ok e App com a pilula pequena da Central, nas cores de hoje.” `app/templates/colaboradores/partials/vinculo_row.html:6-55`.
- **1.3 Cumprido.** “em cima o tipo e a pausa, ou o INT; embaixo o horario. O apelido, os dias da semana, o desenho do turno e a data de inicio vao para a dica do mouse, e continuam no painel.” Forma curta opcional e assinatura acompanhada. `app/core/templatetags/hasner_filters.py:77-109`, `app/core/juizes.py:1032`, `app/templates/colaboradores/partials/painel_vinculo.html:44`.
- **1.4 Em parte — bloqueio 1.** “A pessoa aberta fica com o fundo #eff6ff, tambem na linha par, e abre por mouse ou por teclado, com o foco no nome.” Estilo e abertura corretos. A marca desaparece após a conclusão do swap real. `app/templates/colaboradores/vincular.html:16-19,114-119,145-150`.
- **1.5 Cumprido no código.** “FICAM as seis colunas, a ordem delas, a ordenacao pelo titulo, as paginas de 25 e o clique. Texto que nao couber corta com reticencias e aparece inteiro na dica. Sai o vao branco entre o filtro e a tabela.” `app/templates/colaboradores/vincular.html:9-24,61-71`, `app/colaboradores/views.py:120`. Medidas reais [nao verificado].
- **1.6 Cumprido.** “A bolinha e a pilula pequena viram classe em app/static/css/hasner-ponto.css. A Central nao se toca aqui”. `app/static/css/hasner-ponto.css:483-490`, `app/templates/chamados/partials/_lista_resumo.html:65-75`.

**2. Ficha longa e escape**

Sim, pela comparação com o patch dado. Com `curta=False`, os retornos anteriores, inclusive `None`, exceção e `linha=True`, seguem pelo mesmo código. `app/core/templatetags/hasner_filters.py:77-120`.
Censo das 15 chamadas em templates:
- Padrão — `app/templates/escala/wizard_tipo_escala.html:56,61`, `app/templates/escala/_wizard_preview.html:4`, `app/templates/escala/minha_escala.html:24`.
- Catálogo — `app/templates/escala/_tipos_resultado.html:12,43`.
- Compacta anterior — `app/templates/core/gestao_campo.html:24`, `app/templates/ponto/_fech_linha.html:42`, `app/templates/folha/_gestao_colunas.html:38`.
- Painéis — `app/templates/colaboradores/partials/agenda_modal.html:25,154`, `app/templates/colaboradores/partials/painel_colaborador.html:73`, `app/templates/colaboradores/partials/painel_vinculo.html:44`, `app/templates/colaboradores/partials/painel_posto.html:58`.
- Curta nova — `app/templates/colaboradores/partials/vinculo_row.html:35`.
- Chamadas diretas em testes — `app/escala/tests/test_leitores_segundo_intervalo.py:234,242,243`, `app/colaboradores/tests/test_vincular_linha.py:111-118`.
- Corpo e `title` escapados por `format_html`, inclusive no fallback. `app/core/templatetags/hasner_filters.py:87-105`.

**3. Conteúdo da escala**

- Duas pausas completas, na ordem cadastrada, e INT preservado. `app/escala/models.py:328-345`, `app/core/templatetags/hasner_filters.py:93-105,198-202`.
- Intermitente aparece com horário vazio quando a definição é flexível, descrita na dica. Sem escala continua “A definir”. `app/escala/models.py:483-488,552-568`, `app/templates/colaboradores/partials/vinculo_row.html:31-36`.
- Falha das partes conserva o texto anterior escapado, inteiro na dica. A falha fica sem indicação explícita, conforme o fallback existente. `app/core/templatetags/hasner_filters.py:83-91`.
- Textos longos permanecem inteiros nos atributos `title`. `app/templates/colaboradores/partials/vinculo_row.html:14-28`, `app/core/templatetags/hasner_filters.py:102-105`.

**4. Gestos** — Nome, linha, alfinete e pílula chegam ao único `onclick` do `tr`. Enter e Espaço acionam o botão nativo `type="button"`, fora do formulário. Uma abertura, um pedido por gesto. `app/templates/colaboradores/partials/vinculo_row.html:2-21`, `app/templates/colaboradores/vincular.html:37-42,114-126`.

**5. Seleção — bloqueio 1.** A especificidade da regra azul vence linha par e hover, preservando a tarja. Entretanto, o HTMX restaura a classe recebida do servidor durante o settle, depois do `afterSwap`, apagando `ativo`. A resposta de posto, inclusive recusado, e a de escala usam a mesma linha sem `ativo`. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/colaboradores/partials/vinculo_row.html:3`, `app/colaboradores/views.py:453-463,496-497`. A entrega obrigatória L-6 fica incompleta pelo `CLAUDE.md:167-169`.
**Fila 1.** Se a resposta de A chega com B selecionado, a busca pelo ID atual aponta para B. Permanece a corrida anterior entre respostas de carregamento do painel, que aplicam HTML independentemente do CID atual. `app/templates/colaboradores/vincular.html:122-148`. Ocorrência real [nao verificado].

**6. Página antiga.** Abre, ordena e grava pelo contrato preservado de ID, células e `onclick`. `app/templates/colaboradores/partials/vinculo_row.html:2-49`, `app/templates/colaboradores/partials/painel_vinculo.html:127-154`.
**Fila 2.** A página antiga carece do CSS local novo. Aparência e rolagem após receber a linha nova [nao verificado].

**7. Ordenação e largura.** As seis expressões `data-value` são literalmente iguais às do patch anterior. O motor continua lendo essas chaves, ajustando larguras e restaurando preferências. Os 34% são a largura inicial nova da escala. `app/templates/colaboradores/partials/vinculo_row.html:6-49`, `app/static/js/hasner-table.js:35-42,88-111,131-218`, `app/templates/colaboradores/vincular.html:66`.

**8. Caixa relativa.** Contém o posicionamento do `sr-only`. O cabeçalho continua sticky no mesmo ancestral rolável, a régua é relativa ao `th`, os menus mantêm seus próprios contextos e o aviso está ancorado em `.vinc-topo`. Nenhuma outra tela usa `vinc-table-wrap`. `app/static/css/hasner-ponto.css:453-455,515`, `app/templates/base.html:27-79`, `app/templates/colaboradores/vincular.html:9-12,60`. Resultado visual [nao verificado].

**9. Acessibilidade.** Nome acessível derivado do conteúdo, foco visível e um botão por linha na ordem do DOM. Inicial e ícones decorativos ocultos do leitor. Alfinete identificado. `app/templates/colaboradores/partials/vinculo_row.html:10-21,40-51`, `app/templates/colaboradores/vincular.html:19`.
**Fila 3.** Cinza `#94a3b8` sobre `#eff6ff` tem contraste calculado de 2,36:1. É a cor do modelo avalado, mas insuficiente para texto pequeno. Dicas e estado de seleção também merecem conferência por teclado e leitor. `app/templates/colaboradores/vincular.html:16,23`, `app/templates/chamados/partials/_lista_resumo.html:66`.

**10. Testes.** O patch acrescenta as provas sem reduzir as anteriores. `app/core/tests/test_modelo_da_casa.py:89-100`.
**Fila 4.** Repor `htmx-request` a cada 50 ms comprova apenas que o aviso fica opaco sob a classe forçada. Enfraquece a observação da persistência da classe e não comprova o aviso durante um pedido real. `app/colaboradores/tests/test_vincular_linha.py:57-69`.
**Fila 5.** A prova do swap usa `outerHTML` e evento sintético, sem settle. A medida `cabe` verifica apenas a escala de uma pausa. O mouse testa a matrícula, sem provar separadamente nome, pino e pílula. `app/colaboradores/tests/test_vincular_linha.py:62,83-93`. Mordida dos nove mutantes [nao verificado].

**11. Proibido e teto — pelo patch fornecido**

- Gravações, recusas e perguntas do painel preservadas. `app/colaboradores/views.py:397-497`.
- Escala, posto e folga reais sem alteração no patch. Dados de produção [nao verificado].
- Aparência de outras telas preservada pelos seletores exclusivos e pela ficha longa. `app/static/css/hasner-ponto.css:483-490`, `app/core/templatetags/hasner_filters.py:106-120`.
- Gaveta, atualização por trás dela e peças 2/3 não introduzidas. `app/templates/colaboradores/vincular.html:37-42,77-81`.
- Nenhuma alteração em `ponto/`, `folha/`, migrations, JS, service worker ou base consta do patch. Comparação independente [nao verificado].
- Teto respeitado pela recontagem do patch, **66/90 linhas de produto e 126/130 de teste**. `app/colaboradores/tests/test_vincular_linha.py:118`, `app/core/tests/test_modelo_da_casa.py:89-97`.

## 31/12 08:39 · sessao fe5ea64330fd · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: suíte, mutantes e APROVA-DIFF pelo Code | onde: app/chamados/services/fio.py:453

- **K-1.** Teto de 1.238 para 100 consultas, ante as 88 informadas no anexo. Folga de 12. `app/chamados/tests/test_selo_teto_modal.py:188`
- **K-2.** Dublês completados, com todas as afirmações preservadas. `app/folha/tests/test_os6_botao_do_dia_c2.py:158`
- **K-3.** Duas leituras cruas eliminadas. Batidas futuras consultadas em lote; a projeção existente do C6 preserva a seleção da consulta avulsa. ALLOWLIST dispensada. `app/chamados/services/fio.py:453–467`

**Nomes conferidos no caminho do modal:** `PerguntaDisputa.objects.only`, `Prefetch`, `prefetch_related_objects`, `timezone.now`, `explicador.carga_batidas_do_explicador`, `followups.all` e os argumentos adicionais dos leitores de explicação e regularização. `app/chamados/services/fio.py:645–790`

**Mutantes para a sessão:**
- Restaurar `TETO = 1238` — reproduz o RED de `test_selo_teto_modal.py:155`.
- Retirar o dublê `PerguntaDisputa` — reproduz o NameError de `fio.py:645`.
- Restaurar qualquer comparação crua removida — reproduz o RED de `test_contract_leitores_vitalidade.py:364`.

**Teto respeitado:** produto 4/4, testes 10/20 linhas acrescentadas. `git diff --numstat HEAD` e `git diff --check HEAD` conferidos. [nao verificado]

Suíte, mutantes e medição após o diff [nao verificado]. [nao verificado]

## 31/12 08:39 · sessao 067a69c8336b · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs, mutantes e suíte, seguido da verificação opus | onde: app/ponto/calculador/intrajornada.py:50

Construção entregue na cópia de O280, com os quatro arquivos autorizados.

**Caso de origem:** os testes estabelecem trabalho de 540 minutos, devido de 60, gozado de zero, indenização de 60 e devolução de 60 ao limite da HE. A fronteira de 50 minutos e a de 49min59s também estão cobertas. Execução [nao verificado]. `test_v3_intrajornada_julgada.py:64,75-76`. [nao verificado]

## Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| [intrajornada.py](app/ponto/calculador/intrajornada.py) | 90 |
| [diff_calculador.py](app/ponto/management/commands/diff_calculador.py) | 3 |
| **Produto** | **93/93** |
| [test_v3_intrajornada_julgada.py](app/ponto/tests/test_v3_intrajornada_julgada.py) | 163 |
| [test_s5b_porta_unica.py](app/ponto/tests/test_s5b_porta_unica.py) | 1 |
| **Testes** | **164/164** | [nao verificado]

Contagem por `git diff --numstat HEAD`, complementada pelo `--no-index` para os dois arquivos novos.

## I-1 a I-12

Referências abreviadas nesta entrega.

- **I** — `app/ponto/calculador/intrajornada.py`
- **T** — `app/ponto/tests/test_v3_intrajornada_julgada.py`
- **D** — `app/ponto/management/commands/diff_calculador.py`
- **S** — `app/ponto/tests/test_s5b_porta_unica.py`

| Decisão | Construção |
|---|---|
| I-1 | Porta exclusiva em I:50, chamada por D:92-93. |
| I-2 | Piso pela duração autorizada, em segundos, combinado com o cadastro. I:25-35. |
| I-3 | Agrupamento pela identidade julgada. Bloco único usa sua entrada. Identidade ausente gera dúvida. I:17-18,56-61. |
| I-4 | Tolerância diária conjunta, superior a 600 segundos. I:75-85. |
| I-5 | Leitura da marca indenizável, da pré-assinalação e da pausa batida. I:37-45. |
| I-6 | Devolução limitada ao intervalo retirado do previsto. I:47,85. |
| I-7 | Último período identificado e tratamento de SDF comprovado. I:14,39-43. |
| I-8 | Cadastro atribuído por jornada e propagação da incompletude. I:19-24,70-89. |
| I-9 | Causas escritas, valores indeterminados e trabalho comprovado conservado. I:13-24,62-69. |
| I-10 | As lacunas de alimentação são explicitadas em I:17-20,30-31,39-40. |
| I-11 | Selo estendido, incluindo aliases e chamadas internas ao calculador. S:77-95. |
| I-12 | Reuso de `piso_intervalo_art71` e do limite existente de par relâmpago. I:4-5,27,65. |

## REDs entregues

O motivo esperado do vermelho na BASE é a ausência da porta importada em T:9. A execução cabe ao Code. [nao verificado]

| Casos | Resposta escrita pela regra | Teste | [nao verificado]
|---|---|---|
| B01–B04 | Devido de 0, 15, 60 e 60 minutos, respectivamente. | T:47 |
| B05 | Trabalho 480, indenização zero. | T:61 |
| B06 | Trabalho 540, indenização e devolução 60. | T:64 |
| B07 e marcada com batida | Trabalho 520, indenização 40 em ambos. | T:65-66 |
| B08 | Supressão 10, indenização zero. | T:73 |
| B09 | Indenização 11, atribuída ao período após 14h24. | T:74,83 |
| B10 | Indenização de 10min01s. | T:76 |
| B11 | Trabalho 270, indenização zero. | T:85 |
| B12 | Devido 15, gozado 30, indenização zero. | T:88-89 |
| B13 | Trabalho 780, parcela normal zero, total indeterminado. | T:91-99 |
| B14 | Indenização 11 com dois cadastros comprovados. Sem atribuição, dúvida. | T:100-112 |
| B15 | Devido 30 em jornadas independentes e 60 na mesma jornada. | T:114 |
| B16 | Trabalho 420, indenização zero na virada do ano. | T:126-128 |
| B17 | Indenizações 0 e 15 nos respectivos dias, respeitando a vigência. | T:129-133 |
| B18 | Trabalho 500, indenização indeterminada. | T:135-140 |
| B19 | Trabalho 540, indenização 60. | T:141-142 |
| B20 | Trabalho 780, indenização 60, devolução zero. | T:143-144 |
| Par relâmpago | Trabalho 6, indenização indeterminada. | T:145-148 |
| SDF | Zero quando comprovado, dúvida sem cadastro. | T:150-154 |
| Propriedades | Repetição, soma das parcelas, limites e zero consultas adicionais para 1 e 30 pessoas. | T:155-163 |

## Dez defeitos para plantar

Mutantes descritos para execução pelo verificador. Nenhum resultado de mutação foi certificado nesta sessão. [nao verificado]

| Nº | Trecho literal | Troca do mutante | RED que deve cair |
|---|---|---|---|
| 1 | `piso = piso_intervalo_art71(segundos/60)` — I:27 | Aplicar o piso somente quando `segundos > 21600`. | B02, T:47 |
| 2 | `devido = max(piso, c.regua.intra_cadastrada_min)` — I:34 | Substituir o termo cadastral por `c.regua.intra_cadastrada_min or 60`. | B01/B02, T:49-50 |
| 3 | `trabalho = sum(r.minutos_trabalho for r in rs)` — I:13 | Descontar `devido` do trabalho quando marcada e sem pausa batida. | B06, T:64 |
| 4 | `if fatos.sdf or (not marcada ...` — I:41 | Retirar a isenção da pré-assinalada confirmada. | B05, T:63 |
| 5 | `if fatos.sdf or (not marcada ...` — I:41 | Eximir toda escala com `not marcada`, inclusive com batida. | B07, T:65 |
| 6 | `suprimido = max(0, devido*60-gozo)` — I:35 | Dividir o devido entre as pausas e tolerar separadamente cada déficit de até 600 segundos. | B09, T:74 |
| 7 | `devido*60-gozo` — I:35 | Trocar `gozo` por `round(gozo/60)*60`. | B10, T:76 |
| 8 | `valores = [sum(getattr(p, k) for p in partes)` — I:86 | Inserir `partes = partes[:1]` antes da agregação. | B13, T:98 |
| 9 | `cadastros_por_jornada.get((dia, identidade))` — I:72 | Reutilizar o primeiro cadastro nas demais jornadas com atribuição. Para a variante entre datas, reutilizar o primeiro cadastro diário em I:70. | B14, T:104, e B17, T:133 |
| 10 | `devolucao=min(indenizado, teto)` — I:85 | Trocar por `devolucao=indenizado`. | B20, T:144 |

Mutantes complementares para as demais guardas.

- Trocar `total > 600` por `total >= 600` em I:84. B08 deve cair, T:73.
- Usar o bruto incluindo a pausa na escolha do piso em I:27. B12 deve cair, T:89.
- Trocar `max` por `min` na escolha do período em I:14. B09 deve cair, T:83.
- Retirar a parcela escalar da pausa por duração em I:26. B16 deve cair, T:128.
- Retirar a exigência de ajuste comprovado em I:29-33. B14 deve cair, T:106-109.
- Retirar a guarda de SDF em I:39-43. O caso SDF deve cair, T:153-154.
- Retirar a propagação de causas em I:23-24. B18 deve cair, T:139.
- Introduzir uma consulta ORM na composição. A propriedade em T:157 deve cair.
- Invocar a nova porta na versão lateral por apelido de importação. O selo em S:87-95 deve cair.

## Lacunas que permanecem

- **Identidade em dias com vários blocos.** O juiz publica a identidade, porém `DiaEPares` ainda a descarta. A conta aceita identidades fornecidas explicitamente e declara dúvida quando faltam. `app/ponto/calculador/dia_e_pares.py:49`, I:60.
- **Dia misto e dois vínculos na mesma data.** B13 e B14 provam as parcelas com atribuição fornecida nos testes. Na alimentação real, o cadastro continua respondendo por dia. O fechamento completo fica para as fatias 8 e 11. `app/ponto/calculador/cadastro.py:40-48`, T:91-112.
- **SDF.** O cadastro específico ainda falta. Nas empresas CCT sem essa informação, a indenização sai indeterminada. `app/docs/BACKLOG.md:2980`, I:39-40,71-73.
- **Ajuste individual.** A existência do mínimo convencional reduzido precisa vir acompanhada da comprovação do ajuste. Sem essa comprovação, há dúvida expressa. I:28-33.

**LEI-AKITA:** origem=app/ponto/calculador/intrajornada.py, testemunha=o dia, a pausa e o cadastro julgados, RED=test_v3_intrajornada_julgada, quem-mais-le=diff_calculador.py:92, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0.**

Suíte, REDs executados, mutantes executados e impacto em produção [nao verificado]. A certificação permanece com o Code e o opus verificador. [nao verificado]

## 31/12 08:34 · sessao 6ea8203d2008 · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutante e suite | onde: app/templates/colaboradores/vincular.html:12

- V-1: `position:relative` aplicado à caixa da tabela. [nao verificado]
- V-2 a V-4: medida da página nas duas larguras, espera de até 5 segundos e diagnóstico por medida (`app/colaboradores/tests/test_vincular_linha.py:50`).
- Mutante: remover `position:relative`. Esperado: falha na medida `pagina` (`app/colaboradores/tests/test_vincular_linha.py:69`).
- Teto: produto **1/2**, teste **3/4**. `git diff --check` limpo. [nao verificado]
- RED escrito antes da cura. Execução e certificação pela sessão [nao verificado].

LEI-AKITA: origem=app/templates/colaboradores/vincular.html:12, testemunha=.vinc-table-wrap, RED=app/colaboradores/tests/test_vincular_linha.py:69, quem-mais-le=só esta tela, juizes novos=0, padrao=n/a (medida).

## 31/12 08:34 · sessao 40db232db745 · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir carga em lote, conservação das pausas, cobertura das pontas e propagação da dúvida | onde: app/ponto/calculador/dia_e_pares.py:104

### Bloqueios — CLAUDE.md:166-171

1. **Consultas crescem por pessoa e dia.** A certeza da escala consulta novamente o vínculo e carrega assinaturas por colaborador. O teste substitui essa autoridade por um mock. A propriedade obrigatória do lote não foi cumprida. `app/escala/services/escala_certa.py:31-47`, `app/ponto/tests/test_o280_bateria_da_lei.py:6625`
2. **Regressão da fatia 3.** Cadastro 08h–22h, vão partido 12h–16h e segunda pausa 18h–19h. Pares 08h09–12h e 16h–22h, sem confirmação da segunda pausa. A guarda nova pula toda a verificação de pausa. Publica 591 minutos reais e desconto zero, embora a segunda pausa esteja indeterminada. `app/ponto/calculador/pausa_janela.py:82-92,132-135`
3. **Cobertura repetida.** Cadastro partido 08h–12h/15h–19h, pares julgados 15h10–15h40 e 16h–19h. Surgem pontas de atraso 08h–15h10 e 15h–16h. Uma parcial 15h–15h10 cobre os mesmos dez minutos duas vezes. A união protege os períodos de abono, mas não as pontas sobrepostas. `app/ponto/calculador/pontualidade.py:46-75,80-81,129`
4. **Dúvida escondida pela ausência integral.** Com ausência integral, previsto 480, 240 fechados e outra entrada aberta, a resposta publica teto 240 e causa exclusivamente de ausência integral. A dispensa do desconto é determinada, a parcela descoberta permanece incerta. O retorno antecede a guarda do aberto. `app/ponto/calculador/pontualidade.py:87-105`

### 1. Seis contas pela regra

Cadastro de referência com 480 minutos previstos e tolerância 5/10. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:3636`

| Caso | Conta manual | Resposta por leitura do código |
|---|---|---|
| Atraso 5min59s | 359/60 = 5,9833 min | Atraso integral de aproximadamente 5,9833. `pontualidade.py:42-43,123-140` |
| Entrada +6, saída −5 | 6+5=11, teto 11 | Atraso 6, antecipada 5. `pontualidade.py:123-140` |
| 11 numa ponta | 11 excede ambos os limites | Desconto integral de 11. `pontualidade.py:123-140` |
| Par repetido, atraso 9 | 231+210=441, teto 39 | Atraso 9, antecipada zero. `pausa_janela.py:100`, `pontualidade.py:86,94,136` |
| Abono com período e crédito solto | A25−15−8=2. S40−30=10 | Atraso 2, antecipada 10. `pontualidade.py:128-142` |
| Entrada 20 antes, saída normal | Real 500, trabalho 480, fora 20, teto zero | Atraso e antecipada zero. `pausa_janela.py:115-126`, `pontualidade.py:136` |

### 2–6. Fronteiras da conta

- **Tolerância.** Zero, `None` e vazio usam 5/10. Maior, como 8/12, vale integralmente. Um positivo inferior ao piso também seria usado pelo cálculo, mas a porta de cadastro o rejeita. `pontualidade.py:123`, `app/core/models.py:84-87`, `app/core/views_config.py:319-339`
- **Folga incerta.** Conserva os 240 minutos do exemplo, base HE zero com causa `escala incerta`, desconto indeterminado. O 100% ainda não é calculado por esta porta. `pausa_janela.py:63,73-74,114-126`, `pontualidade.py:86-105`
- **Virada.** A entrada continua no trabalho do turno que cruza. No caso 08, real 540, publicado 520 e fora 20. O teto usa diretamente 540. A nova guarda das pausas, entretanto, cria o bloqueio 2. `pausa_janela.py:84,118-126,143-147`, `pontualidade.py:136` [nao verificado]
- **Aberto, relâmpago e L-084.** As situações reconhecidas produzem desconto `None` com causa. Há as exceções dos bloqueios 2 e 4. `pontualidade.py:87-105`
- **Dia misto.** O caso testado fica pendente. A classificação continua diária, e dois blocos internos ao envelope de um turno partido podem passar pela guarda sem atribuição individual comprovada. `diff_calculador.py:82`, `pontualidade.py:114-117`
- **Créditos.** Dois créditos soltos de 3 e 5 somam 8 e abatem até o atraso residual. Abono que atravessa o marco cobre somente a interseção com a ponta. A exceção de sobreposição está no bloqueio 3. `pontualidade.py:31-37,74-75,141`, `app/ponto/services/credito_parcial.py:86-97`
- **Ausência integral com dia fechado.** Real 450, desconto zero, parcela descoberta 30, conforme a regra. `app/docs/CORTES.md:890`, `pontualidade.py:90-93`

### 7. Consultas e alcance

Cadastro tem prova escrita de seis consultas, pares de sete, créditos de duas e cálculo puro de zero. A classificação real introduz o crescimento apontado no bloqueio 1. `app/ponto/tests/test_v3_cadastro_por_dia.py:130-131`, `app/ponto/tests/test_o280_bateria_da_lei.py:6619,6641,6833`

A porta nova tem chamador exclusivo no ramo de comparação. A lavratura lateral continua usando `insumos_do_calculador` e `rubricas_por_dia`, sem campo novo. Folha, tela, PDF e TXT têm impacto estático zero pelo caminho novo. Impacto executado [nao verificado]. `diff_calculador.py:78-94`, `app/ponto/services/fechamento.py:1525-1554`

### 8. Decisões

| Decisão | Veredito |
|---|---|
| P-1 | Cumprida. `diff_calculador.py:80-94` |
| P-2 | Cumprida para cadastro válido. `pontualidade.py:123-128` |
| P-3 | Parcial, pela geometria do bloqueio 3. `pontualidade.py:46-71` |
| P-4 | Não cumprida integralmente, bloqueio 3. `pontualidade.py:74-75,129` |
| P-5 | Parcial, bloqueio 2. `pausa_janela.py:82-92,118-126` |
| P-6 | Classificação repassada, carga em lote incompleta. `dia_e_pares.py:102-105` |
| P-7 | Não cumprida integralmente, bloqueios 2 e 4. `pontualidade.py:90-105` |
| P-8 | Cumprida. `app/ponto/services/credito_parcial.py:86-97` |
| P-9 | Autoridades existentes reutilizadas. A classificação por bloco continua sem autoridade suficiente. `pontualidade.py:46-71,114-117` |
| P-10 | Parcial. Guarda geométrica insuficiente para certificar todo dia misto. `pontualidade.py:114-117` |
| P-11 | Cumprida nos gabaritos escritos B07, B14 e B15. `test_o280_bateria_da_lei.py:6861,6894,6900` |
| P-12 | Cumprida para chamadas diretas e apelidos de importação. `test_s5b_porta_unica.py:38-44,76-95` |

**Proibido do aval:** v2, fechamento, espelho e folha ausentes do diff fornecido; troca de pagador e gravação em competência entregue ausentes da porta nova; DIA e fatia 8 ausentes do diff; sem exceção por pessoa, nome de colaborador, CPF ou migration introduzidos. Lei nova não identificada, ressalvados os defeitos acima. `diff_calculador.py:67-94`. Identidade Git e impacto efetivo [nao verificado].

### 9. Provas

Gabaritos B01–B20 literais, com propriedades de idempotência, soma e independência de outro dia. Caso 08 corrigido pela L-097, com afirmação adicional dos 540 reais e 20 fora. Selo alcança inclusive o calculador antigo e `from ... import ... as ...`. `test_o280_bateria_da_lei.py:6664,6772,6830-6921`, `test_s5b_porta_unica.py:76-95`

Tetos declarados no anexo de 180/180 e 200/200. RED executados, dez mutantes, suíte inteira e prova do dinheiro [nao verificado]. [nao verificado]

### Fila

1. Cobrir tolerância positiva inferior ao piso em cadastro legado. `pontualidade.py:123`
2. Completar prova da recusa vencida pelo carregador real, pendente do laudo da fatia 3. `dia_e_pares.py:85-93`
3. Acrescentar fronteiras de segundos, abono atravessando marco e duas parciais sem período aos testes. `test_o280_bateria_da_lei.py:6839-6878` [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:29 · sessao 8c7b310404e5 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: vermelho | bloqueia 7 | fila 1 | proximo: corrigir a lista e o AVISO AO RONALD | onde: app/chamados/management/commands/validar_classe_a.py:124

**A conta fecha. A conclusão sobre pagamento precisa mudar.** As referências aos anexos usam a numeração reconstruída do texto fornecido, pois os arquivos físicos estão ausentes [nao verificado].

**1. A conta**

- 35 fichas, sendo 22 com recálculo, 9 integralmente curadas e 4 duplicadas. Conferi os identificadores e suas multiplicidades. São 52 registros históricos mais dois achados AP28 e um FE08. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:11-12`, `x_1_lista.md:81-83`.
- As cinco seções somam 5 + 13 + 16 + 14 + 7 = **55**. Nenhuma ficha histórica falta. FE08 e IN08 têm destinos mistos. `x_1_lista.md:12-78`.

**2. Os sete bloqueios e suas correções**

1. **NC4 1/3 paga.** O comando manual pode materializar batidas, recalcular o fechamento e alterar minutos que chegam ao TXT. A ausência de cron não elimina esse caminho. Correção do resumo: «Existe um lugar divergente com efeito financeiro possível, NC4 1/3. Alteração efetiva em produção não medida». `app/chamados/management/commands/validar_classe_a.py:124-133`, `app/chamados/services/validacao.py:858-890`, `app/ponto/services/fechamento.py:1424-1449,2413-2435`, `app/folha/export.py:915-938`.
2. **NK25 tem alcance maior.** Aparece também na prévia de rescisão que oferece Gerar TXT. A descrição errada não altera automaticamente as linhas monetárias. Correção: «Descrição ambígua de rubrica sem associação inequívoca, no PDF e na prévia da rescisão. Sonda sem TXT utilizável. Prévias não medidas». `app/folha/rubricas.py:11-14`, `app/folha/pdf_export.py:86-125`, `app/folha/views_rescisao.py:161-180`, `app/folha/services/rescisao_emissao.py:94-105`.
3. **Zero não demonstra ausência de holerites publicados.** HL27, HL31 e HL07 medem conjuntos específicos de titulares. Todos os documentos assinados também poderiam produzir zero. Retirar «nenhum holerite no ar» e «última comp com holerite no ar». `app/holerite/matriz.py:154-160`, `app/holerite/views.py:1491-1508`, `x_5_contas.txt:3-11,35-43`.
4. **HL31 afirma conhecer registros de acesso.** O dado fornecido não contém esses registros. Correção: «CSV sem botão localizado na cópia. Frequência de acesso [nao verificado]». `app/holerite/urls.py:26-27`, `app/holerite/views.py:1077-1100`.
5. **Duplicados com coordenadas antigas.** CO18 e CO48 apontam para linhas deslocadas. Atualizar os recálculos de VT para `app/inteligencia/views.py:168,475` e a função de referência para `app/colaboradores/models.py:980-985`. Descrever os sete registros como duplicidades de perguntas herdadas do censo.
6. **Competência da sonda.** Os recortes foram fixados de 21 a 20, enquanto a competência real pode variar por empresa. Acrescentar essa ressalva aos números de NC4 e AP20. Configuração produtiva [nao verificado]. `app/ponto/janelas.py:22-32,48-75`.
7. **Faltam campos exigidos pelo aval.** A lista deve identificar expressamente o juiz e o caso de divergência de cada lugar ainda aberto. Preencher esses campos pelas leituras anteriores e incluir a coordenada de NK30. `x_6_aval.txt:7-9`, `app/ponto/services/fechamento.py:991-994`.

**3. Restante da amostra no código**

- NC4 2/3 correto. Escolhe o lote por outra ordem, mas a porta recompõe a seleção antes da confirmação. `mensageria/nucleo/ferramentas.py:198-218`, `app/core/views_ia.py:137-162,195-200`.
- NC4 3/3 correto. O dado enviado ao chat conta todos os elegíveis, enquanto o lote tem teto de 200. Mensagens efetivamente vistas [nao verificado]. `mensageria/nucleo/ferramentas.py:1533-1545`, `app/chamados/services/validacao.py:1580-1608`.
- HL27 correto. O botão começa desabilitado e o servidor aceita entrega previamente comprovada. A ciência protege a assinatura do documento. Efeito em valores do TXT [nao verificado]. `app/templates/holerite/meus.html:22-55`, `app/holerite/views.py:1491-1554,1169-1183`.
- HL31 correto quanto ao destino. O CSV compara um estado literal com o nome de um grupo de estados. Consumo financeiro externo [nao verificado]. `app/holerite/views.py:1079-1100`, `app/holerite/matriz.py:379-380`.
- **FE09 tem risco financeiro não medido.** O cancelamento concorrente pode devolver saldo, rejeitar ausências, invalidar fechamento e retirar retenção do TXT. Manter como divergência latente e explicitar esse efeito. `app/ferias/services.py:695-706,724-746`, `app/ponto/services/ausencia.py:1782-1799`, `app/folha/export.py:1076-1087`.
- HL07, ambos corretos. A matriz considera qualquer recibo sem assinatura. Gaveta e barra usam o primeiro recibo. `app/holerite/matriz.py:154-160,262-265`, `app/holerite/views.py:299-307`.
- H15, ambos corretos. Repetem exatamente os minutos fixos anteriores e posteriores da escala ao gerar a célula. `app/ponto/management/commands/gerar_celulas.py:128-131`, `app/escala/models.py:376-390`.
- IN08, destinos amostrados corretos para a mesma fotografia e recorte. **Fila 1:** ampliar a descrição do painel e PDF para os demais indicadores de jornada agregados ali. `app/inteligencia/views.py:132-142,403-428,536-553`.
- NK28 curado confirmado. Consulta a autoridade do estado vigente da porta. `app/folha/porta_export.py:1377-1443`.
- PA03, ambos curados quanto ao recálculo. Os universos são distintos e usam a mesma autoridade do devido. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`, `app/escala/folgas.py:1004-1058`, `app/ponto/services/fechamento.py:654-679`.

**4. A ordem do aval**

NC4 1/3 pertence ao primeiro grupo, mesmo sendo manual. Os cinco lugares com divergência medida permanecem os mesmos. Minha ordem proposta é NC4 1/3, HL31, HL27, NC4 3/3 e NC4 2/3. O aval não fixa desempate dentro do grupo informativo. `x_6_aval.txt:9`, `x_5_contas.txt:19-24,35-38`.

**5. Contas de produção**

Todos os números de incidência transcritos conferem com x_5. NC4 mede pessoas e dias divergentes, não minutos alterados. NK31 tem conjuntos de resposta vazios e IN07 não teve linhas ativas abrangidas. Nenhum desses zeros comprova equivalência geral. `x_5_contas.txt:3-29,35-44`.

**6. Proibido**

Não encontrei nome de colaborador, CPF, conserto executado, lei nova ou juiz novo na lista fornecida. `x_1_lista.md:3-83`. Esta conferência permaneceu em leitura exclusiva.

## 31/12 08:28 · sessao 5dbbd93d548f · - · - · origem=Ronald (tmux)

- NC4 1/3 é bloqueio. O comando assinado pode materializar batidas e recalcular o fechamento, com reflexo no TXT. A falta de cron não reduz esse efeito. Corrigir a descrição e classificar como primeiro risco financeiro. `app/chamados/management/commands/validar_classe_a.py:100-132`, `app/chamados/services/validacao.py:858-890`, `app/ponto/services/fechamento.py:1424-1449,2413-2435`, `app/folha/export.py:915-938`.
- NC4 2/3 permanece como divergência intermediária. O core substitui a lista e o texto antes da confirmação. `mensageria/nucleo/ferramentas.py:194-218`, `app/core/views_ia.py:137-162,195-200`.
- NC4 3/3 permanece informativo. O contexto denomina lote todos os elegíveis, embora a execução limite a 200. O próprio prompt manda informar esse total como lote. `mensageria/nucleo/ferramentas.py:1526-1545`, `mensageria/nucleo/copiloto.py:216-218`, `app/chamados/services/validacao.py:1580-1608`.
- As sondas NC4 2/3 e 3/3 reproduzem a ordenação e classificação reais. Medem pessoas e dias presentes em conjuntos divergentes, não minutos alterados nem mensagens efetivamente exibidas. `app/api/views_mensageria.py:552-566`, `app/chamados/services/ordem_perguntas.py:1-3`, `app/chamados/juizes.py:1998-2003,2722-2736,2870-2894`.
- Os recortes fixos 21→20 da sonda merecem ressalva. A competência real respeita o corte de cada empresa, cuja configuração produtiva permanece [nao verificado]. `app/ponto/janelas.py:22-32,48-75`.

## 31/12 08:27 · sessao 1a950ea1fa2a · - · - · origem=Ronald (tmux)

Concordo. O resultado 0/0 indica conjun­tos medidos vazios. Pode haver holerites assinados ou titulares fora do recorte da sonda. A existência de documentos publicados permanece [nao verificado]. Corrigir a afirmação de que não havia holerites no ar. [nao verificado]

## 31/12 08:27 · sessao c29ef752254b · - · - · origem=Ronald (tmux)

- FE09 — destino certo, frase imprecisa. A porta exige férias concluídas antes da trava, mas aceita status agendado ou em gozo se uma correção concorrente o alterou. Pode devolver saldo, rejeitar ausências, invalidar fechamento e retirar retenção do TXT. Correção proposta: consultar a autorização da porta específica sob a trava. `app/ferias/views.py:439-452`, `app/ferias/models.py:346-357`, `app/ferias/services.py:695-706,724-746`, `app/ponto/services/ausencia.py:1782-1799`, `app/folha/export.py:1076-1087`.
- NK25 — destino certo, descrição incompleta. A divergência exige descrições distintas para código sem vínculo inequívoco. Aparece também na prévia de rescisão que oferece Gerar TXT. A emissão conserva as linhas brutas. `app/folha/rubricas.py:11-14`, `app/folha/pdf_export.py:86-125`, `app/templates/folha/_rescisao_previa.html:35,77`, `app/folha/services/rescisao_emissao.py:94-105`.
- NK25 — corrigir motivo da ausência de medição para «sonda sem TXT utilizável; prévias de validação e rescisão não medidas». SemTXT pode significar registro com conteúdo vazio. A prévia produz linhas antes de gravar TXT. `app/folha/validacao_pdf.py:61-76`; números relativos à prévia [nao verificado].
- NK28 — curado confirmado. Resultado de uma tentativa e estado vigente da porta são perguntas distintas. O bloco já consulta `estado_da_porta`. `app/folha/porta_export.py:1247-1264,1377-1417,1438-1443`.
- PA03 — ambos curados quanto ao recálculo. Comando recebe IDs explícitos; ato de correção recorta dias modificados. Ambos reutilizam a apuração e comparação comuns. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`, `app/escala/folgas.py:1004-1058`, `app/pautas/services.py:113-123`, `app/ponto/services/fechamento.py:654-679`.

Nenhuma incidência financeira realizada em produção foi demonstrada pelo material fornecido [nao verificado].

## 31/12 08:27 · sessao 546358f04972 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: mesma classe, regressão de tela e teto esgotado | proximo: pedir corte Ronald para uma última volta pelo desenho B | onde: app/templates/chamados/painel_gestao.html:319

**1. MESMA CLASSE? SIM.**

- Leitura 1, B1 — «desconta novamente: mostra 0, certo 1». `painel_gestao.html:318-319`.
- Leitura 2 — «a escrita efetiva de mensagem não prova que aquela pessoa integrava a contagem exibida». `views.py:1047`, `painel_gestao.html:317-319`.
- Ambas confundem a confirmação de leitura com a participação da pessoa na contagem anteriormente exibida.

**2. JÁ ERRA HOJE?**

Pelo código anterior, recuperado do diff fornecido:

| Caso | Antes da peça | Peça atual |
|---|---|---|
| Abrir A, entre duas não lidas | 2 → 1 após refazer a lista | 2 → 1 |
| Reabrir A após mensagem nova | 1 → 1 após refazer a lista | 1 → 0, errado |
| Outra aba já leu A | 1 → 1 após refazer a lista | 1 → 1 |

Fonte: `painel_gestao.html:519,393` (antes), `painel_gestao.html:317-319,568` (atual).
Antes, A desaparecia da lista de Mensagens quando lida. A pílula também podia receber uma fotografia atrasada. O desconto duplicado é uma regressão. `services/painel.py:350` (antes), `painel_gestao.html:393` (antes).
O placar consulta a cada **120 segundos**, com página visível. A correção depende de fotografia fresca. Sem filtros, o lavrado tem ciclo de 300 segundos, podendo prolongar a espera. `painel_gestao.html:405-411`, `views.py:994-1017`, `config/crons.py:436`. Duração efetiva em produção [nao verificado].

**3. QUANTO AFETA**

- Exige leitura de A, mensagem nova de A e reabertura antes de fotografia atualizada. Com B ainda não lida, produz falso zero. `painel_gestao.html:313-319`.
- A conta errada não retira B da lista, nem altera decisões ou gravações. A seleção continua no servidor. `services/painel.py:338-350`, `painel_gestao.html:467-477`.
- As gravações de leitura já existiam. `views.py:1036,1046`. O falso zero pode induzir o DP a ignorar uma mensagem. Ocorrências reais [nao verificado].

**4. OS TRÊS DESENHOS**

- **A — Memória dos descontos.** Reiniciar um `Set` em `painel_gestao.html:306`, consultar em `:318` e registrar em `:319`. Esboço de 6 linhas entrando e 3 saindo, peça com 84 de produto.
- Cura a dupla leitura entre fotografias. Continua sem saber se A pertencia à fotografia, inclusive sob urgência filtrada ou mensagem nascida depois dela. `services/painel.py:116-130`, `painel_gestao.html:316-319`. Rejeito A pela incompletude.
- **B — Total na resposta do fio.** Criar saída antecipada `so_mensagens` de `montar_contexto_painel`, reaproveitando integralmente a conta de `services/painel.py:234-242`. Enviar os cinco filtros efetivos e devolver total e carimbo após a leitura.
- Custo adicional estimado pelo código de **4 consultas**: duas em `creditos_perguntas`, uma na partição e uma nas pessoas distintas. `services/raiox.py:84,165`, `services/verbos.py:44-46`, `services/painel.py:238-241`. Caber em meio segundo [nao verificado].
- Saem `X-Fio-Leu`, as capturas dos retornos das escritas e a subtração local. Ficam os carimbos para impedir respostas antigas de restaurarem o número ou o negrito. `views.py:1036,1046-1047`, `painel_gestao.html:310,316-319,566-568`.
- Cura os casos dos dois laudos. Em respostas invertidas, prevalece o total mais recente do servidor, inclusive quando duas leituras já foram gravadas. `painel_gestao.html:303-306`, `views.py:1036-1047`.
- **C — Pedir o placar existente.** `GET /chamados/placar/`, `urls.py:29`, `painel_gestao.html:358`. Custa duas consultas no marcador e uma adicional ao ler o lavrado. O recorte filtrado custa aproximadamente 29–31 consultas, pela contagem estática de `views.py:974-1017`, `services/painel.py:217-314`, `services/verbos.py:287-362`.
- C sozinho não garante a cura: pode receber lavrado anterior à leitura ou resposta 304. `views.py:976-1004`. Para curar, precisa forçar contagem fresca. Retiram-se os mesmos descontos locais de B.
- C respeita o proibido de pedir a lista. Acrescenta uma viagem ao servidor depois de chegar a conversa, contrariando o desconto na hora exigido pelo aval (1.1). `painel_gestao.html:358,565-568`.
- Orçamento estimado de C: 78 linhas de produto com a rota atual, 86 com contagem fresca obrigatória [nao verificado].

**5. DECISÃO PELA LEI**

**Não pousar como está.** O PRINCÍPIO bloqueia regressão, bug provado no caminho e entrega obrigatória incompleta. `CLAUDE.md:166-171`. O baixo impacto não derruba esses portões. `CLAUDE.md:250-253`.
B é o menor desenho dos três que satisfaz integralmente a conta imediata pela autoridade existente, conforme LEI-AKITA 1 e 2. `CLAUDE.md:11-16`.
O LAÇO esgotado só permite reduzir ao teto ou encerrar. Reduzir retirando o desconto imediato exige emendar o aval. `CLAUDE.md:231-233,277-281`.
Peço **uma última volta autorizada** para B. Estimativa do esboço: 28 linhas de produto entrando, 14 saindo, com total de **94 de produto e 177 de teste**, contado contra a árvore anterior [nao verificado]. Acrescentar uma linha de documentação para cumprir a emenda pendente de `app/docs/BACKLOG.md:3595`.

**6. O QUE SAI SEM PERDA**

- `painel_gestao.html:548` — retirar `typeof iniciarLeitura === 'function' &&`. Simplifica, economiza zero linhas.
- `test_smoke_central_limpa.py:396` — restaurar o liberador original após o placar. Economiza uma linha do diff e recupera a prova mais forte.
- `test_central_rapida.py:182` — linha vazia.
- `test_smoke_central_limpa.py:271` — linha vazia.
- `test_smoke_central_limpa.py:313` — linha vazia.
- `app/core/tests/test_selo_volta_ao_contexto.py:16` — linha vazia.

Não encontrei seis linhas de produto e treze de teste demonstravelmente dispensáveis. Eliminar espaçamento para cumprir o teto seria economia artificial. As demais reduções seguras dependem da troca de desenho. Execução das provas e teto do novo diff [nao verificado]. [nao verificado]

## 31/12 08:26 · sessao 1a950ea1fa2a · - · - · origem=Ronald (tmux)

- **HL27:** destino e explicação corretos. O botão bloqueia inicialmente, embora a prova de entrega possa existir. A assinatura impede substituição do documento, mas alteração de minutos ou TXT permanece [nao verificado]. `app/templates/holerite/meus.html:22–35,49–55`, `app/holerite/views.py:1491–1554,1169–1183`.
- **HL31:** divergência do CSV confirmada. Retirar a afirmação sobre ninguém ter acessado, pois os registros de acesso não foram fornecidos. Consumo externo [nao verificado]. `app/holerite/views.py:1077–1100`, `app/holerite/matriz.py:379–380`.
- **HL07:** ambos corretos. A matriz conta qualquer recibo sem assinatura, enquanto gaveta e barra usam o primeiro recibo. `app/holerite/matriz.py:154–160,252–265`, `app/holerite/views.py:262–307`.
- **AP12/AP13:** duplicam perguntas já cobertas, mas as coordenadas da API apontam para documentação. Substituir pelas escritas reais em `app/api/views.py:1272–1273,1307–1323`, comparadas a `app/holerite/views.py:1296–1302,1525–1542`.
- **Contas:** 526 e 334 em outubro conferem. Os zeros de dezembro, janeiro e novembro são universos sem documentos na sonda. `x_5_contas.txt:3–11,35–43`, numeração reconstruída do anexo.

## 31/12 08:21 · sessao 34932d27aa48 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e medir as 40 conversas | onde: app/chamados/services/fio.py:709

Diff entregue na cópia, sem commit. **73/125 linhas de produto e 102/105 de teste**, contando as 12 linhas do novo `_explicacao.html`. [nao verificado]

## Decisões

| Decisão | Entrega |
|---|---|
| M-1 | Pendente. A carga da vida nasce em `juizes.py:2882`, mas o lote devolve somente perguntas e booleanos em `:2894` e `:2734`. Expor essa carga exige alteração fora dos arquivos autorizados. |
| M-2 | Reutiliza mensagens carregadas, marcos por dia, recusas por fato e o chamado já carregado. `app/chamados/services/declaracao_texto.py:655`, `:666`, `:690`, `app/chamados/services/fio.py:83`. |
| M-3 | Julga cada órfão uma vez por abertura e compartilha a consulta avulsa de seis dias por data. O reaproveitamento da carga do C6 depende de M-1. `app/chamados/services/fio.py:787`, `app/chamados/services/disputa_emissao.py:806`. |
| M-4 | Renderiza a explicação uma vez por disputa na abertura. `app/chamados/views.py:1049`. |
| M-5 | Selo do HTML inteiro com relógio congelado e os casos solicitados. `app/chamados/tests/test_conversa_em_lote.py:152`. |
| M-6 | Selo de consultas e renderizações com 27 e 54 chamados na mesma disputa. `app/chamados/tests/test_conversa_em_lote.py:249`. |

A retirada de `marcos_do_lote` está fundamentada em `app/chamados/services/raiox.py:213-225`. O corpo de `pergunta_sem_acao_possivel` lê o veredito lavrado ou chama o juiz de fato, sem acessar o parâmetro `marcos`.

## Mutantes para RED-CERTO

Os testes abaixo pertencem a `app/chamados/tests/test_conversa_em_lote.py`. A execução permanece [nao verificado].

| Decisão | Trecho literal → troca | RED |
|---|---|---|
| M-1 | Pendente, sem mutante entregue. | [nao verificado] |
| M-2 | `followups=ch.followups.all()` → `followups=None` | Linha 195 |
| M-2 | Em `_insumos318`, `marcos_por_dia=marcos_por_dia` → `marcos_por_dia=None` | Linha 195 |
| M-2 | `aceita_por_fato=aceita_por_fato` → `aceita_por_fato=None` | Linha 195 |
| M-2 | Retirar o `elif` que reutiliza `p.disputa.chamado` em `fio.py:83`. | Linha 222 |
| M-3 | `(ch.orfao_regularizavel if com_explicacao else _orf(ch))` → `_orf(ch)` | Linha 230 |
| M-3 | Em `fio.py:789`, `turnos_por_dia=turnos_por_dia` → `turnos_por_dia=None` | Linha 230 |
| M-3 | Restaurar `marcos_do_lote([colaborador.pk])` no montador. | Linha 230 |
| M-4 | `if pk not in explicacoes_html:` → `if True:` | Linha 249 |
| M-5 | `pk = ch.disputa_obj.pk` → `pk = 0` | Linha 152 |
| M-6 | `pk = ch.disputa_obj.pk` → `pk = ch.pk` | Linha 249 |

## Conferência

AST, `git diff --check` e recomposição literal do template contra o HEAD passaram. A prova estática preserva integralmente o molde de `app/templates/chamados/partials/modal_fio.html:484`.

Igualdade do HTML recebido, REDs, mutantes, suíte e alcance da meta de 1 s/2 s [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

**LEI-AKITA:** origem em `app/chamados/services/fio.py:709`, mesmos juízes, zero juiz novo. Leitores em `app/chamados/views.py:1045` e `app/chamados/services/fio.py:850`.

**PERGUNTAS DE LEI: 0.**

## 31/12 08:20 · sessao 577d2682af85 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar e aguardar reset de 05/01 | onde: app/docs/CORTES.md:3984

**(1) PONTO DE PARTIDA — conforme.** Preserva os botões e a trava da ausência já registrados no BACKLOG. `app/docs/BACKLOG.md:3134`.
- Observação 1. Existência e conteúdo das duas refs guardadas [nao verificado].

**(2) PESSOA — conforme.** As três regras emendam expressamente o contrato anterior. `app/docs/CORTES.md:3984-3986`.
- **(2a) e (2b):** há sobreposição quando um primeiro nome isolado identifica outra pessoa. Vence a (2b), que exige pergunta. CPF, nome exato de duas ou mais palavras e resposta à pergunta são exceções expressas no x_1.
- **(2b) Dado pessoal:** a conferência interna cabe na emenda expressa. Continua proibido revelar pessoas fora do recorte. `app/docs/CORTES.md:3984,3991`.
- Observação 2. A pergunta genérica pode permitir inferir a existência de um primeiro nome. A garantia de sigilo também nesse caso [nao verificado].
- **(2c):** explicitar a pessoa mantida é compatível com a confirmação humana. `app/docs/CORTES.md:3985`.

**(3) DIA — conforme.** A leitura integral corrige o defeito B5 e conserva o caminho com IA desligada. `app/docs/RELATO.md:30367`, `app/docs/CORTES.md:3988`.

**(4) HORÁRIO — conforme.** Os horários do catálogo já estavam autorizados pela busca original. A prévia acrescenta esses mesmos dados. O perfil sujeito ao recorte de escalas está impedido de usar a IA hoje. `app/docs/CORTES.md:3984`, `app/escala/escopo.py:18`, `app/core/ia_acoes.py:71`.

**(5) PROVA — conforme.** Mantém 95% em cada rodada conhecida, acrescenta a segunda reserva com 45/50 e zero erro grave, e emenda expressamente a nota das perguntas. `app/docs/CORTES.md:3990`.
- Observação 3. Integridade e ineditismo da segunda reserva [nao verificado].

**(6) BLOQUEIOS — conforme.** A exceção da pessoa mantida é literal e limitada ao caso descrito. Os demais bloqueios permanecem. `app/docs/CORTES.md:3991`.

**EMENDA — conforme.** As alterações ao MORDE estão delimitadas e os dois consertos do TRES-RESPOSTAS ficam preservados. `app/docs/LEIS.md:874,906`.

**ENTRADA — conforme.** Produto expressamente pedido por corte Ronald, com impacto declarado, teto e preservação dos juízes. `CLAUDE.md:214,258-283`.

**VEZ — conforme pelos três anexos x_7.** Central 1 precede Vincular 1, Central 2 precede Vincular 2, e Vincular 3 espera também a troca de posto. HAIKU aguarda essas peças e o reset.
- Pirâmide 2 passa na frente se seus quatro pré-requisitos estiverem satisfeitos. O catálogo HAIKU continua atrás. `app/docs/BACKLOG.md:3134`.
- Observação 4. Registro dos três novos avais na cópia [nao verificado].

**QUEM E COMO — conforme.** Mão única, dossiê, censo, RED, mutantes, verificação independente, inteira certificada, APROVA-DIFF e pouso conjunto. `CLAUDE.md:177`, `.claude/skills/fila-e-dossie/SKILL.md:32-34`, `.claude/skills/suite-e-pistas/SKILL.md:47`, `.claude/skills/raias-e-pouso/SKILL.md:19`.

**TETO — conforme.** Nova volta e limites expressamente autorizados. `CLAUDE.md:277-283`.

**Proibido — conforme.** Preserva confirmação, permissões, escritores e zonas invioláveis. `app/docs/CORTES.md:4000`, `CLAUDE.md:123-126`.

**Pronto — conforme.** Caso de origem, testes, provas e aviso ao Ronald são portões de entrega. `CLAUDE.md:20,46`, `app/docs/CORTES.md:4001`.

## 31/12 08:18 · sessao 7b4fce057465 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: rever a consistência do desconto de Mensagens | onde: app/templates/chamados/painel_gestao.html:313

**1. Bloqueios anteriores**

- B1 — Curado em parte. Outra aba lê A: 2 → 1 → 1, correto. B recebe mensagem nova: 0 → 1 → 0 ao reabrir, correto sem urgência filtrada. O cabeçalho passa a informar se houve escrita efetiva de leitura. `views.py:1036,1047`; `painel_gestao.html:317-319`.
- B2 — Curado nos dois casos anteriores. Após decisão, 25 não lidas mais A retida resultam em 26 cartões e pílula 25. A 101ª abertura passa a integrar os 100 IDs enviados. `services/painel.py:503-506`; `painel_gestao.html:301,528`; `views.py:863`.
- B3 — Curado nos escritores da Detalhada. A lista volta a escrever diretamente e o placar usa a guarda temporal anterior. `painel_gestao.html:371-378,422`.

**2. Corridas e novos casos**

- A e B não lidas, respostas invertidas, sem fotografia intermediária: 2 → 1 → 0. Correto. `painel_gestao.html:313-319`.
- Fotografia posterior à leitura, entregue antes do fio: escreve 1, e o fio não desconta novamente. Correto. `painel_gestao.html:305-306,318`.
- **Bloqueio 1 — Duas leituras da mesma pessoa entre fotografias.** A e B não lidas, pílula 2. Abro A: 1. A recebe outra mensagem e reabro antes de novo placar. O servidor confirma nova escrita e a tela desconta novamente: **0, certo 1**. A escrita efetiva de mensagem não prova que aquela pessoa integrava a contagem exibida. `views.py:1047`; `painel_gestao.html:317-319`. Corrige-se na próxima fotografia suficientemente recente, mas viola o desconto imediato correto.
- Urgência filtrada: A recebe mensagem nova, placar mostra 1 e cartão permanece sem negrito. Reabrir A deixa **1, certo 0**, pois `limpou` é falso. Próxima fotografia corrige. Mesma deficiência do desconto. `painel_gestao.html:309-319,371`.
- Pessoa ausente da lista: não desconta localmente, conforme aval. Próximo placar pode corrigir. `painel_gestao.html:319`.
- Falha de rede ou login: 1 → 1, preservando o indicador. Se o servidor gravou antes da falha de transporte, o acerto depende da próxima fotografia. `painel_gestao.html:314,566,588`.
- Carimbos iguais: fotografia com `em === ultimaLeitura` é rejeitada, inclusive se contiver alteração posterior. O acerto depende de fotografia com carimbo maior. `painel_gestao.html:305`.

**3. Paginação**

- IDs retidos e já lidos ficam fora do paginador e são acrescentados à página solicitada. Não retiram vaga das 25 não lidas. `services/painel.py:503-506`.
- A troca explícita de página reinicia a memória. Não lidas seguem a paginação convencional. `painel_gestao.html:299-300,394`.
- `total_colabs` e quantidade de páginas contam o universo não lido em Mensagens. As retidas podem elevar a quantidade de cartões acima de 25. `services/painel.py:504,544`.
- Ausência de quebra visual nessa situação e travessia completa de páginas com dados concorrentes [nao verificado].

**4. Cabeçalhos, direito e recorte**

- `X-Fio-Lido-Em` e `X-Fio-Leu` são emitidos nas respostas completas fora do POST. No POST, o dicionário entregue a `headers.update` é vazio. `views.py:1047,1108`.
- Outros consumidores da resposta [nao verificado].
- Os IDs acrescentados passam pelo queryset existente e pela condição Mensagens/Resumo. A prova contempla empresa, praça, busca, colaborador, Detalhada e usuário sem direito. `services/painel.py:350`; `test_central_rapida.py:161-178`.

**5. Testes** [nao verificado]

- A perda de força na prova de entrega invertida da Detalhada permanece registrada na leitura anterior. `test_smoke_central_limpa.py:396`.
- R4 foi parcialmente substituído por `test_leituras_em_ordem_inversa_e_fotografias` e `test_abertos_so_no_resumo_mensagens_e_no_recorte`. A leitura, o negrito e a contagem são cobertos. A antiga tupla completa das cinco pílulas após abrir o fio não foi reproduzida integralmente. `test_smoke_central_limpa.py:234-257`; `test_central_rapida.py:161-178`.
- Resultado das provas e dos 21 defeitos plantados [nao verificado].

**6. Proibido do aval**

- Desenho novo — alterações correspondem ao cabeçalho preso, marca e barra autorizados. `_lista_resumo.html:47-48,63-87`; `painel_gestao.html:512-523`.
- Filtro, conta, ordem, direito — união de retidos autorizada, ordenação original preservada. Desconto local tem o bloqueio acima. `services/painel.py:350,502-506`; `painel_gestao.html:319`.
- Pedir lista na abertura do Resumo — retirado do caminho direto. `painel_gestao.html:568`.
- Detalhada — escritores restaurados. `painel_gestao.html:371-378,422,568`.
- Outra tela, menu superior, arquivos estáticos, ponto, folha e migrations — confirmação da cópia [nao verificado].
- Regresso visual no celular [nao verificado].

**Fila**

1. Limitação do carimbo quando duas operações têm horário igual. `painel_gestao.html:305,318`.
2. Recuperação de leitura gravada cuja resposta falhou no transporte. `painel_gestao.html:588`.
3. Restaurar a força da prova de resposta invertida na Detalhada. `test_smoke_central_limpa.py:396`.
4. Recuperar a afirmação integral das cinco pílulas de R4. `test_central_rapida.py:161-178`.
5. Enxugamento: `typeof iniciarLeitura === 'function' &&` é redundante dentro do mesmo script, pois a função está declarada em `painel_gestao.html:525,548`. Outros candidatos e contagem independente do teto [nao verificado].

## 31/12 08:13 · sessao 4805013aa093 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: executar conta.py em produção | onde: app/api/views_mensageria.py:1297

## PARTE A — Os 12 lugares pendentes

| Ficha | Destino | Prova |
|---|---|---|
| CO45 1/2 | JÁ CURADO | São duas perguntas. Quais benefícios ativos entram no CSV mensal? Quais lançamentos aparecem na conferência com os filtros escolhidos? A intenção de exportar exatamente a tabela filtrada permanece [nao verificado]. `app/colaboradores/views.py:1991-2000,2044-2057,2210-2212`, `app/templates/colaboradores/beneficios_lista.html:59`. |
| CO45 2/2 | JÁ CURADO | São duas perguntas. Quais benefícios ativos entram no mês? Quais benefícios ativos pertencem ao titular, em todas as competências? `app/colaboradores/views.py:2210-2212,2233-2242`. |
| AP24 1/2 | JÁ CURADO | São duas perguntas. Quantos estavam retidos na fotografia materializada? Quantos estão retidos agora? O carimbo identifica a fotografia. `app/api/views_mensageria.py:257-280`, `app/inteligencia/calculadores.py:208-235`. |
| AP24 2/2 | JÁ CURADO | O ramo ao vivo chama `classificar_export` e agrega suas respostas. `app/api/views_mensageria.py:292-315`, `app/folha/export.py:960-969`. |
| AP28 1/3 | **AINDA REFAZ** | Código contendo somente espaços. `pendencias_do_colaborador` reconhece a ausência após `strip()`. A API conta somente nulo ou vazio literal. `app/colaboradores/services/cadastro.py:26-30,49-50,84-97`, `app/api/views_mensageria.py:1292-1297`. |
| RL18 1/1 | JÁ CURADO | São duas perguntas. Quem foi explicitamente selecionado? Quem pertence à empresa e situação solicitadas? O job preserva os dois universos. `app/relatorios/views.py:1270-1281`, `app/relatorios/services.py:124-130`, `app/relatorios/lote_espelho.py:191-208`. |
| HL23 1/1 | JÁ CURADO | São duas perguntas. Quais documentos faltantes podem ser publicados incrementalmente? Quais documentos anteriores podem ser substituídos pelo avulso? `app/holerite/motor.py:345-369,434-448`, `app/holerite/views.py:1169-1193`. |
| FE06 1/1 | JÁ CURADO | São duas perguntas. Quanto vender do saldo restante solicitado? A venda é permitida neste ciclo? A prévia consulta o teto verdadeiro. `app/core/views_ia.py:592-601`, `app/ferias/models.py:239-244`, `app/ferias/services.py:337-357`. |
| FE08 1/2 | JÁ CURADO | São duas perguntas. A pessoa pode cancelar antes de começar o gozo? O DP pode devolver administrativamente uma reserva ainda reversível? `app/ferias/models.py:308-310,336-343`, `app/ferias/services.py:636-676`, `app/ferias/views.py:350-368`. |
| PA03 1/2 | JÁ CURADO | São duas perguntas. Para os IDs selecionados de uma competência entregue, quais diferenças existem entre pago e devido? Quais diferenças surgiram após corrigir folgas determinadas? O recálculo usa a autoridade comum. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`, `app/escala/folgas.py:1004-1058`, `app/ponto/services/fechamento.py:654-679`. |
| PA03 2/2 | JÁ CURADO | São duas perguntas. Quais diferenças dos dias modificados devem ser publicadas após a correção? Quais diferenças existem no universo da pauta mensal? `app/escala/folgas.py:1049-1058`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`. |
| NK28 1/1 | JÁ CURADO | `bloco_do_estado` chama `estado_da_porta`. São duas perguntas. Qual o resultado de uma tentativa? Qual o estado vigente da porta? `app/folha/porta_export.py:1247-1264,1377-1417,1430-1443`. |

**AP28 é o achado adicional.** A comparação anterior com código alfabético confundia presença e validade. O caso de espaços demonstra divergência na própria pergunta sobre ausência de código. Dona `VINCULO-DE-HOJE-FORA-DO-CENSO`, `app/docs/BACKLOG.md:1977`. Conserto estimado em 3–6 linhas [nao verificado].

## PARTE B — `conta.py`

Convenções da medida:

- `pessoas` conta titulares com pelo menos uma divergência. `juiz` e `outro` contam os titulares abrangidos pela resposta de cada lado. Em HL07, `pessoas` da segunda linha desconta quem já entrou na primeira, permitindo somar a união. `app/holerite/matriz.py:154-160,262-265`.
- FE07, FE08, FE25, AP28, NK31 e IN07 usam a fotografia de hoje. O VT utiliza o mês civil atual e seu valor numérico bruto. `app/ferias/models.py:247-263,336-343`, `app/api/views_mensageria.py:1292-1297`, `app/core/services/aplicacao_convencao.py:51-64`, `app/colaboradores/models.py:980-985`.
- NC4 aplica o limite global antes do recorte por competência. AP20 mede as opções persistidas das perguntas pendentes. `app/chamados/services/validacao.py:1583-1608`, `app/api/views.py:2517-2520,2576-2578`.
- HL27 mede a abertura inicial e o visto persistido. Eventos anteriores de sessão e clique estão [nao verificado]. `app/holerite/views.py:1491-1508`, `app/templates/holerite/meus.html:26-35,52-54`.
- A leitura encontrou uma chamada indireta a `get_or_create` na autoridade da tranca. O programa fornece o identificador já existente pelo contexto oficial `tranca_em_lote`. `app/core/utils.py:19`, `app/chamados/juizes.py:1347-1373,1430-1436`.

O programa tem 260 linhas, com sintaxe conferida em memória. Execução Django, números produtivos e duração efetiva [nao verificado].

```python
import logging, signal, time
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta
from functools import lru_cache
from io import StringIO
from types import SimpleNamespace
from unittest.mock import patch
from django.db import connection, transaction
from django.utils import timezone
JANELAS = [('12/2026',date(2026,11,21),date(2026,12,20)),('01/2027',date(2026,12,21),date(2027,1,20))]
class TempoEsgotado(BaseException): pass
class SemTXT(Exception): pass
class SemParticipante(Exception): pass
def resultado(f,k,comp,j,o,por_dia=False,dias=None,ja=None):
    diff = j ^ o
    pessoas = {x[0] for x in diff}
    if ja is not None:
        pessoas -= ja; ja.update(pessoas)
    if por_dia: dias = len({x[:2] for x in diff})
    return f'LUGAR {f} {k} {comp} pessoas={len(pessoas)} dias={dias if dias is not None else "-"} juiz={len({x[0] for x in j})} outro={len({x[0] for x in o})}'
def estourou(*_): raise TempoEsgotado()
def roda(ficha, fn, *args):
    try:
        resto = LIMITE - time.monotonic()
        if resto <= 0: raise TempoEsgotado()
        signal.setitimer(signal.ITIMER_REAL, resto)
        with redirect_stdout(StringIO()), redirect_stderr(StringIO()), transaction.atomic():
            with connection.cursor() as c:
                c.execute('SET TRANSACTION READ ONLY')
                c.execute("SELECT set_config('statement_timeout', %s, true)", [str(int(resto*1000))])
            saida = fn(*args)
    except (Exception, TempoEsgotado) as e:
        saida = [f'NAO MEDIDO {ficha} {type(e).__name__}']
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
    for s in saida: print(s)
@lru_cache(None)
def docs_hl(ano, mes):
    from colaboradores.queries import empresas_visiveis; from holerite.models import Holerite
    from holerite.matriz import com_webpush
    ids = list(empresas_visiveis().values_list('pk', flat=True))
    docs = defaultdict(list)
    for h in Holerite.objects.filter(competencia_ano=ano, competencia_mes=mes, empresa_folha_id__in=ids).select_related('colaborador').prefetch_related('assinatura').order_by('seq'):
        docs[h.colaborador_id,h.empresa_folha_id].append(h)
    push = com_webpush({cid for cid,emp in docs}) [nao verificado]
    for (cid,emp), meus in docs.items(): meus[0].colaborador._tem_webpush = cid in push [nao verificado]
    return ids, docs
def hl(f, k, comp, ano, mes, ja=None):
    from holerite.models import Holerite, LoteHolerite; from holerite.views import _filtrar_universal, entrega_comprovada
    from holerite.matriz import matriz_holerites, estado_da_pessoa, BADGE_ESTADOS; from colaboradores.models import Colaborador, Empresa
    j, o = set(), set()
    if f == 'HL27':
        req = SimpleNamespace(session={}); hs = Holerite.objects.filter(competencia_ano=ano,competencia_mes=mes,colaborador__usuario__isnull=False).prefetch_related('assinatura')
        j = {(h.colaborador_id,h.pk) for h in hs if not getattr(h,'assinatura',None) and entrega_comprovada(req,h)}  # app/templates/holerite/meus.html:26-35,52-54: disabled inicial, sem assinatura
        return [resultado(f,k,comp,j,o)]
    ids, docs = docs_hl(ano,mes)
    if f == 'HL31':
        chip = 'sem_ciencia'
        linhas = [{'k':x,'estado':estado_da_pessoa(x[1],hs,[],hs[0])} for x,hs in docs.items()]
        alvo = [x for x in linhas if chip in ('todos', x['estado'])]  # app/holerite/views.py:1080
        j = {x['k'] for x in _filtrar_universal(linhas, {'estado':chip})}
        return [resultado(f,k,comp,j,{x['k'] for x in alvo})]
    m = matriz_holerites(ids,[(ano,mes)],Holerite,Colaborador,LoteHolerite,Empresa)
    j = {x for x,hs in docs.items() if any(not hasattr(h,'assinatura') for h in hs)}
    if any(sum(x[1]==emp for x in j)!=m[emp,ano,mes]['sem_ciencia'] for emp in ids): raise ValueError
    for (cid,emp), meus in docs.items():
        if k == '1/2':
            desta, outras, empresa_id = meus, [], emp
            h = desta[0] if desta else None  # app/holerite/views.py:299,306-307
            estado = estado_da_pessoa(empresa_id, desta, outras, h)
        else:
            estado = estado_da_pessoa(emp, meus, [], meus[0])  # app/holerite/matriz.py:262,265
        chave = 'sem_ciencia'
        if estado in BADGE_ESTADOS[chave]: o.add((cid,emp))
    return [resultado(f,k,comp,j,o,ja=ja)]
def ferias(f, k):
    from ferias.models import PeriodoAquisitivo, AgendamentoFerias, vencendo
    j,o,dias = set(),set(),None
    hoje = timezone.localdate()
    if f == 'FE08':
        ags = {(ag.periodo_aquisitivo.colaborador_id,ag.pk):ag for ag in AgendamentoFerias.objects.select_related('periodo_aquisitivo')}
        j = {x for x,ag in ags.items() if ag.pode_cancelar_em(hoje)}
        o = {x for x,ag in ags.items() if ag.status == 'agendado'}  # app/templates/ferias/saldo.html:70
        dias = sum(ags[x].dias for x in j^o)
    elif f == 'FE07':
        for vivo in PeriodoAquisitivo.objects.all():
            x = (vivo.colaborador_id,vivo.pk)
            if vivo.pode_excluir: j.add(x)
            ativos = vivo.agendamentos.filter(status__in=['agendado', 'em_gozo', 'concluido']).count()  # app/ferias/services.py:889-890
            if ativos: continue
            o.add(x)
    else:
        qs = PeriodoAquisitivo.objects.all()
        j = {(p.colaborador_id,p.pk) for p in qs if vencendo(p,60,hoje)}
        qs = qs.filter(status='adquirido', data_limite_concessao__lte=hoje + timedelta(days=60))  # app/ferias/views.py:65
        o = set(qs.values_list('colaborador_id','pk'))
    return [resultado(f,k,'hoje',j,o,dias=dias)]
def ap28():
    from django.db.models import Q; from colaboradores.models import Colaborador
    from colaboradores.queries import empresas_visiveis; from colaboradores.services.cadastro import pendencias_do_colaborador
    base = Colaborador.objects.filter(situacao='ativo',isento_ponto=False,empresa__in=empresas_visiveis())
    sem_cod = base.filter(Q(codigo_dominio__isnull=True) | Q(codigo_dominio=''))  # app/api/views_mensageria.py:1292-1297
    j = {(c.pk,) for c in base if any(campo=='codigo_folha' for campo,_,_ in pendencias_do_colaborador(c))}
    return [resultado('AP28','1/3','hoje',j,set(sem_cod.values_list('pk')))]
def qp():
    from chamados.models import PerguntaDisputa
    return PerguntaDisputa.objects.select_related('disputa__colaborador__empresa','disputa__chamado','chamado_destino','celula').prefetch_related('decisoes')
def chave(q,*extra): return (q.disputa.colaborador_id,q.data_evento,q.pk,*extra)
def qsaida(f,k,j,o):
    out = [resultado(f,k,c,{x for x in j if x[1] and a<=x[1]<=b},
                 {x for x in o if x[1] and a<=x[1]<=b},por_dia=True) for c,a,b in JANELAS]
    if any(x[1] is None for x in j|o): out.append(f'NAO MEDIDO {f} data_evento_ausente')
    return out
def tranca(fn,*args):
    from django.contrib.auth.models import User; from chamados.juizes import tranca_em_lote,tranca_da_consulta
    with tranca_em_lote(sistema_pk=User.objects.get(username='sistema').pk), tranca_da_consulta([]): return fn(*args)
def nc1():
    from chamados.models import DecisaoPergunta,DisputaSupervisao,CLASSE_A; from chamados.juizes import classificar_resposta_validacao,tranca_da_consulta
    from chamados.services.validacao import classe_do_lote,LOTE_A; from chamados.services.painel import qs_na_fila
    from chamados.rotulos import eh_solicitacao; from chamados.catalogo.natureza import MODULOS_DO_ADMIN_VALIDAR
    from chamados.services.fio import disputas_do_chamado_em_lote
    chs = [ch.pk for ch in qs_na_fila().select_related('colaborador') if not eh_solicitacao(ch) and ch.modulo_origem not in MODULOS_DO_ADMIN_VALIDAR]
    ids = {d.pk for d in disputas_do_chamado_em_lote(chs).values()}
    j,o = set(),set()
    perguntas = list(qp().filter(disputa_id__in=ids))
    with tranca_da_consulta(perguntas):
        for q in DisputaSupervisao.sem_veredito_entre(perguntas):
            if classe_do_lote(q)[0] == LOTE_A: j.add(chave(q))
            if DecisaoPergunta.leitura(q).resposta_colab != q.resposta_colab: continue  # app/chamados/management/commands/validar_classe_a.py:39-42,81
            c = classificar_resposta_validacao(q)
            k = (c or {}).get('classe') or '(sem hora)'
            if k == CLASSE_A: o.add(chave(q))
    return qsaida('NC4','1/3',j,o)
@lru_cache(None)
def nc_fila():
    from chamados.models import PerguntaDisputa; from chamados.juizes import q_respondida_com_texto,perguntas_vivas_em_lote
    from chamados.services.validacao import fila_validar_classificada; from chamados.services.ordem_perguntas import chave_ordem_pergunta
    agora = timezone.now(); qs = qp().filter(PerguntaDisputa.q_vivas(),q_respondida_com_texto()).order_by('respondida_em','pk')
    vivas = perguntas_vivas_em_lote(qs,agora=agora)
    juiz = fila_validar_classificada(vivas,agora=agora)
    por = {x['ref']:cls for cls,vs in juiz['por_classe'].items() for x in vs}
    itens = [{'pergunta_id':p.pk,'classe':por[p.pk]} for p in sorted(vivas,key=chave_ordem_pergunta)]
    return juiz,itens,{p.pk:p for p in vivas}
def nc23(n):
    juiz,itens,ps = nc_fila(); refs = []
    if n == 2:
        TETO_LOTE = 200
        for i in itens:  # mensageria/nucleo/ferramentas.py:197-201,218
            classe = i.get('classe')
            if classe == 'a_obvio':
                ref = i.get('pergunta_id')
                if ref is not None and ref not in refs: refs.append(ref)
        refs = refs[:TETO_LOTE]
    else:
        a = [i for i in itens if i.get('classe') == 'a_obvio']  # mensageria/nucleo/ferramentas.py:1533,1542
        refs = [i['pergunta_id'] for i in a]
    return qsaida('NC4',f'{n}/3',{chave(ps[r]) for r in juiz['refs_lote']},{chave(ps[r]) for r in refs})
def opcoes_servidas(p):
    ops = p.opcoes or []
    if p.tipo_resposta == 'hora':  # app/api/views.py:2517-2520
        return [o for o in ops if not (isinstance(o, dict) and o.get('valor') == 'OUTRO_MOTIVO')]
    return ops
def ap20():
    from chamados.models import PerguntaDisputa; from chamados.juizes import perguntas_vivas_em_lote
    from chamados.services.pergunta_no_app import particao_do_app; from chamados.services.disputa_emissao import _resposta_invalida_para
    qs = qp().filter(PerguntaDisputa.q_vivas(),tipo_resposta='hora',data_evento__range=(JANELAS[0][1],JANELAS[-1][2]))
    j,o = set(),set()
    for p in particao_do_app(perguntas_vivas_em_lote(qs,agora=timezone.now()))['pendentes']:
        servidas = opcoes_servidas(p)
        for i,op in enumerate(p.opcoes or []):
            resposta = str(op.get('valor') if isinstance(op,dict) else op).strip()
            if resposta and _resposta_invalida_para(p,resposta) is None: j.add(chave(p,i))
            if op in servidas: o.add(chave(p,i))
    return qsaida('AP20','1/1',j,o)
def nk25(comp,ano,mes):
    from folha.models import ExportacaoDominio,ExportacaoDominioParticipante,RubricaCatalogo,RubricaDominio; from folha.rubricas import _catalogo_inequivoco
    from folha.pdf_export import traduzir_texto
    regs = list(ExportacaoDominio.objects.filter(ano=ano,mes=mes))
    if not regs or any(not r.conteudo for r in regs): raise SemTXT
    participantes = defaultdict(set)
    for rid,cod,cid in ExportacaoDominioParticipante.objects.filter(arquivo__in=regs).values_list('arquivo_id','codigo_dominio','colaborador_id'):
        participantes[rid,str(cod).strip().zfill(10)].add(cid)
    _cat = {}
    for rc in RubricaCatalogo.objects.all().only('codigo','descricao'): _cat[str(rc.codigo).strip().lstrip('0') or '0'] = rc.descricao
    rubs = list(RubricaDominio.objects.filter(ativo=True).select_related('catalogo'))
    juiz,j,o = lru_cache(None)(_catalogo_inequivoco),set(),set()
    for reg in regs:
        mapa = {str(r.codigo_fopag).zfill(4):r for r in reversed(rubs) if r.empresa_id is None}
        mapa.update({str(r.codigo_fopag).zfill(4):r for r in rubs if r.empresa_id==reg.empresa_id})
        for p in traduzir_texto(reg.conteudo,reg.empresa_id,nomes_por_codigo={})['colaboradores']:
            for item in p['rubricas']:
                r = mapa.get(item['rubrica'])
                if r is None or r.catalogo_id: continue  # app/folha/pdf_export.py:91-93,95-101 (ramo sem FK)
                desc = _cat.get(str(r.codigo_fopag).strip().lstrip('0') or '0', '')
                cat = juiz((r.codigo_fopag or '').strip())
                ids = participantes[reg.pk,p['matricula']]
                if len(ids)!=1: raise SemParticipante
                x = (next(iter(ids)),reg.pk,item['rubrica'])
                if cat: j.add((*x,cat.descricao))
                if desc: o.add((*x,desc))
    return [resultado('NK25','1/1',comp,j,o)]
def nk31():
    from colaboradores.models import Colaborador; from core.services.aplicacao_convencao import listar
    from core.regua_cct import _aplicacao_vigente; from escala.alimentacao import vinculos_dos_dias
    hoje,por_nivel = timezone.localdate(),{}
    for linha in listar():  # app/core/services/aplicacao_convencao.py:60-64
        if not linha.ativo: continue
        por_nivel.setdefault((linha.empresa_id,linha.praca_id),[]).append(linha)
    grupos = {k: v for k, v in por_nivel.items() if len(v) > 1}
    j,o = set(),set(); cs = list(Colaborador.objects.filter(situacao='ativo').values_list('pk','empresa_id'))
    vinc = vinculos_dos_dias((cid,hoje) for cid,emp in cs)
    for emp,praca in grupos:
        _,motivo = _aplicacao_vigente(emp,praca,hoje)
        nivel = 'praca' if praca else 'empresa'
        membros = {(cid,emp,praca) for cid,e in cs if e==emp and (praca is None or getattr(getattr(vinc[cid,hoje],'posto',None),'praca_id',None)==praca)}
        o.update(membros)
        if motivo == 'empate:'+nivel: j.update(membros)
    return [resultado('NK31','1/1','hoje',j,o)]
def vt(n):
    from colaboradores.models import LinhaTransporte,dias_uteis_do_mes
    hoje,grupos = timezone.localdate(),defaultdict(list)
    for lt in LinhaTransporte.objects.filter(ativa=True): grupos[lt.colaborador_id].append(lt)
    j,o = set(),set()
    with patch('colaboradores.models.dias_uteis_do_mes',lru_cache(None)(dias_uteis_do_mes)) as dias_do_mes:
        dias_uteis = dias_do_mes(hoje.year,hoje.month)
        for cid,qs_lt in grupos.items():
            if n==1:
                custo_vt = sum(float(lt.valor_passagem) * lt.viagens_dia * dias_uteis for lt in qs_lt)  # app/inteligencia/views.py:168 (subtotal por pessoa)
                j.add((cid,sum(lt.custo_mensal for lt in qs_lt)))
                o.add((cid,custo_vt))
            else:
                for lt in qs_lt:
                    custo = float(lt.valor_passagem) * lt.viagens_dia * dias_uteis  # app/inteligencia/views.py:475
                    j.add((cid,lt.pk,lt.custo_mensal))
                    o.add((cid,lt.pk,custo))
    return [resultado('IN07',f'{n}/4','hoje',j,o)]
def principal():
    global LIMITE
    LIMITE = time.mon

[truncado em 20000 de 24519 caracteres]

## 31/12 08:12 · sessao 5399afb8f1d7 · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: executar suite, RED-CERTO e prova do dinheiro | onde: app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:562

### Os três contratos

**1. Cadastro — aprovado.** A resposta agora depende exclusivamente do retorno de `vinculo_do_dia`. Geradora ausente, geradora vencida e ausência de vínculo vigente convergem para `None`, conforme a regra E1. A causa escrita é `sem vinculo no dia`. (`app/escala/alimentacao.py:289-306`, `app/ponto/calculador/cadastro.py:40-57`)

- A busca encontrou somente o comando de comparação consumindo `CadastroDia.causas` fora dos testes. Ele imprime a tupla integralmente. (`app/ponto/management/commands/diff_calculador.py:79`)
- As expressões antigas encontradas no `supra_juiz` são mensagens próprias desse classificador. (`app/ponto/supra_juiz.py:300-309`)
- Há exatamente uma causa referente à ausência de vínculo. Outras dívidas independentes, como ausência de regime trabalhista, ainda podem coexistir na tupla. (`app/ponto/calculador/cadastro.py:55-65`, `:86`)

**2. Selo da recusa envelhecida — aprovado.** A permissão identifica arquivo, classe, função e expressão por igualdade da AST. A entrada do motor atual conserva seus requisitos. (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:519-524`, `:554-558`)

Um terceiro leitor direto no mesmo arquivo cai em `_crus`. Repetir a chamada permitida dentro da própria função também falha pela cardinalidade exigida em `assertCountEqual`. (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:559-562`)

**3. Carregador de decisões — predicados equivalentes.** Ambos consultam `vigentes()` em união com `origem=SISTEMA, estado=NAO`, incluindo as recusas envelhecidas. (`app/ponto/motor_calculo_v2.py:1671-1676`, `app/ponto/calculador/dia_e_pares.py:88-90`)

O motor atual monta o mapa por dia do colaborador. O novo monta mapas por colaborador e dia dentro do período solicitado. A unicidade da decisão é garantida pelo modelo. Ambos distinguem consulta vazia de consulta indisponível. (`app/ponto/models.py:1414`, `app/ponto/motor_calculo_v2.py:1673-1678`, `app/ponto/calculador/dia_e_pares.py:85-99`)

### Casos 13 e 19

**Aprovados pela regra.**

- Caso 13 — a geradora vencida devolve `None`, conforme E1. (`app/escala/alimentacao.py:292-303`, `app/ponto/tests/test_v3_cadastro_por_dia.py:36`)
- Caso 19 — nenhum vínculo cobre a data situada entre as duas vigências. (`app/escala/alimentacao.py:230-232`, `:305-306`, `app/ponto/tests/test_v3_cadastro_por_dia.py:41`)

Nos dois casos foram preservados os 240 minutos realizados, o previsto zero e a exigência de uma causa. O teste verifica a cardinalidade e a presença da frase por substring. (`app/ponto/tests/test_v3_cadastro_por_dia.py:36`, `:41`, `:69-70`)

### Teto e escopo

| Categoria | Inseridas | Removidas | Teto de inserções |
|---|---:|---:|---:|
| Produto | 1 | 6 | 5 |
| Testes | 17 | 12 | 20 | [nao verificado]

O patch fornecido respeita o teto pela contagem de inserções e contempla somente os três arquivos autorizados. (`app/ponto/calculador/cadastro.py:57`, `app/ponto/tests/test_v3_cadastro_por_dia.py:36`, `:41`, `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:509-562`)

A cópia disponível não possui metadados Git acessíveis. Hash, ausência de alterações adicionais na cópia e `git diff --check` [nao verificado].

### Fila — três defeitos ou lacunas anteriores a esta volta

1. **Folga com escala incerta.** O novo calculador bloqueia o dia inteiro, enquanto o motor atual preserva as horas trabalhadas nessa situação. A própria bateria nova espera 240 minutos bloqueados. (`app/ponto/calculador/pausa_janela.py:71`, `:111`, `app/ponto/motor_calculo_v2.py:1723-1728`, `app/ponto/tests/test_o280_bateria_da_lei.py:6657`, `:6753`)

2. **Classificação ausente no comando de comparação.** O comando não fornece `classificacao`. Assim, um feriado elegível pode perder a liberação da L-097 por falta da informação de certeza. A bateria dessa regra injeta diretamente a classificação. (`app/ponto/management/commands/diff_calculador.py:80`, `app/ponto/calculador/pausa_janela.py:56-72`, `app/ponto/tests/test_o280_bateria_da_lei.py:6721`)

3. **Cobertura funcional da recusa envelhecida.** O selo comprova a presença da chamada permitida, mas não que seu resultado componha efetivamente o mapa. O teste do carregador verifica uma autorização vigente. Os casos de recusa na bateria recebem decisões já montadas. (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:554-562`, `app/ponto/tests/test_o280_bateria_da_lei.py:6604-6613`, `:6718`)

Ocorrência dos dois primeiros defeitos em batidas reais e sobrevivência dos mutantes à suíte inteira [nao verificado]. [nao verificado]

**Certificação pendente:** suíte inteira, cinco plantios RED e igualdade do dinheiro nas quatro competências [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:11 · sessao acf023cdf437 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e conferir teto bruto | onde: app/chamados/tests/test_smoke_central_limpa.py:216

Cura escrita na cópia, com `git diff --check HEAD` verde. Suíte, RED-CERTO, mutantes e provas de navegador [nao verificado]. [nao verificado]

### Cortes atendidos

| Corte | Implementação |
|---|---|
| V-1 | O servidor soma as duas escritas de leitura e carimba o resultado antes de renderizar. `app/chamados/views.py:1047` |
| V-2 | A paginação conta as pessoas não lidas e acrescenta as retidas na ordem existente. `app/chamados/services/painel.py:503` |
| V-3 | Últimos 100 IDs, com reabertura movendo a pessoa para o fim. `app/chamados/views.py:863`, `app/templates/chamados/painel_gestao.html:528` |
| V-4 | Escritores originais da Detalhada restaurados, inclusive a guarda do placar existente no pai da base. `app/templates/chamados/painel_gestao.html:371`, `:422` |
| V-5 | Dublê com `QueryDict` e `re`. `app/core/tests/test_selo_volta_ao_contexto.py:358` |
| V-6 | Retirados `fotoPendente`, `naoLido`, `anterior` e `foto` da abertura. `app/templates/chamados/painel_gestao.html:297`, `:312` |
| V-7 | Relógio avança explicitamente após cada resposta da prova de decisão. A afirmação original permanece. `app/chamados/tests/test_smoke_central_limpa.py:279`, `:301` |

A causa exata do vermelho anterior em V-7 permanece [nao verificado].

### Corridas da V-1

Resultados esperados pela implementação, com execução [nao verificado].

| Sequência | Número a cada passo |
|---|---|
| A e B não lidas, B responde primeiro, A responde depois | 2 → 1 → 0 |
| Fotografia anterior entregue após ambas as leituras | 0 → 0 |
| Fotografia posterior com mensagem nova | 0 → 1 |
| Outra aba lê A, placar atualizado, A aberta nesta aba | 2 → 1 → 1 |
| Mensagem nova com B já aberta, placar atualizado, reabertura | 0 → 1 → 0 |
| Abertura falha com uma pessoa não lida | 1 → 1 |

Provas em `app/chamados/tests/test_smoke_central_limpa.py:234-257`.

### Teto contra a BASE

Medido com `git diff --numstat HEAD`.

| Arquivo | Entram | Saem | Saldo |
|---|---:|---:|---:|
| `services/painel.py` | 5 | 3 | +2 |
| `views.py` | 8 | 7 | +1 |
| `painel_gestao.html` | 21 | 24 | −3 |
| **Produto** | **34** | **34** | **0** |
| `test_central_rapida.py` | 7 | 20 | −13 |
| `test_smoke_central_limpa.py` | 41 | 30 | +11 |
| `test_selo_volta_ao_contexto.py` | 4 | 2 | +2 |
| **Testes** | **52** | **52** | **0** | [nao verificado]

O saldo solicitado fecha. A contagem bruta contra o pai da base, também conferida, resulta em **81 linhas de produto e 163 de teste adicionadas**. O teto bruto precisa de conferência pelo Code. [nao verificado]

### Oito defeitos para plantar

Quedas previstas, com execução [nao verificado].

| # | Trecho literal → troca | Prova que deve cair |
|---:|---|---|
| 1 | `lidas + aberturas_lidas > 0` → `False` | `test_abertos_so_no_resumo_mensagens_e_no_recorte`, `views.py:1047` |
| 2 | `'X-Fio-Lido-Em'` carimbado em `cabecalhos_leitura` → carimbar após `resposta_render` | `test_abertos_so_no_resumo_mensagens_e_no_recorte`, `views.py:1108` |
| 3 | `if (!leu) return;` → apagar | `test_leituras_em_ordem_inversa_e_fotografias`, `painel_gestao.html:317` |
| 4 | `(!fe.dataset.urgencia \|\| limpou)` → `limpou` | `test_leituras_em_ordem_inversa_e_fotografias`, `painel_gestao.html:319` |
| 5 | `Paginator([g for g in lista if g['cid'] not in retidos or g['cid'] in base['pessoas_nao_lidas']], 25)` → `Paginator(lista, 25)` | `test_decisoes_restauram_retencao_e_marca`, `services/painel.py:504` |
| 6 | `reversed(request.GET.getlist('abertos'))` → `request.GET.getlist('abertos')` | `test_abertos_so_no_resumo_mensagens_e_no_recorte`, `views.py:863` |
| 7 | `.slice(-100)` → `.slice(0,100)` | `test_decisoes_restauram_retencao_e_marca`, `painel_gestao.html:301` |
| 8 | Encaminhar Mensagens da Detalhada a `fotografiaMensagens` nos dois escritores, retirando as condições de modo das linhas 371 e 422 | `test_lavrado_velho_so_atualiza_equipe`, `painel_gestao.html:371` |

A prova simples R4 foi substituída pelos casos de duas abas e reabertura. A prova de troca de página e pílula foi incorporada à decisão com 26 pessoas. `app/chamados/tests/test_smoke_central_limpa.py:243`, `:290-298`.

**LEI-AKITA:** origem=`app/chamados/views.py:1036`, testemunha=quantidade marcada pelos escritores existentes, RED=`app/chamados/tests/test_smoke_central_limpa.py:216`, quem-mais-le=gaveta, placar e Raio-X, juízes novos=0, padrão=Single Source of Truth.

**AVISO AO RONALD:** caso de origem a 1920, diferença de até 2 px e certificação das provas [nao verificado]. B4 permanece registrado em `app/docs/BACKLOG.md:3595`, fora do escopo autorizado desta volta.

**PERGUNTAS DE LEI: 0.**

_2474 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
