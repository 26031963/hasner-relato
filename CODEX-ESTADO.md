# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 09:24** · publicado em **19/12/2026 09:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 09:24 · sessao c58c570c9c5e · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir os dois cenários e repetir o controle | onde: app/ponto/tests/test_o142_turno_invariante_na_janela.py:701 e app/ponto/tests/test_teto_vira_aviso.py:718.

## 1. F1 — Por que desaparece a entrada de 20/10?

O **espelho** devolve a lista vazia. A autoridade conserva `(20/10 23:00, None)`, conforme x_4_diagnostico.txt:1-2.

A sequência causal é esta.

- O teste congela o relógio em 25/11, mas passa `fim` como argumento `hoje` do espelho. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:675,701`.
- O espelho, com `periodo_exato=True`, calcula `vis_fim = ate_ontem(apur_fim, hoje=hoje)`. `app/ponto/services/espelho.py:1298`.
- `ate_ontem` devolve `min(data_fim, hoje - timedelta(days=1))`. A competência termina artificialmente em **19/10**. `app/relatorios/cartao_pela_celula.py:37-39`.
- A autoridade recebe esse limite reduzido. O motor exclui o período cujo dia da jornada ultrapassa `data_fim`. `app/ponto/services/espelho.py:1302`, `app/ponto/motor_calculo_v2.py:2715-2716`.

Em 13/10, a entrada permanece dentro do recorte artificial até 19/10. Por isso passa nas duas fontes. `x_4_diagnostico.txt:6-9`.

## 2. O que a competência 10 deve mostrar?

**Entrada aberta em períodos, acompanhada de alerta, com zero minutos trabalhados nesse período.**

- L-025 preserva a exibição da marcação original. L-085 atribui a jornada ao dia de início. L-088 determina que o furo fica em aberto, sujeito a pergunta. `app/docs/LEIS.md:76,119,122`.
- O corte R3 determina a indicação «Em aberto», com a soma dos pares fechados. `app/docs/PROMPTS.md:376-378`.
- O contrato x_2, F1, exige expressamente a entrada aberta na competência 10.
- O adaptador materializa `(entrada, None)` e registra a anomalia. O motor mantém o período aberto com o alerta de saída faltante. `app/ponto/adaptador_motor.py:61-81`, `app/ponto/motor_calculo_v2.py:3044-3049`.

Na competência 11, a saída órfã gera anomalia sem gerar período trabalhado. O diagnóstico confirma a atribuição da órfã ao dia 21/10. `app/ponto/adaptador_motor.py:61-69`, `x_4_diagnostico.txt:4-5`.

O aviso C9 do par separado aparece na consulta ampla. Seu leitor exige que sobrevivam a entrada aberta e a saída órfã, podendo excluir o par quando a competência contém somente uma das peças. `app/ponto/turnos.py:189-222`, contrato x_2.

**Leitores afetados pelo recorte:**

| Leitor | Constatação pelo código |
|---|---|
| Folha | Apura a competência integral e conta os períodos abertos. `app/ponto/services/fechamento.py:859-870,1272-1278`. |
| Espelho | A chamada normal recebe o dia do relógio. `app/ponto/views.py:102,162`. |
| Cartão | Usa o dia civil do instante e encaminha esse dia ao espelho. `app/relatorios/pdf_espelho.py:186-196,239-259`. |
| Pergunta | O emissor retroativo lê os turnos históricos diretamente. `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88-110,151-168`. |

A perda demonstrada decorre da data fornecida pelo teste. Perda efetiva de batida, emissão de pergunta ou valor mensal em produção [nao verificado]. [nao verificado]

## 3. Origem do comportamento

O recorte em ontem **já existe na main**. O x_5, diff integral contra a main, não contém alterações nos três sítios responsáveis pelo recorte e pela exclusão do período.

- `app/relatorios/cartao_pela_celula.py:37-39`.
- `app/ponto/services/espelho.py:1295-1304`.
- `app/ponto/motor_calculo_v2.py:2715-2716`.

Isso alcança qualquer jornada atribuída ao último dia quando se fornece `hoje=fim`. Uma competência passada consultada com o relógio correto inclui o último dia.

O x_5 também mostra que o helper `_confere_financeiro`, introduzido anteriormente na obra, já usava `hoje=fim`. Sua asserção examinava somente pares fechados, deixando escapar a perda da entrada aberta. A n1x tornou o defeito do cenário visível ao exigir a lista integral de períodos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:383-387,701-705`.

## 4. V3 — Quem reescreve a célula?

O escritor é `regenerar_celulas_vinculo`, acionado sincronamente pelo `post_save` de `EscalaColaborador`. `app/escala/signals.py:18-76`.

A ordem atual do V3 explica o diagnóstico.

1. O helper cria A sem término e grava as células com DNA v1. `app/ponto/tests/test_teto_vira_aviso.py:602-621`.
2. O teste encerra A com `a.save(update_fields=['data_fim'])`. `app/ponto/tests/test_teto_vira_aviso.py:715-718`.
3. A regeneração recompõe D pelo template noturno, que contém intervalo 01:00–02:00. `app/ponto/portas/celula.py:341-357`, `app/ponto/tests/test_teto_vira_aviso.py:505-510`.
4. D+1 fica sem cobertura, pois B ainda não existe. A regeneração grava `trabalha=False` e DNA sem marcos. `app/ponto/portas/celula.py:290-333`.
5. O teste cria B e altera somente `escala_geradora` de D+1. `app/ponto/tests/test_teto_vira_aviso.py:719-721`.

Isso explica precisamente o DNA v2 regenerado de D e os marcos ausentes de D+1 em x_4_diagnostico.txt:10-11. V4 conserva o vínculo contínuo e não executa essa alteração de vigência. `app/ponto/tests/test_teto_vira_aviso.py:712-721`.

**O produto está correto na leitura observada.** A L-020 admite regeneração por correção cadastral. O leitor recolhe os quatro marcos efetivamente armazenados e o turno vivo seleciona a classe de cada dia. `app/docs/LEIS.md:71`, `app/escala/utils.py:173-182`, `app/ponto/turnos.py:2397-2405`.

## 5. Classificação e curas propostas

### F1 — CENÁRIO

Corrigir a data do relógio nas duas chamadas do espelho, em `app/ponto/tests/test_o142_turno_invariante_na_janela.py:383,701`.

```python
agora = timezone.now()
espelho = espelho_do_colab(
    colab, timezone.localdate(agora), ini, fim,
    agora=agora, periodo_exato=True,
)
```

Preservar as asserções de pertencimento, carimbo, identidade e períodos. M1 e M2 continuam confrontados por F1 e F2. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:690-709`, contrato x_2.

### V3 — CENÁRIO

Preparar as vigências definitivas de A e B antes de gravar o DNA das células e as batidas.

Em `_colab_sem_ata`, acrescentar o argumento opcional `troca=None` e ajustar a criação dos vínculos. `app/ponto/tests/test_teto_vira_aviso.py:602-616`.

```python
ec = EscalaColaborador.objects.create(
    colaborador=colab, posto=posto, tipo_escala=tipo,
    ativa=True, data_inicio=min(marcos_por_dia),
    data_fim=troca[0] - UM_DIA if troca else None,
)
ec_b = ec
if troca:
    ec_b = EscalaColaborador.objects.create(
        colaborador=colab, posto=posto,
        tipo_escala=troca[1], ativa=True,
        data_inicio=troca[0],
    )
```

No laço existente de células, fornecer a geradora correspondente na data.

```python
dono = ec_b if troca and dia >= troca[0] else ec
```

Usar `dono` em `escala_geradora`. Na chamada do cenário, passar `troca=(amanha, tipo_dia) if troca else None` e retirar o bloco posterior de alteração da vigência. `app/ponto/tests/test_teto_vira_aviso.py:612-616,712-721`.

Preservar integralmente as asserções de V3 e V4. Alterar somente o gabarito da pausa deixaria D+1 sem DNA diurno, descaracterizando o caso V3. `app/ponto/tests/test_teto_vira_aviso.py:723-730`.

**Mutantes:** nenhuma das duas curas exige perder cobertura de M1–M9. V3 conserva a prova contra M7 e M8, com D noturno e D+1 realmente diurno. V4 conserva a prova contra M9. Contrato x_2 e `app/ponto/tests/test_teto_vira_aviso.py:723-730`. Execução dos mutantes após as curas [nao verificado].

## 6. Há pergunta de lei?

**Não há pergunta de lei necessária para resolver esses dois vermelhos.**

F1 está determinado pelas L-025, L-085, L-088, R3 e pelo contrato F1. V3 está determinado pela L-020, L-132 e pelo contrato V3. `app/docs/LEIS.md:71,76,119,122,155`, `app/docs/PROMPTS.md:376-378`.

O lastro local da CLT e da CCT consultado trata dos parâmetros financeiros, incluindo duração, tolerância e adicional noturno. `app/core/regua_cct.py:38-50,129-150`. Leitura integral dos diplomas externos [nao verificado].

As duas curas propostas são de cenário. Seu resultado verde permanece [nao verificado]. [nao verificado]

## 19/12 09:24 · sessao a42cb4bfe7a3 · - · - · origem=Ronald (tmux)

**F1 — CENÁRIO.** O espelho recebe `hoje=fim` no teste (`app/ponto/tests/test_o142_turno_invariante_na_janela.py:701`). Isso reduz o fim efetivo da consulta para 19/10 (`app/ponto/services/espelho.py:1295-1304`, `app/relatorios/cartao_pela_celula.py:37-39`). O motor exclui a jornada de 20/10 pela guarda `data_jornada > data_fim` (`app/ponto/motor_calculo_v2.py:2713-2716`). A jornada de 13/10 permanece dentro do recorte.

Cura proposta na linha 701, preservando todas as asserções:

```python
agora = timezone.now()
espelho = espelho_do_colab(
    colab, timezone.localdate(agora), ini, fim,
    agora=agora, periodo_exato=True,
)
```

O helper anterior apresenta o mesmo erro na linha 383, mas conferia apenas períodos fechados nas linhas 385-387. A guarda do produto antecede a obra, conforme ausência dos arquivos `espelho.py`, `cartao_pela_celula.py` e `motor_calculo_v2.py` no diff integral x_5.

**Regra.** A abertura deve ser conservada como `(E, None)`, acompanhada de anomalia, sem minutos trabalhados inventados. A órfã produz anomalia, sem período próprio (`app/ponto/adaptador_motor.py:36-50,61-82`, `app/ponto/motor_calculo_v2.py:3044-3049`). Fundamentos:

- L-025, exibição da marcação crua (`app/docs/LEIS.md:76`).
- L-073, teto temporal pelo instante ou fato encerrado (`app/docs/LEIS.md:102`).
- L-085, pertença ao dia de início (`app/docs/LEIS.md:119`).
- L-088, furo como pergunta em aberto (`app/docs/LEIS.md:122`).
- L-133, entrada aberta gera pergunta ao supervisor (`app/docs/LEIS.md:156`).
- Corte R3, dia ímpar declarado em aberto (`app/docs/CORTES.md:465`).
- CLT art. 74 §2, registro do ocorrido, referência local em `app/ponto/tests/test_o280_bateria_da_lei.py:491,528`.
- CCT, registro de início e término, resumos locais em `app/docs/LEIS.md:650,696`. Textos integrais externos [nao verificado].

**Leitores.** O espelho normal usa o relógio do ato (`app/ponto/views.py:101-102,157-164`), e o PDF usa o dia civil real (`app/relatorios/pdf_espelho.py:186-196,243,258-259`). A folha conta períodos abertos na apuração própria (`app/ponto/services/fechamento.py:1272-1278`). A emissão retroativa de turno aberto lê diretamente o turno e sua entrada (`app/ponto/management/commands/emitir_turno_aberto_retroativo.py:88-110,128,151-168`). A fábrica só reconhece travessia resolvida com ambas as pontas (`app/chamados/services/disputa_emissao.py:802-814,874-894`). A perda efetiva em produção ou o nascimento da pergunta específica estão [nao verificado].

A correção mantém os controles de F1/F2 (`app/ponto/tests/test_o142_turno_invariante_na_janela.py:690-705`). Nenhum mutante precisa perder sua cobertura por essa alteração. Execução dos mutantes [nao verificado]. O contrato x_2 e as leis acima respondem ao caso, dispensando pergunta de lei.

## 19/12 09:23 · sessao 8aa15a96b947 · - · - · origem=Ronald (tmux)

**F1 — CENÁRIO.**

- O espelho devolve `[]` por receber `hoje=fim` em `app/ponto/tests/test_o142_turno_invariante_na_janela.py:701`, embora o relógio esteja congelado em 25/11 (`:675`).
- `app/ponto/services/espelho.py:1295-1304` calcula `vis_fim=ate_ontem(apur_fim, hoje=hoje)`. A função devolve `min(data_fim, hoje − 1 dia)` (`app/relatorios/cartao_pela_celula.py:37-39`). A competência 10 passa a terminar dia 19, e `app/ponto/motor_calculo_v2.py:2715-2716` exclui o período cuja jornada pertence ao dia 20. Dia 13 permanece dentro desse recorte.
- A competência 10 deve conservar `(E, None)` mais a anomalia, sem duração trabalhada. A competência 11 recebe a S órfã como anomalia, sem período. L-026, L-085, L-088 (`app/docs/LEIS.md:77,119,122`), contrato x_2 F1 e `app/ponto/adaptador_motor.py:61-81`, `app/ponto/motor_calculo_v2.py:3044-3049`.
- A folha usa o fim integral (`app/ponto/services/fechamento.py:859-870,991-994`). Tela, PDF e API normalmente recebem o dia do relógio (`app/ponto/views.py:102,162`, `app/relatorios/pdf_espelho.py:186-196,239-244`, `app/api/views.py:1296-1305`). O cartório lê janela própria e emite segundo a ata (`app/ponto/services/cartorio.py:1361-1379,2149-2165`). Perda real em produção [nao verificado].
- Herança da main. x_5 não modifica `espelho.py`, `cartao_pela_celula.py` nem `motor_calculo_v2.py`. O recorte exclui qualquer jornada do último dia quando `hoje=fim`, inclusive fechada. Para competência passada com relógio real, o recorte inclui o último dia.
- Cura única, corrigir o relógio do cenário em `app/ponto/tests/test_o142_turno_invariante_na_janela.py:701` e na chamada equivalente do helper `:383`:

```python
agora = timezone.now()
espelho = espelho_do_colab(
    colab, timezone.localdate(agora), ini, fim,
    agora=agora, periodo_exato=True,
)
```

Preserva as asserções e elimina a comparação de períodos distintos. Nenhum mutante previsto perde sua asserção, em especial M1/F1 e M2/F2 (`x_2`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:690-705`). Execução dos mutantes [nao verificado].

O F1 não exige pergunta de lei. O contrato determina a resposta e as leis citadas sustentam o recorte, a atribuição ao dia inicial, a exibição da marca e o furo. L-025 e L-037/038 (`app/docs/LEIS.md:76,87-88`) reforçam a exibição pelo período pedido. A correção trata exclusivamente da data fornecida ao leitor.

## 19/12 09:22 · sessao 35d92210c241 · - · - · origem=Ronald (tmux)

**V3 — CENÁRIO.** O `a.save(update_fields=['data_fim'])` dispara a regeneração síncrona das células apenas na troca V3. V4 mantém o vínculo contínuo. `app/ponto/tests/test_teto_vira_aviso.py:712-721`, `app/escala/signals.py:18-32,34-76`.

A regeneração reescreve D pelo template noturno com intervalo 01:00–02:00 e transforma D+1 em dia sem marcos, pois B ainda não existe. Criar B e atualizar apenas `escala_geradora` deixa o DNA de D+1 incorreto. Isso corresponde ao diagnóstico x_4. `app/ponto/portas/celula.py:290-357`, `app/ponto/management/commands/gerar_celulas.py:73-113`, `app/ponto/tests/test_teto_vira_aviso.py:505-510`.

O leitor está correto ao transmitir os quatro marcos existentes no DNA e selecionar a classe pela jornada de cada dia. A regeneração por correção cadastral é prevista pela L-020. `app/escala/utils.py:173-182`, `app/ponto/turnos.py:2397-2405`, `app/escala/servico_jornada.py:104-112`, `app/docs/LEIS.md:71`.

**Cura proposta:** ajustar `_colab_sem_ata` para receber a troca opcional `(data, tipo)`, criando A com sua vigência final e B antes de montar as células e inserir as batidas. Cada célula recebe sua geradora e seus marcos respectivos. Remover a alteração posterior de vigência no caso V3. Preservar todas as asserções. `app/ponto/tests/test_teto_vira_aviso.py:603-621,712-730`.

M7 e M8 continuam confrontados pelo DNA noturno de D com o vínculo vigente diurno. M6 também é confrontado pelo DNA verdadeiramente diurno de D+1. M9 permanece coberto por V4. Nenhum mutante precisa perder cobertura com a cura proposta. Execução dos mutantes [nao verificado].

## 19/12 09:20 · sessao d6be870a9cb9 · REGISTRO-LIMPO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir emissao e reconhecimento da fronteira, repetir RED/verde e bateria de host | onde: bin/gerar_backlog.py:107

## Bloqueios

**B1 — O gerador consegue publicar um BACKLOG que ele próprio recusará na geração seguinte.**

Contraexemplo: `pergunta='primeira\nsegunda'`, `arquivo='a\nb.py'` ou `impressao='linha1\nlinha2'`. O registro aceita esses valores, a emissão conserva a quebra de linha e o documento seguinte contém um sítio repartido em duas linhas. A primeira geração termina normalmente. A segunda encontra fronteira inconclusiva e recusa. `app/core/juizes.py:382–387`, `bin/gerar_backlog.py:125–128`, `bin/gerar_backlog.py:167–170`, `bin/gerar_backlog.py:192–204`.

**B2 — Uma linha manual pode ser consumida como sítio técnico. O tripwire antigo também perde cobertura neste caso.**

Na fixture do selo, retire a última linha técnica `PORT-01`, conserve o saldo declarado e coloque imediatamente depois do cabeçalho uma linha escrita pela sessão:

```text
| PORT-01 | **smoke** | nota manual <!-- ORDEM-VIVA-TOPO: O999 --> | `a.py` :: `nota` |
```

O ID, o portão e o saldo conferem. A fronteira engloba a linha manual, que desaparece na substituição. Se essa for a única ocorrência de `ORDEM-VIVA-TOPO`, o tripwire removido impediria a escrita. A guarda nova permite a perda. `bin/tests/test_prompt_virou_item.sh:85–105`, `bin/gerar_backlog.py:118–138`, `bin/gerar_backlog.py:197–204`, anexo x_1.

**B3 — A guarda da cauda aceita tabela técnica excedente e recusa linha inequivocamente manual.**

- Acrescente uma segunda tabela `PORTAS` da fixture com dois espaços finais no cabeçalho de sítios e na linha `PORT-01`. A comparação literal e o `fullmatch` deixam passar a tabela excedente, que permanece na cauda.
- Acrescente somente a linha manual `| O997 | **ABERTA** | obra | `​`` `a.py` :: `nota` ``​` |`. O regex da cauda também a reconhece como sítio, embora o ID e o portão sejam impossíveis na emissão técnica. A regeneração recusa uma fronteira que o saldo já delimitou.

O selo exercita a tabela excedente com formatação idêntica à original. As duas variantes escapam dessa prova. `bin/gerar_backlog.py:53–62`, `bin/gerar_backlog.py:107`, `bin/gerar_backlog.py:133–138`, `bin/gerar_backlog.py:166`, `bin/tests/test_prompt_virou_item.sh:167–180`.

## Fila

**F1 — Colisão de IDs entre famílias.** `tela` e `tela-extra` produzem ambas `TELA-01`. A geração seguinte aceita as duas. O inventário deixa de resolver automaticamente a referência pelo ID duplicado. A fórmula de identificação é anterior à cura. `bin/gerar_backlog.py:118–128`, `bin/gerar_backlog.py:154–166`, `bin/gerar_inventario.py:380–393`.

**F2 — Delimitadores Markdown.** Um arquivo `a|b.py` adiciona uma barra vertical sem escape à célula. Crases internas também podem interferir na apresentação. O reconhecimento da fronteira aceita esses caracteres. A emissão já apresentava esse comportamento na base. `bin/gerar_backlog.py:107`, `bin/gerar_backlog.py:167–170`, anexo x_1.

**F3 — Leitores ainda reconhecem marcadores por substring.** Uma citação de `OBRAS:INICIO` seguida de outra de `OBRAS:FIM`, antes da janela estrutural, faz o hook ler o trecho errado. A raspagem do topo tem problema equivalente. A cura conserva essas citações e, consequentemente, conserva o problema preexistente dos leitores. `bin/hook_stop_fila1.py:266–284`, `bin/gerar_backlog_topo.py:13–16`, `bin/rc_sem_colher.py:704–707`, `bin/interrompidas_estado.py:94–96`.

## Demais respostas

**Registro vazio e regeneração.** `PENDENTES={}` produz total zero, aceito pela fronteira. Uma família vazia é omitida. A repetição exata de família fica excluída pelas chaves do dicionário e pela composição de `ORDEM`. Barras e crases em campos de uma linha são aceitas pelo regex. Um BACKLOG existente de zero bytes provoca recusa. `bin/gerar_backlog.py:83–138`, `bin/gerar_backlog.py:154–179`.

**Chamadores e pouso.** A busca encontrou a entrada CLI e a chamada pelo selo. Hook, handoff, fabricante e publicação leem o documento existente. A recusa preserva o arquivo e deixa o saldo anterior disponível a esses consumidores. `bin/gerar_backlog.py:192–213`, `bin/tests/test_prompt_virou_item.sh:133–139`, `bin/handoff_sessao.sh:58–74`, `bin/fabricante_alvo.py:238–253`, `bin/relato.sh:39,240`. Chamadores externos, cron instalado e efeito efetivo no deploy [nao verificado].

**Selo.** O x_4 comprova RED com oito falhas, verde dos cinco casos e morte dos cinco mutantes pelos motivos exigidos. O código confere os motivos das falhas e executa a regeneração em diretório temporário. Os casos B1–B3 continuam descobertos. `bin/tests/test_prompt_virou_item.sh:119–259`.

**Bateria de host.** O selo entra pelo glob `test_*.sh`, e alterações em `bin/` acionam a seleção da bateria. `bin/suite_impacto_host.sh:16–19,437`, `bin/suite_impacto.py:199–218`, `bin/regua.sh:138–145`. Execução integral da bateria [nao verificado].

**Tripwire antigo.** O incidente original, com o marcador acima da janela OBRAS, fica coberto pela igualdade integral do prefixo e pelo veredito explícito do hook na fixture. Permanece o contraexemplo B2. `bin/gerar_backlog.py:197–201`, `bin/tests/test_prompt_virou_item.sh:73–84,205–212`.

**Prova sobre a cópia do vivo.** O x_4 registra saldo 242, prefixo e cauda iguais, e segunda geração idêntica. Isso confirma a preservação naquele documento. `bin/gerar_backlog.py:197–204`. O x_4 não apresenta o veredito do hook sobre essa cópia [nao verificado].

Inspeção somente leitura. Identidade Git da cópia e nova execução independente dos testes [nao verificado]. [nao verificado]

## 19/12 09:15 · sessao c68c8d600d94 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, GREEN, mutantes e suite | onde: app/ponto/tests/test_envio_justificativa_unico.py:386

## 1. Cura aplicada [nao verificado]

O cenário web com entrada agora emite a cobrança pelo cartório real e comprova, antes do POST:

- Célula do DIA julgada e cobrança `batida_ausente` viva, vinculada pelo PK à célula. `app/ponto/tests/test_envio_justificativa_unico.py:397-404`.
- Pergunta `orfao_14h` identificada por `PerguntaDisputa.do_fato`, vinculada à cobrança e ainda não materializada. `app/ponto/tests/test_envio_justificativa_unico.py:405-406`.
- Disputa aberta, com chamado pai existente e vivo. `app/ponto/tests/test_envio_justificativa_unico.py:407-413`.
- Eleição da cobrança pelo C8. `app/ponto/tests/test_envio_justificativa_unico.py:417`.

## 2. Diferenças em relação a x_1

- Confirmado o caminho de emissão pelo cartório, seguido pelo repasse real da cobrança à disputa. `app/ponto/services/cartorio.py:2159-2165,2226-2229`, `app/ponto/management/commands/detectar_ausencias.py:786-787,824-831`.
- Acrescentadas as verificações explícitas do PK da célula, do estado vivo do pai e da eleição pelo C8. `app/ponto/tests/test_envio_justificativa_unico.py:404,412,417`.
- Tornado obrigatório o argumento `esperados` no helper compartilhado. Cada R13 fornece explicitamente os PKs esperados. `app/ponto/tests/test_envio_justificativa_unico.py:368,426,464-471`.

## 3. Preservação do contrato

| Cenário | Identidades exigidas |
|---|---|
| Web com entrada e cobrança | Origem, cobrança e pai da disputa. `:395-423` |
| App e web sem entrada, com cobrança | Origem e cobrança. `:415-423` |
| R13 sem cobrança | Origem antes do envio, origem e envelope após o primeiro envio e após o complemento. `:453-473` |

Referências da tabela em `app/ponto/tests/test_envio_justificativa_unico.py`.

A comparação integral da origem encerrada e a conservação dos quatro estados terminais permanecem exigidas nos 24 subTests. `app/ponto/tests/test_envio_justificativa_unico.py:375-378,390-391,438-439`, `app/chamados/catalogo/motor.py:30-31`.

## 4. RED-CERTO

**Mutante do cenário:** retirar a chamada a `julgar_celula` no ramo com entrada. O RED esperado é a ausência da lavra ou da cobrança real exigida antes do POST. `app/ponto/tests/test_envio_justificativa_unico.py:397-403`.

**Mutante de identidade:** introduzir um chamado adicional durante o envio. O PK excedente deve reprovar a comparação posterior. `app/ponto/tests/test_envio_justificativa_unico.py:384,421-426`.

Pela leitura, nenhum dos quatro mutantes de produto da c15 perde cobertura.

| Mutante | Verificação que deve reprová-lo |
|---|---|
| M1 — Remover a exigência de origem viva da recusa | Sucesso dos dois R13. `:369` |
| M2 — Suprimir a recusa de origem viva divergente | Recusa e estado preservado no R8/E4. `:343-346` |
| M3 — Sobrescrever a origem encerrada | PK original preservado. `:375` |
| M4 — Suprimir o apontamento para J | Ponteiro da cobrança igual ao PK de J. `:376` |

Referências em `app/ponto/tests/test_envio_justificativa_unico.py`. Morte dos mutantes e RED em execução [nao verificado].

## 5. Entrega

- Diff restrito ao arquivo autorizado, com 36 adições e 7 remoções. `app/ponto/tests/test_envio_justificativa_unico.py:368-474`.
- AST válida, compilação em memória e `git diff --check` aprovados. Comparação estrutural confirmou a preservação das asserções preexistentes, com fortalecimento das comparações por identidade. `app/ponto/tests/test_envio_justificativa_unico.py:368-474`.
- Django, RED, GREEN, suite, Ruff e ocorrência em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ponto/tests/test_envio_justificativa_unico.py, testemunha=cartório e `PerguntaDisputa.do_fato` (:397-405), RED=R13 web com entrada, quem-mais-le=0, juizes novos=0, padrao=escritor unico.

## 19/12 09:12 · sessao 0b20edccad17 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde 2 | proximo: Code executar RED-CERTO e conferir M1 a M10 | onde: app/ponto/tests/test_abono_le_catalogo.py:217, app/relatorios/tests/test_lavratura_parcial.py:140.

### Alterações

Os dois cenários agora usam o par único 15h–19h, com comentário da conta dos 240 minutos trabalhados. Todos os esperados de x_1 conferem por leitura estática.

| Arquivo:linha | Esperado |
|---|---|
| `app/ponto/tests/test_abono_le_catalogo.py:225` | `(660, 240)` |
| `app/ponto/tests/test_abono_le_catalogo.py:230` | `4` |
| `app/ponto/tests/test_abono_le_catalogo.py:234` | `(0, 0, 0, 4)` |
| `app/relatorios/tests/test_lavratura_parcial.py:149` | `('suprime', 660, 240)` |
| `app/relatorios/tests/test_lavratura_parcial.py:152` | `(0, 4)` |
| `app/relatorios/tests/test_lavratura_parcial.py:161` | `(0, 4, 4)` |

### Conferência contra a base

- **Ata:** previsto factual de 660 minutos e realizado de 240 minutos. (`app/ponto/tests/test_abono_le_catalogo.py:40-42`, `app/ponto/turnos.py:736-754`)
- **SUPRIME:** previsto exigível, realizado para cumprimento e abono iguais a zero. (`app/ponto/services/dia_pago.py:430-444`)
- **Mensal e DiaPago:** 240 ÷ 60 = 4 horas trabalhadas. (`app/ponto/motor_calculo_v2.py:3058-3093`, `app/ponto/services/fechamento.py:1245-1251`, `app/ponto/services/dia_pago.py:197-210`)
- **Cartão:** saldo de +4 horas, pela subtração 4 − 0. (`app/relatorios/cartao_pela_celula.py:161-168,395-397`)

Nenhuma divergência encontrada nos valores propostos. F7c permanece intacto. (`app/ponto/tests/test_o280_bateria_da_lei.py:2086-2110`)

### RED-CERTO

| Mutante proposto | Asserção que deve falhar |
|---|---|
| Forçar `_suprimido = False` em `dia_pago.py:431` | Grade em `test_abono_le_catalogo.py:226` e previsto do DiaPago em `test_lavratura_parcial.py:152` |
| Suprimir a comprovação do previsto zero em `cartao_pela_celula.py:163-166` | Totais do cartão em `test_lavratura_parcial.py:161-163` |

As definições numeradas de M1 a M10 da a4 não foram localizadas na cópia nem no anexo fornecido. A sobrevivência individual desses mutantes está **[nao verificado]**.

### Verificação

- Sintaxe e par único conferidos por AST nos dois testes. [nao verificado]
- Edição restrita aos dois cenários autorizados, com todas as asserções preservadas.
- Django, suíte, RED efetivo e execução dos mutantes **[nao verificado]**. [nao verificado]

Sem commit e sem geração de bytecode. Certificação pendente do Code e do opus verificador. [nao verificado]

## 19/12 09:11 · sessao 160fb33a873a · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code executar RED-CERTO, suite e verificacao opus | onde: app/ponto/turnos.py:1568,2405

## 1. Entrega

As duas curas foram implementadas na cópia da base `5afe6847cc420aebcd635e09b43cfce4db80768e`.

- **Borda financeira:** o limite superior publicado pela autoridade da apuração passou a integrar a guarda do fecho com aviso. A recusa segue pelo caminho de separação existente. `app/ponto/turnos.py:1568-1577`.
- **Turno vivo:** a alimentação adicional de DNA passou a incluir exclusivamente os dias classificados por `turno_cruza_meia_noite`. O transporte dos donos continua pelo mapa de papéis. `app/ponto/turnos.py:2394-2409`.
- **Importação:** `ponto.janelas` depende da biblioteca padrão e importa `django.utils.timezone` localmente. Por leitura estática, a importação direta pode ser utilizada sem ciclo entre os apps. `app/ponto/janelas.py:1-20`, `app/ponto/turnos.py:42`.

Foram alterados os cinco arquivos autorizados. A única mudança de gabarito existente é a separação do par de 1.560 minutos terminado em D+2. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651-673`.

**Conferências realizadas:** análise sintática AST dos cinco arquivos, `git diff --check` e verificação de aplicabilidade dos nove patches mutantes com `git apply --check`. Todas passaram.

**Pendente de certificação:** execução Django, RED na base, GREEN na cura, morte dos mutantes, contagens efetivas de consultas, suíte inteira e impacto financeiro por competência. [nao verificado] [nao verificado]

## 2. RED-CERTO

As falhas abaixo são previstas pela leitura do código. Todas as execuções estão [nao verificado].

| Caso | Falha esperada na base ou controle exigido | Teste | [nao verificado]
|---|---|---|
| F1 | O histórico fecha o par de 1.560 min. O teste exige as duas peças, E aberta na competência 10 e ausência de pagamento duplicado na 11. | `test_RED_F1_F2_aviso_respeita_carga_financeira_do_dia`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:676` |
| F2 | O histórico fecha a mesma geometria no interior da competência. O teste exige separação também no recorte diário. | Mesmo teste, segundo cenário. | [nao verificado]
| F3 | Controle positivo de 26 h terminando em D+1. Deve fechar com aviso. | `test_RED_F3_F4_aviso_ate_o_instante_limite_da_carga`, `app/ponto/tests/test_teto_vira_aviso.py:131` |
| F4 | A base autoriza inclusive a saída um microssegundo além do limite financeiro. | Mesmo teste, terceira saída. | [nao verificado]
| F5 | O caso de 1.560 min em D+2 muda para separado. Os controles de 1.561 e 1.620 min preservam seus gabaritos. | `test_controle_limites_de_duracao_no_mesmo_segmento`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651` |
| V1 | A base deixa presença aberta, sugere S e pode gravar S/2. O teste cobra presença falsa, sugestão E e gravação E/1 nos dois kernels. | `test_RED_V1_diurno_acima_do_teto_grava_nova_entrada_nos_dois_kernels`, `app/api/tests/test_l030_batida_pela_porta.py:69` |
| V2 | O DNA diurno entra no mapa apesar de o template vigente ser noturno. O teste cobra fecho ordinário e presença falsa. | `test_RED_V2_V3_V4_V5_dna_do_turno_vivo_por_dia`, `app/ponto/tests/test_teto_vira_aviso.py:684` |
| V3 | Controle de separação de 780/732 min na troca de dono para o diurno. | Mesmo teste, cenário V3. | [nao verificado]
| V4 | Controle de fecho com aviso de 780/732 min sob dono contínuo. | Mesmo teste, cenário V4. | [nao verificado]
| V5 | Controles de folga, marcos iguais e preservação das duas pausas do template. | Mesmo teste, cenários V5. | [nao verificado]
| Lote | A base mantém a presença diurna indevida. O teste também cobra constância das consultas entre entrada aberta, candidato a fecho individual e candidatos em lote. | `test_RED_V1_V4_lote_com_candidato_a_fecho_custo_constante`, `app/ponto/tests/test_colabs_em_turno_stored.py:63` |

Os controles positivos F3, F5, V3, V4 e V5 foram incorporados aos testes que exercitam as regressões, de modo a cobrar também os limites da cura. [nao verificado]

Selos anteriores disponíveis para certificação:

- Motor partido, dono e zero consultas dentro do ato. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425-455`.
- Motor direto e carga única de vínculos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631-649`.
- Presença em lote. `app/ponto/tests/test_colabs_em_turno_stored.py:47-60`.
- Casos de origem, competência 10 e col879. `app/ponto/tests/test_teto_vira_aviso.py:70-75,596-600,805`.

## 3. Diff integral

```diff
diff --git a/app/api/tests/test_l030_batida_pela_porta.py b/app/api/tests/test_l030_batida_pela_porta.py
index 18449d2b6..e5ed4a80e 100644
--- a/app/api/tests/test_l030_batida_pela_porta.py
+++ b/app/api/tests/test_l030_batida_pela_porta.py
@@ -4,18 +4,22 @@ Volta 9 (aval BO-0611-05-POUSO): so o 403 sem GPS saiu. A barreira de SITUACAO f [nao verificado]
 desligado, ferias e qualquer situacao fora de ('ativo', 'afastado') seguem com 403 ANTES da porta
 (BO-0611-05-DESLIGADO-FERIAS, lei a confirmar pelo DP).
 """
+import datetime
 from types import ModuleType
 from unittest.mock import patch
 
 from django.contrib.auth import get_user_model
 from django.test import TestCase, override_settings
 from django.urls import include, path
+from django.utils import timezone
 from freezegun import freeze_time
 from rest_framework.test import APIClient
 
 from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.models import CelulaDia, EscalaColaborador, TipoEscala
 from ponto.models import Batida
 from ponto.registro_batida import registrar_batida
+from ponto.turnos import proximo_tipo_de, turno_aberto_de
 
 
 @freeze_time('2026-09-15 12:00:00')
@@ -28,16 +32,21 @@ class BatidaPelaPortaTest(TestCase):
             latitude=-23.0, longitude=-51.0, raio_metros=100,
         )
 
-    def _postar(self, kernel, situacao, coordenadas):
+    def _colab(self, situacao):
         user = get_user_model().objects.create_user(username=f'l030_{Colaborador.objects.count()}')
-        colab = Colaborador.objects.create(
+        return Colaborador.objects.create(
             usuario=user, nome='L030', cpf=f'{user.pk:011d}', empresa=self.empresa,
             posto=self.posto, situacao=situacao, onboarding_completo=True,
         )
+
+    def _postar(self, kernel, situacao, coordenadas):
+        return self._postar_colab(kernel, self._colab(situacao), coordenadas)
+
+    def _postar_colab(self, kernel, colab, coordenadas):
         urls = ModuleType(f'l030_{kernel}')
         urls.urlpatterns = [path('api/', include(kernel))]
         client = APIClient()
-        client.force_authenticate(user=user)
+        client.force_authenticate(user=colab.usuario)
         with override_settings(ROOT_URLCONF=urls), patch(
             'ponto.registro_batida.registrar_batida', wraps=registrar_batida,
         ) as porta:
@@ -56,6 +65,37 @@ class BatidaPelaPortaTest(TestCase):
         self.assertEqual(resposta.data['id'], batida.pk)
         return batida
 
+    @freeze_time('2026-09-15 20:30:00-03:00')
+    def test_RED_V1_diurno_acima_do_teto_grava_nova_entrada_nos_dois_kernels(self):
+        agora = timezone.now()
+        dia = timezone.localdate(agora)
+        tipo = TipoEscala.objects.create(codigo='L030-V1', descricao='Diurno sem pausa marcada', tipo_ciclo='5x2',
+                                        tipo_base=TipoEscala.TIPO_BASE_COMERCIAL, minutos_jornada=480,
+                                        hora_inicio=datetime.time(8), hora_fim=datetime.time(17))
+        for kernel in ('api.urls_core', 'api.urls'):
+            with self.subTest(kernel=kernel):
+                colab = self._colab('ativo')
+                ec = EscalaColaborador.objects.create(colaborador=colab, posto=self.posto, tipo_escala=tipo,
+                                                      ativa=True, data_inicio=dia)
+                CelulaDia.objects.update_or_create(
+                    colaborador=colab, data=dia,
+                    defaults={'trabalha': True, 'escala_geradora': ec, 'ata': None,
+                              'dna': {'dna_versao': 1, 'marcos': {'hi': '08:00', 'hf': '17:00'}}})
+                Batida.objects.bulk_create([
+                    Batida(colaborador=colab, tipo=papel, sequencia=seq,
+                           timestamp=timezone.make_aware(datetime.datetime.combine(dia, hora)))
+                    for papel, hora, seq in (('E', datetime.time(4), 1), ('S', datetime.time(17, 1), 2))
+                ])
+                presenca = turno_aberto_de(colab, agora) is not None
+                sugestao = proximo_tipo_de(colab, agora)
+                _, resposta, porta = self._postar_colab(kernel, colab, {})
+                self.assertEqual(resposta.status_code, 200, resposta.data)
+                porta.assert_called_once()
+                self.assertEqual(Batida.objects.filter(colaborador=colab).count(), 3)
+                batida = Batida.objects.get(colaborador=colab, pk=resposta.data['id'])
+                self.assertEqual(batida.timestamp, agora)
+                self.assertEqual((presenca, sugestao, batida.tipo, batida.sequencia), (False, 'E', 'E', 1))
+
     def test_MORDE_sem_coordenadas_ativo_e_afastado_gravam_nos_dois_kernels(self):
         for kernel in ('api.urls_core', 'api.urls'):
             for situacao in ('ativo', 'afastado'):
diff --git a/app/ponto/tests/test_colabs_em_turno_stored.py b/app/ponto/tests/test_colabs_em_turno_stored.py
index a697a7384..7276ae539 100644
--- a/app/ponto/tests/test_colabs_em_turno_stored.py
+++ b/app/ponto/tests/test_colabs_em_turno_stored.py
@@ -9,6 +9,7 @@ from django.test.utils import CaptureQueriesContext
 from django.contrib.auth.models import User
 from django.db import connection
 from django.utils import timezone
+from freezegun import freeze_time
 from colaboradores.models import Empresa, Praca, Posto, Colaborador
 from escala import alimentacao
 from escala.models import CelulaDia, TipoEscala, EscalaColaborador
@@ -28,13 +29,13 @@ class ColabsEmTurnoTest(TestCase):
             hora_inicio=datetime.time(19, 0), hora_fim=datetime.time(7, 0),
             minutos_jornada=720)
 
-    def _colab(self, ancora, cpf="[cpf]"):
+    def _colab(self, ancora, cpf="[cpf]", tipo=None):
         u = User.objects.create_user(username=cpf, password="x")
         c = Colaborador.objects.create(
             cpf=cpf, nome="Colab E6", empresa=self.empresa, posto=self.posto,
             usuario=u, onboarding_completo=True, situacao="ativo")
         EscalaColaborador.objects.create(
-            colaborador=c, posto=self.posto, tipo_escala=self.esc_not,
+            colaborador=c, posto=self.posto, tipo_escala=tipo or self.esc_not,
             data_inicio=ancora - datetime.timedelta(days=30),
             data_ancora_colaborador=ancora, ativa=True)
         return c
@@ -58,6 +59,42 @@ class ColabsEmTurnoTest(TestCase):
         self.assertEqual({cid for cid, turno in um.items() if turno}, {c.pk})
         self.assertEqual({cid for cid, turno in lote.items() if turno}, {c.pk, outro.pk})
 
+    @freeze_time('2026-10-30 21:00:00-03:00')
+    def test_RED_V1_V4_lote_com_candidato_a_fecho_custo_constante(self):
+        dia = datetime.date(2026, 10, 29)
+        amanha = dia + datetime.timedelta(days=1)
+        for numero, hi, hf, e, dia_s, s, hora_agora in (
+                (1, '08:00', '17:00', '04:00', dia, '17:01', '20:30'),
+                (2, '21:30', '05:42', '17:30', amanha, '06:30', '06:31')):
+            with self.subTest(hi=hi, hf=hf):
+                tipo = TipoEscala.objects.create(
+                    codigo=f'E6-VIVO-{numero}', descricao=f'Vivo {hi}-{hf}', tipo_ciclo='12x36',
+                    hora_inicio=datetime.time.fromisoformat(hi), hora_fim=datetime.time.fromisoformat(hf))
+                colabs = [self._colab(dia, cpf=f'000000108{numero}{i}', tipo=tipo) for i in range(2)]
+                agora = timezone.make_aware(datetime.datetime.combine(dia_s, datetime.time.fromisoformat(hora_agora)))
+                for colab in colabs:
+                    ec = EscalaColaborador.objects.get(colaborador=colab)
+                    for d in {dia, dia_s}:
+                        CelulaDia.objects.update_or_create(
+                            colaborador=colab, data=d,
+                            defaults={'trabalha': True, 'escala_geradora': ec, 'ata': None,
+                                      'dna': {'dna_versao': 1, 'marcos': {'hi': hi, 'hf': hf}}})
+                    Batida.objects.bulk_create([Batida(colaborador=colab, tipo='E', timestamp=timezone.make_aware(
+                        datetime.datetime.combine(dia, datetime.time.fromisoformat(e))))])
+                with CaptureQueriesContext(connection) as consultas_aberto:
+                    aberto = turnos_abertos_de(colabs[:1], agora)
+                self.assertIsNotNone(aberto[colabs[0].pk])
+
+                Batida.objects.bulk_create([
+                    Batida(colaborador=colab, tipo='S', timestamp=timezone.make_aware(
+                        datetime.datetime.combine(dia_s, datetime.time.fromisoformat(s)))) for colab in colabs])
+                with self.assertNumQueries(len(consultas_aberto)):
+                    um = turnos_abertos_de(colabs[:1], agora)
+                with self.assertNumQueries(len(consultas_aberto)):
+                    lote = turnos_abertos_de(colabs, agora)
+                self.assertEqual(um, {colabs[0].pk: None})
+                self.assertEqual(lote, {colab.pk: None for colab in colabs})
+
     def test_fora_da_margem_some(self):
         hoje = timezone.localdate()
         ontem = hoje - datetime.timedelta(days=1)
diff --git a/app/ponto/tests/test_o142_turno_invariante_na_janela.py b/app/ponto/tests/test_o142_turno_invariante_na_janela.py
index 3e8f038a7..c1375dad7 100644
--- a/app/ponto/tests/test_o142_turno_invariante_na_janela.py
+++ b/app/ponto/tests/test_o142_turno_invariante_na_janela.py
@@ -658,8 +658,10 @@ class O142TurnoInvarianteNaJanelaTest(TestCase):
                     (-2, 'E', '23:00'), (0, 'S', hora)])
                 ampla = self._consulta_virada(colab, d, (e, s))
                 if minutos == 1560:
-                    self._confere_fecho(ampla, d - 2 * um, e, s, minutos)
-                    self._confere_aviso(ampla, d - 2 * um, e, s, minutos, 'fechado_com_aviso')
+                    # F5: a saída em D+2 ultrapassa a carga financeira diária.
+                    # A autorização nova de aviso se restringe a essa carga.
+                    self._confere_aberto_orfa(ampla, d - 2 * um, d - um, e, s)
+                    self._confere_aviso(ampla, d - 2 * um, e, s, minutos, 'separado')
                 else:
                     self._confere_aberto_orfa(ampla, d - 2 * um, d - um, e, s)
                     self.assertEqual(pares_separados_pelo_teto(ampla), [])
@@ -670,6 +672,42 @@ class O142TurnoInvarianteNaJanelaTest(TestCase):
         self._confere_fecho(ampla, d - 2 * um, e, s, 1620)
         self.assertEqual(pares_separados_pelo_teto(ampla), [])
 
+    @freeze_time('2026-11-25 12:00:00-03:00')
+    def test_RED_F1_F2_aviso_respeita_carga_financeira_do_dia(self):
+        from ponto.janelas import periodo_apuracao
+        from ponto.services.espelho import autoridade_do_periodo, espelho_do_colab
+        from ponto.services.fechamento import recalcular_fechamento_mes
+
+        um = datetime.timedelta(days=1)
+        comp10 = periodo_apuracao(10, 2026, 21)
+        comp11 = periodo_apuracao(11, 2026, 21)
+        for numero, dia, competencias in (
+                (31, comp10[1], ((10, comp10), (11, comp11))),
+                (32, datetime.date(2026, 10, 13), ((10, comp10),))):
+            with self.subTest(dia=dia):
+                colab, (e, s) = self._virada(dia + 2 * um, numero, '21:30', '05:42', [
+                    (-2, 'E', '23:00'), (0, 'S', '01:00')])
+                ampla = turnos_do_colab(colab, datetime.date(2026, 10, 1), datetime.date(2026, 10, 31))
+                self._confere_aberto_orfa(ampla, dia, dia + um, e, s)
+                self._confere_aviso(ampla, dia, e, s, 1560, 'separado')
+                self.assertCountEqual([b.pk for t in ampla for b in t.batidas], [e.pk, s.pk])
+                for ini, fim in ((dia, dia), (dia + um, dia + um), comp10, comp11):
+                    recorte = [t for t in ampla if ini <= t.data_turno <= fim]
+                    self.assertEqual(self._foto(turnos_do_colab(colab, ini, fim)), self._foto(recorte))
+                self._confere_financeiro(colab, dia, dia, e, s, fechado=False)
+                for mes, (ini, fim) in competencias:
+                    with self.subTest(competencia=mes):
+                        autoridade = autoridade_do_periodo(colab, ini, fim)
+                        espelho = espelho_do_colab(colab, fim, ini, fim, agora=timezone.now(), periodo_exato=True)
+                        esperado = [(e.timestamp, None)] if mes == 10 else []
+                        for resultado in (autoridade.resultado, espelho['resultado']):
+                            self.assertEqual([(p.entrada, p.saida)
+                                              for p in (*resultado.periodos, *resultado.periodos_ft)], esperado)
+                        mensal = recalcular_fechamento_mes(
+                            mes, 2026, colaborador_ids=[colab.pk], somente_leitura=True,
+                            retornar_objeto=True, propagar_falha=True, agora=timezone.now())[colab.pk]
+                        self.assertEqual(mensal.horas_trabalhadas, 0)
+
     def test_controle_fecho_anterior_preservado_na_virada(self):
         d = datetime.date(2026, 9, 15)
         um = datetime.timedelta(days=1)
diff --git a/app/ponto/tests/test_teto_vira_aviso.py b/app/ponto/tests/test_teto_vira_aviso.py
index 12f7ae203..86c844f7a 100644
--- a/app/ponto/tests/test_teto_vira_aviso.py
+++ b/app/ponto/tests/test_teto_vira_aviso.py
@@ -128,6 +128,24 @@ class TetoViraAvisoFechoTest(SimpleTestCase):
                          [(entrada, saida, False)])
         self.assertEqual(pares_separados_pelo_teto(ts), [])
 
+    def test_RED_F3_F4_aviso_ate_o_instante_limite_da_carga(self):
+        # F3: 26 h ainda cabem em D+1. F4: a data civil é a mesma nas duas
+        # pontas de prova, mas um microssegundo já excede a carga financeira.
+        for e, s, vao, situacao in (
+                ('21:30', '23:30', 1560, FECHADO),
+                ('22:00', '23:59:59', 1559, FECHADO),
+                ('22:00', '23:59:59.000001', 1559, SEPARADO)):
+            with self.subTest(saida=s):
+                entrada, saida = _batidas((D, e, 'E'), (D + UM_DIA, s, 'S'))
+                ts = parear_turnos([entrada, saida], marcos_por_dia={D: NOITE})
+                esperado = ([(D, entrada, saida, False)] if situacao == FECHADO else
+                            [(D, entrada, None, True), (D + UM_DIA, None, saida, False)])
+                self.assertEqual(_forma(ts), esperado)
+                self.assertCountEqual([b.pk for t in ts for b in t.batidas], [entrada.pk, saida.pk])
+                item, = pares_separados_pelo_teto(ts)
+                self.assertEqual((item['data_turno'], item['situacao'], item['vao_min'], item['teto_min']),
+                                 (D, situacao, vao, 732))
+
     def test_borda_do_teto_civil_fecha_no_proprio_dia(self):
         # 360 min == teto civil. A véspera tem teto de 330 min e
         # envelope até 04:30, portanto O68b não recuperaria a separação.
@@ -651,6 +669,100 @@ class TetoViraAvisoPortasTest(TestCase):
             self.assertFalse([p for p in (*resultado.periodos, *resultado.periodos_ft)
                               if p.entrada == e.timestamp and p.saida == s.timestamp])
 
+    def _vivo_com_julgamento(self, colab, agora):
+        from ponto.turnos import turno_aberto_de, turno_aberto_vivo
+
+        # As duas autoridades rodam de verdade. O argumento da expiração
+        # permite conferir t

[truncado em 20000 de 40990 caracteres]

## 19/12 09:10 · sessao cc07312fc665 · REGISTRO-LIMPO · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e verificacao opus | onde: bin/gerar_backlog.py:69

## Cura entregue

- `bin/gerar_backlog.py:75–88` — reconhecimento dos marcadores pela linha inteira.
- `bin/gerar_backlog.py:90–138` — delimitação das tabelas anteriores pelos cabeçalhos, saldos, famílias e IDs dos sítios.
- `bin/gerar_backlog.py:192–204` — substituição atômica exclusiva do trecho técnico, com preservação integral do prefixo e da cauda. Fronteira inconclusiva provoca recusa.
- `bin/tests/test_prompt_virou_item.sh:133–259` — cinco casos RED e execução dos mutantes em fixtures temporárias. Casos preexistentes preservados nas linhas 15–47.

## RED contra c9cb5068

`bin/tests/test_prompt_virou_item.sh:133–212`

```text
prompts_prometidos_sem_item=0 (esperado 0; dono=Code)
test_cauda ... FAIL
test_duas_geracoes ... FAIL
test_fronteira_ambigua ... FAIL (4 subcasos)
test_marcadores_em_celula ... FAIL
test_saldo_alterado ... FAIL

Ran 5 tests in 0.012s
FAILED (failures=8)
rc RED: 1
```

Motivos observados:

| Caso | RED | Onde |
|---|---|---|
| Cauda | Perda de obra, prosa ou formato antigo | `bin/tests/test_prompt_virou_item.sh:137` |
| Duas gerações | Perda de linhas manuais | `bin/tests/test_prompt_virou_item.sh:165` |
| Fronteira ambígua | `SystemExit not raised` | `bin/tests/test_prompt_virou_item.sh:177` |
| Marcadores citados | Janela estrutural recortada | `bin/tests/test_prompt_virou_item.sh:154` |
| Saldo alterado | Documento esperado difere do publicado | `bin/tests/test_prompt_virou_item.sh:207` |

## Verde com a cura [nao verificado]

`bin/tests/test_prompt_virou_item.sh:214–259`

```text
prompts_prometidos_sem_item=0 (esperado 0; dono=Code)
test_cauda ... ok
test_duas_geracoes ... ok
test_fronteira_ambigua ... ok
test_marcadores_em_celula ... ok
test_saldo_alterado ... ok

Ran 5 tests in 0.007s

OK
mutante sem-cauda: morto por test_cauda
mutante sem-cauda: morto por test_duas_geracoes
mutante primeiro-marcador-substring: morto por test_marcadores_em_celula
mutante so-linhas-de-obra: morto por test_cauda
mutante ignora-tabela-extra: morto por test_fronteira_ambigua
mutante saldo-antigo: morto por test_saldo_alterado
test_prompt_virou_item: OK -- toda ordem citada tem item
```

**RC 0.**

## Prova adicional sobre fixture do BACKLOG da base

`app/docs/BACKLOG.md:2970–3296`, `bin/gerar_backlog.py:192–204`

```text
fronteira encontrada: 2970..3296; esperada: 2970..3296
prefixo=2969 linhas; cauda=166 linhas; saldo=242
portoes={'livre': 202, 'smoke': 36, 'dinheiro-ate-export': 4}
marcador/veredito anterior e posterior: ('ok', 'ORDEM-VIVA-1712-1320')
segunda geracao identica em bytes
```

- Zero linhas manuais perdidas ou duplicadas na fixture. `bin/gerar_backlog.py:198–201`
- Saldo técnico atualizado de 278 para 242. `app/docs/BACKLOG.md:2978`, `bin/gerar_backlog.py:151–179`
- Criação inicial, saldo zero e retorno a um sítio também exercitados com cauda intacta. `bin/gerar_backlog.py:180–204`

## Mutantes obrigatórios

Cada diff abaixo passou individualmente por `git apply --check` com RC 0. A execução dos mutantes consta em `bin/tests/test_prompt_virou_item.sh:222–259`.

### 1. Eliminar a reposição da cauda

Mortos por `test_cauda` e `test_duas_geracoes`. `bin/tests/test_prompt_virou_item.sh:133–139`, `:158–165`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -198,7 +198,7 @@
         prefixo = ''.join(velhas[:inicio])
         cauda = ''.join(velhas[fim:])
         trecho = '\n'.join(linhas[inicio_tecnico:]) + '\n'
-        novo = prefixo + trecho + cauda
+        novo = prefixo + trecho
     with open(destino + '.novo', 'w', encoding='utf-8', newline='') as fh:
         fh.write(novo)
     os.replace(destino + '.novo', destino)   # arquivo novo + os.replace
```

### 2. Reconhecer o primeiro marcador por substring

Morto por `test_marcadores_em_celula`, que recebe recusa indevida de uma fixture válida. `bin/tests/test_prompt_virou_item.sh:140–156`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -73,7 +73,7 @@
     Cada familia declara quantas linhas tem, com ids numerados pelo gerador.
     """
     def posicoes(marca):
-        return [i for i, linha in enumerate(linhas) if linha == marca]
+        return [i for i, linha in enumerate(linhas) if marca in linha][:1]
 
     inicios = posicoes('<!-- OBRAS:INICIO -->')
     fins = posicoes('<!-- OBRAS:FIM -->')
```

### 3. Repor somente linhas reconhecidas como obras

Morto por `test_cauda`, pela perda da prosa. `bin/tests/test_prompt_virou_item.sh:133–139`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -198,7 +198,7 @@
         prefixo = ''.join(velhas[:inicio])
         cauda = ''.join(velhas[fim:])
         trecho = '\n'.join(linhas[inicio_tecnico:]) + '\n'
-        novo = prefixo + trecho + cauda
+        novo = prefixo + trecho + ''.join(l for l in cauda.splitlines(keepends=True) if re.match(r'^\| [A-Z0-9][A-Za-z0-9 ()._-]* \|', l))
     with open(destino + '.novo', 'w', encoding='utf-8', newline='') as fh:
         fh.write(novo)
     os.replace(destino + '.novo', destino)   # arquivo novo + os.replace
```

## Dois mutantes complementares

Incluídos para provar especificamente as regras de recusa e atualização do saldo. `bin/tests/test_prompt_virou_item.sh:234–240`.

**Retirar a guarda contra tabela extra.** Morto por `test_fronteira_ambigua`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -133,8 +133,6 @@
     if observado != declarado:
         return None
     # Outro cabecalho ou sitio tecnico apos o saldo declarado torna o fim duvidoso.
-    if any(l == CABECALHO_SITIOS or sitio.fullmatch(l) for l in linhas[fim:]):
-        return None
     return inicio, fim
 
 
```

**Manter o saldo técnico anterior.** Morto por `test_saldo_alterado`.

```diff
--- a/bin/gerar_backlog.py
+++ b/bin/gerar_backlog.py
@@ -197,7 +197,7 @@
         inicio, fim = fronteira
         prefixo = ''.join(velhas[:inicio])
         cauda = ''.join(velhas[fim:])
-        trecho = '\n'.join(linhas[inicio_tecnico:]) + '\n'
+        trecho = ''.join(velhas[inicio:fim])
         novo = prefixo + trecho + cauda
     with open(destino + '.novo', 'w', encoding='utf-8', newline='') as fh:
         fh.write(novo)
```

## Entrega

Diff restrito aos dois arquivos autorizados. `git diff --check` e `bash -n` passaram. HEAD permanece em `c9cb5068b1b59cdfe5e8c4dbe3c646aaf85d3dd8`.

Suite integral, BACKLOG vivo e certificações pelo Code e opus: [nao verificado]. [nao verificado]

## 19/12 09:03 · sessao 9be358d2291d · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: achado 1 | proximo: encaminhar herança ao dono e isolar SUPRIME nos testes | onde: app/ponto/motor_calculo_v2.py:3068

**1. Origem da hora a mais**

O motor 12x36 calcula:

- Duração bruta: 13h − 7h = 360 minutos.
- Pausa batida: 60 minutos.
- Condição para descontar a pausa: `_liq > 360`.
- Como 360 > 360 é falso, o motor conserva os 360 minutos.

A subtração da pausa e o cálculo da indenização estão dentro dessa condição. A pausa supera o piso de 15 minutos. (`app/ponto/motor_calculo_v2.py:3057-3093`, `app/ponto/turnos.py:482,525-529`)

O fechamento recebe 360 ÷ 60 = 6 h. O DiaPago recebe os minutos do mesmo resultado do motor. O arredondamento conserva o número. (`app/ponto/services/fechamento.py:1245-1251,1452-1455`, `app/ponto/services/dia_pago.py:197-210`)

O cartão lê essas 6 h da lavratura e calcula saldo = 6 − 0 = +6 h. (`app/relatorios/cartao_pela_celula.py:161-168,395-397`)

**2. Quanto vale o dia pela regra**

**5 h.** A conta legal é 240 + 60 = 300 minutos trabalhados, com pausa integralmente gozada e indenização zero. O art. 71 §2 exclui a pausa da duração do trabalho. (`app/ponto/tests/test_o280_bateria_da_lei.py:2055-2069`, `app/docs/LEIS.md:79-82`)

As grandezas têm finalidades distintas:

| Grandeza | Valor | Fonte |
|---|---:|---|
| Previsto na ata | 660 min | `app/ponto/tests/test_abono_le_catalogo.py:224` |
| Realizado factual na ata | 300 min | `app/ponto/turnos.py:690-754` |
| Previsto exigível após SUPRIME | 0 min | `app/ponto/services/dia_pago.py:430-439` |
| Realizado para cumprimento do previsto | 0 min | `app/ponto/services/dia_pago.py:432-443` |
| Horas trabalhadas devidas | 5 h | `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2069` |
| Horas trabalhadas publicadas | 6 h | `x_1_diagnostico.txt:2` | [nao verificado]

**3. Comparação com a main**

Pelo diff de produto fornecido, a conta monetária foi preservada. A obra alterou os mapas de previsto, realizado e abono. (`app/ponto/services/dia_pago.py:430-444`, `app/ponto/services/fechamento.py:1323-1326,1345-1348`)

A herança já está documentada no teste F7c, marcado como `expectedFailure`. Ele registra o mesmo defeito do ramo 12x36, com 330 minutos brutos, pausa de 60 minutos, 270 devidos e 330 devolvidos pelo motor. (`app/ponto/tests/test_o280_bateria_da_lei.py:2087-2110`)

A comparação direta com a ref main e sua execução estão [nao verificado], pois a cópia veio sem `.git`.

**4. Veredito: HERANÇA**

Dono da fila **ESTRUTURA — INTERVALO-PRE-ASSINALADO-CONTRATO**. O contrato dessa obra contempla expressamente F7c e a trava de 360 minutos. (`app/docs/BACKLOG.md:2903`, `app/docs/RELATO.md:10394`)

Texto para a fila:

> F7c, fronteira de 360 minutos brutos: pausa gozada de 60 minutos, trabalho devido de 300 minutos, trabalho publicado de 360 minutos e indenização zero. [nao verificado]

**Cura única proposta para esta volta:** isolar SUPRIME com um par de 4 h, fora da janela de pausa cadastrada.

Nos dois testes (`app/ponto/tests/test_abono_le_catalogo.py:220`, `app/relatorios/tests/test_lavratura_parcial.py:143`), substituir a chamada por:

```python
# 15h-19h = 240 min trabalhados, sem intervalo obrigatorio.
self._bater(DIA, ((15, 0, 'E'), (19, 0, 'S')))
```

Ajustar os esperados:

| Arquivo | Linha | Novo esperado |
|---|---:|---|
| `test_abono_le_catalogo.py` | 224 | `(660, 240)` |
| `test_abono_le_catalogo.py` | 229 | `4` |
| `test_abono_le_catalogo.py` | 233 | `(0, 0, 0, 4)` |
| `test_lavratura_parcial.py` | 148 | `('suprime', 660, 240)` |
| `test_lavratura_parcial.py` | 151 | `(0, 4)` |
| `test_lavratura_parcial.py` | 160 | `(0, 4, 4)` |

A geometria proposta fecha um par de 240 minutos sem sobreposição com o intervalo declarado. (`app/ponto/turnos.py:608-619,743-753,1409-1429,1499-1504`) Execução da variante [nao verificado].

**perguntas de lei: 0**

- CLT 71 §2 e L-032 resolvem o desconto da pausa gozada. (`app/ponto/tests/test_o280_bateria_da_lei.py:2055-2069`, `app/docs/LEIS.md:82`)
- L-031 resolve a indenização da pausa. (`app/docs/LEIS.md:79-80`)
- L-092 e L-094 disciplinam competência exportada e impacto monetário. (`app/docs/LEIS.md:127,114`)
- L-110 determina o gabarito pela regra aplicada ao cadastro e às batidas. (`app/docs/LEIS.md:138`)

## 19/12 09:03 · sessao 3566f8b4fc01 · - · - · origem=Ronald (tmux)

**HERANÇA da main, dono ESTRUTURA.** O teste F7c já documenta e mantém como `expectedFailure` o mesmo defeito do 12x36 curto, cujo motor computa a pausa gozada dentro das horas trabalhadas. [app/ponto/tests/test_o280_bateria_da_lei.py:2087] [nao verificado]

O caso pertence à obra INTERVALO-PRE-ASSINALADO-CONTRATO, que recebeu expressamente F7c e a trava dos 360 minutos. [app/docs/BACKLOG.md:2903] [app/docs/RELATO.md:10394]

A cura mínima dos dois testes de SUPRIME é usar `((15, 0, 'E'), (19, 0, 'S'))`, esperar 240 minutos realizados na ata, quatro horas trabalhadas e saldo positivo de quatro horas. Preserva o teste da ausência sem envolver o defeito da pausa. [app/ponto/tests/test_abono_le_catalogo.py:217] [app/relatorios/tests/test_lavratura_parcial.py:140] [nao verificado]

A comparação executada contra a main está [nao verificado], pois a cópia carece dos metadados Git. O diff fornecido e o teste F7c sustentam a origem herdada. [nao verificado]

## 19/12 09:03 · sessao 30adf1fed74c · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado 1 | proximo: corrigir a montagem do R13 pelo emissor real | onde: app/ponto/tests/test_envio_justificativa_unico.py:392

**Veredito: CENÁRIO DO TESTE.** A cobrança sintética foi criada sem o fio de perguntas que acompanha a emissão real. O terceiro chamado identificado é o pai da disputa que conduz esse questionário. (`app/ponto/tests/test_envio_justificativa_unico.py:54`, `app/ponto/management/commands/detectar_ausencias.py:803-818`).

### 1. Cadeia de nascimento

| Sítio | Ato |
|---|---|
| `app/ponto/views.py:1639-1642` | Envia a PK da entrada e a saída informada ao serviço. |
| `app/ponto/services/justificativa.py:63-90` | Identifica o turno aberto e elege a cobrança viva. |
| `app/ponto/services/justificativa.py:127-163` | Reutiliza a justificativa pendente, preserva a origem terminal e executa `j.save(update_fields=campos)`. |
| `app/ponto/signals.py:197-204` | O `post_save` da justificativa chama `_julgar_dias`, mesmo estando pendente. |
| `app/ponto/signals.py:97-114` | Chama `cartorio.julgar_celula`. |
| `app/ponto/services/cartorio.py:1155-1173` | A célula julgada aciona `perguntar_pela_celula`. |
| `app/chamados/services/fabrica_da_celula.py:52-74,139-157` | Identifica o marco vencido e apagado que ainda precisa de pergunta. |
| `app/chamados/services/fabrica_da_celula.py:174,209-222` | Chama `criar_ou_atualizar_disputa` com `{'orfao_14h': {'data': DIA}}`. |
| `app/chamados/services/disputa_emissao.py:742-753,580-582,622-637` | Na ausência de disputa aberta, `ChamadoColaborador.abrir` cria o pai `disputa_supervisao`, sem passar célula. |

**Ressalva sobre o instante do nascimento.** O R13 já chama `julgar_celula` antes do POST. A checagem anterior ao envio conta exclusivamente chamados vivos com célula vinculada. O pai sem célula escapa dessa checagem, e o relógio congelado torna iguais os carimbos de criação. (`app/ponto/tests/test_envio_justificativa_unico.py:30-37,393-399`). Se o terceiro nasceu na montagem ou durante o POST, [nao verificado].

### 2. Comparação com a main

Comparação pelos trechos anteriores fornecidos em `x_2`.

| Ramo | Main | Obra |
|---|---|---|
| Web com entrada | Salva a entrada e a saída na pendente, preservando sua origem não nula. Cartório ativo. | Mesmo comportamento relevante ao nascimento. |
| App | Reutiliza a pendente, preserva origem e salva sem entrada ou saída. | Mesmo comportamento neste cenário. |
| Web sem entrada | Recusa a origem divergente, inclusive terminal. O formato `dia:...` também era desconhecido. | Aceita a origem terminal e salva a pendente. |

Fontes: `app/ponto/views.py:1625-1741` (main, x_2), `app/api/views.py:1935-1996` (main, x_2), `app/ponto/services/justificativa.py:63-103,127-163` (obra).

No R13, somente o ramo com entrada prepara escala e batida. Os demais entram no julgamento sem adesão. O silêncio explícito do cartório se aplica quando há saída informada sem PK de entrada. (`app/ponto/tests/test_envio_justificativa_unico.py:358-366`, `app/ponto/services/cartorio.py:1426-1434`, `app/ponto/services/justificativa.py:63-68`).

A alteração do C2 trata a emissão de `batida_ausente`. A criação do pai da disputa ocorre antes de eventual reate pelo C2. (`app/chamados/reconciliador.py:1038,1156-1210`, `app/chamados/services/disputa_emissao.py:622-637,483-515`).

### 3. Predicado que dispensa a disputa

A fábrica calcula os motivos já representados por uma pergunta e retorna:

```python
return [m for m in pela_ata if m not in ja]
```

`app/chamados/services/fabrica_da_celula.py:145-157`.

O predicado `PerguntaDisputa.q_dos_fatos` exige identidade de colaborador, motivo, data e instância do marco, excluindo conversas e as vias `duplicata` e `motivo_retratado`. (`app/chamados/models.py:2992,3394-3403`).

Portanto, uma cobrança viva acompanhada da pergunta canônica `orfao_14h` dispensa nova emissão desse motivo. A existência isolada de um `batida_ausente` não satisfaz esse predicado.

O emissor real tenta estabelecer esse fio ao abrir a cobrança. O julgamento completa a pergunta após lavrar a ata. O `bulk_create` usado pelo R13 pula a primeira dessas etapas. (`app/ponto/management/commands/detectar_ausencias.py:803-818`, `app/ponto/services/cartorio.py:1155-1173`, `app/ponto/tests/test_envio_justificativa_unico.py:49-60`).

A ocorrência em produção, inclusive sua frequência, está **[nao verificado]**.

### 4. Cura única

Montar a cobrança pelo cartório real no ramo com entrada e exigir a identidade exata de todos os chamados antes e depois do envio. O pai preexistente tem fundamento no emissor (`app/chamados/services/disputa_emissao.py:1253-1281,1314-1342`).

Em `app/ponto/tests/test_envio_justificativa_unico.py:384`, acrescentar a importação local:

```python
from chamados.models import PerguntaDisputa
```

Substituir as linhas 392-395 por:

```python
esperados = {origem['id']}
if com_entrada:
    julgar_celula(self.colab, DIA)
    chamado = ChamadoColaborador.objects.get(
        colaborador=self.colab,
        modulo_origem='batida_ausente',
        celula__data=DIA,
        status_local__in=VIVOS,
    )
    p = PerguntaDisputa.do_fato(
        self.colab.pk, 'orfao_14h', DIA,
    ).get(chamado_destino=chamado)
    self.assertIsNone(p.materializada_em)
    self.assertIsNone(p.disputa.fechada_em)
    self.assertIn(p.disputa.chamado.modulo_origem, (
        'disputa_supervisao', 'disputa_supervisao_manual',
    ))
    esperados.add(p.disputa.chamado_id)
else:
    chamado = self.cobranca(
        contexto_json={'data_turno': DIA.isoformat()},
    )
esperados.add(chamado.pk)
self.assertCountEqual(
    ChamadoColaborador.objects.filter(
        colaborador=self.colab,
    ).values_list('pk', flat=True),
    esperados,
)
```

No helper da linha 368, acrescentar `esperados=None` após `descricao`. Substituir a asserção da linha 382 por:

```python
js, chamados = self.estado()
if esperados is None:
    esperados = {origem['id'], chamado.pk}
self.assertEqual(len(js), 1)
self.assertCountEqual([c['id'] for c in chamados], esperados)
```

Na chamada ao helper, linha 400, acrescentar `esperados=esperados`.

Isso exige os dois chamados nos ramos sem entrada e, no ramo real, os dois chamados mais o pai **comprovadamente existente antes do POST**. Qualquer nascimento adicional reprova o teste. A execução da proposta permanece [nao verificado]. [nao verificado]

### 5. Consulta de produção

Inaplicável à classificação de cenário do teste. A ocorrência histórica em produção permanece [nao verificado]. [nao verificado]

**perguntas de lei: 0**

O contrato MSG-0 define a gravação única e a ligação à cobrança (`app/docs/PROMPTS.md:2105`). O C8 elege a cobrança sobrevivente (`app/docs/CORTES.md:528`) e a regra do fio estabelece a relação entre cobrança e pergunta (`app/docs/CORTES.md:440`). O emissor e o predicado de identidade já resolvem o caso.

## 19/12 09:02 · sessao 85be11038ac7 · - · - · origem=Ronald (tmux)

O motor 12x36 conserva 360 minutos porque a condição `_liq > 360` é falsa para 07–13. O desconto de 60 minutos e a indenização ficam dentro dessa condição (`app/ponto/motor_calculo_v2.py:3057-3093`). A pausa supera o piso de 15 minutos (`app/ponto/turnos.py:482,525-529`). A soma mensal apenas converte minutos em horas (`app/ponto/motor_calculo_v2.py:316-317`).

Para isolar SUPRIME preservando as expectativas de 300 minutos e 5 horas, proponho em ambos os testes: [nao verificado]

```python
self._bater(DIA, ((14, 0, 'E'), (19, 0, 'S')))
```

As batidas estão fora do raio de absorção dos marcos de intervalo, fecham um período de 300 minutos e não sobrepõem a janela declarada de pausa. (`app/ponto/turnos.py:1366-1375,1499-1504,608-619,743-753`). Execução dos testes [nao verificado].

## 19/12 09:02 · sessao 99c89d746627 · - · - · origem=Ronald (tmux)

**CENÁRIO DO TESTE.** A montagem por `bulk_create` pula o emissor que cria o fio da cobrança. `app/ponto/tests/test_envio_justificativa_unico.py:49-60`, `app/ponto/management/commands/detectar_ausencias.py:803-818`.

A fábrica dispensa nova emissão quando já existe pergunta do mesmo colaborador, motivo, dia e instância do marco, excluídas as vias `duplicata` e `motivo_retratado`. A existência isolada de `batida_ausente` não satisfaz esse predicado. `app/chamados/services/fabrica_da_celula.py:139-157`, `app/chamados/models.py:2992`, `app/chamados/models.py:3394-3403`.

O emissor real pode criar o chamado-pai `disputa_supervisao_manual` durante o repasse ou `disputa_supervisao` pela fábrica. Ambos integram o fio necessário à pergunta. `app/chamados/services/disputa_emissao.py:622-646`, `app/chamados/services/disputa_emissao.py:1253-1281`.

A cura em `app/ponto/tests/test_envio_justificativa_unico.py:392-395` é substituir a cobrança sintética do ramo com entrada pela cobrança emitida por `julgar_celula`, verificar a pergunta `PerguntaDisputa.do_fato(self.colab.pk, 'orfao_14h', DIA)` com destino nessa cobrança e comprovar os três IDs **antes e depois** do POST. Nos outros ramos, preservar os dois IDs. A asserção compartilhada em `:382` deve receber a quantidade exata dos IDs previamente comprovados. `app/ponto/services/cartorio.py:2159-2177`, `app/ponto/services/cartorio.py:1155-1174`, `app/chamados/models.py:3345-3376`.

O anexo x1 não determina se o pai nasceu antes ou durante o POST. A asserção pré-envio filtra chamados com célula, excluindo o pai sem célula, e o relógio é congelado. `app/ponto/tests/test_envio_justificativa_unico.py:30-37`, `app/ponto/tests/test_envio_justificativa_unico.py:396-399`. Incidência em produção [nao verificado].

`perguntas de lei: 0`

## 19/12 09:02 · sessao 89aef6644fd1 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os REDs e medir A/B na VM | onde: bin/tests/test_censo_antes_da_vaga.sh:700

## Cura entregue

| Decisão | Mudança | Local |
|---|---|---|
| D1 | `_base_aval` apaga `chamadas.log` junto dos recibos antigos, antes de recriar os três recibos-base. | `bin/tests/test_censo_antes_da_vaga.sh:700-704` |
| D2 | `casos_linha` cria um HOME próprio, com históricos Claude e Codex vazios. O protocolo do forno transporta o HOME até o processo filho. | `bin/tests/test_censo_antes_da_vaga.sh:443-451`, `:464`, `:497`, `:538`, `:1898-1906`, `:1942`, `:1966` |
| D3 | `_foto` e `_ficha` calculam o prefixo relativo uma vez por diretório. Conservam os caminhos e atributos examinados. | `bin/tests/test_censo_antes_da_vaga.sh:241-249`, `:292-301` |

## Preservação da prova

- **Recibos.** A sequência de PID/hash continua crescente e o log acumula chamadas entre as reconstruções da base. As negativas por ausência, troca ou desvio da prova continuam com suas fixtures e asserções originais. `bin/tests/test_censo_antes_da_vaga.sh:658-704`, `:1036-1094`.
- **Medida.** As três chamadas `--linha` conservam as trilhas fabricadas, os números esperados, o CLI e os processos independentes. `bin/tests/test_censo_antes_da_vaga.sh:479`, `:1903-1971`.
- **Cópia julgada.** A restauração continua seguida da conferência independente do molde, incluindo presença, modo e comparação dos arquivos alterados. `bin/tests/test_censo_antes_da_vaga.sh:304-331`.
- **Inventário.** Conferência textual contra a base encontrou 8 origens, 8 controles e 168 declarações de mutantes idênticas, totalizando 184 unidades distintas. Os quatro lotes e o teto de 420 s estão preservados. `bin/tests/test_censo_antes_da_vaga.sh:33-34`, `:148-158`, `:2220-2567`, `bin/suite_impacto_host.sh:25-27`.

## Sondas locais

| Sonda | Resultado | Referência |
|---|---|---|
| `casos_rc`, `casos_pretool`, `casos_linha` | `SO_CASOS falhas=0` | `bin/tests/test_censo_antes_da_vaga.sh:2212-2216` |
| Recibos acumulados e reconstruídos | 10 linhas antes do reset, 6 depois. Retirada da limpeza produziu 16 linhas e falha na sonda. | `bin/tests/test_censo_antes_da_vaga.sh:700-704` |
| Histórico externo fabricado com 123M tokens | As três chamadas produziram 0M na origem e no forno. Retirada do transporte de HOME produziu 123M no forno. | `bin/tests/test_censo_antes_da_vaga.sh:497-500`, `:1906`, `:1942`, `:1966` |
| Fotografia e ficha | Iguais à base em árvore com arquivos aninhados, ocultos e links. | `bin/tests/test_censo_antes_da_vaga.sh:241-249`, `:292-301` |

As sondas foram temporárias. O inventário final apresentou somente a alteração do selo solicitado e a busca por `__pycache__` retornou vazia. `bin/tests/test_censo_antes_da_vaga.sh:237-345`.

## Três mutantes do próprio selo

Os três diffs passaram em `git apply --check` sobre a candidata.

### M1 — Unidade omitida

O trecho real do fechamento do pai, exercitado com recibos fabricados para o inventário mutilado, retornou rc 2 e `FALHA (anti-vacuidade)` com 183 unidades, das quais sete origens. `bin/tests/test_censo_antes_da_vaga.sh:148-158`.

```diff
--- a/bin/tests/test_censo_antes_da_vaga.sh
+++ b/bin/tests/test_censo_antes_da_vaga.sh
@@ -2223,5 +2223,4 @@
 _origem "papel que prova o PAREI censo (o hook e o do main) e a espera por arquivo do aval" casos_papel
 _origem "import (fail-closed antes dos imports)" casos_import
-_origem "medida no ESTADO" casos_linha
 _origem "pertenca a fila 1 (token de id da celula)" casos_pertenca
 _origem "obra pelo caminho (leituras rivais, fila lida uma vez)" casos_caminho
```

### M2 — Cópia contaminada

A execução de `volta` com a contaminação injetada levantou `ValueError: a copia julgada nao voltou ao molde: censo-contaminado sobra`. No executor integral, esse erro derruba o lote. `bin/tests/test_censo_antes_da_vaga.sh:304-309`, `:480-482`, `:549-550`.

```diff
--- a/bin/tests/test_censo_antes_da_vaga.sh
+++ b/bin/tests/test_censo_antes_da_vaga.sh
@@ -329,4 +329,6 @@
             elif c in antes:
                 shutil.copy2(de, em)
+        with open(os.path.join(uso, 'censo-contaminado'), 'w') as fh:
+            fh.write('sobra')
         _confere(molde, uso, antes)
 
```

### M3 — Histórico misturado

A terceira medida recebe também as trilhas fabricadas da segunda. Na rodada isolada pelo forno, o mutante produziu `FALHA (linha-consumo-unico-sem)` e `SO_CASOS falhas=1`. `bin/tests/test_censo_antes_da_vaga.sh:1948-1967`.

```diff
--- a/bin/tests/test_censo_antes_da_vaga.sh
+++ b/bin/tests/test_censo_antes_da_vaga.sh
@@ -1949,5 +1949,5 @@
   #   obra+pid+hash 10 s um do outro -> com 1, sem 1 (a aprovacao casa UM ini). T: aprovado agora, ini 2 min no
   #   FUTURO -> nao conta. U: NEGOU 1 h no futuro -> nao conta. Esperado: sem 1, com 1, aprovacoes 2, negados 0.
-  rm -rf "${A2:?}"; mkdir -p "$A2/app/docs" "$A2/logs/sessao" "$A2/logs/codex"
+  mkdir -p "$A2/app/docs" "$A2/logs/sessao" "$A2/logs/codex"
   cp "$A/app/docs/BACKLOG.md" "$A/app/docs/RELATO.md" "$A2/app/docs/"
   python3 - "$A2" <<'MEDE2'
@@ -1957,10 +1957,10 @@
 s = lambda x: (agora + datetime.timedelta(seconds=x)).strftime('%Y-%m-%d %H:%M:%S')
 H1 = 'abcdef012345'
-open(a + '/logs/sessao/disjuntor.log', 'w').write(
+open(a + '/logs/sessao/disjuntor.log', 'a').write(
     '%s CENSO APROVADO OBRA-S :: via=wrapper pid=900 hash=%s brief=logs/OBRA-S/brief.md\n' % (s(-100), H1) +
     '%s CENSO APROVADO OBRA-T :: via=wrapper pid=901 hash=%s brief=logs/OBRA-T/brief.md\n' % (s(-30), H1) +
     '%s NEGOU DISJUNTOR CENSO: construtor de OBRA-U sem CENSO fechado (x) -- Agent\n' % s(3600))
 c = lambda t, o, pid: '%s\t%s\tconstrutor\t%s\t%s\tini\tq\n' % (t, o, H1, pid)
-open(a + '/logs/codex/chamadas.log', 'w').write(c(s(-50), 'OBRA-S', 900) + c(s(-40), 'OBRA-S', 900) + c(s(120), 'OBRA-T', 901))
+open(a + '/logs/codex/chamadas.log', 'a').write(c(s(-50), 'OBRA-S', 900) + c(s(-40), 'OBRA-S', 900) + c(s(120), 'OBRA-T', 901))
 MEDE2
   L="$(HOOK_STOP_RAIZ="$A2" HOME="$H" CODEX_SESSIONS_DIR="$H/.codex/sessions" _dj_teto 30 "$B/disjuntor.py" --linha 2>/dev/null)"
```

## Portão pendente

- RED temporal de origem registrado no aval, com estouro de 420 s. `app/docs/CORTES.md:727`.
- Tempo integral da candidata e morte efetiva dos 168 mutantes **[nao verificado]**. A certificação segue com o Code e o opus verificador.
- Ressalva da dieta de leitura. A janela `bin/tests/test_censo_antes_da_vaga.sh:560-702` da base teve 143 linhas, acima das aproximadamente 120 solicitadas.

Artefato entregue: [test_censo_antes_da_vaga.sh](/home/ronald/wt-codex-selos-lentos-censo-300-085034/bin/tests/test_censo_antes_da_vaga.sh:700).

## 19/12 09:02 · sessao 0aff77bb097d · - · - · origem=Ronald (tmux)

**Lei decide 5 horas.** A CLT art. 71 §2 exclui a pausa gozada independentemente da duração da jornada. O caso corresponde à herança F7c já documentada para o motor 12x36. (`app/ponto/tests/test_o280_bateria_da_lei.py:2055-2069`, `:2087-2109`)

A jornada da fixture prevê 660 minutos com pausa cadastrada de 60. Pelas batidas, são 240 + 60 = 300 minutos trabalhados, com pausa integralmente gozada e indenização zero. (`app/ponto/tests/test_abono_le_catalogo.py:39-41`, `:220`, `app/docs/LEIS.md:79-82`)

**Veredito HERANÇA.** Dona: INTERVALO-PRE-ASSINALADO-CONTRATO, cujo contrato novo contempla expressamente F7c e a trava de 360 minutos. (`app/docs/BACKLOG.md:2903`, `app/docs/RELATO.md:10394`)

Texto proposto para a fila:

> 12x36, bruto de 360 minutos, pausa gozada de 60: trabalhado devido = 300, indenização = 0. O portão de duração elimina indevidamente o desconto da pausa. Incluir a igualdade de 360 minutos na matriz F7c da INTERVALO-PRE-ASSINALADO-CONTRATO.

L-092 e L-094 disciplinam competência exportada e impacto monetário. L-110 determina que o gabarito derive da regra aplicada às batidas e ao cadastro. (`app/docs/LEIS.md:127`, `:114`, `:138`)

perguntas de lei: 0

## 19/12 09:02 · sessao 56595fc8ce4d · - · - · origem=Ronald (tmux)

**Cenário do teste**, sustentado pelo emissor real: [nao verificado]

- A main gravava a justificativa com entrada e saída através de `j.save()`, exatamente o gatilho presente na obra. No app, gravava somente os dados textuais. O web sem entrada recusava a origem divergente antes do save. Referências da main no anexo x_2, `app/ponto/views.py:1625` e `app/api/views.py:1935`. Na obra, `app/ponto/services/justificativa.py:63-103,127-163`.
- O cartório distingue cobrança viva de pergunta existente. A primeira impede outra emissão de cobrança (`app/ponto/services/cartorio.py:2055-2076`), enquanto a segunda dispensa a fábrica pelo domínio do fato (`app/chamados/services/fabrica_da_celula.py:139-157`, `app/chamados/models.py:3394-3403`).
- O emissor real abre a cobrança com pergunta e disputa para a supervisão (`app/ponto/management/commands/detectar_ausencias.py:705-725,803-818`). A fixture usa `bulk_create` (`app/ponto/tests/test_envio_justificativa_unico.py:49-60`), omitindo esse fluxo.
- O teste verifica antes do envio somente chamados vivos com célula (`app/ponto/tests/test_envio_justificativa_unico.py:393-399`). O chamado-pai sem célula poderia existir desde a lavra anterior ao POST. O instante exato do nascimento é [nao verificado].
- A menor correção é obter a cobrança pela lavra real antes do envio, verificar a pergunta canônica e seu pai, e exigir após o POST a preservação do conjunto exato dos IDs preexistentes. O pai tem fundamento expresso no emissor, preservando a exigência de nenhum nascimento adicional.

Ocorrência em produção [nao verificado]. A consulta solicitada para herança da main é inaplicável ao veredito de cenário.

`perguntas de lei: 0`

O contrato da obra (`app/docs/PROMPTS.md:2105`) e a identidade canônica da pergunta resolvem a questão. Os cortes `app/docs/CORTES.md:657,658,662` tratam encerramento e reabertura de discussão preexistente.

## 19/12 09:01 · sessao 83eba6610eb9 · - · - · origem=Ronald (tmux)

A cadeia observável é `abrir_justificativa` → `enviar_justificativa_colaborador` → `j.save()` → `post_save` de Justificativa → `julgar_celula` → `perguntar_pela_celula` → `perguntar` → `criar_ou_atualizar_disputa` → `_abrir_ou_agregar_disputa`. O último abre precisamente o módulo e contexto do diagnóstico. (app/ponto/views.py:1639, app/ponto/services/justificativa.py:163, app/ponto/signals.py:197, app/ponto/signals.py:114, app/ponto/services/cartorio.py:1171, app/chamados/services/fabrica_da_celula.py:221, app/chamados/services/fabrica_da_celula.py:174, app/chamados/services/disputa_emissao.py:622.)

Há uma ressalva temporal decisiva. O próprio cenário chama `julgar_celula` antes do envio. A pré-asserção conta exclusivamente chamados vivos com célula ligada, portanto não detecta um pai de disputa já existente sem célula. O relógio congelado também impede distinguir os dois momentos pelas datas do diagnóstico. (app/ponto/tests/test_envio_justificativa_unico.py:37,394,396-399.) Nascimento exclusivamente durante o POST [nao verificado].

O predicado dispensador é a existência da pergunta do fato `(colaborador, motivo, dia, instância do marco)`, fora de conversa e das vias `duplicata` e `motivo_retratado`. A fábrica remove tais motivos antes de chamar a emissão. (app/chamados/models.py:2992,3394-3403, app/chamados/services/fabrica_da_celula.py:145-157.)

O emissor real estabelece o fio da cobrança, inclusive seu pai de disputa quando necessário. O cenário fabrica a cobrança via `bulk_create`. A correção é preparar a cobrança real pelo cartório/emissor e verificar a pergunta e o conjunto exato de chamados antes do POST, confrontando os mesmos IDs depois do envio. (app/ponto/tests/test_envio_justificativa_unico.py:54,392, app/ponto/services/cartorio.py:2159-2165, app/ponto/management/commands/detectar_ausencias.py:803-818, app/chamados/services/disputa_emissao.py:1253-1280,1314-1342.)

A main já tinha o ramo web com PK real, gravação da entrada e saída, `j.save()` e cartório não silenciado, conforme x_2. O app e web sem entrada do cenário não plantam batida. O cartório entra no ramo sem adesão, que não produz `cods` para a fábrica. (app/ponto/tests/test_envio_justificativa_unico.py:358-366, app/ponto/services/cartorio.py:1426-1434,1221-1223.) A main rejeitava a divergência de origem no web sem entrada mesmo se terminal, conforme x_2, mas aceitava no app e no web com entrada.

## 19/12 09:01 · sessao 55f5cb523f39 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: redesenhar | proximo: medir B1/B2/B3 na sombra e fechar contrato pela origem antes de outro construtor | onde: app/ponto/motor_calculo_v2.py:3107

**Redesenhar o contrato técnico, condicionado à medida de impacto.** A f14 corrigiu os dois pontos da f12, mas continua repartindo a valoração financeira entre etapas que podem publicar resultados incompatíveis. O corte de 18/12 exige concentrar essa decisão no juiz existente. `app/ponto/motor_calculo_v2.py:2153-2199,3107-3124`, `app/docs/CORTES.md:767`.

A incidência individual de B1, B2 e B3 na frota e o dinheiro efetivamente exportado estão [nao verificado]. Os 365 dias de crédito e os 2.853 dias de duração informados em x_4 abrangem classes maiores que os bloqueios atuais. A autorização de outro construtor depende da medida exigida pelo LACO-MEDE-IMPACTO. `app/docs/CORTES.md:717`.

## 1. Reprodução dos três bloqueios

Todas as contas abaixo estão em minutos. Os valores da main foram reconstruídos pelo x_3 e pela valoração legada presente na cópia. Execução comparativa contra a main [nao verificado].

### B1 — Perda da HE da parcela creditada

**Real, com caminho de produção demonstrável.** A fábrica admite geometria 12x36 com ciclo 6x1 e feriado em dobra. O pareador admite a composição posicional apresentada pelo laudo. `app/ponto/motor_calculo_v2.py:1026-1046,4093-4104,4139-4151`, `app/ponto/turnos.py:621-687,1493-1504`, `app/ponto/adaptador_motor.py:71-81`.

Cadastro 17h–23h45, intervalo 19h–20h, janela desligada. Batidas 17h E, 22h S, 22h15 E, 23h45 E.

- Parcela paga = 300 diurnos.
- Parcela creditada = 90 noturnos.
- Pausa reconhecida = 15.
- Déficit = 60 − 15 = 45, atribuído à creditada pela L-131. `app/ponto/juiz_batida.py:1002-1085`, `app/docs/LEIS.md:154`.

A entrada de `dobra_sem_o_suprimido` é `[(300, 0, 0), (90, 45, 90)]`. A função retira os 45 do diurno da primeira parcela, produzindo `(255, 0)` e `(90, 90)` de HE100 e respectivo split noturno. A resposta da função está correta. `app/ponto/motor_calculo_v2.py:782-819,2039-2055`.

| Rubrica | Main | F14 | Devido |
|---|---:|---:|---:|
| Trabalhado | 390 | 390 | 390 |
| Indenização | 0 | 45 | 45 |
| HE100 feriado | 300 | 255 | 345 |
| HE100 noturna | 0 | 0 | 90 |

Conta sustentada por `app/ponto/juiz_batida.py:758-784`, `app/ponto/motor_calculo_v2.py:2183-2199,3107-3124` e x_3.

**Causa na origem:** a composição considera as duas parcelas, mas sua representação financeira final é incompleta. O portador recebe trabalhado, base, déficit e noturno, enquanto a contribuição de HE permanece no objeto temporário. A lavra soma os campos publicados. `app/ponto/motor_calculo_v2.py:2255-2258,3107-3124`, `app/ponto/services/dia_pago.py:202-211`.

O teste f13_d já aceita 600 de HE100 diante de 610 trabalhados e déficit zero. Esse gabarito precisa ser confrontado com a regra da dobra integral sobre a parte fechada. `app/ponto/tests/test_intervalo_he_parcela_f13.py:108-120`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:1-12`.

### B2 — Previsto bruto e trabalhado líquido

**Real, com produtor de produção identificado.** Também alcança o Comercial, cuja valoração mensal reconstrói independentemente o limite pelos marcos. `app/escala/utils.py:2358-2395,2470-2480`, `app/ponto/motor_calculo_v2.py:3797-3845`.

Cadastro 07h–16h, duração declarada de 60 minutos, sem marcos de intervalo, flag falsa, janela desligada. Batidas 07h E e 17h S.

- Previsto atual = 540.
- Intervalo descontado do previsto = 0.
- Trabalhado f14 = 600 − 60 = 540.
- HE f14 = 540 − 540 = 0.
- Previsto pela regra da preassinalação = 540 − 60 = 480.
- HE pela regra = 540 − 480 = 60. `app/escala/models.py:335-354`, `app/escala/utils.py:2358-2395,2470-2480`, `app/ponto/juiz_batida.py:255-273`, `app/ponto/motor_calculo_v2.py:2153-2176`, `app/docs/LEIS.md:79-82`.

| Rubrica | Main | F14 | Devido |
|---|---:|---:|---:|
| Trabalhado | 600 | 540 | 540 |
| Previsto | 540 | 540 | 480 |
| Indenização | 60 | 0 | 0 |
| HE50 | 60 | 0 | 60 |

`app/ponto/juiz_batida.py:758-784`, `app/ponto/motor_calculo_v2.py:2153-2176`.

**Causa na origem:** o produtor histórico do previsto ignora a duração declarada, enquanto o juiz financeiro da f14 passa a descontá-la do realizado. O teste existente injeta previsto líquido e deixa escapar a incompatibilidade do produtor real. `app/escala/utils.py:2391-2395`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:68-85`.

### B3 — Reconstrução incorreta do split noturno

**Real, com caminho de produção demonstrável.** A fábrica CCT admite feriado em dobra e régua sem prorrogação noturna. O fechamento chama a alimentação do calculador e lavra a versão `oraculo`. `app/core/regua_cct.py:466-479`, `app/ponto/services/fechamento.py:1506-1544`.

Cadastro 22h–07h, pausa fixa 01h–02h. Batidas 22h E, 01h S, 01h58 E, 07h S.

- Trabalhado = 540 − 58 = 482.
- Noturno trabalhado = 420 − 58 = 362.
- Déficit indenizável = 2.
- Dobra = 482 − 2 = 480.
- Os dois minutos saem do diurno. HE100 noturna devida = 362. `app/ponto/juiz_batida.py:285-324`, `app/ponto/motor_calculo_v2.py:782-819,2045-2055`.

O calculador recebe HE100 de 480 e reconstrói sua geometria retrocedendo 480 minutos trabalhados desde 07h. Chega às 22h02 e perde dois minutos noturnos. `app/ponto/calculador/alimentacao.py:146-158`, `app/ponto/calculador/regras.py:938-955`, `app/ponto/motor_calculo_v2.py:414-429,456-478`.

| Rubrica | Main | F14 motor | F14 oráculo | Devido |
|---|---:|---:|---:|---:|
| Indenização | 0 | 2 | 2 | 2 |
| HE100 feriado | 482 | 480 | 480 | 480 |
| HE100 noturna | 362 | 362 | **360** | 362 |

`app/ponto/juiz_batida.py:778-780`, `app/ponto/services/dia_pago.py:353-365`.

**Causa na origem:** o split já julgado pela dobra é descartado como informação da alimentação. O leitor posterior reconstrói o trecho uniforme de HE sobre uma quantidade que já sofreu retirada seletiva de diurno. `app/ponto/calculador/alimentacao.py:149-155`, `app/ponto/calculador/regras.py:938-955`.

O defeito chega à lavra paralela. O efeito adicional desses dois minutos no mensal pagador ou TXT está [nao verificado]. O fechamento distingue explicitamente a versão pagadora da versão `oraculo`. `app/ponto/services/fechamento.py:1506-1544`.

### Os três têm a mesma causa?

**Na arquitetura, sim. Na causa imediata, há três falhas diferentes.**

| Bloqueio | Origem |
|---|---|
| B1 | Perda de contribuição depois da composição financeira. `app/ponto/motor_calculo_v2.py:3107-3124` |
| B2 | Fonte histórica do previsto incompatível com o novo desconto. `app/escala/utils.py:2391-2395` |
| B3 | Leitor reconstrói um split que já havia sido determinado. `app/ponto/calculador/regras.py:938-955` |

O ponto comum é o contrato incompleto entre a decisão do intervalo, o previsto e a publicação financeira do dia. O juiz declarado permanece `periodos_do_dia`, e o previsto continua pertencendo ao seu próprio juiz registrado. `app/core/juizes.py:193,1220-1221`.

A sequência f12→f14 confirma o problema. A HE inicialmente reapurada por parcela ignorava o déficit transferido. A correção passou a considerar os créditos, mas deixou de publicar parte da HE calculada. Os contadores duplicados foram efetivamente tratados pela reutilização de `_previsto_he`. `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-92,122-145`, `app/ponto/motor_calculo_v2.py:2153-2199`.

## 2. B2 — Quem produz e quem consome o previsto

### Produtores

| Componente | Responsabilidade |
|---|---|
| `TipoEscala.marcos_do_dia` | Retira os marcos internos no modo duração. `app/escala/models.py:335-354` |
| `EscalaColaborador.marcos_do_dia`, `pausas_do_dia` | Fornecem o cadastro aplicável ao dia, considerando o DNA. `app/escala/models.py:1245-1280,1313-1355` |
| `minutos_previstos_do_dia` | Juiz registrado do previsto. Desconta pausas com marcos. `app/core/juizes.py:193`, `app/escala/utils.py:2391-2480` |
| `intervalo_declarado_do_dia` | Responde quanto o previsto já descontou. Sem as duas marcas, retorna zero. `app/escala/utils.py:2358-2388` |
| Builder da grade | Calcula novamente pela soma dos segmentos E→S. Ignora duração livre expressamente. `app/escala/utils.py:1744-1785,1952-1956` |
| Cartório e leitor da célula | A ata recebe o previsto da grade. O leitor privilegia o número lavrado. `app/ponto/services/cartorio.py:765-775`, `app/escala/services/leitor_celula.py:528-551` |

### Leitores e alcance da mudança

Corrigir o previsto move potencialmente:

- **HE e limite com suprimido**, inclusive o leitor paralelo do Comercial. `app/ponto/motor_calculo_v2.py:2057-2094,2153-2176,3797-3845`.
- **Teto de pontualidade**, faltas, abonos e piso de intervalo. `app/ponto/motor_calculo_v2.py:1338-1362,1471-1497,2223,3181-3185`.
- **Banco comercial e reflexos da apuração mensal.** `app/ponto/motor_calculo_v2.py:3861-3893`, `app/ponto/services/fechamento.py:1318-1356`.
- **Previsto e saldo do espelho, ausência sem minutos expressos e realizado limitado pelo previsto.** `app/ponto/services/espelho.py:1212-1217,1336-1343`, `app/ponto/models.py:891-903`, `app/ponto/services/dia_pago.py:423-438`.
- **Calculador e conferência de exportação.** `app/ponto/calculador/alimentacao.py:687-691`, `app/ponto/calculador/regras.py:857-883`, `app/folha/porta_export.py:585-591`.

**A cura é na origem do previsto.** `minutos_previstos_do_dia` e `intervalo_declarado_do_dia` devem responder a partir da mesma pausa declarada, lida pela autoridade existente `intervalo_cadastrado`. A grade e o Comercial devem migrar para essa resposta. A L-024 já determina fonte única. `app/docs/LEIS.md:74,82`, `app/ponto/juiz_batida.py:136-160`.

Há ainda uma limitação histórica relevante. A geração do DNA congela marcos e modo livre, mas não congela a duração nominal naquele trecho. O histórico de possíveis alterações desse nominal está [nao verificado]. A cura precisa respeitar a autoridade do cadastro do dia e a L-020. `app/ponto/management/commands/gerar_celulas.py:103-116`, `app/docs/LEIS.md:71`.

Nenhuma correção de B2 deve regravar ATA, DNA, mensal, DiaPago ou TXT exportado. A projeção e o impacto devem ser calculados em memória. `CLAUDE.md:192-202`, `app/docs/CORTES.md:767`.

## 3. Decisão por bloqueio

O destino definitivo depende da sonda. Abaixo de dez colaboradores por competência, sem dinheiro exportado errado, aplica-se lista ao DP ou aviso. Os números necessários para fechar essa condição estão [nao verificado]. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

### B1 — CURA AGORA, condicionada ao impacto

**Desenho:** `periodos_do_dia` e `_compor_intervalo_aberto` entregam a composição inteira. O escritor financeiro existente `_escrever_dobra_do_dia` valora todas as parcelas admitidas conjuntamente. A publicação transporta integralmente as contribuições financeiras para os períodos públicos antes de descartar os créditos temporários. `app/ponto/juiz_batida.py:978-1139`, `app/ponto/motor_calculo_v2.py:2030-2055,2183-2199,3107-3124`.

REDs pela porta real de pareamento:

| Cadastro e batidas | Gabarito |
|---|---|
| 17–23h45, pausa 19–20, E/S/E/E às 17/22/22h15/23h45, dobra, janela desligada | T390, I45, HE100/feriado345, HE100 noturna90 |
| 07–16, pausa 12–13, E/S/E/E às 07/16/16h15/16h25, dia comum | T550, I45, HE50 paga15, mantida a régua histórica por par |
| Mesmo cadastro, feriado em dobra | HE100505 |
| 07–16, E/S/E/E às 07/17/18/18h10, pausa integral, feriado em dobra | T610, I0, HE100610 |

`app/ponto/tests/test_intervalo_he_parcela_f13.py:79-120`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:1-12`, `app/docs/LEIS.md:154`.

Em relação à main, o primeiro RED acrescenta 45 HE100, 90 minutos do subconjunto noturno e 45 de indenização. Corrige também os 90 minutos de HE perdidos pela f14. Valor em reais [nao verificado].

Se a medida mandar reduzir, retirar a valoração nova da composição financeira em dobra como unidade, conservando a referência histórica integral. Isso mantém HE300 e I0 no exemplo e encaminha o devido ao DP. A classe conservada já tem porta no juiz. `app/ponto/juiz_batida.py:225-230,758-784,1102-1139`.

### B2 — CURA NA ORIGEM, condicionada ao alcance

O desconto por duração somente pode seguir para pouso acompanhado da correção do previsto e da migração dos leitores que o reconstroem. Até lá, retirar essa fatia financeira da obra e conservar sua referência integral pela classe existente de conservação. `app/escala/utils.py:2358-2480`, `app/ponto/motor_calculo_v2.py:3827-3845`, `app/ponto/juiz_batida.py:758-784`.

REDs nos motores Comercial e geometria 12x36 de ciclo comum, com cadastro real 07–16, duração60, flag falsa e janela desligada:

| Batidas | Previsto | Trabalhado | HE50 | Intra |
|---|---:|---:|---:|---:|
| 07 E / 17 S | 480 | 540 | 60 | 0 |
| 07 E / 16 S | 480 | 480 | 0 | 0 |
| 07 E / 11 S | 480 | 240 | 0 | 0 |

`app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:719`.

Também exigir igualdade entre os dois produtores da projeção nova, preservação de folgas, duas pausas, DNA sem marcos e ausência integral. `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:58-109`.

Em relação à main, a cura mantém HE50 de 60 no primeiro caso, retira 60 de trabalhado e 60 de indenização indevida. A conservação integral mantém T600, I60 e HE50 de 60. Os demais efeitos monetários da mudança do previsto precisam de DIFF. `app/ponto/juiz_batida.py:758-784`, `app/ponto/motor_calculo_v2.py:2153-2176`.

### B3 — CURA DO LEITOR, condicionada ao impacto

A alimentação deve transportar o split final determinado pelo escritor da dobra. O calculador deve consumi-lo pela mesma projeção financeira, como já acontece com as HE da composição aberta em `rubricas_por_dia`. `app/ponto/calculador/alimentacao.py:729-741`, `app/ponto/motor_calculo_v2.py:2039-2055`.

RED com cadastro 22–07, pausa 01–02, CCT com dobra e régua estrita, janela desligada, batidas 22 E / 01 S / 01h58 E / 07 S. Em ambas as flags, exigir no motor e na projeção da lavra I2, T482, HE100480 e HE100 noturna362. `app/docs/LEIS.md:80`, `app/ponto/calculador/regras.py:938-955`.

Em relação à main, o pagador troca dois minutos de HE100 por dois de indenização, conservando 362 de HE100 noturna. A cura do leitor recupera os dois minutos da rubrica paralela. `app/ponto/juiz_batida.py:778-780`, `app/ponto/services/dia_pago.py:353-365`.

Se abaixo do limite, encaminhar o resíduo do oráculo como **aviso** à sua liquidação já determinada. Se for preciso retirar a fatia financeira para preservar integralmente a main, a conta volta a HE482, I0 e split362. O corte APOSENTA-ORACULO já retirou E6 do critério de pronto e reservou sua remoção para pouso próprio. `app/docs/PROMPTS.md:3766`, `app/docs/LEIS.md:159`.

## 4. Contrato da próxima volta — 10 linhas

1. Medir B1/B2/B3 nas competências 10–12, por colaborador, dia julgado e minutos, antes de autorizar construtor. `app/docs/CORTES.md:717`.
2. Preservar os juízes registrados do período e do previsto. `app/core/juizes.py:193,1220-1221`.
3. Uma decisão completa da pausa por jornada, com parcelas, déficit, base, segmentos e noturno. `app/ponto/juiz_batida.py:978-1139`.
4. Um consumo financeiro dessa composição, publicando todas as contribuições da dobra e seus splits. `app/ponto/motor_calculo_v2.py:2030-2055,3107-3124`.
5. Previsto líquido e intervalo descontado pela mesma fonte, lidos pelo dia julgado, inclusive no Comercial. `app/escala/utils.py:2358-2480`, `app/docs/LEIS.md:74`.
6. Ausência de resposta significa pendência. Sem default novo, data civil substituta ou guarda adicional. `app/docs/PROMPTS.md:3700`.
7. Flag para indenização do intervalo não batido. Pausa batida a menor indeniza o déficit exato em ambas as flags. `app/docs/LEIS.md:79-80`, `app/docs/PROMPTS.md:3703`.
8. Tolerância do art. 58 §1 permanece na HE. Preservar turno curto, L-084 e janela autorizada. `app/docs/CORTES.md:719`, `app/docs/LEIS.md:117-118`.
9. REDs reais, incluindo pareador, cadastro, previsto, portador e projeção de rubricas, preservando a cura dos contadores da f14. `app/ponto/tests/test_intervalo_he_parcela_f13.py:122-145`.
10. DIFF integral na sombra, bateria inteira e opus final, com gravado e exportadas intactos. `app/docs/CORTES.md:767`, `app/docs/PROMPTS.md:3700`.

## 5. Sonda Django — somente leitura

A sonda utiliza o fechamento real em modo leitura, com transação PostgreSQL `READ ONLY`. Captura a dobra dos temporários de B1, mede B2 por alteração contrafactual do **insumo** do limite e compara a projeção efetiva de rubricas para B3. A execução desta sonda está [nao verificado].

As portas utilizadas são `app/ponto/services/fechamento.py:648-675,746,1222-1226,1383-1390,1453,1514-1526`, `app/ponto/motor_calculo_v2.py:2057-2094,2183-2199` e `app/ponto/calculador/alimentacao.py:355-367,449-451`.

```python
from collections import defaultdict
import logging
import sys
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from folha.export import competencia_entregue
from ponto.services import fechamento as f
from ponto.motor_calculo_v2 import MotorBase, TOLERANCIA_INTRA_MIN
from ponto.calculador import regras
from ponto.calculador.alimentacao import (
    insumos_do_calculador, rubricas_por_dia,
)

orig_r = MotorBase._reapurar_he_das_parcelas
orig_l = MotorBase._limite_com_suprimido
orig_p = regras.particionar_ft
EPS = 1e-7

logging.disable(logging.CRITICAL)


def soma(ps, campo):
    return sum(getattr(p, campo) for p in ps)


def he(ps):
    return (
        soma(ps, 'minutos_extra_50')
        + soma(ps, 'minutos_extra_100')
    )


with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    agora = timezone.now()

    for mes in (10, 11, 12):
        b1, b1_reducao, b2, b3 = {}, {}, {}, {}
        antes, depois, previsto_bruto = {}, {}, {}
        rastros1, rastros2, empresas = {}, {}, {}
        capturados = set()
        cegos_b3 = set()
        contrafactual = False

        universo = set(
            f.universo_da_competencia(mes, 2026)
            .values_list('pk', flat=True)
        )

        def reapurar(m, pagos, creditos, dia):
            he_antes = soma(pagos, 'minutos_extra_100_feriado')
            retorno = orig_r(m, pagos, creditos, dia)

            if not contrafactual and pagos and creditos:
                if m._feriado_dobra_no_dia(dia):
                    perdida = soma(
                        creditos, 'minutos_extra_100_feriado'
                    )
                    deficit = soma(
                        creditos, 'minutos_intrajornada_indenizada'
                    )
                    if perdida > EPS and deficit > EPS:
                        reducao = he_antes - soma(
                            pagos, 'minutos_extra_100_feriado'
                        )
                        rastros1[id(pagos[0])] = (
                            pagos[0], perdida, reducao
                        )

            return retorno

        def limite(m, valor, ps, quando):
            if len(ps) == 1 and ps[0].saida is not None:
                p = ps[0]
                d = p.decisao_intervalo
                if d and not d['conservar_main']:
                    dur = [
                        x for x in d['pausas']
                        if x['modo'] == 'duracao'
                        and x['estado'] == 'B1'
                        and x['desconto'] > EPS
                    ]
                    dia_lido = (
                        quando.date()
                        if hasattr(quando, 'date') else quando
                    )
                    ctx = m._contexto_intervalo_par

                    if (
                        len(dur) == 1
                        and d['deficit'] == 0
                        and (ctx is None or ctx.get('dia') == dia_lido)
                        and valor is not None
                        and valor > dur[0]['nominal']
                        and m._previsto_do_dia(quando) == valor
                        and m._intervalo_descont

[truncado em 20000 de 28767 caracteres]

## 19/12 09:00 · sessao bf3ffcd51f63 · REGISTRO-LIMPO · censo · origem=Code

RESUMO: achado 4 | proximo: fatia 1 — preservar integralmente a cauda do BACKLOG | onde: bin/gerar_backlog.py:119

# DOSSIE — REGISTRO-LIMPO, item 4

Aval vigente: opção A de x_2. O BACKLOG governa as obras, a GRADE deriva pelo ID e o PENDENTES aponta a obra dona.

## 1. MAPA CURTO

| Contrato de x_1, seção 5 | Já existe | Falta |
|---|---|---|
| Quem chama | Geradores existentes e publicação pelo RELATO. `bin/gerar_backlog.py:140–148`, `bin/relato.sh:93–209` | Conciliação pelo ID antes da emissão. |
| Quem espera | Publicação administrativa com conferência privada da GRADE. `bin/relato.sh:114–143` | Conferência contra a fonte BACKLOG. |
| Falha ou limite | Recusa de JSON inválido, conferência de Markdown e manifesto do inventário. `bin/placar_grade.py:243–313,531–549`, `bin/gerar_inventario.py:531–563` | Recusar ID ambíguo, dona ausente e perda de cauda. |
| Medida | Contadores derivados do registro técnico. `app/core/juizes.py:1511–1517` | Conservação das obras, identidade dos estados e igualdade dos saldos. |
| Quem desliga | Sessão e retenção da emissão pelo publicador existente. `bin/relato.sh:175–209` | Estender a retenção às recusas da conciliação. |

### Quatro achados confirmados

1. **Perda de dados.** O gerador preserva a janela até `OBRAS:FIM`, descarta a cauda documental e verifica apenas a sobrevivência dos marcadores. Na cópia, há 166 linhas de cauda, entre elas `RECALCULO-APAGA-APROVACAO` e `PUBLICADOR-NUMA-PASSADA`. `bin/gerar_backlog.py:102–140`, `app/docs/BACKLOG.md:3297–3462,3346,3355`.
2. **Estado duplicado.** A conciliação registra 469 → 236 obras ativas, enquanto a GRADE da cópia apresenta 469. O anexo x_4 comprova que houve atualização posterior de registros individuais no vivo. Seu total ativo atual é [nao verificado]. `app/docs/BACKLOG.md:2366`, `app/docs/GRADE-MESTRA.md:23`.
3. **Saldo antigo.** O BACKLOG apresenta 278 sítios. O PENDENTES contém 242, diferença de 36. `app/docs/BACKLOG.md:2978`, `app/core/juizes.py:494–515,770–1200`.
4. **Contador defeituoso.** `sitios_por_pergunta.py` reconhece a atribuição inicial de PENDENTES, mas ignora as atribuições posteriores por subscrito de família, onde estão os 242 sítios. `bin/sitios_por_pergunta.py:59–83`, `app/core/juizes.py:387–407,494,770,1073`.

## 2. CENSO FECHADO

### 2.1. GRADE — estado, dona e destino

O registro individual possui `estado`, `estado_nota`, `tipo` e `obra_mae`. A tabela de rescaldo possui também `dono`. São campos distintos que precisam de tratamento explícito na derivação. `bin/placar_grade.py:39–51`, `app/docs/GRADE-MESTRA.json:1280–1334`.

**escritores:**

- Sessão, atualização manual da fonte JSON no marco. `app/docs/GRADE-MESTRA.md:6`.
- Projeção Markdown e placar, `bin/placar_grade.py:443–516,520–549,722–767`.
- Publicação da emissão raspada, `bin/relato.sh:93–143,225–261`.
- Derivação da espinha e inventário, `bin/gerar_inventario.py:442–491,698–732`.

**leitores:**

| Leitor | Dependência que quebra | Selo |
|---|---|---|
| `bin/placar_grade.py:107–134,243–313` | Vocabulário de estado, relação mãe/complemento, campos obrigatórios e duplicatas. | `bin/tests/test_grade_fonte_em_dados.py:146–171,608–642` |
| `bin/placar_grade.py:443–509` | Agrupamento, obsoletas, destino e rescaldo com dono. | `bin/tests/test_placar_grade.sh:6–21` |
| `bin/relato.sh:93–143` | Igualdade entre JSON, MD e tomada privada. | `bin/tests/test_grade_fonte_em_dados.py:289–385` |
| `bin/gerar_inventario.py:349–363,433–491` | Estado atual, estado anterior, prova e classificação da espinha. | `bin/tests/test_grade_fonte_em_dados.py:1105–1187` |
| `bin/relato.sh:169–209` | Identidade da emissão e retenção do inventário. | `bin/tests/test_grade_publicada.py:454,571,923,932` |
| `bin/placar_grade.py:390–442,722–745` | Recibo e vínculo dos dados com a emissão. | `bin/tests/test_grade_publicada.py:437–568` |

**Decisão.** A sessão escreve situação, dona e destino no BACKLOG. A GRADE conserva seus dados próprios de planejamento, suas nove casas e as fotografias históricas datadas. O estado corrente e os destinos passam pelo mesmo resolvedor de IDs. `bin/placar_grade.py:31–51,499–509`, `bin/gerar_inventario.py:376–403,442–448`.

### 2.2. BACKLOG — janela preservada e cauda

**escritores:**

- Sessão, obras declaradas e ordem viva. `CLAUDE.md:272`, `app/docs/BACKLOG.md:8–9,1364`.
- `bin/backlog_estado.py:25–70`, escrita da célula de estado.
- `bin/gerar_backlog.py:63–140`, regeneração dos sítios e reposição da janela.
- `bin/gerar_backlog_topo.py:11–42`, escrita da projeção de topo.
- `bin/relato.sh:239–261`, publicação dos documentos.

**leitores:**

| Leitor | Dependência que quebra | Selo |
|---|---|---|
| `bin/hook_stop_fila1.py:247–310,381–435` | Marcadores, primeira célula, estado na coluna 3 e ordem física. | `bin/tests/test_hook_le_o_marcador.sh:49`, `bin/tests/test_hook_nao_cobra_congelado.sh:117`, `bin/tests/test_hook_estado_e_a_coluna.sh:80` |
| `bin/handoff_sessao.sh:58–85,300–327` | Fotografia da fila e retorno do juiz do Stop. | `bin/tests/test_handoff_sessao.sh:211–216` |
| `bin/disjuntor.py:3280–3291,3954–3956,4035–4037` | Identidade da obra e raias. | `bin/tests/test_raias_viva.sh:63–85` |
| `bin/rc_sem_colher.py:679–725,828–870,894` | Ordem das raias, dependência e obra seguinte. | `bin/tests/test_rc_sem_colher.sh:411–438` |
| `bin/rito.py:16,87`, `bin/colher_rc.py:16` | Consumo da colheita e rito. | `bin/tests/test_rc_sem_colher.sh:411–438` |
| `bin/interrompidas_estado.py:85–135`, `bin/gerar_estado.py:214–218` | Obra interrompida, interruptora, data e retorno. | `bin/tests/test_interrompidas_estado.sh:14` |
| `bin/gerar_backlog_topo.py:11–42` | Intervalo OBRAS e IDs numéricos O. | Ampliar selo existente `bin/tests/test_prompt_virou_item.sh:14–49`. |
| `bin/gerar_inventario.py:376–403,451–491` | ID literal e localização da prova. | `bin/tests/test_grade_fonte_em_dados.py:732–735,982–993` |
| `bin/fabricante_alvo.py:238–284` | Posição das colunas e portão. | `bin/tests/test_fabricante_backlog.sh:53–54`, `bin/tests/test_fabricante_le_a_ordem.sh:4–12` |
| `bin/nome_no_texto.py:29–37`, `bin/relato.sh:239–261` | Publicação raspada do documento integral. | `bin/tests/test_publicacao_sem_nome.sh:19` |
| `app/chamados/tests/e4b_c4_verificar.py:208–215` | Busca da linha da obra. | O próprio verificador. |

**Quebra adicional provada.** `backlog_estado.py` escolhe a primeira linha com o ID e testa a repetição do texto dessa linha. Duas linhas diferentes com o mesmo ID passam por essa guarda. `bin/backlog_estado.py:35–44`.

A perda da cauda e a invisibilidade para o Stop são defeitos distintos. Preservar a cauda resolve o primeiro. A incorporação das obras à janela autorizada exige conciliação de identidade, estado e ordem. `app/docs/BACKLOG.md:1255`, `bin/hook_stop_fila1.py:273–310`.

### 2.3. PENDENTES — dona da obra e chave da baixa

**escritores:**

- Declaração `_p` e famílias de PENDENTES. `app/core/juizes.py:382–387,494–515,770,1073`.
- Declaração de baixa pela fatia, com família, arquivo e impressão. `app/core/registro_baixa.py:10–19,27–41`.
- Aplicação da baixa pelo integrador antes da suíte, com reversão da cópia. `app/core/integrador_lote.py:324–340,410–480`.

**leitores:**

| Leitor | Dependência | Selo |
|---|---|---|
| `app/core/juizes.py:1396–1405,1511–1517` | Apelidos das famílias e comprimento das listas. | `app/core/tests/test_contract_juiz_tela.py:56–90` |
| `bin/gerar_backlog.py:63–100` | Projeção de cada sítio, portão e total. | Ampliar `bin/tests/test_prompt_virou_item.sh:35–49`. |
| `bin/sitios_por_pergunta.py:42–98` | Forma da declaração e agrupamento. | Fatia 3. |
| `bin/censo_registro.py:34–71`, `bin/fabricante_alvo.py:287–322` | Censo e seleção dos sítios. | `bin/tests/test_fabricante_backlog.sh:19–50` |
| `bin/gerar_mapa_juizes.py:23,54–69` | Registro por família. | `bin/tests/test_mapa_juizes.sh:1–29` |
| `app/core/management/commands/gerar_diagrama.py:341–347,627–650,751–775` | Cobertura, apelidos e associação dos selos. | `app/core/tests/test_selo_diagrama_do_codigo.py:167–185,261–297` |
| `app/core/contratos_estruturais.py:167,227,252,268,360,382,451` | Allowlist e situação estrutural. | `app/core/tests/test_selo_contratos_estruturais.py:81–108` |
| `app/core/placar_registro.py:17`, `bin/placar_code.sh:394,502–504` | Contadores técnicos. | `app/core/tests/test_placar_registro_ausencia.py:10–13` |
| `app/api/views_mensageria.py:1451–1475`, `mensageria/nucleo/core_client.py:211–213`, `mensageria/nucleo/ferramentas.py:1695–1726` | Total por família e zona. | `app/api/tests/test_api_mensageria_registros_pendentes.py:29–33` |
| `bin/mao_unica.py:84–154,199–221` | Gramática AST de `juizes.py` e localização das autoridades. | `bin/tests/test_mao_unica.sh:1` |
| `app/core/registro_baixa.py:44–104` | Remoção integral da declaração. Hoje a busca ignora a família. | `app/core/tests/test_selo_baixa_diferida.py:50–79,143–165` |

O acréscimo da referência `obra_dona` deve conservar as cinco informações técnicas existentes, a ordem das entradas e a forma dos apelidos. A remoção usa a chave completa `(familia, arquivo, impressao)`. `app/core/juizes.py:382–383,1396–1405`, `app/core/registro_baixa.py:44–104`.

**Selos das famílias que precisam continuar verdes:**

- `app/core/tests/test_contract_juiz_tela.py:36–90`, `app/core/tests/test_contract_portas.py:19–27`.
- `app/ponto/tests/test_contract_juiz_feriado.py:90–100`, `test_contract_juiz_ausencia.py:106–128`, `test_contract_juiz_fechamento.py:142–166`, `test_contract_juiz_celula.py:97–110`, `test_contract_juiz_batida.py:474–480`, `test_contract_juiz_turno.py:80–82`, todos no mesmo diretório.
- `app/chamados/tests/test_contract_juiz_chamado.py:79–94`, `app/escala/tests/test_contract_juiz_escala.py:321–331`.
- `app/core/tests/test_selo_baixa_diferida.py:100–129,194–202`, `bin/tests/test_baixa_diferida_host.sh:56–66`.

**Os 24 smokes consumidores de PENDENTES['portas']**, sob o prefixo `test_smoke_clique_`, são:

| Diretório | Arquivo e linha |
|---|---|
| `app/pautas/tests/` | `pauta_escrever.py:198`, `pauta_cancelar.py:172`, `pauta_feita.py:185` |
| `app/escala/tests/` | `wizard_preview.py:236`, `folga_calendario.py:444` |
| `app/chamados/tests/` | `regularizacao_criar.py:137`, `regularizacao_add_item.py:151`, `regularizacao_del_item.py:148` |
| `app/ponto/tests/` | `tipo_ausencia.py:171` |
| `app/core/tests/` | `console_sininho.py:143`, `comunicado_criar.py:130`, `quadro_setores_api.py:201`, `ficha_usuario_acao.py:191`, `comunicado_encerrar.py:134`, `feriado_form.py:154`, `grupo_salvar.py:165`, `ia_perguntar.py:159`, `excluir_feriado.py:145`, `grupo_criar.py:146`, `comunicado_confirmar.py:164`, `criar_usuario_ad.py:163`, `vincular_setor_usuario.py:139`, `ficha_setor_acao.py:189`, `criar_setor_ad.py:151` |

A instalação efetiva dos serviços e a execução desses consumidores em produção permanecem [nao verificado].

### 2.4. Contagem de `sitios_por_pergunta.py`

**escritores:**

- Autoridade do universo, `app/core/juizes.py:387,494–515,770–1200`.
- Agrupamento e emissão do ranking, `bin/sitios_por_pergunta.py:30–109`.

**leitores:**

- `bin/placar_code.sh:362–363`, linha `sitios_por_pergunta`.
- Censo da O31, `app/docs/BACKLOG.md:1489`.
- Selo existente a ampliar, `bin/tests/test_esmeril_familias.sh:13–20`.

A correção mínima é utilizar o PENDENTES efetivo, como já faz `gerar_backlog.py:22,76–83`. `core/juizes.py` contém as declarações e o contador correspondente, sem importações de Django. `app/core/juizes.py:382–387,1511–1517`.

## 3. FATIAS — ORDEM E POUSOS

Classificação de mão abaixo é deduzida dos caminhos propostos. O julgamento definitivo da árvore de cada pouso segue `bin/mao_unica.py:233–291`. A lista fechada inclui também os selos que nomeiam seus integrantes, no HEAD ou na candidata. `bin/codex_pergunta.sh:338–359`.

### Fatia 1 — Preservar a cauda

- **ARQUIVOS:** `bin/gerar_backlog.py`, `bin/tests/test_prompt_virou_item.sh`.
- **Mão:** dupla, instrumento. Lista fechada: não. `bin/mao_unica.py:233–291`, `bin/codex_pergunta.sh:345–358`.
- **RED:** regenerar uma fixture com obra após a última tabela de sítios. A obra desaparece pela implementação atual. `bin/gerar_backlog.py:119–140`.
- **3 mutantes:** voltar ao recorte antigo, duplicar a cauda na segunda geração, eliminar uma linha intermediária da cauda.
- **Reversão:** volta o risco de perda documental na regeneração. `bin/gerar_backlog.py:119–140`.

### Fatia 2 — Escritor de estado recusa ID ambíguo

- **ARQUIVOS:** `bin/backlog_estado.py`, `bin/tests/test_hook_stop_borda.sh`.
- **Mão:** única, instrumento. Lista fechada: sim, por intermédio do selo que nomeia `hook_stop_fila1.py`. `bin/tests/test_hook_stop_borda.sh:651`, `bin/codex_pergunta.sh:348–358`.
- **RED:** duas linhas diferentes com o mesmo ID; nenhuma pode ser escrita. Hoje a primeira é escolhida. `bin/backlog_estado.py:35–44`.
- **3 mutantes:** escolher primeira, escolher última, aceitar correspondência por prefixo.
- **Reversão:** volta a possibilidade de alterar a obra errada.

### Fatia 3 — Contador por pergunta lê o registro inteiro

- **ARQUIVOS:** `bin/sitios_por_pergunta.py`, `bin/tests/test_esmeril_familias.sh`.
- **Mão:** dupla, instrumento. Lista fechada: não. `bin/codex_pergunta.sh:345–358`.
- **RED:** fixture com declaração inicial vazia e famílias acrescentadas contendo perguntas. Hoje retorna zero. `bin/sitios_por_pergunta.py:59–92`.
- **3 mutantes:** ignorar atribuição por família, descartar pergunta declarada por constante, deduplicar sítios distintos que compartilham pergunta.
- **Reversão:** volta o contador incompleto publicado pelo PLACAR. `bin/placar_code.sh:362–363`.

### Fatia 4 — Baixa pela chave completa

- **ARQUIVOS:** `app/core/registro_baixa.py`, `app/core/integrador_lote.py`, `app/core/tests/test_selo_baixa_diferida.py`.
- **Mão:** dupla pelos caminhos propostos, produto. Lista fechada: não. `bin/mao_unica.py:233–251`, `bin/codex_pergunta.sh:345–358`.
- **RED:** dois sítios com arquivo e impressão idênticos em famílias diferentes. Baixar um deve remover exclusivamente o da família solicitada. Hoje a família é ignorada na busca. `app/core/registro_baixa.py:44–104`.
- **3 mutantes:** ignorar família, casar substring de impressão, escolher arbitrariamente uma chave completa duplicada.
- **Reversão:** volta a busca incompleta da baixa.
- **Pouso:** preservar o resultado explícito de baixa já aplicada e a reversão em caso de falha. Conferir também os caminhos de recópia de `app/core/integrador_lote.py:627–696,795–805`.

### Fatia 5 — PENDENTES aponta a dona

- **ARQUIVOS:** `app/core/juizes.py`, `app/core/tests/test_contract_juiz_tela.py`, `app/core/tests/test_selo_baixa_diferida.py`.
- **Mão:** dupla, produto. Lista fechada: não, condicionada à árvore final. `bin/mao_unica.py:84–154,233–251`.
- **RED:** cada sítio deve possuir referência explícita à obra comprovada ou indicação de titularidade inconclusiva. Hoje `_p` oferece apenas cinco campos. `app/core/juizes.py:382–383`.
- **3 mutantes:** retirar a referência, atribuir O31 aos sítios de feriado por conveniência, retirar sítio sem dona da contagem.
- **Reversão:** retira as referências explícitas, mantendo as declarações técnicas anteriores mediante reversão do marco.

### Fatia 6 — Conciliação da fonte e derivação da GRADE

- **ARQUIVOS:** `bin/placar_grade.py`, `bin/gerar_inventario.py`, `bin/tests/test_grade_fonte_em_dados.py`, `app/docs/BACKLOG.md`, `app/docs/GRADE-MESTRA.json`, `app/docs/GRADE-MESTRA.md`.
- **Mão:** dupla, instrumento com documentação do marco. Lista fechada: não. `bin/codex_pergunta.sh:345–358`, `app/docs/LEIS.md:133–134`.
- **RED:** fonte registra saída de uma obra, GRADE ainda a classifica como ativa. O caso concreto existe em `app/docs/BACKLOG.md:817` e `app/docs/GRADE-MESTRA.json:3`.
- **3 mutantes:** conservar estado antigo do JSON, aceitar o primeiro ID ambíguo, descartar obra arquivada sem destino e prova.
- **Reversão:** restaura a emissão anterior da GRADE e sua fonte de situação histórica.
- **Implementação:** reaproveitar o índice e a resolução existentes de `bin/gerar_inventario.py:376–403` pelo leitor compartilhado, evitando dependência circular. Normalizar somente registros com evidência suficiente. A conciliação das ambiguidades e da cauda viva é pré-requisito da emissão integral.

### Fatia 7 — Publicação conciliada

- **ARQUIVOS:** `bin/gerar_backlog.py`, `bin/relato.sh`, `bin/tests/test_prompt_virou_item.sh`, `bin/tests/test_grade_publicada.py`.
- **Mão:** dupla, instrumento. Lista fechada: não para esses caminhos e selos atuais. `bin/codex_pergunta.sh:345–358`.
- **RED:** fonte alterada entre a conferência da GRADE e a publicação do BACKLOG, ou sítio apontando para dona inexistente. Hoje a publicação usa leituras distintas e o gerador desconhece dona. `bin/relato.sh:93–114,239–240`, `bin/gerar_backlog.py:84–92`.
- **3 mutantes:** publicar apesar da recusa, reler BACKLOG diferente da tomada conferida, omitir sítio órfão para fazer o saldo fechar.
- **Reversão:** restaura o publicador anterior. O vínculo técnico e a fonte das obras permanecem protegidos pelas fatias antecedentes. [nao verificado]

A ordem acima é de dependência interna da REGISTRO-LIMPO. Cada instrumento tem pouso próprio, sujeito à ordem viva e à moratória vigente. A situação atual dos pousos que encerram a moratória é [nao verificado]. `app/docs/LEIS.md:133–134`, `app/docs/PROMPTS.md:3870`.

## 4. Os 242 sítios e suas donas

| Família | Saldo na cópia | Dona comprovada |
|---|---:|---|
| tela | 108 | **O31**, ESTEIRA-RETA-FINAL. `app/core/juizes.py:770–1071`, `app/docs/BACKLOG.md:1489` |
| portas | 123 | **O31**, ESTEIRA-RETA-FINAL. `app/core/juizes.py:1073–1200`, `app/docs/BACKLOG.md:1489` |
| feriado/prazo | 11 | Origem histórica **S6-JUIZ-FERIADO**. Dona atual no BACKLOG [nao verificado]. `app/core/juizes.py:494–515`, `app/docs/TICKETS.md:955,970` |
| **Total** | **242** | **231 com dona comprovada, 11 inconclusivos.** `app/core/juizes.py:494–1200` |

A O31 também recebe expressamente o tratamento por pergunta e o respectivo contador. `app/docs/CORTES.md:394`, `app/docs/BACKLOG.md:1489`.

**Lista integral dos 11 sem dona atual comprovada:**

| Pergunta | Sítios | Local |
|---|---:|---|
| F2 — feriado e trabalho | 1 | `app/core/juizes.py:495` |
| F3 — dobra ou simples | 5 | `app/core/juizes.py:505–509` |
| F5 — competência | 3 | `app/core/juizes.py:510–512` |
| F7 — prazo de justificativa | 1 | `app/core/juizes.py:513` |
| F9 — dia útil | 1 | `app/core/juizes.py:514` |

S6-JUIZ-FERIADO está registrado como feito na história do esmeril. A cura S6-INTERMITENTE-FERIADO-CURA-A possui mandato específico e prova de baixa de outro sítio. Essas referências são insuficientes para atribuir os 11 restantes a uma dona atual. `app/docs/TICKETS.md:970,1331`, `app/core/juizes.py:501–504`.

Saída prevista da conciliação: `DONA_AUSENTE`, com família, arquivo, impressão e referência histórica. Os 11 continuam compondo o saldo. `app/core/juizes.py:1511–1517`.

## 5. Identidade, aliases e recusas

### IDs repetidos no BACKLOG vivo

Localizadores do anexo x_4, referentes ao BACKLOG vivo.

| ID | Linhas no vivo | Decisão |
|---|---|---|
| AUSENCIA-EFEITO-PELO-ESTADO | 857, 872 | `ID_AMBIGUO` |
| UI-RESCISAO-V2 | 1524, 2943 | `ID_AMBIGUO` |
| VERIFICADOR-EM-FABLE | 2071, 2589 | `ID_AMBIGUO` |
| RAIZ-DA-DISPUTA-REAGE-A-REGEN | 2142, 2906 | `ID_AMBIGUO` |
| PAR-PELO-TURNO | 2174, 3354–3359 | `ID_AMBIGUO`, com identificação das fatias |
| BUG-PLANTIO-NOTURNO-MAIS-1 | 2290, 2734 | `ID_AMBIGUO` |
| TELA-DIZ-O-QUE-O-SERVIDOR-DISSE | 2319, 2638 | `ID_AMBIGUO` |
| DECLARADO-X-GRAVADO | 2622, 2928 | `ID_AMBIGUO` |

A cópia contém ainda O81 em duas linhas. Sua situação após x_4 é [nao verificado]. `app/docs/BACKLOG.md:1338,1579`.

As três ambiguidades que atingem diretamente a GRADE da cópia são DECLARADO-X-GRAVADO, VERIFICADOR-EM-FABLE e BUG-PLANTIO-NOTURNO-MAIS-1. `app/docs/GRADE-MESTRA.json:232,378,570`, `app/docs/BACKLOG.md:2612,2914,2062,2579,2280,2724`.

Em particular, as seis linhas adicion

[truncado em 20000 de 28047 caracteres]

_4919 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
